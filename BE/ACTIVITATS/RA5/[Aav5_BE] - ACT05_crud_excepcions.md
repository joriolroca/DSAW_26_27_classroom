# ACT05 — CRUD complet i gestió d'excepcions

## MÒDUL: Desenvolupament Sostenible d'Aplicacions Web (DSAW)

RA5. Desenvolupa aplicacions web identificant i aplicant mecanismes per separar el codi de presentació de la lògica de negoci.  
RA6. Desenvolupa aplicacions web d'accés a magatzems de dades, aplicant mesures per mantenir la seguretat i la integritat de la informaci

## RECURSOS

 - [RA1_RA2_RA3_RA4_RA5_RA6]-django_mvt_teoria

## CONDICIONS DE TREBALL

 - Treball individual.
 - NO es permet l'ús d'IA en aquesta activitat (menys part 6).
 - Github:
   - Seguir en el repositori creat en l'anterior activitat.
   - Crear una branca (al terminal) de nom **mvt_Aav5** i ubicar-se a la branca (**git switch mvt_Aav5**). És **important** fer tota la feina d'aquesta activitat a la branca indicada.
   - Al acabar l'activitat, fusionar la branca **mvt_Aav5** a la branca **main** del github.    
   
## AVALUACIÓ

 - Activitat avaluable amb nota de 0 a 100.
    - No entregar l'activitat o el video a la data indicada o el projecte no és funcional (nota final 0p).
    - No treballar a la branca correcte (-20 p).
    - No entregar en format **.md** (markdown) amb la mateixa nomenclatura que el de l'activitat actual (-10 p).
    - No entregar l'enllaç al Moodle (-5 p).
    - No fer la issue en Github (-10 p).
    - No posar el nom del repositori correctament (-5 p).

##  ENTREGA

#### Moodle
- Entregar l'enllaç del repositori.
- Enllaç del video mostrant les funcionalitats demanades i la taula amb els seus registres a pgAdmin.
    - S'entrega l'enllaç del video a aquest mateix fitxer.

#### Github (issue)
- [ ] CRUD complet de Llibres funcional (crear, llegir, editar, eliminar)
- [ ] CRUD complet d'Autors funcional
- [ ] Les excepcions personalitzades estan implementades per capes
- [ ] Es mostren missatges d'èxit i error a l'usuari
- [ ] No es pot eliminar un autor amb llibres associats (PROTECT)
- [ ] La branca `mvt_Aav5` és a GitHub i s'ha fusionat a la branca main.
- [ ] El fitxer de l'activitat conté les respostes a les preguntes.
- [ ] Enllaç video entregat.

## Objectius

- Completar el CRUD (Create, Read, Update, Delete) del projecte
- Implementar gestió d'errors amb try-except per capes
- Crear excepcions personalitzades
- Mostrar missatges d'error i confirmació a l'usuari

---

## Part 1 — Excepcions personalitzades per capes

### 1.1 Crear el fitxer d'excepcions

```python
# catalog/exceptions.py

class RecursNoTrobat(Exception):
    """El recurs sol·licitat no existeix a la base de dades."""
    def __init__(self, model, pk):
        self.model = model
        self.pk = pk
        super().__init__(f"{model} amb id={pk} no trobat")

class DadesDuplicades(Exception):
    """Ja existeix un registre amb les mateixes dades úniques."""
    def __init__(self, camp, valor):
        super().__init__(f"Ja existeix un registre amb {camp}='{valor}'")

class OperacioNoPermesa(Exception):
    """L'operació no es pot realitzar per restriccions de negoci."""
    pass
```

### 1.2 Actualitzar repository.py

```python
# catalog/repository.py
from django.db import IntegrityError
from .models import Llibre, Autor, Categoria
from .exceptions import RecursNoTrobat, DadesDuplicades

def get_all_llibres():
    return Llibre.objects.select_related('autor').prefetch_related('categories').all()

def get_llibre_by_id(pk):
    try:
        return Llibre.objects.select_related('autor').prefetch_related('categories').get(id=pk)
    except Llibre.DoesNotExist:
        raise RecursNoTrobat('Llibre', pk)

def delete_llibre(pk):
    try:
        llibre = Llibre.objects.get(id=pk)
        llibre.delete()
    except Llibre.DoesNotExist:
        raise RecursNoTrobat('Llibre', pk)

def get_autor_by_id(pk):
    try:
        return Autor.objects.get(id=pk)
    except Autor.DoesNotExist:
        raise RecursNoTrobat('Autor', pk)

def delete_autor(pk):
    from django.db.models import ProtectedError
    try:
        autor = Autor.objects.get(id=pk)
        autor.delete()
    except Autor.DoesNotExist:
        raise RecursNoTrobat('Autor', pk)
    except ProtectedError:
        from .exceptions import OperacioNoPermesa
        raise OperacioNoPermesa(
            f"No es pot eliminar l'autor perquè té llibres associats"
        )
```

