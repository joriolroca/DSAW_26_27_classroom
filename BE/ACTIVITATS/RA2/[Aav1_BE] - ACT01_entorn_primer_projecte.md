# ACT01 — Entorn de treball i primer projecte Django

## MÒDUL: Desenvolupament Sostenible d'Aplicacions Web (DSAW)

RA2. Escriu sentències executables per un servidor web reconeixent i aplicant procediments d’integració del codi en llenguatges de marques.

## RECURSOS

 - [RA1_RA2_RA3_RA4_RA5_RA6]-django_mvt_teoria

## CONDICIONS DE TREBALL

 - Treball individual.
 - NO es permet l'ús d'IA en aquesta activitat (menys part 5).
 - Github:
   - Crear repositori privat de nom **djangoMVT_sigles**.
   - Afegir a **rsobrinog** i **joriolroca** com a col·laboradors.
   - Crear una branca (al terminal) de nom **mvt_Aav1** i ubicar-se a la branca (**git switch mvt_Aav1**). És **important** fer tota la feina d'aquesta activitat a la branca indicada.
   - Al acabar l'activitat, fusionar la branca **mvt_Aav1** a la branca **main** del github.    
   
## AVALUACIÓ

 - Activitat avaluable amb nota de 0 a 100.
    - No entregar l'activitat a la data indicada o el projecte no és funcional (nota final 0p).
    - No treballar a la branca correcte (-20 p).
    - No entregar en format **.md** (markdown) amb la mateixa nomenclatura que el de l'activitat actual (-10 p).
    - No entregar l'enllaç al Moodle (-5 p).
    - No fer la issue en Github (-10 p).
    - No posar el nom del repositori correctament (-5 p).


## OBJECTIUS

- Crear un entorn virtual (venv) amb Python 3.12
- Instal·lar Django i psycopg2-binary
- Crear un projecte Django funcional
- Configurar la connexió a PostgreSQL via Docker
- Fer el primer commit i pujar la branca a GitHub

##  ENTREGA

#### Moodle
- Entregar l'enllaç del repositori.

#### Github (issue)
Crear issue a Github i posar aquestes tasques indicant quines s'han aconseguit fer. Copiar la issue del .md i no del preview:

- [ ] El projecte funciona i mostra el catàleg de llibres a `/catalog/list_all`.
- [ ] El fitxer **docker-compose.yml** està al repositori amb les dades de la BD i l'executable de l'activitat (seguir desplegament.md).
- [ ] El model `Llibre` existeix i les migracions estan aplicades i pujades al Github.
- [ ] La branca `mvt_Aav1` és a GitHub i s'ha fusionat a la branca main.
- [ ] El fitxer de l'activitat conté les respostes a les preguntes.
- [ ] El `requirements.txt` inclou totes les dependències.

---

## Part 1 — Preparació de l'entorn (NO AVALUABLE)

### 1.1 Crear el repositori a GitHub

1. Ves a GitHub i crea un repositori **privat** nou anomenat `djangoMVT_sigles(CognomCognomNom)`.  
Exemple: el nom del meu repositori (Roger  Sobrino Gil) seria **djangoMVT_SGR**
2. Afegir de Col·laborador a **rsobrinog** i **joriolroca**.

### 1.2 Clonar i preparar el directori

Crear una carpeta de nom **backend** i ubicar-se a aquesta carpeta amb la terminal de VSCode. Clonar el repositori amb les següents comandes:

```bash
git clone url-del-repositori-creat
# Ubicar-se dintre del projecte
cd nom_repositori
```

### 1.3 Crear l'entorn virtual

```bash
python3 -m venv venv_django # Linux. Windows cal canviar python3 per py3 o py
source venv_django/bin/activate    # Linux/Mac
venv_django\Scripts\Activate.ps1     # Windows
```

Verifiqueu que esteu dins l'entorn virtual: la terminal ha de mostrar `(venv_django)` o semblant (depenent del nom que li hageu posat al venv).

### 1.4 Crear branca en git i instal·lar les dependències

Crear una branca de git (segons activitat) per gestionar les versions de l'activitat.
```bash
git branch mvt_Aav1
```
Abans de crear el projecte, situa't a la branca creada 

```bash
git switch mvt_Aav1
```

