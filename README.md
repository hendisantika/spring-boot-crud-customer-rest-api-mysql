# spring-boot-crud-customer-rest-api-mysql

[![Java CI with Gradle](https://github.com/hendisantika/spring-boot-crud-customer-rest-api-mysql/actions/workflows/gradle.yml/badge.svg)](https://github.com/hendisantika/spring-boot-crud-customer-rest-api-mysql/actions/workflows/gradle.yml)
![Java](https://img.shields.io/badge/Java-25-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.0-brightgreen)
![Gradle](https://img.shields.io/badge/Gradle-9.9.3-blue)

Simple CRUD Customer REST API using Spring Boot, Spring Data JPA & MySQL.

### Tech Stack

- Java 25 (Gradle toolchain)
- Spring Boot 4.2.0 (Web, Data JPA, Validation)
- MySQL (runtime) & H2 in-memory database (tests)
- Gradle 9.9.3 (wrapper)
- Lombok

### Requirements

- JDK 25
- MySQL 8+

### Things todo list:

> I assume that you have installed JDK 25 & MySQL Database on your environment

1. Clone this repository: `git clone https://github.com/hendisantika/spring-boot-crud-customer-rest-api-mysql.git`.
2. Change MySQL credentials base on your system in `application.properties` file (No Need to create DB. It will be
   created automatically).
3. Go inside cloned folder: `cd spring-boot-crud-customer-rest-api-mysql`.
4. Run your application using gradle wrapper: `./gradlew clean bootRun --info`.
5. Open POSTMAN App then import my POSTMAN Collection (`springboot-crud-customer-rest-api-mysql.postman_collection.json`).

### Build & Test

```shell
./gradlew clean build
java -jar build/libs/spring-boot-crud-customer-rest-api-mysql-0.0.2.jar
```

Tests use an in-memory H2 database (`src/test/resources/application.properties`), so no MySQL is needed to run
`./gradlew test`.

### API Endpoints

| Method | Endpoint               | Description             |
|--------|------------------------|-------------------------|
| POST   | `/api/customers`       | Add new customer        |
| GET    | `/api/customers`       | Get all customers (paged) |
| GET    | `/api/customers/{id}`  | Get customer by ID      |
| PUT    | `/api/customers/{id}`  | Update customer         |
| DELETE | `/api/customers/{id}`  | Delete customer         |

### CI & Dependency Updates

- GitHub Actions builds & tests the project on JDK 25 for every push / pull request to `main`, and submits the
  dependency graph.
- Dependabot checks Gradle dependencies and GitHub Actions daily (05:00 Asia/Jakarta), grouping Spring Boot, test and
  minor/patch updates into fewer pull requests.

### Images Screen shot

Add New Customer

![Add New Customer](img/add.png "Add New Customer")

Get All Customers

![Get All Customers](img/list.png "Get All Customers")

Get Customer By ID

![Get Customer By ID](img/find.png "Get Customer By ID")

Not Found Customer Data

![Not Found Customer Data](img/get0.png "Not Found Customer Data")

Update Customer Data

![Update Customer Data](img/update.png "Update Customer Data")

Delete Customer Data

![Delete Customer Data](img/delete.png "Delete Customer Data")

Delete Customer Data Not Found

![Delete Customer Data Not Found](img/delete0.png "Delete Customer Data Not Found")

### Changelog

| Version | Changes                                                                                                   |
|---------|-----------------------------------------------------------------------------------------------------------|
| 0.0.2   | JDK 25 toolchain, Jakarta EE / `JpaRepository` migration, H2 for tests, green CI, enhanced Dependabot.    |
| 0.0.1   | Initial CRUD Customer REST API.                                                                           |
