# Sivujen dynaaminen data

![Index-app-db](https://github.com/TiViOpetus/NodeHarjoituksia/assets/24242044/95ee078d-cb41-4bc6-a355-d5abf2933c24)

Kotisivun renderöintiin tarvittavan datan hakemisessa tarvittava SQL-lause on määritelty tiedostossa `getPriceData.js`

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