# Overview
This page provide's an overview of Balapranesh's contribution to the AESD Final Project

# Video Outline
The link to the video can be found [here](https://drive.google.com/file/d/1ot5y9DtPSvnuLrRpDaEf5rqN42fveocq/view?usp=sharing)

### The video demonstrates:

High-level overview of the project
 
Tasks accomplished by me in each sprint

The project working demonstration:
 1. The hardware setup of the final project and brief of the client and server setup
 2. The server end Rpi collecting sensor's data through a message queue and sending it to the client via socket communication
 3. Client establishes socket communication which is indicated through blinking led and receives data from the server end.
 4. The server process the raw strings to obtain sensor value and displays it in the OLED screen

Challenges faced and lessons learned

## Challenges
1. Initially I could not able to interface the BME280 sensor since I had limited debugging options in the yocto build. Later I debugged the problem by hooking up a logic analyzer and by interfacing the sensor with Arduino. This helped me to incrementally update the application code and helped to interface the sensor

2. I faced a few issues while building the yocto custom image. But by reading the log/error messages which displays at the build, I could able to debug the issue. I faced a build Error, file format not recognized. I read the log message and solved the build error by deleting the executable generated in the Virtual machine which led build.sh to create a new executable for RPI 3b+ architecture

3. While working on providing SPI support for the yocto build, I could not figure out how to test whether the changes were made in build.sh works as I didn't had an SPI sensor and the lead time was high in procuring one. So I connected MISO and MOSI pins and verified the functionality through test code without having a sesnor. 

## Lessons Learned
The most important topics I learned from this project were:

1. Modifying the build image to support yocto build for real hardware

2. Using external hardware to debug the sensor application code in the absence of sophisticated debugging features of the IDE.

3. Providing SPI, I2C and GPIO support for the yocto build

4. Providing debugging support including gdb and valgrind for the yocto build.

5. Learnt how to bring up a project through scrum practices, maintaining a shared repo and using issue tracking in github 