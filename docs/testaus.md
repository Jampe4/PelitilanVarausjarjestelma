# Testaus — pelitilan varausjärjestelmä

`docs/arkkitehtuuri.md` kertoo, mitkä testiprojektit on olemassa. Specit kertovat, mitkä kriteerit todistavat minkäkin säännön. Tämä tiedosto kertoo loput:
- millä aineistolla testit ajetaan
- miten kello asetetaan käynnissä olevaan ohjelmaan
- miten ihminen ajaa hyväksymiskriteerit
- mikä sääntö testataan missä
- kuka ajaa mitäkin ja milloin

Testikehys on xUnit.

## Testiaineisto

Kaikilla tasoilla ja molemmissa specissä on **yksi** testiaineisto. Specin Given-osa kuvaa vain sen, mikä tästä poikkeaa.

| Mitä | Arvo |
| --- | --- |
| Kiinteä nyt | **torstai 2026-12-03T10:00:00+02:00**, ellei kriteeri toisin sano |
| Pelipisteet | PC-1, PC-2, PC-3, PC-4, PC-5, PC-6 (`Computer`), PS5, SWITCH (`Console`). Kaikki käytössä. |
| Aukioloaika | joka päivä 08.00–20.00 |
| Opiskelija A | `opiskelija.a@edu.xamk.fi`, `Student` |
| Opiskelija B | `opiskelija.b@edu.xamk.fi`, `Student` |
| Henkilökunta H | `henkilokunta.h@xamk.fi`, `Staff` |
| Admin M | `admin.m@xamk.fi`, `Admin` |
| Data ennen kriteeriä | ei varauksia eikä tapahtumia |

Aineisto syntyy kullakin tasolla samasta kuvauksesta:
- **Domain-testit:** oliot luodaan tehdasmetodeilla, ja nyt-hetki annetaan parametrina.
- **Use case -testit:** apuri `TestData.Default()` (Application.Tests) täyttää muistitallennuksen pelipisteillä ja asettaa kiinteän kellon `FixedClock` (Application-projektissa).
- **API-testit ja ihmisen käsiajo:** pelipisteet tulevat migraatiosta. Varaukset ja tapahtumat luodaan omilla reiteillään (`POST api/v1/reservations`, `POST api/v1/events`), ei tietokantaseedillä, koska käynnistys ei lisää demodataa. API-testit käyttävät muistissa olevaa SQLite-yhteyttä (`WebApplicationFactory`).
- **Poikkeus:** pelipisteen pois käytöstä -tila (kriteerit 001/17 ja 001/31) asetetaan API-testissä suoraan testitietokantaan, koska pelipisteiden hallinnalle ei ole reittiä tässä versiossa. Käsiajossa nämä kriteerit ohitetaan.

## Kiinteä kello käynnissä olevassa ohjelmassa

Domain ja Application eivät kutsu järjestelmän kelloa (arkkitehtuuri.md, kielto 4). Ne saavat nykyhetken `IClock`-rajapinnasta. `FixedClock` on Application-projektissa, eikä sillä ole riippuvuuksia. Testi voi siirtää sitä.

Käynnissä olevassa ohjelmassa kello asetetaan kehitysympäristön asetuksella `Clock:FixedNow` tiedostossa `appsettings.Development.json`, ISO 8601 -muodossa offsetin kanssa. Kun asetus on annettu ja ympäristö on Development, API rekisteröi `IClock`-toteutukseksi `FixedClock`in. Muuten toteutus on Infrastructuren `SystemClock`. Muissa ympäristöissä asetus ohitetaan, ja käynnistys kirjaa lokiin varoituksen. Kellon siirtäminen tarkoittaa uutta arvoa ja ohjelman uudelleenkäynnistystä.

Käyttäjä asetetaan käsiajossa otsakkeilla `X-User` ja `X-Role` (arkkitehtuuri.md, Kehitysajan käyttäjätunnistus).

## Hyväksymiskriteerien ajo

Jokainen kriteeri on yksi testi. `Pelihuone.Api.Tests`-projektissa on yksi testiluokka per spec ja yksi testi per kriteeri. Testin nimessä on kriteerin numero, ja nimi on englanniksi, esimerkiksi `Spec001_K02_StationAlreadyReserved` tai `Spec001_K06a_OpeningHoursStartIncluded`.

