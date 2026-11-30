# Versiohallinta

## Tila ja haarat

Tämä on projektin sovittu työnkulku. GitHubissa `master` ja `development` ovat suojattuja haaroja: niihin ei pushata suoraan, vaan muutos tulee vain pull requestilla, eikä force push ole sallittu. Tapa on sama kuin RepoJaSeeder-tehtävässä.

- `master`: julkaistu, tarkistettu kokonaisuus.
- `development`: seuraavan julkaisun työhaara.
- `feature/<NNN>-<aihe>`: yksi rajattu muutos, jonka numero on specin numero, esimerkiksi `feature/001-varaa-pelipiste`. Haara luodaan developmentista. Myös korjaukset ja dokumentaatiotyö kulkevat tätä kautta.

Yhdistämissuunta on feature → development → master. Masteriin tai developmentiin ei tehdä suoria committeja. Jaettua historiaa ei ylikirjoiteta: ei rebasea eikä force pushia.

| Haara | Tarkoitus | Kuka luo | Kuka yhdistää |
| --- | --- | --- | --- |
| master | julkaistu kokonaisuus; alussa vain kuvaus (docs, specs, AGENTS.md) | ihminen repon alustuksessa | ihminen, development → master -PR:llä |
| development | työhaara, johon valmiit featuret kootaan | ihminen repon alustuksessa | ihminen, feature → development -PR:llä |
| feature/NNN-aihe | yksi spec tai korjaus | johtaja-agentti | ihminen (PR:llä) |

## Repon alustus

Ihminen tekee nämä kerran ennen koeajoa:

1. `docs/tarkistus.md` kopioidaan talteen repon ulkopuolelle ja poistetaan seurannasta (`git rm --cached docs/tarkistus.md`), koska se on jo aiemmassa commitissa eikä `.gitignore` yksin riitä.
2. Päähaaran nimi on `master` (`git branch -m main master`, ja GitHubin oletushaaraksi asetetaan `master`).
3. Ensimmäisessä commitissa masterilla on vain kuvaus: `AGENTS.md`, `docs/`, `specs/`, `.gitignore`, `.editorconfig` ja `global.json`. Koodia ei ole. Työpuussa ei saa olla commitoimattomia muutoksia, kun koeajo alkaa.
4. Koneelle on asennettu .NET 8 SDK (`dotnet --list-sdks` näyttää `8.0.x`).
5. `development` luodaan masterista ja pushataan.
6. GitHubissa otetaan suojaukset käyttöön masterille ja developmentille: pull request pakollinen, ei force pushia, ei poistoa.
7. Johtaja-agentti avaa haaran `feature/001-varaa-pelipiste` developmentista koeajon alussa. Jos jokin kohdista 1–6 puuttuu, agentti pysähtyy ja kysyy.

## Spec ennen koodia

Kuvaus commitoidaan ennen muutosta. Jos askel paljastaa, että sääntö tai kriteeri muuttuu, järjestys on: `domain.md` → spec → koodi, ja jokainen on oma committinsa. Koodicommit ei koskaan muuta kuvausta samalla.

## Askeleen työnkulku

1. Johtaja esittää suunnitelman, ja ihminen hyväksyy sen (AGENTS.md).
2. Johtaja avaa feature-haaran, jos sitä ei vielä ole.
3. Työntekijä tekee askeleen omaan kerrokseensa ja palauttaa tuloksen johtajalle.
4. Katselmoija lukee diffin ja palauttaa löytölistan. Jos lista ei ole tyhjä, työntekijä korjaa ja kierros toistuu.
5. Johtaja ajaa tarkistukset (AGENTS.md, Tarkistuskomennot), ja niiden pitää olla vihreinä.
6. Johtaja commitoi.

**Yksi askel = yksi commit.** Seuraava askel alkaa vasta tämän jälkeen.

## Commitit

Yksi commit kuvaa yhden ymmärrettävän muutoksen eli yhden askeleen. Otsikko on suomeksi muodossa `<tyyppi>: <mitä muuttuu asiakkaan sanoin>`. Tyypit ovat `feat`, `fix`, `docs`, `test`, `refactor` ja `chore`.

