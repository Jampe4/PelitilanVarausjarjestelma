# Arkkitehtuuri — pelitilan varausjärjestelmä

.NET 8, C#. Säännöt ja niiden numerot: `docs/domain.md`. Reitit: `docs/rajapinta.md`.

## Osat

Neljä projektia `src/`-kansiossa ja kolme testiprojektia `tests/`-kansiossa. Ei enempää.

| Osa | Projekti | Saa tehdä |
| --- | --- | --- |
| **Domain** | `Pelihuone.Domain` | Käsitteet (`Station`, `Reservation`, `Event`, `User`, `Role`), arvot (`TimeSlot`, `OpeningHours`), `Result` ja `ErrorCode` sekä säännöt 1–7, 16 ja 17. Tallennuksen rajapinnat (`IStationRepository`, `IReservationRepository`, `IEventRepository`, `IUnitOfWork`): mitä tarvitaan, ei miten. |
| **Application** | `Pelihuone.Application` | Use caset: varaa pelipiste, peru varaus, listaa varaukset, katso vapaat, järjestä tapahtuma, peru tapahtuma, listaa tapahtumat. Säännöt 8–15 ja 18. Kellon rajapinta `IClock` ja sen kiinteä toteutus `FixedClock` (ei riippuvuuksia, joten sitä käyttävät sekä testit että Development-ajo). Vapaat-näkymän laskenta. |
| **Infrastructure** | `Pelihuone.Infrastructure` | Tallennuksen toteutus (EF Core + SQLite), `IUnitOfWork`-toteutus (ADR 0002), migraatiot ja `SystemClock`. |
| **API** | `Pelihuone.Api` | HTTP sisään ja ulos: reitit, DTO:t, statuskoodit ja kehitysajan käyttäjätunnistus. Ei sääntöjä. |

| Testiprojekti | Testaa |
| --- | --- |
| `Pelihuone.Domain.Tests` | Domainin säännöt ilman tietokantaa ja HTTP:tä. |
| `Pelihuone.Application.Tests` | Use caset muistitallennuksella ja kiinteällä kellolla. |
| `Pelihuone.Api.Tests` | Hyväksymiskriteerit HTTP:llä testipalvelinta vasten. |

## Suunta

Riippuvuudet osoittavat sisäänpäin. Kieltoina:

- Domain ei viittaa mihinkään projektiin eikä tietokanta- tai HTTP-kirjastoon.
- Application viittaa vain Domainiin.
- Infrastructure viittaa Domainiin ja Applicationiin, ei API:in.
- API viittaa Applicationiin ja kokoaa Infrastructuren vain composition rootissa (`Program.cs`). API:n vastauksissa ei ole Domainin tyyppejä.

- Testiprojekti viittaa vain kohdeprojektiinsa: `Domain.Tests` → Domain, `Application.Tests` → Application, `Api.Tests` → Api.

Kääntäjä valvoo tätä: väärä projektiviittaus ei käänny. Projektiviittaukset kulkevat kuitenkin läpi, joten API näkee Domainin tyypit Applicationin kautta. Kieltoa 5 valvoo siksi katselmoija, ei kääntäjä. Kun tila laajenee toiselle kampukselle, vain Infrastructure vaihtuu, ja säännöt pysyvät ennallaan. Tätä asiakas tarkoitti lauseella "sääntöjen ei pidä olla kiinni tallennustavassa".

## Kiellot

