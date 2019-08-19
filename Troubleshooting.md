If you are able to compile the firmware but the ledstrip is not blinking at all it might be because the pinout of the ledstrip is different.

Unfortunately there is no standard for ledstrips pinout and the come in all possible different configurations.

First make sure VCC and GND are correct.

When you turn on the batterypack the blue led on the ESP should flash briefly.

Next check that the ledstrips C and D pins are connected to the board at the right pins.

If Clock and Data are swapped, this is no problem, just declare the pins accordingly

#define DATAPIN    14

#define CLOCKPIN   13
