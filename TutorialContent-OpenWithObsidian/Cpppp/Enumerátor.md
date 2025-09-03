- (Igazábol egy speciális osztály, melyben csak konstans mezők vannak)
- Olyan mint egy konstans tömb, vagy ha társítasz értékeket (mindjárt nézzük), akkor konstans szótár
- Úgy képzeld el, hogy van egy listád melyen vannak választások, viszont ne értsed félre, ez nem egy tömb vagy lista
- Legkönnyebb úgy elmagyarázni, hogy mutatok egy példát:
```csharp
  enum Day {
	Monday,
	Tuesday,
	Wednesday,
	Thrusday,
	Firday,
	Saturday,
	Sunday,
}
```
- Arra filgyelj, hogy nem "*Days*"-nek neveztem el, mivel ezek csak választások és amikor használni szeretnéd, akkor valamelyik napról beszélsz, nem az összesről, pl.:
 ```csharp
 Day today = Day.Monday;
 ```
- Úgy is használhatod mint egy szótárat, hogy vannak értékek kapcsolva a választásokhoz, mondjuk fel vannak sorolva a bolygók a naptól, és az van hozzátársítva, hogy hanyadik a naptól: 
```csharp
enum Planet {
	Mercury = 0,
	Venus   = 1,
	Earth   = 2,
	Mars    = 3,
	Jupiter = 4,
	Saturn  = 5,
	Uranus  = 6,
//	Neptune = 7, ezt direkt kihagyom, mivel a következő példához így jobb
//  Pluto = nem bolygó,
}
```
- Figyelj arra, hogyha beállítod, mondjuk a *Mercury*-t *1*-re, akkor az utána lévő elemek onnan folytatják, tehát a Venus az *2* lesz
- Arra figyelj, hogy ha mondjuk feljebb vitted a 3. elemnél *4*-re, akkor késöbb arra, vagy annál lejjebb ne vigyed mert akkor 2 ugyanolyan elem lessz és valamelyiket kapd, de valaószíűleg lesz belölle baj
- Mit mondanál hogyha azt mondanám, hogyha megnézzük, hogy mi van a *Planet* enumerátorban az ugyanaz mint az előző (*Day*) enumerátor tartalma:
```csharp
Convert.ToInt32(Planet.Mercury) == Convert.ToInt32(Day.Monday) ✅
```
(A `Convert.ToInt32()` függvény csak átalakítja `int` tipusúvá amit beleraksz (ha persze lehetséges))
- És még egy utolsó megemlíteni való:
  Az `enum` alapból int-et használ, viszont ezt meg tutod változtatni (**de csak más számprimitívre**).
  Ez arra lehet jó, ha mondjuk egy nagyon hatékony programot akarsz készíteni, és az enumerátorodnak nincs sok tagja, akkor beállíthatod egy kissebb primitívre pl.:
```csharp
enum Day : byte {
	Monday,
	Tuesday,
	Wednesday,
	Thrusday,
	Firday,
	Saturday,
	Sunday,
}
```
(még így is lehetne 255 opció benne (ha nem állítassz át semmit))