```
dotnet test tests/Pelihuone.Api.Tests --filter "FullyQualifiedName~Spec001"
→  Passed! - Failed: 0, Passed: 65, Skipped: 0, Total: 65   (64 kriteeriä; 6 on kaksi testiä, 6a ja 6b)

dotnet test tests/Pelihuone.Api.Tests --filter "FullyQualifiedName~Spec002"
→  Passed! - Failed: 0, Passed: 30, Skipped: 0, Total: 30

dotnet test tests/Pelihuone.Api.Tests --filter "FullyQualifiedName~Adr0002"
→  Passed! - Failed: 0, Passed: 1, Skipped: 0, Total: 1
```

Nämä ovat **lopputilan** luvut, kun molemmat specit on toteutettu. Spec 001:n aikana (askel 7) oikea tulos on `Passed: 62, Skipped: 3`, koska kolme kriteeriä odottaa tapahtumareittiä (alla).

Ihmisen käsiajo käyttää samoja pyyntöjä tiedostoista `tests/http/001-varaa-pelipiste.http` ja `tests/http/002-jarjesta-tapahtuma.http`. Jokainen pyyntö vastaa yhtä kriteeriä, ja sen kommentissa on kriteerin numero ja odotettu tulos, esimerkiksi `# K2 → 409 STATION_ALREADY_RESERVED`. Pyynnöt on ryhmitelty kellon arvon mukaan, ja jokaisen ryhmän alussa on rivi `# Clock:FixedNow = …`.

**Ajojärjestys:** ensin spec 001, sitten spec 002, koska tapahtuman järjestäminen tarvitsee varaukset (002/2–4) ja niiden perumisen (002/3). Kriteerit 001/4, 001/29 ja 001/38 tarvitsevat tapahtumareitin. Ne merkitään ohitetuiksi (`Skip` ja syy "odottaa spec 002"), kunnes spec 002 on toteutettu. Spec 001:n aikana sääntö 9 todistetaan use case -testillä.

**Tulos** kirjataan pull requestin kuvaukseen: spec, kriteerit, käytetyt kellon arvot ja `dotnet test` -yhteenvetorivi.

## Kattavuusmatriisi

Säännöt ovat `docs/domain.md`:n Invariantit-taulukosta. Tämä on katselmoijan tarkistuslista. Jos askeleen säännöllä ei ole tässä riviä, on pysähtymisen paikka.

