# Meerdere WMS lagen toevoegen

Om een WMS laag aan te roepen moeten we de `esri/layers/WMSLayer` library aanroepen. We gaan meteen meerdere lagen toegen met een mooi lijstjes paneel en de WMS legenda. 

In Leaflet zit deze optie niet direct. Maar de ArcGIS JavaScript library heeft dit wel. Deze library werkt dus ook beter met de Ersi server en minder goed met de OGC standaarden. 


```js
require([
    "esri/Map",
    "esri/views/MapView",
    "esri/layers/WMSLayer",
    "esri/widgets/LayerList",
    "esri/widgets/Legend"
], function (Map, MapView, WMSLayer, LayerList, Legend) {
    // All mapping stuf here
})
```

:arrow_forward: Voeg de extra libraries toe

We kunnen een WMS toevoegen met meerdere lagen:

```js
var cultuurPZH = new WMSLayer({
    title: "Cultuurhistorie Beeldbepalend Erfgoed",
    url: "https://geoservices.zuid-holland.nl/arcgis/services/Cultuur/Cultuurhistorie_Beeldbepalend_Erfgoed/MapServer/WmsServer?",
    sublayers: [
        {
            title: "Historische orientatiepunten.",
            name: "Historische orientatiepunten.",
            featureInfoUrl: "http://geo.zuid-holland.nl/data/chs/tekst/BBE/Beeldbepalend%20Erfgoed%20obve.html",
            legendUrl: "https://geoservices.zuid-holland.nl/arcgis/services/Cultuur/Cultuurhistorie_Beeldbepalend_Erfgoed/MapServer/WmsServer?request=GetLegendGraphic%26version=1.3.0%26format=image/png%26layer=Historische orientatiepunten." // url to the legend
        },
        {
            title: "Sociale woningbouw onder architectuur.",
            name: "Sociale woningbouw onder architectuur.",
            legendUrl: "https://geoservices.zuid-holland.nl/arcgis/services/Cultuur/Cultuurhistorie_Beeldbepalend_Erfgoed/MapServer/WmsServer?request=GetLegendGraphic%26version=1.3.0%26format=image/png%26layer=Sociale woningbouw onder architectuur.", // url to the legend
            visible: true

        }
    ]
});
```

Zie of je meerdere lagen uit de WMS van de Cultuurhistorie kan toevoegen.

```
map.layers.add(cultuurPZH);
```

### Layer widget 

```js
// LAYER LIST WIDGET
var layerlist = new LayerList({
    view: view
});
// Adds widget below other elements in the top left corner of thge view
view.ui.add(layerlist, {
    position: "top-left"
});
```


### Legend widget

```js
// LEGEND WIDGET
var legend = new Legend({
    view: view,
    layerInfos: [{
        layer: cultuurPZH,
        title: "Legend"
    }]
});
// Adds widget below other elements bottom right corner of the view
view.ui.add(legend, "bottom-right");
```