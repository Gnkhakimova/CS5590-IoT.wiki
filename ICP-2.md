### ICP 2 - Heartbeat monitor
[Video Link](https://youtu.be/M0gufBNDQhQ)  
[Source Code](https://github.com/Gnkhakimova/CS5590-IoT/blob/master/ICPs/ICP-2/ICP2/ICP2.ino)  

## Introduction  
Heartbeat monitor is used when someone is sick, increasing age, down feelings and if unusual things happening in body. 
## Objectives
The purpose of this ICP was to create heartbeat monitor which will display heartbeat on LCD, transfer data to the cloud and depending on heartbeat rate LEDs will blink. 
## Approaches/Methods
###  Part 1  
Design circuit to display heartbeat monitor on LCD device. Uploaded code to Arduiono and was able to see BMP change.
###  Part 2  
Connected to the cloud ThinkSpeak and uploaded data to cloud which gets displayed in chart also information is displayed on Android phone.   
###  Part 3  
Added LED lights to change color by rate. If above 100 RED ON, if below 80 BLUE ON, if between 100 and 80 GREEN ON.   
###  Bonus   
Partially completed buttons for turning off, on and resetting LCD. 
## Workflow  
* Design circuit
* Upload code  
* Display heartbeat rate on LCD  
* Transfer data to cloud
* Display chart on Android device
* Make LEDs blink depending on rate  
* Connect buttons to turn on, off and reset LCD.    
## Circuit diagram  
![](https://github.com/Gnkhakimova/CS5590-IoT/blob/master/ICPs/ICP-2/diagram.JPG?raw=true)  
## Parameters    
* Defined ThinkSpeak cloud API  
* Defined Inputs and Outputs
* Defined output text for LCD  
* Defined logic for LED blinks  
* Defined input buttons logic for turning on, off and resetting LCD.
## Evaluation & Discussion    
Discussed different approaches and methods which can be used to complete ICP.  
## Conclusion  
Successfully completed ICP however tasks were little bit challenging, had to learn a lot of new techniques and approaches.   