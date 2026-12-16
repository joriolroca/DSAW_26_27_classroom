# ACT03 — Models, relacions i migracions


## MÒDUL: Desenvolupament Sostenible d'Aplicacions Web (DSAW)

RA6. Desenvolupa aplicacions web d'accés a magatzems de dades, aplicant mesures per mantenir la seguretat i la integritat de la informació.

## RECURSOS

 - [RA1_RA2_RA3_RA4_RA5_RA6]-django_mvt_teoria

## CONDICIONS DE TREBALL

 - Treball individual.
 - NO es permet l'ús d'IA en aquesta activitat (menys part 6).
 - Github:
   - Seguir en el repositori creat en l'anterior activitat.
   - Situar-se a la branca **mvt_Aav2** i crear una branca de nom **mvt_Aav3** (git branch mvt_Aav3) i ubicar-se a la branca (**git switch mvt_Aav3**). És **important** fer tota la feina d'aquesta activitat a la branca indicada.
   - Al acabar l'activitat, fusionar la branca **mvt_Aav3** a la branca **main** del github.    
   
## AVALUACIÓ

 - Activitat avaluable amb nota de 0 a 100.
    - No entregar l'activitat o el video a la data indicada o el projecte no és funcional (nota final 0p).
    - No treballar a la branca correcte (-20 p).
    - No entregar en format **.md** (markdown) amb la mateixa nomenclatura que el de l'activitat actual (-10 p).
    - No entregar l'enllaç al Moodle (-5 p).
    - No fer la issue en Github (-10 p).
    - No posar el nom del repositori correctament (-5 p).

## Objectius

- Definir models amb `__str__()`, `ForeignKey` i `ManyToManyField`
- Entendre les relacions entre taules i com es reflecteixen a la base de dades
- Fer migracions i actualitzar models existents sense perdre dades
- Consultar dades relacionades amb l'ORM


##  ENTREGA

#### Moodle

- Entregar l'enllaç del repositori.
- Enllaç del video mostrant les funcionalitats demanades.
    - S'entrega l'enllaç del video a aquest mateix fitxer.

#### Github (issue)

Crear issue a Github i posar aquestes tasques indicant quines s'han aconseguit fer. Copiar la issue del .md i no del preview:


- [ ] Els tres models (Autor, Categoria, Llibre) estan creats i migrats
- [ ] Les relacions ForeignKey i ManyToMany funcionen correctament
- [ ] Les vistes de llista i detall mostren les dades relacionades
- [ ] S'ha fet una migració incremental (afegint el camp `exemplars`)
- [ ] La branca `mvt_Aav3` és a GitHub i s'ha fusionat a la branca main.
- [ ] El fitxer de l'activitat conté les respostes a les preguntes.
- [ ] Enllaç video entregat.


---

## Contextualització

Ampliem el projecte **biblioteca**. Un llibre ara pertany a un **autor** (ForeignKey) i pot tenir moltes **categories** (ManyToMany). A més, un autor pot escriure molts llibres.

---

## Part 1 — Nous models

Substituïu el model `Llibre` actual per l'estructura ampliada:

```python
# catalog/models.py
from django.db import models
from django.contrib.postgres.functions import TransactionNow

class Autor(models.Model):
    nom = models.CharField(max_length=100)
    cognom = models.CharField(max_length=100)
    nacionalitat = models.CharField(max_length=50, blank=True)
    data_naixement = models.DateField(null=True, blank=True)

    def __str__(self):
        return f"{self.nom} {self.cognom}"

    class Meta:
        ordering = ['cognom', 'nom']


class Categoria(models.Model):
    nom = models.CharField(max_length=50, unique=True)
    descripcio = models.TextField(blank=True)

    def __str__(self):
        return self.nom

    class Meta:
        ordering = ['nom']


class Llibre(models.Model):

    class Estat(models.TextChoices):
        DISPONIBLE = 'disponible', 'Disponible'
        PRESTAT = 'prestat', 'Prestat'
        RESERVAT = 'reservat', 'Reservat'
        BAIXA = 'baixa', 'Baixa'

    titol = models.CharField(max_length=200)
    isbn = models.CharField(max_length=13, unique=True)
    any_publicacio = models.IntegerField()
    pagines = models.PositiveIntegerField(default=0)
    estat = models.CharField(max_length=20, choices=Estat.choices, default=Estat.DISPONIBLE)
    data_addicio = models.DateTimeField(db_default=TransactionNow())

    autor = models.ForeignKey(
        Autor,
        on_delete=models.PROTECT,
        related_name='llibres'
    )

    categories = models.ManyToManyField(
        Categoria,
        blank=True,
        related_name='llibres'
    )

    def __str__(self):
        return f"{self.titol} ({self.autor})"

    class Meta:
        ordering = ['titol']
```

