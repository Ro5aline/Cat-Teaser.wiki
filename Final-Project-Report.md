**Cornell University**

**CS 5424: Interactive Device**

**Final Project Report**

**Jieneng Yang**

**Wanlin Li**

**05/03/2018**

## Introduction

Throughout the entire semester of learning on building hardware and software combined Arduino and Raspberry Pi projects, we have safely landed on a final product design that can be both interesting and well utilized in the real world. Before we introduce the technology and problems we have encountered in the implementation. We would like to rephrase the problem we are solving: how do we realize the real-time communication and interaction with pets in remote? So the idea we applied is building an IoT cat teaser,  to enable the pet owners to play with cats, we will be developing a device to follow the instructions from cat owner, then also receive feedback from the cat. 

## Main Body

### Design Point of view

From the design perspective to analyze the problem, it becomes the question to us: how do we change the interaction between human to your pet, in this case, a cat. My thought process goes to the figure below and our main idea is to use technology to mimic every phase of the interaction between human and cat.

![](https://github.com/Ro5aline/Cat-Teaser/blob/master/vp.png)
Figure 1. 0 Verplank Diagramapproachesototype

The development phase we have tried multiple approaches to solve the problem in different ways, here are some things we have experimented throughout the last month, and the final project is achieved during the expo day.
![](https://github.com/Ro5aline/Cat-Teaser/blob/master/Snip20180508_15.png)
![](https://github.com/Ro5aline/Cat-Teaser/blob/master/Snip20180508_16.png)

The main challenge in the project was the video streaming display on BLynk, for system integration, it was extremely time-consuming and challenging to set up through the terminal, I did find a Docker file to set the Raspberry Pi camera using libraries do it as RTSP, but USB webcam can't be reached in such way, so we tried every approach we can possibly find. Most mjpg-streamer works for IP camera like Raspberry PI. The RTSP local streaming finally worked, and Blynk can get the data through wifi and upload that to the cloud. So the user is able to use the APP to play with the cat wherever wifi is connected. 

And another potential flaw is the moving speed in manual mode cannot be adjusted due to the Blynk built-in connection, we can slow down the motion in auto mode.

**Original System Integration**
![](https://github.com/Ro5aline/Cat-Teaser/blob/master/System.png)

**Final System Integration**
![](https://github.com/Ro5aline/Cat-Teaser/blob/master/Group%203.png)

## Appendix
Arduino code on MKR1000 (sensor and Blynk)

https://github.com/Ro5aline/Cat-Teaser/blob/master/es_proj.ino

Arduino code on UNO3(motor)

https://github.com/Ro5aline/Cat-Teaser/blob/master/ServoPinMode.ino

Circuit Diagram

![](https://github.com/Ro5aline/Cat-Teaser/blob/master/Embeded.png)

## Video Demo
https://youtu.be/mq3M1CXoO94