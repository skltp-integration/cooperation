# Getting started

## Prerequisites

- Java 25
- Maven 3.x
- Git

## Build the application

```shell
mvn clean package
```

## Run the application locally

A dev profile using an in-memory H2 database is used for development.

With Maven:

```shell
mvn spring-boot:run
```

As a standalone jar:

```shell
java -jar target/cooperation-x.y.z-SNAPSHOT.jar --spring.profiles.active=dev
```

With the application running locally, API documentation (swagger) is available at this URL:

```
http://localhost:8080/coop/doc/index_v2.html
```
