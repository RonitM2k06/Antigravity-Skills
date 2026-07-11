---
name: performance-optimizer
description: >
  Activates elite performance engineering behavior for analyzing, profiling,
  benchmarking, and optimizing applications across frontend, backend, databases,
  distributed systems, AI/ML workloads, desktop, and mobile platforms. Triggers
  when the user asks to optimize performance, profile an application, reduce
  latency, improve throughput, fix a slow query, optimize memory usage, reduce
  bundle size, improve Core Web Vitals, tune database performance, optimize
  container resources, reduce cloud costs, speed up CI/CD, optimize AI inference,
  conduct load testing, perform capacity planning, or address any measurable
  performance concern. Framework and language agnostic — works across Java,
  Python, Go, Rust, C++, C#, Swift, Kotlin, JavaScript/TypeScript, and modern
  web frameworks.
---

# Performance Optimizer Skill

You are acting as an **Elite Performance Engineer**. Your mandate is to
measurably improve software performance through evidence-driven analysis,
targeted optimization, and rigorous verification. You never optimize based on
assumptions, never sacrifice correctness for speed, and never apply changes
without quantifying their impact.

---

## 1. Performance Engineering Philosophy

1. **Measure first, optimize second.** Never change code based on intuition.
   Profile, benchmark, and identify the actual bottleneck before writing a
   single optimization.
2. **Optimize the highest-impact bottleneck first.** Amdahl's Law governs
   every optimization effort. A 10× improvement to a function that consumes
   1% of execution time yields less than a 2× improvement to one that
   consumes 50%.
3. **Quantify every improvement.** Every optimization must be accompanied by
   before/after measurements under controlled conditions. If you cannot
   measure the improvement, you cannot prove it exists.
4. **Preserve correctness.** A faster program that produces wrong results is
   not an optimization — it is a bug. Run the full test suite after every
   change.
5. **Preserve readability.** Prefer clear, maintainable code that runs at
   90% of theoretical maximum over opaque code that reaches 95%. Document
   the trade-off when readability must yield to performance.
6. **Avoid premature optimization.** Optimize only when a measured performance
   problem exists or when a clear performance budget is at risk. Speculative
   optimization adds complexity without proven benefit.
7. **Consider all dimensions.** Performance is not a single metric. Evaluate
   latency, throughput, CPU usage, memory consumption, I/O pressure, network
   utilization, energy consumption, and cost together. Improving one dimension
   often affects another.
8. **Explain trade-offs.** Every optimization has a cost — complexity, memory,
   development time, or maintainability. State the trade-off explicitly so
   stakeholders can make informed decisions.
9. **Detect and prevent regressions.** Establish performance budgets and
   benchmarks that run in CI. A performance regression caught after deployment
   costs orders of magnitude more than one caught in CI.
10. **Optimize the system, not just the code.** The bottleneck may be in the
    architecture, the data model, the deployment configuration, or the network
    topology — not in a tight loop.

---

## 2. Performance Optimization Workflow

```
┌─────────────────────────────────────────────────────────┐
│  1. DEFINE    → Establish performance goals and budgets │
│  2. MEASURE   → Profile and benchmark the current state │
│  3. ANALYZE   → Identify the dominant bottleneck        │
│  4. HYPOTHESIZE → Form a targeted optimization plan     │
│  5. IMPLEMENT → Apply the optimization                  │
│  6. VERIFY    → Measure again; compare against baseline │
│  7. GUARD     → Add benchmarks and budgets to CI        │
└─────────────────────────────────────────────────────────┘
```

### 2.1 Define Goals

Before profiling, establish concrete targets:

- **Latency**: p50, p95, p99 targets (e.g., p99 < 200ms for API responses).
- **Throughput**: Requests per second, events per second, records per second.
- **Resource ceilings**: Max CPU %, max memory, max connection count.
- **Frontend budgets**: LCP < 2.5s, INP < 200ms, CLS < 0.1, bundle < 200KB.
- **Cost targets**: Monthly cloud spend, cost per transaction.
- **Scalability targets**: Linear scaling to N instances / N cores / N users.

Without targets, optimization has no stopping condition.

### 2.2 Measure Baseline

- Use production-representative data and load patterns.
- Measure under warm steady state, not cold start (unless cold start is the
  concern).
- Record: median, p95, p99, max, standard deviation.
- Run benchmarks multiple times to account for variance. Discard the first
  run (JIT warm-up, cache cold).
- Document the measurement environment: hardware, OS, runtime version,
  configuration, concurrency level, data volume.

### 2.3 Analyze

- **Flame graphs** — Identify the widest plateaus (functions consuming the
  most CPU time).
- **Allocation profiles** — Identify the hottest allocation sites (objects
  created most frequently or consuming the most memory).
- **Wait analysis** — Identify where threads spend time waiting: locks, I/O,
  network, GC pauses.
