The following is a high level overview of how the various components of the network operate.

This first diagram shows a few components of a robot we will call GuardianBot. GuardianBot is responsible for the overall well being of another human.

[[images/guardianbot-components.png]]

The brain is obviously the central controller for all bots. A bot will have sensors to receive information from the environment and these are connected to the brain. This bot will be instilled with an initial knowledge base, covering subjects such as general rules for taking care of a human. You will also notice the Laws component. I haven't yet formalized how I am going to implement this, but its purpose is to enforce the [Three Laws of Robotics](https://en.wikipedia.org/wiki/Three_Laws_of_Robotics) as per Isaac Asimov.

ChairBot is next, and I envision this bot to be in the form of hardware on the wheelchair. ChairBot's main responsibility is to deliver its passenger safely to requested destinations.

[[images/chairbot-components.png]]

This next diagram explains how a [Tobii](http://www.tobiidynavox.com/) device would allow the user to interact with various entities in the network.

[[images/tobii-components.png]]

There are different methods for interacting with the Tobii: keyboard, mouse and eye tracking. By selecting objects on the screen, the Tobii produces computer generated speech. This audio can then be picked up by a human, of course, or a bot with an audio sensor and a natural language processing agency. If the ChairBot were not to have an audio sensor, an interface would need to be developed that allows the Tobii to communicate with ChairBot via software.

We now describe a few scenarios of how the Tobii would interact within the network.

To be continued...