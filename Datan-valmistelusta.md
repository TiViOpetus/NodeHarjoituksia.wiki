# Datan valmistelu
Joskus joudutaan muokkaamaan dataa sopivaan muotoon, jotta se voidaan järkevästi tallentaa tietokantaan. Eräs yleisimmistä muodoista on **CSV** (Comma Separated Values). Ongelmana tässä tiedostomuodossa on eri maissa käytössä olevat desimaalierottimet. Suomessa ja Brasiliassa käytetään desimaalipilkkua, jolloin sarakkeiden välisenä erottimena ei voi käyttää pilkkua `,`, vaan sen tilalla on puolipiste `;`. SQL-kielessä taas käytetään desimaalierottimena pistettä. Tästä syystä joudutaan usein tekemään korvauksia, joiden suorittamiseen Excel tai muu taulukkolaskentasovellus on erinomainen työkalu. Lisäksi saatetaan joutua muokkaamaan päivämäärä- ja kellonaikamuotoja. Suomessa käytetään tuntien, minuuttien ja sekuntien välillä pistettä `.` ja useimmissa muissa maissa kaksoispistettä `:`. Seuraavassa Excel-ohjelmassa tehtyjä muunnoksia:

![image](https://github.com/TiViOpetus/NodeHarjoituksia/assets/24242044/c82e8603-339a-41fd-b59a-ae53da009b31)

![image](https://github.com/TiViOpetus/NodeHarjoituksia/assets/24242044/e673bbf1-6f0a-4d65-bdc2-ab27c2904881)

Kuvien laskentataulukoissa alkuperäinen päivämäärä on ollut muotoa `2023-09-20 10:30:00` Se on jaettu päivämääräksi ja kellonajaksi **Tiedot**-työkaluryhmän **Teksti sarakkeisiin** -toiminnolla välilyönnin kohdalta. Tässä yhteydessä on tärkeää, että luotavien sarakkeiden tietotyypiksi määritellään teksti, ei yleinen. 

![image](https://github.com/TiViOpetus/NodeHarjoituksia/assets/24242044/347c730d-975f-420c-9c35-8201cc492682)


Tämän jälkeen sarakkeet yhdistetään katenointioperaattorilla `&` aikaleimaksi, jossa on `T` päivän ja kellonajan välissä ja `Z` UTC-ajan tunnisteena. Uusi muoto on `2023-09-20T10:30:00Z`. Desimaalipilkku on vaihdettu desimaalipisteeksi `VAIHDA()`-funktion avulla. Muunnosten jälkeen tiedot on kopioitu ja liitetty arvoina toiseen laskentataulukkoon, joka tallenetaan sarkainerotelluksi tekstitiedostoksi.

> :warning: Useimmissa ohjelmointikielissä merkkijonoja voi katenoida `+`-operaattorilla. Excelissä tämä operaattori on varattu pelkästään numeeriseen yhteenlaskuun. `&`-operaattorilla yhdistetään merkkijonoja Excelissä, mutta ohjelmointikielissä se on loogisen JA operaation operaattorimerkki.