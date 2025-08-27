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

### **Metadata-First**
Everything in QQQ is defined through metadata in the `QInstance`:
- **Tables**: Data structure, relationships, validation rules
- **Actions**: Business logic with Input/Output contracts
- **Processes**: Multi-step workflows and automation
- **UI**: Dashboard layouts, widgets, forms, navigation

### **Action-Based Architecture**
Business logic lives in `AbstractQActionFunction` implementations that define Input/Output contracts and execute business logic.

### **Context Management**
`QContext` provides thread-local state management for QInstance, sessions, transactions, and action execution context.

### **Pluggable Backend Modules**
Backend modules implement `QBackendModuleInterface` to provide specialized data storage and processing capabilities.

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

## Extension Points

### **Backend Modules**
Implement `QBackendModuleInterface` to add new storage backends or data processing engines.

### **Actions**
Extend `AbstractQActionFunction` to implement custom business logic with typed Input/Output contracts.

### **Metadata Producers**
Implement `MetaDataProducerInterface` to define new metadata types and populate QInstance configurations.

### **Middleware**
Add new server types, protocol support, or integration layers by implementing middleware interfaces.

---

*For detailed module information, see [Core Modules](Core-Modules). For development workflow, see [Building Locally](Building-Locally). For API details, see [Public API Overview](Public-API-Overview).*
