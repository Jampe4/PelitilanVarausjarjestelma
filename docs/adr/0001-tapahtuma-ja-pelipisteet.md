# ADR 0001 — Tapahtuma ja pelipisteet

Tila: hyväksytty (oletus, vahvistettava asiakkaalta — `docs/havainnot.md`, Avoimet)

## Tilanne

Tapahtuma varaa koko pelitilan, ja sen aikana ei saa olla yksittäisvarauksia. Henkilökunta voi kuitenkin luoda tapahtuman ajalle, jolle opiskelijat ovat jo varanneet pisteitä. Tästä syntyi nykyisen tavan ongelma 3: turnauspäivänä tilassa on ihmisiä, jotka "varasivat koneen viime viikolla". Asiakas ei kertonut, mitä olemassa oleville varauksille pitää tehdä.

## Vaihtoehdot

1. **Tapahtuma on oma käsite, ja luonti hylätään, jos sen ajalla on varauksia.** Tapahtuma estää uudet varaukset. Olemassa oleviin varauksiin ei kosketa: henkilökunta näkee estävät varaukset vastauksessa ja peruu ne itse tai sopii varaajien kanssa.
2. **Tapahtuma on oma käsite, ja se peruu päällekkäiset varaukset automaattisesti.** Tapahtuma syntyy aina. Varaajat menettävät varauksensa ja tarvitsisivat ilmoituksen.
3. **Tapahtuma on varaus jokaiselle pelipisteelle.** Erillistä käsitettä ei ole, vaan tapahtuma tallennetaan kahdeksana varauksena samalle välille. Päällekkäisyyssääntö 8 hoitaa törmäykset.

## Päätös

Vaihtoehto 1. Tapahtuma on oma käsite (`Event`). Sen luonti hylätään koodilla `409 RESERVATIONS_EXIST`, jos aikavälillä on yksikin voimassa oleva varaus, ja vastaus listaa estävät varaukset.

Perustelut:
- Asiakkaan sääntö "varauksen voi perua vain ennen sen alkua" on ehdoton. Automaattinen peruminen (vaihtoehto 2) tekisi järjestelmästä perujan ilman ihmistä.
- Vaihtoehto 2 vaatisi ilmoitukset, jotka on rajattu tästä versiosta pois.
- Vaihtoehdossa 3 tapahtuma kuluttaisi järjestäjän 4 h kiintiön (sääntö 12) ja rikkoisi 4 h ylärajan (sääntö 4). Lisäksi pois käytöstä oleva piste (sääntö 13) estäisi koko tapahtuman, eikä tapahtuman nimeä olisi missään.

## Seuraukset

- **Helpottuu:**
  - Kenenkään varaus ei katoa yllättäen.
  - Tapahtuman voi kirjata kauas tulevaisuuteen (sääntö 17), jolloin se estää varaukset ennen kuin niitä syntyy. Tämä on ongelman 3 varsinainen ratkaisu.
  - Tapahtumalla on omat sääntönsä: ei 4 h rajaa, ja peruminen on sallittu myös kesken.
- **Vaikeutuu:**
  - Henkilökunnalla on lisätyö, jos ajalle on jo varauksia: varaukset perutaan käsin ennen tapahtuman luontia.
  - Use case "varaa pelipiste" hakee tapahtumat (sääntö 9) muiden varausten (8), varaajan päivän varausten (12) ja pelipisteen (13) lisäksi.
- **Paikat:**
  - Säännöt 9, 10 ja 11 ovat **use casessa**, koska ne tarvitsevat haun toisesta käsitteestä.
  - Mikään niistä ei voi olla Varauksessa tai Tapahtumassa, koska kumpikaan ei tiedä toisesta.
- **Jos asiakas valitsee myöhemmin vaihtoehdon 2:** muuttuvat
  - use case "järjestä tapahtuma"
  - syykoodi `RESERVATIONS_EXIST` ja `conflicts`-vastaus (rajapinta.md)
  - spec 002:n kriteerit 2–3

  Lisäksi ilmoitukset tulevat työhön mukaan. Domainin säännöt 1–7, 16 ja 17 pysyvät. Automaattinen peruminen ei kuitenkaan voi käyttää `Reservation.Cancel`ia varaukseen, joka on jo alkanut (sääntö 6), joten tämä pitää ratkaista silloin erikseen.
