### Testitapaus ID  : 2

  * Testitapauksen suunnittelija: Ville Kylämies
  * Testitapauksen hyväksyjä: -
  * Luontipvm : 25.03.2017

### Päivityshistoria

* versio 1 - 25.03.2017 testitapaus luotu

### Testitapauksen kuvaus

Testataan palvelun toimivuus kaikilla Internet-selaimilla

### Lähde testille

Käyttäjät eivät käytä yhtä ja samaa selainta, joten toimivuus on syytä testata niillä kaikilla



### Alkutilanne (Pre-state): 

* Testaus suoritetaan tietokoneella, josta löytyvät kaikki selaimet
* Myös mobiilitestaus tehdään

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

* Kirjaudutaan palveluun jokaisella selaimella
* Selataan palvelun käyttöliittymää
* Lähetetään testidokumentteja
* Testataan palautteen anto eri selaimilla
 
### Huomioitava testin aikana

* Pidettävä huolta, että kaikki oheislaitteet ja Internet-yhteys toimivat testiä suoritettaessa

### Testin lopputilanne (End-State)

Pyrkimystilanne on se, että palvelun toimivuus on taattu kaikilla selaimilla.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Palvelu toimii KAIKILLA selaimilla.
* FAIL: Palvelu ei toimi kaikilla selaimilla.