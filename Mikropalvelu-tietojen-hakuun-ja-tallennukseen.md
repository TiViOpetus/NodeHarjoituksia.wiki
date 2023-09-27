# Mikropalvelu
Hintatietojen haku ja tallennus tietokantaan toteutetaan erillisellä mikropalvelulla, jossa hyödynnetään ajastinkirjastoa sekä PostgreSQL-kirjastoa.

## Ajastaminen
Eräs vaihtoehto julkaistujen sähkön hintatietojen hakemiseen haluttuun aikaan on **node-cron**-kirjasto. Sen syntaksi noudaattaa alunperin UNIX-käytöjärjestelmästä Linux-jakeluihin tuodun Crontab-ajastimen syntaksia. Seuraavissa koodikatkelmissa on esimerkkejä ajastusten toteuttamisesta.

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

Seuraavassa koodikatkelmassa on eräs ratkaisu tiedon hakemiseksi uudelleen, mikä sitä ei saada heti julkaisuhetken jälkeen:

```javascript
// Fetch data and try again in 5 minute intervals if an attempt fails

// Use a date variable to keep track of successfull data retrievals
let lastFetchedDate = '1.1.2023' // Initial value, in production use settings file

// Try to run an operation in 5 minute intervals from 3 to 4 PM
cron.schedule('*/5 15 * * *', () => {
    try {
        let timestamp = new Date() // Get the current timestamp
        let dateStr = timestamp.toLocaleDateString() // Take datepart of the timestamp

        // If the date of last sucessfull fetch is not the current day, get data
        if (lastFetchedDate != dateStr) {
            console.log('This is an attempt to run scheduled fetch operation');
            lastFetchedDate = dateStr // Set fetch date to current date

        }

        else {
            console.log('Data has been successfully retrieved earlier today')
        }
    }
        
    catch (error) {
        console.log('An error occurred, trying again in 5 minutes until 4 PM');
        
    }
});
```
## Aikakatkaisu
Tietoliikenteessä, esim. yhteydessä mikropalvelustamme porssisahko.net:n palveluun, saattaa tapahtua virheitä tai liikennekatkoksia. Tästä syystä on järkevää määritellä aikakatkaisu (timeout). Yritetään suorittaa operaatiota tietty aika. Jos operaatio ei onnistu, annetaan aikakatkaisu. Se on virhetilanne, johon voidaan reagoida. Ilman aikakatkausua, kun kyseessä on synkroninen operaatio, koko sovellus jumiutuu, mikäli yhteyttä ei saada muodostettua. Ajastetut pitkäkestoiset toiminnot kannattaa lisäksi määritellä asynkronisiksi. Seuraavassa esimerkissä on määritelty aikakatkaisu:

```javascript
// Construct 4 minutes timeout in ms because interval is 5 minutes
const maxDuration = 1000 * 60 * 4; 

// Create scheduled task recurring in 5 minut intervals
cron.schedule('0/5 15 * * *', async () => {
    try {
        // Create a timestamp for start time
        const startTime = Date.now();
        console.log('Started fetching prices');
    
        // If it takes more than 4 minutes throw timeout error
        if (Date.now() - startTime > maxDuration) {
            throw 'timeout';
        };
        
    }
    catch (error) {
        console.log('An error occured:', error);
    }
    
    });
```

# Tietokantayhteys

Haettava data tallennetaan tietokantaan. Seuraavassa esimerkissä on käytetty `pg-pool`-kirjastoa datan tallentamiseen. Kirjasto asennetaan komennolla `npm install pg-pool pg`. Tietokannan käyttäminen on varsin yksinkertaista, koska useiden yhtäaikaisten käyttäjien tukea ei tarvita. Sovellus itse kirjoittaa hintatiedot tietokantaan, eikä käyttäjä edes pääse ohjaamaan sovelluksen toimintaa. Seuraavassa koodikatkelmassa otetaan kirjasto käyttöön ja muodostetaan tietokantayhteys:

