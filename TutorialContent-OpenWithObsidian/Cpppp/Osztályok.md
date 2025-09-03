- Az [[#Osztály]]ok több adat és azokon való műveletek egy dologba rakására használják a tisztább, könnyebben érthető és könnyebben fejleszthető kód érdekében
- Az osztályokkal való fejlesztést *OOP*(Obiject Oriented Programming)-nak hívjuk.
  Pár nevezetes osztályt használó fejlesztési módszerek: *Polimorfizmus*, *Adat- és metódus elrejtés (Encapsulation)*, *Öröklődés*, *Absztrakció* / *Interfészek*
# Osztály vs Obijektum (és egyéb kifejezések)
Az OOP kontextusában sokszor lehet hallani hasonló kontextusban az *[[#Osztály]]* és *[[#Obijektum]]* kifejezéseket, viszont nem ugyan az a kettő. Ezek mellett vannak még más specifikus kifejezések melyeknek van specifikus jelentése és nem mind egy hogy melyiket, hol használod és hogyan.
## Osztály
- Az osztály olyan mint egy tervrajz
- Le vannak írva hogy milyen adatokat ([[#Tag]]okat) tartalmaz
- és milyen [[#Metódus]]ok lesznek az [[#Obijektum]](ok)ban
## Obijektum
- Az obijektumok az [[#Osztály]]ból (tervrajzból) elkészített komplex változóknak képzeld el
## Metódus
- A metódus csak egy függvény mely egy [[#Osztály]]/[[#Obijektum]]ban van
- Több fajtája van melyek a [[Hozzáférési módosítók]]ból jönnek, pl: `private`, `public`
## Mező
- A mező egy válzozó mely egy [[#Osztály]]ban van
- Több fajtája van melyek a [[Hozzáférési módosítók]]ból jönnek, pl: `private`, `public`
## Tulajdonság
- A Tulajdonság egy az [[#Osztály]]on kívül közvetetten hozzáférhező mező, egy getter-setter közveteszi a olvasás és írását
## Tag
(*Member*)
- A tagok bármik amik egy [[#Osztály]]ban vannak kifejezve,
  pl: [[#Tulajdonság]], [[#Mező]], [[#Metódus]]
---
# Megvalósítás
Ezt fogom használni következő példákban, ezért is van már tele minden félével, de ne félj, mindenen át fogunk menni
(Én úgy programozok, hogy az adattároló dolgok az [[#Osztály]] kódjának tetején van, aztán jön a konstruktor (és ha van a bizonyos nyelvben, akkor destruktor), végül a többi metódus)
```csharp
class Person {
    private string firstName; // Mező => Tag
    private string lastName;  // Mező => Tag
    private byte age;         // Mező => Tag

	private string password;
	public string Password {
		get { return "******"; }
		set {
			if (value.Length < 5) {
				throw new ArgumentException("Legalább 5 karakteres legyen a jelszó");
			}
	
			password = value;
		}
	}


    public Person(
        string firstNameIn,
        string lastNameIn,
        byte ageIn = 0)
    {
        this.firstName = firstNameIn;
        this.lastName = lastNameIn;
        this.age = ageIn;
    }


    public void Greet() { // Metódus => Tag
        Console.WriteLine($"Hello {this.firstName} {this.lastName}!");
    }

    public void Birthday() { // Metódus => Tag
        this.age += 1;
		Console.WriteLine($"Boldog születés napot {this.firstName} {this.lastName},\n{this.age} éves lettél!");
    }
}
```
- Ahogy látható van egy *új* kulcsszó `this` ez arra van, hogy amikor obijektumok vannak készítve az [[#Osztály]]ból akkor annak a bizonyos [[#Obijektum]]nak a [[#Tag]]ját használja.
  Tehát például ha van 2 *Person*ből készült [[#Obijektum]]unk és kiírjuk a neveit akkor mondjuk a *Bálint Róbibert* ember azt írja ki hogy *Hello Bálint Róbert* és nem valami másikát vagy valami random memóriának a tartalmát
- A `public` azért kell hogy az [[#Obijektum]]okból hozzá tudjál férni és meghívni a [[#Tag]]okat
- (Nem írtam mindenhova hogy az mi és azért [[#Tag]])
## Konstruktor
- Aki cseles kiszúrhatta hogy van egy olyan függvény az [[#Osztály]]ban, melynek nincs megadva hogy mit adjon vissza, még `void` sem. Azt is észre lehet venni hogy annak a függvénynek a neve és az [[#Osztály]]nak a neve ugyan az.
- Ezt hívják *konstruktornak*.
- Ennek annyi a lényege hogy amikor az [[#Obijektum]]ot elösször elkészíted, akkor a [[#Mező]]ket fel tudjad tölteni és ha van valami [[#Metódus]] ami az [[#Obijektum]] előkészítésére van, akkor annak a meghívására, ezeket a [[#Metódus]]okat amik nem a konstruktor, de az előkészítéshez meg kell hívni, azokat `private`-osra szokták tenni, hogy kívülröl nehogy véletlen meg legyen hívva. Ezeket a *segéd* [[#Metódus]]okat a tisztább kód kedvéért csináljuk és a könnyebb tovább fejlesztésért 
  (Én általában ezeket "*Init*"-nek szoktam hívni)
- Még egy fontos dolog, hogyha olyat csinálsz mint itt az *ageIn*-nél, azokat opcionális paramétereknek hívjuk és ezek a kötelezőek (amiknek nincsen semmi a bekérésnél bele rakva) után kell rakni (amúgy kapsz errort)
## Obijektumok
```csharp
// NE nevezzél el így változót! 
// Fingom sincs hány éves Forgó 🤷
Person p1 = new Person("Forgó", "Gábor", 40);
p1.Greet();
p1.Birthday();
```

```bash
Helló Forgó Gábor!
Boldog születés napot Forgó Gábor,
41 éves lettél.
```
## Kérlek most nézzed át a [[Hozzáférési módosítók]] fejezetet
## Tulajdonság
(Ez a *Person* [[#Osztály]] [[#Megvalósítás]] példából van)
```csharp
private string password;
public string Password {
	get { return "******"; }
	set {
		if (value.Length < 5) {
			throw new ArgumentException("Legalább 5 karakteres legyen a jelszó");
		}

		password = value;
	}
}
```
- Itt azt veheted észre hogy van egy privát [[#Mező]] és egy getter-setter (a maradék), ez így összetetten egy property
- Ez azért jó mert lehet hogy szeretnéd hogy amikor egy [[#Mező]]t módosítanak valami más is menjen végbe vagy valami kritériumot teljesítenie kell az értéknek ami szeretnéd hogy lehessen a [[#Mező]]
- A másik ok hogy ez miért is lehet jó, hogy nem bíztos azt akarod vissza adni ami benne van a privát [[#Mező]]beh, hanem módosítani szeretnél valamit rajta, vagy szeretnéd hogy módosítha tó legyen, de ne lehessen lekérni az értékét (akkor csak nem csinálsz getter-t)
# Az alapok mostmár megvannak az OOP-hez, kérlek folytassad ott
[[OOP]]
