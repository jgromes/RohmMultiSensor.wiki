# RohmMultiSensor Wiki

## Arduino library for ROHM Sensor Evaluation Kit

DISCLAIMER: This library is provided 'AS IS'. See License for details.

This library is an alternative to the libraries provided by ROHM. See [ROHM webpage](http://www.rohm.com/web/global/sensor-shield-support) for details on the ROHM Sensor Evaluation Kit.

Main purpose of this library is to allow easier, more lightweight interfacing with ROHM sensors.

When using all currently supported sensors with RohmMultiSensor and a simple serial output, the sketch after compilation (for Arduino UNO) uses 20% less program storage space and 30% less dynamic memory that the libraries provided by ROHM need!

Furthemore, RohmMultiSensor is a single library, as opposed to ROHM-provided one-library-per-sensor.

Finally, this library is compliant with Arduino IDE 1.5 specification.

## Supported sensors
The following is a list of currently supported sensors:

* [KX022-1020](http://www.rohm.com/web/global/sensor-shield-support/accelerometer)
* [BM1383GLV](http://www.rohm.com/web/global/sensor-shield-support/pressure-sensor)
* [BM1422GMV](http://www.rohm.com/web/global/sensor-shield-support/magnetic-sensor)
* [RPR_0521RS](http://www.rohm.com/web/global/sensor-shield-support/ps-als-sensor)
* [BH1745NUC](http://www.rohm.com/web/global/sensor-shield-support/color-sensor)
* [BD7411G](http://www.rohm.com/web/global/sensor-shield-support/hall-sensor)
* [BD1020HFV](http://www.rohm.com/web/global/sensor-shield-support/temperature-sensor)
* [ML8511A](http://www.rohm.com/web/global/sensor-shield-support/uv-sensor)
* [BH1790GLC](http://www.rohm.com/web/global/sensor-shield-support/heart-rate-sensor)
