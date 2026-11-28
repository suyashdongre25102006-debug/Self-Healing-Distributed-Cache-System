# Self-Healing Distributed Cache System

> A Java 21 + Spring Boot 4 distributed-cache prototype demonstrating consistent hashing, LRU caching, TTL expiration, best-effort replication, node health checks, coordinator-based failover, and snapshot recovery.

[![Java](https://img.shields.io/badge/Java-21-red.svg)](https://www.java.com/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1.2-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Maven](https://img.shields.io/badge/Build-Maven-blue.svg)](https://maven.apache.org/)
[![Tests](https://img.shields.io/badge/Tests-JUnit%205-orange.svg)](https://junit.org/junit5/)

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Architecture](#2-architecture)
3. [Core Request Flows](#3-core-request-flows)
4. [Consistent Hashing and Replication](#4-consistent-hashing-and-replication)
5. [Health Detection and Self-Healing](#5-health-detection-and-self-healing)
6. [Codebase and Data Structures](#6-codebase-and-data-structures)
7. [API Reference](#7-api-reference)
8. [Running the Project](#8-running-the-project)
9. [Testing](#9-testing)
10. [Interview Preparation](#10-interview-preparation)
11. [Limitations and Future Improvements](#11-limitations-and-future-improvements)
12. [Repository Structure](#12-repository-structure)

## 1. Project Overview

Each running Spring Boot application instance has an independent in-memory cache. The system combines:

- a bounded **LRU cache** with TTL support;
- a **SHA-256 consistent-hash ring** with virtual nodes;
- **three-copy placement** for normal replication;
- HTTP-based **coordinator routing** and failover;
- scheduled **heartbeat checks**;
- scheduled **snapshot recovery** after a node returns;
- unit and integration tests that start a complete four-process test cluster.

This repository is useful for interview discussions about distributed caching, but it is a learning prototype. It does not implement consensus, durable storage, distributed transactions, or a production-grade consistency protocol.

### What the system is good at demonstrating

- O(1) expected local cache lookup;
- LRU eviction;
- TTL expiration;
- adding/removing nodes with less key movement than modulo hashing;
- read/write failover;
- best-effort copy replication;
- detecting failure by heartbeat and actual cache traffic;
- restoring a returning node from a peer snapshot;
- unit and integration testing of distributed behavior.

## 2. Architecture

### 2.1 High-level architecture

```mermaid
flowchart LR
    C[Client]

    subgraph APP[Spring Boot Application Roles]
        COORD["Coordinator<br/>CoordinatorController<br/>CacheCoordinator"]
        HBT["HeartbeatService<br/>NodeHealth map"]
        REP["CacheReplicationService"]
        REC["NodeRecoveryService"]
    end

    subgraph CLUSTER[Three Cache Nodes]
        N1["Node 1<br/>CacheController<br/>CacheEngine + LRUCache"]
        N2["Node 2<br/>CacheController<br/>CacheEngine + LRUCache"]
        N3["Node 3<br/>CacheController<br/>CacheEngine + LRUCache"]
    end

    RING["NodeRegistry<br/>HashRing with 100 virtual nodes/node"]

    C -->|/cluster/cache/key| COORD
    COORD --> RING
    COORD --> HBT
    COORD -->|PUT or GET| N1
    COORD -->|PUT or GET| N2
    COORD -->|PUT or GET| N3
    COORD --> REP
    REP -->|replicate PUT| N1
    REP -->|replicate PUT| N2
    REP -->|replicate PUT| N3

    HBT -->|GET /health every 2 seconds| N1
    HBT -->|GET /health every 2 seconds| N2
    HBT -->|GET /health every 2 seconds| N3

    REC -->|GET /internal/recovery/snapshot| N1
    REC -->|POST /internal/recovery/snapshot| N2
    REC -->|GET or POST snapshot| N3
```

In the integration test, all four boxes represent separate Spring application contexts: three cache nodes and one coordinator. In a simpler deployment, the same application code can run as both a node and a coordinator, depending on the request path and how the instances are configured.

### 2.2 Component responsibility

| Component | Responsibility |
|---|---|
| `SelfHealingCacheApplication` | Starts Spring Boot and enables scheduled jobs |
| `CacheEntry` | Stores value, key, expiry timestamp, and TTL calculations |
| `LRUCache` | Maintains the bounded cache using a `HashMap` and doubly linked list |
| `CacheEngine` | Validates cache operations and creates/imports snapshots |
| `CacheStats` | Counts hits, misses, evictions, and calculates hit ratio |
| `HashRing` | Maps virtual-node hashes and keys to physical node URLs |
| `NodeRegistry` | Maintains configured/registered nodes and delegates ring placement |
| `ConsistentHashingService` | Provides a service-level consistent-hashing facade |
| `CacheCoordinator` | Routes reads/writes and performs failover |
| `CacheReplicationService` | Writes copies to healthy replica nodes |
| `HeartbeatService` | Polls `/health` and tracks node health |
| `NodeHealth` | Stores healthy/recovering/failure state for one node |
| `NodeRecoveryService` | Copies a peer snapshot and marks a node recovered |
| `*Controller` classes | Translate HTTP paths and JSON input into service calls |

### 2.3 Startup flow

```mermaid
sequenceDiagram
    participant JVM
    participant Spring
    participant Registry as NodeRegistry
    participant Heartbeat as HeartbeatService
    participant Scheduler

    JVM->>Spring: SpringApplication.run(...)
    Spring->>Spring: Component scan and auto-configuration
    Spring->>Registry: Inject cache.nodes
    Registry->>Registry: Register every initial node
    Registry->>Registry: Add 100 virtual positions per node
    Spring->>Heartbeat: Construct HeartbeatService
    Heartbeat->>Heartbeat: Create NodeHealth for every registered node
    Spring->>Scheduler: Start @Scheduled services
    Scheduler->>Heartbeat: GET /health every 2 seconds
    Scheduler->>Recovery: Check recovery every 5 seconds
```

## 3. Core Request Flows

### 3.1 Local cache write

```mermaid
sequenceDiagram
    participant Client
    participant NodeController as CacheController
    participant Engine as CacheEngine
    participant LRU as LRUCache

    Client->>NodeController: PUT /cache/{key}
    NodeController->>Engine: put(key, value, ttlMillis)
    Engine->>Engine: Validate key, value, TTL
    Engine->>LRU: put(key, CacheEntry)
    LRU->>LRU: Remove expired entries
    alt Key already exists
        LRU->>LRU: Update value and TTL
        LRU->>LRU: Move node to LRU head
    else Cache is full
        LRU->>LRU: Evict tail and decrement capacity
    else Cache has space
        LRU->>LRU: Insert as most-recent
    end
    LRU-->>Engine: Success
    Engine-->>NodeController: Success
    NodeController-->>Client: 200 + key/message
```

### 3.2 Coordinated write with failover

```mermaid
sequenceDiagram
    actor Client
    participant Coordinator as CoordinatorController
    participant Routing as CacheCoordinator
    participant Health as HeartbeatService
    participant Ring as NodeRegistry/HashRing
    participant N1 as First eligible node
    participant N2 as Replica node
    participant Replication as CacheReplicationService

    Client->>Coordinator: PUT /cluster/cache/{key}
    Coordinator->>Routing: put(key, request)
    Routing->>Ring: getNodesInOrder(key)
    Ring-->>Routing: Ordered node list

    loop First healthy node
        Routing->>Health: isHealthy(node)
        alt Unhealthy or recovering
            Routing->>Routing: Skip node
        else Healthy
            Routing->>N1: PUT /cache/{key}
            alt PUT succeeds
                N1-->>Routing: 200
                Routing->>Health: recordSuccess(node)
            else PUT fails
                N1-->>Routing: Exception
                Routing->>Health: recordFailure(node)
            end
        end
    end

    Routing->>Replication: replicate(key, request, actualPrimary)
    Replication->>N2: PUT /cache/{key}
    Replication-->>Routing: Successful replica URLs
    Routing-->>Coordinator: Primary, copies, degraded flag
    Coordinator-->>Client: 200 JSON response
```

The first node that accepts the write becomes `actualPrimary` for that operation. It may not equal the nominal ring primary if the nominal primary is unavailable.

### 3.3 Coordinated read

```mermaid
sequenceDiagram
    actor Client
    participant Coordinator as CoordinatorController
    participant Routing as CacheCoordinator
    participant Health as HeartbeatService
    participant Nodes as Ordered cache nodes

    Client->>Coordinator: GET /cluster/cache/{key}
    Coordinator->>Routing: get(key)
    Routing->>Routing: Get consistent-hash node order

    loop Across ordered nodes
        Routing->>Health: isHealthy(node)
        alt Node is routeable
            Routing->>Nodes: GET /cache/{key}
            alt Value exists
                Nodes-->>Routing: 200 + key/value
                Routing->>Health: recordSuccess(node)
                Routing-->>Coordinator: First result
                Coordinator-->>Client: 200 JSON
            else Missing or HTTP error
                Nodes-->>Routing: 404 or exception
                Routing->>Health: recordFailure(node) when HTTP failed
            end
        else Skip
            Routing->>Routing: Continue
        end
    end

    Routing-->>Coordinator: null if no node returned a value
    Coordinator-->>Client: 404
```

A normal cache miss is not distinguished from a node-level failure at the coordinator level in the current implementation. This is one area the project would need to improve for production use.

### 3.4 Node failure and recovery

```mermaid
sequenceDiagram
    participant Scheduler as Heartbeat scheduler
    participant Heartbeat as HeartbeatService
    participant Failed as Down/restarting node
    participant State as NodeHealth
    participant Recovery as NodeRecoveryService
    participant Healthy as Healthy peer

    Scheduler->>Failed: GET /health every 2 seconds
    Failed-->>Scheduler: Timeout or connection exception
    Scheduler->>State: markFailure()

    loop Until failureCount is 3
        Scheduler->>Failed: GET /health
    end

    State->>State: failureCount >= 3 => unhealthy=true

    Note over Failed: Node restarts
    Scheduler->>Failed: GET /health
    Failed-->>Scheduler: 200 OK
    Scheduler->>State: markSuccess()
    State->>State: healthy=true, recovering=true

    loop Recovery every 5 seconds
        Recovery->>State: Is healthy + recovering?
        Recovery->>Healthy: GET /internal/recovery/snapshot
        Healthy-->>Recovery: CacheSnapshot
        Recovery->>Failed: POST /internal/recovery/snapshot
        Failed-->>Recovery: Snapshot imported
        Recovery->>State: markRecovered()
    end

    Note over State: healthy=true, recovering=false
```

The `recovering` state exists specifically to prevent normal routing before cache synchronization succeeds.

## 4. Consistent Hashing and Replication

### 4.1 How a key is placed

```text
physical node: http://localhost:8081
virtual points:
8081#0  -> SHA-256(...) -> ring position
8081#1  -> SHA-256(...) -> ring position
...
8081#99 -> SHA-256(...) -> ring position

key "user:42"
   -> SHA-256("user:42") -> position P
   -> clock-wise ceiling entry at or after P
   -> that virtual entry belongs to one physical node
   -> continue clockwise for replicas
```

`HashRing` has 100 virtual nodes per physical node. It uses a `TreeMap<Long, String>`:

- the key is 64-bit positive SHA-256 position;
- `ceilingEntry()` finds the virtual node at or after the key;
- if the end is reached, the ring wraps to the first entry;
- duplicate physical nodes are removed while collecting the placement list.

### 4.2 Replication factor

The project defines a replication factor of three total copies:

```text
For key K:
1st ordered node -> primary/actual primary
2nd ordered node -> replica 1
3rd ordered node -> replica 2
```

A normal write is sent to the primary and the two replica nodes. A node failure can reduce the successful copy count. In `CacheReplicationService`, a write is considered successful even if one or both replica writes fail, because the primary write already succeeded.

This is **best-effort replication**, not strongly consistent replication. There is no quorum, transaction, log, version number, or distributed commit protocol.

### 4.3 Add/remove behavior

Adding a node adds 100 virtual ring entries. Removing a node removes every entry whose physical-node URL is that node.

Compared with modulo placement:

```text
hash(key) % N
```

changing `N` can remap many keys. A consistent ring can remap only keys that belong to affected hash ranges, while virtual nodes improve distribution among physical nodes.

## 5. Health Detection and Self-Healing

### 5.1 States

`NodeHealth` maintains:

| State | Meaning |
|---|---|
| `healthy=true`, `recovering=false` | Route traffic normally |
| `healthy=false`, `recovering=false` | Node is unavailable and excluded |
| `healthy=true`, `recovering=true` | Node is alive but excluded until snapshot import |

### 5.2 Failure detection

`HeartbeatService` runs every two seconds and calls:

```text
GET <node-url>/health
```

A success calls `markSuccess()`. An exception calls `markFailure()`. Three failures set the node unhealthy. Actual cache operations also call `recordSuccess()` or `recordFailure()`, allowing traffic to update health sooner than scheduled polling.

### 5.3 Recovery sequence

`NodeRecoveryService` runs every five seconds and:

1. finds nodes that are healthy and recovering;
2. finds a healthy peer;
3. calls `GET /internal/recovery/snapshot` on the peer;
4. calls `POST /internal/recovery/snapshot` on the target;
5. marks the target recovered only after successful import.

The snapshot contains:

```json
{
  "entries": [
    {
      "key": "key-name",
      "value": {},
      "ttlMillis": 60000
    }
  ]
}
```

The value is declared as Java `Object`, so JSON may deserialize it into a generic structure unless a concrete transport representation is configured.

## 6. Codebase and Data Structures

### 6.1 LRU implementation

`LRUCache` uses:

```text
HashMap<String, Node>  -> expected O(1) key lookup
Doubly linked list     -> O(1) recency update/removal
Sentinel head/tail     -> simplify insertion/removal
Capacity               -> maximum live entries
CacheStats             -> atomic counters
```

The most-recently used node is next to `head`; the least-recently used node is before `tail`.

Operations:

| Operation | Behavior |
|---|---|
| `put()` | Update existing key or evict LRU then insert |
| `get()` | Find entry, reject expiry, move entry to head |
| `delete()` | Remove key from map and linked list |
| `clear()` | Remove all entries and reset sentinels |
| `size()` | Clean expired entries and report live map size |
| `putIfAbsent()` | Insert snapshot entries only if absent |

The public cache operations are `synchronized`, protecting the map/list invariant. It is simple and correct for this prototype, but a per-cache lock can become a throughput bottleneck under high concurrency.

### 6.2 TTL implementation

Every `CacheEntry` stores an absolute expiry time:

```java
expiryTime = System.currentTimeMillis() + ttlMillis;
```

A TTL of zero or less means no expiration for a local write. `LRUCache` removes expired entries during cleanup, size calculations, writes, and reads. There is no separate expiration thread.

Expired entries are cleaned lazily. This is memory-efficient without a background expiration queue, but it may leave expired entries until another operation invokes cleanup.

### 6.3 Snapshot implementation

`CacheEngine.exportSnapshot()` exports live entries with remaining TTL. `CacheEngine.importSnapshot()` converts remaining TTL back into fresh `CacheEntry` objects and inserts missing keys only.

## 7. API Reference

Assume:

- the default application port is `8080`;
- cache node instances use `8081`, `8082`, and `8083` in the common setup;
- the integration test uses `18080` for a coordinator and `18081`–`18083` for nodes.

### Local node API

| Method | Endpoint | Purpose |
|---|---|---|
| `PUT` | `/cache/{key}` | Store/update a cache entry |
| `GET` | `/cache/{key}` | Retrieve an entry |
| `DELETE` | `/cache/{key}` | Delete an entry |
| `DELETE` | `/cache` | Clear the node cache |
| `GET` | `/cache/stats` | Retrieve hit/miss/eviction statistics |
| `GET` | `/health` | Basic liveness response |

### Coordinated cluster API

| Method | Endpoint | Purpose |
|---|---|---|
| `PUT` | `/cluster/cache/{key}` | Coordinated write and replication |
| `GET` | `/cluster/cache/{key}` | Coordinated read with failover |
| `GET` | `/cluster/cache/nodes` | List registered nodes |
| `GET` | `/cluster/health` | Node health-state map |

### Management API

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/cluster/management/nodes?url=...` | Register a node |
| `DELETE` | `/cluster/management/nodes?url=...` | Remove a node |
| `GET` | `/cluster/management/placement/{key}` | View primary and replicas |

### Internal recovery API

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/internal/recovery/snapshot` | Export a node snapshot |
| `POST` | `/internal/recovery/snapshot` | Import a node snapshot |

These management/internal endpoints need authentication and network restrictions before public deployment.

### Example cache request

```json
{
  "value": "hello cache",
  "ttlMillis": 60000
}
```

`ttlMillis` of `0` means no expiration.

### Curl examples

```bash
curl -X PUT http://localhost:8081/cache/greeting \
  -H 'Content-Type: application/json' \
  -d '{"value":"hello cache","ttlMillis":60000}'

curl http://localhost:8081/cache/greeting

curl -X PUT http://localhost:8080/cluster/cache/greeting \
  -H 'Content-Type: application/json' \
  -d '{"value":"hello cache","ttlMillis":60000}'

curl http://localhost:8080/cluster/cache/greeting
```

## 8. Running the Project

### Prerequisites

- JDK 21
- Maven, or use the included Maven Wrapper

### Build and run all tests

Linux/macOS:

```bash
./mvnw clean test
```

Windows:

```bat
mvnw.cmd clean test
```

### Start one application instance

```bash
./mvnw spring-boot:run
```

The application starts on port `8080` and reads the default node URLs from `application.properties`:

```properties
cache.nodes=http://localhost:8081,http://localhost:8082,http://localhost:8083
cache.capacity=10000
```

### Start a manually managed four-process cluster

```bash
# Terminal 1
./mvnw spring-boot:run -Dspring-boot.run.arguments="--server.port=8081 --cache.nodes=http://localhost:8081,http://localhost:8082,http://localhost:8083"

# Terminal 2
./mvnw spring-boot:run -Dspring-boot.run.arguments="--server.port=8082 --cache.nodes=http://localhost:8081,http://localhost:8082,http://localhost:8083"

# Terminal 3
./mvnw spring-boot:run -Dspring-boot.run.arguments="--server.port=8083 --cache.nodes=http://localhost:8081,http://localhost:8082,http://localhost:8083"

# Terminal 4 - coordinator
./mvnw spring-boot:run -Dspring-boot.run.arguments="--server.port=8080 --cache.nodes=http://localhost:8081,http://localhost:8082,http://localhost:8083"
```

The application code is shared, but each process stores an independent cache in its own JVM memory.

## 9. Testing

### Unit tests

- `LRUCacheTest` — put/get/update/delete, LRU recency, TTL, clear, size
- `CacheEngineTest` — engine CRUD, expiry, hits, misses, evictions, hit ratio
- `SelfHealingCacheApplicationTests` — verifies the Spring context loads

### Integration test

`SelfHealingCacheIntegrationTest` starts three cache nodes and one coordinator in separate Spring application contexts:

| Port | Role |
|---|---|
| `18081` | cache node 1 |
| `18082` | cache node 2 |
| `18083` | cache node 3 |
| `18080` | coordinator |

It exercises:

- node health;
- cluster health;
- coordinated cache write/read;
- replication across all nodes;
- updates;
- TTL expiration;
- cache statistics;
- consistent-hash placement;
- stopping a primary node;
- failover read;
- restarting the primary;
- snapshot recovery.

Run only integration tests if needed:

```bash
./mvnw -Dtest=SelfHealingCacheIntegrationTest test
```

The integration test uses sleeps for TTL and recovery polling. A more deterministic test suite could inject a clock and poll with bounded conditions rather than fixed sleeps.

## 10. Interview Preparation

### 30-second explanation

> “I built a Java 21 and Spring Boot distributed-cache prototype. Each cache node uses a bounded in-memory LRU cache with TTL support. A consistent-hash ring selects the primary and replicas for each key. A coordinator routes reads and writes with failover and replication. Scheduled heartbeat checks detect failures, and a recovery service transfers a snapshot to a returning node before it is allowed back into routing.”

### 2-minute explanation

> “The HTTP layer has local cache endpoints and cluster endpoints. The local `CacheEngine` owns an LRU cache backed by a `HashMap` and doubly linked list. The node registry maintains URLs and virtual nodes on a SHA-256 consistent-hash ring. For a cluster write, `CacheCoordinator` finds the ordered nodes for the key, skips unhealthy or recovering nodes, sends the write to the first available node, and then asks `CacheReplicationService` to copy it to eligible replicas. For reads, it tries the ordered nodes until one returns a value. `HeartbeatService` checks each `/health` endpoint every two seconds and requires three failures before marking a node unhealthy. When a node restarts and becomes healthy, it enters a recovering state. `NodeRecoveryService` copies a snapshot from a healthy peer and marks it recovered only after import succeeds.”

### Important interview questions

#### Why use a map and linked list for LRU?

The map gives expected O(1) lookup by key. The linked list stores relative recency and allows O(1) promotion/removal of a known node. Together they avoid a linear search through every cache entry.

#### Why consistent hashing?

Modulo hashing remaps too many keys when the number of nodes changes. Consistent hashing associates a key with the next position on a ring. Virtual nodes distribute ownership more evenly and reduce the risk that one physical node controls too much of the key range.

#### What happens during a node failure?

The coordinator skips nodes marked unhealthy or recovering. A write goes to the next healthy node, but the replication service tries only available healthy replicas. A read tries nodes in ring order and returns the first available value.

#### Is this a strongly consistent cache?

No. The primary write and replica writes are HTTP requests, not a transaction or quorum protocol. Replica failure does not roll back the primary. Conflicts and stale values are not versioned or reconciled.

#### What is the difference between liveness and readiness?

`/health` reports liveness of an application process. Readiness also means the node is safe to serve cache traffic. This project models that extra state with `recovering=true`; routeable state additionally requires `healthy=true` and `recovering=false`.

#### How does TTL work?

The entry stores an absolute expiry timestamp. A read or cleanup operation checks the current time. Zero means no expiry. The implementation is lazy rather than timer-driven.

#### How does recovery work?

A peer exports a `CacheSnapshot`; the recovering node receives it through `POST /internal/recovery/snapshot`; `CacheEngine.importSnapshot()` recreates entries with remaining TTL and uses `putIfAbsent()` so existing keys are not overwritten.

#### What is the main recovery flaw?

It copies a point-in-time snapshot while writes can continue elsewhere. There is no write-ahead log, snapshot version, delta replay, fencing, or conflict resolution. Concurrent writes during recovery can be lost or stale values can win.

#### What would you improve first?

Add HTTP timeouts and bounded retries, distinguish 404/cache miss from node failure, configure replication and failure thresholds, add snapshot versions and delta replay, secure management/internal endpoints, and replace fixed sleeps in tests with deterministic polling and clocks.

### Complexity summary

| Operation | Expected complexity |
|---|---|
| Local key lookup | O(1) |
| Move an existing LRU entry | O(1) |
| Insert/evict | O(1) |
| Clean expired entries | O(n) |
| Find ring position | O(log V), `V` is ring position count |
| Collect distinct nodes | O(V) in the worst navigation case |
| Heartbeat sweep | O(N) HTTP health checks |
| Snapshot export/import | O(entries) |

## 11. Limitations and Future Improvements

### Current limitations

1. **No persistence** — restarting a process loses local entries unless snapshot recovery completes afterward.
2. **No write log** — snapshot recovery can miss concurrent writes.
3. **No snapshot versioning** — stale snapshots have no revision or conflict policy.
4. **No consensus/quorum** — failover is heuristic rather than consensus-based.
5. **No HTTP client timeout** — a stalled node can block callers longer than intended.
6. **No authentication** — management and snapshot endpoints are not protected.
7. **No cache-miss versus node-error distinction** — a 404 is involved in coordinator read error handling.
8. **Fixed replication factor** — replication count is hard-coded to 3 total copies.
9. **Lazy expiry** — expired entries remain until an operation triggers cleanup.
10. **Global Ring/NodeRegistry state** — the current process-level registries must be configured consistently; there is no membership consensus service.
11. **Full snapshot recovery** — recovery does not use incremental changes or delta replay.
12. **Fixed scheduling intervals** — heartbeat and recovery delays are constants rather than configurable policies.
13. **Sleep-based integration tests** — fixed waits can be slow or flaky.

### Recommended production improvements

- add authenticated, authorization-checked management endpoints;
- configure connection/read timeout and retry budgets;
- use typed not-found responses instead of `RestClient` exceptions;
- add replication acknowledgements and a configurable consistency policy;
- add entry/vector versions and last-write conflict resolution;
- add a durable write-ahead log or backing database;
- use snapshot sequencing plus delta replay;
- fence writes during recovery or pause recovery data capture;
- add cluster metrics: active nodes, degraded copies, recovery state, and hit ratio;
- replace fixed test sleeps with `Clock`, conditional polling, and timeout bounds;
- benchmark virtual-node distribution and ring updates;
- shard cache state for capacity beyond the JVM heap.

## 12. Repository Structure

```text
Self-Healing-Distributed-Cache-System/
├── pom.xml
├── mvnw / mvnw.cmd
├── src/main/java/com/selfhealing/cache/
│   ├── SelfHealingCacheApplication.java
│   ├── cluster/
│   │   ├── CacheCoordinator.java
│   │   ├── HashRing.java
│   │   ├── NodeHealth.java
│   │   └── NodeRegistry.java
│   ├── controller/
│   │   ├── CacheController.java
│   │   ├── CacheRequest.java
│   │   ├── ClusterHealthController.java
│   │   ├── ClusterManagementController.java
│   │   ├── CoordinatorController.java
│   │   ├── HealthController.java
│   │   └── RecoveryController.java
│   ├── engine/
│   │   ├── CacheEngine.java
│   │   ├── CacheEntry.java
│   │   ├── CacheSnapshot.java
│   │   ├── CacheStats.java
│   │   └── LRUCache.java
│   └── service/
│       ├── CacheReplicationService.java
│       ├── ConsistentHashingService.java
│       ├── HeartbeatService.java
│       └── NodeRecoveryService.java
├── src/main/resources/
│   └── application.properties
└── src/test/java/com/selfhealing/cache/
    ├── SelfHealingCacheApplicationTests.java
    ├── SelfHealingCacheIntegrationTest.java
    └── engine/
        ├── CacheEngineTest.java
        └── LRUCacheTest.java
```

## Final Interview Note

When explaining this project, distinguish clearly between:

- a **cache miss** and a **node failure**;
- **nominal primary** and **actual primary**;
- **healthy** and **healthy but recovering**;
- **LRU eviction** and **TTL expiration**;
- **node-level snapshot recovery** and **distributed consistency**;
- what the prototype **demonstrates** and what it would require for a **production distributed cache**.
