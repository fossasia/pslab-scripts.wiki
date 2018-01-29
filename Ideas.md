Here you find Google Summer of Code Ideas for the Pocket Science Lab Project. This list is being expanded over the upcoming days. If you would like to propose your own project, we would be happy to review it. Also look through our PSLab repos and check out the open issues.

## Improve the Android Science App for PSLab Experiments

There are a number of experiments currently running with PSLab. These are written as desktop experiments in Python. The next phase of the project enables users to make use of their mobile phone. Please propose an architecture, that does not necessarily require a server and offers teachers and students a way to make full use of the PSLab architecture.

This tiny pocket lab provides an array of necessary equipments for doing science and engineering experiments. It can function like an oscilloscope, waveform generator, frequency counter, programmable voltage and current source and also as a data logger. The control and measurement functions are written in Python programming language. Pyqtgraph is used for plotting library. A variety of experiments can be performed using GUI applications written in python. PSLab is interfaced and powered by USB port of the computer.

Currently there are no test cases for the Android application. The application requires JUnit tests to ensure its functionality. The main features such as Logic Analyzer, Waveform Generator and Programmable power sources need to be developed and tested.

Repository: https://github.com/fossasia/pslab-android

Website: http://pslab.fossasia.org


## Enhance the firmware for PSLab

For the PSLab project we need a completely Open firmware and hardware schematics. There are already schematics in pdf format. In order to progress to the next level of development these files need to be implemented in code and added to the repository.

Please create a list of features for the firmware and sample implementations for tests. Add your schematics to the PSLab repo and create a fully functional hardware, that can be freely used by others.

PSLab is a new addition to FOSSASIA Science Lab. This tiny pocket lab provides an array of necessary equipments for doing science and engineering experiments. It can function like an oscilloscope, waveform generator, frequency counter, programmable voltage and current source and also as a data logger. The control and measurement functions are written in Python programming language. Pyqtgraph is used for plotting library. A variety of experiments can be performed using GUI applications written in python. PSLab is interfaced and powered by USB port of the computer.

Repository: https://github.com/fossasia/pslab-firmware

Website: http://pslab.fossasia.org


## Create a Web Interface for PSLab

Currently the PSLab can be accessed through a desktop platform and an Android platform. The desktop platform limits the device usage only to Linux based users and the Android platform limits the use of device to Android based users. In order to expand the use of device, a web platform will allow access to any user regardless whatever the platform he is in.

PSLab uses UART communication and the [firmware](https://github.com/fossasia/pslab-firmware) will give an idea of how this communication is happening and what command to issue to perform each functionality. We are suggesting to develop a Node.js application to create the back-end for the web interface.

The expected outcome of this idea is to develop a web interface which is similar in functionality to both the PSLab Android application as well as the Android desktop application.

Repository: https://github.com/fossasia/pslab

Website: http://pslab.fossasia.org


## Develop Firmware for Wireless Connectivity

The PSLab device has a breakout for an ESP8266 module. The wiring has already done to facilitate a UART-TCP bridge between the device and a computer over a wireless network. Once power is provided to PSLab it will initiate the bridge to connect to the computer.

This method will improve device usability as now the device is wireless. The idea requires adding necessary code to the existing firmware to help user configure the device, establish the UART-TCP bridge and interact with the ESP8266 module. Firmware need to be developed for ESP8266 to create a server and establish interconnection between PSLab and a PC.

The existing desktop application and the Android application will need modifications to the source code to facilitate new connectivity and they need to be thoroughly tested.

Repository: https://github.com/fossasia/pslab

Website: http://pslab.fossasia.org


## Develop an ESP8266 Web Server for PSLab

The ESP8266(ESP-07) has a flash memory of 4 Mb. We can utilize this space to develop a light weight web browser using JS to develop a web server a user can access through a TCP-IP connection. The web layout needs to be developed using HTML and CSS. Once connected, user can access the device features through the rendered web interface by the web server in the ESP8266.

This implementation will enhance the device usability as there is no need to install any software to use the device as long as a web browser is available. User also does not need to have an Internet connectivity making it accessible in rural areas.

Repository: https://github.com/fossasia/pslab

Website: http://pslab.fossasia.org


## Improve the PSLab-Remote Platform

A virtual lab interface gives students remote access to equipment in laboratories via Internet without having to be physically present near the equipment. The idea is that lab experiments can be made accessible to a larger audience which may not have the resources to set up the experiment at their place. Another use-case scenario is that the experiment setup must be placed at a specific location which may not be habitable.

The PSLab capabilities can be increased significantly by setting up a framework that allows remote data acquisition and control. It can then be deployed in various test and measurement scenarios such as an interactive environment monitoring station.

The project has already started in [pslab-remote](https://github.com/fossasia/pslab-remote) repository with a Python Flask backend. This idea is to improve its functionalities and add the experiments and functions available in the desktop and Android applications to the PSLab-remote.

Repository: https://github.com/fossasia/pslab-remote

Website: http://pslab.fossasia.org
