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