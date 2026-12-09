# Week 2 Progress (02.12 – 08.12)

## Done
- Docker Engine installed on Ubuntu (no Compose plugin)
- .env.example + load/validate configuration in scripts (#5)
- start.sh creates network and volume idempotently (#6)
- PostgreSQL container with init.sql schema, pg_isready readiness check (#7)
- Multi-stage Dockerfile, app runs as non-root, image ~30 MB (#8)
- ./sis wrapper runs the CLI in a short-lived container (#9)
- stop.sh (keeps data) and status.sh (#10)
- First image pushed to Docker Hub: orbayyavuz/sis-project-app:v0.1 (#11)

## Notes
- postgres:latest is 18+: volume must be mounted at /var/lib/postgresql
- pg_isready runs over TCP to skip the temporary init server

## Next (Week 3)
- libpqxx connection layer and CRUD with transactions
- Validation, error handling, logging
- Unit + integration tests, GitHub Actions CI
- reset.sh, INSTALL.md / MANUAL.md, v1.0 release