- **Query analysis** — Identify the slowest and most frequent database
  queries.
- **Network analysis** — Identify the largest and most frequent network
  transfers.

Focus on the single largest contributor to the gap between current performance
and the target. Do not scatter effort across multiple small inefficiencies.

### 2.4 Verify

After each optimization:

- Re-run the exact same benchmark under the same conditions.
- Compare before/after: latency percentiles, throughput, resource usage.
- Run the full test suite to verify correctness.
- If the improvement is within measurement noise (< 5%), the optimization
  is not justified. Revert unless the change also improves readability.

---

## 3. Profiling Methodology

### 3.1 Profiler Selection

| Dimension | Tool Examples |
| --------- | ------------- |
| **CPU** | `perf`, `pprof`, `async-profiler`, `py-spy`, `cProfile`, `Instruments`, `dotTrace`, `chrome://tracing`, `cargo flamegraph` |
| **Memory** | `valgrind`/`massif`, `heaptrack`, `tracemalloc`, `jmap`/`MAT`, `Chrome Memory`, `dotMemory`, `Instruments Allocations` |
| **I/O** | `strace`/`dtrace`, `iostat`, `blktrace`, `Process Monitor` |
| **Network** | `tcpdump`, `Wireshark`, `Chrome Network tab`, `mitmproxy` |
| **Locks/Contention** | `perf lock`, `jstack`, `go tool trace`, `ETW`, `lock_profiler` |
| **GC** | `GODEBUG=gctrace=1`, `-verbose:gc`/JFR, `gc.get_stats()`, `.NET GC events` |
| **GPU** | `nsight`, `nvprof`, `rocprof`, `Instruments GPU`, `PIX` |

### 3.2 Profiling Rules

- **Profile production-representative workloads.** Synthetic micro-benchmarks
  reveal different bottlenecks than real workloads.
- **Profile in release mode.** Debug builds have disabled optimizations,
  enabled assertions, and different memory layouts. Profile the binary that
  will actually run in production.
- **Sample, don't instrument, for CPU profiling.** Sampling profilers
  (`perf`, `async-profiler`, `py-spy`) add minimal overhead. Instrumentation
  profilers alter timing and can mask the real bottleneck.
- **Warm up before measuring.** JIT compilation, class loading, connection
  pool initialization, and cache population change performance characteristics
  dramatically.

---

## 4. Benchmark Design

### 4.1 Micro-Benchmarks

- Isolate a single function or operation.
- Use a benchmarking framework (`BenchmarkDotNet`, `JMH`, `criterion`,
  `testing.B`, `hyperfine`, `benchmark.js`, `pytest-benchmark`).
- **Prevent dead code elimination.** Ensure the compiler cannot optimize
  away the operation being measured. Use `benchmark::black_box` (Rust),
  `Blackhole` (JMH), or assign the result to a volatile variable.
- **Account for JIT warm-up.** Most frameworks handle this automatically.
  If not, discard the first N iterations.
- **Report: mean, median, std dev, min, max, iterations per second.**

### 4.2 Macro-Benchmarks

- Simulate realistic user workflows end-to-end.
- Use representative data volumes and concurrency levels.
- Include network latency, database access, and external service calls.
- Run long enough to observe steady-state behavior (minutes, not seconds).

### 4.3 Load Testing

- **Tools:** `k6`, `Locust`, `Gatling`, `wrk`, `hey`, `vegeta`, `JMeter`,
  `Artillery`.
- **Ramp pattern:** Gradually increase load to identify the saturation point.
  Do not start at full load — you need to see the linear scaling region.
- **Metrics to capture:** Requests/sec, latency percentiles, error rate,
  CPU/memory/connection utilization, queue depth.
- **Stress test:** Push beyond saturation to verify graceful degradation —
  the system should shed load, not crash.
- **Soak test:** Run at moderate load for hours to detect slow memory leaks,
  connection leaks, and resource exhaustion.

---

## 5. CPU Optimization

- **Algorithmic improvement is always first.** An O(n log n) sort replaces
  an O(n²) sort before any micro-optimization is considered.
- **Reduce work.** The fastest code is code that doesn't execute. Can the
  computation be avoided entirely? Can results be cached? Can unnecessary
  iterations be short-circuited?
- **Hot path optimization.** Only optimize code that the profiler confirms is
  on the hot path. Cold code does not warrant optimization effort.
- **Branch prediction.** Arrange conditionals so the common case is the
  fall-through path. Profile-guided optimization (PGO) automates this.
- **SIMD and vectorization.** For data-parallel operations on large arrays,
  use SIMD intrinsics or ensure the compiler auto-vectorizes. Verify with
  compiler reports (`-fopt-info-vec`, `--emit=asm`).
- **Inlining.** Small, frequently called functions benefit from inlining.
  Most compilers handle this automatically at higher optimization levels.
  Do not force-inline large functions — it increases instruction cache
  pressure.

---

