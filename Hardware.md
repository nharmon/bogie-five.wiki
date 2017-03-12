# Hardware Build

This page contains details about the hardware build of the rover.

[[https://github.com/nharmon/bogie-five/blob/master/photos/bogie_five1.jpg]]

## Major Components

* [Bogie Runt Rover Platform](https://www.servocity.com/bogie)
* [Raspberry Pi 3 B](https://www.raspberrypi.org/products/raspberry-pi-3-model-b/)
* [Raspberry Pi 8MP Camera](https://www.adafruit.com/products/3099)
* [Adafruit DC & Stepper Motor Hat](https://www.adafruit.com/product/2348)
* [Minibian: A minimal Raspian Operating System](https://minibianpi.wordpress.com/)

## Remarks

I wired the motors into parallel circuits for each side. This allowed me to control the rover using only two channels on the HAT. I found it incredibly useful to use a [bus bar](https://github.com/nharmon/bogie-five/blob/master/photos/bogie_five4.jpg) for this purpose.

Note that motors on each side of the rover are oriented oppositely from the other side. This means that for all 6 wheels to turn in the same linear direction, one side has to be operating opposite from the other. The source code doesn't reflect this because I opted to switch the polarity of the starboard side motors, which are connected to channel 2 of the HAT.

Nylon risers for the Raspberry Pi and HAT are very useful for mounting them to surfaces. Just be careful because the mounting holes are smaller than the common M3 screw size. You will want to mount the Pi sufficiently away from the platform so as to make the SD slot easy to access.

Adafruit recommends using separate power supplies for the motors and Pi. I used a 7.2v battery (common for RC applications) for the motors, and a portable USB charger for the Pi. In testing, I never found the Pi to draw more than 1 amp of power with no USB devices connected.