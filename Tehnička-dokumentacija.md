# Ostali artefakti
- Trello | [Management Board](https://trello.com/b/Qm5LqJyq/management-board)
- GitHub repozitorij | [microsensor](https://github.com/doksara/microsensor) 
- Github | [Sonarqube reports](https://github.com/doksara/microsensor/wiki/Sonarqube-reports)

# Sadržaj
* [1. Uvod](https://github.com/doksara/microsensor/wiki/Tehni%C4%8Dka-dokumentacija#1-uvod)
* [2. Funkcionalni zahtjevi](https://github.com/doksara/microsensor/wiki/Tehni%C4%8Dka-dokumentacija#2-funkcionalni-zahtjevi)
* [3. Nefunkcionalni zahtjevi](https://github.com/doksara/microsensor/wiki/Tehni%C4%8Dka-dokumentacija#3-nefunkcionalni-zahtjevi)
* [4. Ograničenja](https://github.com/doksara/microsensor/wiki/Tehni%C4%8Dka-dokumentacija#4-ograni%C4%8Denja)
* [5. Dizajn arhitekture softvera](https://github.com/doksara/microsensor/wiki/Tehni%C4%8Dka-dokumentacija#5-dizajn-arhitekture-softvera)
     * [5.1. Web servis](https://github.com/doksara/microsensor/wiki/Tehni%C4%8Dka-dokumentacija#51-web-servis)
* [6. Modularnost](https://github.com/doksara/microsensor/wiki/Tehni%C4%8Dka-dokumentacija#6-modularnost)
* [7. Modeliranje aplikacije](https://github.com/doksara/microsensor/wiki/Tehni%C4%8Dka-dokumentacija#7-modeliranje-aplikacije)
     * [7.1. ERA model](https://github.com/doksara/microsensor/wiki/Tehni%C4%8Dka-dokumentacija#71-era-model)
     * [7.2. Mockup aplikacije](https://github.com/doksara/microsensor/wiki/Tehni%C4%8Dka-dokumentacija#72-mockup-aplikacije)
* [8. Testiranje prijave](https://github.com/doksara/microsensor/wiki/Tehni%C4%8Dka-dokumentacija#8-testiranje-prijave)


# 1. Uvod
<p align="justify">U ovome dokumentu opisat ćemo specifikaciju softverskih zahtjeva. Softver bi omogućio pregled podataka kao što su temperatura, vlaga zraka i količina svjetlosti u dvorani. Korisnici softvera imali bi uvid u podatke u realnom vremenu, ali i statističke podatke. Uz pomoć sustava, korisnik može prijaviti svoju prisutnost na predavanju u određenoj dvorani u kojoj se nalazi.</p>

# 2. Funkcionalni zahtjevi

<p align="justify">U ovome dokumentu opisat ćemo specifikaciju softverskih zahtjeva. Softver bi omogućio pregled podataka kao što su temperatura, vlaga zraka i količina svjetlosti u dvorani. Korisnici softvera imali bi uvid u podatke u realnom vremenu, ali i statističke podatke. Uz pomoć sustava, korisnik može prijaviti svoju prisutnost na predavanju u određenoj dvorani u kojoj se nalazi.</p>

* Sustav za prijavu 
     * Prilikom otvaranja aplikacije, korisnik je tražen za unos osobnih podataka koje je dobio od strane fakulteta kako bi se prijavio u aplikaciju. 

<div align="center">
<figure>
  <img src="https://github.com/doksara/microsensor/blob/master/Images/Korisnik.png">
</figure>
<p align="center"><i>Slika 1. Prikaz fragmenta ERA modela za funkcionalnost prijave</i></p>
</div>

<p align="justify">Tablica _korisnik_ sadrži atribute koji su vezani za korisnika. U tablicu spremamo ime, prezime, email i lozinku korisnika. Korisnika kreira referada kod upisa na fakultet.<p/>

<div align="center">
<figure>
  <img src="https://github.com/doksara/microsensor/blob/master/Images/Mockup/Prijava.PNG">
</figure>
<p align="center"><i>Slika 2. Prikaz Mockup-a za funkcionalnost prijave</i></p>
</div>

<div align="center">
<figure>
  <img src="https://github.com/doksara/microsensor/blob/master/Images/UseCasePrijava.jpg">
</figure>
<p align="center"><i>Slika 3. Prikaz Use Case dijagrama za funkcionalnost prijave</i></p>
</div>
<p align="justify"> Korisnici aplikacije (studenti) prijavljuju se pomoću svog AAI@EduHr elektroničkog identiteta. Nakon unosa korisničke oznake i lozinke, te pritiska na gumb prijave, aplikacija korisnika prebacuje na glavni zaslon aplikacije. </p>

* Sustav za mjerenje i prikaz podataka u realnom vremenu
     * Nakon prijave u aplikaciju, korisnik ima pregled u podatke očitane sa raznih senzora u realnom vremenu. 
<div align="center">
<figure>
  <img src="https://github.com/doksara/microsensor/blob/master/Images/Mjerenje%20podataka.png">
</figure>
<p align="center"><i>Slika 4. Prikaz fragmenta ERA modela za funkcionalnost prikaza realnih podataka</i></p>
</div>

<p align="justify">U tablicu _zgrada_ spremamo naziv zgrade, upravo zbog toga što fakultet može imati više zgrada u kojoj se održavaju predavanja. Tablica _dvorana_ služi nam za spremanje dvorana, te sadrži vanjski ključ na tablicu _zgrada_. U tablicu _mjerenje_ zapisujemo podatke koje dobivamo iz senzorskih očitanja. Zapisivat ćemo temperaturu, vlagu zraka, jakost svjetlosti, datum te dvoranu na koju se odnose navedena senzorska očitanja.</p>

<div align="center">
<figure>
  <img src="https://github.com/doksara/microsensor/blob/master/Images/Mockup/Realni_podaci.PNG">
</figure>
<p align="center"><i>Slika 5. Prikaz Mockup-a za funkcionalnost prikaza realnih podataka</i></p>
</div>

<div align="center">
<figure>
  <img src="https://github.com/doksara/microsensor/blob/master/Images/UseCasePodaci.jpg">
</figure>
<p align="center"><i>Slika 6. Prikaz Use Case dijagrama za funkcionalnost prikaza realnih podataka</i></p>
</div>
<p align="justify"> Na glavnom zaslonu aplikacije korisnik ima uvid u nekoliko podataka koji su dohvaćeni s micro:bit senzora. Podaci su mjereni u realnom vremenu unutar neke od prostorija fakulteta (na primjeru Dvorana 10), a na aplikaciji su prikazani sljedeći podaci: temperatura zraka, vlaga zraka, jačina svjetlosti. </p>

* Sustav za statistički prikaz podataka
     * Nakon prijave u aplikaciju, korisnik ima pregled u statističke podatke očitane sa raznih senzora kroz određeno razdoblje. Kako je prikaz statističkih podataka usko povezan s prikazom realnih podataka, nepotrebno je ponavljati prikaz dijagrama.

<div align="center">
<figure>
  <img src="https://github.com/doksara/microsensor/blob/master/Images/Mockup/Statisti%C4%8Dki_podaci.PNG">
</figure>
<p align="center"><i>Slika 7. Prikaz Mockup-a za funkcionalnost prikaza statističkih podataka</i></p>
</div>
<p align="justify"> Na glavnom zaslonu aplikacije korisnik ima uvid u nekoliko podataka koji su dohvaćeni s micro:bit senzora. Podaci su mjereni u realnom vremenu unutar neke od prostorija fakulteta (na primjeru Dvorana 10), a na aplikaciji su prikazani sljedeći podaci: temperatura zraka, vlaga zraka, jačina svjetlosti. </p>

* Sustav za prijavu prisutnosti na predavanju
     * Nakon prijave u aplikaciju, sustav dohvaća podatke sa senzora, točnije, u kojoj dvorani se nalazi, te korisnik može prijaviti svoju prisutnost na predavanju u dvorani u kojoj se nalazi.

<div align="center">
<figure>
  <img src="https://github.com/doksara/microsensor/blob/master/Images/Prusutstvo%20na%20kolegiju.png">
</figure>
<p align="center"><i>Slika 8. Prikaz fragmenta ERA modela za funkcionalnost prijave prisutstva</i></p>
</div>

<p align="justify">U tablicu _prisustvo_ bilježit ćemo prisutnost korisnika (studenata) na predavanju, zapravo ćemo zapisati koji korisnik je bio na određenom kolegiju određenog datuma. Tablica _studenti_na_kolegiju_ sadrži popis studenata koji su bili prisutni na određenom kolegiju. Zapravo se radi o vanjskim ključevima na tablicu kolegij i tablicu korisnik. Kako je prethodno navedeno, u tablicu _zgrada_ spremamo naziv zgrade, upravo zbog toga što fakultet može imati više zgrada u kojoj se održavaju predavanja. Tablica _dvorana_ služi nam za spremanje dvorana, te sadrži vanjski ključ na tablicu _zgrada_. U tablicu _raspored_ spremamo podatke o održavanju predavanja određenog kolegija (koji je ujedno i vanjski ključ na tablicu _kolegij_) u određenoj dvorani (koja je ujedno i vanjski ključ na tablicu _dvorana_) te sadrži podatke o vremenu predavanja. </p>

<div align="center">
<figure>
  <img src="https://github.com/doksara/microsensor/blob/master/Images/Mockup/newPrijava_prisustva.PNG">
</figure>
<p align="center"><i>Slika 9. Prikaz Mockup-a za funkcionalnost prijave prisutstva</i></p>
</div>

<div align="center">
<figure>
  <img src="https://github.com/doksara/microsensor/blob/master/Images/UseCasePrisutstvoPrijava.jpg">
</figure>
<p align="center"><i>Slika 10. Prikaz Use Case dijagrama za funkcionalnost prijave prisutstva</i></p>
</div>
<p align="justify"> Kada korisnik odabere opciju „Prijava prisustva“ aplikacija automatski dohvaća podatke o kolegiju na kojem student želi zabilježiti svoje prisustvo, odnosno podatke o dvorani u kojoj se trenutno održava isti kolegij. Pritiskom na gumb „Prijavi se“ korisnik izvršava prijavu prisustva. </p>


# 3. Nefunkcionalni zahtjevi

<p align="justify"> Nefunkcionalni zahtjevi zapravo su opisnici sustava. Oni moraju biti potpuni i konzistentni kako nebi došlo do raznih poteškoća u radu aplikacije. Razlikujemo tri tipa nefunkcionalnih zahtjeva, a to su zahtjevi programskog produkta, organizacijski zahtjevi i vanjski zahtjevi. <ul>Zahtjevi programskog produkta su: <li>Sustav mora raditi na Android operativnom sustavu</li><li>Sustav mora imati vrijeme odaziva manje od 3 sekunde</li><li>Sustav mora biti spojen na internet</li><li>Sustav mora biti stalno dostupan</li><li>Sustav mora posjedovati Bluetooth</li></ul> <ul>Organizacijski zahtjevi su: <li>Korištenje micro:bit-a</li><li>Korištenje podataka s micro:bita na mobilnom uređaju</li></ul><ul>Vanjski zahtjevi su: <li>Sustav mora biti siguran</li><li>Sustav mora održavati privatnost podataka</li></ul></p></p>

# 4. Ograničenja

<p align="justify">Aplikacija je vezana samo uz Android tehnologiju i za njeno korištenje potrebno je imati minimalnu verziju sustava Android 7.0 Nougat (SDK 24). Isto tako, aplikacija je namijenjena korištenju na fakultetima, pa je za prijavu u aplikaciju potrebno imati AAI@EduHR korisnički račun.</p>

# 5. Dizajn arhitekture softvera

<p align="justify">Slika prikazuje višu razinu arhitekture sustava u kojem aplikacija Microsensor radi, te prikazuje poveznice između arhitekturalnih jedinica. Kako bi aplikacija nesmetano mogla raditi potrebno je biti povezan na internet iz razloga što se baza podataka nalazi na udaljenom web poslužitelju. Komunikacija između između mobilnog i microbit uređaja se ostvaruje putem bluetooth tehnologije, gdje je microbit uređaj postavljen u "beacon" modu, tj. odašilje podatke svim uređajima u blizini. Baza podataka je implementirana u MySQL sustavu za upravljanje bazom podataka, a hostana je na besplatnom hosting sustavu 000webhost.com </p><br>

<figure>
  <img src="https://i.imgur.com/YSZRbma.png">
</figure>
<p align="center"><i>Slika 1. Prikaz više razine arhitekture sustava</i></p><br>

<div>

<p align="justify"> Kako bi još bolje shvatili funkcionalnost sustava, u nastavku je prikazana niža razina arhitekture sustava. Korisnici aplikacije dobivaju informacije i upravljaju aplikacijom preko korisničkog sučelja. To sučelje predaju podatke dobivene od korisnika modulu za obradu podataka koji ih nakon obrade šalje prezentacijskom modulu koji vrši prikaz na mobilnom uređaju. U prezentacijskom modulu je korištena <a href="http://jakewharton.github.io/butterknife/">Butter Knife</a> biblioteka koja omogućuje spajanje (engl. <i>binding</i>) polja i metoda sa prikazom (engl. <i>view</i>) pomoću anotacija. Modul za komunikaciju putem Bluetooth veze povezuje se sa Microbitom preko sučelja Bluetooth Low Energy. Microbit šalje podatke sa senzora na svoje Bluetooth sučelje koje ga prosljeđuje Android mobilnom uređaju. Modul za obradu podataka koristi modul za slanje web zahtjeva kako bi poslao i primio podatke iz baze podataka. Modul za slanje web zahtjeva sučelje je prema web servisu koji se odvija na web poslužitelju i komunicira sa bazom podataka. Valja napomenuti da ovaj modul koristi 3 vanjske biblioteke: </p>
<ol type="1" style="text-align: float: left">
   <li><a href="https://square.github.io/retrofit/">Retrofit</a> - služi za "pretvaranje" vanjskog web servisa u Java sučelje</li>
   <li><a href="https://github.com/google/gson">GSON</a> - služi za pretvorbu JSON objekta u Java objekte i obrnuto</li>
   <li><a href="http://square.github.io/okhttp/">OkHttp</a> - HTTP klijent koji omogućava slanje i primanje više zahtjeva unutar jednog socketa</li>
</ol>

<p align="justify">Web servis ovisno o zahtjevima koje zaprima od modula za slanje web zahtjeva obavlja čitanje ili pisanje u bazu podataka.</p><br>

<figure>
  <img src="https://github.com/doksara/microsensor/blob/master/Images/microsensor_arhitektura_niza_razina.png">
</figure>
<p align="center"><i>Slika 2. Prikaz niže razine arhitekture sustava</i></p>

</div>

## 5.1. WEB servis
<p align="justify">Svi podaci koje aplikacija dohvaća sa microbita pohranjuju se u bazu podataka koja se nalazi na udaljenom serveru. S obzirom da je arhitektura sustava takva da se ne koristi lokalna baza podataka na mobilnom uređaju, kako bi se ostvarilo slanje podataka s mobilnog uređaja u bazu podataka implementirat će se web servisi koji će omogućiti slanje i čitanje podataka iz baze. WEB servis je skripta koja je pohranjena na poslužitelju se odgovarajućom URL adresom 
na koju se šalju HTTP zahtjevi kako bi se ostvarila komunikacija. HTTP zahtjevi se iz android aplikacije šalju koristeći Retrofit. Nakon što skripta primi HTTP zahtjev izvrše se određeni upiti nad bazom podataka te se isti podaci vraćaju natrag mobilnoj aplikaciji u JSON obliku. Sve skripte web servisa biti će napisane u PHP programskom jeziku. Za svaku pojedinu aktivnost bit će napravljena poseban skripta, premda je moguće staviti i sve u jednu, ali zbog preglednosti će biti razdvojene. Trenutno nakon prvog sprinta kreirana je klasa koja omogućuje povezivanje na bazu podataka, te izvršavanje select, insert, update i delete upita. Kako je u prvom sprintu napravljena samo funkcionalnost prijave implementirana je skripta provjeraPrijave.php koja prima email i lozinku korisnika koji se prijavljuje, a zatim provjerava postoji li takav korisnik u bazi. Interno je u timu dogovoreno da je struktura JSON odgovora sljedeća:</p>

<figure>
  <img src="https://i.imgur.com/31cPyPx.png">
</figure>
<p align="center"><i>Slika 3. Struktura JSON odgovora web servisa</i></p>

<p align="justify">U navedenom JSON formatu success je 0 ako je neuspješno izvršen HTTP poziv (pogrešni parametri ili nema podataka), a 1 je ukoliko JSON sadrži neke podatke. Message opisuje odgovor, dok data sadrži podatke koji su rezultat upita u bazi. Npr. kod provjere prijave ako je se korisnik uspješno prijavio JSON u data polju sadrži ime, prezime, email i id korisnika, dok je u ostalim slučajevima polje data prazno.</p>

<figure>
  <img src="https://github.com/doksara/microsensor/blob/master/Images/provjeraPrijaveWEBServis.png">
</figure>
<p align="center"><i>Slika 4. Prikaz odgovora web servisa kod uspješne prijave</i></p>

# 6. Modularnost
S ciljem implementacije programskog proizvoda sa čistom arhitekturom, prilikom razvoja funkcionalnosti 'Prikaz statističkih podataka' korišten je princip modularnosti. Sukladno tome, svaki način prikaza statističkih podataka biti će izdvojen kao zaseban modul (komponenta). 

![Modularnost](https://i.imgur.com/topmorF.png)

U ovom slučaju, prikaz statističkih podataka u obliku liste (**ListModuleFragment**) čini jedan modul, a prikaz statističkih podataka u obliku grafa (**GraphModuleFragment**) čini drugi modul. Na ovaj način sustav postaje slabo povezan (engl. _loose coupled_) jer komponente sustava nemaju puno znanja o drugim komponentama, te tako ne ovise previše jedna o drugoj. Svaki modul (komponenta) se tako može isključiti ili uključiti po potrebi. Nadalje, sustav je dostupan za proširenje pa se tako dodavanje novog prikaza statističkih podataka (npr. u obliku izvještaja) može izvesti jednostavnim kreiranjem novog modula te implementacijom sučelja (**Display Module**) koji **StatisticsViewFragment** zahtjeva.

# 7. Modeliranje aplikacije
<p align="justify">Kod modeliranja aplikacije koristit ćemo razne dijagrame i modele kako bi prikazali rad aplikacije i njenje funkcionalnosti, te ćemo ih detaljno analizirati i opisati.</p>

## 7.1. ERA model
<p align="justify">Prvi model kojeg ćemo opisati te čini osnovu aplikacije je ERA model. Za izradu ERA modela i cjelokupne baze podataka koristili smo MySQL Workbench.</p>

<figure>
  <img src="https://github.com/doksara/microsensor/blob/master/Images/era.png">
</figure>
<p align="center"><i>Slika 5. Prikaz ERA modela</i><p>

<p align="justify">ERA model aplikacije sastoji se od osam entiteta: _kolegij_, _zgrada_, _korisnik_, _dvorana_, _mjerenje_, _raspored_, _prisutstvo_, _studenti_na_kolegiju_. Sve veze na modelu su 1:N.</p>

<p align="justify">Tablica _korisnik_ sadrži atribute koji su vezani za korisnika. U tablicu spremamo ime, prezime, email i lozinku korisnika. Korisnika kreira referada kod upisa na fakultet. Nadalje, u tablicu _kolegij_ spremat ćemo nazive svih kolegija na fakultetu. U tablicu _prisustvo_ bilježit ćemo prisutnost korisnika (studenata) na predavanju, zapravo ćemo zapisati koji korisnik je bio na određenom kolegiju određenog datuma. Tablica _studenti_na_kolegiju_ sadrži popis studenata koji su bili prisutni na određenom kolegiju. Zapravo se radi o vanjskim ključevima na tablicu kolegij i tablicu korisnik. /p>

<p align="justify">U tablicu _zgrada_ spremamo naziv zgrade, upravo zbog toga što fakultet može imati više zgrada u kojoj se održavaju predavanja. Tablica _dvorana_ služi nam za spremanje dvorana, te sadrži vanjski ključ na tablicu _zgrada_. U tablicu _raspored_ spremamo podatke o održavanju predavanja određenog kolegija (koji je ujedno i vanjski ključ na tablicu _kolegij_) u određenoj dvorani (koja je ujedno i vanjski ključ na tablicu _dvorana_) te sadrži podatke o vremenu predavanja. U tablicu _mjerenje_ zapisujemo podatke koje dobivamo iz senzorskih očitanja. Zapisivat ćemo temperaturu, vlagu zraka, jakost svjetlosti, datum te dvoranu na koju se odnose navedena senzorska očitanja. </p>

## 7.2. Mockup aplikacije

<div align="center">

<figure>
  <img src="https://github.com/doksara/microsensor/blob/master/Images/Mockup/Prijava.PNG">
</figure>
<p align="center"><i>Slika 6. Prikaz prijave u aplikaciju</i><p>



<figure>
  <img src="https://github.com/doksara/microsensor/blob/master/Images/Mockup/Izbornik.PNG">
</figure>
<p align="center"><i>Slika 7. Prikaz izbornika aplikacije</i><p>

<p align="justify"> Pritiskom na gumb u gornjem lijevom kutu aplikacije otvara se glavni izbornik. Pomoću glavnog izbornika korisnik može birati između nekoliko ponuđenih opcija. Pritiskom na opciju „Prijava prisustva“  korisnik se prebacuje na novi ekran na kojem može prijaviti svoje prisustvo na nastavi, dok pritiskom na opciju „Statistički podaci“ korisnik dobije uvid u statističke podatke o svim mjerenim vremenskim podacima. Također je dostupna opcija odjave iz aplikacije.</p>

<figure>
  <img src="https://github.com/doksara/microsensor/blob/master/Images/Mockup/newPrijava_prisustva.PNG">
</figure>
<p align="center"><i>Slika 8. Prikaz prijave prisutstva</i><p>

<p align="justify"> Kada korisnik odabere opciju „Prijava prisustva“ aplikacija automatski dohvaća podatke o kolegiju na kojem student želi zabilježiti svoje prisustvo, odnosno podatke o dvorani u kojoj se trenutno održava isti kolegij. Pritiskom na gumb „Prijavi se“ korisnik izvršava prijavu prisustva. </p>

<figure>
  <img src="https://github.com/doksara/microsensor/blob/master/Images/Mockup/Realni_podaci.PNG">
</figure>
<p align="center"><i>Slika 9. Prikaz realnih podataka senzora</i><p>
<figure>

<p align="justify"> Na glavnom zaslonu aplikacije korisnik ima uvid u nekoliko podataka koji su dohvaćeni s micro:bit senzora. Podaci su mjereni u realnom vremenu unutar neke od prostorija fakulteta (na primjeru Dvorana 10), a na aplikaciji su prikazani sljedeći podaci: temperatura zraka, vlaga zraka, jačina svjetlosti. </p>


  <img align="center" src="https://github.com/doksara/microsensor/blob/master/Images/Mockup/Statisti%C4%8Dki_podaci.PNG">
</figure>
<p align="center"><i>Slika 10. Prikaz statističkih podataka senzora</i><p>

<p align="justify"> Odabirom opcije „Statistički podaci“ na glavnom izborniku aplikacije korisnik dobiva uvid u podatke mjerene u nekom prošlom vremenu. Na primjeru zaslona aplikacije vidljivi su podaci mjereni u protekla četiri dana, odnosno dnevne varijacije između temperature i vlage zraka, te jačine svjetlosti. Putem jednostavnog grafa vizualno su prikazane razlike između izmjerenih temperatura zraka za neko prošlo vrijeme, u ovom slučaju za period od četiri dana.</p>

</div>

# 8. Testiranje prijave

<p align="justify">Korisnik koji postoji u bazi podataka:<br>
Email: admin@foi.hr<br>
Password: admin<br>

Zbog različitih postavki operacijskog sustava nekada se zabranjuje pozivanje web servisa putem HTTP veze pa se pojavi error: java.net.UnknownServiceException: CLEARTEXT communication to airmicrosensor.000webhostapp.com not permitted by network security policy. Zbog toga je unutar AndroidManifest.xml potrebno unutar oznake application dodati android:usesCleartextTraffic="true".</p>