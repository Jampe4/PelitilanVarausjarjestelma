# Spec 005 — Hallintaoikeudet

## Tarina

Palvelun ylläpitäjänä haluan määritellä, kuka saa tehdä hallintatoimintoja, jotta tilan tietoja ja varauksia käsittelevät vain oikeutetut käyttäjät.

## Tila ja avoimet päätökset

Asiakas on maininnut kolme roolia ja henkilökunnan varauksenhallinnan tarpeen. Roolien nimet, oikeusmatriisi, myöntäjä, ensimmäisen ylläpitäjän käyttöönotto ja oikeuksien poistamisen vaikutus istuntoihin ovat avoimia. Sana admin tiedoston nimessä ei määrittele yhtä rooleista eikä anna kaikkia oikeuksia. Toimintoihin perustuva oikeustarkistus on tässä toteutusehdotus; roolit sidotaan siihen vasta vahvistuksen jälkeen.

## Käsitteet ja riippuvuudet

Käyttäjä tunnistetaan speksin 003 kautta. Rooli ryhmittelee oikeuksia; oikeus sallii toiminnon sovitussa kohteessa. Julkinen saatavuus säilyy tilauksen mukaan kaikille avoimena. Muut speksit käyttävät samaa oikeuspolitiikkaa.

## Tekemiset ja oikeusmatriisi

| Toiminto | Lähtötieto | Vahvistettava |
| --- | --- | --- |
| Katso saatavuus | Kuka tahansa. | Mitkä tapahtuma- ja varaustiedot ovat julkisia. |
| Varaa / peru oma | Opiskelijan varaaminen ja perumisen aikaraja on mainittu. | Tarkka varaamis- ja perumisoikeus sekä omistajuus. |
| Järjestä tapahtuma | Henkilökunta. | Sallitut roolit ja kohteet. |
| Hallitse muiden varauksia | Henkilökunnalle tarvitaan hallinta. | Sallitut toiminnot ja tietojen näkyvyys. |
| Hallitse pisteitä ja aukioloaikoja | Johdettu hallintaehdotus. | Roolit ja muutosrajat. |
| Käsittele toiveita / ilmoituksia | Ehdotus. | Tarve ja oikeudet. |
| Myönnä tai poista oikeuksia | Ehdotus. | Myöntäjä, sallitut muutokset ja käyttöönotto. |

## Säännöt ja paikka

1. Jokainen suojattu käyttötapaus tarkistaa oikeuden palvelimella ennen tietojen palautusta tai muutosta. Piilotettu painike ei riitä. — Application.
2. Tunnistamaton käyttäjä ei tee suojattuja toimintoja. Roolia tai identiteettiä ei hyväksytä pyyntörungosta luotettuna käyttäjäkontekstina. — API/Infrastructure.
3. Oikeus tarkistetaan myös kohteeseen ja tarvittaessa omistajuuteen. — Application.
4. Hallintaoikeus ei ohita aikarajaa, päällekkäisyyttä tai tapahtuman tilavarausta. Ennen alkua peruminen säilyy sitovana sääntönä. — Domain/Application.
5. Oikeuksien muutoksen tekijä, kohde, vanha ja uusi arvo sekä aika kirjataan jäljitettävästi, jos oikeuksien hallinta hyväksytään palveluun. — Application/Infrastructure; ehdotus.
6. Oikeuden poistamisen vaikutus istuntoihin määritellään; vanha istunto ei saa kiertää vahvistettua voimaantulohetkeä. — Application/Infrastructure.
7. Ensimmäisen ylläpitäjän luonti tehdään dokumentoidulla luotetulla menettelyllä. Oman roolin muuttamisen ja viimeisen ylläpitäjän poistamisen politiikka vahvistetaan. — Application/Infrastructure; ehdotus.

## Hyväksymiskriteerit

Testiroolit R1, R2 ja R3 ovat testitunnisteita, eivät sovittuja roolinimiä. Sallivat testit käyttävät erikseen annettua testioikeutta. Testit ovat itsenäisiä.

**1. Julkinen saatavuus**

Given: Käyttäjä ei ole kirjautunut. When: Hän hakee saatavuuden. Then: Julkinen saatavuus palautuu ilman varaajien yksityisiä tietoja.

**2. Tunnistamaton käyttäjä**

Given: Käyttäjä ei ole kirjautunut. When: Hän kutsuu suojattua hallintatoimintoa suoraan. Then: Pyyntö estetään eikä tietoa muutu.

**3. Puuttuva ja sallittu oikeus**

Given: R1:llä ei ole tapahtuman luontioikeutta ja R2:lla on se testiasetuksissa. When: Kumpikin luo kelvollisen tapahtuman eri testitiloissa. Then: R1 estetään ja R2 onnistuu.

**4. Kohde ja omistajuus**

Given: Oikeus kattaa vain omat varaukset tai tilan P. When: Käyttäjä käsittelee toisen varausta tai eri tilaa. Then: Luvaton tiedon palautus ja muutos estetään.

**5. Väärentäminen**

Given: Tavallinen käyttäjä. When: Hän lisää pyyntöön admin-roolin tai toisen käyttäjän tunnisteen. Then: Palvelin käyttää luotettua identiteettiä eikä anna lisäoikeutta.

**6. Oikeuden poistaminen — ehdollinen**

Given: Käyttäjällä on istunto ja hänen oikeutensa poistetaan. When: Hän yrittää hallintatoimintoa vahvistetun voimaantulohetken jälkeen. Then: Toiminto estetään myös vanhalla istunnolla.

**7. Liiketoimintasäännöt**

Given: Käyttäjällä on varausten hallintaoikeus. When: Hän peruu jo alkaneen varauksen. Then: Domain-sääntö estää perumisen.

**8. Myöntäminen — ehdollinen**

Given: Käyttäjällä on vahvistettu myöntämisoikeus. When: Hän muuttaa toisen oikeutta. Then: Muutos noudattaa matriisia ja siitä jää jälki. Ilman myöntämisoikeutta sama pyyntö estetään.

## Ei-tavoitteet

Ei kolmen lopullisen roolin arvaamista, henkilöstörekisteri-integraatiota, käyttäjän poistoa eikä uutta kirjautumisjärjestelmää.

## Tehtävät ja tarkistukset

1. Hyväksytä kolmen roolin matriisi sekä käyttöönotto- ja poistamispolitiikka. Valmis kun jokaisella toiminnolla on tekijä ja kohderajaus.
2. Toteuta luotettu käyttäjäkonteksti ja Application-tarkistukset. Valmis kun kriteerit 1–5 ja 7 toimivat myös suorilla käyttötapauskutsuilla.
3. Toteuta hyväksytty oikeuksien tallennus ja jäljitettävyys. Valmis kun kriteerit 6 ja 8 toimivat integraatiotesteissä.
4. Kirjaa tunnistautumis- ja oikeusvirheet sekä kohteen olemassaolon paljastamisen politiikka `docs/rajapinta.md`:hen. Valmis kun suojattujen reittien HTTP-testit kattavat puuttuvan oikeuden.