# Django MVT

## Índex

1. [Introducció a Django i el patró MVT](#1-introducció-a-django-i-el-patró-mvt)
2. [Entorn de treball](#2-entorn-de-treball)
3. [Git — treball amb branques](#3-git--treball-amb-branques)
4. [Estructura del projecte](#4-estructura-del-projecte)
5. [Configuració — settings.py](#5-configuració--settingspy)
6. [Gestió d'aplicacions](#6-gestió-daplicacions)
7. [Enrutament — urls.py](#7-enrutament--urlspy)
8. [Vistes — views.py](#8-vistes--viewspy)
9. [Plantilles — Templates](#9-plantilles--templates)
10. [Models](#10-models)
11. [Capa de serveis i repositori](#11-capa-de-serveis-i-repositori)
12. [Formularis — forms.py](#12-formularis--formspy)
13. [CRUD complet](#13-crud-complet)
14. [Excepcions i gestió d'errors](#14-excepcions-i-gestió-derrors)
15. [Allotjament de la base de dades (Neon + Oracle Cloud)](#15-allotjament-de-la-base-de-dades)
16. [Sessions i manteniment d'estat](#16-sessions-i-manteniment-destat)
17. [Autenticació completa: login, logout i protecció de vistes](#17-autenticació-completa-login-logout-i-protecció-de-vistes)
18. [Sintaxi bàsica de Python](#18-sintaxi-bàsica-de-python) → [`python_basics.md`](python_basics.md)
19. [Proves i depuració del codi](#19-proves-i-depuració-del-codi)

---

## 1. Introducció a Django i el patró MVT

### Què és Django?

Django és un **framework web de Python** que permet crear aplicacions web completes de forma ràpida i segura. Segueix el principi **"batteries included"**: porta integrat tot el que cal per fer una web (autenticació, ORM, formularis, panel d'administració...).

> **Diferència amb Java:** A Java usàveu classes i mètodes separats amb molt de codi boilerplate. Django redueix dràsticament aquest codi gràcies a les convencions del framework.

### El patró MVT

Django segueix el patró **MVT (Model · View · Template)**. És similar al MVC que potser heu vist a Java, però amb nomenclatura diferent:

| Concepte MVT | Fitxer Django | Equivalent Java MVC |
|---|---|---|
| **Model** | `models.py` | Entity / DAO |
| **View** (Vista) | `views.py` | Controller |
| **Template** (Plantilla) | `.html` a `/templates` | JSP / Thymeleaf |

**Flux d'una petició Django:**

<img src="./img/mvt_django.png"></img>

## Flux complet pas a pas

![Diagrama MVC clàssic](img/flux_complet_pas_a_pas.png)


## Com Django implementa MVC → MVT

Django segueix el patró MVC però amb noms propis. Ho anomena **MVT** (Model–View–Template):

| MVC clàssic | Django MVT | Fitxer típic | Ús |
|---|---|---|---|
| **Model** | **Model** | `models.py` | Defineix les dades: cada classe és una taula i cada atribut, un camp. Inclou les relacions (`ForeignKey`, `ManyToManyField`) i les restriccions dels camps (`max_length`, `unique`…). No fa consultes: els mètodes del model només fan servir els camps del mateix objecte (`__str__`, `get_<camp>_display`). Les consultes van a `repository.py`. |
| **View** | **Template** | `templates/*.html` | Decideix *com* es mostren les dades. Rep les dades de la vista i, amb `{{ }}` i `{% %}`, Django en genera l'HTML **al servidor**. No hi ha lògica de negoci. |
| **Controller** | **View** | `views.py` | Rep la petició HTTP, llegeix els paràmetres i els formularis, crida el mètode del *service* que toca i retorna la resposta (`render`, `redirect`). Ha de ser curta. |
| — | **URL** | `urls.py` | Associa cada URL amb la vista (views.py) que l'ha d'atendre. |
| **Service** |  **Service** | `services.py` | Lògica de negoci: càlculs, regles i validacions que impliquen diverses dades. Llança excepcions de negoci si alguna cosa no es compleix. El *service* no sap com es consulten les dades. |
| **Repository** | **Repository** | `repository.py` | Accés a dades: **NOMÉS** consultes ORM (`objects.filter(...)`, `get(...)`). |

> **Services i repository no formen part del patró MVT ni MVC.** Django no els crea ni els exigeix: és una convenció que fem servir al curs (vegeu §11) perquè les vistes no creixin. El flux és `views.py` → `services.py` → `repository.py` → `models.py`.

> **Per a que el canvi de nom?** Django anomena "View" al que en MVC seria el Controller perquè, des del punt de vista de Django, la View decideix *quines dades* mostrar (responsabilitat del Controller en MVC pur). El Template s'ocupa de *com* mostrar-les (responsabilitat de la View en MVC pur).

---

## 2. Entorn de treball

### Versió de Python recomanada per al curs 26-27

> **Recomanació:** Usar **Python 3.12** amb **Django 5.1**.  
> Python 3.10 entra en fi de vida l'octubre del 2026 i ja no és la versió recomanada.  
> Python 3.12 és una versió estable amb suport fins al 2028, totalment compatible amb `psycopg2-binary` i Django 5.x.

### Creació de l'entorn virtual

#### Linux / Mac

```bash
# Crear l'entorn virtual amb Python 3.12
python3.12 -m venv venv

# Activar l'entorn virtual
source venv/bin/activate
```

#### Windows

A Windows no existeix la comanda `python3.12`. L'instal·lador de python.org crea la comanda `python` (si es marca "Add to PATH") i el **Python Launcher** `py`, que permet triar la versió.

Si ja teniu instal·lada una altra versió (per exemple, la 3.15), podeu instal·lar la 3.12 al costat: cada versió va a la seva carpeta i poden conviure sense problemes.

1. Descarregueu l'instal·lador de **Python 3.12** de python.org (*Windows installer (64-bit)*).
2. En instal·lar-lo, **no** marqueu "Add python.exe to PATH" si ja teniu una altra versió: així `python` continua apuntant a la que ja teníeu. Deixeu marcada l'opció del *py launcher*.
3. Comproveu les versions instal·lades i creeu l'entorn amb la 3.12:

```powershell
# Veure les versions de Python instal·lades
py --list

# Crear l'entorn virtual amb Python 3.12
py -3.12 -m venv venv

# Activar l'entorn virtual
venv\Scripts\activate

# Comprovar que l'entorn fa servir la 3.12
python --version
```

Un cop activat l'entorn, `python` i `pip` ja són els de la 3.12, i la resta de comandes del curs són iguals que a Linux.

| Situació | Què passa | Com evitar-ho |
|---|---|---|
| Fer servir `python` o `pip` sense activar el `venv` | Es fa servir l'altra versió i les llibreries s'hi instal·len | Activar sempre el `venv` abans: el terminal mostra `(venv)` al davant |
| Executar `py` sense indicar la versió | S'obre la versió més nova | Crear el `venv` sempre amb `py -3.12` |
| L'editor (VS Code) agafa una altra versió | El projecte no troba les llibreries | Triar l'intèrpret `.\venv\Scripts\python.exe` ("Python: Select Interpreter") |
| PowerShell no deixa executar `activate` | Error de política d'execució de scripts | Executar un cop `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`, o activar-lo des del `cmd` |

> **Diferència amb Java:** A Java s'usen eines com Maven o Gradle per gestionar dependències. A Python s'usa `pip` amb un entorn virtual (`venv`) per aïllar les llibreries de cada projecte.

### requirements.txt

El fitxer `requirements.txt` conté totes les dependències del projecte, com el `pom.xml` de Maven:

```text
Django==5.1
psycopg2-binary==2.9.9
djangorestframework==3.15.2
python-dotenv==1.2.4
```

**Instal·lar totes les dependències d'una vegada:**

```bash
pip install -r requirements.txt
```

**Generar el requirements.txt de les llibreries instal·lades:**

```bash
pip freeze > requirements.txt
```

### Instal·lació manual de les dependències

```bash
pip install django==5.1
pip install psycopg2-binary
pip install python-dotenv
```

### Docker per a PostgreSQL en local

Per treballar amb PostgreSQL en local s'usa Docker. Crear un fitxer `docker-compose.yml` a l'arrel del projecte:

```yaml
version: '3.8'
services:
  db:
    image: postgres:15
    environment:
      POSTGRES_DB: nom_base_dades
      POSTGRES_USER: usuari
      POSTGRES_PASSWORD: contrasenya
    ports:
      - "5432:5432"
```

Engegar el contenidor:

```bash
docker compose up -d
```

---

## 3. Git — treball amb branques

> **Important:** Tot el treball amb Git es fa des del terminal. No s'usen eines gràfiques.

### Conceptes bàsics

Git és un sistema de control de versions que permet:
- Guardar l'historial de canvis del codi.
- Treballar en paral·lel amb **branques** sense afectar el codi principal.
- Col·laborar amb altres persones.

> **Analogia Java:** Git és com tenir un historial complet de cada versió de la vostra aplicació. Si trencau alguna cosa, podeu tornar enrere.

### Configuració inicial (una sola vegada)

```bash
git config --global user.name "El vostre nom"
git config --global user.email "el_vostre@email.com"
```

### Flux de treball habitual

```bash
# 1. Inicialitzar un repositori nou
git init

# 2. Veure l'estat actual dels fitxers
git status

# 3. Afegir fitxers al staging area (preparat per guardar)
git add nom_fitxer.py
git add .   # Afegir tots els fitxers modificats

# 4. Guardar els canvis amb un missatge descriptiu
git commit -m "Afegit model de producte i migracions"

# 5. Pujar els canvis al repositori remot (GitHub)
git push origin nom-branca
```

### Treball amb branques

Les branques permeten treballar en funcionalitats noves sense tocar el codi estable (`main`):

```bash
# Crear una branca nova i canviar-hi
git checkout -b feature/login

# Veure totes les branques
git branch

# Canviar a una branca existent
git checkout main

# Fusionar una branca amb main (des de main)
git merge feature/login

# Pujar una branca nova al remot
git push -u origin feature/login
```

**Convenció de noms de branques:**

| Tipus | Exemple |
|---|---|
| Funcionalitat nova | `feature/nom-funcionalitat` |
| Correcció d'error | `fix/descripcio-error` |
| Activitat de classe | `act/ACT01-entorn` |

### .gitignore

Crear un fitxer `.gitignore` a l'arrel del projecte per no pujar fitxers innecessaris:

```
venv/
__pycache__/
*.pyc
.env
db.sqlite3
*.log
```

---

## 4. Estructura del projecte

Quan es crea un projecte Django s'usa la comanda:

```bash
django-admin startproject nom_projecte .
```

> El punt `.` al final crea el projecte al directori actual sense crear una subcarpeta extra.

Estructura resultant:

```
nom_projecte/
├── nom_projecte/
│   ├── __init__.py
│   ├── settings.py      ← Configuració global
│   ├── urls.py          ← Enrutament principal
│   ├── asgi.py
│   └── wsgi.py
├── manage.py            ← Eina de gestió del projecte
├── requirements.txt
├── docker-compose.yml
└── .gitignore
```

**Comandes principals de `manage.py`:**

```bash
python manage.py runserver          # Executa el servidor (port 8000)
python manage.py runserver 8080     # Executa al port 8080
python manage.py startapp nom_app   # Crea una nova aplicació
python manage.py makemigrations     # Genera les migracions
python manage.py migrate            # Aplica les migracions a la BD
python manage.py createsuperuser    # Crea un usuari administrador
```


## 5. Configuració — settings.py

El fitxer `settings.py` és la configuració global del projecte. Els apartats més importants:

### INSTALLED_APPS

Cada aplicació creada s'ha d'afegir aquí:

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'app1.apps.App1Config',    # ← La nostra aplicació
]
```

### DATABASES

Configuració de la connexió a PostgreSQL (Docker local):

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'nom_base_dades',
        'USER': 'usuari',
        'PASSWORD': 'contrasenya',
        'HOST': '127.0.0.1',
        'PORT': '5432',
    }
}
```

### TEMPLATES

Per detectar les carpetes `templates` de cada aplicació:

```python
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [BASE_DIR / 'templates'],
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
            ],
        },
    },
]
```

### Variables sensibles amb variables d'entorn

Les credencials no s'han de pujar mai a Git. Es guarden en un fitxer `.env` a l'arrel del projecte (que és al `.gitignore`) i `settings.py` les llegeix com a variables d'entorn.

#### El fitxer `.env`

```
# .env
DJANGO_SECRET_KEY=una-clau-llarga-i-aleatoria
DEBUG=True
DB_NAME=nom_bd
DB_USER=usuari
DB_PASSWORD=contrasenya
DB_HOST=127.0.0.1
DB_PORT=5432
```
**Format**: una variable per línia, `NOM=valor`, sense espais al voltant de l'`=` i sense cometes.

**Per a què serveix la secret key:** Django la fa servir per signar dades: cookies de sessió, tokens CSRF, enllaços de restabliment de contrasenya, etc. Per això:
- **En desenvolupament** el valor no importa.
- **En producció** ha de ser llarga, aleatòria i secreta. Qui la conegui pot falsificar sessions.
- **Si la canvies**, les sessions i els tokens que ja existien deixen de ser vàlids i els usuaris han de tornar a iniciar sessió. A la base de dades no es perd res.


#### Carregar el `.env` amb python-dotenv

`os.environ` només conté les variables d'entorn del sistema: **Python no llegeix el fitxer `.env` automàticament**. Per això s'usa la llibreria `python-dotenv`, que llegeix el `.env` i afegeix les seves variables a `os.environ`.

Instal·lació (i afegir-la al `requirements.txt`):

```bash
pip install python-dotenv
```

A l'inici de `settings.py` es crida `load_dotenv()` **abans** de llegir cap variable:

```python
# settings.py
import os
from pathlib import Path
from dotenv import load_dotenv

BASE_DIR = Path(__file__).resolve().parent.parent

load_dotenv(BASE_DIR / '.env')  # Llegeix el .env de l'arrel del projecte i en posa les variables a os.environ

SECRET_KEY = os.environ.get('DJANGO_SECRET_KEY', 'clau-per-defecte-dev') # Agafa la clau secreta de la variable d'entorn DJANGO_SECRET_KEY. Si no la troba agafa els valor per defecte que és literalment 'clau-per-defecte-dev'.
DEBUG = os.environ.get('DEBUG', 'True') == 'True'

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': os.environ.get('DB_NAME', 'nom_bd'),
        'USER': os.environ.get('DB_USER', 'usuari'),
        'PASSWORD': os.environ.get('DB_PASSWORD', 'contrasenya'),
        'HOST': os.environ.get('DB_HOST', '127.0.0.1'),
        'PORT': os.environ.get('DB_PORT', '5432'),
    }
}
```

**A tenir en compte:**

- `load_dotenv()` **no sobreescriu** les variables que ja existeixen al sistema. Així, en producció (servidor, Docker...) les variables es poden definir directament a l'entorn i tenen prioritat sobre el `.env`.
- Totes les variables es llegeixen com a **text**. Per això `DEBUG` es compara amb `'True'`: si no, `os.environ.get('DEBUG')` retornaria la cadena `'False'`, que Python considera certa.
- Els valors per defecte (el segon argument de `os.environ.get`) queden escrits al codi i, per tant, a Git. Només serveixen per a desenvolupament. Si es vol que el projecte no arrenqui sense la clau, s'usa `os.environ['DJANGO_SECRET_KEY']`, que dona error si la variable no existeix.
- És habitual pujar a Git un fitxer `.env.example` amb els noms de les variables però sense valors reals, perquè la resta de l'equip sàpiga quines ha de definir.

---

## 6. Gestió d'aplicacions

Crear una aplicació dins del projecte:

```bash
python manage.py startapp nom_app
```

Estructura d'una aplicació:

```
nom_app/
├── migrations/          ← Historial de canvis a la BD
├── templates/           ← Plantilles HTML (cal crear-la)
├── __init__.py
├── admin.py
├── apps.py
├── forms.py             ← Formularis (cal crear-lo)
├── models.py            ← Definició de les taules
├── services.py          ← Lògica de negoci (cal crear-lo)
├── repository.py        ← Accés a dades (cal crear-lo)
├── tests.py
├── urls.py              ← Rutes de l'app (cal crear-lo)
└── views.py             ← Controladors
```

**Registrar l'aplicació a `settings.py`** (obligatori):

```python
INSTALLED_APPS = [
    ...
    'nom_app.apps.NomAppConfig',
]
```
---

## 7. Enrutament — urls.py

### urls.py del projecte

El fitxer `urls.py` del projecte és el punt d'entrada de totes les peticions. Redirigeix cap a les URLs de cada aplicació:

```python
# nom_projecte/urls.py
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('nom_app.urls')),          # Ruta base
    path('productes/', include('productes.urls')),  # Altra app
]
```

### urls.py de l'aplicació

Cada aplicació té el seu propi `urls.py` amb els camins específics:

```python
# nom_app/urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('', views.inici, name='inici'),
    path('usuaris/', views.llista_usuaris, name='llista_usuaris'),
    path('usuari/<int:pk>/', views.detall_usuari, name='detall_usuari'),
    path('usuari/<int:pk>/editar/', views.editar_usuari, name='editar_usuari'),
    path('usuari/<int:pk>/eliminar/', views.eliminar_usuari, name='eliminar_usuari'),
    path('usuari/nou/', views.crear_usuari, name='crear_usuari'),
]
```

**Paràmetres a les URLs:**

| Sintaxi | Descripció | Exemple |
|---|---|---|
| `<int:pk>` | Enter (id) | `/usuari/5/` |
| `<str:nom>` | Cadena de text | `/categoria/electronics/` |
| `<slug:slug>` | Text amb guions | `/article/mon-article/` |

> **Per què `name`?** El paràmetre `name` permet referenciar la URL des de les plantilles sense escriure el camí sencer. Si canvieu la URL, les plantilles no s'han de tocar.

---

## 8. Vistes — views.py

Les vistes reben la petició HTTP i retornen una resposta. Actuen com a controladors.

### Vista bàsica

```python
# nom_app/views.py
from django.shortcuts import render

def inici(request):
    context = {'missatge': 'Benvingut!'}
    return render(request, 'inici.html', context)
```

### Mètodes HTTP

```python
def crear_usuari(request):
    if request.method == 'POST':
        # Processar les dades enviades pel formulari
        nom = request.POST.get('nom')
        ...
    else:
        # Mostrar el formulari buit (GET)
        return render(request, 'formulari.html', {})
```

#### Llegir les dades del formulari: `request.POST.get('nom')`

- **`request`**: la petició HTTP que Django passa a la vista. Porta tot el que ha enviat el navegador.
- **`request.POST`**: les dades d'un formulari enviat per POST (`<form method="POST">`). Es comporta com un diccionari: cada clau és el `name` d'un camp del formulari i el valor és el que ha escrit l'usuari.
- **`.get('nom')`**: llegeix el valor del camp `nom`, igual que el `get` d'un diccionari de Python:
  - Si el camp existeix, retorna el text escrit (per exemple, `'Marta'`).
  - Si no existeix, retorna `None` i no dona error. En canvi, `request.POST['nom']` llança `MultiValueDictKeyError`.
  - Es pot posar un valor per defecte: `request.POST.get('nom', '')`.

La clau ha de coincidir amb l'atribut `name` del camp HTML:

```html
<form method="POST">
    {% csrf_token %}
    <input type="text" name="nom">
    <button type="submit">Enviar</button>
</form>
```

Si l'usuari escriu "Marta" i envia el formulari, a la vista `request.POST.get('nom')` val `'Marta'`.

> **Atenció:**
> - **`request.POST` no és el formulari, sinó les dades enviades.** Django rep les parelles clau-valor del navegador i les guarda en un objecte semblant a un diccionari (de tipus `QueryDict`). No té res a veure amb un formulari de Django (`forms.Form`), que és una classe que es defineix a `forms.py` (§12).
> - **La clau és l'atribut `name` del camp HTML**, no el text de l'etiqueta ni l'`id`. `<input name="nom">` envia `nom=Marta`. Si el camp fos `<input name="nom_usuari">`, s'hauria de llegir amb `request.POST.get('nom_usuari')`.

**`request.POST` vs. `request.GET`:**

| | Llegeix | Exemple |
|---|---|---|
| `request.POST` | Dades d'un formulari amb `method="POST"` (van dins del cos de la petició) | Crear o modificar un registre |
| `request.GET` | Dades d'un formulari amb `method="GET"` o paràmetres de la URL | `/cerca/?q=django` → `request.GET.get('q')` val `'django'` |

> Si el formulari s'envia per GET però la vista llegeix `request.POST`, el valor sempre surt buit.

**Quan s'ha de fer servir GET i quan POST?**

| | GET | POST |
|---|---|---|
| Què fa | **Llegeix** dades (cercar, filtrar, ordenar) | **Canvia** dades a la BD (crear, modificar, eliminar) |
| On van les dades | A la URL: `/llibres/?q=django&estat=prestat` | Dins del cos de la petició, no es veuen a la URL |
| `{% csrf_token %}` | No cal | Obligatori |
| Es pot desar als preferits o compartir? | Sí: la URL ja porta la cerca | No |
| Què passa si es recarrega la pàgina (F5) | Es repeteix la cerca, sense cap problema | El navegador avisa que reenviarà les dades: es podria crear el registre dues vegades |

> **Regla:** si el formulari només consulta, GET; si canvia dades, POST. Una cerca és el cas típic de GET (per exemple, Google fa `google.com/search?q=...`).

> Llegir els camps un per un amb `request.POST.get(...)` és la manera manual. Al curs normalment es fan servir els formularis de Django (§12): `form = UsuariForm(request.POST)`, `form.is_valid()` i `form.cleaned_data['nom']`, que ja retornen les dades validades.

### Redirecció

```python
from django.shortcuts import render, redirect

def crear_usuari(request):
    if request.method == 'POST':
        ...
        return redirect('llista_usuaris')   # Redirigeix per name de url
    return render(request, 'formulari.html', {})
```

#### Per què `redirect` fa servir el `name` de la URL i no el path de la url?

`'llista_usuaris'` no és el path, sinó el `name` que s'ha posat a la ruta a `urls.py` (§7):

```python
# nom_app/urls.py
path('usuaris/', views.llista_usuaris, name='llista_usuaris'),
```

Quan es crida `redirect('llista_usuaris')`, Django busca a `urlpatterns` la ruta amb aquest `name`, en construeix el camí (`/usuaris/`) i respon al navegador perquè hi vagi.

També funcionaria `redirect('/usuaris/')`, però no es fa així perquè:

- **El camí només s'escriu en un lloc.** Si demà la ruta passa de `usuaris/` a `alumnes/`, només es canvia a `urls.py`. Totes les vistes que fan `redirect('llista_usuaris')` i totes les plantilles que fan `{% url 'llista_usuaris' %}` continuen funcionant. Amb el camí escrit a mà, caldria buscar-lo i canviar-lo a tot arreu.
- **No cal saber el prefix de l'app.** Si l'app s'inclou al projecte amb `path('gestio/', include('nom_app.urls'))`, el camí real passa a ser `/gestio/usuaris/`. El `name` ja el té en compte; un camí escrit a mà s'hauria de corregir.
- **Els errors es veuen de seguida.** Si el `name` no existeix, Django dona l'error `NoReverseMatch` i se sap què falla. Amb un camí mal escrit, l'usuari arriba a un 404 i l'error pot passar desapercebut.

Si la ruta té paràmetres, es passen després del `name`:

```python
return redirect('detall_usuari', pk=usuari.id)   # → /usuari/5/
```

> És el mateix mecanisme que `{% url 'llista_usuaris' %}` a les plantilles (§9): sempre es fa referència a la URL pel seu `name`, mai pel camí.

---

## 9. Plantilles — Templates

### Estructura de carpetes

```
nom_app/
└── templates/
    └── nom_app/
        ├── base.html          ← Plantilla base del projecte
        ├── inici.html
        ├── llista_usuaris.html
        └── detall_usuari.html
```

### Tags de Django

Django té dos tipus de tags per treballar des de les plantilles:

| Tag | Ús |
|---|---|
| `{% %}` | Lògica: condicionals, bucles, blocs |
| `{{ }}` | Mostrar valors de variables |

**Exemples de tags:**

```html
<!-- Variable -->
<p>{{ usuari.nom }}</p>

<!-- Condicional -->
{% if usuari.rol == 'teacher' %}
    <p>Ets professor</p>
{% elif usuari.rol == 'student' %}
    <p>Ets alumne</p>
{% else %}
    <p>Rol desconegut</p>
{% endif %}

<!-- Bucle -->
{% for producte in productes %}
    <li>{{ producte.nom }} — {{ producte.preu }}€</li>
{% empty %}
    <li>No hi ha productes</li>
{% endfor %}
```
Font: [for](https://docs.djangoproject.com/en/6.1/ref/templates/builtins/#for), [if](https://docs.djangoproject.com/en/6.1/ref/templates/builtins/#if)


**Filtres (helpers):** (Informatiu: No es preguntarà)

```html
{{ text|upper }}                    <!-- Majúscules -->
{{ data|date:"d/m/Y" }}            <!-- Format de data -->
{{ preu|floatformat:2 }}           <!-- 2 decimals -->
{{ llista|length }}                 <!-- Longitud -->
{{ text|truncatechars:50 }}        <!-- Tallar text -->
```

### Herència de plantilles (extends)

La plantilla **base** defineix l'estructura HTML comuna:

```html
<!-- templates/nom_app/base.html -->
<!DOCTYPE html>
<html lang="ca">
<head>
    <meta charset="UTF-8">
    <title>{% block title %}El meu projecte{% endblock %}</title>
</head>
<body>
    <nav>
        <a href="{% url 'inici' %}">Inici</a>
        <a href="{% url 'llista_usuaris' %}">Usuaris</a>
    </nav>

    <main>
        {% block content %}
        {% endblock %}
    </main>

    <footer>
        <p>Peu de pàgina</p>
    </footer>
</body>
</html>
```

Les plantilles filles **hereten** la base i omplen els blocs:

```html
<!-- templates/nom_app/llista_usuaris.html -->
{% extends 'nom_app/base.html' %}

{% block title %}Llista d'usuaris{% endblock %}

{% block content %}
    <h1>Usuaris del sistema</h1>
    <ul>
        {% for usuari in usuaris %}
            <li>
                {{ usuari.nom }} {{ usuari.cognom }}
                <a href="{% url 'detall_usuari' usuari.id %}">Veure detall</a>
            </li>
        {% empty %}
            <li>No hi ha usuaris registrats</li>
        {% endfor %}
    </ul>
    <a href="{% url 'crear_usuari' %}">Afegir nou usuari</a>
{% endblock %}
```

### Includes

Els `{% include %}` permeten reutilitzar fragments de plantilla:

```html
<!-- Fragment reutilitzable: templates/nom_app/_navbar.html -->
<nav>
    <a href="{% url 'inici' %}">Inici</a>
    <a href="{% url 'llista_usuaris' %}">Usuaris</a>
</nav>
```

```html
<!-- Usar el fragment des d'una altra plantilla -->
{% include 'nom_app/_navbar.html' %}
```

### Incloure un formulari en una plantilla

```html
{% extends 'nom_app/base.html' %}

{% block content %}
    <h1>Nou usuari</h1>
    <form action="" method="POST">
        {% csrf_token %}
        {{ formulari.as_p }}
        <button type="submit">Guardar</button>
    </form>
{% endblock %}
```

> **`{% csrf_token %}`** és obligatori en tots els formularis POST. Django el valida per prevenir atacs CSRF.

### URLs dinàmiques a les plantilles

```html
<!-- Sense paràmetre -->
<a href="{% url 'llista_usuaris' %}">Tots els usuaris</a>

<!-- Amb paràmetre enter -->
<a href="{% url 'detall_usuari' usuari.id %}">Veure detall</a>

<!-- Amb paràmetre de text -->
<a href="{% url 'categoria' 'electronics' %}">Electronics</a>
```
---

## 10. Models

### Definició d'un model

A `models.py` es defineixen les taules de la base de dades com a classes Python:

```python
# nom_app/models.py
from django.db import models

class Usuari(models.Model):

    class Rol(models.TextChoices):
        PROFESSOR = 'professor', 'Professor'
        ALUMNE = 'alumne', 'Alumne'
        ADMIN = 'admin', 'Administrador'

    nom = models.CharField(max_length=50)
    cognom = models.CharField(max_length=50)
    email = models.EmailField(unique=True)
    edat = models.IntegerField()
    rol = models.CharField(max_length=20, choices=Rol.choices, default=Rol.ALUMNE)
    data_creacio = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return f"{self.nom} {self.cognom} ({self.rol})"
```

> **`__str__()`** és equivalent al `toString()` de Java. Defineix com es mostra un objecte quan es converteix a text (al panel d'administració, a la consola...).

> **Mostrar el text d'un camp amb `choices`:** a la base de dades es desa el valor (`'alumne'`), no el text que es mostra (`'Alumne'`). Per obtenir el text, Django crea automàticament el mètode `get_<camp>_display()` per a cada camp amb `choices`.

```python
usuari.rol                  # 'alumne'
usuari.get_rol_display()    # 'Alumne'
```

```html
<!-- A la plantilla s'escriu sense parèntesis -->
<p>Rol: {{ usuari.get_rol_display }}</p>
```

### Opcions del model: `class Meta` i `ordering`

`class Meta` va dins del model i no defineix cap camp, sinó **opcions del model**. La més habitual és `ordering`, l'**ordre per defecte** dels resultats:

```python
class Usuari(models.Model):
    nom = models.CharField(max_length=50)
    cognom = models.CharField(max_length=50)
    ...

    class Meta:
        ordering = ['cognom', 'nom']   # per cognom i, si coincideix, per nom
```

- `Usuari.objects.all()` retorna els usuaris ja ordenats, sense haver d'escriure `order_by()` a cada consulta. Aquest ordre també s'aplica als desplegables dels formularis (per exemple, un `select` d'usuaris).
- Amb un `-` davant, l'ordre és descendent: `ordering = ['-data_creacio']` (els més recents primer).
- Una consulta amb `order_by()` el pot canviar puntualment: `Usuari.objects.order_by('edat')`.

> No s'ha de confondre amb el `class Meta` d'un `ModelForm` (§12): el del model defineix opcions del model (`ordering`); el del formulari diu de quin model és el formulari i quins camps mostra (`model`, `fields`).

### Tipus de camps principals

| Camp | Equivalent Java | Descripció |
|---|---|---|
| `CharField(max_length=n)` | `String` (limitat) | Text curt |
| `TextField()` | `String` (llarg) | Text llarg |
| `IntegerField()` | `int` | Enter |
| `DecimalField(max_digits, decimal_places)` | `BigDecimal` | Decimal |
| `BooleanField()` | `boolean` | Cert/Fals |
| `DateField()` | `LocalDate` | Data |
| `DateTimeField()` | `LocalDateTime` | Data i hora |
| `EmailField()` | `String` + validació | Email |

> **FONT:** [Model Field](https://docs.djangoproject.com/en/6.1/ref/models/fields/#)

**Opcions comunes:**

```python
nom = models.CharField(max_length=50, null=False, blank=False)
descripcio = models.TextField(null=True, blank=True)
actiu = models.BooleanField(default=True)
data = models.DateTimeField(auto_now_add=True)  # Es posa automàticament en crear
actualitzat = models.DateTimeField(auto_now=True)  # S'actualitza en cada save()
```

### Valor per defecte a la base de dades: `db_default` (Informatiu: No es preguntarà)

`default`, `auto_now_add` i `auto_now` els aplica **Django** quan es desa un objecte des del codi. La base de dades no en sap res: si s'insereix una fila directament (per exemple, des del pgAdmin), cal omplir el camp a mà.

Amb `db_default` (des de Django 5.0), el valor per defecte el posa la **base de dades** (`DEFAULT` de la columna). A PostgreSQL es pot fer servir `TransactionNow()` per guardar la data i hora actuals:

```python
from django.contrib.postgres.functions import TransactionNow

class Llibre(models.Model):
    ...
    data_addicio = models.DateTimeField(db_default=TransactionNow())
```

- **S'ha de posar com a `db_default=`**, no com a primer paràmetre: `DateTimeField(TransactionNow())` no dona error, però Django ho interpreta com el `verbose_name` i el camp es queda sense valor per defecte.
- **Files que ja existeixen:** quan s'afegeix el camp a una taula amb dades, `makemigrations` no pregunta cap valor per defecte, perquè la base de dades ja omple la columna.
- **Insercions des del pgAdmin:** si no s'omple la columna, la base de dades hi posa la data i hora actuals.

> `TransactionNow()` només funciona amb PostgreSQL. Per a qualsevol base de dades hi ha `Now()` (`from django.db.models.functions import Now`), que es fa servir igual: `db_default=Now()`.

### Relacions entre models

Hi ha tres camps per relacionar models:

| Relació | Camp de Django | Exemple |
|---|---|---|
| **Molts a un** (*ManyToOne*) i **un a molts** (*OneToMany*) | `ForeignKey` | Molts productes pertanyen a una categoria |
| **Molts a molts** (*ManyToMany*) | `ManyToManyField` | Un article té moltes etiquetes i una etiqueta és a molts articles |
| **Un a un** (*OneToOne*) | `OneToOneField` | Cada usuari té un sol carnet |

**Com saber quin tipus de relació és?** Fes-te dues preguntes. Per exemple, amb productes i categories:
1. *Un producte quantes categories té?* → **una**.
2. *Una categoria quants productes té?* → **molts**.

| Respostes | Relació | Camp |
|---|---|---|
| Una i molts | Molts a un / un a molts | `ForeignKey` al model que ha respost "una" (`Producte`) |
| Molts i molts | Molts a molts | `ManyToManyField` |
| Una i una | Un a un | `OneToOneField` |

#### ForeignKey (molts a un i un a molts)

Una relació **ForeignKey** significa que molts registres d'una taula apunten a un registre d'una altra. Per exemple: molts productes pertanyen a una categoria.

**Molts a un i un a molts són la mateixa relació**, vista des de cada costat:

| Vista des de… | Nom | Què veu | A Django |
|---|---|---|---|
| El producte (el costat "molts") | **Molts a un** | **Una** categoria | El camp `ForeignKey`: `producte.categoria` |
| La categoria (el costat "un") | **Un a molts** | **Molts** productes | No s'escriu cap camp: Django crea l'accés invers, `categoria.productes.all()` |

- A Django no existeix cap camp `OneToManyField` ni `ManyToOneField`: tot es fa amb `ForeignKey`.
- La `ForeignKey` es posa **sempre** al model del costat "molts" (`Producte`), perquè és on hi ha la columna a la base de dades. Una categoria no pot guardar una llista d'ids de productes en una sola columna.

```python
class Categoria(models.Model):
    nom = models.CharField(max_length=50)

    def __str__(self):
        return self.nom

class Producte(models.Model):
    nom = models.CharField(max_length=100)
    preu = models.DecimalField(max_digits=10, decimal_places=2)
    categoria = models.ForeignKey(
        Categoria,
        on_delete=models.CASCADE,    # Si s'elimina la categoria, s'eliminen els productes
        related_name='productes'     # Nom per accedir des de Categoria
    )

    def __str__(self):
        return self.nom
```

- **A la base de dades**, la taula `producte` té una columna `categoria_id` amb l'id de la categoria. A Python, `producte.categoria` retorna l'objecte `Categoria` sencer, i `producte.categoria_id`, només el número.
- **`related_name`** és el nom per anar de la categoria als seus productes (`categoria.productes.all()`). Si no es posa, Django fa servir el nom del model en minúscula seguit de `_set`: `categoria.producte_set.all()`.
- **`on_delete` és obligatori.** Diu què passa amb els productes quan s'elimina la seva categoria.

**`on_delete` opcions:**

| Opció | Comportament | Quan es fa servir | Requisit |
|---|---|---|---|
| `CASCADE` | Elimina els registres fills | Els fills no tenen sentit sense el pare (les línies d'una comanda) | — |
| `PROTECT` | Impedeix eliminar si té fills | Dades que no han de desaparèixer mentre s'utilitzin (categories, autors) | — |
| `SET_NULL` | Posa `null` al camp | La relació és opcional (un llibre prestat a algú, o a ningú) | Cal `null=True` |
| `SET_DEFAULT` | Posa el valor per defecte | Hi ha un valor "comodí" (una categoria "Sense categoria") | Cal `default=` |

Cada `ForeignKey` té el seu `on_delete`. Si un model té dues relacions, cadascuna pot tenir una opció diferent.

**Consultes amb ForeignKey:**

```python
# Tots els productes d'una categoria
categoria = Categoria.objects.get(id=1)
productes = categoria.productes.all()   # Usa el related_name

# La categoria d'un producte
producte = Producte.objects.get(id=1)
categoria = producte.categoria
```

#### ManyToManyField (molts a molts)

Un producte pot tenir moltes etiquetes i una etiqueta pot estar en molts productes:

```python
class Etiqueta(models.Model):
    nom = models.CharField(max_length=30)

    def __str__(self):
        return self.nom

class Article(models.Model):
    titol = models.CharField(max_length=200)
    etiquetes = models.ManyToManyField(Etiqueta, blank=True)

    def __str__(self):
        return self.titol
```

Django crea automàticament una **taula intermèdia** a la base de dades. Cap de les dues taules no pot tenir una columna amb l'altra, perquè hi hauria d'haver molts ids en una sola columna. La taula intermèdia guarda una fila per a cada parella (article, etiqueta):

```
article                 nom_app_article_etiquetes           etiqueta
┌────┬─────────┐        ┌────┬────────────┬─────────────┐    ┌────┬────────┐
│ id │ titol   │        │ id │ article_id │ etiqueta_id │    │ id │ nom    │
├────┼─────────┤        ├────┼────────────┼─────────────┤    ├────┼────────┤
│ 1  │ Django  │◄───────│ 1  │ 1          │ 1           │───►│ 1  │ web    │
│ 2  │ Python  │◄───────│ 2  │ 1          │ 2           │───►│ 2  │ python │
└────┴─────────┘        │ 3  │ 2          │ 2           │    └────┴────────┘
                        └────┴────────────┴─────────────┘
```

- La taula intermèdia es diu `nom_app_model_camp` (per exemple, `blog_article_etiquetes`). No cal escriure cap model per a ella.
- El `ManyToManyField` es pot posar a **qualsevol** dels dos models: a la base de dades el resultat és el mateix.
- **No té `on_delete`.** Si s'elimina un article, Django només esborra les seves files de la taula intermèdia: les etiquetes no s'eliminen.
- **Un article sense cap etiqueta.** A la base de dades sempre és possible: simplement no hi ha cap fila seva a la taula intermèdia. El que controla `blank=True` és la **validació** (formularis, admin, `full_clean()`): sense `blank=True`, un formulari obliga a triar com a mínim una etiqueta. `null=True` no té cap efecte en un `ManyToManyField` (no hi ha cap columna que pugui ser `NULL`), i Django avisa amb `fields.W340` si es posa.
- També accepta `related_name`. Si no es posa, l'accés invers és `etiqueta.article_set.all()`.

**Consultes amb ManyToMany:**

```python
article = Article.objects.get(id=1)

# Obtenir totes les etiquetes d'un article
etiquetes = article.etiquetes.all()

# Afegir una etiqueta
article.etiquetes.add(etiqueta)

# Eliminar una etiqueta
article.etiquetes.remove(etiqueta)

# Tots els articles d'una etiqueta
etiqueta = Etiqueta.objects.get(id=1)
articles = etiqueta.article_set.all()
```

- Des dels **dos** costats es fa servir el mateix: `.all()`, `.add()`, `.remove()`, `.count()`…
- `add()` i `remove()` desen directament a la base de dades: no cal fer `save()`.

#### OneToOneField (un a un)

Cada registre d'una taula es relaciona amb **un sol** registre de l'altra, i al revés. Per exemple, cada usuari pot tenir un carnet, i cada carnet és d'un sol usuari:

```python
class Carnet(models.Model):
    numero = models.CharField(max_length=10, unique=True)
    usuari = models.OneToOneField(
        Usuari,
        on_delete=models.CASCADE,    # Si s'elimina l'usuari, s'elimina el carnet
        related_name='carnet',
    )

    def __str__(self):
        return f"Carnet {self.numero}"
```

- **A la base de dades** és com una `ForeignKey` (una columna `usuari_id`), però **única**: dos carnets no poden ser del mateix usuari. Si s'intenta, es produeix un `IntegrityError`.
- **`on_delete` és obligatori** i funciona igual que a la `ForeignKey`.
- El camp es posa al model que **depèn** de l'altre (el carnet no té sentit sense usuari).
- **Quan es fa servir:** per a dades opcionals o d'una altra part del sistema, o per ampliar un model que no es pot modificar, com el `User` de Django (vegeu `Perfil` a *Model d'usuari de Django*).

**Consultes amb OneToOne:**

```python
carnet = Carnet.objects.get(numero='B-0001')
usuari = carnet.usuari      # Un objecte, no una llista

usuari.carnet               # Un objecte: sense .all()
usuari.carnet.numero
```

- Des dels dos costats s'obté **un objecte**, mai una llista: `usuari.carnet`, no `usuari.carnet.all()`.
- Si no es posa `related_name`, l'accés invers és el nom del model en minúscula, **sense** `_set`: `usuari.carnet`.
- Si l'usuari no té carnet, `usuari.carnet` **no** retorna `None`: llança l'excepció `RelatedObjectDoesNotExist` (és un `Carnet.DoesNotExist`).

#### Resum de les relacions

| Relació | Exemple | Camp a Django | On es posa | A la BD | Accés |
|---|---|---|---|---|---|
| **Molts a un** (*ManyToOne*) | Molts productes → una categoria | `ForeignKey` | Al model del costat "molts" (`Producte`) | Columna `categoria_id` a `producte` | `producte.categoria` |
| **Un a molts** (*OneToMany*) | Una categoria → molts productes | **Cap**: és la cara inversa de la `ForeignKey` | No s'escriu | La mateixa columna `categoria_id` | `categoria.productes.all()` / `categoria.producte_set.all()` |
| **Molts a molts** (*ManyToMany*) | Articles ↔ etiquetes | `ManyToManyField` | A qualsevol dels dos models | Taula intermèdia `article_etiquetes` | `article.etiquetes.all()` / `etiqueta.article_set.all()` |
| **Un a un** (*OneToOne*) | Un usuari → un carnet (o un perfil) | `OneToOneField` | Al model que depèn de l'altre (`Carnet`, `Perfil`) | Columna `usuari_id` **única** | `carnet.usuari` / `usuari.carnet` (sense `.all()`; excepció si no en té) |

### Model d'usuari de Django

Django porta un model d'usuari integrat (`auth_user`) amb camps com `username`, `password`, `email`, `is_staff`, `is_superuser`...

**Crear un superusuari des del terminal** (usuari amb `is_staff` i `is_superuser`):

```bash
python manage.py createsuperuser
```

Els usuaris normals es creen des del codi amb `User.objects.create_user()`, que desa la contrasenya xifrada.

**Ampliar el model d'usuari de Django amb un `OneToOneField`** (vegeu *OneToOneField (un a un)*):

```python
from django.contrib.auth.models import User

class Perfil(models.Model):
    usuari = models.OneToOneField(User, on_delete=models.CASCADE)
    telefon = models.CharField(max_length=15, blank=True)
    bio = models.TextField(blank=True)

    def __str__(self):
        return f"Perfil de {self.usuari.username}"
```

### Migracions

Les migracions tradueixen els canvis dels models Python a canvis reals a la base de dades:

```bash
# 1. Generar el fitxer de migració (detecta els canvis a models.py)
python manage.py makemigrations

# 2. Aplicar les migracions a la base de dades
python manage.py migrate
```

**Modificació d'un model existent:**

1. Modifiqueu la classe a `models.py`
2. Executeu `makemigrations` → es crea un fitxer `0002_xxx.py`
3. Executeu `migrate` → Django fa `ALTER TABLE` sense perdre dades

> **IMPORTANT:** Mai eliminar fitxers de la carpeta `migrations/`. Django necessita tot l'historial per mantenir l'estat de la base de dades.

### Consultes ORM (QuerySets)

```python
# Tots els registres
usuaris = Usuari.objects.all()

# Filtrar per condicions
professors = Usuari.objects.filter(rol='professor')
adults = Usuari.objects.filter(edat__gte=18)

# Obtenir un registre per id (llança DoesNotExist si no existeix)
usuari = Usuari.objects.get(id=pk)

# Ordenar
usuaris_ordenats = Usuari.objects.all().order_by('cognom')

# Comptar
total = Usuari.objects.count()

# Verificar si existeix
existeix = Usuari.objects.filter(email='test@test.com').exists()
```

---

## 11. Capa de serveis i repositori

### Per què separar la lògica?

Quan les vistes comencen a tenir molta lògica de negoci, és millor separar les responsabilitats seguint el principi de **Single Responsibility**:

| Fitxer | Responsabilitat |
|---|---|
| `views.py` | Rep la petició, crida services, retorna resposta |
| `services.py` | Lògica de negoci (càlculs, validacions, orquestració) |
| `repository.py` | Accés a la base de dades (consultes ORM) |
| `models.py` | Definició de l'estructura de dades |

> **Analogia Java:** És el patró Repository + Service que segurament heu vist o veureu a Spring Boot.

### Exemple pràctic

```python
# nom_app/repository.py
from .models import Usuari

def get_all_usuaris():
    return Usuari.objects.all().order_by('cognom')

def get_usuari_by_id(pk):
    return Usuari.objects.get(id=pk)

def save_usuari(usuari):
    usuari.save()

def delete_usuari(pk):
    Usuari.objects.get(id=pk).delete()
```

```python
# nom_app/services.py
from . import repository

def obtenir_usuaris():
    return repository.get_all_usuaris()

def obtenir_usuari(pk):
    return repository.get_usuari_by_id(pk)

def calcular_estadistiques():
    usuaris = repository.get_all_usuaris()
    total = len(usuaris)
    professors = sum(1 for u in usuaris if u.rol == 'professor')
    alumnes = total - professors
    return {'total': total, 'professors': professors, 'alumnes': alumnes}
```

```python
# nom_app/views.py
from django.shortcuts import render
from . import services

def llista_usuaris(request):
    usuaris = services.obtenir_usuaris()
    estadistiques = services.calcular_estadistiques()
    context = {'usuaris': usuaris, 'stats': estadistiques}
    return render(request, 'nom_app/llista_usuaris.html', context)
```

---

## 12. Formularis — forms.py

### Formulari basat en model (ModelForm)

Un **`ModelForm`** és un formulari que Django genera automàticament a partir d'un model. En lloc de tornar a escriure cada camp a mà, s'indica a la classe `Meta` quin model fa servir (`model`) i quins camps vol mostrar (`fields`). Django:

- crea un camp de formulari per a cada camp del model, amb el tipus adequat (per exemple, un `EmailField` del model dona un camp d'email);
- aplica les validacions que ja té el model (`max_length`, `unique`, camps obligatoris...);
- permet desar les dades a la BD directament amb `form.save()`, que crea o actualitza el registre.

> Si el formulari no correspon a cap model (per exemple, un formulari de contacte), es fa servir `forms.Form` i els camps s'escriuen a mà (vegeu *Tots els tipus de camps*).

```python
# nom_app/forms.py
from django import forms
from .models import Usuari

class UsuariForm(forms.ModelForm):
    class Meta:
        model = Usuari
        fields = ['nom', 'cognom', 'email', 'edat', 'rol']
        # O bé: fields = '__all__'  per tots els camps

        widgets = {
            'nom': forms.TextInput(attrs={'class': 'form-control', 'placeholder': 'Nom'}),
            'email': forms.EmailInput(attrs={'class': 'form-control'}),
            'rol': forms.Select(attrs={'class': 'form-select'}),
        }

        labels = {
            'nom': 'Nom',
            'cognom': 'Cognom',
            'email': 'Correu electrònic',
        }
```

`widgets` i `labels` són opcionals i només canvien com es veu el formulari:

- **`widgets`**: indica quin element HTML es fa servir per a cada camp (`<input>`, `<select>`, `<textarea>`...) i permet afegir-hi atributs com `class` o `placeholder`.  
    Font: [Widgets](https://docs.djangoproject.com/en/6.1/ref/forms/widgets/#module-django.forms.widgets)
- **`labels`**: canvia el text de l'etiqueta que surt al costat de cada camp. Si no es posa, Django fa servir el nom del camp del model.  
    Font: [Labels](https://docs.djangoproject.com/en/6.1/topics/forms/modelforms/#modelform)

### Tots els tipus de camps

> **IMPORTANT** Aquest punt és merament informatiu. Per a les activitats es demana fer servir el ModelForm.

```python
class FormulariComplet(forms.Form):
    # Text
    nom = forms.CharField(max_length=100, label='Nom')

    # Email
    email = forms.EmailField(label='Correu electrònic')

    # Data
    data_naixement = forms.DateField(
        widget=forms.DateInput(attrs={'type': 'date'}),
        label='Data de naixement'
    )

    # Select (llista desplegable)
    OPCIONS_ROL = [
        ('alumne', 'Alumne'),
        ('professor', 'Professor'),
    ]
    rol = forms.ChoiceField(choices=OPCIONS_ROL, label='Rol')

    # Camp ocult
    token = forms.CharField(widget=forms.HiddenInput())

    # Checkbox (un sol)
    accepta_termes = forms.BooleanField(label='Accepto els termes i condicions')

    # Checkbox múltiple
    INTERESSOS = [
        ('python', 'Python'),
        ('java', 'Java'),
        ('web', 'Desenvolupament web'),
    ]
    interessos = forms.MultipleChoiceField(
        choices=INTERESSOS,
        widget=forms.CheckboxSelectMultiple(),
        required=False,
        label='Interessos'
    )

    # Radio buttons
    NIVELL = [
        ('basic', 'Bàsic'),
        ('mitja', 'Mitjà'),
        ('avançat', 'Avançat'),
    ]
    nivell = forms.ChoiceField(
        choices=NIVELL,
        widget=forms.RadioSelect(),
        label='Nivell'
    )

    # Textarea
    bio = forms.CharField(
        widget=forms.Textarea(attrs={'rows': 4}),
        required=False,
        label='Biografia'
    )

    # URL
    web = forms.URLField(required=False, label='Pàgina web')

    # Telèfon
    telefon = forms.CharField(
        max_length=15,
        required=False,
        label='Telèfon'
    )
```

### Validació amb expressions regulars (sense JavaScript)

Django pot validar camps amb expressions regulars directament al servidor:

```python
from django import forms
from django.core.validators import RegexValidator

class RegistreForm(forms.Form):
    telefon = forms.CharField(
        validators=[
            RegexValidator(
                regex=r'^\+?[0-9]{9,15}$',
                message='Format de telèfon invàlid. Ex: +34600000000'
            )
        ],
        label='Telèfon'
    )

    codi_postal = forms.CharField(
        validators=[
            RegexValidator(
                regex=r'^\d{5}$',
                message='El codi postal ha de tenir exactament 5 dígits'
            )
        ],
        label='Codi postal'
    )
```

Independentment de si és un `CharField` o `EmailField` o `IntegerField`, etc. l'estructura de la validació dels camps és la mateixa. Si el camp ja té una validació pròpia (per exemple, `EmailField`), els validadors que s'hi afegeixen s'apliquen a més d'aquesta, i el valor ha de complir-les totes.

#### Validadors al model

Els `validators` també es poden posar als camps del **model**, amb la mateixa estructura. Qualsevol `ModelForm` d'aquest model els fa servir automàticament, sense haver de repetir-los al formulari:

```python
# nom_app/models.py
from django.db import models
from django.core.validators import RegexValidator

class Usuari(models.Model):
    nom = models.CharField(max_length=50)
    codi_postal = models.CharField(
        max_length=5,
        validators=[
            RegexValidator(
                regex=r'^\d{5}$',
                message='El codi postal ha de tenir exactament 5 dígits'
            )
        ]
    )
```

```python
# nom_app/forms.py
class UsuariForm(forms.ModelForm):
    class Meta:
        model = Usuari
        fields = ['nom', 'codi_postal']   # El codi postal ja es valida: no cal afegir res
```

- **Cal fer `makemigrations` i `migrate`.** Els validadors no canvien la base de dades, però Django genera una migració igualment.
- **Només s'executen en validar un formulari** (`form.is_valid()`). Si es crea un objecte amb `objects.create()` o `save()` des del codi, no es comproven.

#### On s'ha de posar cada validació a les activitats

Hi ha diverses maneres de validar: `validators` al camp del formulari o al del model, `clean_<camp>()` i `clean()`. Totes funcionen tant amb `forms.Form` com amb `ModelForm`. **A les activitats del curs es fa així:**

1. Es fan servir sempre formularis `ModelForm`.
2. Les **expressions regulars** (`RegexValidator`) es posen als camps del **model**. Així la regla queda en un sol lloc.
3. Els mètodes **`clean_<camp>()` o `clean()`** del `ModelForm` (vegeu l'apartat següent) es fan servir només quan la validació no es pot posar al model. Per exemple, quan cal comparar dos camps entre ells.

### Validació personalitzada amb `clean()`

```python
class UsuariForm(forms.ModelForm):
    class Meta:
        model = Usuari
        fields = ['nom', 'cognom', 'email', 'edat']

    def clean_edat(self):
        edat = self.cleaned_data.get('edat')
        if edat < 16 or edat > 100:
            raise forms.ValidationError('L\'edat ha d\'estar entre 16 i 100 anys')
        return edat

    def clean_email(self):
        email = self.cleaned_data.get('email')
        if not email.endswith('@institut.cat'):
            raise forms.ValidationError('Ha de ser un correu de l\'institut')
        return email

    def clean(self):
        cleaned_data = super().clean()
        nom = cleaned_data.get('nom')
        cognom = cleaned_data.get('cognom')
        if nom and cognom and nom == cognom:
            raise forms.ValidationError('El nom i el cognom no poden ser iguals')
        return cleaned_data
```

**Què fa `super().clean()`:**
- `UsuariForm` hereta de `ModelForm`, que ja té un mètode `clean()`. En escriure `def clean(self):` se sobreescriu, i `super().clean()` executa primer el `clean()` de la classe pare (com `super().preu_amb_iva()` a `python_basics.md`, §13).
- Retorna el diccionari `cleaned_data` amb els camps que **han passat** la seva validació. Si un camp ha fallat (per exemple, l'edat fora de rang), **no hi és**.
- Per això es fa servir `cleaned_data.get('nom')` (retorna `None` si no hi és) i es comprova `if nom and cognom` abans de comparar-los. Amb `cleaned_data['nom']` sortiria un `KeyError`.

> **Els mètodes `clean` no consulten la base de dades.** Només comproven les dades que arriben del formulari. Les consultes ORM van sempre a `repository.py` (§11).
>
> - **Valors que no es poden repetir** (com l'email): n'hi ha prou amb `unique=True` al camp del model. El `ModelForm` ja comprova a `is_valid()` que el valor no existeixi a la BD, i en editar no té en compte el registre que s'està editant. El missatge es pot canviar al model:
>
>   ```python
>   email = models.EmailField(
>       unique=True,
>       error_messages={'unique': 'Aquest correu electrònic ja està registrat'}
>   )
>   ```
>
> - **Altres comprovacions que necessiten la BD**: es fan al servei (que fa servir el repositori) i, si llança una excepció de negoci, la vista la mostra al camp del formulari amb `form.add_error()`:
>
>   ```python
>   # views.py
>   if form.is_valid():
>       try:
>           services.crear_usuari(form.cleaned_data)
>           return redirect('llista_usuaris')
>       except DadesDuplicades as e:
>           form.add_error('email', str(e))   # L'error surt al camp email
>   ```

> **EN RESUM**: Tant amb `forms.Form` com amb `ModelForm` es pot validar amb validators i amb `clean()`. Amb un ModelForm, els validators normalment es posen al camp del model, i el formulari els fa servir automàticament. 

### Mètodes principals del formulari

| Mètode | Descripció |
|---|---|
| `form.is_valid()` | Valida les dades i omple `cleaned_data`. Retorna `True/False` |
| `form.save()` | Guarda el formulari a la BD (només ModelForm) |
| `form.save(commit=False)` | Crea l'objecte però no el guarda. Permet modificar-lo abans |
| `form.errors` | Diccionari d'errors de validació |
| `form.add_error('camp', 'missatge')` | Afegeix un error a un camp des de la vista |
| `form.cleaned_data` | Dades vàlides després de `is_valid()` |

### Exemple d'un mètode view amb formulari

```python
def crear_usuari(request):
    if request.method == 'POST':
        form = UsuariForm(request.POST)
        if form.is_valid():
            form.save()
            return redirect('llista_usuaris')
    else:
        form = UsuariForm()

    return render(request, 'nom_app/formulari.html', {'formulari': form})
```

> **Comprova-ho!**: En aquest punt hauries de tenir l'habilitat de poder explicar línia a línia què està passant al mètode crear_usuari.

---

## 13. CRUD complet

### Create (Crear)

```python
# views.py
def crear_usuari(request):
    if request.method == 'POST':
        form = UsuariForm(request.POST)
        if form.is_valid():
            form.save()
            return redirect('llista_usuaris')
    else:
        form = UsuariForm()
    return render(request, 'nom_app/formulari.html', {'formulari': form, 'accio': 'Crear'})
```

### Read (Llegir)

```python
def llista_usuaris(request):
    usuaris = services.obtenir_usuaris()
    return render(request, 'nom_app/llista.html', {'usuaris': usuaris})

def detall_usuari(request, pk):
    usuari = services.obtenir_usuari(pk)
    return render(request, 'nom_app/detall.html', {'usuari': usuari})
```

### Update (Actualitzar)

```python
def editar_usuari(request, pk):
    usuari = services.obtenir_usuari(pk)
    if request.method == 'POST':
        form = UsuariForm(request.POST, instance=usuari)
        if form.is_valid():
            form.save()
            return redirect('llista_usuaris')
    else:
        form = UsuariForm(instance=usuari)   # Pre-omple el formulari
    return render(request, 'nom_app/formulari.html', {'formulari': form, 'accio': 'Editar'})
```

### Delete (Eliminar)

```python
def eliminar_usuari(request, pk):
    usuari = services.obtenir_usuari(pk)
    if request.method == 'POST':
        usuari.delete()
        return redirect('llista_usuaris')
    return render(request, 'nom_app/confirmar_eliminar.html', {'usuari': usuari})
```

```html
<!-- confirmar_eliminar.html -->
{% extends 'nom_app/base.html' %}
{% block content %}
    <h1>Confirmar eliminació</h1>
    <p>Esteu segur que voleu eliminar <strong>{{ usuari.nom }} {{ usuari.cognom }}</strong>?</p>
    <form method="POST">
        {% csrf_token %}
        <button type="submit">Sí, eliminar</button>
        <a href="{% url 'llista_usuaris' %}">Cancel·lar</a>
    </form>
{% endblock %}
```

---

## 14. Excepcions i gestió d'errors

### Per què gestionar excepcions per capes?

Cada capa (view, service, repository) pot llançar errors de naturalesa diferent. Cal capturar-los al lloc adequat i mostrar missatges útils a l'usuari sense exposar detalls interns.

| Capa | Tipus d'error típic | On capturar |
|---|---|---|
| `repository.py` | `DoesNotExist`, `IntegrityError` | `repository.py` o `service.py` |
| `services.py` | Errors de negoci, validació | `services.py` |
| `views.py` | Errors d'accés, retornar HTTP 404/500 | `views.py` |

### Excepcions habituals de Django ORM

```python
from django.core.exceptions import ObjectDoesNotExist
from django.db import IntegrityError

# ObjectDoesNotExist / Model.DoesNotExist
try:
    usuari = Usuari.objects.get(id=pk)
except Usuari.DoesNotExist:
    # L'usuari amb aquest id no existeix

# IntegrityError (camp únic duplicat, FK inexistent...)
try:
    form.save()
except IntegrityError:
    # Error de restricció a la base de dades
```

### Exemple complet per capes

```python
# repository.py
from django.core.exceptions import ObjectDoesNotExist

def get_usuari_by_id(pk):
    try:
        return Usuari.objects.get(id=pk)
    except Usuari.DoesNotExist:
        return None
```

```python
# services.py
from . import repository

class UsuariNoTrobat(Exception):
    pass

def obtenir_usuari(pk):
    usuari = repository.get_usuari_by_id(pk)
    if usuari is None:
        raise UsuariNoTrobat(f"No existeix cap usuari amb id {pk}")
    return usuari
```

```python
# views.py
from django.http import Http404
from . import services
from .services import UsuariNoTrobat

def detall_usuari(request, pk):
    try:
        usuari = services.obtenir_usuari(pk)
    except UsuariNoTrobat:
        raise Http404("L'usuari sol·licitat no existeix")
    return render(request, 'nom_app/detall.html', {'usuari': usuari})
```

### get_object_or_404 (drecera de Django)

Per a casos simples, Django ofereix un shortcut:

```python
from django.shortcuts import get_object_or_404
from .models import Usuari

def detall_usuari(request, pk):
    usuari = get_object_or_404(Usuari, id=pk)
    return render(request, 'nom_app/detall.html', {'usuari': usuari})
```

### Registre de logs

Un **log** és un registre de què ha passat a l'aplicació: cada consulta, si ha anat bé i, si ha fallat, on ha fallat. Es guarda en un fitxer i permet trobar errors encara que l'usuari no els hagi vist o no els hagi explicat bé. Python porta el mòdul `logging`, i Django el configura des de `settings.py`.

#### Configuració a `settings.py` (un fitxer per dia)

```python
# settings.py
LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'formatters': {
        'detallat': {
            # Data, nivell, fitxer, funció i línia on s'ha escrit el log
            'format': '{asctime} {levelname} {module}.{funcName}:{lineno} {message}',
            'style': '{',
        },
    },
    'handlers': {
        'consola': {
            'class': 'logging.StreamHandler',
            'formatter': 'detallat',
        },
        'fitxer_diari': {
            'class': 'logging.handlers.TimedRotatingFileHandler',
            'filename': BASE_DIR / 'logs' / 'nom_app.log',
            'when': 'midnight',      # Un fitxer nou cada dia
            'backupCount': 30,       # Es guarden els últims 30 dies
            'encoding': 'utf-8',
            'formatter': 'detallat',
        },
    },
    'loggers': {
        'nom_app': {                 # Nom del logger: el de l'aplicació
            'handlers': ['consola', 'fitxer_diari'],
            'level': 'INFO',         # Es registra INFO i tot el que és més greu
        },
    },
}
```

- **`formatters`**: com s'escriu cada línia. `{module}.{funcName}:{lineno}` indica el fitxer, la funció i la línia on s'ha escrit el log.
- **`handlers`**: on s'escriu. Aquí, a la consola i a un fitxer.
- **`TimedRotatingFileHandler`** amb `when='midnight'`: cada dia a mitjanit el fitxer del dia es renombra amb la data (`nom_app.log.2026-12-11`) i se'n comença un de nou.
- **La carpeta `logs/` s'ha de crear a mà** a l'arrel del projecte. Si no existeix, Django no arrenca (`Unable to configure handler 'fitxer_diari'`). Cal afegir-la al `.gitignore`: els logs no es pugen a Git.

#### Nivells de log

| Nivell | Quan usar-lo | Exemple |
|---|---|---|
| `INFO` | Tot ha anat bé | Consulta feta correctament |
| `WARNING` | Situació inesperada però controlada | L'usuari demanat no existeix |
| `ERROR` | Una operació ha fallat | La base de dades no respon |

#### Registrar cada consulta al repositori

Les consultes es fan a `repository.py`, així que és on es registren:

```python
# nom_app/repository.py
import logging
from .models import Usuari

logger = logging.getLogger('nom_app')   # El mateix nom que a LOGGING

def get_usuari_by_id(pk):
    try:
        usuari = Usuari.objects.get(id=pk)
        logger.info(f"Consulta usuari id={pk}: correcta")
        return usuari
    except Usuari.DoesNotExist:
        logger.warning(f"Consulta usuari id={pk}: no existeix")
        return None
    except Exception:
        logger.exception(f"Consulta usuari id={pk}: error inesperat")
        raise
```

- **`logger.exception()`** només es fa servir dins d'un `except`. Escriu el missatge amb nivell `ERROR` i hi afegeix la **traça completa**, amb el fitxer i la línia exactes on ha fallat.
- Després es fa **`raise`** perquè l'error continuï fins a la vista. El log no amaga l'error, només el registra.

Al fitxer `logs/nom_app.log` queda així:

```
2026-12-11 10:15:02,431 INFO repository.get_usuari_by_id:10 Consulta usuari id=3: correcta
2026-12-11 10:15:40,118 WARNING repository.get_usuari_by_id:13 Consulta usuari id=99: no existeix
2026-12-11 10:16:05,902 ERROR repository.get_usuari_by_id:16 Consulta usuari id=5: error inesperat
Traceback (most recent call last):
  File ".../nom_app/repository.py", line 9, in get_usuari_by_id
    usuari = Usuari.objects.get(id=pk)
  ...
```

**On es registra cada cosa:**

| Capa | Què es registra |
|---|---|
| `repository.py` | Cada consulta: si ha anat bé (`info`), si no ha trobat res (`warning`) o si ha fallat (`exception`) |
| `services.py` | Les regles de negoci que no es compleixen (`warning`) |
| `views.py` | Normalment res: els errors ja s'han registrat a les capes de sota |

---

## 15. Allotjament de la base de dades (No entra a l'examen. És opcional)

### Opció recomanada: Neon (PostgreSQL gratuït)

**Neon** ofereix PostgreSQL gestionat amb un pla gratuït permanent, ideal per a projectes de curs:

1. Crear compte a **neon.tech**
2. Crear un nou projecte
3. Copiar la cadena de connexió (`postgresql://user:pass@host/dbname`)
4. Afegir les dades a `settings.py` (o variables d'entorn)

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'nom_bd',
        'USER': 'usuari_neon',
        'PASSWORD': 'contrasenya_neon',
        'HOST': 'ep-xxxx.neon.tech',
        'PORT': '5432',
        'OPTIONS': {'sslmode': 'require'},
    }
}
```

### Opció avançada: Oracle Cloud (VM gratuïta)

Oracle Cloud ofereix una **màquina virtual "Always Free"** on es pot desplegar tot el projecte amb Docker:

**Passos principals:**

1. Crear compte a **cloud.oracle.com** (requereix targeta de crèdit, però no es cobra)
2. Crear una instància de Compute (VM Ubuntu 22.04 — Arm64 — Always Free)
3. Connectar-se per SSH:
   ```bash
   ssh -i clau_privada.pem ubuntu@IP_PUBLICA
   ```
4. Instal·lar Docker a la VM:
   ```bash
   curl -fsSL https://get.docker.com | sh
   sudo usermod -aG docker ubuntu
   ```
5. Copiar el projecte a la VM (via `scp` o Git)
6. Engegar el projecte amb Docker Compose
7. Configurar les regles de firewall d'Oracle per obrir el port 8000

> Aquesta activitat es detalla a **ACT09 - Desplegament Oracle Cloud**.

---

## 16. Sessions i manteniment d'estat

### El problema: HTTP no recorda res

Cada petició HTTP és independent: el servidor no sap, per defecte, si dues peticions vénen del mateix usuari. Per mantenir informació entre peticions (un carret de la compra, si l'usuari ha fet login...) calen **sessions**.

Django porta el suport de sessions activat per defecte (`django.contrib.sessions` ja apareix a `INSTALLED_APPS`, vegeu §5). Cada visitant rep una **cookie amb un identificador de sessió**; Django guarda les dades associades a aquest identificador al servidor (per defecte, a la base de dades, taula `django_session`).

### Llegir i escriure a la sessió

```python
# nom_app/views.py

def afegir_al_carret(request, producte_id):
    carret = request.session.get('carret', [])   # Llista buida si no existeix
    carret.append(producte_id)
    request.session['carret'] = carret          # Cal tornar-la a assignar perquè Django desi el canvi
    return redirect('veure_carret')

def veure_carret(request):
    carret = request.session.get('carret', [])
    return render(request, 'nom_app/carret.html', {'productes_ids': carret})

def buidar_carret(request):
    request.session.pop('carret', None)   # Elimina la clau si existeix
    return redirect('veure_carret')
```

> **`request.session`** es comporta com un diccionari normal, però Django s'encarrega de guardar-lo i recuperar-lo automàticament a cada petició del mateix navegador.

### Cookies vs. sessions

| | Cookie | Sessió Django |
|---|---|---|
| On es guarden les dades | Al navegador del client | Al servidor (BD per defecte) |
| Mida màxima | ~4 KB | Sense límit pràctic |
| Visible/editable pel client | Sí | No (només l'identificador) |
| Ús típic al curs | Recordar preferències sense dades sensibles | Carret, usuari logat, missatges flash |

### Configuració bàsica (`settings.py`)

```python
SESSION_ENGINE = 'django.contrib.sessions.backends.db'   # Per defecte: BD
SESSION_COOKIE_AGE = 1209600   # 2 setmanes, en segons
SESSION_EXPIRE_AT_BROWSER_CLOSE = False
```

---

## 17. Autenticació completa: login, logout i protecció de vistes

El model d'usuari (§10) ja permet crear usuaris; ara cal la part que falta: **que un usuari es pugui identificar i que algunes vistes només siguin accessibles si ha fet login**.

### Vista de login amb `AuthenticationForm`

```python
# nom_app/views.py
from django.contrib.auth import authenticate, login, logout
from django.contrib.auth.forms import AuthenticationForm
from django.shortcuts import render, redirect

def login_vista(request):
    if request.method == 'POST':
        form = AuthenticationForm(request, data=request.POST)
        if form.is_valid():
            usuari = form.get_user()
            login(request, usuari)          # Crea la sessió de l'usuari
            return redirect('inici')
    else:
        form = AuthenticationForm()
    return render(request, 'nom_app/login.html', {'form': form})

def logout_vista(request):
    logout(request)                          # Elimina la sessió
    return redirect('inici')
```

### Protegir vistes: `@login_required`

```python
from django.contrib.auth.decorators import login_required

@login_required(login_url='login')
def zona_privada(request):
    return render(request, 'nom_app/zona_privada.html', {'usuari': request.user})
```

Dins de qualsevol vista o plantilla es pot consultar l'usuari actual:

```python
request.user                    # Objecte User (o AnonymousUser si no ha fet login)
request.user.is_authenticated   # True/False
```

```html
{% if user.is_authenticated %}
    <p>Hola, {{ user.username }}</p>
    <a href="{% url 'logout' %}">Tancar sessió</a>
{% else %}
    <a href="{% url 'login' %}">Iniciar sessió</a>
{% endif %}
```

### Restringir per rol (reutilitzant el camp `rol` de §10)

```python
from django.core.exceptions import PermissionDenied

@login_required
def panell_professor(request):
    if request.user.perfil.rol != 'professor':
        raise PermissionDenied("Només els professors poden accedir aquí")
    return render(request, 'nom_app/panell_professor.html')
```

> Quan es llança `PermissionDenied`, Django respon amb un **403 Forbidden**: l'usuari ha iniciat sessió, però no té permís. És diferent de `@login_required`, que, si l'usuari no ha iniciat sessió, el **redirigeix** a la pàgina de login.

---

## 18. Sintaxi bàsica de Python

> La sintaxi de Python (tipus, operadors, condicionals, bucles, llistes, tuples, diccionaris, funcions i POO) és al document **[`python_basics.md`](python_basics.md)**.

---

## 19. Proves i depuració del codi (Per activitats, però no per exàmens)

### Per què provar el codi?

Cada canvi a `models.py`, `services.py` o `views.py` pot trencar alguna cosa que ja funcionava. Les **proves automatitzades** permeten executar en segons tot un conjunt de comprovacions i saber immediatament si alguna cosa s'ha trencat.

### `TestCase` de Django (basat en `unittest`)

Cada aplicació ja porta un fitxer `tests.py` (vegeu l'estructura a §6):

```python
# nom_app/tests.py
from django.test import TestCase
from .models import Usuari

class UsuariModelTest(TestCase):

    def setUp(self):
        self.usuari = Usuari.objects.create(
            nom="Marta", cognom="Puig", email="marta@test.com", edat=23
        )

    def test_str_retorna_nom_complet(self):
        self.assertEqual(str(self.usuari), "Marta Puig (alumne)")

    def test_es_pot_filtrar_per_rol(self):
        alumnes = Usuari.objects.filter(rol='alumne')
        self.assertEqual(alumnes.count(), 1)
```

```python
# nom_app/tests.py — provant una vista
from django.test import TestCase, Client

class VistesTest(TestCase):

    def setUp(self):
        self.client = Client()

    def test_llista_usuaris_respon_200(self):
        resposta = self.client.get('/usuaris/')
        self.assertEqual(resposta.status_code, 200)
```

**Executar les proves:**

```bash
python manage.py test
```

### Depuració (*debugging*)

| Tècnica | Ús |
|---|---|
| `print()` | Ràpid, però cal recordar treure'l abans de fer commit |
| `logging` (vegeu §14, *Registre de logs*) | Persistent, amb nivells (`DEBUG`, `INFO`, `ERROR`) |
| `breakpoint()` | Atura l'execució i obre una consola interactiva (`pdb`) en aquell punt exacte |
| `DEBUG = True` a `settings.py` | Django mostra la traça completa de l'error al navegador (només en desenvolupament!) |

```python
def calcular_estadistiques():
    usuaris = repository.get_all_usuaris()
    breakpoint()   # L'execució s'atura aquí; es pot inspeccionar 'usuaris' des del terminal
    total = len(usuaris)
    return total
```

### Documentar el codi

Una funció ben documentada explica **què fa i què retorna**, no com ho fa (això ja ho diu el codi):

```python
def calcular_estadistiques(usuaris):
    """
    Calcula el nombre total d'usuaris i el desglossament per rol.

    Retorna un diccionari amb les claus 'total', 'professors' i 'alumnes'.
    """
    ...
```

---

> **Autoria:** teoria elaborada pel professorat del mòdul. La versió actual s'ha revisat i ampliat amb l'ajuda d'eines d'IA generativa, a partir de les indicacions i la revisió del professor. El contingut final l'ha validat el professorat.
