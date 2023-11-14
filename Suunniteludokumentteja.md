# Sivujen dynaaminen data

Eri sivujen dynaaminen data luodaan `app.js`-tiedoston reitityslohkoissa. Tietojen hakemiseen on luotu erilliset moduulit, jotta työt voidaan jakaa useamman sovelluskehittäjän kesken siten, että kukin koodaa omaa tiedostoaan. Tällöin vältytään yhdistämisvirheiltä (merge conflict). Seuraavissa kaavioissa on kuvattu, mitä tiedostoja, Handlebars-paikkamerkkejä ja näkymiä tai tauluja tietojen tuottamiseen tarvitaan.

## Kotisivu 
Kotisivulla näkyy sähkön senhetkinen tuntihinta ja myöhemmin myös tiedot lämpötilasta ja tuulesta. Sivun alareunassa on selaimessa suoritettavalla koodilla toimiva kello ja kalenteri.

![image](https://github.com/TiViOpetus/NodeHarjoituksia/assets/24242044/1b20b506-93df-40e7-ac3b-10c26a8fd27c)

Kotisivun `index.handlebars` dynaaminen data tuotetaan alla olevan kaavion mukaisesti:

![Index-app-db](https://github.com/TiViOpetus/NodeHarjoituksia/assets/24242044/24fb51f9-d6e7-43aa-af75-dff451315e2f)


Kotisivun renderöintiin tarvittavan datan hakemisessa tarvittava SQL-lause on määritelty tiedostossa `getHomePageData.js`
Kyselyn SQL-lause on `'SELECT price FROM public.current_prices'`.

Kotisivun dynaaminen data renderöidään `app.js`-tiedostossa seuraavasti:

```javascript
// Route to home page 
app.get('/', (req, res) => {

    // Handlebars needs a key to show data on a page, json is a good way to send it
    let homePageData = {
        'price': 0,
        'wind': 0,
        'temperature': 0
    };

    cprice.getCurrentPrice().then((resultset) => {

        // Set the price value according to the query
        homePageData.price = resultset.rows[0]['price']

        // Render index.handlebars and send dynamic data to the page
        res.render('index', homePageData)
    })

```

Handlebars-tiedoston dynaaminen data on määritelty seuraavasti:

```handlebars
{{!-- Data rendered from app.js routes section --}}
<p>Tämä on testiaikainen kotisivu, jossa sähkön nykyinen tuntihinta tulee tietokannan näkymästä.</p>
<h1>Sähkö on nyt kallista</h1>
<h1 class="expensive">{{price}} snt/kWh</h1>
<h2>Tuuli {{wind}} m/s</h2>
<h2>Lämpötila {{temperature}}</h2>
```

## Sähkön hinta tunneittain -sivu

Sivulla on taulukko, jossa näkyvät seuraavien tuntien sähkön hinnat:

![image](https://github.com/TiViOpetus/NodeHarjoituksia/assets/24242044/20cdd741-8dfd-4948-a2ed-0ee8f732faf9)

![hourly-app-db](https://github.com/TiViOpetus/NodeHarjoituksia/assets/24242044/2bf702c8-dac2-4d0f-8a96-970fac4e0419)

Tämän sivun data saadaan näkymästä `hourly_page`. Näkymän kaikki rivit luetaan moduulin `getHourlyPageData.js` funktiolla `getCurrentPriceTable`. Tulokset renderöidään sivulle `app.js`-tiedoston reititysfuntkiolla `app.get(/hourly)` seuraavasti:

```javascript
app.get('/hourly', (req, res) => {

    // Data will be presented in a table. To loop all rows we need a key for table and for column data
    cpriceTable.getCurrentPriceTable().then((resultset) => {
        let tableData = resultset.rows
        let hourlyPageData = {
            'tableData': tableData
        };
        res.render('hourly', hourlyPageData)
    })
    
});
```
Handlebars-tiedoston dynaaminen data on määritelty seuraavasti:

```handlebars
<!-- Loop every item in tabledata list, tableData is the key for the list-->
    {{#each tableData}}

    <!-- Create a row and put values into columns according to keys hour and price-->
    <tr>
        <td>{{day}}</td>
        <td>{{hour}}</td>
        <td>{{price}}</td>
    </tr>
    {{!-- Loop must end with {{/each tag}}, btw this is a handlebars comment --}}
    {{/each}}
```

## Grafiikkasivu

![image](https://github.com/TiViOpetus/NodeHarjoituksia/assets/24242044/ed2bce0a-3f4b-43a8-8364-fa36c2c2b507)

Sivulla on pylväskaavio, joka näyttää kuluvasta hetkestä eteenpäin tiedossa olevat sähkön hinnat. Data saadaan seuraavan kaavion mukaisesti:

![graph-app-db drawio](https://github.com/TiViOpetus/NodeHarjoituksia/assets/24242044/262780f9-76df-44b8-8a2d-9afd6ebd88ee)

Tiedot saadaan näkymästä `hourly_page` kyselyllä `SELECT hour, price FROM public.hourly_page`. Kysely suoritetaan tiedoston `getBarChartData.js` koodin avulla. Koodi on tuotu `app.js`-tiedostoon vakioksi `cpriceChart`. Varsinainen funktio on `getCurrentPriceChartData`.

Reitityskoodi tiedostossa `app.js`näyttää seuraavalta:

```javascript
// Route to hourly chart page graph.handlebars
app.get('/graph', (req, res) => {
    cpriceChart.getCurrentPriceChartData().then((resultset) => {
        let xyData = resultset.rows

        // Create empty arrays for x-axis and y-axis data
        let xData = []
        let yData = []

        // Add values to those arrays in a loop
        for (i in xyData) {
            let xvalueStr = xyData[i]['hour'];

            // Time valuest must be converted to numbers for the chart to render
            let xvalue = Number(xvalueStr)
            xData.push(xvalue)

            // Price values are numbers so no need to convert
            let yvalue = xyData[i]['price'];
            yData.push(yvalue)
        }
        // Data will be presented in a bar chart. Data will be sent as JSON array
        xData = JSON.stringify(xData)
        yData = JSON.stringify(yData)

        // X-axis values are called hours and y-axis values prices in the handlebars file
        let chartPageData = { 'hours': xData, 'prices': yData };

        // Render and send dynamic data to the page 
        res.render('graph', chartPageData)
    });

```
Grafiikkasivun dynaamiset tiedot saadaan JavaScript koodiin upotetun handlebars-paikkamerkin avulla:
```handlebars
<script>
  const placeholder = document.getElementById('chartJSv4');
  const renderedHourArray = {{hours}};
  const renderedPriceArray = {{prices}};
```

## Sivujen koodin refaktorointi
Koodissa tehtiin rakenteellinen muutos, jossa kaikki hakufunktiot perustuvat yhteen asynkroniseen funktioon `getSqlData`. Funktio on määritelty tiedostossa `getPGData.js` Tulosjoukon saamiseen tarvittavat SQL-lauseet sijoitettiin suoraan reitityskoodiin `app.js`-tiedostossa. Uusi rakenne ilmenee seuraavasta kuvasta:

![Refaktoroitu](https://github.com/TiViOpetus/NodeHarjoituksia/assets/24242044/117eba8e-3cd6-441a-90a3-bcc169f339e9)

`app.sj`-tiedostossa tehdään kyselyt seuraavasti:

``` javascript
...
// Module to run queries
const query = require('./getPGData');
...
// Define a query to get current price from the DB
    const currentPriceQuery = 'SELECT price FROM public.current_prices';
    query.getSqlData(currentPriceQuery).then((resultset) => {

        // Set the price value according to the query (1st row, column price)
        homePageData.price = resultset.rows[0]['price']

        // Render index.handlebars and send dynamic data to the page
        res.render('index', homePageData)
    })
```
