### App
App build is used when configuring a chart and is best used in a backend/logged in usecase, since it quite large and has loose dependencies like highlightjs and handsontables.

### Render
Render build is used for converting raw data and configuration to a Highcharts graph, this build is best used for displaying graphs built by easychart.
The render build only has a limited set of options and API-calls.

options:
*   data
*   dataUrl
*   config
*   presets
*   element

API:
* setData
* setDataUrl
* setConfig
* setPresets
