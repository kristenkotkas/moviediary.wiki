## Etapp 3

### 1.7 Ajax viited
> Kui filmide lehel otsitud filmile järjehoidja teha, siis järjehoidjaga otse sellele lehele minnes laetakse filmi sisu automaatselt. Samuti saab kasutada edasi-tagasi nuppe, et liikuda otsitud filmide vahel.

### 2.2 Pangalingi kasutamine
> Mina-lehel on link 5-eurose annetuse tegemiseks, mis suunab edasi kohalikus masinas pordil 8083 jooksvasse Pangalink-net serverisse. Makse sooritamise/katkestamise järel suunatakse tagasi veebirakenduse lehele, mis teavitab vastavalt tehingu õnnestumisest või katkestamisest.

### 2.6 Võrguühenduseta kasutatav vähemalt osa funktsionaalsust
> Võrguühendusta on võimalik näiteks vaadata filmide soovide nimekirja, kus kui kasutaja on varem sellel lehel käinud, siis on brauser ära salvestanud kõik staatilised failid ning local storage'sse on salvestatud filmide nimikiri, mida kuvatakse.

### 5. Jooksvad võtted
## CSS kehtivus

<u>font-awesome.css</u>  
![](https://puu.sh/uPVYl/f12565ae64.png)  
https://github.com/FortAwesome/Font-Awesome/issues/4207

<u>materialize.css</u>  
![](https://puu.sh/uQ1dT/8a6b2fada4.png)   
Need on brauserite spetsiifilised @keyframes variandid. Nende jaoks on cssis olemas ka standardile sobivad @keyframes variandid.

## HTML kehtivus
`movies.hbs`
Samad vead, mis eelmiselgi korral:

<u>Enne filmi otsimist</u>
![](http://puu.sh/uFTcr/5b93a167ec.png)
Võib lugeda valepositiivseks, sest sinna lisatakse sisu (filmi nimi) alles pärast filmi valimist. Olles see tehtud, antud viga ei esine.

<u>Pärast filmi otsimist</u>
![](http://puu.sh/uFTQX/5030a26435.png)
1. Antud juhul peab nii olema, sest `body`le lisatakse `background` jooskvalt JavaScriptiga. <br>
2. 100% peaks täiesti õige väärtus olema.

`history.hbs`

![](https://puu.sh/uZe0c/f8c5214018.png)
80% peaks täiesti õige olema.