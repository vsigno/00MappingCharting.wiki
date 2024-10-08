[DeckGL](https://deck.gl) is a _WebGL-powered framework for visual exploratory data analysis of large datasets_. Based on [Luma.GL](https://luma.gl/), `DeckGL` provides high-performance visualisations of large datasets using GPU computation and a [Layer Approach](https://deck.gl/docs/api-reference/layers).

In this first section, `GeoJsonLayer`, `ScatterplotLayer` and `TextLayer` will be used. Execute the command `npm run dev` in the terminal to start the local server.

To get started with `DeckGL`, select the `index.html` file. Add an element `div` with `id="map"` as child of another element `div` with `id="container"` inside the existing `div` with `id="app"`. 

```HTML
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Mapping</title>
</head>
<body>
  <div id="app">
    <div id="container">
      <div id="map"></div>
    </div>
    <script type="module" src="/main.js"></script>
</body>
</html>
```

We need to update the `style.css` file, remove all the content and add the following minimal style

```css
body {
margin: 0;
padding: 0;
}

#container {
position: fixed;
top: 0;
left: 0;
right: 0;
bottom: 0;
}

#map {
position: absolute;
top: 0;
bottom: 0;
width: 100%;
}
```

The next step is to add the JavaScript code to initialize a _basemap_, in this case provided by [CARTO](https://carto.com/basemaps) and served by [MapLibre](https://maplibre.org/).

>[!NOTE]
>There are various [basemaps](https://deck.gl/docs/api-reference/carto/basemap) that `CARTO` provides with different style. These can be easily be access using the `BASEMAP` module of the `@deck.gl/carto` package (e.g. `VOYAGER`, `POSITRON`, `DARK_MATTER`). `CARTO Basemaps` can be used for free for non-commercial application. In addition to these, it is possible to use other map providers such as [MapBox](https://www.mapbox.com/) and [Google Maps](https://developers.google.com/maps/documentation/javascript/webgl).

Among the parameters that are used to visualise the _basemap_ we have the _style_, the _center_ of the map, as an array of _longitude_ and _latitude_ and the _zoom_ of the map itself.

We are going to use the file `main.js` that has been created by `Vitejs`. Delete all the content except the first line `import './style.css'` and save the file. You'll notice that the page in the browser, if the live server is running, will be completely blank. This is because Vitejs provides a function of hot reload that shows immediately the content of the code we are writing.


```js
import './style.css'
import { BASEMAP } from '@deck.gl/carto';
import { Map } from 'maplibre-gl';
import 'maplibre-gl/dist/maplibre-gl.css';

//Initialise Maplibre BaseMap
const map = new Map({
  container: 'map',
  style: BASEMAP.POSITRON,
  interactive: true,
  center:[-0.12262486445294093,51.50756471490389],
  zoom: 12
})
```

![maplibre with carto positron basemap](https://github.com/vsigno/00MappingCharting/blob/main/assets/img/maplibre_00b.jpg)

Let's add some data. `DeckGL` uses a `Layer Approach` to visualise data. The layers are passed in form of [array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) to the _parameters_ of the `DeckGL` object:

> [!NOTE] 
> The list of all available layers can be found on the [Deck.GL API reference website](https://deck.gl/docs/api-reference/layers)

In order to overlay a `DeckGL` layer over the `MapLibre basemap` we need to use the `MapboxOverlay` module. In this example we are going to use a `ScatterplotLayer` to place a circle at the centre of the map

```js
import './style.css'
import { BASEMAP } from '@deck.gl/carto';
import { Map } from 'maplibre-gl';
import 'maplibre-gl/dist/maplibre-gl.css';

import { MapboxOverlay } from '@deck.gl/mapbox';
import { ScatterplotLayer } from '@deck.gl/layers';

//Initialise Maplibre BaseMap
const map = new Map({
  container: 'map',
  style: BASEMAP.POSITRON,
  interactive: true,
  center:[-0.12262486445294093,51.50756471490389],
  zoom: 12
})

//before loading any data, wait until the map is fully loaded
await map.once('load');

//Overlay DeckGL layers on MapLibre: Overlaid - Deckgl on a separate element | Interleaved - Same WebGL context
const deckOverlay = new MapboxOverlay({
  interleaved: true,
  layers: [
    new ScatterplotLayer({
      id: 'deckgl-circle',
      data: [
        {position: [-0.12262486445294093,51.50756471490389]},
      ],
      getPosition: d => d.position,
      getFillColor: [242, 133, 0, 200],
      getRadius: 1000,
    })
  ]
});

map.addControl(deckOverlay);
```

![maplibre with carto positron basemap](https://github.com/vsigno/00MappingCharting/blob/main/assets/img/maplibre_01.jpg)

In this case the layer is going to be added on top of all the `basemap` features (e.g. labels and lines). If we want to place the layer behind the labels, or behind the roads, we can use the parameter `beforeID`, and to find the ID of the feature we can use the following function

```js
const layers = map.getStyle().layers;
// Find the index of the first symbol layer in the map style.
let firstSymbolId;
for (const layer of layers) {
  if (layer.type === 'symbol') { //symbol for labels; line for roads; more here https://maplibre.org/maplibre-style-spec/layers/#type
    firstSymbolId = layer.id;
    console.log(firstSymbolId);
    break;
  }
}

//Overlay DeckGL layers on MapLibre: Overlaid - Deckgl on a separate element | Interleaved - Same WebGL context
const deckOverlay = new MapboxOverlay({
  interleaved: true,
  layers: [
    new ScatterplotLayer({
      id: 'deckgl-circle',
      data: [
        {position: [-0.12262486445294093,51.50756471490389]},
      ],
      getPosition: d => d.position,
      getFillColor: [242, 133, 0, 200],
      getRadius: 1000,
      beforeId: firstSymbolId // In interleaved mode render the layer under map labels
    })
  ]
});

map.addControl(deckOverlay);
```

Now the circle is rendered behind the labels

![maplibre with carto positron basemap](https://github.com/vsigno/00MappingCharting/blob/main/assets/img/maplibre_02.jpg)

Another common way to load data into our visualisation is to use [GeoJson](https://geojson.org/) datasets and the `GeoJsonLayer`, as it is part of the _Core layers_ we can added it to the `ScatterplotLayer import`.

```js
import { ScatterplotLayer,GeoJsonLayer } from '@deck.gl/layers';
```

> [!NOTE] 
> The list of all available Layers, and their usage, can be found on the [Deck.GL API reference website](https://deck.gl/docs/api-reference/layers).

The first dataset we are going to use, `ne_50m_admin_0_countries.geojson`, contains the world countries in form of polygons; the second dataset, `ne_10m_populated_places_simple.geojson`, is used to visualise, in form of points, the most populated places on earth:

- [ne_50m_admin_0_countries.geojson](https://github.com/nvkelso/natural-earth-vector/blob/master/geojson/ne_50m_admin_0_countries.geojson)
- [ne_10m_populated_places_simple.geojson](https://github.com/nvkelso/natural-earth-vector/blob/master/geojson/ne_10m_populated_places_simple.geojson)


> [!NOTE] 
> [Natural Earth](http://www.naturalearthdata.com/) is a good resource for world-scaled GeoJSON datasets. They can be downloaded from this [GitHub repository](https://github.com/nvkelso/natural-earth-vector/tree/master/geojson).

```js
map.addControl(deckOverlay);

const COUNTRIES = 'https://raw.githubusercontent.com/nvkelso/natural-earth-vector/master/geojson/ne_50m_admin_0_countries.geojson'
const POPULATION = 'https://raw.githubusercontent.com/nvkelso/natural-earth-vector/master/geojson/ne_10m_populated_places_simple.geojson'

//Layers in DeckGL can be updated using setProps. This operation removes any previous layers if they are not carried over using ...deckOverlay._props.layers
deckOverlay.setProps({
  layers: [
   ...deckOverlay._props.layers, //carry over the initial layers

//Polygon layer in GeoJson
    new GeoJsonLayer({
      id: 'base-map', //every layer needs to have a unique ID
        data: COUNTRIES, //data can be passed as variable or added inline
        // Styles
        stroked: true,
        filled: false,
        lineWidthMinPixels: 2,
        opacity: 0.7,
        getLineColor: [252, 148, 3], //RGB 0 - 255
        //getFillColor: [79, 75, 69],
      beforeId: firstSymbolId // In interleaved mode the layer is rendered under map's labels
    }),

//Point layer in GeoJson
    new GeoJsonLayer({
      id: 'deckgl-population',
      data:POPULATION,
      dataTransform: data => data.features.filter(filteredData => filteredData.properties.featurecla === 'Admin-0 capital'), 
        // Styles
        filled: true,
        pointRadiusScale: 10,
        getPointRadius: filteredData => filteredData.properties.pop_max / 1000,
        getFillColor: [200, 0, 80, 190],
      beforeId: firstSymbolId, // In interleaved mode the layer is rendered under map's labels
    }),
  ]
})
```

![maplibre with carto positron basemap](https://github.com/vsigno/00MappingCharting/blob/main/assets/img/maplibre_03b.jpg)

The result is a base map of the world overlayed to the `MapLibre basemap` and a series of circle showing the population of the capital cities. Using `Deck.GL` it is possible _transform_ the data on-the-fly using the `dataTransform`. In this example using [arrows functions](https://www.w3schools.com/Js/js_arrow_function.asp)

```js
 dataTransform: data => data.features.filter(filteredData => filteredData.properties.featurecla === 'Admin-0 capital'), 
```

If we are not sure about the result of the _dataTransform_, we can use the `console.log` function to print in the console the content of the `data.features`. This is possible by changing the syntax of the arrow function

```JavaScript
 dataTransform: data=>{ console.log(data.features); return data.features.filter(filteredData => filteredData.properties.featurecla === 'Admin-0 capital')},
```

> [!NOTE] 
> The `console.log` function is an extremely useful tool for debugging our code. The method to open Developer Tools can vary depending on the browser you are using. On Windows and Chromium-based browsers (e.g., Chrome, Edge), the shortcut is `CTRL+Shift+I`. On MacOS, the shortcut is `CMD+Option+I`, and in _Safari_ `CMD+Option+C`.

the features are filtered by countries' capitals, and by using

```JavaScript
getPointRadius: filteredData => filteredData.properties.pop_max / 1000,
```

the radius of the buffer is created according to the population value of the city (divided by 1000 for visualisation reasons).

> [!NOTE] 
> `dataTransform` can be used to transform data also using external libraries such as [Turf.Js](https://turfjs.org/)


Another common layer is the `TextLayer` used to add labels to the map features and part as well of the _Core Layers_

```js
import { ScatterplotLayer, GeoJsonLayer, TextLayer} from '@deck.gl/layers';
```

```JavaScript
    layers: [
      //[...] Previous layers
      new TextLayer({
          id: 'text-layer',
          data: POPULATION,
          dataTransform: d => d.features.filter(f => f.properties.featurecla === 'Admin-0 capital'),
          getPosition: f => f.geometry.coordinates,
          getText: f => { return f.properties.pop_max.toString(); },
          getSize: 22,
          getColor: [0, 0, 0, 180],
          getTextAnchor: 'middle',
          getAlignmentBaseline: 'bottom',
          fontFamily: 'Gill Sans',
          background: true,
          getBackgroundColor: [255, 255, 255,180]
      }),
        ]
```

In cases where there is extensive data to display, it is more effective to use a pop-up element on top of the map. The `Popup` function from _MapLibre_ provides a solid starting point and allows further customization. 
Add to the `Popup` module to the `import { Map } from 'maplibre-gl';`.

```js
import { Map, Popup } from 'maplibre-gl';
```

To use the `Popup` function, we need to set the layer that we want to interact with by using the parameter `pickable: true`. Also, to provide better feedback to the user, we can dynamically change the type of pointers visualized when the user hovers over an interactable object

- add the `pickable:true` parameter to the _population_ layer and the [onHover and onClick](https://deck.gl/docs/developer-guide/interactivity#the-pickinginfo-object) functions

```js
new GeoJsonLayer({
  id: 'deckgl-population',
  data:POPULATION,
  dataTransform: d => d.features.filter(f => f.properties.featurecla === 'Admin-0 capital'),
  filled: true,
    pickable: true,
  pointRadiusScale: 10,
  getPointRadius: f => f.properties.pop_max / 1000,
  getFillColor: [200, 0, 80, 190],
  beforeId: firstSymbolId, //In interleaved mode the layer is rendered under map's labels
//onHover is used here just to change the pointer
 onHover: info => {
      const {coordinate, object} = info;
      if(object){map.getCanvas().style.cursor = 'pointer';}
      else{map.getCanvas().style.cursor = 'grab';}
    },
  onClick: (info) => {
      console.log(info);
      const {coordinate, object} = info;
      let population=object.properties.pop_max;
      population= population.toLocaleString(); // toLocaleString convert number into string based on the system language
      const description = `<div>
      <p><strong>Country:</strong><br>${object.properties.adm0name}</p>
      <p><strong>City:</strong> <br>${object.properties.ls_name} 
      </p><strong>Population:</strong><br>${population}</p>
      </div>`;    
      //MapLibre Popup
      new Popup({closeOnClick: false, closeOnMove:true})
          .setLngLat(coordinate)
          .setHTML(description)
          .addTo(map);
    },
    }),
```

> [!WARNING] 
> The popup can be removed using the close button or by moving the map. Currently, the `closeOnClick` option is not functioning correctly. In a further step of the workshop, there will be another example in which only one popup at a time will be open.

We also need to add a line at the very bottom of our code to fix a visualisation issue with `DeckGL`

```js
map.__deck.props.getCursor = () => map.getCanvas().style.cursor;
```

It is possible to customise the appearance of the popup by adding to the `style.css` the following style

```css
/* Deck.gl layer is added as an overlay, popup needs to be displayed over it */
.maplibregl-popup {
  z-index: 2;
  max-width: 400px;
  min-width: 150px;
  font-size:16px;
  font-family: 'Courier New', Courier, monospace;
}
```

>  [!NOTE] 
> any change to the `style.css` will be automatically update on the the live server, without needs to reload the page.

![Adding the popup](https://github.com/vsigno/00MappingCharting/blob/main/assets/img/maplibre_04.jpg)


> [!NOTE] 
> How to make the popup appear and disappear when the user hovers over the object? (Hint: `popup.remove()` function)