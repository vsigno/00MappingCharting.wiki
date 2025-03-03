`DeckGL` can be used to effectively visualize real-time data from various sources, such as REST APIs and MQTT brokers. For this example, we will use bike-sharing datasets, but other real-time data sources, including CCTV cameras, noise meters, and environmental sensors, can also be used.

We need to add a new framework for data visualization called [D3.js](https://d3js.org/) that provide some useful pre-made functions. As usual, we need to install it using npm.

```js
npm install d3 
```

The index file will contain the same `container` and `map` elements, and the simple `style.css`

```HTML
<body>
  <div id="app">
    <div id="container">
      <div id="map"></div>
    </div>
    <script type="module" src="./src/main.js"></script>
</body>
```

create a new `main.js` file with the following imports

```js
import './style.css'
import { BASEMAP } from '@deck.gl/carto';
//MapLibre
import { Map, Popup } from 'maplibre-gl';
import 'maplibre-gl/dist/maplibre-gl.css';
import * as d3 from 'd3'

import { MapboxOverlay } from '@deck.gl/mapbox';
import { ScatterplotLayer,GeoJsonLayer} from '@deck.gl/layers';
```

Initialise the MapLibre map with centre on London and the Queen Elizabeth Olympic Park

```js
//Initialise Maplibre BaseMap
const map = new Map({
  container: 'map',
  style: BASEMAP.DARK_MATTER,
  interactive: true,
  center:[-0.014049312226935116,51.53980451596782],
    zoom: 13
})

//before loading any data, wait until the map is fully loaded
await map.once('load'); 

```

![Starting point Real time](https://github.com/vsigno/00MappingCharting/blob/main/assets/img/ws00-04.jpg)

[CityBikes](https://www.citybik.es/#about) is a free service that collect bike sharing real time data of more than 400 cities every 5 minutes.
The data is accessible using the [CityBikes API](http://api.citybik.es/v2/).
In London the TFL bike sharing is sponsored by [Santander](https://api.citybik.es/v2/networks/santander-cycles).

```JSON
 "stations": [
  {
      "id": "001420f03e8b4f08f1bcc9bdc0260651",
      "name": "300073 - Prince of Wales Drive, Battersea Park",
      "latitude": 51.47515398,
      "longitude": -0.159169801,
      "timestamp": "2024-09-02T12:22:10.462767Z",
      "free_bikes": 1,
      "empty_slots": 17,
      "extra": {
          "uid": 756,
          "name": "Prince of Wales Drive, Battersea Park",
          "terminalName": "300073",
          "locked": false,
          "installed": true,
          "temporary": false,
          "installDate": "1390223040000",
          "removalDate": ""
      }
  },
```

As the result of the API, the request is a `JSON` response, and not a [GeoJSON](https://geojson.org/) one, we are going to use `ScatterplotLayer` instead of the `GeoJSONLayer`. The `JSON` response contains various information for each bike dock. For this visualisation the essential values are `latitude` and `longitude`, and the values of the number of `free_bikes` and `empty_slots`.

Create a new `ScatterplotLayer` named `const londonBikes`

```js
const londonBikes= new ScatterplotLayer({
  id:'london-bikes',
  data:'https://api.citybik.es/v2/networks/santander-cycles',
  dataTransform: d => d.network.stations,
  pickable: true,
      opacity: 0.8,
      stroked: true,
      filled: true,
      radiusScale: 2,
      radiusMinPixels: 10,
      radiusMaxPixels: 150,
      lineWidthMinPixels: 1,
      getPosition: (d) => [d.longitude, d.latitude, 5],
      getRadius: (d) => d.extra.free_bikes,
      getFillColor: (d) => [255, 140, 0],
      getLineColor: (d) => [0, 0, 30],
})
```

and add it to the `MapboxOverlay`

```js
const deckOverlay = new MapboxOverlay({
  interleaved: true,
  layers: [
    londonBikes
  ]
});

//Add the layers on the Map
map.addControl(deckOverlay);
map.__deck.props.getCursor = () => map.getCanvas().style.cursor;
```

Using the [D3.js](https://d3js.org/) function [scaleThreshold](https://www.geeksforgeeks.org/d3-js-scalethreshold-function/) it is possible to dynamically change the colours of the docks depending on the number of bikes available. At the top of the script, just before the map initialisation, create a new function `const colorScaleFunction`

```js
const colorScaleFunction = d3.scaleThreshold()
  .domain([0.15, 0.35, 0.45, 0.55, 0.75]) //% of free bikes
  .range([ //RGB format
    [255, 13, 13], //red
    [255, 78, 17],
    [255, 142, 21],
    [250, 183, 51],
    [172, 179, 52],
    [105, 179, 76], //green
]);
```

in the _londonBikes_ layer change the `getFillColor` to

```js
getFillColor: (d) =>colorScaleFunction((d.free_bikes/(d.free_bikes+d.empty_slots))),
```

![Bike docks location](https://github.com/vsigno/00MappingCharting/blob/main/assets/img/ws00-05.jpg)

To visualise the actual numbers of bikes, we can use the `PopUp` function of `Maplibre`. In this example the popup is styled using a [CSS Grid](https://css-tricks.com/snippets/css/complete-guide-grid/).

Update the `.maplibregl-popup` and add the following styles:

```css
 .maplibregl-popup {
  z-index: 2;
  max-width: 400px;
  min-width: 150px;
  font-size:16px;
  font-family: 'Courier New', Courier, monospace;
  grid-template-columns: auto auto auto;
      grid-template-rows: auto;
      grid-template-areas:
          "icon title title"
          "item-a item-a ."
          "item-b item-b .";
}
.title {
  grid-area: title;
  font-weight: bold;
  margin: 4px;
}
.item-a {
  grid-area: item-a;
  margin: 4px;
}
.item-b {
  grid-area: item-b;
  margin: 4px;
}

.icon {
  grid-area: icon;
  margin: 4px;
  max-width: 20%;
  height: auto;
  place-self: left;
}

```

> [!NOTE]
> [CSS Grid](https://css-tricks.com/snippets/css/complete-guide-grid/) is a powerful tool to layout not only popups like in this example, but also the entire website. Different approaches and solutions can be used to obtain the same style.

Add to the `const londonBikes` layer the `onHover` and `onClick` functions

```js
const londonBikes= new ScatterplotLayer({
  id:'london-bikes',
  data:'https://api.citybik.es/v2/networks/santander-cycles',
  dataTransform: d => d.network.stations,
  pickable: true,
      opacity: 0.8,
      stroked: true,
      filled: true,
      radiusScale: 2,
      radiusMinPixels: 10,
      radiusMaxPixels: 150,
      lineWidthMinPixels: 1,
      getPosition: (d) => [d.longitude, d.latitude, 5],
      getRadius: (d) => d.extra.free_bikes,
      //getFillColor: (d) => [255, 140, 0],
      getFillColor: (d) =>colorScaleFunction((d.free_bikes/(d.free_bikes+d.empty_slots))),
      getLineColor: (d) => [0, 0, 30],
      onHover: info => {
      const {coordinate, object} = info;
      if(object){map.getCanvas().style.cursor = 'pointer';}
      else{map.getCanvas().style.cursor = 'grab';}
    },
     onClick: (info) => {
      console.log(info);
      const {coordinate, object} = info;
      const description = `<img src="https://upload.wikimedia.org/wikipedia/commons/d/d4/Cyclist_Icon_Germany_A1.svg" class='icon'/>
        <p class='title'> ${object.name}</p>
        <p class='item-a'> Free Bikes: ${object.free_bikes}</p>
        <p class='item-b'> Empty Docks: ${object.empty_slots}</p>`;
      //MapLibre Popup
      new Popup({closeOnClick: false, closeOnMove:true})
          .setLngLat(coordinate)
          .setHTML(description)
          .addTo(map);
}
}) 

```

When the user is click on one of the bike docks a pop-up is opening with the icon of a bike, the name of the station and the number of free bikes and empty slots.

![Bike docks location](https://github.com/vsigno/00MappingCharting/blob/main/assets/img/ws00-07.jpg)

We can now access, and further customise, the bike sharing data. In order to update the values in real time, we need to add a final step. At the moment the request is called just once when the map is loaded. In order to update the entire `JSON` on a predefined interval we need to add a [setInterval](https://www.w3schools.com/jsref/met_win_setinterval.asp) function at the end of the `main.js`. The syntax is similar to the `setTimeout` function, but instead of being executed once, the function is repeated every 20min (in this case)

```js
//Add the layers on the Map
map.addControl(deckOverlay);
map.__deck.props.getCursor = () => map.getCanvas().style.cursor;

const timer = setInterval(() => {
//in case other layers are used, keep them and update just the bike one
const newlayers= deckOverlay._deck.props.layers.map(layer => layer.id === 'london-bikes' ? londonBikes : layer);
deckOverlay.setProps({ //update the layers
       layers: 
       newlayers})
 console.log('Data Updated');
}, 1200000); //API called every 20 min => 1200000 ms
```

>[!NOTE]
> The `map` function in JavaScript creates a new array by performing a specific action on every item of the original array. Here, it checks the `ID` of each layer; if the `ID` matches `london-bike`, the layer is updated with a new one, otherwise, the layer remains unchanged.

>[!WARNING]
> to avoid useless request that consume data, it is essential to know when the data is updated at the source and the update rate we need in our application. In this specific case the data from the bike sharing of London is updated every 20min.