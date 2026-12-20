# Troubleshooting

| Problem | Solution |
|---|---|
| permission denied on docker.sock | sudo usermod -aG docker $USER, then log in again or run newgrp docker |
| .env not found | cp .env.example .env |
| PostgreSQL not ready after 60s | docker logs sis-db, increase DB_WAIT_TIMEOUT |
| Database container is not running | ./scripts/start.sh |
| Broken data or schema | ./scripts/reset.sh then ./scripts/start.sh |
| postgres 18+ fails with /var/lib/postgresql/data mount | mount the volume at /var/lib/postgresql instead |