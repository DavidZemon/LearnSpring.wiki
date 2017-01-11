# Instructions
Finish converting the project to use Java configuration.

## Step 1
Add the beans listed below into MainConfig.java.
* scanner
* randomNumberGenerator
* pokemonDao
* pokemonLocationDao
* pokemonFactory

## Step 2
Add the Gameboard bean. This bean requires a size to be imported from our properties file.
* Use @Value("${default-map-size}") final String size
* Import the properties by adding @PropertySource("classpath:common.properties")

## Step 3
Remove the @ImportResource("classpath:spring-context.xml") and delete the XML file.

## Step 4
Run MainConfig.java and fix any issues that might come up.