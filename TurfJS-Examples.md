TurfJS is a JavaScript library that performs GIS (geographic information systems) functions in the web browser. Normally GIS functions are performed on a server in the cloud, or on a desktop computer (the pre-calculating method). 

TurfJS can do all of that on the website visitor's own computer!

# Count the Divvy Stations!

It assumes jQuery, Leaflet, Leaflet-Draw and Turf are installed via bower. It assumes divvy_stations.geojson is in the root, and all it does is pop an alert window saying 
how many stations are within the polygon.

Overall it wasn't bad, though we might have to get adept at datatype conversions.

    <link rel="stylesheet" href="http://cdn.leafletjs.com/leaflet-0.7.3/leaflet.css" />
    <link rel="stylesheet" href="bower_components/leaflet-draw/dist/leaflet.draw.css" />
    <script src="http://cdn.leafletjs.com/leaflet-0.7.3/leaflet.js"></script>
    <script src="bower_components/turf/turf.js"></script>
    <script src="bower_components/jquery/dist/jquery.min.js"></script>
    <script src="bower_components/leaflet-draw/dist/leaflet.draw.js"></script>
    <style>
        #map { height: 600px; }
    </style>

    <div id="map"></div>

    <script type="text/javascript">
    /* jshint undef: true, unused: false */
    /* global L,Q,$,$$,console,turf */

    'use strict';
    var map = L.map('map').setView([41.895924, -87.654921], 16);

    var drawOptions = {
        draw: {
            circle: false,
            polyline: false,
            marker: false
        }
    };

    var drawControl = new L.Control.Draw(drawOptions);

    L.tileLayer('https://{s}.tiles.mapbox.com/v3/foursquare.m3elv7vi/{z}/{x}/{y}.png', {
    attribution: '&copy; <a href="http://osm.org/copyright">OpenStreetMap</a> contributors',
    detectRetina:true,
    maxZoom: 20,
    maxNativeZoom: 19
    }).addTo(map);

    map.addControl(drawControl);

    var divvyStations = null;

    $.getJSON('divvy_stations.geojson', function(data) {
        divvyStations = data;
        L.geoJson(data).addTo(map);
    });

    map.on('draw:created', function(e) {
       var counted = turf.count(turf.featurecollection([e.layer.toGeoJSON()]), divvyStations, 'count');
       L.geoJson(counted.features).addTo(map);
       alert("There are " + counted.features[0].properties.count + " Divvy stations in this polygon!");
    });

    </script>

This example could also be used to count population in an area. 