# Ideasta toimivaksi koodiksi
Monimutkaista ongelmaa kannattaa ratkoa pieninä paloina. Rakennetaan yksikertaisia funktioita, jotka hoitavat yhden toiminnon kerrallaan. Myöhemmin niitä on helppo yhdistää suuremmaksi kokonaisuudeksi. Viimeisenä vaiheena tulevat funktioiden ja asetusten koostamiset luokkien metodeiksi ja luokkien tallentaminen uudelleen käytettäväksi moduuliksi.

Seuraavassa esimerkissä lähdetään rakentamaan **Ilmatieteen laitoksen** aika-arvo-parien lataamista sovellukseemme. Tavoitteena on luoda funktio, jonka avulla data saadaan luettua Ilmatieteen laitoksen avoimen datan rajapinnan kautta. **PostMan**-sovelluksella tehtyjen testien avulla saatiin selville kyselyiden rakenne ja niiden tuottama data. Tämän lisäksi ohjelma tarjoaa koodikatkelmia eri ohjelmointikielillä, joita käyttämällä tarvittajva data saadaan haettua. Niistä voi valita itselleen sopivimman. **NPM**:n sivuilta voi selvittää, mitkä kirjastot ovat aktiivisessa kehittämisvaiheessa tai jo vanhentuneita.

