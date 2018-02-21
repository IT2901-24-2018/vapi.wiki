## A dive into the possibilities in Leaflet

### What is Leaflet
* Leading open-source library for interactive map applications
* Has all the mapping features most developers ever need. [List of features](http://leafletjs.com/index.html#features)
* Includes a lot of [plugins](http://leafletjs.com/plugins.html)
* Can use most tile layers for map, our tile layer linked below:

`http://m{s}.nvdbcache.geodataonline.no/arcgis/rest/services/Trafikkportalen/GeocacheTrafikkJPG/MapServer/tile/{z}/{y}/{x}`

This layer should provide a map that looks like [this](https://www.vegvesen.no/vegkart/vegkart/)

Use a projection from **proj4leaflet** to match our GPS-coordinates, here's a [guide](https://kartena.github.io/Proj4Leaflet/) for proj4leaflet