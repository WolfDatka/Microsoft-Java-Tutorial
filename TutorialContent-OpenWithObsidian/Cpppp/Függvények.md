# Alapok
**Itt lesznek az [[Osztályok]] fejezethez vagy is az osztályok-hoz hivatkozások, viszont azok most nem lényegesek, jelenleg a függvényeket tanuljad**

- A függvények is rendkívülien hasonlítanak a Python-hoz, viszont mint minen alacsonny és legtöbb közép szintű nyelvnél (C# azt középnek szoktam vallani) meg kell adni fajtákat
```csharp
public static void Println(string input = "[WRN] NothingToPrint") {
	Console.WriteLine(input);
}
```
- Ezt a függvényt a *Program* osztályba tettem
- A `public` kulcsszó azért van, hogy bárhol, az osztályon kívül is lehessen használni
  Bár ha a *main* függvényben használjuk akkor nem kell, viszont most a tanítás miatt odaraktam
- A `static` kulcsszó azért szügséges mivel nem függ az obijektumosított alakjától az osztálynak
- A `void` kulcsszó az határozza meg hogy mit ad vissza a függvény, mivel most semmit, ezért használjuk a `void` "*típust*"
- A *Println* a függvénynév
- Aztán a zárójelben vannak a paraméterek (vesszőkkel kell elválasztani többet)
  Ott is meg kell adni a:
	- Fajtát
	- Nevet
	- **Opcionálisan** hogyha nem kap, akkor mi legyen az alap amit használ, ezt az `=`
- És ahogy látható itt a nem `:` van mint a Python-ban, hanem `{}`, ezek között minden a függvénybe tartozik, még az is ami nincs eleget behúzva (, nem úgy mint Python-ban)
# Adatok visszaadása a függvényből
- Erre több módszer is van
- Vannak olyan helyzetek amikor teljesen mindegy melyiket használod, viszont vannak olyan esetek amikor nem mindegy

```csharp
int Foo(int bar) {...}
int result = Foo(input);
```
- Leghasonlóbb a Python-hoz
---
```csharp
void Foo(ref int bar) {...}

int result = 5;
Foo(ref result);
```
- Beadod a változódnak a referenciáját
- A változódnak inicializálva **kell** lennie
- A függvényben amikor változtatod, akkor ugyan azt változtatod ami be lett adva, akkor is ha más a neve a függvényben
- **Nem kell** értéket adni a függvényben a változónak
---
```csharp
void Foo(out int bar) {...}

int result;
Foo(out result);
```
- Majdnem ugyanaz mint a referenciás, viszont csak példányosítva kell lennie, nem feltétlenül kell inicializálva
- Valami értéket **kell** adni neki a függvényben
## Példák ha nem érted miért kellenek külömbözők
- Az alap az azért kell mert hát az az alap
- A referenciás arra kell ha be szeretnél adni egy adatot és azt módoítani, pl:
```csharp
void TimesTwo(ref int val) {
	val *= 2;
}

int sum = 5;
Foo(ref sum);
// sum == 10 ✅
```
- Az `out`-os módszer egy minimálisan komplikáltabb
- Vagy speciális esetekben használjuk, amikor nem olyan sintaxis formában van egy része a programnak, hogy lehessen valamibe belerakni, pl: biztonságos átalakítás:
```csharp
if (int.TryParse("123", out int result)) {
    Console.WriteLine(result);
}
```
- Vagy a függvénynek valamilyen más értéket kell visszaadni, viszont több dolgot:
  (És itt mondjuk `true`-t kell visszaadnia a függvénynek amikor nem volt az a felhasználó és újjat csinál)
```csharp
bool TryGetUser(out User user) {
    // Kereső logika
    user = new User(); // Nem talát létező felhasználót, újjat csinál
    return true;
}
```
- Vagy ha egy nagy adatmennyiséget kell be/ki adnod egy függvényből:
```csharp
int[] data = {...} // nagy mennyiségű adat pl: 1 GiB

void Foo(<in/out/ref>) {...} // Valamelyik az in/out/ref közül
Foo(<in/out/ref>);
```
- Ezek azért kellenek nagy adatmennyiségeknél, mivel ha csak simán rakod bele akkor az egészről kell csinálnia egy másolatot, ez nem is csak a teljesítményt csökkenti, hanem a memóriafogyasztást is megnöveli
- Tehát az `in`-nel beadottat nem fogod tudni a függvényben módosítani, az `out`-ot csak akkor használjad ha nagy adatmennyiséget szeretnél készíteni és azt kiadni és ha valami nagy adatmennyiséget szertetnél bekapni amit módisít a függvény akkor kell `ref`-et használni
