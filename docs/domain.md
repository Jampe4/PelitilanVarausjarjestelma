# Domain — pelitilan varausjärjestelmä

Tämä kuvaus perustuu asiakkaan tilaukseen ja tähän mennessä kirjattuihin havaintoihin. `tilaus.md`:n avoimet tarkennukset ja `havainnot.md`:n oletukset eivät ole asiakkaan vahvistamia sääntöjä. Niihin liittyvä toteutus pysähtyy, kunnes tulkinta vahvistetaan.

## Sanasto

| Termi | Koodissa | Merkitys |
| --- | --- | --- |
| Pelitila / pelihuone | `GameRoom` | Tila, jonka pisteisiin, aikatauluun ja tapahtumiin varaus liittyy. API käyttää sanaa pelitila. |
| Pelipiste | `GamingStation` | Yksi erikseen varattava tietokone tai pelilaite; nimet ja tunnukset vahvistetaan inventaariossa. |
| Varaus | `Booking` | Tietyn pelipisteen varaaminen aikavälille; API:n resurssi on varaukset. |
| Tapahtuma | `RoomEvent` | Henkilökunnan tilaisuus, joka estää yksittäisvaraukset koko tilassa. |
| Varaaja / käyttäjä | `User` | Varauksen omistava käyttäjä; puolesta varaamisen ja osallistujien malli on avoin. |
| Aikaväli | `TimeSlot` | Alku- ja loppuhetken muodostama [alku, loppu) -arvo. |
| Aukioloaika | `OpeningHours` | Tilan paikallinen käyttöaikataulu. Kellonajat 08–20 on kirjattu, viikonpäivät ja poikkeukset ovat avoimia. |
| Päiväpoikkeus | `OpeningException` | Speksin 009 ehdottama päivän aukiolon korvaava poikkeus; mallin hyväksyntä on avoin. |
| Vapaana nyt / tänään | Laskettu saatavuus, ei entiteettiä | Näkymä käytössä olevista pisteistä, aukiolosta, varauksista ja tapahtumista. |

Sanastossa käytetään asiakkaan sanaa **pelipiste**. Huoneesta ei ole vielä vahvistettu sille muuta nimeä; muistissa mainitaan tietokoneet, Switch ja PS5. Niiden tunnisteita ei arvata.

## Käsitteet

| Käsite | Tiedot |
| --- | --- |
| Pelipiste | Pysyvä Guid-tunniste (`stationId`), erillinen ihmisen käyttämä merkkijonotunnus (`stationCode`), nimi, tyyppi, käytössä/pois käytöstä. Huoneessa muistettiin yksi televisio sekä laatikossa oleva Switch ja PS5; tilauksen kuutta tietokonetta ei ole vahvistettu inventaariossa. |
| Varaus | Pelipiste, varaaja, aikaväli, tila. Pysyvä tunniste on Guid. Tallennettu tila on voimassa tai peruttu; päättynyt on ajasta laskettu API-tila. Check-in ja raukeaminen eivät kuulu hyväksyttyyn malliin. |
| Tapahtuma | Nimi, järjestäjä, aikaväli. Tapahtuma varaa koko tilan. |
| Varaaja | Tunniste ja tarvittaessa rooli. Roolien nimet, varauksen tekeminen kavereille ja osallistujien kirjaaminen ovat vielä tarkennettavia. |
| Aukioloaika | Viikonpäivät, aukeamisaika, sulkeutumisaika sekä mahdolliset poikkeukset. Vain kellonajat 8–20 on toistaiseksi kirjattu asiakkaan vastauksena. |

Tilauksen mukaan varaus kohdistuu yhteen pelipisteeseen, mutta tarkennuksessa useamman pelipisteen varaamiseen vastattiin "kyllä". Väliaikainen mallinnusoletus on, että yksi **Varaus** koskee yhtä pelipistettä ja sama varaaja voi tehdä useita varauksia; asiakkaalta on varmistettava, tarkoittaako hän erillisiä varauksia vai yhtä monen pisteen varausta.

## Invariantit

| Sääntö | Paikka | Miksi |
| --- | --- | --- |
| Yhdellä pelipisteellä ei voi olla kahta päällekkäistä varausta. | Varaa pelipiste -käyttötapaus (Application) | Tarkistus tarvitsee haun muihin saman pisteen varauksiin; yhden varauksen oma data ei riitä. |
| Tapahtuman aikana ei voi tehdä yksittäisvarausta, ja tapahtuma varaa koko tilan. | Varaa pelipiste- ja Järjestä tapahtuma -käyttötapaukset (Application) | Tarkistus tarvitsee tapahtumahaun varauksen luonnissa ja tapahtumahaun vaikutuksen kaikkiin pelipisteisiin. |
| Varaus tehdään aukioloajan sisällä. | Pelitila/Aukioloaika (Domain); Application hakee aikataulun. | Puhtaan laskennan tarvitsema aikataulu ja aikaväli annetaan Domainille. Application ei kopioi sisältymissääntöä; viikonpäivät ja poikkeukset vahvistetaan erikseen. |
| Varauksen on noudatettava vahvistettua enimmäiskestoa; neljän tunnin ja yhden päivän tulkinta on avoin. | Varaus-entiteetti tarkistaa aikavälin; rajan tarkka tulkinta on avoin. | Tarkistus tarvitsee varauksen oman aikavälin. Tulkinta perustuu vastaukseen "4 tuntia kerralla yhdeksi päiväksi", joka pitää vielä vahvistaa. |
| Varauksen voi perua vain ennen sen alkua. | Varaus-entiteetti | Tarkistus tarvitsee varauksen oman alkamisajan ja nykyhetken; peruminen ei voi muuttaa jo alkanutta varausta. |
| Tapahtuman luonti hylätään, jos ajalle on jo yksittäisvarauksia. | Järjestä tapahtuma -käyttötapaus (Application), väliaikainen oletus | Tarkistus tarvitsee haun päällekkäisiin varauksiin. Tämä ei ole asiakkaan vahvistama sääntö; oletus on kirjattu `havainnot.md`:hen ja kysyttävä asiakkaalta. |
| Tapahtuman saa järjestää henkilökunta. | Järjestä tapahtuma -käyttötapaus (Application) | Tarkistus tarvitsee tekijän roolin/oikeuden; tapahtuman omat kentät eivät kerro, saako tekijä sen luoda. Roolit ovat vielä tarkentamatta. |

