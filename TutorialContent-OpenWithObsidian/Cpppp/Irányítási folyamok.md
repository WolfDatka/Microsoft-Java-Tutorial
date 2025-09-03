Annyit érdemes talán megemlíteni, hogy az irányítási folyamokat `bool` változóra végződő logikai számításokkal ([[Matematikai és logikai számolás#Logikai]]) iránítjuk.
# Feltételek
- A swich-case feltétel gyorsabb mint az if-statement-ek
- Viszont ne akarj elkezdeni folyton swich-case feltételt hasnálni, külömböző dolgokra valók:
	- A swich-case feltétel az arra van hogyha 1 feltételből szeretnél több esetet megvizsgálni
	- Az if-statement viszont több feltételből szeretnél több esetet vizsgálni
## Ha feltétel
```csharp
if (<feltétel0>) {
	// Csinálsz valamit ha teljesül a feltétel
}
else if (<feltétel1>) {
	// Csinálsz valamit ha teljesül ez feltétel
}
else if (<feltétel2>) {
	// Csinálsz valamit ha teljesül ez feltétel
}
else {
	// Ha semeylik feltétel nem teljesült
}
```
- Ha az `if` lefut, akkor az utána lévő `else if` és `else` opciók nem fognak ellenőrizetődni
- Ugyanígy ha az eggyik `else if` fut le, az utána lévők nem lesznek ellenőrizve
- Ha még is szeretnéd ezt a viselkedést elérni szimplán rakj több `if`-et egymás után
## Kapcsoló eset
```csharp
int a = 10;

switch(a) {
	case 1:
		// nem fut
		break;
	case 2:
		// nem fut
		break;
	...
	case 10:
		// ! FUT !
		break
	default:
		// alapértelmezett eset
}
```
- Arra figyelj, hogya nem rakod oda a `break;` sort, akkor miután lefutott a futni való kód, akkor folytatni fogja a többi esetet is nézegetni, viszont az esetek 99%-ban nem ezt szeretnénk
- (a `default`-ba azért nem kell `break;`, mert az mindíg az utolsó, utána nincs semmi a swich-case feltételben)
# Ciklusok
## For ciklus
```csharp
for (int i = 0; i < 3; i++) {
	Console.WriteLine($"{i + 1}. kiírás");
}
```
*stdout*:
```shell
1. kiírás
2. kiírás
3. kiírás
```
## While ciklus
```csharp
int j = 0;
while (j < 3) {
	Console.WriteLine($"{++j}. kiírás");
}
```
*stdout*:
```shell
1. kiírás
2. kiírás
3. kiírás
```
