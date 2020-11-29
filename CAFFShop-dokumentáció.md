# CAFFShop dokumentáció

bevezető

## Django architektúra

valami

---
## Django működés

valami

---
## Django biztonsági funkciói

valami

---
## Django könyvtárak

valami

---
---
# Adminisztrációs felület
## Modellek és nézetek
### `valami.py`

valami

```
    kódhelye
```
---

## Template-ek
### `valami.html`

valami

```
    kódhelye
```
---
---
# Regisztrációs és login felület
## Modellek és nézetek
### `valami.py`

fdasfsdafa

```
    kódhelye
```
---

## Template-ek
### `valami.html`
asdffdafsd

```
    kódhelye
```
---
---

# Felhasználói felület
## Modellek és nézetek
### `apps.py`

**magyarázó szöveg

```
from django.apps import AppConfig

class WebshopConfig(AppConfig):
    name = 'webshop'
```
---

### `admin.py`

**magyarázó szöveg

```
from django.contrib import admin
from .models import Comment, CAFF

admin.site.register(Comment)
admin.site.register(CAFF)
```
---

### `models.py`

Két adatbázis táblát definiáltunk, melyekben a CAFF-okat, illetve a kommenteket tároljuk.

#### A `Comment` tábla oszlopai:

`class Comment(models.Model)`

- `id` - egyedi azonosító
- `image` - idegen kulcs a CAFF-ra, amihez írják a kommentet
- `user` - idegen kulcs a felhasználóra, aki írta a kommentet
- `text` - komment szövege
- `date` - komment létrehozási dátuma - típusa
- `active` - komment bool típusú mezeje, ezzel kikapcsolható a komment megjelenítése a törlése nélkül.

Ez a tábla `date` és `id` alapján rendezett.  

#### A `Caff` tábla oszlopai:      

`class CAFF(models.Model)`

- `id` - egyedi azonosító
- `user` - idegen kulcs a felhasználóra, aki feltöltötte a CAFF-ot
- `creator` - a CAFF készítője
- `creation_date` - a CAFF készítésének dátuma
- `upload_date` - a CAFF feltöltési dátuma
- `name` - a CAFF feltöltéskor megadott neve, a felhasználó adja meg
- `content` - a CAFF fájl
- `thumbnail` - a CAFF előnézeti képe
- `captions` - a CAFF CIFF-jeinek `caption`-jei
- `tags` - a CAFF CIFF-jeinek `tag`-jei

Ez a tábla `upload_date` szerint rendezett.  

---

### `urls.py`

Itt definiáltuk a CAFFShop-ban használt url-eket. Mindegyik nézethez adunk egy szabályt, ahogyan az url-jét megkapja.

``` 
    from django.urls import path  
    from django.contrib.auth.decorators import login_required  
    from . import views

    urlpatterns = [  
        path('', login_required(views.CAFFListView.as_view), name='webshop'),  
        path('upload/', views.upload_caff, name='caff-upload'),  
        path('<id>/', views.caff_detailview, name='caff_detailView'),  
        path('download/<id>/', views.caff_download, name='caff_download')  
    ]
```
- `localhost:8000/webshop/` url alatt érhető el az adatbázisunk tartalma listázott formában
- `localhost:8000/webshop/upload/` url alatt tölthetünk fel
- `localhost:8000/webshop/{{ CAFF.id }}/` url alatt érhetők el a részletes nézetei a CAFF-oknak
- `localhost:8000/webshop/download/{{ CAFF.id }}/` url alatt indítjuk el az adott CAFF letöltését
---

### `views.py`

Felsoroljuk a használni kívánt `view`-khoz szükséges `import`-okat. Például a _CAFFparser_-ünket, a modelleket és egyéb **Django** specifikus dependenciákat.

