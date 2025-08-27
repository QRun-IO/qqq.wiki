# Core Modules

QQQ is built as a modular framework where each module has a specific responsibility. This gives you the flexibility to include only what you need while maintaining clean separation of concerns.

## Module Overview

```mermaid
graph TB
    subgraph "Backend Core"
        A[qqq-backend-core<br/>Foundation Framework]
    end
    
    subgraph "Backend Modules"
        B1[qqq-backend-module-rdbms<br/>Relational Databases]
        B2[qqq-backend-module-filesystem<br/>File & S3 Operations]
        B3[qqq-backend-module-mongodb<br/>Document Database]
        B4[qqq-backend-module-sqlite<br/>Embedded Database]
    end
    
    subgraph "Middleware"
        C1[qqq-middleware-javalin<br/>HTTP Server]
        C2[qqq-middleware-picocli<br/>CLI Commands]
        C3[qqq-middleware-lambda<br/>AWS Lambda]
        C4[qqq-middleware-slack<br/>Slack Integration]
    end
    
    subgraph "Frontend & Support"
        D1[qqq-frontend-material-dashboard<br/>React Dashboard]
        D2[qqq-openapi<br/>API Documentation]
        D3[qqq-language-support-javascript<br/>JS Execution]
    end
    
    A --> B1
    A --> B2
    A --> B3
    A --> B4
    
    A --> C1
    A --> C2
    A --> C3
    A --> C4
    
    A --> D1
    A --> D2
    A --> D3
```

## Backend Core

### **`qqq-backend-core`** - Foundation Framework
**Purpose**: The heart of QQQ that everything else builds on.

**What it provides:**
- **Action Framework**: `AbstractQActionFunction` for business logic
- **Context Management**: Thread-local state via `QContext`
- **Metadata Models**: `QInstance` container for application configuration
- **Scheduler**: Job scheduling and automation
- **Logging**: Structured logging system
- **Exception Handling**: `QException` hierarchy

**Dependencies**: None (this is the foundation)
**When to use**: Always - every QQQ application needs this.

## Backend Modules

### **`qqq-backend-module-rdbms`** - Relational Databases
**Purpose**: Handle all relational database operations.

**What it provides:**
- **Database Operations**: CRUD operations, queries, transactions
- **Connection Pooling**: C3P0-based connection management
- **SQL Support**: MySQL, PostgreSQL, SQL Server, H2
- **Transaction Management**: ACID compliance with rollback support
- **Query Optimization**: Join graphs and metadata-driven queries

**Dependencies**: `qqq-backend-core`
**When to use**: When you need to work with relational data (most applications).

### **`qqq-backend-module-filesystem`** - File & Cloud Storage
**Purpose**: Handle file operations across different storage backends.

**What it provides:**
- **Local Files**: Standard file system operations
- **AWS S3**: Cloud storage integration
- **SFTP**: Secure file transfer operations
- **Path Management**: Cross-platform path handling
- **File Metadata**: Size, timestamps, permissions

**Dependencies**: `qqq-backend-core`
**When to use**: File uploads, document storage, backup operations.

### **`qqq-backend-module-mongodb`** - Document Database
**Purpose**: Handle MongoDB document operations.

**What it provides:**
- **Document CRUD**: Create, read, update, delete documents
- **Aggregation**: MongoDB aggregation pipelines
- **Indexing**: Document indexing and optimization
- **Connection Management**: MongoDB driver integration

**Dependencies**: `qqq-backend-core`
**When to use**: When you need document-based data storage.

### **`qqq-backend-module-sqlite`** - Embedded Database
**Purpose**: Lightweight, embedded database operations.

**What it provides:**
- **Embedded Storage**: No external database server needed
- **File-Based**: Single file database storage
- **SQL Operations**: Standard SQL support
- **Portable**: Easy to deploy and distribute

**Dependencies**: `qqq-backend-core`
**When to use**: Desktop apps, embedded systems, simple applications.

## Middleware Modules

### **`qqq-middleware-javalin`** - HTTP Server
**Purpose**: Provide REST API and web server capabilities.

**What it provides:**
- **HTTP Server**: Javalin-based web server
- **REST Endpoints**: API endpoint generation from QQQ actions
- **Static Files**: Serve frontend assets and files
- **CORS Support**: Cross-origin resource sharing
- **OpenAPI Integration**: Automatic API documentation
- **Frontend Integration**: Material Dashboard hosting

**Dependencies**: `qqq-backend-core`, `qqq-openapi`
**When to use**: Web applications, REST APIs, browser-based UIs.

### **`qqq-middleware-picocli`** - Command Line Interface
**Purpose**: Provide command-line access to QQQ functionality.

**What it provides:**
- **CLI Commands**: Command-line interface for actions
- **Interactive Shell**: JLine3-based interactive shell
- **Command Parsing**: Automatic argument parsing and validation
- **Help Generation**: Built-in help and usage information

**Dependencies**: `qqq-backend-core`
**When to use**: Command-line tools, automation scripts, server administration.

### **`qqq-middleware-lambda`** - AWS Lambda
**Purpose**: Serverless deployment of QQQ applications.

