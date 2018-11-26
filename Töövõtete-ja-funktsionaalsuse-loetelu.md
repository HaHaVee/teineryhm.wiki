## Etapp 1
## Etapp 2
## Etapp 3

* Autoriseerimine: Ainult registreeritud kasutajad saavad näha lehte [/saladus](https://blooming-mesa-29689.herokuapp.com/saladus).
* Autentimine: Meie kasutajad ei saa veel Facebooki ega Google'i kasutajaga registreerida/sisse logida, kuid õige pea lisame ka selle võimaluse.
* Andmete salvestamine andmebaasi: Kasutajate registreerimine ja sisse logimine nõuab andmete salvestamist andmebaasi.
* Mitmekeelne kasutajaliides: Eestikeelsed leht wizardile on olemas, ligi pääseb URL-i kaudu.
* Meldimine: Kui kasutaja tahab minna "/saladus", siis ilmub kõigepealt sisse logimise lehekülg. Seejärel suunatekse kasutaja lehele "/saladus".
* Javascript-ga lehel muudatuste tegemine vastusena kasutaja tegevustele: esilehel üritades järgmisele lehele minna välju täitmata tuleb error, edasi ei lasta enne kõikide täitmist/vajutades esilehel fixed-term avaneb modal js-ga.


## Etapp 4

* Autentimine: Google autentimine on töökorras.
* Veebilehel sisu esitamine kaardil: Tartu parkimistsoonide kaart.
* Otsingumootorile optimeerimine: Igal lehel peab on sisukas pealkiri, määratletud keel (atribuut lang), päises toodud lehe kirjeldus ja võtmesõnad (element <meta>), lingid rakenduses omavad sisulist (viidatavat lehte kirjeldavat) teksti sisus ja alt atribuudis, juurlehel on päise kirjeldatud seosed alamlehtede ja eri keelte/kultuuride versioonidele (element <link> erinevad atribuudiga rel märgitud suhted). Lehekülje semantiline info on märgendatud schema.org nõudeid järgides. Olemas on ka sitemap.xml ja robots.text.

## Etapp 5

* Automaatteavitus: hetkeversioon meili ei saada, sest temaga pole veel õige meilikonto seotud, kuid funktsionaalsus ise parooli ja konto lisamisel saadab meili üürnikule ning kutsub ta allkirjastama.
* Lisatud Google Analytics, mis jälgib veebilehe statistikat
* SmartID-ga autentimine: /fourth lehel alla riigiks EE sisestades ja näiteks testisikukoodi 10101010005 kasutades tuleb staatus isLoggedIn, ehk logimine/autentimine õnnestus.