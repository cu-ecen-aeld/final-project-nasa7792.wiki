# Overview

This page provide's an overview of Nalin Saxena's contribution to the AESD Final Project.

The project is designed to establish wireless communication between two raspberry-pi(s).The sender raspberry pi is connected to an I2C sensor for reading proximity values. The sender raspberry pi also runs a Node js server and publishes the proximity value every second. On the receiver raspberry-pi a pwm device such as a motor or in this case and led adjusts according to proximity value received from the network driver.