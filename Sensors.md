# Sensors # 
![image](https://user-images.githubusercontent.com/9682519/54057487-65114600-41f3-11e9-9514-556377411dde.png)

| :sweat_smile: (difficulty)|  :hourglass:   (time-Box) | :link: (related to) | 
| :------------------------:|:-------------------------:|:--------------------|
| :two: / :five:            | 30 - 60 mn                |Sensors             

**<font color="red">Warning : This topic is way more interesting with a mobile kit !!! </font>**

Master your mobile device sensors with QML

## :heavy_check_mark: primary objectives ##
#### :suspect: Peace of cake
* [x] display the raw readings of a sensor

#### :rage1: Easy
* [x] list the available sensors 

#### :rage3: Normal
* [x] Create an ADI (Electronic Attitude Director Indicator)
  
## :moneybag: useful ressources ##
* N/A


## :baby: Newbies area ##
<details>
<summary>Warning : Spoilers !!!</summary>


| QML types |  Module    | Useful for...  |
| :--------: | :--------: | :------------- |
| Magnetometer | QtSensors | knowing the magnetometer field vector components with _reading.x_, _reading.y_ and _reading.z_ |
| Gyroscope| QtSensors | knowing the rotation vector components with _reading.x_, _reading.y_ and _reading.z_ | 
| OrientationSensor| QtSensors | knowing the device orientation with _reading.orientation_ which could be either **OrientationReading.TopUp**, **OrientationReading.TopDown**, **OrientationReading.LeftUp**, **OrientationReading.RightUp**, **OrientationReading.FaceUp** or **OrientationReading.FaceDown** |
|TiltSensor |QtSensors| determining the euler angle (pitch, bank, heading)


#### :information_source: useful information and hints
 * Magnetomer can bear to the north or your nearest speaker !

#### :warning: cautions and warnings 
 N/A

</details>

## secondary objectives (only for the braves :trophy: ) ##
#### :rage4: very difficult 
* [x] Create a maze game where the ball can be controled using the magnetometer

#### :goberserk: Nightmare 

#### :godmode: God mode