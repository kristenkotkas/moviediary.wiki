# Jõudlustestid

> Jõudlustestide jaoks sai kasutatud Apache JMeter-t.  
Kasutatud seadetefail asub [/misc/performance/jmeter_plan.jmx](https://github.com/kristenkotkas/moviediary/blob/master/misc/performance/jmeter_plan.jmx).  
Serveriks ja kliendiks on Vultr-i 5usd plaanid (1 core 2.4ghz, 1GB ram, 10/10gbit link), kus server asub Saksamaal ja klient Inglismaal.

## Aruanded

> Võtte minimaalseks nõudeks oli simuleerida 20 samaaegset kasutajat, kes teostavad iga 10 sekundi tagant mõne seisundit mittemuutva operatsiooni. Selleks loob JMeter 20 lõime, logib nendega testkeskkonda sisse ja igaüks neist teeb iga 10 sekundi tagant ühele lehele päringu. Samas kuna 20 samaaegse kasutajaga polnud näha mingit muutust võrreldes ühe kasutajaga päringute tegemisel, siis sai proovitud ka 100, 500 ja 700 samaaegse kasutajaga päringuid.  
Tasub tähele panna, et JMeter ei ühendu backend-is olevasse Eventbus-i, mistõttu testitakse ainult lehtede reageerimisaegu.

<u>20 kasutajaga aruanne</u>
![](http://puu.sh/vIALo/9edc11528a.png)

<u>20 kasutajaga lehtede reageerimisaeg</u>
![](http://puu.sh/vIAL9/edc45cb65a.png)

<u>100 kasutajaga aruanne</u>
![](http://puu.sh/vICSO/55e97817f2.png)

<u>100 kasutajaga lehtede reageerimisaeg</u>
![](http://puu.sh/vID1X/8807e6eac7.png)

<u>500 kasutajaga aruanne</u>
![](http://puu.sh/vIBYm/a70c073711.png)

<u>500 kasutajaga lehtede reageerimisaeg</u>
![](http://puu.sh/vIC3u/9ab55ea2d3.png)

<u>700 kasutajaga aruanne</u>
![](http://puu.sh/vIAi4/dbe0820910.png)

<u>700 kasutajaga lehtede reageerimisaeg</u>
![](http://puu.sh/vIAEU/ddb69f6284.png)

## Kokkuvõte

> Tabelite ja graafikute pealt võib näha, et kuni 500 samaaegse kasutajani pole lehekülgede reageerimisajal suurt vahet. Probleem tekib kuskil 700 kasutaja juures, kui süsteem on täielikult üle koormatud ning Nginx-i vahepealne proksi ei ole nõus enam kliente teenindama ning vastab päringule HTTP koodiga 500. Samuti on näha, et keskmine reageerimisaeg on kasvanud 773ms-ni.  
Optimeerida saaks reageerimisaegu kui Handlebars-ga loodud HTML lehtede asemel kasutada staatilisi lehti. Samas ilmselt suurimaks koormuseks on websocketiga ühendused Eventbus-i ning backend-ist päringute tegemine andmebaasi ja erinevatesse välistesse API-desse, mida selle võtte juures ei testitud.