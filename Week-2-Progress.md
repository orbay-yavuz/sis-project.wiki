# Week 2 Progress (02.12 – 08.12)

## Done
- Docker Engine installed on Ubuntu (no Compose plugin)
- .env.example + load/validate configuration in scripts (#5)
- start.sh creates network and volume idempotently (#6)
- PostgreSQL container with init.sql schema, pg_isready readiness check (#7)

## Notes
- postgres:latest is 18+: volume must be mounted at /var/lib/postgresql
- pg_isready runs over TCP to skip the temporary init server

## Next
- Multi-stage Dockerfile, ./sis wrapper, stop.sh/status.sh, first Docker Hub push