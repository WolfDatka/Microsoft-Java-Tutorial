# Setup
- Nyissad meg a VSCode-ot
- Töltsed le a ["*Git Graph*"](https://marketplace.visualstudio.com/items?itemName=mhutchie.git-graph) nevezetű bővítményt (logo:
  ![[Pasted image 20250708163926.png]])
- Bal oldalt meg fog jelenni (vagy már ott volt) egy hasonló, csak szürke ikon, kattints rá
	- Ha klónozni szeretnél, akkor valószínűleg be kell majd jelentkezned és ott láthatod a repo-idat, vagy beírhatsz oda a repo elérési tutát (web-es URL, nem SSH)
	  (Én általában terminálból klónozom le SSH-val és utána azt a mappát nyitom meg VSCode-dal)
	  És válasszad ki hova rakja
# Használat
- Amikor változtatsz valamit, akár állományt, akár tartalmat, megjelennek a változtatások ebben a fülben
- Ha magára a változtatások lenyílókára viszed a kurzorod, jobb oldalt láthatod az opciókat, melyek ugyan azok mint minden eggyes állománnyal, az a külömbség hogy ez az összesre egyszerre hat
## Opciók
- Változtatások megnyitása: Ez arra jó hogy megnézzed milyen változtatásokat végeztél el, esetleg bizonyosokat visszacsinálni
- A változtatások eldobása: A legutolsó elmentett verzióra vissza lépés
- Változtatások szinpadozása (stage): Ez igazából a `git add .` parancs
## Commit
- Amikor hozzáadtál változtatásokat felélénkedik a commit gomb, ez ugyan az mint a `git commit -m "<üzenet>"`, az üzenetet vagy a gomb feletti mezőbe adod meg, vagy ha üresen hagyod akkor felugrik egy ablak ahova beírhatod
## Felhő használata
Amikor felnyomta a változtatásás a barátod a tornádó elött akkor felment a GitHub szervereire és a VSCode bizonyos időtartamonként megkérdezi a szervert, hogy van e változtatás, ha van akkor a commit gomb (ha nincs semmi a színpadra rakva) szinkronizálásra vált, ezt megnyomva a *push* és a *pull* is lefut. Amikor lokálisan csináltál változtatásokat, ugyan ez a gomb fog megjelenni
## Ágkezelés és verzióváltás
Nagyon boldog lehetsz, mivel itt egy rendkívülien szép és egyszerű kezelőfelületet tudsz használni
- Ha meg van nyitva a verziókezelés fül, felül a cím alatt, a változtatások ablak címsorában van egy *Git Graph megnézése* gomb, az ikonja nagyon hasonlít a fülnek az ikonára, arra rákattintasz
- Itt nagyon egyszerűen úgy válthaszt ágat, hogy duplán rákattintassz, nyomsz egy enter-t és már ott is vagy
- Időutazni meg úgy tudsz hogy jobbkattintasz valamely verzióra és *checkout...* gombot megnyomod, hasonlóan mint az ágváltásnál és nyomsz egy enter-t

És naggyából ennyit kell tudnod az átlagos használathoz
