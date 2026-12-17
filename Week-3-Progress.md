# Week 3 Progress (09.12 – 18.12)

## Done
- Database layer with libpqxx: StudentRepository, one transaction per operation (#12)
- CRUD commands add / list / update / delete with exit codes (#13)
- Input validation, error handling and logging to logs/sis.log (#14)
- 17 tests: 11 unit + 6 integration incl. rollback, run with ./scripts/test.sh (#15)
- GitHub Actions CI: shellcheck, build + tests against PostgreSQL, Docker build (#16)
- reset.sh (#17), INSTALL.md / MANUAL.md / final README (#18)
- Release v1.0: tag, GitHub release, Docker Hub image v1.0 (#19)