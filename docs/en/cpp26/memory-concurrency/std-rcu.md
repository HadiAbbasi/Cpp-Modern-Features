<div align="center">

[🇺🇸 English](./std-rcu.md) | [🇮🇷 فارسی](../../../fa/cpp26/memory-concurrency/std-rcu.md)

</div>



# `std::rcu`

Read-Copy-Update (RCU) is a synchronization technique designed for **read-mostly concurrent data structures**. Its central idea is to make readers extremely cheap by allowing them to access existing data without acquiring a conventional mutex or modifying shared synchronization state on every read.

Writers take a different approach: they create a replacement object, publish it atomically, and defer destruction of the old object until all readers that could still be using it have finished.

The key design principle is:

> Readers access stable data; writers replace data; reclamation waits until old readers are gone.

The relevant WG21 proposal is **P2545R4, Read-Copy-Update (RCU)**. I'll distinguish the conceptual RCU model from the C++26 library interface, since understanding the former is essential to using the latter correctly.

##  The RCU model

###  Why RCU exists

Consider a shared configuration object:

```cpp
struct Config {
    std::string hostname;
    int port;
    bool logging_enabled;
};
```

Many threads read this configuration, while an administrator occasionally replaces it.

A conventional solution uses a reader-writer lock:

```cpp
std::shared_mutex mutex;
Config config;

Config get_config() {
    std::shared_lock lock(mutex);
    return config;
}

void update_config(Config next) {
    std::unique_lock lock(mutex);
    config = std::move(next);
}
```

This is correct, but readers still participate in lock synchronization. Even shared locks can involve atomic operations, cache-line contention, and coordination between CPUs.

RCU changes the design.

Instead of modifying the existing object, the updater:

1. Creates a new object.
2. Publishes a pointer to the new object.
3. Retires the old object.
4. Waits until existing readers can no longer access the old object.
5. Reclaims the old object.

![rcu](../image/rcu_design.png)


### The three fundamental concepts

**Read-side critical section**

A reader enters an RCU-protected region before accessing an RCU-managed object.

Within this region, the reader may access the object without acquiring a conventional reader lock.

**Grace period**

A grace period is an interval sufficient to ensure that all readers that could have been using an object before its retirement have finished their protected accesses.

**Deferred reclamation**

An object cannot be destroyed immediately after replacing its pointer. Its memory must remain valid until the relevant grace period has elapsed.

These concepts solve two separate problems:

- Pointer publication: ensuring readers can discover the replacement.
- Memory reclamation: ensuring readers cannot access an object after destruction.

The second problem is particularly important. Atomic pointer replacement alone does not make object destruction safe.

###  The copy-update-publish-retire lifecycle

Suppose a shared pointer initially refers to object A.

## RCU object lifecycle

![rcu-lifecycle](../image/rcu-lifecycle.png)

The crucial observation is that publication and reclamation are independent operations.

A reader that obtained A before publication may continue using A after B becomes the current object.

##  C++26 RCU API

The proposed standard interface from P2545R4 introduces the `<rcu>` header.

Its principal components are:

| Component                   | Purpose                                               |
| --------------------------- | ----------------------------------------------------- |
| `std::rcu_domain`           | Represents a domain of RCU protection                 |
| `std::rcu_obj_base`         | Enables an object to retire itself                    |
| `std::rcu_default_domain()` | Provides the default RCU domain                       |
| `std::rcu_synchronize()`    | Waits for a grace period                              |
| `std::rcu_retire()`         | Schedules deferred reclamation                        |
| `std::rcu_barrier()`        | Waits for previously scheduled reclamation operations |


###  RCU domains

An RCU domain defines a protection region.

A reader enters a domain by locking it:

```cpp
std::scoped_lock lock(std::rcu_default_domain());
```

When the lock object is destroyed, the reader leaves the protection region.

For example:

```cpp
void reader() {
    std::scoped_lock guard(
        std::rcu_default_domain()
    );

    // RCU read-side critical section
}
```

The scope of the lock determines the lifetime of the read-side protection.

This is RAII-based participation: ordinary C++ scope management ensures that the reader eventually exits its critical section.

An important restriction is that the reader must not call operations that wait for or execute deferred RCU evaluations in ways that can conflict with its own active protection.

In particular, avoid calling `rcu_synchronize()`, `rcu_barrier()`, or `rcu_retire()` from within a read-side critical section.

