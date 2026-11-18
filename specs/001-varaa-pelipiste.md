# Spec 001 — Varaa pelipiste

## Tarina

Opiskelijana haluan varata yhden vapaan pelipisteen haluamalleni ajanjaksolle aukioloaikojen sisällä, jotta voin käyttää pelitilaa ilman päällekkäisiä varauksia.

Haluan myös perua varaukseni ennen sen alkamista. Kenen tahansa pitää pystyä näkemään, mitkä pelipisteet ovat vapaina juuri nyt ja mitä vapaita aikoja tänään on jäljellä.

## Tila ja avoimet päätökset

Tämä speksi on luonnos. Asiakkaan vahvistetut tiedot ja avoimet kysymykset löytyvät tiedostoista `docs/tilaus.md` ja `docs/domain.md`. Avoimesta päätöksestä riippuvaa toimintoa ei toteuteta sitovana sääntönä ennen vahvistusta.

- Yksi varaus koskee alustavasti yhtä pelipistettä. Usean pisteen varaamisen muoto sekä samanaikaiset varaukset samalle varaajalle tai kavereille on vahvistettava.
- Oman varauksen peruminen on tässä alustava käyttötapaus. Varaajan ja henkilökunnan oikeudet sekä varaajan tunnistaminen on vahvistettava; kirjautumisen toteutus ei kuulu tähän speksiin.
- Asiakkaan ilmoittamat kellonajat ovat 08.00–20.00. Viikonpäivät ja poikkeukset ovat avoimia. Myös neljän tunnin ylärajan tarkka tulkinta, mahdollinen 30 minuutin alaraja, päivän ylittäminen ja varaushorisontti on vahvistettava.
- On päätettävä, saako varaus alkaa menneisyydessä tai täsmälleen nykyhetkellä.
- Saatavuuden näkymä on alustava: tässä näytetään pisteiden nykytila ja päivän jäljellä olevat vapaat aikavälit. Näkymän lopullinen sisältö sekä pelitilan aikavyöhyke on vahvistettava.
- Rajapintasopimus on tiedostossa `docs/rajapinta.md`. Arkkitehtuuria sovelletaan yhdessä `docs/adr/0001-tapahtuma-ja-pelipisteet.md`:n kanssa; ADR nimeää vanhentuneet viittaukset ja avoimet sisältöerot. Atomisuus kuvataan tiedostossa `docs/adr/0002-atominen-tallennus.md`. Avoimet liiketoimintasäännöt odottavat edelleen vahvistusta.

## Käsitteet

Sanasto ja kentät määritellään tiedostossa `docs/domain.md`.

Keskeiset käsitteet:

- **Pelitila:** Tila, jossa sijaitsee yksi tai useampi pelipiste.
- **Pelipiste:** Yksittäinen varattava pelipaikka.
- **Varaus:** Opiskelijan tekemä varaus tietylle pelipisteelle ja ajanjaksolle.
- **Tapahtuma:** Henkilökunnan järjestämä tilaisuus, joka varaa koko pelitilan.
- **Aukioloajat:** Ajanjakso, jolloin pelitila on käytettävissä.

## Tekemiset

| Tekeminen | Onnistuu kun | Epäonnistuu kun |
|---|---|---|
| Varaa pelipiste | Pelipiste on olemassa, käytössä, vapaa koko ajanjakson, tila on auki ja kesto sallittu. | Päällekkäinen varaus tai tapahtuma → 409. Virheellinen aika tai liian pitkä varaus → 422. |
| Peru varaus | Varaus on olemassa, tekijällä on vahvistettujen oikeuksien mukainen perumisoikeus ja sen alkamisaika on tulevaisuudessa. | Varaus on jo alkanut tai peruttu → 409. |
| Katso vapaat pelipisteet nyt | Järjestelmä tarkistaa aukioloajat, voimassa olevat varaukset ja tapahtumat. | Jos tila on suljettu tai tapahtuma käynnissä, vapaita pelipisteitä ei näytetä. |
| Katso päivän vapaat ajat | Järjestelmä laskee pelipisteiden vapaat aikavälit tämän päivän aukioloaikojen perusteella. | Varatut ajat, tapahtumat ja suljetut ajat eivät näy vapaina. |

