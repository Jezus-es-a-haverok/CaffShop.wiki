# CAFFShop dokumentáció

**bevezető**

---

## `apps.py`

**bezeveto**

```
    from django.apps import AppConfig


    class WebshopConfig(AppConfig):
        name = 'webshop'
```

**magyarázó szöveg**

---

## `admin.py`

**bevezeto szoveg**

```
from django.contrib import admin
from .models import Comment, CAFF

admin.site.register(Comment)
admin.site.register(CAFF)
```

**magyarázó szöveg**

---

## `models.py`

Két adatbázis táblát definiáltunk. Egyik a `Comment`, másik a `Caff`.

### A `Comment` tábla oszlopai:

`class Comment(models.Model)`

- `id` - egyedi azonosító
- `image` - idegen kulcs a CAFF-ra, amihez írják a kommentet
- `user` - idegen kulcs a felhasználóra, aki írta a kommentet
- `text` - komment szövege
- `date` - komment létrehozási dátuma - típusa
- `active` - komment bool típusú mezeje, ezzel kikapcsolható a komment megjelenítése a törlése nélkül.

Az a tábla `date` és `id` alapján rendezett.  

### A `Caff` tábla oszlopai:      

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

## `urls.py`

Itt definiáltuk a CAFFShop-ban használt url-eket.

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

## `views.py`

**bevezeto szoveg**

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

### `CAFFListView`
```
    class CAFFListView(ListView):

        model = CAFF
        paginate_by = 100  # if pagination is desired

        def get_context_data(self, **kwargs):
            context = super().get_context_data(**kwargs)
            context['filter'] = CAFFFilter(self.request.GET, queryset=self.get_queryset())
            return context
```

**list magyarazo szoveg**

### `upload_caff`
```
    @login_required
    def upload_caff(request):

    ...

        return render(request, 'webshop/upload.html', {'form': form})

```

**upload magyarazo szoveg**

### `caff_detailview`
```
    @login_required
    def caff_detailview(request, id):
    ...
        return render(request, template_name, {'caff': caff,
                                               'comments': comments,
                                               'new_comment': new_comment,
                                               'comment_form': comment_form})
```
**detail magyarazo szoveg**

### `caff_download`
```
    @login_required
    def caff_download(request, id):
        template_name = 'webshop/caff_detailView.html'
        caff = get_object_or_404(CAFF, id=id)
        response = FileResponse(open("media/" + str(caff.content), 'rb'))

        return response
```

**download magyarazo szoveg**

---

## `forms.py`

Itt definiáljuk a szükséges beviteli formokat.

```
    from django.forms import ModelForm
    from .models import comment
    from .models import CAFF
```

### `CommentForm`
```
    class CommentForm(ModelForm)
        class Meta:
            model = Comment
            fields = ("text",)
```

A CommentForm létrehozza a kommenteléshez szükséges formot. Ennek egy beviteli mezője van, egy TextField, ahova a komment szövegét írjuk. Ez a kommentform a DetailView osztályon belül van felhasználva. Egy komment beküldésekor tárolódik az adatbázisban a Comment modellben a komment szövege, írója (felhasználó), mely képhez írták, beküldési idő és egy egyedi azonosítója.

### `UploadCAFFForm`
```
    class UploadCAFFForm(ModelForm)
        class Meta:
            model = CAFF
            fields = ['name', 'content']
```

Az UploadCAFFForm létrehozza feltöltéshez szükséges formot. Ebben a formban meg kell adni egy `textField`-ben a feltölteni kívánt CAFF nevét (`name` field), és tallózni kell egy fájlt(`content` field). **és ezt nem tudom pontosan.**

---

## `filters.py`

Itt definiáljuk a szükséges szürőket a lista nézet kereséseihez.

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

**filterek magyarazo szoveg**

---

## `tests.py`

**tesztek bevezeto**

```
kódblokkok
```

**magyarázó szöveg**

---
