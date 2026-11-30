# Spec 002 — Järjestä tapahtuma

## Tarina

Henkilökuntana haluan järjestää tapahtuman, joka varaa koko pelitilan, esimerkiksi Smash-turnauksen perjantaiksi klo 16–20. Tapahtuman aikana kukaan ei voi varata yksittäistä pelipistettä, ja kaikki näkevät, miksi pelitila on varattu. Jos ajalle on jo varauksia, haluan tietää ennen tapahtuman luomista, mitkä ne ovat. Näin turnauspäivänä pelitilassa ei ole ihmisiä, jotka "varasivat koneen viime viikolla".

## Käsitteet

Sanasto ja kentät: `docs/domain.md`. Tässä ei ole uusia sanoja.

## Tekemiset

| Tekeminen | Onnistuu kun | Epäonnistuu kun |
| --- | --- | --- |
| Järjestä tapahtuma | Henkilökunta tai admin luo tapahtuman, jolla on nimi ja aikaväli. Aikaväli on 15 minuutin tarkkuudella, aukioloajan sisällä eikä menneisyydessä. Välillä ei ole voimassa olevia varauksia eikä toista tapahtumaa. Vastaus kertoo tapahtuman tunnisteen. | Jokin ehto ei täyty → hylätään syykoodin kanssa, eikä mitään tallenneta. Jos syy on olemassa olevat varaukset, vastaus listaa ne. |
| Peru tapahtuma | Henkilökunta tai admin peruu voimassa olevan tapahtuman milloin tahansa, myös kesken. Tapahtuman tila muuttuu perutuksi, ja pelitila vapautuu varauksille. | Tapahtuma on jo peruttu, perumista yrittää opiskelija, tai tapahtumaa ei ole → hylätään syykoodin kanssa. |
| Listaa tapahtumat | Kuka tahansa saa tapahtumat paginaationa alun mukaan nousevasti. | Paginaation arvo on väärä → 400. |

## Säännöt ja Paikka

Vain viittaukset `docs/domain.md`:n Invariantit-taulukon riveihin, ei kopiota:

- 1, 2 (aikaväli oikein päin, 15 min) — Aikaväli
- 3 (aukioloaika) — Aukioloaika; `Event` luodaan `TimeSlot`illa ja tarkistetaan `OpeningHours`ia vasten (arkkitehtuuri.md, kielto 2)
- 10 (tapahtumaa ei voi luoda varausten päälle) — use case: järjestä tapahtuma; **ADR 0001**
- 11 (tapahtumat eivät mene päällekkäin) — use case: järjestä tapahtuma
- 15 (vain henkilökunta ja admin) — use case: järjestä / peru tapahtuma
- 16 (peruminen milloin tahansa, ei uudelleen) — Tapahtuma
- 17 (ei menneisyyteen) — Tapahtuma

Sääntö 9 (ei varausta tapahtuman aikana) kuuluu speciin 001, koska se tarkistetaan varausta tehtäessä.

## Syykoodit

Jako on sama kuin spec 001:ssä. 422 tarkoittaa, että pyyntö rikkoo sääntöä jo itsessään. 409 tarkoittaa, että pyyntö törmää olemassa olevaan dataan. Muotovirhe, esimerkiksi puuttuva tai tyhjä nimi, on 400. Tarkistusjärjestys on 401 → 400 → 404 → 403 → 422 → 409 (rajapinta.md).

| Koodi | Status | Sääntö |
| --- | --- | --- |
| `INVALID_TIME_SLOT` | 422 | 1 |
| `TIME_NOT_ON_QUARTER_HOUR` | 422 | 2 |
| `OUTSIDE_OPENING_HOURS` | 422 | 3 |
| `EVENT_IN_PAST` | 422 | 17 |
| `RESERVATIONS_EXIST` | 409 | 10 — vastauksessa estävien varausten tunnisteet, pisteet ja aikavälit |
| `EVENT_OVERLAPS_EVENT` | 409 | 11 |
| `EVENT_ALREADY_CANCELLED` | 409 | 16 |
| `STAFF_ONLY` | 403 | 15 |
| `EVENT_NOT_FOUND` | 404 | — |
| `VALIDATION_ERROR` (+ `fields`) | 400 | — |
| `UNAUTHENTICATED` | 401 | — |

## Hyväksymiskriteerit

**Testiaineisto:** `docs/testaus.md`. Lyhyesti:
- kello on **to 3.12.2026 klo 10.00**
- kaikki kahdeksan pistettä ovat käytössä
- käyttäjät ovat A ja B (opiskelijat), H (henkilökunta) ja M (admin)
- varauksia tai tapahtumia ei ole

Given kuvaa vain poikkeaman tästä. "to" on 3.12.2026 ja "pe" on 4.12.2026. Kriteerit 19 ja siitä eteenpäin lisättiin tarkistuskierroksella. Ne ovat ryhmänsä lopussa, jotta vanhat numerot eivät muutu.

### Järjestä tapahtuma