Tuntemattomalle pelipisteelle tai varaukselle palautetaan 404. Puuttuva istunto palauttaa 401, puuttuva toiminto-oikeus 403 ja suojattu yksittäinen kohde ulkopuoliselle 404. Pois käytöstä olevan pisteen varaaminen palauttaa 409, syy `pelipiste-pois-kaytosta`. Tarkka sopimus on `docs/rajapinta.md`:ssä. Suljettu tila tai vapaan ajan puuttuminen on onnistunut saatavuushaku, jonka vapaat-tulos on tyhjä.

## Säännöt ja paikka

Sääntöjen perustelut ja avoimet tulkinnat ovat tiedoston `docs/domain.md` kohdissa ”Invariantit”, ”Käyttäytymiset” ja ”Yksi päätös”. Tämän speksin alustavat valinnat on lueteltu kohdassa ”Tila ja avoimet päätökset”.

1. **Varaus koskee alustavassa mallissa yhtä pelipistettä.** — Varaus; vahvistettava asiakkaalta
2. **Samalla pelipisteellä ei saa olla päällekkäisiä voimassa olevia varauksia.** — Application/use case tarkistaa saatavuuden; Infrastructure varmistaa atomisen tallennuksen.
3. **Tapahtuman aikana ei voi tehdä yksittäisvarausta.** — Application/use case
4. **Varauksen on oltava kokonaan aukioloaikojen sisällä.** — Pelitila/Aukioloaika (Domain) tarkistaa sisältymisen; Application hakee aikataulun ja kutsuu Domainia
5. **Varauksen kesto ei saa ylittää määriteltyä enimmäiskestoa.** — Varaus
6. **Varauksen voi perua vain ennen sen alkamista.** — Varaus
7. **Varauksen päättymisajan on oltava alkamisaikaa myöhemmin.** — Varaus
8. **Peruttu varaus ei enää estä uuden varauksen tekemistä.** — Application/use case
9. **Aikavälit käsitellään muodossa [alku, loppu).** Edellisen varauksen loppuessa voi alkaa seuraava varaus. — Domain
10. **Saatavuus lasketaan aukioloajoista, käytössä olevista pelipisteistä, varauksista ja tapahtumista.** — Application/use case
11. **Pois käytöstä olevaa pelipistettä ei voi varata eikä näyttää vapaana.** — Application/use case

Päivän rajaus tehdään pelitilalle vahvistettavassa aikavyöhykkeessä. Testeissä käytetään Europe/Helsinki-aikavyöhykettä ja päivää 2026-02-10. Aikaleimojen rajapintaesitys määritellään rajapintasopimuksessa. Jokaisessa käyttötapauksessa käytetään yhtä kellosta luettua nykyhetkeä.

Liiketoimintasäännöt eivät saa riippua SQLitesta, EF Coresta tai muusta tallennustekniikasta.

## Hyväksymiskriteerit

Testeissä käytetään hallittavaa kelloa. Jokainen skenaario alkaa itsenäisestä testitilasta. Varaamis- ja perumistestien tekijällä oletetaan olevan vaadittu oikeus; oikeustestit lisätään oikeuksien vahvistuttua.

Seuraavat arvot ovat vain testikohtaista konfiguraatiota, eivät tuotannon aukioloaikoja tai asiakkaan vahvistama kestoraja. Testit eivät vahvista avoimia asiakaspäätöksiä.

Testitiedot:
- Pelitila P, jossa käytössä olevat pelipisteet A, B ja C.
- Aukioloajat 09.00–21.00.
- Varauksen enimmäiskesto 120 minuuttia.
- Varauksen minimikesto 30 minuuttia
- Opiskelija 123. Kello on oletuksena 08.00, ellei skenaariossa muuta mainita.
- Kaikki ajat koskevat samaa testipäivää, ellei muuta mainita.

