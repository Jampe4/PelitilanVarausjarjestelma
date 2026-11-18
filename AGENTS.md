# Projektin työohjeet

## Ennen muutosta

Lue `docs/tilaus.md`, `docs/domain.md`, tehtävään liittyvä speksi, `docs/rajapinta.md`, `docs/arkkitehtuuri.md` ja `docs/adr/0001-tapahtuma-ja-pelipisteet.md`. ADR 0001 nimeää muuttamattoman arkkitehtuuridokumentin vanhentuneet viittaukset ja ratkaisemattomat sisältöerot. `docs/versiohallinta.md` määrittelee haarat ja katselmoinnin.

Asiakkaan avoimia vastauksia ei muuteta sitoviksi säännöiksi. Tekniset dokumentaatiokorjaukset eivät hyväksy liiketoimintaoletuksia. Kun samaa toimintoa koskevat lähteet ovat ristiriidassa, tarkista ADR 0001:n soveltamisohje; ratkaisemattomasta asiakaspäätöksestä riippuva toteutus odottaa vastausta. Käyttäjän antama tehtävärajaus määrää, mitä tiedostoja saa muuttaa.

## Toteutus

Noudata arkkitehtuurin neljän projektin riippuvuussuuntia ja teknologiarajausta. Uutta riippuvuutta tai rakennemuutosta ei lisätä huomaamatta: perustele tarve ja selvitä sen sopivuus tehtävään ennen toteutusta. Pidä liiketoimintasäännöt poissa controllereista ja tallennustekniikka poissa Domainista. Nykyhetki ja asetukset annetaan tarkistuksille parametrina.

Yksi speksin toteutusaskel kerrallaan, ellei käyttäjä pyydä laajempaa työtä. Älä lisää hyväksymättömiä ominaisuuksia arkkitehtuurin esimerkkiluokkien perusteella. Päivitä tarvittaessa speksi, rajapintasopimus ja ADR samassa muutoksessa. Älä kirjoita olemattoman testin tulosta tai väitä teknistä tarkistusta asiakkaan hyväksynnäksi.

## Tarkistukset

Dokumenttimuutoksessa tarkista viitteet, esimerkkien kelvollisuus, numerointi ja ristiriidat. Pelkästä dokumenttimuutoksesta ei edellytetä backend-testejä.

Kun solution on toteutettu, aja muutosta vastaavat Domain-, Application- ja API-testit sekä `dotnet build`, `dotnet test` ja `dotnet format --verify-no-changes` ennen yhdistämistä. Testien on oltava itsenäisiä; kriteerinumero kertoo jäljitettävyyden, ei testien suoritusjärjestystä. API-testit käyttävät korvaavaa sähköpostipalvelua ja erillistä testitietokantaa. Älä lähetä oikeita viestejä testissä. Kirjaa myös tekemättä jääneet tarkistukset ja niiden syy.

HTTP-tarkistus voidaan toistaa API-testin pyynnöillä testiympäristössä. Salaisuuksia, koodeja, sähköposteja ja istuntotunnisteita ei kirjata raporttiin tai committiin. Älä tee pushia, yhdistämistä tai julkaisua pelkän dokumenttien muokkauspyynnön perusteella.