1. Älä tarkista päällekkäisyyttä, tapahtumia, kiintiötä, pelipisteen käytössä-tietoa tai käyttöoikeuksia controllerissa. Niiden Paikka on use case (säännöt 8–15, 18).
2. Älä tarkista aikavälin, aukioloajan, keston, 60 päivän rajan tai perumisen sääntöjä use casessa tai controllerissa. Niiden Paikka on Domain (säännöt 1–7, 16, 17), ja use case kutsuu Domainia. Tämä koskee myös tapahtumaa: `Event` luodaan `TimeSlot`illa ja tarkistetaan `OpeningHours`ia vasten.
3. Älä vie EF Corea, SQLitea tai `DbContext`ia Domainiin tai Applicationiin.
4. Älä kutsu järjestelmän kelloa (`DateTime.Now`, `DateTimeOffset.Now`, `UtcNow`) Domainissa tai Applicationissa. Application saa nykyhetken `IClock`-rajapinnasta ja antaa sen Domainille parametrina.
5. Älä palauta domain-olioita API:sta. Vastaus on DTO, jossa on vain `rajapinta.md`:n luettelemat kentät.
6. Älä näytä varaajan sähköpostia vapaat-näkymässä tai kenellekään, joka ei ole varaaja itse, henkilökunta tai admin.
7. Älä heitä poikkeusta sääntövirheestä. Use case palauttaa tuloksen (`Result`), jossa on syykoodi. Poikkeus on vain yllätyksille, esimerkiksi tietokanta ei vastaa.
8. Älä tallenna vapaat-näkymää. Se lasketaan joka kerta.
9. Älä poista varausta tai tapahtumaa perumisessa. Tila muuttuu perutuksi.
10. Älä tee use casen tarkistusta ja tallennusta eri transaktioissa (ADR 0002).
11. Älä lue otsakkeita `X-User` ja `X-Role` muualla kuin API:n kehitysajan tunnistuksessa, äläkä hyväksy niitä muussa kuin Development-ympäristössä.
12. Älä lisää varauksia, tapahtumia tai käyttäjiä käynnistyksessä tai migraatiossa. Vain kahdeksan pelipistettä luodaan migraatiossa.
13. Älä muuta `global.json`ia äläkä kohdekehystä (`net8.0`). Jos .NET 8 SDK puuttuu, pysähdy ja kysy.

## Aika

Kaikki ajat ovat Suomen aikaa (`Europe/Helsinki`). Ne kulkevat `DateTimeOffset`-arvoina ISO 8601 -muodossa offsetin kanssa, esim. `2026-12-03T14:00:00+02:00`. Muulla offsetilla tuleva aika muunnetaan Suomen aikaan, kun `TimeSlot` luodaan, eikä sitä hylätä. Vastauksissa ajat ovat aina Suomen ajassa. Aukioloaika 8–20, "kalenteripäivä" (säännöt 5 ja 12) ja päivä (`DateOnly`) tulkitaan Suomen ajassa.

## Tekniikka ja paketit

- .NET 8 (`net8.0`). Repon juuren `global.json` lukitsee SDK 8:n. Solution on `Pelihuone.sln` (ei `.slnx`).
- API on tehty controllereilla (`dotnet new webapi --use-controllers`). Swagger/Swashbuckle ja OpenAPI-paketti poistetaan pohjasta.
- Sallitut paketit: `Microsoft.EntityFrameworkCore.Sqlite` ja `Microsoft.EntityFrameworkCore.Design` (Infrastructure), `xunit`, `xunit.runner.visualstudio`, `Microsoft.NET.Test.Sdk` (testiprojektit) ja `Microsoft.AspNetCore.Mvc.Testing` (Api.Tests). Muut paketit vain kysymällä (AGENTS.md).
- Tallennuksen rajapinnat ovat asynkronisia (`Task`, `CancellationToken`), ja metodien nimet päättyvät `Async`. Haut, joita säännöt 8–12 käyttävät, palauttavat vain voimassa olevat varaukset ja tapahtumat. Varauslista (sääntö 18) palauttaa kaikki tilat, myös perutut.

## Yhteiset tyypit

Nämä ovat Domainissa, ja niiden muoto on lukittu, jotta jokainen kerros käyttää samaa:

