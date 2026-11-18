# Spec 002 — Järjestä tapahtuma

## Tarina

Henkilökunnan jäsenenä haluan järjestää tapahtuman, joka varaa koko pelitilan, jotta yksittäisiä pelipisteitä ei varata tapahtuman ajaksi.

## Tila ja avoimet päätökset

Tapahtuman tarve ja koko tilan varaaminen ovat vahvistettuja (`docs/tilaus.md`). Tarkat oikeudet, kesto, varaushorisontti, aukioloaikojen soveltaminen, muokkaus ja peruminen ovat avoimia. Päällekkäisen yksittäisvarauksen tapauksessa luonnin hylkääminen on `docs/havainnot.md`:n väliaikainen oletus. Kahden tapahtuman päällekkäisyyden hylkääminen on tässä ehdotus. Näistä riippuvia kriteerejä ei toteuteta sitovina ennen vahvistusta.

## Käsitteet ja riippuvuudet

Tapahtuma sisältää tunnisteen, nimen, järjestäjän, pelitilan, aikavälin sekä lähdetiedon tallennusajan ja positiivisen version ilmoitusnäkymää varten. Tallennusaika asetetaan onnistuneessa luonnissa hallittavan kellon avulla, ja versio alkaa arvosta 1. Käsitteet perustuvat `docs/domain.md`:hen. Speksi 001 käyttää tapahtumia saatavuudessa, 005 määrittelee oikeudet ja 006 ilmoitukset. Tapahtuma kohdistuu tilaan, ei luontihetken pelipisteiden kopioon.

## Tekemiset

| Tekeminen | Onnistuu kun | Epäonnistuu kun |
| --- | --- | --- |
| Luo tapahtuma | Tekijällä on oikeus, tila löytyy ja tiedot ovat kelvollisia. | Oikeus puuttuu, tila ei löydy tai vahvistettu ristiriitasääntö rikkoutuu. |
| Katso tapahtumat | Hakuväli on kelvollinen ja tiedot ovat katselijalle sallittuja. | Virheellinen rajaus tai puuttuva oikeus suojattuihin tietoihin. |

## Säännöt ja paikka

1. Loppu on alkua myöhemmin ja välit ovat [alku, loppu). Nimi ei ole tyhjä. — Domain/Aikaväli ja Tapahtuma.
2. Vain oikeutettu henkilökunta luo tapahtuman; järjestäjä saadaan luotetusta käyttäjäkontekstista. — Application.
3. Tapahtuma sulkee kaikki tilan pisteet koko väliltä, myös myöhemmin lisätyt pisteet. — Application/saatavuus.
4. Alustavasti päällekkäinen voimassa oleva varaus tai tapahtuma estää luonnin. Peruttu varaus ei estä sitä. Varauksia ei peruta automaattisesti. — Application; ehdollinen sääntö.
5. Ristiriidan tarkistus ja tallennus ovat atomisia sekä tapahtuman että varauksen luonnissa. — Application ilmaisee ehdon, Infrastructure toteuttaa atomisuuden.
6. Opiskelijavarauksen kestorajaa ei sovelleta tapahtumaan ilman erillistä päätöstä. — Domain/Application.

## Hyväksymiskriteerit

Testit ovat itsenäisiä. P:ssä ovat pisteet A ja B. Päivä on 2026-02-10, testiaikavyöhyke Europe/Helsinki. Tekijällä on testin luontioikeus, ellei muuta mainita. Avoimista säännöistä riippuvat testit ovat ehdollisia.

**1. Luonti ja saatavuus**

Given: P on vapaa 15.00–17.00. When: Henkilökunta luo nimetyn tapahtuman. Then: Tapahtuma saa tunnisteen ja järjestäjän; A ja B eivät ole vapaita tapahtuman aikana.

**2. Yksittäisvaraus**

Given: Tapahtuma on 15.00–17.00. When: Opiskelija varaa A:n 16.00–17.00. Then: Varaus hylätään ristiriitana eikä tallennu.

**3. Olemassa oleva varaus — ehdollinen**

Given: A on varattu 16.00–17.00. When: Luodaan tapahtuma 15.00–17.00. Then: Hylkäysoletuksella tapahtuma estetään ja varaus säilyy.

**4. Rajat ja peruttu varaus — ehdollinen**

Given: Voimassa oleva varaus loppuu 15.00 ja varaus 16.00–17.00 on peruttu. When: Luodaan tapahtuma 15.00–17.00. Then: Nämä varaukset eivät estä luontia. Tapahtuma estää saatavuuden 15.00 mutta ei enää 17.00, jos muita esteitä ei ole.

**5. Virheelliset tiedot ja oikeudet**

Given: Tyhjä nimi, loppu ennen alkua, nollakesto, tuntematon tila tai puuttuva oikeus, kukin eri testissä. When: Tapahtuma luodaan. Then: Pyyntö hylätään tallentamatta.

**6. Samanaikainen tapahtuma ja varaus — ehdollinen**

Given: Tila on vapaa. When: Päällekkäiset tapahtuma ja varaus tallennetaan samanaikaisesti eri yhteyksillä. Then: Hylkäysoletuksella vain toinen onnistuu. Myös kaksi päällekkäistä tapahtumaa testataan vahvistetun säännön mukaan.

## Ei-tavoitteet

Ei osallistujailmoittautumista, toistuvia tapahtumia eikä tapahtuman muokkaamista tai perumista ilman lisämäärittelyä. Ilmoitusten toimitus kuuluu speksiin 006.

## Tehtävät ja tarkistukset

1. Vahvista avoimet säännöt ja kirjaa ristiriitapolitiikka `docs/domain.md`:hen sekä `docs/adr/0001-tapahtuma-ja-pelipisteet.md`:hen. Valmis kun ehdolliset kriteerit on hyväksytty tai muutettu.
2. Toteuta Domain-tarkistukset ja Application-käyttötapaukset. Valmis kun kriteerit 1–5 toimivat muistitallennuksella ja aikavälin rajat on testattu Domainissa.
3. Toteuta yhteinen atominen ristiriidantarkistus varauksille ja tapahtumille. Valmis kun kriteeri 6 toimii tietokannan eri yhteyksillä.
4. Kirjaa reitit, näkyvät kentät, pituusrajat ja HTTP-koodit `docs/rajapinta.md`:hen. Valmis kun HTTP-testit kattavat sopimuksen ja oikeudet sekä speksin 006 ilmoituksen lukuvirhe ei riko tapahtuman tallennusta.