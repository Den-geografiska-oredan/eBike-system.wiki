# eBike-system
![Girl_Riding_Scooter](https://user-images.githubusercontent.com/71514079/140414202-4322c1c3-1909-45c1-9e0b-85042ee49ebc.jpg)
### Författare
Daniel Andersson,
Robert Israelsson,
Robin Granqvist &
Sofia Herelius
<br/><br/>
## Innehållsförteckning
- [Översikt](#-versikt)
- [Referenser](#referenser)
<br/><br/>

## Översikt
Syftet med detta system är att hantera uthyrning av elsparkcyklar i svenska städer. Datasystemet innehåller följande delar: backend byggt med ramverket Laravel med koppling till en MongoDB-databas, REST-API byggt med ramverket Laravel, cykelprogram skrivet i python, administrativt webbgränssnitt byggt med ramverket React, webbgränssnitt för kunden byggt med ramverket React samt en applikation för kunden byggt med React tillsammans med Cordova. Det är även möjligt att simulera hela systemets drift för att visa upp hur systemet fungerar i praktiken, det sträcker sig till flera tusentals kunder och cyklar.
<br/><br/>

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
![Overview of bike-simulation system](https://github.com/DMoest/eBike-system/blob/master/images/BikeController.png)



## Referenser
[1] Cykla i Göteborg: Elsparkcyklar, https://goteborg.se/wps/portal/start/gator-vagar-och-torg/cykling-och-cykelvagar/elsparkcyklar
<br/><br/>