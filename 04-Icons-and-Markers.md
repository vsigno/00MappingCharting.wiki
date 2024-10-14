Another common feature on web maps is markers used to highlight specific locations or POI (Points of Interest). In DeckGL, these can be easily added using the `IconLayer`.

```js
import { IconLayer } from '@deck.gl/layers'; 
```

While it is possible to provide the location of each marker directly from the layer using an array, it is more efficient to import a GeoJSON file. 

> [!NOTE]
> An easy way to create a `GeoJSON` file is to use [geojson.io](https://geojson.io/). `Geojson.io` allows us to visually place markers, lines, and polygons on a map that can be exported in `GeoJSON` format, and not only. It also enables us to encode additional information (i.e., `properties`) for each point, which can be used to populate popups or enrich the visualization.

Negative
: all the local assets that we want to use in our visualisation need to be stored in the `public` folder of the project (folder created automatically by ViteJs)

```js
layers: [
  //[..other layers..]
new IconLayer({
  id:'icons',
  pickable:true,
  data:'./bats.geojson',
  dataTransform:d=>d.features.filter(f=>f.geometry !=null), //just be sure that every feature has a geometry
  getPosition:f=>f.geometry.coordinates,
  getIcon: d => 'marker', //need to match the key in `iconMapping`
  getSize: 35,
  iconAtlas: 'https://upload.wikimedia.org/wikipedia/commons/e/ed/Map_pin_icon.svg',
  iconMapping: {marker: {x: 0, y: 0, width: 94, height: 128, anchorY: 128, mask:false}},
  }),
    ] 
```

![Icon bats Layers](https://github.com/vsigno/00MappingCharting/blob/main/assets/img/maplibre_05.jpg)

If we open the sample dataset in `VSCode` we will notice that it has further properties that can be displayed using the `Popup` module. 

In the `IconLayer` add the `onHover` and `onClick` functions after the `iconMapping` property

```js
iconMapping: {marker: {x: 0, y: 0, width: 94, height: 128, anchorY: 128, mask:false}},
//onHover is used here just to change the pointer
onHover: info => {
  const {coordinate, object} = info;
    if(object){
      map.getCanvas().style.cursor = 'pointer';
    }
    else{
      map.getCanvas().style.cursor = 'grab';}
    },
onClick: (info) => {
    console.log(info);
    const {coordinate, object} = info;
    const description = `<div> 
      <p>${object.properties.Name?object.properties.Name:""}<br></p>
      <p>${object.properties.Habitat?("Habitat: "+object.properties.Habitat):""}<br></p>
      <p>${object.properties.altitude?("Elevation: "+object.properties.altitude+" m"):""}<br></p>
      </div>`;   
//MapLibre Popup
    new Popup({closeOnClick: false, closeOnMove:true})
    .setLngLat(coordinate)
    .setHTML(description)
    .addTo(map);
  }
```

![Icon bats Layers](https://github.com/vsigno/00MappingCharting/blob/main/assets/img/maplibre_06.jpg)

DeckGL can support and visualise thousands of icons with ease. This next `IconLayer` uses the online resource of the [Flood Monitoring Stations](https://environment.data.gov.uk/flood-monitoring/id/stations) containing over 5000 items


```js
new IconLayer({
      id:'floodMonitoring',
      pickable:true,
      data:'https://environment.data.gov.uk/flood-monitoring/id/stations',
      dataTransform:d=>{console.log(d.items); return d.items},
      //to return a certain id use d.items.filter(f=>f.label == 'Rainfall station')},
      getPosition:d=>[d.long, d.lat],
      getIcon: d => 'marker', //need to match the key in `iconMapping`
      getSize: 35,
      iconAtlas: 'https://upload.wikimedia.org/wikipedia/commons/e/ed/Map_pin_icon.svg',
      iconMapping: {marker: {x: 0, y: 0, width: 94, height: 128, anchorY: 128, mask:false}},
     //onHover is used here just to change the pointer
  onHover: info => {
  const {coordinate, object} = info;
    if(object){
      map.getCanvas().style.cursor = 'pointer';

      const {coordinate, object} = info;
    const description = `<div> 
      <p>${object.label?object.label:""}<br></p>
      <p>${object.riverName?("River: "+object.riverName):""}<br></p>
      <p>${object.stageScale?("Elevation: "+object.stageScale+" m"):""}<br></p> 
      </div>`;   
//MapLibre Popup
    popup
    .setLngLat(coordinate)
    .setHTML(description)
    .addTo(map);
    }
    else{
      popup.remove()
      map.getCanvas().style.cursor = 'grab';}
    },
onClick: (info) => {
    console.log(info);
    const {coordinate, object} = info;
    const description = `<div> 
      <p>${object.label?object.label:""}<br></p>
      <p>${object.riverName?("River: "+object.riverName):""}<br></p>
      <p>${object.stageScale?("Elevation: "+object.stageScale+" m"):""}<br></p> 
      </div>`;   
//MapLibre Popup
    new Popup({closeOnClick: false, closeOnMove:true})
    .setLngLat(coordinate)
    .setHTML(description)
    .addTo(map);
  } 
   })
```

In this case the popup is trigged also by the `onHover` function. To make this works, we need to create a variable `popup` just before the `const deckOverlay`

```js

const popup = new Popup({closeOnClick: false, closeOnMove:true})

const deckOverlay = new MapboxOverlay({
  [....]
```

![Sensor Layer](https://github.com/vsigno/00MappingCharting/blob/main/assets/img/iconlayer.jpg)