```javascript
// DATABASE OPERATIOS TO SAVE DATA FROM PORSSISAHKO.NET
// ====================================================

// LIBRARIES AND MODULES
const Pool = require('pg').Pool;

// Create a pool object with connection details, by default 10 concurrent users
const pool = new Pool({
    user: 'postgres', // In production always create a new user for the app
    password: 'Q2werty',
    host: '192.168.196.10', // Or localhost or 127.0.0.1 if in the same computer
    database: 'smarthome',
    port: 5432
});

```
Tiedon tallennus tapahtuu `pool`-olion `query`-metodin avulla. Metodi käyttää argumenttina SQL-lausetta ja siihen liittyviä arvoja. ES-moduulia käyttämällä tämä onnistuu suoraan: 

```javascript
// Insert a new record to hourly_price table, direct approach
let time = '2023-09-25T12:30:00Z'
let price = 0.03

pool.query('INSERT INTO public.hourly_price (timeslot, price) VALUES ($1, $2)', [time, price])

```
SQL-lause saattaa oll melko pitkä, jolloin sen ja siihen liittyvät arvot voi kirjoittaa erillisiin muuttujiin, jolloin koodista tulee luettavampaa. Sovelluksessamme voitaisiin käyttää pelkästään synkronisia operaatioita, koska yht'aikaisia käyttäjiä ei ole. Normaalisti kuitenkin pyritään kirjoittamaan  asynkronista koodia. Seuraavassa koodikatkelmassa on parannettu versio edellisestä:

```javascript
// Another way to write SQL clause and use asyncroneous operation

const sqlClause = 'INSERT INTO public.hourly_price (timeslot, price) VALUES ($1, $2) RETURNING *';
let values = ['2023-09-25T12:30:00Z', 0.03];

const res = await pool.query(sqlClause, values);
console.log('tallennettiin seuraavat tiedot', res.rows[0]);
``` 
`$1` ja `$2` ovat paikkamerkkimuuttujia `values`-muuttujan arvoille. INSERT-lauseeseen on myös lisätty komento `RETURNING *`, jolla saadaan näkymään tallennuksen tulosjoukon kaikki rivit. Kirjasto palauttaa tulosjoukon vektorimuodossa. Ensimmäinen tietue (rivi) on luettavissa `rows[0]`-ominaisuudesta. Sarakkeita voi käsitellä ominaisuudella `field[]`. Ensimmäinen sarake on `field[0]`. Sarakkeen nimen saa selville sarakkeen `name` ominaisuudesta, esim. `field[3].name`. Tulosjoukon rivimäärän puolestaan voi selvittää `rowCount`-ominaisuuden avulla. Jos tulosjoukko on tyhjä, rivimäärän arvona on `null`.

> :warning: `RETURNING`-komento ei kuulu standardoituihin SQL-komentoihin. PostgreSQL tukee sitä versiosta 11 alkaen.

Common JS -toteutuksessa joudutaan kirjoittamaan hieman lisää koodia. Hakukysely voidaan tehdä perinteisellä tavalla seuraavasti:

```javascript
// Define embedded SQL
let sqlClause = 'SELECT * FROM public.hourly_price'

// Define the query returning an error message or resultset
const query1 = pool.query(sqlClause, (error, results) => {
if (error) {
    throw error;
}
console.log(results.rows);
});
```
Vastaava asynkroninen Common JS -ratkaisu voisi olla seuraava: 

```javascript
// Another way to write SQL clause and use asyncroneous operation

const sqlClause = 'INSERT INTO public.test2_hourly_price (timeslot, price) VALUES ($1, $2) RETURNING *';
let values = ['2023-09-25T12:30:00Z', 0.03];

const res = await pool.query(sqlClause, values);
console.log('tallennettiin seuraavat tiedot', res.rows[0]);

```
Aikaisemmin rakennettiin koodi porssisahko.net-palvelun tietojen hakemiseen. Se tuotti JSON-objektin, jonka alku näyttää seuraavalta:
```javascript
{
  prices: [
    {
      price: -0.004,
      startDate: '2023-09-26T21:00:00.000Z',
      endDate: '2023-09-26T22:00:00.000Z'   
    },
```
Kun datan rakenne tunnetaan on helppo luoda vanhasta koodista oma kirjasto, jonka avulla tietojen noutaminen hoidetaan. Se voisi näyttää Common JS -toteutuksena seuraavalta:

