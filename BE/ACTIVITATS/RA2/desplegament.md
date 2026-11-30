# Desplegament amb Docker — Portabilitat del projecte

> **Complementa:** ACT01 — Entorn i primer projecte  
> **Objectiu:** Empaquetar el projecte Django dins d'un contenidor Docker perquè funcioni a qualsevol ordinador sense instal·lar res més que Docker.

---

## Per a que serveix això?

Quan lliureu el projecte o el mostreu a un company, l'altre persona hauria de:

1. Tenir Python 3.12 instal·lat
2. Crear un entorn virtual (venv)
3. Instal·lar les dependències
4. Tenir PostgreSQL configurat
5. Configurar les variables d'entorn
6. Executar les migracions

Amb Docker, tots aquests passos es redueixen a **dos**:

```bash
#Primer pas
git clone https://github.com/el-vostre-usuari/projecte.git

#Segon pas
docker compose up
```

> **Analogia amb Java:** A Java, un projecte es compila a un fitxer `.jar` que inclou tot el necessari per executar-lo. A Python no tenim `.jar`, però Docker juga el mateix rol: empaqueta el codi, les dependències i la configuració en una **imatge** que s'executa igual a qualsevol ordinador.

---

## Conceptes clau

| Terme | Significat |
|---|---|
| **Imatge** | La "recepta" que descriu com construir el contenidor. Equivalent a un `.jar` de Java. S'obté construint el `Dockerfile`. |
| **Contenidor** | Una imatge en execució. Equivalent a un procés Java en marxa. |
| **Dockerfile** | Fitxer de text que descriu pas a pas com construir la imatge. |
| **docker-compose.yml** | Fitxer que coordina múltiples contenidors (app + BD) amb una sola comanda. |
| **Docker Hub** | Repositori públic d'imatges, com GitHub però per a imatges Docker. |

---

## Estructura de fitxers final

