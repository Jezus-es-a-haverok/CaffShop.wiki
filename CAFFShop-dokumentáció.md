# CAFF Parser
## Általános
C++-ban implementált könyvtár, melyet Python module-ként fordítunk és használunk. A Makefile-ban sok féleképpen le lehet fordítani a könyvtárat, lehet sima C++ osztott könytárként (az AFL fuzzoláshoz ez kellett), Windows-ra is lehet fordítani, de ezt nem támogatjuk. Fordításra a GCC (G++) fordítót használjuk, különböző biztonsági kapcsolók alkalmazásával (-z noexecstack -pie -D_FORTIFY_SOURCE=2 -Wl,-z,relro,-z,now -fstack-protector-all).
## Használat
A modul használatához meg kell hívni a parse függvényt a CAFF fájl tartalmával, ennek hatására a parser feldolgozza a fájlt és visszaad egy CAFF objektumot. Az objektumon az alábbi getter-ek hívhatóak az információk kinyeréséhez:

* getCode() - Hibakód, ha nem OK, akkor hiba történt.
* getCreator() - Készítő neve.
* getYear() - Készülése év.
* getMonth() - Készülés hónapja.
* getDay() - Készülés napja.
* getHour() - Készülés órája.
* getMin() - Készülés perce.
* getTags() - CIFF-ekben található tagek.
* getCaptions() - CIFF-ekben található címek.
* getThumbnail() - Az első CIFF fájlban található két RGB sorozat formájában.
* getWidth() - A kinyert kép szélessége.
* getHeight() - A kinyert kép magassága.

## Biztonsági megfontolások
A Parser-t C++-ban implementáltuk és nem C-ben, így biztonságos standard könyvtárat tudjuk használni. A heapet közvetlenül nem használjuk (csak beépített típusokkal). A parser a feldolgozás során folyamatos ellenőrzi az egyes elemek méretét és emiatt nem is olvas túl a fájlon, ha bárhol nem felel meg valami a specifikációnak, akkor hibával tér vissza.

## Működés
A Header feldolgozásával kezd, ebből kiolvas alapvető méret információkat, majd a a credits blokkot olvassa ki, ezt követően a CAFF blokkot. Egyesével végig megy a CAFF blokkban található CIFF fájlokon (az elsőből kiolvassa a képet, ha nincs benne, akkor következől, stb.). Az egyes blokkok típusának az adottnak kell lennie, a sorrend nem változhat. Az összes CIFF végolvasásra kerül, hogy ellenőrizzük a fájl helyességét, mindegyikből kimentjük a tage-eket és a caption-öket, itt se olvashatunk túl, mert ha nincs ott a megfelelő zárókarakter és túlolvasnánk a fájlon, akkor hibásnak tekintjük a fájlt.

A forrásban készültek Doxygen-hez kommentek, melyket a makefile segítségével is előállíthatunk.

A parser AFL-ben fuzzoltuk, ez kihozott egy hibát (ki maradt egy hossz ellenőrzés). Ezt javítottuk.