Instal·lació de les dependències i creació del fitxer requirements.txt (havent verificat que estàs treballant amb l'entorn virtual actiu `(venv_django)`)

```bash
pip install Django==5.1
pip install psycopg2-binary
pip freeze > requirements.txt #Es crea el fitxer requirements.txt amb la versió de les llibreries instal·lades
```

### 1.5 Crear el .gitignore

Crear el fitxer `.gitignore` a l'arrel del repositori:

```
venv_django/
__pycache__/
*.pyc
.env
db.sqlite3
*.log
```

---

## Part 2 — Base de dades amb Docker (NO AVALUABLE)

### 2.1 Crear el docker-compose.yml

Dintre de la carpeta del repositori crear el fitxer **docker-compose.yml** amb el següent contingut:

```yaml
services:
 db:
   image: postgres:13
   container_name: db_django
   environment:
     - POSTGRES_DB=biblioteca_db
     - POSTGRES_PASSWORD=biblioteca_pass
     - POSTGRES_USER=biblioteca_user
   ports:
     - "5432:5432"
   volumes:
     - local_pgdata:/var/lib/postgresql/data
 pgadmin:
   image: dpage/pgadmin4
   container_name: pg_django
   ports:
     - "80:80"
   environment:
     PGADMIN_DEFAULT_EMAIL: admin@django.com
     PGADMIN_DEFAULT_PASSWORD: admin
   volumes:
     - pgadmin-data:/var/lib/pgadmin
volumes:
 local_pgdata:
 pgadmin-data:
```
> Vigileu al copiar el contingut ja que es pot copiar en un format incorrecte i que la indentació sigui diferent.

Per utilitzar docker(https://docs.docker.com/) al teu PC, visita la pàgina web i busca com instal·lar **docker-desktop** per windows o **docker engine** per Linux.

### 2.2 Engegar el contenidor

Un cop instal·lat i creat el fitxer **docker-compose.yml** ja es pot engegar el contenidor des de la terminal.

**RECOMANACIÓ** Si feu servir windows, la terminal **git bash** us pot ajudar a evitar mals de cap amb git i python.

Amb aquesta comanda aixequem els serveis del **yml**.

```bash
docker compose up -d #windows
sudo docker compose up -d #linux
```

Verifiqueu que el contenidor funciona:

```bash
docker ps #windows
sudo docker ps #linux
```

---

## [RA2] Part 3 — Crear el projecte Django

### 3.1 Crear el projecte Biblioteca

Per crear un projecte de Django cal utilitzar **django-admin** dintre de l'entorn virtual creat i després d'instal·lar totes les dependències abans indicades:

```bash
django-admin startproject biblioteca
```

### 3.2 Configurar settings.py

Modifiqueu la secció `DATABASES`:

En aquesta configuració es vincula el projecte de Django amb la Base de dades de PostgreSQL. La configuració depèn de les dades posades al Docker.

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'biblioteca_db',
        'USER': 'biblioteca_user',
        'PASSWORD': 'biblioteca_pass',
        'HOST': '127.0.0.1',
        'PORT': '5432',
    }
}
```

### 3.3 Verificar la connexió

```bash
python3 manage.py migrate
```
Amb aquesta comanda es vol crear les migracions de les taules que venen creades per defecte en un projecte de Django, per tant, si tot està correcte, ha de mostrar les migracions aplicades sense errors.

### 3.4 Crear l'aplicació

En aquest apartat es mostra com crear la primera aplicació del projecte i com registrar-la a settings per a que Django la detecti al executar el projecte.

```bash
python3 manage.py startapp catalog
```

Registrar l'aplicació a `settings.py`:

```python
INSTALLED_APPS = [
    ...
    'catalog.apps.CatalogConfig', # també es pot posar només 'catalog',
]
```

Si executeu la comanda indicada a l'apartat 3.7 us ha de mostrar, a l'explorador, una pàgina genèrica de Django amb un cohet de color verd. Això indica que el projecte funciona correctament.

### 3.5 Primera vista i URL

**catalog/views.py:**

Anar al fitxer **views.py** de l'aplicació **catalog** i crear el mètode per enviar un 'context' a la plantilla (html). Per aquesta part i tot el codi es **RECOMANA** no usar copy+paste. S'ha d'intentar entender el que s'escriu.

```python
from django.shortcuts import render

def list(request):
    context={
        'book1':{
            'id':1,
            'title':'The Great Gatsby',
            'year':1925,
            'author':'F. Scott Fitzgerald',
            'genre':'Novel',
            'isbn':'978-0743273565',
            'is_available':True,
        },
        'book2':{
            'id':2,
            'title':'1984',
            'year':1949,
            'author':'George Orwell',
            'genre':'Dystopian',
            'isbn':'978-0451524935',
            'is_available':True,
        },
    }
    books = {'books':context}
    return render(request,'list_catalog.html', books)
```

En aquesta part s'està generant una resposta (books) hardcoded amb valors inventats en un diccionari i se li està enviant a la plantilla (html) de nom **list_catalog.html**.  
**Això no és recomanable**, ja que s'està generant una resposta sense utilitzar la base de dades. Tot i així, ens serveix ARA per comprendre com funciona el mètode i com s'envia un 'context' (dades) a la plantilla.

**Crear catalog/urls.py:**

Crear l'arxiu **urls.py** dintre de l'aplicació **catalog** i afegir la trucada al mètode creat a **views.py**.

```python
from django.urls import path
from . import views

