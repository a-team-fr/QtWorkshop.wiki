# Flick'r # 
![](https://user-images.githubusercontent.com/9682519/53829926-91be2700-3f81-11e9-90e2-66e84521f8a4.png)

| :sweat_smile: (difficulty)|  :hourglass:   (time-Box) | :link: (related to) | 
| :------------------------:|:-------------------------:|:--------------------|
| :two: / :five:            | 30 - 60 mn                |Multimedia             

Use the (public flick'r feed)[https://www.flickr.com/services/feeds/docs/photos_public/] to display pictures...

## :heavy_check_mark: primary objectives ##
#### :suspect: Piece of cake
* [x] Display an image knowing its url

#### :rage1: Easy
 

#### :rage3: Normal
* [x] Create a model to retrieve images provided with flick'r service based on a criteria and display the provided image
* [x] Add a textfield to define the requested tags
* [x] Add a combobox to select the langage feed
* [x] display meta data (publication date, credits,..)
* [x] clicking on an image enlarge it with a nice animation

## :baby: Newbies area ##
<details>
<summary>Warning : Spoilers !!!</summary>


| QML types |  Module    | Useful for...  |
| :--------: | :--------: | :------------- |
| XmlListModel | QtQuick.XmlListModel | A model specialized for xml source |


#### :information_source: useful information and hints
 * XmlListModel is very handy when it comes to get rss data : simply set the url to its source property and defined the model role you would like to have as xpath.
  <details>
<summary>XmlListModel operating with flick'r (if you really don't want to bother)</summary>

```QML

     XmlListModel{
       id:flickerModel
       source: "http://api.flickr.com/services/feeds/photos_public.gne?format=rss2&tags=" + searchTag.text
       onStatusChanged: {
           if (status ==  XmlListModel.Error)
               console.log(errorString())
       }

       query: "/rss/channel/item"
       namespaceDeclarations: "declare namespace media=\"http://search.yahoo.com/mrss/\";"
       XmlRole { name:"title"; query: "title/string()"}
       XmlRole { name:"url"; query: "media:thumbnail/@url/string()"}
    }
```

  </details>


 * One can also use XMLHttpRequest (javascript object) to get data and for instance parse its result in json

#### :warning: cautions and warnings 
 N/A

</details>

## secondary objectives (only for the braves :trophy: ) ##
#### :rage4: very difficult 
* [x] download image as full resolution but show a low res image until the full res image is not loaded
* [x] upload a picture

#### :goberserk: Nightmare 
* [x] display the Qt YouTube channel (https://www.youtube.com/feeds/videos.xml?channel_id=UCBcRF18a7Qf58cCRy5xuWwQ)

#### :godmode: God mode
