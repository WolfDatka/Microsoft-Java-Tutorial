# Általános
- Ezek között sok a külömbség, viszont sok a hasonlóság is
- Ezeket mind úgy képzeld el mint 1D-s tároló alkalmatosságokat
# Tömb
- A tömb a legalapabb az összes közül, implementálási szinten is
- A tömb nem változtatható nagyságú
- 1 fajta változót tart
```csharp
string[] peopleInTeamZero = new string[6];
peopleInTeamZero[0] = "Fábián Levente";
peopleInTeamZero[1] = "Vörös Dávid";
peopleInTeamZero[2] = "Tihanyi Ádám";
peopleInTeamZero[3] = "Kósza Levente";
peopleInTeamZero[4] = "Csamangó Bálint";

peopleInTeamZero[3] = "Vacsi Gergő";
peopleInTeamZero[4] = "Ács-Sánta Bálint";
peopleInTeamZero[5] = "Fejéregyházi Attila";
```
# Dinamikus tömb (lista)
- Annyi a külömbség a sima tömbhőz képest, a névből is adódóan, változhat a mérete
- Igazából a háttérben, van egy *n* nagyságú tömb (nem dinamikus) és ha tele van a tömb
  1. készül egy új, 2n nagyságú
  2. abba átmásolódik az eddigi tartalma
- ez nagyon lassú, ezért ha tudod előre hogy kb. hány elem kell, akkor előre kérjél annyi helyet
  (sőt még arrol nem is beszéltem, hogy lehet hogy nincs annyi memória a programodnak adva és kérni kell az oprendszertől ami megintcsak nagyon lassú)
- alapból *n* = 4, de most n = 2 re állítom, hogy nehogy hazudjak, hogy dinamikus
```csharp
List<string> peopleInTeamZero = new List<string>(2);
peopleInTeamZero.AddRange(
	"Fábián Levente",
	"Vörös Dávid",
	"Tihanyi Ádám"
);
peopleInTeamZero.Add("Kósza Levente");
peopleInTeamZero.Add("Csamangó Bálint");
peopleInTeamZero.Add("Példa Kedvéért0");
peopleInTeamZero.Add("Példa Kedvéért1");

peopleInTeamZero.RemoveRange(3, 2);
peopleInTeamZero.RemoveAt(3);
peopleInTeamZero.Remove("Példa Kedvéért1");

peopleInTeamZero.Add("Vacsi Gergő");
peopleInTeamZero.Add("Ács-Sánta Bálint");
peopleInTeamZero.Add("Fejéregyházi Attila");
```
- Bele tudsz nyúlni specifikus indexekbe, viszont figyelj arra hogy mikor, mivel amikor megcsinálod a listát akkor nincsennek példányosítva a tartalmak és van amikor működik az index-es hozzáféreés és van amikor nem, tapasztald ki
# Szótárak
- A könyvtárak majdnem teljesen ugyanúgy működnek itt is mint Python-ban, csak ahogy minden hol másol a C#-ban, meg kell adni a fajtákat
- (Azt meg szeretném jegyezni, hogy vannak akik hashmap-nek hívják, mivel, ha tudod hogy mélyen hogy működik (többi nyelvben is), akkor rájössz hogy az az ennek illő név, viszont sokan, a szótárakhoz hasonló, párosított értelmek miatt annak hívják, mivel így nem kell feltétlen tudni, hogy hogy működik)
```csharp
Dictionary<string, string> nameMap = new Dictionary<string, string>();
nameMap["Fábián"]       = "Levente";
nameMap["Vacsi"]        = "Gergő";
nameMap["Vörös"]        = "Dávid";
nameMap["Tihanyi"]      = "Ádám";
nameMap["Fejéregyházi"] = "Attila";
nameMap["Ács-Sánta"]    = "Báling";
```
