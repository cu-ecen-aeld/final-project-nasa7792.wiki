## Title

_Embedded Linux-Based Network Driver for Peer-to-Peer Communication_

## Overview

The idea of the project is to create a simple communication system between 2 raspberry pi(s) with
a custom network driver. We plan on building on the top of the existing network driver for raspberry pi.
Additionally we plan on interfacing a VNCL4040 sensor to remotely control a servo motor on the receiver raspberry pi. 


### Project Design Diagram:
![block_diagram_PDR](https://github.com/user-attachments/assets/33f345e4-46b3-42fc-8755-33460823dbd3)

## Project Goals and Motivation 
* Learn how to implement a Network Driver
* Interfacing of sensor over I2C on a Linux Environment
* Integrating the communication between a Kernel Module (Network Driver) and an user space I2C driver
* Understand the working of Cryptographic elements
* Interfacing of simple actuator 

## 🛠️ Build System  
*Buildroot*

---

## 💻 Hardware Platform  
*Raspberry Pi 4B*

---

## 🌐 Open Source Projects  
Currently, no open-source projects are being directly utilized.  
However, two fallback options have been outlined for the project. One of them involves using MQTT, where select components from [Mosquitto](https://mosquitto.org/) may be referenced.

---

## 📚 Previous Content  
1. Buildroot configuration and setup  
2. Character driver fundamentals — understanding and developing a kernel module  
3. Socket server development concepts (from one of the fallback approaches)  
4. Working with IOCTL commands in Linux

---

## ✨ New Content  
1. Developing a custom *network driver/interface* from scratch  
2. Raspberry Pi programming and Buildroot environment setup  
3. Integration of an *I2C-based sensor* with the Raspberry Pi  
4. *Cryptography* (basic encryption and decryption mechanisms for exchanged messages) — Bonus Objective  
5. *MQTT implementation* — (backup in case custom network driver does not work)

---

## 📂 Shared Material  
There are currently *no shared materials* planned for this project.

---

## 🗂️ Source Organization  
- Code for Sensor and motor driver will be hosted on https://github.com/nasa7792/AESD_FINAL_PROJECT_TRACKING
- Code for network driver will be hosted on https://github.com/cu-ecen-aeld/final-project-AbhishekKoppaCU
- Code for Build root configuration is hosted on - https://github.com/cu-ecen-aeld/final-project-nasa7792
---

## 👥 Team Overview  

| *Team Member*    | *Responsibilities*                                                                                                                                             |
|--------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *Abhishek Koppa* | - Development and testing of the *Network Driver<br>- Ensuring communication between the **Network Driver and I2C Driver<br>- Implementing **Cryptography* (Bonus) |
| *Nalin Saxena*   | - *Raspberry Pi Bring-up* using Buildroot<br>- Writing *I2C driver* for VNCL4040<br>- *Interfacing a motor* (e.g., servo)<br>- Full system *testing & integration*      |


## Schedule and issues
A schedule for the project is linked here https://github.com/users/nasa7792/projects/2/views/1


## Demo video

The video is linked [here](https://drive.google.com/file/d/1kbuZKygqfEanxl1JekM_QljJ5Kx6NdI8/view?usp=drive_link)

## Changes from original plan

* we were unable to procure motor driver for the dc motor hence we replaced this by pwm led
* we added a node js server and react js front end