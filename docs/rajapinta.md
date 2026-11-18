# Rajapinta — Pelihuone

## Tila ja soveltaminen

Tämä on toteutusta varten laadittu HTTP-sopimusluonnos spekseille 001–009. Se määrittelee teknisen esityksen, ei vahvista asiakkaan avoimia liiketoimintapäätöksiä. Ehdolliset toiminnot toteutetaan vasta vastaavan speksin päätösten jälkeen. Lähteet: `docs/tilaus.md`, `docs/domain.md`, `docs/arkkitehtuuri.md` ja `specs/`.

Aiemman luonnoksen englanninkieliset reitit, numeeriset tunnisteet ja erilliset varauspäivä/kellonaikakentät korvataan tällä sopimuksella. Julkaistua API:a ei ole dokumentoitu; vanhoille luonnosreiteille ei luvata yhteensopivuutta.

Arkkitehtuurin vanhentuneet viittaukset ja avoimet sisältöerot on luetteloitu tiedostossa `docs/adr/0001-tapahtuma-ja-pelipisteet.md`. Arkkitehtuuritiedostoa ei ole muutettu. Laajempia toimintoja, kuten check-in, estot, television yhteiskäyttö ja päiväkiintiöt, ei oteta käyttöön ilman hyväksyttyä speksiä. Aukioloon sisältyminen tarkistetaan Domainissa Applicationin hakemalla aikataululla. Atomisuus kuvataan tiedostossa `docs/adr/0002-atominen-tallennus.md`. HTTP-kerros ei ratkaise liiketoimintasääntöjä.

## Yhteiset käytännöt

- Peruspolku `/api/v1`. Reitit ovat suomeksi ilman ääkkösiä; JSON-kentät camelCase-muodossa englanniksi. Onnistumis- ja virherunkojen tyyppi on `application/json; charset=utf-8`.
- Entiteettien `id`, `roomId` ja `userId` ovat UUID-merkkijonoja. `stationId` on pysyvä UUID; `stationCode` on erillinen ihmisen käyttämä tunnus, esimerkiksi `PC-1`. Tunnuksen todellinen arvo vahvistetaan inventaariossa. UUID:t eivät ole käyttöoikeus.
- Pyyntörungon luetellut kentät ovat pakollisia, ellei niitä merkitä valinnaisiksi. Tuntemattomat JSON-kentät ja reitillä määrittelemättömät kyselyparametrit hylätään koodilla 400. Varauspyynnön runko ei hyväksy `studentId`, `userId`, roolia tai palvelimen nykyhetkeä. Hallintahaun erikseen sallittu `userId` on kohdesuodatin, ei kutsujan identiteetti; oikeusmuutoksen `role` on erikseen sallitun hallintapyynnön kenttä.
- JSON-tyyppivirhe, puuttuva kenttä, virheellinen UUID/päivämäärä/aikaleima tai tuntematon enum-arvo → 400. Oikein muotoiltu mutta sääntöjen vastainen tieto → 422 tai tilaristiriidassa 409.
- Tyhjä lista palautuu 200 ja `items: []`, ei 404. 204-vastauksella ei ole runkoa. POST-luonti palauttaa 201, resurssin ja `Location`-otsakkeen sen yksittäishakuun.
- Palvelin tarkistaa oikeudet myös suorassa käyttötapauskutsussa. Tunnisteita, oikeuksia ja nykyhetkeä ei päätellä asiakkaan antamista kentistä.
- Yksityiset vastaukset, kirjautuminen ja saatavuus palauttavat `Cache-Control: no-store`. Saatavuus on hetkellinen tieto eikä takaa myöhemmän varauspyynnön onnistumista.
- Koodia, tiivistettä, sähköpostiosoitetta tai istuntotunnistetta ei palauteta resurssi- tai virherungoissa eikä lokiteta. Kirjautuminen saa istunnon vain alla määritellyssä evästeessä.

### Aika

Varausten ja tapahtumien `startsAt` ja `endsAt` ovat aikaleimoja muodossa `2026-11-10T12:00:00+02:00` tai UTC:ssa `2026-11-10T10:00:00Z`. Ilman UTC-siirtymää annettu hetki hylätään. Vastaukset normalisoidaan UTC:hen ja esitetään `Z`-päätteellä. Sekunnit ovat mukana; esimerkkien minuuttiarvot eivät määrää varauksen sallittua aikaporrasta.

Kaikki välit ovat [alku, loppu). Aikavyöhyke on tilan asetuksen IANA-tunnus, esimerkeissä `Europe/Helsinki`; tuotannon arvo vahvistetaan. `date` on paikallinen päivä muodossa `YYYY-MM-DD`. Aukioloaikojen paikallinen kellonaika on `HH:mm:ss`. Tänään ratkaistaan palvelimen kellosta tilan aikavyöhykkeessä, ei asiakkaan tietokoneen päivästä. Käyttötapaus käyttää yhtä nykyhetkeä. Aikaleiman UTC-siirtymä tekee varaushetkestä yksiselitteisen myös kesäajan vaihtuessa; toistuvien paikallisten aukioloaikojen kesäaikapolitiikka on vielä avoin.

### Kirjautumiskonteksti — tekninen ehdotus

