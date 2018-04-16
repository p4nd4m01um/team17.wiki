## Main Program Test

* Since our PCB still in the manufacturing process, We have tested the main program for triggering a LED light on and off assumed to be the motor driver.

* As can be seen that temperature and humidity sensor and IR sensor work together properly, if a motion was detected by the IR sensor, the LED light would turn on, otherwise turn off. We also tested the temperature and humidity sensor by breathing with the sensor, this is why there is 99% humidity in the picture.

* The number starts with a minus symbol was the value of snow probability which measures the snow conditions. If the value is over the threshould, it will turn the LED light.
<br />
<p align="center">
<img src="https://github.com/p4nd4m01um/team17/blob/master/ScreenShot/main.png" width="800px" height="500px"/>  
</p>

***

## Web Test

* By accessing the localhost of raspberryPi from a web browser or any other devices, the website will present the information from the database in real-time, the web interface as shown below.

1. _Web browser_
<br />
<p align="center">
<img src="https://github.com/p4nd4m01um/team17/blob/master/ScreenShot/web.png" width="800px" height="500px"/>  
</p>

2. _Phone browser_
<br />
<p align="center">
<img src="https://github.com/p4nd4m01um/team17/blob/master/ScreenShot/web-phone.jpg" width="450px" height="800px"/>  
</p>

***

## Implementation Test

1. _Power turn off_

* When the main power turns off, most of functions in the system turns off except temperature humidity sensor and database functions such as storing data into database.

<br />
<p align="center">
<img src="https://github.com/p4nd4m01um/team17/blob/master/ScreenShot/powerOff.png" width="800px" height="500px"/>  
</p>


2. _Power turn on_

* When the main power turns on, the system starts working properly. If the PIR sensor detected a motion(mainly caused by the pedestrian), it will stop for 5 seconds to let the pedestrian pass through. If the calculator yields a icing value that meets the threshould, it will trigger the motor to work. Working 10 seconds here just for the test.

<br />
<p align="center">
<img src="https://github.com/p4nd4m01um/team17/blob/master/ScreenShot/powerOn.png" width="800px" height="500px"/>  
</p>
