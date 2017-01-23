# Migration to Java Config
The purpose of this lab is to teach you how to use Java Config. One bean has already been converted for you. Convert the remaining beans to Java Config and delete the XML.

## Instructions
1. Add the beans listed in the recommended order below into MainConfig.java.
   * scanner
   * randomNumberGenerator
   * pokemonDao
   * pokemonLocationDao
   * pokemonFactory
   * Gameboard
     * This bean requires a size to be imported from our properties file.
     * Use `@Value("${default-map-size}")` final String size
     * Import the properties by adding @PropertySource("classpath:common.properties")
2. Remove the XML configuration file and the reference to it
   * Remove the @ImportResource("classpath:spring-context.xml")
   * Delete the XML file.

3. Test your application
   * Run MainConfig.java and fix any issues that might come up.