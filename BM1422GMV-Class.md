* Public member variables:
  * `float BM1422GMV::x` X-axis magnetic induction in uT.  
  * `float BM1422GMV::y` Y-axis magnetic induction in uT.  
  * `float BM1422GMV::z` Z-axis magnetic induction in uT.

* Public member functions:
  * `BM1422GMV::BM1422GMV(uint8_t intNum, uint8_t address)` The default constructor.
  
    `address = BM1422GMV_DEVICE_ADDRESS_L` Default value, the default I2C address.  
    `address = BM1422GMV_DEVICE_ADDRESS_H` The sensor I2C adress in case the pin ADDR is set to HIGH.  
    `intNum = INT_NONE` Default value, disable interrupts for this sensors. This setting is not allowed for this sensor!  
    `intNum = INT_0` The connected Arduino interrupt is interrupt 0. Note that this is NOT the Arduino pin number!  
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