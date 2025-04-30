# Overview

This page provide's an overview of Nalin Saxena's contribution to the AESD Final Project.

The project is designed to establish wireless communication between two raspberry-pi(s).The sender raspberry pi is connected to an I2C sensor for reading proximity values. The sender raspberry pi also runs a Node js server and publishes the proximity value every second. On the receiver raspberry-pi a pwm device such as a motor or in this case and led adjusts according to proximity value received from the network driver.

## Contribution

* Setup of buildroot for both the receiver and sender Rpi(adding packages related to node js , psplash, i2c)
* I2C code for the proximity sensor
* Writing a simple server with Node js on the sender Rpi
* Writing a simple react-app on a host machine to display a dynamic ui based on proximity values.
* Exploring packages to display custom boot image. 

## Demo Video Outline

* The demo video is linked [here](https://drive.google.com/file/d/1kbuZKygqfEanxl1JekM_QljJ5Kx6NdI8/view?usp=sharing).
* The video first provides a general overview of project output with all the parts working together
* Node js server creation and react front end code overview
* I2C code overview for the vcnl4040 sensor
* Motor (pwm) device code running in the receiver with the sysfs interface

## Challenges

* Issues with the I2C sensor later rectified with sending repeated start as per data sheet
* While developing the react front-end there is a CORS error which prevents the website from making network fetch requests to the server

## Lessons Learnt

* Building custom image for required hardware with buildroot
* Writing a simple Node js server
* Writing I2C user space driver for sensor.

## References

* https://www.geeksforgeeks.org/node-js-introduction/
* https://www.youtube.com/watch?v=znaxhjvDS-Y&t=636s
