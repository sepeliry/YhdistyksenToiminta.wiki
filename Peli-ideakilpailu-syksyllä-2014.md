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


## 3. Kyōiku kanji Quest - Quest of the 47 Ronin
**Pelin tiedot**: "Kyōiku kanji Quest", PC, single player (+ co-op multiplayer). Roguelike japanilaisten kanji-merkkien opiskeluun.

**Pelin tarina**: Peli lainailee surutta Japanilaisia klassikoita ja pyrkii ratsastamaan japanihypellä. Esimerkiksi pelin taustatarina on mukaelma [47 roninin tarinasta](http://fi.wikipedia.org/wiki/47_r%C5%8Dninia). He lähtevät kostamaan isäntänsä surmaa ja tunkeutuvat ilkimysuprseeri Kiran kartanoon peräkanaa (tai muutama kerrallaan monenpelaajan tilassa). Kartanossa on kuitenkin kellari, joka tuntuu muuntuvan ja jatkuvan aina vain syvemmälle. Kellarissa asustaa monenlaista mörköä ja on selvää, että kaikki 47 roninia eivät selviä hengissä. Uhrauksia on tehtävä, jotta syvällä lymyilevä demonisen häijy Kira saisi ansionsa mukaan.

**Pelin idea ja tavoitteet**: Peli on roguelike, jonka "grafiikat" eivät olekaan [ASCII](http://fi.wikipedia.org/wiki/ASCII) merkkejä, vaan japanilaisia kirjaimia. Esimerkiksi puu on "木", portaikko on "段" jne. Kuvaukset ovat kuitenkin englanniksi, joten "katso"-toiminnolla saa kuvauksen kohteesta ihan ymmärrettävässä muodossa. Samoin toiminnot (juo, lyö, syö ym.) on ilmaistu ensisijaisesti kanjeilla ja selkokielisen kuvauksen saa vain käyttämällä "selitä"-toimintoa.  Tarkoituksena on oppia mitä eri kanji-merkit merkitsevät. Jos mahdollista peli pysyttelee koululaisille opetettavissa 1006 kirjaimen [Kyōiku kanji](http://en.wikipedia.org/wiki/Ky%C5%8Diku_kanji) perusmerkistössä. Peli muuten on melko perinteinen roguelike, joskin japaniteemalla ja muutamalla erikoisuudella:
* Ronineita, eli "elämiä" on 47. Peli ei pääty siihen, että pelaajahahmo kuolee, vaan silloin seuraava ronin astuu kartanon ovista sisään. Peli päättyy vasta kun kaikki 47 roninia ovat kuolleet. Pelattava hahmo voi koska tahansa myös palata yläkertaan, jolloin pelattavaa hahmoa voi vaihtaa. Kerätyt esineet, tapetut hirviöt ym. pysyvät luolastossa, joten voit noukkia kaatuneen toverisi varusteet. Kaikki roninit ovat hieman erilaisia ja niillä on erilaisia kykyjä. Pitää katsoa alkuperäisestä tarinasta millaisia hahmoja näistä olisi kehiteltävissä (ainakin Oishi = juoppo antisankari, Hara = kostonhimoinen jousimies jne.).
* Peli tukee montaa yhtäaikaista pelaajaa, jotka voivat koluta samaa kartanoa yhdessä ja erikseen. Kun pelattavat hahmot ovat lähellä toisiaan, vuoropohjaisuus menee synkronissa (esim 1 sekunnin aikarajalla / vuoro). Kun taas hahmot ovat kaukana toisistaan, kukin voi puuhata omaan tahtiinsa kuten missä tahansa roguelikessä. Peliohjelman mukana tulee palvelinohjelma, jolla pelin voi pystyttää. Jakamalla pavelinohjelman antamaa linkkiä voi kutsua kavereita pelaamaan.

**Toimintasuunnitelma**: 

* ideoidaan 10 ensimmäistä roninia
* tehdään satunnaisluolastogeneraattori joka esittää luolaston aarteineen, aseineen ja hirviöineen kanji merkein
* tehdään luolastosta koluttava (liikkuminen, poimiminen, lyöminen)
* luolaston tietojen tallentaminen
* inventaario, ampuminen, erikoiskyvyt ym.
* hirviöiden tekoäly, reitinhaku
* loppuvastustaja, tarina ja rakenne erikoiskentin, dialogilla ym. keinoin
* moninpeliominaisuudet
* viimeistely. esim. pikakomennot, kuten juokse ylös-/alaspäin portaille (jotta hahmon vaihto ei olisi kivuliasta)

_Kommenttina kahteen edelliseen: http://www.gamasutra.com/view/news/123031/Analysis_The_Eight_Rules_Of_Roguelike_Design.php_

## 4. Honesty
**Pelin tiedot**: "Honesty", PC, moninpeli.

**Pelin tarina**: Peli toimii periaatteessa ilman taustatarinaa. Narratiivin voi rakentaa pienellä aloitusvideolla kahdesta muodottomasta energiaolennosta puhumassa keskenään siitä, että ihmisten toiminnan täytyy olla johdonmukaista, olennot eivät vain ymmärrä ihmisten oletuksia ja johtopäätöksiä. He lähtevät yhdessä pelaajan kanssa läpi aika-avaruuden kohtaamaan ihmisiä ja heidän ajatuksiaan.

**Pelin idea ja tavoitteet**: Pelin ideana on muuttaa tiivistetty versio ihmisten välisestä kommunikaatiosta konsensuspohjaiseksi peliksi. Honestyn tavoitteena on pisteyttää ihmisten välinen kommunikaatio pelin tavoin.

Pelin ensimmäinen muoto on vuoropohjainen.
Uusia pelimuotoja voi avata keräämällä pisteitä pelaamalla peliä muiden ihmisten kanssa ja käymällä läpi ohjattuja harjoituksia.

Pelaaja voi vuoronsa aikana tehdä yhden seuraavista:
- Luoda uuden ehdotuksen (esim. max. 70 merkkiä ja 5 sanaa)
- Julistaa luodun ehdotuksen todeksi tai epätodeksi
- Osoittaa ehdotuksen loogisesta ristiriidasta vastustajan hyväksymien tai hylkäämien ehdotusten välillä
- Ehdottaa argumentointi- tai muuta virhettä

Piste-erot syntyvät, kun vastustaja hyväksyy joko argumentointivirheen tai loogisen ristiriidan, muuttaa hyväksyntänsä tai poistaa argumenttinsa. Myös mihinkään pelialueen ehdotukseen yhdistämättömät ehdotukset synnyttävät piste-eroja.
Mikäli vastapuoli ei hyväksy mitään ristiriitoja tai argumentointivirheitä, hänestä tulee todennäköisesti ruudunkaappausviihdettä. Tämä toimii motivaattorina kummallekin osapuolelle pysyä rehellisenä ja kohteliaana.

Peli jatkuu, kunnes jäljellä on enää yksi pelaaja tai kun päästään ennalta määriteltyyn piste-eroon.

**Toimintasuunnitelma**: 

* valitaan kehitysympäristöksi Python 3.4:n Qt-kirjasto PySide
* ohjelmoidaan pelaajan vuorotoimintoja vastaavat toiminnot
* luodaan graafinen ympäristö, jonka ulkonäköä ja asettelua pelaaja voi halutessaan muuttaa
* luodaan pelaajien toiminnoille äänimaailma ja pari taustamusiikkitiedostoa
* ohjelmoidaan peli lähtökohtaisesti hotseatiksi
* rakennetaan pieniä tutoriaalitoimintoja pelaajan avuksi
* pelin toiminnallisuutta verkon yli tulee kehittää koko projektin ajan
* Github olkoon apuna versionhallinnassa, kaikki hotseat-version materiaali tallennetaan Sepeli ry:n repositorioon, jotta materiaali on kaikille avointa, verkko-ohjelmoinnin materiaali vapautetaan yleiseen käyttöön, kun se on hyvän käytännön mukaista