Runkoon kirjataan:
- spec ja askel
- säännöt numeroineen
- ajetut kriteerit
- testien tulosteen yhteenvetorivi
- katselmoijan tulos

Salaisuuksia, henkilötietoja, kirjautumiskoodeja, paikallisia tietokantoja tai build-tuloksia ei commitoida.

Esimerkki:

```
feat: opiskelija voi varata pelipisteen, eikä samaa pistettä saa kahdelle

Spec 001, askel 4: use case "varaa pelipiste".
Säännöt 8, 9, 12, 13 (use case, domain.md).
Kriteerit 001/1–4, 001/14–18, 001/36–38 ja 001/43 use case -testeinä.

dotnet test: Passed! - Failed: 0, Passed: 27, Skipped: 0, Total: 27
Katselmoija: löytölista tyhjä.
```

## Pull request development-haaraan

Johtaja-agentti avaa PR:n, kun specin kaikki askeleet on commitoitu. Base on `development` ja head on feature-haara. Otsikko kuvaa lopputulosta.

Kuvauksessa kerrotaan:
- spec ja katetut kriteerit
- kellon arvot ja `dotnet test` -rivi (testaus.md)
- ajamatta jääneet kriteerit syineen
- avoimet päätökset

Keskeneräinen työ merkitään luonnokseksi. Puuttuvaa tarkistusta ei merkitä läpäistyksi, vaan se raportoidaan kuvauksessa.

**Agentti avaa, IHMINEN YHDISTÄÄ.** Ihminen lukee diffin specin ja domain.md:n Paikka-sarakkeen rinnalla ja yhdistää **merge-commitilla** (`gh pr merge --merge`). Squashia ei käytetä, jotta askelcommitit jäävät historiaan erillisinä ja jokaisen askeleen diffin näkee myöhemmin. Ei rebasea, ei force pushia. Jos diffissä on vikaa, korjaus tehdään haaraan uutena committina, ja se päivittää saman PR:n.

## Mitä ei repoon

`.gitignore` vartioi tätä listaa:
- build-tulokset: `bin/`, `obj/`, `TestResults/`
- paikalliset tietokannat: `*.db`, `*.db-shm`, `*.db-wal`
- paikalliset asetukset ja salaisuudet: `appsettings.*.local.json`, `.env`, `*.pfx`, user secrets
- editorien tiedostot: `.vs/`, `.idea/`, `*.user`
- `docs/tarkistus.md`, joka on opiskelijan oma kopio
- kirjautumiskoodit ja oikeat sähköpostiosoitteet. Testiaineiston osoitteet (testaus.md) ovat keksittyjä.

**Jos salaisuus pääsi silti repoon:** agentti pysähtyy ja kertoo johtajalle, ja johtaja kertoo ihmiselle. Salaisuus vaihdetaan tai mitätöidään heti, koska historiasta sitä ei saa luotettavasti pois. Historian siivouksesta päättää ihminen; agentti ei tee force pushia.

## Agentin lopetusviesti

Johtaja päättää jokaisen askeleen ja jokaisen session tähän runkoon:

1. Haara
2. Commitit (hash ja otsikko)
3. Ajettujen tarkistusten tuloste (build, test, format, specin kriteerit)
4. Ajamatta jääneet kriteerit ja syy
5. Avoimet kysymykset ihmiselle

Lopetusviesti ei ole koskaan pelkkä "valmis".

## Julkaisu master-haaraan

Development → master -PR tehdään vasta, kun spec on kokonaan yhdistetty developmentiin ja ihminen on lukenut arkkitehtuuri.md:n Valmis-lauseet rivi riviltä (testaus.md, Milloin ja kuka). Yksittäinen feature ei ohita developmentia. Ihminen avaa ja yhdistää julkaisu-PR:n merge-commitilla.

## Migraatiot

EF Core -migraatio kuuluu samaan askeleeseen ja samaan PR:ään kuin muutos, joka sitä tarvitsee. Yhdistettyä migraatiota ei muuteta, vaan korjaus tehdään uutena migraationa. Ensimmäinen migraatio luo vain kahdeksan pelipistettä (arkkitehtuuri.md, kielto 12).