Selaimen istunto kulkee evästeessä `__Host-pelihuone`: `Secure; HttpOnly; SameSite=Strict; Path=/`, ei `Domain`-attribuuttia. Palvelin säilyttää vain satunnaisen tunnisteen suojatun vastineen ja tarkistaa vanhenemisen sekä nykyiset oikeudet jokaisessa suojatussa pyynnössä. Tuotanto käyttää HTTPS:ää. Evästettä ei lueta JavaScriptillä eikä palauteta JSON:ssa.

Selainkäyttö oletetaan samasta alkuperästä. Muuttavat selainpyynnöt, myös koodipyyntö ja kirjautuminen, tarkistavat `Origin`-otsakkeen palvelimen sallittuun alkuperään; puuttuva tai väärä alkuperä hylätään 403. Ulkopuolisia alkuperiä tai tunnisteellista CORS-käyttöä ei avata oletuksena. Eri alkuperän käyttöliittymä ja muut asiakastyypit vaativat sopimuksen tarkennuksen ennen toteutusta. Istunnon kesto, uusiminen ja oikeuksien poistamisen voimaantulo vahvistetaan spekseissä 003 ja 005.

### Listat ja samanaikaisuus

Sivutetuissa listoissa käytetään `page` (oletus 1) ja `pageSize` (oletus 50, enintään 100). Nämä ovat API:n tekniset ehdotusarvot. Kelvoton sivutus → 400. Vastaus on `{ "items": [], "page": 1, "pageSize": 50, "totalCount": 0 }`. Järjestys on luontiaika ja tunniste nousevasti, varaus- ja tapahtumalistoissa alkamishetki ja tunniste nousevasti. Sivutus ei lupaa muuttumatonta tilannekuvaa eri hakujen välillä.

Muokattavat hallintaresurssit palauttavat kokonaislukukentän `version`. PUT-pyynnön `expectedVersion` on pakollinen: vanha arvo → 409 `vanhentunut-versio`, onnistunut muutos kasvattaa versiota. Tämä koskee toiveen käsittelyä, oikeuksien hallintaa, pelipisteitä ja aukioloaikoja. Varauksen peruminen käyttää atomista tilatarkistusta; asiakkaan versiota ei tarvita. Pelkkä versio ei korvaa eri resurssien, kuten tapahtuman ja varauksen, atomista ristiriidantarkistusta.

POST-pyynnöille ei luvata automaattista idempotenssia. Verkkokatkon jälkeen asiakas tarkistaa tilanteen haulla ennen uusintaa. Erityisesti tapahtuman ja varauksen uusinta voi palauttaa 409; toiveen uusinta voi luoda uuden toiveen. Idempotenssiavaimesta sovitaan erikseen, jos automaattisia uusintoja tarvitaan.

## Virheet

Virherunko on aina samanmuotoinen:

```json
{
  "syy": "paallekkainen-varaus",
  "viesti": "Pelipiste on jo varattu.",
  "tiedot": { "kentta": "startsAt" },
  "traceId": "pyynnon-jaljitystunniste"
}
```

`syy` on vakaa kebab-case-tunnus. `viesti` on suomenkielinen; käyttöliittymä voi kääntää sen tunnuksesta. `tiedot` on objekti, tarvittaessa tyhjä, eikä sisällä toisen varauksen tai käyttäjän tietoja. `traceId` yhdistää vastauksen palvelinlokiin. SQL-virhettä tai pinotietoa ei palauteta. Applicationin `RuleViolation.Code`, `Message` ja `Details` muunnetaan näihin kenttiin API:ssa.

| HTTP | Syy | Tilanne |
| --- | --- | --- |
| 400 | `virheellinen-pyynto` | JSON, kenttä, tyyppi, muoto tai sivutus on virheellinen. |
| 401 | `kirjautuminen-vaaditaan` | Istunto puuttuu, on vanhentunut tai mitätöity. |
| 401 | `kirjautuminen-epaonnistui` | Koodi on väärä, käytetty, vanhentunut tai haaste ei täsmää; tarkkaa syytä ei paljasteta. |
| 403 | `ei-kayttooikeutta` | Kirjautuneelta puuttuu toiminnon tai kohteen oikeus. |
| 403 | `alkupera-ei-sallittu` | Muuttavan selainpyynnön alkuperätarkistus epäonnistuu. |
| 404 | `ei-loydy` | Resurssia ei ole tai yksittäisen suojatun resurssin olemassaolo peitetään. |
| 409 | `paallekkainen-varaus` | Piste on varattu osaksikin pyydetyltä väliltä. |
| 409 | `tila-varattu-tapahtumalle` | Tapahtuma estää varauksen. |
| 409 | `pelipiste-pois-kaytosta` | Olemassa oleva piste ei ole käytössä. |
| 409 | `varaus-alkanut` | Perumishetki on vähintään varauksen alkamishetki. |
| 409 | `varaus-jo-peruttu` | Varaus on jo peruttu. |
| 409 | `vanhentunut-versio` | Hallintamuutos perustuu vanhaan versioon. |
| 409 | `kielletty-tilasiirtyma` | Toiveen ehdotettu tilasiirtymä ei ole sallittu. |
| 409 | `muutos-estyy-varauksista` | Ehdollinen tapahtuma-, käyttötila- tai aukiolomuutos rikkoisi olemassa olevan varauksen. |
| 409 | `paallekkainen-tapahtuma` | Ehdollinen tapahtumien päällekkäisyysraja rikkoutuu. |
| 422 | `virheellinen-aikavali` | Loppu ei ole alkua myöhemmin. |
| 422 | `aukioloaikojen-ulkopuolella` | Varaus ei mahdu kokonaan avoimeen aikaan. |
| 422 | `enimmaiskesto-ylittyy` | Vahvistettu varauksen kestoraja ylittyy. |
| 422 | `virheellinen-sisalto` | Kelvollisen muotoisen tekstin tai muun arvon sääntö ei täyty. |
| 429 | `liikaa-pyyntoja` | Kirjautumisen lähetys- tai yritysraja ylittyy; `Retry-After` kertoo odotuksen sekunteina. |
| 503 | `palvelu-tilapaisesti-poissa` | Esimerkiksi koodin toimitusta ei voida käynnistää tai tallennuspalvelu on tilapäisesti poissa. |
| 500 | `sisainen-virhe` | Odottamaton palvelinvirhe. |

