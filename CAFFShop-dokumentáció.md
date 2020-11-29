# CAFFShop dokumentáció

bevezető

# Biztonsági funkciók
- CAFFparser: beolvasott bájtok méretének ellenőrzése, afl, valgrind
- Bandit: A Bandit eszközt hassználtuk, hogy gyakori biztonsági hibákat keressünk a Python kódunkban. Ehhez a Bandit feldolgozza a fájlokat éss ezekből egy absztrakt szitaxisfát épít, amelyen futtatja a megfelelő pluginokat, és az eredményről egy jelentést készít. A program végleges verziójában az egyetlen talált probléma a tesztek esetén a jelszavak szövegként való tárolása volt.
- form.cleaned_data: A formok esetén a kapott adatokat a cleaned_data metóduson keresztül kérjük le a kapott adatokat. Ez egyrészt alapértelmezett validációt végez, másrészt egységes formátumra hozza a beviteli mezőket, amely könnyebbé teszi a kezelésüket.
- Jelszóvalidálás: A felhasználók által használt jelszóval szemben számos követelményt állítunk:
  * A jelszó nem lehet túlzottan hasonló a személyes adatokhoz.
  * A jelszónak legalább 8 karakterből kell állnia.
  * A jelszónak nem lehet gyakran használt jelszónak lennie.
  * A jelszónak legalább 1 numerikus karaktert tartalmaznia kell.
  * A jelszónak legalább 1 nagybetűs karaktert tartalmaznia kell.
  * A jelszónak legalább 1 kisbetűs karaktert tartalmaznia kell.
  * A jelszónak legalább egy speciális karaktert tartalmaznia kell az alábbiak közül: ()[]{}|\`~!@#$%^&*_-+=;:'",<>./?
- Admin létrehozása: Admin felhasználót nem lehetséges külsősként létrehozni, csak egy már másik admin felhasználó tud létrehozni új admint.
- XSS protection: Az adatbázisból kiolvasott értékeket a {{_value_}} értékek között használva a Django automatikus HTML escaping funkciót használ, ezzel meggátolva 
- CSRF protection
- SQL injection protection
- Clickjacking protection
- session security

---
---
# Adminisztrációs felület

### `admin.py`

Az admin felhasználói felületet lehet ezen az oldalon definiálni. Testreszabható, hogy melyik modellek és miylen módon jelenjenek meg, mi az automatikusan megjelenített Users modellen kívül a Comment és a Caff modelleket jelenítjük meg alapértelmezett módon. 

``` 
from django.contrib import admin
from .models import Comment, CAFF

admin.site.register(Comment)
admin.site.register(CAFF)

```
Az adminisztrációs oldal felhasználói felülete elérése nem feltétlenül egyértelmű, így ezt részletesebben is kifejtjük. Új adminisztrátort csak meglévő adminisztrátor hozhat létre. Az adminisztrátori oldalt a /admin url-en lehet elérni, ahol az adminisztrátor felhasználónevével és jelszavával léphet be. Az adminisztrátori oldal működése ezen ponton túl már egyértelmű és intuitív.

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

Itt soroljuk fel a különböző felhasználói felületek logikáját.
A `login_required` annotáció biztosítja, hogy az adott nézet csak bejelentkezés után válik megtekinthetővé.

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
        if request.method == 'POST':
           form = UploadCAFFForm(request.POST, request.FILES)
        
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

Itt definiáljuk a szükséges beviteli formokat. 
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

Az UploadCAFFForm létrehozza feltöltéshez szükséges formot. Ebben a formban meg kell adni egy `textField`-ben a feltölteni kívánt CAFF nevét (`name` field), és tallózni kell egy fájlt(`content` field).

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

A különböző `view`-k különböző html Template-eket használnak fel a böngészőben megjelenített végleges elrendezés elkészítéséhez.

#### `caff_list.html`

Ez a Template felelős azért, hogy a listanézetünk rácsos szerkezetben megjelenjen.

---

#### `caff_detailView.html`

A detailView Template-ben meghivatkozunk minden szükséges metaadatot a CAFF-ról, hogy meg tudjuk jeleníteni, valamint ezek után definiálunk még felületet a letöltésre, visszalépésre és komment írásra. A komment beviteli mező előtt listázzuk az összes képhez tartozó kommentet.

---

#### `upload.html`

A felhasználók ebben a nézetben tölthetnek fel CAFF fájlokat.

---
---