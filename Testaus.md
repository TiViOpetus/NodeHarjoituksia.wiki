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
Testejä voidaan kirjoittaa ja ajaa ilman koodieditoriin asennettavaa laajennusta komennolla `npm test`. Itse testi kirjoitetaan omaan tiedostoonsa. Lisäksi on muistettava julkaista testattavat funktiot tai luokat `module.exports`-komennolla. Seuraavassa esimerkissä on `functionToTest.js`-tiedoston sisältö:

```javascript
 // ESIMERKKI TESTATTAVASTA FUNKTIOSTA
// ==================================

const bodyMassIndex = (height, weight) => {
    let bmi = weight / (height * height);
    return bmi;
};

// Export all functions (in this example only one)
module.exports = {bodyMassIndex};
```
Testi kirjoitetetaan erilliseen `functionToTest.test.js`-tiedostoon:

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
Testifunktion ensimmäinen argumentti on sanallinen kuvaus siitä, mitä testataan ja mikä pitäisi olla tulos. Toinen argumentti on callback-funktio, jossa varsinainen testaus tapahtuu. Sisällöksi määritellään yksi tai useampia testejä. Esimerkissä odotetaan, että bodyMassIndex-funktio palauttaisi arvokseen luvun 23,2. Jotta pyöritysvirheet eivät aiheuttaisi testin kaatumista, käytössä on funktion kaikki desimaalit. Testin tulokset näyttävät konsolista katsottuna seuraavilta:

![image](https://github.com/TiViOpetus/NodeHarjoituksia/assets/24242044/7c29d2e9-67a7-436d-9de4-9121e4cef8bd)

Koodieditoriin voi asentaa **Jest**-laajennuksen. Seuraavassa esimerkissä on käytetty **Orta**n luomaa laajennusta. 

![image](https://github.com/TiViOpetus/NodeHarjoituksia/assets/24242044/f2088f1a-cf03-4995-8749-86e8935e3350)

Jos testejä kirjoitetaan runsaasti, voi asentaa **Jest Snippets**-laajennuksen, jolloin testien kirjoittaminen nopeutuu.

## Jest-odotusarvot
Edellisessä esimerkissä käytettiin `toBe`-metodia. Se edellyttää tarkkaa vastaavuutta. Olioiden kohdalla sen käyttäminen ei tuota haluttua tulosta, koska kaksi oliota sijaitsevat eri muistipaikoissa, vaikka niiden kaikki ominaisuudet olisivatkin samoja. Tästä syystä testaustyökalussa on myös `toEqual`-metodi, joka sopii olioiden vertailuun. Seuraavassa taulukossa ovat tärkeimmät metodit.

| Metodi | Käyttötarkoitus |
| ---|---|
`toBe()` | Yksinkertaisten muuttujien arvojen vertailu
`toEqual()` | Rakenteellisten muuttujien ominaisuuksien tai alkioiden vertailu
`toBeCloseTo()` | Liukulukujen vertailu, joka jättää pienet pyöristysvirheet huomiotta. Oletus 2 desimaalia. Toiseksi argumentiksi voi antaa desimaalien määrän.
`toMatch()` | Selvittää sisältyykö parametrina annettu merkkijono tutkittavaan merkkijonoon 
`toContain()` | Selvittää sisältyykö parametrina annettu arvo rakenteelliseen muuttujaan, esim. vektoriin
`toBeGreaterThan()` | Suurempi kuin (>)
`toBeGreaterThanOrEqual()` | Suurempi tai yhtä suuri kuin (>=)
`toBeLessThan()` | Pienempi kuin (<)
`toBeLessThanOrEqual()` | Pienempi, tai yhtä suuri kuin (<=)
`toBeNull()` | Onko arvo tyhjä (Null)
`toBeDefined()` | Onko muuttuja määritelty
`toBeTruthy()` | Onko arvo tosi (true)
`toBeFalsy()` | Onko arvo epätosi (false)

> :bulb: Jos on tarve tarkistaa, ettei tulos ole odotusarvo, testiin voi lisätä `not`-määreen, esim. `expect(name).not.toBeNull` testirivillä voidaan testata, ettei `name`-muuttujan arvo ole tyhjä.

### Liukulukujen odotusarvot
Eri kirjastot saattavat tuottaa desimaaleiltaan toisistaan poikkeavia tuloksia. Myös taulukkolaskentaohjelmilla luodut testitulokset saattavat poiketa huomattavasti JavaScript-ohjelman laskemista arvoista. Tästä syystä on yleensä järkevää käyttää `toBeCloseTo`-metodia.
> :warning: Liukulukulaskenta voi aiheuttaa outoja tilanteita jo täysin peruslaskutoimituksia käytettäessä. Lähellä nollaa olevien lukujen kanssa on syytä käyttää `toBeCloseTo`-metodia.
Jos halutaan vertailu tietyllä tarkkuudella, annetaan desimaalien määrä. Esim. `.toBeCloseTo(3.521, 3)`

![image](https://github.com/TiViOpetus/NodeHarjoituksia/assets/24242044/ea58aae4-0db0-48d8-aa50-40f98033d477)

> :warning: Javascriptin tyypitys on heikkoa ja se on aina huomioitava. Esimerkiksi `0` ja `Null` ovat myös `false`.

### Merkkijonojen testaaminen
Merkkijonon täsmällinen arvo voidaan testata `toBe`-metodilla. Merkkijon esiintymistä toisessa merkkijonossa testataan `toMatch`-metodin avulla:

```javascript
// String tests
const name = 'Assi Kalma'
test('Assi Kalma should contain alma, but not Kassi', () => {
    expect(name).toMatch(/alma/); // Contains alma
    expect(name).not.toMatch(/Kassi/); // But not Kassi
    
});
```
Huomaa kirjoitusasussa käytettävä merkintätapa: puolilainausmerkkien `'` tai lainausmerkkien `"` sijaan käytetään kauttamerkkiä `/`, koska kyseessä _regular expression_, eikä tavanomainen merkkijono.

### Iteroitavien tietorakenteiden testaaminen

Vektoreiden (listojen) ja joukkojen jäsenten olemassaoloa voi testata `toContain`-metodin avulla:

```javascript
const listOfTeachers = ['Tuomas', 'Jussi', 'Mika']
test('ListOfTeachers should contain Jussi', () => {
    expect(listOfTeachers).toContain('Jussi');
});
```
### Olioiden testaaminen
Vaikka kahden eri olion kaikki ominaisuudet ovat samoja, ne ovat eri olioita ja ne sijaitsevat eri muistipaikoissa. Tästä syystä ei `toBe`-metodia ei käytetä olioita testattaessa. Sitä voi kuitenkin käyttää yksittäistä ominaisuutta tai metodia testattaessa.

```javascript
// Object test
const studentObject = {
    firstName: 'Jonne',
    lastName: 'Janttari',
    age: 17
}

const expectedObject = {
    firstName: 'Jonne',
    lastName: 'Janttari',
    age: 17
}

test('Student object should be expected object', () => {
    expect(studentObject).toEqual(expectedObject); // Whole object comparison
    expect(studentObject.age).toBe(expectedObject.age); // Property comparison
});
```
### Virheilmoitusten testaaminen

Virheilmoituksia voidaan testata seuraavan esimerkin mukaisesti:

```javascript
// Test error messages

const bmwOwner = (shoeSize) => {
    
    // Generate an error from Error class if foot size less than 48
    if (shoeSize < 48) throw new Error('Bemarit on vain isokenkäisille');

    // If big enough return BMW drivers motto
    else {
        return 'Vilkku on valinnainen lisävaruste';
    }
}

test('Should return motto or an error if foot too small', () => {

    // Normal behavior
    expect(bmwOwner(52)).toBe('Vilkku on valinnainen lisävaruste');

    // Error tests have callback in their definition
    expect(() => {
        bmwOwner(52)
    }).not.toThrowError();

    // Throw an error if foot is too small
    expect(() => {
        bmwOwner(42)
    }).toThrowError(); // There is some error thrown

    // Check if a specific error message is thrown when foot is too small
    expect(() => {
        bmwOwner(42)
    }).toThrow('Bemarit on vain isokenkäisille');

});
```