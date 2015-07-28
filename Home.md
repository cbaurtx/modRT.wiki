#The modRT Wiki

## Serial communication hardware: RS485
![Schematic of RS485 interface](https://github.com/cbaurtx/modRT/blob/master/FreeRTOSatxmega256a3bu/modbus/hardware/rtmodrs485.png)

Header J1 of the Xmega Xplained board is reserved for modbus communication. Modbus status LEDs are connected
to J1 as well. Pins 1 and 2 are left open so users can still use the I2C interface for their purposes.
There are two 9pin subd connectors so setting up a RS485 bus is easy. All devices are connected in a daisy chain. The first and the last device need to terminate and bias the bus. For details refer to [wikipedia article RS485](https://en.wikipedia.org/wiki/RS-485).

Please note that RS485 hardware was not tested.




