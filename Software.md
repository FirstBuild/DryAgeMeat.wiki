# Description

The software for the Particle photon can be broken down into three components: data collection, data publishing, and environment state management. 

Data Collection: There are three devices used to collected data: DHT11 humidity sensor, OpenScale sensor, meat probe sensor. Most data is parsed after receiving it through Serial with the exception being the DHT11 sensor. 

Data Publishing: Data is transmitted to AWS through Particle Cloud using a webhook. The webhook format may be found in the webhook directory [here](https://github.com/FirstBuild/DryAgeMeat/tree/master/webhook). More details about how Particle webhooks are constructed and handled are found in the [Particle References](https://docs.particle.io/reference/webhooks/#webhook-properties).

Environment State Management: There are three environmental variables to manage with an additional three devices that are dependent with them: humidity, ambient temperature, and door state. 

Remote Device Control: Coming soon....

## Block Diagram




                                                            AWS

          +-------------------+                    +-------------------+
          |                   |                    |                   |
          |  Particle Cloud   +------------------->|    API Gateway    |
          |                   |                    |                   |
          +-------------------+                    +--+-------------+--+
                   ^                                  |             |
                   |                                  |             |
              +----+-----+                            v   Lambda    |
              |          |            +--------------------+  +-----v-----------------+
              |  Photon  |            |  DryAgerController |  | DryAgerDataProcessing |
              |          |            +--------+-----------+  +---------+-------------+
              +----------+                     |                        |
                                               |                        |
                                               |                        |
                                               v         DynamoDB       v
                                        +------------------+   +---------------+
                                        |  DryMeatControl  |   |  DryMeatData  |
                                        +------------------+   +---------------+

The system block diagram may be accessed [here](http://stable.ascii-flow.appspot.com/#Draw4484664420591611787/1585789023).

## Component Breakdown

### Data Collection

Three peripheral devices are interfaced using Serial communication. Each device sends data over their respective TX lines every 500-800ms or so. The 74HC4051 multiplexer switches between each device when receiving data on the Photon's RX pin (D0). A multiplexer was used in an effort to use only one Serial port instead of two. 

All the devices have their respective RX lines tied together with the Photon's TX pin (D1). This idea assumed that each device would have a serial trigger, such that the Photon would only request data when needed. However, at the time this document has been written (10/25/17), the Photon's TX line is not used. Instead, the peripheral devices sending data periodically was opted due to its simplicity. 

### Data Publishing

There exists a timer called dataTrasmitTimer. Every minute conditional to a nominal WiFi and Particle Cloud connection, the Particle photon would publish a dataset via a webhook. The webhook can be setup via the Particle cli or through the Particle Console Dashboard. 

The format for the dataset is as follows.

{
  "pub_time": "{{PARTICLE_PUBLISHED_AT}}",
  "hmdty": "{{hmdty_data}}",
  "mt_tmp": "{{mt_tmp_data}}",
  "mt_wt": "{{mt_wt_data}}",
  "amb_tmp": "{{amb_tmp_data}}"
}

The webhook contains all the necessary information to forward the dataset under SSL encryption to API Gateway with a required API key. An API key is generated in the AWS console. Currently at the time this document has been written, there is only one key. The format of the webhook is JSON and describes properties need to be populated in the file [here](https://github.com/FirstBuild/DryAgeMeat/tree/master/webhook).

For more information about how webhooks operate in the Particle ecosystem, refer to the [webhook reference manual](https://docs.particle.io/reference/webhooks/#webhook-properties).

When API Gateway receives a POST request packaged with relevant data from Particle Cloud, the API key in the request is validated for authorization. Afterwards, the data is sent to a Lambda function, which processes the data and stores it into the corresponding DynamoDB table. 

### Environment State Management

**Humidity:** Although functionality has not been added, there will soon be hardware feature to increase or decrease the humidity in the refrigerator.

**Ambient Temperature:** Ambient temperature is solely derived from the temperature sensor in the DHT11 part. It should be noted that the range is limited to 0-50C with +/- 2% of error. Although there are other sources of ambient temperature readings, such as the OpenScale board, the DHT11 was selected as the sole source of temperature due to its location behind the control box. 

A filter has been applied to the temperature readings. The formula is as follows. 

newTemperature = (oldTemperatureReading * .9) * (rawTemperatureReading * .1)

Given the previous temperature, only a fraction of the new raw temperature reading is used to create the new temperature.  

**Door State:** If the door is open, the compressor and fan turn off, and the LED lights turn on. If the door is closed, the compressor and fan turn on, and the LED lights turn off.
