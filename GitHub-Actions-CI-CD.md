# Production-Ready CI/CD from Day One

**Deploy with confidence, not fear** 🚀

Most backend projects leave CI/CD as an afterthought. You build your API, then spend weeks figuring out how to deploy it safely. **Foxx Builder flips this script** - you get enterprise-grade CI/CD from the moment you clone the repository.

## Why Our CI/CD Approach is Different

### Traditional Project CI/CD Setup:
```
❌ Week 1: Build your API
❌ Week 2-3: Set up CI/CD pipeline
❌ Week 4: Debug deployment issues  
❌ Week 5: Add proper testing
❌ Week 6+: Fix security issues
```

### Foxx Builder CI/CD:
```
✅ Day 1: Clone repo, start building
✅ Day 1: Push code → automatic testing & deployment
✅ Day 1: Production-ready pipeline included
```

**The difference?** We've done the hard work for you. Our CI/CD pipeline represents months of refinement and best practices, ready to use immediately.

## What You Get Out of the Box

Three powerful workflows that most teams spend months building:

### 🧪 **CI/CD Pipeline** - Zero-Config Testing
Every push triggers a complete test cycle that mirrors production exactly. No flaky tests, no environment differences.

### 🔒 **Code Quality** - Security-First Scanning  
Automatic security audits, dependency checks, and code quality analysis. Sleep better knowing vulnerabilities are caught before deployment.

### 🚀 **Deployment** - Production-Grade Automation
One-click deployments with automatic rollback, health checks, and release management.

## CI/CD Pipeline Workflow

### Triggers
- Push to `master`, `main`, or `develop` branches
- Pull requests to `master` or `main` branches

### What It Does
1. **Environment Setup**
   - Sets up Ubuntu runner with Bun runtime
   - Installs project dependencies
   - Installs Foxx CLI and Hurl testing tools

2. **ArangoDB Setup**
   - Starts ArangoDB container with host networking
   - Creates test database with development user
   - Waits for database to be ready

3. **Service Deployment**
   - Deploys Foxx service to test environment
   - Configures test variables dynamically
   - Verifies service installation

4. **API Testing**
   - Runs Hurl API tests against deployed service
   - Generates test reports and artifacts
   - Uploads results for review

### Example Workflow Run
```yaml
name: CI/CD Pipeline
on:
  push:
    branches: [master, main, develop]
  pull_request:
    branches: [master, main]

jobs:
  api-test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
      - name: Start ArangoDB
      - name: Setup Bun
      - name: Install dependencies
      - name: Install Foxx CLI
      - name: Install Hurl
      - name: Wait for ArangoDB
      - name: Setup Database
      - name: Register Foxx API services
      - name: Install API services
      - name: Update test variables
      - name: Run API tests
      - name: Upload test results
```

## Code Quality Workflow

### Triggers
- Push to `master`, `main`, or `develop` branches
- Pull requests to `master` or `main` branches

### What It Does
1. **Code Checks**
   - Scans for TODO/FIXME comments
   - Detects console.log statements
   - Searches for hardcoded secrets

2. **Security Scanning**
   - Checks for eval() usage
   - Scans for SQL injection patterns
   - Audits dependencies for vulnerabilities

3. **Documentation Validation**
   - Verifies README files exist
   - Checks for code documentation

4. **Dependency Health**
   - Validates package.json
   - Checks for outdated dependencies

### Security Features
- No ESLint dependency (considered outdated for this project)
- Focused on essential security and quality checks
- Fast execution with minimal overhead

## Deployment Workflow

### Triggers
- **Automatic**: Git tags starting with 'v' (e.g., `v1.0.0`, `v2.1.3`)
- **Manual**: Workflow dispatch with environment selection

### Environment Support
- **Staging**: Manual deployment for testing
- **Production**: Automated deployment on version tags

### Deployment Process
1. **Package Creation**
   - Creates clean deployment package
   - Excludes development files and dependencies
   - Generates timestamped archives

2. **Service Deployment**
   - Deploys to specified ArangoDB instance
   - Uses secure credential management
   - Handles service replacement automatically

3. **Health Verification**
   - Performs health checks after deployment
   - Validates service endpoints
   - Ensures deployment success

4. **Release Management**
   - Creates GitHub releases for tagged versions
   - Includes deployment information
   - Generates release notes

### Required Secrets
Configure these secrets in your GitHub repository:

```
ARANGO_HOST=https://your-arangodb-server.com
ARANGO_DATABASE=your_database_name
ARANGO_USERNAME=your_deployment_user
ARANGO_PASSWORD=your_deployment_password
```

