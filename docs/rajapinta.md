# Rajapinta — pelitilan varausjärjestelmä

## Versio

Kaikki reitit ovat polun `api/v1` alla. Rikkova muutos, esimerkiksi kentän katoaminen tai nimen vaihtuminen, tehdään uutena versiona eikä hiljaisena muutoksena.

Pyynnössä muulla offsetilla tuleva aika (esim. `12:00:00+00:00`) muunnetaan Suomen aikaan (`14:00:00+02:00`), eikä sitä hylätä. Vastauksissa ajat ovat aina Suomen ajassa. JSON-kentät ovat englanniksi camelCase-muodossa. Varauksen ja tapahtuman `id` on GUID. Pelipisteen tunnus (`stationId`) on tarkka merkkijono: "pc-3" ei löydy (404). Ajat ovat ISO 8601 -muodossa Suomen ajassa offsetin kanssa (`2026-12-03T14:00:00+02:00`), ja päivämäärät muodossa `2026-12-03`. Ks. `docs/arkkitehtuuri.md`, Aika.

## Reitit

| Verbi ja polku | Tekeminen | Kuka | Spec |
| --- | --- | --- | --- |
| POST `api/v1/reservations` | Varaa pelipiste | Kirjautunut | 001 |
| POST `api/v1/reservations/{id}/cancel` | Peru varaus | Varaaja itse, henkilökunta, admin | 001 |
| GET `api/v1/reservations` | Listaa varaukset paginaationa: opiskelija näkee omansa, henkilökunta ja admin kaikki (sääntö 18) | Kirjautunut | 001 |
| GET `api/v1/availability` | Katso vapaat nyt ja annettuna päivänä (oletus tänään, mikä tahansa päivä sallittu) | Kuka tahansa | 001 |
| POST `api/v1/events` | Järjestä tapahtuma | Henkilökunta, admin | 002 |
| POST `api/v1/events/{id}/cancel` | Peru tapahtuma | Henkilökunta, admin | 002 |
| GET `api/v1/events` | Listaa tapahtumat paginaationa | Kuka tahansa | 002 |

Peruminen on `POST …/cancel` eikä `DELETE`, koska mitään ei poisteta, vaan tila muuttuu (domain.md, Peruminen).

Käyttäjä ja rooli tulevat kehitysvaiheessa otsakkeista `X-User` ja `X-Role` (`docs/arkkitehtuuri.md`, Kehitysajan käyttäjätunnistus).

## Kentät sanoina

Vastauksessa on nämä kentät, **ei muita**. Domain-oliota ei palauteta sellaisenaan.

| Reitti | Sisään | Ulos (onnistuessa) |
| --- | --- | --- |
| Varaa pelipiste | `stationId` (esim. "PC-3"), `start`, `end` | **201**: `id`, `stationId`, `start`, `end`, `status` ("Active"), `reservedBy` |
| Peru varaus | — (tunniste polussa) | **200**: `id`, `status` ("Cancelled") |
| Listaa varaukset | `page`, `pageSize` kyselyparametreina | **200**: `page`, `pageSize`, `totalCount`, `items`. Jokaisessa itemissä `id`, `stationId`, `start`, `end`, `status`, `reservedBy`. Järjestys: alku nousevasti. |
| Katso vapaat | `date` kyselyparametrina (vapaaehtoinen, oletus tänään) | **200**: `date`, `now`, `stations` ja `events`. Jokaisessa stationissa `stationId`, `type` ("Computer"/"Console"), `inUse`, `freeNow` (tosi/epätosi; `null`, jos päivä ei ole tänään) ja `freeSlots` (lista: `start`, `end`). Jokaisessa eventissä `name`, `start`, `end`. **Ei varaajan tietoja.** |
| Järjestä tapahtuma | `name`, `start`, `end` | **201**: `id`, `name`, `start`, `end`, `status` ("Active"), `organizedBy` |
| Peru tapahtuma | — (tunniste polussa) | **200**: `id`, `status` ("Cancelled") |
| Listaa tapahtumat | `page`, `pageSize` | **200**: `page`, `pageSize`, `totalCount`, `items`. Jokaisessa itemissä `id`, `name`, `start`, `end`, `status`. Järjestys: alku nousevasti. |

`reservedBy` on varaajan sähköposti. Se näkyy vain varauslistassa ja varauksen luonnin vastauksessa, eli varaajalle itselleen tai henkilökunnalle ja adminille. Vapaat-näkymässä sitä ei ole (domain.md, Katso vapaat).