>**Important:** El `Dockerfile`, el `docker-compose.yml` i el `.env` s'han de crear al **mateix directori on es troba el `manage.py`** (fitxer de Django). Si els poseu a un nivell superior, Docker no trobarà el `manage.py` i el contenidor s'aturarà en arrencar. Vegeu la secció [Problemes habituals](#problemes-habituals) si us passa.

Després de seguir aquesta guia, el projecte tindrà aquesta estructura:

```
biblioteca/                  ← arrel del projecte (on és el manage.py)
├── biblioteca/              ← paquet Django principal
│   ├── settings.py
│   └── urls.py
├── cataleg/                 ← aplicació de Django
├── manage.py                ← aquí ha d'estar el Dockerfile
├── requirements.txt
├── Dockerfile               ← NOU: al mateix nivell que manage.py
├── .dockerignore            ← NOU: al mateix nivell que manage.py
├── docker-compose.yml       ← MODIFICAT: al mateix nivell que manage.py
├── .env                     ← variables d'entorn (no va a Git)
├── .env.example             ← NOU: plantilla pública del .env
└── .gitignore
```


## Pas 1 — Fitxer `.dockerignore`

Igual que `.gitignore` evita que Git pugi fitxers innecessaris, `.dockerignore` evita que es copiïn a la imatge Docker. Una imatge més lleugera = construcció més ràpida.

Crear `.dockerignore` al mateix directori que `manage.py`:

```
# Entorn virtual de Python — les dependències es reinstal·len dins la imatge
venv/

# Fitxers compilats de Python — es regeneren automàticament
__pycache__/
*.pyc
*.pyo
*.pyd

# Variables d'entorn — mai dins d'una imatge
.env

# Fitxers de Git — no cal dins la imatge
.git/
.gitignore

# Logs i fitxers temporals
*.log
logs/

# Base de dades SQLite local (si s'ha creat per error)
db.sqlite3

# Fitxers de l'editor
.vscode/
.idea/
```

---

## Pas 2 — Fitxer `Dockerfile`

El `Dockerfile` és la recepta que Docker segueix per construir la imatge del projecte. Cada instrucció crea una capa.

Crear `Dockerfile` al mateix directori que `manage.py`:

```dockerfile
# ── Imatge base ───────────────────────────────────────────────────────────────
# Partim de la imatge oficial de Python 3.12 en versió slim (sense eines extra).
# slim redueix la mida de la imatge ~200 MB respecte a la versió completa.
FROM python:3.13-slim

# ── Directori de treball ──────────────────────────────────────────────────────
# Tots els comandaments següents s'executen dins /app.
# Equivalent a fer 'mkdir /app && cd /app'.
WORKDIR /app

# ── Variables d'entorn de Python ──────────────────────────────────────────────
# PYTHONDONTWRITEBYTECODE=1 → Python no crea fitxers .pyc dins la imatge
# PYTHONUNBUFFERED=1        → Els logs surten immediatament (sense buffer),
#                             cosa que facilita veure'ls amb 'docker logs'
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

# ── Instal·lació de dependències del sistema ──────────────────────────────────
# psycopg2-binary necessita libpq-dev per compilar.
# Netegem la caché d'apt al final per reduir la mida de la imatge.
RUN apt-get update && apt-get install -y \
    libpq-dev \
    gcc \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# ── Instal·lació de dependències Python ───────────────────────────────────────
# IMPORTANT: copiem requirements.txt ABANS que el codi.
# Per quin motiu? Docker guarda en caché cada capa. Si copiem el codi primer
# i canviem un sol fitxer .py, Docker invalida totes les capes posteriors
# i torna a instal·lar totes les dependències. Separant-ho, Docker reutilitza
# la capa de 'pip install' mentre requirements.txt no canviï.
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# ── Copiar el codi del projecte ───────────────────────────────────────────────
# Ara sí copiem tot el codi (excepte el que .dockerignore exclou).
COPY . .

# ── Port exposat ──────────────────────────────────────────────────────────────
# Documentació: el contenidor escoltarà al port 8000.
# EXPOSE no obre el port automàticament; és el docker-compose qui ho fa.
EXPOSE 8000

# ── Comanda d'inici ───────────────────────────────────────────────────────────
# Quan s'engega el contenidor, executa el servidor Django.
# 0.0.0.0 és important: sense això el servidor no seria accessible
# des de fora del contenidor (127.0.0.1 quedaria tancat a dins).
CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]
```

---

## Pas 3 — Variables d'entorn

Les credencials (contrasenyes, claus) **no han d'estar mai al Dockerfile ni al codi**. S'usen variables d'entorn.

### Crear `.env` (no va a Git)

```bash
# .env — no afegir mai a Git
DJANGO_SECRET_KEY=canvia-aquesta-clau-per-una-de-segura-en-produccio
DEBUG=True
DB_NAME=biblioteca_db
DB_USER=biblioteca_user
DB_PASSWORD=biblioteca_pass
DB_HOST=db
DB_PORT=5432
```
> En aquesta activitat qualsevol text serveix com a **DJANGO_SECRET_KEY**. Quan despleguis a producció (ACT08) n'hauràs de generar una d'aleatòria.

> **Per a quin motiu `DB_HOST=db`?** Quan app i BD estan al mateix `docker-compose.yml`, Docker crea una xarxa interna. El nom del servei (`db`) funciona com a nom de host. No cal `127.0.0.1` perquè ja no és la mateixa màquina.

### Crear `.env.example` (sí va a Git)

Aquest fitxer serveix per pujar el .env a github i que estigui disponible per a les descàrregues d'altres col·laboradors i disposar de la configuració correcte. Cal que **.env.example** tingui la mateixa configuració que el fitxer **.env**.

```bash
# .env.example — plantilla pública sense valors reals
DJANGO_SECRET_KEY=canvia-per-una-clau-segura
DEBUG=True
DB_NAME=nom_base_de_dades
DB_USER=usuari_bd
DB_PASSWORD=contrasenya_bd
DB_HOST=db
DB_PORT=5432
```

### Adaptar `settings.py`

```python
import os

# La SECRET_KEY ara ve d'una variable d'entorn, no del fitxer
SECRET_KEY = os.environ.get('DJANGO_SECRET_KEY', 'clau-per-defecte-només-per-dev')

DEBUG = os.environ.get('DEBUG', 'True') == 'True'

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': os.environ.get('DB_NAME', 'biblioteca_db'),
        'USER': os.environ.get('DB_USER', 'biblioteca_user'),
        'PASSWORD': os.environ.get('DB_PASSWORD', 'biblioteca_pass'),
        # En local sense Docker: 127.0.0.1
        # En Docker Compose: el nom del servei de BD ('db')
        'HOST': os.environ.get('DB_HOST', '127.0.0.1'),
        'PORT': os.environ.get('DB_PORT', '5432'),
    }
}
```

Afegir `.env` al `.gitignore` (si no hi és ja):

```
.env
```

---

## Pas 4 — `docker-compose.yml` complet

Actualitzar el `docker-compose.yml` perquè inclogui tant la base de dades **com** l'aplicació Django:

```yaml
services:

  # ── Contenidor de la base de dades ─────────────────────────────────────────
  db:
    image: postgres:15          # Imatge oficial de PostgreSQL 15
    environment:
      # Les variables d'entorn configuren la BD en el primer arrencament
      POSTGRES_DB: ${DB_NAME}
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      # Volume persistent: les dades de la BD sobreviuen si s'atura el contenidor
      - postgres_data:/var/lib/postgresql/data
    # Healthcheck: espera que PostgreSQL accepti connexions abans de continuar
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER} -d ${DB_NAME}"]
      interval: 5s
      timeout: 5s
      retries: 5

  # ── Contenidor de l'aplicació Django ───────────────────────────────────────
  web:
    build: .                    # Construeix la imatge a partir del Dockerfile d'aquest directori
    ports:
      - "8000:8000"             # Mapeja port 8000 de l'ordinador → port 8000 del contenidor
    env_file:
      - .env                    # Carrega totes les variables del fitxer .env
    depends_on:
      db:
        condition: service_healthy   # No arrenca fins que la BD estigui llesta
    volumes:
      # Munta el codi en temps real: els canvis al codi es reflecteixen
      # sense haver de reconstruir la imatge (molt útil en desenvolupament)
      - .:/app
    command: >
      sh -c "
        python manage.py migrate &&
        python manage.py runserver 0.0.0.0:8000
      "
      # Primer aplica les migracions, després arrenca el servidor.
      # Això garanteix que la BD sempre estigui al dia en arrencar.

# ── Volumes ────────────────────────────────────────────────────────────────────
volumes:
  postgres_data:   # Docker gestiona aquest directori. Les dades persisteixen entre reinicis.
```

Si dona error de ports ocupats, caldrà matar el servei que estigui ocupant els ports.

---

## Pas 5 — Construir i executar

### Primera vegada (construeix la imatge)

```bash
# Construeix les imatges i arrenca tots els contenidors en segon pla (-d)
docker compose up --build -d
```

Quan veus `✔ Container biblioteca-web-1 Started` el projecte és accessible a `http://localhost:8000`.

### Vegades successives (no cal reconstruir)

```bash
# Arrenca sense reconstruir (molt més ràpid)
docker compose up -d
```

### Aturar els contenidors

```bash
# Atura els contenidors però conserva les dades
docker compose stop

# Atura i elimina els contenidors (les dades del volume persisteixen)
docker compose down
```

---

## Pas 6 — Verificar que funciona

```bash
# Veure l'estat dels contenidors (han d'estar "running")
docker compose ps

# Veure els logs de l'aplicació en temps real
docker compose logs -f web

# Veure els logs de la base de dades
docker compose logs -f db

# Executar una comanda dins del contenidor de l'app (equivalent a obrir una terminal)
docker compose exec web python manage.py shell
docker compose exec web python manage.py createsuperuser
docker compose exec web python manage.py migrate
```

---

## Pas 7 — Provar la portabilitat

Per comprovar que el projecte funciona a qualsevol ordinador:

1. Pujar el codi a GitHub (sense el `.env`)
2. En un altre ordinador amb Docker instal·lat:

```bash
git clone https://github.com/el-vostre-usuari/projecte.git
cd projecte

# Crear el .env a partir de la plantilla
cp .env.example .env
# Editar .env amb les credencials que vulguem

# Engegar tot
docker compose up --build -d
```

**Resultat:** el projecte funciona sense instal·lar Python, sense crear entorn virtual, sense configurar PostgreSQL. Docker ho fa tot.

---

## Resum de comandes

| Comanda | Quan usar-la |
|---|---|
| `docker compose up --build -d` | Primera vegada o quan canvia el `Dockerfile` |
| `docker compose up -d` | Vegades normals (ja construït) |
| `docker compose stop` | Aturar sense eliminar res |
| `docker compose down` | Aturar i eliminar contenidors (dades conservades) |
| `docker compose down -v` | Aturar, eliminar contenidors **i** esborrar dades BD |
| `docker compose logs -f web` | Veure logs en temps real |
| `docker compose ps` | Veure estat dels contenidors |
| `docker compose exec web bash` | Obrir una terminal dins el contenidor |
| `docker compose exec web python manage.py migrate` | Executar comandes Django dins Docker |
| `docker build -t nom-imatge .` | Construir la imatge manualment (sense compose) |

---

## Problemes habituals

### `can't open file '/app/manage.py': No such file or directory`

**Causa:** el `Dockerfile` i el `docker-compose.yml` estan en un directori superior al `manage.py`. Docker copia tot el contingut del directori on és el `Dockerfile` cap a `/app`, però si el `manage.py` és dins d'una subcarpeta, no el troba a l'arrel.

**Solució A (recomanada):** moure el `Dockerfile`, `docker-compose.yml`, `.env` i `requirements.txt` dins de la mateixa carpeta on és el `manage.py`.

**Solució B** (si no podeu moure els fitxers): ajusteu les rutes al `Dockerfile` i al `docker-compose.yml`:

```dockerfile
# Dockerfile — canviar la comanda final per incloure la subcarpeta
CMD ["python", "nom_projecte/manage.py", "runserver", "0.0.0.0:8000"]
```

```yaml
# docker-compose.yml — idem al command
command: >
  sh -c "
    python nom_projecte/manage.py migrate &&
    python nom_projecte/manage.py runserver 0.0.0.0:8000
  "
```

### El contenidor `web` s'atura just arrencar

**Causa:** normalment és un error de Python al codi o les migracions fallen.

```bash
# Veure el motiu de l'error
docker compose logs web
```

### `could not connect to server: Connection refused`

**Causa:** el servei `web` ha arrencat abans que `db` estigués llest.

**Solució:** el `healthcheck` del `docker-compose.yml` ho prevé. Si passa, simplement:

```bash
docker compose restart web
```

### Els canvis al codi no es veuen

**Causa:** esteu usant la imatge antiga en lloc del volum muntat.

**Solució:** com el `docker-compose.yml` munta el directori local (`. :/app`), els canvis s'haurien de reflectir immediatament. Si no, reinicieu:

```bash
docker compose restart web
```

### Vull reconstruir la imatge des de zero

```bash
# Elimina la imatge i la reconstrueix completament
docker compose build --no-cache
docker compose up -d
```

---

## Diferència amb el desplegament a producció

Aquesta guia és per a **desenvolupament i portabilitat**: el servidor és `runserver` de Django (no apte per a producció), el `DEBUG=True`, i el codi es munta en temps real.

A l'**ACT08** s'explica el desplegament a producció amb:
- `gunicorn` en lloc de `runserver`
- `DEBUG=False` i variables de seguretat
- `whitenoise` per a fitxers estàtics
- Oracle Cloud VM (servidor real accessible per Internet)
