## Etapp 7

### 5. Jooksvad võtted
## HTML kehtivus

![](https://puu.sh/vtHzq/7d9be0791e.png)

Kõikidel lehtedel, kus on `<noscript></noscript>`, antakse mõndadest browseritest (nt Chromes) JavaScriptiga laetud koodist mitu errorit, seda sellepärast, et browser üritab seda koodi escapeda, ning validaator annab selle kohta vea, nt. Mozilla Firefoxis võetud koodis seda viga ei esine ja antud osa koodist on valiidne.

`user.hbs`

![](https://puu.sh/vtI5s/73281d321a.png)

User lehel JavaScriptiga laetud kood annab kokku 26 errorit. Need kõik tulevad Google Maps'ist.

`movies.hbs`

Pärast filmi otsimist
![](http://puu.sh/vX9cc/6109b57cff.png)
Antud juhul peab nii olema, sest `body`le lisatakse `background` jooskvalt JavaScriptiga.
Lisaks esineb erroreid MaterializeCSS Datepickeris.

`series.hbs`

Pärast sarja otsimist
![](https://puu.sh/vtJOw/e4b2de41bb.png)
Sama mis filmilgi, et antud juhul peab nii olema, sest `body`le lisatakse `background` jooskvalt JavaScriptiga.

`history.hbs` 
ja
`statistics.hbs`

![](https://puu.sh/vX9jM/9177d64ba1.png)
Esineb erroreid MaterializeCSS Datepickeris.