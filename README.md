# VisionSector VSHub

**A Java REST backend for storing and distributing VisionSector recognition modules.**

VSHub connects the Android visual-learning application and its web dashboard. It persists module metadata and learned class archetypes in PostgreSQL, exports module bundles, and serves encoder/statistics artifacts from configurable storage.

> Publication status: this repository currently contains documentation. The implementation described below has been inspected in the local project; source files have not yet been published here. Build instructions apply once that source is available.

## Implemented capabilities

- Create, list, update, and delete recognition modules.
- Store class names, sample counts, and Base64-encoded VSA archetypes.
- Replace an existing class snapshot by module and class name when synchronizing it again.
- Export a bundle containing module configuration and its learned classes.
- Download configured encoder and statistics artifacts.
- Upload and download general files.
- Configure database connectivity, storage locations, and allowed frontend origins.

VSHub stores and distributes representations. Neural inference and camera acquisition belong to the Android application.

## Architecture and stack

```text
Android client / React dashboard
             |
        REST / JSON
             |
      Jakarta REST resources
             |
      Hibernate ORM / JPA ------ PostgreSQL
             |
      filesystem artifact storage
```

Java 21, Maven WAR packaging, Jakarta Servlet API 6, RESTEasy 6.2, Hibernate ORM 7, Jackson, and PostgreSQL JDBC. The application is a Jakarta web application, not a Spring Boot service.

## API overview

The application declares `/api/v1`. With the WAR deployed as `VSHub.war`, the usual base URL is `http://localhost:8080/VSHub/api/v1`.

| Method | Relative endpoint | Purpose |
| --- | --- | --- |
| GET | `/status` | Service status |
| GET / POST | `/modules` | List / create modules |
| PUT / DELETE | `/modules/{id}` | Update / delete a module |
| POST | `/modules/{id}/classes` | Create or replace a class snapshot |
| PUT | `/modules/{id}/classes/{classId}` | Update a class |
| GET | `/modules/{id}/bundle` | Export module metadata and classes |
| GET | `/modules/{id}/artifacts/encoder` | Download encoder |
| GET | `/modules/{id}/artifacts/stats` | Download statistics |
| POST | `/files/upload` | Multipart upload |
| GET | `/files/{fileName}` | Download a stored file |

Class creation/synchronization validates a nonempty name, a positive sample count, and Base64 content decoding to 80,000 bytes: 10,000 double values. Repeated synchronization replaces the stored class snapshot rather than repeatedly adding its sample count. This format is tied to the original VSA representation, not a generic embedding storage contract.

## Configuration

Environment variables are read by the backend process:

| Variable | Purpose |
| --- | --- |
| `VSHUB_DB_URL` | PostgreSQL JDBC URL |
| `VSHUB_DB_USER` | Database user |
| `VSHUB_DB_PASSWORD` | Database password |
| `VSHUB_DB_SCHEMA_MODE` | Hibernate schema-management mode |
| `VSHUB_HIBERNATE_SHOW_SQL` | SQL logging override |
| `VSHUB_STORAGE` | General uploaded-file directory |
| `VSHUB_MODULE_STORAGE` | Root directory for module artifacts |
| `VSHUB_ALLOWED_ORIGINS` | Comma-separated allowed browser origins |

Unset database overrides fall back to `src/main/resources/META-INF/persistence.xml`. Configure your own database values; local development credentials are not deployment settings.

Module storage also supports the JVM property `vshub.module.storage`. Its precedence is environment variable, JVM property, then platform default. General uploads fall back to a temporary directory; use explicit persistent storage when files must survive environment cleanup.

## Build and run

Prerequisites: source checkout, JDK 21, Maven, PostgreSQL, and a Jakarta-compatible servlet container such as Tomcat 10.1 or 11.

1. Create a dedicated development database and configure the database environment variables.
2. Choose a schema-management policy. The inspected local persistence configuration uses `update`; that is not a versioned migration strategy.
3. Set storage directories writable by the server process and place module artifacts in the directories referenced by their metadata.
4. Build:

   ```bash
   mvn package
   ```

5. Deploy `target/VSHub.war` to the servlet container and start it with the configured environment.
6. Check `/VSHub/api/v1/status` and `/VSHub/api/v1/modules`.

Hibernate initialization runs at application startup, so database connectivity is required. The Maven file includes a Tomcat Manager deployment configuration named `Tomcat-11`; its credentials and server must be configured separately. Building the WAR does not require publishing through that Manager endpoint.

For local browser development, the default allowed origins are `http://localhost:5173` and `http://127.0.0.1:5173`. Configure other origins explicitly. CORS does not provide authentication.

## Source map

Paths are relative to `src/main/java/org/antonio/vshub/`.

| Path | Responsibility |
| --- | --- |
| `rest/ModuleResource.java` | Module/class operations and bundle export |
| `rest/ModuleArtifactResource.java` | Encoder/statistics downloads |
| `rest/FileResource.java` | General file transfer |
| `rest/CorsServletFilter.java` | Browser origin policy |
| `entity/` | Persistent module and class entities |
| `dto/` | Bundle transfer objects |
| `utils/JpaUtil.java` | Persistence initialization and environment overrides |
| `utils/FileStorageUtil.java` | Storage configuration |

## Scope and limitations

The inspected API does not implement authentication or authorization. Module visibility and a private projection seed are representation metadata, not an access-control boundary. Use a controlled environment until server-side protection is added.

The stored vectors, seed, encoder, and statistics must describe the same representation space. Switching to a different backbone or continuous embedding classifier requires an explicit data-contract change; existing VSA bundles are not automatically compatible.

This documentation describes inspected implementation, not a production availability or security certification.

## Related projects

- [Android application](https://github.com/ant-ctrl-win/vsa-vision-sector)
- [Web frontend](https://github.com/ant-ctrl-win/VisionSector-Frontend)

No project license is currently included.
