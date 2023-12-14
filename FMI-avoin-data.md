# WFS-pohjaisen datan käyttö
Ilmatieteen laitos on luonut oman järjestelmänsä pääasiassa paikkatietosovelluksia ajatellen. Säätiedot ovat luonteeltaan paikallisia jolloin EU:n Inspire ohjelman mukaisesti data palautetaan ensi sijaisesti avoimien paikkatietostandardien mukaisessa muodossa. Valitettavasti useimmat työkalut, jotka on tehty hyödyntämään Ilmatieteen laitoksen aineistoja, eivät enää toimi odotetulla tavalla. Siksi joudumme rakentamaan oman työkalun datan hakemiseen. WFS-palvelu voi palauttaa dataa useammassa eri formaatissa. Ilmatieteen laitos on päätynyt käyttämään XML-pohjaista **GML**-rakennetta (Geography Markup Language). 

## Extensible Markup Language XML
XML on rakenteellisen tiedon ja rakenteellisten dokumenttien käsittelyyn suunniteltu kuvauskieli. Se kehitettiin organisaatioiden väliseen tietojen siirtoon ja tarkoituksena oli luoda kevyempi vaihtoehto aiemmin käytetyille EDIFact-sanomille. Ajatuksena oli mahdollistaa erilaisten tietojen, kuten rahtikirjojen ja laskujen sähköinen siirto organisaatioiden välillä. Hyper Text Markup Language, HTML on XML:n erityssovellus web-sivujen rakenteiden kuvaamiseen. HTML ei ole täysin puhdas XML-ratkaisu, mutta XHTML-mahdollistaa sivujen tuottamisen puhtaasti XML-sääntöjen mukaisesti.

XML-tiedonsiirtoon voidaan käyttää varsinaisen `.xml`-datatiedoston lisäksi `.dtd`-tiedostoja (Document Type Definition) kuvaamaan dokumentin sisältöä ja sallittuja tietotyyppejä. Nykyisin siihen käytetään pääasiassa `.xsd`-tiedostoja (XML Schema Definition), jotka määrittelevät käytettävän nimiavarauuden, dokumentin rakenteen ja elementtien tiedot tarkemmin kuin `.dtd`-tiedostossa.

Seuraavassa esimerkissä on XML-muotoista dataa, jonka rakenne on määritelty `smarthome.xsd`-skeematiedostossa.
```xml
<?xml version="1.0" encoding="UTF-8"?>
<?xml-model href="smarthome.xsd" type="application/xml" schematypens="http://www.w3.org/2001/XMLSchema"?>

<pageData>
    <entry>
        <timeStamp>2023-11-03T13:00:00Z</timeStamp>
        <price>2.07</price>
        <temperature>-1.2</temperature>
        <windSpeed>4.8</windSpeed>
    </entry>
    <entry>
        <timeStamp>2023-11-03T14:00:00Z</timeStamp>
        <price>2.20</price>
        <temperature>-1.0</temperature>
        <windSpeed>5.5</windSpeed>
    </entry>
    <entry>
        <timeStamp>2023-11-03T15:00:00Z</timeStamp>
        <price>1.83</price>
        <temperature>-0.3</temperature>
        <windSpeed>7.1</windSpeed>
    </entry>
</pageData>
```
Tiedoston tagit muodostava sisäkkäisiä elementtejä. Tiedostossa on taulun tai näkymän data: `pageData` on koko taulun sisältö. Yksittäinen rivi on `entry`-elementissä, jonka sisällä ovat sarakkeiden tiedot omina elementteinään.

Hyvin rakennetussa sovelluksessa elementtien rakenne ja käytetyt tietotyypit ilmenevät skeematiedostosta. Edellisen tiedoston alussa on viittaus tiedostoon `smarthome.xsd`, jonka määritykset ovat seuraavat:

```xsd
<!-- This is an example schema describing names and datatypes of valid XML file-->
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">

    <!-- Define the root element-->
    <xs:element name="pageData"></xs:element>

    <!-- Define the structure and datatypes for page data entity: contains several entries (rows)-->
    <xs:complexType name="pageData">
        <xs:sequence>
            <xs:element name="entry"></xs:element>
        </xs:sequence>
    </xs:complexType>

    <!-- Define the structure and datatypes for entry (a single row)-->                
    <xs:element name="entry">
        <xs:complexType>
            <xs:sequence>
                <xs:element name="timeStamp" type="xs:string"></xs:element>
                <xs:element name="price" type="xs:decimal"></xs:element>
                <xs:element name="temperature" type="xs:decimal"></xs:element>
                <xs:element name="windSpeed" type="xs:decimal"></xs:element>
            </xs:sequence>
        </xs:complexType>
    </xs:element>

</xs:schema>
```
Skeematiedostossa on määritelty elementtien nimet ja yksinkertaiset tietotyypit, kuten `xs:string` tai `xs:decimal`. Toistettavat tiedot on määritelty rakenteellisiksi tietotyypeiksi `xs:complexType`-asetuksella. `xs:sequence` viittaa toistuvaan tietoon.

> :bulb: Edellisessä esimerkissä käytettiin pelkästään elementtien arvoja. Elementillä voi olla myös attribuutteja `<entry place="turku">` Ne eivät kuitenkaan tue rakenteellista tietoa, joten useimmissa tapauksissa on järkevintä käyttää arvoja.



### XML-datan muuntaminen JSON-muotoon JavaScript-koodissa

XML-muoto ei useinkaan ole sopiva datan joustavaan käsittelyyn ja usein tehdään muunnos johonkin helpommin hyödynnettävään muotoon. Muunnos voidaan tehdä joko tietokannassa tai sovelluksessa. Seuraavassa esimerkissä sovellus muuntaa tiedot JavaScript-objekteista koostuvaksi vektoriksi:

```javascript
// EXAMPLE HOW TO CONVERT XML TO JS OBJECTS USING CAMARO LIBRARY
// IT HAS BEEN CHOSEN AS AN EXAMPLE DUE TO ITS SPEED
// =======================================================

// LIBRARIES AND MODULES TO IMPORT
// -------------------------------

// Camaro offers functions for transofming and beautifying XML
const { transform, prettyPrint } = require('camaro');

// Example data stored directly to a variable
const xmlData = `
<pageData>
<entry>
    <timeStamp>2023-11-03T13:00:00Z</timeStamp>
    <price>2.07</price>
    <temperature>-1.2</temperature>
    <windSpeed>4.8</windSpeed>
</entry>
<entry>
    <timeStamp>2023-11-03T14:00:00Z</timeStamp>
    <price>2.20</price>
    <temperature>-1.0</temperature>
    <windSpeed>5.5</windSpeed>
</entry>
<entry>
    <timeStamp>2023-11-03T15:00:00Z</timeStamp>
    <price>1.83</price>
    <temperature>-0.3</temperature>
    <windSpeed>7.1</windSpeed>
</entry>
</pageData>
`
// Template is a set of conversion instructions 
const template = ['pageData/entry',
{
    time: 'timeStamp',
    price: 'number(price)',
    temperature: 'number(temperature)',
    windSpeed: 'number(windSpeed)'
}];

(async function () {
    const result = await transform(xmlData, template);
    console.log(result)
})()
```
Tulosjoukko näyttää seuraavalta:

```javascript
[
  {
    time: '2023-11-03T13:00:00Z',
    price: 2.07,
    temperature: -1.2,
    windSpeed: 4.8
  },
  {
    time: '2023-11-03T14:00:00Z',
    price: 2.2,
    temperature: -1,
    windSpeed: 5.5
  },
  {
    time: '2023-11-03T15:00:00Z',
    price: 1.83,
    temperature: -0.3,
    windSpeed: 7.1
  }
]
```
Tuloksista on tämän jälkeen helppo lähteä hakemaan haluttuja arvoja, esim. seuraavalla tavalla: `console.log('Temperature on 3rd entry is', result[2].temperature)`

Async-Await-rakennetta käyttävien funktioiden kirjoittaminen vaatii tarkkuutta. Edellisen esimerkin funktio määriteltiin anonyymisti ja sitä kutsuttiin samssa koodissa. Koodin olisi voinut kirjoittaa myös seuraavasti:

