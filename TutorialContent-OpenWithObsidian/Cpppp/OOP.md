# OOP
(Object Oriented Programming)
- Az OOP az bizonyos programozási módszerek összessége, melyeket [[#Osztály]]/[[#Obijektum]] -okkal való programozásban használunk
## Öröklés
- Az öröklést úgy képzeld el, hogy van egy osztályod, ebből készítesz egy másik osztályt, melyben az összes, előző osztályban lévő tag benne van és még hozzá adhatsz további tagokat
 - Ebben a példában a [[Osztályok#Megvalósítás]] részben lévő példát fogjuk használni még mindig, viszont **nem fogom újra az egészet kiírni**, annyi a külömbség hogy a *jelszó*-n kívűl a többi mező az `protected`, hogy az örökölt osztály is hozzá tudjon férni (ezt kiírtam)
```csharp
class Person {
    protected string firstName;
    protected string lastName;
    protected byte age;
    
    ...
}

class Teacher : Person {
    public string school;

    public Teacher(
        string firstNameIn,
        string lastNameIn,
        string schoolIn,
        byte ageIn = 0)
        : base(firstNameIn, lastNameIn, ageIn)
    {
        this.school = schoolIn;
    }

    public void Learn() {
        Console.WriteLine($"I'm most definitely learning at {this.school}");
    }
}
```
- A *Teacher* osztályban látható 2 új dolog:
	1. Úgy kell örökölni egy másik osztályból, hogy az osztály név után, '*:*' után kell rakni az örökölendő osztály-t
	2.  A `base` beépített metódussal a szülő osztálynak a konstruktorát hívod meg, így nem kell újra lemásolni azt a konstruktort, csak tovább adod ami kell annak, de ez ne csapjon be, ez attol még ezt az obijektumot csinálja, hanem ezt. Azt is érdemes észrevenni, hogy ezt az opcionálsi paraméterek után, a zárójelen egy '*:*' után kell írni
```csharp
public static void Main(string[] args) {
	// Ne nevezzél el így változót. Fingom sincs hány éves Forgó
	Teacher p1 = new Teacher("Forgó", "Gábor", "Vasvári Pál", 45);
	p1.Greet();
	p1.Birthday();
	Console.WriteLine(p1.school);
}
```
Végül itt látható hogy majdnem ugyan az az egész csak kap +1 mezőt
## Polimorfizmus
A polimorfizmus azt jelenti hogy *számos forma*. Ez programozásban akkor mondjuk amikor több osztály egymásból öröklődik és a külömböző osztályok, külömböző dolgokat csinálnak ugyan azzal a metódussal

**Most váltunk példát**: (Ebben semmi újjat nem kéne látnod)
```csharp
class Animal {
    public void AnimalSound() {
        Console.WriteLine("*The animal makes a sound*");
    }
}
```
és csinálunk mondjuk egy kutyát meg egy macskát, úgy hogy azok a saját hangjukat adják ki:
```csharp
class Dog : Animal {
    public void AnimalSound() {
        Console.WriteLine("*woof*");
    }
}

class Cat : Animal {
    public void AnimalSound() {
        Console.WriteLine("*meow*");
    }
}
```
most ezekből csinálunk mindeggyikből egy-egy obijektumot és megnézzük mit mondanak:
```csharp
Animal a0 = new Animal();
Animal a1 = new Dog();
Animal a2 = new Cat();

a0.AnimalSound();
a1.AnimalSound();
a2.AnimalSound();
```
*stdout*:
```shell
*The animal makes a sound*
*The animal makes a sound*
*The animal makes a sound*
```
Hát ez nem az az eredmény amit képzeltünk... ez azért van mivel ez nem polimorfizmus a C#-ban, itt specifikálni nekk hogy melyek lehet polimorfizmus-ra használni a `virtual` kulcsszóval és amikor szeretnénk polimorfizmust ténylegesen használni, akkor az `override` kulcsszóval felül lehet írni.
Ennek a tudásnak a birtokában most így nézne ki:
```csharp
class Animal {
    public virtual void AnimalSound() {
        Console.WriteLine("*The animal makes a sound*");
    }
}

class Dog : Animal {
    public override void AnimalSound() {
        Console.WriteLine("*woof*");
    }
}

class Cat : Animal {
    public override void AnimalSound() {
        Console.WriteLine("*meow*");
    }
}
```

```csharp
Animal a0 = new Animal();
Animal a1 = new Dog();
Animal a2 = new Cat();

a0.AnimalSound();
a1.AnimalSound();
a2.AnimalSound();
```
és ezuttal végre megkapjuk amit szerettünk volna:
```shell
*The animal makes a sound*
*woof*
*meow*
```