**What it provides:**
- **Lambda Functions**: AWS Lambda integration
- **Serverless**: No server management required
- **Event-Driven**: AWS event integration
- **Scalable**: Automatic scaling based on demand

**Dependencies**: `qqq-backend-core`
**When to use**: Serverless applications, AWS-based deployments.

### **`qqq-middleware-slack`** - Slack Integration
**Purpose**: Integrate QQQ applications with Slack.

**What it provides:**
- **Slack Bots**: Bot integration for Slack workspaces
- **Command Handling**: Slack slash command processing
- **Message Integration**: Send/receive Slack messages
- **Workflow Integration**: Slack-based workflow triggers

**Dependencies**: `qqq-backend-core`
**When to use**: Team collaboration, workflow automation, notifications.

## Frontend & Support Modules

### **`qqq-frontend-material-dashboard`** - React Dashboard
**Purpose**: Provide a modern, responsive web interface.

**What it provides:**
- **React 18**: Modern React framework
- **TypeScript**: Type-safe development
- **Material-UI**: Professional component library
- **QQQ Integration**: Metadata-driven UI generation
- **Custom Widgets**: Extensible widget system
- **Responsive Design**: Mobile and desktop support

**Dependencies**: `qqq-backend-core`
**When to use**: Web applications, admin panels, user dashboards.

### **`qqq-openapi`** - API Documentation
**Purpose**: Generate and serve OpenAPI documentation.

**What it provides:**
- **API Documentation**: Automatic OpenAPI spec generation
- **Swagger UI**: Interactive API documentation
- **Schema Generation**: Request/response schema documentation
- **Endpoint Discovery**: Automatic endpoint documentation

**Dependencies**: `qqq-backend-core`
**When to use**: API development, third-party integration, developer documentation.

### **`qqq-language-support-javascript`** - JavaScript Execution
**Purpose**: Execute JavaScript code within QQQ applications.

**What it provides:**
- **JavaScript Engine**: Nashorn or GraalJS integration
- **Code Execution**: Runtime JavaScript evaluation
- **QQQ Integration**: Access to QQQ actions and data
- **Sandboxing**: Secure execution environment

**Dependencies**: `qqq-backend-core`
**When to use**: Dynamic business logic, scripting, custom calculations.

## Utility Modules

### **`qqq-utility-lambdas`** - Utility Functions
**Purpose**: Common utility functions and helpers.

**What it provides:**
- **Helper Functions**: Common utility operations
- **Data Processing**: Data transformation utilities
- **Validation**: Input validation helpers
- **Formatting**: Data formatting utilities

**Dependencies**: `qqq-backend-core`
**When to use**: Common utility functions, data processing, validation.

## Module Dependencies

```mermaid
graph TD
    A[qqq-backend-core] --> B1[qqq-backend-module-rdbms]
    A --> B2[qqq-backend-module-filesystem]
    A --> B3[qqq-backend-module-mongodb]
    A --> B4[qqq-backend-module-sqlite]
    
    A --> C1[qqq-middleware-javalin]
    A --> C2[qqq-middleware-picocli]
    A --> C3[qqq-middleware-lambda]
    A --> C4[qqq-middleware-slack]
    
    A --> D1[qqq-frontend-material-dashboard]
    A --> D2[qqq-openapi]
    A --> D3[qqq-language-support-javascript]
    
    C1 --> D2
    C1 --> B1
    C1 --> D3
```

## Choosing Your Modules

### **Minimal Setup** (Core Only)
```xml
<dependency>
    <groupId>com.kingsrook.qqq</groupId>
    <artifactId>qqq-backend-core</artifactId>
</dependency>
```
**Use case**: Building custom applications, embedding in other systems.

### **Standard Web App**
```xml
<dependency>
    <groupId>com.kingsrook.qqq</groupId>
    <artifactId>qqq-backend-core</artifactId>
</dependency>
<dependency>
    <groupId>com.kingsrook.qqq</groupId>
    <artifactId>qqq-backend-module-rdbms</artifactId>
</dependency>
<dependency>
    <groupId>com.kingsrook.qqq</groupId>
    <artifactId>qqq-middleware-javalin</artifactId>
</dependency>
<dependency>
    <groupId>com.kingsrook.qqq</groupId>
    <artifactId>qqq-frontend-material-dashboard</artifactId>
</dependency>
```
**Use case**: Full-stack web applications with database and UI.

### **CLI Tool**
```xml
<dependency>
    <groupId>com.kingsrook.qqq</groupId>
    <artifactId>qqq-backend-core</artifactId>
</dependency>
<dependency>
    <groupId>com.kingsrook.qqq</groupId>
    <artifactId>qqq-backend-module-rdbms</artifactId>
</dependency>
<dependency>
    <groupId>com.kingsrook.qqq</groupId>
    <artifactId>qqq-middleware-picocli</artifactId>
</dependency>
```
**Use case**: Command-line tools and automation scripts.

---

*Each module is designed to be independent and focused. Include only what you need to keep your applications lean and maintainable.*
