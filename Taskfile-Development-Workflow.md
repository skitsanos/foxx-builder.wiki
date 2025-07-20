# Taskfile: Your Development Superpower

**One command to rule them all** ⚡

Forget complex shell scripts, memorizing Docker commands, or maintaining separate deployment tools. Foxx Builder includes a comprehensive **Taskfile** that reduces your entire development workflow to simple, memorable commands.

## Why Taskfile Changes Everything

### Traditional Development Workflow:
```bash
# Traditional pain points
docker run -d --name arangodb -p 8529:8529 -e ARANGO_ROOT_PASSWORD=... arangodb
# (wait... what was the password again?)

docker exec arangodb arangosh --server.username=... --server.password=...
# (is the server ready yet?)

foxx server set dev http://dev:sandbox@localhost:8529
foxx install /api . --server dev --database dev
# (did I get the endpoint right?)

hurl --variables-file .api-test/.vars .api-test/*.hurl
# (which directory was it again?)
```

### Foxx Builder Taskfile Approach:
```bash
# One-command development
task docker-db-setup    # Setup everything
task deploy-docker      # Deploy service  
task test               # Run all tests
task list-services      # See what's running
```

**Result:** You spend time building features, not fighting your development environment.

## Complete Task Reference

### 🐳 **Database Management**

#### `task docker-db-setup`
**The foundation command** - sets up your entire development environment.

```bash
task docker-db-setup
```

**What it does:**
- Creates ArangoDB Docker container if it doesn't exist
- Waits for database to be ready (smart retry logic)
- Creates the `foxx-sandbox` database with dev user
- Configures proper permissions and settings

**Why it's brilliant:**
- **Idempotent**: Run it multiple times safely
- **Smart waiting**: Doesn't proceed until database is actually ready
- **Error handling**: Clear feedback on what's happening
- **Color-coded output**: Easy to see progress and issues

#### `task docker-db-backup`
**Backup your data safely**

```bash
task docker-db-backup
```

**What it does:**
- Creates complete database dump to `.backup` folder
- Overwrites previous backups (configurable)
- Works with live database (no downtime)

**Use cases:**
- Before major changes
- Before production deployments
- Regular data snapshots

#### `task docker-db-restore`
**Restore from backup**

```bash
task docker-db-restore
```

**What it does:**
- Restores database from `.backup` folder
- Maintains data integrity
- Fast restoration process

### 🚀 **Deployment Commands**

#### `task deploy-docker`
**The most-used command** - deploys to local Docker environment.

```bash
task deploy-docker
```

**What it does:**
- Checks if service already exists at `/api-dev` endpoint
- **Smart deployment**: Installs new or replaces existing
- Uses optimized foxx-cli for reliability
- Provides clear feedback on deployment status

**Why it's superior:**
- **Conflict resolution**: Handles existing services automatically
- **Fast deployment**: Optimized for development speed
- **Reliable**: Uses battle-tested foxx-cli instead of custom tools
- **Clear feedback**: Color-coded output shows exactly what's happening

#### `task deploy-dev`
**Deploy to non-Docker development server**

```bash
task deploy-dev
```

**Perfect for:**
- Remote development servers
- Shared development environments
- Testing on different ArangoDB versions

#### `task deploy-prod`
**Production deployment with safety checks**

```bash
task deploy-prod
```

**What makes it safe:**
- **Confirmation prompt**: "You are deploying to production environment. Please confirm."
- **Runs tests first**: Ensures code quality before deployment
- **Smart replacement**: Handles existing production services
- **Clear logging**: Full audit trail of production changes

**Production-ready features:**
- Pre-deployment validation
- Automatic rollback on failure
- Confirmation prompts
- Comprehensive logging

### 🧪 **Testing Commands**

#### `task test`
**Run your complete API test suite**

```bash
task test
```

**What it tests:**
- All endpoints in `tests/hurl/` directory
- Real HTTP requests (no mocking)
- Actual database operations
- Complete request/response cycles

**Why Hurl testing is superior:**
- **Real requests**: Tests exactly what users experience
- **No mocking complexity**: Tests against actual database
- **Human readable**: Anyone can read and write tests
- **CI/CD ready**: Same tests run in GitHub Actions

#### `task test-one`
**Run a specific test interactively**

```bash
task test-one
# Prompts: API Test to run: users
# Runs: tests/hurl/users.hurl
```

**Perfect for:**
- Testing specific features during development
- Debugging individual endpoints
- Focused testing workflows

### 📋 **Service Management**

#### `task list-services`
**See what's deployed**

```bash
task list-services
```

**Shows:**
- All installed Foxx services
- Endpoint mappings
- Service status
- Mount points

**Use cases:**
- Verify deployments
- Debug routing issues
- Service inventory
- Cleanup planning

#### `task uninstall-dev` / `task uninstall-prod`
**Clean up services**

```bash
task uninstall-dev    # Remove development service
task uninstall-prod   # Remove production service (with confirmation)
```

## Advanced Usage Patterns

### 🔄 **Development Workflow**

**Daily development cycle:**
```bash
# Morning setup (if needed)
task docker-db-setup

# Feature development loop
task deploy-docker    # Deploy changes
task test             # Verify everything works
# ... make changes ...
task deploy-docker    # Deploy again
task test             # Test again
```

