# Best Practices for Foxx Microservices

**Production-ready patterns from real-world experience** 🎯

Building Foxx microservices that scale requires more than just knowing the API. These battle-tested practices will help you avoid common pitfalls and build maintainable, performant services from day one.

## 🏗️ Architecture & Design Patterns

### **Single Responsibility Principle**

**Do this:**
```javascript
// Good: Focused user management service
// routes/users/post.js
module.exports = {
  name: 'Create User',
  handler: (req, res) => {
    const { db, auth } = module.context;
    
    // Single, clear responsibility
    const user = db.insert('users', req.body);
    const token = auth.encode({ userId: user._key });
    
    return { user, token };
  }
};
```

**Not this:**
```javascript
// Bad: Mixed responsibilities
module.exports = {
  name: 'Create User and Send Email and Update Analytics',
  handler: (req, res) => {
    // User creation
    const user = db.insert('users', req.body);
    
    // Email sending (should be background job)
    sendWelcomeEmail(user.email);
    
    // Analytics tracking (should be middleware)
    trackUserSignup(user);
    
    // Payment processing (should be separate service)
    createStripeCustomer(user);
    
    return { user };
  }
};
```

**Why it matters:**
- **Easier testing**: Each endpoint has a clear purpose
- **Better maintainability**: Changes are isolated and predictable
- **Clearer debugging**: Issues are easier to trace
- **Team scalability**: Different developers can work on different services

### **Resource-Based URL Design**

**Follow RESTful patterns consistently:**

```
✅ Good URL Structure:
/users                 # GET: List users, POST: Create user
/users/123             # GET: Get user, PUT: Update user, DELETE: Delete user
/users/123/posts       # GET: User's posts, POST: Create post for user
/users/123/posts/456   # GET: Specific post, PUT: Update post

❌ Avoid RPC-style URLs:
/getUserById/123
/createNewUser
/updateUserEmail
/deleteUserAccount
```

**Implementation:**
```javascript
// routes/users/get.js - List users
// routes/users/post.js - Create user
// routes/users/[id]/get.js - Get specific user
// routes/users/[id]/put.js - Update user
// routes/users/[id]/posts/get.js - Get user's posts
```

### **Context Utilities First**

**Leverage built-in utilities before writing custom code:**

```javascript
// ✅ Good: Use context utilities
const { db, auth, jobs, config } = module.context;

// Database operations
const users = await db.find('users', { active: true }, { limit: 20 });

// Authentication
const token = auth.encode({ userId: user._key });

// Background processing
jobs.run('sendWelcomeEmail', { userId: user._key });

// Configuration
const maxUsers = config.getNumber('limits.maxUsers', 1000);
```

```javascript
// ❌ Bad: Reinventing the wheel
const { query, db } = require('@arangodb');
const jwt = require('jsonwebtoken');

// Manual database query (harder to maintain)
const users = query`
  FOR user IN users
    FILTER user.active == true
    LIMIT 20
    RETURN user
`.toArray();

// Manual JWT handling (security risks)
const token = jwt.sign({ userId: user._key }, 'hardcoded-secret');
```

## 🔒 Security Best Practices

### **Input Validation Always**

**Use comprehensive validation schemas:**

```javascript
// ✅ Excellent validation
module.exports = {
  name: 'Create User',
  body: {
    type: 'object',
    properties: {
      username: { 
        type: 'string', 
        minLength: 3, 
        maxLength: 30,
        pattern: '^[a-zA-Z0-9_]+$'
      },
      email: { 
        type: 'string', 
        format: 'email',
        maxLength: 255
      },
      password: { 
        type: 'string', 
        minLength: 8,
        maxLength: 128
      },
      age: {
        type: 'integer',
        minimum: 13,
        maximum: 120
      }
    },
    required: ['username', 'email', 'password'],
    additionalProperties: false  // Prevent extra fields
  },
  handler: (req, res) => {
    // Input is automatically validated
    const { username, email, password, age } = req.body;
    // ... safe to use
  }
};
```

**Why comprehensive validation matters:**
- **Security**: Prevents injection attacks and malformed data
- **Data integrity**: Ensures consistent data quality
- **Error handling**: Clear error messages for invalid input
- **API documentation**: Schema serves as documentation