| Sääntö | Paikka (taso) | Spec: kriteerit | Hylkäys |
| --- | --- | --- | --- |
| 1 Aikaväli oikein päin | Aikaväli (Domain) | 001: 8, 58 · 002: 10 | on (001/8, 58, 002/10) |
| 2 15 min tarkkuus | Aikaväli (Domain) | 001: 7, 32, 43, 57 · 002: 9, 29 | on: alku (001/7, 002/9), loppu (001/32, 002/29), sekunnit (001/57) |
| 3 Aukioloaika | Aukioloaika (Domain) | 001: 5, 6a, 6b, 33 · 002: 8, 12, 21 | on: loppu (001/5, 002/8), alku (001/33, 002/21); reunat 001/6a, 6b, 002/12 |
| 4 Kesto 30 min–4 h | Varaus (Domain) | 001: 9, 10, 34, 35 · 002: 12 (ei koske tapahtumaa) | on (001/9, 001/10); reunat 001/34, 35 |
| 5 Ei menneisyyteen, enintään 60 kalenteripäivää | Varaus (Domain) | 001: 11, 12, 13, 59 | on (001/11, 001/13); reunat 001/12, 59 (alku = nyt) |
| 6 Peruminen vain ennen alkua | Varaus (Domain) | 001: 21, 22, 24, 49, 50, 62 | on: varaaja (001/22, 49), henkilökunta (24), admin (62); reuna 001/50 |
| 7 Ei uudelleenperumista | Varaus (Domain) | 001: 26 | on (001/26) |
| 8 Sama piste ei kahdelle | use case (Application) | 001: 1, 2, 3, 27, 37 · `Adr0002_ConcurrentReservations_OnlyOneSucceeds` | on (001/2, 37, rinnakkaistesti) |
| 9 Ei varausta tapahtuman aikana | use case (Application) | 001: 4, 38 · 002: 15 | on (001/4; HTTP-tasolla vasta spec 002:n jälkeen) |
| 10 Tapahtuma ei varausten päälle | use case (Application) | 002: 2, 3, 4 | on (002/2) |
| 11 Tapahtumat eivät päällekkäin | use case (Application) | 002: 5, 18, 19 | on (002/5) |
| 12 4 h / varaaja / päivä | use case (Application) | 001: 14, 15, 16, 18, 36, 44, 60, 61 | on (001/15, 18, 44, 61); yhdiste 001/14, 60, 61 |
| 13 Pois käytöstä olevaa ei varata | use case (Application) | 001: 17 | on (001/17; API-testissä, käsiajossa ohitetaan) |
| 14 Kuka saa perua varauksen | use case (Application) | 001: 21, 23, 25, 45, 48 | on (001/25, 48) |
| 15 Vain henkilökunta ja admin tapahtumiin | use case (Application) | 002: 1, 6, 7, 15, 17, 23, 24 | on (002/6, 17, 23) |
| 16 Tapahtuman peruminen, ei uudelleen | Tapahtuma (Domain) | 002: 15, 16, 30 | on (002/16); kesken 002/15, päättynyt 002/30 |
| 17 Tapahtuma ei menneisyyteen | Tapahtuma (Domain) | 002: 11, 13, 20 | on (002/11, 20) |
| 18 Opiskelija näkee vain omat varauksensa | use case (Application) | 001: 51, 52, 63, 64 | rajaus (001/51: B:n varaus ei näy A:lle); henkilökunta 52, admin 63, perutut näkyvät 64 |
| Vapaat-näkymä lasketaan | use case (Application) | 001: 1, 21, 28–31, 56 · 002: 1 | — (31: pois käytöstä oleva piste) |
| Varaajan tiedot eivät vuoda | API | 001: 28 | — |
| Aika muunnetaan Suomen aikaan | Aikaväli (Domain) | 001: 42 | — |
| Tarkistusjärjestys | API + use case | 001: 43, 48, 49 · 002: 23 | — |
| Kirjautuminen ja rooli | API | 001: 20, 40, 44, 46, 55 · 002: 22, 26 | on (401) |
| Muotovirhe ja paginaatio | API | 001: 41, 53, 54 · 002: 14, 27, 28 | on (400) |
| Ei löydy | API | 001: 19, 39, 47 · 002: 25 | on (404) |

## Milloin ja kuka

| Milloin | Kuka | Mitä ajetaan | Tulos menee |
| --- | --- | --- | --- |
| Askeleen aikana | työntekijä | oman kerroksen testiprojekti | paluuviestiin johtajalle |
| Ennen committia | katselmoija | diff kattavuusmatriisia, domain.md:n Paikka-saraketta ja arkkitehtuuri.md:n kieltoja vasten | löytölistaan johtajalle |
| Ennen committia | johtaja | `dotnet build`, `dotnet test` koko solutionille, `dotnet format --verify-no-changes` | commit-viestin runkoon |
| Ennen pull requestin yhdistämistä | ihminen | specin kriteerit suodattimella ja `.http`-tiedostolla kello asetettuna | pull requestin kuvaukseen |
| Ennen `master`-yhdistämistä | ihminen | `arkkitehtuuri.md`:n Valmis-lauseet rivi riviltä | pull requestin kuvaukseen |

## Mitä ei testata

- Suorituskykyä tai kuormaa. Poikkeus on ADR 0002:n rinnakkaistesti, jossa on kaksi samanaikaista pyyntöä.
- Oikeaa kirjautumista tai sähköpostia, koska niitä ei ole tässä versiossa.
- Käyttöliittymää tai selainta, koska niitä ei ole.
- Kesäajan vaihtumista. Vaihto tapahtuu yöllä, aukioloajan 8–20 ulkopuolella.
- Oletuksiin perustuvat säännöt (*(oletus)* domain.md:ssä) testataan oletuksen mukaan. Jos asiakas vahvistaa toisin, sääntö, kriteeri ja tämä matriisi muutetaan samassa askeleessa.
