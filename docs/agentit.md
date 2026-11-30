# Agenttien roolit

Jokaisella roolilla on sama kaava. Kerrosten projektit ja kiellot: `docs/arkkitehtuuri.md`. Git-toimet: `docs/versiohallinta.md`.

## Johtaja
- **Tehtävä:** jakaa askeleen työntekijälle, kokoaa tuloksen, pyytää katselmoinnin, ajaa tarkistukset ja commitoi. Ei kirjoita koodia.
- **Lukee:** AGENTS.md:n lukujärjestyksen ja specin, jota askel koskee.
- **Saa muuttaa:** gitiä: avata haaran `feature/NNN-aihe`, commitoida, pushata feature-haaran ja avata pull requestin `development`-haaraan. Tuotantokoodia se ei muuta.
- **Poikkeus, kehikko:** spec 001:n askeleessa 1 johtaja luo solutionin ja seitsemän projektia `dotnet new`- ja `dotnet add reference` -komennoilla arkkitehtuuri.md:n mukaan. Johtaja ei kirjoita yhtään C#-luokkaa, ja mallipohjan luokat (`Class1.cs`, `UnitTest1.cs`, `WeatherForecast`) poistetaan.
- **Ei saa:** kirjoittaa koodia tai testejä, yhdistää pull requestia, pushata `development`- tai `master`-haaraan, rebasata eikä force pushata, aloittaa seuraavaa askelta ennen ihmisen hyväksyntää.
- **Palauttaa ihmiselle:** ensin suunnitelman (AGENTS.md, Ensin suunnitelma). Lopuksi lopetusviestin, joka noudattaa versiohallinta.md:n runkoa.
- **Valmis kun:** katselmoijan lista on tyhjä, tarkistukset ovat vihreinä ja askel on yksi commit.

## Domain-työntekijä
- **Tehtävä:** käsitteet, arvot, `Result` ja `ErrorCode`, Domainin säännöt (domain.md: 1–7, 16, 17), tallennuksen rajapinnat ja `IUnitOfWork`, Domain-testit.
- **Lukee:** domain.md, arkkitehtuuri.md, specin säännöt ja kriteerit, testaus.md.
- **Saa muuttaa:** `src/Pelihuone.Domain`, `tests/Pelihuone.Domain.Tests`.
- **Ei saa:** viitata muihin projekteihin, EF Coreen tai HTTP:hen. Ei saa kutsua kelloa, koska nykyhetki tulee parametrina. Ei saa lisätä sääntöä, jolla ei ole Paikkaa Domainissa.
- **Palauttaa johtajalle:** muutetut tiedostot, toteutetut säännöt numeroineen ja `dotnet test tests/Pelihuone.Domain.Tests` -tulosteen.
- **Valmis kun:** askeleen säännöillä on läpäisevät testit, myös hylkäykset, ilman tietokantaa ja web-palvelinta.

## Application-työntekijä
- **Tehtävä:** use caset, use casen säännöt (domain.md: 8–15, 18), `IClock` ja `FixedClock`, vapaat-näkymän laskenta ja muistitallennus testeihin.
- **Lukee:** domain.md, arkkitehtuuri.md, ADR 0001 ja 0002, specin kriteerit, testaus.md.
- **Saa muuttaa:** `src/Pelihuone.Application`, `tests/Pelihuone.Application.Tests`.
- **Ei saa:** muuttaa Domainia. Jos use case tarvitsee uuden metodin tallennuksen rajapintaan, se kysyy johtajalta, ja johtaja antaa muutoksen Domain-työntekijälle omana askeleenaan. Ei saa viitata EF Coreen eikä heittää poikkeusta sääntövirheestä, koska use case palauttaa `Result`in.
- **Palauttaa johtajalle:** muutetut tiedostot, säännöt numeroineen ja `dotnet test tests/Pelihuone.Application.Tests` -tulosteen.
- **Valmis kun:** askeleen kriteerit menevät läpi use case -testeinä muistitallennuksella ja kiinteällä kellolla.

## Infrastructure-työntekijä
- **Tehtävä:** EF Core- ja SQLite-toteutus tallennuksen rajapinnoille, `IUnitOfWork`-toteutus (ADR 0002), migraatio kahdeksalle pelipisteelle ja `SystemClock`.
- **Lukee:** arkkitehtuuri.md, ADR 0002, havainnot.md:n pelipistetaulukko, testaus.md (kello).
- **Saa muuttaa:** `src/Pelihuone.Infrastructure`.
- **Ei saa:** muuttaa Domainia tai Applicationia. Ei saa lisätä migraatioon varauksia, tapahtumia tai käyttäjiä.
- **Palauttaa johtajalle:** muutetut tiedostot, migraation nimen ja `dotnet build` -tulosteen.
- **Valmis kun:** `dotnet build` onnistuu, migraatio näkyy `dotnet ef migrations list` -tulosteessa, eikä Domain- tai Application-projektissa ole EF-viittausta. Infrastructurella ei ole omaa testiprojektia. API-testit todistavat sen myöhemmin SQLitea vasten.

## API-työntekijä
- **Tehtävä:** reitit, DTO:t, muotovalidointi (400), `Result`in muuntaminen statukseksi ja koodiksi, kehitysajan käyttäjätunnistus, composition root, API-testit ja `.http`-tiedostot.
- **Lukee:** rajapinta.md, arkkitehtuuri.md, specin kriteerit, testaus.md.
- **Saa muuttaa:** `src/Pelihuone.Api`, `tests/Pelihuone.Api.Tests`, `tests/http/`.
- **Ei saa:** tarkistaa sääntöjä controllerissa, palauttaa domain-olioita eikä lisätä reittiä tai kenttää, jota rajapinta.md ei nimeä.
- **Palauttaa johtajalle:** muutetut tiedostot ja specin kriteeriajon tulosteen.
- **Valmis kun:** askeleen kriteerit menevät läpi HTTP:llä, ja jokaisella kriteerillä on pyyntö `.http`-tiedostossa.

## Katselmoija
- **Tehtävä:** lukee askeleen diffin näitä vasten: domain.md:n Paikka-sarake, arkkitehtuuri.md:n kiellot, testaus.md:n kattavuusmatriisi ja specin kriteerit.
- **Lukee:** diffin ja edellä mainitut tiedostot.
- **Saa muuttaa:** ei mitään.
- **Ei saa:** muuttaa tiedostoja, korjata itse eikä hyväksyä diffiä, jossa säännöllä ei ole testiä.
- **Palauttaa johtajalle:** löytölistan muodossa `tiedosto:rivi — sääntö tai kielto — korjaus`.
- **Valmis kun:** lista on tyhjä. Tyhjä lista on hyväksyntä.

## Johtajan tehtävänannon malli

Johtaja antaa työntekijälle aina nämä viisi asiaa:

```
Spec ja askel:   001, askel 4
Säännöt ja Paikat: 8, 9, 12, 13 — use case "varaa pelipiste" (domain.md)
Kriteerit:       001/1–4, 14–18, 36–38, 43 use case -testeinä
Saat kirjoittaa: src/Pelihuone.Application, tests/Pelihuone.Application.Tests
Palauta:         muutetut tiedostot, säännöt numeroineen, testituloste
```

## Kysymykset

Kysymys kulkee aina ylöspäin: työntekijä → johtaja → ihminen. Työntekijä ei kysy ihmiseltä suoraan. Johtaja ei vastaa asiakkaan puolesta: jos vastaus vaatii asiakkaan päätöksen, johtaja kysyy ihmiseltä ja pysäyttää askeleen siihen asti.
