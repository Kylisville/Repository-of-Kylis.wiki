### Testitapaus ID  : 3

  * Testitapauksen suunnittelija: Ville Kylämies
  * Testitapauksen hyväksyjä: -
  * Luontipvm : 22.03.2017

### Päivityshistoria

* versio 0.1 - 22.03.2017 testitapaus luotu

### Testitapauksen kuvaus

Koeistetaan dokumenttien lähettäminen palveluun

### Lähde testille

* REL02, Palvelun toimivuus on syytä testata ennen kuin se julkaistaan
* TV09, Palveluun täytyy pystyä lähettämään kooltaan isompia dokumentteja

### Alkutilanne (Pre-state): 

* Opiskelijan tulee olla kirjautuneena sisään palveluun
* Toinen käyttäjä, joka pääsee käsittelemään dokumentteja

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

1. Opiskelija lataa dokumentin palveluun
2. Ohjaajan on mahdollista nähdä dokumentti sekä kommentoida sitä

### Huomioitava testin aikana

* Molempien osapuolien on kiinnitettävä huomioita esim. virheiden varalta. Ei riitä jos toinen puoli toimii.

### Testin lopputilanne (End-State)

* Opiskelija pystyy lataaman dokumentteja palveluun sekä muiden on mahdollista tarkastella niitä.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Opiskelija voi ladata tiedostoja palveluun JA ohjaaja pystyy tarkastelemaan niitä
* FAIL: Kumpikaan yllämainituista ei toimi tai ainoastaan toinen toimii. 