```javascript
// LIBRARIES AND MODULES
// ---------------------

// The pg-pool library for PostgreSQL Server
const Pool = require('pg').Pool;

// The node-cron library to schedule API call to porssisahko.net
const cron = require('node-cron');

// Home made library to access price API from porssisahko.net
const getPrices = require('./getNewPrices');

// APP SETTINGS
// ------------

// Create a new pool for Postgres connections
const pool = new Pool({
  user: 'postgres', // In production allways create a new user for the app
  password: 'Q2werty',
  host: 'localhost', // Or localhost or 127.0.0.1 if in the same computer
  database: 'smarthome',
  port: 5432
});

// GET, PROCESS AND SAVE DATA
// --------------------------

// Use a date variable to keep track of successfull data retrievals
let lastFethcedDate = '1.1.2023'; // Initial value, in production use settings file

// Try to run an operation in 5 minute intervals from 3 to 4 PM
cron.schedule('*/5 14 * * *', () => {
  try {
    let timestamp = new Date(); // Get the current timestamp
    let dateStr = timestamp.toLocaleDateString(); // Take datepart of the timestamp

    // If the date of last sucessfull fetch is not the current day, fetch data
    if (lastFethcedDate != dateStr) {
      console.log('Started fething price data ');
      getPrices.fetchLatestPriceData().then((json) => {

        //loop trough prices data and pick starDate and price elements
        json.prices.forEach(async (element) => {
          let values = [element.startDate, element.price];

          // Build a SQL clauset to insert values into table
          const sqlClause = 'INSERT INTO public.hourly_price VALUES ($1, $2) ON CONFLICT DO NOTHING RETURNING *'; 
          // Function for running SQL operations asyncroneously
          const runQuery = async () => {
            let resultset = await pool.query(sqlClause, values);
            return resultset;
          }
          // Call queryfunction and echo results to console
          runQuery().then((resultset) => console.log(resultset.rows[0]))
        });
      });
      lastFethcedDate = dateStr; // Set fetch date to current date
      console.log('Fethed at', lastFethcedDate)
    } else {
      console.log('Data has been successfully retrieved earlier today');
    }
  } catch (error) {
    console.log('An error occurred, trying again in 5 minutes until 4 PM');
  }
});

```
> :warning: Palvelu palauttaa datan 48 tunnin ajanjaksolta. Tästä syystä päivittäinen haku saattaa tuottaa tietoja, jotka on jo tallennettu tietokantaan. Eheyssääntöjen mukaisesti samalle ajanhetkelle voi kuitenkin tallentaa hintatiedon vain kerran. Tämä aiheuttaa kyselyssä virhetilanteen. Jotta se ei aiheuttaisi sovelluksen kaatumista, siihen kannattaa varautua `INSERT`-lauseessa. Tavanomainen virheenkäsittely try-catch-rakenteen avulla ei välttämättä toimi oletetulla tavalla.

```javascript
sqlClause = 'INSERT INTO public.hourly_price VALUES ($1, $2) ON CONFLICT DO NOTHING RETURNING *`

```
Edellisen esimerkin ohjelma tulostaa konsolille seuraavan laisia tietoja:
```
PS C:\Users\MikaV\Documents\GitHub\NodeHarjoituksia> node .\microservice.js
Started fething price data 
Fethed at 27/09/2023
{ timeslot: 2023-09-28T19:00:00.000Z, price: '0.208' }
{ timeslot: 2023-09-28T11:00:00.000Z, price: '4.953' } 
{ timeslot: 2023-09-28T21:00:00.000Z, price: '-0.065' }
{ timeslot: 2023-09-28T20:00:00.000Z, price: '0.007' }
...
{ timeslot: 2023-09-28T18:00:00.000Z, price: '0.34' }
Data has been successfully retrieved earlier today
Data has been successfully retrieved earlier today
Data has been successfully retrieved earlier today
```
ESM-totetutus olisi hyvin suoraviivainen ja yksinkertainen. Valitettavasti yksinkertaiset ajastuskirjastot `node-cron` ja `node-scheduler` ovat CJS-kirjastoja. Toisessa tilanteessa tietokantaa voitaisiin käyttää seuraavasti. Huomaa, että kirjaston käyttökomento poikkeaa hieman dokumentaatiosta:
```javascript
// DATABASE OPERATIOS TO SAVE DATA FROM PORSSISAHKO.NET
// ====================================================

// LIBRARIES AND MODULES
import  pkg  from 'pg' // ATTENTION This is an ES Module
const {Pool} = pkg

