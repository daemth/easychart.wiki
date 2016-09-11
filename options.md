You can pass on a options object to the easychart intialiser. The initialiser is best wrapped in a DOMContentLoaded wrapper.

```javascript
document.addEventListener("DOMContentLoaded", function () {
    var options = {};
    new ec(options);
})
```
### options.element
```javascript
var containerNode = document.getElementById('container');
new ec({
    element: containerNode
});
```
### options.templatesTab
Toggle on and off the templates tab [default:true]
```javascript
new ec({
    templatesTab: true
});
```
### options.dataTab
Toggle on and off the data tab [default:true]
```javascript
new ec({
    dataTab: true
});
```
### options.customiseTab
Toggle on and off the customise tab [default:true]
```javascript
new ec({
    customiseTab: true
});
```
### options.debuggerTab
Toggle on and off the debugger tab [default:false]
```javascript
new ec({
    debuggerTab: true
});
```
### options.data
Pass an array with data.
```javascript
var data = [
    [0,1,3],
    [1,5,7]
]
new ec({
    data: data
});
```
### options.dataCSV
Pass a csv string with data.
```javascript
var csvString = '1,2,3'
new ec({
    dataCSV: csvString
});
```
### options.dataUrl
Pass an url to a csv file with data
```javascript
new ec({
    dataUrl:'//dummyurl.com/dummy.csv'
});
```
### options.options
Pass an options object with the customisable attributes for the customise page

```javascript
var opts:[
    {
        "id": "chart",
        "panelTitle": "Chart settings",
        "panes": [
            {
                "title": "Chart type and interaction",
                "options": [
                    {
                        "name": "chart--type",
                        "fullname": "chart.type",
                        "title": "type",
                        "parent": "chart",
                        "isParent": false,
                        "returnType": "String",
                        "defaults": "line",
                        "values": "[\"line\", \"spline\", \"column\", \"bar\", \"area\", \"areaspline\", \"pie\", \"arearange\", \"areasplinerange\", \"boxplot\", \"bubble\", \"columnrange\", \"errorbar\", \"funnel\", \"gauge\", \"heatmap\", \"polygon\", \"pyramid\", \"scatter\", \"solidgauge\", \"treemap\", \"waterfall\"]",
                        "since": "2.1.0",
                        "description": "The default series type for the chart. Can be any of the chart types listed under <a href=\"#plotOptions\">plotOptions</a>.",
                        "demo": "<a href=\"http://jsfiddle.net/gh/get/jquery/1.7.2/highslide-software/highcharts.com/tree/master/samples/highcharts/chart/type-bar/\" target=\"_blank\">Bar</a>",
                        "deprecated": false
                    }
                ]
            }
        ]
    }
];

new ec({
    options: opts
});
```
example [options](src/js/config/options.json)
disclaimer this file is generated -> [link](#generate-options-file)
### options.optionsUrl
Pass an url to a options json file
```javascript
new ec({
    optionsUrl: 'examplepathto/options.json'
});
```
### options.templates
Pass a array with preconfigured templates for the template page.
```javascript
var templatesArray = [
    {
        "id": "line",
        "type": "Line charts",
        "icon": "line",
        "templates": [
            {
                "id": "basic",
                "icon": "line_basic",
                "title": "Line chart",
                "desc": "Requires one column for X values or categories, subsequently one column for each series' Y values.",
                "definition": {
                    "chart": {
                        "type": "line"
                    },
                    "xAxis": [{
                        "type": "category"
                    }]
                }
            }
        ]
    }
];

new ec({
    templates:templatesObject
});
```
example [templates](src/js/config/templates.js)
### options.config
Load a existing config object
```javascript
new ec({
    data:[['move', 'excersise', 'stand'], [80,65,50]],
    config:{
           "chart": {
               "type": "column",
               "inverted": true,
               "animation": false
           },
           "xAxis": [
               {
                   "type": "category"
               }
           ],
           "plotOptions": {
               "series": {
                   "dataLabels": {
                       "enabled": true
                   }
               }
           }
    }
});
```
### options.presets
Load presets options, a preset has the same structure as options but cannot be overwritten by the user or other config. Is a tool for setting site wide config. e.g. colors
```javascript
new ec({
    presets:{
       "colors": [
            "#ECFF7C",
            "#000000",
            "#FF0000"
        ]
    }
});
```
### options.showLogo
Toggle on and off the logo [default:true]
```javascript
new ec({
    showLogo: false
});
```