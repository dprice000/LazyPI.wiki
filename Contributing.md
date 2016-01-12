## Intro
Currently the project needs people to mimic the structure of AFElement throughout the different controller types. Follow the structure of hiding the main constructor and using a nest factory that creates the instance. An interface will gather data from the service it is connected to and use the factory to create the final object. Users should have no direct interactions with the service they are using.

## Key Concepts
**Instance Objects** - those objects which reference a specific instance will simply use the singular form of the controller it exposes. (ex. AFElement) These objects will resemble those found in the AF SDK.

**Static Methods** - Each controller object will have static methods exposed to allow for searching for instances of a given object.

**Service Interface** - the interfaces for interacting with a service. In the future these interfaces can be implemented to work with a variety of service types.