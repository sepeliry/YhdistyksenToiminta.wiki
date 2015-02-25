# Jypeli

Jypeli on 2D-pelien tekemiseen tarkoitettu pelinkehityskirjasto C#-ohjelmointikielelle. Se tarjoaa mm. seuraavat ominaisuudet:
* yhtenäisen ja helppokäyttöisen ohjelmointirajapinnan 
* fysiikkamoottorin,
* [suomenkieliset käyttöohjeet](https://trac.cc.jyu.fi/projects/npo/wiki/KirjastonOhjeet)
* valmiita pelipohia, tehosteita, aseita ym. assetteja

Tälle sivulle on kerätty linkkejä ja vinkkejä Jypelin käyttöön.

## Asentaminen

Ohje Jypelin asentamiseen löytyy [täältä](https://trac.cc.jyu.fi/projects/npo/wiki/KurssiSoftat). Jos koneesi on suht. tuore (Windows 8) ja levyllä on tilaa, asenna suositeltu Visual Studio Express 2013 + XNA + Jypeli. Vanhemmalle koneelle kannattaa asentaa [Visual C# 2010](https://trac.cc.jyu.fi/projects/npo/wiki/KurssiSoftat#bJOSeioleProUltimate-versiota) (ihan sivun lopussa).

## Kerhon 3-osainen Jypeli-koulutus

Helmikuussa 2015 kerholla pidettiin 3-osainen koulutus Jypelin käytöstä seuraavalla rakenteella:
* **1. osa**: ohjelmoinnista, työkaluista ja ensimmäisen pelin ohjelmointi. [Lataa kalvot (PDF) muistiinpanoineen](https://github.com/sepeliry/Pelikerho/blob/master/Kalvot/6jypeli.pdf?raw=true).
Katso myös [Pong-opas](https://trac.cc.jyu.fi/projects/npo/wiki/Pong/Johdanto).
* **2. osa**: C# kielen perusrakenteita eli muuttujat, ehdot, silmukat. [Lataa kalvot (PDF) muistiinpanoineen](https://github.com/sepeliry/Pelikerho/blob/master/Kalvot/7csharp.pdf?raw=true). Katso myös [apuja ohjelmointiin -sivut](https://trac.cc.jyu.fi/projects/npo/wiki/ApujaOhjelmointiin).
* **3. osa**: Jypelin valmiit rakenteet eli pelipohjat, pelioliot, ajastimet, aseet, aivot, tehosteet jne. Tutustu opaslistaan alla.

## Itse tehtävät oppaat ja harjoitteet

| Opas    | Kuvaus | Mitä opit  | Vaikeustaso  |
| ------------- |:-------------|:-----|:-----:|
| [Pong](https://trac.cc.jyu.fi/projects/npo/wiki/Pong/Johdanto)    | Yksityiskohtainen opas 1. pelin tekemiseen Jypelillä  | Fysiikkapeli, reunat, ohjaimet, tapahtumat, refaktorointi | Helppo |
| [Tankkipeli](https://trac.cc.jyu.fi/projects/npo/wiki/tankkipeli/johdanto)  | Opit käyttämään laajemmin Jypelin tarjoamia valmispalikoita. | Valmissisällöt: tankki, aseet, räjähdykset  | Keskivaikea |
| [Läpsylintu](https://trac.cc.jyu.fi/projects/npo/wiki/Lapsylintu/Vaihe1)  | Flappy Birdsin inspiroima opas | Tasohyppelypelipohjan käyttöä, animointia, ajastin, kentän lataamista tiedostosta | Keskivaikea |
| [Koppi](https://trac.cc.jyu.fi/projects/npo/wiki/Koppi/Johdanto) | Naksuttele hiirellä koppeja putoavista omenoista | Hiiren käyttö pelissä | Helppo |
| [Pelinkaltainen ohjelmointiharjoitus](https://github.com/juherask/jypeliharjoitus) | Pelaa peliä koodaamalla. Saatko Pacmanin maaliin? | C#-kielen perusteita, Jypelin peruskäyttöä | Helppo |
| [Fysiikkaliitokset](https://trac.cc.jyu.fi/projects/npo/wiki/LiitostenKayttaminen)  | Hill Climb Racing tai Porrasturvat tyyppisten pelien ensimmäinen askel | Jypelin fysiikkamoottorin edistynyttä käyttöä | vaikea (ei kokonainen opas) |
| [Ajorata](https://trac.cc.jyu.fi/projects/npo/wiki/AutoRataOhje) | Ylhäältä kuvatun autopelin ensimmäinen askel | Taulukot, segmentit | vaikea (ei kokonainen opas) |
| [Tekstiseikkailu](https://trac.cc.jyu.fi/projects/npo/wiki/koodauskerho/TekstiseikkailuGUI) | Peli, jota pelataan antamalla tekstimuotoisia komentoja. | WFP (ei Jypeliä vaan peli tehdään Windows ohjelmana), mekkijonojen käsittelyä, olioajattelua, tietorakenteet. | Vaikea |