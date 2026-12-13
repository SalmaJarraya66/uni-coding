# DevConnect

A mobile-first Q&A API for developers: post programming questions tagged by language, answer them, accept a best answer, and upvote the most useful responses.

## Context

A concept originally explored in [`SPEC.md`](SPEC.md) as a friendlier, mobile-first alternative to forum-style Q&A sites. This README covers what's actually implemented so far: the core Q&A backend.

## Architecture

The Q&A rules (who may accept an answer, duplicate-upvote prevention, ranking) live in a framework-free Java module (`com.devconnect.domain`, `com.devconnect.service.QAEngine`), unit-tested with no Spring context involved. A Spring Boot layer (JPA entities, repositories, REST controllers) persists data and exposes the engine over HTTP.

```
src/main/java/com/devconnect/
├── domain/       # Question, Answer — plain Java, no framework
├── service/      # QAEngine (pure logic) + QAService (Spring adapter)
├── entity/       # JPA entities
├── repository/   # Spring Data repositories
├── controller/   # REST endpoints
├── dto/          # Request/response payloads
└── config/       # Exception handling
```

## Tech stack

Java 21 · Spring Boot 3.3 · Spring Data JPA · H2 (in-memory) · Maven · JUnit 4

## Running it

```bash
mvn spring-boot:run
```

The API starts on `http://localhost:8080`. An H2 console is available at `/h2-console` (JDBC URL `jdbc:h2:mem:devconnect`).

## Running the tests

```bash
mvn test
```

`QAEngineTest` covers: accepting an answer (only the question's author may do it, and only for an answer to that question), duplicate-upvote prevention, rejecting self-upvotes, ranking (accepted answer first, then by upvote count), and case-insensitive language filtering ordered by recency.

## API

| Method | Endpoint                                       | Description                          |
|--------|-------------------------------------------------|----------------------------------------|
| GET    | `/api/users`                                    | List users                             |
| POST   | `/api/users`                                    | Create a user (`username`)             |
| GET    | `/api/questions?language=`                      | List questions, optionally by language |
| POST   | `/api/questions`                                | Post a question                        |
| GET    | `/api/questions/{id}`                           | Get a question                         |
| POST   | `/api/questions/{id}/answers`                   | Post an answer                         |
| GET    | `/api/questions/{id}/answers`                   | Ranked answers (accepted first, then by upvotes) |
| POST   | `/api/questions/{id}/answers/{answerId}/accept` | Accept an answer (question author only) |
| POST   | `/api/questions/answers/{answerId}/upvote`      | Upvote an answer                       |

## Status

Core Q&A engine complete and tested. Not yet built: authentication/sessions (requests currently take a plain `authorId` / `voterId`), the private one-on-one chat described in the original spec, and the mobile client.
