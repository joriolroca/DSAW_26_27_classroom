# ACT02 — Tags, Templates i capa de servei (service)

## MÒDUL: Desenvolupament d'aplicacions web en entorn servidor (DSAW)

RA3. Escriu blocs de sentències embeguts en llenguatges de marques, seleccionant i utilitzant les estructures de programació.

## RECURSOS

 - [RA1_RA2_RA3_RA4_RA5_RA6]-django_mvt_teoria

## CONDICIONS DE TREBALL

 - Treball individual.
 - NO es permet l'ús d'IA en aquesta activitat (excepte la part 5).
 - Github:
   - Seguir en el repositori creat en l'activitat **Aav1_BE**
   - Situar-se a la branca **mvt_Aav1** i crear una branca de nom **mvt_Aav2** (git branch mvt_Aav2) i ubicar-se a la branca (**git switch mvt_Aav2**). És **important** fer tota la feina d'aquesta activitat a la branca indicada.
   - En acabar l'activitat, fusionar la branca **mvt_Aav2** a la branca **main** del github.    
   
## AVALUACIÓ

 - Activitat avaluable amb nota de 0 a 100.
    - No entregar l'activitat o el video a la data indicada o el projecte no és funcional (nota final 0p).
    - No treballar a la branca correcta (-20 p).
    - No entregar en format **.md** (markdown) amb la mateixa nomenclatura que el de l'activitat actual (-10 p).
    - No entregar l'enllaç al Moodle (-5 p).
    - No fer la issue en Github (-10 p).
    - No posar el nom del repositori correctament (-5 p).

## Objectius

- Crear un model Django amb camps i tipus de dades concrets i aplicar-ne les migracions.
- Utilitzar els **tags** de Django (`{% for %}`, `{% if %}`, `{{ }}`) a les plantilles.
- Implementar herència de plantilles amb `{% extends %}` i `{% include %}`.
- Crear la capa `services` i `repository` per separar la lògica de negoci.
- Renderitzar dades reals de la base de dades.

##  ENTREGA

#### Moodle
- Entregar l'enllaç del repositori.
- Enllaç del video mostrant les funcionalitats demanades i la taula amb els seus registres a pgAdmin.
    - S'entrega l'enllaç del video a aquest mateix fitxer.

#### Github (issue)
Crear issue a Github i posar aquestes tasques indicant quines s'han aconseguit fer. Copiar la issue del .md i no del preview:

- [ ] El model `Llibre` té tots els camps i tipus demanats i les migracions estan aplicades i pujades a GitHub.
- [ ] Hi ha 5 llibres de prova a la BD afegits des del pgAdmin.
- [ ] La plantilla base funciona amb `extends` i `include`.
- [ ] La pàgina d'inici mostra les estadístiques reals de la BD.
- [ ] La llista de llibres mostra tots els camps i el tag `{% if %}`.
- [ ] El filtre per gènere funciona.
- [ ] Existeix `services.py` i `repository.py` amb la separació correcta.
- [ ] El fitxer de l'activitat conté les respostes a les preguntes.
- [ ] La branca `mvt_Aav2` és a GitHub i s'ha fusionat a la branca main.
- [ ] Enllaç del video entregat.

---

## Contextualització

Continuem amb el projecte **biblioteca** de l'ACT01. Ara crearem el model `Llibre`, afegirem dades de prova a la base de dades i les mostrarem a les plantilles usant els tags de Django.

---

## Part 1 — Crear el model i migrar-lo

A l'ACT01 el model el va generar la IA. Ara el crearàs **tu**, sense IA i sense el panel d'administració de Django.