### `std::rcu_obj_base`

The intrusive reclamation approach uses inheritance:

```cpp
#include <rcu>

struct Config : std::rcu_obj_base<Config> {
    std::string hostname;
    int port;

    Config(std::string host, int p)
        : hostname(std::move(host)),
          port(p) {}
};
```

The inheritance gives the object a member function:

```cpp
object->retire();
```

This schedules the object for deferred destruction.

The default deleter is `std::default_delete<T>`, although a custom deleter can be supplied through the template parameter.

Conceptually:

```cpp
struct Config
    : std::rcu_obj_base<Config>
{
    // Configuration data
};
```

The object knows how to participate in its own retirement, but it does not decide when destruction is safe. The RCU domain handles that coordination.

### `std::rcu_synchronize()`

This is the synchronous grace-period operation.

```cpp
std::rcu_synchronize();
```

It blocks until the relevant pre-existing RCU protection regions have ended.

For example:

```cpp
Config* old = current.exchange(next);

std::rcu_synchronize();

delete old;
```

The updater explicitly waits before destroying the old object.

This is useful when the updater needs to know that reclamation is safe before continuing.

The disadvantage is that the updater may experience significant latency if readers take a long time to leave their critical sections.

### `std::rcu_retire()`

The non-intrusive alternative is the free function:

```cpp
std::rcu_retire(old);
```

This schedules the specified object for deferred reclamation without requiring the object to inherit from `rcu_obj_base`.

A custom deleter can also be supplied:

```cpp
std::rcu_retire(old, custom_deleter);
```

The default domain is used unless another domain is provided.

This approach is convenient for existing types that should not be modified to inherit from an RCU base class.

### `std::rcu_barrier()`

The barrier is particularly useful during shutdown:

```cpp
std::rcu_barrier();
```

It blocks until all previously scheduled evaluations on the domain have completed.

It is important to distinguish:

| Operation           | Guarantee                                                        |
| ------------------- | ---------------------------------------------------------------- |
| `rcu_synchronize()` | Waits for the relevant grace period                              |
| `rcu_barrier()`     | Waits for previously scheduled reclamation evaluations to finish |
| `rcu_retire()`      | Schedules deferred reclamation                                   |

A barrier is not simply another name for a grace-period wait. The two operations serve different purposes.

##  Memory ordering and correctness

This is arguably the most important part of implementing RCU correctly.

RCU does not eliminate the C++ memory model. It works alongside atomic operations and happens-before relationships.

There are three distinct correctness requirements.

###  Publication and visibility

Suppose the updater creates an object:

```cpp
Config* next = new Config("example.com", 443);
```

It must publish the pointer so that readers can safely observe the initialized object.

A typical publication operation uses release semantics:

```cpp
current.store(next, std::memory_order_release);
```

Readers use acquire semantics:

```cpp
Config* p = current.load(std::memory_order_acquire);
```

When the acquire load observes the release-published pointer, initialization writes sequenced before publication become visible to the reader.

The relationship is:

**Updater thread**

```cpp
next->port = 443;
current.store(next, std::memory_order_release);
```

Synchronizes-with

**Reader thread**

```
auto* p = current.load(std::memory_order_acquire);
int port = p->port;
```

The release/acquire relationship makes the initialization visible when the load observes the published pointer.

###  Grace-period guarantees

Consider this execution:

| Reader thread      | Updater thread    |
| ------------------ | ----------------- |
| Enter RCU region   |                   |
| Load pointer A     |                   |
| Read A             | Publish pointer B |
| Continue reading A | Retire A          |
| Leave RCU region   |                   |
|                    | Reclaim A         |

The updater cannot reclaim A while the reader is still accessing it.

A grace period provides the required lifetime guarantee.

The essential distinction:

- Atomicity prevents torn or conflicting pointer operations.
- Memory ordering establishes visibility.
- RCU grace periods establish safe reclamation.

None of these properties substitutes for the others.

###  Safe pointer replacement

A practical pattern is:

```cpp
std::atomic<Config*> current{nullptr};
```

The updater performs:

```cpp
Config* old = current.exchange(
    next,
    std::memory_order_acq_rel
);

old->retire();
```

The exchange atomically replaces the published pointer and retrieves the previous pointer.

The release component publishes the new object. The acquire component participates in ordering with earlier modifications to the atomic pointer.

