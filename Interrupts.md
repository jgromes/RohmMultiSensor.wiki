Most I2C sensors in this library have hardware interrupt support. To use them properly, you will have to set up correctly both the shield (the hardware) and the library (the software).

## Hardware Setup
Before you can use the interrupts in code, you have to connected the sensor interrupt pin (usually marked `INT` or `DRDY`) to the external interrupt pin on Arduino. The shield has 2-row pin headers on one side, marked J3, J4 and J16.

* J3 - connection to Arduino interrupt 0 (digital pin 2)  
* J4 - connection to Arduino interrupt 1 (digital pin 3)  
* J16 - enabling external pull-up for certain sensors

<img src="https://github.com/jgromes/RohmMultiSensor/blob/master/extras/doc/png/Interrupts_0.png" height="60%" width="60%">

In the kit, there are two types of sensors:

1. Sensors with CMOS-type output. This is the case with KX022-1020 and BM1422GMV. To connect the sensor interrupt to Arduino, you will have to short INTR pins on J3 or J4. J16 will remain unshorted. The correct pin headers for these sensors are marked red in the pictures on this page.

2. Sensors which require external pull-up. The sensors that use these interrupts are BH1745NUC and RPR-0521RS. To connect them, you will have to short INT pins on J3 or J4 and the corresponding INT pins on J16, to enable the external pull-up. The correct pin headers for these sensors are marked blue in the pictures on this page.

When you want to use interrupt for a specific sensor, first you will have to determine, which type of sensor you are using. Then, insert the sensor to one of the I2C slots. Finally, short the correct pins on J3 to use Arduino interrupt 0 (or J4 to use Arduino interrupt 1). The mapping is:

* INTR1 and INT1 are connected to I2C_1  
  <img src="https://github.com/jgromes/RohmMultiSensor/blob/master/extras/doc/png/Interrupts_1.png" height="40%" width="40%">  

* INTR2 and INT2 are connected to I2C_4  
  <img src="https://github.com/jgromes/RohmMultiSensor/blob/master/extras/doc/png/Interrupts_2.png" height="40%" width="40%">  

* INTR3 and INT3 are connected to I2C_2  
  <img src="https://github.com/jgromes/RohmMultiSensor/blob/master/extras/doc/png/Interrupts_3.png" height="40%" width="40%">  

* INTR4 and INT4 are connected to I2C_5  
  <img src="https://github.com/jgromes/RohmMultiSensor/blob/master/extras/doc/png/Interrupts_4.png" height="40%" width="40%">  

* INTR5 and INT5 are connected to I2C_3  
  <img src="https://github.com/jgromes/RohmMultiSensor/blob/master/extras/doc/png/Interrupts_5.png" height="40%" width="40%">  

## Software Setup
The library interrupt setting follows the same basic principle for every sensor. When creating a new sensor class instance, you can either provide interrupt number, leave a blank or disable interrupts for sensor on which they are optional. The interrupt number is a keyword in the library, use `INT_0` for Arduino interrupt 0 or `INT_1` for Arduino interrupt 1. If you want to disable interrupts for that sensor, use the keyword `INT_NONE`. If you do not provide anything, it will default to `INT_NONE`!

The second step is to create an interrupt service routine (ISR) in the Arduino sketch. ISR a short function that is called each time the interrupt is activated. It takes no arguments, shouldn't return anything and should be as fast as possible. Examples of this are in the `examples` folder included with the library.

With this setup, the measurement is the same as without interrupts: call the `.measure()` method and if it returns 0, the public measurement variables were updated. The only difference is that when using interrupts, `.measure()` method can sometimes return 1 if you try to read new values before the interrupt actually arrives. This means that the stored values are from the previous measurement. You can check what `.measure()` returns and only use the values if the returned value is 0. This allows you to use more than one interrupt-driven sensor, which was not possible in the previous versions of this library.

## Notes
1. BM1422GMV requires interrupts to work. If you try to use the sensor without setting the interrupts, all measurements will read 0 for all axes. If you are observing this behavior, make sure that the interrupts are set up properly, i.e. try to run the example code for BM1422GMV.
2. There are two major types of interrupts: interrupts that signal new data are ready, and interrupts based on specific events (for example when the sensor reads value above a set threshold). The former is currently implemented on BM1422GMV (required) and on KX022-1020 (optional). The latter is not yet implemented for any sensor.