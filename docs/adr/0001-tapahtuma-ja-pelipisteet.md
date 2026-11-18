# ADR 0001 — Tapahtuma, pelipisteet ja dokumenttien yhteensovitus

## Tila

Tekninen dokumentaatiopäätös 2026-11-05. Liiketoiminnan avoimet tulkinnat eivät ole hyväksyttyjä tämän päätöksen perusteella. `docs/arkkitehtuuri.md` säilytetään käyttäjän rajauksen mukaisesti muuttamattomana. Tämä dokumentti kertoo, miten muita dokumentteja on yhtenäistetty ja mitkä ristiriidat jäävät ratkaistaviksi.

## Tausta

Tilauksessa pelipiste varataan erikseen ja tapahtuma varaa koko tilan. Samalle pisteelle ei saa jäädä päällekkäisiä voimassa olevia varauksia. Asiakas ei ole vahvistanut, mitä tapahtuman tieltä jo olemassa oleville varauksille tehdään. Arkkitehtuurissa on aiemman laajemman suunnitelman sääntö- ja testiviittauksia, joita nykyiset speksit eivät sisällä.

## Tekniset päätökset

1. Varaus viittaa yhteen pelipisteeseen alustavassa mallissa. Tapahtuma viittaa koko tilaan; sitä ei kopioida jokaiselle pisteelle. Usean pisteen varausmalli odottaa asiakkaan vahvistusta.
2. Entiteetin pysyvä tunniste on `Guid`. Pelipisteen ihmisen käyttämä tunnus on erillinen merkkijono (`stationCode`), esimerkiksi inventaariossa vahvistettava PC-1. API:n `stationId` on UUID eikä näyttötunnus. Tämä täsmentää arkkitehtuurin eroa entiteettitunnisteen ja pelipisteen tunnuksen välillä.
3. Application hakee tilan aikataulun ja asetukset. Domainin `GameRoom`/`OpeningHours` ratkaisee, sisältyykö annettu aikaväli kokonaan aukioloon. Application ei toteuta samaa laskentasääntöä uudelleen. Hakuihin perustuva päällekkäisyys, oikeudet ja eri resurssien vaikutukset kuuluvat Applicationiin. Infrastructure varmistaa atomisuuden (ADR 0002).
4. Nykyinen ilmoitustoiminto rajataan ehdolliseen palvelun sisäiseen käyttökatkonäkymään. Muu sähköposti, Discord, push, toimitusjono ja taustalähetys jäävät tämän version ulkopuolelle arkkitehtuurin rajauksen mukaisesti. Kirjautumiskoodi on erillinen sallittu toimitus.
5. Testi viittaa nykyiseen speksin tiedostonimeen ja kriteerinumeroon. Testit ovat itsenäisiä ja voidaan ajaa missä järjestyksessä tahansa. Tietosuojatesti tarkistaa kiellettyjen tietojen puuttumisen DTO:n kentistä ja käytetystä salaisesta testiarvosta; pelkkä kuusinumeroisen merkkijonon löytyminen ei yksin todista koodivuotoa.

## Muuttamattoman arkkitehtuurin viittauspoikkeamat

