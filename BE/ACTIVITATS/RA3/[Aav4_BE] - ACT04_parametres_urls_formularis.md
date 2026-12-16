# ACT04 — Paràmetres URL, formularis i validació


## MÒDUL: Desenvolupament Sostenible d'Aplicacions Web (DSAW)

RA3. Escriu blocs de sentències embeguts en llenguatges de marques, seleccionant i utilitzant les estructures de programació.

## RECURSOS

 - [RA1_RA2_RA3_RA4_RA5_RA6]-django_mvt_teoria

## CONDICIONS DE TREBALL

 - Treball individual.
 - NO es permet l'ús d'IA en aquesta activitat (menys part 6).
 - Github:
   - Seguir en el repositori creat en l'anterior activitat.
   - Situar-se a la branca **mvt_Aav3** i crear una branca de nom **mvt_Aav4** (git branch mvt_Aav4) i ubicar-se a la branca (**git switch mvt_Aav4**). És **important** fer tota la feina d'aquesta activitat a la branca indicada.
   - Al acabar l'activitat, fusionar la branca **mvt_Aav4** a la branca **main** del github.    
   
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

- [ ] El formulari de creació de llibres funciona amb validació d'ISBN
- [ ] El formulari d'edició pre-omple les dades i guarda els canvis
- [ ] La cerca per títol i filtre per estat funcionen
- [ ] Els errors de validació es mostren correctament a la plantilla
- [ ] La branca `mvt_Aav4` és a GitHub i s'ha fusionat a la branca main.
- [ ] El fitxer de l'activitat conté les respostes a les preguntes.
- [ ] Enllaç video entregat.


## Objectius

- Usar paràmetres a les URLs (`<int:pk>` i/o `<str:text>`)
- Crear formularis amb ModelForm i validació personalitzada
- Usar expressions regulars per validar camps de text
- Implementar les operacions Create i Update del CRUD

---

## Part 1 — Formulari de creació de llibres

### 1.1 Crear forms.py

```python
# catalog/forms.py
from django import forms
from django.core.validators import RegexValidator
from .models import Llibre, Autor, Categoria

class LlibreForm(forms.ModelForm):
    class Meta:
        model = Llibre
        fields = ['titol', 'isbn', 'any_publicacio', 'autor', 'categories', 'estat', 'pagines']

        widgets = {
            'titol': forms.TextInput(attrs={
                'class': 'form-input',
                'placeholder': 'Títol del llibre'
            }),
            'isbn': forms.TextInput(attrs={
                'class': 'form-input',
                'placeholder': '978XXXXXXXXXX'
            }),
            'any_publicacio': forms.NumberInput(attrs={
                'class': 'form-input',
                'min': '1000',
                'max': '2099'
            }),
            'autor': forms.Select(attrs={'class': 'form-select'}),
            'categories': forms.CheckboxSelectMultiple(),
            'estat': forms.RadioSelect(),
            'pagines': forms.NumberInput(attrs={'class': 'form-input', 'min': '1'}),
        }

        labels = {
            'titol': 'Títol',
            'isbn': 'ISBN',
            'any_publicacio': 'Any de publicació',
            'pagines': 'Nombre de pàgines',
        }

    def clean_isbn(self):
        isbn = self.cleaned_data.get('isbn')
        validator = RegexValidator(
            regex=r'^\d{13}$',
            message='L\'ISBN ha de tenir exactament 13 dígits numèrics'
        )
        validator(isbn)
        # Verificar unicitat (excloure l'actual en cas d'edició)
        qs = Llibre.objects.filter(isbn=isbn)
        if self.instance.pk:
            qs = qs.exclude(pk=self.instance.pk)
        if qs.exists():
            raise forms.ValidationError('Aquest ISBN ja existeix al catàleg')
        return isbn

    def clean_any_publicacio(self):
        any_pub = self.cleaned_data.get('any_publicacio')
        if any_pub < 1000 or any_pub > 2099:
            raise forms.ValidationError('L\'any ha d\'estar entre 1000 i 2099')
        return any_pub
```

### 1.2 Formulari d'autor

Primer, afegiu el camp `pseudonim` al model `Autor`:

```python
# catalog/models.py — model Autor
pseudonim = models.CharField(max_length=100, unique=True, null=True, blank=True)
```

