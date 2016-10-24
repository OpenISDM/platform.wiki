Official Architecture Tutorial
https://wiki.ushahidi.com/display/WIKI/Code+Organisation

1. Controller
1. Services
1. App

For example
* Index page

Front: maps/post-view-map-directive , endpoints -> Backend: GeoJSONCollection
* Detail

Front: maps/post-detail-controller , endpoints -> Backend: GeoJSON

# platform (Backend)
* Write in php. Based on Kohana and Clean Architecture.
* bundle.js is a auto-generate file (gulp compile whole script as a bundle)
* /migrations to describe and implement database ordered by time

`bin/update` to update database after every pull and merge

# platform-client (Front-end)
* Write in javascript and angularJS.
* /app : controller
* /server/www/ : front-end html (created by gulp)

# HOW TO
* connect to database directly

* add language localiztion