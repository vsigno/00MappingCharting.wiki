When working with large datasets, it is useful to provide a filtering option to allow users to highlight specific portions of the data. The filtering operation can be performed on the server-side or, as we will see now, on the client-side. The filtering operation can be applied to most DeckGL layers, with some [exclusions](https://deck.gl/docs/api-reference/extensions/data-filter-extension#limitations). 

We are going to visualize the trees in the borough of Camden using an `IconLayer` and then perform data filtering based on specific criteria.

As the first step, we need to add the dataset at the top of the `main.js` file

```js
const CamdenTrees= 'https://opendata.camden.gov.uk/resource/csqp-kdss.geojson?$limit=50000' //limit attribute is needed to get all the data more info on https://dev.socrata.com/docs/queries/limit.html
```

Add a new `iconlayer`. Instead of loading the layers directly into the layers array of the `const deckOverlay`, it is possible to declare the layer before, as well as a [const](https://www.w3schools.com/js/js_const.asp), and then add it to the array. This approach is useful if we need to modify the layer from other functions. Create the layer just before the `const deckOverlay = new MapboxOverlay({})`

```js
const CamdenTreesLayer=new IconLayer({
      id:'camdentreesicons',
      data:CamdenTrees,
      pickable: true,
      // iconAtlas and iconMapping are required
      iconAtlas: 'https://upload.wikimedia.org/wikipedia/commons/b/ba/Icon_Tree_256x256.png',
      iconMapping: {marker: {x: 0, y: 0, width: 256, height: 256, anchorY: 256, mask: false}},
      billboard: true,
      dataTransform: d => d.features.filter(f => f.geometry !=null),
      getPosition: d => d.geometry.coordinates,
      getIcon: d => 'marker',
      sizeScale: 10,
      getSize: d => 5,
      getColor: d => [120, 140, 0],
      pickable: true,
      autoHighlight: true,
      //onHover is used here just to change the pointer
onHover: info => {
  const {coordinate, object} = info;
    if(object){
      map.getCanvas().style.cursor = 'pointer';
    }
    else{
      map.getCanvas().style.cursor = 'grab';
  }
    },
      onClick: info => console.log(info.object),

    })
```

Once the `Layers` are defined, they can be added to the `MapboxOverlay` array and to the `map` 


```js
const deckOverlay = new MapboxOverlay({
  interleaved: true,
  layers: [
    //[other layers],
    CamdenTreesLayer,
  ]
});
```

After the `map.addControl`, we set the icon to be visible just in a certain range of zoom.

```js
map.addControl(deckOverlay);
map.setLayerZoomRange('icon-tree', 15, 20); //visualise the layer between zoom 15 and 20
```

![models tree Camden](https://github.com/vsigno/00MappingCharting/blob/main/assets/img/maplibre_07.jpg)

### Filtering

The filtering operation is used to display specific features of the dataset we intend to visualize. There are various methods to control the data in the visualization. In this case, we will use a dropdown menu to select the current condition of trees. The filtering features in DeckGL are not part of the standard layers and need to be installed by importing the following module.

```js
npm install '@deck.gl/extensions'
```

at this point we can add it to the `imports`

```js
import { DataFilterExtension } from '@deck.gl/extensions';
```

In the `index.html` create a simple dropdown menu by adding the following `html` just after the `div id='map`

```html
      <div id="control-card"><!-- container of the drowdown menu -->
        <h1>Camden Trees</h1>
        <h2>Filtering</h2>
        <select id="family-dropdown"> <!-- drowdown menu -->
          <option value="all">All</option> <!-- first option -->
          <!-- All the other options are added via js -->
        </select>
      </div>
```

and add the _styles_ to the `style.css`

```css

/*Control menu*/
#control-card {
  position: absolute;
  top: 10px;
  right: 10px;
  z-index: 1;
  width: 344px;
  height: 200px;
  background-color: #333; /* Dark gray background */
  color: white; /* White text */
  padding: 16px;
  box-sizing: border-box;
  border-radius: 8px; /* Optional: for rounded corners */
}

#control-card h1,
#control-card h2 {
  margin: 0;
  padding: 0;
}

#control-card select {
  width: 100%;
  padding: 8px;
  margin-top: 16px;
}
```

Finally, in the `main.js` file, we can add a function at the beginning, before the initialization of the map, to read the content of the `GeoJSON` dataset. The file will be read using the `fetch` function. Each `physiological_condition` entry will be added to an array, if it doesn’t already exist to avoid duplicates. These features will then be used to create the entry for the dropdown menu using the `dropdown.appendChild(option);` function.

```js
let addArray=[]
await loadJsonAndPopulateDropdown()
// Function to fetch and process the JSON file
function loadJsonAndPopulateDropdown() {
  fetch(CamdenTrees)
    .then(response => response.json())
    .then(data => {
      const dropdown = document.getElementById('family-dropdown');
      
      console.log(data);
      data.features.forEach(item => {
          if (item.properties.physiological_condition && !addArray.includes(item.properties.physiological_condition)) {
          addArray.push(item.properties.physiological_condition);
          const option = document.createElement('option');
          option.value = item.properties.physiological_condition;
          option.textContent = item.properties.physiological_condition;
          dropdown.appendChild(option);
        }
      });
      console.log(addArray);
    })
    .catch(error => console.error('Error loading JSON:', error));
}

```

![Dropdown menu](https://github.com/vsigno/00MappingCharting/blob/main/assets/img/maplibre_08.jpg)

To trigger the filtering operation we need to add, the to `CamdenTrees IconLayer`, the following properties before the `onHover` function

```js
getFilterCategory:d=> d.properties.physiological_condition , //the category we want to filter
filterCategories:addArray, //the category to display
  updateTriggers:{
      filterCategories:addArray
    },
extensions: [new DataFilterExtension({ categorySize: addArray[0]==='all'? 0:1})],//if the option selected is *all*, remove the filtering [0] and show the full dataset, otherwise show the value of the dropdown menu [1]
```

> [!NOTE]
> in this case we are filtering using _strings_ therefore we are using `getfilterCategory` `filterCategory` and `categorySize` in case of a numeric filter, we will need to use `getFilterValue` `filterRange` and `filterSize`, see [documentation](https://deck.gl/docs/api-reference/extensions/data-filter-extension) for details. 
The [updateTriggers](https://deck.gl/docs/developer-guide/performance#use-updatetriggers) need to be used to tell `DeckGL` which data need to be re-render.

Finally, in order to trigger the correct filter, we need to add a listener to the dropdown menu from the HTML. 
At the very bottom of the `main.js` add the following JS

```js
// Dropdown event listener
document.getElementById('family-dropdown').addEventListener('change', (event) => {
  updateFilter(event.target.value);
  
});
```

The dropdown will trigger the function `updateFilter` at any change. This `updateFilter` function needs to be added just before the listener

```js
// Function to update the filter based on the selected family
function updateFilter(selectedFamilyValue) {
  addArray=[]
  addArray.push(selectedFamilyValue)

  const CamdenTreesLayer= new IconLayer({
  id:'camdentreesicons',
  data:ATHENS_NATIONAL_PARK,
  iconAtlas: 'https://upload.wikimedia.org/wikipedia/commons/b/ba/Icon_Tree_256x256.png',
  iconMapping: {marker: {x: 0, y: 0, width: 256, height: 256, anchorY: 256, mask: false}},
  billboard: true,
  dataTransform: d => d.features.filter(f => f.geometry !=null),
  getPosition: d => d.geometry.coordinates,
  getIcon: d => 'marker',
  sizeScale: 10,
  getSize: d => 3,
  getColor: d => [123, 120, 40],
  pickable:true,
  autoHighlight:true,
  highlightColor:[255,0,0,255],
  getFilterCategory:d=> d.properties.physiological_condition , //the catergory we want to filter
  filterCategories:addArray, //the category to display
    updateTriggers:{
        filterCategories:addArray
      },
  extensions: [new DataFilterExtension({ categorySize: addArray[0]==='all'? 0:1})],
  })

//If the layer has the same name as the one we need to update, use to new one, otherwise keep the old one
const newlayers= deckOverlay._deck.props.layers.map(layer => layer.id === 'camdentreesicons' ? CamdenTreesLayer : layer);

 deckOverlay.setProps({ //update the layers
       layers: 
        newlayers})
}
```

The function itself is short; however, `DeckGL` requires the layers to be fully re-rendered for performance reasons as it follows the [Reactive Programming Paradigm](https://deck.gl/docs/developer-guide/using-layers#should-i-be-creating-new-layers-on-every-render). Therefore, by updating the layers using the `SetProps` function, we need to keep track of the existing layers and update only the ones that need updating. This approach has some exceptions, like in the case where only the data is changing or when using Accessors (e.g. the parameters of the visual appearance of the layer such as radius of a circle, colour of a line etc. generally start with `get...`).

The `updateFilter(selectedFamilyValue)` passes the value of the dropdown menu to the `addArray`, which defines the category that is filtered and thus displayed on the map. A copy of the same layer, `camdentreesicons`, is added and finally, using the [map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map) function, we are going to find the layer that we want to change using its `ID`; if the `ID` matches, the layer is updated, otherwise, it is not going to change. This is necessary because otherwise, only the new layer will be displayed.