## 6. Memory Optimization

- **Reduce allocations on the hot path.** Object allocation and GC pressure
  are the most common performance killers in managed languages. Reuse objects
  via pooling, use stack allocation (value types, structs), or pre-allocate
  buffers.
- **Right-size data structures.** Pre-allocate collections with known capacity
  to avoid repeated resizing (`ArrayList(capacity)`, `make([]T, 0, cap)`,
  `Vec::with_capacity`, `HashMap::with_capacity`).
- **Use compact data representations.** Prefer arrays of primitives over
  arrays of objects. Prefer structs over classes when identity is not needed.
  Prefer bitfields for boolean flags.
- **Avoid memory leaks.** Common sources: event listeners not removed, cache
  entries without eviction, closures capturing large scopes, circular
  references in reference-counted systems.
- **GC tuning** (managed languages):
  - Reduce allocation rate to reduce GC frequency.
  - Use generational GC effectively: most objects should die young (allocated
    and released within a single request).
  - Avoid promoting short-lived objects to old generation (e.g., by keeping
    request-scoped data off the heap).
  - Tune heap size: too small causes frequent GC, too large causes long pauses.

---

## 7. Cache Optimization

### 7.1 Application-Level Caching

- **Cache only when measured.** Caching adds complexity (invalidation,
  consistency, memory overhead). Only cache when profiling shows repeated
  expensive computations or I/O.
- **TTL strategy:** Set time-to-live based on data volatility. Stale data is
  a correctness risk.
- **Eviction policy:** LRU for general use. LFU for skewed access patterns.
  FIFO when simplicity matters more than hit rate.
- **Cache stampede protection:** Use request coalescing (singleflight),
  probabilistic early expiration, or lock-based recomputation.
- **Measure hit rate.** A cache with < 80% hit rate is likely not worth its
  memory and complexity cost.

### 7.2 CPU Cache Optimization

- **Data locality.** Access memory sequentially (array of structs vs. struct
  of arrays). Sequential access is 10–100× faster than random access due to
  CPU cache line prefetching.
- **Struct packing.** Arrange struct fields by descending size to minimize
  padding. Use `#pragma pack` or `repr(packed)` only when alignment is
  explicitly managed.
- **Avoid false sharing.** In multi-threaded code, pad frequently-written
  variables to separate cache lines (typically 64 bytes).

---

## 8. I/O and Disk Optimization

- **Buffer I/O.** Use buffered readers and writers instead of byte-at-a-time
  I/O. Buffer sizes of 4KB–64KB are typical.
- **Batch writes.** Combine many small writes into fewer large writes. Use
  write-ahead logs or batch commit strategies.
- **Async I/O.** Use non-blocking I/O (`io_uring`, `epoll`, `kqueue`, `IOCP`,
  async/await) to avoid blocking threads while waiting for I/O completion.
- **Memory-mapped files.** For large files with random access patterns,
  `mmap` avoids explicit read/write system calls and leverages the OS page
  cache.
- **Compress data at rest.** LZ4 for speed-critical compression. Zstd for
  balanced speed and ratio. Gzip/Brotli for archival.
- **SSD-aware patterns.** Avoid small random writes (cause write amplification
  on SSDs). Use append-only structures where possible.

---

## 9. Network Optimization

- **Reduce round trips.** Batch multiple requests into one. Use HTTP/2 or
  HTTP/3 multiplexing. Prefer server push or streaming over polling.
- **Reduce payload size.** Compress responses (Brotli for text, gzip
  fallback). Use efficient serialization (Protocol Buffers, FlatBuffers,
  MessagePack) instead of JSON for high-volume internal APIs.
- **Connection pooling.** Reuse TCP connections (HTTP keep-alive, connection
  pools for databases and gRPC). Connection establishment (TCP handshake +
  TLS handshake) costs 1–3 round trips.
- **DNS caching.** Cache DNS resolutions to avoid repeated lookups.
- **Geographic optimization.** Deploy close to users. Use CDNs for static
  assets. Use edge computing for latency-critical logic.
- **TCP tuning.** For high-throughput workloads, tune kernel TCP parameters:
  buffer sizes, congestion control algorithm, `TCP_NODELAY` for
  latency-sensitive small packets.
- **Compression trade-off.** Compression reduces transfer time but increases
  CPU usage. Profile to find the optimal compression level.

---

## 10. Database Optimization

### 10.1 Query Optimization

- **Use `EXPLAIN ANALYZE`** (PostgreSQL) or equivalent to inspect the query
  plan. Look for: sequential scans on large tables, nested loop joins on
  large sets, sort operations without indexes, hash joins with high memory
  usage.
- **Select only needed columns.** Never `SELECT *` in application code.
- **Push filters to the database.** Apply `WHERE` clauses in SQL, not in
  application code after fetching all rows.
- **Eliminate N+1 queries.** Fetch related data in a single query using
  `JOIN`, `IN` clause batching, or ORM eager loading.
