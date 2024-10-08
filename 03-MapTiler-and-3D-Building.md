Depending on the vector layers we can access, it is possible to enable additional features and forms of visualization. In this case, we are going to use the vector tiles from MapTiler to visualize 3D buildings.

In order to use [MapTiler](https://www.maptiler.com/) vector maps, we need to sign up for a free account and obtain an API token.

>[!NOTE]
> The free account with MapTiler allows us to use the vector tiles for non-commercial applications.

From the [MapTiler cloud dashboard](https://cloud.maptiler.com/account/keys/) create a new `API Key`.

>[!NOTE]
> it is good practice to create a unique access token for each application, especially when the map visualisation is publicly accessible. Restricting app URLs helps prevent unauthorized use of the token from anywhere and by anyone. For example, if the visualisation is hosted on `GitHub Pages`, it is recommended to include `https://<USERNAME>.github.io` in the `Allowed HTTP Origins` of the `API Key` to ensure that the tiles are loaded just from that domain. During development, it is useful to add `localhost` as `Allowed HTTP Origins`.

In the `main.js` add before of the `const map` the MapTiler token and change the _style_ of the map

```js
const MAPTILER_KEY = 'get_your_own_API_token';

//Initialise Maplibre BaseMap
const map = new Map({
  container: 'map',
  style: `https://api.maptiler.com/maps/basic-v2/style.json?key=${MAPTILER_KEY}`,
  interactive: true,
  center:[-0.12262486445294093,51.50756471490389],
  zoom: 12
})
```

>[!NOTE]
> Additional basemaps can be found on the online [MapTiler cloud](https://cloud.maptiler.com/maps/) 

We can now add the source tile that contains the buildings height from OpenStreetMap

```js
map.addSource('openmaptiles', {
  url: `https://api.maptiler.com/tiles/v3/tiles.json?key=${MAPTILER_KEY}`,
  type: 'vector',
});

map.addLayer(
  {
      'id': '3d-buildings',
      'source': 'openmaptiles',
      'source-layer': 'building',
      'type': 'fill-extrusion',
      'minzoom': 10,
      'filter': ['!=', ['get', 'hide_3d'], true],
      'paint': {
          'fill-extrusion-color': [
              'interpolate',
              ['linear'],
              ['get', 'render_height'], 0, 'lightgray', 200, 'royalblue', 400, 'lightblue'
          ],
          'fill-extrusion-height': [
              'interpolate',
              ['linear'],
              ['zoom'],
              15,
              0,
              16,
              ['get', 'render_height']
          ],
          'fill-extrusion-base': ['case',
              ['>=', ['get', 'zoom'], 16],
              ['get', 'render_min_height'], 0
          ]
      }
  },
  firstSymbolId
);
```


![Maptiler and 3D buildings](https://github.com/vsigno/00MappingCharting/blob/main/assets/img/maplibre_04b.jpg)

Custom models can be added also using the `GeoJsonLayer`. Add [RussellSquare.geojson](https://github.com/vsigno/publicResources/raw/main/RussellSquare.geojson) to the `resources` folder of the website. Create a new _MapboxOverlay_ of type `GeoJsonLayer` and point the `getElevation` function to the value of the elevation of the _GeoJSON_ file (in this case _properties.\_mean_)

```js
 new GeoJsonLayer({
      id:`russellsquare`,
      data: './RussellSquare.geojson',
      pickable: true,
      filled: true,
      extruded: true,
      autoHighlight: true,
      getFillColor: [238,231,215, 255],
      getElevation: d=>d.properties._mean, //User generated from QGis
    }),
```

>[!NOTE]
> It is possible to directly use [RussellSquare.geojson](https://github.com/vsigno/publicResources/raw/main/RussellSquare.geojson) only if the visualisation is served via HTTPS. During development, you can use the Vite.js plugin `plugin-basic-ssl`, which can be installed using `npm install @vitejs/plugin-basic-ssl` from the terminal. To active it, we need then create a new file name `vite.config.js` to be saved in the main folder of the project, where the `package.json` is located, with the following content:

```js
// vite.config.js
import basicSsl from '@vitejs/plugin-basic-ssl'
export default ({
  plugins: [
    basicSsl()
  ]  
});
```