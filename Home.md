## AutoConnect

AutoConnect is a OS designed for the raspberry pi specifically tailored to meet the needs of the car enthusiast.
It is designed to connect to a cars ECU to read and log data, modify car performance, and show information to the driver.
It also has the capability to control a cars multimedia system if desired.
It is compatible with multiple raspberry pi models and a multitude of hardware that can be seen in [Tech Specs](https://github.com/teddybear2733/AutoConnect/blob/main/Project%20Overview/Technical%20Specifications.md)

In more technical terms, this project will involve the creation of a Fork of the Debian based Raspian OS. This OS will have its own UI
and come built in with some car enthusiast specific apps. These apps will allow connection through USB or Bluetooth to a ECU and there will be a 
multimedia connection through the auxiliary port. There will also be a builder tool that allows the OS to be built for various different boards types
that are not officially supported. 
