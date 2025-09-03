# Primitív változók
- A C hesteg programozási nyelv eléggé külömbözik a Python-tól, ez már a szimpla változóknál is látható
- Ebben a nyelvben meg kell adnod, hogy milyen a változódnak a fajtája
- Nem lehet pl.: olyat csinálni hogy példányosítottál egy változót szám ként és szöveget raksz utána bele, nem, itt a változó egész élete alatt egy fajta
- Változó példányosítása:
  ```csharp
int num;
```
- A válozókban tárolni is szeretnénk valami (gondolom én), amikor elösszőr rakunk valamit egy változóban, példányosítás után, azt inicializálásnak hívjuk
  ```csharp
num = 69;
```
- Majdenm minden primitív változót megtalálhatod, tárolási intervallumokkal a [[Segédlap]] oldalon
- Ezt persze egybe is csinálhatod mint a Python-ban
```csharp
int num = 420;
```
## Speciálisabb "változók"
### String (karakterlánc)
A karakterlánc, a háttérben, a névből is gondolhatva, egy (1D) tömbnyi karakter
```csharp
string name = "<Halucinate your name here>";
```
- Ahogy láthatod a karakterláncokat kettős idézőjellel (*"*) kell körbevenni
#### Fstring
```csharp
// Bekéred a felhasználó nevét
string welcome = $"Hello {userName}";
```
#### Hasznos tagfüggvények
```csharp
string day = "Monday";
Console.WriteLine(day.ToLower()); // Output: monday
```

```csharp
string[] name = "Team Zero".Split(' ');
Console.WriteLine($"{name[0]}{name[1]}"); // Output: TeamZero
```
nem fogok csomót ide felsorolgatni, keress rá, kérdezd meg Csetit, ennyire nem buta,
de ne irass vele programot mert arra már 💩
### Továbbiak
- [[Enumerátor]]
- [[Tömb, Dinamikus tömb és Szótárak]]
# Hasznos változók
Ezeket majd az alapok után érdemes átnézni, mert ezeket is akzért kell tudni, de eggyenlőre az alapokat tanuljad meg
- [[Dátum, Idő]]
