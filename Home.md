<h1 align= "center"> Specifikacija softverskih zahtjeva
<br> za Tiket </br> </h1>

<h2 align = "center"> Softver za rezervaciju smještaja u kampu</h2> 

<p align = "right"> Kolegij: Programsko inženjerstvo 
<p align = "right"> Akademska godina: 2021./2022. </p>
<p align = "right"> Autor: David Kajzogaj </p>
<p align = "right"> Datum: 19.03.2022. </p>

# 1. UVOD

## 1.1. Svrha 
Dokument predstavlja specifikaciju zahtjeva koje softver za rezervaciju smještaja osoba u kampu mora ispuniti. Specifikacija je izrađena po principu korisničkih zahtjeva. Korisnici specifikacije zahtjeva su vlasnici kampa i radnici kampa koji će je koristit u svrhu rezervacija smještaja u kampu, programeri koji implementiraju softversko rješenje, testeri koji će provjeriti ispunjenje zahtjeva te gosti koji će koristiti softver za rezervaciju smještaja.

## 1.2. Opseg
Domena kojom se rješenje bavi je rezervacija smještaja u kampu. Radi se o ukupno 50 parcela te 15 mobilnih kućica kapaciteta do 6 osoba, ali s obzirom na to da se na parcelama može staviti vlastiti ili unajmljeni šator ili kamp-kućica. Svaki od ovih smještaja ima svoju cijenu te se formira ovisno o sezoni, vrste smještaja te broju osoba. Radi se o softveru koji će omogućiti rezerviranje smještaja ovisno o tipu, broju osoba i sezoni, uz neke preinake rezervacije koje će moći samo vlasnici mijenjati. Također softver će morati sadržavati izvještaje koje će po potrebi vlasnici koristiti.

Naziv: Tiket v1.0

Radi se o potpuno novom rješenju. Softver će omogućiti rezervaciju smještaja ovisno o tipu, broju osoba te o sezoni, unos podataka ručno u softver ukoliko se radi o rezervaciji preko telefonskog poziva, generiranje izvještaja, obračunavanje popusta ukoliko je gost već bio u kampu, izračunavanje cijene smještaja, pretraživanje slobodnih smještaja, uvid u rezervirane smještaje i popis svih gostiju kampa u rezerviranom i rezerviranim smještajima te uvid u statistiku različitih vrsta smještajnih jedinica.

Prednosti: Lakše snalaženje s podacima, brži unos, brža izmjena podataka, izvještavanje.

## 1.3. Definicije, akronimi i skraćenice
Kamp – uređeno mjesto s potrebnim instalacijama za boravak ljudi
<br>Smještajne jedinice – mjesta u kampu koje služe za smještaj ljudi</br>
<br>Parcela (u kontekstu kampa) – dio zemljišta namijenjen za smještaj ljudi </br>
<br>Mobilne kućice – objekti namijenjeni stanovanju ljudi </br>

## 1.4. Reference
Korisnički zahtjevi za Softver za rezervaciju smještaja u kampu (Pdf dokument za zadaću 1.)
<br> Cjenik smještajnih jedinica (kn/dan) </br>


## 1.5. Struktura dokumenta
Dokument je organiziran po poglavljima. Prvo poglavlje se sastoji od opisa, drugo od cjenika smještajnih jedinica. Također na samom dnu dokumenta nalaze se zahtjevi specifikacije.
U prvom poglavlju definiramo osnovne podatke o kapacitetu smještaja, broj raspoloživih smještaja koje nudi kamp te načinu na koji se formira plaćanje smještaja. Također u poglavlju su navedeni nedostatci vezani uz trenutno vođenje rezervacija, te zahtjevi koje će budući softver morati imati.
U drugom poglavlju govori se o cjeniku smještajnih jedinica. Cjenik se sastoji od vrste smještaja te gostiju u ovisnosti o dobnom razdoblju.
Na dnu dokumenta nalaze se specifikacije. Specifikacije se sastoje od 8 funkcionalnih i 2 nefunkcionalna zahtjeva. Kod funkcionalnih zahtjeva spominju se domene zahtjeva koje programerima i dizajnerima mogu pomoći pri implementaciji rješenja. Kod nefunkcionalnih zahtjeva spominju se domene zahtjeva koje se temelje na izgledu, upotrebljivosti te funkcionalnosti softvera.

