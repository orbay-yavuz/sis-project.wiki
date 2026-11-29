# Week 1 Progress (25.11 – 01.12)

## Done
- GitHub and Docker Hub accounts created with school email
- Repository with `main` and `develop`, ruleset blocks direct pushes (tested)
- GitHub Projects board with automation, 3 milestones, 19 issues
- Base files: README, LICENSE (MIT), .gitignore (#1)
- PR template with self-review checklist (#2)
- C++ skeleton with CMake, C++17, libpqxx detected (#3)
- start.sh / stop.sh skeletons, strict mode + trap, shellcheck clean (#4)

## Decisions
- CMake + pkg-config for libpqxx
- Merge commits instead of squash to keep history
- Shared helpers in scripts/lib.sh

## Next week
- Network, volume and PostgreSQL container via start.sh
- pg_isready readiness check
- Multi-stage Dockerfile, first Docker Hub push