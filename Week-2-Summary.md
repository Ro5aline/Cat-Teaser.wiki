**Cornell University**

**CS 5424: Interactive Device**

**Final Project Week 2 Summary**

**Jieneng Yang**

**Wanlin Li**

**04/26/2018**

### What was this week's goal?

1. Design the UIUX and test the flow of our device. 

Do user testing on classmates and do social research of the UIUX.

2. We want to fully clarify the system design.

### What have we done?
1. The Interface will have 2 Parts: Monitoring side and Cell Phone Controller

Monitoring side Implemented through Pi server using motion.

![](https://github.com/Ro5aline/Cat-Teaser/blob/master/IMG_2029.JPG)

The Video streaming server is set up and good to go.

2. We have figured very detailed plan on how to implement the entire project, here is an intuitive representation to visualize the configuration.

![](https://github.com/Ro5aline/Cat-Teaser/blob/master/System.png)

The green arrows indicate the wifi communication and the rest of the black arrows is by serial. This diagram might be updated.

### What is the challenge?
1. Figuring out the best sensor to use, we eventually decided to use pir sensor, which is more commonly used for pets and motion detection. 

2. The robotic arm is not secured by screws and updating the motion settings can be some work in the testing procedure. 

3. The demo will need to be live, we need a cat or potentially a toy to de the live demo.

### What is the next step?

1. We figured it is not necessary to wire Arduino and Raspberry Pi, and the entire flow on the side of micro-controller with the robotic arm need to be tested as a whole.

2. Adjust the range of robot arm movement and test desired motion.