### Varaaminen

**1. Onnistunut varaus**

Given: Kello on 10.00 ja pelipiste A on vapaa 12.00–13.00.

When: Opiskelija 123 varaa A:n ajalle 12.00–13.00.

Then: Varaus syntyy ja sisältää pelipisteen, opiskelijan, alkamisajan ja päättymisajan.

**2. Päällekkäinen varaus**

Given: A on varattu 12.00–13.00.

When: Toinen opiskelija yrittää varata A:n 12.30–13.30.

Then: Varaus hylätään, 409, syy "pelipiste on jo varattu".

**3. Peräkkäiset varaukset**

Given: A on varattu 12.00–13.00.

When: Opiskelija varaa A:n 13.00–14.00.

Then: Varaus onnistuu.

**4. Eri pelipisteet**

Given: A on varattu 12.00–13.00.

When: Toinen opiskelija varaa B:n samalle ajalle.

Then: Varaus onnistuu.

**5. Varaus aukioloaikojen ulkopuolella**

Given: Pelitila sulkeutuu 21.00.

When: Opiskelija yrittää varata A:n 20.30–21.30.

Then: Varaus hylätään, 422, syy "varaus ylittää aukioloajat".

**6. Liian pitkä varaus**

Given: Enimmäiskesto on 120 minuuttia.

When: Opiskelija yrittää varata A:n 12.00–14.30.

Then: Varaus hylätään, 422, syy "varauksen enimmäiskesto ylittyy".

**7. Virheellinen aikaväli**

Given: Pelipiste A on vapaa.

When: Opiskelija yrittää varata A:n 14.00–13.00 tai 14.00–14.00.

Then: Varaus hylätään, 422.

**8. Tapahtuma estää varauksen**

Given: Pelitilassa on tapahtuma 15.00–17.00.

When: Opiskelija yrittää varata A:n 16.00–17.00.

Then: Varaus hylätään, 409, syy "pelitila on varattu tapahtumalle".

### Peruuttaminen

**9. Onnistunut peruutus**

Given: Opiskelijan 123 varaus alkaa 14.00 ja kello on 13.00.

When: Opiskelija peruu varauksensa.

Then: Varaus merkitään perutuksi ja pelipiste vapautuu uudelleen varattavaksi.

**10. Peruuttaminen varauksen alkamisen jälkeen**

Given: Varaus alkaa 14.00 ja kello on 14.01.

When: Opiskelija yrittää perua varauksen.

Then: Peruutus hylätään, 409, syy "varausta ei voi perua sen alettua".

**11. Varauksen peruuttaminen uudelleen**

Given: Varaus on jo peruttu.

When: Opiskelija yrittää perua sen uudelleen.

Then: Hylätään, 409, syy "varaus on jo peruttu".

### Saatavuus

**12. Vapaat pelipisteet juuri nyt**

Given: Kello on 12.30. A on varattu 12.00–13.00, B ja C ovat vapaita.

When: Käyttäjä tarkistaa pelipisteiden saatavuuden.

Then: B ja C näytetään vapaina, A varattuna.

**13. Päivän vapaat ajat**

Given: Aukioloaika on 09.00–21.00, kello on 11.00 ja A on varattu 12.00–14.00.

When: Käyttäjä tarkistaa A:n tämän päivän tulevat vapaat ajat.

Then: Vapaat aikavälit ovat 11.00–12.00 ja 14.00–21.00. Saatavuus palauttaa yhtenäiset vapaat välit, vaikka väli olisi yhden varauksen enimmäiskestoa pidempi. Kestoraja tarkistetaan erikseen varausta tehtäessä.

**14. Tapahtuma vaikuttaa saatavuuteen**

Given: Tapahtuma varaa koko pelitilan 15.00–17.00.

When: Käyttäjä tarkistaa päivän saatavuuden.

