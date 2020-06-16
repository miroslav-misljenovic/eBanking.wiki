Miroslav Mišljenović

## eBanking: predikcija podataka

Predmet: Razvoj softvera 2

Nastavnik: dr Vladimir Filipović, profesor

Asistent: dr Danijela Simić

Master studije Informatike

Matematički fakultet

Univerzitet u Beogradu

***
Sadržaj:

1. Uvod
2. Predikcija podataka
3. Linearna predikcija
4. Linearna regresija
5. Eksponencijalno izravnavanje
6. Zaključak
7. Zahvalnost
8. Literatura
***

### Uvod
U ovom projektu obrađen je problem kako će se neka valuta menjati kroz vreme.
Podaci su prikupljani sa [sajta](https://api.exchangeratesapi.io/) na kome su dostupne vrednosti 32 valute u odnosu na baznu valutu Euro. 

Podaci se automatski ažuriraju (ako je potrebno) pri pokretanju aplikacije na sledeći način. Ukoliko se aplikacija prvi put pokreće, u bazu se dodaju podaci počevši od 01.01.2020. godine do datuma pokretanja aplikacije. Pri ponovnom pokretanju aplikacije, u bazu se dodaju samo podaci od datuma poslednjeg ažuriranja baze do datuma pokretanja aplikacije.

Sam API daje kursne liste samo za radne dane. Ukoliko se pozove za dane vikenda, vratiće kursnu listu za poslednji radni dan. Tako je realizovano punjenje baze, drugim rečima, u bazi postoje podaci za svaki dan vremenskog perioda od 01.01.2020. do datuma pokretanja aplikacije. Time se postiže datumska "ekvidistantnost" podataka u bazi, što je u dobroj saglasnosti sa metodama predikcije realizovanih u projektu.

Na naslovnoj strani aplikacije, prikazana je kursna lista za današnji dan. Takođe, implementirane su još dve funkionalnosti, jedna za dobijanje kursne liste za željeni datum, a druga za predikciju ponašanja valute u budućnosti.
Iz dva padajuća menija biraju se dve valute za koje će se vršiti željena predikcija u vremenskom intervalu koje zadaje korisnik. Rezultati predikcije prikazuju se na grafikonu koji je realizovan pomoću _FusionCharts.NET_ biblioteke.
***
### Predikcija podataka
U praksi se često javlja situacija da se prikupljaju podaci do određenog trenutka, a interesuje nas šta će se desiti u budućnosti. U matematici se takvi postupci nazivaju ekstrapolacionim. Tako, na primer, prikupljaju se podaci o vodostaju reka, a interesuje nas kakva će biti situacija u narednim trenucima (zbog eventualne poplave ili sl.). Ako podaci iz vremenskog domena, onda je moguća ekstrapolacija na obe strane. Sam postupak ekstrapolacije se ne preporučuje za veliki broj budućih tačaka, jer se, skoro sigurno, neće dobiti saglasnost sa stvarnim podacima.

Realizovane su tri jednostavne metode za predviđanje podataka, kojima se pokazuju neka ponašanja koja se mogu očekivati.
Karakteristika mnogih metoda je postojanje parametara kojima se sužava skup mogućih rešenja. Stoga je realizovana jedna takva metoda, koja zavisi od jednog parametra.

Korisnik bira početni i završni datum za koje želi da vrši predikciju. Dakle, poznate vrednosti su od početnog do današnjeg datuma, a predviđaju se vrednosti za buduće dane, zaključno sa izabranim završnim datumom.

Predikcija ponašanja kursa neke valute u budućnosti je teška, kao posledica mnogih procesa na tržištu novca, međubankarskih dogovora itd. Prikazane su dve valute, u dve skale vrednosti na y-osama, tako da se simultano mogu pratiti promene njihovih vrednosti, dobijenih izabranom predikcijom. 

***
### Linearna predikcija
Linearna predikcija je jedna od najjednostavnijih. Ona se realizuje tako što se izračunava inkrement koje se dobija kao razlika vrednosti valuta na današnji dan i u željenom početnom trenutku, podeljena brojem dana u tom vremenskom intervalu. Dobijeni inkrement se dodaje na vrednost valute u prethodnom trenutku, sve do željenog poslednjeg datuma. 

Linearna predikcija daje dobre rezultate kod skoro monotono rastućih/opadajućih vrednosti valuta.
Linearna predikcija daje loše rezultate kod oscilatornih promena vrednosti valuta. Tako, na primer, ako se za početni trenutak uzima minimalna vrednost oscilacije, a na današnji dan se dobija maksimalna vrednost oscilacije, velika je verovatnoća da će tako izabrani podaci dati veliku grešku predviđanja.
***
### Linearna regresija
Mnogi procesi u prirodi imaju linearno ponašanje, pa je od interesa da se nađe dobar linearni reprezent podataka tih procesa. Kao što je poznato, linearna funkcija je zadata sa dva parametra _alfa_ i _beta_, i glasi _y = alfa + beta * x_.
Za zadatih _n_ tačaka, izračunavaju se koeficijenti _alfa_ i _beta_ koji minimizuju zbir kvadrata grešaka pojedinih tačaka, po formulama: ![Formule](https://raw.githubusercontent.com/miroslav-misljenovic/eBanking/master/eBanking/eBanking/formule.png)

gde se nadvučene promenljive odnose na aritmetičke sredine.
Sada se za pojedine vrednosti na x-osi uzimaju odgovarajuće vrednosti linearne funkcije kao predviđanja.

Dobri rezultati se linearnom regresijom postižu kada se "oblak" podataka grupiše oko neke prave.
U ostalim slučajevima, dobijaju se ne tako dobra predviđanja. Klasičan primer kvaliteta aproksimacije linearnom regresijom je dat kvartetom američkog statističara Anskomba.
![Kvartet](https://upload.wikimedia.org/wikipedia/commons/thumb/e/ec/Anscombe%27s_quartet_3.svg/1024px-Anscombe%27s_quartet_3.svg.png)

Četiri skupa podataka su napravljeni tako da imaju istu regresionu pravu (jednake su aritmetičke sredine, standardne devijacije i korelacije), a grafički izgledaju potpuno različito. Anskombov kvartet ilustruje nedostatke oslanjanja samo na model, a bez razumevanja veza između promenljivih. Ne zna se kako je Anskomb došao do ovih skupova.

***
### Eksponencijalno izravnavanje
U prethodnim metodama su vrednosti podataka bile tretirane kao jednako važne. U nekim primerima, ta pretpostavka nije najbolja. Tako, na primer, ako želimo predviđanje nivoa vode u rekama, onda nam je značajnija bliska istorija nivoa vode, u odnosu na podatke koji su iz dalje prošlosti. 

Jedna od metoda koje daju više značaja podacima iz bliže prošlosti je metoda eksponencijalnog izravnavanja. Ova metoda zavisi od jednog parametra _alfa_ koji uzima vrednost iz intervala (0, 1).
![SESformule](https://raw.githubusercontent.com/miroslav-misljenovic/eBanking/master/eBanking/eBanking/SESformule.png)

Pretpostavlja se da postoje podaci u vremenskom periodu od 1 do T. Izračunavanje predviđanja u vremenskom trenutku T+1 se realizuje po prethodnoj formuli. Lako je pokazati da zbir koeficijenata teži jedinici, a pošto su koeficijenti pozitivni, onda je reč o "skoro" konveksnoj kombinaciji tih vrednosti, što ima za posledicu dobra svojstva metode.
Takođe, iz formule je očigledno da svaki naredni podatak ima koeficijent koji je 1-_alfa_ puta manji od prethodnog, pa samim tim teži nuli, odnosno uticaj takvih sabiraka je sve manji i manji. 

Brzina konvergencije niza koeficijenata je geometrijska i zavisi od _alfa_, pa je bez smanjenja tačnosti izračunavanja uzeto samo onoliko sabiraka čiji su koeficijenti veći od 0.00001.
***
### Zaključak
U projektu su realizovane neke od jednostavnijih statističkih tehnika za predviđanje ponašanja neke valute u budućnosti. Složenije statističke tehnike obuhvataju periodične, sezonske, godišnje vremenske serije i zahtevaju složeniji matematički aparat.

Vrednosti valuta su dobijene preko API-ja za sve interesantne dane počev od 01.01.2020. godine. 

Osnovni cilj projekta bio je da se na jednostavan i prihvatljiv način prikažu izabrane vrste predviđanja. U tom cilju je korišćen paket _FusionCharts_ za .NET platformu.

Budući rad bi se mogao koncentrisati oko sledećih pitanja:
* složenije statističke tehnike
* upotreba programskog jezika R, u kome su implementirane mnoge statističke metode
* grafičko okruženje sa većim mogućnostima kontrole podataka koji se prikazuju
* ugrađivanje funkcionalnosti ovog projekta u neki širi projekat

***
### Zahvalnost
Zahvaljujem se profesoru Vladimiru Filipoviću i asistentu Danijeli Simić na nesebičnoj pomoći u savladavanju gradiva kursa, kao i pri izradi projekta.
Takođe, za svaku pohvalu je i obilje korisnog materijala koji se nalazi na [sajtu](https://github.com/MatfRS2/RS2).

***
### Literatura
1. https://api.exchangeratesapi.io/, API za valute u JSON formatu za zadati datum, pristupljeno 15.06.2020.
2. https://www.fusioncharts.com/, sajt za grafički prikaz podataka, pristupljeno 01.06.2020.
3. https://en.wikipedia.org/wiki/Anscombe%27s_quartet, pristupljeno 16.06.2020.
4. Rob J Hyndman i George Athanasopoulos, Forecasting: Principles and Practice, Monash University, Australia, https://otexts.com/fpp2/, pristupljeno 16.06.2020.
5. https://github.com/MatfRS2/RS2, pristupljeno 16.06.2020.