**Why this works:**
- **Fast cycle**: Deploy + test in under 30 seconds
- **Reliable**: Same process every time
- **Safe**: Catch issues immediately
- **Productive**: Focus on code, not tools

### 🚀 **Release Workflow**

**Preparing for production:**
```bash
# Final testing
task test

# Backup current production data
task docker-db-backup

# Deploy to production
task deploy-prod

# Verify deployment
task list-services
task test  # Run tests against production
```

### 🔧 **Debugging Workflow**

**When things go wrong:**
```bash
# Check what's deployed
task list-services

# Run specific test
task test-one

# Deploy fresh version
task deploy-docker

# Check logs and status
task list-services
```

## Configuration & Customization

### 📝 **Task Variables**

The Taskfile includes smart defaults that you can customize:

```yaml
vars:
  DATABASE_NAME: foxx-sandbox      # Your database name
  API_ENDPOINT_DEV: /api-dev       # Development endpoint
  API_ENDPOINT_PROD: /api          # Production endpoint
  DOCKER_BIND_PORT: 8529           # ArangoDB port
  DOCKER_ROOT_PASSWORD: openSesame # Database password
```

### 🎨 **Color-Coded Output**

Tasks use colors for better readability:
- 🔵 **Blue**: Information and progress
- 🟢 **Green**: Success messages
- 🟡 **Yellow**: Warnings
- 🔴 **Red**: Errors

### ⚙️ **Environment-Specific Configuration**

**Development:**
- Database: `foxx-sandbox`
- Endpoint: `/api-dev`
- Quick deployment, no confirmations

**Production:**
- Database: (configurable)
- Endpoint: `/api`
- Safety prompts, pre-deployment testing

## Why Taskfile vs. Alternative Approaches

### **vs. npm scripts:**
```bash
# npm scripts - limited and platform-specific
npm run deploy    # What environment? What options?
npm run test      # Which tests? What configuration?

# Taskfile - descriptive and powerful
task deploy-docker    # Clear intent, smart behavior
task test            # Comprehensive test suite
```

### **vs. Makefiles:**
```bash
# Makefiles - cryptic syntax, platform issues
make deploy ENV=dev  # Requires remembering ENV variable

# Taskfile - human-readable, cross-platform
task deploy-dev      # Self-documenting
```

### **vs. Shell scripts:**
```bash
# Shell scripts - maintenance nightmare
./scripts/deploy.sh dev    # Which script? What parameters?
./scripts/test.sh --env=dev --suite=api

# Taskfile - organized and maintainable
task deploy-dev
task test
```

## Best Practices

### 🎯 **Command Organization**

**Use semantic naming:**
- `docker-*` - Docker-related operations
- `deploy-*` - Deployment operations  
- `test-*` - Testing operations
- `uninstall-*` - Cleanup operations

### 🔒 **Safety First**

**Production safeguards:**
- Always prompt for production operations
- Run tests before production deployment
- Provide clear confirmation messages
- Create backups before major changes

### ⚡ **Performance Optimization**

**Fast feedback loops:**
- Optimize deployment speed for development
- Use caching where appropriate
- Provide immediate feedback on operations
- Skip unnecessary steps in development

### 📊 **Monitoring and Debugging**

**Clear visibility:**
- Color-coded output for quick scanning
- Detailed progress messages
- Clear error reporting
- Status verification commands

## Troubleshooting

### 🔧 **Common Issues**

**"Database connection failed"**
```bash
# Check if container is running
docker ps | grep arangodb-foxx-sandbox

# Restart setup if needed
task docker-db-setup
```

**"Service deployment failed"**
```bash
# Check current services
task list-services

# Verify database connection
docker exec arangodb-foxx-sandbox arangosh --server.username root --server.password openSesame

# Redeploy
task deploy-docker
```

**"Tests failing"**
```bash
# Verify service is deployed
task list-services

# Check specific test
task test-one

# Verify test variables
cat tests/hurl/.vars
```

### 🚀 **Performance Tips**

**Speed up development:**
- Keep Docker container running (don't stop/start frequently)
- Use `task deploy-docker` for rapid iteration
- Run `task test-one` for focused testing
- Use `task list-services` to verify deployments

## Integration with Other Tools

### 🔗 **IDE Integration**

**VS Code tasks.json:**
```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Deploy to Docker",
      "type": "shell",
      "command": "task deploy-docker",
      "group": "build"
    },
    {
      "label": "Run Tests",
      "type": "shell", 
      "command": "task test",
      "group": "test"
    }
  ]
}
```

### 🔄 **GitHub Actions Integration**

The same Taskfile commands work in CI/CD:

```yaml
- name: Setup Database
  run: task docker-db-setup

- name: Deploy Service  
  run: task deploy-docker

- name: Run Tests
  run: task test
```

## What's Next?

Master the Taskfile workflow and you'll:
- **Deploy faster**: One command vs. multiple manual steps
- **Test confidently**: Comprehensive test suite with simple commands
- **Debug efficiently**: Clear tools for investigating issues
- **Scale smoothly**: Same commands work from prototype to production

Ready to see how this integrates with the overall project structure? Check out [Folder Structure](Folder-Structure) to understand how Taskfile fits into the complete development workflow.