Suojatussa kokoelmatoiminnossa oikeuden puute palauttaa 403. Yksittäinen suojattu varaus, toive tai käyttäjä palauttaa ulkopuoliselle 404 riippumatta olemassaolosta. Tunnistamaton saa suojatusta reitistä 401. Virheiden käsittelyjärjestys: alkuperä ja tunnistautuminen, rakenteen validointi, oikeus/kohteen näkyvyys, liiketoimintasäännöt ja atominen tallennus. Useasta liiketoimintavirheestä palautetaan yksi; asiakas ei saa riippua niiden keskinäisestä järjestyksestä. Tietokannan lukitusvirhettä ei nimetä päällekkäiseksi varaukseksi ilman todettua ristiriitaa.

## 1. Varaukset — speksit 001 ja 008

| Metodi ja reitti | Oikeus | Onnistuminen |
| --- | --- | --- |
| `POST /api/v1/varaukset` | Varaamisoikeus | 201 ja VarausDTO; Location yksittäishakuun. |
| `GET /api/v1/varaukset/{id}` | Oma tai vahvistettu hallintaluku | 200 ja VarausDTO. |
| `GET /api/v1/varaukset/omat?from=...&to=...` | Kirjautunut varaaja | 200, sivutettu omien lista. |
| `GET /api/v1/hallinta/varaukset?roomId=...&from=...&to=...` | Hallintaluku | 200, sivutettu lista. |
| `DELETE /api/v1/varaukset/{id}` | Oma perumisoikeus tai vahvistettu hallintaperuminen | 204; ei pyyntörunkoa. |

Luontipyyntö:

```json
{
  "stationId": "22222222-2222-4222-8222-222222222222",
  "startsAt": "2026-11-10T12:00:00+02:00",
  "endsAt": "2026-11-10T13:00:00+02:00"
}
```

VarausDTO:

```json
{
  "id": "33333333-3333-4333-8333-333333333333",
  "roomId": "11111111-1111-4111-8111-111111111111",
  "stationId": "22222222-2222-4222-8222-222222222222",
  "userId": "44444444-4444-4444-8444-444444444444",
  "startsAt": "2026-11-10T10:00:00Z",
  "endsAt": "2026-11-10T11:00:00Z",
  "status": "voimassa"
}
```

`status` on tässä sopimuksessa `voimassa`, `peruttu` tai laskettu `paattynyt`. Check-in- ja raukeamistiloja ei aktivoida ilman määrittelyä. Peruttu säilyy peruttuna myös päättymisajan jälkeen. Varaajan tunniste tulee istunnosta; toisen puolesta varaaminen ja osallistujat odottavat päätöstä. Näyttönimi voidaan lisätä vasta näkyvyyden ja speksin 003 profiilikenttien määrittelyn jälkeen.

Listojen `from` ja `to` ovat pakollisia aikaleimoja. Palautetaan väliä leikkaavat varaukset. Valinnaiset suodattimet: `stationId` ja `status`; hallintalistassa myös `userId`. Oletuksena kaikki yllä määritellyt tilat; suodatus käyttää samaa kyselyhetkeä. Enimmäishakuväli on konfiguroitava ja päätettävä ennen toteutusta; ylitys → 422 `virheellinen-aikavali`. Peruminen merkitsee varauksen perutuksi eikä poista historiaa. Jo peruttu → 409, myös uudelleen lähetetyssä DELETE-pyynnössä. Samanaikaisista perumisista vain yksi onnistuu.

Keskeiset virheet: 400, 401, 403/404, 409 ja 422 yhteisen taulukon mukaan. Ajallisesti sallittu peruminen ei edellytä syytä tässä versiossa; pakollinen hallintaperumisen perustelu vaatii erillisen toimintopyynnön määrittelyn.

## 2. Julkinen saatavuus — speksi 001

### Vapaat pelipisteet nyt

`GET /api/v1/pelitilat/{roomId}/saatavuus/nyt` → 200. Ei kirjautumista eikä asiakkaan `now`-parametria.

```json
{
  "roomId": "11111111-1111-4111-8111-111111111111",
  "timeZone": "Europe/Helsinki",
  "calculatedAt": "2026-11-10T10:30:00Z",
  "isOpen": true,
  "items": [
    { "stationId": "22222222-2222-4222-8222-222222222222", "stationCode": "PC-1", "name": "Testipiste", "availability": "varattu" }
  ]
}
```

