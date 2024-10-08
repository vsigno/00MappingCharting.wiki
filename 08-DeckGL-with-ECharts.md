The use of `ECharts` in `DeckGL` is straightforward. The chart can be added in any position of the web-map: it could be on top of it (in this case the `div` element where the map is created needs to be placed outside the `container` element of the map) or, as we are going to see, inside the popup triggered by the `onClick` function.

Install the `Echarts` library

```console
npm install echarts
```

In the last `index.html` created for `Real Time data with DeckGL`, add the `ECharts` library to the `main.js` 

```js
import * as echarts from 'echarts';
```

The `CSS` of the popup need to be updated as we need an additional row _item-c_ on the `grid-template-areas`

```css
grid-template-areas:
  "icon title title"
  "item-a item-a ."
  "item-b item-b ."
  "item-c item-c item-c";
```

add the a new style for the element _item-c_

```css
#item-c {
  grid-area: item-c;
  margin: 4px;
  height: 300px;
}
```

Then, we need to change the PopUp `description` to add a new `div id='item-c'`

```js
 onClick: (info) => {
        console.log(info);
        const {coordinate, object} = info;
        console.log(object);
        const description = `<img src="https://upload.wikimedia.org/wikipedia/commons/d/d4/Cyclist_Icon_Germany_A1.svg" class='icon'/>
        <p class='title'> ${object.name}</p>
        <p class='item-a'> Free Bikes: ${object.free_bikes}</p>
        <p class='item-b'> Empty Docks: ${object.empty_slots}</p>
        <div id='item-c'></div>
        `;
        
const popup = document.getElementsByClassName('maplibregl-popup');
if ( popup.length ) {popup[0].remove();}

        new Popup({closeOnClick: false, closeOnMove:true})
            .setLngLat(coordinate)
            .setHTML(description)
            .addTo(map);
            
        chart(object); 
  }
```

The new `div` is the placeholder for the chart.  In case a popup is already open, it will be remove from the page (this avoid to have the wrong `item-c` updated). The `Popup` is then created. 

The function `chart(object)` is passing to `EChart` the object clicked by the user. As the _object_ is already a `JSON` structure, we do not need to use `D3.js` to pass the values to the chart as we did in the previous section. In the `chart` function the first step is to initialise `ECharts` on the element with id _item-c_

The function can be added at the end of the `main.js`, after the `map.addControl(deckOverlay);`

```js
function chart(dataset) {
  var myChartEchart = echarts.init(document.getElementById("item-c"));
```

The `JSON` response, in this case named _dataset_, is now accessible by the function `chart`

```js
    var option = {
      title: {
        text:dataset.name,
        textStyle: {
          color: "blue",
          fontSize: '0.8em',
          fontWeight: "bold"
        },
      },
```

using the respective _keys_ the options can be populated using the `JSON` response (e.g. in this example the title of the chart uses the _commonName_ of the bike station)

```js
    xAxis: {
      type: "category",
      data:['Free Bikes', 'Empty Docks'],
      axisLabel: {
        interval: 0,
        rotate: 30, //If the label names are too long you can manage this by rotating the label.
        fontSize: 10
      }
    },

    yAxis: {
      type: "value",
      min:0,
      max: dataset.free_bikes+dataset.empty_slots>0 ? dataset.free_bikes+dataset.empty_slots : 1,
      nameLocation: "center",
      nameTextStyle: {
        align: "center"
      },
  },
```

In this case the _keys_ for the free bikes and empty docks are not immediately intelligible, thus the text for these labels is manually encoded using the `data` array (['Free Bikes', 'Empty Docks']).

>[!NOTE]
> the notation `dataset.free_bikes+dataset.empty_slots>0 ? dataset.free_bikes+dataset.empty_slots : 1,` is called [conditional (ternary) operator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Conditional_Operator) _a condition followed by a question mark (`?`), then an expression to execute if the condition is `truthy` followed by a colon (`:`), and finally the expression to execute if the condition is `falsy`. This operator is frequently used as an alternative to an if...else statement._

```js
series: [
  {
    type: 'bar',
    barWidth: 25,
    data: [
      {
        value: dataset.free_bikes,
        itemStyle: {color:'rgb('+colorScaleFunction((dataset.free_bikes/(dataset.free_bikes+dataset.empty_slots)))+')'}
      },
      {
        value: dataset.empty_slots,
        itemStyle: {color:'rgb('+colorScaleFunction((dataset.empty_slots/(dataset.free_bikes+dataset.empty_slots)))+')'}
      }
    ]
  }
  ] 
}
    
```

Finally, we can add the `series`: the type of chart to use (i.e. `bar`) and the data to to visualise (i.e. `value`). To further customise the visualisation, it is possible to pass conditional operations to style the single elements of the charts, in this example, the bars change colour from _green_ to _red_ depending on the value of the _free bikes_ or _empty docks_

The last step is to set the options on the charts

```javascript
   myChartEchart.setOption(option);
  }
```

![Bike docks location](https://github.com/vsigno/00MappingCharting/blob/main/assets/img/ws00-08.jpg)