# Megvalósított biztonsági funkciók
- Bandit: A Bandit eszközt használtuk, hogy gyakori biztonsági hibákat keressünk a Python kódunkban. Ehhez a Bandit feldolgozza a fájlokat, és ezekből egy absztrakt szintaxisfát épít, amelyen futtatja a megfelelő pluginokat, és az eredményről egy jelentést készít. A program végleges verziójában az egyetlen talált probléma a tesztek esetén a jelszavak szövegként való tárolása volt.
- form.cleaned_data: A formok esetén a kapott adatokat a cleaned_data - form.cleaned_data: A formok esetén a kapott adatokat a cleaned_data metóduson keresztül kérjük le a kapott adatokat. Ez egyrészt alapértelmezett validációt végez, másrészt egységes formátumra hozza a beviteli mezőket, amely könnyebbé teszi a kezelésüket.
- Jelszóvalidálás: A felhasználók által használt jelszóval szemben számos követelményt állítunk:
  * A jelszó nem lehet túlzottan hasonló a személyes adatokhoz.
  * A jelszónak legalább 8 karakterből kell állnia.
  * A jelszónak nem lehet gyakran használt jelszónak lennie.
  * A jelszónak legalább 1 numerikus karaktert tartalmaznia kell.
  * A jelszónak legalább 1 nagybetűs karaktert tartalmaznia kell.
  * A jelszónak legalább 1 kisbetűs karaktert tartalmaznia kell.
  * A jelszónak legalább egy speciális karaktert tartalmaznia kell az alábbiak közül: ()[]{}|\`~!@#$%^&*_-+=;:'",<>./?
- Admin létrehozása: Admin felhasználót nem lehetséges külsősként létrehozni, csak egy már másik admin felhasználó tud létrehozni új admint.
- XSS protection: Az adatbázisból kiolvasott értékeket a {{_value_}} értékek között használva a Django automatikus HTML escaping funkciót használ, ezzel meggátolva hogy az adatbázisban tárolt kártékony kódot az oldal kódként értelmezze.
- CSRF protection:
A Django beépített védelemmel rendelkezik a legtöbb fajta CSRF támadás ellen. Ez a védelem minden POST kérésben egy secret ellenőrzésével történik, ezzel meggátolva, hogy valaki újrajátszon egy form POST műveletet, melyet egy másik felhasználó a tudomásán kívül elküldhet.
- SQL injection protection:
A Django által használt QuerySet objektumok védettek az SQL injekciók ellen, ugyanis minden lekérdezésük paraméterezéssel megy végbe. Egy lekérdezés SQL kódja független annak paramétereitől. Mivel a paramétereket felhasználók adhatják meg, egy mögöttes adatbázis driver escape-eli ezeket.
- Clickjacking protection:
A Django clickjacking elleni védelmet is tartalmaz, egy X-Frame-Options middleware formájában, amely egy azt támogató böngésző esetén képes megakadályozni, hogy egy weboldal egy frame-en belül renderelődjön.
- SSL/HTTPS:
A Django több javaslatot is tesz a webalkalmazás biztonságosabbá tételére HTTPS segítségével.
  * SECURE_SSL_REDIRECT használata, hogy a HTTP fölötti kérések átirányuljanak HTTPS-re
  * biztonságos sütik használata
  * HTTP Strict Transport Security használata

---
---
# Adminisztrációs felület

### `admin.py`

Az admin felhasználói felületet lehet ezen az oldalon definiálni. Testreszabható, hogy melyik modellek és milyen módon jelenjenek meg; mi az automatikusan megjelenített Users modellen kívül a Comment és a Caff modelleket jelenítjük meg alapértelmezett módon. 

``` 
from django.contrib import admin
from .models import Comment, CAFF

admin.site.register(Comment)
admin.site.register(CAFF)
```
Az adminisztrációs oldal felhasználói felületének elérése nem feltétlenül egyértelmű, így ezt részletesebben is kifejtjük. Új adminisztrátort csak meglévő adminisztrátor hozhat létre. Az adminisztrátori oldalt a /admin url-en lehet elérni, ahol az adminisztrátor felhasználónevével és jelszavával léphet be. Az adminisztrátori oldal működése ezen ponton túl már egyértelmű és intuitív.

---
---
# Regisztrációs és login felület
## Modellek és nézetek

### `views.py`

Itt valósul meg a felhasználó által kitöltött regisztrációs form validálása és kezelése.

```
def register(response):
if response.method == "POST":
    form = RegisterForm(response.POST)
    if form.is_valid():
        form.save()
        return redirect("/login")
else:
    form = RegisterForm()

return render(response, "register/register.html", {"form": form})
```
---
### `forms.py`

Itt definiáljuk a regisztrációs formot. 
#### `RegisterForm`
```
class RegisterForm(UserCreationForm):
    email = forms.EmailField()

    class Meta:
        model = User
        fields = ["username", "email", "password1", "password2"]
