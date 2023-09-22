# Mikropalvelu
Hintatietojen haku ja tallennus tietokantaan toteutetaan erillisellä mikropalvelulla, jossa hyödynnetään ajastinkirjastoa sekä PostgreSQL-kirjastoa.

## Ajastaminen
Eräs vaihtoehto julkaistujen sähkänhintatietojen hakemiseen haluttuun aikaan on **node-cron**-kirjasto. Sen syntaksi noudaattaa alunperin UNIX-käytöjärjestelmästä Linux-jakeluihin tuodun Crontab-ajastimen syntaksia. Seuraavissa koodikatkelmissa on esimerkkejä ajastusten toteuttamisesta.

```javascript
/* A MICROSERVICE FOR SCHEDULING DATA IMPORTS FROM PORSSISAHKO.NET API 
New data is available daily at 12.00 UTC 14.00 localt time or 15.00 when
daylight saving time or summer time is on. */

// LIBRARIES AND MODULES

const cron = require('node-cron') // The scheduling library

// Run a function every day at 15:30 
cron.schedule('30 15 * * *', () => {
    console.log('This will be executed daily at 15:30')
});
```
Esimerkin koodissa ajastimelle annetaan merkkijono, joka on muotoa `min h pv kk viikonpäivä` Tähdellä `*` merkitty ajanhetki voi olla mikä tahansa. Merkkijonon ensimmäiseksi tiedoksi voi halutessaan lisätä sekunnit, mutta ajastimet eivät käytännössä sovellu tiheisiin tai erittäin tarkasti tiettynä aikana suoritettaviin tehtäviin. Siksi oletuksena pienin aikayksikkö on minuutti. Esimerkin merkkijonon malli (string pattern) `30 15 * * *` asettaa minuttien arvoksi 30 ja tuntien arvoksi 15. Päivä, kuukausi ja viikonpäivä saavat olla mitä tahansa. `*` on yleisesti käytetty mitä tahansa merkkijonoa tarkoittava lyhenne eli ns. jokerimerkki (wild char).

Arvoksi voi myös antaa listan pilkkuja käyttämällä tai välin tavuviivan avulla. `/`-merkillä voi määritellä toistoja.

Kerran minuutissa suoritettava ajastus tehdään määrittelemällä kaikkiin aikayksiköihin `*`

```javascript
// A test to check sceduler: run it every minute
cron.schedule('* * * * *', () => {
    console.log('This will be executed every minute')
});
```
Tunneittain suoritettava ajastin voidaan tehdä seuraavasti:

```javascript
// A test to check sceduler: run it every hour
cron.schedule('0 * * * *', () => {
    console.log('This will be executed every hour')
});
```
Merkkijonomallia kannattaa usein lukea oikalta vasemmalle: kaikkina viikonpäivinä, kaikkina kuukausina, kaikkina päivinä, kaikkina tunteina , kun minuutit ovat 00. Sallittuja arvoja ovat

* sekunnit ja minuutit 0-59
* tunnit 0 - 23
* päivät 1 - 31
* kuukaudet 1 - 12
* viikonpäivät 0 - 7, jossa 0 ja 7 on sunnuntai


Viiden minuutin välein suoritettava ajastin näyttäisi seuraavalta:

```javascript
// A test to check sceduler: run it every 5 minutes
cron.schedule('*/5 * * * *', () => {
    console.log('This will be executed 5 minutes interval')
});
```
Tiettyinä tunteina suoritettavat operaatiot voitaisiin ajastaa seuraavasti:

```javascript
// Running the task every full hour according to a list
cron.schedule('0 15,19,22 * * *', () => {
    console.log("This will be executed at 3, 7 and 10 o'clock PM")
});
```
Jos on tarpeen suorittaa operaatio tasatunnein tietyllä aikavälillä, voi käyttää seuraavaa muotoa:

```javascript
// Runnig the task hourly between 15 and 20
cron.schedule('0 15-20 * * *', () => {
    console.log("This will be executed every hour from 3 to 8 o'clock PM")
});
```
Ajastetut operaatiot voivat myös epäonnistua. Siitä syystä on hyvä käyttää aina virheenkäsittelyrakennetta ajastusfunktion sisällä:

```javascript
// Use error handling when running a task
cron.schedule('30 15 * * *', () => {
    try {
        console.log('This will be executed daily at 15:30')}
    catch (error) {
        console.log('An error occurred') }
    });
```
Virheiden seurantaan voi määritellä globaalin muuttujan, johon virhetieto tallennetaan. Joskus halutaan, että virhetieto tallennetaan levylle, esim. lipputiedoston muodossa. Tällöin luodaan erillinen tiedosto, esim. `error.lck`, mikäli virhe tapahtuu. Kun virhe poistuu, tiedosto poistetaan tiedostojärjestelmästä. Tällä saavutetaan se, että tieto virheestä säilyy myös ohjelman suorituksen päätyttyä. (Esim. VMWare tekee näin). Jos virheet ovat yleisiä, käytetään usein virhelaskureita, jolloin voidaan seurata sitä kuinka monta yritystä tarvittiin, ennen kuin operaatio onnistui. Laskuria käyttämällä voidaan helposti toteuttaa aikakatkaisutoiminto (timeout). Esim. jos virhelaskurin arvoksi tulee 1000, lopetetaan yrittäminen ja annetaan siitä erillinen virheilmoitus.