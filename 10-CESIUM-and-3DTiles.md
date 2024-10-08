`DeckGL` provide support to the [Google 3DTiles](https://developers.google.com/maps/documentation/tile/3d-tiles). This basemap provide high resolution models using the highly efficient opensource [3DTiles format](https://cesium.com/why-cesium/3d-tiles/).

There are two main approaches to access [Google 3DTiles](https://developers.google.com/maps/documentation/tile/3d-tiles):
- using the [Google Map Tiles API](https://developers.google.com/maps/documentation/tile)
- using a [CESIUM Account](https://cesium.com/)

Both solutions access the same endpoint and same free tier, however, `Google Map Tiles API` require a billing method, while the `CESIUM` approach not.

At the time of writing, the `CesiumIONLoader` used to load Cesium dataset in `DeckGL` doesn't support directly the native request to the Google Tiles, so a workaround is needed to load them.

- if present remove or comment out the 3D buildings layers
- build a request, using the [fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch) function to obtain the _endpoint_ url from the _CESIUM access token_, just after the `imports`

> [!NOTE]
> it is good practice to create a unique access token for each application, especially when the _CESIUM access token_ is published on a public client. Restricting app URLs helps prevent unauthorized use of the token from anywhere and by anyone. For example, if the visualisation is hosted on `GitHub Pages`, it is recommended to include `https://<USERNAME>.github.io` in the _Allowed URLs_ to ensure that the tiles are loaded just from that domain.


```js
///create request
let CESIUM_EndPoint="https://api.cesium.com/v1/assets/2275207/endpoint" //Google 3D Tiles endpoint
let CESIUM_AccessToken="CESIUM Access Token from the ION Dashboard"

let Cesium_GTiles

async function fetchRemoteJSON(inputData) {
  const response = await fetch(inputData);
  const dataJson = await response.json();
  return dataJson;
}

await fetchRemoteJSON(CESIUM_EndPoint+"?access_token="+CESIUM_AccessToken)
.then(dataJson => {Cesium_GTiles=dataJson; console.log(Cesium_GTiles.options.url);
});
```

- we use the result url with the `DeckGL Tile3Dlayer` (to be imported at the top of the `main.js` file from `@deck.gl/geo-layers`)

```js
import {Tile3DLayer} from '@deck.gl/geo-layers';
```

Define a new `Tile3DLayer` layer and add it to the `MapboxOverlay` layer

```js
const tilesGM= new Tile3DLayer({
  id: 'tiles',
  data: Cesium_GTiles.options.url,//this is the url returned by the fetch request
})

const deckOverlay = new MapboxOverlay({ 
  interleaved: true, 
    layers: [
    //[..other layers..]
    tilesGM
  ]
})
```

It is possible to overlay `Deck Layers`, such as the `IconLayer`, on the `3DTiles` by using the experimental [TerrainExtension](https://deck.gl/docs/api-reference/extensions/terrain-extension) module. After installing the module using `npm install '@deck.gl/extensions'`, we can add the `import {_TerrainExtension as TerrainExtension} from '@deck.gl/extensions';` on the top of the `main.js` file.
To activate the extension we need to add the `operation:'terrain+draw'` to the `3Dtiles` layer

```js
const tilesGM= new Tile3DLayer({
  id: 'tiles',
  data: Cesium_GTiles.options.url,
  operation: 'terrain+draw' //removing the draw will not rendering the tiles
})
```

Then, for each layers we want to offset by the terrain, we need to add the prop `extensions: [new TerrainExtension()]`. For example:

```js
const iconBats = new IconLayer({
  id:'icons',
  pickable:true,
  data:'./location.geojson',
  dataTransform:d=>d.features.filter(f=>f.geometry !=null),
  getPosition:f=>f.position,
  getIcon: d => 'marker', //need to match the key in `iconMapping`
  getSize: 35,
  iconAtlas: 'https://upload.wikimedia.org/wikipedia/commons/e/ed/Map_pin_icon.svg',
  iconMapping: {marker: {x: 0, y: 0, width: 94, height: 128, anchorY: 128, mask:false}},
  extensions: [new TerrainExtension()],
})
```

> [!NOTE]
> the `TerrainExtension()` add a new property [terrainDrawMode](https://deck.gl/docs/api-reference/extensions/terrain-extension#terraindrawmode) to the layer that can take value `drape` or `offset` (this is the default). The use of drape is useful for 2D layers to be overlay as texture on the terrain model, or 3DTiles

![Mapbox 3D building and terrain](https://github.com/vsigno/00MappingCharting/blob/main/assets/img/ws00-09.jpg)
