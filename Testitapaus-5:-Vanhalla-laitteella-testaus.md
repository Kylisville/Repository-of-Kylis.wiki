### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Ville Kylämies
  * Testitapauksen hyväksyjä: xx
  * Luontipvm : 24.03.2017

### Päivityshistoria

* versio 0.1 - 24.03.2017 testitapaus luotu

### Testitapauksen kuvaus

Suorituskykyvaatimuksen pohjalta testataan, onko sivuja mahdollista käyttää vanhemmalla tietokoneella.

### Lähde testille

* PERF01, Palvelun on toimittava vanhemmilla ja hitaammillakin laitteilla (=kevyt käyttöliittymä)

### Alkutilanne (Pre-state): 

* Testikokoonpano, jossa käytetään Coppermine-mallista Pentium III prosessoria. Käyttöjärjestelmänä Windows 98.

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Edetään sivustolle
 2. Testataan jaksaako PC pyörittää sivustoa tarpeeksi hyvin.
 
### Huomioitava testin aikana

* PC voi olla yksinkertaisesti LIIAN hidas/vanha vaatimuksesta huolimatta.

### Testin lopputilanne (End-State)

* Sivusto toimii riittävällä vauhdilla ja sen hyödyntäminen on mahdollista

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Sivustoa voi käyttää siihen, mihin se on tarkoitettu
* FAIL: Palvelun käyttö ei ole mahdollista vanhalla PC:llä