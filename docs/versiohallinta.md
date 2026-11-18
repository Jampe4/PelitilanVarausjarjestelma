# Versiohallinta

## Tila ja haarat

Tämä on projektin sovittu dokumentoitu työnkulku. Repositorion etäpalvelun suojauksia tai CI:tä ei ole tämän tiedoston perusteella otettu käyttöön. Tällä hetkellä projektissa on dokumentaatio; build- ja testikomennot tulevat ajettaviksi vasta solutionin toteutuksen jälkeen.

- `main`: tarkistettu julkaisuvalmis kokonaisuus.
- `development`: seuraavan julkaisun integraatiohaara.
- `feature/<numero>-<kuvaus>`: yksi rajattu muutos, esimerkiksi `feature/002-tapahtuman-luonti`. Luodaan development-haarasta. Myös korjaukset ja dokumentaatiotyö kulkevat tätä kautta.

Yhdistämissuunta on feature → development → main. `Main`-nimistä erillistä haaraa ei luoda; nimet ovat kirjainkoon mukaisesti yllä. Mainiin tai developmentiin ei tehdä suoria toteutuscommitteja. Suojausten puuttuessa tämä on työskentelysääntö, ei teknisesti pakotettu esto. Etäpalvelun suojaukset määritellään erikseen, jos repositorio liitetään sellaiseen. Jaettua historiaa ei ylikirjoiteta ilman nimenomaista tarvetta ja lupaa.

## Commitit

Yksi commit kuvaa yhden ymmärrettävän muutoksen. Otsikko on suomeksi: `<tyyppi>: <mitä muuttuu>`. Tyypit ovat `feat`, `fix`, `docs`, `test`, `refactor` ja `chore`. Esimerkki: `docs: täsmennä tapahtuman ristiriitapolitiikka`. Runkoon kirjataan tarvittaessa syy, speksi ja tarkistukset. Salaisuuksia, henkilötietoja, kirjautumiskoodeja, paikallisia tietokantoja tai build-tuloksia ei commitoida.

## Pull request development-haaraan

PR avataan, kun rajattu muutos on tarkistettavissa. Otsikko kuvaa lopputulosta. Kuvauksessa kerrotaan ongelma ja muutos, speksi ja katetut kriteerit, tehdyt tarkistukset sekä avoimet päätökset ja rajoitukset. Keskeneräinen työ merkitään luonnokseksi. Dokumentaatio, sopimus ja toteutus pidetään samassa muutoksessa yhtenäisinä.

Dokumenttimuutoksessa tarkistetaan viitteet, numerointi, JSON-esimerkit ja ristiriidat. Koodimuutoksessa ajetaan arkkitehtuurin mukaiset build-, testi- ja muotoilutarkistukset. Tarkistuksen puuttuminen raportoidaan; sitä ei merkitä läpäistyksi.

AI voi tehdä ensimmäisen katselmoinnin. Epäselvät asiakassäännöt, oikeudet ja julkaisuun vaikuttavat ratkaisut tarvitsevat vastuuhenkilön päätöksen; AI ei hyväksy niitä asiakkaan puolesta. Yhdistäminen edellyttää tehtävän mukaista valtuutusta. Feature-PR yhdistetään squashilla, jotta yksi muutos jää selkeäksi commitiksi.

## Julkaisu main-haaraan

Development → main -PR tehdään vasta, kun julkaisun koko sisältö on katselmoitu ja kyseisen vaiheen tarkistukset on tehty. Yksittäinen feature ei ohita developmentia. Julkaisu-PR nimeää mukana olevat muutokset, testitulokset, avoimet rajaukset ja mahdolliset tietokantamigraatiot. Mainiin yhdistäminen, version taggaus ja julkaiseminen tehdään erikseen valtuutettuna. Pelkkä PR tai tagi ei tarkoita palvelun käyttöönottoa.

## Versiot ja palautus

Julkaisut merkitään tagilla `vMAJOR.MINOR.PATCH`. Ennen ensimmäistä vakaata rajapintaa käytetään 0.x-versioita. PATCH korjaa yhteensopivasti, MINOR lisää yhteensopivasti ja MAJOR rikkoo julkaistun sopimuksen. API:n `/api/v1` on HTTP-sopimuksen pääversio eikä jokaisen sovellusjulkaisun versionumero. Ensimmäinen julkaisutagi valitaan vasta julkaisussa, ei dokumentaatiotyön yhteydessä.

Jos toteutus sisältää EF Core -migraation, sen lähdekoodi kuuluu samaan PR:ään ja migraatio tarkistetaan testitietokannalla. Julkaistua migraatiota ei muuteta huomaamatta; tarvittava korjaus tehdään uutena muutoksena. Pelkkä koodin palautus ei lupaa palauttaa muutettua tuotantodataa. Palautus suunnitellaan muutoksen mukaan ja tehdään valtuutettuna, tavallisesti uutena korjaus-PR:nä samaa haarareittiä pitkin.
