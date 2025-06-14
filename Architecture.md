# Architecture

## Design Goals

The architecture of Obsidian Tasks Sync is structured to achieve the following goals:

* 🧩 **Decoupling** between Obsidian and external task platforms
* 🔁 **Two-way synchronization** with minimal data loss
* 🔒 **User-isolated authentication**
* 📦 **Extensibility** to future providers (Microsoft To Do, Todoist, Notion)

---

## High-Level Diagram

```
Obsidian (Markdown Vault)
     │
     ▼
Plugin Core (plugin.ts)
     │
     ├── Commands Layer (Command Palette Actions)
     ├── Sync Service Layer (use cases)
     ├── Adapter Interface (ITaskAdapter)
     │       ├── GoogleTaskAdapter
     │       └── [Future: TodoistAdapter, NotionAdapter...]
     └── Infrastructure Layer
             ├── Google API Client
             └── Auth Handler (OAuth2)
```

---

## Key Modules

### Plugin Entry: `plugin.ts`

* Registers commands
* Hooks into lifecycle events of Obsidian
* Injects dependencies into service layer

### Commands: `src/commands/`

* UI-driven actions triggered by Command Palette
* Include logic like `TurnIntoGoogleTask`, `SyncFromRemote`

### Features & Sync Logic: `src/features/`

* Core logic for transforming markdown to API format and back
* Handles conflict resolution, deduplication, status tracking

### Adapter Layer: `src/features/adapter.ts`

* Exposes a common interface `ITaskAdapter`
* Implements:

  ```ts
  export interface ITaskAdapter {
    createTask(task: LocalTask): Promise<RemoteTask>
    syncFromRemote(): Promise<LocalTask[]>
    updateTask(taskId, updates): Promise<void>
  }
  ```
* Enables plug-and-play support for other task platforms

### GoogleTaskAdapter: `src/infrastructure/google/`

* Implements `ITaskAdapter` for Google Tasks
* Uses official `googleapis` client

### Auth Handler: `google-auth-library`

* Handles OAuth2 client flow and token refresh
* Each user registers their own credentials (privacy and quota management)

---

## Sync Strategy

* Local tasks are identified using `gtask:` syntax in markdown
* Remote tasks contain `notes` field with an embedded Obsidian link for back-reference
* Conflict detection uses timestamp and completion status
* All sync is **idempotent**: repeated actions do not cause duplication

---

## Extensibility

To add support for another platform:

1. Implement a new adapter that follows `ITaskAdapter`
2. Configure API keys & auth flow
3. Plug it into the service layer
4. Optionally expose via new commands

Example:

```ts
class MicrosoftToDoAdapter implements ITaskAdapter {
  async createTask(...) { ... }
  async syncFromRemote() { ... }
}
```

---

## Platform Independence

* No Google-specific logic leaks into core features
* Authentication and task operations abstracted
* Plugin remains testable by mocking adapter interfaces

---

## Known Constraints

* Some limitations come from Google Tasks API (no subtasks)
* Markdown parsing must follow strict format to work reliably
* OAuth credential setup requires technical knowledge (documented in Installation)

---

## Future Architecture Enhancements

* Background sync daemon
* Web dashboard for task inspection
* Unified task schema mapping library
* Platform capability detection (e.g., supports reminders or not)

---
