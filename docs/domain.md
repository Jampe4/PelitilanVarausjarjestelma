# Domain — pelitilan varausjärjestelmä

Taktinen DDD-kuvaus: sanasto, käsitteet ja säännöt paikkoineen. Ei bounded contexteja eikä domain-eventtejä. Oletuksiin perustuvat säännöt on merkitty sanalla *(oletus)*; niiden lähde on `docs/havainnot.md`, osio "Avoimet".

## Sanasto

Asiakkaan sanat. Sarake "Koodissa" on ainoa sallittu nimi koodissa.

| Sana | Koodissa | Yksi lause |
| --- | --- | --- |
| **Pelipiste** | `Station` | Yksi varattava laite: tietokone tai konsoli. Tunnukset PC-1…PC-6, PS5, SWITCH. |
| **Varaus** | `Reservation` | Yhden pelipisteen varaus yhdelle varaajalle yhdelle aikavälille. |
| **Pelitila** | — | Huone E303, jossa pelipisteet ovat. Tässä versiossa pelitiloja on yksi, joten sillä ei ole omaa luokkaa. |
| **Tapahtuma** | `Event` | Henkilökunnan järjestämä tilaisuus, joka varaa koko pelitilan aikavälille. Sillä on nimi (`Name`). |
| **Varaaja** | `Reservation.ReservedBy` | Kirjautunut käyttäjä, joka tekee varauksen ja vastaa siitä, myös kun varaa kaverille. |
| **Järjestäjä** | `Event.OrganizedBy` | Henkilökunta- tai admin-käyttäjä, joka loi tapahtuman. |
| **Aikaväli** | `TimeSlot` | Alku- ja loppuhetki 15 minuutin tarkkuudella. |
| **Aukioloaika** | `OpeningHours` | Aika, jonka sisällä varaukset ja tapahtumat ovat: joka päivä klo 8–20. |
| **Käyttäjä** | `User` | Koulun sähköpostilla kirjautunut henkilö. |
| **Rooli** | `Role` | Opiskelija (`Student`), henkilökunta (`Staff`) tai admin (`Admin`). |
| **Kiintiö** | `DailyQuota` | Varaajan voimassa olevien varausten yhteiskesto kalenteripäivässä, enintään 4 h. Samanaikaiset välit lasketaan kerran (välien yhdiste). Specit käyttävät vain tätä sanaa, eivät esimerkiksi sanaa "päiväkiintiö". |
| **Kalenteripäivä** | `DateOnly` | Päivämäärä Suomen ajassa (säännöt 5 ja 12). |
| **Kirjautunut / kirjautumaton** | — | Kirjautunut on käyttäjä, jolla on sähköposti ja tunnettu rooli. Muut ovat kirjautumattomia. Kehitysvaiheessa tämä tunnistetaan otsakkeista (arkkitehtuuri.md). |
| **Kaveri** | — | Henkilö, jolle varaaja varaa pisteen. Hänestä ei tallenneta mitään, eikä hän ole käsite koodissa. |
| **Testiaineisto** | — | Testien yhteinen lähtökohta (testaus.md). Specit sanovat siitä "testiaineisto", eivät "lähtötila", koska *tila* tarkoittaa vain `Status`ia. |
| **Peruminen** | `Cancel` | Varauksen tai tapahtuman merkitseminen perutuksi. Mitään ei poisteta. |
| **Tila** (voimassaolo) | `Status`: `Active`, `Cancelled` | Varauksen tai tapahtuman tila: voimassa tai peruttu. Ei tarkoita huonetta, joka on *pelitila*. |
| **Pelipisteen tyyppi** | `StationType`: `Computer`, `Console` | Tietokone tai konsoli. |
| **Käytössä / pois käytöstä** | `Station.InUse` | Onko pelipiste varattavissa (sääntö 13). |
| **Luotu** | `Reservation.CreatedAt` | Hetki, jolloin varaus tehtiin. |
| **Vapaana nyt / tänään** | `Availability` | Laskettu näkymä: mikä pelipiste on vapaa juuri nyt ja mitkä välit tiettynä päivänä (oletus tänään) ovat vapaita (`freeSlots`). Tekemisen nimi on **katso vapaat**. |
| **Syykoodi** | `ErrorCode` | Rikotun säännön koodi, esim. `STATION_ALREADY_RESERVED` (specien Syykoodit-taulukot). |
| **Tulos** | `Result` | Sääntötarkistuksen paluuarvo: onnistui, tai epäonnistui syykoodin kanssa. Sääntövirhe ei ole poikkeus. |
| **Estävät varaukset** | `conflicts` | Varaukset, joiden takia tapahtumaa ei voi luoda (sääntö 10). |
| **Paginaatio** | `page`, `pageSize`, `totalCount` | Listan jakaminen sivuihin (rajapinta.md). |

