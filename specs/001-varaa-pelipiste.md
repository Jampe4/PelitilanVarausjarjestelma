# Spec 001 — Varaa pelipiste

## Tarina

Opiskelijana haluan varata yhden pelipisteen tietyksi ajaksi, esimerkiksi PC-3:n torstaiksi klo 14–16, ja perua sen, jos suunnitelmat muuttuvat. Haluan myös nähdä ilman kirjautumista, mikä on vapaana juuri nyt ja tänään. Näin samaa pelipistettä ei luvata kahdelle, kukaan ei istu pelipisteellä koko iltapäivää, ja turnauspäivänä kukaan ei tule paikalle varaus kädessä.

## Käsitteet

Sanasto ja kentät: `docs/domain.md`. Tässä ei ole uusia sanoja.

## Tekemiset

| Tekeminen | Onnistuu kun | Epäonnistuu kun |
| --- | --- | --- |
| Varaa pelipiste | Kirjautunut käyttäjä varaa olemassa olevan, käytössä olevan pisteen aikavälille, joka on 15 minuutin tarkkuudella, aukioloajan sisällä, 30 min–4 h pitkä ja 0–60 kalenteripäivän päässä. Piste on vapaa, välillä ei ole tapahtumaa, ja varaajan kiintiö riittää. Vastaus kertoo varauksen tunnisteen. | Jokin ehto ei täyty → hylätään, ja vastaus kertoo syyn koodilla. Mitään ei tallenneta. |
| Peru varaus | Varaaja peruu oman voimassa olevan varauksensa, tai henkilökunta tai admin peruu kenen tahansa varauksen, ennen varauksen alkua. Varaus merkitään perutuksi, ja aikaväli vapautuu. | Varaus on alkanut, se on jo peruttu, se on toisen opiskelijan, tai sitä ei ole → hylätään syykoodin kanssa. |
| Listaa varaukset | Kirjautunut opiskelija saa omat varauksensa, henkilökunta ja admin kaikki varaukset, paginaationa ja alun mukaan nousevasti. | Ei kirjautunut, tai paginaation arvo on väärä → hylätään syykoodin kanssa. |
| Katso vapaat | Kuka tahansa, myös kirjautumaton, saa jokaisesta pelipisteestä tiedon, onko se vapaa juuri nyt, sekä annetun päivän (oletus tänään) vapaat välit klo 8–20. | Ei epäonnistu sääntöjen takia. |

## Säännöt ja Paikka

Vain viittaukset `docs/domain.md`:n Invariantit-taulukon riveihin, ei kopiota:

- 1, 2 (aikaväli oikein päin, 15 min) — Aikaväli
- 3 (aukioloaika) — Aukioloaika
- 4 (kesto 30 min–4 h) — Varaus
- 5 (ei menneisyyteen, enintään 60 kalenteripäivää) — Varaus
- 6 (peruminen vain ennen alkua) — Varaus
- 7 (ei uudelleenperumista) — Varaus
- 8 (sama piste ei kahdelle) — use case: varaa pelipiste
- 9 (ei varausta tapahtuman aikana) — use case: varaa pelipiste
- 12 (4 h / varaaja / päivä) — use case: varaa pelipiste
- 13 (pois käytöstä olevaa ei varata) — use case: varaa pelipiste
- 14 (kuka saa perua) — use case: peru varaus
- 18 (opiskelija näkee vain omat varauksensa) — use case: listaa varaukset

## Syykoodit

Muotovirhe on aina **400**. Sääntövirheet jaetaan näin:
- **422**: pyyntö rikkoo sääntöä jo itsessään. Hylkäyksen voi todeta pyynnöstä ja kellosta ilman muuta dataa.
- **409**: pyyntö törmää järjestelmässä jo olevaan dataan.

Jos pyyntö rikkoo useaa sääntöä, palautetaan ensimmäinen järjestyksessä 401 → 400 → 404 → 403 → 422 → 409 (rajapinta.md).