`availability`: `vapaa`, `varattu`, `tapahtuma`, `suljettu` tai `pois-kaytosta`. Tämä on lasketun näkymän tila. Jos esteitä on useita, esityksen järjestys on pois käytöstä, suljettu, tapahtuma, varattu, vapaa. Mukana ovat kaikki tilan pisteet tunnuksen mukaisessa järjestyksessä; vapaita saa suodatettua arvosta `vapaa`. Julkinen vastaus ei sisällä varaajan tietoja tai varaustunnisteita. `isOpen` kertoo aukioloaikataulun, ei tapahtuman puuttumista. Tuntematon tila → 404.

### Päivän vapaat ajat

`GET /api/v1/pelitilat/{roomId}/saatavuus?date=2026-11-10&stationId=...` → 200. `date` on pakollinen paikallinen päivä; `stationId` on valinnainen ja rajaa yhteen tilan pisteeseen. Tuntematon tai eri tilan piste → 404.

```json
{
  "roomId": "11111111-1111-4111-8111-111111111111",
  "date": "2026-11-10",
  "timeZone": "Europe/Helsinki",
  "calculatedAt": "2026-11-10T09:00:00Z",
  "items": [
    {
      "stationId": "22222222-2222-4222-8222-222222222222",
      "freeIntervals": [
        { "startsAt": "2026-11-10T09:00:00Z", "endsAt": "2026-11-10T10:00:00Z" },
        { "startsAt": "2026-11-10T12:00:00Z", "endsAt": "2026-11-10T19:00:00Z" }
      ]
    }
  ]
}
```

Tänään välit alkavat aikaisintaan kyselyhetkestä. Tulevalta päivältä palautetaan koko päivän vapaat aukiolovälit. Menneeltä päivältä vapaat tulevat välit ovat tyhjät; historialliset varaukset haetaan oikeutetulla varaushakureitillä. Perutut varaukset eivät vähennä vapautta. Välit ovat järjestettyjä, erillisiä ja yhtenäisiksi yhdistettyjä; ne voivat ylittää yhden varauksen enimmäiskeston. Koko pyydetyn päivän ollessa suljettu tai pisteen ollessa pois käytöstä `freeIntervals` on tyhjä. Pelkkä kyselyhetken suljettuna olo ei poista saman päivän myöhempiä vapaita aukiolovälejä. Kumpaakaan saatavuuslistaa ei sivuteta, jotta vastaus kuvaa koko tilan saman laskentahetken.

## 3. Tapahtumat — speksi 002

| Metodi ja reitti | Oikeus | Onnistuminen |
| --- | --- | --- |
| `POST /api/v1/pelitilat/{roomId}/tapahtumat` | Tapahtuman luonti | 201 ja TapahtumaDTO; Location alla olevaan yksittäishakuun. |
| `GET /api/v1/pelitilat/{roomId}/tapahtumat?from=...&to=...` | Tapahtumien luku, toistaiseksi suojattu | 200, sivutettu lista. |
| `GET /api/v1/pelitilat/{roomId}/tapahtumat/{id}` | Sama lukuoikeus | 200 ja TapahtumaDTO. |

Pyyntö: `{ "name": "Peli-ilta", "startsAt": "2026-11-10T15:00:00+02:00", "endsAt": "2026-11-10T17:00:00+02:00" }`.

TapahtumaDTO: `id`, `roomId`, `name`, `organizerId`, `startsAt`, `endsAt`. Hetket ovat UTC:ssa. Järjestäjä saadaan istunnosta. Listan aikarajaus on pakollinen ja noudattaa varausten leikkaussääntöä. Nimi on ei-tyhjä; pituusraja vahvistetaan. Julkinen tapahtuman nimi tai järjestäjä ei tule saatavuusvastaukseen ilman näkyvyyspäätöstä.

Virheet: 400, 401, 403/404, 422 sekä ehdollisella hylkäyspolitiikalla 409 `muutos-estyy-varauksista` tai `paallekkainen-tapahtuma`. Tapahtuman perumis- ja muutosreittejä ei määritellä ennen sääntöjen hyväksymistä.

## 4. Käyttäjän luonti ja kirjautuminen — speksi 003

| Metodi ja reitti | Pyyntö | Onnistuminen |
| --- | --- | --- |
| `POST /api/v1/kirjautuminen/koodit` | `email` (merkkijono) | 202 ja alla oleva haastevastaus. |
| `POST /api/v1/kirjautuminen` | `challengeId` (UUID), `code` (merkkijono) | 200, KäyttäjäDTO ja istuntoeväste. |
| `GET /api/v1/kayttaja` | Ei runkoa; istunto tarvitaan. | 200 ja KäyttäjäDTO. |
| `DELETE /api/v1/kirjautuminen` | Ei runkoa. | 204; istunto mitätöidään ja eväste poistetaan myös jo vanhentuneessa istunnossa. |

Koodipyynnön vastaus: `{ "challengeId": "55555555-5555-4555-8555-555555555555" }`. Sama 202-muoto uusille ja olemassa oleville käyttäjille; ei koodia tai sähköpostia. Oikein muotoiltu mutta ei-sallittu koulutunnus → 422 `virheellinen-sisalto`. Koulutunnusten lista ei ilmaise tilin olemassaoloa. Toimituspalvelun virhe → 503, yritys- tai lähetysraja → 429. Haastetunniste ei yksin oikeuta kirjautumiseen. Koodin `code` on merkkijono, jotta mahdolliset etunollat säilyvät.

