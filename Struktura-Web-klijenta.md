Web klijent je aplikacija koja se sastoji od tri glavne komponente (koje se sastoje od više manjih komponenti): 
* **Komponenta prijave/registracije u aplikaciju**
* **Komponenta nadzorne ploče** - razne operacije vezane uz stvaranje kanala
* **Komponenta chat kanala** - komunikacija između korisnika (pretplatnika) kanala

Ove komponente međusobno su povezane korištenjem _ReactRoutera_, paketa (kolekcije) navigacijskih komponenti, koje olakšavaju izradu navigacije između stranica /modula aplikacije. Navigacija između komponenti izvedena je unutar App.js komponente.

![](https://i.imgur.com/bcQnxCN.png)

Za potrebe rada s podacima iz baze podataka, postoje četiri servisa ostvarenih pomoću _Axios_ paketa: 
* **Servis prijave/registracije u aplikaciju**
* **Servis nadzorne ploče** - vodi računa o ispravnosti podataka prijavljenog korisnika i dohvaća njegove podatke
* **Servis dostupnih kanala** - sadrži osnovne operacije rada s chat kanalima (dohvat podataka, unos, ažuriranje i brisanje kanala, upravljanje pretplatama na kanal)
* **Servis chat komunikacije** - sve vezano uz slanje poruka korisnika, te upravljanje samim kanalom (pretplatnicima)

Za chat funkcionalnost svakog kanala, napravljeni su hookovi koji koriste SocketIO-Client za komunikaciju sa SocketIO serverom:
* **_Hook_ za slanje chat poruka** svim pretplaćenim korisnicima
* **_Hook_ za slanje obavijesti o novim događajima** (poruka, obavijest, izbacivanje s kanala) 

## Prijava i registracija

Komponenta prijave/registracije pojavljuje se pri novom posjetu aplikaciji i kod odjave korisnika. Ukoliko je korisnik ostao prijavljen u aplikaciji, tada će ga aplikacija odmah odvesti na komponentu nadzorne ploče. To je zato jer, pri prijavi korisnika u aplikaciju, aplikacija sprema objekt novoprijavljenog korisnika i u aplikaciji i u _LocalStorageu_ Web preglednika. Pomoću _LocalStoragea_ (_WebStoragea_) aplikacije unutar Web preglednika mogu spremati podatke lokalno, što je korisno, primjerice, ukoliko korisnik nakratko izađe iz aplikacije, a ne želi da ga se automatski odjavi.
Stoga, aplikacija provjerava postoji li objekt prijavljenog korisnika u _LocalStorageu_ ili je li objekt u aplikaciji neprazan, pa na temelju toga korisnika koji se vraća odmah uvodi u komponentu nadzorne ploče. Pri svakoj prijavi korisnik dobiva svoj **token** prema kojem će aplikacija provjeriti i autorizirati akcije korisnika.

## Nadzorna ploča

Pri ulasku u nadzornu ploču, provjerom tokena prijavljenog korisnika, dohvaćaju se prvo podaci o samom korisniku, a onda i informacije o svim kanalima, pri čemu se pretplatnički i dostupni kanali odvajaju u zasebne kolekcije i kao takvi prikazuju i u aplikaciji. Uz to sve, učitavaju se podaci i iz ostalih kolekcija baze podataka, koji će se kasnije slati u pod-komponente nadzorne ploče (pri upravljanju kanalima). Korisnik ovoj komponenti aplikacije ne može pristupiti ukoliko mu je token neispravan, odnosno u tom slučaju ga aplikacija vraća na komponentu prijave/registracije. Na nadzornoj ploči su omogućene i obavijesti o aktivnosti na kanalima na koje je korisnik pretplaćen - za to služi _useNotification hook_, čiji je mehanizam pobliže objašnjen u poglavlju o Socket.IO paketu. Pri primitku obavijesti sa poslužitelja aktivira se komponenta obavijesti, koja je izvedena preko _react-toastify_ paketa. Odavde je, ovisno o razini korisnika, moguće upravljati pretplatama na kanal, pretraživati kanale, upravljati vlastitim kanalima i slično. 

Pri navigaciji sa nadzorne ploče na prijavu/registraciju koristi se _useHistory hook_, koji omogućuje navigaciju između komponenti aplikacije korištenjem povijesti samog Web preglednika, dok se pri navigaciji sa nadzorne ploče na jedan kod pretplatničkih kanala koristi Link komponenta _ReactRoutera_.
Stoga su pretplatnički kanali zapravo linkovi, na čiji klik se poslužitelju šalje zahtjev za spajanjem u chat sobu, te se uspostavlja komunikacija korisnika u realnom vremenu.

## Chat kanal

Ulaskom u neki od chat kanala, korisnik može pregledavati i slati poruke unutar tog kanala, s tim da se poruke prvo spremaju u bazu podataka, a tek onda šalju ostalim spojenim korisnicima. Pri tome se koristi _useChat hook_, koji će komunicirati sa samim poslužiteljem, te je mehanizam _hooka_ objašnjen u poglavlju o _Socket.IO_ paketu. Korisnik ovoj komponenti aplikacije ne može pristupiti ukoliko mu je token neispravan, odnosno u tom slučaju ga aplikacija vraća na komponentu prijave/registracije. 
Unutar ove komponente nalazi se i pod-komponenta upravljanja tim kanalom, točnije, upravljanjem korisnicima pretplatnicima na kanalu ukoliko je korisnik vlasnik kanala, te pregled informacija o kanalu za sve razine korisnika. 


