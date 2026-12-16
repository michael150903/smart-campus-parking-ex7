# Smart Campus Parking - Exercise 7 Submission

## Team Details

* **Student 1:** Michael Lucia | [ID]
* **Student 2:** Meytar Yehoshua | [ID]
* **GitHub Repository:** [Repository URL]
* **Course:** 61756 - Software Engineering Methods, Braude College of Engineering, Karmiel

## 4-Layer Architecture Over Hibernate / JPA

* **Layer 1 (`ocsf.*`) + Layer 2 (`braude-ocsf-plus`):** Standalone reusable communication framework (untouched).
* **Layer 3 (`parking-common`):** Immutable Serializable DTO records with zero Hibernate dependencies.
* **Layer 3 (`parking-server`):** Hibernate/JPA persistence using `ParkingSpotEntity` and `JpaParkingSpotRepository`, implementing the `ParkingSpotRepository` interface and following the Dependency Inversion Principle.
* **Layer 4 (`parking-client`):** JavaFX 25 and AtlantaFX 3.0.0 GUI, working seamlessly with the JPA backend without client-side changes.

## Implemented Tasks

| TODO | Implementation |
|---|---|
| 1a | Added `@Version` for Optimistic Locking |
| 1b | Implemented Entity-to-DTO conversion |
| 2a | Implemented `findByZone()` using JPQL |
| 2b | Implemented `findById()` using EntityManager |
| 3 | Implemented transactional parking reservation |
| 4a | Implemented transactional parking release |
| 4b | Implemented Bulk JPQL reset |
| 5 | Added an AI-assisted stale-version and serialization test |

## Database Configuration

Database credentials are stored locally in a `.env` file and excluded from Git using `.gitignore`.

Create a `.env` file in the project root using `.env.example` as a template:

```dotenv
DB_USER=root
DB_PASSWORD=your_mysql_password
```

Configure the IntelliJ server run configuration to load these environment variables.

Personal database credentials must not be committed to GitHub.

## Build & Run Instructions

1. Install BellSoft Liberica Full JDK 25 and MySQL 8.0 or later.
2. Execute `sql/schema.sql` to initialize the database.
3. Configure the local `.env` file.
4. Open the root `pom.xml` in IntelliJ IDEA.
5. Sync all Maven projects.
6. Run all JUnit 5 test suites.
7. Run `1. SmartCampusServer (Port 5555)`.
8. Run `2. JavaFX Client - Student 1 (S-1001)`.
9. Run `3. JavaFX Client - Student 2 (S-2002)`.

## Verification Checklist

- [x] OcsfPlusFrameworkTest (1/1) - PASSED
- [x] JpaParkingSpotRepositoryTest (5/5) - PASSED
- [x] ParkingServerIntegrationTest (5/5) - PASSED
- [x] ParkingClientServiceTest (2/2) - PASSED
- [x] ParkingBoardControllerTest (5/5) - PASSED

**Total: 18/18 tests passed successfully.**

## Live Demonstration

The system was verified using one server and two simultaneous JavaFX clients.

- Successful parking reservation and release.
- Real-time synchronization between clients.
- Conflict detection and automatic zone refresh.
- Automatic version increments using `@Version`.
- Hibernate-generated SQL with optimistic locking conditions.

## Engineering Principles

- Dependency Inversion Principle (DIP)
- Object-Relational Mapping (ORM)
- Entity-DTO Separation
- Optimistic Locking
- Transaction Management
- Dirty Checking
- Separation of Concerns

## Conclusion

The persistence layer was migrated from JDBC to Hibernate/JPA while preserving the existing communication framework, DTOs, server logic, and JavaFX client.

The system successfully prevents duplicate reservations and rejects stale-version requests while maintaining consistent parking information across connected clients.