# Een kaart met ArcGIS JavaScript API

We hebben een web kaart gemaakt met Leaflet. Maar hetzelfde kunnen we ook doen met de [ArcGIS JavaScript API](https://developers.arcgis.com/javascript/). 

We beginnen met een een nieuwe folder.

:arrow_forward: Maak een nieuwe folder aan om je ArcMap kaart in te maken. Dit moet een ander folder zijn als waar je Leaflet kaart staat. 

## De basis

:arrow_forward: Open je teksteditor 

:arrow_forward: Maak een leeg document aan om je HTML pagina van te maken. Kopieer deze code in je document:

``` html
<!doctype html>
  <html>
     <head>
      <meta charset="utf-8">
        <title>basis HTML</title>  
      </head>
     <body>
         <H1>voorbeeld</H1>
     </body>
  </html>
```
:arrow_forward: Sla het bestand op in `jouwWerkFolder` en noem het `index.html`.

:arrow_forward: Plaats een `<div>` in de `<body>`.

``` html
<div id="map"></div>
```

:arrow_forward: Maak een new bestand aan en sla het op als `main.css` in `jouwWerkFolder`.

:arrow_forward: Geef de groote van de kaart aan in de CSS:

``` css
#map { 
  height: 500px; 
  width:100%;
} 
```

Ga terug naar je index.html bestand en zet de volgende link naar je CSS bestand in de `<head>`.

``` html
<link rel="stylesheet" href="main.css"/>
```

Nu kunnen we de ArcGIS JavaScript library gaan toevoegen! 

### ArcGIS JavaScript

:arrow_forward: Ga naar https://developers.arcgis.com/javascript/  en kopieer de meest recente library in je html 

``` html
// Reference the JavaScript API from our CDN and you are ready to get started:
<link rel="stylesheet" href="https://js.arcgis.com/4.10/esri/css/main.css">
<script src="https://js.arcgis.com/4.10/"></script>
```

:arrow_forward: Plak de css in de `<head>` van je HTML bestand.

:arrow_forward: Plak de js bibliotheek in de `<body>`. 

Nu hebben we dit:

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <title>ArcMap JavaScript API example</title>
    <link rel="stylesheet" href="https://js.arcgis.com/4.9/esri/css/main.css">
    <link rel="stylesheet" type="text/css" media="screen" href="main.css" />
</head>
<body>
    <div id="map"></div>
    <script src="https://js.arcgis.com/4.9/"></script>
</body>
```

### De kaart

ArcGIS heeft een net iets andere manier om de kaart te maken dan Leaflet. Ondanks dat het net wat anders wordt opgeschreven komt het op hetzelfde neer:

```js
<script>
require([
        "esri/Map",
        "esri/views/MapView"
    ], function (Map, MapView) {
        // Code to create the map and view will go here

        // INIT MAP
        var map = new Map({
            basemap: "dark-gray"
        });

        // CREATE the 2D Mapview
        var view = new MapView({
            container: "map",  // Reference to the DOM node that will contain the view
            map: map               // References the map object created in step 3
        });
        view.center = [4.306, 52.07]  // Sets the center point of the view at a specified lon/lat
        view.zoom = 10;
    });
</script>
```

:arrow_forward: Voeg dit script toe aan je html bestand. 

:information_source: de basemap wordt door ERSI aangeboden. 

:arrow_forward: Open de index.html bestand in je browser en zie of de kaart werkt! 



> ###  :bangbang: zie je geen kaart? 
> Open de debugger 
>
> * Klik met de rechter muisknop in het scherm van de browser en kies : `Inspect Element`
> * Je kan ook F12 drukken. 
> 
> De debugger laat de inhoud van de web pagina zien. Maar ook logs en errors! 
> Ga naar het tab blad, `Web Console` om te zien of er een error is die je een handig kan zijn om je web site de debuggen. 
> 
> Krijg je:
> 
> `ReferenceError: L is not defined`
> 
> Herstructureer je bestand! Zet de `leaflet.js script` boven je eigen script!

## Aanpassen

