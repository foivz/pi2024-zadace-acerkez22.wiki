# 1. Uvod

## 1.1. Svrha
Svrha ovog dokumenta je specifikacija korisničkih zahtjeva za softversko rješenje namijenjeno za korištenje od strane zaposlenika Gradski autobusi Varaždin kako bi se provela digitalizacija poslovanja firme. Dokument je namijenjen dizajnerima i programerima koji će izraditi softversko rješenje, ali i naručiteljima softvera (Gradski autobusi Varaždin) kako bi provjerili jesu li ispunjeni zahtjevi.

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
Korisnici TranzitVZ-a će biti zaposlenici firme Gradski autobusi Varaždin te putnici. Putnici će interakciju sa softverskim rješenjem imati preko kioska na autobusnoj stanici, i kao takvi će imati ulogu *putnik*. Putnicima je dozvoljen pregled autobusnih linija i voznog reda te kupnje autobusne karte. Zaposlenici će imati ulogu *zaposlenik* koja će omogućiti administrativne funkcije spomenute u prošlom potpoglavlju (definiranje informacija, prikaz i ispis informacija, lociranje autobusa). Zaposlenici su računalno pismeni, a računalna pismenost kod putnika se razlikuje, i očekuje se da velik broj putnika ima nisku razinu računalne pismenosti.

## 2.4. Ograničenja
Softversko rješenje omogućuje kupnju autobusne karte, pa je stoga važno da je osigurana sigurnost plaćanja karticom ili beskontaktnim plaćanjem, te je potrebno osigurati da putnici nemaju mogućnost izmjenjivanja podataka preko kioska ili pristup podacima koji bi trebali biti vidljivi isključivo zaposlenicima. Nisu uočena dodatna ograničenja.

## 2.5 Pretpostavke i ovisnosti
Postoji mogućnost nepredviđenih situacija poput npr. kvara autobusa ili kioska, međutim ti problemi ne utječu na osnovne zahtjeve i ne očekuju se izmjene zahtjeva u tim slučajima.

## 2.6. Ostalo
Nije potrebno navesti dodatne aspekte softverskog rješenja.

# 3. Funkcionalni zahtjevi

**Identifikator**|**FZ-1**
-|-
**Zahtjev**|
**Obrazloženje**|
**Način provjere**|
**Prioritet [1-5]**|
**Izvor**|

**Identifikator**|**FZ-2**
-|-
**Zahtjev**|
**Obrazloženje**|
**Način provjere**|
**Prioritet [1-5]**|
**Izvor**|

**Identifikator**|**FZ-3**
-|-
**Zahtjev**|
**Obrazloženje**|
**Način provjere**|
**Prioritet [1-5]**|
**Izvor**|

**Identifikator**|**FZ-4**
-|-
**Zahtjev**|
**Obrazloženje**|
**Način provjere**|
**Prioritet [1-5]**|
**Izvor**|

**Identifikator**|**FZ-5**
-|-
**Zahtjev**|
**Obrazloženje**|
**Način provjere**|
**Prioritet [1-5]**|
**Izvor**|

**Identifikator**|**FZ-6**
-|-
**Zahtjev**|
**Obrazloženje**|
**Način provjere**|
**Prioritet [1-5]**|
**Izvor**|

**Identifikator**|**FZ-7**
-|-
**Zahtjev**|
**Obrazloženje**|
**Način provjere**|
**Prioritet [1-5]**|
**Izvor**|

**Identifikator**|**FZ-8**
-|-
**Zahtjev**|
**Obrazloženje**|
**Način provjere**|
**Prioritet [1-5]**|
**Izvor**|