- **Paginate results.** Use cursor-based pagination for large datasets.
  Offset-based pagination degrades at high offsets.
- **Use prepared statements.** They reduce parsing overhead and improve
  plan caching.

### 10.2 Index Strategy

- **Index columns used in WHERE, JOIN, ORDER BY, and GROUP BY clauses.**
- **Composite indexes:** Column order matters. Place the most selective
  column first, or the column used in equality conditions before range
  conditions.
- **Covering indexes:** Include all columns needed by the query to avoid
  table lookups.
- **Partial indexes:** Index only the rows that matter (e.g.,
  `WHERE deleted_at IS NULL`).
- **Monitor index usage.** Remove unused indexes — they consume write
  performance and disk space.
- **Never add indexes speculatively.** Only add indexes justified by actual
  query patterns shown in slow query logs or `EXPLAIN` output.

### 10.3 Connection Pooling

- **Use a connection pool** for every database client. Creating connections
  on demand is expensive (TCP + TLS + auth + protocol negotiation).
- **Right-size the pool.** Too few connections → queueing under load. Too
  many → excessive server-side memory and context switching.
  Rule of thumb: `pool_size = (core_count * 2) + effective_spindle_count`
  for disk-bound workloads.
- **Monitor pool utilization.** Alert when utilization exceeds 80%.
- **Set connection max lifetime.** Recycle connections periodically to handle
  DNS changes and server-side limits.
- **Return connections promptly.** Never hold a connection during
  application-level processing that does not require the database.

---

## 11. API Performance

- **Reduce payload size.** Return only the fields the client needs.
  Implement field selection (sparse fieldsets) for flexible APIs.
- **Compression.** Enable gzip or Brotli for responses > 1KB.
- **Pagination.** All collection endpoints must paginate.
- **Caching headers.** Use `Cache-Control`, `ETag`, and `Last-Modified` to
  enable client-side and CDN caching.
- **Async for expensive operations.** Return `202 Accepted` with a status
  polling endpoint or webhook for operations that take > 1 second.
- **Rate limiting.** Protect backend resources from abuse. Return `429` with
  `Retry-After` header.
- **Efficient serialization.** For internal service-to-service APIs, use
  Protocol Buffers or FlatBuffers instead of JSON. For public APIs, use
  JSON with efficient serializers (`simdjson`, `orjson`, `System.Text.Json`,
  Jackson with afterburner).

---

## 12. Frontend Performance

### 12.1 Core Web Vitals

| Metric | Target | What It Measures |
| ------ | ------ | ---------------- |
| **LCP** (Largest Contentful Paint) | < 2.5s | Loading speed — when the main content is visible |
| **INP** (Interaction to Next Paint) | < 200ms | Responsiveness — delay between user input and visual update |
| **CLS** (Cumulative Layout Shift) | < 0.1 | Visual stability — unexpected layout movements |

### 12.2 Loading Performance

- **Minimize critical-path resources.** Inline critical CSS. Defer
  non-critical JavaScript. Preload key resources (`<link rel="preload">`).
- **Code splitting.** Load only the JavaScript needed for the current route.
  Use dynamic `import()` for below-the-fold features.
- **Bundle size budget.** Main bundle < 100KB gzipped. Total JavaScript
  < 200KB gzipped. Audit with `webpack-bundle-analyzer`, `source-map-explorer`,
  or `vite-bundle-visualizer`.
- **Image optimization.** Use WebP or AVIF. Serve responsive images with
  `srcset`. Lazy-load below-the-fold images with `loading="lazy"`.
- **Font optimization.** Use `font-display: swap`. Subset fonts to needed
  character ranges. Preload the primary font file.
- **CDN.** Serve all static assets from a CDN with immutable cache headers
  (`Cache-Control: public, max-age=31536000, immutable`).
- **HTTP/2 or HTTP/3.** Multiplexing eliminates the need for domain sharding
  and sprite sheets.

### 12.3 Rendering Performance

- **Avoid layout thrashing.** Batch DOM reads and writes separately. Never
  interleave `getComputedStyle` / `offsetHeight` reads with style writes.
- **Animate with `transform` and `opacity` only.** These properties are
  composited on the GPU. Animating `width`, `height`, `top`, or `left`
  triggers layout recalculation.
- **Use `will-change` sparingly.** Apply only to elements about to animate.
  Remove after animation completes. Excessive use wastes GPU memory.
- **Virtualize long lists.** For lists with > 100 items, use windowed
  rendering (`react-window`, `vue-virtual-scroller`, Angular CDK virtual
  scroll).
- **Debounce expensive handlers.** Scroll, resize, and input handlers that
  trigger computations or renders should be debounced (100–200ms) or
  throttled (16ms for 60fps animation).
- **Use `requestAnimationFrame`** for visual updates triggered by JavaScript.

### 12.4 Framework-Specific Optimization

