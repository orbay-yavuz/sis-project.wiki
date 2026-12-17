# Architecture

## Containers
- **sis-db**: official postgres:latest image, data in named volume `sis-pgdata` mounted at /var/lib/postgresql (PostgreSQL 18+ layout)
- **sis-app**: our multi-stage image (~30 MB), runs as non-root user, started per command with `--rm`
- Both on private bridge network `sis-net`; the app reaches the DB by container name. No ports published.

## C++ layers
| Layer | File | Role |
|---|---|---|
| CLI | src/cli.cpp | parse command/options, print results, exit codes 0/1/2 |
| Validation | src/validator.cpp | id, text fields, email regex |
| Data access | src/database.cpp | parameterized SQL, pqxx::work per write (commit / automatic rollback) |
| Logging | src/logger.cpp | timestamped file log |

## Key decisions
- Bash orchestration instead of Docker Compose (course rule), every script idempotent
- pg_isready over TCP so the temporary init server is not treated as ready
- Integration tests use their own schema (sis_test) so real data is never touched
- Merge commits (no squash) to keep the full history