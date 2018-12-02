Jõudlusteste tegime loadimpact.com-is.

User scenario script oli järmgine: 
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