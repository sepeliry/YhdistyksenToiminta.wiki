## Roolitus

Toimenkuva | Henkilö | Kuvaus
--- | --- | ---
**Project manager (PM)** | N.N. | Pitää pelin tekemisen oikeilla raiteillaan. Ei puutu yksityiskohtiin vaan auttaa ja mahdollistaa. Kohdentaa resursseja ym.
**Ohjelmistoarkkitehti (SWA)**  | N.N. | Pelin rakenne ja koodin korkean tason suunnittelu
**Koodari 1 (senior) (C1)** | N.N. | Pelimoottorin käyttö ja laajentaminen, tekoäly, lyhimmät polut
**Koodari 2 (junior) (C2)** | N.N. | Käyttöliittymä ja toimintojen toteutus
**Koorari 3 (junior) (C3)** | N.N. | Sisältöjen lataus, sisältögeneraattorit ja -editorit
**Tekninen kirjoittaja/Viestijä (PR)** | N.N. | Käyttöohjeet, mainosmateriaalit, pelinteon dokumentointi, viestintä kerhon sisällä (viikkokatsaukset) ja ulkopuolelle (some). 
**Sisällöntuottaja 1 (W1)** | N.N. | Vastuu pelihahmoista ja dialogista. Myös viholliset ja pääpahikset. Paljon luovaa kirjoittamista.
**Sisällöntuottaja 2 (W2)** | N.N. | Vastuu käsin tehdyistä kartoista, niiden välisistä siirtymistä, tilojen kuvauksista ja tarinasta. Paljon pikkutarkkaa nysväystä ja luovaa kirjoittamista.
**Äänisuunnittelija (SD)** | N.N. | Äänitehosteet ja taustamusiikki.


## Pelin käyttöliittymä

### Avoimet: 
* Onko näkymässä 1 kerros/ruutu, 1 huone vai koko kartta kerrallaan (eli kamera liikkuu pelaajan mukana).

## Koodi

### Tekniikka: C#, Javascript, Python? Engine?
Enginen valinnassa huomioitava:
* Tuki UTF-8 (TODO: tarkista, että merkistö tukee Kanji merkkejä)=
* Monen alustan tuki. Myös mobiili.
* Voi zoomata, jolloin kamera seuraa pelaajaa.
* Mielellään lyhimmän polun haku, näkökenttä (line-of-sight) ym.
(Python saanut kannatusta. Valittaneen?)

### Työkalut
* Karttaeditori ja tiedostomuoto kartoille
* Hahmoeditori ja tiedostomuoto ihmisille/olennoille
* Esine-editori ja tiedostomuoto

### Vaiheet
1. Kentän lataus tiedostosta
1. Numeronäppäimiöstöllä/hiirellä liikuteltava pelaaja
1. Merkkien selitykset kun osoittimen vie päälle (Look-toiminto).
1. Näyttö Roninin ominaisuuksille
1. Viholliset, jotka hortoilevat, hyökkäävät jne.
1. Keskustelusysteemi vihollisten kanssa
1. Roninin vaihtomekanismi
1. Inventaario ja sen käsittely
1. Toiminnot (juo, syö, lepää ym.)
1. Kentistä (kerroksesta) toiseen siirtyminen
1. ...

## Sisällö
* 47 roninin kuvaukset, tausta, persoona, erottava tekijä / erikoispiirre TODO: lista wikiin
* vihollistyypit (kuvaukset, ym.)
* päävihollisen tarina, tausta, eritysipiirteet, vaikuttimet ym.
* hakemisto merkeille ja niiden merkityksille.
 * mielellään 1001 yleisimmän joukosta
 * lista asioista, joille tarvitaan nimi
 * voidaan generoida kartoista, hahmo ja esinelistoista
* kartta kartanon ensimmäisestä kerroksesta (josta käynti alas)
* valmiskarttoja / karttaesimerkkejä muutamasta ensimmäisestä kellarikerroksesta
* esinelista (aseet, panssarit, sakepullot, kirjat (esim. Sun Tzu) ym. mitä voidaan keksiä japanikulttuurista.

## Assetit
* Äänitehosteet
* Musikki
* Hyvä fontti

## Jatkokehitysideat:
- Monen pelaajan mahdollisuus