## Etapp 2

### 1.3 Agregeeritud andmete esitamine
>Agregeeritud andmete esitamine töötab hetkel kasutaja enda lehel ehk "Me" lehel. Seal parempoole element kuvab kasutajate arvu süsteemis "User count". Hektel on see lihtsalt demonstreerimaks antud võtet.

### 1.5 Leheosade hilisem laadimine
>See avaldub nt. Historys, kui on üle 10 vaatamise, siis ilmub tabeli lõppu nupp "Load more..." mida vajutades päritakse andmebaasist edasi tulev info.

### 1.6 Interaktiivne ehk rakendusesisene abiinfo
>Abiinfo avaldub näiteks "History" lehel. Seal liikudes hiirega kahe <i>checkboxi</i> peale, ilmub info antud valikute kohta.

### 2.4 AJAX kasutamine
>AJAX kasutamine töötab hetkel kasutaja enda lehel ehk "Me" lehel. Seal parempoole element kuvab kasutajate arvu süsteemis "User count". Hektel on see lihtsalt demonstreerimaks antud võtet.

### 2.8 Mitmekeelne kasutajaliides
>Keelt saab hetkel vahetada sisse logimise lehel. Valides sobiv lipp alt nuppude juurest, valitakse vastav keel.

### 3.5 Rakenduse ülesseadmine testkeskkonda
>[Testkeskkond](https://movies.kyngas.eu/)  
Teenusepakkujana kasutame [Vultr'it](https://www.vultr.com/).

### 5. Jooksvad võtted
## HTML kehtivus
`movies.hbs`

<u>Enne filmi otsimist</u>
![](http://puu.sh/uFTcr/5b93a167ec.png)
Võib lugeda valepositiivseks, sest sinna lisatakse sisu (filmi nimi) alles pärast filmi valimist. Olles see tehtud, antud viga ei esine.

<u>Pärast filmi otsimist</u>
![](http://puu.sh/uFTQX/5030a26435.png)
1. Antud juhul peab nii olema, sest `body`le lisatakse `background` jooskvalt JavaScriptiga. <br>
2. 100% peaks täiesti õige olema väärtus olema.

`history.hbs`
![](http://puu.sh/uFU4Y/ae2bc6cbdd.png)
Kasutades kalendrit lisab Materialize'i raamistik JavaScriptiga need sildid, mis ei ole aga standardiga kooskõlas.