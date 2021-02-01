In this tutorial, a simple Unity screen will be implemented which is communicating with a LEGO EV3 motor which is powered by a Raspberry Pi + BrickPi combo through UDP. The communication is bidirectional, meaning Unity is sending messages to the motor and the motor can also send packages to Unity.

### Step 1 - Hardware setup and prerequisites

You need to have [Unity](https://unity.com/) downloaded on your computer. This tutorial uses Unity version 2019.2.8f1.

For this tutorial, we will use the [BrickPi](https://www.dexterindustries.com/brickpi-core/) + Raspberry Pi (RPI) control unit, an EV3 motor connected to **Port B** and a power bank to power up the system. (Make sure that the power supply can provide 9V, so the motor is able to operate. The [XT-16000QC3 PowerBank is recommended](https://www.xtpower.de/XT-16000QC3-PowerBank-modern-DC-/-USB-battery-with-15600mAh-up-to-24V))

See the picture below of the hardware setup:

<p align="center">
  <img width="400" src="https://github.com/barnabashomola/arm-exoskeleton/blob/master/pictures/tutorial/tutorial_hardware_setup.jpg">
</p>

Furthermore you need a router which provides a closed wireless network. You have to be able to give static IP addresses to the Raspberry Pi and the computer which runs the Unity environment. How to assign static IP addresses differs between different types of routers, so check your model. In this tutorial, the Raspberry Pi has the IP address of _192.168.0.200_ and the computer which runs Unity has _192.168.0.101_ .

You also need to be able to control the Raspberry Pi from your computer to make things easier. The easiest way to do that is by using [SSH](https://www.raspberrypi.org/documentation/remote-access/ssh/) and to access and edit the files of the Raspberry Pi to set up a [Samba share](https://pimylifeup.com/raspberry-pi-samba/).

### Step 2 - Raspberry Pi setup

Make sure that the Raspberry Pi is connecting to the wireless network before loading anything up. To do so follow the steps:

1. SSH into the RPI
2. Run `sudo raspi-config`
3. Select `3 Boot Options`
4. Select `B2 Wait for Network at Boot` and select `Yes`
5. Save and restart the RPI

