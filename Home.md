# Welcome to the 1-wire-alarm-sensors wiki!

### A 1-wire magnetic reed-switch sensor powered from the 1-wire data line.

I designed this parasatically powered sensor more than 20 years ago and has been used extensively as a
door / window sensor.  The PCB is multi-function, but in it's simplest form it serves as a switch closure
sensor with no supplied power.  It just steals a little power from the 1-wire data line to keep a .1 mfd
capacitor charged.  The charge on this sensor lasts long enough to read the PIO port reliably.  The PCB
includes both a header connector to connect the sensor, as well as SMD mounting pads for a magnetic reed
switch.  By mounting this device on a door / window, in reach of the activation magnet, it provides a very
small sensor which directly connects to the 1-wire bus.  The 1-wire can simply pass through all sensors or
be configured as a multi-drop to connect many sensors to the single wire which runs back to the photonAlarm.

Sensor built on breadboard.  ds2406p and mmbd1n4148 mounted on breakout boards for breadboard.  Works great!
No for the PCBway order!

![parasatic ds2406](http://dontphoto.zenfolio.com/img/s2/v4/p888606544-2.jpg)
![](http://dontphoto.zenfolio.com/img/s2/v4/p888606544-3.jpg)