Readers use:

```cpp
std::scoped_lock guard(
    std::rcu_default_domain()
);

Config* p = current.load(
    std::memory_order_acquire
);
```

The pointer is protected for the duration of the RCU region.

The important rule is:

**Never retain an RCU-protected raw pointer beyond the protection region unless another independent lifetime-management mechanism guarantees its validity.**

For example, returning a raw pointer from a function after its local RCU guard has been destroyed is generally incorrect.

##  Practical examples**

###  Immutable configuration snapshots

This is one of the most natural applications of RCU.

The configuration is immutable after publication. An updater creates a complete replacement rather than modifying fields in place.

```cpp

#include <atomic>
#include <mutex>
#include <rcu>
#include <string>
#include <utility>

struct Config : std::rcu_obj_base<Config> {
    std::string hostname;
    int port;
    bool logging_enabled;

    Config(std::string host, int p, bool logging)
        : hostname(std::move(host)),
          port(p),
          logging_enabled(logging) {}
};

std::atomic<Config*> current{
    new Config("localhost", 8080, true)
};

// Reader
Config read_config() {
    std::scoped_lock guard(
        std::rcu_default_domain()
    );

    Config* p = current.load(
        std::memory_order_acquire
    );

    return *p; // Copy while protected
}

// Updater
void update_config(Config* next) {
    Config* old = current.exchange(
        next,
        std::memory_order_acq_rel
    );

    if (old)
        old->retire();
}

```

**Why this works:**

1. The new configuration is fully initialized before publication.
2. The atomic exchange publishes the replacement.
3. Readers that already obtained the old pointer can continue using it.
4. The old object is retired rather than immediately destroyed.
5. Its destruction is deferred until the relevant readers have finished.

The reader returns a value copy, not a pointer that outlives its protection region.

This pattern is especially useful for:

- Application configuration.
- Feature flags.
- Routing policies.
- Authentication and authorization policies.
- Runtime settings that change infrequently.

###  Read-mostly routing tables

Consider a network service with a routing table:

```cpp
struct Route {
    std::string destination;
    int interface_id;
};

struct RoutingTable
    : std::rcu_obj_base<RoutingTable>
{
    std::unordered_map<std::string, Route> routes;
};
```

Thousands of requests may perform route lookups while an administrative thread occasionally replaces the table.

The reader:

```cpp
Route lookup(const std::string& address) {
    std::scoped_lock guard(
        std::rcu_default_domain()
    );

    RoutingTable* table = current_routes.load(
        std::memory_order_acquire
    );

    auto it = table->routes.find(address);

    if (it == table->routes.end())
        throw std::runtime_error("Route not found");

    return it->second;
}
```

The updater constructs a new routing table separately:

```cpp
void replace_routes(RoutingTable* next) {
    RoutingTable* old = current_routes.exchange(
        next,
        std::memory_order_acq_rel
    );

    if (old)
        old->retire();
}
```

Readers do not need to coordinate with each other.

The updater does not need to wait for every lookup to finish before publishing the replacement.

This is particularly valuable when:

- Read operations are extremely frequent.
- Updates are relatively infrequent.
- The data structure is expensive to reconstruct but cheap to read.
- Readers can use immutable snapshots.

###  Synchronous versus asynchronous reclamation

There are two important ways to reclaim retired objects.

**Synchronous reclamation**

```cpp

Config* old = current.exchange(next);

std::rcu_synchronize();

delete old;
  
```

The updater waits for the grace period before continuing.

**Deferred reclamation**

```cpp

Config* old = current.exchange(next);

if (old)
    old->retire();
  
```

The updater schedules reclamation and can normally continue without explicitly waiting for the grace period.

The synchronous approach is useful when the updater needs deterministic control over the point at which the old object can be destroyed.

The deferred approach is generally more attractive for high-throughput read-mostly workloads.

However, deferred reclamation does not necessarily mean that `retire()` is guaranteed to return immediately. The standard permits implementation strategies involving allocation and synchronous grace-period waiting.

##  Correct shutdown and reclamation

Shutdown is a frequently overlooked aspect of RCU.

Consider an application that uses a global configuration pointer:

```cpp
std::atomic<Config*> current;
```

It is not sufficient to simply delete the currently published object.

There might still be readers accessing it, and previously retired objects might still have pending reclamation operations.

