# Docker Compose – PostgreSQL Volume Persistence Lab

## 1. Objective

Understand how Docker named volumes preserve database data independently of container lifecycle.

In this lab, I deployed PostgreSQL using Docker Compose, created a database table, inserted a test record, removed the PostgreSQL container and recreated it using the same external volume.

The original database record remained available after container recreation.

## 2. Environment

- OS: Ubuntu Linux
- Docker Engine: 29.9.2
- Docker Compose: 5.7.0
- Database: PostgreSQL 17
- Volume driver: local
- Volume name: postgres-data

## 3. Project Structure

```text
compose-volume-lab/
├── compose.yaml
├── .env.example
├── .gitignore
└── README.md
```

The actual `.env` file contains the local database password and is excluded from Git.

## 4. Create a Named Volume

Create the volume manually:

```bash
docker volume create postgres-data
```

Verify it:

```bash
docker volume ls
docker volume inspect postgres-data
```

Observed mount point:

```text
/var/lib/docker/volumes/postgres-data/_data
```

Docker creates and manages this directory automatically. It does not need to be created manually.

## 5. Docker Compose Configuration

File: `compose.yaml`

```yaml
services:
  db:
    image: postgres:17
    environment:
      POSTGRES_DB: devops_lab
      POSTGRES_USER: labuser
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?Set POSTGRES_PASSWORD in .env}
    volumes:
      - postgres-data:/var/lib/postgresql/data

volumes:
  postgres-data:
    external: true
```

### Configuration explanation

- `services`: Defines the application services.
- `db`: PostgreSQL service name.
- `image`: Uses the PostgreSQL 17 image.
- `environment`: Configures the database name, user and password.
- `volumes`: Mounts persistent storage into the container.
- `external: true`: Tells Compose to reuse an already-existing Docker volume.

### Volume mapping

```text
postgres-data : /var/lib/postgresql/data
      LEFT                 RIGHT
Named Docker volume    Container mount path
```

Docker manages the physical storage location on the host.

## 6. Environment Configuration

Create a local environment file:

```bash
cp .env.example .env
nano .env
```

Set a suitable local practice password:

```dotenv
POSTGRES_PASSWORD=your_local_secret
```

The `.env` file is excluded from Git through `.gitignore`.

Never commit actual database passwords or other secrets.

## 7. Start PostgreSQL

Run:

```bash
docker compose up -d
```

Check the container:

```bash
docker compose ps
```

Check database logs:

```bash
docker compose logs db
```

Expected log message:

```text
database system is ready to accept connections
```

## 8. Connect to PostgreSQL

Run:

```bash
docker compose exec db psql -U labuser -d devops_lab
```

This executes the PostgreSQL CLI inside the existing running database container.

## 9. Create a Test Table

Execute inside the PostgreSQL prompt:

```sql
CREATE TABLE persistence_test (
    id SERIAL PRIMARY KEY,
    message TEXT NOT NULL
);
```

Expected output:

```text
CREATE TABLE
```

## 10. Insert Test Data

```sql
INSERT INTO persistence_test (message)
VALUES ('Docker volume persistence test');
```

Expected output:

```text
INSERT 0 1
```

Verify the record:

```sql
SELECT * FROM persistence_test;
```

Observed result:

```text
 id |            message
----+--------------------------------
  1 | Docker volume persistence test
```

Exit PostgreSQL:

```sql
\q
```

## 11. Recreate the Container

Remove the Compose container and network:

```bash
docker compose down
```

The external named volume remains available.

Recreate the services:

```bash
docker compose up -d
```

Check the container:

```bash
docker compose ps
```

Connect again:

```bash
docker compose exec db psql -U labuser -d devops_lab
```

Run the verification query:

```sql
SELECT * FROM persistence_test;
```

### Observed result

```text
 id |            message
----+--------------------------------
  1 | Docker volume persistence test
```

The original database record was still present after the PostgreSQL container was removed and recreated.

## 12. Why Did the Data Survive?

A Docker container has its own writable layer. Data stored only in that layer can be lost when the container is removed.

A named volume provides storage independently of the container.

In this lab:

- The PostgreSQL container was removed.
- The external volume `postgres-data` remained.
- The recreated PostgreSQL container mounted the same volume.
- The original database records were available again.

## 13. Important Docker Commands

| Command | Purpose |
|---|---|
| `docker volume create postgres-data` | Create a named volume |
| `docker volume ls` | List volumes |
| `docker volume inspect postgres-data` | Inspect a volume |
| `docker compose up -d` | Start services in the background |
| `docker compose ps` | Check service status |
| `docker compose logs db` | View database logs |
| `docker compose exec db ...` | Execute a command inside the running database container |
| `docker compose down` | Remove Compose containers and network |

### Important volume-removal distinction

This lab uses an external volume (`external: true`).

- `docker compose down` does not remove it.
- `docker compose down -v` also does not remove an external volume.
- `docker volume rm postgres-data` explicitly removes the external volume and its data.

For Compose-managed named volumes, `docker compose down -v` can remove the declared volumes.

Always verify which volume is being removed before performing destructive operations.

## 14. Docker Compose Networking

If a Flask application runs in another service in the same Compose project, it can communicate with PostgreSQL through the Compose network.

Example database connection settings:

```text
Host: db
Port: 5432
Database: devops_lab
Username: labuser
```

The hostname is the Compose service name `db`, not `localhost`.

The PostgreSQL port is not published to the host in this lab.

## 15. Key Learnings

1. Understand Docker named volumes.
2. Understand container lifecycle versus persistent storage.
3. Configure external volumes in Docker Compose.
4. Use environment variables for database credentials.
5. Understand `docker compose exec`.
6. Understand service discovery through Docker Compose networking.
7. Verify database persistence after container recreation.
8. Distinguish persistent storage from backups.

## 16. Production Considerations

Docker volumes provide persistence, but they are not backups.

Production environments also require:

- Database backup and restore procedures.
- Access control and secret management.
- Storage monitoring and capacity management.
- Tested disaster recovery procedures.
- Appropriate storage durability and availability.


