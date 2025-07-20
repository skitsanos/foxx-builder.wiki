# Running in Docker

Foxx-builder provides multiple ways to develop and test your APIs using Docker. The recommended approach is using **Taskfile commands** for streamlined local development.

## Quick Start with Taskfile (Recommended)

The easiest way to get started is using the built-in Taskfile commands that handle all Docker setup automatically:

### 1. Initial Setup
```bash
# Setup ArangoDB Docker container and database
task docker-db-setup
```

This command will:
- Create and start an ArangoDB Docker container named `arangodb-foxx-sandbox`
- Wait for ArangoDB to be ready
- Create the `foxx-sandbox` database with a `dev` user

### 2. Deploy Your Service
```bash
# Deploy your Foxx service
task deploy-docker
```

This automatically detects if the service exists and either installs or replaces it.

### 3. Test Your API
```bash
# Run API tests
task test
```

### 4. Other Useful Commands
```bash
# List installed services
task list-services

# Create database backup
task docker-db-backup

# Restore database from backup
task docker-db-restore
```

## Manual Docker Setup (Alternative)

If you prefer manual control or need to customize the setup, you can use the traditional approach:

### Docker Compose Configuration

The project includes a `docker-compose.yml` file:

```yaml
version: "3.9"
services:
  arangodb:
    restart: always
    container_name: "arangodb-dev"
    image: "arangodb/arangodb:latest"
    ports:
      - "8529:8529"
    environment:
      - ARANGO_ROOT_PASSWORD=openSesame
    volumes:
      - .backup:/backup
```

### Manual Setup Flow

1. **Start Docker container:**
```bash
yarn run docker:start
```
or manually:
```bash
docker compose -p foxx-backend -f docker-compose.yml up -d
```

2. **Setup the development database:**
```bash
yarn run docker:setup-db
```
or manually:
```bash
docker exec -it arangodb-dev arangosh --server.username root --server.password openSesame --javascript.execute-string "db._createDatabase('dev',{},[{username: 'dev', passwd: 'sandbox', active: true}]);"
```

3. **Register development database server with Foxx CLI:**
```bash
yarn run register-foxx-dev-server
```
or manually:
```bash
foxx server set dev http://dev:sandbox@localhost:8529
```

4. **Install Foxx Microservices on `/api` endpoint:**
```bash
yarn run install-foxx-dev
```
or manually:
```bash
foxx install /api . --server dev --database dev
```

During development, use the replace method:
```bash
yarn run replace-foxx-dev
```

## GitHub Actions Integration

The project includes automated CI/CD with GitHub Actions:

- **Automatic Testing**: Every push triggers API tests in a Docker environment
- **Deployment**: Tag releases (e.g., `v1.0.0`) trigger production deployment
- **Health Checks**: Automatic service verification after deployment

## Docker Data Backup and Restore

### Using Taskfile (Recommended)
```bash
# Create backup
task docker-db-backup

# Restore from backup
task docker-db-restore
```

### Manual Backup
```bash
docker exec -it arangodb-dev arangodump --overwrite true --server.database dev --server.username root --server.password openSesame --output-directory /backup
```

Data is backed up to the `.backup` folder (mounted as `/backup` in the container).

### Manual Restore
```bash
docker exec -it arangodb-dev arangorestore --server.database dev --server.username root --server.password openSesame --input-directory /backup
```

## Testing Your API

### Using Taskfile (Recommended)
```bash
task test
```

### Manual Testing with Hurl
```bash
# Run all tests
hurl --test --variables-file tests/hurl/.vars tests/hurl/*.hurl

# Run specific test
hurl --test --variables-file tests/hurl/.vars tests/hurl/hello.hurl
```

### Docker-based Hurl Testing
```bash
docker run --network host --rm -it -v "$(pwd)/tests/hurl":/app "orangeopensource/hurl:latest" --test --variables-file /app/.vars /app/hello.hurl
```

## Configuration Files

### Variables File (`tests/hurl/.vars`)
```
URL=http://localhost:8529/_db/foxx-sandbox/api-dev
```

### Docker Environment Variables
- `ARANGO_ROOT_PASSWORD`: Root password for ArangoDB (default: `openSesame`)
- Database: `foxx-sandbox`
- Dev User: `dev` / `sandbox`

## Troubleshooting

### Common Issues

1. **Container won't start**:
   ```bash
   docker ps -a | grep arangodb
   docker logs arangodb-foxx-sandbox
   ```

2. **Port already in use**:
   ```bash
   docker stop arangodb-foxx-sandbox
   docker rm arangodb-foxx-sandbox
   task docker-db-setup
   ```

3. **Service deployment fails**:
   ```bash
   task list-services  # Check current services
   foxx server list    # Verify server configuration
   ```

4. **Tests fail**:
   - Verify service is deployed: `task list-services`
   - Check service health: `curl http://localhost:8529/_db/foxx-sandbox/api-dev/`
   - Review test variables: `cat tests/hurl/.vars`

### Resources

- [ArangoDB Documentation](https://www.arangodb.com/docs/stable/)
- [ArangoDB Docker Hub](https://hub.docker.com/_/arangodb)
- [Foxx Framework Guide](https://www.arangodb.com/docs/stable/foxx.html)
- [Hurl Testing Tool](https://hurl.dev/)
- [Task Runner Documentation](https://taskfile.dev/)

For more examples of `arangodump` and `arangorestore`, refer to:
- [arangodump examples](https://www.arangodb.com/docs/stable/programs-arangodump-examples.html)
- [arangorestore examples](https://www.arangodb.com/docs/stable/programs-arangorestore-examples.html)