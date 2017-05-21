* Public member variables:
  * `bool ML8511A::uv` UV radiation intensity in mW/cm^2  

* Public member functions:
  * `ML8511A::ML8511A(uint8_t position)` The default constructor.
  
    `position = ANALOG_1` Default value, in case the sensor is connected to ANALOG_1 pin header on the shield.  
    `position = ANALOG_2` In case the sensor is connected to ANALOG_2 pin header on the shield.
  
  * `uint8_t ML8511A::init(void)` The initialization function. Returns 0 on successful initialization, 1 on failure.
    
  * `uint8_t ML8511A::measure(void)` The measurement function. Returns 0 if the public measurement variable was successfully updated, 1 if not.