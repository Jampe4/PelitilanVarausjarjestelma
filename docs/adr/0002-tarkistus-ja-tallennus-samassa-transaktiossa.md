# ADR 0002 — Tarkistus ja tallennus samassa transaktiossa

Tila: hyväksytty

## Tilanne

Säännöt 8–13 ovat use casessa: ensin haetaan olemassa olevat varaukset ja tapahtumat, sitten tarkistetaan ja lopuksi tallennetaan. Jos kaksi pyyntöä tulee yhtä aikaa, molemmat voivat hakea ennen kuin kumpikaan tallentaa. Silloin molemmat näkevät pisteen vapaana, ja kone on taas "luvattu kahdelle" (nykyisen tavan ongelma 1).

## Vaihtoehdot

1. **Haku, tarkistus ja tallennus yhdessä kirjoitustransaktiossa.** SQLite päästää kerrallaan vain yhden kirjoittajan, joten toinen pyyntö odottaa ja näkee ensimmäisen varauksen.
2. **Tietokannan uniikkirajoite.** Ei toimi, koska päällekkäisyys on aikavälien leikkaus eikä yhtäsuuruus, eikä kiintiötä (sääntö 12) voi ilmaista rajoitteena.
3. **Ei käsitellä.** Käyttäjiä on vähän, mutta juuri tämä virhe on syy, miksi järjestelmä tilattiin.

## Päätös

Vaihtoehto 1. Use case ajaa haun, tarkistuksen ja tallennuksen yhtenä työnä metodilla `IUnitOfWork.ExecuteAsync` (arkkitehtuuri.md, Yhteiset tyypit). Transaktio vahvistetaan vain, jos tulos onnistui. SQLitessa transaktio aloitetaan heti kirjoituslukolla (`BEGIN IMMEDIATE`), jotta kaksi transaktiota ei voi lukea samaa tilaa ennen kirjoitusta.

## Seuraukset

- Sama koskee **kaikkia kirjoittavia use caseja**: varaamista (säännöt 8, 9, 12, 13), varauksen perumista (6, 7, 14), tapahtuman järjestämistä (10, 11, 15) ja tapahtuman perumista (15, 16). Esimerkiksi kaksi samanaikaista perumista: toinen saa `RESERVATION_ALREADY_CANCELLED`.
- Työnjako: Domain *määrittelee* rajapinnan `IUnitOfWork` muiden tallennuksen rajapintojen rinnalla ("mitä tarvitaan, ei miten"). Application *käyttää* sitä, ja Infrastructure *toteuttaa* sen. Domainin entiteetit ja säännöt eivät käytä sitä, ja EF Core ja SQLite pysyvät Infrastructuressa.
- Kirjoitukset jonoutuvat. Tämän kokoisessa tilassa (8 pistettä) tämä ei ole ongelma.
- Jos tallennus vaihtuu toiselle kampukselle esimerkiksi palvelintietokantaan, Infrastructuren pitää tarjota sama takuu, esimerkiksi serializable-transaktio. Säännöt eivät muutu.
- Testataan API-testillä `Adr0002_ConcurrentReservations_OnlyOneSucceeds`, joka lähettää kaksi varausta samanaikaisesti: tasan yksi onnistuu.
