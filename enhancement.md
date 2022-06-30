# Progressive Enhancement research

Progressive enhancement betekent dat je applicatie is opgebouwd in lagen, de bovenste bevat de beste gebruikerservaring. Wanneer je geen toegang hebt tot die laag doordat bijvoorbeeld je Javascript in de browser uitstaat, is er een fallback gemaakt waardoor je alsnog de website kan gebruiken maar zonder de feature van de enhancement. Dit zorgt ervoor dat alle gebruikers toegang hebben tot je content, gebruikers van verschillende browsers en/of verschillende devices.

* [wikipedia](https://en.wikipedia.org/w/index.php?title=Progressive_enhancement&action=edit)

Wikipedia maakt goed gebruik van progressive enhancement, wanneer je een pagina wilt editen kan dat met en zonder javascript. Alleen krijg je met javascript wat meer functies en knoppen om het makkelijker te maken.

* [Bol.com](https://www.bol.com/nl/nl/)

Bol.com ziet er in eerste instantie precies hetzelfde uit zonder javascript, veel websites zijn dan onbruikbaar(youtube, github). Er worden bij bol.com zonder js geen zoeksuggesties gedaan in de zoekbalk en veel plaatjes onderin de hoofdpagina worden niet ingeladen. Overgens is de hele website wel te gebruiken. 

## Mijn progressive enhancement

Voor mijn applicatie leek het mijn fijn voor de gebruiker om een kaart te kunnen zien die alle advertenties in de omgeving weergeeft, je wilt natuurlijk ook iemand vinden in de buurt om jou iets te leren. Hiervoor heb ik eerst naar google maps api gekeken, hier kwam heel veel code bij kijken en het lukte mij eerst niet om een key te krijgen(google vertrouwde mijn paypal niet?). 

### Mapbox Api
Na wat research kwam ik bij [mapbox](https://www.mapbox.com/) terecht en in een tutorial bleek dit niet heel moeilijk te zijn. En iets wat ik erg aantrekkelijk vond is dat je met mapbox de styling van de kaart zelf in de website kan doen, uploaden en kan oproepen met de api. Dus geen gedoe met een hoop css zoals bij google. Ook bevat de website van mapbox een hoop tutorials om verschillende functies werkend te krijgen zoals de custom markers die ik heb toegevoegd om alle advertenties in de omgeving te kunnen zien.

>Mapbox Studio is supported in browsers that support WebGL, a method of generating dynamic 3D graphics using JavaScript, accelerated through hardware. ?>Mapbox Studio is compatible with all modern browsers, specifically:
> - Safari 9 and above.
> - Chrome latest.
> - Firefox latest.
> - Microsoft Edge 13 (with the most recent Windows 10 update).

[Mapbox.com](https://docs.mapbox.com/help/troubleshooting/mapbox-browser-support/)

### Geolocation Api
Ik wilde voor mijn webapi [Geolocation](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API) gebruiken. Dit om de locatie van de advertentie automatisch in te kunnen vullen. Ook zou je zo de lat en lon kunnen opslaan en kunnen gebruiken voor de kaart van mapbox. De bedoeling was dus dat de lat en lon van geolocation zouden worden omgezet in een stad of dorp. Hiervoor heb ik een node package gebruikt genaamd [Node-Geocoder](https://www.npmjs.com/package/node-geocoder). Deze package heeft een .reverse functie die de lat en lon om kunnen zetten in een plaats.

Volgens [Caniuse.com](https://caniuse.com/?search=geolocation%20api) wordt geolocation door elke browser ondersteund.