### **Authentication Patterns**

**Use built-in auth utilities properly:**

```javascript
// ✅ Secure authentication pattern
const { auth } = module.context;

// Create tokens with appropriate claims
const token = auth.encode({
  userId: user._key,
  roles: user.roles || ['user'],
  permissions: user.permissions || [],
  expiresIn: '7d'
});

// Validate tokens properly
const payload = auth.decode(token);
if (auth.isExpired(token)) {
  res.throw(401, 'Token expired');
}
```

**Route-level protection:**
```javascript
// routes/admin/users/get.js
module.exports = {
  name: 'Admin: List Users',
  requiresAuth: true,
  requiresRole: 'admin',
  
  handler: (req, res) => {
    // req.user is automatically populated
    const users = module.context.db.find('users', {});
    return { users, requestedBy: req.user.username };
  }
};
```

### **Secure Configuration Management**

**Use the config system properly:**

```javascript
// ✅ Secure configuration access
const { config } = module.context;

// Type-safe configuration with defaults
const jwtSecret = config.getString('auth.jwtSecret');
const maxRetries = config.getNumber('api.maxRetries', 3);
const enableDebug = config.getBoolean('debug.enabled', false);

// Environment-specific settings
const emailApiKey = config.getString('email.apiKey');
const dbUrl = config.getString('database.url');
```

**In manifest.json:**
```json
{
  "configuration": {
    "auth.jwtSecret": {
      "type": "string",
      "required": true,
      "description": "JWT signing secret (use strong random value)"
    },
    "email.apiKey": {
      "type": "string", 
      "required": false,
      "description": "Email service API key"
    }
  }
}
```

**Never do this:**
```javascript
// ❌ Security anti-patterns
const secret = 'hardcoded-secret';  // Never hardcode secrets
const apiKey = process.env.API_KEY; // ArangoDB doesn't have process.env
const config = require('./config.json'); // Don't commit secrets to repo
```

## 🚀 Performance Optimization

### **Database Query Optimization**

**Use indexes effectively:**

```javascript
// setup.js - Define proper indexes
const collections = [
  {
    name: 'users',
    indexes: [
      { fields: ['email'], unique: true },      // Fast user lookup
      { fields: ['username'], unique: true },   // Fast username lookup
      { fields: ['createdAt'] },                // Date range queries
      { fields: ['roles'] },                    // Role-based filtering
      { fields: ['status', 'lastLogin'] }       // Compound index for complex queries
    ]
  },
  {
    name: 'posts',
    indexes: [
      { fields: ['authorId'] },                 // User's posts
      { fields: ['category', 'publishedAt'] },  // Category browsing
      { fields: ['tags[*]'] },                  // Tag searching
      { fields: ['status'] }                    // Published/draft filtering
    ]
  }
];
```

**Efficient querying patterns:**

```javascript
// ✅ Optimized queries
const { db } = module.context;

// Use indexed fields for filtering
const activeUsers = await db.find('users', 
  { status: 'active' },           // Uses index
  { 
    limit: 20, 
    sort: { createdAt: -1 },      // Uses index
    fields: ['username', 'email'] // Only return needed fields
  }
);

// Complex queries with proper indexing
const recentPosts = await db.query(`
  FOR post IN posts
    FILTER post.status == 'published'    // Uses index
    AND post.publishedAt > @since        // Uses compound index
    SORT post.publishedAt DESC           // Uses index
    LIMIT @count
    RETURN {
      title: post.title,
      author: post.authorId,
      publishedAt: post.publishedAt
    }
`, { since: Date.now() - 86400000, count: 50 });
```

### **Caching Strategies**

**Use built-in caching wisely:**

```javascript
const { db } = module.context;

// ✅ Cache expensive queries
const popularPosts = await db.find('posts',
  { views: { $gt: 1000 } },
  { 
    useCache: true,
    cacheTtl: 300000,  // 5 minutes
    limit: 10,
    sort: { views: -1 }
  }
);

// ✅ Cache configuration data
const siteSettings = await db.find('settings',
  {},
  {
    useCache: true,
    cacheTtl: 3600000  // 1 hour - settings rarely change
  }
);
```

