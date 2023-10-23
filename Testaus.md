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