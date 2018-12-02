Jõudlusteste tegime loadimpact.com-is.

## Jõudlustesti kirjeldus
Testi tegime 5 minuti jooksul ja maksimaalseks virtuaalkasutajate arvuks oli 20. Esimese 1 minuti jooksul kasvas kasutajate arv 1st 20ni ning viimased 4 minutit oli pidevalt 20 virtuaalkasutajat.
### User scenario
```
http.page_start("Page 1")
http.request_batch({
    {"GET", "https://blooming-mesa-29689.herokuapp.com/"},
})
http.request_batch({
    {"GET", "https://blooming-mesa-29689.herokuapp.com/stylesheets/landing.css"},
    {"GET", "https://blooming-mesa-29689.herokuapp.com/scripts/landing.js"},
})
http.page_end("Page 1")

client.sleep(10)

http.page_start("Page 2")
http.request_batch({
    {"GET", "https://blooming-mesa-29689.herokuapp.com/second"},
})
http.request_batch({
    {"GET", "https://blooming-mesa-29689.herokuapp.com/stylesheets/page2.css"},
})
http.page_end("Page 2")

client.sleep(10)

http.page_start("Page 3")
http.request_batch({
    {"GET", "https://blooming-mesa-29689.herokuapp.com/third"},
})
http.request_batch({
    {"GET", "https://blooming-mesa-29689.herokuapp.com/stylesheets/page3.css"},
    {"GET", "https://blooming-mesa-29689.herokuapp.com/scripts/page3.js"},
})
http.page_end("Page 3")

client.sleep(10)

http.page_start("Page 4")
http.request_batch({
    {"GET", "https://blooming-mesa-29689.herokuapp.com/fourth"},
})
http.request_batch({
    {"GET", "https://blooming-mesa-29689.herokuapp.com/stylesheets/page4.css"},
})
http.page_end("Page 4")

client.sleep(10)
```
### Graafikud ja tabelid
Virtuaaltesti läbiviimise lõpuks saime järgmised tulemused: 

***

![VU load time ja VUs active graafik](https://i.imgur.com/GqI1ZGi.png)

***

![Page1+Page2](https://i.imgur.com/m5cgvzD.png)

***

![Page 3+Page 4](https://i.imgur.com/AunA9kd.png)

***

![Pages data](https://i.imgur.com/jrIihjW.png)

***

![Overall](https://i.imgur.com/CFOMhI1.png)

***

## Analüüs
Testide tulemusena saime teada, et meie veebirakenduse lehed kaks, kolm ja neli , ehk [Contract Overview](https://blooming-mesa-29689.herokuapp.com/second) , [Tenant selection](https://blooming-mesa-29689.herokuapp.com/third) ja [Overview](https://blooming-mesa-29689.herokuapp.com/fourth) lehed võtsid virutaalkasutajatel üleslaadimiseks keskmiselt kõik võrdselt ühevähe aega, ehk 17-18ms. Keskmiselt peaaegu kaks korda rohkem aega üleslaadimiseks, 30ms, läks aga esimesel lehel, ehk [Contract creation](https://blooming-mesa-29689.herokuapp.com/) lehel. See on tegelikult ka loogiline, kuna esimese lehe [Javascript fail](https://blooming-mesa-29689.herokuapp.com/scripts/landing.js) on teiste lehtede js failidest palju mahukam.

***
Lisaks kuna näeme ülalpool olevast viimasest tabelist, et kõigi responside staatus oli 200 OK, siis võime järeldada, et serveri ega rakendusepoolseid probleeme ei tekkinud, ehk veebirakendus töötab korrekselt.