| Koodi | Status | Sääntö |
| --- | --- | --- |
| `INVALID_TIME_SLOT` | 422 | 1 |
| `TIME_NOT_ON_QUARTER_HOUR` | 422 | 2 |
| `OUTSIDE_OPENING_HOURS` | 422 | 3 |
| `RESERVATION_TOO_SHORT` | 422 | 4 |
| `RESERVATION_TOO_LONG` | 422 | 4 |
| `RESERVATION_IN_PAST` | 422 | 5 |
| `RESERVATION_TOO_FAR_AHEAD` | 422 | 5 |
| `RESERVATION_ALREADY_STARTED` | 422 | 6 |
| `RESERVATION_ALREADY_CANCELLED` | 409 | 7 |
| `STATION_ALREADY_RESERVED` | 409 | 8 |
| `OVERLAPS_EVENT` | 409 | 9 |
| `DAILY_QUOTA_EXCEEDED` | 409 | 12 |
| `STATION_NOT_IN_USE` | 409 | 13 |
| `NOT_OWN_RESERVATION` | 403 | 14 |
| `STATION_NOT_FOUND` / `RESERVATION_NOT_FOUND` | 404 | — |
| `VALIDATION_ERROR` (+ `fields`) | 400 | — |
| `UNAUTHENTICATED` | 401 | — |

## Hyväksymiskriteerit

**Testiaineisto:** `docs/testaus.md`. Lyhyesti:
- kello on **to 3.12.2026 klo 10.00**
- kaikki kahdeksan pistettä ovat käytössä
- käyttäjät ovat A ja B (opiskelijat), H (henkilökunta) ja M (admin)
- varauksia tai tapahtumia ei ole

Given kuvaa vain poikkeaman tästä. "to" on 3.12.2026 ja "pe" on 4.12.2026. Kriteerit 32 ja siitä eteenpäin lisättiin tarkistuskierroksilla. Ne ovat ryhmänsä lopussa, jotta vanhat numerot eivät muutu.

### Varaa pelipiste