> Enllaços que es recomana consultar: [models](https://docs.djangoproject.com/en/5.1/topics/db/models/#field-types) i [camps/Fields](https://docs.djangoproject.com/en/5.1/ref/models/fields/#module-django.db.models.fields)

### 1.1 Definir el model `Llibre`

Substitueix el contingut de `models.py` de l'aplicació per un model de nom **`Llibre`** que tingui **exactament** aquests camps (noms i tipus). Els noms són importants perquè les parts següents de l'activitat els fan servir.

| Camp | Tipus de camp Django | Restriccions |
|------|----------------------|--------------|
| `titol` | `CharField` | màxim 200 caràcters |
| `autor` | `CharField` | màxim 100 caràcters |
| `any_publicacio` | `PositiveSmallIntegerField` | — |
| `isbn` | `CharField` | màxim 13 caràcters, **únic** |
| `pagines` | `PositiveIntegerField` | afegir com a paràmetre `default=0` |
| `descripcio` | `TextField` | pot quedar buit (`blank=True`) |
| `genere` | `CharField` | màxim 20 caràcters, amb `choices` (taula de sota) |
| `disponible` | `BooleanField` | per defecte `True` |
| `data_addicio` | `DateTimeField` | afegir com a paràmetre `db_default=TransactionNow()` |

Opcions del camp `genere`:

| Valor desat a la BD | Text que es mostra |
|---------------------|--------------------|
| `ficcio` | Ficció |
| `no_ficcio` | No ficció |
| `tecnic` | Tècnic |
| `infantil` | Infantil |

A més, el model ha de tenir un mètode `__str__` que retorni el títol i l'autor del llibre (per exemple: `1984 - George Orwell`).

Cal afegir l'import de `TransactionNow`:

```python
from django.contrib.postgres.functions import TransactionNow
```

> Teoria: §10, *Valor per defecte a la base de dades: `db_default`*.

### 1.2 Crear i aplicar les migracions

```bash
python manage.py makemigrations
python manage.py migrate
```

> **Nota:** com que ja tenies un model de l'ACT01, `makemigrations` pot preguntar-te quin valor per defecte vols donar als camps nous de les files que ja existeixen. Llegeix bé el missatge abans de respondre. Per a `data_addicio` no t'ho hauria de preguntar: si ho fa, revisa que hagis escrit `db_default=TransactionNow()` i no només `TransactionNow()`.

Obre el fitxer de migració nou que s'ha creat a la carpeta `migrations/` i comprova que hi surten tots els camps. Després entra al **pgAdmin** i comprova que la taula existeix i té les columnes que esperaves.

### 1.3 Afegir dades de prova a pgadmin

Entra al pgAdmin i afegeix manualment **5 llibres** de prova amb gèneres i disponibilitats variades (com a mínim un de no disponible).

> **Atenció:** algunes opcions del model només les aplica Django, no la base de dades. Quan insereixes directament al pgAdmin, Django no intervé, i per això:
> - `data_addicio`: aquest camp sí que l'omple la base de dades (`db_default`). Si no hi poses res, s'hi desa la data i hora actuals.
> - `descripcio`: `blank=True` no vol dir que pugui ser `NULL`. Si no hi vols posar res, deixa-hi un text buit (`''`).
> - `genere`: la base de dades no comprova les `choices`. Escriu només les claus de la taula d'opcions (`ficcio`, `no_ficcio`, `tecnic`, `infantil`), no el text que es mostra (`Ficció`...). Si no, el filtre de la Part 5 no funcionarà.

### Preguntes de reflexió (contestar aquí mateix)

1. Quina diferència hi ha entre `CharField` i `TextField`? Per què `descripcio` és un `TextField`?
2. Què creus que passa si intentes crear dos llibres amb el mateix `isbn`?
3. Quin paràmetre has fet servir a `data_addicio` per omplir-lo automàticament? Quina diferència hi ha entre `db_default` i `auto_now_add`? (Pista: qui posa la data en cada cas quan insereixes una fila des del pgAdmin?)
4. Quin tipus de columna ha creat PostgreSQL per a `any_publicacio` i per a `genere`? (Mira-ho al pgAdmin.)

---

## Part 2 — Plantilla base amb herència

Les plantilles s'organitzaran en dos nivells:

- **Plantilles del projecte** (`templates/`, al mateix nivell que `manage.py`): les que comparteixen totes les aplicacions, com la plantilla base i el peu de pàgina.
- **Plantilles de cada aplicació** (`catalog/templates/`): les pàgines pròpies de l'aplicació, que fan `extends` de la plantilla base del projecte.

```
biblioteca/                  ← carpeta on hi ha manage.py
├── manage.py
├── templates/
│   ├── base.html
│   └── _peu.html
├── biblioteca/
│   └── settings.py
└── catalog/
    └── templates/
        ├── inici.html
        └── llista_llibres.html
```

> **Compte amb els noms:** Django busca les plantilles a totes les carpetes `templates/` i es queda amb la primera que troba. Si dues aplicacions tenen una plantilla amb el mateix nom (per exemple `inici.html`), Django pot mostrar la que no toca. Per això els noms de les plantilles no s'han de repetir entre aplicacions.

### 2.1 Configurar la carpeta de plantilles del projecte

Django només busca automàticament a les carpetes `templates/` de les aplicacions (`APP_DIRS: True`). Perquè també busqui a la carpeta del projecte, cal afegir-la a `DIRS` a `settings.py` (`BASE_DIR` és la carpeta on hi ha `manage.py`):

```python
# biblioteca/settings.py
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [BASE_DIR / 'templates'], #Cal afegir aquesta part
        'APP_DIRS': True,
        ...
    },
]
```

### 2.2 Crear la plantilla base

`templates/base.html`: El fitxer està incomplet. Cal afegir el necessari perquè sigui funcional.

```html
<!DOCTYPE html>
<html lang="ca">
<head>
    <meta charset="UTF-8">
    <title>{% block title %}Biblioteca{% endblock %}</title>
    <style>
        body { font-family: sans-serif; max-width: 1200px; margin: 0 auto; padding: 20px; }
        nav { background: #2c3e50; padding: 10px; margin-bottom: 20px; }
        nav a { color: white; text-decoration: none; margin-right: 15px; }
        .disponible { color: green; }
        .no-disponible { color: red; }
    </style>
</head>
<body>
    <nav> <!-- Afegir el necessari -->
        <a href="{% url '' %}">Inici</a>
        <a href="{% url '' %}">Tots els llibres</a>
    </nav>

    <main>
        <!-- Afegir el bloc a mostrar -->
    </main>

    {% include '_peu.html' %}
</body>
</html>
```

### 2.3 Crear el fragment del peu de pàgina

`templates/_peu.html`:

```html
<footer style="margin-top: 40px; border-top: 1px solid #ccc; padding-top: 10px; color: #666;">
    <p>Biblioteca Digital — Curs 26-27</p>
</footer>
```

### 2.4 Actualitzar la plantilla d'inici

`catalog/templates/inici.html`: El fitxer està incomplet. Cal afegir el necessari perquè sigui funcional.

```html
{%  'base.html' %}

{% block title %}Inici — Biblioteca{% endblock %}

{ block content }
    <h1>Benvingut a la Biblioteca!</h1>
    <p>{{ missatge }}</p>

    <h2>Estadístiques</h2>
    <ul>
        <li>Total de llibres: <strong>{{ stats.total }}</strong></li>
        <li>Disponibles: <strong>{{  }}</strong></li>
        <li>No disponibles: <strong>{{  }}</strong></li>
    </ul>

    <a href="{% url 'llista_llibres' %}">Veure tots els llibres →</a>

```

---

## Part 3 — Capa de servei (service i repository)

### 3.1 Crear repository.py

```python
# catalog/repository.py
from .models import Llibre

def get_all_llibres():
    return Llibre.objects.all().order_by('titol')

def get_disponibles():
    return Llibre.objects.filter(disponible=True)

def get_by_genere(genere):
    return Llibre.objects.filter(genere=genere)
```

### 3.2 Crear services.py

```python
# catalog/services.py
from . import repository

def obtenir_tots_els_llibres():
    return repository.get_all_llibres()

def obtenir_estadistiques():
    tots = repository.get_all_llibres() # S'obtenen tots els llibres
    total = tots.count() # Es mostra la quantitat de llibres a la base de dades
    disponibles = repository.get_disponibles().count() # Dels llibres que hi ha a la BD es demana saber quants estan disponibles.
    return {
        'total': total,
        'disponibles': disponibles,
        'no_disponibles': total - disponibles,
    }
```

### 3.3 Actualitzar views.py

El fitxer està incomplet. Cal afegir el necessari perquè sigui funcional.

```python
# catalog/views.py
from django.shortcuts import render

# Mètode per obtenir estadístiques.
def inici(request):
    stats = services.
    context = {'missatge': 'Benvingut a la biblioteca!', 'stats': stats}
    return render(request, , context)

# Mètode per mostrar tots els llibres a la BD,
def llista_llibres(request):
    llibres = services.
    context = {'llibres': llibres}
    return render(request, , context)
```

### 3.4 Afegir la URL
El fitxer està incomplet. Cal afegir el necessari perquè sigui funcional.

```python
# catalog/urls.py
urlpatterns = [
    path('', views. , name='inici'),
    path('llibres/', views., name='llista_llibres'),
]
```
---

## Part 4 — Plantilla amb tags

`catalog/templates/llista_llibres.html`: El fitxer està incomplet. Cal afegir el necessari perquè sigui funcional. La taula ha de mostrar els 9 camps del model. El gènere s'ha de mostrar amb el text (`Ficció`), no amb la clau desada a la BD (`ficcio`).

```html
{% extends 'base.html' %}

{% block title %}Catàleg de Llibres{% endblock %}

{% block content %}
    <h1>Catàleg de Llibres</h1>
    <p>Total: {{ llibres|length }} llibres</p>

    {% if llibres %}
        <table border="1" cellpadding="8">
            <thead>
                <tr>
                    <th>Títol</th>
                    <th>Autor</th>
                    <th>Any</th>
                    <th>ISBN</th>
                    <th>Pàgines</th>
                    <th>Descripció</th>
                    <th>Gènere</th>
                    <th>Disponible</th>
                    <th>Data d'addició</th>
                </tr>
            </thead>
            <tbody>
                {% for  in  %}
                    <tr>
                        <td>{{ llibre. }}</td>
                        <td>{{ llibre. }}</td>
                        <td>{{ llibre. }}</td>
                        <td>{{ llibre. }}</td>
                        <td>{{ llibre. }}</td>
                        <td>{{ llibre. }}</td>
                        <td>{{ llibre. }}</td>
                        <td>
                            {% if llibre.disponible %}
                                <span class="disponible">Sí</span>
                            {% else %}
                                <span class="no-disponible">No</span>
                            {% endif %}
                        </td>
                        <td>{{ llibre. }}</td>
                    </tr>
                {% endfor %}
            </tbody>
        </table>
    {% else %}
        <p>No hi ha cap llibre al catàleg.</p>
    { endif }

```

---

## Part 5 — Ús de la IA (obligatori)

### Tasca per a la IA

Demana a la IA:

> "Afegeix a la vista `llista_llibres` de Django la possibilitat de filtrar per gènere usant un paràmetre GET a la URL (per exemple `/catalog/llibres/?genere=ficcio`). Mostra'm el codi de `views.py` i la plantilla HTML per a mostrar el filtre."

Implementa el codi que et dóna la IA.

### Preguntes de reflexió (contestar aquí mateix)

1. Quin tag has usat per iterar sobre la llista de llibres? Explica amb les teves paraules per a què serveix `{% empty %}`.
2. Quan uses `{% extends %}`, quin bloc has de definir perquè el contingut de la plantilla filla es mostri dins de la plantilla pare? Què passa si no el defineixes?
3. La IA ha usat `request.GET.get('genere')` o alguna altra manera per obtenir el paràmetre? Busca la diferència entre `request.GET.get()` i `request.GET['clau']`.
4. Modifica el filtre perquè si no s'especifica cap gènere, es mostrin tots els llibres.

---

> **Autoria:** activitat elaborada pel professorat del mòdul. La versió actual s'ha revisat i ampliat amb l'ajuda d'eines d'IA generativa, a partir de les indicacions i la revisió del professor. El contingut final l'ha validat el professorat.
