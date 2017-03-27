### Testitapaus ID  : 4

  * Testitapauksen suunnittelija: Ville Kylämies
  * Testitapauksen hyväksyjä: -
  * Luontipvm : 24.03.2017

### Päivityshistoria

* versio 0.1 - 24.03.2017 testitapaus luotu

### Testitapauksen kuvaus

Testataan Unohtunut Salasana-ominaisuuden toimivuus.

### Lähde testille

[Unohtunut Salasana-ominaisuus](https://github.com/Kylisville/Repository-of-Kylis/wiki/Ominaisuus:-Unohtunut-salasana)


### Alkutilanne (Pre-state): 

*Testaus aloitetaan siirtymällä JAMK Thesis Evaluation Tool-palvelun etusivulle ja klikkaamalla Forgotten Password?-linkkiä.

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Klikataan Forgotten Password?- linkkiä.
 2. Syötetään unohdetun salasanan käyttäjätunnukseen liitetty sähköpostiosoite.
 3. Siirrytään sähköpostiin ja linkkiä painettua seurataan annettuja ohjeita.
 4. Käyttäjä pääsee kirjautumaan palveluun uudella salasanalla.


### Testin lopputilanne (End-State)
 
 *Sisäänkirjautuminen uudella salasanalla onnistuu.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Salasana saadaan vaihdettua ja sisäänkirjautuminen onnistuu jälleen.
* FAIL: Uudella salasanalla kirjautuminen ei onnistu tai sähköpostiviesti ei saavu postilaatikkoon.