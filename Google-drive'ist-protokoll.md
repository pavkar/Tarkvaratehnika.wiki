Tarkvaratehnika projekt

Retseptikogu rakendus, mille eesmärk on pakkuda kasutajale retsepte, mis kasutavad kasutajal külmikus (köögis) olemasolevaid aineid. 

1. Iteratsioon
Merlin: 
 1. Külmkapp - andmete lisamine, kustutamine ja andmebaasi saatmine
 2. Otsing ja otsingu tulemuste kuvamine
 3. Retsepti lisamine

Pavel:
 1. Sisselogitud vaade
 2. Väljalogitud vaade
 3. Retsepti lisamine

Heidi:
 1. Registreerimine (Facebook)
 2. Andmebaasid 
 3. Algse retseptikogu loomine 

2. Iteratsioon
 1. Mobiiliversioon ?
 2. Backend & frontend integratsioon
 3. Hinnangulisamine, selle järgi sorteerimine
 4. Võimalus retsepte muuta ja enda jaoks salvestada
 5. Kasutajate poolt muudetud retseptide teistele kuvamine
 6. Advanced otsing
 7. Kommentaaride lisamine

3. Iteratsioon
 1. Testimine + viimistlus
 2. Mobiiliversiooni edasiarendus?
 
  


	





Notes: 
Teema ideed:
·        Retseptikogu
o   koostisosad erinevates keeltes, käände probleem
o   Downloadimise võimalus
·        Messenger
·        Inimeste jaotamine gruppidesse oskuste alusel
·        Ajaarvestuse (-planeerimise) programm
·        Treeningäpp (harjutuste kogu, dieet, ajaarvestus)



Mida meil vaja on
Kasutajaliides
Andmebaas - kuidas välja näeb? Mis lahtrid on, mis tabelid on
Otsingu teenus
Koht kuhu lisada stuff mis sul külmkapis juba on
Allalaadimisevõimalus (hiljem)
Kasutaja / mitte kasutaja
feed
Kylmkapp: alati on v6imalik 2ra kustutada ja juurde lisada aga p2rast retsepti kasutamist pakub ta kas sa soovid selle koostisosasid kustutada
Kylmkapis saad m2rkida igale asjale kui palju sul umbes seda on, aga ei pea lisama. Kui ei lisa, siis ei v6ta ta kogust arvesse ja otsib ainult m2rks6na järgi. Kui on kogus ka, arvestab selle aine puhul otsides ka kogust.

Tabelid:
Kasutaja
id
nimi
parool ????
fb info
meiliaadress
Külmkapp
lemmikretseptid*

Retseptid janeseretseptid1
id
nimi
koostisosad
valmistamine
valmistamisaeg
portsjon
kommentaarid: nimi + kommentaar + timestamp
lisatud (timestamp)
rating*
taggid*

Kasutajate poolt muudetud retseptid
id mis vastab retsepti tabelile
nimi
kes editis
uued koostisosad
uus valmistamis6petus
aeg
mitmele inimesele
kommentaarid: nimi + kommentaar + timestamp
timestamp
rating*
taggid*




Lisaideed: teised keeled, android, hinnang, alternatiivid ainetele, levinud taggid, stopper widget

1. Iteratsioon (2. - 6. nädal)
Plaan, andmebaasid (tabelid), kasutajavaade: külmkapp - lisamis ja kustutamis moodus, otsing (feed), paigutus, FB ???????????
2. iteratsioon
regamine, sisselogimine, mittekasutajavaade, hinnang



ANALÜÜS (Heidi)
Küsimused meie programmi kohta:
-        Mida teha siis, kui oleme arvestanud mingi kogusega, aga programmi täitmise ja poes käigu vahel on keegi midagi ära söönud ja andmed on muutunud? (Merlin: ma arvan et perega r22kimine et “2rge neid asju s66ge” on parem lahendus sellele kui mingi rakendusesisene jubin :D)

Analüüs:
-        Võimalus lisada mitu retsepti ühte kasutusse ja koostisosade nimekiri „liita“. Korraga kasutatavaid retsepte peaks saama lihtsalt vaadata.
-        Internetist retseptide alla laadimine.
-        Kõikide kasutatavate retseptide koostisosad peaksid koos olema, aga pärast ära jaotatud sektsioonide järgi (kate, sisu, siirup jne)
-        Kui teha retsepti automaatset salvestamist, tuleks vahele jätta taustalugu, kuidas teha?
-        Võimalus lisada oma kategooriaid.
-        Import, export from textfile
-        Teha retseptidest pilte ja salvestada.
-        Poe nimekirja lisamise võimalus
-        Lisa retsepte vaid URL-ga 
-        Ühikute teisendamine
-        Koguste muutmine
-        Piltide lisamine
-        Disliked ingredients!!!
-        Yummily and MyCookbook are like our app!
-        Soovitused selle baasil, mida on eelnevalt kasutatud


KONKURENDID:
SuperCook
MyCookbook
Yummily

Merlini mõtted:
Teoorias v6ib rakenduse mingi retseptilehega siduda proovida? L2bi htmli v jsoni vms peaks saama automaatselt tekstist juhendi ja koostisosad v2lja s6eluda.
	Heidi: Jah, tasub uurida. Välja sõelumine eeldab seda, et kõik retseptid on ühes formaadis.



