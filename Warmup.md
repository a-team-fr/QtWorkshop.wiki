# Warmup #
![4](https://user-images.githubusercontent.com/9682519/53922637-6e74a400-4075-11e9-96d6-1f6ea7056f20.png)

| :sweat_smile: (difficulty)|  :hourglass:   (time-Box) | :link: (related to) | 
| :------------------------:|:-------------------------:|:--------------------|
| :one: / :five:            | 15 - 45 mn                |QtQuick             

For every steps, reproduce the image

Notions covered :
* use basic QML items
* position and size items
* use model-view-delegate


## Step 1 : 
#### Create rectangle as in the image below ####

<img width="30%" src="https://user-images.githubusercontent.com/9682519/53922634-6e74a400-4075-11e9-996d-4c2e324af56b.png">

1. center the rectangle
 
#### optional ####
1. fill the rectangle with a gradient

## Step 2 :
#### Reproduce the picture ####

<img width="30%" src="https://user-images.githubusercontent.com/9682519/53922635-6e74a400-4075-11e9-8c2e-8e93846be0ad.png">

 1. using binding on x,y properties
 2. using anchors
 3. using a positionner
  
## Step 3 :
#### Reproduce the picture ####

<img width="30%" src="https://user-images.githubusercontent.com/9682519/53922636-6e74a400-4075-11e9-9d1d-f9bb825c0e3b.png">

## Step 4 :
#### Reproduce the picture ####

<img width="30%" src="https://user-images.githubusercontent.com/9682519/53922637-6e74a400-4075-11e9-96d6-1f6ea7056f20.png">

 1. using a layout
 1. using a grid and a repeater 
 1. using a view

## :baby: Newbies area ##
<details>
<summary>Warning : Spoilers !!!</summary>


| QML types |  Module    | Description  | useful properties |
| :--------: | :--------: | :------------- | :--- |
| QtObject | QtQuick | most basic | id  |
| Item | QtQuick | basic visual element | x, y, z, width, height, anchors, visible, opacity,  rotation...  |
| Rectangle | QtQuick | an Item that can be seen... | color, border, radius...|
| Row, Column| QtQuick | to position children in row or column | spacing |
| RowLayout, ColumLayout|QtQuick.Layout | to position and dimension children in row or column | 
| MouseArea| QtQuick | provide mouse interaction |  onClicked


#### :information_source: useful information and hints
 * drawing order follows document
 * x, y are relative to parent
 * children are not limited to parent bounding rectangle (unless parent has clip activated)
 * several ways for placing item : 
   * static value for x, y...
   * bindings on x, y properties
   * anchors binding
   * positionner
   * layout


#### :warning: cautions and warnings 
 *

</details>
