## Setup
```javascript
// install dependencies
npm install
// watch and build app
gulp watchify:app
// watch and build render app
gulp watchify:render
// production build the app
gulp build

```

## Generate options file
The project also contains a small nodejs script that merges the [customise](src/js/config/customise.json) with the definitions from the highcharts attributes [dump](src/js/config/dump.json) file.

To run the generator:
```javascript
// install dependencies
npm install
// run generator
npm run genOptions
```