## Virheet

Virhevastaus on JSON-olio, jossa on kenttä `code`. Backend ei palauta käyttäjälle tarkoitettua tekstiä, vaan käyttöliittymä kääntää koodin suomeksi tai englanniksi.

| Tilanne | Status | `code` | Miksi tämä status |
| --- | --- | --- | --- |
| Puuttuva kenttä, tyhjä nimi tai väärä aikamuoto | 400 | `VALIDATION_ERROR` + `fields` (virheelliset kentät) | Muotovirhe tarkistetaan API:n rajalla ennen use casea. |
| Ei kirjautunut | 401 | `UNAUTHENTICATED` | Kuka-tieto puuttuu. |
| Rooli tai omistajuus ei salli | 403 | `NOT_OWN_RESERVATION`, `STAFF_ONLY` | Käyttäjä tiedetään, mutta oikeus puuttuu (säännöt 14, 15). |
| Tunniste ei osu | 404 | `STATION_NOT_FOUND`, `RESERVATION_NOT_FOUND`, `EVENT_NOT_FOUND` | Kohdetta ei ole. |
| Pyyntö rikkoo sääntöä jo itsessään | **422** | `INVALID_TIME_SLOT`, `TIME_NOT_ON_QUARTER_HOUR`, `OUTSIDE_OPENING_HOURS`, `RESERVATION_TOO_SHORT`, `RESERVATION_TOO_LONG`, `RESERVATION_IN_PAST`, `RESERVATION_TOO_FAR_AHEAD`, `RESERVATION_ALREADY_STARTED`, `EVENT_IN_PAST` | Muoto on oikein, mutta sisältö on väärin. Hylkäyksen voi todeta pyynnöstä ja kellosta ilman muuta dataa (säännöt 1–6, 17). Sama pyyntö olisi väärin, vaikka järjestelmä olisi tyhjä. |
| Pyyntö törmää olemassa olevaan dataan | **409** | `STATION_ALREADY_RESERVED`, `OVERLAPS_EVENT`, `DAILY_QUOTA_EXCEEDED`, `STATION_NOT_IN_USE`, `RESERVATIONS_EXIST`, `EVENT_OVERLAPS_EVENT`, `RESERVATION_ALREADY_CANCELLED`, `EVENT_ALREADY_CANCELLED` | Pyyntö olisi kelvollinen tyhjässä järjestelmässä, mutta se on ristiriidassa jo tallennetun tilan kanssa (säännöt 7–13, 16). |

`RESERVATIONS_EXIST`-vastauksessa on lisäksi `conflicts`: lista, jossa jokaisessa on `reservationId`, `stationId`, `start`, `end`. Lista ei sisällä varaajan sähköpostia, koska henkilökunta saa sen tarvittaessa varauslistasta.

**Tarkistusjärjestys.** Jos pyyntö rikkoo useaa sääntöä, palautetaan vain ensimmäinen tässä järjestyksessä: **401 → 400 → 404 → 403 → 422 → 409**. Ensin tarkistetaan, kuka kutsuu, sitten muoto, olemassaolo ja oikeus, sitten pyyntö itse ja lopuksi törmäys muuhun dataan. Saman statuksen sisällä järjestys on domain.md:n sääntönumeroiden mukainen. Esimerkkejä:
- B yrittää perua A:n alkaneen varauksen → 403 `NOT_OWN_RESERVATION`.
- Varaus 14.10–15.00 varatulle pisteelle → 422 `TIME_NOT_ON_QUARTER_HOUR`.

Sääntövirhe on use casen **paluuarvo** (`Result`), ei poikkeus. API muuttaa sen statukseksi ja koodiksi yhdessä paikassa. Poikkeus jää yllätyksille, esimerkiksi silloin kun tietokanta ei vastaa (500).

## Paginaatio

Varaus- ja tapahtumalistoissa on paginaatio: `page` (oletus 1), `pageSize` (oletus 20, enintään 100) ja `totalCount`. Arvo `pageSize` > 100 tai `page` < 1 on muotovirhe (400).

Vapaat-näkymässä ei ole paginaatiota. Pisteitä on kahdeksan, ja näkymä kattaa yhden päivän, joten vastaus on aina pieni ja kuuluu yhteen. Puolikas näkymä ei kertoisi, mikä on vapaana.
