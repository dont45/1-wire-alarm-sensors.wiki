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

The Vcc power source is optional for sensor operation but is required if you want the indicator led's to 
function.  Jumpers are present to switch sensor to convert to Vcc powered operation.  Note that the
JP1 has a trace jumper on the PCB which needs to be cut for powered sensor operation.  You can also use
the sensor in parasitic mode with the power only used for the LED's.  

This is the PCB designed with Eagle Cad.  On it's way to PCBway for production.

![](http://dontphoto.zenfolio.com/img/s2/v1/p703981219-2.jpg)

The actual size of the PCB is 1.25 x .75 in.

Here is the sensor built on a breadboard to confirm proper operation before ordering the PCB.  The ds2406p and mmbd1n4148 are mounted on breakouts to provide breadboard support.  Works great!
Now for the PCBway order!  They will be paneled 3 x 4 for 12 boards on each panel.  Five panel minimum order
so I'll have 60 of these.  I comes with a panel stencil so hopefully building the boards will be a little
easier than making the breakouts.  Wow, the mmdb1n4148 is tiny.  Very hard to get just the right amount of
paste hand, but they came out good.  I'm using a QS-5100 reflow oven which makes working with SMD boards a
lot easier.

![](http://dontphoto.zenfolio.com/img/s2/v4/p888606544-3.jpg)

From right to left on the breadboard is the ds2406p on the breakout board.  It only has three connections:
ground, io, and pio-b.  Next is a 4.7K resistor which taps the 1-wire io line to steal it's power.  This
is connected to a mmbd1n4148 mounted on a sot-23 breakout.  This diode connects to the .1MFD capacitor, which 
is the power source for the reed-sensor switch.  This power is passed back to the ds2406 pio-b through a
470K resistor.  The sensor reed switch is connected from pio-b to ground, so that an open reading reads
the voltage present as a '1', and if the switch is closed, it reads as a '0'.  