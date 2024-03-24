# 1. Uvod

## 1.1. Svrha
Svrha ovog dokumenta je specifikacija korisničkih zahtjeva za softversko rješenje namijenjeno za korištenje od strane zaposlenika Gradski autobus Varaždin kako bi se provela digitalizacija poslovanja firme. Dokument je namijenjen dizajnerima i programerima koji će izraditi softversko rješenje, ali i naručiteljima softvera (Gradski autobus Varaždin) kako bi dali povratnu informaciju u slučaju potrebnih izmjena.

## 1.2. Opseg
Gradski autobusi Varaždin svakodnevno prevoze velik broj putnika koji se oslanjaju na njihove usluge, međutim, poslovanje se trenutno vodi na papiru što usporava poslovne procese. Radi poboljšanja poslovnih procesa i održavanja visoke kvalitete usluga prijevoza predlaže se izrada novog softverskog rješenja koje ćemo nazvati TranzitVZ. 

TranzitVZ će potpuno digitalizirati poslovanje, što će ubrzati procese poput definiranja voznih linija i voznog reda, što se dosad provodilo na papiru. Također, sadržavati će sigurnosne funkcionalnosti poput lociranja autobusa i funkcionalnosti namijenjene putnicima, koje bi omogućile jednostavan pregled autobusnih linija, precizne informacije o vremenu polaska i dolaska autobusa, te olakšana kupnja karata što će ubrzati proces ukrcavanja zajedno s čitačem karata na ulazu u autobus, eliminirajući potrebu vozača autobusa da prodaje i očitava karte putnika.

## 1.3. Definicije, akronimi i skraćenice
* **Vozni park** - skup svih autobusa firme
* **Vozni red** - popis koji sadrži vremena polaska i dolaska autobusa
* **Vozna linija** - ruta kojom autobus ide do određenog odredišta

## 1.4. Reference
1. “830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998.
[Online]. Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841
2. Korisnički zahtjevi - Gradski prijevoz, 2024, [Online]. Available: https://elf.foi.hr/mod/resource/view.php?id=88339

## 1.5. Struktura dokumenta
U poglavlju 2 ćemo sažeto objasniti funkcionalnosti TranzitVZ-a, karakteristike ciljanih korisnika, te ograničenja koja mogu utjecati na softver.

U poglavlju 3 definiramo funkcionalne zahtjeve za TranzitVZ na način da dizajneri i programeri mogu početi s osmišljavanjem i implementacijom rješenja.

U poglavlju 4 definiramo nefunkcionalne zahtjeve za TranzitVZ koji će se koristiti prilikom izrade rješenja.

U poglavlju 5 skiciramo grafičko sučelje rješenja kako bi vizualizirali funkcije TranzitVZ-a.

# 2. Općeniti opis

## 2.1. Perspektiva proizvoda
TranzitVZ je samostalno softversko rješenje namijenjeno za digitalizaciju poslovanja. Softversko rješenje će imati aplikaciju koja će se koristiti preko računala. TranzitVZ nema drugih ovisnosti i potpuno je samostalan.

## 2.2. Funkcije proizvoda
Naručitelji softverskog rješenja očekuju sljedeće funkcije:
* Definiranje vozila u voznom parku
* Definiranje autobusnih stanica
* Definiranje voznih linija i voznog reda
* Prikaz definiranih voznih linija i voznog reda
* Lociranje pojedinih autobusa
* Ispis informacija o voznom parku, stanicama, linijama i voznom redu
* Detaljan prikaz voznih linija na autobusnoj stanici
* Kupnja autobusne karte preko kioska na autobusnoj stanici
* Očitavanje karte preko čitača pri ulasku u autobus

## 2.3. Karakteristike korisnika
Korisnici TranzitVZ-a će biti zaposlenici firme Gradski autobus Varaždin te putnici. Putnici će interakciju sa softverskim rješenjem imati preko kioska na autobusnoj stanici, i kao takvi će imati ulogu *putnik*. Putnicima je dozvoljen pregled autobusnih linija i voznog reda te kupnje autobusne karte. Zaposlenici će imati ulogu *zaposlenik* koja će omogućiti administrativne funkcije spomenute u prošlom potpoglavlju (definiranje informacija, prikaz i ispis informacija, lociranje autobusa). Zaposlenici su računalno pismeni, a računalna pismenost kod putnika se razlikuje, i očekuje se da velik broj putnika ima nisku razinu računalne pismenosti.

## 2.4. Ograničenja
Softversko rješenje omogućuje kupnju autobusne karte, pa je stoga važno da je osigurana sigurnost plaćanja karticom ili beskontaktnim plaćanjem, te je potrebno osigurati da putnici nemaju mogućnost izmjenjivanja podataka preko kioska ili pristup podacima koji bi trebali biti vidljivi isključivo zaposlenicima. Nisu uočena dodatna ograničenja.