## Setting Up GitHub Actions

### 1. Repository Configuration

No additional setup is required - workflows are included with the project. However, you may want to:

1. **Configure Branch Protection**
   - Require status checks to pass
   - Require pull request reviews
   - Restrict pushes to main branch

2. **Set Up Deployment Secrets**
   - Navigate to Settings → Secrets and variables → Actions
   - Add production deployment credentials

### 2. Environment Configuration (Optional)

For enhanced security, set up protected environments:

1. Go to Settings → Environments
2. Create `staging` and `production` environments
3. Add protection rules:
   - Required reviewers for production
   - Branch restrictions
   - Environment-specific secrets

### 3. Status Badges

Add status badges to your README:

```markdown
![CI/CD Pipeline](https://github.com/username/repo/workflows/CI/CD%20Pipeline/badge.svg)
![Code Quality](https://github.com/username/repo/workflows/Code%20Quality/badge.svg)
```

## Local Development Integration

### Testing Locally
Before pushing, test your changes locally using the same tools:

```bash
# Setup local environment (matches CI)
task docker-db-setup
task deploy-docker

# Run the same tests as CI
task test

# Check service status
task list-services
```

### Debugging Workflow Issues
1. **Enable Debug Logging**
   ```
   Set ACTIONS_STEP_DEBUG=true in repository secrets
   ```

2. **Check Workflow Logs**
   - View detailed logs in Actions tab
   - Download artifacts for offline analysis

3. **Test Commands Locally**
   ```bash
   # Test ArangoDB setup
   docker run --name test-arango --network host -e ARANGO_ROOT_PASSWORD=openSesame -d arangodb/arangodb:latest
   
   # Test service deployment
   foxx server set test http://root:openSesame@localhost:8529
   foxx install /api . --server test --database _system
   
   # Test API calls
   curl http://localhost:8529/_db/_system/api/
   ```

## Workflow Customization

### Modifying CI/CD Pipeline
Edit `.github/workflows/ci.yml` to:
- Add custom test steps
- Change database configuration
- Modify deployment targets
- Add notification steps

### Adding Custom Checks
Edit `.github/workflows/code-quality.yml` to:
- Add linting rules
- Include additional security scans
- Custom documentation checks

### Deployment Customization
Edit `.github/workflows/deploy.yml` to:
- Change deployment strategies
- Add rollback capabilities
- Include additional health checks
- Customize release notes

## Best Practices

### 1. Branch Strategy
- Use feature branches for development
- Require pull requests to main/master
- Tag releases consistently (v1.0.0, v1.0.1, etc.)

### 2. Testing Strategy
- Write comprehensive Hurl tests
- Test both success and error cases
- Keep tests independent and idempotent

### 3. Deployment Strategy
- Use staging environment for testing
- Deploy to production only through tags
- Monitor deployments and set up alerts

### 4. Security
- Never commit secrets to repository
- Use environment-specific configurations
- Regularly rotate deployment credentials
- Review workflow permissions

## Troubleshooting

### Common Issues

1. **Tests Failing in CI but Passing Locally**
   - Check test variable configuration
   - Verify database setup differences
   - Review GitHub Actions logs

2. **Deployment Failures**
   - Verify deployment secrets are set
   - Check ArangoDB server accessibility
   - Ensure deployment user has permissions

3. **Workflow Not Triggering**
   - Check branch name patterns
   - Verify workflow file syntax
   - Review repository permissions

### Debug Commands
```bash
# Check workflow status
gh run list

# View specific run
gh run view [run-id]

# View logs
gh run view [run-id] --log

# Re-run failed workflow
gh run rerun [run-id]
```

## Migration from Circle CI

This GitHub Actions setup replaces the previous Circle CI configuration with equivalent functionality plus additional features:

### Improvements Over Circle CI
- ✅ Native GitHub integration
- ✅ No external service dependency
- ✅ Better secret management
- ✅ Environment-based deployments
- ✅ Automatic release management
- ✅ Cost efficiency (included with GitHub)

### Migration Benefits
- Unified platform for code and CI/CD
- Better pull request integration
- Enhanced security controls
- Simplified workflow management

## Resources

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Workflow Syntax Reference](https://docs.github.com/en/actions/reference/workflow-syntax-for-github-actions)
- [ArangoDB Foxx Documentation](https://www.arangodb.com/docs/stable/foxx.html)
- [Hurl Testing Tool](https://hurl.dev/)
- [Bun Runtime](https://bun.sh/)