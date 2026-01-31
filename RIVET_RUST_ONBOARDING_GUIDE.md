# Rivet Rust Onboarding Guide

**A comprehensive guide for new contributors coming from Zig/TypeScript backgrounds**

---

## Table of Contents

1. [What is Rivet?](#what-is-rivet)
2. [Why Does Rivet Exist?](#why-does-rivet-exist)
3. [Architecture Overview](#architecture-overview)
4. [Key Concepts](#key-concepts)
5. [Rust for Zig/TypeScript Developers](#rust-for-zigtypescript-developers)
6. [Project Structure](#project-structure)
7. [Core Engine Packages](#core-engine-packages)
8. [Development Setup](#development-setup)
9. [Building and Testing](#building-and-testing)
10. [Code Style and Conventions](#code-style-and-conventions)
11. [Patterns and Best Practices](#patterns-and-best-practices)
12. [Contributing Workflow](#contributing-workflow)
13. [Key File Locations](#key-file-locations)
14. [Common Tasks](#common-tasks)
15. [Debugging and Troubleshooting](#debugging-and-troubleshooting)

---

## What is Rivet?

Rivet is an **open-source platform for building stateful backends using Actors**. Actors are long-lived processes that keep state in memory alongside compute, eliminating the need for database round-trips on every request.

### The Core Idea

Think of each actor as a tiny server with its own memory. You can create millions of them (one per user, per document, per game session) and they scale automatically.

```typescript
import { actor } from "rivetkit";

export const chatRoom = actor({
  // In-memory, persisted state
  state: { messages: [] },

  // Type-safe RPC
  actions: {
    sendMessage: (c, user, text) => {
      // High performance writes - no database query!
      c.state.messages.push({ user, text });

      // Realtime built-in
      c.broadcast("newMessage", { user, text });
    },
  },
});
```

### Key Features

| Feature | Description |
|---------|-------------|
| **Stateful Compute** | State lives with compute for sub-millisecond reads/writes |
| **Realtime Built-In** | WebSocket events without extra infrastructure |
| **Hibernation** | Actors sleep when idle and wake instantly with zero cold starts |
| **Infinitely Scalable** | Auto-scale from zero to millions of actors |
| **Fault Tolerant** | Automatic failover with state integrity |
| **Type-Safe** | End-to-end TypeScript types from actor to client |
| **Run Anywhere** | Self-host or use Rivet Cloud |

---

## Why Does Rivet Exist?

### The Problem with Traditional Architectures

Traditional backend architectures suffer from a fundamental bottleneck: **every request requires a database query**.

```
Traditional Flow:
User Request → Server → Database Query → Server → Response
                           ↑
                    (Latency bottleneck)
```

This creates:
- **High latency**: Network round-trips to databases add 1-10ms+ per request
- **Scaling complexity**: Database connections become a bottleneck
- **State management pain**: Caching layers add complexity and staleness issues
- **Realtime difficulty**: Pub/sub systems add more infrastructure

### Rivet's Solution

Rivet keeps state **in-memory, collocated with compute**:

```
Rivet Flow:
User Request → Actor (state already in memory) → Response
                           ↑
                    (Sub-millisecond)
```

**Key insight**: Each actor is like a mini-database + server combined. State is automatically persisted to durable storage in the background, but reads/writes happen directly in memory.

### The Actor Model

Rivet implements the **Actor Model**, a proven pattern where:
- Each actor is an isolated unit with its own state
- Actors communicate via message passing (no shared memory)
- Actors can be distributed across machines transparently
- Failures are isolated (one actor crashing doesn't affect others)

---

## Architecture Overview

Rivet consists of two main components:

### 1. RivetKit (TypeScript)

The client/server library for building actors. Located in `/rivetkit-typescript/`.

- Works with any TypeScript/JavaScript runtime
- Can run standalone for development
- Connects to Rivet Engine for production scale
- Also available for Rust, Python, and Swift (experimental)

### 2. Rivet Engine (Rust)

The high-performance orchestration layer. Located in `/engine/`.

This is where you'll be working. It handles:
- Actor lifecycle management
- State persistence
- Multi-region distribution
- Request routing
- Durable execution

### How They Connect

```
┌─────────────────────────────────────────────────────────────────┐
│                        Rivet Engine (Rust)                       │
│                                                                  │
│  ┌──────────┐  ┌───────────┐  ┌────────┐  ┌─────────────────┐   │
│  │  Guard   │  │  Pegboard │  │ Epoxy  │  │   UniversalDB   │   │
│  │ (Proxy)  │  │  (Actor   │  │ (Multi-│  │   (Durable      │   │
│  │          │  │   Mgmt)   │  │ Region)│  │    Storage)     │   │
│  └────┬─────┘  └─────┬─────┘  └────┬───┘  └────────┬────────┘   │
│       │              │             │                │            │
│       └──────────────┴─────────────┴────────────────┘            │
│                              │                                   │
│                     ┌────────┴────────┐                          │
│                     │    Gasoline     │                          │
│                     │ (Durable Exec)  │                          │
│                     └─────────────────┘                          │
└────────────────────────────────────────────────────────────────  │
                               │
                               │ Runner Protocol (BARE)
                               │
┌──────────────────────────────┴───────────────────────────────────┐
│                    Runners (TypeScript/Node.js)                   │
│                                                                   │
│   ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐  │
│   │   Actor 1       │  │    Actor 2      │  │    Actor 3      │  │
│   │ (User session)  │  │  (Chat room)    │  │  (Game match)   │  │
│   └─────────────────┘  └─────────────────┘  └─────────────────┘  │
└──────────────────────────────────────────────────────────────────┘
```

---

## Key Concepts

### Actors

An **Actor** is a long-lived process with:
- **State**: In-memory data that persists across requests
- **Actions**: RPC methods clients can call
- **Events**: Realtime broadcast to connected clients
- **Lifecycle hooks**: onWake, onSleep, onConnect, onDisconnect

```typescript
// Example: A complete actor with all features
export const demo = actor({
  createState: (_c, input) => ({
    count: 0,
    lastMessage: "",
  }),

  onWake: (c) => {
    c.log.info("Actor woke up!");
  },

  onSleep: (c) => {
    c.log.info("Actor going to sleep...");
  },

  actions: {
    increment: (c, amount: number = 1) => {
      c.state.count += amount;
      c.broadcast("countChanged", { count: c.state.count });
      return c.state.count;
    },
  },

  options: {
    sleepTimeout: 5_000, // Sleep after 5 seconds of inactivity
  },
});
```

### Actor Identity

Each actor has:
- **Actor ID**: A globally unique UUID (auto-generated)
- **Actor Key** (optional): A human-readable name (must be DNS-compliant, kebab-case)
- **Namespace**: Isolation unit (like a project/environment)

### Crash Policies

When an actor crashes, Rivet can:
- **Sleep**: Mark as sleeping (default for graceful exits)
- **Restart**: Automatically restart with backoff
- **Destroy**: Remove permanently

### Gasoline (Durable Execution Engine)

Located in `/engine/packages/gasoline/`.

Gasoline handles **durable workflows** - multi-step operations that can survive crashes:

```rust
#[workflow]
pub async fn example_workflow(ctx: &mut WorkflowCtx, input: &Input) -> Result<()> {
    // Step 1: This result is persisted
    let user = ctx.activity(CreateUserInput { ... }).await?;

    // Step 2: If we crash here and restart, Step 1 won't re-execute
    ctx.activity(SendWelcomeEmailInput { user_id: user.id }).await?;

    // Step 3: Wait for external signal (can take days)
    let verification = ctx.listen::<VerificationSignal>().await?;

    // Step 4: Continue after signal received
    ctx.activity(ActivateUserInput { user_id: user.id }).await?;

    Ok(())
}
```

Key Gasoline concepts:
- **Workflows**: Durable multi-step operations
- **Activities**: Single operations with automatic retry
- **Signals**: Durable inter-workflow communication
- **Messages**: Ephemeral status updates

### Pegboard (Actor Orchestrator)

Located in `/engine/packages/pegboard/`.

Manages the entire actor lifecycle:
1. Actor creation and key reservation
2. Allocation to runners
3. State management
4. Hibernation and wakeup
5. Graceful shutdown and destruction

### Guard (Gateway/Proxy)

Located in `/engine/packages/guard/`.

Routes requests to the correct actor:
- HTTP requests via path: `/gateway/{actor_id}/...`
- WebSocket connections with automatic hibernation
- Runner connections at `/runners/connect`

### Epoxy (Multi-Region KV Store)

Located in `/engine/packages/epoxy/`.

Implements the **EPaxos consensus protocol** for:
- Globally unique actor key reservation
- Geo-distributed strong consistency
- Low WAN round-trips for common cases

### UniversalDB (Storage Abstraction)

Located in `/engine/packages/universaldb/`.

Abstraction layer supporting multiple backends:
- PostgreSQL (primary)
- RocksDB (embedded)
- FoundationDB (experimental)

---

## Rust for Zig/TypeScript Developers

### Coming from Zig

| Zig | Rust | Notes |
|-----|------|-------|
| `@import` | `use` | Module system is different |
| `defer` | `Drop` trait | Automatic cleanup via RAII |
| `try` | `?` operator | Error propagation |
| `allocator` param | Implicit | Rust manages memory automatically |
| `comptime` | Generics + const fn | Compile-time evaluation |
| `error union` | `Result<T, E>` | Similar concept |
| `optional` | `Option<T>` | Similar concept |
| No runtime | Small runtime | Rust has a minimal runtime |
| Manual memory | Ownership system | Borrow checker enforces safety |

**Key differences:**
- Rust has no explicit allocators - memory is managed through ownership
- Rust has a borrow checker that prevents data races at compile time
- Rust uses traits instead of Zig's duck typing

### Coming from TypeScript

| TypeScript | Rust | Notes |
|------------|------|-------|
| `interface` | `trait` | Define shared behavior |
| `class` | `struct` + `impl` | Data + methods separate |
| `async/await` | `async/await` | Very similar! |
| `Promise<T>` | `Future<Output = T>` | Same concept |
| `null`/`undefined` | `Option<T>` | No null! |
| `throw` | `Result<T, E>` | Errors are values |
| `any` | Generics | Type-safe abstraction |
| Garbage collected | Owned | No GC, deterministic cleanup |

**Key differences:**
- No garbage collector - you must think about ownership
- Errors are values, not exceptions
- No null/undefined - use `Option<T>`
- Compile-time type checking is much stricter

### Essential Rust Concepts for This Codebase

#### 1. Result and Option

```rust
// Functions that can fail return Result
fn do_something() -> Result<i64> {
    // Use ? to propagate errors
    let value = some_fallible_operation()?;
    Ok(value)
}

// Optional values use Option
fn find_user(id: &str) -> Option<User> {
    // Returns None if not found, Some(user) if found
}
```

#### 2. Async/Await

```rust
// Async functions return Futures
async fn fetch_data() -> Result<Data> {
    let response = client.get(url).await?;
    let data = response.json().await?;
    Ok(data)
}
```

#### 3. Traits (like interfaces)

```rust
// Define shared behavior
trait Actor {
    fn handle_message(&mut self, msg: Message);
}

// Implement for a type
impl Actor for ChatRoom {
    fn handle_message(&mut self, msg: Message) {
        // ...
    }
}
```

#### 4. Error Handling in This Codebase

Rivet uses `anyhow` for error handling with custom error types:

```rust
use rivet_error::*;
use serde::{Serialize, Deserialize};

// Simple error without metadata
#[derive(RivetError)]
#[error("auth", "invalid_token", "The provided authentication token is invalid")]
struct AuthInvalidToken;

// Error with metadata
#[derive(RivetError, Serialize, Deserialize)]
#[error(
    "api",
    "rate_limited",
    "Rate limit exceeded",
    "Rate limit exceeded. Limit: {limit}, resets at: {reset_at}"
)]
struct ApiRateLimited {
    limit: u32,
    reset_at: i64,
}

// Use in code
fn validate_token(token: &str) -> Result<User> {
    if token.is_empty() {
        return Err(AuthInvalidToken.build());
    }
    // ...
}
```

#### 5. Ownership and Borrowing

```rust
// Owned data - you control it
let name = String::from("Rivet");

// Borrowing - temporary access
fn greet(name: &str) {  // &str = borrowed string slice
    println!("Hello, {}", name);
}

// Mutable borrow
fn increment(count: &mut i32) {
    *count += 1;
}
```

---

## Project Structure

```
/home/user/rivet/
├── engine/                      # Rust orchestration engine
│   ├── packages/                # All Rust packages
│   │   ├── engine/              # Main binary entry point
│   │   ├── pegboard/            # Actor lifecycle management
│   │   ├── gasoline/            # Durable execution engine
│   │   ├── guard/               # Request routing proxy
│   │   ├── epoxy/               # Multi-region KV (EPaxos)
│   │   ├── universaldb/         # Storage abstraction
│   │   ├── universalpubsub/     # Pub/sub messaging
│   │   ├── api-public/          # REST API endpoints
│   │   ├── error/               # Custom error system
│   │   ├── config/              # Configuration management
│   │   └── ...                  # Many more packages
│   ├── docker/                  # Docker development environments
│   │   ├── dev/                 # Single-node development
│   │   ├── dev-multinode/       # Multi-node single region
│   │   └── dev-multidc/         # Multi-datacenter setup
│   ├── sdks/                    # Protocol definitions
│   │   └── schemas/             # BARE protocol schemas
│   └── tests/                   # Integration tests
│
├── rivetkit-typescript/         # TypeScript client library
│   └── packages/
│       ├── rivetkit/            # Core actor library
│       ├── react/               # React hooks
│       └── next-js/             # Next.js integration
│
├── rivetkit-rust/               # Rust client (experimental)
├── rivetkit-python/             # Python client (experimental)
├── rivetkit-swift/              # Swift client
│
├── frontend/                    # Dashboard UI
├── website/                     # Documentation site
├── examples/                    # Example applications
├── docs/                        # Internal documentation
│
├── Cargo.toml                   # Workspace configuration
├── CLAUDE.md                    # Development instructions
└── README.md                    # Project overview
```

---

## Core Engine Packages

### Entry Point: `engine/packages/engine/`

The main binary. Parses CLI arguments and starts services.

```rust
// engine/packages/engine/src/main.rs
#[derive(Parser)]
#[command(name = "Rivet", version, about)]
struct Cli {
    #[command(subcommand)]
    command: SubCommand,

    #[clap(long, global = true)]
    config: Vec<PathBuf>,
}

fn main() -> Result<()> {
    rivet_runtime::run(main_inner()).transpose()?;
    Ok(())
}
```

### Pegboard: `engine/packages/pegboard/`

Actor orchestration. The `pegboard_actor` workflow manages the entire actor lifecycle:

```rust
#[workflow]
pub async fn pegboard_actor(ctx: &mut WorkflowCtx, input: &Input) -> Result<()> {
    // 1. Validate input
    let validation_res = ctx.activity(ValidateInput { ... }).await?;

    // 2. Initialize state in database
    ctx.activity(InitStateAndUdbInput { ... }).await?;

    // 3. Reserve actor key (if provided)
    if let Some(key) = &input.key {
        match keys::reserve_key(ctx, ...).await? {
            ReserveKeyOutput::Success => {}
            ReserveKeyOutput::KeyExists { .. } => {
                // Handle duplicate key
                return Ok(());
            }
        }
    }

    // 4. Main lifecycle loop
    let lifecycle_res = ctx.loope(lifecycle_state, |ctx, state| {
        // Handle signals: Wake, Sleep, Destroy, Events...
    }).await?;

    // 5. Cleanup
    ctx.workflow(destroy::Input { ... }).output().await?;

    Ok(())
}
```

### Gasoline: `engine/packages/gasoline/`

The durable execution engine. Key concepts:

- **Workflows** persist their execution state
- **Activities** are retryable units of work
- **Signals** enable inter-workflow communication
- **Replay** allows resuming from any point

### Guard: `engine/packages/guard/`

Request routing:
- `/gateway/{actor_id}/...` → Actor requests
- `/runners/connect` → Runner WebSocket connections
- `X-Rivet-Target: api-public` → API requests

### Epoxy: `engine/packages/epoxy/`

Implements EPaxos for geo-distributed consensus:
- Strongly consistent writes
- Optimized for low-contention workloads
- Used for actor key reservation

### UniversalDB: `engine/packages/universaldb/`

Storage abstraction with operations:
- `Get`: Retrieve values
- `Put`: Insert/update
- `List`: Range queries
- `Delete`: Remove values
- `Drop`: Clear actor state

---

## Development Setup

### Prerequisites

- Rust (latest stable)
- Docker and Docker Compose
- pnpm (for TypeScript parts)
- Git

### Quick Start

```bash
# Clone the repository
git clone https://github.com/rivet-dev/rivet.git
cd rivet

# Start development environment
cd engine/docker/dev
docker-compose up -d

# Build the engine
cargo build

# Run tests
cargo test
```

### Docker Services

The development environment includes:

| Service | Port | Purpose |
|---------|------|---------|
| rivet-engine | 6420 | Main Rivet API |
| postgres | 5432 | Primary database |
| clickhouse | 9300-9301 | Analytics database |
| prometheus | 9090 | Metrics collection |
| grafana | 3100 | Dashboards |
| otel-collector | 4317 | Distributed tracing |
| vector | - | Log aggregation |

### Configuration

Configuration can be provided via:
- JSON/JSONC/YAML files
- Environment variables with `RIVET_` prefix

Example config location: `engine/docker/dev/rivet-engine/config.jsonc`

---

## Building and Testing

### Build Commands

```bash
# Build all packages
cargo build

# Build specific package
cargo build -p pegboard

# Build with release optimizations
cargo build --release
```

### Test Commands

```bash
# Run all tests
cargo test

# Run tests for specific package
cargo test -p pegboard

# Run specific test
cargo test test_actor_lifecycle

# Run with output displayed
cargo test -- --nocapture
```

### Testing Best Practice

When running tests, pipe output to a file then grep:

```bash
# Run tests and save output
cargo test -p pegboard 2>&1 | tee /tmp/test-output.log

# Search for specific logs
grep "actor_id" /tmp/test-output.log
grep "ERROR" /tmp/test-output.log
```

### Linting

```bash
# Check for linting issues
cargo clippy -- -W warnings

# DO NOT run cargo fmt automatically
# Formatting is handled by pre-commit hooks
```

---

## Code Style and Conventions

### Formatting

- **Hard tabs** for Rust code (see `rustfmt.toml`)
- Don't run `cargo fmt` manually - pre-commit hooks handle this

### Imports

Always add imports at the top of the file, not inline:

```rust
// Good
use std::collections::HashMap;
use anyhow::Result;

fn my_function() -> Result<()> {
    let map = HashMap::new();
    // ...
}

// Bad
fn my_function() -> Result<()> {
    use std::collections::HashMap;  // Don't do this!
    let map = HashMap::new();
    // ...
}
```

### Error Handling

```rust
// Import anyhow types individually, not with glob
use anyhow::{Context, Result};  // Good
use anyhow::*;                   // Bad

// Always return anyhow::Result from fallible functions
fn do_something() -> Result<i64> {
    // ...
}
```

### Logging

Use tracing with structured logging:

```rust
// Good - structured parameters
tracing::info!(?actor_id, state = %current_state, "actor started");

// Bad - formatted string
tracing::info!("actor {} started with state {}", actor_id, current_state);
```

Log messages should be lowercase (except for code symbols):

```rust
// Good
tracing::info!("inserted UserRow");
tracing::info!("actor sleeping");

// Bad
tracing::info!("Inserted UserRow");
tracing::info!("Actor Sleeping");
```

### Dependencies

Check for workspace dependencies before adding new ones:

```toml
# In your package's Cargo.toml
[dependencies]
anyhow.workspace = true           # Use workspace dependency
serde = { workspace = true }      # Alternative syntax
tokio.workspace = true

# If not in workspace, add to root Cargo.toml first
```

### Naming Conventions

- **IDs**: Use UUID v4
- **Names**: Machine-readable, DNS-compliant, kebab-case
- **Timestamps**: i64 epoch milliseconds, named `*_at` with past tense (`created_at`, `destroyed_at`)

### Comments

Write complete sentences, avoid fragments with dashes:

```rust
// Good
// Spawn the engine if configured.

// Bad
// Spawn engine (if configured) - regardless of start kind
```

---

## Patterns and Best Practices

### Creating Custom Errors

```rust
use rivet_error::*;
use serde::{Serialize, Deserialize};

// Unit error (no metadata)
#[derive(RivetError)]
#[error("actor", "not_found", "Actor not found")]
struct ActorNotFound;

// Error with metadata and formatted message
#[derive(RivetError, Serialize, Deserialize)]
#[error(
    "actor",
    "key_exists",
    "Actor key already exists",
    "Actor key '{key}' is already used by actor {existing_id}"
)]
struct ActorKeyExists {
    key: String,
    existing_id: String,
}

// Usage
fn find_actor(id: &str) -> Result<Actor> {
    match lookup(id) {
        Some(actor) => Ok(actor),
        None => Err(ActorNotFound.build()),
    }
}
```

### Working with Gasoline Workflows

```rust
use gas::prelude::*;

#[derive(Serialize, Deserialize)]
pub struct MyWorkflowInput {
    pub user_id: Id,
}

#[workflow]
pub async fn my_workflow(ctx: &mut WorkflowCtx, input: &MyWorkflowInput) -> Result<()> {
    // Activities are retryable
    let user = ctx.activity(FetchUserInput {
        user_id: input.user_id
    }).await?;

    // Signals allow waiting for external events
    let approval = ctx.listen::<ApprovalSignal>().await?;

    // Sub-workflows for complex operations
    ctx.workflow(ChildWorkflowInput { ... })
        .output()
        .await?;

    // Messages for realtime updates (fire-and-forget)
    ctx.msg(ProgressUpdate { percent: 100 })
        .tag("user_id", input.user_id)
        .send()
        .await?;

    Ok(())
}
```

### Activities Best Practices

Activities should be idempotent - safe to retry:

```rust
// Bad - not safe to retry
#[activity(InsertUser)]
async fn insert_user(ctx: &ActivityCtx, input: &InsertUserInput) -> Result<()> {
    // First insert
    db.insert_user(&input.user).await?;

    // If this fails and retries, user will be inserted twice!
    db.insert_user_settings(&input.settings).await?;

    Ok(())
}

// Good - use transactions or separate activities
#[activity(InsertUser)]
async fn insert_user(ctx: &ActivityCtx, input: &InsertUserInput) -> Result<()> {
    // Use a transaction
    let tx = db.begin().await?;
    tx.insert_user(&input.user).await?;
    tx.insert_user_settings(&input.settings).await?;
    tx.commit().await?;

    Ok(())
}

// Or split into separate activities
```

### HTTP Client Usage

Never create reqwest clients from scratch:

```rust
// Good - use the pool
let client = rivet_pools::reqwest::client().await?;
let response = client.get(url).send().await?;

// Bad - creates new client each time
let client = reqwest::Client::new();
```

---

## Contributing Workflow

### Git Practices

```bash
# Create a feature branch
git checkout -b feature/my-feature

# Use Graphite CLI for commits (conventional commits)
gt c -m "feat(pegboard): add actor hibernation support"
gt c -m "fix(guard): handle websocket reconnection"
gt c -m "chore(deps): update tokio to 1.44"

# Never push to main directly
# Never use destructive git commands without explicit permission
```

### Commit Message Format

```
<type>(<scope>): <description>

Types: feat, fix, chore, docs, refactor, test, perf
Scope: package name (pegboard, gasoline, guard, etc.)
```

### Pull Request Process

1. Create a feature branch
2. Make changes with clear commits
3. Run tests: `cargo test`
4. Check linting: `cargo clippy -- -W warnings`
5. Create PR with summary and test plan

### Avoiding Over-Engineering

- Only make changes that are directly requested
- Don't add features beyond what was asked
- Don't refactor surrounding code unless necessary
- Prefer simple solutions over abstractions
- Three similar lines of code is better than a premature abstraction

---

## Key File Locations

### Core Implementation

| File | Purpose |
|------|---------|
| `engine/packages/engine/src/main.rs` | Entry point |
| `engine/packages/pegboard/src/workflows/actor/mod.rs` | Actor workflow |
| `engine/packages/gasoline/src/lib.rs` | Durable execution core |
| `engine/packages/guard/src/lib.rs` | Request routing |
| `engine/packages/api-public/src/router.rs` | API routes |
| `engine/packages/error/src/lib.rs` | Error system |

### Configuration

| File | Purpose |
|------|---------|
| `engine/packages/config/src/lib.rs` | Config loading |
| `engine/docker/dev/rivet-engine/config.jsonc` | Dev config |
| `Cargo.toml` | Workspace dependencies |
| `rustfmt.toml` | Formatting rules |

### Documentation

| File | Purpose |
|------|---------|
| `CLAUDE.md` | Development instructions |
| `docs/engine/TERMINOLOGY.md` | Key terms |
| `docs/engine/GASOLINE/OVERVIEW.md` | Workflow system |
| `docs/engine/ACTOR_LIFECYCLE.md` | Actor lifecycle |
| `docs/engine/GUARD.md` | Request routing |

### Protocol Definitions

| Directory | Purpose |
|-----------|---------|
| `engine/sdks/schemas/runner-protocol/` | Runner ↔ Engine protocol |
| `engine/sdks/schemas/epoxy-protocol/` | Epoxy consensus protocol |

---

## Common Tasks

### Adding a New Package

1. Create the package directory:
   ```bash
   mkdir -p engine/packages/my-package/src
   ```

2. Create `Cargo.toml`:
   ```toml
   [package]
   name = "rivet-my-package"
   version.workspace = true
   edition.workspace = true
   authors.workspace = true
   license.workspace = true

   [dependencies]
   anyhow.workspace = true
   serde.workspace = true
   ```

3. Add to workspace in root `Cargo.toml`:
   ```toml
   [workspace]
   members = [
       # ...
       "engine/packages/my-package",
   ]
   ```

4. Add workspace dependency reference:
   ```toml
   [workspace.dependencies]
   rivet-my-package = { path = "engine/packages/my-package" }
   ```

### Adding a New Error

```rust
// In your package
use rivet_error::*;

#[derive(RivetError)]
#[error("my_package", "something_failed", "Something went wrong")]
struct SomethingFailed;
```

### Creating a New Workflow

```rust
use gas::prelude::*;

#[derive(Serialize, Deserialize)]
pub struct Input {
    pub id: Id,
}

#[workflow]
pub async fn my_workflow(ctx: &mut WorkflowCtx, input: &Input) -> Result<()> {
    // Your workflow logic here
    Ok(())
}

// Don't forget to register in your module's workflow registry
```

### Adding an API Endpoint

1. Add route in `engine/packages/api-public/src/router.rs`
2. Create handler in appropriate module
3. Add types in `engine/packages/api-types/`

---

## Debugging and Troubleshooting

### Viewing Logs

```bash
# Follow engine logs
docker-compose logs -f rivet-engine

# View specific service
docker-compose logs -f postgres
```

### Tracing

Enable tracing with environment variables:

```bash
RUST_LOG=debug
RIVET_OTEL_ENABLED=1
RIVET_OTEL_SAMPLER_RATIO=1
```

View traces in Grafana at `http://localhost:3100`.

### Database Inspection

```bash
# Connect to PostgreSQL
docker-compose exec postgres psql -U postgres

# Connect to ClickHouse
docker-compose exec clickhouse clickhouse-client --user default --password default
```

### Common Issues

**Build fails with missing dependency:**
Check if it's in workspace dependencies in root `Cargo.toml`.

**Tests timeout:**
Increase timeout or check if Docker services are running.

**Actor not found:**
Check if the actor workflow completed successfully and key was reserved.

**Workflow stuck:**
Check the workflow history in the database for the last completed step.

---

## Technology Stack Reference

| Layer | Technology |
|-------|------------|
| **Runtime** | Tokio (async Rust) |
| **Web Framework** | Axum |
| **Serialization** | Serde, BARE protocol |
| **Database (State)** | PostgreSQL, RocksDB |
| **Database (Analytics)** | ClickHouse |
| **Messaging** | NATS |
| **Tracing** | OpenTelemetry |
| **Metrics** | Prometheus |
| **Error Tracking** | Sentry |

---

## Next Steps

1. **Explore the codebase**: Start with `engine/packages/engine/src/main.rs`
2. **Run the examples**: Check `/examples/` directory
3. **Read internal docs**: Browse `/docs/engine/`
4. **Join Discord**: https://rivet.dev/discord
5. **Pick an issue**: https://github.com/rivet-dev/rivet/issues

Welcome to the Rivet community! If you have questions, don't hesitate to ask in Discord or GitHub Discussions.

---

*This guide was generated to help new contributors understand the Rivet codebase. Last updated: January 2026.*
