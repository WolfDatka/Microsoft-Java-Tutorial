# Projekt generálása
## Általános
- Nem ajánlom, mint bármilyen másik programozási nyelvben sem, hogy space vagy speciális karaktereket használj, nem bíztos hogy minden oprendszer, projektfajta, stb. támogatja
## Windows
Windows-on én mindíg is a Visual Studio-t használtam, szóval itt most annak a lépéseit írom le, viszont ha a terminálos módszert szeretnéd, akkor kövessed a [[#Linux]] részt
0. Legyen telepítve, szükséges bővítményekkel ellátva és elindítva a Visual Studio
   ([[Telepítés]]), valami ilyesmit kéne látnod:![[Screenshot 2025-07-09 101711.png]]
1. Nyomj rá az *új projekt készítése gombra*
2. Felül, a kereső mező alatt vannak szűrők, szűrjél rá ezekre:
   - Nyelv: *C#*
   - Projektfajta: *konzol*
   És keressed meg a *Konzol App*ot, viszont figyelj arra, hogy mi most **nem a .NET keretrendszereset** használjuk!
0. Válaszd ki és nyomj rá hogy következő
1. Nevezzed el, "*HelloWorld*"-nek
2. Válasszad ki hogy hova szeretnéd rakni
3. Hadjad a *Megoldás nevet* ugyan arra mint a Projekt név
	és én azt be szoktam kapcsolni azt hogy ugyan abba a mappába rakja a *Megoldás*t mint a Projektet
	(ez a megkülömböztetés azért van mert ha ezt nem nyomod be akkor 1 *Megoldás*ban lehet több Projekt is, viszont ha több dolgot szeretnék összekapcsolni, akkor általában külön *Megoldás*t is csinálok neki)
4. Kattints a következő gombra sé hadjál mindent úgy ahogy van és fejezzed be az *Elkészítés* gombbal
   Vársz pár évet amíg legenerálja a dolgokat
5. Most van 2 opciód a program futtatására:
   - Fent rányomsz a zöld elindítás gombra (amelyik mellet(jobbra) ott van a projekt neve)
   - Megnyitsz egy terminált ott ahol van a programod forrása és futtatod a `dotnet run` parancsot, bár Windows-on preferált a Visual Studio-s gombos megoldás
[[#Folytatás]]
## Linux
0. Ellenőrizzed le hogy meg van e a `dotnet` parancs, csak írjad be a terminálba és ha valami ilyesmit ír vissza, akkor valószínűleg minden csodás:
```shell
	Usage: dotnet [options]
	Usage: dotnet [path-to-application]
	
	Options:
	  -h|--help         Display help.
	  --info            Display .NET information.
	  --list-sdks       Display the installed SDKs.
	  --list-runtimes   Display the installed runtimes.
	
	path-to-application:
	  The path to an application .dll file to execute.
  ```
1. `dotnet new <projektFajta> -n "<projektnév>"`
   Mi valószínűleg csak is `console` fajta applikációkat foguk csinálni, viszont itt lehet kicserélni mondjuk `unity`(játék motor), `maui`(platform-független felhasználói felület), `worker`(háttéri dolgozó), stb. fajtákat csinálni. (Unity projekt csinálására én azt ajánlom, hogy hadjad hogy a Unity generálja le)
2. Csinálj egy konzol applikációt, "*HelloWorld*" névvel és nyissad meg VSCode-dal
3. A projektmappában futtathatod a `dotnet run` paranccsal a programodat,
   Vagy VSCode-ban is futtathatod a futtató gombbal
[[#Folytatás]]
# Folytatás
És elméletileg látnod kéne hogy valahol kiírja, hogy "*Hello, World!*"

Mielött elkezdünk ténylegesen programozni, meg kell tudnod a C++++ *szintaxis*át, ezt az [[Tanulás]] fejezetben teheted
