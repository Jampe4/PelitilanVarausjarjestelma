# Spec 009 — Aukioloaikojen hallinta

## Tarina

Tilan hallinnoijana haluan ylläpitää säännöllisiä aukioloaikoja ja päiväpoikkeuksia, jotta varaaminen ja saatavuus vastaavat todellisia käyttöaikoja.

## Tila ja avoimet päätökset

Asiakkaan ilmoittamat kellonajat ovat 08.00–20.00. Viikonpäivät, poikkeukset, aikavyöhyke ja hallintaoikeus ovat avoimia. Viikkoaikataulu, korvaava päiväpoikkeus ja voimaantulon hallinta ovat tämän speksin ehdotuksia. Useista päiväjaksoista, yön ylityksestä, kesäajasta sekä muutoksen vaikutuksesta olemassa oleviin varauksiin ja tapahtumiin on päätettävä. Alla varauksen sulkeva muutos hylätään alustavasti; automaattista perumista ei oleteta.

## Käsitteet ja riippuvuudet

Ehdotettu Aukioloaikataulu kuuluu tilalle: aikavyöhyke, voimassaolo ja viikonpäivien välit. Poikkeuspäivä korvaa ehdotuksessa päivän tavalliset aukiolot kokonaan; tyhjä lista tarkoittaa suljettua päivää. Käsitteet lisätään vahvistuksen jälkeen `docs/domain.md`:hen. Speksi 001 käyttää aikataulua. Tapahtuman suhde aukioloon ratkaistaan speksissä 002, oikeudet speksissä 005 ja käyttökatkoilmoitukset speksissä 006.

## Tekemiset

| Tekeminen | Onnistuu kun | Epäonnistuu kun |
| --- | --- | --- |
| Katso päivän aukiolo | Tila ja päivä ovat kelvollisia. | Tuntematon tila tai virheellinen päivä. |
| Muuta viikkoaikataulua — ehdotus | Oikeus, kelvolliset välit ja hyväksytty voimaantulo. | Ristiriita tai puuttuva oikeus. |
| Aseta tai poista poikkeus — ehdotus | Oikeus ja vaikutustarkistus sallivat muutoksen. | Muutos sulkisi voimassa olevan varauksen hylkäyspolitiikalla. |

## Säännöt ja paikka

Mallin yksityiskohdat ovat ehdotuksia vahvistettavaksi.

1. Päivä ratkaistaan tilan aikavyöhykkeessä. Epäselvän tai puuttuvan kesäaikakellonajan käsittely määritellään ennen tällaisten aikojen hyväksymistä. — Domain/Application.
2. Aukiolot ovat [alku, loppu), loppu on alkua myöhemmin eivätkä saman päivän jaksot ole päällekkäisiä. Yön ylitys tarvitsee mallinnuspäätöksen. — Domain.
3. Alustavasti päiväpoikkeus korvaa viikkoaikataulun kokonaan. Poistaminen palauttaa tavallisen aikataulun vasta vaikutustarkistuksen jälkeen. — Domain/Application.
4. Varauksen on oltava kokonaan avoimella ajalla eikä se saa ylittää suljettua taukoa. Pelitilan/Aukioloajan Domain-laskenta tarkistaa sisältymisen; Application hakee aikataulun ja soveltaa tulosta. — Domain ja Application; speksi 001 ja ADR 0001.
5. Aukiolo ei ohita tapahtumia, varauksia tai pisteen käyttötilaa. — Application.
6. Alustavasti muutos hylätään, jos voimassa oleva nykyinen tai tuleva varaus jäisi osin suljetulle ajalle. Päättyneitä ja peruttuja ei muuteta. — Application; ehdollinen politiikka.
7. Vaikutustarkistus ja tallennus ovat atomisia uuden varauksen luonnin kanssa. Samanaikaiset aikataulumuutokset eivät ylikirjoita toisiaan huomaamatta. — Application/Infrastructure.
8. Puuttuvan aikataulun merkitys vahvistetaan; tässä ehdotuksessa puuttuva päivä on suljettu eikä oletuksena 08.00–20.00. — Application.
9. Voimaantulo ja historian säilytys vahvistetaan. Muutos ei huomaamatta muuta menneiden varausten alkuperäisiä käyttöehtoja. — Application/Infrastructure.