Then: Yksikään pelipiste ei näy vapaana aikavälillä 15.00–17.00.

**15. Samanaikaiset varausyritykset**

Given: A on vapaa 12.00–13.00.

When: Kaksi opiskelijaa yrittää varata A:n samalle ajalle samanaikaisesti.

Then: Vain yksi varaus onnistuu. Toinen hylätään ristiriitana 409.

### Täydentävät rajatapaukset

**16. Peruutus täsmälleen alkamishetkellä**

Given: Varaus alkaa 14.00 ja kello on 14.00.

When: Varaaja yrittää perua varauksen.

Then: Peruutus hylätään, 409.

**17. Täsmälleen sallittu enimmäiskesto**

Given: A on vapaa ja testin enimmäiskesto on 120 minuuttia.

When: Opiskelija varaa A:n 12.00–14.00.

Then: Varaus onnistuu.

**18. Aukioloajan rajat**

Given: A on vapaa ja testin aukioloaika on 09.00–21.00.

When: Opiskelija varaa erillisissä testeissä 09.00–10.00 tai 20.00–21.00.

Then: Varaus onnistuu. Aikaväli 08.30–09.30 hylätään koodilla 422.

**19. Suljettu tila**

Given: Aukioloaika on 09.00–21.00 eikä varauksia tai tapahtumia ole.

When: Saatavuutta katsotaan erillisissä testeissä kello 08.00 ja 21.00.

Then: Kummallakaan hetkellä ei ole vapaita pelipisteitä nyt. Päivän vapaat välit ovat kello 08.00 jokaiselle pisteelle 09.00–21.00 ja kello 21.00 tyhjät.

**20. Pois käytöstä oleva pelipiste**

Given: A on pois käytöstä, tila on auki eikä A:lla ole varauksia.

When: Käyttäjä tarkistaa saatavuuden tai yrittää varata A:n.

Then: A ei näy vapaana nyt eikä päivän vapaissa ajoissa. Varaus hylätään koodilla 409, syy `pelipiste-pois-kaytosta`.

**21. Perutun varauksen aika vapautuu**

Given: A:n varaus 12.00–13.00 on peruttu.

When: Opiskelija tarkistaa A:n saatavuuden ja varaa saman aikavälin.

Then: Peruttu varaus ei vähennä vapaita aikavälejä ja uusi varaus onnistuu.

**22. Saatavuus varauksen ja tapahtuman rajoilla**

Given: A on varattu 12.00–13.00 ja koko tilassa on tapahtuma 15.00–17.00.

When: Saatavuutta tarkistetaan kello 12.00, 13.00, 15.00 ja 17.00.

Then: A ei ole vapaa 12.00, mutta on vapaa 13.00. Mikään piste ei ole vapaa 15.00; kaikki pisteet ovat vapaita 17.00.

Kriteerien 6, 7, 10, 16 ja 17 aikavälisäännöt testataan myös Domain-testeinä ilman HTTP:tä. Kriteerien 3 ja 22 taustalla oleva [alku, loppu) -rajakäyttäytyminen testataan Aikaväli-arvo-olion testeissä; koko saatavuus- ja päällekkäisyysskenaario testataan Application-tasolla. Aukioloaikaan sisältyminen testataan Domainissa kriteerien 5 ja 18 rajoilla; aikataulun haku ja soveltaminen testataan myös Application-tasolla. Atomisuus testataan Infrastructure-integraatiotesteissä.

Avoimien päätösten vahvistuttua lisätään hyväksymiskriteerit menneisyydessä ja täsmälleen nyt alkavalle varaukselle, käyttöoikeuksille, vähimmäiskestolle, varaushorisontille ja mahdollisille päiväkohtaisille rajoille.

## Ei-tavoitteet