> **Compte:** el codi de sobre només mostra les funcions noves o que canvien. Les altres funcions del `repository.py` de l'ACT03 (`get_all_autors`, `get_llibres_by_autor`…) es mantenen.

### 1.3 Actualitzar services.py

```python
# catalog/services.py
import logging
from . import repository
from .exceptions import RecursNoTrobat, OperacioNoPermesa

logger = logging.getLogger('catalog')

def obtenir_llibre(pk):
    try:
        llibre = repository.get_llibre_by_id(pk)
        logger.info(f"Llibre id={pk} obtingut correctament")
        return llibre
    except RecursNoTrobat:
        logger.warning(f"Intent d'accés a llibre inexistent id={pk}")
        raise

def eliminar_llibre(pk):
    try:
        repository.delete_llibre(pk)
        logger.info(f"Llibre id={pk} eliminat")
    except RecursNoTrobat:
        logger.warning(f"Intent d'eliminar llibre inexistent id={pk}")
        raise

def obtenir_autor(pk):
    try:
        return repository.get_autor_by_id(pk)
    except RecursNoTrobat:
        logger.warning(f"Intent d'accés a autor inexistent id={pk}")
        raise

def eliminar_autor(pk):
    try:
        repository.delete_autor(pk)
        logger.info(f"Autor id={pk} eliminat")
    except (RecursNoTrobat, OperacioNoPermesa) as e:
        logger.warning(f"No es pot eliminar autor id={pk}: {e}")
        raise
```

> **Compte:**
> - `obtenir_llibre` i `obtenir_autor` **substitueixen** les de l'ACT03. Abans `obtenir_autor` llançava `ValueError`, i ara deixa passar `RecursNoTrobat`.
> - Les altres funcions de l'ACT03 (`obtenir_tots_els_llibres`, `obtenir_autors`, `obtenir_estadistiques`…) es mantenen.

---

## Part 2 — Vistes

### 2.1 Actualitzar les vistes de detall

A l'ACT03, les vistes de detall comprovaven si el servei retornava `None` (`if llibre is None`). Ara el repositori **llança** `RecursNoTrobat`, i si no es captura, la pàgina dona un error 500. Substituïu `detall_llibre` i `detall_autor` per:

```python
# catalog/views.py
from django.http import Http404
from .exceptions import RecursNoTrobat
from . import services

def detall_llibre(request, pk):
    try:
        llibre = services.obtenir_llibre(pk)
    except RecursNoTrobat:
        raise Http404("Llibre no trobat")
    return render(request, 'detall_llibre.html', {'llibre': llibre})

def detall_autor(request, pk):
    try:
        autor = services.obtenir_autor(pk)
    except RecursNoTrobat:
        raise Http404("Autor no trobat")
    return render(request, 'detall_autor.html', {'autor': autor})
```

Comproveu-ho entrant a `/catalog/llibres/9999/`: ha de sortir un 404, no un error 500.

### 2.2 Vistes de Delete amb confirmació

```python
# catalog/views.py
from django.contrib import messages
from .exceptions import RecursNoTrobat, OperacioNoPermesa
from . import services

def eliminar_llibre(request, pk):
    try:
        llibre = services.obtenir_llibre(pk)
    except RecursNoTrobat:
        messages.error(request, "El llibre que intenteu eliminar no existeix.")
        return redirect('llista_llibres')

    if request.method == 'POST':
        try:
            services.eliminar_llibre(pk)
            messages.success(request, f'El llibre "{llibre.titol}" ha estat eliminat correctament.')
        except RecursNoTrobat:
            messages.error(request, "No s'ha pogut eliminar el llibre.")
        return redirect('llista_llibres')

    return render(request, 'confirmar_eliminar.html', {'objecte': llibre, 'tipus': 'llibre'})

def eliminar_autor(request, pk):
    try:
        autor = services.obtenir_autor(pk)
    except RecursNoTrobat:
        messages.error(request, "L'autor no existeix.")
        return redirect('llista_autors')

    if request.method == 'POST':
        try:
            services.eliminar_autor(pk)
            messages.success(request, f'L\'autor "{autor}" ha estat eliminat correctament.')
            return redirect('llista_autors')
        except OperacioNoPermesa as e:
            messages.error(request, str(e))
            return redirect('detall_autor', pk=pk)

    return render(request, 'confirmar_eliminar.html', {'objecte': autor, 'tipus': 'autor'})
```

### 2.3 Crear i editar autors (tasca vostra, sense codi donat)

Les URL `crear_autor` i `editar_autor` (Part 5) apunten a vistes que **heu d'escriure vosaltres**. Seguiu el mateix patró que `crear_llibre` i `editar_llibre` de l'ACT04, però amb el formulari `AutorForm`:

