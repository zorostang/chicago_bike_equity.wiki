TurfJS is a JavaScript library that performs GIS (geographic information systems) functions in the web browser. Normally GIS functions are performed on a server in the cloud, or on a desktop computer (the pre-calculating method). 

TurfJS can do all of that on the website visitor's own computer!

# Count the Divvy Stations!

It assumes jQuery, Leaflet, Leaflet-Draw and Turf are installed via bower. It assumes divvy_stations.geojson is in the root, and all it does is pop an alert window saying 
how many stations are within the polygon.

Overall it wasn't bad, though we might have to get adept at datatype conversions.

* https://gist.github.com/rguico/bf500121755f4f9c181a

This example could also be used to count population in an area. 