# Johdanto

8.10. kerhotapaamisessa päätimme enemmän tai vähemmän yhdessä pitää kerhon sisäisen peli-ideakilpailun. Voittaja saa kerhon tuen taakseen, eli lähdemme yhdessä työstämään voittavasta peli-ideasta valmista peliä (toki jos on oma peliprojekti, sitä saa työstää. Kerhopelin tekemiseen osallistuminen on vapaaehtoista). Kilpailun tavoite on löytää kerholaisille yhteinen urakka, joka tekee pelihomman opettelusta mielenkiintoisempaa ja tavoitteellisempaa. Samalla te, joiden haaveena on hakeutua pelialalle töihin saatte työnäytteitä portfolioonne. Niistä arvioidaan osaamista työhaastatteluissa.

En enää aseta kilpailulle takarajaa, vaan paras peli valitaan sitten kun kilpailutöitä on "tarpeeksi". Älä silti panttaa ideoitasi, vaan pistä niitä rohkeasti esiin. Vain niin ideat kasvavat ja jalostuvat. Ja parhaassa tapauksessa ideasi voittaa ja saat kerhon avun sen toteuttamiseksi peliksi asti.

# Osallistuminen 

Osallistu kilpailuun lisäämällä tälle wikisivulle luonnos peli-ideastasi. Luonnos voi olla piirretty käsin, koneella tai jopa jollain pelimoottorilla. Kirjoita luonnoksen kuvaukseen:

* **Pelin tiedot**: Pelin nimi, mille alustalle (mobiili/PC/konsoli) peli on ajateltu ja montako pelaajaa.
* **Pelin tarina**: mikä on pelin alkutilanne tai tausta. Tämä luo tunnelmaa.
* **Pelin idea ja tavoitteet**: Yhden kahden lauseen kuvaus mistä pelissäsi on kyse. Mitä peligenreä (tasohyppely?, straregiapeli?, jne.) peli edustaa? Mitä pelissä yritetään tehdä? Mikä on pelin juju?
* **Toimintasuunnitelma**: Vapaaehtoinen suunnitelma siitä, mitä asioita pitää tehdä, jotta peli tulisi tehdyksi. Ota huomioon, että käytössä ei ole kovin montaa miestyökuukautta, joten työmäärän pitäisi olla maltillinen.

