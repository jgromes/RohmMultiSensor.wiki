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