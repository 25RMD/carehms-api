# CareHMS API — Hospital Management System Backend

A REST API for a hospital management system, built with **Spring Boot** and **PostgreSQL**. It manages patient records, patient contacts and sponsor (payer) information, and is the backend for the [Hospital Management System frontend](https://github.com/25RMD/Hospital-Management-System-frontend).

## Features

- Full CRUD (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) on patients, contacts and sponsors
- Endpoints exposed automatically from JPA repositories with **Spring Data REST**, including paging, sorting and HAL links
- Lookup by Medical Record (MR) number
- Schema managed by Hibernate (`ddl-auto=update`)
- Lombok to keep the entities short

## Tech stack

Java 22 · Spring Boot 3.3 · Spring Data JPA · Spring Data REST · Hibernate · PostgreSQL · Lombok · Maven

## Data model

| Entity | Key fields |
| --- | --- |
| `PatientBasicInformation` | MR number (unique), name, date of birth, gender, blood group, phone, email, occupation |
| `PatientContact` | Address, state, country, nationality, religion, next-of-kin details (one-to-one with a patient) |
| `SponsorInformation` | Insurer / HMO, health plan type and limits, authorization number, deductibles |

## Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/patientBasicInformations` | List patients (paged) |
| GET | `/patientBasicInformations/{id}` | Get a patient |
| POST | `/patientBasicInformations` | Create a patient |
| PUT / PATCH | `/patientBasicInformations/{id}` | Update a patient |
| DELETE | `/patientBasicInformations/{id}` | Delete a patient |
| GET | `/patientBasicInformations/search/findByMrNumber?mrNumber=MR001` | Find a patient by MR number |
| — | `/patientContacts`, `/sponsorInformations` | The same CRUD operations for contacts and sponsors |

## Getting started

**Prerequisites:** JDK 22 and PostgreSQL.

1. Create a database:
   ```sql
   CREATE DATABASE "CareHMS";
   ```
2. Set your database credentials in `src/main/resources/application.properties` (or with the `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME` and `SPRING_DATASOURCE_PASSWORD` environment variables).
3. Run the API:
   ```bash
   ./mvnw spring-boot:run
   ```
   It starts on `http://localhost:8080`. Open the root URL to browse the available resources.

## Example

```bash
curl -X POST http://localhost:8080/patientBasicInformations \
  -H "Content-Type: application/json" \
  -d '{"mrNumber":"MR001","firstName":"Jane","lastName":"Doe","bloodGroup":"O+","dateOfBirth":"1990-05-14","email":"jane@example.com","mobileNumber":8012345678}'
```
