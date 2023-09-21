# Datan valmistelu
Joskus joudutaan muokkaamaan dataa sopivaan muotoon, jotta se voidaan järkevästi tallentaa tietokantaan. Eräs yleisimmistä muodoista on **CSV** (Comma Separated Values). Ongelmana tässä tiedostomuodossa on eri maissa käytössä olevat desimaalierottimet. Suomessa ja Brasiliassa käytetään desimaalipilkkua, jolloin sarakkeiden välisenä erottimena ei voi käyttää pilkkua `,`, vaan sen tilalla on puolipiste `;`. SQL-kielessä taas käytetään desimaalierottimena pistettä. Tästä syystä joudutaan usen tekemään korvauksia, joiden suorittamiseen Excel tai muu taulukkolaskentasovellus on erinomainen työkalu. Lisäksi saatetaan joutua muokkaamaan päivämäärä- ja kellonaikamuotoja. Suomessa käytetään tuntien, minuuttien ja sekuntien välillä pistettä `.` ja useimmissa muissa maissa kaksoispistettä `:`. Seuraavassa Excel-ohjelmassa tehtyjä muunnoksia:

![image](https://github.com/TiViOpetus/NodeHarjoituksia/assets/24242044/e673bbf1-6f0a-4d65-bdc2-ab27c2904881)

![image](https://github.com/TiViOpetus/NodeHarjoituksia/assets/24242044/c82e8603-339a-41fd-b59a-ae53da009b31)
