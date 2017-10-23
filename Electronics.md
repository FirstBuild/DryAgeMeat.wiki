# Description

The electronics called for complete control of the refrigerator, which includes the compressor and fan. Additional peripherals were added and are listed as follows:

- **Humidity Sensor (DHT11)**: Provides ambient temperature (F) and relative humidity (%) readings of the environment.
- **Relay (Compressor)**: On/off controls to the refrigerator compressor for cooling.
- **Relay (Fan)**: On/off controls to the refrigerator fan for air circulation.
- **Lights (Neopixels)**: RGB LEDs for various degrees of lighting in the refrigerator.
- **Weight Sensor (OpenScale sensor)**: A weight sensor (lbs.) to weigh the meat load over time and also provides ambient temperature. 
- **Probe (Thermistor/PSOC)**: The meat probe (thermistor) sends its voltage readings to a PSOC, which then sends this temperature (F) reading over serial to the Particle Photon.


## System Block Diagram

                                                             +--------------+
                                             +-------------->|LEDs_Neopixels|
             +----------------+              |               +--------------+
             |Relay_Compressor+-----------+  |
             +----------------+           |  |
                                          |  |   (Serial TX) +-----------------+
                                          |  | +-------------+OpenScale Weight |
             +----------+                 v  | v             |Sensor           |
             | Relay_Fan+-------------->+-+--+-+             |-----------------|
             +----------+               |Photon|             |- Ambient Temp.  |
                                        +---+--+             |- Weight in lbs. |
                                        ^   ^  ^             +-----------------+
             +-------------+            |   |  |
             | Switch_Door +------------+   |  |
             +-------------+                |  | (Serial TX) +-----------------+
                                            |  +-------------+Probe_Temp (PSOC)|
                                            |                |-----------------|
             +------------------------+     |                | - Meat Temp.    |
             | Humidity_Sensor_DHT11  +-----+                +-----------------+
             |------------------------|
             |  - Humidity (Rel. Hum.)|
             |  - Ambient Temp.       |
             +------------------------+