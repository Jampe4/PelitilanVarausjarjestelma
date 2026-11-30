# Projektin työohjeet

Pelitilan varausjärjestelmä: .NET 8 -API, jolla opiskelija varaa pelipisteen ja henkilökunta järjestää tapahtuman. Tämä tiedosto koskee jokaista agenttia roolista riippumatta.

## Lukujärjestys
1. docs/domain.md  2. docs/arkkitehtuuri.md  3. docs/rajapinta.md
4. docs/testaus.md  5. docs/versiohallinta.md  6. docs/agentit.md
7. docs/adr/  8. se spec, jota muutos koskee
Taustaa, kun jotain puuttuu: docs/tilaus.md, docs/havainnot.md

## Roolit

```
ihminen  ⇄  johtaja ──► työntekijät: Domain · Application · Infrastructure · API
                │
                └─────► katselmoija (lukee diffin, ei muuta mitään)
```

- **Vain johtaja** puhuu ihmiselle ja tekee git-toimet (haara, commit, push, pull request). Johtaja ei kirjoita koodia.
- **Työntekijä** kirjoittaa vain oman kerroksensa projektiin ja sen testiprojektiin.
- **Katselmoija** ei muuta tiedostoja. Se palauttaa löytölistan, ja tyhjä lista on hyväksyntä.
- **Ihminen yhdistää** pull requestit. Agentti ei yhdistä koskaan.

Yksityiskohdat: docs/agentit.md

## Ensin suunnitelma

Ennen ensimmäistäkään muutosta johtaja esittää ihmiselle suunnitelman pyydetylle askeleelle:
- spec ja askeleen numero
- säännöt Paikkoineen (domain.md)
- kriteerinumerot, jotka askeleen jälkeen menevät läpi
- mikä rooli tekee minkäkin osan ja mihin projekteihin se kirjoittaa

Sen jälkeen johtaja **odottaa ihmisen hyväksynnän**. Yksi askel kerrallaan: seuraavaa askelta ei aloiteta ennen kuin edellinen on commitoitu.

## Älä keksi

- Älä keksi käsitettä, projektia, reittiä, kenttää, syykoodia, roolia tai haaramallia, jota kuvaus ei nimeä. Käsitteille käytetään vain domain.md:n Sanasto-taulukon "Koodissa"-sarakkeen nimiä. Teknisille tyypeille käytetään arkkitehtuuri.md:n ja testaus.md:n nimiä. Jos tarvitset uuden julkisen tyypin, jota mikään näistä ei nimeä, kysy.
- Älä aloita tutoriaalista tai yleisestä Clean Architecture -pohjasta. Rakenne on arkkitehtuuri.md:ssä.
- Älä lisää NuGet-pakettia, jota arkkitehtuuri.md ei mainitse, kysymättä.
- Älä toteuta ei-tavoitteita (specin ja arkkitehtuuri.md:n Ei-tavoitteet), vaikka se tuntuisi avuliaalta.

## Milloin pysähdyt ja kysyt

Pysähdy ja kysy, jos:
- säännöllä ei ole Paikkaa domain.md:ssä
- spec on ristiriidassa domain.md:n, rajapinta.md:n tai ADR:n kanssa
- havainnot.md:n Avoimet-kohta tai *(oletus)*-sääntö koskee tehtävää, ja oletus ei riitä päätökseen
- kriteeriä ei voi ajaa testaus.md:n testiaineistosta
- askel vaatisi kirjoittamista oman roolin tai kerroksen ulkopuolelle
- ympäristö ei vastaa kuvausta: .NET 8 SDK puuttuu, haarat puuttuvat tai työpuu ei ole puhdas (versiohallinta.md, Repon alustus). Älä kierrä tätä muuttamalla `global.json`ia.
- tarkistus on punainen eikä syy ole omassa askeleessa

Kysymys kulkee aina ylöspäin: työntekijä kysyy johtajalta, ja johtaja kysyy ihmiseltä. Työntekijä ei kysy ihmiseltä suoraan.

## Tarkistuskomennot

Aja repon juuresta:

| Komento | Pitää tulostaa |
| --- | --- |
| `dotnet build` | `Build succeeded.` ja `0 Warning(s)`, `0 Error(s)` |
| `dotnet test` | `Failed: 0`. Ohitettuja (`Skipped`) saa olla vain testaus.md:n nimeämiä, syy mukana. |
| `dotnet format --verify-no-changes` | ei tulostetta, paluukoodi 0 |
| `dotnet test tests/Pelihuone.Api.Tests --filter "FullyQualifiedName~Spec001"` | specin kriteerit: `Failed: 0` (ks. testaus.md, Hyväksymiskriteerien ajo) |

## Definition of Done

Askel on valmis, kun kaikki nämä täyttyvät:
- [ ] askeleen "valmis kun" -ehto täyttyy (specin Tehtävät)
- [ ] askeleen kriteerit on ajettu, ja tuloste on commit-viestissä
- [ ] jokaisella askeleen säännöllä on testi, ja hylkäystapaus on testattu (testaus.md, Kattavuusmatriisi)
- [ ] katselmoija on palauttanut tyhjän löytölistan
- [ ] build, test ja format ovat vihreitä
- [ ] askel on yksi commit
- [ ] repossa ei ole mitään versiohallinta.md:n "Mitä ei repoon" -listalta