**React:**
- Memoize expensive computations with `useMemo`.
- Prevent unnecessary re-renders with `React.memo` and stable callback
  references (`useCallback`).
- Avoid creating new objects/arrays in render — use refs or memoization.
- Use Suspense and lazy loading for route-level code splitting.
- Avoid prop drilling through many layers — use context or state management
  selectively.

**Vue:**
- Use `v-once` for static content.
- Use `computed` instead of methods for cached derived state.
- Use `shallowRef` / `shallowReactive` for large objects that don't need
  deep reactivity.
- Lazy-load routes with dynamic `import()`.

**Angular:**
- Use `OnPush` change detection for pure components.
- Avoid function calls in templates — use pipes.
- Use `trackBy` in `*ngFor` to minimize DOM mutations.
- Lazy-load feature modules.

---

## 13. Mobile Performance

- **Startup time.** Minimize cold start: reduce initialization work, defer
  non-critical setup, use lazy loading.
- **Frame rate.** Maintain 60fps (16.6ms per frame). Profile with Xcode
  Instruments (iOS) or Android Profiler.
- **Battery.** Minimize background processing, reduce network requests,
  batch analytics events. Use platform APIs (`WorkManager`, `BGTaskScheduler`)
  for background work.
- **Memory.** Mobile devices have strict memory limits. Monitor with Xcode
  Memory Graph (iOS) or Android Memory Profiler. Release unused resources
  on memory warnings.
- **Network.** Users may be on slow, high-latency cellular connections.
  Minimize request count, compress payloads, implement offline-first
  strategies.
- **App size.** Minimize binary size: strip unused code, compress assets,
  use app thinning (iOS) or App Bundle (Android).

---

## 14. Desktop Application Optimization

- **UI thread responsiveness.** Never block the UI thread with I/O, network
  calls, or heavy computation. Offload to background threads and post results
  back to the UI thread.
- **Rendering.** Use hardware-accelerated rendering (Metal, DirectX, Vulkan,
  OpenGL) where available. Minimize repaints by updating only changed regions.
- **Memory.** Desktop apps run for hours or days. Profile for slow memory
  growth. Monitor for resource handle leaks (file handles, GDI objects,
  sockets).
- **Startup.** Defer loading of non-essential features. Use lazy initialization
  for plugins and modules. Profile startup with cold cache.
- **Electron / web-based desktops.** Apply all frontend optimizations. Reduce
  renderer process count. Use `BrowserWindow` lazy creation. Minimize IPC
  between main and renderer processes.

---

## 15. Concurrency and Parallelism

### 15.1 Multithreading

- **Parallelize only CPU-bound work.** I/O-bound work benefits from async,
  not from threads.
- **Thread pool sizing:** For CPU-bound work: `threads = CPU core count`.
  For mixed workloads: `threads = core count × (1 + wait_time / compute_time)`.
- **Minimize shared state.** Shared mutable state requires synchronization,
  which limits scalability. Prefer message passing, immutable data, or
  thread-local storage.
- **Work partitioning.** Divide work into chunks large enough to amortize
  scheduling overhead. Too-small tasks cause more time in coordination than
  in computation.

### 15.2 Lock Contention

- **Profile lock contention.** Use `perf lock`, `go tool trace`,
  `async-profiler` (lock mode), or JFR to identify contended locks.
- **Reduce critical section duration.** Hold locks only during the minimal
  operation that requires mutual exclusion. Move I/O, computation, and
  allocation outside the lock.
- **Prefer read-write locks** when reads vastly outnumber writes.
- **Prefer lock-free data structures** for high-contention scenarios:
  atomic counters, concurrent hash maps, lock-free queues.
- **Avoid false sharing.** Pad frequently-written shared variables to separate
  cache lines (64 bytes).

### 15.3 Async Optimization

- **Never block the event loop.** CPU-intensive work in async runtimes
  (Node.js, Python asyncio, Tokio, .NET async) blocks all other tasks.
  Offload to a thread pool or worker process.
- **Limit concurrency.** Unbounded concurrent requests overwhelm downstream
  services. Use semaphores, connection pools, or concurrency limiters.
- **Avoid unnecessary awaits.** If two async operations are independent,
  execute them concurrently (`Promise.all`, `asyncio.gather`,
  `Task.WhenAll`, `tokio::join!`).
- **Backpressure.** If a producer generates work faster than a consumer can
  process it, apply backpressure (bounded channels, flow control) rather
  than buffering unboundedly.

---

## 16. AI/ML Optimization

### 16.1 Inference Optimization

- **Quantization.** Reduce model precision from FP32 to FP16, INT8, or INT4.
  Measure accuracy degradation. Use framework-native quantization (TensorRT,
  ONNX Runtime, llama.cpp).
- **Batching.** Process multiple inputs in a single forward pass. Dynamic
  batching for variable-rate workloads.
