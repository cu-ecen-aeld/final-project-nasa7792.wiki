# Overview

This page provide's an overview of Nalin Saxena's contribution to the AESD Final Project.

The project is designed to establish wireless communication between two raspberry-pi(s).The sender raspberry pi is connected to an I2C sensor for reading proximity values. The sender raspberry pi also runs a Node js server and publishes the proximity value every second. On the receiver raspberry-pi a pwm device such as a motor or in this case and led adjusts according to proximity value received from the network driver.

## Contribution

* Setup of buildroot for both the receiver and sender Rpi(adding packages related to node js , psplash, i2c)
* I2C code for the proximity sensor
* Writing a simple server with Node js on the sender Rpi
* Writing a simple react-app on a host machine to display a dynamic ui based on proximity values.
* Exploring packages to display custom boot image. 
