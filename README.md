# EasyMock and JUnit — Java unit-testing examples

A small Maven project demonstrating **mock-based unit testing in Java** with EasyMock and JUnit 4. The example models an airport passenger-screening workflow: an airport delegates fever detection to a thermal-system dependency and returns the passengers for whom the detector reports a positive result.

This repository is intended for developers learning test doubles, expectation-based mocking, dependency isolation and unit testing of Java business logic.

## Technology

- Java 11
- Apache Maven
- EasyMock 5.0.1
- JUnit 4.13

## Project structure

- src/main/java/modele/: domain and implementation classes, including Aeroport, AeroportImpl, Passager and SystemeThermique.
- src/test/java/modele/TestAeroport.java: tests airport behavior with mocked passengers and a mocked thermal detector injected through the airport's collaborators.
- src/test/java/modele/TestAeroportMethodeIsolee.java: illustrates isolated testing by mocking selected methods on the airport implementation itself.

## What the tests demonstrate

- Configure expected calls and return values with EasyMock.expect(...).
- Switch mocks to replay mode before executing the method under test.
- Verify the result for a scenario where no passenger is detected.
- Verify the result for a scenario where two passengers are detected.
- Compare collaborator injection with partial mocking of selected methods.

## Build and run tests

Run from the repository root:

```bash
mvn test
mvn verify
```

## Scope

This is a focused unit-testing sample, not a real airport screening system or a production health application. The detector is represented by a mocked interface; no medical or hardware detection is implemented.

<!-- search-discovery-summary -->
