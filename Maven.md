Nopeat ohjeet Java-projektin luomiseen käyttäen [Mavenia](http://maven.apache.org/). Huom. Mavenia ei ole pakko käyttää tällä kurssilla, paitsi jos käytät ulkopuolisia kirjastoja.

Forkattavassa repossa on myös maven projekti, jota toivomme käytettävän, mikäli mavenia aikoo käyttää.


Sinulle aukeaa seuraavaksi tavalliselta vaikuttava projekti, jossa kaikki näyttää toimivan aivan kuten ennenkin. Voit nyt huoletta aloittaa koodaamisen, sillä enempää konfiguraatiota sinun tuskin tarvitsee tehdä. Lue kuitenkin ohjeita vielä hieman eteenpäin.

### pom.xml
Projektisi alta löydät otsikossa mainitun tiedoston sijainnista `Project Files`. Tutkailtuasi sitä hieman sinun pitäisi nähdä äsken naputtelemasi nimet ja luultavasti myös yksi `<dependency>`, jonka pitäisi olla **junit**. Mikäli versio-kohdassa lukee jotakin joka on alle neljä niin voit vaihtaa versioksi esim `4.10`, tämän jälkeen kannattaa painaa kohdasta clean&build, jolloin varmistutaan tulevien yksikkötestien käyttävän junitin modernia versiota.

Tähän tiedostoon voi halutessaan määrittää haluamansa kirjastot, joista projekti on riippuvainen. Aivan kuten äskenkin, koodiisi lähempää tuttavuutta tekevän tarvitsee vain painaa yhtä nappia ja Maven lataa pom.xml:ssä määritellyt asiat käyttäjän koneelle käyttövalmiiksi eikä muuta säätämistä tarvita. Mavenia voi myös käyttää komentorivin kautta, joka on varsin hauskaa ja vaivatonta, siitä enemmän [täältä](https://github.com/mluukkai/ohtu2013/wiki/laskari-1#5-maven).

(vain tiedoksi)
### Uuden projektin luominen:
Valitse NetBeansista `File -> New Project -> Maven -> Java Application`
* Project name: Harjoitustyösi nimi
* Group Id: Jätä vaikka defaultiksi tai keksi oma
* Version: Aloita esim ykkösestä
* Package: haluamasi.paketti
* [Lisää nimeämiskonventioista täältä](http://maven.apache.org/guides/mini/guide-naming-conventions.html)
