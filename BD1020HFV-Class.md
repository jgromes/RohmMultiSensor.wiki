* Public member variables:
  * `bool BD1020HFV::t` Temperature in degrees Celsius.  

* Public member functions:
  * `BD1020HFV::BD1020HFV(uint8_t position)` The default constructor.
  
    `position = ANALOG_1` Default value, in case the sensor is connected to ANALOG_1 pin header on the shield.  
    `position = ANALOG_2` In case the sensor is connected to ANALOG_2 pin header on the shield.
  
  * `uint8_t BD1020HFV::init(void)` The initialization function. Returns 0 on successful initialization, 1 on failure.
    
  * `uint8_t BD1020HFV::measure(void)` The measurement function. Returns 0 if the public measurement variable was successfully updated, 1 if not.