```

## Template-ek
### `register.html`
Ebben a template-ben található meg a form, amely segítségével a felhasználók regisztrálni tudnak.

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

## Tesztek

#### `register/tests.py`

Ez a fájl tartalmazza a felhaszálói felület különböző nézeteihez tartozó tesztesetek implementációját.

#### `BaseTest`

Ebben az osztályban kerül létrehozásra minden olyan változó, amely az egyes regisztrációs tesztesetek megvalósításához szükséges. Az egyes _user*_ Dictionary objektumok úgy lettek definiálva, hogy azok illeszkedjenek egy adott validációs tesztesetre.

```
class BaseTest(TestCase):
    def setUp(self):
        self.register_url = reverse('register')
        self.user = {
            'username': 'test_user',
            'email': 'test@test.com',
            'password1': 'TestPassword_1',
            'password2': 'TestPassword_1'
        }
        .
        .
        .
        self.user_password_no_symbol = {
            'username': 'test_user',
            'email': 'test@test.com',
            'password1': 'TestPassword1',
            'password2': 'TestPassword1'
        }
        return super().setUp()
```

#### `RegisterTest`

Ez az osztály tartalmazza a konkrét teszteseteket megvalósító függvényeket.

A _test_can_view_page_correctly_ függvény azt teszteli, hogy a megfelelő URL-re navigálva valóban megjelenik-e a regisztrációs felület, valamint hogy az a megfelelő HTML template-ből renderelődik.

```
class RegisterTest(BaseTest):
    def test_can_view_page_correctly(self):
        response = self.client.get(self.register_url)
        self.assertEqual(response.status_code, 200) 
        self.assertTemplateUsed(response, 'register/register.html')
        ...
```

A _test_register_success_ függvény azt teszteli, hogy amennyiben minden követelménynek megfelelnek a regisztrációs adatok, valóban sikeres-e a regisztráció. A teszt sikerességét a 302-es HTTP válasz (FOUND / REDIRECT) jelzi, ugyanis ez jelenti azt, hogy a weboldal átirányít minket a bejelentkező felületre.

```
    def test_register_success(self):
        response = self.client.post(self.register_url, self.user, format='text/html')
        self.assertEqual(response.status_code, 302) # 302 - redirected to /login - SUCCESS
```

A _test_register_fail_username_taken_ függvény azt teszteli, hogy a regisztráció valóban meghiúsul-e abban az esetben, ha a megadott felhasználónév már foglalt. Ehhez mindössze kétszer próbálunk ugyanazokkal az adatokkal regisztrálni. Itt a teszt sikerességét a 200-as HTTP válasz (OK) jelzi, ugyanis ekkor már a regisztrációs form jelezte a hibát, így nem történik átirányítás a bejelentkező felületre.

```
    def test_register_fail_username_taken(self):
        self.client.post(self.register_url, self.user, format='text/html')
        response = self.client.post(self.register_url, self.user, format='text/html')
        self.assertEqual(response.status_code, 200) # 200 - stayed at the same endpoint - FAIL
        self.assertTemplateUsed(response, 'register/register.html')
```

A _test_register_fail_short_password_ függvény validálja, hogy nem megfelelő hosszúságú jelszó megadása esetén nem megy végbe a regisztráció. A teszt kiértékelése az előző tesztesethez hasonlóan működik.

```
    def test_register_fail_short_password(self):
        response = self.client.post(self.register_url, self.user_short_password, format='text/html')
        self.assertEqual(response.status_code, 200) # 200 - stayed at the same endpoint - FAIL
        self.assertTemplateUsed(response, 'register/register.html')
```

A _test_register_fail_password_too_similar_ függvény a megadott e-mail cím és jelszó hasonlósága esetén validálja, hogy a regisztráció sikertelen.

```
    def test_register_fail_password_too_similar(self):
        response = self.client.post(self.register_url, self.user_password_too_similar, format='text/html')
        self.assertEqual(response.status_code, 200) # 200 - stayed at the same endpoint - FAIL
        self.assertTemplateUsed(response, 'register/register.html')
```

A _test_register_fail_password_no_digit_ függvény az előző tesztekhez hasonlóan validálja azt az esetet, mikor a megadott jelszó nem tartalmaz számjegyet.

```
    def test_register_fail_password_no_digit(self):
        response = self.client.post(self.register_url, self.user_password_no_digit, format='text/html')
        self.assertEqual(response.status_code, 200) # 200 - stayed at the same endpoint - FAIL
        self.assertTemplateUsed(response, 'register/register.html')
