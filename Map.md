# Map # 
<img width="100%" src="https://user-images.githubusercontent.com/9682519/53829928-91be2700-3f81-11e9-86f4-ec95f4aff762.png" alt="topicmap">

| :sweat_smile: (difficulty)|  :hourglass:   (time-Box) | :link: (related to) | 
| :------------------------:|:-------------------------:|:--------------------|
| :one: / :five:            | 60 - 90 mn                |Location, Location             

## :heavy_check_mark: primary objectives ##
#### :suspect: Peace of cake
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
* more than 40 sounds in /res/wav


## :baby: Newbies area ##
<details>
<summary>Warning : Spoilers !!!</summary>


| QML types |  Module    | Useful for...  |
| :--------: | :--------: | :------------- |
| MouseArea | QtQuick | make your own control |
| Button| QtQuick.Controls 2 | self explanatory | 
| SoundEffect| QtMultimedia | play a sound | 


#### :information_source: useful information and hints
 * you can use `Qt.darker()` or `Qt.lighter()` to define shades of a given color
 * if you use QuickControls the background property of a control let you define how your control looks like

#### :warning: cautions and warnings 
 N/A

</details>

## secondary objectives (only for the braves :trophy: ) ##
#### :rage4: very difficult 
* [x] create markers from a json content (one can be find in the useful ressources)
* [x] place a picture for every restaurants around us within 2km
* [x] Geocode/reverse geocode each time a marker is clicked, display its address and position

#### :goberserk: Nightmare 
* [x] display the navigation from your current position to a selected POI

#### :godmode: God mode
* [x] write your own plugin