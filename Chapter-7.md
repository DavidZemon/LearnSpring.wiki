# REST Basics
You've just been shown how to write a simple "Hello World" Spring MVC project. The labs in this Chapter will help you understand the basic components in a Spring MVC project.

## Instructions
### Lab 1
1. Implement a method named "reverse" in the HeartbeatController. The method will have one parameter of type String and return type Message. The object returned is simply the input string reversed.
  * Write the unit Test for the method described above.
  * Write the implementation for this method.
* Implement a method named "toUpper" in the HeartbeatController. The method will have one parameter of type Message and return type Message. It will simply convert the input Message to all upper case letters.
  * Write the unit Test for the method described above.
  * Write the implementation for this method.

### Lab 2
1. Create the PokemonController class and test case. The controller should have one "get" method with int parameter "id" and return type Pokemon.

### Lab 3
Add remaining crud operations to the controller.

1. Modify the get method from a RequestParam to a PathVariable.
* Implement the create method.
  * Create a new POJO named PokemonCreateRequest which stores the id and hp each as type Integer.
  * Write a test case for the create method.  It will take a parameter PokemonCreateRequest and will return type Pokemon.
  * Implement the create method as described above.
* Implement the delete method.
  * Write a test case for the delete method. It will have void return type.
  * Implement the delete method as described above.
* Implement the update method.
  * Create a new POJO named PokemonUpdateRequest which stores the id, hp, and attack.
  * Write a test case for the update method. The method will have a void return type.
  * Implement the update method.
