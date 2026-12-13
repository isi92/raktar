# Raktárkezelő – Android (APK)

Az offline raktár-app (www/index.html) becsomagolva Android alkalmazásnak.
Az adatok a telefonon maradnak, internet nélkül működik.

## APK előállítása – telepítés nélkül, a GitHubbal

1. Készíts egy ingyenes fiókot a github.com-on, és hozz létre egy új, **privát** tárolót (repository).
2. Töltsd fel ennek a mappának a teljes tartalmát (a `.github` mappával együtt!).
   Weben: "Add file → Upload files", húzd be az összes fájlt és mappát.
3. Nyisd meg az **Actions** fület → "APK építése" → **Run workflow**.
   (Feltöltéskor magától is elindul.) Kb. 5–10 perc.
4. A lefutott feladat alján, az **Artifacts** résznél töltsd le a `raktarkezelo-apk` fájlt,
   csomagold ki: benne van az `app-debug.apk`.
5. Másold a telefonra, nyisd meg, engedélyezd az ismeretlen forrásból való telepítést.

## Fontos tudnivalók

- Az adatok a telefon tárhelyén vannak. Az app törlése/újratelepítése **mindent töröl**,
  ezért a Profil → "Biztonsági mentés letöltése" gombbal rendszeresen mentsd el a JSON-t.
- Vonalkód-olvasás: az első használatkor a Google ML Kit modul letöltődik (egyszeri internet kell).
- Az alapértelmezett belépés: Admin / admin1234 – az első belépés után változtasd meg a jelszót.
- Ez egy "debug" APK: saját használatra jó, Play Áruházba nem tölthető fel.

## Az app módosítása

Csak a `www/index.html` fájlt kell cserélni, majd újra feltölteni – a GitHub új APK-t épít.