```javascript
// Define an asyncroneous function for creating JS-objects from xml data
// Uses xml string and template as arguments, returns an array of JS-objects
const xml2objectArray = async (xmlData, template) => {
    const result = await transform(xmlData, template);
    return result
}

// Call the function, get results and then log then to the console
xml2objectArray(xmlData, template).then(result => {
    console.log(result)
})
```
Hyvä ohjelmointitapa edellyttää funktioiden ja erityisesti hieman mutkikkaampien dokumentointia itse ohjelmakoodiin, jotta toinen sovelluskehittäjä voi käyttää niitä ongelmitta. Seuraavassa esimerkissä edellinen funktio on dokumentoitu `JavaScript Docstrings`-laajennuksen avulla:

```javascript
/**  
* Async function to convert XML data to array of JS-objects
* @summary Returns an array of JS-objects from given XML according to a template
* @param {str} xmlData The xml string to be converted
* @param {[obj]} template instruction how to convert containing structure and tags 
* @return {[obj]} JS-objects containing element names and values in correct datatype
*/
```
> :bulb: Attribuutteja voi käyttää osana template määritystä. `@`-merkillä viitataan attribuuttiin. Esim. `place: @place`, jolloin objektin `place`-ominaisuudeksi tulee `place`-attribuutin arvo.

JavaScript-objektit voidaan tarvittaessa muuttaa JSON-muotoon `JSON.stringify()`-metodin avulla.

### XML-datan käsittely PostgreSQL-tietokannassa
XML-dataa voidaan käsitellä myös tietokannassa SQL-komentojen avulla. Perinteiset XPath-komennot on poistettu vanhentuneina ja SQL-standardiin kuulumattomina. Ne toimivat kuitenkin edelleen ja niihin tottuneet voivat käyttää niitä edelleen. Niiden tilalle on luotu uusia funktioita, joita esitellään lyhyesti seuraavassa. Esimerkissä on luotu taulu `weather`, joka sisältää  seuraava dataa:

| measurement_id | measurement_data
|---|---|
1 | `<entry><price>0.5</price><temperature>10.2</temperature></entry>`
2 | `<entry><price>0.7</price><temperature>8.5</temperature></entry>`

Taulun ensimmäinen sarake on laskuri (serial) ja toinen sarake on tietotyypiltään `xml`. Kun PostgreSQL-palvelimeen asennetaan `xml2`-laajennus (Extension) saadaan käyttöön uudet XML-funktiot. Seuraavassa koodikatkelmassa luetaan taulun tiedot ja tuotetaan niistä normaalia taulukkomuotoista dataa:

``` pgsql
SELECT * FROM
  xpath_table('measurement_id','measurement_data','weather',
              '/entry/price|/entry/temperature',
              'true')
  AS t(id int, price float, temperature float);
```

Kyselyn `xpath_table`-funktio saa parametreikseen avainkentän, xml-kentän ja taulun nimet sekä polut haluttuihin tietoihin. Polkujen välisenä erottimena on pystyviiva (`|`). Huomaa parametri `true`, joka vaaditaan silloin, kun arvojen määrä saattaa vaihdella. Viimeisellä rivillä on määritelty tulosjoukon sarakenimet ja tietotyypit. Tulosjoukko näyttää seuraavalta

| id | price | temperature |
|---|---|---|
1 | 0.5 | 10.2
2 | 0.7 | 8.5

Yksittäisiä tietoja voidaan myös kysellä esim. seuraavasti:

```pgsql
SELECT xpath_number(measurement_data::text,'/entry/price') AS tuntihinta
FROM weather
```

Huomaa kyselyssä käytetty tietotyyppimääritys. Funktio ei osaa tulkita XML-tiedoston sisältöä oikealla tavalla, joten sille on kerrottu erikseen, että `measurement_data`-sarakkeen tiedot ovat tekstimuotoista dataa. 

Vastaavasti on olemassa suorat muunnosfunktiot merkkijonoksi `xpath_string` ja totuusarvoksi `xpath_bool`.

