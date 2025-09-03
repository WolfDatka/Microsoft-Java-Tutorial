# Program kezdőpont
- A C++++-ban is csinálhatod azt mint a Python-ban, hogy csak úgy beraksz a semmi közepére egy parancsot és működik, viszont itt ez **rendkívülien** nem ajánlott, mivel késöbb lehetnek bajok ha így használod, mivel nem ilyen használatra lett csinálva
- Mivel (ha elolvastad a [[Cpppp/! KEZDJ_ITT !#Története]] részt, akkor tudhatod, hogy) a C és Java programozási nyelvek voltak az alapjai a C#-nak, ezért, mint azoknál is, kell egy bemeneti (kezdő) pont a programunknak, ez a `Main` függvény.
- Tehát mindíg amikor kezdesz egy új programot, ennek kell alapból lennie a fő fájlod tartalmának:
```csharp
using System;

class Program {
	public static void Main(string[] args) {
		Console.WriteLine("Hello, World!");
	}
}
```
- Igen kell az egész, a *Program* osztály, a `using` meg a `public static void Main(string[] args)` és persze a "*Hello, World!*"-del kezdés!
# Hasznos tudás a könnyebben tanulás
- Már most elmondom hogy amikor írsz ki valamit a konzolra:
  Console.WriteLine(\<string>);
- Amikor szeretnél valami változót belerakni, a szövegbe, ezt Python-ban az *fstring* segítségével teheted könnyen, itt az ennek megfelelő a `$"Valami szöveg, {változó}"`, mely pontosan ugyanúgy működik mint a Python *fstring*, csak '*f*' helyett '*$*' van
- Amikor olvasgatod a tutorial-t, azt ajánlom, hogy ne csak olvassad, hanem csináld is amiket látsz, **SŐT** ne csak azt csináld, hanem próbálj valami mást is csinálni, hogy jobban megmaradjon, pl.: a változóknál ne csak 1-1 számot csinálj, hanem nagyobb, kissebb fajtákat, nézd meg mi történik ha kimész a tárolásképes intervallumából, mivel így megismerkedsz, hogy milyen hibaüzeneteket kapsz és késöbb, amikor ténylegesen csinálsz valamit, akkor már láttál ilyet, tudod mi a baj
# *Ajánlott* Tanulási sorrend
1. Tanuljad meg a [[Változók]] fejezetből:
   [[Változók#Primitív változók]]
   [[Enumerátor]]
   [[Változók#String (karakterlánc)]]
2. [[Segédlap#Konzol be-ki]]
3. Majd folytassad a [[Matematikai és logikai számolás]]okkal
   (Egész)
4. Ez után menjél az [[Irányítási folyamok]] fejezetre
   (Egész)
5. Még eléggé szükséges a [[Tömb, Dinamikus tömb és Szótárak]] fejezet is
6. Most gyakoroljál egy kicsit: [[Gyakorlás00]]
7. Következőnek a [[Függvények]]et tanuljad meg, melyek elengedhetetlenek a programozáshoz
8. Folytassad az [[Osztályok]] fejezettel
9. 