# Letöltés
Mindjárt el is kezdjük az első programunkat írni, viszont elötte le kell telepíteni a fejlesztési programokat
## Windows
Windows-on én úgy csináltam, és ezt ajánlom, hogy telepítettem a Visual Studio-t, mivel igazából ez direkt erre lett csinálva, viszont ezt csak a program futtatásához használom, a program írását VSCode-ban csináltam. Lehet ez kicsit fura így, de nekem ez jól működött így, persze te használhatod magát a Visual Studio-t
1. Telepítsed le a világ második legnehezebb integrált fejlesztési környezetét, a Visual Studio-t, letöltheted [innen](https://visualstudio.microsoft.com/vs/community/)
   (A legnehezebb a Jetbrains-nek az integrált fejlesztési környezetei, szerintem)
2. Amikor oldaérsz, hogy kiválasszad, hogy milyen részeket telepítsen, válasszad ki a:
   - .NET desktop development
   - ASP.NET and web development
   - Universal Windows Platform development
   - Data storage and processing
   - Ha szeretnéd kipróbálni majd esetleg a Unity-t: Game development with Unity
   - **==ÉS MOST AZZONAL TÖRÖLD KI A COPILOT-OT==**
	Ez így összesen kb. **CSAK** 25GiB (mondom hogy bloated)
3. Attól függetnel, hogy nem modnja, hogy indítsad újra a géped a telepítés után, én **erősen** ajánlom
4. Indítsad el és jelentkezzél be (**erősen** ajánlott a bejelentkezés, mivel ez Microsoft azt ki tudja mi és mi nem működik)
5. Ha úgy szeretnéd csinálni ahogy én csináltam, akkor kérkel kövessed a [[#VSCode előkészítése]] részt
## Linux
- Linux-ra a következő csomagok kellenek a fejlesztés és futtatáshoz (kell más is, de ezeknek be kéne húznia azokat):
  dotnet-runtime dotnet-sdk aspnet-runtime
- Bár a legtöbb Microsoft-Java-val készített program-ot nem csinálják olyanra, hogy Linux-on is fusson, viszont mivel sok okos ember használja a Linux-ot, ezért készítettek fordító programokat, melyek képesek a Windows-os utasításokat Linux-osra átfordítani
  - Általános programokhoz a *Wine* nevezeű program kell
  - 2018-ban, Valve, a Steam játékwebáruháza cége fejleszetett, a Proton nevezetű fordító réteget.
    Manapság már a legtöbb játékot képes futtatni a Linux közel vagy még magasabb gyorsasággal, minta Windows, viszont a legtöbb kernel-szintű csalás-ellenes szoftvert nem lehet, mert lusták engedélyezni Linux-ot (pedíg elég könnyű lenne, a fordítási szint miatt még újra sem kéne írniuk, csak engedélyezni)
- Magát a kódoláshoz VSCode-ot ajánlom, melynek az előkészítését megtalálhatod a [[#VSCode előkészítése]] részen
## VSCode előkészítése
0. Legyen telepítve a VSCode
1. Telepítsed le ezeket a bővítményeket:
   - .NET Install Tool
   - C#
   - C# Dev Kit
# Ha készen vagy a telepítéssel és VSCode előkészítésével, akkor folytassad az [[Első program]] fejezettel