**Don't cache user-specific data:**
```javascript
// ❌ Don't cache user-specific data
const userPosts = await db.find('posts',
  { authorId: userId },
  { useCache: true }  // Bad: This is user-specific!
);
```

### **Background Processing**

**Use jobs for heavy operations:**

```javascript
// ✅ Offload heavy work to background jobs
module.exports = {
  name: 'Upload Avatar',
  handler: (req, res) => {
    const { jobs } = module.context;
    
    // Quick response to user
    const uploadId = crypto.uuidv4();
    
    // Process image in background
    jobs.run('processImage', {
      uploadId,
      userId: req.user.id,
      imageData: req.body.image
    });
    
    return { 
      uploadId, 
      status: 'processing',
      message: 'Image upload started' 
    };
  }
};
```

**Background job script (src/scripts/processImage.js):**
```javascript
// Heavy processing happens here
module.exports = ({ uploadId, userId, imageData }) => {
  // Resize image
  // Generate thumbnails  
  // Upload to CDN
  // Update database
  // Send notification
};
```

## 🧪 Testing Best Practices

### **Comprehensive API Testing**

**Use Hurl for realistic testing:**

```hurl
# tests/hurl/users.hurl

# Test user creation
POST {{URL}}/users
Content-Type: application/json
{
  "username": "testuser",
  "email": "test@example.com", 
  "password": "securepassword123"
}

HTTP 200
[Asserts]
jsonpath "$.success" == true
jsonpath "$.user.username" == "testuser"
jsonpath "$.user.email" == "test@example.com"
jsonpath "$.token" exists

[Captures]
userId: jsonpath "$.user.id"
authToken: jsonpath "$.token"

# Test authentication with token
GET {{URL}}/users/{{userId}}
Authorization: Bearer {{authToken}}

HTTP 200
[Asserts]
jsonpath "$.user.username" == "testuser"

# Test unauthorized access
GET {{URL}}/users/{{userId}}

HTTP 401

# Test user update
PUT {{URL}}/users/{{userId}}
Authorization: Bearer {{authToken}}
Content-Type: application/json
{
  "email": "newemail@example.com"
}

HTTP 200
[Asserts]
jsonpath "$.user.email" == "newemail@example.com"
```

**Why Hurl is superior for API testing:**
- **Real HTTP requests**: Tests actual network behavior
- **No mocking complexity**: Tests against real database
- **Easy to read**: Anyone can understand the tests
- **CI/CD ready**: Same tests run locally and in GitHub Actions

### **Test Data Management**

**Create isolated test data:**

```javascript
// routes/test-helpers/setup.js (for test environments only)
module.exports = {
  createTestUser: (userData = {}) => {
    const { db } = module.context;
    
    const testUser = {
      username: `test_${Date.now()}`,
      email: `test_${Date.now()}@example.com`,
      password: crypto.sha384('testpassword'),
      status: 'active',
      roles: ['user'],
      ...userData
    };
    
    return db.insert('users', testUser);
  },
  
  cleanupTestData: () => {
    const { db } = module.context;
    
    // Remove test users
    db.query(`
      FOR user IN users
        FILTER user.username LIKE 'test_%'
        REMOVE user IN users
    `);
  }
};
```

## 🔄 Background Jobs & Scheduling

### **Job Design Patterns**

**Create robust, reusable job scripts:**

```javascript
// src/scripts/sendEmail.js
module.exports = ({ to, template, data, context }) => {
  try {
    const emailService = require('../builder/email');
    
    // Validate required parameters
    if (!to || !template) {
      throw new Error('Missing required parameters: to, template');
    }
    
    // Send email
    const result = emailService.send({
      to,
      template,
      data: data || {},
      provider: context.configuration.emailProvider || 'default'
    });
    
    // Log success
    console.log(`Email sent successfully to ${to}, template: ${template}`);
    
    return { success: true, messageId: result.messageId };
    
  } catch (error) {
    // Log error for debugging
    console.error(`Email sending failed:`, error);
    
    // Re-throw for job retry logic
    throw error;
  }
};
```

