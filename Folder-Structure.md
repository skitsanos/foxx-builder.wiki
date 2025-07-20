# Project Structure: Organized for Success

**Every file has a purpose, every folder tells a story** 📁

One look at a Foxx Builder project and you instantly understand how everything fits together. No hunting through maze-like directories or wondering where to put new code.

## The Philosophy: Intuitive by Design

Traditional backend projects grow into chaotic messes:
- Routes scattered across multiple files
- Business logic mixed with infrastructure code  
- No clear pattern for new features
- Testing and deployment scripts everywhere

**Foxx Builder fixes this with thoughtful organization that scales from prototype to enterprise.**

## Complete Project Structure

Here's what a real Foxx Builder project looks like:

```
foxx-builder/
├── 📁 src/                          # Your application code
│   ├── 📁 builder/                  # Framework internals (usually untouched)
│   │   ├── 📁 auth/                 # JWT authentication system
│   │   ├── 📁 config/               # Configuration management
│   │   ├── 📁 database/             # Enhanced database operations
│   │   │   ├── 📁 vector/           # AI vector search
│   │   │   ├── index.js             # Main database utilities
│   │   │   └── transaction.js       # Transaction support
│   │   ├── 📁 email/                # Email service integration
│   │   ├── 📁 middleware/           # Custom middleware
│   │   ├── 📁 scheduler/            # Background task scheduler
│   │   ├── 📁 unified/              # Query builder system
│   │   ├── context-extensions.js    # Context utilities
│   │   ├── index.js                 # Main builder entry
│   │   └── parser.js                # Route parser
│   ├── 📁 routes/                   # Your API endpoints
│   │   ├── 📁 admin/                # Admin-only endpoints
│   │   │   └── 📁 scheduler/        # Task management
│   │   ├── 📁 auth/                 # Authentication routes
│   │   │   ├── 📁 login/
│   │   │   │   └── post.js          # POST /auth/login
│   │   │   └── 📁 signup/
│   │   │       └── post.js          # POST /auth/signup
│   │   ├── 📁 users/                # User management
│   │   │   ├── 📁 $id/              # Dynamic routes
│   │   │   │   ├── get.js           # GET /users/:id
│   │   │   │   └── put.js           # PUT /users/:id
│   │   │   ├── get.js               # GET /users
│   │   │   └── post.js              # POST /users
│   │   ├── 📁 health/
│   │   │   └── get.js               # GET /health
│   │   └── get.js                   # GET / (root endpoint)
│   ├── 📁 scripts/                  # Background job scripts
│   │   └── 📁 examples/
│   │       ├── email-task.js        # Email sending job
│   │       └── webhook-task.js      # Webhook processing
│   ├── 📁 tasks/                    # Scheduled task scripts
│   │   ├── cleanup-logs.js          # Log cleanup task
│   │   └── database-stats.js        # Database statistics
│   ├── index.js                     # Service entry point
│   └── setup.js                     # Database setup & initialization
├── 📁 tests/                        # Testing suite
│   ├── 📁 builder/                  # Framework tests
│   ├── 📁 hurl/                     # API integration tests
│   │   ├── hello.hurl               # Basic health checks
│   │   └── users.hurl               # User endpoint tests
│   └── README.md                    # Testing documentation
├── 📁 examples/                     # Code examples & documentation
│   ├── 📁 auth/                     # Authentication examples
│   ├── 📁 database/                 # Database operation examples
│   └── 📁 routes/                   # Route implementation examples
├── 📁 tools/                        # Development utilities
│   └── deploy.js                    # Deployment script
├── 📁 development_notes/            # Project documentation
├── 📁 docs/                         # Feature documentation
├── 📄 manifest.json                 # Foxx service configuration
├── 📄 package.json                  # Dependencies & scripts
├── 📄 Taskfile.yaml                 # Development automation
└── 📄 docker-compose.yml            # Local development setup
```

## The Magic in the Details

### 🎯 **`src/routes/` - Your API Lives Here**

This is where you spend 90% of your time. The structure directly maps to your API:

```
routes/
├── users/
│   ├── get.js           → GET /users
│   ├── post.js          → POST /users  
│   └── $id/
│       ├── get.js       → GET /users/:id
│       ├── put.js       → PUT /users/:id
│       └── delete.js    → DELETE /users/:id
```

**Why this works:**
- **Instant understanding**: New developers know exactly where endpoints are
- **Consistent patterns**: Every resource follows the same structure
- **Easy to scale**: Adding new endpoints is just creating files
- **Clear separation**: Each HTTP method has its own file

### 🔧 **`src/builder/` - The Engine Room**

You rarely need to touch this, but it's where the magic happens:

