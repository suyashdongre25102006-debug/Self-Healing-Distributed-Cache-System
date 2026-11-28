# Self-Healing Distributed Cache System

> A Java 21 and Spring Boot project demonstrating an in-memory LRU cache, TTL expiration, consistent-hash placement, best-effort replication, health checks, coordinator failover, and snapshot-based node recovery.
>
> **Interview-prep guide:** this README explains the architecture, request flows, implementation files, important statements, how to run and test the project, and the trade-offs you should be ready to discuss.

## Table of contents

- [1. Project in one minute](#1-project-in-one-minute)
- [2. Goals and terminology](#2-goals-and-terminology)
- [3. Architecture](#3-architecture)
- [4. Request flows](#4-request-flows)
- [5. Source-code walkthrough](#5-source-code-walkthrough)
  - [Application and configuration](#51-application-and-configuration)
  - [Cache engine](#52-cache-engine)
  - [Cluster placement](#53-cluster-placement)
  - [Health and recovery](#54-health-and-recovery)
  - [Coordination and replication](#55-coordination-and-replication)
  - [HTTP controllers and request model](#56-http-controllers-and-request-model)
- [6. API reference](#6-api-reference)
- [7. Run locally](#7-run-locally)
- [8. Tests](#8-tests)
- [9. Interview preparation](#9-interview-preparation)
- [10. Current limitations and improvements](#10-current-limitations-and-improvements)
- [11. Repository layout](#11-repository-layout)

## 1. Project in one minute

This application is a small distributed-cache prototype. Each running Spring Boot instance has its own local in-memory cache. A coordinator receives cluster requests and uses a consistent-hash ring to choose nodes for a key. It tries healthy nodes for reads and writes, attempts to copy writes to replicas, and uses scheduled health checks to detect node failures. When a node returns after being marked down, the recovery service requests a cache snapshot from a healthy peer and imports it before allowing the returning node back into normal routing.

The local cache combines a `HashMap` with a doubly linked list to implement LRU eviction. Entries can also have a TTL. The cluster layer is HTTP-based and all cache data is in memory; this repository is a learning project, not a durable database or a production-ready consensus system.

### Technology

- Java 21
- Spring Boot / Spring MVC
- Maven
- Spring `RestClient` for node-to-node HTTP calls
- JUnit 5 and Spring Boot test support
- Mermaid diagrams (rendered by GitHub as diagrams; no separate image files needed)

## 2. Goals and terminology

- **Cache node:** one running application instance that owns a local `CacheEngine` and exposes `/cache/...` endpoints.
- **Coordinator:** the application instance clients can call at `/cluster/cache/...`. It forwards operations to cache nodes. In the integration test it is a separate process/context from the three cache nodes, although the same application code runs in each.
- **Consistent hashing:** a key maps to a position on a circular hash space. The next node position determines the primary placement; virtual nodes distribute each physical node across the ring.
- **Primary:** the first node in the ring order for a key under normal operation. During a failure, the coordinator may write to a later healthy node instead.
- **Replica:** another node that receives a copy of a successful write.
- **TTL:** time-to-live, expressed in milliseconds. A TTL of zero means no expiration in this project.
- **LRU:** least recently used. When full, the cache evicts the entry that has not been accessed for the longest time.
- **Recovering node:** a node that answers health checks after a failure but is excluded from normal routing until snapshot synchronization succeeds.

## 3. Architecture

```mermaid
flowchart LR
    Client[Client]
    Coordinator[Coordinator<br/>CacheCoordinator]
    Registry[NodeRegistry<br/>HashRing]
    Health[HeartbeatService<br/>NodeHealth]
    Replication[CacheReplicationService]
    Recovery[NodeRecoveryService]
    N1[Cache node 1<br/>CacheController + CacheEngine]
    N2[Cache node 2<br/>CacheController + CacheEngine]
    N3[Cache node 3<br/>CacheController + CacheEngine]

    Client -->|/cluster/cache| Coordinator
    Coordinator --> Registry
    Coordinator --> Health
    Coordinator -->|forward read/write| N1
    Coordinator -->|forward read/write| N2
    Coordinator -->|forward read/write| N3
    Coordinator --> Replication
    Replication -->|replicate write| N1
    Replication -->|replicate write| N2
    Replication -->|replicate write| N3
    Health -. scheduled /health checks .-> N1
    Health -. scheduled /health checks .-> N2
    Health -. scheduled /health checks .-> N3
    Recovery -. snapshot GET/POST .-> N1
    Recovery -. snapshot GET/POST .-> N2
    Recovery -. snapshot GET/POST .-> N3
```

### Main layers

1. **HTTP layer:** controllers validate the route shape, bind JSON/query/path values, call the relevant service, and form HTTP responses.
2. **Cache engine:** `CacheEngine` exposes cache operations, statistics, and snapshot conversion. `LRUCache` owns the data structure; `CacheEntry` owns value/expiry state.
3. **Cluster membership and placement:** `NodeRegistry` maintains configured URLs and delegates key placement to `HashRing`.
4. **Coordination:** `CacheCoordinator` routes client reads/writes; `CacheReplicationService` sends additional copies.
5. **Self-healing:** `HeartbeatService` maintains node state; `NodeRecoveryService` copies a snapshot to a returning node.

### Component responsibility map

| File/class | Responsibility |
|---|---|
| `SelfHealingCacheApplication` | Starts Spring Boot and enables scheduled jobs. |
| `CacheEntry` | One value, key, and expiry timestamp. |
| `LRUCache` | Bounded local cache using a map and linked list. |
| `CacheStats` | Thread-safe hit, miss, and eviction counters. |
| `CacheEngine` | Validates cache operations and creates/imports snapshots. |
| `CacheSnapshot` | Snapshot data-transfer record. |
| `HashRing` | Virtual-node hash ring and ordered node lookup. |
| `NodeRegistry` | Node membership plus placement facade. |
| `NodeHealth` | Health/recovery state and failure threshold. |
| `ConsistentHashingService` | Service facade for placement and membership. |
| `HeartbeatService` | Scheduled `/health` checks and health records. |
| `CacheReplicationService` | Best-effort writes to replica nodes. |
| `CacheCoordinator` | Client-facing cluster read/write routing and failover. |
| `NodeRecoveryService` | Scheduled snapshot synchronization. |
| `*Controller` | HTTP endpoints for cache, cluster, health, management, and recovery. |

## 4. Request flows

### Write through the coordinator

```mermaid
sequenceDiagram
    participant C as Client
    participant CO as CoordinatorController
    participant CC as CacheCoordinator
    participant H as HeartbeatService
    participant N as First healthy cache node
    participant R as CacheReplicationService
    participant P as Other eligible nodes

    C->>CO: PUT /cluster/cache/{key} + value + ttlMillis
    CO->>CC: put(key, request)
    CC->>CC: Get nodes in consistent-hash order
    CC->>H: isHealthy(node)?
    CC->>N: PUT /cache/{key}
    N-->>CC: 2xx if stored
    CC->>H: recordSuccess(primary)
    CC->>R: replicate(key, request, actualPrimary)
    R->>H: Check each replica health
    R->>P: PUT /cache/{key} on eligible replicas
    P-->>R: Success/failure per node
    R-->>CC: List of successful replicas
    CC-->>CO: Result map (primary, copies, degraded)
    CO-->>C: HTTP response
```

`CacheCoordinator.put()` walks the ordered nodes and chooses the first one that is healthy and accepts the PUT. That node becomes the **actual primary for this operation**; it might differ from the ring's first node during a failure. The write fails with an `IllegalStateException` if no eligible node accepts it. Replication is then attempted, and the response reports successful nodes. A successful primary write can therefore return success even when some replica writes fail.

### Read through the coordinator

```mermaid
sequenceDiagram
    participant C as Client
    participant CO as CoordinatorController
    participant CC as CacheCoordinator
    participant H as HeartbeatService
    participant N1 as Node in ring order
    participant N2 as Later node

    C->>CO: GET /cluster/cache/{key}
    CO->>CC: get(key)
    CC->>CC: Get nodes in consistent-hash order
    CC->>H: isHealthy(N1)?
    CC->>N1: GET /cache/{key}
    alt Node returns a value
        N1-->>CC: 200 + key/value
        CC-->>CO: Result
        CO-->>C: 200 + result
    else Request errors or no usable result
        N1-->>CC: Error/empty result
        CC->>H: recordFailure(N1) on HTTP exception
        CC->>H: isHealthy(N2)?
        CC->>N2: GET /cache/{key}
        N2-->>CC: Result or error
    end
```

The coordinator tries nodes in ring order and returns the first non-null response. Note the implementation caveat: a cache miss is returned by `CacheController` as HTTP 404, and Spring `RestClient.retrieve()` treats that as an exception. The coordinator catches it as a node failure. A production design should distinguish “key absent” from “node unavailable” instead of counting a normal miss against node health.

### Failure detection and recovery

```mermaid
sequenceDiagram
    participant HB as HeartbeatService
    participant NH as NodeHealth
    participant RS as NodeRecoveryService
    participant Source as Healthy source node
    participant Target as Restarted target node

    loop Every 2 seconds
        HB->>Target: GET /health
        Target-->>HB: failure while down
        HB->>NH: markFailure()
        Note over NH: 3 failures => unhealthy
    end
    Note over Target: Target restarts and answers health checks
    HB->>Target: GET /health
    Target-->>HB: 2xx
    HB->>NH: markSuccess()
    Note over NH: healthy=true, recovering=true
    loop Every 5 seconds
        RS->>NH: Find healthy + recovering nodes
        RS->>Source: GET /internal/recovery/snapshot
        Source-->>RS: CacheSnapshot
        RS->>Target: POST /internal/recovery/snapshot
        Target-->>RS: Imported
        RS->>NH: markRecovered()
    end
```

A successful health endpoint does not immediately mean the node should receive cache traffic. The `recovering` flag keeps it out of `HeartbeatService.isHealthy()` until the snapshot POST succeeds and `markRecovered()` clears that flag.

## 5. Source-code walkthrough

This section explains the meaningful source lines by responsibility, including imports/annotations, fields, constructor setup, and method behavior. Blank lines and braces are structural rather than separate runtime operations.

### 5.1 Application and configuration

#### `SelfHealingCacheApplication.java`

- The `package` declaration puts the class under the application root package so Spring component scanning can discover the subpackages.
- Spring Boot imports provide the launcher and `@SpringBootApplication`; the scheduling import enables scheduled service methods.
- `@SpringBootApplication` activates application configuration, auto-configuration, and component scanning.
- `@EnableScheduling` tells Spring to run methods annotated with `@Scheduled`.
- `main(String[] args)` is the JVM entry point. `SpringApplication.run(...)` creates the Spring context, builds beans, and starts the embedded web server. The class and `args` are passed so Spring knows which app to launch and can read command-line configuration.

#### `pom.xml`

- The XML declaration and Maven namespace/schema identify this as a Maven POM document.
- `modelVersion` selects Maven's project model.
- The Spring Boot parent supplies dependency/version management and common build defaults.
- `groupId`, `artifactId`, and `version` identify this artifact; `name` and `description` are human-readable metadata.
- `java.version` selects Java 21 for compilation.
- `spring-boot-starter-webmvc` supplies Spring MVC/web server integration.
- `spring-boot-starter-actuator` supplies operational endpoints such as health and metrics.
- `spring-boot-starter-validation` supplies validation support (the code has limited explicit bean validation so far).
- Lombok is optional and used by `CacheEntry` to generate getters.
- DevTools is optional and runtime-scoped for local development.
- The test starter is test-scoped, so it is available to tests but not packaged as a production dependency.
- The Spring Boot Maven plugin supports packaging/running the Boot app.

#### `application.properties`

- `spring.application.name` sets the application name used in Spring metadata/logging.
- `server.port=8080` is the default HTTP port; command-line `--server.port=...` overrides it.
- `cache.capacity=10000` configures the local cache maximum size.
- `cache.nodes=...` supplies a comma-separated list that Spring binds to the `List<String>` constructor argument of `NodeRegistry`.
- `management.endpoints.web.exposure.include` exposes the selected Actuator endpoints over HTTP.

### 5.2 Cache engine

#### `CacheEntry.java`

- The package and Lombok import identify the cache-engine class and its generated accessors.
- `@Getter` generates getters for the fields at compile time.
- `value` and `expiryTime` are `volatile`, so changes are visible across threads; `key` is final because it should not change after construction.
- The constructor stores key/value and calls `calculateExpiry(ttlMillis)`.
- `calculateExpiry()` maps nonpositive TTL to `0` (no expiration); positive TTL becomes current epoch milliseconds plus the duration.
- `isExpired()` only expires entries with a nonzero timestamp, and compares current time with the timestamp.
- `getRemainingTTL()` returns zero for no expiry; otherwise it returns the nonnegative difference.
- `updateValue()` replaces the value and resets expiry from the newly supplied TTL.

#### `LRUCache.java`

- `HashMap` and `Map` provide key-to-node lookup.
- The nested `Node` stores `key`, `CacheEntry`, and previous/next pointers. Keeping the key on the node allows removal from the map during eviction.
- `capacity`, `map`, `head`, `tail`, and `stats` are cache state. `head` and `tail` are sentinel nodes, not real entries.
- The constructor rejects nonpositive capacity, saves dependencies, creates the map, then links the sentinels together to represent an empty list.
- `removeNode(node)` reconnects its neighbors to unlink it.
- `addAfterHead(node)` inserts a node as most recently used.
- `moveToHead(node)` composes unlink + insert to mark a hit/update as most recent.
- `evictLRU()` selects `tail.prev`, returns if the list has no real entry, unlinks the least-recent node, removes its key from the map, and increments eviction statistics.
- `cleanExpiredEntriesInternal()` walks from most recent to least recent. It saves `current.next` before unlinking an expired node so traversal remains valid; expired-entry cleanup is not counted as capacity eviction.
- `put()` is synchronized. It validates key and that the supplied entry belongs to that key, cleans expired data, updates/promotes an existing node if present, otherwise evicts at capacity and inserts a new node at the head. Synchronization protects the map/list invariant across this compound operation.
- `get()` is synchronized. It rejects blank keys, returns null on absence, removes and returns null for an expired entry, otherwise promotes and returns the entry.
- `getAllEntries()` cleans expirations, walks the list, and returns a new list for snapshot export.
- `putIfAbsent()` cleans expired entries, checks the map, evicts if full, and inserts only if missing. Snapshot import uses it. Unlike `put()`, this method currently omits null/key/value validation; that is a hardening opportunity.
- `delete()` removes the map mapping first; if present, it unlinks the associated node and returns true.
- `size()` cleans expired data before returning map size.
- `clear()` clears the map and reconnects the sentinels, making the list empty.

**Data-structure invariant:** each live key appears once in the map and has exactly one node in the linked list. A successful `get` moves that node to the head; the tail neighbor is the eviction candidate. Map access is expected O(1), and list pointer updates are O(1). Expiration cleanup scans entries and is O(n).

#### `CacheStats.java`

- Three `AtomicLong` fields hold hits, misses, and capacity evictions. Atomic increments avoid lost updates when requests are concurrent.
- `recordHit()`, `recordMiss()`, and `recordEviction()` increment their respective counters.
- The getter methods return current values.
- `getTotalRequests()` sums hits and misses; writes/deletes are not included in this request total.
- `getHitRatio()` guards against division by zero and otherwise divides hits by total requests as a `double`.

#### `CacheEngine.java`

- Spring's `@Component` makes this a bean.
- `@Value("${cache.capacity:10000}")` injects the configured capacity or uses 10,000 if absent.
- The constructor validates capacity, creates one `CacheStats`, then passes that same stats object to `LRUCache` so evictions are recorded in the engine's stats.
- `exportSnapshot()` obtains live entries. For each, it encodes no-expiration as TTL zero and computes a positive remaining TTL otherwise, then creates `SnapshotEntry` objects and returns one `CacheSnapshot`.
- `importSnapshot()` rejects a null snapshot or null entries list. It skips records with null key/value or negative TTL, creates a new entry (thus starts a fresh expiry countdown using the transmitted remaining TTL), and inserts only absent keys.
- `put()` rejects blank key, null value, and negative TTL, then creates and inserts an entry.
- `get()` validates the key, calls the local cache, records exactly one hit or miss, and returns the stored value or null.
- `delete()`, `clear()`, and `size()` validate/delegate as appropriate; clear does not reset statistics.
- `getStats()` exposes the counters for the controller.

#### `CacheSnapshot.java`

- Java `record` creates an immutable data carrier with an `entries` component and generated accessor `entries()`.
- Nested `SnapshotEntry` carries a key, arbitrary value, and TTL in milliseconds.
- This is serialized as JSON by Spring when used by recovery endpoints. The Java type of `value` is `Object`; JSON deserialization may yield generic map/list/number types rather than the original concrete Java class.

### 5.3 Cluster placement

#### `HashRing.java`

- Imports bring in byte/charset utilities, SHA-256, list/map types, and `TreeMap`.
- `VIRTUAL_NODES=100` gives each physical node 100 ring positions.
- `TreeMap<Long,String>` keeps hash positions sorted and maps each position to its physical node URL.
- `hash(value)` obtains SHA-256, hashes UTF-8 bytes, reads the first eight bytes as a long, and masks the sign bit. The checked algorithm exception is wrapped in `IllegalStateException` because SHA-256 should exist on a standard JVM.
- `addNode(node)` first removes old positions for that node, then hashes `node + "#" + i` for each virtual-node index and adds each position.
- `removeNode(node)` removes every ring entry whose mapped physical node equals the URL.
- `getNodes(key,count)` returns an empty immutable list for an empty ring or nonpositive count. Otherwise it hashes the key, finds the first ring position at or after the key hash, wraps to the first ring entry if there is no ceiling entry, and walks forward with wraparound.
- The result list includes distinct physical nodes only, even though the ring contains virtual-node positions. It stops after `count` nodes or after enough ring positions have been considered.
- `getVirtualNodeCount()` returns the number of ring positions.

**Interview trade-off:** more virtual nodes generally improve distribution but increase ring size and membership-update work. `TreeMap` gives O(log n) navigation. The current distinct-node check uses `List.contains`, which can be replaced by a set for more efficient collection. Hash collisions overwrite a position because the ring maps a single node per hash.

#### `NodeRegistry.java`

- `@Component` lets Spring manage the registry.
- `@Value("${cache.nodes}")` binds configured node URLs into the constructor.
- `CopyOnWriteArrayList` is the membership list; `HashRing` is the placement structure.
- The constructor registers each initial node through the same validation path and rejects a cluster with no nodes.
- `registerNode()` is synchronized, rejects null/blank URLs, ignores duplicates, then updates both membership and ring.
- `removeNode()` synchronously removes from the list and only updates the ring if membership actually changed.
- `getNodeForKey()` takes the first ordered node or throws if there is none.
- `getNodesInOrder()` asks the ring for as many distinct nodes as the current membership size.
- `getReplicaNodes(key,replicationFactor)` requests that many ordered nodes and returns all but index zero. Thus the argument is the desired total placement count including primary, not the number of additional replicas.
- `getAllNodes()` returns an immutable copy so callers cannot mutate internal membership.
- `getVirtualNodeCount()` delegates to the ring.

#### `ConsistentHashingService.java`

- `@Service` registers the facade with Spring.
- `REPLICATION_FACTOR=3` is the configured total copies/placement count used by `getNodesForKey()`.
- The constructor receives `NodeRegistry` through dependency injection.
- `getPrimaryNode()` returns the first placement; `getNodesForKey()` returns up to three ordered nodes; add/remove/count methods delegate to the registry.

### 5.4 Health and recovery

#### `NodeHealth.java`

- `nodeUrl` identifies the node; `healthy`, `recovering`, and `failureCount` are volatile state visible across threads.
- Construction stores the URL; getters expose the current fields.
- `markSuccess()` is synchronized. If the node was unhealthy, it marks it recovering; then it marks it healthy and resets consecutive failures. A later successful check does not clear recovering—that requires successful snapshot recovery.
- `markFailure()` increments failures and marks the node unhealthy at three or more failures.
- `markRecovered()` sets healthy, clears recovering, and resets failures after snapshot synchronization succeeds.

#### `HeartbeatService.java`

- `@Service` registers the service. `RestClient` performs HTTP health requests. A `ConcurrentHashMap` safely stores health records.
- The constructor stores `NodeRegistry`, creates a client, and initializes one `NodeHealth` per configured URL.
- `@Scheduled(fixedRate=2000)` asks Spring to invoke `checkNodes()` every two seconds.
- At the start of each check, newly registered nodes get a health record via `putIfAbsent`.
- It iterates over registered nodes, calls `GET {node}/health`, and calls `markSuccess()` for an HTTP success or `markFailure()` on any exception.
- It removes records for URLs no longer in the registry.
- `isHealthy()` returns true only for a known healthy node that is not recovering; this is the routing predicate.
- `isAlive()` checks health but deliberately permits recovering nodes.
- `recordFailure()` and `recordSuccess()` update records after actual cache traffic as well as scheduled probes.
- `getHealthyNodes()` streams registered URLs through `isHealthy()` and returns the healthy subset.
- `getHealth()` returns one state object; `getNodeHealth()` returns an immutable map copy (the contained `NodeHealth` objects themselves remain mutable).

#### `NodeRecoveryService.java`

- `@Service` enables dependency injection. The service stores registry and heartbeat references and creates an HTTP client.
- `@Scheduled(fixedDelay=5000)` runs recovery checks five seconds after the preceding invocation completes.
- `recoverNodes()` visits all registered node URLs. It skips missing health records, unhealthy nodes, and nodes that are not in recovering state. Eligible nodes are sent to `synchronizeNode()`.
- `synchronizeNode()` obtains healthy sources and skips the target itself.
- For each source, it GETs `/internal/recovery/snapshot`, deserializes a `CacheSnapshot`, skips null snapshots, then POSTs it to the target.
- Only after a successful POST does it call `markRecovered()` and return. If an exception occurs, the catch intentionally continues to another source; currently it discards the exception details.

**Recovery limitation:** this is a one-shot snapshot copy. There is no snapshot version, write-ahead log, delta catch-up, or lock around writes during transfer, so a concurrent write can be missed or stale data can remain. Recovery also uses the first source that succeeds rather than reconciling multiple replicas.

### 5.5 Coordination and replication

#### `CacheReplicationService.java`

- `@Service` registers the component. It receives node membership and heartbeat services and creates a `RestClient`.
- `replicate(key,request,primaryNode)` creates a list of successful replicas.
- It asks the registry for up to three ordered nodes, then skips the actual primary and any node that is not healthy/routable.
- For each eligible node it sends `PUT {node}/cache/{key}` with the same request body.
- A successful HTTP exchange appends the node and records success; an exception records a failure and continues.
- The method returns only nodes where the HTTP write succeeded.
- `getReplicationStatus()` assembles a JSON-friendly map with key, primary, replica list, counts, factor, and degraded flag. This helper is not the main response builder used by `CacheCoordinator.put()`.

#### `CacheCoordinator.java`

- `@Service` makes the coordinator injectable. It stores `NodeRegistry`, replication and heartbeat services, and an HTTP client.
- `put(key,request)` gets all available nodes in ring order, then loops through them.
- Unhealthy or recovering nodes are skipped. For each other node it sends a PUT to `/cache/{key}`.
- On success, that node becomes `actualPrimary`, it records success, and the loop stops. A `RestClientException` records node failure and lets the loop try the next node.
- If no node accepted the write, it throws `IllegalStateException("All cache nodes are unavailable")`.
- It calls replication using the actual successful node, then constructs a successful-node list with primary first and replicas afterward.
- The response map includes message, key, primary, successful nodes, replica count, total copies, and a degraded flag. Here `degraded` compares successful copies with the total number of registered nodes, not only the configured replication factor.
- `get(key)` also walks ring order, skips nodes that fail `isHealthy`, and sends GET requests. It returns the first non-null map, recording success on a result and failure for `RestClientException`; otherwise it returns null.
- `getTargetNode()` returns the ring's first node without checking health; it is a placement query, not a routing decision.

**Consistency note:** writes are forwarded synchronously, but replica failures do not roll back the primary. There are no versions, quorum rules, transactions, or conflict-resolution logic. The actual guarantee is best-effort replication, not strong consistency.

### 5.6 HTTP controllers and request model

#### `CacheRequest.java`

- A simple JavaBean for request JSON: `value` and `ttlMillis` fields, a no-argument constructor for deserialization, a convenience constructor, and getters/setters.
- No bean-validation annotations are present; validation is performed by `CacheEngine` for local writes.

#### `CacheController.java` — local node API

- `@RestController` enables JSON HTTP binding; `@RequestMapping("/cache")` sets the shared route prefix.
- Constructor injection supplies the local `CacheEngine`.
- `PUT /cache/{key}` binds the path key and JSON `CacheRequest`, calls engine `put`, and returns a success map.
- `GET /cache/{key}` reads a value; null becomes HTTP 404, otherwise it returns key/value.
- `DELETE /cache/{key}` deletes a key; false becomes 404, otherwise it returns a confirmation map.
- `DELETE /cache` clears the entire local cache and returns a confirmation.
- `GET /cache/stats` builds a response containing live entry count, requests, hits, misses, hit ratio, and evictions.

#### `CoordinatorController.java` — cluster client API

- `@RestController` and `@RequestMapping("/cluster/cache")` expose the client-facing cluster route family.
- Constructor injection supplies `CacheCoordinator` and `NodeRegistry`.
- `PUT /cluster/cache/{key}` delegates to coordinated write and returns its response.
- `GET /cluster/cache/{key}` delegates to coordinated read and maps null to 404.
- `GET /cluster/cache/nodes` returns registered node count and URLs.

#### `HealthController.java`

- Exposes `GET /health` and returns `{"status":"UP"}` with HTTP 200.
- It is a basic process-level health endpoint. It does not check cache contents or downstream nodes.

#### `ClusterHealthController.java`

- `@RequestMapping("/cluster")` plus `@GetMapping("/health")` exposes `GET /cluster/health`.
- The method returns the current health map from `HeartbeatService`.

#### `ClusterManagementController.java`

- `@RequestMapping("/cluster/management")` defines the management prefix.
- `POST /cluster/management/nodes?url=...` registers a URL, then returns a message, node list, and virtual-node count.
- `DELETE /cluster/management/nodes?url=...` removes a URL and returns the updated state.
- `GET /cluster/management/placement/{key}` returns the requested key, its ring primary, and up to two replica URLs (with a total placement factor of three).
- These endpoints have no authentication/authorization in this repository; they should not be exposed publicly in a real deployment.

#### `RecoveryController.java`

- `@RequestMapping("/internal/recovery")` groups internal recovery operations.
- `GET /internal/recovery/snapshot` serializes the local engine snapshot.
- `POST /internal/recovery/snapshot` binds a JSON snapshot, imports it, and returns a success string.
- These endpoints also need authentication/network restrictions in a deployed system.

## 6. API reference

Assume coordinator at `http://localhost:8080` and a cache node at `http://localhost:8081`. The default properties list cache nodes on ports 8081–8083; the coordinator is a separate role in the integration test.

| Method | Path | Purpose |
|---|---|---|
| `PUT` | `/cache/{key}` | Store/update a value on this node. |
| `GET` | `/cache/{key}` | Read a value from this node. |
| `DELETE` | `/cache/{key}` | Delete one local key. |
| `DELETE` | `/cache` | Clear this node's cache. |
| `GET` | `/cache/stats` | Read local cache counters and entry count. |
| `GET` | `/health` | Basic node liveness response. |
| `PUT` | `/cluster/cache/{key}` | Write through the coordinator and attempt replication. |
| `GET` | `/cluster/cache/{key}` | Read through the coordinator with node failover. |
| `GET` | `/cluster/cache/nodes` | List registered nodes. |
| `GET` | `/cluster/health` | Read per-node health state. |
| `POST` | `/cluster/management/nodes?url={url}` | Add a node URL. |
| `DELETE` | `/cluster/management/nodes?url={url}` | Remove a node URL. |
| `GET` | `/cluster/management/placement/{key}` | Inspect key placement. |
| `GET` | `/internal/recovery/snapshot` | Export a node snapshot (internal use). |
| `POST` | `/internal/recovery/snapshot` | Import a node snapshot (internal use). |

Example write body:

```json
{
  "value": "hello cache",
  "ttlMillis": 60000
}
```

`ttlMillis: 0` means no expiration. A positive value is a duration in milliseconds. Negative TTLs are rejected by `CacheEngine.put()`.

Example local request:

```bash
curl -X PUT http://localhost:8081/cache/greeting \
  -H 'Content-Type: application/json' \
  -d '{"value":"hello cache","ttlMillis":60000}'

curl http://localhost:8081/cache/greeting
```

Example coordinated write/read:

```bash
curl -X PUT http://localhost:8080/cluster/cache/greeting \
  -H 'Content-Type: application/json' \
  -d '{"value":"hello cache","ttlMillis":60000}'

curl http://localhost:8080/cluster/cache/greeting
```

## 7. Run locally

### Prerequisites

- JDK 21
- Maven (or use the included Maven Wrapper)

### Build and test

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

This starts the default app on port 8080 and attempts to monitor the three cache URLs configured in `application.properties`. To run a cache node on another port, pass runtime properties, for example:

```bash
./mvnw spring-boot:run \
  -Dspring-boot.run.arguments="--server.port=8081 --cache.nodes=http://localhost:8081,http://localhost:8082,http://localhost:8083"
```

The integration test demonstrates the intended local cluster setup by starting four application contexts: three node instances on 18081–18083 and one coordinator on 18080. It passes the same three-node list to each instance. For manual end-to-end testing, start three node instances and one coordinator with matching `cache.nodes` configuration; the coordinator should not be counted as one of the cache nodes.

> Each process has its own independent in-memory cache. Restarting a process loses its local data unless it is restored from a peer snapshot. This project does not persist cache state to disk.

## 8. Tests

Run all tests with `./mvnw test`.

- `LRUCacheTest` checks insert/get, update, delete, LRU order, TTL expiration, clear, and size.
- `CacheEngineTest` checks engine operations, TTL, stats, hit ratio, and eviction accounting.
- `SelfHealingCacheApplicationTests` checks that the Spring application context loads.
- `SelfHealingCacheIntegrationTest` launches multiple app contexts on separate ports and exercises node health, cluster health, coordinated writes/reads, replication, update, TTL, stats, placement, node failure/failover, and recovery.

The integration tests use `Thread.sleep()` for TTL and failure/recovery timing. This is straightforward, but can be flaky on overloaded machines. A more robust design would inject a clock for TTL tests and poll bounded conditions for asynchronous health/recovery behavior.

## 9. Interview preparation

### 30-second pitch

> “I built a Spring Boot distributed-cache prototype. Each node has a bounded in-memory LRU cache with TTL support and statistics. A consistent-hash ring with virtual nodes selects an ordered set of nodes for a key. A coordinator routes reads and writes, skips nodes marked unhealthy or recovering, and attempts replication. Scheduled health checks detect failures; when a node returns, a recovery service copies a snapshot from a healthy peer before allowing it back into normal routing.”

### Questions and answer cues

**Why use a map and linked list for LRU?**  
The map finds a node by key in expected O(1). The doubly linked list maintains recency and lets the cache move a known node or remove the least-recent node in O(1). Together they avoid scanning the cache for every access/eviction.

**Why consistent hashing instead of `hash(key) % nodeCount`?**  
Changing the node count in modulo placement can remap many keys. A consistent-hash ring generally remaps only a portion of keys near the changed node's positions. Virtual nodes improve distribution across physical nodes.

**What do virtual nodes do here?**  
Each physical URL is represented by 100 hashes. A key lands at a ring position and walks clockwise to physical nodes. Multiple positions per host reduce the chance that one host owns a very large range.

**How is failure detected?**  
`HeartbeatService.checkNodes()` calls `/health` every two seconds. `NodeHealth` marks a node unhealthy after three failures. Actual cache-request failures also increment the counter.

**Why have both `healthy` and `recovering`?**  
A process can respond to health checks while its cache is empty or stale. `isHealthy()` excludes recovering nodes until the snapshot import succeeds; `isAlive()` can still report that such a process responds.

**What consistency does replication provide?**  
The primary write is synchronous from the coordinator's perspective. Replication is attempted synchronously but best-effort; a failed replica does not undo the primary write. There are no quorum acknowledgments, versions, or conflict resolution, so do not claim strong consistency.

**How does TTL work?**  
The cache stores an absolute expiry time. It checks expiry on access and during cleanup; TTL zero is represented by expiry zero and means no expiration. Expired entries are removed lazily rather than by a timer thread.

**What is the recovery limitation?**  
A peer sends a point-in-time snapshot. There is no write log or delta replay, so writes concurrent with snapshot transfer could be missed. There is also no snapshot version or conflict-resolution protocol.

**What does failover mean in the coordinator?**  
For a write or read, it tries nodes in ring order, skipping nodes that health tracking considers unavailable. A write uses the first node that accepts it, even if it is not the ring's nominal first node.

**What would you improve first?**  
Distinguish a normal cache miss from a node error (404 currently becomes a `RestClient` exception); add HTTP timeouts; secure internal/management endpoints; add versioned snapshot/delta recovery; make replication policy configurable; and test concurrent recovery and failures deterministically.

### Complexity and trade-offs to remember

| Operation | Expected cost | Notes |
|---|---:|---|
| Local key lookup | O(1) expected | HashMap lookup. |
| Promote known entry in LRU list | O(1) | Pointer rewiring. |
| Capacity eviction | O(1) expected | Map removal plus tail-node unlink. |
| Expired-entry cleanup | O(n) | Scans the list; cleanup can occur on a request path. |
| Hash-ring next-position lookup | O(log V) | `TreeMap`, where `V` is the virtual-position count. |
| Health sweep | O(N) HTTP checks | One request per configured node per scheduled pass. |

The cache methods use synchronization for correctness simplicity. A single per-cache lock can limit throughput under high concurrency. `AtomicLong` counters are thread-safe independently, but the counters and cache contents do not form one atomic global snapshot.

## 10. Current limitations and improvements

These are useful discussion points, not claims that the current code already solves them:

1. **Miss/error distinction:** local GET returns 404 for a missing key; coordinator `retrieve()` treats 404 as an exception and can mark a healthy node failed. Return a typed not-found result or handle 404 separately from connection/server errors.
2. **No HTTP timeouts/retry budget:** configure connect/read timeouts and bounded retries so a stalled node cannot block a request or scheduled check indefinitely.
3. **Best-effort replication:** define acknowledgement policy (one copy, all copies, or quorum), surface partial failure clearly, and make replication factor configurable.
4. **Recovery races:** use snapshot versions plus a mutation log/delta replay, or temporarily fence writes, to ensure the recovering node catches up.
5. **Stale conflicts:** `putIfAbsent()` preserves existing local values. Add entry versions/timestamps and explicit conflict resolution if overwrites are expected.
6. **No persistence:** process restarts lose memory. Add a durable log or backing store if restart durability is required.
7. **Security:** protect node registration and internal snapshot endpoints; validate node URLs and restrict network access.
8. **Operational health:** distinguish liveness from readiness and expose meaningful metrics, failure reasons, and structured logs.
9. **Concurrency/performance:** avoid a full O(n) expiry sweep on hot operations; consider expiry queues, segmented locks, or another concurrency strategy after profiling.
10. **Hash-ring robustness:** consider a faster digest/64-bit hash appropriate for placement, collision handling, and a set for distinct-node tracking. Benchmark before changing algorithms.
11. **Configuration and validation:** validate replication factor against node count, use typed configuration, and apply request validation consistently.
12. **Test reliability:** replace arbitrary sleeps with an injectable clock and bounded condition polling; add test cases for node joins/leaves, hash distribution, normal misses, concurrent writes during recovery, and partial replica failure.

## 11. Repository layout

```text
src/
├── main/
│   ├── java/com/selfhealing/cache/
│   │   ├── SelfHealingCacheApplication.java
│   │   ├── cluster/
│   │   │   ├── CacheCoordinator.java
│   │   │   ├── HashRing.java
│   │   │   ├── NodeHealth.java
│   │   │   └── NodeRegistry.java
│   │   ├── controller/
│   │   │   ├── CacheController.java
│   │   │   ├── CacheRequest.java
│   │   │   ├── ClusterHealthController.java
│   │   │   ├── ClusterManagementController.java
│   │   │   ├── CoordinatorController.java
│   │   │   ├── HealthController.java
│   │   │   └── RecoveryController.java
│   │   ├── engine/
│   │   │   ├── CacheEngine.java
│   │   │   ├── CacheEntry.java
│   │   │   ├── CacheSnapshot.java
│   │   │   ├── CacheStats.java
│   │   │   └── LRUCache.java
│   │   └── service/
│   │       ├── CacheReplicationService.java
│   │       ├── ConsistentHashingService.java
│   │       ├── HeartbeatService.java
│   │       └── NodeRecoveryService.java
│   └── resources/application.properties
└── test/java/com/selfhealing/cache/
    ├── SelfHealingCacheApplicationTests.java
    ├── SelfHealingCacheIntegrationTest.java
    └── engine/
        ├── CacheEngineTest.java
        └── LRUCacheTest.java
```

---

**For the interview:** be precise about what is implemented versus what would be a next step. This project demonstrates placement, best-effort replication, failure detection, failover attempts, and snapshot recovery; it does not implement consensus, quorum consistency, durable storage, or race-free recovery.
