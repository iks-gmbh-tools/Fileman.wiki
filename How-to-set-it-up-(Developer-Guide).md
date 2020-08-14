Check out the source code from this repository. (As we are on GitHub here, we assume that you are already familiar with Git and know how to set it up. If not, there are plenty of guides available online to help you with getting started.)

What you need to participate in the development of the FileMan project:

## 1) Frontend

You will need an IDE that is able to work with Angular (i.e. have an integration for TypeScript, HTML, CSS). A good IDE for this is Visual Studio Code, which is available for free under https://code.visualstudio.com/

For being able to use Angular, you will need the following
- You need to install Node.js in order to use its package manager (npm), which you need to work with Angular. Node.js can be downloaded under https://nodejs.org/en/download/
- With Node.js installed, you can install the Angular CLI with the terminal command "npm install -g @angular/cli".

Now, to be able to work with the FileMan frontend, you need to navigate into the "Fileman-Frontend" subdirectory under your chosen Git checkout path and run the command "npm install" there. This will download all necessary dependencies into a subfolder "node_modules", which is quite large in size and therefore not part of the resources uploaded into the FileMan Git repository.

Afterwards, you can run the command "ng serve", so that the FileMan frontend is built and made available under "http://localhost:4200/fileman".

To run the tests, you can run the command "ng test".

## 2) Backend

You will need an IDE that is able to work with Java and Spring Boot (and the Spring framework in general). A good IDE for this is Eclipse, which can be downloaded for free under https://www.eclipse.org/downloads/

Two more installations are needed:
- You need to install the Java JDK, version 10 or higher. The latest version can be found under https://www.oracle.com/de/java/technologies/javase-downloads.html
- You need to install the build tool Maven, which can be downloaded under https://maven.apache.org/download.cgi

To initially build the FileMan backend, you need to navigate into the "Fileman-Backend" subdirectory under your chosen Git checkout path and run the command "mvn clean install" there.

Once the build has been successfully completed, the backend can be run by executing the class "Fileman-Backend/src/main/java/com/iksgmbh/fileman/backend/FilemanBackend.java" as "Java Application". The backend is then available under "http://localhost:10002/fileman/".

Hint: The first time you start the application, you will need to uncomment the line "spring.datasource.data = classpath:/insertDefaultData.sql" in the file "Fileman-Backend/src/main/resources/application.properties", so that the H2 database will be created with its initial contents.

After starting the backend, you can view the database contents under "http://localhost:10002/fileman/db".