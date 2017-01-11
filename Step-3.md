# Instructions
Finish converting the project to use Java configuration.

## Step 1
Add the beans listed below into MainConfig.java.
1. Scanner
2. randomNumberGenerator
3. pokemonDao
4. pokemonLocationDao
5. pokemonFactory

## Step 2
Add the Gameboard bean. This bean requires a size to be imported from our properties file.
* Use @Value("${default-map-size}") final String size
* Import the properties by adding @PropertySource("classpath:common.properties")

## Step 3
Remove the @ImportResource("classpath:spring-context.xml") and delete the XML file.