# Node-sovelluksen testaaminen
**Jest** on yksi suosituimmista JavaScript-testaustyökaluista ja se integroituu **Visual Studio Code** -editoriin `vscode-jest`-laajennuksen avulla. Testien suorittaminen edellyttää testauksen määrittelyn `package.json`-tiedostoon:

```json
"name": "nodeharjoituksia",
  "version": "1.0.0",
  "description": "Basic dynamic web server using Express and Handlebars libraries",
  "main": "app.js",
  "scripts": {
    "test": "jest"
  },
```
Itse testauskirjasto asennetaan sovelluskehitysvaiheen kirjastoksi komennolla `npm install --save-dev jest`.
Tämä lisää `package.json`-tiedostoon merkinnän:

```json
 "devDependencies": {
    "jest": "^29.7.0"
  }
```
Testejä voidaan kirjoittaa ja ajaa ilman koodieditoriin asennettavaa laajennusta komennolla `npm test`. Itse testi kirjoitetaan omaan tiedostoonsa. Lisäksi on muistettava julkaista testattavat funktiot tai luokat ``module.exports`-komennolla.

```javascript
 // ESIMERKKI TESTATTAVASTA FUNKTIOSTA
// ==================================

const bodyMassIndex = (height, weight) => {
    let bmi = weight / (height * height);
    return bmi;
}

console.log(bodyMassIndex(1.7, 70))

// Export all functions in this example only one
module.exports = {bodyMassIndex};
```
Testi kirjoitetetaan erilliseen tiedostoon:

```javascript
// TESTS FOR functionToTest MODULE
// ===============================

// Import the module or library to be tested
const functionsToTest = require('./functionsToTest');

// Test function uses a callback, don't forget to put () 
test('bmi with height 1.7 and weight 70 eq 24', () => {
    expect(functionsToTest.bodyMassIndex(1.7, 70)).toBe(24.221453287197235);
});
```

Testin tulokset näyttävät konsolista katsottuna seuraavilta:

![image](https://github.com/TiViOpetus/NodeHarjoituksia/assets/24242044/7c29d2e9-67a7-436d-9de4-9121e4cef8bd)

Koodieditoriin asennetaan 