Valinnat:
- Asiakas puhuu sekä "koneesta" että "pelipisteestä". Valittiin **pelipiste**, koska myös konsolit varataan.
- Asiakas sanoo "koko tila". Dokumenteissa huone on **pelitila**, jotta sana *tila* jää tarkoittamaan vain voimassa/peruttu-tilaa.
- Tunnisteet ovat koodissa englanniksi kurssin tavan mukaan, myös testien nimet.
- Taulukko nimeää käsitteet. Teknisten tyyppien nimet (`IClock`, `FixedClock`, `IUnitOfWork` jne.) ovat arkkitehtuuri.md:ssä ja testaus.md:ssä.

## Käsitteet

Kentät sanoina.

- **Pelipiste:** tunnus (esim. PC-3), tyyppi (tietokone tai konsoli), käytössä (kyllä/ei).
- **Varaus:** tunniste, pelipiste, varaaja, aikaväli, tila (voimassa tai peruttu), luotu-hetki.
- **Tapahtuma:** tunniste, nimi (pakollinen, näkyy kaikille), järjestäjä, aikaväli, tila (voimassa tai peruttu).
- **Käyttäjä:** sähköposti, rooli.
- **Aikaväli:** alku, loppu.
- **Aukioloaika:** avautuu klo 8.00, sulkeutuu klo 20.00.

Kahdeksan pelipistettä ja niiden tyypit ovat `docs/havainnot.md`:n taulukossa.

## Invariantit

Paikan ratkaisee kysymys: *mitä tietoa tarkistus tarvitsee?* Jos riittää yhden olion oma data, Paikka on entiteetti tai arvo. Jos tarvitaan haku tai toinen olio, Paikka on use case. Nykyhetki annetaan aina parametrina, jotta sääntöjä voi testata ilman oikeaa kelloa.

