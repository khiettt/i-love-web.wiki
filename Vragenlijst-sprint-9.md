Vragenlijst sprint 9
1. **Ik kan uitleggen wat NodeJS, Express en Liquid zijn, hoe die samenwerken, en hoe ik daarmee lokaal een server kan maken**
- 🥞
In mijn [READEME](https://github.com/khiettt/server-side-rendering-server-side-website) heb ik uitgelegd wat deze technologieën zijn en hoe ik het heb gebruikt. 

2. **Ik weet wat het doel van package.json is, heb met npm packages geïnstalleerd en weet hoe ik die gebruik in mijn server code**
- 🥞 
In onze [package,jason](https://github.com/khiettt/server-side-rendering-server-side-website/blob/8f68f37a930755cac7e732ff583b2e5264941654/package.json#L1-L28) staan instellingen en informatie voor onze projecten. een voorbeeld zijn de [keywords](https://github.com/khiettt/server-side-rendering-server-side-website/blob/8f68f37a930755cac7e732ff583b2e5264941654/package.json#L13-L17) die beschrijven waar onze projecten over gaan  

3. **Ik kan met commando’s in de terminal een NodeJS project starten en stoppen, en kan uitleggen wanneer herstarten nodig is**
- 🥞 

Omdat er in de [package.json](https://github.com/khiettt/server-side-rendering-server-side-website/blob/8f68f37a930755cac7e732ff583b2e5264941654/package.json#L10-L12) een script genaamd "start" staat, kan ik met het commando `npm start` mijn NodeJS server starten. Dit voert automatisch `node server.js` uit.

Om de server te stoppen gebruik ik `Ctrl + C` in de terminal.

Als ik iets verander in mijn `server.js` bestand, moet ik de server opnieuw starten zodat de wijzigingen zichtbaar worden. Daarom stop ik eerst de server en start ik deze daarna opnieuw.

4. **Ik heb een strategie voor debuggen in NodeJS, en weet hoe ik console.log() in kan zetten en uit kan lezen op de server**
- 🥞

Ik gebruik [console.log()](https://github.com/khiettt/the-web-is-for-everyone-interactive-functionality/blob/f943a70a5508d54c046415edebf6d2c6d0ff18dc/server.js#L64) om te controleren welke waarden variabelen hebben en om te zien of bepaalde stukken code worden uitgevoerd.

Daarnaast kijk ik naar foutmeldingen in de terminal wanneer de server draait. Deze foutmeldingen geven vaak aan wat er misgaat en waar in de code het probleem zit.

Op basis van deze informatie pas ik mijn code aan. Als ik de fout niet direct begrijp, zoek ik de foutmelding op om een oplossing te vinden.

5. **Ik weet wat URLs zijn, en kan de verschillende onderdelen van een URL benoemen en gebruiken**
- 🤓

6. **Ik weet wat in Express routes en route parameters zijn, en ik kan zelf een nieuwe route aanmaken volgens mijn eigen URL ontwerp**
- 🤓

7. **Ik weet wat de request en response argumenten zijn binnen een route callback functie in Express, en welke ik waarvoor kan gebruiken**
- 🤓

8. **Ik weet wat een query parameter is, hoe ik die kan gebruiken in server-side code, en hoe ik die via links en formulieren kan veranderen**
- 😅

9. **Ik snap wat HTTP is, kan het verschil tussen GET en POST methods uitleggen, en snap dat mijn NodeJS code zowel server als client is**
- 🥞 

_HTTP:_

HTTP is een protocol waarmee browsers tegen servers kunnen praten. HTTP maakt gebruik van HTML, CSS, afbeeldingen, fonts, JSON bestanden, ect. Hierdoor kan een browser een URL [fetchen](https://github.com/khiettt/the-web-is-for-everyone-interactive-functionality/blob/f5996c73d11c163e5ad19225da33688f07c5ae3c/server.js#L73) via HTTP. 

_GET en POST:_

Een [GET](https://github.com/khiettt/the-web-is-for-everyone-interactive-functionality/blob/f5996c73d11c163e5ad19225da33688f07c5ae3c/server.js#L48-L61) requests haalt alleen gegevens op en bij een [POST](https://github.com/khiettt/the-web-is-for-everyone-interactive-functionality/blob/f5996c73d11c163e5ad19225da33688f07c5ae3c/server.js#L70-L88) geef je aan dat je iets gaan opsturen en opslaan

_Client en server JS:_

Bij server-side js draait Javascript buiten de browser (backend dus). En met client-side JavaScript kan je alleen iets op de browser veranderen dus bijvoorbeeld door [dynamische content aanpassen zonder refresh](https://github.com/Tjeerd-JW/connect-your-tribe-team-squad-page/blob/2232b793416dc2a20cf9c32719eaade0dfa91b2a/public/script.js#L17-L22)

10. **Ik weet wat een REST API is, wat valide JSON data is en kan JSON data fetchen van verschillende API endpoints**
- 🥞

Een API REST is een manier waarop een client en server met elkaar communiceren. Bijvoorbeeld wanneer er een [POST methode](https://github.com/khiettt/the-web-is-for-everyone-interactive-functionality/blob/f5996c73d11c163e5ad19225da33688f07c5ae3c/server.js#L90-L111) wordt uitgevoerd om data op te halen en te verwijderen. Het is hiervoor noodzakelijke om de JSON op te halen van verschillende endpoints dat doe ik bij het [ophalen van informatie](https://github.com/khiettt/the-web-is-for-everyone-interactive-functionality/blob/f5996c73d11c163e5ad19225da33688f07c5ae3c/server.js#L93-L97) en bij het [verwijderen van informatie](https://github.com/khiettt/the-web-is-for-everyone-interactive-functionality/blob/f5996c73d11c163e5ad19225da33688f07c5ae3c/server.js#L101-L108) 

11. **Ik kan data uit een REST API filteren, sorteren of doorzoeken door query parameters aan te passen**
- 🤓

12. **Ik kan uitleggen wat Liquid doet, wat een view is, wat server-side rendering inhoudt en hoe ik data aan een view meegeef om dynamische HTML te renderen**
- 🤓

13. **Ik weet hoe ik in Liquid partials kan maken en gebruiken, en data mee kan geven aan partials**
- 🥞

Je hebt 2 partials [Head](https://github.com/khiettt/the-web-is-for-everyone-interactive-functionality/blob/f943a70a5508d54c046415edebf6d2c6d0ff18dc/views/partials/head.liquid#L1-L8) en [Foot](https://github.com/khiettt/the-web-is-for-everyone-interactive-functionality/blob/f943a70a5508d54c046415edebf6d2c6d0ff18dc/views/partials/foot.liquid#L1-L2) daar staat je body en html in zowel als je meta. Dit is een manier van dynamisch coderen omdat je alleen de [partials](https://github.com/khiettt/the-web-is-for-everyone-interactive-functionality/blob/f943a70a5508d54c046415edebf6d2c6d0ff18dc/views/index.liquid#L1) moet toevoegen aan je nieuwe liquid bestanden. 

14. **Ik weet hoe ik verschillende Liquid filters toe kan passen en waar ik kan vinden hoe ze werken**
- 😅

15. **Ik heb een strategie voor het debuggen van dynamische data in Liquid views met het json filter**
- 😅

16. **Ik weet wat control flow in Liquid is, en hoe ik if en for loops kan gebruiken in een Liquid view**
- 🥞

Een control flow is de volgorde en logica van wat er op de pagina verschijnt dat kan je met een if statement doen. Maar ik gebruik de [for loop](https://github.com/khiettt/the-web-is-for-everyone-interactive-functionality/blob/f943a70a5508d54c046415edebf6d2c6d0ff18dc/views/index.liquid#L26-L53) om herhaling te vermeiden

17. **Ik weet wat variabelen, objects, functions, keywords, arrays, strings, statements en expressions zijn in JavaScript**
- 🤓
18. **Ik snap wat de async en await keywords doen in JavaScript code, en wat die te maken hebben met promises**
- 🥞

Een `async` functie geeft altijd een Promise terug. Met `await` [kun je wachten tot een Promise is opgelost](https://github.com/khiettt/the-web-is-for-everyone-interactive-functionality/blob/f943a70a5508d54c046415edebf6d2c6d0ff18dc/server.js#L40), zodat je de uiteindelijke waarde kunt gebruiken.

19. **Ik begrijp het verschil tussen client-side JS en server-side JS en kan uitleggen waarom JS in browsers onbetrouwbaarder is dan NodeJS**
- 🤓

20. **Ik kan gebruikers via een formulier data met een POST naar mijn server laten sturen, dit bewaren in een variabele en gebruiken in views**
- 🥞
21. **Ik kan naar de server gePOSTe formulier data bewaren in een REST API en weet die weer terug te vinden via een filter **
- 🤓
22. **Ik weet hoe ik Content First en mock data in kan zetten om snel een HTML prototype te maken met server-side code**
- 🥞

https://www.figma.com/design/FBXbiHOcbmX4uIdKC59bw5/Milledoni?node-id=414-7164&t=ONcyds23Fl6Y3JGj-4

23. **Ik weet hoe ik verschillende UI states uit de UI stack kan verwerken in mijn views, en hoe ik daarin feedforward en feedback mix**
- 🤓
24. **Ik weet dat ik niet weet hoeveel verschillende devices, operating systems, browsers, versies en varianten daarvan er in gebruik zijn en wat dat betekent voor testen**
- 🥞

Ik weet dat er heel veel variaties zijn in devices en browser en dat elke browser heel veel versies heeft, daarom is [browser testen](https://github.com/khiettt/the-web-is-for-everyone-interactive-functionality/issues/6#issue-4201739748) heel belangrijk. je kunt ook altijd caniuse.com gebruiken om te controleren of jouw elementen/propeties available op al deze browsers en hun versies. 

24. **Ik weet wat Progressive Enhancement betekent, en ken minimaal vijf strategieën om dat toe te passen in mijn HTML, CSS en JS, waaronder feature detection**
- 🤓

59 punten 