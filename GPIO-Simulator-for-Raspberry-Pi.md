Welcome to the GPIO_Simulator wiki!

# # INTRODUCTION TO BCM2835 ARM PERIPHERALS:

* 54 general-purpose GPIO (I/O)lines split into two banks. 
* GPIO peripheral has 3 dedicated interrupt lines. 
* These lines are triggered by the setting of bits in the event detect status register.
* GPIO has 41 registers:  All 32-bit each

# PINS:
* Pins are either power points or GPIO
* POWER pins are hard wired to 0V (GND), +3V3 or +5V. This cannot be changed.
* GPIO pins can be set to either an input or an output
* Inputs read a digital value into the Raspberry Pi, for example pressing a switch
* Output send a digital value out from the Raspberry Pi, for example switching an LED ON/OFF

For more details on chip refer https://www.raspberrypi.org/app/uploads/2012/02/BCM2835-ARM-Peripherals.pdf

Simulator looks like below:
[[Initial.png]]

