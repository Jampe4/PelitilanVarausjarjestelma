# Spec 008 — Varausten hallinta

## Tarina

Henkilökunnan jäsenenä haluan tarkastella varauksia ja tehdä sallitut hallintatoimet, jotta voin selvittää varaustilanteen ja auttaa varaajia.

## Tila ja avoimet päätökset

Asiakas on vahvistanut henkilökunnan hallintatarpeen ja muidenkin päivien katselun. Hallintatoiminnot, näkyvät henkilötiedot, kohderajaus, perumisoikeus ja syyn kirjaus ovat avoimia. Tässä ehdotetaan aikavälillä rajattua listaa, yksittäisen varauksen hakua ja ennen alkua tehtävää perumista. Muokkaus, siirto ja henkilökunnan puolesta tekemät varaukset eivät sisälly ilman lisäpäätöstä. Hallintaoikeus ei ohita tilauksen ehdotonta perumisen aikarajaa.

## Käsitteet ja riippuvuudet

Varaus ja Aikaväli ovat samat kuin speksissä 001 ja `docs/domain.md`:ssä. Hallinta käyttää samaa perumiskäyttötapausta oikeuspolitiikalla laajennettuna. Käyttäjä tulee speksistä 003 ja oikeus speksistä 005. Peruutusilmoitus tarvitsee speksin 006 lisäpäätöksen.

## Tekemiset

| Tekeminen | Onnistuu kun | Epäonnistuu kun |
| --- | --- | --- |
| Listaa varaukset | Oikeus, kelvollinen rajaus ja sallittu kohde. | Puuttuva oikeus tai virheellinen rajaus. |
| Katso varaus | Varaus löytyy ja lukuoikeus kattaa sen. | Tuntematon varaus tai puuttuva oikeus. |
| Peru toisen varaus — ehdotus | Vahvistettu perumisoikeus, voimassa oleva varaus ja alku tulevaisuudessa. | Varaus on alkanut tai peruttu taikka oikeus puuttuu. |

## Säännöt ja paikka

1. Hallintalista ei ole julkinen saatavuusnäkymä. Vain hyväksytyt varaaja- ja osallistujatiedot palautetaan oikeutetuille. — Application/API.
2. Aikavälihaku palauttaa leikkaavat varaukset: alku < haun loppu ja loppu > haun alku. Peruttujen suodatus ja järjestys sovitaan sopimuksessa. — Application.
3. Menneiden ja tulevien päivien katselu ei anna muutosoikeutta. — Application.
4. Peruminen sallitaan vain kun nykyhetki < alku, myös henkilökunnalle. — Domain/Varaus.
5. Peruttu varaus säilyy tunnistettavana eikä estä uutta varausta. — Domain/Application.
6. Hallintaperumisen tekijä, aika ja mahdollinen sovittu syy kirjataan; varaaja ei muutu perumisen tekijäksi. — Application/Infrastructure; jäljitettävyyden kentät ovat ehdotus.
7. Kaksi perumista eivät molemmat muuta samaa varausta onnistuneesti. Uudelleenperuminen palauttaa speksin 001 mukaisen ristiriidan. — Application/Infrastructure.
8. Nykyhetki luetaan hallittavasta kellosta kerran. Sivutus ja enimmäishakuväli vahvistetaan rajapintasopimuksessa. — Application/API.

## Hyväksymiskriteerit

Testit ovat itsenäisiä. Päivä on 2026-02-10 Europe/Helsinki-aikaa. U1 on varaaja ja H:lla on testin luku- ja perumisoikeus. Toisen varauksen perumista koskevat testit ovat ehdollisia oikeuden vahvistukselle.

**1. Aikavälihaku**

Given: A on varattu 12.00–13.00 ja B 14.00–15.00. When: H hakee 12.30–14.00. Then: Vain A:n varaus palautuu; haun lopussa alkava B ei leikkaa hakua.

**2. Muut päivät**

Given: Huomiselle on varaus. When: H hakee huomisen. Then: Varaus näkyy hyväksytyin tiedoin. Menneen päivän haku toimii samoin sovitun säilytyksen rajoissa.

**3. Henkilökunnan peruminen — ehdollinen**

Given: U1:n varaus alkaa 14.00 ja kello on 13.00. When: H peruu sen. Then: Varaus on peruttu, aika vapautuu ja tekijäksi kirjautuu H, ei U1.

**4. Aikaraja**

Given: Varaus alkaa 14.00. When: H yrittää perua 14.00 tai 14.01, eri testeissä. Then: Molemmat yritykset estetään aikarajan perusteella.

**5. Uudelleenperuminen ja samanaikaisuus**

Given: Tuleva voimassa oleva varaus. When: Kaksi oikeutettua peruu sen samanaikaisesti eri yhteyksillä. Then: Yksi onnistuu ja toinen saa ristiriidan. Myös jo perutun varauksen uusi peruminen palauttaa ristiriidan.

**6. Luvaton haku ja muutos**

Given: Käyttäjällä ei ole oikeutta toisen varaukseen. When: Hän kutsuu listaa, yksittäishakua tai perumista suoraan. Then: Suojattuja tietoja ei palauteta eikä varausta muuteta.

**7. Virheellinen kohde tai rajaus**

Given: Tuntematon varaustunniste, loppu ennen alkua tai nollakestoinen haku, eri testeissä. When: H hakee tai käsittelee varausta. Then: Palautuu sopimuksen mukainen virhe eikä tila muutu.

## Ei-tavoitteet

Ei ajankohdan tai pelipisteen muokkausta, massaperumista, alkamisen jälkeistä pakkoperumista, historian poistoa eikä automaattista varauksien siirtämistä tapahtuman tieltä.

## Tehtävät ja tarkistukset

1. Hyväksytä toiminnot, näkyvät tiedot ja oikeusmatriisi. Valmis kun toisen varauksen perumisesta ja jäljitettävyydestä on päätös.
2. Toteuta rajatut haut ja samaan Domain-perumiseen perustuva hallintaperuminen. Valmis kun kriteerit 1–4 ja 6–7 toimivat Application-testeissä.
3. Toteuta tallennus ja samanaikaisuuden hallinta. Valmis kun kriteeri 5 ja speksin 001 uudelleenvaraus perutulle ajalle toimivat integraatiotesteissä.
4. Kirjaa suodattimet, sivutus, näkyvät kentät ja virhekoodit `docs/rajapinta.md`:hen. Valmis kun HTTP-testit kattavat oikeudet, aikarajat ja eri päivien haun.