**Use jobs appropriately:**
```javascript
// ✅ Good job usage
jobs.run('sendEmail', {
  to: user.email,
  template: 'welcome',
  data: { username: user.username }
}, {
  delay: 1000,      // 1 second delay
  maxFailures: 3    // Retry up to 3 times
});

// ✅ Another good example
jobs.run('generateReport', {
  userId: user._key,
  reportType: 'monthly',
  month: '2024-01'
}, {
  delay: 300000,    // 5 minute delay (off-peak processing)
  maxFailures: 1    // Don't retry report generation
});
```

### **Scheduled Tasks**

**Create maintenance tasks:**

```javascript
// src/tasks/cleanup-logs.js
module.exports = ({ days = 30, context }) => {
  const { db } = require('@arangodb');
  
  try {
    const cutoffDate = Date.now() - (days * 24 * 60 * 60 * 1000);
    
    // Clean up old log entries
    const result = db._query(`
      FOR log IN logs
        FILTER log.timestamp < @cutoff
        REMOVE log IN logs
        RETURN OLD
    `, { cutoff: cutoffDate });
    
    const deletedCount = result.toArray().length;
    console.log(`Cleaned up ${deletedCount} old log entries (older than ${days} days)`);
    
    return { deletedCount, cutoffDate };
    
  } catch (error) {
    console.error('Log cleanup failed:', error);
    throw error;
  }
};
```

**Schedule recurring tasks:**
```javascript
// In setup.js or route handlers
const { runTask } = module.context;

// Daily log cleanup at 2 AM
runTask(
  'daily-cleanup',
  'cleanup-logs', 
  { days: 30 },
  24 * 60 * 60 * 1000  // 24 hours
);

// Weekly report generation
runTask(
  'weekly-reports',
  'generate-weekly-report',
  { reportType: 'user-activity' },
  7 * 24 * 60 * 60 * 1000  // 7 days
);
```

## 📁 Code Organization

### **Route Structure**

**Organize routes logically:**

```
src/routes/
├── auth/                    # Authentication
│   ├── login/post.js
│   ├── logout/post.js
│   └── refresh/post.js
├── users/                   # User management
│   ├── get.js              # List users
│   ├── post.js             # Create user
│   └── [id]/
│       ├── get.js          # Get user
│       ├── put.js          # Update user
│       ├── delete.js       # Delete user
│       └── avatar/
│           ├── post.js     # Upload avatar
│           └── delete.js   # Remove avatar
├── admin/                   # Admin-only endpoints
│   ├── users/
│   ├── reports/
│   └── scheduler/
└── webhooks/               # External integrations
    ├── stripe/
    ├── github/
    └── slack/
```

### **Shared Utilities**

**Create reusable utilities:**

```javascript
// src/utils/validation.js
const joi = require('joi');

module.exports = {
  userSchema: joi.object({
    username: joi.string().min(3).max(30).alphanum().required(),
    email: joi.string().email().required(),
    password: joi.string().min(8).required(),
    firstName: joi.string().max(50),
    lastName: joi.string().max(50)
  }),
  
  postSchema: joi.object({
    title: joi.string().min(1).max(200).required(),
    content: joi.string().min(1).required(),
    tags: joi.array().items(joi.string().max(50)).max(10),
    status: joi.string().valid('draft', 'published').default('draft')
  })
};
```

**Use in routes:**
```javascript
// routes/users/post.js
const { userSchema } = require('../../utils/validation');

module.exports = {
  name: 'Create User',
  body: userSchema,
  handler: (req, res) => {
    // Validation already handled
    const { db } = module.context;
    const user = db.insert('users', req.body);
    return { user };
  }
};
```

## 🚨 Error Handling

### **Consistent Error Responses**

**Use standard error format:**

```javascript
// ✅ Good error handling
module.exports = {
  name: 'Get User',
  handler: (req, res) => {
    const { db } = module.context;
    const { id } = req.pathParams;
    
    try {
      const user = db.get('users', id);
      
      if (!user) {
        res.throw(404, {
          error: 'User not found',
          code: 'USER_NOT_FOUND',
          userId: id
        });
      }
      
      return { user };
      
    } catch (error) {
      if (error.isArangoError) {
        // Handle database-specific errors
        if (error.errorNum === 1202) {
          res.throw(404, {
            error: 'User not found',
            code: 'USER_NOT_FOUND',
            userId: id
          });
        }
      }
      
      // Re-throw unexpected errors
      throw error;
    }
  }
};
```