> **`class Meta` i `ordering`:** `class Meta` no defineix cap camp, sinó opcions del model. `ordering` indica l'**ordre per defecte** dels resultats: `Autor.objects.all()` retorna els autors ordenats per cognom i, si coincideix, per nom, sense haver d'escriure `order_by()` a cada consulta. Aquest ordre també s'aplica als desplegables dels formularis (per exemple, el `select` d'autors). Amb un `-` davant l'ordre és descendent (`['-any_publicacio']`), i una consulta amb `order_by()` el pot canviar puntualment.

---

## Part 2 — Migracions

### 2.1 Buidar la taula de llibres

A l'activitat anterior el camp `autor` era un text (`CharField`) i ara passa a ser una clau forana (`ForeignKey`) cap a `Autor`. PostgreSQL no pot convertir els noms d'autor que ja teniu en identificadors d'autor, i la migració fallaria.

Per això, **abans de migrar**, entreu al pgAdmin i esborreu tots els llibres de la taula `catalog_llibre`:

```sql
DELETE FROM catalog_llibre;
```

### 2.2 Crear les migracions

```bash
python manage.py makemigrations
```

Observeu el fitxer generat a `catalog/migrations/`. Intenteu entendre les operacions que fa.

### 2.3 Aplicar les migracions

```bash
python manage.py migrate
```

Entreu al **pgAdmin** i comproveu que s'han creat les taules dels tres models i també una **taula intermèdia** per a la relació ManyToMany entre `Llibre` i `Categoria`.

### 2.4 Afegir dades de prova

Des del pgAdmin, afegiu manualment les dades **en aquest ordre** (les claus foranes obliguen a que existeixi abans el registre al qual apunten):

1. Afegir 3 autors
2. Afegir 4 categories (ficció, aventura, ciència ficció, tècnic)
3. Afegir 6 llibres, cadascun amb el seu autor (columna `autor_id`)
4. Les relacions llibre–categoria a la taula intermèdia (cada fila és un `llibre_id` i un `categoria_id`). Assigneu categories variades: algun llibre amb més d'una categoria i algun sense cap.

> **Atenció:** com a l'activitat anterior, algunes opcions del model només les aplica Django, no la base de dades:
> - `pagines` i `estat` (`default`): cal omplir-los vosaltres. A `estat` escriviu només els valors desats a la BD (`disponible`, `prestat`, `reservat`, `baixa`).
> - `data_addicio` (`db_default`): aquest el posa la base de dades. Si no hi poseu res, s'hi desa la data i hora actuals.
> - Camps amb `blank=True` però sense `null=True` (`nacionalitat`, `descripcio`): no poden ser `NULL`, deixeu-hi un text buit (`''`).
> - `data_naixement` sí que té `null=True`, per tant es pot deixar a `NULL`.

---

## Part 3 — Consultes ORM amb relacions

### 3.1 Actualitzar repository.py

```python
# catalog/repository.py
from .models import Llibre, Autor, Categoria

def get_all_llibres():
    return Llibre.objects.select_related('autor').prefetch_related('categories').all()

def get_llibre_by_id(pk):
    try:
        return Llibre.objects.select_related('autor').prefetch_related('categories').get(id=pk)
    except Llibre.DoesNotExist:
        return None

def get_llibres_by_autor(autor_id):
    return Llibre.objects.filter(autor_id=autor_id).select_related('autor')

def get_all_autors():
    return Autor.objects.all()

def get_autor_by_id(pk):
    try:
        return Autor.objects.get(id=pk)
    except Autor.DoesNotExist:
        return None
```

> **Nota sobre `select_related` i `prefetch_related`:**  
> - `select_related` s'usa per a ForeignKey (fa un JOIN SQL, molt eficient)  
> - `prefetch_related` s'usa per a ManyToMany (fa una consulta extra, però evita N+1 queries)

### 3.2 Actualitzar services.py

```python
# catalog/services.py
from . import repository

def obtenir_tots_els_llibres():
    return repository.get_all_llibres()

def obtenir_llibre(pk):
    return repository.get_llibre_by_id(pk)

def obtenir_autors():
    return repository.get_all_autors()

def obtenir_autor(pk):
    autor = repository.get_autor_by_id(pk)
    if autor is None:
        raise ValueError(f"Autor amb id {pk} no trobat")
    return autor

# Mètode complex per veure l'ús del service i que no es podria fer en repository amb una consulta normal.
def obtenir_estadistiques():
    tots = repository.get_all_llibres()
    # count() fa un SELECT COUNT(*) a la BD, sense carregar els llibres
    total = tots.count()
    # filter() afegeix un WHERE estat = 'disponible' i després es compten
    disponibles = tots.filter(estat='disponible').count()

    # Diccionari {nom de la categoria: nombre de llibres}
    # ex: {'novel·la':3, 'Fantasia': 2}
    per_categoria = {}
    # Es recorre cada llibre (aquí sí que es carreguen els llibres de la BD)
    for llibre in tots:
        # categories és un ManyToMany: un llibre pot tenir diverses categories.
        # .all() retorna les categories d'aquest llibre
        for cat in llibre.categories.all():
            # get(clau, 0): si la categoria encara no és al diccionari, comença a 0.
            # Després se li suma 1 perquè aquest llibre és d'aquesta categoria
            per_categoria[cat.nom] = per_categoria.get(cat.nom, 0) + 1
    # Es retorna un diccionari que la vista pot passar directament com a context
    # a la plantilla: {{ total }}, {{ disponibles }}, {{ per_categoria }}
    return {
        'total': total,
        'disponibles': disponibles,
        'per_categoria': per_categoria,
    }
```

