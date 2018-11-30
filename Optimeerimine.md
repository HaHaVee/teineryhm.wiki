## Veebirakenduse optimeerimine

Kirjas rakenduse optimeerimise eelsed näitajad (alla laetavate elementide arv, alla laetud elementide mahud, järjekord ja nende alla laadimiseks kulunud aeg). Nendele lisaks võiksid olla toodud ka mõned agregaatnäitajad (nt. PageSpeed indeks, lehe esitamiseks kulunud aeg).
Kirjas lahendused, mida soovitati kasutada lehe optimeerimiseks või mille kasutamist kaaluti optimeerimise käigus.
Kirjas, kas eeltoodud lahendused võeti kasutusele või mitte. Igal lahendusel, mida kasutusele ei võetud, peab olema juures põhjendus, miks seda ei kasutatud. Igal lahendusel, mis võeti kasutusele, peab olema juures põhjendus, miks see kasutusele võeti (st. kui palju see mõjutas esimeses punktis toodud näitajaid).
Kirjas rakenduse optimeerimisele järgnenud seisu näitajad ja saadud võit võrreldes algseisuga.

### Google Pagespeed algandmed:
* Kiiruse skoor: 67 (_keskmine_)
* First Contentful Paint: 2.9 s (_keskmine_)
* Speed Index: 11.3 s (_halb_)
* Time to Interactive: 3.0 s (_hea_)
* First Meaningful Paint: 2.9 s (_keskmine_)
* First CPU Idle: 2.9 s (_hea_)
* Estimated Input Latency: 10 ms (_hea_)

### Google PageSpeed lõppandmed:
* Kiiruse skoor: 98 (_hea_) **Areng 31 punkti võrra**
* First Contentful Paint: 1.9 s (_hea_) **Areng 1 s võrra**
* Speed Index: 2.1 s (_hea_) **Areng 9 s võrra**
* Time to Interactive: 2.2 s (_hea_) **Areng 0.8 s võrra**
* First Meaningful Paint: 2.0 s (_hea_) **Areng 0.9 s võrra**
* First CPU Idle: 2.1 s (_hea_) **Areng 0.8 s võrra**
* Estimated Input Latency: 10 ms (_hea_) **Ei muutunud**

**Mida soovitati teha:**
1. Reduce server response times (TTFB)
2. Eliminate render-blocking resources: Soovitati lisada mitteolulistele JS failidele async attribuut, et leht ei peaks laadides ootama nende failide kohalejõudmist, ja CSS failide meediatüübi täpsustamist, et ei peaks samuti ootama kõikide CSS failide laadimise järel. 
3. Minify JavaScript
4. Defer unused CSS

**Mida võeti kasutusele:**
* Lisasin Bootstrapi ja Jquery JS failidele async omaduse, sest nad ei ole lehte algselt laadides vajalikud, vaid alles tulevad kasutuse käigus mängu. Seega ei pea leht ootama nende järel alguses. Ka CSS-s eemaldasin mõttetuid ridu, kui võimalik, eraldasin media CSS-i eraldi faili, et ei peaks neid ridu läbima iga lehe laadimisel. (2)
* Ei eemaldanud Bootstrapi CSS faili, sest tegelikkuses määrab see enamuse lehe välimusest. Asendasin aga kõik Jquery ja Bootstrapiga seotud failid minified versioonideks. (4, 3)
* Minifyisin esilehega seotud JS faili (võitsin avalehel 1010b) ja CSS faili (648b). Mififyimine teeb faili kompaktsemaks, mistõttu tema laadimine võtab vähem aega (seega ka lehe laadimine). Sama kordasin ülejäänud meie poolt loodud CSS ja JS failidega. (3)

**Mida ei võetud kasutusele:**
1. Esimest soovitust ei võetud kasutusele Heroku iseärasuste pärast. Kuna Herokus on meil tasuta konto, siis mingi aeg peale serveri mittekasutust laeb Heroku lehe ressurssid n-ö maha. Seega kui üle mõninga aja jälle lehele minna, läheb alguses kauem aega, sest tasuta kontoga Heroku laeb kõik ressurssid uuesti üles. See juhtus ka PageSpeed testi jooksul ning on tasuta konto puhul vältimatu.

### Pingdom testi algandmed:
* Performance grade: 91
* load time: 7.66 s
* page size: 138.7 KB
* requests: 8

### Pingdom testi lõppandmed:
* Performance grade: 94 **Areng 3 p võrra**
* load time: 472 ms **Areng 16-kordne**
* page size: 70.5 KB **Ligikaudu 2-kordne areng**
* requests: 8 **Jäi samaks**

**Mida soovitati teha:**
1. Add Expires headers
2. Compress components with gzip
3. Use CDN

**Mida võeti kasutusele:**
* Cache lubab vähendada ressursside laadimisaega ning gzip vähendab failide suuruseid, mistõttu lisasin GET meetodidesse:
`res.setHeader('Cache-Control', 'private, max-age=25920');` ning samuti lisasin NPM Compression middleware'i, mis kasutab gzipi. Expires header siin kasu ei too, sest expires ja max-age attribuutide olemasolul on max-age attribuudil prioriteet ning jooksutatakse tema.  (1, 2)
* Kasutame juba suurimate ressursside puhul CDN valikuid (bootstrap ressurssid).

### GTmetrix algandmed:
* PageSpeed skoor A
* YSlow skoor A
* Fully loaded time: 0.8 s
* Total Page Size: 140 KB
* Requests: 8

### GTmetrix lõppandmed:
* PageSpeed skoor A **Jäi samaks**
* YSlow skoor A **Jäi samaks**
* Fully loaded time: 0.9 s **Halvenes 0.1 s võrra**
* Total Page Size: 73.2 KB **Paranes ligikaudu 2 korda**
* Requests: 8 **Jäi samaks**

**Mida soovitati teha:**
1. Minify Javascript
2. Defer parsing of Javascript

**Mida võeti kasutusele:**
* Minifysin kõik JS failid (eelnevalt juba PageSpeedi jaoks) (1) ning defer-i asemel kasutasin async attribuuti CDN JS failide jaoks. (2)


***


