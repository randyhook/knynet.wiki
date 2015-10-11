#Sensor Overview

Robots contain components to sense their environment, collectively classified as sensors. All incoming sensor data is packaged as an instance of the SensoryData class. In this way, the Brain class can handle each kind of data (audio, visual, etc.) in a standard manner.

[[images/sensing-the-environment.png]]

The diagram depicts one audio and one visual sensor, but in reality this can be several more sensors and several more sensor types. Each sensor passes on the data it perceives to the bot's SensoryProcessor. The SensoryProcessor is not part of the Brain. It's job is to queue the data and package it as SensoryData which it then passes on to the Brain. As mentioned before, this allows the Brain to handle all incoming sensor data in a standard way.

Also note that SensoryProcessor is not part of the individual sensor units. In this way, existing sensors on the market may be used and we let our software manipulate the data that is output from them.