Welcome to the Energy-Monitor wiki!

This code is intended to determine the capacity of rechargeable batteries. My intention is for car batteries and 12V sealed lead acid batteries. The current monitor is not accurate for low currents (e.g. AA NiMH type rechargeable batteries).

Explanations are in the code. Possibly I will add a circuit diagram later.

I have calibrated my hardware against a multimeter for both voltage and current. My values are included in the code so you will either want to remove the calibration (and accept any error with your hardware) or calibrate specifically for your hardware.

CAUTION: Always power the Raspberry Pi before connecting the external battery and disconnect the battery before powering down the Raspberry Pi