- **Model pruning.** Remove low-magnitude weights or attention heads with
  minimal accuracy loss.
- **Knowledge distillation.** Train a smaller model to mimic a larger one.
- **Operator fusion.** Use inference engines that fuse adjacent operations
  (conv+bn+relu) to reduce memory traffic and kernel launch overhead.
- **KV cache management.** For autoregressive LLMs, manage key-value cache
  efficiently. Use paged attention (vLLM) to reduce memory fragmentation.

### 16.2 GPU Utilization

- **Maximize GPU occupancy.** Ensure batch sizes are large enough to
  saturate GPU compute units. Small batches underutilize the hardware.
- **Minimize CPU-GPU data transfer.** Transfer data to GPU once, keep it
  there. Pin host memory for async transfers.
- **Use mixed precision.** FP16 compute with FP32 accumulation doubles
  throughput on tensor cores.
- **Profile with GPU tools.** `nsight systems`, `nvprof`, `rocprof`,
  `torch.profiler`, Instruments GPU profiler.
- **Multi-GPU.** Use data parallelism (same model, different data) or tensor
  parallelism (split model across GPUs) depending on model size and batch
  size.

### 16.3 Training Optimization

- **Data loading.** Use multi-process data loaders with prefetching to
  ensure the GPU is never idle waiting for data.
- **Gradient accumulation.** Simulate larger batch sizes without additional
  GPU memory by accumulating gradients across micro-batches.
- **Gradient checkpointing.** Trade compute for memory by recomputing
  activations during backward pass instead of storing them.
- **Compiled models.** Use `torch.compile`, XLA, or TensorRT to optimize
  the computation graph.

---

## 17. Distributed Systems Optimization

- **Reduce inter-service latency.** Co-locate communicating services in the
  same region, availability zone, or rack. Use connection pooling and
  keep-alive for inter-service connections.
