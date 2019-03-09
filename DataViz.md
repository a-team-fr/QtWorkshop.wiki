# DataViz # 
![capture d ecran 2019-03-09 a 13 12 42](https://user-images.githubusercontent.com/9682519/54071479-27510380-426d-11e9-9510-015179484918.png)

| :sweat_smile: (difficulty)|  :hourglass:   (time-Box) | :link: (related to) | 
| :------------------------:|:-------------------------:|:--------------------|
| :two: / :five:            | 15 - 30 mn                |DataViz             

See how easy it is to show a basic Digital Terrain Model with DataViz

## :heavy_check_mark: primary objectives ##

* [x] Use a Surface3D to display a elevation from an heightMap (or from another model if you prefer)
* [x] use a texture
* [x] modify the theme (will you be able to deactivate all the labels ?)
* [x] control the camera position
* [x] explore other area of the API (scatter, bar graph)
  
## :moneybag: useful ressources ##
* an heightmap and satellite photo around Firenze are available within the project :
  * [.res/Firenze.png](https://github.com/a-team-fr/QtWorkshop/blob/master/res/Firenze.png) (screenshot from google map)
  * [.res/heightmap.png](https://github.com/a-team-fr/QtWorkshop/blob/master/res/heightmap.png) (generated thanks to [terrain party](http:/terrain.party)) [ttt](www.a-team.fr)

#### :warning: cautions and warnings 
* unlike most of the QtModule, QtDataVisualization is not available in LGPL (but GPL v3) 

## :baby: Newbies area ##
<details>
<summary>Warning : Spoilers !!!</summary>


| QML types |  Module    | Useful for...  |
| :--------: | :--------: | :------------- |
| Surface3D | QtDataVisualization | container of the graph |
| Surface3DSeries| QtDataVisualization | A graph creating a surface for every element if the data proxy | 
| HeightMapSurfaceDataProxy| QtDataVisualization | load a heightmap image (where elevation is determine from grey shade of every pixel of the given image) | 
| ItemModelSurfaceDataProxy| QtDataVisualization | use a model (such as a ListModel) as proxy data for the Surface3DSeries |


#### :information_source: useful information and hints



</details>