1. **Given:** PC-3 on vapaa. **When:** A varaa PC-3:n to 14.00–16.00. **Then:** 201, varaus on voimassa, ja katso vapaat -vastauksessa PC-3:n `freeSlots` ei sisällä väliä 14.00–16.00.
2. **Given:** A:lla on PC-3 to 14.00–16.00. **When:** B varaa PC-3:n to 15.00–17.00. **Then:** hylätään, 409 `STATION_ALREADY_RESERVED`.
3. **Given:** A:lla on PC-3 to 14.00–16.00. **When:** B varaa PC-3:n to 16.00–18.00. **Then:** 201. Peräkkäiset varaukset eivät ole päällekkäin.
4. **Given:** tapahtuma on to 16.00–20.00. **When:** A varaa PC-1:n to 17.00–18.00. **Then:** hylätään, 409 `OVERLAPS_EVENT`.
5. **When:** A varaa PC-1:n to 19.00–20.30. **Then:** hylätään, 422 `OUTSIDE_OPENING_HOURS`.
6a. **When:** A varaa PC-1:n pe 8.00–9.00. **Then:** 201. Aukioloajan alku kuuluu aukioloon.
6b. **When:** A varaa PC-1:n pe 19.00–20.00. **Then:** 201. Aukioloajan loppu kuuluu aukioloon.
7. **When:** A varaa PC-1:n to 14.10–15.00. **Then:** hylätään, 422 `TIME_NOT_ON_QUARTER_HOUR`.
8. **When:** A varaa PC-1:n to 15.00–14.00. **Then:** hylätään, 422 `INVALID_TIME_SLOT`.
9. **When:** A varaa PC-1:n to 14.00–14.15. **Then:** hylätään, 422 `RESERVATION_TOO_SHORT`.
10. **When:** A varaa PC-1:n to 12.00–16.15. **Then:** hylätään, 422 `RESERVATION_TOO_LONG`.
11. **When:** A varaa PC-1:n to 9.00–10.00. **Then:** hylätään, 422 `RESERVATION_IN_PAST`.
12. **When:** A varaa PC-1:n ma 1.2.2027 18.00–19.00 (60. kalenteripäivä, kellonaika myöhempi kuin nyt). **Then:** 201. Raja lasketaan kalenteripäivinä, ei tunteina.
13. **When:** A varaa PC-1:n ti 2.2.2027 10.00–11.00 (61 päivää). **Then:** hylätään, 422 `RESERVATION_TOO_FAR_AHEAD`.
14. **Given:** A:lla on PC-1, PC-2 ja PC-3 to 12.00–14.00, eli kaveriporukka. **When:** A varaa PC-4:n to 14.00–16.00. **Then:** 201. Samanaikaiset varaukset lasketaan kiintiöön kerran (2 h + 2 h = 4 h).
15. **Given:** A:lla on PC-1 to 12.00–16.00 (4 h). **When:** A varaa PC-2:n to 17.00–17.30. **Then:** hylätään, 409 `DAILY_QUOTA_EXCEEDED`.
16. **Given:** A:lla on PC-1 to 12.00–16.00 (4 h). **When:** A varaa PC-1:n pe 12.00–14.00. **Then:** 201. Kiintiö on päiväkohtainen.
17. **Given:** PC-6 on merkitty pois käytöstä. **When:** A varaa PC-6:n to 14.00–15.00. **Then:** hylätään, 409 `STATION_NOT_IN_USE`.
18. **Given:** H:lla on PC-1 to 12.00–16.00. **When:** H varaa PC-2:n to 17.00–18.00. **Then:** hylätään, 409 `DAILY_QUOTA_EXCEEDED`. Henkilökuntaa koskevat samat säännöt.
19. **When:** A varaa pisteen PC-9. **Then:** hylätään, 404 `STATION_NOT_FOUND`.
20. **When:** kirjautumaton käyttäjä varaa PC-1:n. **Then:** hylätään, 401 `UNAUTHENTICATED`.
32. **When:** A varaa PC-1:n to 14.00–15.10. **Then:** hylätään, 422 `TIME_NOT_ON_QUARTER_HOUR`. Myös loppu tarkistetaan.
33. **When:** A varaa PC-1:n pe 7.45–9.00. **Then:** hylätään, 422 `OUTSIDE_OPENING_HOURS`. Myös alku tarkistetaan.
34. **When:** A varaa PC-1:n to 14.00–14.30. **Then:** 201. Tasan 30 min on sallittu.
35. **When:** A varaa PC-1:n to 12.00–16.00. **Then:** 201. Tasan 4 h on sallittu.
36. **Given:** A:n varaus PC-1 to 12.00–16.00 on peruttu. **When:** A varaa PC-2:n to 12.00–16.00. **Then:** 201. Peruttu varaus ei kuluta kiintiötä.
37. **Given:** A:lla on PC-3 to 14.00–16.00. **When:** B varaa PC-3:n to 13.00–17.00. **Then:** hylätään, 409 `STATION_ALREADY_RESERVED`. Väli, joka sisältää toisen kokonaan, on päällekkäin.
38. **Given:** tapahtuma on to 16.00–20.00. **When:** A varaa PC-1:n to 15.00–16.00. **Then:** 201. Varaus saa loppua tasan tapahtuman alkuun.
39. **When:** A varaa pisteen "pc-3". **Then:** hylätään, 404 `STATION_NOT_FOUND`. Tunnuksen kirjainkoko on tarkka.
40. **When:** pyyntö, jossa on A:n `X-User` ja `X-Role: Guest`, varaa PC-1:n. **Then:** hylätään, 401 `UNAUTHENTICATED`. Tuntematon rooli tarkoittaa kirjautumatonta.
41. **When:** A varaa PC-1:n ilman kenttää `end`. **Then:** hylätään, 400 `VALIDATION_ERROR`, ja `fields` sisältää arvon "end".
42. **When:** A varaa PC-1:n välille `2026-12-03T12:00:00+00:00`–`2026-12-03T14:00:00+00:00`. **Then:** 201, ja vastauksen `start` on `2026-12-03T14:00:00+02:00` ja `end` on `2026-12-03T16:00:00+02:00`. Aika muunnetaan Suomen aikaan.
43. **Given:** A:lla on PC-3 to 14.00–16.00. **When:** B varaa PC-3:n to 14.10–15.00. **Then:** hylätään, 422 `TIME_NOT_ON_QUARTER_HOUR`. 422 tulee ennen 409:ää.
44. **Given:** A:lla on PC-1 to 12.00–16.00 (4 h). **When:** pyyntö otsakkeella `X-User: OPISKELIJA.A@EDU.XAMK.FI` varaa PC-2:n to 17.00–18.00. **Then:** hylätään, 409 `DAILY_QUOTA_EXCEEDED`. Sähköpostin kirjainkoko ei tee uutta varaajaa.
57. **When:** A varaa PC-1:n välille `2026-12-03T14:00:30+02:00`–`2026-12-03T15:00:00+02:00`. **Then:** hylätään, 422 `TIME_NOT_ON_QUARTER_HOUR`. Sekuntien pitää olla nolla.
58. **When:** A varaa PC-1:n to 14.00–14.00. **Then:** hylätään, 422 `INVALID_TIME_SLOT`. Nollan mittainen väli ei kelpaa.
59. **When:** A varaa PC-1:n to 10.00–11.00 (kello on 10.00). **Then:** 201. Alku tasan nyt on sallittu.
60. **Given:** A:lla on PC-1 to 12.00–14.00 ja PC-2 to 13.00–15.00 (yhdiste 12.00–15.00 = 3 h). **When:** A varaa PC-3:n to 15.00–16.00. **Then:** 201. Osittain päällekkäiset välit lasketaan yhdisteenä (3 h + 1 h = 4 h).
61. **Given:** sama kuin 60. **When:** A varaa PC-3:n to 15.00–16.15. **Then:** hylätään, 409 `DAILY_QUOTA_EXCEEDED`. Yhdiste olisi 12.00–16.15 = 4 h 15 min.