```bash
python manage.py makemigrations
python manage.py migrate
```

> El pseudònim és opcional (`blank=True`) però no es pot repetir (`unique=True`). Cal `null=True` perquè els autors sense pseudònim es guardin com a `NULL` i no com a text buit (`''`): dos `NULL` no es consideren iguals, però dos `''` sí, i el segon autor sense pseudònim donaria error de duplicat.

Després, creeu el formulari:

```python
class AutorForm(forms.ModelForm):
    telefon_contacte = forms.CharField(
        required=False,
        validators=[
            RegexValidator(
                regex=r'^\+?[0-9]{9,15}$',
                message='Format de telèfon invàlid (ex: +34600000000)'
            )
        ],
        label='Telèfon de contacte'
    )

    class Meta:
        model = Autor
        fields = ['nom', 'cognom', 'pseudonim', 'nacionalitat', 'data_naixement']
        widgets = {
            'data_naixement': forms.DateInput(attrs={'type': 'date', 'class': 'form-input'}),
        }

    def clean(self):
        # super().clean() executa el clean() del ModelForm (la classe pare) i retorna cleaned_data.
        # Només hi ha els camps que han passat la seva validació: per això es fa servir .get().
        cleaned_data = super().clean()
        nom = cleaned_data.get('nom', '')
        cognom = cleaned_data.get('cognom', '')
        if nom.lower() == cognom.lower():
            raise forms.ValidationError('El nom i el cognom no poden ser iguals')
        return cleaned_data
```

> **Recordeu:** el criteri del curs és que els `RegexValidator` van als camps del **model** (teoria §12). Tot i així, segons les necessitats del projecte, és viable declarar un camp només al `ModelForm`, com `telefon_contacte`, quan el valor s'ha de validar però **no cal guardar-lo a la BD** (per exemple: "repeteix la contrasenya" o "accepto les condicions"). Aquests camps es validen i queden a `cleaned_data`, però `form.save()` no els desa perquè el model no els té.

### 1.3 Prova: per què cal `super().clean()`

Aquesta prova no cal documentar-la ni s'avalua: serveix per entendre què fa `super().clean()`.

1. Creeu dos autors amb el **mateix pseudònim**. Què passa?
2. A `AutorForm.clean()`, canvieu `cleaned_data = super().clean()` per `cleaned_data = self.cleaned_data` i torneu a crear un autor amb un pseudònim repetit. Què passa ara?
3. Torneu a posar `cleaned_data = super().clean()`.
4. Creeu dos autors **sense** pseudònim. Hi ha cap error?

> **Per què passa:** el `clean()` de `ModelForm` (dins de Django, no al vostre codi) és qui activa la comprovació dels camps `unique=True` del model. Si sobreescriviu `clean()` sense cridar `super().clean()`, el formulari no comprova el pseudònim i l'error arriba a la base de dades en fer `form.save()` (`IntegrityError`, error 500).

---

## Part 2 — Vistes de creació i edició

```python
# catalog/views.py
from django.shortcuts import render, redirect, get_object_or_404
from django.http import Http404
from .forms import LlibreForm, AutorForm
from .models import Llibre, Autor
from . import services

def crear_llibre(request):
    if request.method == 'POST':
        form = LlibreForm(request.POST)
        if form.is_valid():
            form.save()
            return redirect('llista_llibres')
    else:
        form = LlibreForm()
    return render(request, 'formulari_llibre.html', {
        'formulari': form,
        'accio': 'Afegir nou llibre'
    })

def editar_llibre(request, pk):
    llibre = get_object_or_404(Llibre, id=pk)
    if request.method == 'POST':
        form = LlibreForm(request.POST, instance=llibre)
        if form.is_valid():
            form.save()
            return redirect('detall_llibre', pk=pk)
    else:
        form = LlibreForm(instance=llibre)
    return render(request, 'formulari_llibre.html', {
        'formulari': form,
        'accio': f'Editar: {llibre.titol}'
    })
```

---

## Part 3 — Plantilla del formulari

`catalog/templates/formulari_llibre.html`:

```html
{% extends 'base.html' %}

{% block content %}
<h1>{{ accio }}</h1>
<form method="POST">
    {% csrf_token %}
    {{ formulari.as_p }}
    <button type="submit">Guardar</button>
</form>
{% endblock %}
```

