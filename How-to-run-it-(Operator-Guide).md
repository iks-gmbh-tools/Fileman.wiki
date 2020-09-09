Hint: This is mainly a shorter version of the [Developer Guide](How to set it up (Developer Guide)). The Operator Guide focuses on what needs to be done to **run** the Fileman application, while the Developer Guide also includes everything you need to know when taking part in development (e.g. setting up an IDE).

Check out the source code from this repository. (As we are on GitHub here, we assume that you are already familiar with Git and know how to set it up. If not, see e.g. [here](https://www.tutorialspoint.com/git/index.htm).)

What you need to run the FileMan application:

## 1) Frontend - Setup

a) Install *Node.js* (as you need its package manager *Node Package Manager*, shortly called *npm*). Download it [here](https://nodejs.org/en/download/).

b) Install the *Angular CLI* by executing the command `npm install -g @angular/cli` on the system command line.

c) Navigate into the "Fileman-Frontend" subdirectory under your chosen Git checkout path and run the command `npm install`. This will download all necessary dependencies into a subfolder "node_modules". (This is large and therefore not contained in the Fileman GitHub repository.)

## 2) Frontend - Running the application

a) Navigate into the "Fileman-Frontend" subdirectory under your chosen Git checkout path and run the command `ng serve`. Now execute the command `ng serve`. (This will make the FileMan frontend available under "http://localhost:4200/fileman").

## 3) Backend - Setup

a) Download *Java* [here](https://www.oracle.com/de/java/technologies/javase-downloads.html). If you only want to run the application, it is enough to download the JRE (the JDK is only needed if you also want to take part in development). The minimum version needed to work with the backend is Java 8. However, we recommend using Java 10 or higher.

b) Download the build tool *Maven* [here](https://maven.apache.org/download.cgi).

c) To initially build the FileMan backend, you need to navigate into the "Fileman-Backend" subdirectory under your chosen Git checkout path and run the Maven command `mvn clean install`.

d) The first time you start the application, uncomment the line `spring.datasource.data = classpath:/insertDefaultData.sql"` in the file *Fileman-Backend/src/main/resources/application.properties*, so that the H2 database will be created with its initial contents.

e) After you have started the application for the first time (see section below), comment the line `spring.datasource.data = classpath:/insertDefaultData.sql"` in the file *Fileman-Backend/src/main/resources/application.properties* again, in order to avoid a failure when starting the backend a second time.

## 4) Backend - Running the application

a) Navigate into the "Fileman-Backend" subdirectory under your chosen Git checkout path and run the Maven command `mvn spring-boot:run`. The backend is then available under "http://localhost:10002/fileman/".