KäyttäjäDTO: `{ "id": "44444444-4444-4444-8444-444444444444", "permissions": ["varaa-pelipiste"] }`. Oikeusnimet ovat tämän sopimuksen ehdotuksia, eivät lopulliset kolme roolia. Koodin vahvistus käyttää vain `challengeId`:tä ja `code`:a; osoite ratkaistaan haasteesta. Väärä, käytetty, tuntematon ja vanhentunut haaste palauttavat saman 401-virheen. Ensimmäisen käyttäjän automaattinen luonti on ehdollinen speksin 003 päätökselle. Lähetyksen ja yritysten rajat sekä koodin ja istunnon kestot ovat asetuksia, eivät tämän dokumentin esimerkkilukuja.

## 5. Toiveet — speksi 004, kokonaan ehdollinen

| Metodi ja reitti | Pyyntö / rajaus | Onnistuminen |
| --- | --- | --- |
| `POST /api/v1/toiveet` | `title`, `description` | 201 ja ToiveDTO; Location yksittäishakuun. |
| `GET /api/v1/toiveet/omat` | Sivutus | 200, sivutettu omien lista. |
| `GET /api/v1/toiveet/{id}` | Oma tai käsittelijän oikeus | 200 ja ToiveDTO. |
| `GET /api/v1/hallinta/toiveet` | Sivutus, valinnainen `status` | 200, sivutettu käsittelylista. |
| `PUT /api/v1/hallinta/toiveet/{id}/tila` | `status`, `reason`, `expectedVersion` | 200 ja päivitetty ToiveDTO. |

ToiveDTO: `id`, `userId`, `title`, `description`, `createdAt`, `status`, `reason` (null ennen päätöstä), `handledBy` (null ennen päätöstä), `handledAt` (null ennen päätöstä), `version`. Tilat ovat ehdotuksessa `uusi`, `kasittelyssa`, `hyvaksytty`, `hylatty`. Päätökseen vaaditaan ei-tyhjä `reason`; käsittelyyn siirrettäessä `reason` on null. Päätöksen tekijä ja aika tulevat palvelimelta. Tilasiirtymät noudattavat speksiä 004. Pituusrajat vahvistetaan ennen toteutusta. Virheet: 400, 401, 403/404, 409 ja 422.

## 6. Hallintaoikeudet — speksi 005, ehdollinen

`GET /api/v1/hallinta/kayttajat/{id}/oikeudet` → 200:

```json
{
  "userId": "44444444-4444-4444-8444-444444444444",
  "role": "vahvistettava-roolitunnus",
  "version": 1
}
```

`PUT /api/v1/hallinta/kayttajat/{id}/oikeudet`: `{ "role": "vahvistettava-roolitunnus", "expectedVersion": 1 }` → 200 samalla muodolla ja uudella versiolla. Merkkijono on paikkamerkki, ei hyväksytty enum-arvo. Tämä ehdottaa yhtä roolia käyttäjälle; usean roolin tarve on ratkaistava ennen toteutusta.

Molemmat vaativat erillisen myöntämis-/hallintalukuoikeuden. Käyttäjä ei saa lisäoikeuksia muista pyynnöistä. Oikeuksia ei myönnetä sähköpostin perusteella. Ensimmäinen ylläpitäjä otetaan käyttöön luotetulla, dokumentoidulla konfiguraatiomenettelyllä, ei julkisella reitillä. Virheet: 400, 401, 403/404, 409 ja 422. Viimeisen ylläpitäjän suojauksen ja oman roolin muuttamisen hylkäyssyy määritellään vasta politiikan hyväksymisen jälkeen.

## 7. Ilmoitukset — speksi 006, ehdollinen

`GET /api/v1/ilmoitukset` ja `GET /api/v1/ilmoitukset/{id}` → 200. Lista on sivutettu, yksittäinen vastaus on IlmoitusDTO: `id`, `roomId`, `sourceId`, `sourceVersion`, `title`, `body`, `startsAt`, `endsAt`, `publishedAt`. Aikaleimat ovat UTC:ssa. Lopullinen lähdeviitteiden julkisuus, näkyvyys ja kieliesitys vahvistetaan ennen käyttöönottoa. Toistaiseksi reitit vaativat erikseen myönnetyn ilmoitusten lukuoikeuden; julkista listausta ei oleteta.

Asiakas ei luo järjestelmän tapahtumailmoitusta POST-pyynnöllä, vaan se muodostuu hyväksytyn lähdemuutoksen kautta. Sähköposti-/Discord-toimitukselle tai uusintojen hallinnalle ei ole tässä reittejä. Speksi 006 ja arkkitehtuuri rajaavat tämän version sisäiseen lähteestä laskettavaan näkymään ilman toimitusjonoa ja taustalähetystä. Ilmoituksen `id` ja `sourceId` ovat lähdetapahtuman UUID; `sourceVersion` on lähteen positiivinen versio ja `publishedAt` sen onnistuneen luonnin tallennusaika. Näin uudelleenhaku tai uudelleenkäynnistys ei muuta tunnistetta tai julkaisuhetkeä. Ulkoinen toimitus tarvitsee erillisen laajuuspäätöksen. Saatavuus toimii toimituksista riippumatta. Virheet: 400, 401, 403/404.

## 8. Pelipisteiden hallinta — speksi 007, ehdollinen

