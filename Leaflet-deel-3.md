In [[Leaflet deel 3]] gaan we WMS en WFS services van de GIS afdeling toevoegen. 

De tegel basemaps die we hiervoor hebben toegevoegd zijn een efficiënt manier om raster achtergrond kaarten te maken. Een andere manier is om de client een bounding box te laten verzenden en deze te laten genereren op de server en als kant en klaar plaatje terug te sturen. Dit noemen we een [WMS](https://nl.wikipedia.org/wiki/Web_Map_Service) (Web Map Service). Elke keer als de kaart verschoven word (zoomen of pannen) dan word er een nieuw plaatje opgevraagd en versuurd. Dit is altijd een trade off tussen render snelheid, server opslag ruimte en andere prestatie factoren van je applicatie, server en client.

Open Geospatial Consortium (OGC) 

Bij PDOK en het CBS hebben verschillende WMS en WFS services beschikbaar. 

Overzicht beschikbare data van Provincie Zuid-Holland;

https://geoservices.zuid-holland.nl/arcgis/rest/services/

CBS wijken en buurten op PDOK 

https://www.pdok.nl/introductie?articleid=1953085

Maar ook veel data is te vinden op het [nationaalgeoregister.nl](http://nationaalgeoregister.nl/geonetwork/srv/dut/catalog.search#/home)


### Een WMS laag toevoegen

:arrow_forward: Voeg een WMS laag toe aan je kaart. Zet de volgende code tussen de `<script>` tags, onder de `map`. 

````javascript
var cbs_cars = L.tileLayer.wms('http://geodata.nationaalgeoregister.nl/wijkenbuurten2014/wms', {
    layers: 'cbs_buurten_2014',
    styles: 'wijkenbuurten_thema_buurten_gemeentewijkbuurt_gemiddeld_aantal_autos_per_huishouden',
    format: 'image/png',
    attribution: '<a href="http://www.cbs.nl/">Centraal Bureau voor de Statistiek</a>',
}).addTo(map);
````

Er is ook een plug-in die het renderen van WMS sneller maakt. 


```html
<script src="https://cdn.rawgit.com/heigeo/leaflet.wms/gh-pages/dist/leaflet.wms.js"></script>
```

2. Then to add a new layer we do the following:

```javascript
var cbs_cars = L.WMS.overlay('http://geodata.nationaalgeoregister.nl/wijkenbuurten2014/wms', {
  'layers': 'cbs_buurten_2014',
  'styles': 'wijkenbuurten_thema_buurten_gemeentewijkbuurt_gemiddeld_aantal_autos_per_huishouden',
  'srs': 'EPSG:28992',
  'format': 'image/png',
  'transparant': true,
  'continousworld': true
}).addTo(map);
```

:arrow_forward: Ververs je browser en zie of de laag is toegevoegd. 


De WMS protocol, vraag elke keer een plaatje op die speciaal gerenderd word voor jou. De server intrepeteert de data voor jouw gebied en past de cartografische stijl toe voordat het plaatje wordt toegestuurd.

Een WMS kent 3 verschillende requests:

1. GetCapabilities
2. GetMap
3. GetFeatureInfo

Met een `GetCapabilites` request kan je alle eigen schappen van de Web Map Service bekijken. Welke data lagen er zijn, welke coordinaat systemen er worden onderstuend etc. 

De `getMap` hebben we hierboven al gebruikt. Hiermee vraag je de plaatjes op van de kaart binnen de opgegeven bounding box. Leaflet zorgt ervoor dat er elke keer de juiste request worden opgestuurd met de benodigde bounding box.

Een png plaatje wat je terug krijgt bevat natuurlijk helemaal geen informatie meer over de objecten op de kaart. Het zijn gewoon gekleurde pixels geworden. Wil je toch een klik actie toevoegen aan de kaart met informatie over het object, dan zul je een `getFeatureInfo` request moeten versturen. Dan vraag je de informatie op van een gegeven locatie. 


### getFeatureInfo

```js
// -- Display information on click --

// Add an event handler for the map "click" event
map.on('click', function(e) {

    // Build the URL for a GetFeatureInfo
    var url = getFeatureInfoUrl(
                    map,
                    districtLayer,
                    e.latlng,
                    {
                        'info_format': 'application/json',
                        'propertyName': 'NAME,AREA_CODE,DESCRIPTIO'
                    }
                );

    // Send the request and create a popup showing the response
    reqwest({
        url: url,
        type: 'json',
    }).then(function (data) {
        var feature = data.features[0];
        L.popup()
        .setLatLng(e.latlng)
        .setContent(L.Util.template("<h2>{NAME}</h2><p>{DESCRIPTIO}</p>", feature.properties))
        .openOn(map);
    });

});

/**
 * Return the WMS GetFeatureInfo URL for the passed map, layer and coordinate.
 * Specific parameters can be passed as params which will override the
 * calculated parameters of the same name.
 */
function getFeatureInfoUrl(map, layer, latlng, params) {

    var point = map.latLngToContainerPoint(latlng, map.getZoom()),
        size = map.getSize(),
        bounds = map.getBounds(),
        sw = bounds.getSouthWest(),
        ne = bounds.getNorthEast(),
        sw = crs.projection._proj.forward([sw.lng, sw.lat]),
        ne = crs.projection._proj.forward([ne.lng, ne.lat]);

    var defaultParams = {
        request: 'GetFeatureInfo',
        service: 'WMS',
        srs: layer._crs.code,
        styles: '',
        version: layer._wmsVersion,
        format: layer.options.format,
        bbox: [sw.join(','), ne.join(',')].join(','),
        height: size.y,
        width: size.x,
        layers: layer.options.layers,
        query_layers: layer.options.layers,
        info_format: 'text/html'
    };

    params = L.Util.extend(defaultParams, params || {});

    params[params.version === '1.3.0' ? 'i' : 'x'] = point.x;
    params[params.version === '1.3.0' ? 'j' : 'y'] = point.y;

    return layer._url + L.Util.getParamString(params, layer._url, true);

}
```

### WFS

tot nu toe hebben we alleen platte plaatjes opgevraagd. Een andere manier of geografishce data op te vragen en ook daadwerkelijk de geografische objecten te krijgen is de [WFS](https://en.wikipedia.org/wiki/Web_Feature_Service) protocol.(Web Feature Service). Het stataard response van een WFS request is een GML formaat, een Geografisch XML formaat. Er is ook de optie om een request te laten reageren met een GeoJSON formaa. Een data formaat wat Leaflet goed begrijpt. 

Het voordeel hiervan is dat we de stijl van de geografische objecten zelf kunnen aanpassen in de kaart applicatie! 

First, add a GeoJSON layer to your map and define custom functions to add cartographic styles and map interaction:

````javascript
var geojson = L.geoJson(null,
    {
        style: getStyle
        onEachFeature: onEachFeature
    }
).addTo(map);
````

Then, you set up the WFS endpoint for the neighbourhood map of 2014 from CBS:

````javascript
var url = 'https://geodata.nationaalgeoregister.nl/wijkenbuurten2014/ows?';
````

Leaflet expects objects as GeoJSON. Its coordinates have to be in WGS-84 (EPSG:4326), so make sure to state the projection explicitly. Otherwise you'll end up with coordinates in the Amersfoort New projection:

````javascript
var params = 'service=WFS&version=2.0.0&request=GetFeature&outputFormat=application/json&srsName=EPSG:4326&';
````

Then we set the name of the layer that contains the neighbourhoods and specify the attributes we would like to use for our map and we filter out just the neighbourhoods of Amsterdam:

````javascript
params += 'typeName=wijkenbuurten2014:cbs_buurten_2014&';
params += 'propertyName=gemeentecode,personenautos_per_huishouden,geom&';
params += 'cql_filter=gemeentenaam \= \'Amsterdam\'';
````

We have defined a custom function to specify the cartographic style. We set up some basic look and feel first and vary the colour of each neighbourhood depending on the number of cars per household:

````javascript
function getStyle(features) {
    var rate = features.properties.personenautos_per_huishouden;
    return {
            color: '#fff',
            fillColor: getColour(rate),
            weight: 0.8,
            opacity: 1,
            fillOpacity: 0.9
        }
}
````

Need some colour inspiration? Check out [ColorBrewer](http://colorbrewer2.org/). Fortunately, the various colour ranges have been incorporated into [Chroma.js](), a tiny JavaScript library for dealing with colours!

````html
<script src="https://cdnjs.cloudflare.com/ajax/libs/chroma-js/1.1.1/chroma.min.js"></script>
````

Let's set the colours using the [YlOrBr](http://colorbrewer2.org/?type=sequential&scheme=YlOrBr&n=8) colour range:

````javascript
function getColour(d) {
    var colour,
    colorScale = chroma
        .scale('YlOrBr')
        .domain([0,1.5]);
    if (d < 0) {
        colour = '#eee'
    } else {
        colour = colorScale(d).hex()
    }
    return colour;
}
````

See the source code of the demo to find out how the cartographic style changes based on mouse interaction!





### Een groot WMS plaatje


 Als heel veel mensen de online kaart gebruiken dan moet de server hetzelfde plaatje keer op keer genereren. Om de last van de server te verlagen kun je de WMS dwingen om een groot plaatje te sturen in plaats van heel veel kleine. 

Leaflet vraag namelijk heel veel kleine plaatjes op, gelukkig is hier ook een plug-in voor. 

[Leaflet WMS](https://github.com/heigeo/leaflet.wms) zorgt ervoor dat de WMS wordt opgevraagd volgens het WMS protocol, maar wel als groter plaatje. 

:arrow_forward: Voeg de plug-in toe aan de html `<head>`

````html
<script src="https://cdn.rawgit.com/heigeo/leaflet.wms/gh-pages/leaflet.wms.js"></script>
````

For this step, we'll add a map of the number of cars per household for each neighbourhood again, but use one large image instead:

````javascript
var cbs_cars = L.WMS.overlay('http://geodata.nationaalgeoregister.nl/wijkenbuurten2014/wms', {
    'layers': 'cbs_buurten_2014',
    'styles': 'wijkenbuurten_thema_buurten_gemeentewijkbuurt_gemiddeld_aantal_autos_per_huishouden',
    'format': 'image/png',
}).addTo(map);
````

Check which application appears to be more responsive: multiple small map images or one large map image?