1. **Given:** perjantaina 4.12. ei ole varauksia. **When:** H järjestää tapahtuman "Smash-turnaus" pe 16.00–20.00. **Then:** 201, tapahtuman `status` on "Active". Katso vapaat arvolla `date=2026-12-04`: minkään pisteen `freeSlots` ei sisällä väliä 16.00–20.00, ja `events` sisältää "Smash-turnaus" 16.00–20.00.
2. **Given:** A:lla on PC-3 pe 17.00–18.00. **When:** H järjestää tapahtuman pe 16.00–20.00. **Then:** hylätään, 409 `RESERVATIONS_EXIST`. `conflicts` sisältää A:n varauksen (`reservationId`, PC-3, pe 17.00–18.00). A:n varaus on edelleen voimassa, eikä tapahtumaa ole tallennettu.
3. **Given:** kriteerin 2 tilanne, ja A:n varaus on peruttu (spec 001). **When:** H järjestää saman tapahtuman uudelleen. **Then:** 201.
4. **Given:** A:lla on PC-3 pe 14.00–16.00. **When:** H järjestää tapahtuman pe 16.00–20.00. **Then:** 201. Peräkkäiset välit eivät ole päällekkäin.
5. **Given:** tapahtuma pe 16.00–20.00 on voimassa. **When:** H järjestää tapahtuman pe 18.00–19.00. **Then:** hylätään, 409 `EVENT_OVERLAPS_EVENT`.
6. **When:** A järjestää tapahtuman pe 16.00–18.00. **Then:** hylätään, 403 `STAFF_ONLY`.
7. **When:** M järjestää tapahtuman "Pelikerhon ilta" pe 16.00–18.00. **Then:** 201.
8. **When:** H järjestää tapahtuman pe 19.00–21.00. **Then:** hylätään, 422 `OUTSIDE_OPENING_HOURS`.
9. **When:** H järjestää tapahtuman pe 16.10–18.00. **Then:** hylätään, 422 `TIME_NOT_ON_QUARTER_HOUR`.
10. **When:** H järjestää tapahtuman pe 18.00–16.00. **Then:** hylätään, 422 `INVALID_TIME_SLOT`.
11. **When:** H järjestää tapahtuman to 8.00–9.00 (kello on 10.00). **Then:** hylätään, 422 `EVENT_IN_PAST`.
12. **When:** H järjestää tapahtuman pe 8.00–20.00 (12 h). **Then:** 201. Varauksen 4 h yläraja ei koske tapahtumaa, ja aukioloajan reunat kuuluvat aukioloon.
13. **When:** H järjestää tapahtuman la 15.5.2027 10.00–14.00 (yli 60 päivää). **Then:** 201. Tapahtumalla ei ole rajaa eteenpäin.
14. **When:** H järjestää tapahtuman ilman nimeä. **Then:** hylätään, 400 `VALIDATION_ERROR`, ja `fields` sisältää arvon "name".
19. **Given:** tapahtuma pe 16.00–18.00 on voimassa. **When:** H järjestää tapahtuman pe 18.00–20.00. **Then:** 201. Peräkkäiset tapahtumat eivät ole päällekkäin.
20. **When:** H järjestää tapahtuman to 9.00–11.00 (kello on 10.00, väli on jo alkanut). **Then:** hylätään, 422 `EVENT_IN_PAST`.
21. **When:** H järjestää tapahtuman pe 7.45–10.00. **Then:** hylätään, 422 `OUTSIDE_OPENING_HOURS`.
22. **When:** kirjautumaton käyttäjä järjestää tapahtuman. **Then:** hylätään, 401 `UNAUTHENTICATED`.
23. **When:** A järjestää tapahtuman pe 19.00–21.00. **Then:** hylätään, 403 `STAFF_ONLY`. 403 tulee ennen 422:ta.
29. **When:** H järjestää tapahtuman pe 16.00–18.10. **Then:** hylätään, 422 `TIME_NOT_ON_QUARTER_HOUR`. Myös tapahtuman loppu tarkistetaan.

### Peru tapahtuma

15. **Given:** tapahtuma pe 16.00–20.00 on voimassa, ja kello on pe 17.00 (kesken). **When:** H peruu tapahtuman. **Then:** onnistuu, tapahtuman `status` on "Cancelled", ja A voi varata PC-1:n pe 18.00–19.00 (201).
16. **Given:** tapahtuma on jo peruttu. **When:** H peruu sen uudelleen. **Then:** hylätään, 409 `EVENT_ALREADY_CANCELLED`.
17. **Given:** tapahtuma on voimassa. **When:** A peruu tapahtuman. **Then:** hylätään, 403 `STAFF_ONLY`.
18. **Given:** tapahtuma pe 16.00–20.00 on peruttu. **When:** H järjestää uuden tapahtuman pe 16.00–20.00. **Then:** 201. Peruttu tapahtuma ei estä uutta.
24. **Given:** tapahtuma on voimassa. **When:** M peruu tapahtuman. **Then:** onnistuu. Admin voi perua tapahtuman.
25. **When:** H peruu tapahtuman tunnisteella, jota ei ole. **Then:** hylätään, 404 `EVENT_NOT_FOUND`.
26. **Given:** tapahtuma on voimassa. **When:** kirjautumaton käyttäjä peruu sen. **Then:** hylätään, 401 `UNAUTHENTICATED`.
30. **Given:** tapahtuma to 8.00–9.00 on voimassa (luotu aiemmin), ja kello on to 10.00, eli tapahtuma on jo päättynyt. **When:** H peruu tapahtuman. **Then:** onnistuu. Tapahtuman voi perua milloin tahansa, myös päättymisen jälkeen.