```

Nagy betűt nem tartalmazó jelszó validációja.

```
    def test_register_fail_password_no_uppercase(self):
        response = self.client.post(self.register_url, self.user_password_no_uppercase, format='text/html')
        self.assertEqual(response.status_code, 200) # 200 - stayed at the same endpoint - FAIL
        self.assertTemplateUsed(response, 'register/register.html')
```

Kis betűt nem tartalmazó jelszó validációja.

```
    def test_register_fail_password_no_lowercase(self):
        response = self.client.post(self.register_url, self.user_password_no_lowercase, format='text/html')
        self.assertEqual(response.status_code, 200) # 200 - stayed at the same endpoint - FAIL
        self.assertTemplateUsed(response, 'register/register.html')
```

Speciális karaktert nem tartalmazó jelszó validációja.

```
    def test_register_fail_password_no_symbol(self):
        response = self.client.post(self.register_url, self.user_password_no_symbol, format='text/html')
        self.assertEqual(response.status_code, 200) # 200 - stayed at the same endpoint - FAIL
        self.assertTemplateUsed(response, 'register/register.html')
```

#### `webshop/tests.py`

Ez a fájl tartalmazza a konkrét alkalmazás felhasználói felületeinek tesztjeit.

#### `DetailBaseTest`

Ebben az osztályban kerül létrehozásra minden olyan változó, amely a feltöltött CAFF fájlok részleteit mutató felületet tesztelik. Ezek többek között tartalmaznak CAFF fájl feltöltést, felhasználó létrehozását és bejelentkezést.

```

class DetailBaseTest(TestCase):
    def setUp(self):
        self.content_1 = open("example/1.caff", "rb")
        self.uploaded_file_1 = SimpleUploadedFile("example/1.caff", self.content_1.read())
        self.user = User.objects.create_user(username='admin', password='admin')
        self.c = Client()  # above, from django.test import TestCase,Client
        self.c.login(username='admin', password='admin')
        self.c.post('/webshop/upload/', {'name': 'admin', 'content': self.uploaded_file_1})
        self.caff = CAFF.objects.get(name='admin')
        self.detail_url = '/webshop/' + str(self.caff.id) + '/'
        self.download_url = '/webshop/download/' + str(self.caff.id) + '/'
        self.comment = {
            'text': 'test_comment'
        }

```

#### `DetailTest`

Ez az osztály tartalmazza a konkrét teszteseteket a CAFF részlet felülettel kapcsolatban. Az első függvény azt teszteli, hogy a felület a megfelelő URL-re navigálva valóban elérhető-e.

```
class DetailTest(DetailBaseTest):
    def test_can_view_detail_page(self):
        response = self.c.get(self.detail_url)
        self.assertEqual(response.status_code, 200)
        self.assertTemplateUsed(response, 'webshop/caff_detailView.html')
```

A _test_fail_doesnt_exist_ függvény teszteli, hogy hibás CAFF azonosító lekérésekor valóban HTTP 404 választ kapunk.

```
    def test_fail_doesnt_exist(self):
        CAFF.objects.all().delete()
        response = self.c.get(self.detail_url)
        self.assertEqual(response.status_code, 404)
```

A _test_comment_success_ függvény teszteli, hogy egy CAFF fájlhoz való hozzászólás írása sikeresen végbemegy, valamint hogy az adott szöveggel ténylegesen létrejön a Komment objektum.

```
    def test_comment_success(self):

        response = self.c.post(self.detail_url, self.comment, format='text/html')
        self.assertIsNotNone(Comment.objects.get(text=self.comment['text']))
        self.assertEqual(response.status_code, 200)
```

Az alábbi függvény egy CAFF fájl sikeres letöltését hivatott tesztelni.

```
    def test_download_success(self):
        response = self.c.get(self.download_url)
        self.assertEqual(response.status_code, 200)
