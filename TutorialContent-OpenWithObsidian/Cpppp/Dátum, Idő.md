A dátumot és időt egy osztályba rakják
# Példányosítás
```csharp
DateTime sometime;
```
# A jelenlegi idő lekérése:
```csharp
DateTime now = DateTime.Now;       // Helyi idő
DateTime utcNow = DateTime.UtcNow; // általános koordinált idő
```
# Saját értékekkel idő obijektum készítése:
```csharp
DateTime specificDate = new DateTime(2023, 10, 5, 14, 30, 0);
DateTime parsedDate = DateTime.Parse("2023-10-05T14:30:00");
```
# Specifikus adat kikérése az obijektumból 
([[Segédlap#Tárolt adatok (tagok)]])
```csharp
DateTime currentDate = DateTime.Now;
Console.WriteLine($"Év: {currentDate.Year}, Hónap: {currentDate.Month}");
```
- Ha a programod valamely részének működés függ az időtől, akkor elég fontos tudnod, hogy mennyi időzónára vagy az UTC-től, ez megnézheted a következő módon:
```csharp
DateTimeOffset now = DateTime.Now;
Console.WriteLine("UTC időzóna: " + currentUtc.Offset.Hours);
```
- Ahogy láthatod egy új fajtát kell használni (*DateTimeOffset*), ez igazából ugyan olyan mint a sima, csak benne van az UTC-től való elcsúszás
# Sajátos szöveges forma
```csharp
string formattedDate = birthdate.ToString("yyyy-MM-dd HH:mm:ss");
Console.WriteLine(formattedDate); // Output: "1990-06-15 20:30:45"
```
- Próbáljad ki saját formátummal
- Nézheted hogy vannak nagy és kis betűk, honnan tudod melyik mit jelent?
  Onnan, hogy amikor a kissebb mértékegységtől (legkissebb *Nanosecond*) megyünk felfele és azoknak a rövidítése a *hozzáférő karaker*, amikor beleütközünk egy olyanba ami már volt akkor nagybetű lesz amibe újra beleütközünk
  (ha gondolkozol, hogy mi van akkor ha 3. beleütközünk, arra az a válasz hogy... *nem*)
- Próbáld ki hogyha több vagy kevesebb *hozzáférő karakter*t raksz, akkor mi történik, nézd meg az összeset, mert nem szeretném leírni az összeset (talán a [[Segédlap]]ba)
  Eggyet leírok a példáért, a hónapot:
  - 1      - kiírja a hónap számát, nem bőviti nullákkal
  - 2      - kiírja a hónap számát, nullákkal bővítva
  - 3      - kiírja a hónap rövidített nevét
  - 4>= - kiírja a hónap teljes nevét
# Számolás
## Hozzáadás, Kivonás
```csharp
DateTime startDate = new DateTime(2023, 10, 5);
DateTime futureDate = startDate.AddDays(30);
```
Amint látható, lehet specifikus metódusokkal kivonni specifikus idődartalmat, viszont van specifikusan időtartamod reprezentáló komplex adatfajta:
```csharp
TimeSpan duration = new TimeSpan(2, 0, 0); // 2 óra
DateTime twoHoursAgo = now.Subtract(duration);
```
## Idők összehasonlítása
### Külömbség kettő idő között
```csharp
DateTime past = new DateTime(2023, 1, 15);
TimeSpan diff = DateTime.Today - past.Date; // Külömbség kiszámolása
```
- Lehet magukat az obijektumokot összehasonlítani:
```csharp
if (otherDate < DateTime.Today) {
	// Beleesünk a kondicióba, ha kissebb a másik dátum
}
```
- Vagy lekérheted az összehasonlított külömbségüket és azt is használhatod, ez például akkor jó hogyha bizonyos intervallumokba kell lennie a távolságuknak
```csharp
int result = DateTime.Compare(date0, date1);
if (result == 0) { /* ugyan akkor van a 2 dátum */ }
```
# Plusz dolgok
## Biztonságos obijektumkészítés
- Mondjuk azt hogy van egy appod, ami bekér egy dátumot vagy időt, de úgy gondolta a felhasználó hogy vicci lessz és rosszul írta be a dátumot/időt és meghal a programod.
  Hogy lehetne megcsinálni, hogy ne történjen ilyen, hát a `DateTime.TryParse()` függvénnyel, mutatok egy példát a használatára, nem kell annyira elmagyarázni:
```csharp
string input = "2025-01-01";
DateTime result;
if (!DateTime.TryParse(input, out result)) {
	Console.WriteLine("Rossz formátumú dátum"); // Kérjed újra amíg nem jó
}

Console.WriteLine($"Értelmezett: {result}"); // Használjad ahol kell
```
## Időzónakezelés
- Próbáld meg úgy csináljad, hogy belülről a programod UTC időt használ és amikor a felhasználóval kommunikál, akkor használod az ő időzónáját, ezzel egyszerűsíthetsz valamennyi számítást és logikát
