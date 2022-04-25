# Overview
This page provide's an overview of Balapranesh's contribution to the AESD Final Project

# Video Outline
The link to the video can be found [here](https://drive.google.com/file/d/1ot5y9DtPSvnuLrRpDaEf5rqN42fveocq/view?usp=sharing)

### The video demonstrates:

High-level overview of the project
 
Tasks accomplished by me in each sprint

The project working demonstration:
 1. Obtaining sensor data and sending the sensor data over a message queue to the server\
 2. Server obtaining sensor data over a message queue and sending this sensor data to the client\
 3. Client receiving and processing the sensor data and printing it out to the terminal and OLED display along with LED blinking showing active client-server communication

Challenges faced and lessons learned

## Challenges
My most difficult challenge when implementing this project were:

1. Not having a keyboard made me use the RPi as an headless embedded system. I had to workaround and create a script that run on boot time and brings up wifi so that I can SSH into the RPi.

2. Sensor integration was difficult without the debug tools in the target system that are usually used present in an IDE.

3. The OLED was not working for a long time. I though that this was a software issue and was debugging the software only but I later found out that it was a hardware issue.

## Lessons Learned
The most important topics I learned from this project were:

1. Building a custom embedded linux image using yocto.

2. Adding I2C and GPIO support to this custom image using yocto.

3. Message queue implementation for IPC between two processes.

4. Interfacing sensors without much debug tools available in the target environment. 

5. I learnt about scrum practices, issues tracking on github, and markdown language. 