- `{{ formulari.as_p }}` mostra cada camp dins d'un `<p>`, amb la seva etiqueta (`label`) i el seu `widget`.
- Si el formulari té errors, `as_p` els mostra a sobre del camp que ha fallat. Hi surten els camps obligatoris buits i també els missatges dels `RegexValidator` del model (per exemple, l'ISBN incorrecte).
- La mateixa plantilla serveix per crear i per editar: el títol surt de la variable `accio` que li passa la vista.

### Opcional — Plantilla amb estils

Aquesta part **no és obligatòria**. És per a qui vulgui veure com es controla a mà l'aspecte del formulari des de les plantilles de Django. Si la proveu, substituïu el contingut de `formulari_llibre.html` per aquest:

```html
{% extends 'base.html' %}

{% block title %}{{ accio }}{% endblock %}

{% block content %}
    <h1>{{ accio }}</h1>

    {% if formulari.errors %}
        <div class="errors" style="background: #fee; border: 1px solid red; padding: 10px; margin-bottom: 15px;">
            <strong>Hi ha errors al formulari:</strong>
            {{ formulari.non_field_errors }}
        </div>
    {% endif %}

    <form method="POST">
        {% csrf_token %}

        {% for field in formulari %}
            <div style="margin-bottom: 15px;">
                <label for="{{ field.id_for_label }}">{{ field.label }}</label>
                {{ field }}
                {% if field.errors %}
                    <ul style="color: red; margin-top: 4px;">
                        {% for error in field.errors %}
                            <li>{{ error }}</li>
                        {% endfor %}
                    </ul>
                {% endif %}
            </div>
        {% endfor %}

        <button type="submit">Guardar</button>
        <a href="{% url 'llista_llibres' %}">Cancel·lar</a>
    </form>
{% endblock %}
```

Fixeu-vos en tot el que cal fer per canviar només l'aspecte: recórrer els camps un per un amb `{% for field in formulari %}`, escriure l'etiqueta, el camp i els errors de cada camp, i posar els estils dins de l'HTML. Amb les plantilles de Django, donar estil a un formulari és laboriós. Quan es treballa amb JavaScript al client (com fareu a la part de frontend), aquesta mena de coses (mostrar l'error al costat del camp, pintar-lo de vermell, amagar-lo quan es corregeix…) és molt més senzilla.

---

## Part 4 — Cerca per títol (paràmetre GET)

### 4.1 Vista amb cerca

```python
def llista_llibres(request):
    cerca = request.GET.get('q', '')
    estat_filtre = request.GET.get('estat', '')

    llibres = services.obtenir_tots_els_llibres()

    if cerca:
        llibres = llibres.filter(titol__icontains=cerca)
    if estat_filtre:
        llibres = llibres.filter(estat=estat_filtre)

    context = {
        'llibres': llibres,
        'cerca': cerca,
        'estat_filtre': estat_filtre,
        'estats': Llibre.Estat.choices,
    }
    return render(request, 'llista_llibres.html', context)
```

### 4.2 Formulari de cerca a la plantilla

```html
<form method="GET" action="{% url 'llista_llibres' %}">
    <input type="text" name="q" value="{{ cerca }}" placeholder="Cercar per títol...">
    <select name="estat">
        <option value="">Tots els estats</option>
        {% for valor, etiqueta in estats %}
            <option value="{{ valor }}" {% if estat_filtre == valor %}selected{% endif %}>
                {{ etiqueta }}
            </option>
        {% endfor %}
    </select>
    <button type="submit">Cercar</button>
    {% if cerca or estat_filtre %}
        <a href="{% url 'llista_llibres' %}">Netejar filtres</a>
    {% endif %}
</form>
```
> **Un detall que pot confondre:**  
Aquest formulari és HTML pur: no és un `forms.Form` ni un `ModelForm` de Django. No es valida amb `is_valid()` ni té `cleaned_data`: la vista llegeix directament `request.GET`. Per a una cerca senzilla no cal res més. Els formularis de Django es fan servir per crear i editar llibres, perquè allà sí que cal validar les dades.