## Hyväksymiskriteerit

Testit ovat itsenäisiä ja käyttävät hallittavaa kelloa. P:n testiaikavyöhyke on Europe/Helsinki, päivä tiistai 2026-02-10 ja tavallinen aukiolo 09.00–21.00. Nämä eivät ole tuotannon oletuksia. Ehdotetun mallin testit ovat ehdollisia sen hyväksymiselle.

**1. Tavallinen aukiolo**

Given: Tiistain aikataulu on 09.00–21.00 eikä poikkeusta ole. When: Päivän aukiolo haetaan. Then: Palautuu 09.00–21.00. Varaukset 09.00–10.00 ja 20.00–21.00 mahtuvat aukioloon.

**2. Suljettu päivä**

Given: Päivälle asetetaan tyhjä poikkeus eikä ristiriitoja ole. When: Saatavuus haetaan ja varaamista yritetään. Then: Vapaita aikoja ei ole ja varaus estetään.

**3. Korvaava poikkeus ja poistaminen**

Given: Tavallinen aukiolo on 09.00–21.00 ja poikkeus 12.00–16.00. When: Päivä haetaan ja poikkeus poistetaan eri vaiheissa. Then: Ensin palautuu vain 12.00–16.00 ja poiston jälkeen 09.00–21.00, jos vaikutustarkistus sallii poiston.

**4. Virheelliset ja erilliset välit**

Given: Loppu ennen alkua, nollakesto tai päällekkäiset jaksot, eri testeissä. When: Aikataulu tallennetaan. Then: Se hylätään. Jos useat jaksot hyväksytään, välit 09.00–12.00 ja 13.00–17.00 jättävät tauon, jonka yli ei saa varata.

**5. Olemassa oleva varaus — ehdollinen**

Given: Voimassa oleva varaus on 18.00–19.00. When: Päivä suljetaan 17.00 alkaen. Then: Hylkäyspolitiikalla muutos estetään ja alkuperäiset tiedot säilyvät. Peruttu varaus ei estä samaa muutosta erillisessä testissä.

**6. Kilpailutilanne — ehdollinen**

Given: 18.00–19.00 on vapaa. When: Uusi varaus ja saman ajan sulkeva muutos tallennetaan samanaikaisesti eri yhteyksillä. Then: Hylkäyspolitiikalla vain toinen onnistuu eikä suljetulle ajalle jää onnistunutta uutta varausta.

**7. Oikeus ja versio**

Given: Puuttuva oikeus tai vanhentunut aikatauluversio, eri testeissä. When: Muutos tallennetaan. Then: Muutos estetään eikä uudempia tietoja ylikirjoiteta.

**8. Paikallinen päivä ja puuttuva aikataulu**

Given: Hetki on 2026-02-09T22:30:00Z eli testitilan tiistai 00.30. When: Tänään-näkymän päivä ratkaistaan. Then: Käytetään päivää 2026-02-10. Kokonaan puuttuva aikataulu tulkitaan ehdotuksen mukaan suljetuksi.

## Ei-tavoitteet

Ei automaattista pyhäpäiväkalenteria, kalenteri-integraatiota, pistekohtaista huoltoa, automaattisia peruutuksia eikä tapahtuman aukiolopoikkeusten arvaamista.

## Tehtävät ja tarkistukset

1. Hyväksytä aikataulumalli, aikavyöhyke, voimaantulo, historia ja ristiriitapolitiikka. Valmis kun kesäaika ja yön ylitys on määritelty tai rajattu pois.
2. Toteuta arvo-oliot ja päivän aikojen laskenta. Valmis kun kriteerien 1–4 ja 8 laskentasäännöt toimivat ilman tietokantaa.
3. Toteuta oikeus- ja vaikutustarkistukset. Valmis kun kriteerit 5 ja 7 sekä speksin 001 aukiolotarkistukset toimivat Application-testeissä.
4. Toteuta atomisuus ja versiot yhdessä varauksen luonnin kanssa. Valmis kun kriteeri 6 ja samanaikaiset aikataulumuutokset toimivat integraatiotesteissä.
5. Kirjaa aikataulu-, poikkeus-, päivä- ja virhe-esitykset `docs/rajapinta.md`:hen. Valmis kun HTTP-testit kattavat muutokset, oikeudet ja saatavuuden päivittymisen.
