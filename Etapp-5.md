## Etapp 5

### 3.3 Automaattestid
> Testimiseks sai kasutatud JUnit, Vertx-Unit, Selenium, Awaitility ja H2database teeke.  
Testid katavad põhilist funktsionaalsust nagu sisselogimine, navigeerimine, mitmekeelsus, filmi vaatamise lisamine nii soovidesse kui ka vaatamistesse, soovide kuvamine, kasutaja detailide kuvamine ja messenger-i funkstionaalsus.

### 5. Jooksvad võtted
## CSS kehtivus

<u>font-awesome.css</u>  
![](https://puu.sh/uPVYl/f12565ae64.png)  
https://github.com/FortAwesome/Font-Awesome/issues/4207

<u>materialize.css</u>  
![](https://puu.sh/uQ1dT/8a6b2fada4.png)   
Need on brauserite spetsiifilised @keyframes variandid. Nende jaoks on cssis olemas ka standardile sobivad @keyframes variandid.

## HTML kehtivus

![](https://puu.sh/vtHzq/7d9be0791e.png)

Kõikidel lehtedel, kus on `<noscript></noscript>`, antakse mõndadest browseritest (nt Chromes) JavaScriptiga laetud koodist mitu errorit, seda sellepärast, et browser üritab seda koodi escapeda, ning validaator annab selle kohta vea, nt. Mozilla Firefoxis võetud koodis seda viga ei esine ja antud osa koodist on valiidne.

`user.hbs`

![](https://puu.sh/vtI5s/73281d321a.png)

User lehel JavaScriptiga laetud kood annab kokku 26 errorit. Need kõik tulevad Google Maps'ist.

`movies.hbs`

Pärast filmi otsimist
![](http://puu.sh/vtJwH/ae74793973.png)
Antud juhul peab nii olema, sest `body`le lisatakse `background` jooskvalt JavaScriptiga.

`series.hbs`

Pärast sarja otsimist
![](https://puu.sh/vtJOw/e4b2de41bb.png)
Sama mis filmilgi, et antud juhul peab nii olema, sest `body`le lisatakse `background` jooskvalt JavaScriptiga.