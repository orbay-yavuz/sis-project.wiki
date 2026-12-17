# Demo Script (presentation)

1. `./scripts/reset.sh` — clean start
2. `./scripts/start.sh` — network, volume, DB, image are created
3. `./scripts/start.sh` again — everything "already exists" (idempotent)
4. `./sis add --id 1001 --name Ali --surname Yilmaz --dept CSE --email ali@school.edu`
5. `./sis add --id 1002 --name Ayse --surname Kaya --dept EEE --email ayse@school.edu`
6. `./sis list`
7. `./sis update --id 1001 --email ali.yilmaz@school.edu` then `./sis list`
8. `./sis delete --id 1002`
9. Errors: duplicate id, invalid email, unknown id → clear messages, exit codes
10. `./scripts/stop.sh` → `./scripts/start.sh` → `./sis list` — data survived (volume)
11. `./scripts/status.sh`, `cat logs/sis.log`
12. `./scripts/test.sh` — 17/17 passed
13. Show GitHub: green Actions run, PRs, board; Docker Hub page