Spring JDBC
====================
These instructions teach you how to prepare an H2 database for use with this course. It will also walk you through the labs.

## Database Preparation - For Instructors and Self Taught Students

* Acquire a shared machine that is accessible by all students. From  within 
  Union Pacific's network, a temporary, Linux server can be requested prior to 
  class start that fills this requirement. Be sure to submit a SID for Java 8 
  to be installed, and an IDM request for your user account.
* Copy the H2 jar (`h2-VERSION.jar`, next to this README) to the shared machine. 
* From the shared machine, create an empty database directory and start the H2 
  server with the TCP protocol
  ```
  $ mkdir -p ~/lean-spring/db
  $ java -jar /home/david/Desktop/h2-1.4.192.jar -tcp -tcpAllowOthers
  ```
  This will start an H2 server on port `9092` with an administrator account 
  named `sa` and blank password.
* Add each of your student's user IDs (or names, or some unique string) to the
  `learn_spring_ddl_values.json` JSON file. Remove any examples that may be in
  the file to start with.
* Load all students' user accounts and schemas via the H2 database generator 
  application (included here, also found on GitHub [here][1])
  ```
  $ java -jar generate-h2-database-0.0.1-SNAPSHOT.jar \
      --host=<YOUR_SHARED_HOST> \
      --database=~/leanr-spring/db/pokemon \
      --template=./learn_spring_ddl_template.sql \
      --values=./learn_spring_ddl_values.json
  ```
* If the server is accessible to the general Internet, be sure to shut it down
  when not in use, or reset the passwords to something secure (not a problem for
  temporary servers acquired via Union Pacific's SCP process).

## Instructions
### Lab 1
Some database queries and test cases have been written for you. Add the remaining database CRUD operations and tests.

1. Implement a create method which accepts a Pokemon and returns the newly created Pokemon ID.
  * Write a test case for the create method described above.
  * Your new create method should generate a new Pokemon ID. You can use the following query.
  ```
  SELECT POKEMON_ID_SEQ.nextval FROM DUAL
  ```
  You can look at the following documentation to determine which method on the NamedParameterJdbcOperations interface to use.
  http://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/jdbc/core/namedparam/NamedParameterJdbcOperations.html
  * Use the Pokemon ID that you acquired from the previous query to write an insert query. Again, choose the appropriate method to use from the NamedParameterJdbcOperations interface.
* Implement a delete method with void return type and which accepts a Pokemon ID.
  * Write a test case for the delete method described above.
  * Determine which method on the NamedParameterJdbcOperations interface to use.

### Lab 2
In this lab, you are going to update your DAO to use named parameters. 

1. Replace usage of JdbcOperations with NamedParameterJdbcOperations
*  Provide a map of parameters in your NamedParameterJdbcOperations method calls

### Lab 3
You just completed implementing PokemonDao. Now you will do the same thing for PokemonLocationDao.

1. Update the create method with void return type and PokemonLocation as input
  * Write a test case for the create method described above.
  * Update the create method with usage of NamedParameterJdbcOperations
* Update the getId method which returns an int and takes int x and int y as input
  * Write the test case for the method described above
  * Update the getId method with usage of NamedParameterJdbcOperations
* Now that the data has been fully persisted, we should no longer be using the command line to generate data anymore.
  * In the HumanInterface run method, remove the prompt asking users to input number of Pokemon

