# Description

The software for the Particle photon can be broken down into three components: data collection, data publishing, and environment state management. 

Data Collection: There are three devices used to collected data: DHT11 humidity sensor, OpenScale sensor, meat probe sensor. Most data is parsed after receiving it through Serial with the exception being the DHT11 sensor. 

Data Publishing: Data is transmitted to AWS through Particle Cloud using a webhook. The webhook format may be found in the webhook directory [here](https://github.com/FirstBuild/DryAgeMeat/tree/master/webhook). More details about how Particle webhooks are constructed and handled are found in the [Particle References](https://docs.particle.io/reference/webhooks/#webhook-properties).

Environment State Management: There are three environmental variables to manage with an additional three devices that are dependent with them: humidity, ambient temperature, and door state. 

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