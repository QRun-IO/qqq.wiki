# High-Level Architecture

QQQ is built around a **metadata-driven architecture** where applications are defined through configuration rather than code. The framework handles the heavy lifting while you focus on business logic.

## Core Architecture

```mermaid
graph TB
    subgraph "QInstance (Metadata Layer)"
        A1[Tables & Data]
        A2[Actions & Logic]
        A3[Processes & Automation]
        A4[UI/UX Dashboard]
    end
    
    subgraph "Backend Modules"
        B1[RDBMS<br/>MySQL, Postgres]
        B2[Filesystem<br/>S3, Local]
        B3[MongoDB<br/>Document DB]
        B4[SQLite<br/>Embedded]
    end
    
    subgraph "Middleware Layer"
        C1[Javalin<br/>HTTP API]
        C2[PicoCLI<br/>Commands]
        C3[Lambda<br/>Functions]
        C4[Slack<br/>Bots]
    end
    
    subgraph "Frontend"
        D1[React Dashboard<br/>Material-UI + QQQ]
    end
    
    A1 --> B1
    A2 --> B2
    A3 --> B3
    A4 --> B4
    
    B1 --> C1
    B2 --> C2
    B3 --> C3
    B4 --> C4
    
    C1 --> D1
    C2 --> D1
    C3 --> D1
    C4 --> D1
```

## Key Design Principles

### 1. **Metadata-First**
Everything in QQQ is defined through metadata in the `QInstance`:
- **Tables**: Data structure, relationships, validation rules
- **Actions**: Business logic with Input/Output contracts
- **Processes**: Multi-step workflows and automation
- **UI**: Dashboard layouts, widgets, forms, navigation

### 2. **Action-Based Architecture**
Business logic lives in `AbstractQActionFunction` implementations:
```java
public class MyBusinessAction extends AbstractQActionFunction<MyInput, MyOutput> {
    @Override
    public MyOutput execute(MyInput input) throws QException {
        // Your business logic here
        return new MyOutput();
    }
}
```

### 3. **Context Management**
`QContext` provides thread-local state management:
- **QInstance**: Current application metadata
- **QSession**: User session and authentication
- **Transactions**: Database transaction context
- **Action Stack**: Call chain for debugging

### 4. **Pluggable Backend Modules**
Backend modules implement `QBackendModuleInterface`:
- **RDBMS**: MySQL, PostgreSQL, SQL Server support
- **Filesystem**: Local files, S3, cloud storage
- **MongoDB**: Document database operations
- **SQLite**: Embedded database support

## Data Flow

### **Request Flow:**
```mermaid
sequenceDiagram
    participant Client
    participant Javalin
    participant Middleware
    participant Action
    participant Backend
    participant Database
    
    Client->>Javalin: HTTP Request
    Javalin->>Middleware: Route Resolution
    Middleware->>Action: Action Execution
    Action->>Backend: Data Operation
    Backend->>Database: Query/Update
    Database-->>Backend: Result
    Backend-->>Action: Data
    Action-->>Middleware: Output
    Middleware-->>Javalin: Response
    Javalin-->>Client: JSON/HTML
```

### **Action Execution:**
```mermaid
flowchart TD
    A[Context Setup<br/>QContext.init] --> B[Input Validation<br/>AbstractActionInput]
    B --> C[Business Logic<br/>Your Action Code]
    C --> D[Data Persistence<br/>Backend Module]
    D --> E[Output Generation<br/>AbstractActionOutput]
```

## Module Architecture

### **Backend Core (`qqq-backend-core`)**
- **Models**: Data structures and metadata
- **Actions**: Business logic framework
- **Context**: Thread-local state management
- **Scheduler**: Job scheduling and automation
- **Logging**: Structured logging system

### **Backend Modules**
Each module provides specialized data operations:
- **RDBMS**: SQL queries, transactions, connection pooling
- **Filesystem**: File operations, S3 integration, path management
- **MongoDB**: Document operations, aggregation pipelines
- **SQLite**: Embedded database operations

### **Middleware (`qqq-middleware-*`)**
- **Javalin**: HTTP server with REST API endpoints
- **PicoCLI**: Command-line interface framework
- **Lambda**: AWS Lambda function support
- **Slack**: Slack bot integration

### **Frontend (`qqq-frontend-material-dashboard`)**
- **React 18**: Modern UI framework
- **TypeScript**: Type-safe development
- **Material-UI**: Component library
- **QQQ Integration**: Metadata-driven UI generation

## Extension Points

### **Custom Backend Modules**
Implement `QBackendModuleInterface`:
```java
public class MyCustomModule implements QBackendModuleInterface {
    public String getBackendType() { return "my-custom"; }
    // Implement required methods
}
```

### **Custom Actions**
Extend `AbstractQActionFunction`:
```java
public class MyCustomAction extends AbstractQActionFunction<MyInput, MyOutput> {
    // Your business logic
}
```

### **Custom UI Components**
Extend the React dashboard with custom widgets and forms.

## Deployment Architecture

### **Single JVM Deployment**
- All components run in one JVM
- Shared memory and context
- Simple deployment model

### **Distributed Deployment**
- Backend modules can run separately
- Middleware instances can scale horizontally
- Shared database for state

### **Cloud Deployment**
- Lambda functions for serverless
- S3 for file storage
- RDS for managed databases

---

*This architecture gives you the flexibility to build complex applications through configuration while maintaining the power to extend with custom code when needed.*