### Peru varaus

21. **Given:** A:lla on PC-3 to 14.00–16.00, ja kello on 10.00. **When:** A peruu varauksen. **Then:** onnistuu, varauksen `status` on "Cancelled", ja katso vapaat -vastauksessa PC-3:n `freeSlots` sisältää välin 14.00–16.00.
22. **Given:** A:lla on PC-3 to 14.00–16.00, ja kello on to 14.00. **When:** A peruu varauksen. **Then:** hylätään, 422 `RESERVATION_ALREADY_STARTED`. Varaus on edelleen voimassa.
23. **Given:** A:lla on PC-3 to 14.00–16.00, ja kello on 10.00. **When:** H peruu A:n varauksen. **Then:** onnistuu.
24. **Given:** A:lla on PC-3 to 14.00–16.00, ja kello on to 14.15. **When:** H peruu A:n varauksen. **Then:** hylätään, 422 `RESERVATION_ALREADY_STARTED`. Sääntö koskee myös henkilökuntaa.
25. **Given:** A:lla on PC-3 to 14.00–16.00. **When:** B peruu A:n varauksen. **Then:** hylätään, 403 `NOT_OWN_RESERVATION`.
26. **Given:** A:n varaus on jo peruttu. **When:** A peruu sen uudelleen. **Then:** hylätään, 409 `RESERVATION_ALREADY_CANCELLED`.
27. **Given:** A:n varaus PC-3 to 14.00–16.00 on peruttu. **When:** B varaa PC-3:n to 14.00–16.00. **Then:** 201. Peruttu varaus ei estä uutta varausta.
45. **Given:** A:lla on PC-3 to 14.00–16.00, ja kello on 10.00. **When:** M peruu A:n varauksen. **Then:** onnistuu. Admin voi perua kenen tahansa varauksen.
46. **Given:** A:lla on PC-3 to 14.00–16.00. **When:** kirjautumaton käyttäjä peruu varauksen. **Then:** hylätään, 401 `UNAUTHENTICATED`.
47. **When:** A peruu varauksen tunnisteella, jota ei ole. **Then:** hylätään, 404 `RESERVATION_NOT_FOUND`.
48. **Given:** A:lla on PC-3 to 14.00–16.00, ja kello on to 14.15. **When:** B peruu A:n varauksen. **Then:** hylätään, 403 `NOT_OWN_RESERVATION`. 403 tulee ennen 422:ta.
49. **Given:** A:n varaus PC-3 to 14.00–16.00 on peruttu, ja kello on to 14.15. **When:** A peruu sen uudelleen. **Then:** hylätään, 422 `RESERVATION_ALREADY_STARTED`. 422 tulee ennen 409:ää.
50. **Given:** A:lla on PC-3 to 14.00–16.00, ja kello on to 13.45. **When:** A peruu varauksen. **Then:** onnistuu. Juuri ennen alkua peruminen on sallittu.
62. **Given:** A:lla on PC-3 to 14.00–16.00, ja kello on to 14.15. **When:** M peruu A:n varauksen. **Then:** hylätään, 422 `RESERVATION_ALREADY_STARTED`. Sääntö koskee myös adminia.

