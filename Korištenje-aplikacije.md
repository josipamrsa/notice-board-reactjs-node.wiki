## Prijava i registracija

Korisnik, kako bi koristio aplikaciju, mora biti u nju prijavljen. Ukoliko nema svoj račun, morat će se registrirati prije pokušaja prijave u aplikaciju.
Pri ovoj komponenti, aplikacija je postavljena tako da se prvo prikazuje modul prijave, a korisnik se može prebacivati iz jednog modula u drugi koristeći karticu iznad (Registracija/Prijava).

![](https://i.imgur.com/wYFXlUO.jpg)

Pri registraciji, korisnik mora dati podatke o email adresi, imenu i prezimenu, te registrira li se kao nastavnik ili student te odabrati lozinku. Email adresa mora biti jedinstvena, a lozinka treba biti duljine najmanje šest znakova. Ukoliko je sve u redu, korisnik je spremljen u bazu podataka, te se prebacuje na modul prijave. Kod prijave, korisnik mora pružiti svoju email adresu i lozinku, s kojima se registrirao u bazu podataka. Komponenta registracije, nakon unosa korisnika u bazu podataka, automatski će prebaciti korisnika na komponentu prijave, ali ga neće automatski prijaviti u aplikaciju, stoga se korisnik nakon registracije mora i prijaviti kako bi pristupio sadržajima. 

![](https://i.imgur.com/n1N4I9H.jpg)

## Nadzorna ploča

Na nadzornoj ploči korisnik dobiva pregled kanala na koje je pretplaćen, te pregled kanala koji su dostupni za pretplatu. Kanali koji su dostupni za pretplatu se mogu filtrirati prema studijskoj grupi. Korisnik može upravljati vlastitim pretplatama (maknuti pretplatu ili se pretplatiti na kanal), a u kanal se može ući samo ako se korisnik pretplati na njega. Ovisno o razini korisnika, dostupne su opcije upravljanja kanalima - korisnik razine "nastavnik" može dodavati nove kanale, ažurirati postojeće (vlastite) te brisati kanale, dok korisnici razine "studenti" mogu samo pregledavati kanale i
upravljati svojim pretplatama.

![](https://i.imgur.com/sOH4ufg.jpg)

### Upravljanje kanalima

Za korisnike razine "nastavnik" omogućen je modul upravljanja kanalima čiji je on vlasnik, koji podrazumijeva unos novih kanala, ažuriranje i brisanje kanala. Kod unosa novog kanala, korisnik mora specificirati puno ime kanala (ujedno ime kolegija), kratku šifru koja mora biti jedinstvena u bazi podataka, tip kolegija za koji se stvara kanal (predavanja/vježbe) te studijske grupe koje slušaju taj kolegij. 

![Dodavanje novog kanala](https://i.imgur.com/Zir9VCQ.jpg)

![Upravljanje kanalima (ažuriranje i brisanje)](https://i.imgur.com/VKpEfMY.jpg)

![Ažuriranje kanala](https://i.imgur.com/VtRmQZF.jpg)

## Chat kanal

Pri ulasku u neki od pretplatničkih kanala, korisnik može sudjelovati u razgovoru ili, ukoliko je razine "nastavnik", slati važne obavijesti o kolegiju drugim korisnicima. Ukoliko na kanalu ima poruka, one se pojavljuju kronološkim redom, a poruke je moguće filtrirati prema datumu slanja. Ukoliko je korisnik pretplaćen na neki kanal, njemu će dolaziti obavijesti o novim porukama dok je prijavljen u aplikaciju (a ne nalazi se u samom chat kanalu).

![](https://i.imgur.com/o4iDI8C.jpg)

### Informacije o kanalu i upravljanje kanalom

Modul je dostupan korisnicima svih razina kod pregleda informacija o kanalu (vlasnik kanala, tip kanala, studijske grupe, pretplatnici...), a korisnicima razine "nastavnik" omogućena je opcija izbacivanja pretplatnika s kanala. Pri izbacivanju korisnika, vlasnik kanala izbacuje pretplatnika iz popisa pretplata na kanal, a korisniku na kojeg se to odnosi dolazi poruka o izbacivanju iz kanala (ukoliko je prijavljen u aplikaciju), te on nema više ovlasti sudjelovati u razgovoru dok god se ponovno ne pretplati na kanal, te se iz liste njegovih pretplata kanal miče.

![](https://i.imgur.com/v2dwEJs.jpg)

## Dodatno

Svaki korisnik može birati između dvije teme izgleda aplikacije, s time da se odabrana tema zadržava i pri idućem posjetu aplikaciji.

![Tema PMF - nadzorna ploča](https://i.imgur.com/ORp9GIJ.jpg)

![Tema PMF - chat kanal](https://i.imgur.com/Hbt11gR.jpg)
