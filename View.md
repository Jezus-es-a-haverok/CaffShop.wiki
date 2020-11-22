### RegistrationView: ANDRÁS
* felhasználónév megadás
* jelszó megadás kétszer (erősség validációja)
* sikeres regisztráció esetén be is lép, és ListView jelenik meg
* sikertelen, ha foglalt a felhasználónév, vagy gyenge a jelszó

### LoginView: ANDRÁS
* mezei bejelentkező oldal felhasználónév/jelszó mezőkkel
* bejelentkezés után ListView
* regisztráció gomb

### ListView: BENCE és SOMA
* thumbnailek egymás alatt listában
* előnézeti kép mellett a feltöltéskor megadott CAFF neve és a creator neve
* szövegmező kereséshez
* feltöltés gomb, UploadView-ra visz át

### DetailView: LÁSZLÓ
* külön view a CAFF előnézeti képének kinagyítva
* itt már minden metaadatot kiírunk
* letöltés

### UploadView: DONÁT
* a CAFF nevének szövegdoboz
* tallózás a képnek
* itt szintén visszajelzés a sikeres feltöltésről, utána a feltöltött CAFF DetailView-ja