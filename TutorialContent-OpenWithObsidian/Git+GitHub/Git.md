# Fontos tudnivalók
- A repo, ág és egyéb Git-tel kapcsolatos állománynak **NE** tartalmazzon ékezet vagy szóközt, ez alól kivétel a commit üzenez, mely tartalmazhat bármit, de ajánlott angol ábécé-t használni, elméletileg maga a Git UTF-8-at használ viszont ki tudja hogy külömböző kliensek és felhők mit és mit nem támogatnak 🤷
# Repo készítése
`git init <repoNév>`
- Ezzel készítesz egy új repo-t
- A repo olyan mintha 1-1 projekt lenne
# Struktúra
- Menjél bele ebbe az új repo-ba
- Ha megnézed mi van benne, semmit nem látsz, viszont ha bekapcsolod a rejtett állományok kiírását akkor láthatsz egy *.git* mappát. Ez tartalmaz mintent erröl a repo-ról, ebben vannak az elmentett verziók az ágak, stb., viszont ezzel neked nem igazán kell foglalkoznod
# Alapok
## Stage
- Készíts egy fájlt aminek az a neve, hogy "*tracked*"
- Futtassad a `git status` parancsot, ez kiírja hogy milyen változások történtek
- a `git add <mitKövessen>` paranccsal adod meg, hogy mit/miket mentsen el ebben a verzióban, vagyis stage-eljük azokat az állományokat.
  Altalában `git add .` parancsot használunk, ez minent stage-el.
- Készítsen még egy fájlt, melyenek neve legyen "*ninja*"
- Futtassa a `git add tracked` parancsot, ezzel elkezdi követni a "*tracked*" nevezetű fájlt
## Commit
- a `git commit -m "<üzenet>"` paranccsal véglegesíted ezt a verziót
- (az üzenet általában kötelező dolog)
- Futtassad a `git commit -m "my first commit"` parancsot
- Most töröljed ki mindkét állományt és commit-olj, bármilyen üzenettel
- És írjad be hogy `git log`, ezzel látod az eddigi commit-okat
- Minden commit-nak van egy hash-e, hogy mindeggyiknek külömbőző azonosítója lehessen
- Másold ki az első commit-odnak azonosítóját
- ('q' billentyűvel tudsz kilépni)
- Futtassad a `git checkout <commitAzonosító>` parancsot, mellyel átmész arra a verzióra
- És ha megnézed most ott van az az állomány amit hozzáadtunk ahoz a verzióhoz, viszont a ninja nincs ott
- Ha vissza szeretnél menni a legújjabb verzóhoz, akkor a `git switch "master"`
# Ágak
## Struktúra
- Mivel szoftvert általában nem lináris módon fejlesztik, ezért lettek ezek az úgynevezett ágak(branch).
- Szerintem kicsit könnyebb úgy elképzelni, hogy minden ág az egy másik univerzum, amiben azt csinálsz amit szeretnél és amikor ott kész van amit csináltál, akkor összerakod a fő ággal.
- Az alap/fő ág-nak, általában "*master*" a neve
- Példa: Mikor készíteni szeretnél mondjuk egy CanSat projekter akkor:
	- Kell egy ág a weboldal-ra
	- Egy ág a műholdnak a programozására
	- És egy az adatbázis kezelés elkészítésére
## Új ág
- Új ág készítéséhez futassad a `git branch "<újÁgNév>"` parancsot
- Készítsél egy "*almafa*" ágyat
- Nézzed meg az ágakat a `git branch` paranccsal
- Az új ágba, vagy "univerzumba" átlépéshez a `git checkout "<ágNév>"` parancsot használhatja (ne menj **még** át)
- Ebben az új ágban azt csinálsz amit akarsz, saját "történelme" van (ha már az univerzumos metafórát elkezdzük)
## Ágak eggyesítése
### Előkészítés
- Készítsed el ezeket az új állományokat:
	- Fájl: "*File0*"
	- Mappa: "*Mappa0*"
	- Fálj > "*Mappa0*" (mivel az üres mappákat nem menti el): "*MappaFile0*"
- És commit-áljad a változtatásokat
- Most lépj át az "*almafa*" ágra
- Ahogy láthatod, nincs itt semmi, mivel egy másik "univerzum", ahol még semmi sem történt
- Itt készítsed el ezeket az új állományokat:
	- Fájl: "*File1*"
	- Mappa: "*Mappa0*", "*Mappa1*"
	- Fájl > "*Mappa0*": "*MappaFile1*"
	- Fájl > "*Mappa1*": "*MappaFile0*"
- És commit-áljad a változtatásokat
- Lépjél vissza a "*master*" ágra és ha megnézed nincsennek ott az állományok amiket a másik ágban csináltunk
- Változtassunk ezen, mivel mondjuk azt hogy az kész van
### Akció
- Amikor ősszesíteni szeretnél kettő ágat, akkor:
  1. Lépjél abba az ágba **amelyikBE** szeretnéd a másik ágat rakni
  2. Használd a `git merge "<ágNév>" -m "<commit üzenet>"` parancsot
  3. Adjál megy egy commit üzenetet, mivel ez készíteni fog egy új commit-et 
- Szóval ezzel a procedúra segítségével eggyesítsed az "*almafa*" árat a "*master*" ágba, ha kell segítség:
	1. Lépj át a "*master*" ágba:
	   `git checkout master`
	2. Eggysítsed a kettőt:
	   `git merge "almafa" -m "valami"`
# Merge conflict
Csak hadjad ott az egészet és érintsél meg valami zöldet. 🤷
# Felhő használata
## Repo leszedése
0. Szerezz hozzáférést a felhődhőz: [[Bejelentkezés#Felhős]]
1. Szerezd meg az elérési útvonalat
2. Használd a `git clone <elérésiÚtvonal>` parancsot
   Ha nem a repo-nak a nevé-t szeretnéd használni a mappanévnek, akkor egy szóközzel elválasztva odaírhatsz egy mappanevet
## Változtatások fel/le töltése
### Feltöltés
- Ha csináltál dolgokat lokálisan akkor gyakran érdemes feltölteni, hogyha átmegy egy tornádó a házadon és elrepül a géped akkor meglegyen minen
- A feltöltést a `git push -u origin <ágNév>` paranccsal teheted
### Letöltés
- Amikor sikerült megtalálnod a géped a romok között akkorra már valószínűleg mások már raktak fel új dolgokat
- Az új dolgokat úgy töltheted le hogy a `git pull origin <ágnév>` parancsot futtatod
# ITT A VÉGE?
**Nem**, méghozzá van **még egy** epizód, mely a [[Git használat VSCode-dal]]-t tanítja meg, ez sokkal könnyebb mint a terminálos, de szerintem igazán előnyös a terminálos változtatot tudni használni
