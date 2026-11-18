# ADR 0002 — Atominen saatavuustarkistus ja tallennus

## Tila ja tausta

Tekninen päätös 2026-11-05; toteutus todistetaan integraatiotesteillä. Kaksi pyyntöä ei saa molemmat lukea vapaata aikaa ja tallentaa keskenään ristiriitaisia muutoksia. Sama vaatimus koskee varauksia, tapahtumia sekä hyväksyttyjen politiikkojen mukaan käyttötilaa ja aukiolomuutoksia. Tapahtuman hylkäys-/perumispolitiikka on edelleen asiakkaan avoin päätös.

## Päätös

Infrastructure suorittaa ristiriitoihin vaikuttavien tietojen lukemisen, sääntöjen Application/Domain-arvioinnin ja muutosten tallennuksen samassa kirjoituksen sarjallistavassa SQLite-transaktiossa. Kirjoitusvaraus otetaan ennen saatavuuden lukemista (BEGIN IMMEDIATE -semantiikka); pelkkä myöhempi INSERT-transaktio tai lykätty luku ei riitä suunnitelluksi takuuksi. Domain ja Application käyttävät portteja eivätkä tunne SQL-komentoa. Toteutuksen on sovitettava tämä `IUnitOfWork`-elinkaareen ennen ensimmäistä saatavuushakua.

Kaikki saatavuuteen vaikuttavat kirjoituspolut käyttävät samaa menettelyä. Yhden prosessin lukko ei ole tietokantatason takuu. Voimassa olevien varausten mahdollinen uniikki-indeksi (pelipiste, alku) on lisäsuoja; se ei estä eri alkamisaikoina alkavia leikkaavia varauksia. Ehto on aina alku < toisen loppu ja loppu > toisen alku.

Lukituksen odotus ja mahdolliset uusinnat rajataan konfiguraatiolla. Uusinta aloittaa koko käyttötapauksen uudesta nykyhetkestä ja tuoreista tiedoista; vanhaa saatavuustulosta ei käytetä uudelleen. Vahvistettu saatavuusristiriita mapataan sopimuksen 409-vastaukseksi. Pelkkä tilapäinen lukitus- tai yhteysvirhe ei todista ristiriitaa; odotusrajan jälkeen käytetään 503-vastausta. Keskeytys tai epäonnistuminen peruu koko muutoksen. Ulkoisia viestejä ei lähetetä transaktion sisällä. Kirjautumiskoodin kertakäyttöisyys ja käyttäjän osoitteen yksikäsitteisyys tarvitsevat omat atomiset ehdot speksin 003 mukaisesti.

## Tarkistus

- Kaksi osittain leikkaavaa varausta eri alkamisajoilla: vain yksi onnistuu.
- Peräkkäiset varaukset [12,13) ja [13,14): molemmat onnistuvat.
- Tapahtuma ja varaus kilpailevat: lopputulos noudattaa vahvistettua politiikkaa ilman ristiriitaista lopputilaa.
- Käyttötilan ja aukiolojen muutos vastaan uusi varaus: sama ehto sovitun hylkäyspolitiikan mukaan.
- Hallinnan vanha versio ja samanaikaiset perumiset: speksien mukainen ristiriitavastaus.
- Pakotettu keskeytys ja lukituksen aikakatkaisu: ei osittaista muutosta eikä perusteetonta päällekkäisyysvirhettä.

Testit käyttävät erillisiä yhteyksiä samaan väliaikaiseen tiedostotietokantaan ja synkronoivat yritykset samaan lähtötilaan. Pelkkä peräkkäinen kutsuminen tai prosessimuistin testitallennus ei todista atomisuutta. Testi ei saa odottaa kahden kirjoittajan yhtäaikaista etenemistä jo hankitun kirjoituslukon sisällä, koska valittu menettely sarjallistaa ne.

## Seuraukset

SQLite sarjallistaa kirjoitukset; odotus on hyväksyttävä ja mitattava osa tallennuksen toteutusta. Tallennustavan vaihtuessa porttien lupaama atomisuus säilyy, mutta Infrastructure-toteutus ja nämä integraatiotestit arvioidaan uudelleen.