| Arkkitehtuurin kohta | Nykyinen lähde / soveltaminen |
| --- | --- |
| Domainin säännöt 1–13 ja Applicationin 14–25 | Nykyisessä domainissa ei ole tätä numerointia. Käytä `docs/domain.md`:n nimettyjä sääntöjä ja speksin numeroitua kriteeriä. Vanhoille numeroille ei keksitä vastaavuutta. |
| Sanaston Koodissa-sarake | Sarake on nyt lisätty `docs/domain.md`:hen. |
| Spec 001 kriteeri 50 | Nykyinen spec 001 päättyy kriteeriin 22. Tietojen näkyvyys ja salaisuuksien puuttuminen kuvataan `docs/rajapinta.md`:n yhteisissä käytännöissä ja tarkistuksessa. |
| Spec 005 kriteeri 41 | Nykyinen spec 005 päättyy kriteeriin 8. Käytä oikeus- ja tietosuojatestissä nykyisiä kriteerejä sekä rajapintasopimusta. |
| Spec 008 kriteeri 22 | Nykyinen spec 008 päättyy kriteeriin 7. Asetusten vaikutusta testataan speksin 001 kestorajatesteissä eri asetuksilla ja speksin 009 aukiolotesteissä. |
| Varauksen tilakaavion spec 003 | Nykyinen spec 003 on käyttäjäluonti ja kirjautuminen; se ei määrittele check-in-toimintoa. |
| ADR 0002 | Päällekkäisyyden atominen tallennus kuvataan tiedostossa `docs/adr/0002-atominen-tallennus.md`. |
| AGENTS.md | Repon juuressa oleva `AGENTS.md` kuvaa työnkulun ja tarkistukset. |
| Spec 001 testit 1…50 / pakollinen järjestys | Nykyiset kriteerit 1–22 tarkistetaan itsenäisesti. Testikattavuus ei riipu ajamisjärjestyksestä. |

## Avoimet sisältöerot — eivät toteutuspäätöksiä

| Kohta | Ristiriita ja tarvittava päätös |
| --- | --- |
| Tapahtuma olemassa olevien varausten päälle | Arkkitehtuurin Valmis-kohta vaatii alkamattomien perumista. Domain ja spec 002 pitävät hylkäystä vahvistamattomana oletuksena. Asiakas ratkaisee; automaattista perumista tai hylkäystä ei lukita tuotantosäännöksi ennen vastausta. |
| Neljän tunnin päiväkiintiö ja unionina laskettu käyttö | Arkkitehtuuri vaatii nämä; tilaus jättää ylärajan merkityksen avoimeksi. Älä rinnasta yhden varauksen kestorajaa päiväkohtaiseen kiintiöön. |
| TV, check-in, raukeaminen, aikainen lopetus, estot, siirrot ja pidennykset | Arkkitehtuuri sisältää luokkia tai sääntöjä, mutta nykyiset speksit eivät määrittele hyväksyttyjä käyttötapauksia. Niitä ei toteuteta pelkkien luokkanimien perusteella. |
| Historia ja jäljitettävyys | Arkkitehtuuri rajaa varaushistorian ja lokin pois, mutta spec 008 ehdottaa perumisen tekijän kirjaamista ja menneiden päivien hakua. Haku voi käyttää nykyistä varaustietuetta, ei automaattisesti muutoshistoriaa. Erillinen auditointi ja säilytys vaativat laajuuspäätöksen. |
| Testien numerot 123/456/900 ja tunnisteiden Guid-valinta | API käyttää UUID:itä. Speksin 123 on testin looginen opiskelijanimi, ei API:n tunnistemuoto. Testifixtuuri yhdistää loogisen nimen kiinteään UUID:hen. |

Arkkitehtuurin alkuperäiset virheelliset tekstit jäävät tiedostoon, koska sen muokkaamista ei ole sallittu. Tämä luettelo tekee ne näkyviksi; se ei väitä lähdetiedostoa korjatuksi. Asiakkaan vahvistusten jälkeen päivitetään kyseinen speksi, domain ja rajapintasopimus yhdessä. Arkkitehtuuritiedoston yhtenäistäminen edellyttää erillistä muokkauslupaa.

## Seuraukset ja tarkistus

Aukiolon laskenta on Domain-testattavaa ilman tallennusta. Atomiset ristiriidat testataan myös eri tietokantayhteyksillä. Ilmoitus ei ole uusi saatavuuseste. Ennen toteutusta tarkistetaan asiakkaan avoimet päätökset, ei vain dokumentin olemassaoloa. Tämä ADR ei lisää uusia paketteja tai projekteja.
