---
name: running-waltz-locally
description: Build, load sample data into, and run FINOS Waltz locally (Postgres + Tomcat) so the UI can be exercised end-to-end; includes login credentials, working URLs, and known startup-log noise.
---

# Running Waltz locally for UI testing

Goal: a browsable Waltz UI at http://localhost:8080 with the in-repo FINOS sample dataset.
Everything below was executed successfully on JDK 17 + Maven + Docker.

## 1. Postgres

Containers do not survive box snapshots — start (or `docker start`) it every session:

```bash
docker ps -a | grep waltz-pg   # may exist but be exited -> docker start waltz-pg
docker run -d --name waltz-pg -e POSTGRES_USER=postgres -e POSTGRES_DB=waltz \
  -e POSTGRES_PASSWORD=postgres -p 5432:5432 postgres:16
```

## 2. Load the sample dataset (the tricky part)

- `waltz-sample-data/database/pg/dump.sql.gz` is a ~29-byte **stub** — it loads an empty DB and the
  UI then shows 0 applications everywhere. Do not use it.
- Use the versioned dump instead, e.g.
  `waltz-sample-data/database/pg/versions/postgres-dump-<version>.sql.gz`. Despite the `.sql.gz`
  name these files are **PostgreSQL custom/tar dumps** (`file` shows tar, first member `toc.dat`);
  `zcat` fails with `not in gzip format`. Restore with `pg_restore`:

```bash
docker exec waltz-pg psql -U postgres -c 'drop database if exists waltz' -c 'create database waltz'
docker cp waltz-sample-data/database/pg/versions/postgres-dump-1.47.1.sql.gz waltz-pg:/tmp/dump.tar
docker exec waltz-pg pg_restore -U postgres -d waltz /tmp/dump.tar
```

`pg_restore` will print a few hundred `role "waltz" does not exist` ownership errors. Data still
restores correctly; `create role waltz;` beforehand if you want a clean run.

Then bring the schema up to the current changelog:

```bash
mvn -B -ntp -s .build.settings.xml -Pbuild-postgres,waltz-postgres -pl waltz-schema liquibase:update
```

Sanity check: `docker exec waltz-pg psql -U postgres -d waltz -c 'select count(*) from application'`
should be ~115, `logical_flow` ~443.

## 3. Build and run

```bash
mvn -B -ntp -s .build.settings.xml -Pbuild-postgres,waltz-postgres install -DskipTests   # ~3-4 min warm
```

Runtime config file (mount it; the WAR reads `waltz.properties` from the classpath/home):

```properties
database.url=jdbc:postgresql://localhost:5432/waltz
database.user=postgres
database.password=postgres
database.schema=public
database.driver=org.postgresql.Driver
jooq.dialect=POSTGRES
database.pool.max=16
waltz.from.email=waltz@example.com
waltz.base.url=http://localhost:8080/
```

```bash
docker run -d --name waltz-app --network host \
  -v /home/ubuntu/waltz-cfg:/root/.waltz \
  -v $PWD/waltz-web/target/waltz-web-jakarta.war:/usr/local/tomcat/webapps/ROOT.war \
  tomcat:10-jre17-temurin
```

Ready when `docker logs waltz-app` shows `Server startup in [...] milliseconds`.

## 4. Login and useful URLs

Credentials come from `waltz-e2e/scripts/e2e.mjs`: **admin / password** (also `test`/`password`).

| Page | URL |
| --- | --- |
| Application | `/application/{id}` |
| Measurable (taxonomy node) | `/measurable/{id}` |
| Taxonomy category | `/measurable-category/{id}` |
| Org unit | `/org-units/{id}` and tree at `/org-units` |
| Person | `/person/id/{id}` |

Global search is the "Search" item on the right of the navbar (click, then type).
Sections on entity pages load lazily — scroll and, where present, open the section's
"Flow Detail"/"Data Flows" link to get full lists rather than just summary counts.

## 5. Known, pre-existing log noise (not a regression)

```
Logback configuration file not found..
ERROR StatusLogger Log4j2 could not find a logging implementation. Please add log4j-core ...
```

These are expected on a plain Tomcat image. Anything else (BeanCreationException, stack traces,
Spring context failure) is real. For network regressions, an easy adversarial check from the
browser console is:

```js
performance.getEntriesByType('resource').filter(e => e.responseStatus >= 400)
```

## 6. Picking entities for baseline comparisons

Choose ids by SQL first (e.g. the app with the most `logical_flow` rows) so you have an
independent expected value for every number the UI renders. Note that person "involvement" counts
in SQL are per-involvement-row while the UI groups by distinct application — record both.

## Devin Secrets Needed

None — everything runs locally with the throwaway `postgres/postgres` container credentials.