# 2. OPĆENITI OPIS

## 2.1. Perspektiva proizvoda
Softversko rješenje Tiket ima sličnosti sa poznatom stranicom booking. Funkcionalnost Tiketa je da zamjeni postojeći sustav koji je temeljen na tabličnom kalkulatoru. Tiket je neovisan i u potpunosti samostalan te nije nikakva nadogradnja većeg sustava. Može biti zamjena za excel ili google spreadsheet. Vanjski sustavi softvera su: MySql, operacijski sustav, web servisi za rezervaciju smještaja, aplikacija za smještaj. Hardvere koje ovaj sustav koristi su komunikacijski protokoli pomoću kojih sa web stranice za rezervaciju aplikacija zaprima rezervaciju.

## 2.2. Funkcije proizvoda
Glavne mogućnosti koje softversko rješenje mora ponuditi:
-	Login sistem za vlasnike i radnike – autentifikacija pomoću šifre
-	Unos vrste smještaja, broj osoba, podataka osoba, sezone, datuma početka boravka i napuštanje smještaja
-	Izračun cijene boravka te popusta ukoliko je gost bio već korisnik usluga kampa 
-	Promjena ili prilagodba rezervacije u slučaju izvanrednih promjena
-	Izrada izvještaja
-	Pretraživanje slobodnih smještajnih jedinica ovisno o željenom terminu i potrebnom kapacitetu smještajne jedinice
-	Uvid u popis svih trenutno rezerviranih smještajnih jedinica i svih trenutno slobodnih smještajnih jedinica
-	Popis svih gostiju kampa i smještajnih jedinica u kojoj se nalaze
-	Statistika različitih vrsta smještajnih jedinica (prosječan broj gostiju tokom boravka, popunjenost tokom godine, popunjenost tokom sezone, ostvareni prihod tokom godine)

## 2.3. Karakteristike korisnika
Grupe korisnika koje će ovo koristiti su većinom turisti iz raznih zemalja, ali i ljudi koji borave na području Republike Hrvatske. Postoji puno razlika u svakoj grupi turista, pa tako neki budu došli sa svojim šatorom i opremom, dok će drugi doći sa svojom kamp prikolicom ili bez šatora. Također postoje razlike u iskustvu vezano uz računalne i tehničke pismenosti, ali postoje upute koje će navoditi kako rezervirati smještaj.

## 2.4. Ograničenja
Neka od ograničenja vezana uz softver Tiket su GDPR odredbu kojom moramo paziti na sigurnost podataka i privatnosti gostiju, fiskalizacija te ograničenje da samo vlasnici vide podatke gostiju. Za hardverska ograničenja vežemo laptop kao cijeli uređaj jer nam treba radi prenosivosti i koji ponekad mogu biti ograničavajući vezano uz jačinu komponenti unutar njega. Također uz laptop možemo povezati i bateriju koja je ograničavajućeg vijeka i potrebno ju je puniti, ali i nakon nekog vremena zamijeniti ako je to moguće. Pri razvijanju ovog softvera koristi se agilni model razvoja (sposobnost reagiranja na promjene, iterativni i inkrementalni proces, izravna suradnja s kupcima). Poštujući zahtjeve i problemsku domenu nisu uočena ostala ograničenja.

## 2.5. Pretpostavke i ovisnosti
Promjena do kojih može doći, a nisu pod našom kontrolom su ažuriranje windowsa ili .net frameworka. Također može doći i do toga da u jednom trenutku pokuša više ljudi rezervirat smještaj pa se sruši web stranica. Još jedna od pretpostavki je promjena uvjeta poslovanja, to jest fiskalizacije.

