> Some branch might be behind the latest official branch too much, but the modified parts of the branch might give you some ideas. 

## tser-ies
This branch is for TSER project of IES. This follows the latest official **develop** branch and includes branch **feature/vms-authentication** and subtle modification. Also, this branch is running on IIS server which is needed to maintain.

* Front-end url: http://ies-tser.iis.sinica.edu.tw/views/map

* Back-end url: http://ies-tser-backend.iis.sinica.edu.tw

## feature/vms-authentication
This is the **essential** branch to implement VMS account authentication (Login with VMS Email and password) by replacing the original Ushahidi authentication module. 

## feature/realtime-display
I use a 3-party php library to implement realtime-display markers after users uploaded a new record. The principle is to run another server (open socket on different port) to listen the user uploading event and inform to whole client UI to update markers.

## feature/region
In this branch, I tried to build a new page and element in ushahidi and implement the feature of manually drawing the region. You can understand how to add new page into ushahidi. Also, understand how to use built-in leaflet drawing feature in this branch. 

## feature/route
You can find how to draw routes on leaflet map with geojson format in this branch

## feature/custom-marker
The simple practice to change the marker's style and content. However, the latest version modified this part. You can use this branch to find which files are relative to markers.

## feature/display-collections
Can show process name in markers' popup windows. This branch is extended from branch feature/custom-marker. And **it's the branch I try to contribute to ushahidi.**
