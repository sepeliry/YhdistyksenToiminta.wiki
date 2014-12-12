Pelin käyttöliittymä

Avoimet: 
* Onko näkymässä 1 kerros/ruutu, 1 huone vai koko kartta kerrallaan (eli kamera liikkuu pelaajan mukana).

Pelimekaniikka:
* Roninien vaihto
 * Pikavaihto on mahdollista, mutta rajoitettu. Esim 1/krt per kerros. Mahdollisesti vain jo putsatulla levelillä.
* Tehtäviä kuten: kannattaa hiippailla läpi, esim. saa 

Koodi:
* Tekniikka: C#, Javascript, Python? Engine määrää, mutta tarvitaan ainakin:
 * Tuki UTF-8 (TODO: tarkista, että merkistö tukee Kanji merkkejä)=
 * Monen alustan tuki. Myös mobiili.
 * Voi zoomata, jolloin kamera seuraa pelaajaa.
 * Mielellään lyhimmän polun haku, näkökenttä (line-of-sight) ym.

* Vaiheet
 1. Kentän lataus tiedostosta
 1. Numeronäppäimiöstöllä/hiirellä liikuteltava pelaaja
 1. Merkkien selitykset kun osoittimen vie päälle (Look-toiminto).
 1. Viholliset
 1. Näyttö Roninin ominaisuuksille
 1. Roninin vaihtomekanismi ovella
 1. Inventaario ja sen käsittely
 1. Toiminnot (juo, syö, lepää ym.)
 1. Välivastukset, pelin rakenne (mitkä kiinteät levelit missäkin)
 1. Tutoriallevel

Sisällöt
* 47 roninin kuvaukset, tausta, persoona, erottava tekijä / erikoispiirre
 * roninien väliset suhteet (kilpailu, inhoaminen, ystävyys).
 * eri aseet / pätevyys, ominaisuudet voima, tarkkuus.
* vihollistyypit
* päävihollisen tarina, tausta, eritysipiirteet, vaikuttimet etc.
* hakemisto merkeille ja niiden merkityksille.
 * mielellään 1001 yleisimmän joukosta
 * lista asioista, joille tarvitaan nimi
* kartta kartanon ensimmäisestä kerroksesta (josta käynti alas)
* valmiskarttoja / karttaesimerkkejä muutamasta ensimmäisestä kellarikerroksesta
* esinelista (aseet, panssarit, sakepullot, kirjat (esim. Sun Tzu) ym. mitä voidaan keksiä japanikulttuurista.

Assetit:
- Äänitehosteet
- Musikki
- Hyvä fontti

Jatkokehitysideat:
- Monelle ri
