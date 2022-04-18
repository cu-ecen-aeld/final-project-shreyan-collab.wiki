# Vehicle Monitoring System

# Overview
## Project Definition
This project aims to monitor the status of the vehicle in real time and continuously transmit data from the server to the client. The transmitted data includes the vehicles attitude measured using the MPU 6050 sensor (I2C) and the temperature and tire pressure measured using the BME280 sensor(I2C). Sensor data from the server will be sent to the client and the data will be displayed on the terminal and LEDs will be used to establishment of socket communication. On the client-side, an OLED display will be used to print the sensor data that was sent from the server.

## Project Goals
1. Build an Embedded Linux Image using Yocto.
2. Implement client-server communication to transfer sensor data using Socket Programming.
3. Implement I2C driver.
4. Interface BME280 sensor with Raspberry Pi using I2C.
5. Interface MPU6050 sensor with Raspberry Pi using I2C.
6. Implement GPIO driver.
7. Providing SPI support for yocto
8. Providing gdb and Valgrind support for debugging purposes

## Project Motivation
For all our assignments we have used QEMU. Thus, for our final project, we want to implement client-server communication between two hardware platforms and these hardware platforms must have a custom Linux distribution Image made by Yocto. Additionally, we also want to implement I2C driver and GPIO driver in the Yocto Build system.

## Block Diagram
![aesd-final-project](https://user-images.githubusercontent.com/63961263/160325088-579e5aa0-3e32-4922-86a8-f279ebac2ac2.jpg)

# Target Build System
We plan to use Yocto for both Client and Server Raspberry Pis.

# Hardware Platform
2 x Raspberry Pi 3B+ shall be used for client side and server side.

# Open Source Projects Used
1. [BME280 driver](https://github.com/davebm1/c-bme280-pi)
2. [libgpiod for LEDs](https://git.kernel.org/pub/scm/libs/libgpiod/libgpiod.git/)
3. [MPU 6050 Driver](https://www.electronicwings.com/raspberry-pi/mpu6050-accelerometergyroscope-interfacing-with-raspberry-pi#:~:text=MPU6050%20sensor%20module%20is%20an,using%20its%20Auxiliary%20I2C%20bus.)
4. [OLED Display](https://github.com/kjhughes097/pi-ssd1306-oled)

# Previously Discussed Content
1. Aesdsocket application for server communication
2. Configuring and deploying Yocto

# New Content
1. Socket Communication between server RPi and client RPi
2. Yocto implementation for RPi
3. I2C interface.
4. GPIO interface.
5. Message queues
6. SPI interface

# Shared Material
No Shared material as of now.

# Source Code Organization

Yocto Repository for server will be hosted at [Yocto Server Repo](https://github.com/cu-ecen-aeld/final-project-bala9248)

Yocto Repository for client will be hosted at [Yocto Client Repo](https://github.com/cu-ecen-aeld/final-project-shreyan-collab)

Application code and Socket Communication code will be hosted at [Application Code Repo](https://github.com/cu-ecen-aeld/Finalproject-Shreyan-Bala-shared)

# Group Overview

## Team project members:
Balapranesh Elango (Embedded SW Developer):
1. Server side board bring-up with Yocto.
2. MPU6050 sensor interface using I2C.
3. IPC for sending data to server program.
4. OLED display interface.


Shreyan Prabhu (Embedded SW Developer):
1. Client side board bring-up with Yocto.
2. BME280 sensor interface using I2C.
3. Data processing and Client Application.
4. LED interface using Libgpiod
5. Adding SPI support for yocto build
6. Adding Gdb and Valgrind support for yocto build for debugging purposes


# Schedule Page
[Project Schedule Link](https://github.com/cu-ecen-aeld/final-project-bala9248/wiki/Project-Schedule)