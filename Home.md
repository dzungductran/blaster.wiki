Welcome to the blaster wiki!
# Description
Blaster is an Android application that was designed to run and launch commands for a model rocket. It uses Bluetooth SPP (serial port protocol) to communicate with a blaster server running on an Edison. It basically does RPC over BT to the blaster server. This application also support standard OBEX FTP over BT, so you can transfer files from the device to the phone. The blaster server can be run on any linux based device. In this implementation, the blaster server is written for the Intel(r) Edison device. It uses a simple JSON formatted message to communicate between application and server.
## Features
* Start and stop any command on the device
* Capture output of executed command and display in the application
* Display CPU usage for executed command
* List and browse files on the device for download
* Download files from device
* Launch rocket with launch codes for safety

![](https://github.com/dzungductran/blaster/blob/master/images/Screenshot_20151222-173435.jpg)
![](https://github.com/dzungductran/blaster/blob/master/images/Screenshot_20151222-175323.jpg)
![](https://github.com/dzungductran/blaster/blob/master/images/Screenshot_20151222-173503.jpg)
![](https://github.com/dzungductran/blaster/blob/master/images/Screenshot_20151222-173602.jpg)
![](https://github.com/dzungductran/blaster/blob/master/images/Screenshot_20151222-173518.jpg)
![](https://github.com/dzungductran/blaster/blob/master/images/Screenshot_20151222-173707.jpg)