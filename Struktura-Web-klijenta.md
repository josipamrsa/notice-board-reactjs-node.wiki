Web klijent je aplikacija koja se sastoji od tri glavne komponente (koje se sastoje od više manjih komponenti): 
* **Komponenta prijave/registracije u aplikaciju**
* **Komponenta nadzorne ploče** - razne operacije vezane uz stvaranje kanala
* **Komponenta chat kanala** - komunikacija između korisnika (pretplatnika) kanala

Ove komponente međusobno su povezane korištenjem ReactRoutera, paketa (kolekcije) navigacijskih komponenti, koje olakšavaju izradu navigacije između stranica /modula aplikacije. Navigacija između komponenti izvedena je unutar App.js komponente.

Za potrebe rada s podacima iz baze podataka, postoje četiri servisa ostvarenih pomoću Axios paketa: 
* **Servis prijave/registracije u aplikaciju**
* **Servis nadzorne ploče** - vodi računa o ispravnosti podataka prijavljenog korisnika i dohvaća njegove podatke
* **Servis dostupnih kanala** - sadrži osnovne operacije rada s chat kanalima (dohvat podataka, unos, ažuriranje i brisanje kanala, upravljanje pretplatama na kanal)
* **Servis chat komunikacije** - sve vezano uz slanje poruka korisnika, te upravljanje samim kanalom (pretplatnicima)

Za chat funkcionalnost svakog kanala, napravljeni su hookovi koji koriste SocketIO-Client za komunikaciju sa SocketIO serverom:
* **Hook za slanje chat poruka** svim pretplaćenim korisnicima
* **Hook za slanje obavijesti o novim događajima** (poruka, obavijest, izbacivanje s kanala) 

## Prijava i registracija

Komponenta prijave/registracije pojavljuje se pri novom posjetu aplikaciji i kod odjave korisnika. Ukoliko je korisnik ostao prijavljen u aplikaciji, tada će ga aplikacija odmah odvesti na komponentu nadzorne ploče. To je zato jer, pri prijavi korisnika u aplikaciju, aplikacija sprema objekt novoprijavljenog korisnika i u aplikaciji i u _LocalStorageu_ Web preglednika. Pomoću _LocalStoragea_ (_WebStoragea_) aplikacije unutar Web preglednika mogu spremati podatke lokalno, što je korisno, primjerice, ukoliko korisnik nakratko izađe iz aplikacije, a ne želi da ga se automatski odjavi.
Stoga, aplikacija provjerava postoji li objekt prijavljenog korisnika u _LocalStorageu_ ili je li objekt u aplikaciji neprazan, pa na temelju toga korisnika koji se vraća odmah uvodi u komponentu nadzorne ploče. Pri svakoj prijavi korisnik dobiva svoj token prema kojem će aplikacija provjeriti i autorizirati akcije korisnika.

## Nadzorna ploča

Pri prijavu u nadzornu ploču, provjerom tokena prijavljenog korisnika, dohvaćaju se prvo podaci o samom korisniku, a onda i informacije o svim kanalima, pri čemu se pretplatnički i dostupni kanali odvajaju u zasebne kolekcije i kao takvi prikazuju i u aplikaciji. 


