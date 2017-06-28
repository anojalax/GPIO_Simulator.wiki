# INTRODUCTION TO BCM2835 ARM PERIPHERALS:

* 54 general-purpose GPIO (I/O)lines split into two banks. 
* GPIO peripheral has 3 dedicated interrupt lines. 
* These lines are triggered by the setting of bits in the event detect status register.
* GPIO has 41 registers:  All 32-bit each
* [More Details](https://github.com/anojalax/GPIO_Simulator/blob/master/GPIO.pptx)

# Pin Details:
* Pins are either power points or GPIO
* POWER pins are hard wired to 0V (GND), +3V3 or +5V. This cannot be changed.
* GPIO pins can be set to either an input or an output
* Inputs read a digital value into the Raspberry Pi, for example pressing a switch
* Output send a digital value out from the Raspberry Pi, for example switching an LED ON/OFF

For more details refer [BCM2835 ARM Peripherals](https://www.raspberrypi.org/app/uploads/2012/02/BCM2835-ARM-Peripherals.pdf)

To have a better understanding of this project, Please read [TOS on QEMU](https://github.com/yeqingyan/tos_tos/wiki/Guide-to-compile-install-TOS-on-QEMU) authored by [Alan Yan](https://github.com/yeqingyan)

Simulator looks like below:
[[https://github.com/anojalax/GPIO_Simulator/blob/master/RunTime.png]]

# Coding Pi in C:
   I assume that the reader have a little knowledge on Operating System. The [file](https://github.com/anojalax/tos_tos/blob/master/source/gpio.c) can be edited as per your desire to reflect changes in the simulator.

Sample Code:

    void gpio_test() 
    {
        set_gpio_function(GPIO_PIN(2), GPIO_INPUT);
        set_gpio_function(GPIO_PIN(17), GPIO_OUTPUT);
        set_gpio(GPIO_PIN(2), GPIO_LOW);
        set_gpio(GPIO_PIN(17), GPIO_LOW);

       while (1) 
       {
	    if (read_gpio(GPIO_PIN(2)))
	       set_gpio(GPIO_PIN(17),GPIO_HIGH);
	    else
	       set_gpio(GPIO_PIN(17),GPIO_LOW); 
       }
    }

# Building the code:
[Makefiles](https://github.com/anojalax/tos_tos/blob/master/Makefile) are already provided. Just use make command in the terminal.

# Run the Code:
   Since the connection between [QEMU](https://github.com/yeqingyan/tos_tos/wiki/Guide-to-compile-install-TOS-on-QEMU) is through socket TCP/IP, We have assigned QEMU to be the client and the GPIO Simulator as Server. So get the Simulator run first and later run the script file to run the virtualizer.

     ~/qemu-tos/arm-softmmu/qemu-system-arm -s -M raspi -cpu arm1176 -kernel kernel.img -device usb-kbd -monitor stdio

You can simply use  ./gpio.sh in the terminal referring to the [script file](https://raw.githubusercontent.com/anojalax/tos_tos/master/gpio.sh)

On the terminal window of QEMU type gpio (I have used the name gpio for the process that initializes gpio functioning)

Simulator gets updated with the inputs from files in OS.
[[https://github.com/anojalax/GPIO_Simulator/blob/master/Initial.png]]



 