---

## Part 4 — Vistes i plantilles actualitzades

### 4.1 Vista de detall d'un llibre

```python
# catalog/views.py
from django.shortcuts import render
from . import services
from .models import Autor

def detall_llibre(request, pk):
    llibre = services.obtenir_llibre(pk)
    if llibre is None:
        from django.http import Http404
        raise Http404("Llibre no trobat")
    return render(request, 'detall_llibre.html', {'llibre': llibre})

def llista_autors(request):
    autors = services.obtenir_autors()
    return render(request, 'llista_autors.html', {'autors': autors}) # Cal crear llista_autors.html (agafeu de base llista_llibre.html)

def detall_autor(request, pk):
    try:
        autor = services.obtenir_autor(pk)
    except ValueError:
        from django.http import Http404
        raise Http404("Autor no trobat")
    return render(request, 'detall_autor.html', {'autor': autor}) # Cal crear detall_autor.html (agafeu de base detall_llibre.html)
```

### 4.2 Plantilla de detall d'un llibre

`catalog/templates/detall_llibre.html`:

```html
{% extends 'base.html' %}

{% block title %}{{ llibre.titol }}{% endblock %}

{% block content %}
    <h1>{{ llibre.titol }}</h1>
    <p><strong>Autor:</strong>
        <a href="{% url 'detall_autor' llibre.autor.id %}">{{ llibre.autor }}</a>
    </p>
    <p><strong>Any:</strong> {{ llibre.any_publicacio }}</p>
    <p><strong>ISBN:</strong> {{ llibre.isbn }}</p>
    <p><strong>Estat:</strong> {{ llibre.get_estat_display }}</p>

    <h3>Categories:</h3>
    {% if llibre.categories.all %}
        <ul>
            {% for categoria in llibre.categories.all %}
                <li>{{ categoria.nom }}</li>
            {% endfor %}
        </ul>
    {% else %}
        <p>Sense categoria assignada</p>
    {% endif %}

    <a href="{% url 'llista_llibres' %}">← Tornar al catàleg</a>
{% endblock %}
```

### 4.3 Actualitzar urls.py

```python
urlpatterns = [
    path('', views.inici, name='inici'),
    path('llibres/', views.llista_llibres, name='llista_llibres'),
    path('llibres/<int:pk>/', views.detall_llibre, name='detall_llibre'),
    path('autors/', views.llista_autors, name='llista_autors'),
    path('autors/<int:pk>/', views.detall_autor, name='detall_autor'),
]
```

---

## Part 5 — Modificació d'un model existent (migració incremental)

### Tasca

Afegiu un camp `exemplars` (enter positiu, opcional: nombre d'exemplars que té la biblioteca) al model `Llibre` **sense eliminar les migracions existents**:

1. Afegiu el camp al model
2. Executeu `makemigrations`
3. Verifiqueu que es crea un nou fitxer de migració (no s'ha tocat el 0001)
4. Executeu `migrate`
5. Verifiqueu als logs de migració que s'ha fet un `ALTER TABLE`

---

## IMPORTANT: 
Abans de fer la **part 6** es recomana fer el video. El video és per veure el que heu fet voslatres. La part 6 pot donar-vos errors i impedir-vos fer el video

## Part 6 — Ús de la IA (obligatori)

### Tasca per a la IA

Demana a la IA:

> "Tinc un model Django `Llibre` amb una ForeignKey a `Autor` i un ManyToManyField a `Categoria`. Crea'm una vista que mostri un recompte de quants llibres hi ha per cada autor, ordenats de més a menys. Usa el ORM de Django sense iterar en Python."

### Preguntes de reflexió (contestar aqui mateix)

1. Ha usat la IA `annotate` i `Count`? Explica amb les teves paraules com funciona aquesta consulta.
2. Quina diferència hi ha entre `on_delete=CASCADE` i `on_delete=PROTECT`? En quins casos usaries cada un?
3. La taula de la relació ManyToMany, qui la crea? Com s'anomena a la base de dades?
4. Modifica la consulta de la IA per filtrar només els autors que tinguin més de 2 llibres.

---

> **Autoria:** activitat elaborada pel professorat del mòdul. La versió actual s'ha revisat i ampliat amb l'ajuda d'eines d'IA generativa, a partir de les indicacions i la revisió del professor. El contingut final l'ha validat el professorat.
