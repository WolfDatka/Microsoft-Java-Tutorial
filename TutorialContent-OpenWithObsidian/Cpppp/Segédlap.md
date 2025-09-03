# Alap fajták
## Primitívek
- Az '*u*' betűk azt rövdítik, hogy *unsigned*, mely annyit tesz, hogy az első bit harározza meg hogy negatív vagy pozitív
### Primitív számtípusok

| Kulcsszó    | Utánjel | Teljes név     | Méret                 | Tároló Intervallum                                                                                                                                                                                                                                                                                              |
| ----------- | ------- | -------------- | --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **sbyte**   | -       | System.SByte   | 8-bit                 | \[-128 ; 127]                                                                                                                                                                                                                                                                                                   |
| **byte**    | -       | System.Byte    | 8-bit                 | \[0 ; 255]                                                                                                                                                                                                                                                                                                      |
| **short**   | -       | System.Int16   | 16-bit                | \[-32768 ; 32767]                                                                                                                                                                                                                                                                                               |
| **ushort**  | -       | System.UInt16  | 16-bit                | \[0 ; 65535]                                                                                                                                                                                                                                                                                                    |
| **int**     | -       | System.Int32   | 32-bit                | \[-2147483648 ; 2147483647]                                                                                                                                                                                                                                                                                     |
| **uint**    | -       | System.UInt32  | 32-bit                | \[0 ; 4294967295]                                                                                                                                                                                                                                                                                               |
| **long**    | '*L*'   | System.Int64   | 64-bit                | \[-9223372036854775808 ; 9223372036854775807]                                                                                                                                                                                                                                                                   |
| **ulong**   | '*UL*'  | System.UInt64  | 64-bit                | \[0 ; 18446744073709551615]                                                                                                                                                                                                                                                                                     |
| **float**   | '*f*'   | System.Single  | 32-bit                | \[-3.402823e+38 ; 3.402823e+38]<br>(754-es IEEE szabály követő)                                                                                                                                                                                                                                                 |
| **double**  | '*d*'   | System.Double  | 64-bit                | \[-1.79e+308 ; 1.79e+308]<br>(754-es IEEE szabály követő)<br>(~15–17 tizedes hely)                                                                                                                                                                                                                              |
| **decimal** | '*m*'   | System.Decimal | 128-bit<br>(Belülről) | \[±1.0E-28 ; ±7.9E+28]<br>(~28 tizedes hely, de állítható<br>nem követi a 754-es IEEE szabályt,<br>fix tizedesponthely)<br>(Rendkívülien lassú, mert majdnem minden processzor manapság 64-bit-es, ezért emuláltan tudják ezt csak kezelni, nagy mennyiségben el se képzeld vele az osztást (több ezer ciklus)) |
A *decimal* fajtát valószínűleg nem fogod használni, vagy csak nagyon kicsit, mert:
- Nagyon lassú speciális hardver vagy szoftver nélül
- Inkább pontos tudományos vagy pénzügyi számításokhoz használják
### Egyéb pimitív típusok
| Kulcsszó | Jel                | Méret             | Tároló Intervallum |
| -------- | ------------------ | ----------------- | ------------------ |
| **char** | *'*-kel körbevenni | (Általában) 8-bit | 1 karakter         |
| bool     | true / false       | 8-bit             | igaz / hamis       |
## Speciálisabb változók
### String (karakterlánc)
```csharp
string name = "<Halucinate your name here>";
```
#### Fstring
```csharp
// Bekéred a felhasználó nevét
string welcome = $"Hello {userName}";
```
### Enumerátor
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

 ```csharp
 Day today = Day.Monday;
```

 ```csharp
enum Planet {
	Mercury = 0,
	Venus   = 2,
	Earth,  // == 3
	Mars,   // == 4
	Jupiter = 10,
	Saturn, // == 11
	Uranus,
//	Neptune, direkt kihagyom, következő példához így jó
//  Pluto = nem bolygó, 💔
}
```

```csharp
Convert.ToInt32(Day.Monday) == 0 ✅
Convert.ToInt32(Day.Monday) == Convert.ToInt32(Planet.Mercury) ✅
```
### Dátum, Idő
#### Tárolt adatok (tagok)

| Hozzáférési kulcsszó | Intervallum |
| -------------------- | ----------- |
| **Year**             | \[1 ; 9999] |
| **Month**            | \[1 ; 12]   |
| **Day**              | \[1 ; 31]   |
| **Hour**             | \[0 ; 23]   |
| **Minute**           | \[0 ; 59]   |
| **Second**           | \[0 ; 59]   |
| **Millisecond**      | \[0 ; 999]  |
| **Nanosecond**       | \[0 ; 999]  |
#### Példányosítás
```csharp
DateTime sometime;
```
#### A jelenlegi idő lekérése:
```csharp
DateTime now = DateTime.Now;       // Helyi idő
DateTime utcNow = DateTime.UtcNow; // Általános Koordinált Idő
```
#### Saját értékekkel idő obijektum készítése:
```csharp
DateTime specificDate = new DateTime(2023, 10, 5, 14, 30, 0);
DateTime parsedDate = DateTime.Parse("2023-10-05T14:30:00");
```

