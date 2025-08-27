# qqq (Platform & Server)

QQQ is a **Low-code Application Framework for Engineers**. It's built for rapid development of admin panels, data-driven apps, and custom dashboards.

## What QQQ Does

QQQ gives you a complete framework for building business applications without starting from scratch. You define your data models, business logic, and UI through configuration and metadata - then QQQ handles the heavy lifting.

**Core Capabilities:**
- **Data Management**: RDBMS, filesystem, MongoDB, SQLite support
- **Business Logic**: Actions, processes, automation, scheduled jobs
- **User Interface**: React dashboard with Material-UI components
- **API Layer**: REST endpoints, CLI tools, Lambda functions
- **Extensibility**: Custom modules, widgets, and integrations

## System Architecture

```mermaid
graph LR
    subgraph "Frontend"
        A[React Dashboard<br/>Material-UI]
    end
    
    subgraph "Middleware"
        B[Javalin HTTP Server<br/>PicoCLI Commands<br/>Lambda Functions]
    end
    
    subgraph "Backend"
        C[Core Framework<br/>RDBMS Module<br/>Filesystem Module<br/>MongoDB Module]
    end
    
    A <--> B
    B <--> C
```

- **Frontend**: Material Dashboard with custom widgets and forms
- **Middleware**: HTTP server, CLI tools, Lambda functions
- **Backend**: Core framework + specialized modules (RDBMS, filesystem, etc.)

## Quick Start

1. **Build locally**: `mvn clean install` (see [Building Locally](Building-Locally))
2. **Run sample**: `qqq-sample-project` shows a complete working app
3. **Extend**: Add your own modules, actions, and UI components

## Key Modules

- **`qqq-backend-core`**: Framework foundation (actions, models, processes)
- **`qqq-backend-module-rdbms`**: Database operations and queries
- **`qqq-backend-module-filesystem`**: File and S3 operations
- **`qqq-middleware-javalin`**: HTTP server and REST API
- **`qqq-frontend-material-dashboard`**: React dashboard framework

## Development Workflow

- **Feature branches** → `develop` → **Release branches** → `main`
- **Automated CI/CD** with CircleCI (builds, tests, publishes)
- **Semantic versioning** with automated release management
- **Maven Central** publishing for all artifacts

## Getting Help

- **Architecture**: [High-Level Architecture](High-Level-Architecture)
- **Development**: [Building Locally](Building-Locally), [Developer Onboarding](Developer-Onboarding)
- **Workflow**: [Branching & Versioning](Branching-and-Versioning)
- **Releases**: [Release Flow](Release-Flow)

---

*QQQ is built by [Kingsrook](https://qrun.io) - making engineers more productive.*