### **Graceful Degradation**

**Handle service failures gracefully:**

```javascript
module.exports = {
  name: 'Create User with Welcome Email',
  handler: (req, res) => {
    const { db, jobs, config } = module.context;
    
    // Core functionality (must succeed)
    const user = db.insert('users', req.body);
    
    // Optional functionality (can fail gracefully)
    try {
      if (config.getBoolean('email.enabled', true)) {
        jobs.run('sendWelcomeEmail', {
          userId: user._key,
          email: user.email
        });
      }
    } catch (emailError) {
      // Log error but don't fail the request
      console.warn('Failed to schedule welcome email:', emailError.message);
    }
    
    return { 
      user,
      emailScheduled: true  // Assume success for better UX
    };
  }
};
```

## 🔍 Monitoring & Debugging

### **Structured Logging**

**Log meaningful information:**

```javascript
module.exports = {
  name: 'Process Payment',
  handler: (req, res) => {
    const { amount, userId } = req.body;
    
    // Log request start
    console.log(`Payment processing started`, {
      userId,
      amount,
      timestamp: new Date().toISOString(),
      requestId: req.headers['x-request-id']
    });
    
    try {
      // Process payment
      const result = processPayment({ amount, userId });
      
      // Log success
      console.log(`Payment processed successfully`, {
        userId,
        amount,
        paymentId: result.id,
        duration: Date.now() - startTime
      });
      
      return { success: true, paymentId: result.id };
      
    } catch (error) {
      // Log error with context
      console.error(`Payment processing failed`, {
        userId,
        amount,
        error: error.message,
        stack: error.stack
      });
      
      throw error;
    }
  }
};
```

### **Health Checks**

**Implement comprehensive health endpoints:**

```javascript
// routes/health/get.js
module.exports = {
  name: 'Health Check',
  handler: (req, res) => {
    const { db, config } = module.context;
    
    const health = {
      status: 'healthy',
      timestamp: new Date().toISOString(),
      version: config.getString('app.version', 'unknown'),
      checks: {}
    };
    
    try {
      // Database connectivity
      const dbTest = db.query('RETURN DATE_NOW()').toArray();
      health.checks.database = {
        status: 'healthy',
        responseTime: Date.now() - startTime
      };
      
      // External services
      if (config.getBoolean('email.enabled')) {
        health.checks.email = checkEmailService();
      }
      
      // Job queue
      health.checks.jobs = {
        status: 'healthy',
        pendingJobs: getJobQueueStatus()
      };
      
    } catch (error) {
      health.status = 'unhealthy';
      health.checks.database = {
        status: 'unhealthy',
        error: error.message
      };
    }
    
    // Return appropriate HTTP status
    const statusCode = health.status === 'healthy' ? 200 : 503;
    res.status(statusCode);
    
    return health;
  }
};
```

## 🎯 Summary: The Foxx Builder Way

### **Key Principles**
1. **Leverage the framework** - Use context utilities instead of reinventing
2. **Security first** - Validate everything, use proper authentication
3. **Performance matters** - Index wisely, cache appropriately, use background jobs
4. **Test realistically** - Use Hurl for real HTTP testing
5. **Organize logically** - Clear structure, single responsibility
6. **Handle errors gracefully** - Fail fast, log meaningfully, degrade gracefully
7. **Monitor actively** - Health checks, structured logging, meaningful metrics

### **Development Workflow**
1. **Design** - Plan your routes and data structures
2. **Implement** - Use Foxx Builder patterns and utilities
3. **Test** - Write Hurl tests for all endpoints
4. **Deploy** - Use Taskfile for consistent deployment
5. **Monitor** - Watch logs and health metrics
6. **Iterate** - Improve based on real usage

Ready to dive deeper into specific areas? Check out:
- [Context Utilities](Context-Utilities) - Master the built-in utilities
- [Taskfile Development Workflow](Taskfile-Development-Workflow) - Optimize your development process
- [API Routes](Routes) - Advanced routing patterns
- [GitHub Actions CI/CD](GitHub-Actions-CI-CD) - Production deployment strategies