## 2.6. Ostalo
Potrebno je uvesti stare podatke o gostima u aplikaciju kako bi mogli pronaći i omogućiti dugogodišnjem gostu popust od 5%. Također u aplikaciji je potrebno omogućiti samostalno pronalaženje gosta u bazi podataka koji već duže vrijeme koristi usluge smještajnih jedinica u kampu ili prilikom unosa imena i prezimena gosta da nam izbaci obavijest da je gost već koristio naše usluge.

# 3. FUNKCIONALNI ZAHTJEVI

| *Identifikator* | Feature-1 |
| --- | --- |
| *Zahtjev* | Sustav će omogućiti pristup podacima samo autentificiranim korisnicima. |
| *Obrazloženje* | Sukladno GDPR odredbi sustav mora ograničiti pristup privatnim podacima gostiju kampa na način da im samo ovlaštene osobe smiju pristupiti i pregledavati ih. |
| *Način provjere* | Pri unosu neispravnih korisničkih podataka autentifikacija treba onemogućiti ulazak i rad u sustavu, a prilikom unosa ispravnih korisničkih podataka korisnicima treba biti omogućen pristup podacima i daljnji rad u sustavu. |
| *Prioritet[1-5]* | 1 |
| *Izvor* | GDPR odredba, Vlasnici kampa |

| *Identifikator* | Feature-2|
| --- | --- |
| *Zahtjev* | Sustav će omogućiti ručni unos vrste smještaja, broj osoba, podatke osoba, vrstu sezone te datume početka i napuštanja smještaja |
| *Obrazloženje* | Tijekom tekuće godine dolazi velik broj turista koji žele rezervirati smještaj. S obzirom da se stvaraju velike gužve i neke kolizije u zauzetosti smještaja, ovakav način unosa ubrzao bi unos podataka i jedinstveni uvid u zauzetost smještaja. |
| *Način provjere* | Nakon što se unesu podaci o rezervaciji, rezervacija mora biti vidljiva od početka do napuštanja smještaja i smještajnu poziciju smještaja na odabrani datum neće biti moguće rezervirati. |
| *Prioritet[1-5]* | 1 |
| *Izvor* | GDPR odredba, Vlasnici kampa |

| *Identifikator* | Feature-3|
| --- | --- |
| *Zahtjev* | Sustav će omogućiti izračun cijene boravka uz popust ukoliko je gost već bio korisnik usluge kampa. |
| *Obrazloženje* | Gosti koji koriste više godina zaredom usluge kampa prema zahtjevu vlasnika imaju mogućnost na popust od 5% na ukupnu cijenu smještaja.|
| *Način provjere* | Prilikom unosa podataka o gostu pretražuje se baza podataka i izbacuje se indikator ukoliko je gost već bio korisnik. |
| *Prioritet[1-5]* | 1 |
| *Izvor* | Vlasnici kampa |

| *Identifikator* | Feature-4|
| --- | --- |
| *Zahtjev* | Sustav će omogućiti promjenu rezervacije u slučaju izvanrednih promjena.|
| *Obrazloženje* | Postoje gosti koji zbog privatnih razloga nisu u mogućnosti doći u kamp u vrijeme rezervacije ili gosti koji moraju promijeniti vrstu smještaja ili broj osoba koje će doći u kamp.|
| *Način provjere* | Prilikom promjene rezervacije, ažurirani podaci moraju biti vidljivi. |
| *Prioritet[1-5]* | 1 |
| *Izvor* | Vlasnici kampa |

| *Identifikator* | Feature-5|
| --- | --- |
| *Zahtjev* | Sustav će omogućiti izradu izvještaja.|
| *Obrazloženje* | Problemi koji se pojavljuju tijekom korištenja tabličnog kalkulatora su nedostatak automatiziranih izvještaja. S obzirom da su izvještaji potrebni za uvid u rezervacije gostiju pomoću njih će se temeljiti ugovor o smještaju.|
| *Način provjere* | Nakon što se unesu podaci o rezervaciji, rezervacija mora biti vidljiva u obliku izvještaja.|
| *Prioritet[1-5]* | 3 |
| *Izvor* | Dokument korisničkih zahtjeva za softver za rezervaciju smještaja u kampu.|