| # | Sääntö | Paikka | Mitä tietoa tarkistus tarvitsee — ja siksi juuri siinä |
| --- | --- | --- | --- |
| 1 | Aikavälin alku on ennen loppua. | **Aikaväli** (arvo) | Vain kaksi omaa kellonaikaa. Virheellistä aikaväliä ei voi edes luoda. |
| 2 | Aikavälin alku ja loppu ovat 15 minuutin tarkkuudella (:00, :15, :30, :45). | **Aikaväli** (arvo) | Vain omat kellonajat. |
| 3 | Varaus ja tapahtuma ovat aukioloajan sisällä: alku aikaisintaan 8.00 ja loppu viimeistään 20.00 samana päivänä. | **Aukioloaika** (arvo) | Aikaväli ja kiinteä aukioloaika. Mitään ei tarvitse hakea, koska aukioloaika on sama joka päivä *(oletus)*. |
| 4 | Yksi varaus kestää vähintään 30 min ja enintään 4 h. | **Varaus** | Vain varauksen oma aikaväli. |
| 5 | Varauksen alku ei ole menneisyydessä, ja alun päivämäärä on enintään 60 kalenteripäivää tästä päivästä *(oletus)*. Esimerkiksi torstaina 3.12.2026 voi varata maanantaihin 1.2.2027 asti, minä kellonaikana tahansa. Alku tasan nyt on sallittu, mutta sellaista varausta ei voi enää perua (sääntö 6). | **Varaus** | Oma alku ja nykyhetki parametrina. |
| 6 | Varauksen voi perua vain ennen sen alkua. Sääntö koskee kaikkia rooleja. | **Varaus** | Oma alku ja nykyhetki parametrina. |
| 7 | Peruttua varausta ei voi perua uudelleen. | **Varaus** | Oma tila. |
| 8 | Samaa pelipistettä ei voi varata kahdelle samaan aikaan. Vain voimassa olevat varaukset lasketaan. | **Use case** (varaa pelipiste) | Haku saman pelipisteen muista varauksista. Yksi varaus ei tiedä toisista. |
| 9 | Tapahtuman aikana ei ole yksittäisvarauksia. | **Use case** (varaa pelipiste) | Haku voimassa olevista tapahtumista. Varaus ei tiedä tapahtumista. |
| 10 | Tapahtumaa ei voi luoda, jos sen aikavälillä on yksikin voimassa oleva varaus *(oletus, ADR 0001)*. | **Use case** (järjestä tapahtuma) | Haku kaikista varauksista tapahtuman aikavälillä. |
| 11 | Kaksi voimassa olevaa tapahtumaa eivät mene päällekkäin *(oletus)*. | **Use case** (järjestä tapahtuma) | Haku muista tapahtumista. |
| 12 | Varaajan voimassa olevat varaukset ovat yhteensä enintään 4 h kalenteripäivässä *(oletus)*. Kiintiöön lasketaan kellonaikojen kesto, joten samanaikaiset varaukset lasketaan kerran. | **Use case** (varaa pelipiste) | Haku varaajan saman päivän varauksista. Yksi varaus ei tiedä varaajan muista varauksista. |
| 13 | Pois käytöstä olevaa pelipistettä ei voi varata *(oletus)*. Tässä versiossa pisteen merkitsee pois käytöstä vain suora muutos tietokantaan; admin-reitti tulee myöhemmässä specissä. | **Use case** (varaa pelipiste) | Pelipiste-olio. Tieto ei ole varauksen omaa dataa. |
| 14 | Opiskelija voi perua vain oman varauksensa. Henkilökunta ja admin voivat perua kenen tahansa varauksen *(oletus)*. | **Use case** (peru varaus) | Kirjautuneen käyttäjän rooli. Kyse on käyttöoikeudesta, ei varauksen omasta tiedosta. |
| 15 | Vain henkilökunta ja admin voivat järjestää ja perua tapahtuman *(oletus)*. | **Use case** (järjestä / peru tapahtuma) | Kirjautuneen käyttäjän rooli. |
| 16 | Tapahtuman voi perua milloin tahansa, myös kesken. Peruttua tapahtumaa ei voi perua uudelleen *(oletus)*. | **Tapahtuma** | Oma tila. Asiakkaan ehdoton perumissääntö koskee vain varauksia. |
| 17 | Tapahtuman alku ei ole menneisyydessä. Eteenpäin ei ole rajaa *(oletus)*. | **Tapahtuma** | Oma alku ja nykyhetki parametrina. Turnauksen voi kirjata kalenteriin ennen kuin kukaan ehtii varata. |
| 18 | Varauslistassa opiskelija näkee vain omat varauksensa. Henkilökunta ja admin näkevät kaikki *(oletus)*. | **Use case** (listaa varaukset) | Kirjautuneen käyttäjän rooli ja sähköposti. Kyse on käyttöoikeudesta, kuten säännössä 14. Henkilökunta tarvitsee listan perumiseen ("hallinnoida varauksia": "pitää olla"). |

Päällekkäisyys tarkoittaa sääntöjen 8–12 kannalta, että aikavälit leikkaavat: A alkaa ennen kuin B loppuu, ja B alkaa ennen kuin A loppuu. Peräkkäiset välit (14.00–16.00 ja 16.00–18.00) eivät ole päällekkäin. Tämä on Aikavälin oma toiminto (`Overlaps`).

## Arvo vai luku

- **Aikaväli on arvo** (value object). Siinä on kaksi kellonaikaa, joilla on yhteinen sääntö (1, 2) ja yhteinen toiminto (päällekkäisyys). Sillä ei ole omaa identiteettiä: kaksi samanlaista aikaväliä ovat sama aikaväli. Aikaväli muunnetaan luotaessa Suomen aikaan (`Europe/Helsinki`), joten 12.00+00:00 on 14.00+02:00. 15 minuutin tarkkuus koskee sekä alkua että loppua, ja sekuntien ja millisekuntien pitää olla nolla.
- **Tulos ja syykoodit ovat Domainissa.** Domainin säännöt palauttavat `Result`in syykoodin kanssa poikkeuksen sijaan (arkkitehtuuri.md, kielto 7). Application käyttää samaa `Result`ia omille säännöilleen.
- **Aukioloaika on arvo.** Se on kaksi kellonaikaa ja sääntö "sisältääkö tämä aikavälin" (3). Se on vakio, koska admin ei muuta aukioloja tässä versiossa *(oletus)*.
- **Pelipisteen tunnus jää tekstiksi.** "PC-3" on nimi, jolla ei ole omaa sääntöä. Vertailussa kirjainkoko on tarkka: "pc-3" ei ole pelipiste.
- **Varauksen ja tapahtuman tunniste on GUID.** Se luodaan Domainissa olion syntyessä, joten Domain-testit eivät tarvitse tietokantaa, eikä tunnisteesta voi arvata muiden varauksia.
- **Kesto ei ole kenttä.** Se lasketaan aikavälistä, joten se ei voi erota aikavälistä.
- **Varaaja on käyttäjän sähköposti.** Kaverista ei tallenneta mitään *(oletus)*.
- **Tila ja rooli ovat luetteloita** (voimassa/peruttu; opiskelija/henkilökunta/admin). Niillä ei ole sääntöjä irrallaan omistajastaan.