### Listaa varaukset

51. **Given:** A:lla on PC-1 ja PC-2 to 12.00–13.00, ja B:llä on PC-3 to 12.00–13.00. **When:** A listaa varaukset. **Then:** 200, `totalCount` on 2, ja jokaisen itemin `reservedBy` on A:n sähköposti.
52. **Given:** sama kuin 51. **When:** H listaa varaukset. **Then:** 200, `totalCount` on 3.
53. **Given:** A:lla on PC-1 to 12.00–13.00, 13.00–14.00 ja 14.00–15.00. **When:** A listaa varaukset arvoilla `page=2`, `pageSize=2`. **Then:** 200, `page` on 2, `pageSize` on 2, `totalCount` on 3, ja `items` sisältää yhden varauksen (14.00–15.00).
54. **When:** A listaa varaukset arvolla `pageSize=101`. **Then:** hylätään, 400 `VALIDATION_ERROR`.
55. **When:** kirjautumaton käyttäjä listaa varaukset. **Then:** hylätään, 401 `UNAUTHENTICATED`.
63. **Given:** sama kuin 51. **When:** M listaa varaukset. **Then:** 200, `totalCount` on 3. Admin näkee kaikki.
64. **Given:** A:n varaus PC-1 to 12.00–13.00 on peruttu, ja A:lla on voimassa PC-2 to 13.00–14.00. **When:** A listaa varaukset. **Then:** 200, `totalCount` on 2, ja itemien `status`-arvot ovat järjestyksessä "Cancelled" ja "Active". Lista näyttää myös perutut.

### Katso vapaat

28. **Given:** A:lla on PC-3 to 14.00–16.00, ja kello on to 14.30. **When:** kirjautumaton käyttäjä hakee vapaat. **Then:** PC-3:n `freeNow` on epätosi. PC-3:n `freeSlots` on 8.00–14.00 ja 16.00–20.00. Muiden seitsemän pisteen `freeNow` on tosi. Vastauksessa ei ole kenttää `reservedBy` eikä sähköpostia.
29. **Given:** tapahtuma "Smash-turnaus" on to 16.00–20.00, ja kello on to 17.00. **When:** haetaan vapaat. **Then:** jokaisen pisteen `freeNow` on epätosi, ja `events` sisältää "Smash-turnaus" 16.00–20.00.
30. **Given:** kello on to 21.00. **When:** haetaan vapaat. **Then:** jokaisen pisteen `freeNow` on epätosi, koska aukioloaika on ohi.
31. **Given:** PC-6 on merkitty pois käytöstä. **When:** haetaan vapaat. **Then:** PC-6:n `inUse` ja `freeNow` ovat epätosia, ja `freeSlots` on tyhjä.
56. **Given:** A:lla on PC-3 pe 14.00–16.00, ja kello on to 10.00. **When:** haetaan vapaat arvolla `date=2026-12-04`. **Then:** jokaisen pisteen `freeNow` on `null`. PC-3:n `freeSlots` on 8.00–14.00 ja 16.00–20.00, ja muiden pisteiden 8.00–20.00.

