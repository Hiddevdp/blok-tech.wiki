# Client-side Component
### Mapbox api
 
Voor mapbox maak je in je html als eerst een lege div voor de kaart:
```html
<div id='map'></div>
```
In een script geef je eerst je accesstoken, dan maak je een nieuwe map aan:
```javascript
mapboxgl.accessToken =
  "pk.eyJ1IjoiaGlkZGVqdWxpdXN2YW5kZXJwbGFhdCIsImEiOiJjbDR5dG52Mm0xdmdnM2RwaDZna2tpb2VvIn0.OSK9N__FZyvAVy0q2NZx9g";

var map = new mapboxgl.Map({
  container: "map", // container id
  style: "mapbox://styles/mapbox/light-v10", //stylesheet location
  center: [4.89707, 52.377956], // starting position
  zoom: 7, // starting zoom
});
```
Dan kan je met dit gedeelte een marker neerzetten:
```javascript
map.on("load", () => {
  var marker = new mapboxgl.Marker()
    .setLngLat([4.462456, 51.926517])
    .addTo(map);
});
```
Als laatste moet er nog een beetje css styling bij:
```CSS
#map {
  width: 400px;
  height: 400px;
  margin: 10px;
  border: 2px solid darkblue;
  border-radius: 20px;
}
```
Voor de fallback heb ik gekeken naar noscript maar omdat dit alleen iets toevoegd wanneer er geen javascript is kon ik dit niet gebruiken. Wel vond ik een andere manier, namelijk in de html de div een display geven van none:
```html
<div id='map' style="display: none"></div>
```
En in javascript de styling aanpassen naar display block:
```javascript
document.getElementById("map").style.display = "block";
```
Op deze manier wordt de kaart alleen weergeven wanneer de javascript geladen wordt, anders heeft hij standaard een display:none.
### GeoLocation api
Voor Geolocation en NodeGeocoder moest ik een require doen en voor NodeGeocoder een const options opzetten:
```node
const { Navigator } = require("node-navigator");
const navigator = new Navigator();
const NodeGeocoder = require("node-geocoder");

const options = {
  provider: "google",
  httpAdapter: "https",
  apiKey: process.env.API_KEY,
  formatter: "json",
};
```
Ik heb daarna een functie geschreven die de locatie ophaald in lat en lon en met NodeGeocoder omzet naar een plaats:
```node
let city;
function getlocation() {
  if (navigator.geolocation) {
    //get latitude en longitude met Geolocation API
    navigator.geolocation.getCurrentPosition(function (position) {
      //gebruik NodeGeocoder package om lat en lon om te zetten naar locatie
      const geocoder = NodeGeocoder(options);
      geocoder.reverse(
        {
          lat: position.latitude,
          lon: position.longitude,
        },
        (err, result) => {
          city = result[0].city;
        }
      );
    });
    return city;
  } else console.log("Geolocation is not supported");
}
```
Als laatste zet ik met behulp van Ejs let city in de value van de input voor locatie:
```html
<input name=locatie type="text" placeholder="Locatie.." value="<%= city %> " required>
```



Explain how your client-side progressive enhancement works. 

* What client-side JavaScript are you using? Explain your code.
* What features of ES6 are you using? 
* What did you enhance with CSS?
* What is the fallback when JavaScript is not being used?
* How is browser support? Does the feature work in all browsers?