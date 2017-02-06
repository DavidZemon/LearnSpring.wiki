Spring JDBC
===========

It's time to hook up our application to a real database instead of a fake, in-memory implementation. We'll need to add
some dependencies to the project, create some beans that connect to the database, and a simple fetch query from the
database will be provided.

Preparing the H2 Database
-------------------------
### For Instructors and Self-Taught Students

The H2 database used throughout the rest of this training material can be hosted on your local machine, a server that has
Java installed, or even a Raspberry Pi if one happens to be sitting around. If you are an instructor, be sure that you
a machine whose IP address or domain name is easily accessible by all students.

* Copy the H2 Jar (download from [here][1], or use the provided Jar in the codebase) to the shared machine.
* From the shared machine, create an empty database directory and start the H2
  server with the TCP protocol

  ```.sh
  $ mkdir -p ~/learn-spring/db
  $ java -jar /home/david/Desktop/h2-1.4.192.jar -tcp -tcpAllowOthers
  ```
  This will start an H2 server on port `9092` with an administrator account
  named `sa` and blank password.
* Add each of your student's user IDs (or names, or some unique string) to the
  `learn_spring_ddl_values.json` JSON file. Remove any examples that may be in
  the file to start with.
* Load all students' user accounts and schemas via the H2 database generator
  application (included in the codebase, also found on GitHub [here][2])

  ```.sh
  $ java -jar generate-h2-database-0.0.1-SNAPSHOT.jar \
      --host=<YOUR_SHARED_HOST> \
      --database=~/learn-spring/db/pokemon \
      --template=./learn_spring_ddl_template.sql \
      --values=./learn_spring_ddl_values.json
  ```
* To start the server and make it accessible both through TCP to external hosts (anyone other than `localhost`) and
  start the web application (recommended if you or your students do not have a standalone, multi-client database tool
  such as JetBrains DataGrip), run the following commands:
  
  ```.sh
  $ echo 'webAllowOthers=True' > ~/.h2.server.properties
  $ java -jar software/h2-1.4.192.jar -tcp -tcpAllowOthers -web
  ```
* If the server is accessible to the general Internet (not behind a firewall), be sure to shut it down
  when not in use, or reset the passwords to something secure.

Part 1
------

Replace the `PokemonDao`'s `.get(...)` method with a query to the database.

1. Three new dependencies will be needed to connect to and test the database. The JDBC driver, Spring's JDBC component
   which will help us interact with the database, and Spring's testing utilities:
  * `com.h2database:h2` (scope: compile)
  * `org.springframework:spring-jdbc` (scope: compile)
  * `org.springframework:spring-test` (scope: test)
*  Spring's `JdbcOperations` interface (with default implementation `JdbcTemplate`) is a great way to interact with
   databases through Spring. Use the dependency injection pattern to require an instance of the `JdbcOperations`
   interface in the `PokemonDao`.
*  Use the `JdbcOperations` field and its `.queryForObject(...)` method to replace the implementation of
   `PokemonDao.get(final int id)`. Note that this method will never return null (it will throw an exception if the
   database returns an empty result set), and therefore `PokemonDao.get(...)` can be annotated with `@Nonnull`. Your IDE
   may throw warnings about unnecessary null-checks in another class; this is an important warning, and we'll want to
   come back to that in a bit. Self-taught students are welcome to tackle this warning now.
*  

[1]: http://repo2.maven.org/maven2/com/h2database/h2/1.4.193/h2-1.4.193.jar
[2]: https://github.com/DavidZemon/GenerateH2Database
