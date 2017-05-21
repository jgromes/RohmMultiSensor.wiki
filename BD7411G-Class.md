* Public member variables:
  * `bool BD7411G::mf` Magnetic field presence.  

* Public member functions:
  * `BD7411G::BD7411G(uint8_t pin)` The default constructor.
  
    `pin = 0` Default value, this is the Arduino digital pin the GPIO header on the shield is connected to (D0).
  
  * `uint8_t BD7411G::init(void)` The initialization function. Returns 0 on successful initialization, 1 on failure.
    
  * `uint8_t BD7411G::measure(void)` The measurement function. Returns 0 if the public measurement variable was successfully updated, 1 if not.