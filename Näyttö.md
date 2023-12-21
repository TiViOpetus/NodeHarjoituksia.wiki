# Ohelmistokehitystiimin jäsenenä toimiminen

Näyttö arvioidaan haastattelemalla ja erilliseen **github-repositorioon** tallennetun koodin ja projektisuunnitelman avulla. Näyttö tehdään ryhmänä, koska keskeisin arvioitava asia on tiimissä ja tiiminä toimiminen. Näyttö kattaa myös ohjelmointi-osan kehitystiimin jäsenenä toimimisen.

Tutkinnon perusteissa olevat arvioitavat asiat:
 
* Opiskelija kommunikoi asiakkaan kanssa
* selvittää kehitystiimin kanssa asiakkaan tarpeet
* viestii tekniset asiat asiakaslähtöisesti
* osallistuu version katselmointiin

* Opiskelija suunnittelee ohjelmiston toteutuksen
* asettaa kehitystiimin kanssa toteutettavat toiminnot tärkeysjärjestykseen
* jakaa kehitystiimin kanssa toteutettavat toiminnot tehtäviksi
* suunnittelee ja arvioi kehitystiimin kanssa tehtävien toteuttamista

Näyttötehtävässä on sanallinen kuvaus siitä, mitä asiakas haluaa. Tarkempia tietoja saa kysymällä opettajalta, joka edustaa tilaajaa. Katselmointi tehdään esittelemällä jokin moduuli tai luokka, jonka on itse kirjoittanut ja testannut. Tämä pitää myös kirjata **projektiin** joka on tallennettu githubiin. Projektiin määritellään tarvittavat tehtävät ja kuka tehtävän hoitaa.

![image](https://github.com/TiViOpetus/NodeHarjoituksia/assets/24242044/c9bf7257-5622-4e26-9efe-9761cfaccdc5)

## Asiakkaan tarpeet
Asiakas haluaa, että **SmartHome**-sovellukseen tulee sivu, joka ennustaa sähkön hintaa 12 tuntia eteenpäin säätietojen perusteella. Säätiedot saadaan olemassa olevan koodin perusteella, mutta tietokantaan tarvitaan lisää tauluja ja näkymiä ennusteen tekemiseen. Kehitystiimi luo ennustamista varten tekoälyä hyödyntävän moduulin, jota käyttämällä ennustetaulukko saadaan luotua ja näytettyä se sovelluksen web-sivulla. Tekoälykirjastona käytetään `brain.js`-kirjastoa. Suunnitteluvaiheessa voi myös kokeilla ja arvioida ennusteiden luotettavuutta **Orange Datamaining**-sovelluksen työkaluilla.

Kirjaston käyttöön tututustumme vuoden vaihteen jälkeen tekemällä erillisen harjoituksen, jossa luodaan jokin ennustemalli ja testataan sen toimintaa.

![image](https://github.com/TiViOpetus/NodeHarjoituksia/assets/24242044/caa2cf72-809b-4610-81ee-ee1cd299e08b)


### Sääennustetiedot
Pääosa Suomen väestöstä on keskittynyt suuriin kaupunkeihin ja niiden ympäristöön. Yksi merkittävimmistä sähkön hintaan vaikuttavista tekijöistä on lämmitystarve. Sähkön hintakehityksen kuvaajia tutkimalla nähdään, että sähkön hinnassa ja kulutuksessa on piikkejä, jotka sijoittuvat aamulla 8 - 9 välille ja 16 - 19 väliseen aikaan. Arkipäivisin kulutus on viikonloppuja suurempaa. Asiakas haluaa, että sovellus hakee lämpötilaennusteet suurimmista kaupungeista:

* Helsinki
* Turku
* Tampere
* Oulu

Pääosa sähkön hintaa laskevasta tuulivoimasta tuotetaan pohjanlahden rannikolla sijaitsevissa tuulivoimaloissa. Ohjelmointitiimi selvittää Tuulivoimayhdistyksen nettisivujen (https://tuulivoimayhdistys.fi/tuulivoima-suomessa/kartta) avulla vähintään 4 sääasemaa, joista saadaan tuulivoiman tärkeimpien tuotantoalueiden tuulitiedot.

![image](https://github.com/TiViOpetus/NodeHarjoituksia/assets/24242044/62e323d9-8052-494d-97a0-526a9b4537e5)


Tekoälynä käytetään `brain.js`-kirjaston **neuroverkkoa**, jolle opetusaineistona annetaan seuraavat tiedot:

* kellon aika
* viikon päivä
* lämpötila
* tuulen nopeus
* sähkön tuntihinta

Lämpö- ja tuulitietojen tulee olla vähintään 4:ltä paikkakunnalta.

## Tietovarastot

* Opiskelija kehittää ohjelmiston toimintalogiikkaa ja tietovarastoyhteyksiä
* kehittää ohjelmiston toimintalogiikkaa
* valitsee ohjelmistoon sopivan tietovaraston
* toteuttaa yhteyden tietovarastoon
* hyödyntää rajapintoja ja käsittelee tietoa
* arvioi ohjelmiston tietoturvaa

Osaaminen näytetään luomalla tarvittavat taulut ja näkymät PostgreSQL-tietokantaan, tallentamalla Ilmatieteen laitoksen ennustedataa tietokantaan ja lukemalla dataa näkymästä tai tauluista siten, että tekoälykirjasto pystyy ennustamaan tuntihinnan. Koska sääennusteita päivitetään tunneittain, ennustetauluihin pitää tallentaa päivityksen päivämäärä ja kellonaika. Tietoturvan arviointi tehdään tiimiä haastattelemalla.

## Versiohallinta ja julkaiseminen

* Opiskelija versioi ja julkaisee ohjelman
* käyttää versionhallintaa
* liittää ohjelman osan olemassa olevaan versioon
* julkaisee ohjelman tuotantoympäristöön

Versiohallinta hoidetaan **git**:n Github:n avulla. Näytölle luodaan oma repositorio tai sen voi tehdä syksyn harjoituksen repositorioon. Jos luodaan uusi repositorio, siihen tuodaan syksyn harjoituksen aikana kirjoitettu koodi `main`-haaraan. Sen jälkeen luodaan `naytto`-haara, johon kirjoitetaan näytön vaatima ohjelmakoodi ja tietokantaobjektien luontiskriptit SQL-kielellä. Ohjelma julkaistaan Githubissa, vaikka harjoittelemme myös **Docker**-kontin luomisen sovelluksesta. Se ei kuitenkaan kuulu näyttöön.