### Listaa tapahtumat

27. **Given:** tapahtumat pe 16.00–18.00, pe 18.00–20.00 ja la 5.12. 10.00–12.00. **When:** kirjautumaton käyttäjä listaa tapahtumat arvoilla `page=1`, `pageSize=2`. **Then:** 200, `totalCount` on 3, ja `items` sisältää kaksi tapahtumaa: pe 16.00–18.00 ja pe 18.00–20.00, tässä järjestyksessä.
28. **When:** listataan tapahtumat arvolla `page=0`. **Then:** hylätään, 400 `VALIDATION_ERROR`.

**Tasot:**
- Domain-testeinä ajetaan myös 8–13, 15, 16, 20, 21, 29 ja 30.
- Use case -testeinä ajetaan myös 1–7, 17–19, 23, 24 ja 27.
- Kaikki kriteerit ajetaan HTTP:llä (testaus.md).

## Ei-tavoitteet

- Ei olemassa olevien varausten automaattista perumista tai siirtämistä (ADR 0001).
- Ei ilmoitusta varaajille eikä muille tapahtumasta.
- Ei tapahtuman muokkausta. Tapahtuma perutaan ja luodaan uusi.
- Ei monipäiväisiä tapahtumia. Yksi tapahtuma on yhden päivän aukioloajan sisällä.
- Ei toistuvia tapahtumia.
- Ei tapahtumaa vain osalle pisteistä. Tapahtuma varaa aina koko pelitilan.
- Ei ilmoittautumista tapahtumaan.
- Ei kirjautumisen toteutusta tässä specissä. Testeissä käyttäjä ja rooli annetaan valmiina.
- Ei käyttöliittymää tässä specissä.

## Tehtävät

Spec 001 on yhdistetty `development`-haaraan ennen tätä. Johtaja avaa haaran `feature/002-jarjesta-tapahtuma`. Yksi askel per prompti ja yksi commit per askel.

1. **Domain: tapahtuman säännöt.** `Event.Create` tarkistaa säännöt 1–3 (`TimeSlot`, `OpeningHours`) ja 17, ja `Event.Cancel` säännön 16. Nykyhetki annetaan parametrina. **Valmis kun** Domain-testit kriteereille 002/8–13, 15, 16, 20, 21, 29 ja 30 ovat vihreät.
2. **Application: järjestä tapahtuma.** Use case ja säännöt 10, 11 ja 15. `RESERVATIONS_EXIST` palauttaa estävät varaukset. Haku, tarkistus ja tallennus tehdään yhtenä työnä metodilla `IUnitOfWork.ExecuteAsync` (ADR 0002). **Valmis kun** kriteerit 002/1–7, 19 ja 23 menevät läpi use case -testeinä.
3. **Application: peru tapahtuma ja listaa tapahtumat.** Sääntö 15 perumiselle ja paginaatio. **Valmis kun** kriteerit 002/15–18, 24 ja 27 menevät läpi use case -testeinä.
4. **Infrastructure: tapahtuman tallennus.** `IEventRepository`n lisäys, muutos, tunnistehaku ja lista EF-toteutukseen, sekä migraatio, jos taulua pitää muuttaa. **Valmis kun** `dotnet build` onnistuu, eikä Domain- tai Application-projektissa ole EF-viittausta.
5. **API: tapahtumareitit.** `POST api/v1/events`, `POST api/v1/events/{id}/cancel`, `GET api/v1/events`, `conflicts`-lista ja `.http`-tiedosto `tests/http/002-jarjesta-tapahtuma.http`. **Valmis kun** `dotnet test tests/Pelihuone.Api.Tests --filter "FullyQualifiedName~Spec002"` näyttää `Failed: 0, Passed: 30`.
6. **API: spec 001:n odottavat kriteerit.** `Skip` poistetaan kriteereistä 001/4, 001/29 ja 001/38. **Valmis kun** Spec001-suodatin näyttää `Failed: 0, Passed: 65, Skipped: 0`.
7. **Katselmoija ja johtaja: Valmis-lauseet.** Kattavuusmatriisin spec 002 -rivit, ADR 0001:n seuraukset ja arkkitehtuuri.md:n lause "tapahtumaa ei voi luoda varausten päälle" luetaan diffiä vasten. **Valmis kun** jokaiseen riviin voi osoittaa testin nimen. Johtaja avaa pull requestin `development`-haaraan.