// Create a pool object with connection details, by default 10 concurrent users
const pool = new Pool({
    user: 'postgres', // In production allways create a new user for the app
    password: 'Q2werty',
    host: 'localhost', // Localhost or 127.0.0.1 if in the same computer
    database: 'smarthome',
    port: 5432
})

// Insert a new record to hourly_price table, direct approach
let time = '2023-09-25T12:30:00Z'
let price = 0.03

pool.query('INSERT INTO public.hourly_price (timeslot, price) VALUES ($1, $2)', [time, price])

// Another way to write SQL clause and use asyncroneous operation

const sqlClause = 'INSERT INTO public.test2_hourly_price (timeslot, price) VALUES ($1, $2) RETURNING *';
let values = ['2023-09-25T12:30:00Z', 0.03];

const res = await pool.query(sqlClause, values);
console.log('tallennettiin seuraavat tiedot', res.rows[0]);
```
# Esimerkkidata 
Porssisahko.net:n rajapinnasta saatava data näyttää seuraavalta. Kysely näyttää tiedot 48 tunnilta:
```javascript
{
  prices: [
    {
      price: -0.004,
      startDate: '2023-09-26T21:00:00.000Z',
      endDate: '2023-09-26T22:00:00.000Z'   
    },
    {
      price: 0.053,
      startDate: '2023-09-26T20:00:00.000Z',
      endDate: '2023-09-26T21:00:00.000Z'
    },
    {
      price: 0.205,
      startDate: '2023-09-26T19:00:00.000Z',
      endDate: '2023-09-26T20:00:00.000Z'
    },
    {
      price: 0.346,
      startDate: '2023-09-26T18:00:00.000Z',
      endDate: '2023-09-26T19:00:00.000Z'
    },
    {
      price: 0.489,
      startDate: '2023-09-26T17:00:00.000Z',
      endDate: '2023-09-26T18:00:00.000Z'
    },
    {
      price: 0.632,
      startDate: '2023-09-26T16:00:00.000Z',
      endDate: '2023-09-26T17:00:00.000Z'
    },
    {
      price: 0.782,
      startDate: '2023-09-26T15:00:00.000Z',
      endDate: '2023-09-26T16:00:00.000Z'
    },
    {
      price: 0.746,
      startDate: '2023-09-26T14:00:00.000Z',
      endDate: '2023-09-26T15:00:00.000Z'
    },
    {
      price: 0.714,
      startDate: '2023-09-26T13:00:00.000Z',
      endDate: '2023-09-26T14:00:00.000Z'
    },
    {
      price: 0.644,
      startDate: '2023-09-26T12:00:00.000Z',
      endDate: '2023-09-26T13:00:00.000Z'
    },
    {
      price: 0.621,
      startDate: '2023-09-26T11:00:00.000Z',
      endDate: '2023-09-26T12:00:00.000Z'
    },
    {
      price: 0.62,
      startDate: '2023-09-26T10:00:00.000Z',
      endDate: '2023-09-26T11:00:00.000Z'
    },
    {
      price: 0.627,
      startDate: '2023-09-26T09:00:00.000Z',
      endDate: '2023-09-26T10:00:00.000Z'
    },
    {
      price: 0.608,
      startDate: '2023-09-26T08:00:00.000Z',
      endDate: '2023-09-26T09:00:00.000Z'
    },
    {
      price: 0.57,
      startDate: '2023-09-26T07:00:00.000Z',
      endDate: '2023-09-26T08:00:00.000Z'
    },
    {
      price: 0.423,
      startDate: '2023-09-26T06:00:00.000Z',
      endDate: '2023-09-26T07:00:00.000Z'
    },
    {
      price: 0.265,
      startDate: '2023-09-26T05:00:00.000Z',
      endDate: '2023-09-26T06:00:00.000Z'
    },
    {
      price: 0.093,
      startDate: '2023-09-26T04:00:00.000Z',
      endDate: '2023-09-26T05:00:00.000Z'
    },
    {
      price: -0.063,
      startDate: '2023-09-26T03:00:00.000Z',
      endDate: '2023-09-26T04:00:00.000Z'
    },
    {
      price: -0.246,
      startDate: '2023-09-26T02:00:00.000Z',
      endDate: '2023-09-26T03:00:00.000Z'
    },
    {
      price: -0.342,
      startDate: '2023-09-26T01:00:00.000Z',
      endDate: '2023-09-26T02:00:00.000Z'
    },
    {
      price: -0.374,
      startDate: '2023-09-26T00:00:00.000Z',
      endDate: '2023-09-26T01:00:00.000Z'
    },
    {
      price: -0.403,
      startDate: '2023-09-25T23:00:00.000Z',
      endDate: '2023-09-26T00:00:00.000Z'
    },
    {
      price: -0.38,
      startDate: '2023-09-25T22:00:00.000Z',
      endDate: '2023-09-25T23:00:00.000Z'
    },
    {
      price: -0.25,
      startDate: '2023-09-25T21:00:00.000Z',
      endDate: '2023-09-25T22:00:00.000Z'
    },
    {
      price: -0.167,
      startDate: '2023-09-25T20:00:00.000Z',
      endDate: '2023-09-25T21:00:00.000Z'
    },
    {
      price: -0.076,
      startDate: '2023-09-25T19:00:00.000Z',
      endDate: '2023-09-25T20:00:00.000Z'
    },
    {
      price: -0.002,
      startDate: '2023-09-25T18:00:00.000Z',
      endDate: '2023-09-25T19:00:00.000Z'
    },
    {
      price: 0.001,
      startDate: '2023-09-25T17:00:00.000Z',
      endDate: '2023-09-25T18:00:00.000Z'
    },
    {
      price: 0.001,
      startDate: '2023-09-25T16:00:00.000Z',
      endDate: '2023-09-25T17:00:00.000Z'
    },
    {
      price: 0,
      startDate: '2023-09-25T15:00:00.000Z',
      endDate: '2023-09-25T16:00:00.000Z'
    },
    {
      price: 0,
      startDate: '2023-09-25T14:00:00.000Z',
      endDate: '2023-09-25T15:00:00.000Z'
    },
    {
      price: 0,
      startDate: '2023-09-25T13:00:00.000Z',
      endDate: '2023-09-25T14:00:00.000Z'
    },
    {
      price: 0.001,
      startDate: '2023-09-25T12:00:00.000Z',
      endDate: '2023-09-25T13:00:00.000Z'
    },
    {
      price: 0.001,
      startDate: '2023-09-25T11:00:00.000Z',
      endDate: '2023-09-25T12:00:00.000Z'
    },
    {
      price: 0.014,
      startDate: '2023-09-25T10:00:00.000Z',
      endDate: '2023-09-25T11:00:00.000Z'
    },
    {
      price: 0.118,
      startDate: '2023-09-25T09:00:00.000Z',
      endDate: '2023-09-25T10:00:00.000Z'
    },
    {
      price: 0.21,
      startDate: '2023-09-25T08:00:00.000Z',
      endDate: '2023-09-25T09:00:00.000Z'
    },
    {
      price: 0.248,
      startDate: '2023-09-25T07:00:00.000Z',
      endDate: '2023-09-25T08:00:00.000Z'
    },
    {
      price: 0.233,
      startDate: '2023-09-25T06:00:00.000Z',
      endDate: '2023-09-25T07:00:00.000Z'
    },
    {
      price: 0.13,
      startDate: '2023-09-25T05:00:00.000Z',
      endDate: '2023-09-25T06:00:00.000Z'
    },
    {
      price: 0.001,
      startDate: '2023-09-25T04:00:00.000Z',
      endDate: '2023-09-25T05:00:00.000Z'
    },
    {
      price: -0.062,
      startDate: '2023-09-25T03:00:00.000Z',
      endDate: '2023-09-25T04:00:00.000Z'
    },
    {
      price: -0.167,
      startDate: '2023-09-25T02:00:00.000Z',
      endDate: '2023-09-25T03:00:00.000Z'
    },
    {
      price: -0.148,
      startDate: '2023-09-25T01:00:00.000Z',
      endDate: '2023-09-25T02:00:00.000Z'
    },
    {
      price: -0.083,
      startDate: '2023-09-25T00:00:00.000Z',
      endDate: '2023-09-25T01:00:00.000Z'
    },
    {
      price: -0.001,
      startDate: '2023-09-24T23:00:00.000Z',
      endDate: '2023-09-25T00:00:00.000Z'
    },
    {
      price: 0.03,
      startDate: '2023-09-24T22:00:00.000Z',
      endDate: '2023-09-24T23:00:00.000Z'
    }
  ]
}
```