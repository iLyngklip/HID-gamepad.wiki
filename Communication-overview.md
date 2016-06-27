To start out with, we need to identify the interfaces between the sub-systems and define what the data-structure should be.
We divide the system into three sub-systems:
* IO-MCU
* USB-MCU
* PC

These 3 systems interact as shown here:

![diller](https://github.com/iLyngklip/HID-gamepad/blob/master/Illustrations/ComsOverview.png)



### IO-MCU
This is the one who handles all of the hardware. It's job is to read and report the different positions of pot-meters etc. It is also the one with the most memory, so if you want to make fancy LED-lighting, this is where you'll do it.
As described !!! HERE !!! I use an atmega2560 for this purpose.

## USB-MCU
This MCU handles the communication with the 