> **Com es connecta amb la vista:**  
Cada `name` de l'HTML es converteix en una clau de `request.GET`:  
`input name="q"`       →  /llibres/?q=django   →  request.GET.get('q', '')     → cerca  
`select name="estat"`  →  &estat=prestat       →  request.GET.get('estat', '') → estat_filtre  
La vista llegeix els dos valors, filtra els llibres i els torna a enviar a la plantilla dins del context (`cerca`, `estat_filtre`). Aquesta última part és important per entendre el formulari.

**Les parts més difícils del formulari:**  
1. `action="{% url 'llista_llibres' %}"`
El formulari s'envia a la mateixa vista que mostra la llista. No hi ha cap vista de "cerca" a part: `llista_llibres` fa les dues feines. Si arriba sense paràmetres, mostra tots els llibres. Si arriba amb q o estat, els filtra.

2. `value="{{ cerca }}"`
Serveix perquè el text no s'esborri després de cercar. Quan l'usuari prem "Cercar", la pàgina es torna a carregar de zero. Sense aquest value, el quadre de text sortiria buit i l'usuari no sabria què ha cercat. La vista li torna el text a la variable cerca i la plantilla el posa al quadre.

3. `{% for valor, etiqueta in estats %}`
És la part que més costa. estats és Llibre.Estat.choices, que és una llista de tuples: 
[('disponible', 'Disponible'), ('prestat', 'Prestat'), ('reservat', 'Reservat'), ('baixa', 'Baixa')]

A cada volta del bucle, la tupla es separa en dues variables:
- valor ('prestat'): el que es guarda a la BD i viatja a la URL;
- etiqueta ('Prestat'): el que veu l'usuari al desplegable.

Per tant, el bucle genera aquest HTML:

`<option value="disponible">Disponible</option>`  
`<option value="prestat">Prestat</option>`  
...

Els estats no s'escriuen a mà a l'HTML: surten del model. Si demà s'hi afegeix un estat nou, apareix sol al desplegable.

4. `{% if estat_filtre == valor %}selected{% endif %}`
És el mateix que el punt 2, però per al desplegable: fa que l'opció triada continuï seleccionada després de cercar. Per a cada opció es compara el valor amb el que ha triat l'usuari. Si coincideixen, s'escriu selected dins de l'`<option>`, i el navegador mostra aquella opció marcada.

---

## Part 5 — Actualitzar urls.py

```python
urlpatterns = [
    path('', views.inici, name='inici'),
    path('llibres/', views.llista_llibres, name='llista_llibres'),
    path('llibres/<int:pk>/', views.detall_llibre, name='detall_llibre'),
    path('llibres/nou/', views.crear_llibre, name='crear_llibre'),
    path('llibres/<int:pk>/editar/', views.editar_llibre, name='editar_llibre'),
    path('autors/', views.llista_autors, name='llista_autors'),
    path('autors/<int:pk>/', views.detall_autor, name='detall_autor'),
]
```

---

## IMPORTANT: 
Abans de fer la **part 6** es recomana fer el video. El video és per veure el que heu fet voslatres. La part 6 pot donar-vos errors i impedir-vos fer el video

## Part 6 — Ús de la IA (obligatori)

### Tasca per a la IA

Demana a la IA:

> "Crea'm un formulari de Django per a un model `Autor` que validi que el nom i cognom nomes continguen lletres (sense números), que la data de naixement sigui anterior a l'any 2005, i que el camp nacionalitat tingui un select amb 5 opcions. Mostra el `forms.py` complet."

### Preguntes de reflexió (contestar aqui mateix)

1. Quan es fa la validació al servidor amb `is_valid()`, en quin ordre s'executen els mètodes `clean_camp()` i `clean()`? Quina diferència hi ha entre els dos?
2. El formulari usa `{% csrf_token %}`. Busca i explica per a que serveix CSRF i quin atac prevé.
3. La IA ha usat expressions regulars? Si sí, explica la regex que ha usat per validar que nomes hi hagi lletres.
4. Prova d'enviar el formulari sense dades obligatòries. On es mostren els errors? Com es pot mostrar un error específic d'un camp al costat d'aquell camp (no al principi del formulari)?

---

---

> **Autoria:** activitat elaborada pel professorat del mòdul. La versió actual s'ha revisat i ampliat amb l'ajuda d'eines d'IA generativa, a partir de les indicacions i la revisió del professor. El contingut final l'ha validat el professorat.
