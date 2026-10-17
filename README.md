# Logcatter

[![](https://jitpack.io/v/connecttag/logcatter.svg)](https://jitpack.io/#connecttag/logcatter)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

A lightweight in-app Android Logcat reader and persistent logging framework. Allows applications to stream live logcat messages, filter by log levels, and store rotating log files on device storage for diagnostic reporting.

## Features

- 📜 **Live Log Streaming**: Exposes real-time and buffered logs via reactive Kotlin `Flow<LogMessage>`.
- 🔄 **Automatic Log Rotation**: `LogFileManager` automatically rotates logs based on max file size and max directory quotas.
- 🎯 **PID-Scoped Capture**: Captures only the current application process logs to eliminate background noise.
- ⏳ **Lifecycle Aware**: Automatically starts/stops with app process lifecycle via `ProcessLifecycleOwner`.
- 📦 **Structured Log Models**: Parses PID, TID, tag, log level (`VERBOSE`, `DEBUG`, `INFO`, `WARN`, `ERROR`, `ASSERT`), and message.

## Installation

Add JitPack repository to your root `settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven { url = java.net.URI("https://jitpack.io") }
    }
}
```

Add the dependency to your module's `build.gradle.kts`:

```kotlin
dependencies {
    implementation("com.github.connecttag:logcatter:1.0.0")
}
```

## Quick Start

### 1. Initialize in Application Class

```kotlin
import org.connecttag.core.logcatter.LogcatReader

class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        
        val logReader = LogcatReader.init(
            maxFileSize = 2 * 1024 * 1024L,   // 2MB per file
            maxFolderSize = 10 * 1024 * 1024L, // 10MB total directory size
            storageDir = cacheDir.absolutePath
        )
        
        // Start capturing
        logReader.start()
    }
}
```

### 2. Observe Live Logs in UI

```kotlin
lifecycleScope.launch {
    logReader.liveLogs.collect { logMessage ->
        println("[${logMessage.level}] ${logMessage.tag}: ${logMessage.message}")
    }
}
```

## License

```
Copyright 2026 Connect Tag

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0
```