- **`Result` ja `Result<T>`:** `IsSuccess`, `Value` (vain `Result<T>`) ja `Error` (`ErrorCode`). Epäonnistunut tulos voi kantaa listan estävistä varauksista (`Conflicts`), mutta vain koodille `ReservationsExist`.
- **`ErrorCode`:** enum, jonka nimet ovat PascalCase-muodossa (`StationAlreadyReserved`). API muuntaa nimen JSONiin muotoon `STATION_ALREADY_RESERVED`. Enum sisältää molempien specien sääntö- ja 404-koodit. `VALIDATION_ERROR` ja `UNAUTHENTICATED` ovat vain API:ssa.
- **`Page<T>`:** `Items` (`IReadOnlyList<T>`) ja `TotalCount`. Tallennuksen listametodit palauttavat sen.
- **`IUnitOfWork`:** `ExecuteAsync(Func<CancellationToken, Task<Result>>)` ja `ExecuteAsync<T>(Func<CancellationToken, Task<Result<T>>>)`. Metodi ajaa annetun työn yhdessä kirjoitustransaktiossa. Transaktio vahvistetaan vain, jos tulos onnistui. Muuten mitään ei tallenneta. Kaikki kirjoittavat use caset (varaa, peru varaus, järjestä tapahtuma, peru tapahtuma) käyttävät sitä (ADR 0002).
- **EF Core ja entiteetit:** Domain-entiteeteillä saa olla yksityinen parametriton konstruktori EF Corea varten. Domain ei silti viittaa EF Coreen eikä käytä sen attribuutteja.

## Elinkaari

| Palvelu | Elinkaari | Miksi |
| --- | --- | --- |
| Muistitallennus (testit) | koko prosessin ajan (singleton) | Muistitallennus *on* tila. Jos se luotaisiin joka pyynnölle, varaukset katoaisivat pyyntöjen välissä. |
| `DbContext` ja EF-tallennus | yhden pyynnön ajan (scoped) | Se *avaa yhteyden* tilaan. Yhteys on kallis, eivätkä pyynnöt saa jakaa toistensa muutoksia. |
| `IClock` | koko prosessin ajan (singleton) | Kellossa ei ole pyyntökohtaista tilaa. |
| Use caset | yhden pyynnön ajan (scoped) | Ne käyttävät scoped-tallennusta. |

## Kehitysajan käyttäjätunnistus

Oikea kirjautuminen sähköpostikoodilla tulee myöhemmin omana specinään. Siihen asti API lukee Development-ympäristössä otsakkeet `X-User` (sähköposti) ja `X-Role` (`Student`, `Staff`, `Admin`). Jos otsake puuttuu tai `X-Role` on jokin muu kuin nämä kolme, käyttäjä on kirjautumaton (401 reiteillä, jotka vaativat kirjautumisen). Sähköposti muutetaan pienaakkosiksi ennen käyttöä, jotta "A@edu…" ja "a@edu…" ovat sama varaaja. Muissa ympäristöissä otsakkeet ohitetaan, joten kaikki ovat kirjautumattomia. Application saa käyttäjän ja roolin parametrina eikä tiedä, mistä ne tulivat.

## Ei-tavoitteet

- Ei käyttöliittymää tässä versiossa. Kieli fi/en ja teema kuuluvat myöhempään frontend-speciin.
- Ei oikeaa kirjautumista eikä sähköpostia; tilalla on kehitysajan otsakkeet.
- Ei ilmoituksia.
- Ei toista kampusta, mutta rakenne sallii tallennuksen vaihtamisen.
- Ei pilveä, Dockeria, CI:tä eikä CQRS:ää.
- Käynnistys ei lisää demodataa.

## Valmis

Sanoin, ei skriptinä:

- Toinen varaus samalle pisteelle päällekkäiselle välille hylätään, ja vastaus kertoo syykoodin.
- Kaksi yhtä aikaa lähetettyä varausta samalle pisteelle ja välille: tasan yksi onnistuu, toinen saa 409.
- Tapahtumaa ei voi luoda varausten päälle, ja vastaus listaa estävät varaukset.
- Varausta ei voi perua sen alettua, ei edes henkilökunta.
- Vapaat-näkymä ei koskaan näytä varaajan tietoja.
- Domainin sääntöjen testit eivät käynnistä web-palvelinta eivätkä avaa tietokantaa.
- Testissä kelloa voi siirtää ilman odottamista.
- `Pelihuone.Domain`-projektissa ei ole viittausta EF Coreen.
