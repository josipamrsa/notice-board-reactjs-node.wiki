Web poslužitelj izrađen je u Node.js okruženju, korištenjem Express.js okvira, te potpomognuto Socket.io bibliotekom za ostvarivanje komunikacije u realnom vremenu. Pomoću Mongoose paketa, za rad s MongoDB bazom podataka, rade se razni upiti na bazu podataka. Više o funkcioniranju Socket.IO napisano je [ovdje](https://github.com/josipamrsa/notice-board-reactjs-node/wiki/Rad-sa-Socket.IO-poslu%C5%BEiteljem). Strukturu baze podataka moguće je vidjeti [ovdje](https://github.com/josipamrsa/notice-board-reactjs-node/wiki/Struktura-baze-podataka).  
Poslužitelj je ostvaren MVC modelom (_Model-View-Controller_). Kontroleri, odnosno upravljači, zaduženi su za razne upite na bazu podataka, te su ostvareni pomoću REST API arhitekture.  

## MVC arhitektura

_Model-View-Controller_ je način dizajniranja softvera, koji se najčešće koristi za razvijanje korisničkih sučelja sa podjelom programske logike na tri međusobno povezana elementa. Služi za odvajanje interne reprezentacije podataka i prezentacije podataka korisniku. _**Model**_ je centralna komponenta, te predstavlja dinamičku strukturu podataka aplikacije, nezavisnu od korisničkog sučelja. Direktno upravlja podacima, logikom i pravilima aplikacije. _**View**_ je bilo koja prezentacija podataka (poput tablice, dijagrama ili grafikona), te se prikaz informacija može ostvariti na različite načine ovisno o ulozi korisnika. _**Controller**_ je poveznica između _Modela_ i _Viewa_, koji vrši komunikaciju između njih. [Više.](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller)


## REST API arhitektura

Representational state transfer (REST) je softverska arhitektura koja koristi podskup HTTP-a. Koristi se za stvaranje interaktivnih aplikacija koje koriste Web servise - svaki takav servis, koji prati ove smjernice, zove se RESTful servis. [Više.](https://en.wikipedia.org/wiki/Representational_state_transfer)