| Metodi ja reitti | Pyyntö / vastaus | Onnistuminen |
| --- | --- | --- |
| `GET /api/v1/hallinta/pelitilat/{roomId}/pelipisteet` | Sivutettu PelipisteDTO-lista | 200. |
| `POST /api/v1/hallinta/pelitilat/{roomId}/pelipisteet` | `stationCode`, `name`, `type`, `isEnabled` | 201 ja PelipisteDTO; Location alla olevaan yksittäishakuun. |
| `GET /api/v1/hallinta/pelipisteet/{id}` | PelipisteDTO | 200. |
| `PUT /api/v1/hallinta/pelipisteet/{id}/tiedot` | `name`, `type`, `expectedVersion` | 200 ja päivitetty PelipisteDTO. |
| `PUT /api/v1/hallinta/pelipisteet/{id}/kayttotila` | `isEnabled`, `expectedVersion` | 200 ja päivitetty PelipisteDTO. |

PelipisteDTO: `id`, `roomId`, `stationCode`, `name`, `type`, `isEnabled` ja `version`. `type`-arvot sekä nimien ja tunnusten pituus- ja yksikäsitteisyyssäännöt vahvistetaan inventaariosta. `stationCode` säilyy muuttumattomana näissä reiteissä. Kaikki reitit vaativat erillisen luku- tai hallintaoikeuden. Käyttötilan muutoksessa varausvaikutus tarkistetaan atomisesti; sovitulla hylkäyspolitiikalla ristiriita → 409 `muutos-estyy-varauksista`. Muut virheet: 400, 401, 403/404, 409 `vanhentunut-versio` ja 422. Ei pysyvän poiston tai tilasta toiseen siirron reittiä.

## 9. Aukioloaikojen hallinta — speksi 009, ehdollinen

`GET /api/v1/pelitilat/{roomId}/aukioloajat?date=2026-11-10` on julkinen päivän aukiolohaku → 200:

```json
{
  "roomId": "11111111-1111-4111-8111-111111111111",
  "date": "2026-11-10",
  "timeZone": "Europe/Helsinki",
  "source": "viikkoaikataulu",
  "intervals": [{ "opensAt": "08:00:00", "closesAt": "20:00:00" }]
}
```

`source`: `viikkoaikataulu`, `paivapoikkeus` tai `puuttuva`. Suljettuna `intervals: []`. Nämä ovat paikallisia kellonaikoja, eivät UTC-hetkiä. Aukiolo ei lupaa pisteiden saatavuutta.

Hallinnan resurssi `/api/v1/hallinta/pelitilat/{roomId}/aukioloajat` palauttaa GET-haulla 200 ja koko aikataulun version. PUT lisää tai päivittää yhden voimaantulopäivän viikkoaikataulun seuraavalla muodolla:

```json
{
  "expectedVersion": 1,
  "effectiveFrom": "2026-11-10",
  "weekly": [
    { "dayOfWeek": 1, "intervals": [{ "opensAt": "08:00:00", "closesAt": "20:00:00" }] },
    { "dayOfWeek": 2, "intervals": [] },
    { "dayOfWeek": 3, "intervals": [] },
    { "dayOfWeek": 4, "intervals": [] },
    { "dayOfWeek": 5, "intervals": [] },
    { "dayOfWeek": 6, "intervals": [] },
    { "dayOfWeek": 7, "intervals": [] }
  ]
}
```

`dayOfWeek` on 1 maanantai … 7 sunnuntai; kaikki seitsemän vaaditaan kerran. Esimerkki ei vahvista tuotannon viikonpäiviä. GET-vastaus sisältää `roomId`, `timeZone`, `version`, `schedules` (voimaantulopäivittäin järjestetyt `effectiveFrom`- ja `weekly`-tiedot) sekä `exceptions` (päivän ja välien lista). PUT päivittää tai lisää `effectiveFrom`-päivän aikataulun; saman päivän vanha versio korvataan, muut voimaantulot ja poikkeukset säilyvät. Tulevan muutoksen vaikutus loppuu seuraavan voimaantulon kohdalla. Valmis vastaus on 200 koko päivitetystä resurssista. Menneisyyteen ulottuvat hallintamuutokset ovat tässä ehdotuksessa estettyjä (422); historian ja samana päivänä tehtävien muutosten tarkka politiikka vahvistetaan speksissä 009.

Päiväpoikkeus: `PUT /api/v1/hallinta/pelitilat/{roomId}/aukioloajat/poikkeukset/{date}`. Pyyntö: `{ "expectedVersion": 1, "intervals": [] }`; tyhjä tarkoittaa koko päivän sulkua. Poistaminen: `DELETE` samaan reittiin, ei runkoa, pakollinen `expectedVersion`-kyselyparametri. Molemmat käyttävät koko aikataulun versiota, tarkistavat vaikutuksen ja palauttavat 200 koko päivitetystä aikataulusta. Tuntemattoman poikkeuksen poisto → 404. Poikkeuksen poisto ei tarkoita sulkemista, vaan viikkoaikataulun palautumista.

Hallintaoikeus vaaditaan kaikkiin hallintareitteihin. Virheet: 400, 401, 403/404, 409 `vanhentunut-versio` tai ehdollinen `muutos-estyy-varauksista`, 422 `virheellinen-aikavali` tai `virheellinen-sisalto`. Tilalle määritellyn aikavyöhykkeen muuttamista ei sallita näissä pyynnöissä. Useat päiväjaksot, yön ylitys, kesäaika, voimaantulo ja tapahtumiin kohdistuva vaikutustarkistus vahvistetaan ennen käyttöönottoa.

## DTO-tyypit ja validoinnin parametrit

