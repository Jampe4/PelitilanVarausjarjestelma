# Spec 003 — Käyttäjien luonti ja kirjautuminen

## Tarina

Käyttäjänä haluan kirjautua koulun sähköpostiin toimitettavalla koodilla, jotta voin käyttää minulle sallittuja varaustoimintoja ilman erillistä salasanaa.

## Tila ja avoimet päätökset

Koulun sähköposti ja sähköpostikoodi on mainittu asiakkaan vastauksessa. Sallitut verkkotunnukset, tilin automaattinen luonti, oletusoikeus, henkilökunnan tunnistaminen, koodin pituus ja voimassaolo, yritys- ja lähetysrajat, istunnon kesto sekä tietojen säilytys ja poisto on päätettävä. Tässä käyttäjän automaattinen luonti ensimmäisessä onnistuneessa kirjautumisessa on ehdotus. Sähköpostin hallinta ei osoita hallintaoikeutta.

## Käsitteet ja riippuvuudet

Käyttäjä: pysyvä tunniste ja vahvistettu sähköposti. Kirjautumishaaste: osoitteeseen sidottu määräaikainen kertakäyttökoodi. Istunto: palvelimen hyväksymä kirjautumiskonteksti. Speksi 005 määrittelee oikeudet. Kirjautumiskoodi on erillinen speksin 006 käyttöilmoituksista.

## Tekemiset

| Tekeminen | Onnistuu kun | Epäonnistuu kun |
| --- | --- | --- |
| Pyydä koodi | Osoite on sallittu ja lähetysraja sallii pyynnön. | Virheellinen osoite, ylitetty raja tai toimitusvirhe. |
| Vahvista koodi | Osoite, haaste ja käyttämätön voimassa oleva koodi täsmäävät. | Väärä, vanhentunut, käytetty tai yritysrajan ylittänyt haaste. |
| Kirjaudu ulos | Istunto mitätöidään. | Jo vanhentunut istunto ei estä uloskirjautumista. |

## Säännöt ja paikka

1. Osoitteen kelpoisuus perustuu vahvistettuun sallittujen tunnusten listaan. Normalisointi sovitaan; eri käyttäjiä ei yhdistetä arvaamalla. — Domain/Application.
2. Sama vahvistettu osoite ei luo useita käyttäjiä samanaikaisissakaan vahvistuksissa. — Application/Infrastructure.
3. Koodi on osoite- ja haastekohtainen, kertakäyttöinen ja määräaikainen. Kulutus ja mahdollinen käyttäjän luonti ovat atomisia. — Application/Infrastructure.
4. Täsmälleen vanhenemishetkellä koodi ei kelpaa. Aika tulee hallittavasta kellosta. — Application.
5. Koodi luodaan turvallisella satunnaislähteellä eikä sitä tai istuntotunnistetta lokiteta tai säilytetä selväkielisenä. Koodin suojattu tarkistus ja sähköpostitoimitus toteutetaan erillisillä sovittimilla. — Infrastructure.
6. Yritys- ja lähetysrajat tarkistetaan palvelimella. Uusintalähetyksen vaikutus vanhaan koodiin määritellään ennen toteutusta. — Application/Infrastructure.
7. Käyttäjä ei saa valita roolia kirjautumispyynnössä. Oletusoikeus määräytyy hyväksytystä politiikasta. — Application; speksi 005.
8. Koodipyynnön julkinen vastaus ei paljasta tilin olemassaoloa. — API/Application.

## Hyväksymiskriteerit

Itsenäisissä testeissä käytetään korvaavaa sähköpostipalvelua ja hallittavaa kelloa. Vain testille sallittu osoite on `opiskelija@koulu.example`. Testiasetukset: voimassaolo 10 minuuttia ja enintään viisi väärää yritystä. Nämä eivät ole tuotantopäätöksiä.

**1. Ensimmäinen kirjautuminen — ehdollinen käyttäjäluonti**

Given: Osoitteella ei ole käyttäjää. When: Käyttäjä pyytää ja vahvistaa toimitetun koodin. Then: Syntyy yksi käyttäjä ja istunto hyväksytyllä oletusoikeudella, ilman itselle valittua hallintaoikeutta.

**2. Olemassa oleva käyttäjä**

Given: Osoitteella on käyttäjä. When: Hän kirjautuu uudelleen. Then: Pysyvä käyttäjätunniste ja sen varausviittaukset säilyvät.

**3. Väärä, käytetty tai vanhentunut koodi**

Given: Koodi luotiin 10.00. When: Syötetään väärä koodi, jo käytetty koodi tai oikea koodi 10.10, eri testeissä. Then: Uutta istuntoa tai käyttäjää ei synny.

**4. Samanaikainen vahvistus**

Given: Yksi oikea käyttämätön koodi. When: Se vahvistetaan samanaikaisesti eri yhteyksillä. Then: Vain yksi vahvistus kuluttaa haasteen ja onnistuu; osoitteelle on enintään yksi käyttäjä.

**5. Osoite- ja yritysrajat**

Given: Ei-sallittu verkkotunnus tai haasteelle viisi väärää yritystä. When: Lähetystä tai vahvistusta yritetään. Then: Sovittu raja estää pyynnön. Myös lähetysraja ja sen vapautuminen testikellolla testataan.

**6. Toimitusvirhe ja uusintalähetys**

Given: Toimitus epäonnistuu. When: Uutta koodia pyydetään rajan sallimana. Then: Virhe ei kirjaa käyttäjää sisään; uuden ja vanhan haasteen kelpoisuus noudattaa vahvistettua uusintapolitiikkaa.

**7. Uloskirjautuminen ja oikeuksien väärentäminen**

Given: Kirjautunut käyttäjä. When: Hän kirjautuu ulos ja käyttää vanhaa istuntoa suojattuun toimintoon. Then: Toiminto estetään. Erillisessä testissä kirjautumispyynnön admin-rooli ei myönnä oikeuksia.

## Ei-tavoitteet

Ei salasanoja, sosiaalista kirjautumista, opiskelijarekisteri-integraatiota eikä henkilökunnan automaattista tunnistamista sähköpostiosoitteesta. Tilin poistaminen tarvitsee erillisen määrittelyn.

## Tehtävät ja tarkistukset

1. Vahvista osoite-, koodi-, istunto- ja oletusoikeuspolitiikka sekä käyttäjän elinkaari. Valmis kun avoimille parametreille on hyväksytyt arvot.
2. Määrittele käyttäjä-, haaste-, kello-, toimitus- ja istuntorajapinnat. Valmis kun Application ei riipu tietokannasta tai sähköpostipalvelusta.
3. Toteuta pyyntö, vahvistus ja uloskirjautuminen. Valmis kun kriteerit 1–3 ja 5–7 toimivat korvaavilla palveluilla.
4. Toteuta atominen kulutus, yksikäsitteinen käyttäjä ja suojattu istunnon käsittely. Valmis kun kriteeri 4 toimii integraatiotestissä eikä loki sisällä salaisuuksia.
5. Kirjaa API-sopimus, istunnon kuljetustapa ja sen tarvitsemat selaimen suojausasetukset `docs/rajapinta.md`:hen. Valmis kun HTTP-testit kattavat kirjautumisen, rajat, uloskirjautumisen ja oikeuksien väärentämisen.