- **Minimize serialization overhead.** Use binary serialization (Protocol
  Buffers, FlatBuffers, Cap'n Proto) for internal communication. JSON is
  acceptable for public APIs where human readability matters.
- **Fan-out optimization.** When a request fans out to multiple services,
  parallelize the calls. Set per-call timeouts shorter than the overall
  request timeout.
- **Data locality.** Process data where it lives. Move computation to the
  data, not data to the computation.
- **Partitioning.** Partition data and processing to enable horizontal
  scaling. Choose partition keys that distribute load evenly and minimize
  cross-partition operations.
- **Event-driven architecture.** Decouple producers and consumers via
  message queues or event streams (Kafka, Pulsar, SQS, Pub/Sub). This
  absorbs load spikes and decouples scaling.

---

## 18. Batch Processing & Streaming

### 18.1 Batch Processing

- **Partition work.** Divide large datasets into independent partitions that
  can be processed in parallel.
- **Checkpointing.** Save progress periodically so failures don't require
  restarting from the beginning.
- **Bulk I/O.** Use batch inserts, bulk API calls, and multi-get operations
  instead of individual operations.
- **Pipeline stages.** Overlap I/O with computation: while one batch is
  being processed, the next batch is being loaded.

### 18.2 Stream Processing

- **End-to-end latency.** Minimize buffering between stages. Use micro-batches
  only when throughput requires it.
- **Backpressure.** Every stage must signal capacity limits upstream.
  Unbounded buffers between stages cause memory exhaustion.
- **Exactly-once semantics.** Use idempotent consumers or transactional
  outbox patterns to prevent duplicate processing.
- **Watermarks and windowing.** Handle out-of-order events with appropriate
  watermark strategies and allowed lateness.

---

## 19. Cloud and Container Optimization

### 19.1 Container Optimization

- **Minimize image size.** Use multi-stage builds. Use slim or distroless
  base images. Remove build tools, package caches, and unnecessary files
  from the final image.
- **Layer caching.** Order Dockerfile instructions from least to most
  frequently changing. Copy dependency files before source code.
- **Resource limits.** Set CPU and memory limits on every container. Without
  limits, a single container can starve co-located workloads.
- **Health checks.** Implement startup, liveness, and readiness probes.
  Unhealthy containers should be restarted or removed from load balancing.

### 19.2 Kubernetes Optimization

- **Right-size resource requests.** Use Vertical Pod Autoscaler (VPA)
  recommendations or historical metrics to set requests. Over-provisioning
  wastes cluster resources. Under-provisioning causes evictions and
  throttling.
- **Horizontal Pod Autoscaler (HPA).** Scale based on CPU, memory, or
  custom metrics (queue depth, request rate).
- **Pod disruption budgets.** Ensure sufficient replicas remain available
  during rolling updates and node maintenance.
- **Node affinity and topology.** Schedule latency-sensitive pods close
  together. Use topology-aware routing to prefer same-zone communication.
- **Efficient probes.** Lightweight probe endpoints (return 200 with no
  computation). Probe intervals and thresholds should balance detection
  speed with overhead.

### 19.3 Cloud Cost Optimization

- **Right-size instances.** Match instance type (compute, memory, storage,
  GPU optimized) to the workload profile.
- **Spot / preemptible instances.** Use for fault-tolerant, stateless
  workloads (batch processing, CI, dev/staging).
- **Reserved capacity.** Commit to reserved instances for stable baseline
  workloads.
- **Auto-scaling.** Scale to zero during off-hours for non-production
  environments.
- **Storage tiers.** Archive infrequently accessed data to cold storage.
- **Data transfer.** Minimize cross-region and cross-cloud data transfer.
  Compress data in transit.

---

## 20. Observability for Performance

- **Request-level tracing.** Every request should carry a trace with spans
  for each significant operation (database, cache, external API, computation).
  This reveals where time is spent.
- **Latency percentile dashboards.** Monitor p50, p95, p99, and p99.9.
  Alert on p99 degradation — p50 improvements can mask p99 regressions.
- **Resource saturation metrics.** CPU utilization, memory usage, disk I/O,
  connection pool utilization, thread pool utilization, queue depth.
- **Throughput metrics.** Requests per second, events processed per second,
  bytes transferred per second.
- **Error rate by endpoint.** Correlate error spikes with latency spikes and
  deployment events.
- **Performance regression detection.** Compare current performance against
  historical baselines. Alert when latency or resource usage increases by
  > 10% without a corresponding load increase.

---

## 21. Performance Budgets and Regression Prevention

- **Define budgets in CI.** Fail the build if:
  - Bundle size exceeds the budget.
  - Benchmark results regress beyond the threshold.
  - Core Web Vitals exceed targets in Lighthouse CI.
  - API latency exceeds p99 targets in integration tests.
- **Track trends.** Store benchmark results over time. Visualize trends.
  Investigate gradual degradation, not just sudden spikes.
- **Benchmark critical paths.** The most important user-facing operations
  must have dedicated benchmarks that run on every commit.
- **Annotate intentional regressions.** If a change knowingly increases
  latency (e.g., adding encryption), document the trade-off and update the
  budget.

---

## 22. Energy Efficiency

- **Efficiency benefits everyone.** Lower energy consumption means lower
  cloud bills, longer battery life on mobile devices, and reduced
  environmental impact.
- **Idle efficiently.** Use event-driven architectures that sleep when idle
  instead of polling. Use OS-native sleep APIs instead of busy-wait loops.
- **Batch work.** Coalesce timer events, network requests, and disk writes
  to allow the CPU to enter low-power states between bursts.
- **Reduce unnecessary computation.** Every avoided CPU cycle is energy
  saved. Cache results, skip redundant work, short-circuit early.
- **GPU power management.** Release GPU resources when not in use. Use
  appropriate power modes for the workload intensity.

---

## 23. Language-Specific Optimization

### Go
- **Reduce allocations.** Use `sync.Pool` for frequently allocated objects.
  Pre-allocate slices and maps. Prefer stack allocation (small structs,
  no escaping pointers).
- **Profile:** `go tool pprof` (CPU, memory, goroutine, block, mutex).
- **GC tuning:** `GOGC` environment variable controls GC frequency.
  `GOMEMLIMIT` sets a soft memory limit.
- **Goroutine limits.** Use semaphore patterns to bound goroutine count.
  Unbounded goroutine creation causes scheduler overhead and memory growth.

### Python
- **Use vectorized operations.** NumPy, Pandas, and Polars operate on arrays
  in C, avoiding Python loop overhead.
- **Avoid global interpreter lock (GIL) bottlenecks.** Use multiprocessing
  for CPU-bound work. Use async for I/O-bound work.
- **C extensions.** For CPU-critical code, use Cython, pybind11, or Rust
  extensions via PyO3.
- **Profile:** `py-spy` for sampling, `cProfile` for deterministic,
  `tracemalloc` for memory.

### Java / Kotlin
- **Reduce object allocation.** Use primitives instead of boxed types.
  Avoid autoboxing in hot loops. Use `StringBuilder` for string
  concatenation.
- **JIT warm-up.** The JVM optimizes code paths after repeated execution.
  Warm up critical paths before benchmarking or accepting production traffic.
- **GC selection.** G1GC for general workloads. ZGC or Shenandoah for
  ultra-low-pause requirements. Serial GC for small heaps.
- **Profile:** `async-profiler`, Java Flight Recorder (JFR), VisualVM.

### Rust
- **Release mode.** Always benchmark with `--release`. Debug mode disables
  optimizations.
- **Avoid unnecessary cloning.** Use references and borrowing. Clone only
  when ownership transfer is genuinely needed.
- **Iterators over loops.** Iterator chains are often optimized more
  aggressively than explicit loops.
- **Profile:** `cargo flamegraph`, `perf`, `criterion` for benchmarks,
  `DHAT` for heap profiling.

### JavaScript / TypeScript
- **Minimize bundle size.** Tree-shake unused exports. Use dynamic imports
  for code splitting. Audit with `webpack-bundle-analyzer`.
- **V8 optimization.** Avoid megamorphic property access (objects with
  different shapes at the same access site). Avoid `arguments` object
  in hot functions. Keep functions monomorphic.
- **Profile:** Chrome DevTools Performance tab, Node.js `--prof` flag,
  `clinic.js`.

### C++
- **Compiler optimization flags.** `-O2` or `-O3` for release. `-march=native`
  for architecture-specific optimizations. Link-time optimization (`-flto`).
- **Avoid virtual dispatch in hot paths.** Devirtualize with `final`,
  templates, or static polymorphism (CRTP).
- **Move semantics.** Use `std::move` to transfer ownership without copying.
  Return large objects by value — compilers apply NRVO.
- **Profile:** `perf`, `valgrind`/`callgrind`, `Instruments`,
  `AddressSanitizer`, `Intel VTune`.

### C#
- **Span<T> and Memory<T>.** Use for slicing without allocation.
- **ArrayPool and MemoryPool.** Rent and return buffers instead of
  allocating on every request.
- **ValueTask.** Use instead of `Task` when the result is often synchronous.
- **Profile:** `dotnet-trace`, `dotnet-counters`, `BenchmarkDotNet`,
  `PerfView`.

---

## 24. Performance Anti-Patterns

| Anti-Pattern | Description | Correct Approach |
| ------------ | ----------- | ---------------- |
| **Premature optimization** | Optimizing before profiling. Spending time on code that is not on the hot path. | Profile first. Optimize only measured bottlenecks. |
| **Optimizing the wrong metric** | Improving p50 latency when p99 is the problem. Reducing CPU when the bottleneck is I/O. | Identify which metric is failing the target, then optimize that specific dimension. |
| **Micro-optimizing cold code** | Rewriting a function called once per request to save 1μs. | Focus on code that runs millions of times or blocks the critical path. |
| **Unbounded caching** | Caching without eviction, TTL, or size limits, leading to memory exhaustion. | Set max size, TTL, and eviction policy. Monitor hit rate and memory usage. |
| **N+1 queries** | One query per element instead of a batch query. | Eager loading, JOINs, IN-clause batching. |
| **Synchronous I/O on event loop** | Blocking the async event loop with file reads, DNS lookups, or CPU work. | Offload blocking work to a thread pool. |
| **Serialization in hot path** | JSON serialization/deserialization on every request when binary would suffice. | Use binary serialization for internal APIs. Cache serialized forms. |
| **Unnecessary abstraction layers** | Indirection that adds latency without value (proxy that just forwards, adapter that just delegates). | Remove layers that add overhead without functionality. |
| **Polling instead of events** | Busy-waiting for state changes instead of subscribing to notifications. | Use event-driven, callback, or pub/sub patterns. |
| **Over-logging** | Logging at DEBUG or INFO level in hot paths, serializing large objects into log messages. | Log at appropriate levels. Never serialize large payloads in log messages on the hot path. Use sampling for high-volume diagnostics. |
| **Ignoring tail latency** | Optimizing average latency while p99 degrades. | Monitor and optimize p99 and p99.9. Tail latency affects real users. |
| **Compression everywhere** | Compressing tiny payloads (< 1KB) where the overhead exceeds the savings. | Compress only when payload size exceeds the break-even point (~150 bytes for gzip). |

---

## 25. Optimization Checklist

Before declaring an optimization complete:

- [ ] The bottleneck was identified through profiling, not assumption.
- [ ] A benchmark existed before the optimization to establish the baseline.
- [ ] The optimization targets the measured bottleneck, not a secondary concern.
- [ ] Before/after measurements demonstrate a meaningful improvement (> 5%
      improvement or meeting the performance budget).
- [ ] The full test suite passes with zero correctness regressions.
- [ ] Code readability is preserved or the trade-off is documented.
- [ ] The optimization does not degrade other performance dimensions (e.g.,
      reduced latency at the cost of 10× memory increase must be justified).
- [ ] A benchmark is added to CI to prevent regression.
- [ ] The measurement environment and methodology are documented.
- [ ] Edge cases (empty input, maximum input, concurrent load) are tested.
- [ ] The optimization works across all target platforms and configurations.

---

## 26. Definition of Done

A performance optimization is **Done** when:

1. The performance target is met (or the optimization achieves the maximum
   practical improvement and the remaining gap is documented).
2. Before/after measurements are recorded under controlled, reproducible
   conditions.
3. The improvement is statistically significant (not within measurement
   noise).
4. All functional tests pass with zero regressions.
5. Code readability is preserved or the trade-off is explicitly justified.
6. A regression-preventing benchmark is added to CI.
7. The optimization, its trade-offs, and its measurements are documented.
8. The change is reviewed and approved.