![image](https://github.com/TiViOpetus/NodeHarjoituksia/assets/24242044/e37c95d9-de9b-4360-8772-ecb3e1ebb7f9)

Seuraavassa Hailuodon säädatan hakemiseen tarvittava koodi ohjelman **Code snippet**-ruudusta luettuna:

```javascript
const axios = require('axios');

let config = {
  method: 'get',
  maxBodyLength: Infinity,
  url: 'https://opendata.fmi.fi/wfs/fin?service=WFS&version=2.0.0&request=GetFeature&storedquery_id=fmi::observations::weather::timevaluepair&place=Hailuoto&parameters=t2m,ws_10min',
  headers: { }
};

axios.request(config)
.then((response) => {
  console.log(JSON.stringify(response.data));
})
.catch((error) => {
  console.log(error);
});
```

## Moduuli tehtävän ratkaisemiseen

Postman-koodi antaa hyvän lähtökohdan oman koodin kirjoittamiseen. Se voisi näyttää esim. seuraavalta:

```javascript
// A MODULE FOR FETCHING FMI OBSERVATIONS AND FORECASTS
// AND SAVING RETRIEVED DATA TO A DATABASE
// ====================================================

// LIBRARIES AND MODULES
// ---------------------

// Axios for using http or https requests to get data
const axios = require('axios');

// Camaro to parse and beautify XML data
const { transform, prettyPrint } = require('camaro');

// XML URLS AND PARSING TEMPLATES
// -----------------------------

// Axios configuration template for HTTP and HTTPS get operations
const axiosConfig = {
  method: 'get',
  maxBodyLength: 'infinity',
  url: '',
  headers: {},
};

// Camaro template for parsing WFS data in XML format -temperature
const temperatureTemplate = [
  'wfs:FeatureCollection/wfs:member/omso:PointTimeSeriesObservation/om:result/wml2:MeasurementTimeseries/wml2:point/wml2:MeasurementTVP',
  {
    timeStamp: 'wml2:time',
    temperature: 'number(wml2:value)',
  },
];

// Url to use when fethcing temperature data
const temperatureUrl =
  'https://opendata.fmi.fi/wfs/fin?service=WFS&version=2.0.0&request=GetFeature&storedquery_id=fmi::observations::weather::timevaluepair&place=Turku&parameters=t2m';
```
## Funktioita osatehtävien ratkaisemiseksi

Koodiin voi lisätä jo aiemmin tehdystä `pickTimeValuePairs.js`-moduulista funktion, jolla saatiin muutettua XML-muotoinen data objektivektoriksi. Koodi oli seuraava:

```javascript
// FUNCTIONS TO GET AND PARSE FMI DATA
// -----------------------------------

/**
 * Async function to convert XML data to an array of JS-objects
 * @summary Returns an array of JS-objects from given XML according to a template
 * @param {str} xmlData The xml string to be converted
 * @param {[obj]} template instruction how to convert containing structure and tags
 * @return {[obj]} JS-objects containing element names and values in correct datatype
 */
const xml2objectArray = async (xmlData, template) => {
  const result = await transform(xmlData, template);
  return result;
};
```
Yhdistämällä tämä Postmanin tuottamaan **Axios**-koodiin päästään esim. seuraavaan koodiin:

```javascript
// Get WFS data from FMI and convert it to an array of time-value-pairs
// --------------------------------------------------------------------

// Set the URL of the end point in Axios configuration
axiosConfig.url = temperatureUrl;

// Call Axios request to get data (and show it)

axios.request(axiosConfig).then((response) => {
  // If promise has been fulfilled convert data to an array
  // XML is in the data portion (ie. body) of the response
  xml2objectArray(response.data, temperatureTemplate)
    .then((result) => {
      // Loop the array and insert values into table
      result.forEach((element) => {
        let values = [element.timeStamp, element.temperature];
        console.log(values);
      });
    })
    .catch((error) => {
      // if rejected handle the error
      console.log(error);
    });
});
```
Konsolitulostuksen tilalle voi jo ruveta miettimään SQL-lauseen muodostamista `microservice.js`-moduulista lytyvän koodin perusteella.

> :warning: Erilaisten työkalujen kuten postmanin tai tekoälysovellusten tuottamassa koodissa voi olla virheitä tai ylimääräistä koodia. Esim. postman lisää koodiin tarpeettoman ja itse asiassa haitallisen `JSON.stringify(response.data)`-funktion. Ilman muunnosta koodi toimii halutulla tavalla.

> 🦺 Harjoitus: lisää tarvittava koodi tietokantaan tallennusta varten

## Ratkaisujen yhdistäminen monimutkaisemmaksi funktioksi

Seuraavana askeleena koodin refaktoroinnissa voisi olla uuden funktion rakentaminen, joka suorittaa molemmat tehtävät: hakee datan ja muuntaa sen tietokantaan sopivaan muotoon. Se myöskin lisää tiedon minkä sääaseman datasta on kyse. Koodi voisi näyttää vaikkapa seuraavalta:

```javascript
// This function combines fething and transforming
const getTimeValuePairs = (place, url, template) => {
  axiosConfig.url = url; // Set the Axios URL
  axios
    .request(axiosConfig) // Make the request
    .then((response) => {
      // If promise has been fulfilled convert data to an array
      // XML is in the data portion (ie. body) of the response
      xml2objectArray(response.data, template)
        .then((result) => {
          // Loop the array and insert values into table
          result.forEach((element) => {
            let values = [place, element.timeStamp, element.temperature];
            console.log(values);
          });
        })

        .catch((error) => {
          // if rejected handle the error
          console.log(error);
        });
    });
};

// And a quick test for the function
getTimeValuePairs('Turku', temperatureUrl, temperatureTemplate);
```

## Asetusten ja funktioiden pakkaaminen luokaksi

Edellisten esimerkkien koodi ei ole kuitenkaan vielä tarpeeksi yleispätevä kaikkien sääasemien tietojen hakemiseksi. Yhtenä ratkaisuna saattaisi olla luokka, jonka olionmuodostimelle annetaan argumenteiksi paikkakunta, halutun säätiedon koodi sekä sen nimi tietokantaan tallennusta varten.
Seuraavassa koodikatkelmassa on hahmoteltu luokkaa ja sen metodeja:

```javascript
// A class for creating various weather objects containing URL and template
class WeatherObservationTimeValuePair {
  constructor(place, parameterCode, parameterName) {
    this.place = place;
    this.parameterCode = parameterCode;
    this.parameterName = parameterName
   
    // Creates an URL combining predefined query and place and parametercode like t2m (temperature)
    this.url =
      'https://opendata.fmi.fi/wfs/fin?service=WFS&version=2.0.0&request=GetFeature&storedquery_id=fmi::observations::weather::timevaluepair&place=' +
      place +
      '&parameters=' +
      parameterCode;

    // Constant XML path to the begining of time-value-pairs
    this.WFSPath =
      'wfs:FeatureCollection/wfs:member/omso:PointTimeSeriesObservation/om:result/wml2:MeasurementTimeseries/wml2:point/wml2:MeasurementTVP';
    
    // Names for the columns of the resultset
    let names = { timeStamp: 'wml2:time', value: 'number(wml2:value)' };

    // Change the name of the key value to the given parameter name
    names[this.parameterName] = names['value']
    delete names['value'] // Must be removed

    // Create a template for Camaro transformations
    this.xmlTemplate = [
      this.WFSPath,
      names,
    ];

    this.axiosConfig = {
        method: 'get',
        maxBodyLength: 'infinity',
        url: this.url,
        headers: {},
      };
  }
  
  // A method to test that weather data is available in a correct form
  getFMIDataAsXML() {
    axios.request(this.axiosConfig).then((response) => {
        console.log(response.data)
  })
}}
```

Luokkaa on testattu seuraavalla pikatestillä ja havaittu sen palauttavan oikeat tiedot:

```javascript
const timeValuePair = new WeatherObservationTimeValuePair('Turku', 't2m', 'temperature');
console.log(timeValuePair.url)
console.log(timeValuePair.xmlTemplate)
timeValuePair.getFMIDataAsXML()
```
> 🦺 Harjoitus: lisää aiemmat funktiot luokan metodeiksi ml. tietokantaan tallennus.

| parameterCode | tieto |
|---|---|
t2m | Lämpotila
ws_10min | 10 minuutin keskituuli
wd_10min | 10 minuutin keskituulen suunta
