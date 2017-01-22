# Integrate with Spring XML
In the previous demo, a bean called "RandomNumberGenerator" has been created and is being loaded in main. Convert the remaining classes to use Spring.

## Instructions
* Create the beans pokemonDao and pokemonLocationDao first. These should be easiest because they don't require any constructor args. Remove the instantiation of these classes inside main and run Main.java. If it still runs, we're good.
* Create the pokemonFactory bean, remove from main, and then run your class
* Do the same with the Gameboard bean. Create the bean, remove the instantiation from Main.java, and then run it.
  * This bean requires a size. You can use value="${default-map-size}" for populating this.
* Create a bean for the scanner and the printer.
  * The scanner bean requires "util:constant static-field="java.lang.System.in"
  * The printer bean requires "util:constant static-field="java.lang.System.out"
  * With these beans, you can now remove your InputStream, PrintStream, and new Scanner(input) from Main.java
* Create the HumanInterface bean. 
* Your main class can now have just 3 lines of code. It will contain your try statement with "context.getBean(HumanInterface.class).run();"