```
    from django.utils import timezone
    from django.views.generic.list import ListView
    from django.views.generic.detail import DetailView
    from django.contrib.auth.decorators import login_required
    from .filters import CAFFFilter
    from .models import CAFF
    from .models import Comment
    from django.http import HttpResponseRedirect
    from django.http import FileResponse
    from django.shortcuts import render, get_object_or_404
    from .forms import UploadCAFFForm
    from .forms import CommentForm
    import datetime
    from PIL import Image
    from django.core.files import File as DjangoFile
    import numpy as np
    import sys
    import io
    sys.path.append("../lib")
    import libcaffparser
```

#### `CAFFListView`

A `CAFFListView` létrehozza azt a nézetet, amiben felsoroljuk a `CAFFFilter` által megszűrt CAFF fájlokat.

```
    class CAFFListView(ListView):

        model = CAFF
        paginate_by = 100  # if pagination is desired

        def get_context_data(self, **kwargs):
            context = super().get_context_data(**kwargs)
            context['filter'] = CAFFFilter(self.request.GET, queryset=self.get_queryset())
            return context
```
#### `upload_caff`

Ebben a nézetben felhasználjuk az `UploadCAFFForm`-ot és a tallózott fáljt átfuttatva a _CAFFparser_-ünkön mentjük az adatbázisba, a belőle kinyert metaadatokkal együtt.

```
    @login_required
    def upload_caff(request):

    ...

        return render(request, 'webshop/upload.html', {'form': form})

```
#### `caff_detailview`

Ebben a nézetben megjelenítünk minden információt az adott CAFF fáljról, valamint a hozzáfűzött kommenteket. A nézetben a `CommentForm` segítségével komment is hozzáfűzhető a CAFF-hoz.

```
    @login_required
    def caff_detailview(request, id):

    ...

        return render(request, template_name, {'caff': caff,
                                               'comments': comments,
                                               'new_comment': new_comment,
                                               'comment_form': comment_form})
```
#### `caff_download`

Ez a nézet csupán elindítja a letöltést. Nem tartozik hozzá külön Template.

```
    @login_required
    def caff_download(request, id):
        template_name = 'webshop/caff_detailView.html'
        caff = get_object_or_404(CAFF, id=id)
        response = FileResponse(open("media/" + str(caff.content), 'rb'))

        return response
```
---

### `forms.py`

Itt definiáljuk a szükséges beviteli formokat. Importáljuk a szükséges modelleket és a **Django** specifikus dependenciát.

```
    from django.forms import ModelForm
    from .models import comment
    from .models import CAFF
```

#### `CommentForm`
```
    class CommentForm(ModelForm)
        class Meta:
            model = Comment
            fields = ("text",)
```

A CommentForm létrehozza a kommenteléshez szükséges formot. Ennek egy beviteli mezője van, egy TextField, ahova a komment szövegét írjuk. Ez a kommentform a DetailView osztályon belül van felhasználva. Egy komment beküldésekor tárolódik az adatbázisban a Comment modellben a komment szövege, írója (felhasználó), mely képhez írták, beküldési ideje és egy egyedi azonosítója.

#### `UploadCAFFForm`
```
    class UploadCAFFForm(ModelForm)
        class Meta:
            model = CAFF
            fields = ['name', 'content']
```

Az UploadCAFFForm létrehozza feltöltéshez szükséges formot. Ebben a formban meg kell adni egy `textField`-ben a feltölteni kívánt CAFF nevét (`name` field), és tallózni kell egy fájlt(`content` field). **és ezt nem tudom pontosan.**

---

### `filters.py`

Itt definiáljuk a szükséges szűrőket a lista nézet kereséseihez. A `CAFFListView` használja fel a listázásnál.

