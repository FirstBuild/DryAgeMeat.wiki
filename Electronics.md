# Description

The electronics called for complete control of the refrigerator, which includes the compressor and fan. Additional peripherals were added and are listed as follows:

- **Humidity Sensor (DHT11)**: Provides ambient temperature (F) and relative humidity (%) readings of the environment.
- **Relay (Compressor)**: On/off controls to the refrigerator compressor for cooling.
- **Relay (Fan)**: On/off controls to the refrigerator fan for air circulation.
- **Lights (Neopixels)**: RGB LEDs for various degrees of lighting in the refrigerator.
- **Weight Sensor (OpenScale sensor)**: A weight sensor (lbs.) to weigh the meat load over time and also provides ambient temperature. 
- **Probe (Thermistor/PSOC)**: The meat probe (thermistor) sends its voltage readings to a PSOC, which then sends this temperature (F) reading over serial to the Particle Photon.
- **Multiplexer (74HC4051)**: The multiplexer switches among the various Serial TX lines from various Serial devices to the Photon's RX pin. This part is sourced from SparkFun and can be found [here](https://www.sparkfun.com/products/13906).


## System Block Diagram

                                                    +--------------+
                                    +-------------->|LEDs_Neopixels|
    +----------------+              |               +--------------+
    |Relay_Compressor+-----------+  |
    +----------------+           |  |
                                 |  |
                                 |  |                 (Serial TX) +-----------------+
    +----------+                 v  |               +-------------+OpenScale Weight |
    | Relay_Fan+-------------->+-+--+-+             v             |Sensor           |
    +----------+               |Photon|     +-------------+       |-----------------|
                               +---+--+<---+| Multiplexer |       |- Ambient Temp.  |
                               ^   ^        | 74HC4051    |       |- Weight in lbs. |
    +-------------+            |   |        +-------------+       +-----------------+
    | Switch_Door +------------+   |                ^
    +-------------+                |                |
                                   |                | (Serial TX) +-----------------+
                                   |                +-------------+Probe_Temp (PSOC)|
    +------------------------+     |                              |-----------------|
    | Humidity_Sensor_DHT11  +-----+                              | - Meat Temp.    |
    |------------------------|                                    +-----------------+
    |  - Humidity (Rel. Hum.)|
    |  - Ambient Temp.       |
    +------------------------+

