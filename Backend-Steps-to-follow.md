# Java and Spring Boot Setup:
* Go to [Spring Initializr](https://start.spring.io/).
* Fill in the project metadata including Group, Artifact, and Dependencies.
* Choose the required dependencies such as Spring Web, Spring Data JPA, and any other dependencies needed for your project.
* Click on "Generate" to download the project zip file.
* Extract the downloaded project zip file to a directory of your choice.
* Open IntelliJ IDEA.
* Create a Git Repository.
* Clone Repository.
* Open the Project in IntelliJ IDEA.
* Start the project.

# Database Integration
* Configure application to connect to db in the application.properties.
* Create all entities with its necessary columns (user, admin, product, product category, cart and order).
* Use JPA annotations to define the mappping between java objects and database tables.
* Define repository interfaces that extend Spring Data JPA repositories for performing CRUD (Create, Read, Update, Delete).
* Implement the business logic for interacting with the database. This involves using repository methods to save, update, retrieve, and delete data.

 
