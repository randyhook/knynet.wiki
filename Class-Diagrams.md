##Agent and Agency

[[images/class-diagram-agent-and-agency.png]]

##SensoryData and SensoryEncoded

[[images/class-diagram-sensorydata-and-sensoryencoded.png]]

##Simulator Classes

[[images/class-diagram-simulator.png]]

The need for derived simulator classes revolves around the SensoryData class. In the real world, incoming sensor data from the environment will be processed by each sensor and packaged in a SensoryData object.

The SensoryData object will contain data such as audio signals and visual records. The Agent will then pass this data onto the appropriate Agency which will repackage the data as a SensoryEncoded object, consisting of data the network can handle more readily.

We could feed the simulator pre-packaged SensoryData objects, but I am not yet to the point of developing the models for real world environmental data. I am, however, ready to model SensoryEncoded data.

A SimSensoryData class is therefore derived, and it consists of pseudo environmental data. Simulated Agent and Agency classes are then derived so they can handle SimSensoryData. The SimAgents also have an update function, which real world agents would not, since they are updating in real time.

##MemoryObserver

[[images/class-diagram-memoryobserver.png]]

The Simulator needs a way to display messages from activities taking place in several different areas. We make use of the Observer Pattern to get notified of these activities. The Memory in an Agent is used every time the Agent is exposed to any data, therefore, we derive Memory from our Observable class. The Simulator could possibly subscribe to several different kinds of Observables, therefore we derive from MemoryObserver, which lets Simulator know that it is receiving a notification from Memory instead of some other Observable. Thus, if you are a class and subscribe to Memory, you are aware that you will be receiving notifications in your update_from_memory method, filled with Memory specific data.
