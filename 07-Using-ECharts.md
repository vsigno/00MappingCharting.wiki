The final library we are going to use is [ECharts](https://echarts.apache.org/en/index.html). It is an Open Source solution that provides a large number of options and customisations with detailed examples. From basic _line chart_ to more complex _3D charts_ and animations, `ECharts` is an interesting tool to explore and that can be a good addition to improve the legibility, and user engagement, of a web-map and not only.

Stop the local server if it is running and install the package as usual using npm

```console
npm install echarts
```

Let's create a first standalone chart to familiarise ourselves with the structure of `EChart` before embedding it to `DeckGL`.

In a new `index.html` add the elements `container` and `main` in the _body_ of the _html_ and the reference to the `mainEcharts.js`

```html
<body>
  <div id="container">
    <div id="main"></div>
  </div>
  <script type="module" src="/mainEcharts.js"></script>
</body>
```
Add a simple stylesheet for two elements named `container` and `main`. This can be added also in the `index.html` file, inside the `<head>` tag using the `style` tag

```html
 <style>
    #container {
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      bottom: 0;
    }

    #main {
      width: 1000px;
      height: 600px;
      margin: auto;
      margin-top: 50px;
    }
  </style>
```
Moving to the `mainEcharts.js`

import the `Echarts` and `D3` modules

>[!NOTE]
> [D3.js](https://d3js.org/) is not essential to creating an `ECharts` element but provides useful features to facilitate its development.

```js
import * as echarts from 'echarts';
import * as d3 from 'd3';
```

```js
d3.csv(
  "https://raw.githubusercontent.com/vsigno/publicResources/main/CityData_WUP2018_top20.csv", d3.autoType).then(
  function (CityData) {
    //initialise ECharts in the Div id=main
    var myChartEchart = echarts.init(document.getElementById("main"), {
      width: 1000,
      height: 650
    }); //height is used to avoid cut the text on the Xaxis
```

The first part of the script is used to parse the dataset using the `D3.js` function `d3.csv` and then to initialise the chart in the _html_ element `main`. Both _width_ and _height_ can be omitted, if not defined the parameter of the CSS style will be used

>[!NOTE]
> `D3.js` provides parsers for the most common file type, `csv`, `dsv` (if the delimiter is not a comma), `json`, `xml`. More information [here](https://github.com/d3/d3/blob/main/API.md#fetches-d3-fetch)

The chart is then created using a series of `options` to the initialised object via the function `myChartEchart.setOption(option)`. There are multiple variables and settings that can be used, here we will see some of them but for a complete overview the [Option section](https://echarts.apache.org/en/option.html) of the `ECharts` documentation is a good starting point

```js
 /* An example of 'option' as variable
     //https://echarts.apache.org/en/option.html#series-bar.label
             var labelOption = {
             show: true,
             position: 'inside',
             rotate: 90,
             align: 'left',
             verticalAlign: 'middle',
             fontSize: 12,
             formatter: '{@pop1950} millions',
                 };*/

    // All the settings of the chart are provided in this variable
    var option = {
      title: { //Title and sub-title of the chart
        //ref https://echarts.apache.org/en/option.html#title
        text: "World's Largest Urban Agglomerations 2020",
        textStyle: {
          color: "blue",
          fontSize: 22,
          fontWeight: "bold"
        },
        subtext: "Population data UN World Urbanization Prospects",
        subtextStyle: {
          color: "coral",
          fontWeight: "bold"
        }
      },

      xAxis: { //style of the X
        type: "category",
        axisLabel: {
          interval: 0,
          rotate: 30, //If the label names are too long you can manage this by rotating the label.
          fontSize: 9
        }
      },

      yAxis: { //Style of the Y
        type: "value",
        name: "Population 2020 (millions)",
        nameLocation: "center",
        nameGap: 30,
        nameTextStyle: {
          align: "center"
        },
        splitNumber: 10
      },

      tooltip: { //a tooltip is shown onHover if true
        show: true
      },

      dataset: [ //the actual Dataset
        // ref https://echarts.apache.org/en/option.html#dataset
        {
          source: CityData
        }
      ],
      series: [ //How the dataset is represented
        {
          // ref https://echarts.apache.org/en/option.html#series-bar.type
          type: "bar", //type of chart and style
          showBackground: true,
          itemStyle: {
            color: "#ffcf7d",
            borderColor: "#ffac1f",
            borderWidth: 1.5,
            borderType: "dashed"
          },
          barWidth: "70%",
          //label: labelOption, //option can be coded in external variable, see above. ref https://echarts.apache.org/en/option.html#series-bar.label
          label: { //a label inside the bar
            show: true,
            position: "inside",
            rotate: 90,
            align: "left",
            verticalAlign: "middle",
            fontSize: 12,
            //formatter: '{@pop2035} millions', //pop value as strin
            formatter: function (params) {
              var pop2035_float = parseFloat(params.data.pop2035);

              return pop2035_float.toFixed(2) + ` millions`;
            }
          },
          encode: { //what value is disply on the X, Y and tooltip (based on the header of the CSV file used)
            x: "CityName",
            y: ["pop2020"],
            tooltip: ["pop1950", "pop2020", "pop2035"]
          },

          tooltip: {
            formatter: function (params) {
              //as pop values are strings, we parsed them to Float to better control the number of decimal places
              var pop1950_float = parseFloat(params.data.pop1950);
              var pop2020_float = parseFloat(params.data.pop2020);
              var pop2035_float = parseFloat(params.data.pop2035);

               return (
                `${params.name}<br />
                                  Population 1950 :  ` +
                pop1950_float.toFixed(2) +
                ` millions <br />
                                  Population 2020 :  ` +
                pop2020_float.toFixed(2) +
                ` millions <br />
                                  Population 2035 :  ` +
                pop2035_float.toFixed(2) +
                ` millions`

              );


            }
          },
          animationDuration: 2000,
          animationEasing: "elasticOut" //https://echarts.apache.org/examples/en/editor.html?c=line-easing
        }
      ]
    };

    // All the above is applied to the chart
    myChartEchart.setOption(option);
  }
);
```

To apply the various options to the chart we use the function `setOption`. The result is an animated and interactive bar chart that can be embedded in our website.

>[!NOTE]
> a CodePen of this example is available [HERE](https://codepen.io/vsigno/pen/gOLgOEK)

![First Echarts](https://github.com/vsigno/00MappingCharting/blob/main/assets/img/deckgl_echart_00.gif)