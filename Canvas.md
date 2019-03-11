# Canvas # 
<img width="752" alt="Capture d’écran 2019-03-11 à 01 29 14" src="https://user-images.githubusercontent.com/9682519/54093929-23bc9a00-439d-11e9-94d8-b83a7e53a657.png">

| :sweat_smile: (difficulty)|  :hourglass:   (time-Box) | :link: (related to) | 
| :------------------------:|:-------------------------:|:--------------------|
| :three: / :five:            | 60 - 90 mn                |Multimedia             

unleash your creative skills with the canvas : 
* use primitive
* save

## :heavy_check_mark: primary objectives ##
#### :suspect: Piece of cake
* [x] Play a sound when pressing on colored rectangle
* [x] repeat with a numbered of rectangle of different shades and colors

#### :rage1: Easy
* [x] Have a way to repeat sounds 

#### :rage3: Normal
* [x] Trigger sounds (and pressing animation) from keys

  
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
* [x] record and replay the sound sequence
* [x] create a nice animation when pressed with particles emitter

#### :goberserk: Nightmare 
* [x] replay should be time accurate
* [x] save the result on disk

#### :godmode: God mode
* [x] create a "memory game"  : a random sequence is played first, then you need to repeat the right sequence without error