| *Identifikator* | Feature-6|
| --- | --- |
| *Zahtjev* | Sustav će omogućiti pretraživanje slobodnih smještajnih jedinica ovisno o željenom terminu i potrebnom kapacitetu smještajne jedinice.|
| *Obrazloženje* | Prilikom dolaska gostiju koji nisu rezervirali smještaj putem aplikacije, vlasnicima je potrebno pretraživanje slobodnih smještajnih jedinica na temelju kojeg mogu gostima ponuditi slobodnu smještajnu jedinicu.|
| *Način provjere* | Nakon što se unesu rezervacije, rezervacije moraju biti vidljive i njihove smještajne jedinice zauzete, a smještajne jedinice koje nisu rezervirane moraju biti slobodne za rezervaciju.|
| *Prioritet[1-5]* | 1 |
| *Izvor* | Vlasnici kampa|

| *Identifikator* | Feature-7|
| --- | --- |
| *Zahtjev* | Sustav će omogućiti uvid u popis svih trenutno rezerviranih smještajnih jedinica i svih trenutno slobodnih smještajnih jedinica.|
| *Obrazloženje* | S obzirom da više gostiju dolazi i odlazi u istom danu, uvid u popis omogućit će lakše organiziranje i raspodjelu smještajnih jedinica u kampu.|
| *Način provjere* | Nakon što se unesu rezervacije, rezervacije moraju biti vidljive i njihove smještajne jedinice zauzete, a smještajne jedinice koje nisu rezervirane moraju biti slobodne za rezervaciju.|
| *Prioritet[1-5]* | 1 |
| *Izvor* | Vlasnici kampa|

| *Identifikator* | Feature-8|
| --- | --- |
| *Zahtjev* | Sustav će omogućiti uvid u popis svih gostiju kampa i smještajnu jedinici u kojoj se nalaze.|
| *Obrazloženje* | Tijekom sezone zbog prevelikog broja gostiju znaju se dešavati razni problemi. Radi lakšeg snalaženja gdje se koji gost nalazi, vlasnicima mora biti omogućen popis svih gostiju i u kojoj jedinici se nalaze.|
| *Način provjere* | Nakon dolaska gosta i preuzimanja rezervacije, njegova smještajna jedinica mora biti vidljiva i zauzeta.|
| *Prioritet[1-5]* | 2 |
| *Izvor* | Vlasnici kampa|

| *Identifikator* | Feature-9|
| --- | --- |
| *Zahtjev* | Sustav će omogućiti uvid u statistiku različitih vrsta smještajnih jedinica.|
| *Obrazloženje* | Tijekom svake sezone vlasnici rade statistiku kojom imaju uvid u ostvareni prihod, a koji im pomaže za unaprjeđenje kampa.|
| *Način provjere* | Nakon svakog napuštanja gosta iz kampa statistika mora biti ažurirana sa novim podacima.|
| *Prioritet[1-5]* | 3 |
| *Izvor* | Vlasnici kampa|

## 3.1 Dinamika realizacije zahtjeva (engl. Apportioning of  requirements)
U inicijalnoj verziji softvera bit će realizirani samo zahtjevi sa najvećim prioritetom. Zahtjevi koji su uključeni u to su:
<br>Feature-1 – Sustav će omogućiti pristup podacima samo autentificiranim korisnicima.</br>
<br>Feature-2 – Sustav će omogućiti ručni unos vrste smještaja, broj osoba, podatke osoba, vrstu sezone te datum početka i napuštanja smještaja.</br>
<br>Feature-3 – Sustav će omogućiti izračun cijene boravka uz popust ukoliko je gost već bio korisnik usluge kampa.</br>
<br>Feature-4 – Sustav će omogućiti promjenu rezervacije u slučaju izvanrednih promjena.</br>
<br>Feature-6 – Sustav će omogućiti pretraživanje slobodnih smještajnih jedinica ovisno o željenom terminu i potrebnom kapacitetu smještajne jedinice.</br>
<br>Feature-7 – Sustav će omogućiti uvid u popis svih trenutno rezerviranih smještajnih jedinica i svih trenutno slobodnih smještajnih jedinica.</br>

