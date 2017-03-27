# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](https://github.com/Kylisville/Repository-of-Kylis/wiki/Vaatimusm%C3%A4%C3%A4rittely#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](https://github.com/Kylisville/Repository-of-Kylis/wiki/Profiilikuvaukset)
* [Sidosryhmäkuva](https://github.com/Kylisville/Repository-of-Kylis/wiki/Vaatimusm%C3%A4%C3%A4rittely#sidosryhmäkuva-stakeholder-map)
* [Asiakaspolku](https://github.com/Kylisville/Repository-of-Kylis/wiki/Vaatimusm%C3%A4%C3%A4rittely#asiakaspolku-customer-journey)
* [Yleinen käyttötapaus](https://github.com/Kylisville/Repository-of-Kylis/wiki/Vaatimusm%C3%A4%C3%A4rittely#yleiset-käyttötapaukset-general-use-cases)
* [Yleiset toiminnalliset vaatimukset](https://github.com/Kylisville/Repository-of-Kylis/wiki/Vaatimusm%C3%A4%C3%A4rittely#palveluun-liittyvät-toiminnalliset-vaatimukset-functional-requirements)
* [Yleiset ei-toiminnalliset vaatimukset](https://github.com/Kylisville/Repository-of-Kylis/wiki/Vaatimusm%C3%A4%C3%A4rittely#palveluun-liittyvät-ei-toiminnalliset-vaatimukset-non-functional-requirements)
* [Palvelu MockUp](https://github.com/Kylisville/Repository-of-Kylis/wiki/Vaatimusm%C3%A4%C3%A4rittely#palvelu-mockup-prototyyppi)
* [Tärkeimmät ominaisuudet](https://github.com/Kylisville/Repository-of-Kylis/wiki/Vaatimusm%C3%A4%C3%A4rittely#tärkeimmät-tunnistetut-ominaisuudet-features)
* [Lähteet](https://github.com/Kylisville/Repository-of-Kylis/wiki/Vaatimusm%C3%A4%C3%A4rittely#dokumentit-standardit-ja-lähteet)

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
   Opiskelija Riku on mielestään saanut opinnäytetyönsä valmiiksi. Seuraava vaihe on lähettää 
   tuotos arvioitavaksi arviointisovellukseen. Työ ei luonnollisesti kelpaa heti palautettavaksi, 
   vaan korjauksia on suoritettava. Tehtyään tarvittavat korjaukset Riku yrittää uudelleen
   ja lopulta hänen opinnäytetyönsä hyväksytään.
## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

[Profiilikuvaukset](https://github.com/Kylisville/Repository-of-Kylis/wiki/Profiilikuvaukset)

## Sidosryhmäkuva (Stakeholder map)

![Stakeholder map](https://github.com/Kylisville/Repository-of-Kylis/blob/master/mindmap.PNG)

## Asiakaspolku (Customer Journey)

Opiskelija käyttää uutta opinnäytetyön arviointisovellusta työnsä palauttamiseen. Arvioijalle tulee ilmoitus, kun työ on lähetetty eteenpäin ja se on saapunut perille. Arvioija tarkistaa tehdyn työn ja antaa palautteen / korjausvaatimukset ja ilmoittaa siitä opiskelijalle. Tämä toimenpide toistuu, kunnes arvioija on tyytyväinen lopputulokseen.
![Customer journey](https://github.com/Kylisville/Repository-of-Kylis/blob/master/Customerjourney.PNG)

## Touchpoint-kuva
 
   ![Touchpoint](https://github.com/Kylisville/Repository-of-Kylis/blob/master/touchpoing.PNG)

## Yleiset käyttötapaukset (General Use Cases)

Ensimmäinen esimerkkitapaus, tunnusten luonti
![Tunnusten luonti](https://github.com/Kylisville/Repository-of-Kylis/blob/master/kirjautuminen.PNG)
* [Use Case 1: Tunnusten luonti](https://github.com/Kylisville/Repository-of-Kylis/wiki/K%C3%A4ytt%C3%B6tapaus-esimerkki-1:-Tunnusten-luonti)

![Use Case 2: Arviointiprosessi](https://github.com/Kylisville/Repository-of-Kylis/blob/master/Arviointiprosessi2.PNG)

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

| ID |                  Vaatimuksen kuvaus                |        
| -- |:-------------------------------------------:       |
| PERF01|Palvelun on toimittava vanhemmilla ja hitaammillakin laitteilla (=kevyt käyttöliittymä)|
| PERF02|Palvelun pitää toimia ilman suurempia viiveitä|
### Luotettavuus?


| ID |                  Vaatimuksen kuvaus                |        
| -- |:-------------------------------------------:       |
|REL01|Pystyttävä suoriutumaan sulavasti useamman käyttäjän yhtäaikaisesta käytöstä|
|REL02|Palvelun on toimittava moitteettomasti kellon ympäri|
|REL03|Tiedostojen varmuuskopiointi suoritettava vähintään päivittäin|

### Tietoturva?



| ID |                  Vaatimuksen kuvaus                |        
| -- |:-------------------------------------------:       |
|SEC01|Yhteyden on oltava salattu|
|SEC02|Dokumentit tarkastettava haittaohjelmien varalta|
|SEC03|Käytettävä kaksivaiheista todennusta|

### Käytettävyys



| ID |                  Vaatimuksen kuvaus                |        
| -- |:-------------------------------------------:       |
| USE01| Käyttöliittymän on oltava suoraviivainen ja selkeä, sekä helppokäyttöinen |

## Palvelu MockUp-prototyyppi

[Palvelun MockUp-Prototyyppi](https://www.fluidui.com/editor/live/preview/p_JstkXGMI2PUbHnDkAKW6l6oTxRwXntXt.1490540138164)


## Tärkeimmät tunnistetut ominaisuudet (Features)


|                 Ominaisuus             |        
|:-------------------------------------------:       |
|[Ominaisuus: Kielen vaihto](https://github.com/Kylisville/Repository-of-Kylis/wiki/Ominaisuus:-Kielen-vaihto)|
|[Ominaisuus: Kirjautuminen JAMK-tunnuksilla](https://github.com/Kylisville/Repository-of-Kylis/wiki/Ominaisuus:-Kirjautuminen-JAMK:in-tunnuksilla)|
|[Ominaisuus: Unohtunut Salasana](https://github.com/Kylisville/Repository-of-Kylis/wiki/Ominaisuus:-Unohtunut-salasana)|





### Dokumentit, standardit ja lähteet




*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 