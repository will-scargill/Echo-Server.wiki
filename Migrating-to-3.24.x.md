The switch to public keys for tracking permissions requires a reset of the userRoles table in the database. To upgrade your database for use in v3.24.x perform the following steps.

1. Ensure the container is running: `docker-compose up -d`
2. Run the command `docker exec [container_name] alembic upgrade b9ac01`
3. Delete the file `key.txt` in the `data` directory
4. Stop the container: `docker-compose down`
5. Pull the latest version of Echo: `docker pull ghcr.io/will-scargill/echo:latest`
6. Start the container: `docker-compose up -d`

This will cause Echo to believe it is a fresh install, and will allow you to use the `letmein` command with the key located in the key.txt file. 