U narednim verzijama planirana je realizacija ostalih zahtjeva:
<br>Feature-5 – Sustav će omogućiti izradu izvještaja.</br>
<br>Feature-8 – Sustav će omogućiti uvid u popis svih gostiju kampa i smještajnu jedinicu u kojoj se nalaze.</br>
<br>Feature-9 – Sustav će omogućiti uvid u statistiku različitih vrsta smještajnih jedinica.</br>

# 4. NEFUNKCIONALNI ZAHTJEVI

## 4.1 Izgled softvera
NFZ-1 – Interakcija sustava s korisnikom preko grafičkog sučelja
NFZ-2 – Sustav će koristiti konkretne palete boja u skladu s brendom poduzeća

## 4.2 Upotrebljivost softvera
NFZ-3 – Sustav će pri unosu podataka ponuditi podatke gosta ukoliko je gost već bio korisnik usluga kampa.

## 4.3 Performanse softvera
NFZ-4 – Sustav će biti dostupan 24 sata na dan 365 dana u godini.
<br>NFZ-5 – Sustav će brzo procesuirati podatke.</br>
<br>NFZ-6 – Sustav će imati velik kapacitet pohrane s obzirom na veliki broj korisnika.</br>

## 4.4 Izvođenje softvera i okruženje
NFZ-7 – Sustav treba raditi na računalima s instaliranim Windows 10 ili novijim operacijskim sustavom.

## 4.5 Sigurnost i privatnost
NFZ-8 – Sustav će omogućiti pristup privatnim podacima gostiju samo vlasnicima.
<br>NFZ-9 – Sustav će upotrebljavati podatke o gostima u skladu s odredbama GDPR-a.</br>

## 4.6 Ostalo
Nema identificiranih dodatnih nefunkcionalnih zahtjeva

# 5. SKICE ZASLONA
![Login](https://github.com/foivz/pi22-zadace-davidkajzogaj/blob/a5c3c6ddfab48224719fd9ffbc24f30b654bcf72/Documentation/1Login.png)

![Rezervacija](https://github.com/foivz/pi22-zadace-davidkajzogaj/blob/a5c3c6ddfab48224719fd9ffbc24f30b654bcf72/Documentation/2Rezervacija.png)

![Račun](https://github.com/foivz/pi22-zadace-davidkajzogaj/blob/a5c3c6ddfab48224719fd9ffbc24f30b654bcf72/Documentation/3Ra%C4%8Dun.png)

![Promjena rezervacije ](https://github.com/foivz/pi22-zadace-davidkajzogaj/blob/a5c3c6ddfab48224719fd9ffbc24f30b654bcf72/Documentation/4Promjena%20rezervacije.png)

![Izvještaj](https://github.com/foivz/pi22-zadace-davidkajzogaj/blob/a5c3c6ddfab48224719fd9ffbc24f30b654bcf72/Documentation/5Izvje%C5%A1taj.png)

![Pretraga smještaja ](https://github.com/foivz/pi22-zadace-davidkajzogaj/blob/a5c3c6ddfab48224719fd9ffbc24f30b654bcf72/Documentation/6PretragaSmje%C5%A1taja.png)

![Popis rezervacija](https://github.com/foivz/pi22-zadace-davidkajzogaj/blob/a5c3c6ddfab48224719fd9ffbc24f30b654bcf72/Documentation/7PopisRezervacija.png)

![Popis gostiju](https://github.com/foivz/pi22-zadace-davidkajzogaj/blob/a5c3c6ddfab48224719fd9ffbc24f30b654bcf72/Documentation/8PopisGostiju.png)

![Statistika ](https://github.com/foivz/pi22-zadace-davidkajzogaj/blob/a5c3c6ddfab48224719fd9ffbc24f30b654bcf72/Documentation/9Statistika.png)