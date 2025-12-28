# Android Development

Native Android client library for QQQ applications. Build Android apps that connect to QQQ backends with typed clients and metadata-aware components.

## Quick Links

- [qqq-android Repository](https://github.com/QRun-IO/qqq-android)
- [Home](Home)
- [Public API Overview](Public-API-Overview)

## Status

**Experimental** - Core functionality is under development. API may change.

## Overview

QQQ applications expose REST APIs that any client can consume. The Android library provides:

| Feature | Description |
|---------|-------------|
| **API Client** | Typed Kotlin client for QQQ REST endpoints |
| **Metadata Loading** | Fetch table and field definitions at runtime |
| **Record Operations** | Query, insert, update, delete records |
| **Process Execution** | Run backend processes from Android |

## Prerequisites

- Android Studio
- Android SDK 26+
- QQQ backend running (local or deployed)

## Installation

Add to your `build.gradle`:

```groovy
dependencies {
    implementation 'io.qrun:qqq-android:0.1.0'
}
```

## Quick Start

### Configure Client

```kotlin
val client = QqqClient.Builder()
    .baseUrl("https://your-qqq-app.com")
    .authToken("your-api-token")
    .build()
```

### Query Records

```kotlin
val orders = client.query("order")
    .filter("status", "pending")
    .limit(20)
    .execute()
```

### Modify Records

```kotlin
// Create
val newOrder = client.insert("order", mapOf(
    "customerName" to "Acme Corp",
    "total" to 100.00
))

// Update
client.update("order", 123, mapOf(
    "status" to "shipped"
))

// Delete
client.delete("order", 123)
```

### Run Processes

```kotlin
client.runProcess("orderSync")
```

## Roadmap

| Feature | Status |
|---------|--------|
| Core API client | In Progress |
| Offline caching | Planned |
| Background sync | Planned |
| UI components | Planned |
| Kotlin coroutines | Planned |

## See Also

- [qqq-android README](https://github.com/QRun-IO/qqq-android#readme) - Full documentation
- [Public API Overview](Public-API-Overview) - QQQ REST API reference
- [Building Locally](Building-Locally) - Backend development setup
