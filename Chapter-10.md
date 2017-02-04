# Exception Handling and Validation
In the previous demo, we created an exception handler to handle MyCustomExcption from within the HeartBeatController. This lab will build off the previous and you will write your own exception handling method.

## Instructions
### Lab 1
1. Create a new class named BadRequestException to be thrown when you encounter a bad request. It's a good idea for this class to take a String param so that you can customize the error message
* Inside PokemonControllerTest, write tests for the following rules. The tests should check that the response status is 400(Bad Request) and they should verify the correct error message was returned.
  * Cannot update with a null ID
  * HP cannot be null. HP must also be greater than one and less than 100 (both create and update)
  * Attack cannot be null. Attack must also be greater than one (both create and update)

### Lab 2
You've just been introduced to using javax.validation.constraints as a replacement for validating your request in Java. Now try storing all your request validation error messages into one file.
1. Create a file named ValidationMessages.properties. Store one error message in this file
  * Example: Add this line in your file: validation.id.null=Pokemon ID cannot be null
* Reference the new property in your Controller. You can do so by inserting the variable name in between two curly braces {}
  * Instead of @NotNull(message = "{validation.hp.null}")
