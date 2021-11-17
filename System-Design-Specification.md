# eBike-system
![Girl_Riding_Scooter](https://github.com/DMoest/eBike-system/blob/master/images/Girl_Riding_Scooter.jpg)
### Författare
Daniel Andersson,
Robert Israelsson,
Robin Granqvist &
Sofia Herelius
<br/><br/>
## Innehållsförteckning
- [Översikt](#-versikt)
  * [Arkitektur](#arkitektur)
- [Modulär systemstrukktur](#modul-r-systemstruktur)
- [Cykelprogram](#cykelprogram)
  * [Beskrivning](#beskrivning)
  * [Enkel översikt av systemet](#enkel--versikt-av-systemet)
  * [Detaljerad översikt](#detaljerad--versikt)
- [Val av design](#val-av-design)
- [Referenser](#referenser)
<br/><br/>

## Översikt
Syftet med detta system är att hantera uthyrning av elsparkcyklar i svenska städer. Datasystemet innehåller följande delar: REST-API byggt med ramverket Laravel, en MongoDB-databas, cykelprogram skrivet i python, administrativt webbgränssnitt byggt med ramverket React, webbgränssnitt för kunden byggt med ramverket React samt en applikation för kunden byggt med React tillsammans med Cordova. Det är även möjligt att simulera hela systemets drift för att visa upp hur systemet fungerar i praktiken, det har kapacitet för flera tusentals kunder och cyklar.

### Arktitektur
EBike-systemets arkitektur påminner om N-tier-arkitektur även kallad Multi-tier-arkitektur, vilket innebär att systemet är byggt i olika lager/nivåer. Man brukar framför allt prata om tre olika lager: “presentation tier”, “logic tier” och “data tier”. Det ytligaste lagret, presentation tier, är användargränssnittet vars funktion framförallt är att översätta systemets funktioner och data till information som användaren kan förstå och agera på. I detta system består lagret av tre olika delar: admin-gränssnittet, kund-gränssnittet samt kund-appen. Det mellersta lagret, logic tier, koordinerar systemet genom att flytta och bearbeta data mellan de två omgivande lagren. I detta system består lagret av ett REST-API skapat med Laravel och fungerar som en brygga för de omslutande lagrena. Längst in ligger data tier där all data som används i systemet lagras, i detta systemet består detta lager av en MongoDB-databas.
<br/><br/>

![Översikt av systemet](https://github.com/DMoest/eBike-system/blob/master/images/översikt.png)

## Modulär systemstruktur
Detta system är uppbyggt av olika delar, eller moduler, alla dessa behövs för att vårt system ska nå sin fulla kapacitet. Dessa moduler består av klienter, ett API och en databas. För att vi ska kunna testköra systemet och visa dess olika funktionaliteter behövs även ett program som gör detta möjligt. Beroende på vad vi vill testa kan detta program ändras om och bytas ut. Eftersom detta system är byggt för att kunna köra och hantera elsparkcyklar i olika städer behövs ett cykelprogram som gör det möjligt att styra och köra cyklarna.

I systemet har vi tre klient-moduler: admin-gränssnittet, kund-gränssnittet och kund-appen. Vi behöver dessa för att alla funktioner i elsparkcykel-systemet ska användas. I admin-gränssnittet presenteras en översikt av alla cyklar och var de är parkerade, det är här man som användare kan få en sann översikt av systemet. I kund-gränssnittet kan man genom att logga in hantera en specifik kunds användaruppgifter och få en översikt av just den kundens tidigare resor och betalningar. I kund-appen kan användaren initiera en resa och åka runt på en cykel, detta är en viktig modul för att faktiskt kunna utnyttja systemet. Däremot är ingen av dessa nödvändiga individuellt, man skulle enkelt kunna byta ut klienterna och skapa nya moduler med andra ramverk och funktioner baserat på den data och de möjligheter REST-API:et ger. Vi skulle till exempel kunna bygga en stor klient-modul där alla funktionaliteter i systemet används. Då REST-API:et även finns tillgängligt för tredjeparter som kan skapa egna applikationer blir detta extra tydligt. Vi behöver ett REST-API för att kunna förmedla information mellan klienterna och databasen, denna modul är väsentlig i uppbyggnaden av systemet. REST-API:et hanterar förfrågningar från klienterna och ber om att hämta ut, ändra och skapa data i databasen baserat på dessa förfrågningar. REST-API:et hanterar sedan svaret från databasen och skickar vidare det till klienten. När kund-gränssnittet till exempel ska hämta ut kundens tidigare resor så skickas en GET-request, eller förfrågning, med kundens id till REST-API:et. Denna data hämtas då ut från databasen och skickas tillbaka i rätt format till klienten och visas upp i kund-gränssnittet. Databas-modulens roll i systemet är att ha kontakt med REST-API:et och att vänta på förfrågningar. Denna modul och byggsten är kärnan i systemet som skapar innehåll och mening. Om man skulle vilja skapa ett nytt system baserat på datan i databasen skulle man lätt kunna plocka ut databas-modulen och skapa en ny arkitektur med nya byggstenar. 

Varje modul har olika funktioner som skapar mindre delsystem som tillsammans bygger upp det större systemet. En genomgång av varje delsystemen följer nedan. 


## Cykelprogram
### Beskrivning

Detta program har till uppgift att simulera x antal cyklar i olika städer. Rutterna som cyklas är framslumpade bland ett antal för-definierade rutter för varje stad. Cyklarna i simlutionen rör sig med en fram-slumpad hastighet på mellan 5 - 20 km/h.

Alla cyklar som simuleras rapporterar sin position en gång per sekund. Detta sker genom anrop till api:et och databasen uppdateras med cyklarnas positioner. De för-definierade rutterna är skapade för att visa de olika funktionerna i systemet och hur de presenteras i webbklient och mobil applikation.

![Overview of bike-simulation system](https://github.com/DMoest/eBike-system/blob/master/images/bike-overview.png)

### Enkel översikt av systemet
Programmet består av 3 st huvud delar. Roten i programmet är ”main”, här tas antalet cyklar som ska användas i simulationen emot och en instans skapas av klassen ”BikeController”. Till denna instans skickas en parameter med antalet cyklar.

Klassen BikeController har till uppgift att generera ett antal ”Bike” objekt. Dessa objekt ska initieras med en rutt med punkter som cykeln ska följa. Antal lat/long punkter i denna rutt baseras på en hastighet som cykeln ska följa. Detta gör individuellt för varje cykel. När alla beräkningar är färdiga och alla cyklar är initierade startas simulationen. Detta görs med en loop som uppdaterar cyklarnas position i deras respektive rutter med en sekunds mellanrum.

### Detaljerad översikt
![Overview of bike-simulation system](https://github.com/DMoest/eBike-system/blob/master/images/main.png)

Modulen "main" har till uppgift att ladda den fördefinierade datan som behövs för att köra programmet. Denna datan innehåller bland annat koordinater för de fördefinierade rutterna som cyklarna ska kunna följa. Varje rutt är lagrad med endast "ändpunkter" för delsträckorna i rutten. Varje rutt behöver därför beräknas så att ett antal punkter skapas mellan varje ändpunkt. Intervallet för dessa ändpunkter baseras på den framslumpade farten som cykeln ska hålla. Utöver detta laddas också fördefinierade områden för godkända parkeringsområden in.

Efter att all data är laddad och bekräknad, initieras modulen BikeController med datan.
  

![Overview of bike-simulation system](https://github.com/DMoest/eBike-system/blob/master/images/BikeController.png)

Modulen BikeController har till uppgift att skapa ett givet antal cykel-objekt och initera dessa med slumpmässigt utvalda rutter, baserade på hastighet. Efter att alla cyklarna är initierade så körs de genom att BikeController flyttar fram deras positioner längs respektive cykels planerade rutt. Detta görs med ett intervall på 10 sekunder. För varje iteration kontrolleras också om respektive cykels position ligger inom ett fördefinierat parkeringsområde.



## Val av design

## Referenser
[1] Cykla i Göteborg: Elsparkcyklar, https://goteborg.se/wps/portal/start/gator-vagar-och-torg/cykling-och-cykelvagar/elsparkcyklar
<br/><br/>