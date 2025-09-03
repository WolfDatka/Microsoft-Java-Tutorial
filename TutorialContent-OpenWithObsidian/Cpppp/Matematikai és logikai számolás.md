# Matematikai
## Szimpla, alapok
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
# Logikai
## Összehasonlítás
```csharp
Console.WriteLine(10 >  11); // Output: False
Console.WriteLine(10 <  11); // Output: True
Console.WriteLine(10 == 11); // Output: False
Console.WriteLine(11 >  11); // Output: False
Console.WriteLine(10 >= 11); // Output: False
Console.WriteLine(11 >= 11); // Output: True
```
(itt nagybetűvel írja, viszont kisbetűvel kell íri, csak buták a Microsoftnál)
## Logikai algebra
```csharp
Console.WriteLine(false  || false); // Output: False
Console.WriteLine(false  || true);  // Output: True
Console.WriteLine(0 == 0 || false); // Output: True

Console.WriteLine(false  && false);  // Output: False
Console.WriteLine(true   && false);  // Output: False
Console.WriteLine(true   && true);   // Output: True
Console.WriteLine(0 == 0 && 0 == 0); // Output: True

Console.WriteLine(!false);  // Output: True
Console.WriteLine(!!false); // Output: False
```
