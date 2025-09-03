# Bejelentkezés
## Lokális
Be kell konfigurálnod hogy mit írjon ki, amikor valamit hozzáadsz, viszont ez nem olyan szimpla, hogy bejelentkezel egy szolgáltatóval, mivel az arra van hogy le tudják ellenőrizni hogy a privát repo-khoz van e hozzáférésed. Viszont az hogy mit ír ki, hogy kiadott hozzá valamit azokat ezekkel a parancsokkal kell bekonfigurálni, viszont vannak bizonyos szolgáltatók akik ezeket is ellenörizk, így érdemes az igazi E-mail-edet beállítani.
1. `git config --global user.email "<your@email.here>"`
2. `git config --global user.name "<John Doe>"`
## Felhős
Vannak már helyek ahol elkeztek átváltani sima repo bejelentkezésről SSH-ra, ezt azért teszik mivel sokkal bíztonságosabb és talán még gyorsabb is.
Továbbá, mivel több esetben van, hogy a Git finomhangolkodik(tweakel) és nem dob fel egy ablakot a bejelentkezéshez (ez Windows-on van, Linux-on már nem is ez a fajta bejelentkezés az alap), ezért ez a módszer jobb is, mert olyankor fingom sincs hogy mi a baja és hogy hogyan lehet megjavítani. Mellesleg ez a módszer majdnem 100% úgyanúgy működik Ablakokon és Pingvinen is:

SSH kulcs legenerálása:
0. Legyen valamilyen SSH kliens letelepítve, a legjobb az OpenSSH, mely keresztplatformos és ahogy a nevéből következtethető nyílt forráskódú.
   VISZONT ez valószínűleg már le van töltve, az Ablakok vagy Pingvinek operációs rendszerét használod
1. Legyen egy GitHub fiókod (vagy ahova be akarsz jelentkezni)
2. Generálj egy SSH kulcsot:
   `ssh-keygen -t rsa -b 4096 -C "<your@email.here>"`
   minenre az alapot fogadjad el (csak nyomjad az entert amíg kérdez valamit)
3. Kiírja, amikor készíted a kulcsot, hogy hova rakja, nyissad meg a *.pub* végződésű állományt (ez a publikus kulcsod) és rakjad a vágólapodra
4. Adjad meg a publikus kulcsodat a platformnak.
	- A legtöbb szolgáltatónál csak keressél valami beállítást ahol hozzá tudsz adni SSH kulcsot
	- Mivel a GitHub-ot sokan használják (és a TZ is azt használha), ezért arra csináltam specifikusan egy bejelentkezést: [[The hub]]
