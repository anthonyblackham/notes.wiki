Idea to create an indoor map that shows multiple floors and a history of photos from historic listing.

Requirements:

 - Create arbitrary projection (eg scaled correctly but not linked to a geographic projection)
 - Show past photos (maybe in side panel as you click or hover on a room)
 - Have a floor selector (could show side by side as well and eliminate this requirement)

Frameworks and tools:

Leaflet is an obvious choice

To handle the arbitrary projection requirement:

[https://leafletjs.com/examples/crs-simple/crs-simple.html](https://leafletjs.com/examples/crs-simple/crs-simple.html)

Integrating a floor selector:

Esri example: [http://esri.github.io/esri-leaflet/examples/indoors.html](http://esri.github.io/esri-leaflet/examples/indoors.html)

Leaflete Plugin: [https://github.com/cbaines/leaflet-indoor](https://github.com/cbaines/leaflet-indoor)

Photo Gallery:

this isn't exactly what I'm thinking but could be potentially adapted: [https://jarednielsen.com/make-interactive-story-map-leaflet-non-geographical-images/](https://jarednielsen.com/make-interactive-story-map-leaflet-non-geographical-images/)

One option that could be potentially adapted is 