## 2.5 Pretpostavke i ovisnosti
Postoji mogućnost nepredviđenih situacija poput npr. kvara autobusa ili kioska, međutim ti problemi ne utječu na osnovne zahtjeve i ne očekuju se izmjene zahtjeva u tim slučajima.

## 2.6. Ostalo
Nije potrebno navesti dodatne aspekte softverskog rješenja.

# 3. Funkcionalni zahtjevi

**Identifikator**|**FZ-1**
-|-
**Zahtjev**| Sustav će diferencirati zaposlenike od putnika.
**Obrazloženje**| Kako bi omogućili samo zaposlenicima da izmjenjuju podatke poput voznih linija i voznog reda, potrebno je diferencirati zaposlenike od putnika tako što će zaposlenici unositi svoje korisničke podatke, dok će na kiosku biti ograničene opcije putnicima.
**Način provjere**| Unosom ispravnih korisničkih podataka u sustav zaposlenici bi trebali biti uspješno autentificirani. Na kiosku nema autentifikacije, jer bi trebao biti uključen "guest" račun koji bi trebao imati ograničene opcije za putnike.
**Prioritet [1-5]**| 1
**Izvor**| Gradski autobus Varaždin

**Identifikator**|**FZ-2**
-|-
**Zahtjev**| Sustav će omogućiti definiranje informacija od strane zaposlenika.
**Obrazloženje**| S obzirom da je potrebno izmijeniti ili dodati informacije poput vozila u voznom parku, autobusnih stanica, voznih linija i voznog reda, sustav će omogućiti zaposlenicima da mijenaju ove informacije po potrebi.
**Način provjere**| Pri pokušaju izmjene ili dodatka podataka, promjene bi trebale biti vidljive zaposleniku.
**Prioritet [1-5]**| 1
**Izvor**| Gradski autobus Varaždin

**Identifikator**|**FZ-3**
-|-
**Zahtjev**| Sustav će omogućiti ispis informacija o voznom parku, stanicama, linijama i voznom redu.
**Obrazloženje**| Zaposlenicima je na sastancima često potrebno vidjeti navedene informacije, pa bi zaposlenik trebao imati mogućnost ispisati ispis informacija o voznom parku, stanicama, linijama i voznom redu na papir.
**Način provjere**| Pri pokušaju ispisa podataka, sustav bi trebao prikazati prozor s traženim informacijama ili ispisati na papir pomoću pisača, ovisno o odabiru zaposlenika.
**Prioritet [1-5]**| 1
**Izvor**| Gradski autobus Varaždin

**Identifikator**|**FZ-4**
-|-
**Zahtjev**| Sustav će omogućiti prikaz statističkih podataka o prosječnom kašnjenju autobusa u posljednjih 30 dana.
**Obrazloženje**| Kako bi identificirali probleme i poboljšali uslugu prijevoza, zaposlenicima je potrebno vidjeti podatke o prosječnim kašnjenjima autobusa na određenim linijama.
**Način provjere**| Sustav bi trebao prikupiti informacije o planiranom vremenu dolaska i stvarnom vremenu dolaska autobusa u posljednjih 30 dana i prikazati te informacije zaposleniku.
**Prioritet [1-5]**| 3
**Izvor**| Gradski autobus Varaždin

**Identifikator**|**FZ-5**
-|-
**Zahtjev**| Sustav će omogućiti stvaranje izvještaja o prihodima od kupnje karata u posljednjih 30 dana.
**Obrazloženje**| Zaposlenicima je potrebno pratiti prodaju karata i poslovanje, stoga sustav mora biti u mogućnosti generirati izvještaj o prodaji karata u posljednjih 30 dana.
**Način provjere**| Sustav bi trebao automatski generirati izvještaj na kraju svakog mjeseca o broju prodanih karata i ostvarenom prihodu.
**Prioritet [1-5]**| 1
**Izvor**| Gradski autobus Varaždin

**Identifikator**|**FZ-6**
-|-
**Zahtjev**| Sustav će omogućiti lociranje pojedinih autobusa.
**Obrazloženje**| Iz sigurnosnih i logističkih razloga, zaposlenicima je potrebna mogućnost da vide gdje se pojedini autobus nalazi. To će se ostvariti pomoću GPS uređaja u autobusu koji će periodično slati podatke o lokaciji u sustav, ili kada stigne na stanicu.
**Način provjere**| Sustav bi trebao povremeno primati podatke o lokaciji od GPS uređaja, ili kada autobus stigne na stanicu.
**Prioritet [1-5]**| 2
**Izvor**| Gradski autobus Varaždin

**Identifikator**|**FZ-7**
-|-
**Zahtjev**| Sustav će omogućiti kupnju karata putnicima preko kioska na autobusnoj stanici.
**Obrazloženje**| Kako bi se ubrzalo ukrcavanje na autobus, putnicima će biti omogućena kupnja autobusne karte na kiosku umjesto od vozača autobusa.
**Način provjere**| Nakon što putnik odabere voznu liniju i izvrši plaćenje gotovinom, karticom ili beskontaktnim plaćanjem, kiosk bi trebao putniku ispisati kartu i račun.
**Prioritet [1-5]**| 1
**Izvor**| Gradski autobus Varaždin

