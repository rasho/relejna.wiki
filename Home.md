## DOKUMENTACIJA: STANJE INTERNOG MAGACINA RELEJNE ZASTITE

Relejna zastita magacin je program za vođenje stanja releja i pratece opreme u internom magacinu Grupe Relejne zastite. Omogućava unos novih artikala, ažuriranje količine, izdavanje artikala, pregled istorije izdavanja, pretragu artikala, generisanje izveštaja, kao i izvoz liste artikala u CSV i PDF formatu.

### Struktura baze podataka:
Baza podataka se sastoji od dve tabele:
1. Tabela "Artikli": Ova tabela čuva informacije o artiklima.
   - ID: Jedinstveni identifikator artikla (INTEGER, PRIMARY KEY, AUTOINCREMENT).
   - Axapta: Polje za identifikaciju artikla iz sistema Axapta (TEXT).
   - Naziv: Naziv artikla (TEXT).
   - Kolicina: Trenutna količina artikla na stanju (INTEGER).
   - KriticnaKolicina: Kritična količina artikla (INTEGER).
   - PoslednjeIzdavanje: Datum poslednjeg izdavanja artikla (TEXT).

2. Tabela "Izdavanje": Ova tabela čuva informacije o izdavanju artikala.
   - ID: Jedinstveni identifikator izdavanja (INTEGER, PRIMARY KEY, AUTOINCREMENT).
   - ArtikalID: ID artikla koji je izdat (INTEGER).
   - Kolicina: Količina izdatog artikla (INTEGER).
   - DatumIzdavanja: Datum izdavanja artikla (TEXT).

### Funkcionalnosti programa:
1. Prikaz liste artikala: Prikazuje sve artikle sa njihovim osnovnim informacijama.
2. Dodavanje novog artikla: Omogućava unos novog artikla u bazu podataka.
3. Ažuriranje količine artikla: Omogućava ažuriranje količine određenog artikla.
4. Izdavanje artikla: Omogućava izdavanje određene količine artikla.
5. Prikaz istorije izdavanja: Prikazuje istoriju izdavanja određenog artikla.
6. Pretraga artikala: Omogućava pretragu artikala po nazivu.
7. Generisanje izveštaja: Generiše izveštaj sa svim artiklima i njihovim informacijama.
8. Izvoz liste artikala u CSV format: Izvozi listu artikala u CSV fajl.
9. Izvoz liste artikala u PDF format: Izvozi listu artikala u PDF fajl.
10. Izvoz liste artikala sa kritičnom količinom u PDF format: Izvozi listu artikala sa kritičnom količinom u PDF fajl.
11. Izlazak iz programa.

### Korišćene biblioteke:
- sqlite3: Biblioteka za rad sa SQLite bazom podataka.
- tabulate: Biblioteka za formatiranje tab

lica.
- reportlab: Biblioteka za generisanje PDF fajlova.

### Kako koristiti program:
1. Pokrenite program.
2. Izaberite željenu opciju iz glavnog menija unosom odgovarajućeg broja.
3. Pratite uputstva na ekranu za svaku funkcionalnost.
4. Po završetku odabrane funkcionalnosti, program će se vratiti na glavni meni.
5. Za izlazak iz programa, odaberite opciju "11" iz glavnog menija.

**Napomena**: Pre pokretanja programa, proverite da li su instalirane potrebne biblioteke: `**tabulate**`, `_reportlab_`. Ako nisu, možete ih instalirati koristeći `pip install tabulate reportlab`.

### Ograničenja:
- Program ne podržava unos artikala sa istim Axapta brojem.
- Datum se unosi u formatu "dd.mm.gggg" (npr. "01.01.2023").

Važno:
- Pre prvog pokretanja programa, pobrinite se da se na vašem računaru nalazi Python interpreter i da su instalirane potrebne biblioteke.
- Prethodno sačuvajte ovaj kod kao "relejna.py" na željenoj lokaciji.
- Prilikom pokretanja programa, baza podataka "**relejna_baza.db**" će biti kreirana u istom direktorijumu gde se nalazi "**relejna.py**".