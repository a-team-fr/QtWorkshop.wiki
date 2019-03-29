# Map # 
<img width="100%" src="https://user-images.githubusercontent.com/9682519/53829928-91be2700-3f81-11e9-86f4-ec95f4aff762.png" alt="topicmap">

| :sweat_smile: (difficulty)|  :hourglass:   (time-Box) | :link: (related to) | 
| :------------------------:|:-------------------------:|:--------------------|
| 3️⃣ / 5️⃣             | 60 - 90 mn                |Location, Positioning             

Get to know all about maps in QML : 
* control the map : type, center position, zoom
* add all type of marker elements to the map 
* query the map services about specific element
* ..


## :heavy_check_mark: primary objectives ##
#### :suspect: Piece of cake
* [x] Select a location services provider
* [x] Add a map

#### :rage1: Easy
* [x] Set the map to the device current position
* [x] control the map properties : tilt, rotation, zoom level
* [x] change the map type
* [x] position a filled cercle at a given location : try to set a fixed "world" size (i.e 100m) or a fixed screen size.

#### :rage3: Normal
* [x] when clicking on the map, an image item should be set related to the position corresponding to the mouse clik (for instance 250m to the east)
* [x] Dynamical creation of marker (as a rectangle, an image or anything else you want) : each time one click on the map a marker is created, when clicking on an existing marker it gets deleted

## :moneybag: useful ressources ##
* [Unesco "world heritage" web service](http://whc.unesco.org/en/list/georss/)


## :baby: Newbies area ##
<details>
<summary>Warning : Spoilers !!!</summary>


| QML types |  Module    | Useful for...  |
| :--------: | :--------: | :------------- |
| Plugin | Location | service provider : "osm", "here","esri"... |
| Map| Location | Display a map using a given __plugin__ | 
| PositionSource| Positioning | give your __position__ | 
| MapCircle| Location | A circle marker to position on your map|
| MapQuickItem| Location | A map container to position any item on your map|
| MapItemView| Location | A view to position items on your map|
| GeocodeModel| Location | will give you the coordinate of an address|
| PlaceSearchModel| Location | A geo queryable model providing items matching your __searchTerm__ in the given __searchArea__|
| RouteQuery RouteModel| Location | create a navigation query|

#### :information_source: useful information and hints
 * use QtPositioning.coordinate to create a coordinate object from a given position
 * use atDistanceAndAzimuth to create a coordinate relative to another
* use _supportedMapTypes_ property to get the list of map type supported and _activeMapType_ to select : `activeMapType = supportedMapTypes[0] `
* XmlListModel is very handy to display the content of a georss.
```qml
    XmlListModel {
        namespaceDeclarations: "declare namespace geo='http://www.w3.org/2003/01/geo/wgs84_pos#';"
        source: "http://whc.unesco.org/en/list/georss/"
        query: "/rss/channel/item"
        XmlRole { name: "title"; query: "title/string()" }
        XmlRole { name: "description"; query: "description/string()" }
        XmlRole { name: "lat"; query: "geo:lat/string()" }
        XmlRole { name: "long"; query: "geo:long/string()" }
    }
```

#### :warning: cautions and warnings 
 * check services provider limitations about free plan / features

</details>

## secondary objectives (only for the braves :trophy: ) ##
#### :rage4: very difficult 
* [x] place a picture for every restaurants around us within 2km
* [x] Geocode/reverse geocode each time a marker is clicked, display its address and position

#### :goberserk: Nightmare 
* [x] display the navigation from your current position to a selected POI

#### :godmode: God mode
* [x] Show the unesco world heritage on a map, for every entry display the picture and the description