A safe shutdown sequence is:

1. Stop accepting new requests.
2. Prevent new RCU readers and updates from starting.
3. Wait for all reader and updater threads to finish.
4. Remove the currently published object.
5. Retire that object.
6. Wait for outstanding reclamation evaluations.

Example:

```cpp
void shutdown() {
    // Application-level coordination must ensure
    // no more readers or updates can start.

    Config* old = current.exchange(
        nullptr,
        std::memory_order_acq_rel
    );

    if (old)
        old->retire();

    // Wait for previously scheduled reclamation.
    std::rcu_barrier();
}
```

The important precondition is that reader threads have stopped and no new reader or updater can access the shared pointer.

The barrier then ensures that previously scheduled reclamation operations have completed.

Also remember that a deleter can schedule additional evaluations. Applications should prevent an unbounded chain of new retirements during shutdown.

##  Design trade-offs**

###  Read-path overhead versus update cost

RCU is optimized for workloads where reads vastly outnumber updates.

| Characteristic      | RCU                                     |
| ------------------- | --------------------------------------- |
| Read operations     | Very inexpensive                        |
| Write operations    | More expensive                          |
| Reader coordination | No conventional reader mutex            |
| Writer coordination | Often requires separate synchronization |
| Memory reclamation  | Deferred                                |
| Reader latency      | Usually low                             |
| Writer latency      | Potentially high                        |

The main performance benefit is avoiding conventional reader-writer lock contention.

However, readers still perform operations to enter and leave their RCU protection regions. RCU is not literally zero-overhead.

###  Memory retention**

An important cost is delayed memory reclamation.

Suppose a reader enters a critical section and remains there for several seconds.

The updater may publish several replacement objects during that time.

Those retired objects may need to remain alive until the relevant grace periods complete.

Consequently:

- Long-running readers can increase memory retention.
- Frequent updates can produce many retired objects.
- Memory consumption can temporarily exceed the size of the currently published data structure.

This is one reason to keep read-side critical sections short.

###  Writer latency

With synchronous reclamation:

```cpp
std::rcu_synchronize();
```

the updater must wait.

With deferred reclamation:

```cpp
old->retire();
```

the updater avoids explicitly waiting, but the retired object remains allocated until reclamation becomes safe.

Thus, RCU does not eliminate the cost of synchronization. It moves much of that cost away from the reader path.

###  RCU versus alternative techniques

| Property               | Mutex / RW lock        | Hazard pointers              | RCU                    | `shared_ptr`               |
| ---------------------- | ---------------------- | ---------------------------- | ---------------------- | -------------------------- |
| Reader synchronization | Lock                   | Publish hazard               | Enter RCU region       | Reference count            |
| Reader overhead        | Lock operations        | Hazard publication           | Usually low            | Reference-count operations |
| Reclamation            | After exclusive access | After no hazards remain      | After grace period     | At last release            |
| Memory retention       | Generally limited      | Depends on reclamation scans | Can be significant     | Depends on ownership       |
| Best suited for        | General shared state   | Dynamic pointer structures   | Read-mostly structures | Shared ownership           |

A useful way to think about the differences:

- **Mutexes:** Readers and writers coordinate through mutual exclusion.
- **Hazard pointers:** Readers explicitly announce which objects they are accessing.
- **RCU:** Readers announce their protected execution periods, and reclamation waits for the relevant readers.
- `shared_ptr`**:** Every ownership acquisition and release updates shared reference-counting state.

RCU is particularly attractive when readers vastly outnumber writers and the shared data can be treated as immutable snapshots.

Hazard pointers are often preferable when individual objects need more flexible reclamation and readers cannot conveniently operate within RCU critical sections.

`shared_ptr` is often preferable when simplicity and general-purpose shared ownership matter more than minimizing reader synchronization overhead.

##  Important correctness pitfalls

Several mistakes can make an otherwise plausible RCU implementation incorrect.

###  Modifying published objects

This is unsafe:

```cpp
Config* p = current.load();
p->port = 9000;
```

RCU protects object lifetime. It does not provide mutual exclusion or make concurrent modifications safe.

Prefer immutable objects and replacement:

```cpp
Config* next = new Config("localhost", 9000, true);
update_config(next);
```

###  Using pointers after leaving the critical section

Incorrect:

