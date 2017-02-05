# Exception Handling and Validation
In the previous demo, we created an exception handler to handle MyCustomException thrown from the HeartbeatController. This lab will build off the previous and you will write your own exception handling method.

## Instructions
### Lab 1
1. Create a new class named BadRequestException to be thrown when you encounter a bad request. It's a good idea for this class to take a String param so that you can customize the error message
* Inside PokemonControllerTest, write tests for the following rules. The tests should check that the response status is 400(Bad Request) and they should verify the correct error message was returned.
  * Cannot update with a null ID
  * HP cannot be null. HP must also be greater than one and less than 100 (both create and update)
  * Attack cannot be null. Attack must also be greater than one (both create and update)

### Lab 2
In this lab you're going to replace all existing validation in Java with bean validation.

1. Remove the validation we added inside Pokemon Controller (from Lab 1). Also delete the custom exception class and exception handler method that we added in the last lab. Keep the test cases though. Our goal is to make those tests pass.
* Add the following dependencies to your pom
  ```.xml
  <dependency>
    <groupId>javax.validation</groupId>
    <artifactId>validation-api</artifactId>
    <version>1.0.0.GA</version>
  </dependency>
  
  <dependency>
     <groupId>org.hibernate</groupId>
     <artifactId>hibernate-validator</artifactId>
     <version>4.3.2.Final</version>
     <scope>runtime</scope>
  </dependency>
  ```
* Inside Pokemon controller, add @Valid next to the existing RequestBody annotation inside the create and update methods.
* Add all necessary bean validation annotations in PokemonCreateRequest and PokemonUpdateRequest
  * You can find a list of annotations here: http://docs.oracle.com/javaee/6/tutorial/doc/gircz.html
  * Be sure to add error messages in the annotation parameters
* Write an exception handler for when the request is invalid
  * Run one of your controller tests to figure out which exception gets thrown.
  * Add a handler method for this exception. You can use your debugger to figure out where your error messages get stored inside the exception.

### Lab 3
In this lab you're going to store all your message descriptors in a properties file and gain experience creating custom annotations.

1. Create a new file inside the resources package named ValidationMessages.properties.
* Move the error descriptors within PokemonCreateRequest and PokemonUpdateRequest into the new properties file.
  * Example: Your first line inside ValidationMessages.properties might look like this: 

     ```validation.id.null=Pokemon ID cannot be null```. 

    The associated validation in PokemonUpdateRequest will now look like this: 
      ```
        public class PokemonUpdateRequest {
          @NotNull(message = "{validation.id.null}")
          private Integer id;
      ```
  * You should end up with at least 5 properties. Again, this is just for PokemonCreateRequest and PokemonUpdateRequest.
  * Verify that your tests still run.
* Create and use your own custom annotations for Attack and HitPoints
  * Use the example provided in class for help writing your annotation