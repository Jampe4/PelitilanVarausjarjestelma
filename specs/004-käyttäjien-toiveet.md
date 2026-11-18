# Spec 004 — Käyttäjien toiveet

## Tarina

Käyttäjänä haluan ehdottaa peliä tai muuta parannusta ja nähdä ehdotukseni tilanteen. Käsittelijänä haluan kirjata päätöksen ja perustelun.

## Tila ja avoimet päätökset

`docs/havainnot.md` kuvaa toivejärjestelmän ideana, jonka kuulumista työhön ei ole vahvistettu. Koko tämä speksi on ehdotus. Ennen toteutusta vahvistetaan tarve, toiveiden tyypit, lähetys- ja käsittelyoikeudet, näkyvyys, tekstien rajat, tilat, moderointi ja säilytys. Hyväksyminen ei tarkoita pelin ostamista tai asentamista.

## Käsitteet ja riippuvuudet

Ehdotettu Toive sisältää tunnisteen, tekijän, otsikon, kuvauksen, luontiajan, tilan ja käsittelyperustelun. Alustavat tilat ovat uusi, käsittelyssä, hyväksytty ja hylätty. Tunnistus tulee speksistä 003 ja oikeudet speksistä 005. Toive ei ole varaus eikä huoltoilmoitus.

## Tekemiset

| Tekeminen | Onnistuu kun | Epäonnistuu kun |
| --- | --- | --- |
| Lähetä toive | Lähetysoikeus ja kelvolliset tekstit. | Oikeus puuttuu tai tiedot ovat virheellisiä. |
| Katso toiveet | Sovittu näkyvyys sallii haun. | Käyttäjä yrittää lukea toisen suojattuja tietoja. |
| Käsittele toive | Käsittelyoikeus ja sallittu tilasiirtymä. | Oikeus puuttuu, versio on vanhentunut tai siirtymä on kielletty. |

## Säännöt ja paikka

Kaikki seuraavat säännöt ovat ehdotuksia vahvistettavaksi.

1. Otsikko ja kuvaus eivät ole tyhjiä; pituusrajat määritellään ennen toteutusta. — Domain.
2. Tekijä saadaan käyttäjäkontekstista. Tavallinen lähettäjä ei saa asettaa käsittelytilaa. — Application.
3. Toive syntyy tilaan uusi. Alustava eteneminen on uusi → käsittelyssä → hyväksytty tai hylätty. Päätöstiloista ei palata taaksepäin. — Domain.
4. Päätökseen kirjataan ei-tyhjä perustelu, käsittelijä ja aika. — Domain/Application.
5. Käyttäjä näkee alustavasti omat toiveensa; käsittelijä oikeutensa kattamat toiveet. Julkinen lista tarvitsee eri päätöksen. — Application.
6. Samanaikainen käsittely ei ylikirjoita uudempaa päätöstä huomaamatta. — Application/Infrastructure.
7. Tila ei muuta pelipisteitä, varauksia tai asennettuja pelejä automaattisesti. — Application.

## Hyväksymiskriteerit

Kaikki kriteerit ovat ehdollisia ehdotuksen hyväksymiselle. Testit ovat itsenäisiä. U1 ja U2 ovat käyttäjiä ja K käsittelijä; ajat tulevat hallittavasta kellosta.

**1. Lähettäminen**

Given: U1 saa lähettää toiveita. When: Hän lähettää kelvolliset tekstit. Then: Toive saa tunnisteen, U1:n tekijäksi, luontiajan ja tilan uusi.

**2. Virheelliset tekstit**

Given: Tyhjä otsikko tai vahvistetun pituusrajan ylittävä kuvaus, erikseen. When: Toive lähetetään. Then: Se hylätään tallentamatta.

**3. Näkyvyys**

Given: U1:llä on toive. When: U2 hakee sen ilman lukuoikeutta. Then: Sisältöä tai tekijän tietoja ei palauteta. U1 voi hakea omansa.

**4. Käsittely**

Given: Toive on uusi. When: K siirtää sen käsittelyyn ja hyväksyy perustelulla. Then: Tila, käsittelijä ja perustelu tallentuvat; peliä ei hankita automaattisesti. Hylkäävä päätös testataan erikseen.

**5. Kielletty muutos**

Given: Lähettäjä ei ole käsittelijä, perustelu on tyhjä tai toive on päätöstilassa, eri testeissä. When: Tehdään luvaton päätös tai kielletty tilasiirtymä. Then: Muutos estetään.

**6. Samanaikainen päätös**

Given: Kaksi käsittelijää lukee saman version. When: He tallentavat eri päätöksen. Then: Vain ensimmäinen päivitys hyväksytään; toinen saa ristiriidan ja voi hakea nykytilan.

## Ei-tavoitteet

Ei äänestystä, kommenttiketjuja, automaattisia hankintoja, pelien asennusta, liitetiedostoja eikä ilmoitustoimitusta ilman lisävaatimuksia.

## Tehtävät ja tarkistukset

1. Hyväksytä ominaisuuden tarve, tilat, oikeudet ja näkyvyys. Valmis kun ehdolliset vaatimukset on vahvistettu tai rajattu pois.
2. Lisää hyväksytyt käsitteet `docs/domain.md`:hen ja toteuta tekstien sekä tilasiirtymien tarkistus. Valmis kun Domain-testit kattavat sallitut ja kielletyt siirtymät.
3. Toteuta lähetys, omien toiveiden haku ja käsittely. Valmis kun kriteerit 1–5 toimivat Application-testeissä.
4. Toteuta tallennus ja versiotarkistus. Valmis kun kriteeri 6 toimii eri tietokantayhteyksillä.
5. Kirjaa API-sopimus `docs/rajapinta.md`:hen. Valmis kun HTTP-testit kattavat myös suoran luvattoman haun ja päivityksen.