Tässä osiossa täsmennetään yllä olevien kenttäluetteloiden tyypit. `UUID` on ei-tyhjä UUID-merkkijono, `hetki` on Aika-kohdan UTC-siirtymällinen merkkijono, `paiva` on `YYYY-MM-DD` ja `kellonaika` on `HH:mm:ss`. `string` on JSON-merkkijono, `boolean` JSON-totuusarvo ja `integer` kokonaisluku ilman desimaaliosaa. Tunnisteessa kaikkien bittien nolla-arvo hylätään 400. `null` sallitaan vain erikseen nimetyissä kentissä. Vastauskentät ovat mukana myös silloin, kun niiden arvo on null; tyhjä lista on aina `[]`.

| DTO / rakenne | Kentät ja tyypit |
| --- | --- |
| VarausDTO | `id`, `roomId`, `stationId`, `userId`: UUID; `startsAt`, `endsAt`: hetki; `status`: yllä nimetty varaustila. |
| TapahtumaDTO | `id`, `roomId`, `organizerId`: UUID; `name`: string; `startsAt`, `endsAt`: hetki. Sisäinen tallennusaika ja versio ovat lähdemetadataa, eivät tämän DTO:n kenttiä. |
| KäyttäjäDTO | `id`: UUID; `permissions`: lista hyväksytyistä oikeustunnuksista (string). |
| ToiveDTO | `id`, `userId`: UUID; `title`, `description`: string; `createdAt`: hetki; `status`: yllä nimetty toivetila; `reason`: string tai null; `handledBy`: UUID tai null; `handledAt`: hetki tai null; `version`: positiivinen integer. |
| OikeusDTO | `userId`: UUID; `role`: hyväksytty roolitunnus (string); `version`: positiivinen integer. |
| IlmoitusDTO | `id`, `roomId`, `sourceId`: UUID; `sourceVersion`: positiivinen integer; `title`, `body`: string; `startsAt`, `endsAt`, `publishedAt`: hetki. |
| PelipisteDTO | `id`, `roomId`: UUID; `stationCode`, `name`: string; `type`: hyväksytty tyyppitunnus (string); `isEnabled`: boolean; `version`: positiivinen integer. |
| AikaväliDTO | `startsAt`, `endsAt`: hetki; loppu > alku. |
| AukioloväliDTO | `opensAt`, `closesAt`: kellonaika; loppu > alku tämän version saman päivän mallissa. |
| ViikonpäiväDTO | `dayOfWeek`: integer 1–7; `intervals`: lista AukioloväliDTO-rakenteita. |
| AikatauluDTO | `effectiveFrom`: paiva; `weekly`: täsmälleen seitsemän eri ViikonpäiväDTO-rakennetta. |
| PäiväpoikkeusDTO | `date`: paiva; `intervals`: lista AukioloväliDTO-rakenteita. |
| Hallinta-aukioloDTO | `roomId`: UUID; `timeZone`: string (vahvistettu IANA-tunnus); `version`: positiivinen integer; `schedules`: lista AikatauluDTO-rakenteita; `exceptions`: lista PäiväpoikkeusDTO-rakenteita. |
| Päivän aukiolo | `roomId`: UUID; `date`: paiva; `timeZone`: string; `source`: yllä nimetty lähdetunnus; `intervals`: lista AukioloväliDTO-rakenteita. |
| Nyt-saatavuus | `roomId`: UUID; `timeZone`: string; `calculatedAt`: hetki; `isOpen`: boolean; `items`: lista, jonka jäsenessä `stationId`: UUID, `stationCode`, `name`: string ja `availability`: yllä nimetty saatavuustila. |
| Päiväsaatavuus | `roomId`: UUID; `date`: paiva; `timeZone`: string; `calculatedAt`: hetki; `items`: lista, jonka jäsenessä `stationId`: UUID ja `freeIntervals`: lista AikaväliDTO-rakenteita. |
| Sivutettu lista | `items`: reitin DTO-lista; `page`: integer vähintään 1; `pageSize`: integer 1–100; `totalCount`: integer vähintään 0. |
| VirheDTO | `syy`, `viesti`, `traceId`: string; `tiedot`: objekti, jonka arvot ovat turvallisia string-, integer- tai boolean-arvoja. Salaisia tai toisten käyttäjien tietoja ei lisätä. |

Pyyntöjen samannimiset kentät käyttävät yllä olevia tyyppejä. Kaikkien muutosreittien `expectedVersion` on positiivinen integer. Kirjautumisen `email` ja `code` ovat string, `challengeId` UUID. Suodattimien `roomId`, `stationId` ja `userId` ovat UUID; `from`/`to` ovat hetkiä; `status` on kyseisen resurssin enum. Sivutuskyselyt parsitaan integer-tyyppeihin. Toiveen tilapäivityksen `reason` on pakollinen mutta null-arvoinen käsittelyyn siirryttäessä; päätöstilassa sen on oltava ei-tyhjä string. Tyhjien tai pelkkiä välilyöntejä sisältävien pakollisten tekstien hylkäys on 422. Tietoja ei katkaista automaattisesti pituusrajaan.

### Ennen reitin käyttöönottoa vahvistettavat rajat

