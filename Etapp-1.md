##Etapp 1

###1.1 Andmete salvestamine andmebaasi
>Hetkel toimub andmebaasi andmete salvestamine kasutaja registreerimisel. Kui logitakse sisse Google, Facebooki või ID-kaardiga, siis salvestatakse andmebaasi kasutaja unikaalseks tuvastamiseks e-mail, või siis ID-kaardi puhul isikukood, ning ees- ja perekonnanimi. Lisaks sisestatakse talle ka suvaline 16 tähemärgist koosnev parool, mis räsitakse SHA-256 räsifunktsiooniga koos 16 tähemärgi pikkuse soolaga. Kui kasutaja soovib niisama registreeruda, siis lisatakse andmebaasi tema ees- ja perekonna nimi, e-mail ja kasutaja poolt valitud, ning siis eelpool mainitud tingimustes räsitud parool.
Olles õnnestunult registreerunud, lisatakse vaatamiste tabelisse kasutajale kolm suvalist vaatamist, seda hetkel demonstreerimise eesmärgil.

###1.2 Andmebaasi andmete esitamine
>Andmebaasist andmete esitamine kajastub näiteks rakenduse „History“ aknas. Seal vastavalt kasutaja antud parameetritele, tehakse andmebaasi päring, mille saadud tulemus kuvatakse tabelina ekraanil.

###1.4 Javascript-ga lehel muudatuste tegemine vastusena kasutaja tegevustele
>Antud võte avaldub näiteks rakenduse „History“ aknas. Seal, pärast kasutaja poolset otsingu nupu vajutust, väärtustatakse Javascriptis andmebaasi vastust kajastav muutuja vastava JSON objektiga. Seda tsükliga läbides luuakse tabelis tabeli ridu ja veerge kujutav HTML kood.

###1.8 Meldimise järel näidatakse lehte, millele kasutaja soovis minna
>Peale sisselogimise ehk kasutaja autentimise ja autoriseerimise järel näidatakse kasutajale "Home" lehte. Kui kasutaja peaks mingil põhjusel väljalogitud saama, siis ta suunatakse sisselogimisekraanile (praegu siiski ainult vormiga logimisele) ning peale uuesti sisselogimist saadetakse kasutaja lehele, kus ta varem oli.

###1.9 CDN failide test
>Üldkasutatavad CSSi ja Javascripti failid laetakse Google'i ja Cloudflare'i CDN serveritest, et hoida kokku kohalikke ressursse ning tagada kasutajatele kiirem kättesaadavus vajalikele failidele. Juhul kui CDN serverid peaksid olema kättesaamatud, siis serveeritakse puuduolevad failid otse rakendusest.

###1.10 Rakenduse koodirepositooriumi üles seadmine
>Koodirepositoorium on kätte saadav järgmiselt lingilt. 
[Koodirepositoorium](https://github.com/kristenkotkas/moviediary)

###2.1 Andmete surumine
>Andmete surumise demonstreerimiseks on rakenduse "Home" lehel olemas vastav teadete saatmise kast. Sinna tuleb sisestada tekst ning vajutada saatmisnupule. Seepeale ilmub antud teksti sisaldav teade kõigile sisse loginud kasutajatele, kes on hetkel ise ka rakenduse "Home" lehel. 

###2.3 Autentimine (Facebook, Google Account)
>Kolmanda osapoole autentimine töötab antud rakenduses ka Facebooki ja Google kontoga. Selleks tuleb esilehel vajutada vastavalt kas Facebooki või Google sisenemist kujutavale nupule. Seepeale suunatakse kasutaja kas vastavalt Facebooki või Google lehele andmete, et lubada oma andmete jagamist. Seejärel suunatakse kasutaja rakendusse tagasi ning rakendus saab teada kasutaja e-maili ning ees- ja perekonnanime, mille põhjal kasutaja autoriseeritakse.

###2.9 Autoriseerimine
>Kõik kasutajad autoriseeritakse andmebaasi alusel ning neile näidatakse lehti, mis on täidetud ainult neile kättesaadava infoga ehk nad ei näe teiste personaalset infot ja vastupidi.

###2.10 Prototüüp 
>Prototüüp on kätte saadav järgmiselt lingilt. 
[Prototüüp](https://github.com/kristenkotkas/moviediary/wiki/Protot%C3%BC%C3%BCp)

###3.1 Autentimine (ID-kaart)
>Kolmanda osapoole autentimine töötab antud rakenduses ka ID-kaardiga. Selleks tuleb esilehel vajutada ID-kaardiga sisenemist kujutavale nupule. Seepeale suunatakse kasutaja rakenduse alamdomeenil olevale vahelehele, kus vahelolev Nginx proksi küsib tema käest sertifikaati, mille ta saab ID-kaardist kasutades oma PIN1-koodi. Vajutades vahelehel jätkamisnuppu saadetakse kasutaja tagasi rakendusse ning rakendus autoriseerib kasutaja Nginx'st saadud info põhjal.

###3.5 Rakenduse ülesseadmine testkeskkonda
>Testkeskkond on kätte saadav järgmiselt lingilt. 
[Testkeskkond](https://movies.kyngas.eu/)  
Teenusepakkujana kasutame [Vultr'it](https://www.vultr.com/)  .


###3.6 Projektiplaan 
>Projektiplaan on kätte saadav järgmiselt lingilt. 
[Projektiplaan](https://github.com/kristenkotkas/moviediary/wiki/Projektiplaan)