The block diagram above can be found [here](http://stable.ascii-flow.appspot.com/#Draw6095116305947260765/163830650).

[[https://github.com/FirstBuild/DryAgeMeat/blob/master/docs/imgs/Overall_Layout.jpg|alt=circuit]]

## Components

### Humidity Sensor (DHT11)

The [DHT11](http://wiki.seeed.cc/Grove-TemperatureAndHumidity_Sensor/) sensor operates at 3.3v within the circuit, and as such a dedicated 3.3v wire from the Particle Shield Shield powers a spliced wire in the 4 wire Grove connector. Due to the nature of the sensor, a direct connection between the sensor and the Particle photon is required because both the onboard TXB0108PWR voltage translator and 74ABT125 buffer disrupted or impeded communication.

The sensor is powered at 3.3v as opposed to 5v because pin A1 on the Photon is **NOT** 5V tolerant.

The library used for this functionality can be found [here](https://github.com/piettetech/PietteTech_DHT), however it should be noted that it's licensed as GPL v3.

### Relay (Compressor)

A [Grove relay](https://www.seeedstudio.com/Grove-Relay-p-769.html) is used to drive the compressor. At this time of development (10-24-17), a 'wine chiller' refrigerator was retrofitted for this prototype. It is assumed that the two wires attached to the relay terminals are to line and the compressor. This can be verified by looking at the circuit diagram shown on the refrigerator. 

The technical document for the aforementioned refrigerator is shown below. 

[[https://github.com/FirstBuild/DryAgeMeat/blob/master/docs/imgs/Refrigerator_Technical.jpg|alt=technical]]

The schematic for the compressor is shown below.

[[https://github.com/FirstBuild/DryAgeMeat/blob/master/docs/imgs/Compressor_Schematic.jpg|alt=compressor]]

### Relay (Fan)

A [Grove relay](https://www.seeedstudio.com/Grove-Relay-p-769.html) is used to drive the fan. The fan operates at 12v with an approximate current draw of 150~ mA. The wiring for the fan, relay, and power is shown in the [following block diagram](http://stable.ascii-flow.appspot.com/#Draw6791600405368501657/258445325).





                                                       +--------------------+
                                                       |     Particle Shield|
              +--------------+                         |              Shield|
              |   Relay      |                         +--------------------+
              |--------------|          +--------------+ 12v VIN            |
              |      NO      |+---------+              |                    |
              |              |                         |                    |
              |      COM     +------+       +----------+ GND                |
              +--------------+      |       |          +--------------------+
                                  +-+-------+--+
                                  |12v     GND |
                                  |            |
                                  |------------|
                                  |    Fan     |
                                  +------------+

### Lights (Neopixels)

A Neopixel led strip was used for lighting. 5V and GND is independently provided via a 5V 4A power supply.

The library used to drive the Neopixels can be found [here](https://github.com/technobly/Particle-NeoPixel).

It is important to note that this library is licensed as LGPL.

The TXB0108PWR voltage translator on the Particle Shield Shield is sufficient in translating 3.3v communication from the Photon to the 5v Neopixel data lines.  

### Weight Sensor (OpenScale)

OpenScale is an open source, all-in-one solution for measuring load on various load cells. A detailed explanation can be found [here](https://learn.sparkfun.com/tutorials/openscale-applications-and-hookup-guide?_ga=2.229212636.192980314.1504280652-889343761.1503517225). The Photon receives data via Serial through the 74HC4051 multiplexer. The RX line from the OpenScale board is tied to TX from the Particle Shield Shield.

Note: Two other wires are tied to the TX line from the Particle Shield Shield. This is to simplify wiring to and from the collection of serial devices. 

The TX line from the OpenScale board leads to the multiplexer, which leads to an input pin on the Particle Shield Shield. 

There are four load cells soldered onto the OpenScale board, specifically on the 'Combinator' area of the board. Resistive load is measured holistically, meaning that the combined load cell resistances is used to when calculating weight. This leads to variances in weight accuracy even after calibration, especially if the object in question is not placed **exactly** where the calibration weight was previously placed. 

Amplifying and calculating each load cell individually would eliminate this problem mentioned above. At this time, that solution has not been implemented. 

Note: The BaudRate is set to 57600. 

Data is sent serially from the OpenScale board in the following format.

Timestamp (ms), weight (lbs), weight unit (kg/lbs), ambient temp.

### Probe (Thermistor/PSOC)

The meat probe is a GE Appliances standard part. A Cypress PSOC has been programed to send a temperature (F) reading over Serial at a 57600 baud rate every 500ms. The code may be found [here](https://github.com/FirstBuild/DryAgeMeat/tree/master/PSOC_Config).

Note: This programed in a Windows environment.

Similar to the weight sensor, the RX line from the PSOC is tied to the TX line from the Particle Shield Shield. The TX line from the PSOC is connected to the multiplexer. 

Refer to the Wiring Diagram in the Assembly section for further information about connections.

[[https://github.com/FirstBuild/DryAgeMeat/blob/master/docs/imgs/Probe_PSOC.jpg|alt=psoc]]

### Multiplexer (74HC4051)

This multiplexer switches among the various TX lines from the attached Serial devices. This part is found on [Sparkfun](https://www.sparkfun.com/products/13906).

Refer to the Wiring Diagram in the Assembly section for further information about connections.

[[https://github.com/FirstBuild/DryAgeMeat/blob/master/docs/imgs/Multiplexer.jpg|alt=multiplexer]]