```

A _test_download_fail_doesnt_exist_ teszt validálja, hogy nem létező CAFF azonosítót átadva a letöltés URL után HTTP 404 választ kapunk.

```
    def _test_download_fail_doesnt_exist_(self):
        CAFF.objects.all().delete()
        response = self.c.get(self.download_url)
        self.assertEqual(response.status_code, 404)

```

#### `UploadCAFFFormTestCase`
Ez az osztály szolgál a feltöltés tesztelésére. A setUp metódus három példa caff fájlt készít elő, illetve egy klienst, aki bejelentkezett az adataival.
```
    def setUp(self):
        self.content_1 = open("example/1.caff", "rb")
        self.content_2 = open("example/2.caff", "rb")
        self.content_3 = open("example/3.caff", "rb")
        self.uploaded_file_1 = SimpleUploadedFile("example/2.caff", self.content_1.read())
        self.uploaded_file_2 = SimpleUploadedFile("example/1.caff", self.content_2.read())
        self.uploaded_file_3 = SimpleUploadedFile("example/3.caff", self.content_3.read())
        self.user = User.objects.create_user(username='admin',
                                             password='admin')
        self.c = Client()  # above, from django.test import TestCase,Client
        self.c.login(username='admin', password='admin')

```
A test_upload_caff_1 fájl leteszteli, hogy az első példafájl sikeresen feltöltődött-e.
```
    def test_upload_caff_1(self):
        response = self.c.post('/webshop/upload/', {'name': 'admin', 'content': self.uploaded_file_1})
        self.assertEqual(response.status_code, 302)
```

A test_upload_caff_2 fájl leteszteli, hogy az második példafájl sikeresen feltöltődött-e.
```
    def test_upload_caff_2(self):
        response = self.c.post('/webshop/upload/', {'name': 'admin', 'content': self.uploaded_file_2})
        self.assertEqual(response.status_code, 302)
```

A test_upload_caff_3 fájl leteszteli, hogy az harmadik példafájl az elvárásoknak megfelelően nem töltődött fel.
```
    def test_upload_caff_3(self):
        response = self.c.post('/webshop/upload/', {'name': 'admin', 'content': self.uploaded_file_3})
        self.assertEqual(response.status_code, 200)
```

#### `LoginViewTestCase`
Ez az osztály szolgál a bejelentkezés tesztelésére. A setUp metódus az adatbázisba elment egy User objektumot az adatbázisba, és előkészít egy klienst a teszteléshez.
```
    def setUp(self):
        self.user = User.objects.create_user(username='admin',
                                        password='admin')
        self.c = Client()  # above, from django.test import TestCase,Client

```
A test_login_valid leteszteli hogy helyes adatokkal sikeres-e a bejelentkezés.
```
    def test_login_valid(self):
        response = self.c.post('/login/', {'username': 'admin', 'password': 'admin'})
        self.assertEqual(response.status_code, 302)
```

A test_login_not_validleteszteli hogy helytelen adatokkal sikertelen-e a bejelentkezés.
```
    def test_login_not_valid(self):
        response = self.c.post('/login/', {'username': 'admin', 'password': 'asd'})
        self.assertEqual(response.status_code, 200)
```

#### `UserTestCase`
Az osztály szolgál a user objektum tesztelésére. A test_create_user szolgál annak ellenőrzésére, hogy a jelszó hashelve van tárolva.
```
    def test_create_user(self):
        user = User.objects.create_user(username='john',
                                        email='jlennon@beatles.com',
                                        password='glass onion')
        self.assertEqual(user.username, "john")
        self.assertEqual(user.email, "jlennon@beatles.com")
        self.assertNotEqual(user.password, 'glass onion')

```
A test_create_same_usernames leteszteli, hogy nem lehetnek azonos felhasználók azonos username-vel.
```
    def test_create_same_usernames(self):
        user = User.objects.create_user(username='john',
                                        email='jlennon@beatles.com',
                                        password='glass onion')
        flag = False
        try:
            user2 = User.objects.create_user(username='john',
                                             email='jlennon@beatles.com',
                                             password='glass onion')
        except:
            flag = True
        finally:
            self.assertEqual(flag, True)
```

---

