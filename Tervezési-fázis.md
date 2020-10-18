# Funkcionális követelmények
A szoftver egy CAFF fájlok megosztására használható webszolgáltatás, melyben a regisztrált felhasználók tölthetnek fel és le CAFF (CrySys Animation File Format) típusú fájlokat. A zavartalan működést adminisztrátorok segítik elő. Az alábbiakban láthatóak a követelmények összefoglalva:
* Felhasználóknak kell tudni regisztrálni és belépni
* A felhasználóknak kell tudni CAFF fájlt feltölteni, letölteni, keresni
* A felhasználóknak kell tudni CAFF fájlhoz megjegyzést hozzáfűzni
* A rendszerben legyen adminisztrátor felhasználó, aki tud adatokat módosítani, törölni

Az alábbi ábrán látható, hogy az egyes felhasználók milyen tevékenységeket tudnak elvégezni:
![Felhasználó use-case diagram](https://user-images.githubusercontent.com/49396951/96350875-2a9ea900-10b8-11eb-9823-1e2f1bb11b13.png)

Az alábbi ábrán az admnisztrátorok esetében látható ugyanaz, kibővítve a csak általuk elvégezhető műveletekkel:
![Adminisztrátor use-case diagram](https://user-images.githubusercontent.com/49396951/96350897-486c0e00-10b8-11eb-88c6-05666b92325b.png)

# Biztonsági követelmények és célok
Annak érdekében, hogy az egyes felhasználók adatai és a CAFF fájlok és a hozzájuk tartozó adatok biztonságban legyenek, meghatároztunk biztonsági követelményeket szabályok formájában, melyek betartatása a rendszer feladata.
## Bizalmasság (confidentiality)
* A felhasználók személyes adatait (e-mail cím, felhasználónév, jelszó) csak ők maguk, illetve az adminisztrátorok ismerhetik meg. Az adminisztrátorok számára biztosítani kell az adatok megismerhetőségét, hiszen fel kell tudniuk venni a felhasználóval a kapcsolatot.
* A felhasználók a feltöltött CAFF fájloknak csak az előnézeti képét láthatják, illetve a hozzájuk fűzött megjegyzéseket felhasználónévvel.
* Az adminisztrátorok olvashatják a naplófájlokat.

## Integritás (integrity)
* Az adminisztrátor törölheti és módosíthatja a CAFF fájlokhoz fűzött megjegyzéseket.
* Az adminisztrátor módosíthatja a felhasználók személyes adatait.
* Az adminisztrátor törölheti a feltöltött CAFF fájlokat.
* Az adminisztrátor törölheti a felhasználói fiókot.

## Autentikáció (authentication)
* A felhasználók és adminisztrátorok csak bejelentkezés után használhatják az alkalmazást.
* A felhasználók csak regisztráció után jelentkezhetnek be.
* Adminisztrátori fiókot csak adminisztrátorok hozhatnak létre. (Kezdetben van egy beépített adminisztrátor.)

## Autorizáció (authorization)
* Az adatok módosítása, törlése adminisztrátori szerepkörhöz kötött tevékenység.

## Auditálás (auditing)
* A felhasználók és adminisztrátorok tevékenységet naplózni kell.

# Threat assessment
Ezen fejezet részletezi a lehetséges támadásokat és a biztonsági intézkedéseket, melyekkel védekezhetünk ellenük.
## Assetek megállapítása
* Fizikai assetek: Hardver ahol a CAFF fájlokat és személyes adatokat tároljuk, webszerver
* Emberi assetek: Felhasználók és adminisztrátorok
* Logikai assetek: CAFF fájlok, személyes adatok

Az alábbi ábrán látható az egyes komponensek közötti kommunikáció, piros szaggatott vonallal jelölve a bizalmi határokat:
![Adatfolyam-ábra](https://user-images.githubusercontent.com/49396951/96346652-4183d200-109d-11eb-8def-18c0910a3c63.png)

## Támadó modell kidolgozása
### Lehetséges támadások:
* A felhasználó megpróbálja módosítani vagy törölni a saját, vagy egy másik felhasználó megjegyzéseit, pedig azt csak adminisztrátor teheti meg.
* A felhasználó megpróbálja törölni a saját, vagy egy másik felhasználó feltöltött CAFF fájljait, pedig azt csak adminisztrátor teheti meg.
* A felhasználó megpróbálja módosítani a saját, vagy egy másik felhasználó személyes adatait, pedig azt csak adminisztrátor teheti meg.
* A felhasználó megpróbálja törölni a saját, vagy egy másik felhasználó fiókját, pedig azt csak adminisztrátor teheti meg.
* A felhasználó megpróbál belépni másik felhasználó fiókjába és megtekinteni a személyes adatait, pedig azt csak az adminisztrátor teheti.
* A felhasználó megpróbálja a törölni, olvasni vagy módosítani a naplófájlt.
* Az adminisztrátor megpróbálja a törölni vagy módosítani a naplófájlt.
* A felhasználó támadást indít az adatbázis vagy webszerver ellen, annak működésének megakadályozása érdekében.
* Támadó megpróbál hozzáférést szerezni a rendszer egy részéhez vagy egészéhez, vagy megpróbálja elérhetetlenné tenni mások számára.

## Szükséges biztonsági funkcionalitások
A felhasználóknak különböző jogosultsági körei vannak, ennek az ellenőrzése a műveletek végrehajtása előtt történik meg. Az adminisztrátorok tevékenységét nem igazán korlátozzák a biztonsági követelmények: hozzáférhetnek személyes adatokhoz, adminisztrátori fiókokat hozhatnak létre, törölhetnek adatokat, moderálhatnak. Az ő (és a többi felhasználó) elszámoltathatóságához fontos a tevékenységek naplózása.

A felhasználók személyes adatait és az autentikációhoz szükséges jelszót védenünk kell szivárgás és illetéktelen hozzáférés ellen. Ezért a személyes adatokat titkosítanunk kell tárolás és átvitel során, a jelszavakat pedig biztonságosan kell tárolnunk (hashelés és sózás). A felhasználói fiókok biztonságához jelszó policy-t dolgozunk ki (pl. hány és milyen típusú karakterből álljon a jelszó, milyen gyakran kelljen cserélni).

# Architektúratervek
### Az interface leírása:
* **Felhasználói fiók létrehozása:** Felhasználói fiókot hozunk létre a felhasználóknak, amelyet használva a későbbiekben beléphetnek.

* **Felhasználói fiók törlése:** Egy felhasználói fiókot minden adatával együtt törlünk az adatbázisból. A felhasználó által feltöltött CAFF fájlok megmaradnak a rendszerben.

* **Bejelentkezés:**  A felhasználó név és jelszó megadása után a rendszer ellenőrzi azok helyességét és bejelentkezteti a felhasználót/admin-t sikeresség esetén.

* **Kijelentkezés:** A felhasználók ezen az interfészen tudják befejezni a munkamenetüket.

* **Felhasználói adat módosítása:** Az adminisztrátor ezen az interfészen képes megváltoztatni a felhasználókhoz tartozó személyes adatokat.

* **Felhasználói adat lekérdezése:** A felhasználók személyes adatait lekérdezheti ezen az interfészen keresztül az adminisztrátorok.

* **CAFF fájlok feltöltése:** A felhasználó vagy az adminisztrátor CAFF fájlokat töltenek fel,  ami során a Parser ellenőrzi a feltöltendő fájlt.

* **CAFF fájlok törlése:** Az adminisztrátor törli a rendszerből az adott CAFF fájlt.

* **CAFF fájlok letöltése:** A felhasználó letölti a kívánt CAFF fájlt, ami során a Parser validálja a letöltendő fájlt.

* **CAFF fájlok böngészése:** A felhasználók ezen az interfészen képesek az elérhető CAFF fájlok előnézeti képét megtekinteni, valamint keresni azok között.

* **Megjegyzés írása a CAFF fájlokhoz:** Egy CAFF fájlhoz egy felhasználó vagy egy adminisztrátor megjegyzést ír

* **Adminisztrátor felvétele:** Egy adminisztrátor regisztrál egy új adminisztrátori fiókot.

### A komponensek leírása:

* **Felhasználó kezelő:** Az összes, felhasználókkal kapcsolatos művelet elvégzéséért felelős. Kezeli a felhasználói adatbázist.

* **Felhasználói adatbázis:** A felhasználók adatait tárolja.

* **Fájlkezelő:** Az összes, CAFF fájllal kapcsolatos művelet elvégzéséért felelős, a CAFF parser-t használja a fájlok feldolgozására, a felhasználó kezelőt a szerepkörök lekérésére (felhasználó nem törölhet).

* **CAFF parser:** A CAFF fájlokat dolgozza fel: előállítja az előnézeti képet, kiszedi a META adatokat, validálja a fájlt.

* **Kép adatbázis:** A CAFF fájlokat tárolja.

* **Napló:** A fájlkezelő és a felhasználó kezelő számára szolgáltat központi naplózást.

Az alábbi ábrán látható a komponens diagram, a biztonságkritikus részek megjelölésével:
![Komponensdiagram](https://user-images.githubusercontent.com/49396951/96347973-c83cad00-10a5-11eb-93f2-abf27b7080c4.png)

# A rendszer viselkedése
A viselkedés ábrázolásához szekvencia diagramokat készítettünk a komplexebb use-case-ek lezajlásának bemutatásához, melyeket az alábbi ábrákon szemléltetünk.

### Bejelentkezés:
![seq-belepes](https://user-images.githubusercontent.com/49396951/96367246-f4f7cf80-114c-11eb-9bf1-b127da59bfee.png)

### CAFF fájl feltöltése:
![seq-feltoltes](https://user-images.githubusercontent.com/49396951/96367250-f6c19300-114c-11eb-9ff0-e977692a1284.png)
Egy fájl letöltése nagyon hasonlóan zajlik le, azzal a különbséggel, hogy sikeres validáció után a felhasználó megkapja az adatbázisból a kért CAFF fájlt.

### CAFF fájl törlése:
![seq-torles](https://user-images.githubusercontent.com/49396951/96367253-f7f2c000-114c-11eb-8cc4-838e073252f1.png)

# Felhasznált technológiák
A CAFF fájl feldolgozását megvalósító CAFF Parser alkalmazást teljesítmény-megfontolási okokból C++ nyelven implementáljuk. Az alkalmazás többi részét Python nyelven implementáljuk, tervezetten a django környezetet használva.
Az adatbázist Postgres adatbázis-kezelő rendszerrel valósítjuk meg, amely relációs sémát és SQL nyelvet használ.
A naplózást Syslog protokollon keresztül valósítjuk meg.

# Tesztelési terv
## Funkcionális tesztek
A funkcionális tesztekhez Python nyelven a unittest könyvtárat tervezzük használni.
Az alkalmazás funkcionalitásának legkisebb egységeit (mint például egy CAFF fájl létezésének ellenőrzése) unit testekkel ellenőrizzük. A komponenseket, mint például a CAFF parser, komponens tesztekkel ellenőrizzük. Az alkalmazás összetett működését végezetül manuális rendszerteszttel ellenőrizzük.

## Biztonsági tesztek
A biztonságkritikus működés ellenőrzésére Python nyelven a bandit könyvtárat tervezzük használni, amely jelentést készít a talált biztonsági résekről, fuzzinghoz pedig a Python Fuzz Testing Tools könyvtárai közül választunk.

A C Parser biztonságkritikus működésének tesztelését fuzzolással (afl) és a memóriakezeléssel kapcsolatos hibák keresésével (valgrind) tervezzük végezni.

Az adatbázist és a naplófájlt önmagában nem teszteljük, csak a többi komponenssel való interakció során.