**Tasot:**
- Domain-testeinä ajetaan myös 5–13, 22, 24, 26, 32–35, 42, 49, 50, 57–59 ja 62.
- Use case -testeinä ajetaan myös 1–4, 14–18, 21, 23, 25, 27–31, 36–38, 43, 45, 48, 51–53, 56, 60, 61, 63 ja 64.
- Kaikki kriteerit ajetaan HTTP:llä (testaus.md).

## Ei-tavoitteet

- Ei varauksen muokkausta. Varaus perutaan ja tehdään uusi.
- Ei usean pisteen varausta yhdellä pyynnöllä. Jokainen piste on oma varauksensa.
- Ei kaverin nimeä eikä muuta tietoa kaverista.
- Ei käynnissä olevan varauksen lopettamista kesken.
- Ei toistuvia varauksia (esim. joka torstai).
- Ei ilmoituksia eikä muistutuksia.
- Ei kirjautumisen toteutusta tässä specissä. Testeissä käyttäjä ja rooli annetaan valmiina, ja kirjautuminen sähköpostikoodilla on oma spec myöhemmin.
- Ei pelipisteiden hallintaa. Pois käytöstä -tieto asetetaan tässä versiossa vain suoraan tietokantaan, ja testeissä testin alussa (testaus.md). Admin-reitti tulee myöhemmässä pelipisteiden hallinnan specissä.
- Ei aukioloaikojen muokkausta.
- Ei varauslistan suodatusta päivän tai pisteen mukaan.
- Ei käyttöliittymää tässä specissä.

## Tehtävät

Yksi askel per prompti ja yksi commit per askel. Jokainen askel kuuluu yhdelle roolille (`docs/agentit.md`). "Valmis kun" on todettava tulosteesta, ei agentin sanasta.

1. **Johtaja: kehikko.** `Pelihuone.sln`, `src/`-kansion neljä projektia (`net8.0`; Api `webapi --use-controllers` ilman Swaggeria), `tests/`-kansion kolme xUnit-projektia ja viittaukset arkkitehtuuri.md:n Suunnan mukaan. Ei C#-luokkia. **Valmis kun** `dotnet build` onnistuu, `dotnet test` ajaa 0 testiä, `dotnet format --verify-no-changes` on hiljaa, eikä `Pelihuone.Domain.csproj`:ssa ole yhtään `ProjectReference`- tai `PackageReference`-riviä.
2. **Domain: arvot, entiteetit ja tulos.**
   - `TimeSlot` (muunnos Suomen aikaan, 15 min, sekunnit nolla), `OpeningHours`, `Station`, `StationType`, `Reservation`, `Status`, `Event` kenttineen, `User` ja `Role`.
   - `Result`, `Result<T>`, `ErrorCode` ja `Page<T>` (arkkitehtuuri.md, Yhteiset tyypit).
   - Säännöt 1–7, nykyhetki parametrina. `Reservation` kutsuu itse `OpeningHours`ia. Eventin säännöt tulevat spec 002:ssa.
   - Yksityiset parametrittomat konstruktorit EF Corea varten sallitaan.

   **Valmis kun** Domain-testit kriteereille 001/5–13, 22, 24, 26, 32–35, 42, 49, 50, 57–59 ja 62 ovat vihreät ilman tietokantaa ja web-palvelinta.