```
    import django_filters
    from .models import CAFF

    class CAFFFilter(django_filters.FilterSet):
        class Meta:
            model = CAFF
            fields = {
                'creator': ['icontains'],
                'name': ['icontains'],
            }
````
---

### `tests.py`

magyarázó szöveg

```
kódblokkok
```
---

## Template-ek

A különböző `view`-k különböző Template-eket használnak fel a böngészőben megjelenített végleges elrendezés elkészítéséhez.

### `caff_list.html`

Ez a Template felelős azért, hogy a listanézetünk rácsos szerkezetben megjelenjen.

```
    <style type="text/css">
        a.upload {
            display: inline-block;
            margin-bottom: 15px;
            font-size: larger;
        }
        ul {
            list-style-type: none;
            padding: 0;
            margin: 0 auto;
            text-align: center;
        }
        li {
            margin-top: 5px;
            margin-bottom: 15px;
        }
        ul>div {
            display: inline-block;
            vertical-align: top;
            padding: 20px;
        }
        img {
            max-height: 200px;
            width: auto;
        }
    </style>

    {% extends "base_generic.html" %}
    {% load bootstrap %}

    {% block content %}
    <h1>CAFF files</h1>

    <div class="container">

        <form method="GET">
            <a class="upload" href="/webshop/upload/">Upload new CAFF</a>
            {{ filter.form|bootstrap }}
            <button type="submit" class="btn btn-primary">Search</button>
        </form>

        <ul>
        {% for caff in filter.qs %}
            <div>
                {% if caff.thumbnail == None %}
                    <img src="" alt="itt kene lennie a kepnek">
                {% else %}
                    <img src="{{ caff.thumbnail.url }}" alt="itt kene lennie a kepnek">
                {% endif %}
                <li>{{ caff.name }} - {{ caff.creator }}</li>
                <a class="btn btn-primary  btn-lg" href="/webshop/{{ caff.id }}/ ">Details</a>
            </div>
        {% empty %}
            <li>No CAFF files yet.</li>
        {% endfor %}    
        </ul>

    </div>
    {% endblock %}
```
---

### `caff_detailView.html`

A detailView Template-ben meghivatkozunk minden szükséges metaadatot a CAFF-ról, hogy meg tudjuk jeleníteni, valamint ezek után definiálunk még felületet a letöltésre, visszalépésre és komment írásra. A komment beviteli mező előtt listázzuk az összes képhez tartozó kommentet.

```
    {% extends "base_generic.html" %}
    {% load crispy_forms_tags %}

    {% block content %}
    <h1>{{ caff.name }}</h1>
    <p>Uploader: {{ caff.user }}</p>
    <p>Upload date: {{ caff.upload_date }}</p>
    <p>Creator: {{ caff.creator }}</p>
    <p>Creation date: {{ caff.creation_date }}</p>

    <p>
         {% if caff.thumbnail == None %}
                <img src="" alt="itt kene lennie a kepnek">
            {% else %}
                <img src="{{ caff.thumbnail.url }}" alt="itt kene lennie a kepnek">
            {% endif %}
    </p>

    <a class="btn btn-primary  btn-lg" href="/webshop/download/{{ caff.id }}/ ">Download</a>
    <a class="btn btn-primary  btn-lg" href="/webshop/">Back</a>

    {% for comment in comments %}
            <div class="comments" style="padding: 10px;">
              <p class="font-weight-bold">
                  {{ comment.user }}
                <span class=" text-muted font-weight-normal">
                 {{ comment.date }}
               </span>
             </p>
             {{ comment.text| linebreaks }}
           </div>
    {% endfor %}

    <div class="card-body">
            <h3>Leave a comment</h3>
            <form method="post" style="margin-top: 1.3em;">
            {{ comment_form.as_p }}
            {% csrf_token %}
            {{ form|crispy }}

            <button type="submit" class="btn btn-primary  btn-lg">Submit</button>
        </form>
    </div>
{% endblock %}
```
---

### `upload.html`

asdfjlédsaélfdsaklfdasjkjfasdkadflsésjlkfdajklsdfakljdasfé

```
    {% extends "base_generic.html" %}

    {% block content %}
    <form method="POST" enctype="multipart/form-data">
        {% csrf_token %}
        {{form.as_p}}
    
        <input class="btn btn-primary" type="submit" name="Upload" />
    </form>
    {% endblock %}
```
---
---