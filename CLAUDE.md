# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository layout

This is an umbrella repo (`ems-algasensors-metals`) for the AlgaSensors environmental monitoring system. Each microservice under `microservices/` is a **git submodule** with its own GitHub repo, history and branches:

| Service | Port | Purpose / state |
|---|---|---|
| `device-management` | 8080 | Sensor CRUD REST API (`/api/sensors`), JPA + H2. The most developed service. |
| `temperature-processing` | 8081 | Only UUIDv7 ID generation utilities so far; no persistence. |
| `temperature-monitoring` | 8082 | Spring Boot skeleton (JPA + H2 deps, no code yet). |

After cloning, run `git submodule update --init --recursive`.

### Git workflow (submodules)

The root repo (`ems-algasensors-meta`) only stores a **pointer** to a commit of each submodule. A PR merged in the meta repo changes only that pointer and never updates the submodule repo's `main`. So feature PRs must be opened **in the submodule's own repo**:

1. Inside the submodule (e.g. `microservices/device-management`): `git switch main && git pull`, create `feat/...` / `chore/...`, commit, push, and open the PR there (`gh pr create` run from inside the submodule targets the submodule repo).
2. After the PR is merged on GitHub: `git switch main && git pull` inside the submodule.
3. In the root repo: `git add microservices/<service>` and commit the bumped pointer (e.g. `chore: bump device-management`), then push or open a PR in the meta repo. Point it at the submodule's merged `main` commit, not the feature branch commit.

Don't create the feature branch in the meta repo or in submodules the feature doesn't touch. `git submodule update --remote --merge` pulls the latest `main` of every submodule.

## Build & test

Each service is an independent Gradle project (no root build). Run commands from inside the service directory:

```bash
cd microservices/device-management
./gradlew build                     # compile + test
./gradlew test                      # all tests
./gradlew test --tests 'br.com.vortrix.device.management.TSIDTest'           # single class
./gradlew test --tests 'br.com.vortrix.device.management.TSIDTest.shouldGenerateTSID'  # single method
./gradlew bootRun                   # run the service
```

Stack: Java 25 (Gradle toolchain), Spring Boot 4.2 (`spring-boot-starter-webmvc`), Gradle 9 wrapper, Lombok. Spring Boot 4 uses **Jackson 3** — imports are `tools.jackson.*`, not `com.fasterxml.jackson.*` (serializers extend `ValueSerializer`, modules are `JacksonModule` beans). IntelliJ run configs in each service's `.run/` use `-XX:MaxRAM=256m`.

## device-management architecture

Packages under `br.com.vortrix.device.management`: `api` (controllers, DTOs, config), `domain` (entities, repositories), `common` (ID generation). Controllers talk directly to Spring Data repositories (no service layer) and map entities to `*OutputDTO` manually.

**IDs are TSIDs** (`io.hypersistence:hypersistence-tsid`) and the conversion chain spans several files:
- `common/IdGenerator` generates TSIDs; the node id comes from the `tsid.node` env var (must be set per instance in production).
- Entity IDs are wrapped in an `@Embeddable` value object (`SensorId`); the entity uses `@AttributeOverride(name = "value", column = @Column(name = "id", columnDefinition = "BIGINT"))` so the column is named `id`.
- `api/config/jpa/TSIDToLongJPAAttributeConverter` (`autoApply = true`) stores TSID as `BIGINT`.
- `api/config/web/StringToTSIDWebConverter` (registered in `WebConfig`) lets `@PathVariable TSID` bind from the base32 string.
- `api/config/jackson/TSIDJacksonConfig` serializes TSID to its base32 string in JSON.

New entities should follow the same pattern (`XxxId` embeddable + attribute override).

Persistence: H2 file DB at `~/algasensors-device-management-db` with `ddl-auto: update` (schema evolves from entities; delete the file to reset). H2 console is enabled at `/h2-console` (user `sa`, password `123`).

## temperature-processing

Uses UUIDv7 (`com.fasterxml.uuid:java-uuid-generator`) via `IdGenerator.generateTimeBasedUUID()`; `UUIDv7Utils.extractOffsetDateTime` recovers the timestamp from the ID.

## Conventions

- Configuration in `application.yml` (services are being migrated from `application.properties`).
- Commit messages follow Conventional Commits (`feat:`, `chore:`, `refactor:`).
- Code comments/Javadoc are often in Portuguese.