**Ei vielä vahvistettuja invariantteja:** vastauksessa mainittiin 30 minuutin alaraja, mutta kysymys koski sitä, kannattaisiko alaraja olla. Myös aukioloajan viikonpäivät, poikkeukset, varauksen ylärajan tarkka merkitys sekä usean pelipisteen varaamisen muoto vaativat vahvistuksen. Älä toteuta näitä tulkintoja sitovina sääntöinä ennen vastausta.

## Arvo vai luku

`Aikaväli` on arvo-olio: alku ja loppu muodostavat yhdessä aikavälin, jonka alku on ennen loppua ja jonka kestoa voidaan tarkistaa. Varaus ja tapahtuma sisältävät kumpikin aikavälin.

`Aukioloaika` voidaan mallintaa arvo-oliona, kun viikonpäivät, kellonajat ja poikkeukset on selvitetty; ne muodostavat yhdessä käyttöaikataulun. Pelipisteen tunniste on sen sijaan tunnistava kenttä, ei arvo-olio: numero yksin ei sisällä vastaavaa yhteistä sääntöä. Pelipisteen tyyppi ja käytössä/pois käytöstä ovat kenttiä, kunnes niille määritellään oma käyttäytyminen.

## Laskettu näkymä

"Vapaana nyt" ja "vapaana tänään" lasketaan pelipisteistä, varauksista, tapahtumista ja aukioloajasta valitulle hetkelle tai päivälle. Näkymää ei tallenneta erillisenä oliona, koska se muuttuu aina kun varaus, tapahtuma, pelipisteen tila tai tarkasteluhetki muuttuu; tallennettu vapaa-tilanne vanhenisi ja voisi olla ristiriidassa lähdetietojen kanssa.

## Käyttäytymiset

| Käyttäytyminen | Aloittaja | Sitovat säännöt ja tarkistukset | Ei tee |
| --- | --- | --- | --- |
| Varaa pelipiste | Opiskelija / varaaja; tarkka oikeus vielä vahvistettava. | Aukioloaika, varauksen kesto, pelipisteen käyttötila, saman pisteen päällekkäiset varaukset ja tapahtumat. Päällekkäisyys tarkistetaan käyttötapauksessa haulla. | Ei varaa koko tilaa eikä muuta muita varauksia. |
| Peru varaus | Varaaja tai henkilökunnan jäsen; oikeudet vielä vahvistettava. | Varaus voidaan perua vain ennen alkua. Ajankohta tarkistetaan varauksen alkamisajasta ja nykyhetkestä. | Ei peru jo alkanutta varausta eikä muuta tapahtumia. |
| Järjestä tapahtuma | Henkilökunnan jäsen. | Tapahtuman aikaväli ja koko tilan sulkeminen; päällekkäisten varausten käsittely noudattaa toistaiseksi `havainnot.md`:n hylkäysoletusta. | Ei poista tai peru olemassa olevia varauksia oletuksena. |
| Katso vapaat | Kuka tahansa tilauksen mukaan. | Lasketaan pyydetylle hetkelle tai päivälle varausten, tapahtumien, aukioloajan ja käytössä olevien pelipisteiden perusteella. | Ei luo, muuta tai varaa mitään. |

## Yksi päätös

Yhden varauksen aikavälisäännöt kuuluvat Varaus-entiteetille tai Aikavälille. Aukioloaikaan sisältyminen kuuluu Pelitilan/Aukioloajan puhtaaseen Domain-laskentaan, jolle Application antaa haetun aikataulun. Päällekkäisyys, tapahtuman vaikutus muihin varauksiin ja oikeudet kuuluvat käyttötapauksiin. Infrastructure toteuttaa porttien lupaaman atomisuuden. Vastuunjaon tarkennus on ADR 0001:ssä ja atomisuus ADR 0002:ssa; HTTP-sopimus on `docs/rajapinta.md`:ssä.

## Tunnisteet ja ehdolliset laajennukset

Entiteettien tekniset tunnisteet ovat Guideja. Pelipisteen ihmisen käyttämä tunnus on eri kenttä: PC-1 ei ole UUID eikä UUID anna käyttöoikeutta. Kaikissa varausviittauksissa käytetään pysyvää tunnistetta. Todellinen tunnus tarkistetaan huoneessa. Testien opiskelija 123 on looginen nimi, jonka testifixtuuri yhdistää kiinteään käyttäjä-UUID:hen.

Käyttäjän luonti ja istunto määritellään speksissä 003; roolit ja oikeudet speksissä 005. Toive (`GameRequest`, speksi 004), sisäinen ilmoitusnäkymä (006) ja aukiolon hallinnan yksityiskohdat (009) ovat ehdollisia laajennuksia, eivät vahvistettuja invariantteja. Domain ei tallenna laskettua saatavuutta tai päättynyt-tilaa. Roolinimet, säilytysajat ja tekstirajat pysyvät avoimina, kunnes ne on vahvistettu.