- Ei tapahtumien luomista tai hallintaa tässä speksissä.
- Alustavassa rajauksessa ei usean pelipisteen varaamista yhdellä varauksella; rajaus vahvistetaan asiakkaalta.
- Ei varausten muokkaamista; varaus perutaan ja tehdään uusi.
- Ei automaattista varauksen peruuntumista opiskelijan jäädessä pois.
- Ei ilmoituksia sähköpostilla.
- Ei maksujärjestelmää.
- Ei kirjautumisjärjestelmän toteuttamista tässä speksissä.
- Ei toisen kampuksen toteutusta vielä.

## Tehtävät

Yksi askel per prompti. Jokaisella askeleella on oma tarkistus. Vahvista ensin kyseiseen askeleeseen vaikuttavat avoimet päätökset ja dokumentoi osien rajat ennen toteutusta; avoimia sääntöjä ei päätellä testiesimerkeistä.

**1. Domain: Pelitila, Pelipiste, Varaus, Aikaväli ja varaussäännöt**

Toteuta aikavälien tarkistukset, parametrina annettava enimmäiskesto ja peruutuksen aikaraja. Toteuta myös Domainin aukioloaikaan sisältymisen tarkistus. Application hakee aikataulun ja kutsuu tätä tarkistusta.

Nyt-hetki annetaan parametrina.

Valmis kun Domain-testit aikaväleille, kestolle ja peruutukselle ovat vihreät eikä Domain-projekti viittaa Infrastructureen tai Applicationiin.

**2. Domain: tallennuksen rajapinnat**

Määrittele rajapinnat pelipisteiden, varausten ja tapahtumien hakemiseen sekä varausten tallentamiseen.

Valmis kun Application kääntyy rajapintoja vasten ilman tietokantatoteutusta.

**3. Application: varaa pelipiste**

Toteuta käyttötapaus, joka tarkistaa pelipisteen olemassaolon ja käyttötilan, aukioloajat, enimmäiskeston, päällekkäiset varaukset ja tapahtumat.

Käytä muistitallennusta testeissä.

Valmis kun hyväksymiskriteerit 1–8, 17, 18 ja 20:n varaamisen hylkäys menevät läpi use case -testeinä.

**4. Application: peru varaus**

Toteuta peruutuksen käyttötapaus.

Valmis kun hyväksymiskriteerit 9–11 ja 16 menevät läpi use case -testeinä.

**5. Application: katso saatavuus**

Toteuta vapaat pelipisteet nyt ja tämän päivän vapaat aikavälit.

Valmis kun hyväksymiskriteerit 12–14, 19, 20:n saatavuus ja 22 menevät läpi use case -testeinä.

**6. Infrastructure: EF Core + SQLite**

Toteuta tallennusrajapinnat sekä atominen varauksen luonti niin, etteivät samanaikaiset pyynnöt voi luoda päällekkäisiä varauksia.

Valmis kun use case -testit toimivat SQLitea vasten, samanaikaisuustesti 15 ja peruutuksen jälkeinen uudelleenvaraus 21 menevät läpi eikä Domain-projektissa ole EF Core -viittauksia.

**7. API: reitit, DTO:t ja HTTP-tilakoodit**

Toteuta reitit, DTO:t, aikaleimojen esitys ja virheet `docs/rajapinta.md`:n mukaan. Täydennä vain avoimista asiakaspäätöksistä riippuvat kohdat niiden vahvistuttua.

Valmis kun hyväksymiskriteerit 1–22 sekä päätösten jälkeen lisätyt kriteerit on tarkistettu HTTP- tai integraatiotesteillä.

**8. Siivous ja arkkitehtuurin tarkistus**

Vertaa toteutusta `docs/arkkitehtuuri.md`:n rajoihin sekä `docs/domain.md`:hen ja ADR 0001–0002:een. Tarkista ADR 0001:n tunnetut viittauspoikkeamat. Tämä tehtävä ei edellytä arkkitehtuuritiedoston muuttamista.

Valmis kun jokaiselle säännölle löytyy oikea toteutuspaikka ja testi, Domain ei riipu tallennustekniikasta ja seuraava kehittäjä pystyy jatkamaan pelkän repositorion dokumentaation perusteella.