## Laskettu näkymä: Vapaana nyt / tänään

"Vapaana" **ei ole tallennettu olio**. Se lasketaan aina kysyttäessä näistä:
- pelipisteet ja niiden käytössä-tieto
- voimassa olevat varaukset
- voimassa olevat tapahtumat
- aukioloaika
- nykyhetki, joka annetaan parametrina

Pelipiste on **vapaa nyt**, kun kaikki neljä ehtoa täyttyvät:
- se on käytössä
- nykyhetki on aukioloajan sisällä
- mikään voimassa oleva varaus sille ei kata nykyhetkeä
- mikään voimassa oleva tapahtuma ei kata nykyhetkeä

**Vapaat välit** annettuna päivänä (oletus tänään) ovat klo 8–20, josta on vähennetty pisteen voimassa olevat varaukset ja kaikki voimassa olevat tapahtumat. "Vapaa nyt" lasketaan vain tälle päivälle. Muulle päivälle, myös menneelle, se on tyhjä (`null`).

Näkymää ei tallenneta samasta syystä kuin LeagueHubin sarjataulukkoa: tallennettu kopio voi erota lähteestään, laskettu ei. Juuri tällainen erillinen kopio on syy ongelmaan "sama kone on luvattu kahdelle": Discord ja oven lappu ovat kaksi kopiota, jotka eivät tiedä toisistaan.

## Käyttäytymiset

| Tekeminen | Kuka aloittaa | Sitovat säännöt | Mitä se ei tee |
| --- | --- | --- | --- |
| Varaa pelipiste | Opiskelija, henkilökunta tai admin (kirjautunut) | 1, 2, 3, 4, 5, 8, 9, 12, 13 | Ei tallenna kaverin nimeä. Ei lähetä ilmoitusta. Ei varaa useaa pistettä kerralla; jokainen piste on oma varauksensa. |
| Peru varaus | Varaaja itse, tai henkilökunta tai admin | 6, 7, 14 | Ei poista varausta, vaan merkitsee sen perutuksi. Ei lopeta käynnissä olevaa varausta. |
| Järjestä tapahtuma | Henkilökunta tai admin | 1, 2, 3, 10, 11, 15, 17 | Ei peru eikä siirrä olemassa olevia varauksia; hylkäyksessä kertoo, mitkä varaukset ovat tiellä. Ei lähetä ilmoitusta. |
| Peru tapahtuma | Henkilökunta tai admin | 15, 16 | Ei poista tapahtumaa. Ei palauta mitään varauksia. |
| Listaa varaukset | Kirjautunut | 18 | Ei näytä toisen opiskelijan varauksia opiskelijalle. Ei suodata päivän mukaan. |
| Listaa tapahtumat | Kuka tahansa, kirjautumatta | — | Ei näytä järjestäjää. |
| Katso vapaat | Kuka tahansa, kirjautumatta | — | Ei näytä, kuka pisteen on varannut: näkyy vain varattu tai vapaa. Tapahtumasta näkyy nimi. Ei tallenna mitään. Ei tee varausta. |

Varauksen muokkaaminen ei ole käyttäytyminen: varaus perutaan ja tehdään uusi *(oletus)*.

## Yksi päätös

"Varauksen voi perua vain ennen sen alkua" on **Varauksessa**, koska tarkistus tarvitsee vain varauksen oman alkuajan ja nykyhetken. Mikään reitti ei pääse perumaan alkanutta varausta, tuli se mistä suunnasta tahansa. "Samaa pelipistettä ei kahdelle samaan aikaan" on **use casessa**, koska se vaatii haun saman pisteen muista varauksista, eikä yksi varaus tiedä toisista. Jos molemmat olisivat controllerissa, seuraava uusi reitti voisi unohtaa ne, ja Discordin ongelma "sama kone kahdelle" palaisi.
