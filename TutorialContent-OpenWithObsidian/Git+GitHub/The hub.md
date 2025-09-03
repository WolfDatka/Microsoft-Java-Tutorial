# Bejelentkezés
0. Nyissad meg a GitHub-ot
1. *Beállítások* > *SSH és GPG kulcsok*
2. (Jobb fent) *Új SSH kulcs*
   Azt ajánlom hogy a Címnek az ezközödet adjad meg amin van a kulcs, mivel másik eszköznél **ERŐSEN AJÁNLOTT** új kulcsot csinálni.
   Továbbá ha több oprednszered van 1-1 eszközön akkor azt is rakd oda, pl.:
   - *Laptop-ArchLinux* (I use Arch btw)
   - *PC-ArchLinux*
6. A kulcsfajta az legyen *Hitelesítési kulcs*
7. A kulcs mezőbe pedíg illeszed be a publikus kulcsodat
És kész is vagy!

# Új repo készítése
- Nyomd meg az *új* gombot, vagy menj a github.com/new címre
- Írd be az új repo nevét
- Adhatsz neki leírást
- Válaszd ki hogy publikus vagy privát legyen
  Nyilván valóan, a priváthoz csak te és akinek hozzáférést adsz férhetnek hozzá, ezért is kell ide az SSH-s bejelentkezés ([[Bejelentkezés]] + [[The hub#Bejelentkezés]]), a publikus-at bárki láthatja, leszedheti
- A többit hagyhatod ahogy van
- És létrehozás
Készen is vagy!
# Repo leszedése a mennyekből
1. Navigálj arra a helyre ahova akarod a repot leszedni, mely egy mappába fog lejönni
2. Navigálj az új repo-hoz
3. Kattints a zöld kód felíratú gombra
4. Váltsad át arra amelyik módot szeretnéd használni, a mi esetünkben SSH
5. Másoljad ki az elérési útvonalat
6. Kövesd a [[Git#Felhő használata]] részt