urlpatterns = [
    path('list_all', views.list, name='list_all'),
]
```

**biblioteca/urls.py:**

Afegir el path per incloure les urls de l'aplicació catalog. En aquest punt, Django és capaç de reconèixer les diferents aplicacions que té el projecte i gestionar les urls de cada una. 

Com a informació extra (i que no farem servir), s'utilitza l'admin per gestionar els models de l'aplicació. No és recomanable utilitzar l'admin en aplicacions de producció, ja que no és una eina professional per gestionar els models.

```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('catalog/', include('catalog.urls')),
]
```

### 3.6 Crear la plantilla

Crear la carpeta `catalog/templates/` i el fitxer `list_catalog.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <h1>Catàleg de llibres</h1>
    <ul>
        {% for k,v in books.items %}
        <li>ID: {{ k }}</li>
        <li>Títol: {{ v.title }}</li>
        <li>Any: {{ v.year }}</li>
        <li>Autor: {{ v.author }}</li>
        <li>Gènere: {{ v.genre }}</li>
        <li>ISBN: {{ v.isbn }}</li>
        <li>Disponible: {{ v.is_available }}</li>
        <br>
        {% endfor %}
    </ul>
</body>
</html>
```

**En resum**, El fitxer urls.py del projecte principal, s'encarrega de gestionar les urls de les diferents aplicacions que té el projecte, i es l'encarregat de connectar les urls de les diferents aplicacions amb les vistes de cada aplicació.


### 3.7 Executar el servidor

```bash
python manage.py runserver
```

Aneu a `http://127.0.0.1:8000/catalog/list_all` i verifiqueu que es veu el catàleg de llibres.

> Ara que el projecte té URLs pròpies, a `http://127.0.0.1:8000/` ja no surt el cohet verd sinó una pàgina d'error 404 que mostra la llista de URLs disponibles. És normal.

---

## Part 4 — Git: primer commit i branca

Aquestes comandes son orientatives, poden ser diferents depenent de com hagueu anat gestionant l'activitat.

```bash
# Mirar l'estat dels fitxers sense rastrejar per git
git status # Us han de sortir els fitxers modificats i/o creats en vermell

# Afegir els fitxers. Es mostren exemples varis
git add requirements.txt docker-compose.yml .gitignore
git add biblioteca/ catalog/ manage.py

# Mirar el canvi d'estat dels fitxers sense rastrejar. Ara estan preparats (de color verd)
git status 

# Primer commit
git commit -m "escriviu missatge personalitzat..."

# Pujar la branca a GitHub
git push
git push --set-upstream origin mvt_Aav1 # Aquesta comanda només s'utilitza en el primer commit d'una branca nova
```

---

## Part 5 — Ús de la IA (obligatori)

### Tasca per a la IA

Demana a la IA (Claude, ChatGPT o similar) el següent:

> "Genera un model Django de nom `Llibre` per a un llibre d'una biblioteca. Ha de tenir: títol, autor, any de publicació, ISBN (únic), gènere (amb opcions: ficció, no ficció, tècnic, infantil) i disponible (booleà). Afegeix el mètode __str__."

Copia el codi generat al fitxer `catalog/models.py`.

### Preguntes de reflexió (contestar aqui mateix)

1. Quin tipus de camp ha usat la IA per a `any_publicacio`? Per què creus que és el millor o si n'hi ha un de millor?
2. Quin valor per defecte ha posat la IA al camp `disponible`? Té sentit per a una biblioteca?
3. Com hauries de modificar el codi per afegir un camp `data_addicio` que es posi automàticament quan s'afegeix un llibre?
4. Executa `makemigrations` i `migrate`. Quin SQL s'ha executat? (Pista: mira la carpeta `migrations/`)

> Enllaços que es recomana cosultar: [models ](https://docs.djangoproject.com/en/6.1/topics/db/models/#field-types) i [camps/Fields](https://docs.djangoproject.com/en/6.1/ref/models/fields/#module-django.db.models.fields)

### Aplicar les migracions del model

```bash
python manage.py makemigrations
python manage.py migrate
```
---

> **[OPCIONAL]**:**Cal que el projecte funcioni a qualsevol ordinador** Un cop teniu el projecte en marxa, podeu empaquetar-lo amb Docker per compartir-lo sense que l'altra persona hagi d'instal·lar Python, crear entorns virtuals ni configurar PostgreSQL. → [Desplegament amb Docker — Portabilitat del projecte](desplegament.md)

---


## Coneixements adquirits i que caldrà verificar en alguna Prova d'assoliment

Al finalitzar l'activitat, l'alumne hauria de saber:
- Crear un projecte Django
- Gestionar les dependències
- Crear una base de dades
- Fer migracions
- Treballar amb models Django
- Treballar amb vistes Django
- Treballar amb urls Django
- Treballar amb plantilles Django
- Entendre el circuit de connexió entre les urls i les vistes.

---

> **Autoria:** activitat elaborada pel professorat del mòdul. La versió actual s'ha revisat i ampliat amb l'ajuda d'eines d'IA generativa, a partir de les indicacions i la revisió del professor. El contingut final l'ha validat el professorat.