## WFS-kyselyiden parametrit
Ilmatieteen laitoksella on joukko valmiita kyselyitä, joiden avulla WFS-palvelimelta saadaan haluttuja tietoja. Dokumentaatio on osin vanhentunutta ja oikean tiedon hakeminen laitoksen internet sivuilta saattaa olla haastavaa. [https://www.ilmatieteenlaitos.fi/tallennetut-kyselyt](https://www.ilmatieteenlaitos.fi/tallennetut-kyselyt) -linkistä saa kuitenkin ajantasaisen listan kyselyistä ja niiden parametreista. Seuraavassa kuvassa on luotu kysely, joka antaa Turun Artukaisissa sijaitsevan sääaseman viimeisten 48 tunnin lämpötilatiedot.

![image](https://github.com/TiViOpetus/NodeHarjoituksia/assets/24242044/2d8a0fc3-c0e3-4365-8f90-861aedfbeeab)

Postman-sovelluksella on luotu kysely muokkaamalla latauspalvelun pikaohjeen API-kutsua. 1. Varsinainen FWS-latauskomento. 2. Valmiiksi tallennetun kyselyn id. 3. Itsemääritellyt lisäparametrit. 4. Havainnon paikkatiedot ja Unix-aikaleima. 5. lämpötilahavainnot. 6. Kyselyn asetusten dokumentointi.

Kyselydokumentti näyttää seuraavalta:

![image](https://github.com/TiViOpetus/NodeHarjoituksia/assets/24242044/7bf0d0a8-408e-45a3-b0a0-687f073717a3)

Ilmatieteenlaitoksen ohjesivujen tekijät eivät ole vaivautuneet kertomaan käytettäviä tulosjoukkoa rajaavia parametreja, vaan kehottavat selvittämään parametrit hakemalla kaikki tiedot. Kaikissa kyselyissä ei kuitenkaan anneta parametrien nimiä, ainoastaan arvot. Toki käytettyjen parametrien nimet saa selville `describeStoredQueries`-kyselyn palauttamasta laajasta XML-tiedostosta. Asiakaslähtöisessä dokumentaatiossa nämä parametrit olisi voitu kuvat a esim. taulukkomuodossa.Seuraavassa taulukossa on meitä kiinnostavien parametrien nimet:

| Parametri | Käyttötarkoitus |
|---|---|
`Temperature` | lämpötila mittaushetkellä
`WindSpeedMS` | tuulen nopeus mittaushetkellä m/s
`WindDirection` | Tuulen suunta asteina

Seuraavassa katkelmassa on osa `describeStoredQueries`-kyselyn tuottamasta parametrilistasta:

```xml
<Parameter name="parameters" type="NameList">
     <Title>Parameters to return</Title>
            <Abstract>
                Comma separated list of meteorological parameters to return.
		In addition to default parameters, there is &apos;RadiationDiffuseAccumulation&apos;
		parameter that is not distributed in grib2 format.
		Default: GeopHeight,Temperature,Pressure,Humidity,WindUMS,WindVMS,MaximumWind,
		WindGust,DewPoint,TotalCloudCover,LowCloudCover,MediumCloudCover,HighCloudCover,
		Precipitation1h,PrecipitationAmount,RadiationGlobalAccumulation,RadiationLWAccumulation,
		RadiationNetSurfaceLWAccumulation,RadiationNetSurfaceSWAccumulation,LandSeaMask,
		WindSpeedMS,WindDirection,Cape
           </Abstract>
```
Sääasema kartalle sijoitettuna: 

![image](https://github.com/TiViOpetus/NodeHarjoituksia/assets/24242044/9632aebd-67a6-44cc-b3ee-9e3f83478be1)

Maantieteelliset koordinaatit saa näkyviin lisäämällä tason attribuuttitauluun lasketut kentät `$x` ja `$y`, jotka löytyvät `Geometry`-ryhmästä.´

Kyselyissä käytetään aina samaa alku URL-tietoa: `https://opendata.fmi.fi/wfs?service=WFS&version=2.0.0&request=getFeature&storedquery_id=`. Sen perään kirjoitetaan valmiiksi tallennetun kyselyn osoite: esim. säähavainnot useilta paikkakunnilta `fmi::observations::weather::hourly::multipointcoverage` Jos kyselyä voi muokata lisäparametreillä, ne lisätään valmiin kyselyn perään, esim. `&place=turku&parameters=WindSpeedMS` rajoittaa tulokset Turun mittausaseman tuulennopeustietoon.

Esimerkkejä kyselyistä:

* Turun tuulitiedot tunneittain
`https://opendata.fmi.fi/wfs?service=WFS&version=2.0.0&request=getFeature&storedquery_id=fmi::observations::weather::hourly::multipointcoverage&place=turku&parameters=WindSpeedMS`

* Turun lämpötilat tunneittain
`https://opendata.fmi.fi/wfs?service=WFS&version=2.0.0&request=getFeature&storedquery_id=fmi::observations::weather::hourly::multipointcoverage&place=turku&parameters=Temperature`

* Turun tuulen suunta tunneittain
`https://opendata.fmi.fi/wfs?service=WFS&version=2.0.0&request=getFeature&storedquery_id=fmi::observations::weather::hourly::multipointcoverage&place=turku&parameters=WindDirection`

* Edelliset tiedot yhdessä kyselyssä
`https://opendata.fmi.fi/wfs?service=WFS&version=2.0.0&request=getFeature&storedquery_id=fmi::observations::weather::hourly::multipointcoverage&place=turku&parameters=WindDirection,WindSpeedMS,Temperature`

Ennustedataa voidaan hakea esim. seuraavalla kyselyllä:
`https://opendata.fmi.fi/wfs/fin?service=WFS&version=2.0.0&request=GetFeature&storedquery_id=fmi::forecast::edited::weather::scandinavia::point::multipointcoverage&place=Turku&parameters=WindSpeedMS`

Kyselyssä voi käyttää tarkentavina tai rajaavina ehtoina paikkaa tai seuraavan taulukon parametreja. Parametrit erotetaan toisistaan pilkulla. Pilkun jälkeen ei saa olla välilyöntiä.



Tietojen rajaamiseen voi käyttää seuraavia parametreja:

| Nimi | Tarkoitus |
|---|---|
Pressure | Ilmanpaine
GeopHeight | Korkeusasema
Temperature | Lämpötila
DewPoint | kastepiste
Humidity | Ilman kosteus
WindDirection | Tuulen suunta
WindSpeedMS | Tuulen nopeus m/s
WindVectorMS, WindUMS, WindVMS | Tuulitietoja vektorimuodossa m/s
PrecipitationType | Sadannan tyyppi
PrecipitationForm | Sadannan muoto
TotalCloudCover | Pilvipeitto
PoP | Sateen todennäköisyys (?)
ProbabilityThunderstorm | Ukkosen todennäköisyys
MiddleAndLowCloudCover | Pilvipeitto: ala- ja keskipilvet
LowCloudCover | Pilvipeitto: alapilvet
MediumCloudCover | Pilvipeitto: keskipilvet
HighCloudCover | Pilvipeitto: yläpilvet
RadiationLW | Ultraviolettisäteilyn määrä (?)
RadiationGlobal | Auringon kokonaissäteily (?)
FogIntensity | Sumun tiheys
WeatherSymbol1, WeatherSymbol3 | Säämerkkejä kartalle
Precipitation1h | Tunnin sademäärä
FrostProbability | Hallan todennäköisyys
SevereFrostProbability | Ankaran hallan todennäköisyys
HourlyMaximumWindSpeed | Maksimi tuulen nopeus tunnin jaksolta (10 min keskituulen maksimi ?)
HourlyMaximumGust | Maksimi tuulen puuska tunnin jaksolta
PotentialPrecipitationForm | Todennköinen sadannan muoto
PotentialPrecipitationType | Todennköinen sadannan tyyppi
WeatherNumber | ?

Säähavainnoissa ja -ennusteissa käytetään eri parametrien nimi. Seuraavassa taulukossa meitä kiinnostavat parametrit:

| Havainto | Ennuste | Tarkoitus |
|---|---|---|
t2m | Temperature | Lämpötila C
ws_10min | _puuttuu_ | Tuulen nopeus m/s
wd_10min | _puuttuu_ | Tuulen suunta asteina
_puuttuu_ | WindUMS | Tuulivektorin x-komponentti
 _puuttuu_ | WindVMS | Tuulivektorin y-komponentti

> :bulb: Ilmailussa ja merenkulussa tuuli ilmoitetaan solmuina. Tästä syystä parametrien nimissä on MS (m/s). Solmu on nopeusyksikkö meripeninkulmaa tunnissa. Meripeninkulman pituus on 1852 m, paitsi Englantilaisissa merkikartoissa se on 1854 m. Tuulen nopeuden voi karkeasti muuttaa solmuista metreiksi sekunissa jakamalla solmut kahdella. Koska tunnissa on 3600 sekuntia 1852 m/h on n. 0,5 m/s tai 1 m/s on 2 kt. 

## Sovelluksessa käytetyt kyselyt

Sovelluksessa voidaan käyttää useita eri tyyppisiä kyselyitä. Helpointa on kuitenkin käyttää aika-arvo-pareja tuottavia kyselyitä.

### Säähavainnot
Havaintoaineisto voidaan kysyä valmiiksi tallennetulla kysylyllä, jota täydennetään `place` ja `parameters` avainten avulla. Esimerkki lämpötilaennusteen hakemisesta Turkuun: 
`https://opendata.fmi.fi/wfs/fin?service=WFS&version=2.0.0&request=GetFeature&storedquery_id=fmi::observations::weather::timevaluepair&place=Turku&parameters=t2m`

Tarkista parametrien nimet edellisen kappaleen taulukosta.

### Sääennusteet
Ennuste voidaan kysyä valmiiksi tallennetulla kysylyllä, jota täydennetään `place` ja `parameters` avainten avulla. Esimerkki lämpötilaennusteen hakemisesta Turkuun: 

`https://opendata.fmi.fi/wfs/fin?service=WFS&version=2.0.0&request=GetFeature&storedquery_id=ecmwf::forecast::surface::point::timevaluepair&place=Turku&parameters=Temperature` 

### Ennusteiden ja havaintojen tallennus tietokantaan

Säähavaintoja ja ennusteita varten on luotu seuraava käsitemalli. `weather_station`-taulussa on sääasemien nimi- ja sijaintitiedot. Tauluissa, joiden nimi päättyy `_observation` on säähavaintoja aikasarjana. Eri sääparametreille on omat taulunsa. Sääennusteiden taulut ovat `_forecast`-päätteisiä. Myös niissä on käytetty aikasarjadataa. Valitettavasti havainto- ja ennustedatan rakenne on erilainen, joka lisää työmäärää sovelluksen ohjelmoinnissa.

![image](https://github.com/TiViOpetus/NodeHarjoituksia/assets/24242044/5fb417d8-9b0e-4909-9fd8-10b266bc9748)

> :warning: SQL Power Architect -ohjelmassa ei ole tietotyyppiä `timestamp with time zone`, minkä vuoksi kaavioissa on tietotyyppinä `timestamp`. Sen voi kuitenkin muuttaa taulujen luontikoodissa, jolloin saadaan suoraan oikea tietotyyppi käyttöön. Sen voi myös muuntaa jälkikäteen.

Ennusteen data tietokannan taulussa näyttää seuraavalta:

![image](https://github.com/TiViOpetus/NodeHarjoituksia/assets/24242044/717a8ce3-d162-468a-a26b-a3f3761eb822)

Jos tuulen nopeusdataa ei ole saatavilla (ennusteiden aikasarjassa se on `NaN`), mutta vektorimuotoinen data on käytettävissä voi noudattaa seuraavaa ohjetta:

> "Alternatively, the wind vector can be split into two orthogonal components: the zonal wind u ( eastward_wind ) and the meridional wind v ( northward_wind ). Wind speed is instead calculated from the wind components through ws = sqrt(u^2 + v^2) ." Termi zonal wind vittaa esim. Transverse Mercator karttaprojektioissa käytettyihin vyöhykkeisiin (zone), jotka on määritelty itä-länsi-suunnassa (Suomi on vyöhykkeellä 35) ja termi meridional viittaa meridiaaniviivoihin, jotka ovat pohjois-etelä-suuntaisia.

### Vektorien yhteenlasku
Seuraavassa kuvassa on esitetty tuulivektoreiden laskennan taustalla olevaa matematiikkaa. Vektorilaskentaa ei nykyisin enää opeteta yläasteella, mutta se on periaatteessa melko yksinkertaista. Esimerkissä muodostetaan tuulivektori, joka koostuu kahdesta eri vektorista u ja v. Niitä voidaan myös kutsua tuulen vaaka (x) ja pystykomponenteiksi (y) xy-koordinaatistossa. Komponenttien summavektori on varsinainen tuulivektori, jolla on laskettavissa oleva suunta ja suuruus.

Suuntien laskemiseen tarvitaan trigonometrisia funktioita, jotka voidaan määritellä ns. yksikköympyrän avulla:

Seuraavassa kuvassa on perusmääritelmät trigonometriaan liittyvistä käsitteistä:

![Tuulivektorit-Page-4 drawio](https://github.com/TiViOpetus/NodeHarjoituksia/assets/24242044/5870d755-2f97-40dd-8cd6-401e8647b27a)

Kulmat voidaan ilmoittaa radiaaneina tai asteina. Radiaanit kertovat yksikköympyrän kaaren pituuden. Asteita käytettäessä täysi ympyrä on 360°. Maantieteessä ilman suunnat ilmaistaan asteina siten, että pohjoinen on 0 astetta, itä 90°, etelä 180° ja länsi 270°. Matemaattiset asteet ja maantieteelliset asteet määritellään eri tavoin.

| Radiaanit | Matem. asteet | Maantiet. asteet | Ilmansuunta
|---|---|---|---|
0 | 0 | 90 | itä 
Π/4  | 45 | 45 | koillinen
Π/2, neljännesympyrä | 90 | 0 | pohjoinen
Π, puoliympyrä | 180 | 270 | länsi
2Π, täysympyrä | 360 | 90 | itä

![Tuulivektorit-Page-3B drawio](https://github.com/TiViOpetus/NodeHarjoituksia/assets/24242044/dfbc0fe8-1035-47ef-84a4-0fc348498b07)

Radiaanit voi muuttaa matemaattisiksi asteiksi: `kulmaRad / 2π * 360°`

![Tuulivektorit-Page-2 drawio](https://github.com/TiViOpetus/NodeHarjoituksia/assets/24242044/1289bea0-f252-4d27-be5a-67601028af4f)

Esimerkissä u-vektorin (u-komponentin) suuruus on 3 m/s ja v-vektorin (v-komponentin) suuruus -4 m/s. Neliöiden summa on tällöin 25 ja sen neliöjuuri 5. Tuulen nopeus on tässä tapauksessa 5 m/s.

Tuulen suunnan laskeminen vaatii trigonometristen funktioiden käyttämistä. Niiden tuloksena saadaan xy-koordinaatioston suunta:

![Tuulivektorit-Page-3 drawio](https://github.com/TiViOpetus/NodeHarjoituksia/assets/24242044/bfa0ec90-cbb4-4064-b994-108c9cffb528)

Kulma voidaan laskea, mikäli u-vektorin pituus ei ole 0. Jos se on 0, tangentin käänteisfunktiota ei ole olemassa. Lisäksi on huomioitava ovatko u ja v positiivisia vai negatiivisia oikean kulman laskemiseksi. Näin lasketut kulmat on vielä muunnettava tuulen suuntaa ilmaiseviksi asteiksi. Maantieteessä pohjoinen on 0°, itä 90°, etelä 180° ja länsi 270° ja kiertosuunta myötäpäivään, mutta xy-koordinaatistossa taas 0° on positiivisella x-akselilla, 90° positiiviella y-akselilla, 180° negatiivisella x-akselilla ja 270° negatiivisella y-akselilla ja kiertosuunta vastapäivään. Kuvan tuulivektori osoittaa kaakkoon, mutta tuuli ilmoitetaan aina suuntana, josta tuuli puhaltaa, ei siis suuntana, johon ilma liikkuu. Tämä edellyttää vielä yhden muunnoksen, jotta saadaan tuulen suunta oikeassa muodossa (luoteistuuli).

Asiakaslähtöisesti ajateltuna ennusteet olisi pitänyt laatia siten, että datasta olisi suoraan saatu tuulen nopeus ja tuulen suunta. Nyt datan hyödyntäjä joutuu koodaamaan muunnokset. Tuulen suunnan laskemiseksi voi käyttää `Math.js`-kirjaston `atan2`-funktiota, jolle voidaan antaa suoraan x- ja y-koordinaatti. Funktio palauttaa kulman radiaaneina (ympyrän kehään suhteutettuna), joka voidaan edelleen muuttaa asteiksi. Valitettavasti asteet eivät kasva 0 - 2π, vaan funktio palauttaa arvoja -π:n ja π:n väliltä. Nämä taas voidaan muuntaa ilmansuuntien ilmaisemisessa käytettäviksi asteiksi, mutta se edellyttää ehtojen määrittelyä esim. seuraavasti:

```javascript
const wind = (uVector, vVector) => {

    // Reset all values
    let windAngle = 0; // Wind blows from opposite direction to vector
    let windSpeed = 0; // Wind speed in vector units (m/s)
    let geographicAngle = 0; // Angle of vector in a map

    // atan2 returns angle in radians. Arguments are in (y,x) order!
    let xyAngleRad = Math.atan2(vVector, uVector); 
    let xyAngleDeg = xyAngleRad * 360 /(2 * Math.PI); // convert radians to degrees
    
    // Convert x-y plane directions to geographic directions
    // There is 90 degrees shift between x-y and map directions
    if (xyAngleDeg > 90) {
    geographicAngle = 360 - (xyAngleDeg -90);
    }

    else {
        geographicAngle = 90 - xyAngleDeg ;
    }
    
    // Wind blows from opposite direction
    if (geographicAngle < 180) {
        windAngle = geographicAngle + 180;
    }

    else {
        windAngle = geographicAngle -180
    }

    // calcultate wind speed according to the Pythagoras theorem
    windSpeed = Math.sqrt(uVector**2 + vVector**2);
    
    // Return all calculated parameters
    return {
            xyAngleRad: xyAngleRad,
            xyAngleDeg: xyAngleDeg,
            geographicAngle: geographicAngle,
            windAngle: windAngle,
            windSpeed: windSpeed
        };
    }

// Let's make some preliminary tests
console.log('u = 3, v = 4', wind(3, 4));
console.log('u = 3, v = -4', wind(3, -4))
console.log('u = -3, v = 4', wind(-3, 4))
console.log('u = -3, v = -4', wind(-3, -4))

// Important to test cases when a component is 0
console.log('u = 0, v = 4', wind(0, 4))
console.log('u = 4, v = 0', wind(4, 0))
console.log('u = 0, v = 0', wind(0, 0))


```
Teoreettisesti ajateltuna viimeinen testi tuottaa väärän tuloksen, koska 0-vektorilla ei ole mitään kulmaa. Sovelluksen kannalta riittää, että tuulen nopeus on 0, jolloin suunnalla ei ole väliä. Viimeisten testin tulos näyttää seuraavalta:
```
u = 0, v = 0 {
  xyAngleRad: 0,
  xyAngleDeg: 0,
  geographicAngle: 90,
  windAngle: 270,
  windSpeed: 0
}
```
Matemaattiset funktiot voi myös hakea `mathjs`-kirjastosta, kuten repositorion `getFMIDataExample.js`-moduulissa on tehty. Moduuli sisältää kolme luokkaa, jotka mahdollistavat havainto- ja ennustedatan lukemisen ja tallentamisen tietokantaan sekä tuulivektorin käsittelyn. 

Funktion palauttamat arvot ilmenevät seuraavasta taulukosta:

| Avain | Selostus |
|---|---|
`xyAngleRad` | xy-koordinaatiston kulma radiaaneina, matematiikassa 0 .. 2π, funktiossa 0 .. π, 0 .. -π
`xyAngleDeg` | xy-koordinaatiston kulma asteina, matematiikassa 0 .. 360°, funktiossa 0 .. 180°, 0 .. -180°
`geographicAngle` | Vastaava maantieteelinen (ilman)suunta 0 .. 360°
`windAngle` | Tuulen suunta. Vastakkainen suunta tuulivektorin suuntaan nähden 0 .. 360°

Edellisissä esimerkeissä haettiin dataa yksittäisestä sääparametrista. Toinen vaihtoehto on hakea kerralla kaikki sääparametrit. Tällöin ongelmaksi muodostuu se, että aikaleimat ja säätiedot ovat eri XML-poluissa. Lisäksi Ilmatieteenlaitos ilmoittaa aikamäärät epästandardissa muodossa. Dokumentaation mukaan ne ovat UNIX-epookissa, mutta todellisuudessa ne ovat sekunteja. Ne on kerrottava 1000:lla, jotta konversio ISO-standardin mukaisiksi aikaleimoiksi onnistuu. Sandro ratkaisi ongelman seuraavalla [koodilla.](https://github.com/TiViOpetus/NodeHarjoituksia/blob/main/MultiPointCoverageEx/SandroSolutionMulti.js)

Koodia käytettäessä pitää muistaa, että tietokantaan on luotava sopiva taulu ja että esimerkin tietokanta-asetukset eivät välttämättä toimi suoraan omassa koneessa, vaan koodia on muutettava vastaamaan omia asetuksia.