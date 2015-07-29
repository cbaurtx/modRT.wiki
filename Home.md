#The modRT Wiki
## Serial communication
Header J1 of the Xmega Xplained board is reserved for modbus communication. Modbus status LEDs are connected to J1 as well. Pins 1 and 2 are left open so users can still use the I2C interface for their purposes.
### Serial communication hardware: RS485
![Schematic of RS485 interface](https://github.com/cbaurtx/modRT/blob/master/FreeRTOSatxmega256a3bu/modbus/hardware/rtmodrs485.png)

There are two 9pin subd connectors so setting up a RS485 bus is easy. All devices are connected in a daisy chain. The first and the last device need to terminate and bias the bus. For details refer to [wikipedia article RS485](https://en.wikipedia.org/wiki/RS-485).
Please note that RS485 hardware was not tested.

### Serial communication hardware: RS232
![RS232 interface for](https://github.com/cbaurtx/modRT/blob/master/FreeRTOSatxmega256a3bu/modbus/hardware/rtmodrs232.png)

With RS232 communication is limited to one slave and there is only one 9 pin subd connector.
For details on RS232 refer to [Wikipedia RS232](https://en.wikipedia.org/wiki/RS-232) and [Wikipedia serial port](https://en.wikipedia.org/wiki/Serial_port#Pinouts).

## Packet driver
Great attention was paid to the modbus timing specifications. To guarantee that the slave messages are
sent without interruptions I use the DMA controller of the Xmega. During reception  