3. **Domain: tallennuksen rajapinnat** (`Task`, `CancellationToken`):
   - `IStationRepository`: tunnuksella, kaikki.
   - `IReservationRepository`: tunnisteella; voimassa olevat, jotka leikkaavat pisteen aikaväliä; varaajan voimassa olevat kalenteripäivälle; lista `Page<T>`:nä (kaikki tai varaajan, kaikki tilat, alku nousevasti); lisäys; muutos.
   - `IEventRepository`: voimassa olevat, jotka leikkaavat aikaväliä; tunnisteella; lista `Page<T>`:nä; lisäys; muutos. Spec 002 käyttää näistä neljää viimeistä.
   - `IUnitOfWork.ExecuteAsync` (arkkitehtuuri.md, Yhteiset tyypit; ADR 0002).

   **Valmis kun** `dotnet build` onnistuu ja Domain ei edelleenkään viittaa mihinkään.
4. **Application: varaa pelipiste.** `IClock`, `FixedClock`, muistitallennus testeihin (`TestData.Default()`), use case ja säännöt 8, 9, 12 ja 13. **Valmis kun** kriteerit 001/1–4, 14–18, 36–38, 43, 60 ja 61 menevät läpi use case -testeinä kiinteällä kellolla.
5. **Application: peru varaus, listaa varaukset ja katso vapaat.** Säännöt 14 ja 18, paginaatio (rajapinta.md) ja vapaat-näkymän laskenta. **Valmis kun** kriteerit 001/21, 23, 25, 27–31, 45, 48, 51–53, 56, 63 ja 64 menevät läpi use case -testeinä.
6. **Infrastructure: EF Core + SQLite.** Tallennuksen rajapintojen toteutus, `IUnitOfWork` `BEGIN IMMEDIATE` -transaktiona, migraatio kahdeksalle pelipisteelle (havainnot.md) ja `SystemClock`. **Valmis kun** `dotnet build` onnistuu, migraatio löytyy `dotnet ef migrations list` -tulosteesta, eikä Domain- tai Application-projektissa ole EF-viittausta.
7. **API: reitit ja DTO:t.** Varaa, peru, listaa ja vapaat (rajapinta.md), `Result`in muuntaminen statukseksi tarkistusjärjestyksessä, 400-validointi, `X-User`/`X-Role` vain Developmentissa (sähköposti pienaakkosiksi) ja `Clock:FixedNow`. **Valmis kun** `dotnet test tests/Pelihuone.Api.Tests --filter "FullyQualifiedName~Spec001"` näyttää `Failed: 0, Passed: 62, Skipped: 3`. Kriteerejä on 64, ja kriteeri 6 on kaksi testiä (6a, 6b). Ohitettuina ovat 001/4, 29 ja 38, jotka tarvitsevat tapahtumareitin spec 002:sta. Ohitukset ovat tässä vaiheessa oikein, eivät virhe: testaus.md:n luku `Passed: 65` on lopputila spec 002:n askeleen 6 jälkeen.
8. **API: rinnakkaistesti ja käsiajo.** ADR 0002:n testi `Adr0002_ConcurrentReservations_OnlyOneSucceeds`: kaksi samanaikaista varausta samalle pisteelle ja välille, joista tasan yksi saa 201 ja toinen 409. Testi ei ole Spec001-suodattimessa. Lisäksi `tests/http/001-varaa-pelipiste.http`, jossa on yksi pyyntö per kriteeri. **Valmis kun** `dotnet test --filter "FullyQualifiedName~Adr0002"` on vihreä, ja `.http`-tiedostossa on kommentti `# K1`…`# K64` jokaiselle kriteerille (17 ja 31 merkitty käsiajossa ohitettaviksi).
9. **Katselmoija ja johtaja: Valmis-lauseet.** arkkitehtuuri.md:n Valmis-kohta ja testaus.md:n kattavuusmatriisi luetaan rivi riviltä diffiä vasten. Tässä askeleessa ei kirjoiteta koodia. **Valmis kun** jokaiseen spec 001:tä koskevaan Valmis-lauseeseen ja matriisin spec 001 -riviin voi osoittaa testin nimen. Lause "tapahtumaa ei voi luoda varausten päälle" tarkistetaan vasta spec 002:n askeleessa 7. Johtaja avaa pull requestin `development`-haaraan.
