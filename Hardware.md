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

I wired the motors into parallel circuits for each side. This allowed me to control the rover using only two channels on the HAT. I found it in credibly useful to use a bus bar

Keep in mind that because each side of the rover is a mirror of the other, the orientation of the motors are opposite. What this means is that for all 6 wheels to turn in the same direction, one side's motors have to be operating in reverse from the other. Rather than implementing this in the programming, I opted to switch the polarity of the starboard side motors connected to channel 2.

Nylon risers for the Raspberry Pi and HAT are very useful for mounting them to surfaces. Just be careful because the mounting holes aren't true M3 size. You want to mount the Pi sufficiently away from the platform so as to make the SD slot easy to access.