#### Specifikus adat kikérése az obijektumból (+időzóna)
([[Segédlap#Tárolt adatok (tagok)]])
```csharp
DateTime currentDate = DateTime.Now;
Console.WriteLine($"Év: {currentDate.Year}, Hónap: {currentDate.Month}");
Console.WriteLine(currentDate.ToString("yyyy-MM-dd HH:mm:ss"));
// Output exa: "1990-06-15 20:30:45"
Console.WriteLine("UTC időzóna: " + currentUtc.Offset.Hours);
```
#### Számolás
##### Hozzáadás, Kivonás
```csharp
DateTime startDate = new DateTime(2023, 10, 5);
DateTime futureDate = startDate.AddDays(30);
```

```csharp
TimeSpan duration = new TimeSpan(2, 0, 0); // 2 óra
DateTime twoHoursAgo = now.Subtract(duration);
```
##### Idők összehasonlítása
###### Külömbség kettő idő között
```csharp
DateTime past = new DateTime(2023, 1, 15);
TimeSpan diff = DateTime.Today - past.Date; // Külömbség kiszámolása
```

```csharp
if (otherDate < DateTime.Today) {
	// Beleesünk a kondicióba, ha kissebb a másik dátum
}
```

```csharp
if (DateTime.Compare(date0, date1) == 0) { /* ugyan akkor van a 2 dátum */ }
```
---
# Matematikai és logikai számolás
## Matematikai
### Összeadás, kivonás, szorzás, osztás
```csharp
int a = 10;
int b = 10;
int c;

c = 10 + 10; // c = 20
c = 10 - b;  // c = 0
c = a  * 10; // c = 100
c = a  / b;  // c = 1
```
### Önszámítás
(amúgy nem tudom ennek ez e a neve vagy mi)
```csharp
int a = 10;
int b = 10;

a += b; // a = 20

a = 10;
a -= b; // a = 0

a = 10;
a *= b; // a = 100

a = 10;
a /= b; // a = 1
```

```csharp
int a = 0;

a++; // a =  1
a = 0;
a--; // a = -1
```
**! FONTOS A SORRENT !**
```csharp
int a = 0;

Console.Log(a++); // Output: 0
a = 0;
Console.Log(++a); // Output: 1
```
### Maradékszámítás
```csharp
int c;
c = 10 % 10; // c = 0
c = 11 % 10; // c = 1
```
## Logikai
## Összehasonlítás
```csharp
Console.WriteLine(10 >  11); // Output: False
Console.WriteLine(10 <  11); // Output: True
Console.WriteLine(10 == 11); // Output: False
Console.WriteLine(11 >  11); // Output: False
Console.WriteLine(10 >= 11); // Output: False
Console.WriteLine(11 >= 11); // Output: True
```
## Logikai algebra
```csharp
Console.WriteLine(false  || false);  // Output: False
Console.WriteLine(false  || true);   // Output: True
Console.WriteLine(0 == 0 || false);  // Output: True

Console.WriteLine(false  && false);  // Output: False
Console.WriteLine(true   && false);  // Output: False
Console.WriteLine(true   && true);   // Output: True
Console.WriteLine(0 == 0 && 0 == 0); // Output: True

Console.WriteLine(!false);  // Output: True
Console.WriteLine(!!false); // Output: False
```
# Konzol be-ki
## Ki
```csharp
Console.WriteLine("Hello, World!");
```
## Be
```csharp
Console.ReadLine();
```
# Konvenciók
Én ezeket a konvenciókat használom, te használhatsz sajátot, csak legyél konszisztens
## Elnevezési fajták
(Minden szó egybe van az összesnél)
- *CamelCase*: Minden szó nagybetűvel kezdőik
- *pascalCase*: Minden szó nagybetűvel kezdőik, kivéve az első
- *snake_case*: minen szó '\_' van elválasztva
- *SCREAMING_SNAKE_CASE*: ugyanaz mint a *snake_case*, csak minden nagybetű
- *kebab-case*: minden szó '-' van elválasztva
- Hungarian notation:
  - Általában ezt már nem használják a normálisak, mivel a beépített fejleszői környezetek meg tudják mondani neked hogy mi milyen fajta
  - Ezt régen találták fel, amikor még nem voltak ilyen erős beépített fejleszői környezetek, amik megmondják neked, hogy mi milyen fajta, ezért kitalálták hogy csak odarakrák a fajtát a változó nevébe és így könnyen látható és nem kell mindíg vissza menni a példányosításhoz
  - Pl.:
    - uiAge: ez egy uint
    - s_firstName: ez egy string