- `crear_autor`: si és POST i el formulari és vàlid, desa l'autor, mostra un `messages.success` i redirigeix a `llista_autors`. Si no, mostra el formulari (buit o amb els errors).
- `editar_autor(request, pk)`: obté l'autor (si no existeix, 404), omple el formulari amb `instance=autor` i, si és vàlid, desa els canvis, mostra un `messages.success` i redirigeix a `detall_autor`.
- Plantilla `catalog/templates/formulari_autor.html`, amb els errors al costat de cada camp (com a l'ACT04) i un enllaç de cancel·lar a `llista_autors`.
- Afegiu a `detall_autor.html` els enllaços per editar i eliminar l'autor, i a `llista_autors.html` l'enllaç per crear-ne un de nou.

---

## Part 3 — Plantilla de confirmació reutilitzable

`catalog/templates/confirmar_eliminar.html`:

```html
{% extends 'base.html' %}

{% block title %}Confirmar eliminació{% endblock %}

{% block content %}
    <h1>Confirmar eliminació</h1>
    <div style="background: #fff3cd; border: 1px solid #ffc107; padding: 15px; border-radius: 4px;">
        <p>Esteu segur que voleu eliminar <strong>{{ objecte }}</strong>?</p>
        <p><em>Aquesta acció no es pot desfer.</em></p>
    </div>

    <form method="POST" style="margin-top: 20px;">
        {% csrf_token %}
        <button type="submit" style="background: #dc3545; color: white; padding: 8px 16px; border: none; cursor: pointer;">
            Sí, eliminar
        </button>
        {% if tipus == 'llibre' %}
            <a href="{% url 'detall_llibre' objecte.id %}">Cancel·lar</a>
        {% else %}
            <a href="{% url 'detall_autor' objecte.id %}">Cancel·lar</a>
        {% endif %}
    </form>
{% endblock %}
```

---

## Part 4 — Mostrar missatges flash a la plantilla base

Afegiu el bloc de missatges a `base.html`:

```html
<!-- Dins de <main>, abans del {% block content %} -->
{% if messages %}
    {% for message in messages %}
        <div style="padding: 10px; margin-bottom: 10px; border-radius: 4px;
            {% if message.tags == 'success' %}background: #d4edda; border: 1px solid #28a745;
            {% elif message.tags == 'error' %}background: #f8d7da; border: 1px solid #dc3545;
            {% else %}background: #cce5ff; border: 1px solid #004085;{% endif %}">
            {{ message }}
        </div>
    {% endfor %}
{% endif %}

{% block content %}
{% endblock %}
```

---

## Part 5 — URLs completes del CRUD

```python
urlpatterns = [
    path('', views.inici, name='inici'),
    # Llibres
    path('llibres/', views.llista_llibres, name='llista_llibres'),
    path('llibres/nou/', views.crear_llibre, name='crear_llibre'),
    path('llibres/<int:pk>/', views.detall_llibre, name='detall_llibre'),
    path('llibres/<int:pk>/editar/', views.editar_llibre, name='editar_llibre'),
    path('llibres/<int:pk>/eliminar/', views.eliminar_llibre, name='eliminar_llibre'),
    # Autors
    path('autors/', views.llista_autors, name='llista_autors'),
    path('autors/nou/', views.crear_autor, name='crear_autor'),
    path('autors/<int:pk>/', views.detall_autor, name='detall_autor'),
    path('autors/<int:pk>/editar/', views.editar_autor, name='editar_autor'),
    path('autors/<int:pk>/eliminar/', views.eliminar_autor, name='eliminar_autor'),
]
```

---

## IMPORTANT: 
Abans de fer la **part 6** es recomana fer el video. El video és per veure el que heu fet voslatres. La part 6 pot donar-vos errors i impedir-vos fer el video

## Part 6 — Ús de la IA (obligatori)

### Tasca per a la IA

Demana a la IA:

> "En el meu projecte Django tinc un repositori que fa `Autor.objects.get(id=pk)`. Refactoritza-ho per a que qualsevol error de base de dades (DoesNotExist, OperationalError, DatabaseError) sigui capturat i relançat com una excepció personalitzada específica per a cada cas. Usa el mòdul `logging` per registrar l'error original."

### Preguntes de reflexió (contestar aqui mateix)

1. Quina diferència hi ha entre `except Autor.DoesNotExist` i `except ObjectDoesNotExist`? Quan usaries cada un?
2. Per a que serveix `ProtectedError`? En quin cas surt aquest error amb el model de l'activitat?
3. `messages.success()` i `messages.error()` afegeixen missatges a una "sessió". Explica breument com funciona el sistema de sessions a Django (on es guarden les dades).
4. Prova d'eliminar un autor que té llibres associats. Que passa? Per a que serveix `on_delete=PROTECT` al model?

---

> **Autoria:** activitat elaborada pel professorat del mòdul. La versió actual s'ha revisat i ampliat amb l'ajuda d'eines d'IA generativa, a partir de les indicacions i la revisió del professor. El contingut final l'ha validat el professorat.
