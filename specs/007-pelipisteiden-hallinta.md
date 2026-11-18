# Spec 007 — Pelipisteiden hallinta

## Tarina

Tilan hallinnoijana haluan ylläpitää pelipisteiden tietoja ja käyttötilaa, jotta käyttäjät varaavat oikean laitteen ja vain käytössä olevat pisteet näkyvät vapaina.

## Tila ja avoimet päätökset

Domain-kuvaus sisältää tunnisteen, nimen, tyypin ja käyttötilan. Oikeudet, nimien ja tyyppien säännöt, lisääminen sekä käytöstä poiston voimaantulo ja vaikutus varauksiin on vahvistettava. Todelliset laitteet inventoidaan; tilauksen laitemääriä ei lisätä toimiviksi oletuksena. Television yhteiskäyttörajoite on avoin. Alla välitön käyttötila ja pysyvän poiston sijaan käytöstä poisto ovat ehdotus. Olemassa oleviin varauksiin osuva käytöstä poisto hylätään alustavasti; tämä on uusi, vahvistamaton ehdotus.

## Käsitteet ja riippuvuudet

Pelipiste kuuluu tilaan ja sillä on pysyvä Guid-tunniste (`stationId`) sekä erillinen ihmisen käyttämä merkkijonotunnus (`stationCode`). API:n varausviittaus käyttää Guid-tunnistetta; näkyvä tunnus vahvistetaan inventaariossa. Käyttötila ei tarkoita samaa kuin vapaa tai varattu. Saatavuus tulee speksistä 001, tapahtumat speksistä 002, oikeudet speksistä 005 ja käyttökatkoilmoitukset speksistä 006.

## Tekemiset

| Tekeminen | Onnistuu kun | Epäonnistuu kun |
| --- | --- | --- |
| Lisää piste | Oikeus, olemassa oleva tila ja kelvolliset tiedot. | Oikeus puuttuu tai tiedot ovat virheellisiä. |
| Muuta tietoja | Piste löytyy ja oikeus kattaa sen. | Tuntematon piste tai vanhentunut versio. |
| Vaihda käyttötilaa | Vahvistettu varauspolitiikka sallii muutoksen. | Muutos on ristiriidassa nykyisten tai tulevien varausten kanssa. |
| Katso hallintalista | Tekijällä on lukuoikeus. | Oikeus puuttuu. |

## Säännöt ja paikka

1. Tunniste on pysyvä; nimen muutos ei muuta varausviittauksia. — Domain/Infrastructure.
2. Nimi ei ole tyhjä ja tyyppi on hyväksytty. Nimen yksikäsitteisyys ja pituusraja vahvistetaan. — Domain/Application.
3. Tila ja käyttötila tarkistetaan myös varausta tallennettaessa atomisesti käyttötilamuutoksen kanssa. — Application/Infrastructure.
4. Pois käytöstä oleva piste ei ole varattavissa eikä vapaana. Käyttöön palautus ei ohita tapahtumia, varauksia tai aukioloa. — Application.
5. Alustavasti käytöstä poisto hylätään, jos pisteellä on voimassa oleva varaus, jonka loppu on nykyhetken jälkeen. Päättyneet ja perutut varaukset eivät estä muutosta. — Application; ehdollinen sääntö.
6. Käyttötilan vaihto ei peru varauksia automaattisesti. Kiireellisen huollon menettely varatulle pisteelle vahvistetaan erikseen. — Application.
7. Tässä ei poisteta pisteitä pysyvästi tai siirretä niitä toiseen tilaan. — Ehdotettu rajaus.
8. Samanaikainen muutos ei ylikirjoita uudempaa versiota huomaamatta. — Infrastructure.

## Hyväksymiskriteerit

Testit ovat itsenäisiä. P:ssä A on käytössä ja B pois käytöstä. Päivä on 2026-02-10, kello 10.00 ja aikavyöhyke Europe/Helsinki. Tiedot eivät ole inventaario. Tekijällä on testin hallintaoikeus, ellei muuta mainita.

**1. Lisääminen**

Given: P löytyy. When: Lisätään kelvollinen piste sovitulla alkuperäisellä käyttötilalla. Then: Se saa pysyvän tunnisteen ja näkyy hallintalistassa.

**2. Nimen muuttaminen**

Given: A:lla on varaus. When: A nimetään uudelleen. Then: Tunniste ja varauksen kohde säilyvät; uudessa haussa näkyy uusi nimi.

**3. Poissa käytöstä oleva piste**

Given: B on pois käytöstä. When: Haetaan saatavuus ja yritetään varata B. Then: B ei näy vapaana ja varaus estetään.

**4. Ristiriitainen käytöstä poisto — ehdollinen**

Given: A:lla on varaus 12.00–13.00. When: A poistetaan käytöstä 10.00. Then: Hylkäysehdotuksella muutos estetään ja varaus säilyy. Päättynyt tai peruttu varaus ei estä muutosta eri testissä.

**5. Käyttöön palautus tapahtuman aikana**

Given: P:ssä on tapahtuma 15.00–17.00. When: B palautetaan käyttöön 16.00. Then: B on käytössä mutta ei vapaana tapahtuman aikana.

**6. Kilpailutilanne — ehdollinen**

Given: A on vapaa. When: Käytöstä poisto ja uusi varaus tehdään samanaikaisesti eri yhteyksillä. Then: Hylkäysehdotuksella vain toinen onnistuu; ristiriitaista tilaa ei jää.

**7. Oikeudet ja tiedot**

Given: Puuttuva oikeus, tyhjä nimi tai tuntematon piste, kukin erikseen. When: Hallintatoimintoa yritetään. Then: Pyyntö estetään eikä tila muutu.

**8. Samanaikaiset muokkaukset**

Given: Kaksi hallinnoijaa lukee saman version. When: Molemmat muuttavat nimeä. Then: Toinen tallennus saa ristiriidan eikä ylikirjoita ensimmäistä huomaamatta.

## Ei-tavoitteet

Ei automaattista inventointia, ajastettua pistehuoltoa, pysyvää poistoa, yhteisen television resurssimallia eikä automaattista varausperumista.

## Tehtävät ja tarkistukset

1. Vahvista inventaario, oikeudet, nimeäminen ja käyttötilan varauspolitiikka. Valmis kun todelliset tiedot ja ehdolliset säännöt on dokumentoitu.
2. Toteuta Domain-tarkistukset ja Application-hallinta. Valmis kun kriteerit 1–5 ja 7 toimivat muistitallennuksella.
3. Toteuta tallennus, versiotarkistus ja käyttötilan atomisuus varauksen kanssa. Valmis kun kriteerit 6 ja 8 toimivat integraatiotesteissä.
4. Kirjaa reitit ja virheet `docs/rajapinta.md`:hen. Valmis kun HTTP-testit kattavat luvattomat muutokset ja speksin 001 saatavuus käyttää uutta käyttötilaa.