```cpp
Config* get_config_ptr() {
    std::scoped_lock guard(
        std::rcu_default_domain()
    );

    return current.load();
}
```

The returned pointer is no longer protected once the local guard is destroyed.

Correct alternatives include:

- Return a copy.
- Perform the entire operation inside the critical section.
- Use another lifetime-management mechanism when a pointer must escape.

###  Assuming RCU means lock-free

RCU is not synonymous with lock-free programming.

In particular:

- An RCU implementation may use internal locks.
- `rcu_retire()` may allocate memory.
- Grace-period synchronization can block.
- User-provided deleters may execute synchronously.
- Writers may still require serialization.

The C++ interface specifies the required semantics, not a universal lock-free implementation strategy.

###  Forgetting writer coordination

Atomic pointer exchange makes replacement atomic, but it does not automatically make a multi-writer update algorithm correct.

For example, if writers derive a new configuration from the currently published configuration, they must coordinate their read-modify-publish sequences to avoid losing updates.

A writer mutex is often a perfectly reasonable choice. RCU is primarily intended to optimize readers, not eliminate all writer synchronization.

##  RCU versus hazard pointers: a deeper distinction

Both RCU and hazard pointers address the problem of safe memory reclamation.

However, their fundamental protection mechanisms differ.

**RCU**

![RCU](../image/RCU.png)

Protects execution regions. Reclamation waits for relevant readers to finish.

**Hazard pointers**

![HazardPointer](../image/hazard_pointers.png)

Protects individual objects. Reclamation checks whether objects remain announced as hazardous.

A practical rule of thumb:

- Use RCU when readers perform many short operations on shared, mostly immutable data.
- Use hazard pointers when readers need to protect individual dynamically changing objects.
- Use shared ownership when the ownership model is more important than minimizing synchronization overhead.

This distinction is also discussed in P2545R4, alongside the companion C++26 hazard-pointer proposal, P2530.

## 9. WG21 P2545R4: what to understand

The paper is particularly useful because it explains both the interface and the rationale behind the design.

WG21 proposal

**P2545R4**

# **Read-Copy Update (RCU)**

Paul E. McKenney and WG21 contributors · 2023

The proposal for incorporating RCU into C++26 as part of the safe reclamation facilities.

&#x20;Read P2545R4

Suggested reading order:

| Paper section         | What to focus on                      |
| --------------------- | ------------------------------------- |
| 1. Introduction       | Motivation and performance trade-offs |
| 1.3 Comparison tables | RCU versus reader-writer locking      |
| 2.2.1 General         | Formal RCU guarantees                 |
| 2.2.2 Header synopsis | Complete API                          |
| 2.2.3 `rcu_obj_base`  | Intrusive reclamation                 |
| 2.2.4 `rcu_domain`    | Protection and synchronization        |
| Examples              | Practical usage patterns              |

One particularly important design decision is that the C++ proposal deliberately keeps the initial API relatively small. It does not attempt to provide every specialized facility found in the Linux kernel's RCU implementation.&#x20;

For actual compiler and standard-library support, check the implementation's `<rcu>` availability and the feature-test macro `__cpp_lib_rcu`; a C++26 language mode alone does not guarantee that the library facility is implemented.

##  Final mental model

The most useful way to remember C++26 RCU is to separate its responsibilities:

| Responsibility             | Mechanism                             |
| -------------------------- | ------------------------------------- |
| Enter protected reading    | `std::scoped_lock` with an RCU domain |
| Publish replacement        | Atomic pointer store or exchange      |
| Ensure visibility          | Release/acquire memory ordering       |
| Wait for old readers       | `std::rcu_synchronize()`              |
| Defer destruction          | `retire()` or `std::rcu_retire()`     |
| Finish pending reclamation | `std::rcu_barrier()`                  |

**The central insight:** RCU does not make readers wait for writers. Instead, it makes writers responsible for preserving the lifetime of old data until readers are finished.

That inversion is what makes RCU such a powerful technique for read-dominated concurrent systems.

## 🤝 Contributors
<div align="center">

| GitHub | LinkedIn | Email | Site | Telegram |
|--------|----------|-------|------|----------|
| [mbr](https://github.com/mbr1376) | [mbr](https://www.linkedin.com/in/mbr1376/) | [mbr](m.roodsarabi76@gmail.com) | | [mbr](@ad1mi2n) |

</div>