**Identifikator**|**FZ-8**
-|-
**Zahtjev**| Sustav će putnicima omogućiti prikaz informacija o voznom redu i voznim linijama preko kioska.
**Obrazloženje**| Kako bi se putnici lakše snašli, ili ako su im potrebne informacije kojim autobusom doći do željenog odredišta, pomoću kioska će moći vidjeti željenje informacije odabirom odredišta.
**Način provjere**| Nakon što putnik odabere odredište, trebale bi se prikazati informacije koji autobus ondje ide i kada.
**Prioritet [1-5]**| 1
**Izvor**| Gradski autobus Varaždin

**Identifikator**|**FZ-9**
-|-
**Zahtjev**| Sustav će putnicima omogućiti očitavanje karte pomoću čitača na ulazu u autobus.
**Obrazloženje**| Kako bi se dalje ubrzao proces ukrcavanja u autobus, putnici će sami očitati kartu pomoću čitača, tako da vozač nema potrebu to sam činiti. Ovo će također omogućiti zaposlenicima da prate koliko se putnika nalazi u autobusu. Kako bi evidentirali da je putnik izašao iz autobusa, putnik mora opet očitati kartu pri izlasku iz autobusa.
**Način provjere**| Sustav bi trebao primiti informaciju kada putnik očita kartu, s brojem karte i vremenom ulaska, te isto pri izlazu iz autobusa.
**Prioritet [1-5]**| 1
**Izvor**| Gradski autobus Varaždin

## 3.1. Dinamika realizacije zahtjeva
U inicijalnoj verziji TranzitVZ-a biti će implementirani zahtjevi najvišeg prioriteta, a to su:
* **FZ-1** - Sustav će diferencirati zaposlenike od putnika.
* **FZ-2** - Sustav će omogućiti definiranje informacija od strane zaposlenika.
* **FZ-3** - Sustav će omogućiti ispis informacija o voznom parku, stanicama, linijama i voznom redu.
* **FZ-5** - Sustav će omogućiti stvaranje izvještaja o prihodima od kupnje karata u posljednjih 30 dana.
* **FZ-7** - Sustav će omogućiti kupnju karata putnicima preko kioska na autobusnoj stanici.
* **FZ-8** - Sustav će putnicima omogućiti prikaz informacija o voznom redu i voznim linijama preko kioska.
* **FZ-9** - Sustav će putnicima omogućiti očitavanje karte pomoću čitača na ulazu u autobus.

U narednim verzijama su planirani ostali zahtjevi:
* **FZ-4** - Sustav će omogućiti prikaz statističkih podataka o prosječnom kašnjenju autobusa u posljednjih 30 dana.
* **FZ-6** - Sustav će omogućiti lociranje pojedinih autobusa.

# 4. Nefunkcionalni zahtjevi
## 4.1. Izgled softvera
* **NFZ-1** - Sustav će imati formalan, korporativan stil.
* **NFZ-2** - Sustav će koristiti primarno žutu i bijele boju u sučelju.

## 4.2. Upotrebljivost softvera
Nema nefunkcionalnih zahtjeva za upotrebljivost softvera.

## 4.3. Performanse softvera
Nema nefunkcionalnih zahtjeva za performanse softvera.
## 4.4. Izvođenje softvera i okruženje
* **NFZ-3** - Sustav će raditi na operacijskom sustavu Windows 10 ili novije.
## 4.5. Sigurnost i privatnost
* **NFZ-4** - Sustav će osigurati sigurnost korisnika pri plaćanju karticom ili beskontaktnim plaćanjem.
## 4.6. Ostalo
Nema dodatnih nefunkcionalnih zahtjeva.

# 5. Skice zaslona
## 5.1. Skica zaslona za prijavu zaposlenika u sustav
[![prijava](https://github.com/foivz/pi2024-zadace-acerkez22/assets/162826683/38235647-1013-4a35-9422-6f716ad85caa)](https://github.com/foivz/pi2024-zadace-acerkez22/assets/162826683/38235647-1013-4a35-9422-6f716ad85caa)
## 5.2. Skica zaslona za prikaz i izmjenu voznog reda
[![voznired](https://github.com/foivz/pi2024-zadace-acerkez22/assets/162826683/31ef7a53-2572-4f1c-9482-994d81cd2a75)](https://github.com/foivz/pi2024-zadace-acerkez22/assets/162826683/31ef7a53-2572-4f1c-9482-994d81cd2a75)
## 5.3. Skica zaslona za praćenje lokacije autobusa
[![pracenje](https://github.com/foivz/pi2024-zadace-acerkez22/assets/162826683/a4c306eb-1a8e-43c4-b8c2-4fc93d96e7a5)](https://github.com/foivz/pi2024-zadace-acerkez22/assets/162826683/a4c306eb-1a8e-43c4-b8c2-4fc93d96e7a5)