Pituusrajojen arvot ovat tarkoituksella avoimia, eivät rajattomia. Hyväksytyt arvot kirjataan tämän taulukon arvojen tilalle ja sovellusasetuksiin ennen kyseisen reitin toteutuksen hyväksymistä. Tekstipituus lasketaan .NET-merkkijonon UTF-16-koodiyksikköinä ilman automaattista sisällön katkaisua. Konfiguraation raja on positiivinen integer; epäkelpo tai puuttuva vaadittu asetus estää kyseisen ominaisuuden käyttöönoton hallitusti.

| Parametri | Soveltuu | Arvo / päätös |
| --- | --- | --- |
| `EventNameMaxLength` | Tapahtuman `name` | Avoin; speksi 002. |
| `WishTitleMaxLength`, `WishDescriptionMaxLength`, `WishReasonMaxLength` | Toiveen tekstit | Avoin; speksi 004 ja ominaisuuden hyväksyntä. |
| `StationCodeMaxLength`, `StationNameMaxLength` | Pelipisteen tunnus ja nimi | Avoin; inventaario ja speksi 007. |
| `AllowedStationTypes`, `AllowedRoles`, `AllowedPermissions` | `type`, `role`, `permissions` | Vahvistetut string-listat; speksit 005 ja 007. Tuntematon arvo → 400, tunnistettu mutta tekijälle kielletty valinta → 403. |
| `NotificationTitleMaxLength`, `NotificationBodyMaxLength` | Ilmoitusnäkymän muodostaminen | Avoin; hyväksytty sisältömalli, speksi 006. Ei asiakkaan kirjoitusreittiä. |
| `MaxQueryRangeDays` | Varaus- ja tapahtumalistojen `from`/`to` | Avoin positiivinen integer; raja verrataan kuluneeseen aikaan (arvo × 24 tuntia), ei paikallisten kalenteripäivien lukumäärään. |
| `AllowedEmailDomains`, `EmailMaxLength`, `LoginCodeLength`, `LoginCodeLifetime`, `MaxCodeAttempts`, `CodeRequestLimit`, `CodeRequestWindow`, `SessionLifetime` | Kirjautuminen | Avoimet arvot ja yksiköt vahvistetaan speksissä 003; kestoarvot tallennetaan asetuksissa yksiselitteisinä kestoina. |
| Varauksen minimi-, maksimi- ja ennakkovarausrajat | Varauspyynnön aikaväli | Avoimet liiketoimintapäätökset; tilaus ja speksi 001. Esimerkkifixtuuri ei vahvista arvoja. |

Tekstin pituusrajan ylitys palauttaa 422 `virheellinen-sisalto`; `tiedot` voi sisältää `kentta` ja `enimmaispituus`. Rakenteeltaan oikean hakuvälin liian suuri pituus palauttaa 422 `virheellinen-aikavali`. Koulusähköpostin ulkoasun virhe on 400, oikein muotoiltu mutta ei-sallittu tunnus 422. Tyyppi- ja roolilistat sekä edellä mainitut rajat kirjataan myös hyväksytyn ominaisuuden OpenAPI-kuvaukseen. Tyhjästi määriteltyä roolipolitiikkaa ei korvata oletetulla admin-oikeudella.

## Ennen toteutusta ratkaistavat asiat

1. Hyväksy tekniset valinnat: reitti- ja kenttänimet, istuntoeväste, alkuperätarkistus, sivutus ja version esitys. Dokumenttien yhteensovitus ja arkkitehtuurin viittauspoikkeamat on kirjattu ADR 0001:een.
2. Vahvista roolit ja oikeudet, varaajan omistajuus, toisen puolesta varaaminen sekä julkisten tietojen näkyvyys. Lopullinen matriisi kirjataan speksiin 005.
3. Vahvista varausrajat, menneen ja nykyhetken varaaminen, tilan aikavyöhyke, aikataulumalli sekä tapahtuman, käyttötilan ja aukiolomuutoksen ristiriitapolitiikka. Lisää tarvittavat virhetunnukset vasta päätösten jälkeen.
4. Päätä tekstien enimmäispituudet, hakuvälien rajat ja kirjautumisen parametrit sekä tilin ja historian säilytys. Niitä ei arvata JSON-esimerkeistä.
5. Ratkaise ADR 0001:een kirjatut avoimet sisältöerot ennen niistä riippuvien toimintojen toteutusta. Nykyinen sisäinen ilmoitusnäkymä ei sisällä ulkoista toimitusta. Ehdollisia reittejä ei julkaista ennen hyväksyntää.

## Sopimuksen tarkistus toteutuksessa

API-testit käyttävät korvaavaa sähköpostipalvelua, hallittavaa kelloa ja erillistä SQLite-testitietokantaa. Tarkistetaan kunkin käyttöön otetun reitin pyyntö- ja vastauskentät, statuskoodi, Location, tyhjät listat ja 204-runkojen puuttuminen. Jokaiselle aktivoidulle virhetunnukselle tuotetaan oma hylkäystilanne. Testataan myös puuttuva istunto, väärä alkuperä, luvaton suora resurssihaku, salaisuuksien puuttuminen vastauksista sekä samanaikaiset ristiriidat eri tietokantayhteyksillä. Esimerkkien UUID:t, päivät, nimet ja aukiolot ovat vain testitietoja.

OpenAPI-kuvaus tuotetaan API:n DTO:ista ja reiteistä ja verrataan tähän sopimukseen; tämä tiedosto ei väitä backendin jo olevan toteutettu. Uusi julkaistu rikkova muutos edellyttää versionhallittua sopimusmuutosta ja tarvittaessa uutta pääversiopolkua.
