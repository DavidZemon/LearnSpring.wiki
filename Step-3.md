# Instructions
Finish converting the project to use Java configuration.

## Add all the beans
Add the beans listed below into MainConfig.java.
* scanner
* randomNumberGenerator
* pokemonDao
* pokemonLocationDao
* pokemonFactory
* Gameboard
  * This bean requires a size to be imported from our properties file.
  * Use @Value("${default-map-size}") final String size
  * Import the properties by adding @PropertySource("classpath:common.properties")

## Remove the XML
* Remove the @ImportResource("classpath:spring-context.xml")
* Delete the XML file.

## Test your application
Run MainConfig.java and fix any issues that might come up.