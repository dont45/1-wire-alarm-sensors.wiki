# Welcome to the 1-wire-alarm-sensors wiki!

### A 1-wire magnetic reed-switch sensor powered from the 1-wire data line.

![Sensor Schematic](http://dontphoto.zenfolio.com/img/s4/v67/p1072196589-3.jpg)

I designed this parasatically powered sensor more than 20 years ago and has been used extensively as a
door / window sensor.  The PCB is multi-function, but in it's simplest form it serves as a switch closure
sensor with no supplied power.  It just steals a little power from the 1-wire data line to keep a .1 mfd
capacitor charged.  The charge on this sensor lasts long enough to read the PIO port reliably.  The PCB
includes both a header connector to connect the sensor, as well as SMD mounting pads for a magnetic reed
switch.  By mounting this device on a door / window, in reach of the activation magnet, it provides a very
small sensor which directly connects to the 1-wire bus and requires no power.  The 1-wire can simply pass 
through all sensors or be configured as a multi-drop to connect many sensors to the single wire which runs back to the photonAlarm.

This is the PCB designed with Eagle Cad.  On it's way to PCBway for production.

![PCB](http://dontphoto.zenfolio.com/img/s2/v1/p703981219-3.jpg)

Here is the sensor built on a breadboard to confirm proper operation before ordering the PCB.  The ds2406p and mmbd1n4148 are mounted on breakouts to provide breadboard support.  Works great!
Now for the PCBway order!  They will be paneled 3 x 4 for 12 boards on each panel.  Five panel minimum order
so I'll have 60 of these.  I comes with a panel stencil so hopefully building the boards will be a little
easier than making the breakouts.  Wow, the mmdb1n4148 is tiny.  Very hard to get just the right amount of
paste hand, but they came out good.  I'm using a QS-5100 reflow oven which makes working with SMD boards a
lot easier.

![](http://dontphoto.zenfolio.com/img/s2/v4/p888606544-3.jpg)