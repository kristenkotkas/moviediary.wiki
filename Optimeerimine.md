# Optimeerimine

## Näitajad enne optimeerimist
> Optimeerimise testimiseks on kasutatud logini lehte, sest see on kättesaadav ilma autentimiseta kõigile. Kuigi see leht vajab vähem faile kui mõned teised, siis optimeeringud kanduvad ka mujale ümber.

<u>[Google PageSpeed Insights](https://developers.google.com/speed/pagespeed/insights/)</u>  
![](https://puu.sh/v4Vdf/de302fdf65.png)

<u>[Pingdom Website Speed Test](https://tools.pingdom.com/)</u>
![](https://puu.sh/v4VfA/7a6f09e18e.png)

<u>Chrome inspector - Network tab - Cache disabled</u>
![](https://puu.sh/v4VBr/d32cd9c79e.png)

## Tehtud optimeeringud
> Nii Chrome inspector-ist kui ka PageSpeed-st tuli selgelt välja, et edastatavad failid on liiga suured. Failisuuruste vähendamiseks said nii JavaScript kui ka CSS failid minimeeritud.  

> Samuti oli näha, et faile ei pakita kokku. Kuigi Vert.x veebiserver juba kasutas failide kokkupakkimist, siis siiski need jõudnud need sellisel kujul brauserini. Tuli välja, et brauseri ja veebiserveri vahel olev Nginxi proksi kasutas veebiserveriga suhtlemiseks HTTP/1.0 protokolli, millega mingil põhjusel ei toetatud kokkupakkimist. Probleemi lahendas käsitsi määramine HTTP/1.1 protokollile.  

> Nii PageSpeed kui ka Pingdom hädaldasid, et ei kasutata allalaetud failide puhverdamist ning selle jaoks said kasutusele võetud Service Worker, mis esimest korda lehte külastades laeb kõik staatilised failid alla ning järgnevatel külastustel kasutab juba salvestatud kohalikke faile.  

> PageSpeed ei olnud rahul ka sellega, et ainult HTML faili laadimisega ei ole võimalik lehe nähtavat sisu ilma blokeerimata näidata. Selle lahenduseks pakuti välja minimaalselt vajalik CSS lehe päisesse panna, aga see läheb konflikti meie ainel nõutava kujunduse ja sisu eraldatuse nõudega. Praeguseks lahenduseks sai tehtud nii, et ainult lehekülje laadija CSS-ile on viide päises. Ülejäänud CSS tuleb asünkroonselt hiljem ning laadija kaob ära kui kogu CSS on laetud. Kasutaja jaoks laeb leht kiiremini, isegi kui selleks on ainult laadija animatsioon. PageSpeed pole selle lahendusega siiki rahul.  

## Vahelejäetud optimeeringud
> Pingdom soovitas staatilistel failides mitte parameetreid kasutada, sest neid ei pruugita kohalikult ära puhverdada. Meil kasutab ainult üks fondi fail seda ja see on spetsiaalselt service workerisse lisatud.  

> Pingdom soovitas ka serveerida staatilisi faile teiselt domeenilt, et nendega ei saadetaks kaasa küpsiseid. See tundub olevat liigne optimeerimine, mille jaoks eraldi alamdomeen luua, kuna staatiliste failidega saadetud küpsiste suurus kokku on Chrome inspektori järgi ~520 baiti.  

## Näitajad peale optimeerimist 
### Tähelepanekud
> Keskmine allalaetud failide suurus vähenes ~4 korda.  
> Kõik staatilised failid puhverdatakse kohalikult, välja arvatud HTML leht ise.  
> Failisuurusi saaks veelgi vähendada kui kasutada tihedamat kokkupakkimist (login lehe puhul 204KB -> 195KB), kuid see nõuab rohkem protsessori ressursse nii serverilt kui ka brauserilt ning kasvatab päringule vastamise reageerimisaega. 
> Keskmine lehe laadimise aeg kahanes ~160ms (~620ms -> ~460ms) ilma puhverduseta ja ~315ms (~620ms -> ~305ms) koos puhverdusega (Chrome inspector-iga mõõdetud).  

<u>[Google PageSpeed Insights](https://developers.google.com/speed/pagespeed/insights/)</u>  
![](https://puu.sh/v4UCt/27a93064b8.png)

<u>[Pingdom Website Speed Test](https://tools.pingdom.com/)</u>
![](https://puu.sh/v4UMv/02eb054555.png)

<u>Chrome inspector - Network tab - Cache disabled</u>
![](https://puu.sh/v51bC/aa2fd7dae5.png)

<u>Chrome inspector - Network tab - Cache enabled</u>
![](https://puu.sh/v4Z1x/f4d6437211.png)
