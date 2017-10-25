# Assembly

The following diagram depicts the wiring and pinouts of the logic controller. 

**Note:** The pins mapped in the pins below are to the **Particle Shield Shield** NOT to the Photon. Per Particle's [reference documentation](https://docs.particle.io/datasheets/particle-shields/#shield-shield-operation), Arduino shield pins are mapped to bidirectional voltage translator (TXB0108PWR), the output of which maps to the Photon's pins. 

This pin mapping may be found [here](https://docs.particle.io/datasheets/particle-shields/#shield-shield-pin-mapping). 

To avoid confusion when comparing the wiring diagram and the pins listed in the source code, the Particle Shield Shield will be used to describe the connections amongst the various peripherals. Refer to the Particle Shield Shield pin mapping in the hyperlink above for further details. 

## "Main Board" Wiring Diagram

    ---Abbreviations---

    G_5V   -- 5V found on Grove Base Shield, provided by Shield Shield
    G_GND  -- GND found on Grove Base Shield, provided by Shield Shield
    I_5V   -- 5V provided through a dedicated 5V 4A power supply
    I_GND  -- GND provided through a dedicated 5V 4A power supply
    S_3.3V -- 3.3V provided from Particle Shield Shield
    12V_PWR-- 12V power is supplied via an independent 12V 1A power supply
    TX_LINE-- Serial transmit line from Photon


                                                              +-------------------+
                                                              |     Particle      |
                                                              |   Shield Shield   |
                                                              |-------------------|
                                                              | Shield  + Maps To |
                                                              | Shield  | Photon  |
                                                              | Pin...  | Pin...  |
                                                              |-------------------|
                                                              |         |         |
                                                              |         |         |
       G_5V +------+----------------+                         |         |         |
                   |Relay_Compressor+------------------------>|   D4    |   D6    |
      G_GND +------+----------------+                         |         |         |
                                                              |         |         |
                                                              |         |         |
       G_5V +------+---------+             **(1)**            |         |         |
                   |Relay_Fan+------------------------------->|   D8    |   A5    |
      G_GND +------+---------+                                |         |         |
                                                              |         |         |
                                                              |         |         |
       G_5V +------+-------------+         **(2)**            |         |         |
                   | Switch_Door +--------------------------->|   A0    |   A0    |
      G_GND +------+-------------+                            |         |         |
                                                              |         |         |
                                                              |         |         |
                   +------------------------+                 |         |         |
                   | Humidity_Sensor_DHT11  |                 |         |         |
                   |------------------------|                 |         |         |
     S_3.3V +------+  - Humidity (Rel. Hum.)+---------------->|   A1    |   A1    |
                   |  - Ambient Temp.       |                 |         |         |
      G_GND +------+------------------------+                 |         |         |
                                                              |         |         |
                                                              |         |         |
       I_5V +------+--------------+                           |         |         |
                   |LEDs_Neopixels+-------------------------->|   D7    |   D7    |
      I_GND +------+--------------+                           |         |         |
                                                              |         |         |
                                                              |         |         |
       G_5V +------+-------------+                        S0  |   D9    |   A4    |
                   | Multiplexer +----------------------> S1  |   D10   |   D5    |
      G_GND +------+ 74HC4051    |                        S2  |   D11   |   D2    |
                   +-------------+                        Z   |  D0(RX) |  D0(RX) |
                                                              |         |         |
                                                              |         |         |
                                                              |         |         |
                           TX_LINE <-------------------------+|  D1(TX) |  D1(TX) |
                                                              |         |         |
                                                              |         |         |
                                                              +---------+---------+


## Multiplexer Wiring with Peripherals

At the time of this document's creation (10/25/17), the load cells/strain gauges used for the scale are button load cells. More information concerning the part can be found [here](https://learn.sparkfun.com/tutorials/getting-started-with-load-cells). These load cells are **half bridge** Wheatstone bridges. 

                               TX_LINE
                                +                                +-------------+
      +-----------+             |                                | Multiplexer |
      | Load Cell |             |                                |  74HC4051   |
      |-----------|             | RX                             +-------------+
      |      Red  |       +-----+-----------+                    |             |
      |    White  |------+|OpenScale Weight |                    |             |
      |    Black  |       |     Sensor      |      Scale 1       |             |
      +-----------+       |-----------------+------------------->|     Y0      |
               .          |- Ambient Temp.  | TX                 |             |
               .          |- Weight in lbs. |                    |             |
               .          +-----------------+                    |             |
               .                                                 |             |
                                                                 |             |
                                                                 |             |
              I_5V +------+-----------------+                    |             |
                          |OpenScale Weight |                    |             |
             I_GND +------+     Sensor      |      Scale 2       |             |
                          |-----------------+------------------->|     Y1      |
           TX_LINE +------+- Ambient Temp.  | TX                 |             |
                        RX|- Weight in lbs. |                    |             |
                          +-----------------+                    |             |
                                                                 |             |
                                                                 |             |
                                                                 |             |
              I_5V +------+-----------------+                    |             |
                          |Probe_Temp (PSOC)|      Probe         |             |
             I_GND +------+-----------------+------------------->|     Y2      |
                          | - Meat Temp.    | TX                 |             |
           TX_LINE +------+-----------------+                    +-------------+
                        RX

\*\*(1)\*\* - Refer to the fan relay wiring diagram for details. 

\*\*(2)\*\* - The door switch utilizes the input_pullup in the Photon and uses the Normally Open and COM pins. 

## Fan Relay Wiring Diagram

The [following block diagram](http://stable.ascii-flow.appspot.com/#Draw6791600405368501657/258445325) depicts how the 12v fan is wired with the relay. 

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