esimerkki: [[https://trac.cc.jyu.fi/projects/npo/wiki/pelisuunnittelu/EsimerkkiLunarlander]]

# Vinkkejä

Jos haluat lisätä kuvan, käytä Githubin issue trackeriä (oikeassa laidassa oleva pallura, jonka sisällä on huutomerkki). Kommentoi siellä **Images** nimistä issueta ja raahaa ja pudota kuvatiedosto omalta koneelta kommenttilaatikkoon. Kun lähetät k.o. kommentin, kuva lähetetään Githubiin ja voit Copy/pastettaa sen URL:in (eli osoitteen) klikkaamalla kuvaa hiiren oikealla. Nyt täällä wikin muokkauslaatikossa voit käyttää kyseistä leikepöydällä olevaa URL-osoitetta kuvan lisäämisessä (tuo kuvan näköinen kuvake tuolla työkalupalkissa h1/h2/h3 jne oikealla puolella.

![Kuvallinen selitys](https://help.github.com/assets/images/help/pull_requests/dragging_images.gif)

# Kilpailutyöt

## 1. Action Movie Tactics

![Action Movie Tactics luonnos](https://cloud.githubusercontent.com/assets/8820476/4850722/0ce5ff56-606c-11e4-9b20-fe3608694cb6.png)

**Pelin tiedot:** "Action Movie Tactics", 1 pelaaja, PC / Tabletit (Unity tai Blender Game Engine)

**Pelin tarina:** Monissa toimintaleffoissa on ikimuistettavia ammuskelukohtauksia, kuten nyt vaikka Matrixin aulakohtaus (josta yllä oleva hahmotelmakin on), Lahjomattomien portaikko, Terminator 2:n Cyberdyne, Arpinaaman loppuammuskelu ym. Nyt ei enää tarvitse sohvan nurkassa passiivisena jännittää, kuinka käy, vaan voit ottaa ohjat omiin käsiisi. Action Movie Tactics antaa sinun asettua sankareiden (tai pahisten!) puolelle ja katsoa miten sinä hoitaisit tilanteen selvittelyn silloin kun puhe ei enää riitä.

**Pelin idea ja tavoitteet:** Peli on reaaliaikainen/vuoropohjainen taktinen ammuskelupeli, jossa annat komentoja sankarille tai sankariryhmälle. Pelimekaniikka toimii niin, että voit osallistua tapahtumiin reaaliaikaisesti, mutta kun tilanne vaatii koordinoitia tai suunnittelua, voit pysäyttää toiminnan hetkeksi toimintojen jakoa varten. Pysäytystilassa voit laittaa valitun hahmon tekemään eri asioita, esim juoksemaan suojaan. Älä kuitenkaan mieti liikaa, sillä pysäytystilaan varattu aika on rajallinen. Kun otat pausen pois, peli alkaa taas pyöriä ja tapahtumat etenevät painollaan. Voit kuitenkin myös pelin pyöriessä reagoida tekemällä toimintoja lennosta. Tavallaan peli taiteilee siis taktisen naksuttelun (XCOM/Fallout), 3rd person shootterin ja reaaliaikastrategian välimaastossa. Tarjolla olevat toiminnot riippuvat valitusta hahmosta ja simuloitavasta toimintaleffan kohtauksesta. Esimerkiksi Matrixin kohtauksessa voisi tavallisten toimintojen kuten liikkumisen (0), ampumisen (1) ja aseen lataamisen (2) lisäksi liikkua tehden akrobaattisia temppuja (3), jolloin sinuun on vaikeampi osua, mätkiä kungfuliikkeitä (4) tai napata ase viholliselta (5). Bruce Williksen hahmolla Die Hard leffoista taas olisi kyky "Taunt", jolla voisi pilkata ja ärsyttää vihollisia. Pelin vaihtelu tuleekin siitä, että joka kohtauksessa on eri toiminnot/kyvyt käytettävissä, joilla tilanteesta on selvittävä. Kun kenttä on pelattu läpi tai epäonnistuttu, voi yrityksen jakaa elokuvana eri kuvakulmin.

**Rahoitus-/ansaintamalli:** Peli olisi avoin ja ilmainen, mutta tuotto tulisi sivuston ja mobiilipelin mainoksista ja Ransom-mallilla: yhteisö saa ehdottaa ja äänestää eurolla/dollareilla minkä kohtauksen toteutamme seuraavaksi ja kun riittävä potti on kasassa alamme mallintamaan hahmoja, kenttiä ja skriptaamaan toimitoja ja toimintaa.

**Toteutuksen suunitelma:** Hyvänä puolena tässä pelissä on, että mallinnettavaa ei ole aivan järjettömästi, sillä toimintaelokuvien kohtaukset tapahtuvat hyvin rajatulla alueella. Pelikerhon projektissa riittäisi, että toteutettaisiin näistä edes yksi. Samoin hahmoja on rajattu määrä. Alla mietittynä joitain tehtäviä työpäiväarvioineen (8h / pvä):

* Kentän mallinnus (13d)
* Kentän tekstuurit, valaisu ym. (7d)
* Pelihahmojen lowpoly mallinnus, riggaus ja animointi (13d / hahmo)
* Yksikoiden perustilan ohjelmonti (3d)
* Toimintojen ohjelmointi (liike, ampuminen, lataus, temppuliike, kungfu, aseen ryöväys -> 3-7d / toiminto)
* Yksinkertainen tekoäly (24d)
* Alkuvalikot ym. grafiikan teko (7d)
* Alkuvalikot, lataus-tallennus ym. ohjelmointi (14d)




## 2. Demon's Hack
**Pelin tiedot**: "Demon's Hack", mobiili/PC, single player multiplayer ominaisuuksilla.

**Pelin tarina**: Antisankari herää tyrmästä outo merkki kädessään (Kainin merkki). Jotta hän saa selvitettyä menneisyytensä ja sen, miten hän on päätynyt tyrmään, hänen pitää etsiä vastaukset tyrmän syövereistä. Hänellä on myös herätessään outo jano, joka raastaa hänen mieltään koko ajan... mikä tämä on ja millä sen janon saa sammutettua?

**Pelin idea ja tavoitteet**: Pelin ideana on risteyttää roguelike dungeon crawler ja demon's souls / dark souls -pelit niiden roolipelimäisillä ja moninpelaaja ominaisuuksilla. Eli 2D rogue like hack 'n slash rpg.

Pelin grafiikka olisi ns. tile grafiikkaa, jolloin suurimmaksi osaksi pelin kehittämisen aikaa voi käyttää pelin ominaisuuksien hiomiseen grafiikan sijaan.

Moninpeli osiosta ideana olisi seuraava:
Kun pelaaja aloittaa pelaamisen, hän pelaa omassa maailmassaan, mutta jos pelaaja pelaa esim. netti päällä, hän on myös liittyneenä muihin pelaajiin demon's souls tyylisesti. Eli Pelaaja voi kutsua muita pelaajia auttamaan omassa maailmassa tai voi hyökätä muiden maailmaan jahtaamaan muita pelaajia.


**Toimintasuunnitelma**: 

* ensiksi luodaan ensimmäinen taso luolasta grafiikoineen ja siihen toiminnallisuus
* luolaston jälkeen vihollinen ja sen tekoäly ja niiden tiputtama aarre tai valuutta
* roolipeliominaisuudet, esim. kokemuksen ja tavaroiden kerääminen ja päivittämin
* tehdä muutama käsin tehty kerros luolastoon ja loppuun vaikka sitten jonkinlainen päävastus
* mahdollisesti luolaston satunnainen luominen


_Kommenttina: http://www.gamasutra.com/view/news/123031/Analysis_The_Eight_Rules_Of_Roguelike_Design.php_