# Integrate with Spring XML
This lab is intended to give you practice configuring your application using Spring. In the previous demo, you were shown how to extract a variable to a properties file, and a bean was created for the RandomNumberGenerator and is now being loaded in Main. Configure the remaining beans listed in Main.



## Instructions
1. Configure PokemonDao and PokemonLocationDao beans.
  * Inside spring-context.xml, create beans for your pokemonDao and pokemonLocationDao.
  * Inside of Main, use context.getBean(...) to get the beans for those classes
  * Verify that you can still run the Main method
* Configure the PokemonFactory bean.
  * Notice that this one requires a constructor arg. Create the bean inside the configuration file.  You need to add an ID to your RandomNumberGenerator bean so that you can reference it in your constructor arg.
  * Run the Main method again. If it can start up, we're good.
* Configure the Gameboard bean.
  * Notice that this bean has more constructor args. Add an ID to beans which you need to reference and create the Gameboard bean. 
  * Add the context.getBean method in Main and verify that you can still run the application
  * Notice you now have unused variables in your Main method. Go ahead and remove them.
* Configure the Scanner bean
  * The scanner bean requires a constant value System.in. You can use the following.
  ```
  <bean class="java.util.Scanner">
      <constructor-arg>
          <util:constant static-field="java.lang.System.in"/>
      </constructor-arg>
  </bean>
  ```
  * Update the Main class to use context.getBean() to load the scanner. You can now remove your declaration of the input variable since that is no longer used
  * Verify you can still run your Main class.
* Configure the Printstream bean
  * This is configured in the same way as the Scanner bean
* Configure the HumanInterface bean.
  * Create your bean in the Spring XML file, and add IDs to any beans we need to reference
  * Clean up the Main method. Within the try block, you only need to get the HumanInterface bean and call the run method on that. Verify that you can still run the Main method.
  * Your final result should look like this
  ```
  public static void main(final String... args) {
    try (ClassPathXmlApplicationContext context = new ClassPathXmlApplicationContext("spring-context.xml")) {
      context.getBean(HumanInterface.class).run();
    }
  }
  ```

