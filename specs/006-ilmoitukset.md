# Spec 006 — Ilmoitukset

## Tarina

Käyttäjänä haluan nähdä, milloin pelitila on tapahtuman tai muun vahvistetun käyttökatkon vuoksi poissa käytöstä, jotta voin suunnitella käyntini.

## Tila ja avoimet päätökset

Asiakas on pyytänyt tietoa tilan varaamisesta ja käyttökatkoista. Ilmoitusten sisältö, yleisö, kieli ja julkaisuajankohta odottavat vahvistusta. Nykyversio rajataan arkkitehtuurin mukaisesti palvelun sisäiseen näkymään, joka muodostetaan onnistuneista lähdetiedoista. Sähköposti, Discord, push, toimitusjono ja taustalähetys eivät kuulu tähän versioon. Tämä tekninen rajaus ei väitä asiakkaan hyväksyneen lopullista ilmoituskanavaa. Kirjautumiskoodi kuuluu erikseen speksiin 003.

## Käsitteet ja riippuvuudet

Ilmoitus on käyttökatkon lähteestä laskettu näkymä: tunniste, lähdetunniste ja -versio, pelitila, otsikko, sisältö, käyttökatkon aikaväli ja julkaisuhetki. Tapahtuma tulee speksistä 002, oikeus speksistä 005. Erillistä huoltokatkon luontia ei ole määritelty. Pisteen välitön käyttötila (007) ei itsessään kerro huollon loppuaikaa, joten siitä ei keksitä määräaikaista ilmoitusta. Aukiolomuutoksen ilmoittaminen (009) tarvitsee erillisen sisältö- ja aikarajauspäätöksen.

## Tekemiset

| Tekeminen | Onnistuu kun | Epäonnistuu kun |
| --- | --- | --- |
| Näytä lähteestä muodostettu ilmoitus | Lähde on tallentunut ja hyväksytty näkyvyys sallii sen. | Hylätty lähdemuutos ei synnytä ilmoitusta. |
| Katso ilmoituslista tai yksittäinen ilmoitus | Katselijalla on sovittu lukuoikeus. | Yksityisiä lähde- ja käyttäjätietoja ei palauteta luvatta. |

## Säännöt ja paikka

1. Saatavuus lasketaan tapahtumista, varauksista, aukiolosta ja käyttötilasta. Ilmoitus ei muuta sitä. — Application.
2. Ilmoitusnäkymä luetaan tallennetusta lähteestä; se ei tarvitse erillistä toimitus- tai julkaisujonoa. — Application.
3. Sama lähde näkyy kerran. Näkymän `id` on tässä mallissa lähdetapahtuman UUID; `sourceVersion` on sen positiivinen versio. — Application.
4. `publishedAt` on lähteen onnistuneen tallennuksen aika, ei listan hakuhetki. Tapahtuman tallennustieto sisältää tämän ajan ja version. — Domain/Infrastructure tallentaa lähdemetadatan, Application muodostaa näkymän.
5. Julkiseen sisältöön ei kopioida sähköposteja tai varaajien tietoja. Yleisö, tekstin sisältö ja kieli vahvistetaan ennen reittien käyttöönottoa. — Application.
6. Lähteen tulevien muutos- ja peruutustoimintojen vaikutus näkyvyyteen määritellään ennen näiden toimintojen toteutusta. Vanhaa tietoa ei julkaista nykyisenä. — Application.
7. Ilmoituksen lukuvirhe ei peru tallennettua tapahtumaa tai vapauta sen varaamaa tilaa. — Application.

## Hyväksymiskriteerit

Näkymän käyttöönottokriteerit ovat ehdollisia näkyvyys- ja sisältöpäätökselle. Testit ovat itsenäisiä. E varaa P:n 2026-02-10 klo 15.00–17.00 Europe/Helsinki-aikaa. Käytetään hallittavaa kelloa; ulkoista toimituspalvelua ei tarvita.

**1. Onnistunut lähdemuutos**

Given: E luodaan onnistuneesti. When: Ilmoituslista haetaan. Then: E:stä näkyy yksi ilmoitus sulkuajasta 15.00–17.00 sovitulla sisällöllä.

**2. Hylätty tapahtuma**

Given: Tapahtuman luonti hylätään. When: Ilmoituslista haetaan. Then: Hylätystä tapahtumasta ei näy ilmoitusta.

**3. Uudelleenhaku**

Given: E on tallessa. When: Lista haetaan kahdesti. Then: Kummassakin näkyy sama tunniste, lähdeversio ja julkaisuhetki, ei kahta ilmoitusta.

**4. Lukuvirhe**

Given: E on tallennettu ja ilmoituksen hakeminen epäonnistuu. When: Saatavuus haetaan toimivan lähdehaun kautta. Then: E estää varaamisen normaalisti; lukuvirhe ei muuta lähdettä.

**5. Uudelleenkäynnistys**

Given: E on pysyvässä tallennuksessa. When: Sovellus käynnistetään uudelleen ja lista haetaan. Then: Ilmoitus muodostuu samasta lähteestä samoilla tunniste- ja julkaisutiedoilla ilman taustaprosessia.

**6. Sisältö ja näkyvyys**

Given: Hyväksytty lukuoikeus ja sisältöpolitiikka. When: Lista ja yksittäinen ilmoitus haetaan. Then: Vain sovitut tiedot palautuvat eikä sähköposteja tai yksityisiä varaajatietoja vuoda. Luvaton yksittäishaku palauttaa rajapintasopimuksen mukaisen vastauksen.

**7. Ilmoitus ei ole saatavuuseste**

Given: Lähde ei estä pyydettyä aikaväliä. When: Ilmoituksen näyttämisen jälkeen yritetään varausta tälle välille. Then: Ilmoitus ei yksin estä varausta.

## Ei-tavoitteet

Ei ulkoisia ilmoitustoimituksia, jonoa, uusintakäsittelyä, taustapalvelua, kirjautumiskoodin toteutusta tai erillistä huoltojärjestelmää. Tapahtuman muuttaminen ja peruminen odottavat omaa määrittelyään. Ulkoisen kanavan myöhempi käyttöönotto vaatii erillisen laajuus- ja arkkitehtuuripäätöksen.

## Tehtävät ja tarkistukset

1. Vahvista yleisö, sisältö, kieli ja näytettävien käyttökatkojen rajaus. Valmis kun ehdollinen näkyvyys on hyväksytty.
2. Lisää lähteen tallennusaika ja versio tapahtuman tallennukseen. Valmis kun ne säilyvät uudelleenkäynnistyksessä eivätkä perustu hakuhetkeen.
3. Toteuta lähteeseen perustuva Application-lista ja yksittäishaku. Valmis kun kriteerit 1–3 ja 6–7 toimivat ilman ulkoisia palveluja.
4. Tarkista pysyvyys ja virhekäytös. Valmis kun kriteerit 4–5 toimivat integraatiotesteissä.
5. Toteuta `docs/rajapinta.md`:n lukureitit vahvistetun näkyvyyden mukaan. Valmis kun HTTP-testit kattavat listan, yksittäishaun ja oikeudet. Ei toimitusreittejä.
