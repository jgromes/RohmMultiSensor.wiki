This page contains the entire API reference. Please refer to the examples for working examples on how to use the sensors.

## KX022-1020
  * Public member variables:
    * `float KX022_1020::x` X-axis acceleration in g force.  
    * `float KX022_1020::y` Y-axis acceleration in g force.  
    * `float KX022_1020::z` Z-axis acceleration in g force.

  * Public member functions:
    * `KX022_1020::KX022_1020(uint8_t intNum, uint8_t address)` The default constructor.

      `address = KX022_1020_DEVICE_ADDRESS_L` Default value, the default I2C address.  
      `address = KX022_1020_DEVICE_ADDRESS_H` The sensor I2C address in case the pin ADDR is set to HIGH.  
      `intNum = INT_0` Default value, the connected Arduino interrupt is interrupt 0. Note that this is NOT the Arduino pin number!  
      `intNum = INT_1` The connected Arduino interrupt is interrupt 1. Note that this is NOT the Arduino pin number!  
      `intNum = INT_NONE` Disable interrupts for this sensors. See `/examples/KX022_1020_noInterrupts` for working example that does not use interrupts.
    
    * `uint8_t KX022_1020::init(uint8_t range, uint8_t rate)` The default initialization function without interrupts. Returns 0 on successful initialization, 1 on failure.
    
      `range = KX022_1020_RANGE_4G` Default value, output is in range +-4g.  
      `range = KX022_1020_RANGE_2G` Output is in range +-2g.  
      `range = KX022_1020_RANGE_8G` Output is in range +-8g.  
      `rate = KX022_1020_OUTPUT_RATE_50_HZ` Default value, data output rate is 50 Hz.  
      `rate = KX022_1020_OUTPUT_RATE_<n>_HZ` Other possible data output rates in Hz, see `/sensors/KX022_1020.cpp` for details.

    * `uint8_t KX022_1020::init(void func(void), uint8_t range, uint8_t rate)` The overloaded initialization function for interrupts use. Returns 0 on successful initialization, 1 on failure.
    
      `void func(void)` The interrupt service routine, see [Interrupts](https://github.com/jgromes/RohmMultiSensor/wiki/Interrupts) for details on how to use interrupts. Also, see `/examples/KX022_1020_interrupts` for working examplpe that does use DRDY interrupt.
    
    * `uint8_t KX022_1020::measure(void)` The measurement function. Returns 0 if the public measurement variables were successfully updated, 1 if not.

## BM1383GLV
  * Public member variables:
    * `float BM1383GLV::p` Pressure in hPa.

  * Public member functions:
    * `BM1383GLV::BM1383GLV(uint8_t address)` The default constructor.
  
      `address = BM1383GLV_DEVICE_ADDRESS` Default value, the default I2C address.
    
    * `uint8_t BM1383GLV::init(uint8_t mode, uint8_t avg, uint8_t tempAvg)` The initialization function. Returns 0 on successful initialization, 1 on failure.
  
      `mode = BM1383GLV_CONTINUOUS_200_MS` Default value, continuous measurement mode over 200 ms.  
      `mode = BM1383GLV_<mode_name>` Other possible measurement modes, see `/sensors/BM1383GLV.cpp` for details.  
      `avg = BM1383GLV_AVERAGE_64` Default value, the output value will be an average of 64 measurements.  
      `avg = BM1383GLV_AVERAGE_<n>` Other possible averaging values, see `/sensors/BM1383GLV.cpp` for details.
    
    * `uint8_t BM1383GLV::measure(void)` The measurement function. Returns 0 if the public measurement variable was successfully updated, 1 if not.

## BM1422GMV
  * Public member variables:
    * `float BM1422GMV::x` X-axis magnetic induction in uT.  
    * `float BM1422GMV::y` Y-axis magnetic induction in uT.  
    * `float BM1422GMV::z` Z-axis magnetic induction in uT.

  * Public member functions:
    * `BM1422GMV::BM1422GMV(uint8_t intNum, uint8_t address)` The default constructor.
  
      `address = BM1422GMV_DEVICE_ADDRESS_L` Default value, the default I2C address.  
      `address = BM1422GMV_DEVICE_ADDRESS_H` The sensor I2C adress in case the pin ADDR is set to HIGH.  
      `intNum = INT_0` Default value, the connected Arduino interrupt is interrupt 0. Note that this is NOT the Arduino pin number!  
      `intNum = INT_1` The connected Arduino interrupt is interrupt 1. Note that this is NOT the Arduino pin number!
    
    * `uint8_t BM1422GMV::init(void func(void), uint8_t mode, uint8_t rate, uint8_t output, uint8_t avg)` The initialization function. Returns 0 on successful initialization, 1 on failure.
  
      `void func(void)` The interrupt service routine, see `/examples/BM1422GMV` and [Interrupts](https://github.com/jgromes/RohmMultiSensor/wiki/Interrupts) for details on how to use interrupts.  
      `mode = BM1422GMV_MODE_SINGLE` Default value, single measurement mode.  
      `mode = BM1422GMV_MODE_CONTINUOUS` Continuous measurement mode.  
      `rate = BM1422GMV_OUTPUT_RATE_10_HZ` Default value, data output rate is 10 Hz.  
      `rate = BM1422GMV_OUTPUT_RATE_<n>` Other possible data output rates in Hz, see `/sensors/BM1422GMV.cpp` for details.  
      `output = BM1422GMV_OUTPUT_14_BIT` Default value. Ouput will be 14-bit number.  
      `output = BM1422GMV_OUTPUT_12_BIT` Ouput will be 12-bit number.  
      `avg = BM1422GMV_AVERAGE_4` Default value, the output value will be an average of 4 measurements.  
      `avg = BM1422GMV_AVERAGE_<n>` Other possible averaging values, see `/sensors/BM1422GMV.cpp` for details.
    
    * `uint8_t BM1422GMV::measure(void)` The measurement function. Returns 0 if the public measurement variables were successfully updated, 1 if not.


## RPR_0521RS
  * Public member variables:
    * `uint16_t RPR_0521RS::ps` Proximity value.  
    * `float RPR_0521RS::als` Ambient light value in lx.  

  * Public member functions:
    * `RPR_0521RS::RPR_0521RS(uint8_t address)` The default constructor.
  
      `address = RPR_0521RS_DEVICE_ADDRESS` Default value, the default I2C address.
    
    * `uint8_t RPR_0521RS::init(uint8_t measurementTime, uint8_t ledCurrent)` The initialization function. Returns 0 on successful initialization, 1 on failure.
  
      `measurementTime = RPR_0521RS_MEAS_TIME_100_MS_100_MS` Default value, ambient light sensor (ALS) measurement time is 100 ms, proximity sensor (PS) measurement time is 100 ms.  
      `measurementTime = RPR_0521RS_MEAS_TIME_<als_time>_<ps_time>` Other possible measurement time values, see `/sensors/RPR_0521RS.cpp` for details.  
      `ledCurrent = RPR_0521RS_LED_CURRENT_100_MA` Default value, LED current is 100 mA.  
      `ledCurrent = RPR_0521RS_LED_CURRENT_<n>_MA` Other possible LED current values, see `/sensors/RPR_0521RS.cpp` for details.
    
    * `uint8_t RPR_0521RS::measure(void)` The measurement function. Returns 0 if the public measurement variables were successfully updated, 1 if not.

## BH1745NUC
  * Public member variables:
    * `uint16_t BH1745NUC::r` Red value as a 16-bit integer.  
    * `uint16_t BH1745NUC::g` Green value as a 16-bit integer.  
    * `uint16_t BH1745NUC::b` Blue value as a 16-bit integer.  
    * `uint16_t BH1745NUC::c` Clear value as a 16-bit integer.  

  * Public member functions:
    * `BH1745NUC::BH1745NUC(uint8_t address)` The default constructor.
  
      `address = BH1745NUC_DEVICE_ADDRESS_H` Default value, the default I2C address.  
      `address = BH1745NUC_DEVICE_ADDRESS_L` The sensor I2C adress in case the pin ADDR is set to LOW.
    
    * `uint8_t BH1745NUC::init(uint8_t measurementTime)` The initialization function. Returns 0 on successful initialization, 1 on failure.
  
      `measurementTime = BH1745NUC_MEAS_TIME_160_MS` Default value, measurement time is 160 ms.  
      `measurementTime = BH1745NUC_MEAS_TIME_<n>_MS` Other possible measurement times in ms, see `/sensors/BH1745NUC.cpp` for details.
    
    * `uint8_t BH1745NUC::measure(void)` The measurement function. Returns 0 if the public measurement variables were successfully updated, 1 if not.

## BD7411G
  * Public member variables:
    * `bool BD7411G::mf` Magnetic field presence.  

  * Public member functions:
    * `BD7411G::BD7411G(uint8_t pin)` The default constructor.
  
      `pin = 0` Default value, this is the Arduino digital pin the GPIO header on the shield is connected to (D0).
  
    * `uint8_t BD7411G::init(void)` The initialization function. Returns 0 on successful initialization, 1 on failure.
    
    * `uint8_t BD7411G::measure(void)` The measurement function. Returns 0 if the public measurement variable was successfully updated, 1 if not.

## BD1020HFV
  * Public member variables:
    * `bool BD1020HFV::t` Temperature in degrees Celsius.  

  * Public member functions:
    * `BD1020HFV::BD1020HFV(uint8_t position)` The default constructor.
  
      `position = ANALOG_1` Default value, in case the sensor is connected to ANALOG_1 pin header on the shield.  
      `position = ANALOG_2` In case the sensor is connected to ANALOG_2 pin header on the shield.
  
    * `uint8_t BD1020HFV::init(void)` The initialization function. Returns 0 on successful initialization, 1 on failure.
    
    * `uint8_t BD1020HFV::measure(void)` The measurement function. Returns 0 if the public measurement variable was successfully updated, 1 if not.

## ML8511A
  * Public member variables:
    * `bool ML8511A::uv` UV radiation intensity in mW/cm^2  

  * Public member functions:
    * `ML8511A::ML8511A(uint8_t position)` The default constructor.
  
      `position = ANALOG_1` Default value, in case the sensor is connected to ANALOG_1 pin header on the shield.  
      `position = ANALOG_2` In case the sensor is connected to ANALOG_2 pin header on the shield.
  
    * `uint8_t ML8511A::init(void)` The initialization function. Returns 0 on successful initialization, 1 on failure.
    
    * `uint8_t ML8511A::measure(void)` The measurement function. Returns 0 if the public measurement variable was successfully updated, 1 if not.

## BH1790GLC
  * Public member variables:
    * `int BH1790GLC::ledOn` LED-on data  
    * `int BH1790GLC::ledOff` LED-off data

  * Public member functions:
    * `BH1790GLC::BH1790GLC(uint8_t address)` The default constructor.
  
      `address = BH1790GLC_DEVICE_ADDRESS` Default value, the default I2C address.
  
    * `uint8_t BH1790GLC::init(uint8_t readCycle, uint8_t ledCurrent)` The initialization function. Returns 0 on successful initialization, 1 on failure.
  
      `readCycle = BH1790GLC_RCYCLE_32_HZ` Default value, this is the maximum frequency at which you can access the data (32 Hz).  
      `readCycle = BH1790GLC_RCYCLE_64_HZ` 64 Hz data access frequency. See Tips and Tricks for details.  
      `ledCurrent = BH1790GLC_LED_CURRENT_6_MA` Default value, the current for the LED diodes is 6 mA.  
      `ledCurrent = BH1790GLC_LED_CURRENT_<n>_MA` Other possible values in mA, see `/sensors/BH1790GLC.cpp` for details.
    
    * `uint8_t  BH1790GLC::measure(void)` The measurement function. Returns 0 if the public measurement variables were successfully updated, 1 if not.
  