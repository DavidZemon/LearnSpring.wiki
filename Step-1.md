# Create a small application without Spring
This first lab is simply a demonstration of the mess produced by dependency injection. We start with a basic "Hello World!" program and build a small application without Spring.

## Instructions
The demo will walk you through development of a simple program which which will create and spawn Pokemon on a map.
* The following POJOS will be created and used within the application.
  * Pokemon POJO will contain information about Pokemon (id, hp, attack)
  * PokemonLocation POJO will contain whereabouts for each Pokemon (x and y coordinates, pokemon Id)
* Several classes will be implemented for storing and using this data
  * RandomNumberGenerator will return a random integer value
  * PokemonFactory will use the RandomNumberGenerator to generate hp and attack values
  * PokemonDao will be used to store and retrieve Pokemon
  * PokemonLocationDao will be used to store and retrieve Pokemon location information
  * Gameboard will use the PokemonFactory and DAOs to spawn Pokemon at various locations
  