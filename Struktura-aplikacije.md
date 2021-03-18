Aplikacija se sastoji od Web klijenta, koji pomoću REST API servisa komunicira sa Web poslužiteljem i bazom podataka. Web klijent implementiran je u ReactJS okviru, dok je Web poslužitelj implementiran pomoću ExpressJS i Socket.IO okvira, u NodeJS okruženju. Baza podataka je MongoDB baza podataka.  

![](https://i.imgur.com/t1ybMoc.png)

## React.js

React/React.js je JavaScript biblioteka za implementaciju korisničkih sučelja. Bazira se na ideji komponenti, odnosno "razbijanja" korisničkih sučelja na
manje, ponovno iskoristive komponente koje se u aplikaciji mogu kombinirati. Svaka komponenta može imati svoje interno stanje, kojim prati dotok/promjenu podataka. Prije nego su uvedeni React _hookova_, komponenta je mogla biti _stateless_ (samo ispis podataka) i _stateful_ (prate promjene podataka, služe kao svojevrsne "klase"). Nakon uvođenja _hookova_, ta podjela više ne postoji, zato jer je dozvoljeno jednostavno definiranje stanja unutar komponenta, te ostale funkcionalnosti koje je prije bilo moguće koristiti samo pomoću definiranja klase.

### Axios

Axios je biblioteka koja olakšava komunikaciju između poslužitelja i klijenta, koji se bazira na _Promise_ objektu - definicija _Promise_ objekta je da je to objekt koji predstavlja eventualno uspješno ili neuspješno izvršenje neke asinkrone operacije.


## Node.js

NodeJS je asinkrono i _event-driven_ JavaScript okruženje, koje se kao takvo koristi za izgradnju skalabilnih mrežnih aplikacija. 

### Express.js

Express je minimalni i fleksibilni Node.js okvir za razvoj Web aplikacija, s robusnim setom mogućnosti i za Web i za mobilne aplikacije. Pomoću njega je puno jednostavnije napraviti robusni API.

### Socket.IO

SocketIO omogućuje dvosmjernu, _event-based_ komunikaciju u stvarnom vremenu.


## MongoDB

MongoDB baza podataka je jedna od najpopularnijih NoSQL baza podataka - nerelacijska baza podataka. Obilježja takvih baza uključuju nestrukturiranost upita, dinamičku strukturu i rad s dokumentima (JSON), suprotno relacijskim bazama koje imaju strukturirane upite, statičku (preddefiniranu) strukturu te se radi sa tablicama i retcima.

### Mongoose 

Mongoose je ODM (_Object Data Modeling_) biblioteka za MongoDB i Node.js, te služi za upravljanje odnosima između podataka, validacija podataka pomoću shema (struktura dokumenta koji se sprema) i predstavljanje objekata iz aplikacije u MongoDB bazi pomoću modela - konstruktori za stvaranje instance dokumenta pomoću sheme.
