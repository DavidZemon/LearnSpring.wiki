# Handling Requests
You've just been shown how to write a simple "Hello World" Spring MVC project. The labs in this Chapter will help you
understand the basic components in a Spring MVC project.

## Instructions
### Lab 1
1. Start be re-mapping the heartbeat controller and its only method so that we can add more controllers and more methods
   down the line. Map `HeartbeatController` to `/heartbeat` and the existing "Hello, world" service should be mapped to
   `get`.
*  Implement a service mapped to `reverse` in `HeartbeatController`. The service will have one query parameter of type
   `String` and return type `Message`. The object returned is simply the input string with the characters in reverse
   order.
   * Write the unit Test for the method described above.
   * Write the implementation for this method.
*  Implement a service mapped to `toUpper` in `HeartbeatController`. The service will have utilize the HTTP request body
   whose type should be mapped to `Message`. The object returned is another `Message` with the value of that message
   being the input string with the characters all converted to upper case.
   * Write the unit Test for the method described above.
   * Write the implementation for this method.

### Lab 2
1. Create a new Pokemon controller following similar patterns to the heartbeat controller. The controller should have one
   endpoint mapped to `/pokemon/get` with a path variable at the end of the path which is used for the ID of the
   Pokemon. The endpoint should query the database and return the appropriate `Pokemon` object for the requested ID.

### Lab 3
Add remaining crud operations to the controller.

1. Implement the create method.
   * Create a new POJO named PokemonCreateRequest which stores the id and hp each as type Integer.
   * Write a test case for the create method.  It will take a parameter PokemonCreateRequest and will return type Pokemon.
   * Implement the create method as described above.
*  Implement the delete method.
   * Write a test case for the delete method. It will have void return type.
   * Implement the delete method as described above.
*  Implement the update method.
   * Create a new POJO named PokemonUpdateRequest which stores the id, hp, and attack.
   * Write a test case for the update method. The method will have a void return type.
   * Implement the update method.
