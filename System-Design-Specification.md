# eBike-system
![Girl_Riding_Scooter](https://github.com/DMoest/eBike-system/blob/master/images/Girl_Riding_Scooter.jpg)
### Författare
Daniel Andersson,
Robert Israelsson,
Robin Granqvist &
Sofia Herelius - Blekinge Tekniska Högskola HT2021
<br/><br/>
## Innehållsförteckning
- [Översikt](#-versikt)
- [Arktitektur](#arktitektur)
    + [Presentation tier](#presentation-tier)
    + [Logic tier](#logic-tier)
    + [Data tier](#data-tier)
- [Modulär systemstruktur](#modul-r-systemstruktur)
- [Backend](#backend)
  * [Beskrivning](#beskrivning)
  * [Arkitektur](#arkitektur)
- [Cykelprogram](#cykelprogram)
  * [Beskrivning](#beskrivning-1)
  * [Arkitektur](#arkitektur-1)
  * [Flöde i systemet](#fl-de-i-systemet)
  * [API interaktion](#api-interaktion)
- [Webbgränssnitt](#webbgr-nssnitt)
  * [Kartor](#kartor)
  * [Hantering av data](#hantering-av-data)
  * [Struktur av gränssnitten](#struktur-av-gr-nssnitten)
  * [UI/UX](#ui-ux)
  * [Autentisering](#autentisering)
  * [User flow](#user-flow)
- [Administrativt webbgränssnitt](#administrativt-webbgr-nssnitt)
  * [Inloggning (Administratör)](#inloggning--administrat-r-)
  * [Val av stad](#val-av-stad)
  * [Cyklar & stationer](#cyklar---stationer)
  * [Kundinformation](#kundinformation)
- [Webbgränssnitt för kunder](#webbgr-nssnitt-f-r-kunder)
  * [Kundregistrering och inloggning](#kundregistrering-och-inloggning)
  * [Kontodetaljer](#kontodetaljer)
  * [Resedetaljer](#resedetaljer)
  * [Betalningar](#betalningar)
- [Applikation för kunder](#applikation-f-r-kunder)
  * [Inloggning](#inloggning)
  * [Kontodetaljer](#kontodetaljer-1)
  * [Uthyrning av cykel](#uthyrning-av-cykel)
- [Val av design](#val-av-design)
- [Referenser](#referenser)

<br/>

## Översikt
Detta är en dokumentation av systemspecifikationer för ett uthyrningssystem av elsparkcyklar i ett antal svenska städer. Syftet med dokumentationer är att ge en tydlig översikt över systemets olika delar samt lösningar på hur utvecklingen av dessa kommer ske.

Systemet innehåller följande delar: 
- Dokumentbaserad databas i **MongoDB**
- REST API byggt i PHP-ramverket **Laravel**
- Program för simulering av cykelaktivitet skrivet i **Python**
- Administrativt webbgränssnitt byggt i Javascriptramverket **React.js**
- Webbgränssnitt för kunder byggt i **React.js**
- Kundapplikation byggt med **React.js** tillsammans med **Cordova**

Det är även möjligt att simulera hela systemets drift för att visa upp hur systemet fungerar i praktiken, det har kapacitet för flera tusentals kunder och cyklar.

## Arktitektur
EBike-systemets arkitektur påminner om _N-tier_-arkitektur (även kallad _Multi-tier_-arkitektur), vilket innebär att systemet är byggt i olika lager/nivåer. Man brukar framför allt prata om dessa tre olika lager: 
- Presentation tier
- Logic tier 
- Data tier

Dessa tre lager bildar tillsammans en helhet av ett funktionellt system.

#### Presentation tier
Det ytligaste lagret, _presentation tier_, är användargränssnitt vars funktion framförallt är att översätta systemets funktioner och data till information som användaren kan förstå och agera på. I detta system består detta lager av tre olika delar:
- Admingränssnittet
- Kundgränssnittet
- Kund-appen

#### Logic tier
Det mellersta lagret, _logic tier_, koordinerar systemet genom att flytta och bearbeta data mellan de två omgivande lagren. I detta system består detta lager av ett REST-API byggt i PHP-ramverket Laravel, vilket fungerar som en brygga för de omslutande lagrena.

#### Data tier
Längst in ligger _data tier_, där all data som används i systemet lagras. I detta systemet består detta lager av en dokumentbaserad databas i MongoDB Atlas.

På bilden nedan kan man se två visualiseringar av hur de olika delarna i dessa tre lager hänger samman i detta system.
<br/><br/>

![Översikt av systemet](https://github.com/DMoest/eBike-system/blob/master/images/översikt.png)

## Modulär systemstruktur
Detta system är uppbyggt av olika delar, eller moduler, alla dessa behövs för att vårt system ska nå sin fulla kapacitet. Dessa moduler består av klienter, ett API och en databas. För att vi ska kunna testköra systemet och visa dess olika funktionaliteter behövs även ett program som gör detta möjligt. Beroende på vad vi vill testa kan detta program ändras om och bytas ut. Eftersom detta system är byggt för att kunna köra och hantera elsparkcyklar i olika städer behövs ett cykelprogram som gör det möjligt att styra och köra cyklarna.

I systemet har vi tre klient-moduler: admin-gränssnittet, kund-gränssnittet och kund-appen. Vi behöver dessa för att alla funktioner i elsparkcykel-systemet ska användas. I admin-gränssnittet presenteras en översikt av alla cyklar och var de är parkerade, det är här man som användare kan få en sann översikt av systemet. I kund-gränssnittet kan man genom att logga in hantera en specifik kunds användaruppgifter och få en översikt av just den kundens tidigare resor och betalningar. I kund-appen kan användaren initiera en resa och åka runt på en cykel, detta är en viktig modul för att faktiskt kunna utnyttja systemet. Däremot är ingen av dessa nödvändiga individuellt, man skulle enkelt kunna byta ut klienterna och skapa nya moduler med andra ramverk och funktioner baserat på den data och de möjligheter REST-API:et ger. Vi skulle till exempel kunna bygga en stor klient-modul där alla funktionaliteter i systemet används. Då REST-API:et även finns tillgängligt för tredjeparter som kan skapa egna applikationer blir detta extra tydligt. Vi behöver ett REST-API för att kunna förmedla information mellan klienterna och databasen, denna modul är väsentlig i uppbyggnaden av systemet. REST-API:et hanterar förfrågningar från klienterna och ber om att hämta ut, ändra och skapa data i databasen baserat på dessa förfrågningar. REST-API:et hanterar sedan svaret från databasen och skickar vidare det till klienten. När kund-gränssnittet till exempel ska hämta ut kundens tidigare resor så skickas en GET-request, eller förfrågning, med kundens id till REST-API:et. Denna data hämtas då ut från databasen och skickas tillbaka i rätt format till klienten och visas upp i kund-gränssnittet. Databas-modulens roll i systemet är att ha kontakt med REST-API:et och att vänta på förfrågningar. Denna modul och byggsten är kärnan i systemet som skapar innehåll och mening. Om man skulle vilja skapa ett nytt system baserat på datan i databasen skulle man lätt kunna plocka ut databas-modulen och skapa en ny arkitektur med nya byggstenar. 

Varje modul har olika funktioner som skapar mindre delsystem som tillsammans bygger upp det större systemet. En genomgång av varje delsystemen följer nedan. 

## Backend

### Beskrivning
Backend är menat att servera utgående och inkommande data till och från de interagerande modulerna i systemet. Som spindeln i nätet är backend placerad i mitten av arkitekturen och sköter därför all kommunikation mot databasen åt de olika modulerna. De interagerande modulerna skickar förfrågningar som kan innehålla information i form av json-objekt, detta kallas request body. Backend tar emot och hanterar requests genom att svara med en statuskod beroende på vilken typ av request som har gjorts och hur det kan eller inte kan hantera förfrågningen. Backend serverar tillsammans med den statuskoden även den efterfrågade datan. För att möjliggöra kommunikation mot backend finns olika routes till servern som är beroende av vilken typ av data och kommunikation som ska föras med backend. Vilken typ av kommunikation som förs specificeras av de olika modulerna från input av användaren eller funktions drivande del i system modulen. Den här typen av setup skapar ett så kallat REST-API där backend ständigt väntar på signaler från systemets andra moduler att agera på.

Databasen i fråga är en MongoDB dokumentdatabas som hanteras med kommunikation i form av CRUD (create, read, update, delete). När data efterfrågas eller skickas på något vis sköter backend autentisering och validering om det är inkommande data för att sedan utföra CRUD-operationer mot databasen. Databasen hanteras av ett så kallat ORM (Object Relational Mapper). Fördelarna med ett ORM är en förenklad och något säkrare kommunikation mot databasen.

Backend får fler uppgifter på grund av positionen i systemet, exempelvis som att validera inkommande data för att motverka datamanipulering, autentisera användare av systemet och länka samman de olika modulerna. Valideringen sker i olika kontroller som sköter requests mot de olika routes som existerar. Ett avgörande beslut tas mot förväntad relevant data, såsom typer av data, längd av data och i formateringen av data. Anser backend att datat är säkert att hantera så kan det sedan lagras i systemets databas.

Autentiseringen av användare sköts bäst av en teknik vid namn OAuth som sköts av en extern pålitlig leverantör, exempelvis GitHub eller Google. De här externa leverantörerna har över lång tid en bevisad pålitlighet av säkerhet och kan därför i många fall medföra en bättre användarsäkerhet, eftersom användaren är den svaga länken i systemets säkerhet. Användningen av tekniken kan även uppfattas som mer användarvänlig då användaren i sig inte behöver införa mer data än en normal inloggning till leverantörens tjänst för en registrering. Övrig nödvändig data som systemet kan behöva hämtas smidigt från leverantören vid registrering i systemet.

### Arkitektur
Tekniken som används är ramverket Laravel, eftersom det efterfrågade språket är PHP och miljön och fördelarna som användningen av Laravel medför. Laravel är ett modernt ramverk som har lite av ett eget ekosystem uppbyggt runt sig för att hjälpa till med olika tekniker beroende på ändamålet. För autentisering av användare finns inbyggt support i något som heter Laravel Passport som stödjer bland annat den teknik som vi kommer implementera, OAuth2. För databasens ORM behövs inget extern verktyg då den inbyggda ORM vid namn Eloquent är av god kvalitet och kan hantera mot många olika typer av databaser direkt från start. I vårt fall finns behovet av en plug in av namnet Jenssegers/MongoDB eftersom vi önskar använda dokument-databasen MongoDB.

I systemets helhet fungerar backend som ett så kallat persistence layer, på svenska kan man kalla det för ett abstraktionslager eller isoleringslager där backend sitter som validerare och förmedlare av data till och från databasen mot moduler utanför kärnan. Värdet blir högre säkerhet om implementeringen är korrekt och en mer modulär arkitektur. I längden har en modulär struktur även ekonomiska fördelar, eftersom underhåll och vidareutveckling förenklas av varje dels självständighet.


## Cykelprogram

### Beskrivning

Detta program har till uppgift att simulera x antal cyklar i olika städer. Rutterna som cyklas är framslumpade bland ett antal för-definierade rutter för varje stad. Cyklarna i simulationen rör sig med en fram-slumpad hastighet på mellan 5 - 20 km/h.

Alla cyklar som simuleras rapporterar sin position en gång var 30:e sekund. Detta sker genom anrop till api:et som updaterar databasen med cyklarnas positioner. För att efterlikna hur systemet skulle köras i verkligheten körs varje cykel som en separat process, där en kund ser till att flytta på cykeln längs en tänkt rutt och cykeln sedan uppdaterar databasen med information om sin status och var den befinner sig. De för-definierade rutterna är skapade för att visa de olika funktionerna i systemet och hur de presenteras i webbklient och mobil applikation.

### Arkitektur

Systemet är byggt med konceptet för "Dependency Injection" (Referens) i åtanke. Tittar man på "main" som är programmets entrypoint ser man att det är här som alla "User" och "Bike" objekt som ska användas i programmet instansieras. Alla rutter som ska användas i "Customer" beräknas i "main" och skickas också med. Tittar vi i klasserna för "Customer" finns där inga motsvarande importer för Bike och User. Dessa "injectas" dvs. skickas med till klassen Customer som sedan använder dem. Systemet implementerar inte "Dependency Injection" fullt ut, men använder det i den utsträckning det känns logiskt. Systemet är också byggt med "Composition over Inheritance" principen (Källa) i åtanke. Detta innebär att istället för att använda arv för att säga att klassen "Customer" är en "User" som kan tyckas naturligt, skickas istället ett "User" objekt med och utgör en del av "Customer" klassen.

### Flöde i systemet

![Overview of bike-simulation system](https://github.com/DMoest/eBike-system/blob/master/images/bike_sim_system.jpg)

Ovan visas ett enklare flödeschema som visualiserar hur programmet körs. Entrypoint till programmet är "main" där cyklar och kunder som finns tillgängliga i databasen hämtas via API:et. När programmet startas måste det önskade antalet kunder som ska simuleras anges som commandline argument.

De rutter som finns tillgängliga finns definierade i filen "routes.json", dessa rutter innehåller endast koordinater som markerar start och slut på de delsträckor som utgör rutten. När programmet startas och "main" initieras görs först en beräkning av varje rutt för varje hastighets intervall mellan 5 - 25 (Källa ?). Detta mostsvarar de hastigheter som cyklarna ska hålla. De beräknade rutterna i olika fartintervall sparas tillsammans med vilken stad de tillhör i en "dictionary" variabel i "main" som sedan skickas med och används av övriga delar av systemet.

När rutterna är beräknade väljs sedan de önskade antalet användare ut slumpvis bland de användare som finns tillgängliga. När detta är gjort startas en loop som itererar över de utvalda användarna. För varje användare slumpas en cykel från databasen fram från de som finns tillgängliga. När detta är gjort startas en process för varje cykel upp som initierar ett "customer" objekt. Varje customer objekt initieras med den framslumpade användaren och cykeln tillsammans med de beräknade rutterna.

I varje process som nu skapats körs alltså ett customer objekt. I varje customer slumpas nu en rutt fram från den stad som motsvarar användarens. Denna rutt itereras sedan över för att uppdatera cykelns position längs rutten. Här används en timeout för att styra uppdateringarna till var 10:e sekund. Här startas och stoppas även cykeln och batteristatus kontrolleras för att avgöra om cykeln ska stanna när den befinner sig inom ett parkeringsområde.

Varje cykelobjekt innehåller funktionallitet för att göra anrop till API:et och på så sätt uppdatera sina positioner. Detta sker var 30:e sekund. Cykelobjektet innehåller även en funktion för att kontrollera om den befinner sig inom ett parkeringsområde. Denna information behövs för att sedan kunna avgöra korrekt debitering för cykelturen.

### API interaktion

![Overview of bike-simulation system](https://github.com/DMoest/eBike-system/blob/master/images/bike_simulator_endpoints.jpg)

Ovan kan ses en enkel visualisering på hur cykel-programmet interagerar med systemets API. I "main" hämtas all data om de användare och de cyklar som finns tillgängliga via endpoints "bike" och "user". I programmet är det endast cykel objekten som skriver till databasen via API:et. Detta sker till "bike" endpointen för att uppdatera cykels position samt till "travel" för att skapa en ny "resa" för en användare där information om cykels start och stop information anges både med tidpunkter och positioner samt information relaterat till vilken användare cyklar vilken cykel.
## Webbgränssnitt

Systemets tre olika webbgränssnitt är skapade för att användarna skall ha möjlighet att på ett enkelt och strukturerat sätt kunna hantera systemet. Som tidigare nämnt så finns det tre olika gränssnitt i detta system:

- Administrativt gränssnitt (React.js, Web)
- Kundgränssnitt (React.js, Web)
- Kundapplikation (React.js, Cordova)

För att på ett så smärtfritt sätt som möjligt kunna uppnå de uppsatta kraven för applikationens gränssnitt, så har vi alltså valt att främst använda oss av Javascriptramverket React. Detta är ett mycket populärt ramverk **(källa)** utvecklat av Meta (tidigare Facebook) som används flitigt av diverse webbapplikationsutvecklare och företag. 

Ramverket har vi valt delvis på grund av utvecklarnas tidigare erfarenhet av Javascriptbaserade ramverk, och delvis på grund av Reacts popularitet, vilket gör det enkelt att hitta detaljerad information om ramverket och vilket i sin tur förenklar inlärningen för de medlemmar som inte har tidigare erfarenhet av ramverket.

De tre nämnda gränssnitten kommer att beskrivas i detalj lite senare i rapporten, men innan dess kommer vi att gå igenom några lösningar på funktionalitet som krävs för att uppnå kraven i kravspecifikationen. Vilka är gemensamma för två eller alla tre olika gränssnitt.

### Kartor

I detta system är det viktigt att kunna visualisera positioner för både cyklar, stationer och parkeringsplatser. En självklar lösning på detta är att använda sig av kartor, vilket vi valt att göra genom användning av paketet _Leaflet_. Vi valde detta paket eftersom det är relativt välkänt och har en React-optimerad variant vid namn _React-Leaflet_. Detta paket förenklar användningen genom att bryta ut orginalfunktionaliteten av Leaflet i komponenter för till exempel kartan, markers och informationsrutor.

### Hantering av data

Eftersom REST API'et kommer att stå för majoriteten av den dynamiska funktionaliteten i applikationerna behöver vi kunna hämta och skicka data genom det på ett så smidigt sätt som möjligt. Därav har vi valt att använda oss av paketet _Axios_ istället för Javascript's egna fetch API. Valet är gjort enligt utvecklarnas preferenser.

### Struktur av gränssnitten

Två av de tre gränssnitten, det administrativa och kundens webbgränssnitt, är uppbyggda med hjälp av samma teknologier. På grund av detta så har vi slagit ihop dessa under en och samma applikation, där inloggningen av användaren avgör vilka funktionaliteter den får ta del av. Detta ger oss bland annat möjligheten att på ett enkelt sätt kunna återanvända komponenter som är gemensamma för de två olika gränssnitten, samt förenklar arbetet med att hålla ett konsekvent utseende på gränssnitten.

Det tredje gränssnittet, kundapplikationen, kommer även den utvecklas i React.js. Dock kommer denna byggas ut till en mobilapp genom Cordova, samt innehålla mer specifik funktionalitet, vilket ger oss anledning till att bygga upp denna från grunden istället.

### UI/UX

För att komma fram till en inledande struktur av gränssnitten använder vi oss av bl.a. Adobe XD för att på ett snabbt sätt kunna utveckla wireframes för de olika sidorna, komponenter, struktur och flöden för användare. Dessa kan vi sedan fortsätta utveckla och förbättra visuellt, för att sedan implementera uppdateringarna i kod.

## Administrativt webbgränssnitt

En mycket viktig del av dessa typer av webbapplikationer är att på ett så smidigt sätt som möjligt kunna ge administratörer tillgång till informationen och funktionaliteterna de behöver för att hantera data i applikationen. I detta fall har administratören flera olika typer av funktioner som behöver implementeras:

- Inloggning och behörighet till dess specifika funktionalitet
- Val av stad/städer vars data man vill se
- Cyklars positioner samt antal
- Stationers positioner samt antal
- Kunders fullständiga information, samt funktionalitet för att editera samt radera
- Kartor med uppdaterad positionsdata för olika objekt

### Inloggning (Administratör)
Vi använder oss av samma autentiseringfunktionalitet som för andra användare som loggar in i systemet. För utvalda administratörer ger vi dock en specifik status i databasen, som måste matcha den inloggade användaren. Detta betyder att ingen obehörig ska ha möjlighet att få ta del av administratörens funktionalitet. Datan skickas på ett säkert sätt genom ett formulär till API:et, och autentiseras med hjälp av oAuth.

### Val av stad
För att hålla gränssnittet organiserat, och inte behöva hämta ut stora mängder data i onödan, får administratören välja vilken stad den vill hämta ut data för. Denna data innefattar alla de punkter nämnda ovan, det vill säga cyklar, stationer och kunder.

### Cyklar & stationer
Som nämnt ovan använder vi oss av kartbiblioteket Leaflet för att visualisera positioner för cyklar på en karta. Genom att implementera funktionalitet för att kalla på API:et var 10:e sekund, får administratören konstant uppdaterad data som skrivs ut på en karta för den valda staden. Detta görs genom att hämta ut objektens koordinater och skriva ut _markers_ på en karta medan den ständigt uppdateras av cykelsimuleringsprogrammet.

### Kundinformation
Kundernas data hämtas ut genom API:et och skrivs ut i tabeller på sin egna sida. Här finns knappar för varje kund vilket ger möjlighet att redigera eller ta bort kundinformation. Informationen skickas sedan genom API:et för att registreras och uppdateras i databasen.


## Webbgränssnitt för kunder

Förutom det administrativa webbgränssnittet så ska även ett för kunder utvecklas. Detta gränssnitt existerar för att kunder skall ha tillgång till följande funktioner:

- Skapa och logga in på konto
- Se detaljer om sitt konto
- Se detaljer över resor och kostnader
- Sköta betalningar för både prepaid-betalningar samt prenumerationer av tjänsten

### Kundregistrering och inloggning
Denna funktion implementeras på samma sätt som de administrativa autentiseringsmetoderna nämnda ovan. Kunder har tillgång till samma inloggningsformulär som administratören, dock utan att ha den extra administratörstatusen i databasen. Dessutom har de ett registreringsformulär där de kan skapa sina konton på ett smidigt sätt.

### Kontodetaljer
Alla detaljer som samlas in av kunden existerar i databasen, och kommer därmed hämtas ut i sin egen vy med detaljerna för den inloggade kunden. Den korrekta datan hämtas ut genom att skicka med kundens id i förfrågan till API:et.

### Resedetaljer
På liknande sätt som detaljerna för kundernas konton, kommer även detaljer över deras sparade resor listas upp i sin egna vy. Här kan de se alla resor som sparats sedan kontot skapades. Detaljerna består av reslängd, cykel-id samt den fullständiga kostnaden för resan, inklusive tillägg eller rabatt beroende på statusen över den parkerade cykeln.

### Betalningar
Kundernas betalningar kommer att skötas med hjälp av Stripe, vilket är ett välanvänt betalningssystem som även accepterar kortbetalningar. Detta system ger oss tillgång till en att testa betalningsflödet utan att dra pengar från ett konto "på riktigt".
 bort kundinformation. Informationen skickas sedan genom API'et för att registreras och uppdateras i databasen.

## Webbgränssnitt för kunder

Förutom det administrativa webbgränssnittet skall även ett för kunder utvecklas. Detta gränssnitt existerar för att kunder skall ha tillgång till följande funktioner:

- Skapa och logga in på konto
- Se detaljer om sitt konto
- Se detaljer över resor och kostnader
- Sköta betalningar för både prepaid-betalningar samt prenumerationer av tjänsten

### Kundregistrering och inloggning
Denna funktion implementeras på samma sätt som de administrativa autentiseringsmetoderna nämnda ovan. Kunder har tillgång till samma inloggningsformulär som administratören, dock utan att ha den extra administratörstatusen i databasen. Dessutom har de ett registreringsformulär där de kan skapa sina konton på ett smidigt sätt.

### Kontodetaljer
Alla detaljer som samlas in av kunden existerar i databasen, och kommer därmed hämtas ut i sin egen vy med detaljerna för den inloggade kunden. Den korrekta datan hämtas ut genom att jämföra (TODO: vad kollas?).

### Resedetaljer
På liknande sätt som detaljerna för kundernas konton, kommer även detaljer över deras sparade resor listas upp i sin egna vy. Här kan de se alla resor som sparats sedan kontot skapades. Detaljerna består av reselängd, cykel ID (?) samt den fullständiga kostnaden för resan, inklusive tillägg eller rabatt beroende på statusen över den parkerade cykeln.

### Betalningar
Kundernas betalningar kommer att skötas med hjälp av Stripe, vilket är ett välanvänt betalningssystem som även accepterar kortbetalningar. Detta system ger oss tillgång till en s.k. "sandbox", med vilken vi kan simulera betalningar utan att dra pengar "på riktigt" (korrekt?).

## Applikation för kunder

Det sista delsystemet för frontend är kund-applikationen, denna är som redan nämnt ovan tidigare skapad i ramverket React tillsammans med Cordova. Med hjälp av Cordova kan vi skapa en “hybrid app” , alltså en webbsida som exekveras i mobilen som en native app. Vi kan då utnyttja native funktionaliteter i applikationen, som till exempel GPS och kamera. Kundens applikation är en viktig roll i systemet då den gör det möjligt för en användare att faktiskt hyra och åka runt på en elsparkcykel. Kundens webbgränssnitt och kundens app kompletterar varandra och skapar tillsammans den fullständiga kundupplevelsen. Denna applikation har följande funktionaliteter för kunden:

- Kunden kan logga in på och logga ut från sitt konto
- Kunden får en enkel översikt över sitt konto med den mest väsentliga informationen 
- Kunden kan se tillgängliga cyklar och hyra en specifik cykel
- Kunden kan köra cykeln efter att en resa har påbörjats
- Kunden kan lämna tillbaka cykeln och avsluta resan

### Inloggning
På samma sätt som i webbgränssnittet kan vi även i appen logga in på ett specifikt kundkonto. I ett inloggningsformulär, som dyker upp när man startar appen, så fyller man i sina uppgifter och loggar in för att sedan få tillgång till appens övriga funktioner. I applikationen kan man däremot inte registrera sig som kund, utan det gör man innan i webbgränssnittet.

### Kontodetaljer
Även i appen får kunden en översiktlig bild över sitt konto, framför allt angående eventuellt betalnings-saldo då det är viktigt inför de kommande resorna. Om kunden vill byta betalningsmetod gör hen det i webbgränssnittet. Denna informationen finns sparad i databasen och hämtas ut från REST-API:et via den inloggade kundens id.

### Uthyrning av cykel
Applikationens huvudsakliga syfte är att man kan hyra en cykel, köra den och sedan lämna tillbaka den. Alla cyklar som är tillgängliga för uthyrning på den plats kunden befinner sig hämtas ut från API:et. Genom applikationen kan kunden sedan välja vilken cykel hen vill hyra och initiera en resa. Genom kommunikation med REST-API:et skapas en ny resa kopplad till kundens konto och den valda cykeln, även cykelns tillgänglighet ändras i databasen. Kunden kan se vilka platser som är rekommenderade för parkering och välja att parkera på en sådan plats, annars kan kunden även avsluta resan på en annan plats men då blir kostnaden högre. När kunden har avslutat resan via appen och lämnat tillbaka cykeln så skickas denna informationen till API:et, som uppdaterar resan i databasen och ändrar cykelns tillgänglighet.   

## Val av design
När vi påbörjade detta projekt och diskuterade hur vi skulle designa vårt system så började vi med att kolla in kraven. Vad behövs göras och vilka kunskaper och erfarenheter kan vi dra nytta av i detta projekt? Vi diskuterade olika tekniker vi har jobbat med tidigare och vilka av dessa som skulle kunna fungera. En skiss tog form som blev grunden till research-arbetet vi påbörjade.

Eftersom kravet angående språkbruket är att backenden ska vara skriven i PHP, funderade på om vi skulle använda oss av ett ramverk eller inte och isåfall vilket. Då flera av oss har erfarenhet av ramverket Laravel så var det en av de första kandidaterna, som det också slutade med att vi använde. I ramverket Laravel finns det ett ORM (Object-Relational Mapping) som heter Eloquent, ett smidigt verktyg som gör det enklare att prata med databasen än ren SQL. 

Då det är ett stort system vi ska skapa hade vi hela tiden prestandanivå och tidsramen i åtanke när vi tog besluten om verktyg, och genom Eloquent kunde vi hålla oss inom ramverket som erbjuder en enkel och snabb kommunikation med databasen. När det kom till databas hade vi flera alternativ som vi valde mellan. SQLite var ett alternativ som valdes bort då, trots att det är en snabb databas så kändes det oklart om den skulle hålla måttet för flera tusentals användare och cyklar. 

Vi tog sedan beslutet att använda en NoSQL-databas, delvis för att det går snabbare att skapa en sådan typ av databas och delvis för det ger oss mer kontroll över strukturen på databasen, två faktorer som kan underlätta arbetet under projektet. Vi började med att använda Firebase som är en realtime-databas, detta innebär att databasen synkroniserar och lagrar data mellan användare i realtid. Det fungerade bra till en början men när vi skalade upp testprogrammet så visade det sig att gratisversionen inte kunde hantera vårt program under en längre tid, det fick helt enkelt inte plats. Vi jobbar nu med MongoDB istället som är en av de mest använda NoSQL-databaserna, vilket vi tror kommer fungera bättre i vårt system med de förutsättningar som vi har. 

Till en början var tanken att vi skulle använda oss av flera API:er och skapa ett separat REST-API för tredjeparter. När vi kollade över den design som tog form och vilken arkitektur vi rörde oss mot så insåg vi att detta var extra arbete som helt enkelt inte behövs. Vi valde att skapa ett enda REST:API som systemet kommunicerar med och som även är tillgängligt för tredjeparter.

När det kommer till frontend valde vi mellan React och Vue då det var de ramverken som vi har mest erfarenhet av och som är bland de mest välanvända frontend-ramverken som finns. Efter lite research kom vi ändå fram till att React skulle vara det bättre alternativet för oss. I Vue finns ingen tydlig “best practice” till skillnad från React, vilket skulle göra det svårare att jobba i grupp. Utöver det så har React ett stort community och är lätt att lära sig, samt fungerar bra att utveckla i mobilapplikation-format.

För våran kund-applikation valde vi mellan att använda oss av React Native eller React i kombination med Cordova. I och med att vi kommit fram till att använda React som ramverk skulle flytten till React Native vara relativt naturlig. Men efter lite efterforskning funderade vi på om Cordova inte var det bättre alternativet för just detta projekt. React Native hade varit bättre om vi var inriktade på att skapa en faktiskt native mobilapplikation och hade lite mer tid och resurser. 

Cordova är att föredra om man ska skapa en hybrid app baserad på en hemsida och vill nå så många olika typer av mobilanvändare som möjligt. Det är fördelaktigt om man har ont om utvecklingstid och är van vid webbutveckling. Detta är att föredra om vi vill återanvända kod från webb-gränssnitten. Det kändes helt enkelt mer passande och relevant för detta projekt.

Trots att systemet är långt från färdigt så har vi tagit de stora och viktigaste besluten för vilka verktyg som ska användas och hur designen ska se ut. 

## Referenser
What is N-Tier Architecture? How It Works, Examples, Tutorials, and More, https://stackify.com/n-tier-architecture/

Modular design, https://en.wikipedia.org/wiki/Modular_design
<br/><br/>