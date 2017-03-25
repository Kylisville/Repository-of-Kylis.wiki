# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](https://github.com/Kylisville/Repository-of-Kylis/wiki/Vaatimusm%C3%A4%C3%A4rittely#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](https://github.com/Kylisville/Repository-of-Kylis/wiki/Profiilikuvaukset)
* [Sidosryhmäkuva](https://github.com/Kylisville/Repository-of-Kylis/wiki/Vaatimusm%C3%A4%C3%A4rittely#sidosryhmäkuva-stakeholder-map)
* [Asiakaspolku](https://github.com/Kylisville/Repository-of-Kylis/wiki/Vaatimusm%C3%A4%C3%A4rittely#asiakaspolku-customer-journey)
* [Yleinen käyttötapaus](https://github.com/Kylisville/Repository-of-Kylis/wiki/Vaatimusm%C3%A4%C3%A4rittely#yleiset-käyttötapaukset-general-use-cases)
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus
Opinnäytetyön arviointi paperilla ja kynällä on vanhanaikaista, josta halutaan siirtyä uudempaan ja
sähköiseen toteutukseen. 

### Palvelukuvaus
Tarkoituksena on siirtyä sähköiseen opinnäytteen arviointiin vanhan paperisen mallin sijaan.
Lopputuloksena halutaan helppokäyttöinen sovellus, jonka avulla kaikki arvioijat voivat tarkastella opinnäytetyötä ja
tehdä siihen omia merkintöjä ja parannusehdotuksia.

### Vaatimusmäärittelytyön tilaaja

Työn tilaajana on kyberturvallisuuden koulutusvastaava Karo Saharinen.


### Vaatimusmäärittelyn toimittaja

Vaatimusmäärittelyn tekee Ville Kylämies. Opiskelijanumero H9109.

## Asiakastarina
   Opiskelija Ykä on mielestään saanut opinnäytetyönsä valmiiksi. Seuraava vaihe on lähettää 
   tuotos arvioitavaksi arviointisovellukseen. Työ ei luonnollisesti kelpaa heti palautettavaksi, 
   vaan korjauksia on suoritettava. Tehtyään tarvittavat korjaukset Ykä yrittää uudelleen
   ja lopulta hänen opinnäytetyönsä hyväksytään.
## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

[Profiilikuvaukset](https://github.com/Kylisville/Repository-of-Kylis/wiki/Profiilikuvaukset)

## Sidosryhmäkuva (Stakeholder map)

![Stakeholder map](https://github.com/Kylisville/Repository-of-Kylis/blob/master/mindmap.PNG)

## Asiakaspolku (Customer Journey)

Opiskelija käyttää uutta opinnäytetyön arviointisovellusta työnsä palauttamiseen. Arvioijalle tulee ilmoitus, kun työ on lähetetty eteenpäin ja se on saapunut perille. Arvioija tarkistaa tehdyn työn ja antaa palautteen / korjausvaatimukset ja ilmoittaa siitä opiskelijalle. Tämä toimenpide toistuu, kunnes arvioija on tyytyväinen lopputulokseen.
![Customer journey](https://github.com/Kylisville/Repository-of-Kylis/blob/master/Customerjourney.PNG)

## Yleiset käyttötapaukset (General Use Cases)

Ensimmäinen esimerkkitapaus, tunnusten luonti
![Tunnusten luonti](https://github.com/Kylisville/Repository-of-Kylis/blob/master/kirjautuminen.PNG)
* [Tarkempi kuvaus käyttötapauksesta](https://github.com/Kylisville/Repository-of-Kylis/wiki/K%C3%A4ytt%C3%B6tapaus-esimerkki-1:-Tunnusten-luonti)

![](https://raw.githubusercontent.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/master/images/UseCase%20-%20Imgur.png)

| Käyttötapaus | Linkki | Muuta |
|:-:|:-:|:-:|
| Käyttötapaus LOREM IPSUM1 | [Use Case 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-kayttotapauskuvaus.md) | - |
| Käyttötapaus LOREM IPSUM2 | [Use Case 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-kayttotapauskuvaus.md) | - |
| Käyttötapaus LOREM IPSUM3 | [Use Case 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-kayttotapauskuvaus.md) | - |
| Käyttötapaus LOREM IPSUM3 | [Use Case 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-kayttotapauskuvaus.md) | - |
| Käyttötapaus LOREM IPSUM3 | [Use Case 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-kayttotapauskuvaus.md) | - |


## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)




| ID |                  Vaatimuksen kuvaus                |        
| -- |:-------------------------------------------:       |
|TV01|Palveluun pitää kirjautua JAMK:in käyttäjätunnuksilla      |
|TV02|Arviointi pitää pystä tallentamaan ja mahdollista jatkaa siitä mihin jäätiin     |
|TV03|Dokumentin pitää olla luettavissa palvelussa lataamatta sitä työasemalle    |
|TV04|Palvelun pitää ilmoittaa, kun dokumenttiin on reagoitu/vastattu      |
|TV05|Palvelun on toimittava erilaisilla selaimilla     |
|TV06|Palvelua pitää olla mahdollista käyttää vähintään Ruotsin, Suomen ja Englannin kielellä|
|TV07|Opiskelijan pitää pystyä muuttamaan vertaisarvioijan tietoja odottamattoman tapahtuman vuoksi    |
|TV08|Arvioijien tietojen täytyy olla muutettavissa koulutusvastaavan toimesta     |
|TV09|Palveluun täytyy pystyä lähettämään kooltaan isompia dokumentteja|
|TV10|Palvelun pitää ilmoittaa, jos kuittausta ei tietyn ajan jälkeen tule|


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)



### Suorituskyky? (Performance)


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 

### Luotettavuus?


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 


### Tietoturva?



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 

### Käytettävyys



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 


## Palvelu MockUp-prototyyppi




## Tärkeimmät tunnistetut ominaisuudet (Features)



| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |



## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )



# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio



# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet




*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 