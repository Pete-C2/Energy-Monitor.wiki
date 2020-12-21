Welcome to the Energy-Monitor wiki!

This code is intended to determine the capacity of rechargeable batteries. My intention is for car batteries and 12V sealed lead acid batteries. The current monitor is not accurate for low currents (e.g. AA NiMH type rechargeable batteries).

Explanations are in the code. Circuit diagram included for version 2. Note that the circuit diagram includes other functionality not needed for the hardware monitor (two temperature sensors and I²C connection).

I have calibrated my hardware against a multimeter for both voltage and current. My values are included in the code so you will either want to remove the calibration (and accept any error with your hardware) or calibrate specifically for your hardware.

CAUTION: For hardware version 1, always power the Raspberry Pi before connecting the external battery and disconnect the battery before powering down the Raspberry Pi. Hardware version 2 overcomes that limitation by using two relays.

When using as a battery charger an external power supply must be set to the correct voltage and current limit to charge the battery. The energy supplied will be measured with charge cut-off when the current has reduced or when a time-out is reached (whichever occurs first).

Below is a photo of the circuit board (hardware version 1). At the top is the current sensor. It's a surface mount component - I've used fine wires to connect to the four pins on one side of the IC. The current monitor side is soldered to thick wires (sufficient to take the 5A max current). These are secured to one of the mounting holes of the prototyping HAT board to prevent them mechanically stressing the IC pins. At the bottom is the transistor to drive the relay board.

![Circuit Board photo](https://github.com/Pete-C2/Energy-Monitor/blob/master/Circuit/Circuit%20board.jpg)