```
builder/
├── auth/                # JWT authentication & middleware
├── database/            # Enhanced database operations
│   └── vector/          # AI-powered search capabilities
├── config/              # Type-safe configuration management
├── email/               # Email service integration
├── scheduler/           # Background task system
└── unified/             # Query builder utilities
```

**Key insight:** This isn't just framework code - it's your competitive advantage. Features that take weeks to build in other frameworks are ready to use.

### 🎬 **Background Processing Architecture**

Unlike traditional setups where you need separate systems for jobs and tasks:

```
src/
├── scripts/             # One-time or triggered jobs
│   ├── email-task.js    # Email processing
│   └── webhook-task.js  # External integrations
└── tasks/               # Recurring scheduled tasks
    ├── cleanup-logs.js  # Daily maintenance
    └── generate-reports.js # Weekly reports
```

**Usage in your routes:**
```javascript
// Trigger a background job
const jobId = jobs.run('email-task', { userId, template: 'welcome' });

// Schedule a recurring task  
runTask('cleanup', 'cleanup-logs', { days: 30 }, 24 * 60 * 60 * 1000);
```

### 🧪 **Testing Structure That Works**

```
tests/
├── hurl/                # HTTP API tests (no mocking!)
│   ├── auth.hurl        # Authentication flows
│   ├── users.hurl       # User management
│   └── admin.hurl       # Admin functionality
└── builder/             # Framework unit tests
```

**Why Hurl over traditional testing:**
- **Real HTTP requests**: Test exactly what users experience
- **No mocking complexity**: Test against actual database
- **CI/CD integration**: Runs automatically in GitHub Actions
- **Human readable**: Anyone can understand and write tests

## Development Workflow Examples

### Creating a New Feature

Let's say you want to add a "posts" feature:

```bash
# 1. Create the route structure
mkdir -p src/routes/posts/\$id

# 2. Create the endpoints
touch src/routes/posts/get.js          # List posts
touch src/routes/posts/post.js         # Create post
touch src/routes/posts/\$id/get.js     # Get specific post
touch src/routes/posts/\$id/put.js     # Update post
touch src/routes/posts/\$id/delete.js  # Delete post

# 3. Add tests
touch tests/hurl/posts.hurl

# 4. Deploy and test
task deploy-docker
task test
```

**That's it!** No route registration, no configuration files, no complex setup.

### Adding Background Processing

```bash
# 1. Create the job script
touch src/scripts/process-post.js

# 2. Use in any route
# jobs.run('process-post', { postId, action: 'moderate' })

# 3. For scheduled tasks
touch src/tasks/daily-digest.js
# runTask('digest', 'daily-digest', {}, 24 * 60 * 60 * 1000)
```

## Configuration Files Explained

### `manifest.json` - Service Configuration
```json
{
  "name": "my-api",
  "version": "1.0.0",
  "description": "My awesome API",
  "main": "src/index.js",
  "configuration": {
    "jwt_secret": {
      "type": "string", 
      "required": true
    }
  }
}
```

### `Taskfile.yaml` - Development Automation
```yaml
tasks:
  docker-db-setup:     # Setup database container
  deploy-docker:       # Deploy to local container
  test:               # Run API tests
  list-services:      # Show deployed services
```

### `setup.js` - Database Initialization
```javascript
// Runs once when service is first installed
// Creates collections, indexes, initial data
const collections = [
  { name: 'users', indexes: [{ fields: ['email'], unique: true }] },
  { name: 'posts', indexes: [{ fields: ['authorId'] }] }
];
```

## What Makes This Structure Special

### 🚀 **Scales from Startup to Enterprise**
- **Small projects**: Just a few route files, everything works
- **Large projects**: Clear patterns for organizing hundreds of endpoints
- **Team projects**: Everyone knows where everything goes

### 🧠 **Mental Model Alignment**
- **API structure** = **File structure**
- **URL paths** = **Folder paths**  
- **HTTP methods** = **File names**

### 🔄 **Future-Proof Organization**
- Adding new features doesn't break existing patterns
- Refactoring is straightforward (just move files)
- Clear separation between your code and framework code

### 📊 **Real-World Benefits**

**New developer onboarding:**
- Day 1: Understands where everything is
- Day 2: Can create new endpoints confidently
- Week 1: Contributing meaningful features

**Code reviews:**
- Reviewers know exactly where to look
- Changes are obvious and contained
- No confusion about file purposes

**Maintenance:**
- Bug fixes are easy to locate
- Features can be removed cleanly
- Performance issues are isolated

Ready to see how routes actually work? Check out [API Routes](Routes) to understand the endpoint system that makes this structure so powerful.