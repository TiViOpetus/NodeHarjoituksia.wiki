# WFS-pohjaisen datan käyttö
Ilmatieteen laitos on luonut oman järjestelmänsä pääasiassa paikkatietosovelluksia ajatellen. Säätiedot ovat luonteeltaan paikallisia jolloin EU:n Inspire ohjelman mukaisesti data palautetaan ensi sijaisesti avoimien paikkatietostandardien mukaisessa muodossa. Valitettavasti useimmat työkalut, jotka on tehty hyödyntämään Ilmatieteen laitoksen aineistoja, eivät enää toimi odotetulla tavalla. Siksi joudumme rakentamaan oman työkalun datan hakemiseen. WFS-palvelu voi palauttaa dataa useammassa eri formaatissa. Ilmatieteen laitos on päätynyt käyttämään XML-pohjaista **GML**-rakennetta (Geography Markup Language). 

## Extensible Markup Language XML
XML on rakenteellisen tiedon ja rakenteellisten dokumenttien käsittelyyn suunniteltu kuvauskieli. Hyper Text Markup Language, HTML on XML:n erityssovellus web-sivujen rakenteiden kuvaamiseen. HTML ei ole täysin puhdas XML-ratkaisu, mutta XHTML-mahdollistaa sivujen tuottamisen puhtaasti XML-sääntöjen mukaisesti.

Seuraavassa esimerkissä on XML-muotoista dataa:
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
## WFS-kyselyiden parametrit
Ilmatieteen laitoksella on joukko valmiita kyselyitä, joiden avulla WFS-palvelimelta saadaan haluttuja tietoja. Dokumentaatio on osin vanhentunutta ja oikean tiedon hakeminen laitoksen internet sivuilta saattaa olla haastavaa. [https://www.ilmatieteenlaitos.fi/tallennetut-kyselyt](https://www.ilmatieteenlaitos.fi/tallennetut-kyselyt) -linkistä saa kuitenkin ajantasaisen listan kyselyistä ja niiden parametreista. Seuraavassa kuvassa on luotu kysely, joka antaa Turun Artukaisissa sijaitsevan sääaseman viimeisten 48 tunnin lämpötilatiedot.

![image](https://github.com/TiViOpetus/NodeHarjoituksia/assets/24242044/2d8a0fc3-c0e3-4365-8f90-861aedfbeeab)

Postman-sovelluksella on luotu kysely muokkaamalla latauspalvelun pikaohjeen API-kutsua. 1. Varsinainen FWS-latauskomento. 2. Valmiiksi tallennetun kyselyn id. 3. Itsemääritellyt lisäparametrit. 4. Havainnon paikkatiedot ja Unix-aikaleima. 5. lämpötilahavainnot. 6. Kyselyn asetusten dokumentointi.

Dokumentoituna kysely näyttää seuraavalta:

Documentation
https://opendata.fmi.fi/wfs?service=WFS&version=2.0.0&request=getFeature&storedquery_id=fmi::observations::weather::hourly::multipointcoverage&place=turku&parameters=temperature
Hakee säähavaintojen tuntiarvot 24 tunnin ajalta Turun Artukaisten havaintoasemalta

﻿
```
Query Params
service
WFS

Web Feature Service

version
2.0.0

FMI is using version 2.0

request
getFeature

Command to request data see [https://www.ilmatieteenlaitos.fi/latauspalvelun-pikaohje](https://desktop.postman.com/?desktopVersion=10.17.4&webVersion=10.17.4-ui-230825-0719&userId=3751488&teamId=0)

storedquery_id
fmi::observations::weather::hourly::multipointcoverage

Pre configured query see table at [https://www.ilmatieteenlaitos.fi/tallennetut-kyselyt](https://desktop.postman.com/?desktopVersion=10.17.4&webVersion=10.17.4-ui-230825-0719&userId=3751488&teamId=0)

place
turku

Mandatory place parameter name of the place, can also be bounding box, fmisid or geoid

parameters
temperature

Value of interest
```
Online


