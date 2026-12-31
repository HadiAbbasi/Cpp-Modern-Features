<div align="center">

[🇺🇸 English](./async-scopes.md) | [🇮🇷 فارسی](../../fa/cpp26/async-scopes.md)

</div>

---

# **Asynchronous Scopes in C++26**

## **Introduction**

One of the major challenges in asynchronous programming is managing the lifetime of operations that execute concurrently.

Suppose a function starts several asynchronous operations and then returns. If those operations are still running, they may attempt to access resources whose lifetimes have already ended.

For example:

- We create a Thread Pool.
- We execute several asynchronous operations on it.
- The operations access local variables belonging to the function.
- The function returns before the operations finish.
- The local variables and potentially the Thread Pool are destroyed.
- The running operations may access memory that has already been released.

This problem can lead to errors such as `Use-After-Free`, Race Conditions, and Undefined Behavior.

C++26 introduces a new facility called **Asynchronous Scopes**, designed to manage the lifetime of asynchronous operations and provide the infrastructure needed for Structured Concurrency.

This facility is provided through standard library functionality and integrates with the Sender/Receiver Execution Model.

Two important WG21 papers related to this facility are:

- [P3149R11 – async_scope: Creating scopes for non-sequential concurrency](https://wg21.link/P3149R11?utm_source=chatgpt.com)
- [P3815R1 – Add scope_association concept to P3149](https://wg21.link/P3815R1?utm_source=chatgpt.com)

P3149R11 was approved for C++26 in June 2025. P3815R1 was also approved in November 2025 to improve the Association management model. Therefore, the final design should be studied with the changes introduced by both papers in mind.

## **Understanding Structured Concurrency**

### **The Problem with Unstructured Concurrency**

To understand why Asynchronous Scopes are necessary, we first need to understand the difference between Structured Concurrency and Unstructured Concurrency.

In the Unstructured Concurrency model, asynchronous operations can execute without having a clearly defined relationship with the Scope of the operation that created them.

For example, consider a function that executes several operations using a Thread Pool:

```cpp
void processItems() {
    ThreadPool pool{8};

    std::vector<int> items{1, 2, 3, 4, 5};

    for (int item : items) {
        startDetached([&pool, item] {
            process(item);
        });
    }
}
```

In this example, the operations are executed as Detached operations.

The problem is that the `processItems` function has no knowledge of when the created operations finish.

When the function returns, the `pool` variable is destroyed, even though some asynchronous operations may still be running.

Even if the operations access local variables through References, those accesses become invalid once the variables' lifetimes have ended.

The exact lifetime management of the Thread Pool itself depends on its implementation, but the main problem remains: the owner of the asynchronous operations does not know when it is safe to release the resources they use.

### **The Structured Concurrency Approach**

In Structured Concurrency, asynchronous operations must belong to a clearly defined Scope.

This Scope is responsible for tracking its associated operations and can wait until all of them have completed.

In simple terms, asynchronous operations should no longer be abandoned without any relationship with the component responsible for managing their lifetime.

Consider the following structure:

```plaintext
Parent Scope
│
├── Task A
│
├── Task B
│
├── Task C
│
└── Task D
```

In this structure, four operations belong to the same Scope.

The Scope knows how many operations are still active and can determine when all of them have finished. At that point, the resources used by those operations no longer need to be protected.

However, this relationship does not necessarily imply a fixed tree of Tasks. In the C++26 design, Association between Senders and Scopes makes it possible to manage a dynamically changing collection of operations.

### **Parent and Child Task Relationships**

In Structured Concurrency, a parent operation can create additional child operations.

For example:

```plaintext
Parent Task
│
├── Child Task A
│   ├── Subtask A1
│   └── Subtask A2
│
├── Child Task B
│
└── Child Task C
```

In this model, the Parent Task must be able to manage the lifetimes of its child operations.

If a Child Task creates another operation, that operation must also participate in the appropriate lifetime management.

Consequently, the completion of a Parent Task must not cause resources to be destroyed while Child Tasks are still using them.

In C++26, Asynchronous Scopes provide mechanisms for establishing these relationships within the Sender/Receiver model.

### **Understanding Scope Completion**

One of the most important properties of Structured Concurrency is ensuring that associated operations finish before their resources are released.

To achieve this, we need to be able to:

- Add new operations to a Scope.
- Prevent new operations from being added during Shutdown.
- Track the number of currently running operations.
- Wait for all operations to complete.
- Request Cancellation when necessary.

These responsibilities form the foundation of Asynchronous Scopes.

## **Introduction to Asynchronous Scopes in C++26**

### **Main Facilities**

P3149R11 introduces the following main facilities into the `std::execution` namespace:

| Facility                | Responsibility                                                     |
| ----------------------- | ------------------------------------------------------------------ |
| `simple_counting_scope` | Tracks and manages the lifetime of operations.                     |
| `counting_scope`        | Manages operation lifetimes and supports Cancellation.             |
| `scope_token`           | Establishes a relationship between an operation and a Scope.       |
| `associate`             | Creates an Association between a Sender and a Scope.               |
| `spawn`                 | Immediately starts an operation within a Scope.                    |
| `spawn_future`          | Immediately starts an operation and provides access to its result. |

P3815R1 also introduces the `scope_association` concept to improve Association management.

These facilities are provided in the `std::execution` namespace and use the following header:

```cpp
#include <execution>
```

An important point is that Asynchronous Scopes are not an independent mechanism for executing Threads. Their responsibility is to manage the relationships and lifetimes of operations executed through Sender/Receiver.

Therefore, fully understanding this facility requires familiarity with concepts such as Sender, Receiver, Scheduler, Environment, and Operation State.

## **Introduction to simple_counting_scope**

### **Understanding simple_counting_scope**

`std::execution::simple_counting_scope` is the simplest Scope type provided by this design.

Its responsibility is to track the number of operations associated with the Scope that have not yet completed.

For example, suppose we have associated five asynchronous operations with a Scope.

```plaintext
simple_counting_scope
│
├── Task A  [Running]
├── Task B  [Running]
├── Task C  [Completed]
├── Task D  [Running]
└── Task E  [Completed]
```

In this situation, three operations are still active.

Whenever one of these operations completes, its Association is released and the Scope's counter is decremented.

When the number of active operations reaches zero, the Scope can complete its `join` operation.

### **The simple_counting_scope Interface**

The main interface of this class looks like this:

```cpp
namespace std::execution {

    class simple_counting_scope {
    public:
        simple_counting_scope() noexcept;

        ~simple_counting_scope();

        token get_token() noexcept;

        void close() noexcept;

        sender auto join() noexcept;
    };

}
```

This code is only a simplified representation of the Interface. The complete definitions of `token` and the relevant standard requirements are specified in the Specification.

### **Understanding get_token()**

The `get_token()` member function returns a Token associated with the Scope.

This Token is used to establish an Association between the Scope and asynchronous operations.

For example:

```cpp
std::execution::simple_counting_scope scope;

auto token = scope.get_token();
```

We can then pass this Token to different operations so that their lifetimes are managed by the Scope.

An important point is that the Token does not own the Scope. It is a Handle that provides access to the Scope's Association mechanism.

Therefore, the Scope itself must remain alive long enough for all dependent operations to finish.

### **Understanding close()**

The `close()` member function prevents new Associations from being created.

```cpp
scope.close();
```

After this function is called, attempts to associate new operations with the Scope will fail.

In other words, the Scope no longer accepts new operations, but operations that were already associated with it can continue executing.

This capability is particularly important when implementing Shutdown.

### **Understanding join()**

The `join()` member function returns a Sender that completes after all operations associated with the Scope have finished.

```cpp
auto completion = scope.join();
```

An important point is that calling `join()` does not, by itself, cause the caller to wait.

The function simply creates a Sender.

To actually perform the waiting operation, the returned Sender must be connected to a Receiver and started.

For example:

```cpp
std::this_thread::sync_wait(scope.join());
```

After the Sender associated with `join()` is started, its completion is deferred until the number of active Associations reaches zero.

If the Scope is still open, it can continue accepting new Associations. This behavior is important for supporting operations that create additional child operations while other operations are running.

For this reason, during Shutdown, we typically call `close()` first and then `join()`.

### **Lifetime Management in the Destructor**

One important aspect of this class is its Destructor behavior.

If a `simple_counting_scope` is destroyed while operations associated with it have not yet completed, the standard requires `std::terminate()` to be called.

Therefore, we must not assume that its Destructor automatically waits for operations to finish.

This class has a synchronous Destructor. Asynchronous completion must be managed using `join()`.

Also, this class is neither Copyable nor Movable.

This restriction helps preserve the validity of References that Tokens maintain to the Scope.

## **Understanding the State Machine in simple_counting_scope**

### **Different Scope States**

During its lifetime, a `simple_counting_scope` can exist in several different states:

| State                | Description                                                                  |
| -------------------- | ---------------------------------------------------------------------------- |
| `unused`             | The Scope has no active Associations and has not yet been used.              |
| `open`               | The Scope is managing operations.                                            |
| `closed`             | The Scope has been closed and no longer accepts new operations.              |
| `open-and-joining`   | A Join operation has started, but the Scope can still accept new operations. |
| `closed-and-joining` | The Scope is closed and waiting for existing operations to finish.           |
| `unused-and-closed`  | The Scope has been closed without having any active operations.              |
| `joined`             | All operations associated with the Scope have completed.                     |

For a better understanding, consider the following simplified lifecycle:

**unused**

Initial Scope construction

First Association

**open**

Accepting new operations

close()

**closed**

No active operations

join() + start

**open-and-joining**

Join is waiting

Closing and counter reaching zero

Completed

**joined**

All operations have completed.

This diagram is a simplified representation of the Scope lifecycle and does not show every possible transition.

### **The Relationship Between State and Counter**

One important aspect of this design is the combination of a State Machine and an active-operation counter.

For example, if a Scope is in the `open-and-joining` state, new operations may still be associated with it.

This behavior is essential for scenarios in which an operation creates additional child operations while it is running.

However, once the Scope is closed, no new Associations are accepted.

Consequently, after the last active operation finishes, the Scope transitions to the `joined` state.

## **Introduction to counting_scope**

### **Differences Between counting_scope and simple_counting_scope**

`std::execution::counting_scope` provides the functionality of `simple_counting_scope` together with Cancellation support.

In other words, in addition to tracking active operations, it allows us to send a stop request to all operations associated with the Scope.

The main interface of this class looks like this:

```cpp
namespace std::execution {

    class counting_scope {
    public:
        counting_scope() noexcept;

        ~counting_scope();

        token get_token() noexcept;

        void close() noexcept;

        void request_stop() noexcept;

        sender auto join() noexcept;
    };

}
```

The main differences between these two classes can be summarized as follows:

| Capability                             | simple_counting_scope | counting_scope |
| -------------------------------------- | --------------------- | -------------- |
| Tracking active operations             | Yes                   | Yes            |
| Preventing new Associations            | Yes                   | Yes            |
| Waiting for operations to finish       | Yes                   | Yes            |
| Group Cancellation request             | No                    | Yes            |
| Receiving Stop Requests from the Scope | No                    | Yes            |

### **Understanding request_stop()**

The `request_stop()` member function sends a stop request to operations associated with the Scope.

```cpp
scope.request_stop();
```

This function uses an internal Stop Source.

Senders that use the Token obtained from this Scope also receive the Scope's Stop Token through their Environment.

As a result, the stop request can be propagated to active operations.

However, an important point must be considered:

**Sending a Stop Request does not mean that an operation will stop immediately.**

Cancellation in the Sender/Receiver model is based on Cooperative Cancellation.

This means that an operation must support receiving and processing the stop request.

If an operation does not respond to the request, it may continue executing.

### **Differences Between close() and request_stop()**

These two functions have different responsibilities and should not be treated as interchangeable.

| Function         | Responsibility                                                                                                                                 |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `close()`        | Prevents new operations from being accepted.                                                                                                   |
| `request_stop()` | Requests the cancellation of existing operations and operations that are already associated or otherwise covered by the existing Associations. |

For example, we may want to stop accepting new operations while allowing currently running operations to finish successfully.

In this situation, we only call `close()`.

However, if we also want to request the cancellation of existing operations, we must call `request_stop()`.

### **Shutdown Sequence**

To stop a Scope and wait for its operations to finish, we can use the following sequence:

```cpp
scope.request_stop();

scope.close();

std::this_thread::sync_wait(scope.join());
```

In this example:

- First, a Cancellation request is sent.
- Then, the Scope is closed.
- Finally, we wait for all associated operations to finish.

This sequence is particularly useful when implementing Shutdown.

However, if operations should finish naturally without Cancellation, we can omit `request_stop()`.

## **Understanding Scope Token**

### **Why Do We Need a Token?**

One of the goals of Asynchronous Scopes is to allow different operations to become associated with a Scope without requiring direct access to the Scope object itself.

For this purpose, the `scope_token` concept is provided.

A Token is a Handle that makes it possible to establish an Association between a Sender and a Scope.

For example:

```cpp
std::execution::counting_scope scope;

auto token = scope.get_token();
```

We can now provide this Token to different parts of the program.

```cpp
auto token = scope.get_token();

startOperationA(token);
startOperationB(token);
startOperationC(token);
```

Each component can associate its own operation with the Scope.

As a result, every part of the program does not need direct access to the Scope object.

### **Main Components of scope_token**

In the P3149R11 design, the `scope_token` concept is based on three main operations:

- `wrap`
- `try_associate`
- `disassociate`

These operations have different responsibilities.

**The wrap operation**

This operation receives a Sender and allows its behavior to be adapted.

For example, `counting_scope` uses this capability to add the Scope's Stop Token to the operation's Environment.

**The try_associate operation**

This operation attempts to create a new Association with the Scope.

It returns `true` if the Association succeeds and `false` if it fails.

**The disassociate operation**

This operation releases the previously created Association and decrements the active-operation counter.

Every successful Association must be released exactly once.

Failing to follow this contract can lead to Undefined Behavior.

### **Understanding scope_association in P3815R1**

P3815R1 introduces an important change to the internal Association model.

In the original P3149R11 design, `try_associate` returns a Boolean value, and the code that creates the Association is responsible for calling `disassociate`.

P3815R1 proposes using an RAII type called `scope_association` instead of a Boolean.

The proposed Concept is defined as follows:

```cpp
template <class Assoc>
concept scope_association =
    movable<Assoc> &&
    default_initializable<Assoc> &&
    requires(Assoc assoc) {
        { static_cast<bool>(assoc) } noexcept;
        { assoc.try_associate() } -> same_as<Assoc>;
    };
```

In this model, the Association is an independent Handle.

If the Handle is valid, it represents an active Association.

When the Handle is destroyed, the corresponding Association is released as well.

As a result, responsibility for managing the `try_associate` and `disassociate` operations is transferred to an RAII object.

This design offers several advantages:

- Reduces the need to maintain additional Boolean variables in Operation States.
- Reduces the number of Copy and Move operations.
- Simplifies Exception handling.
- Reduces the possibility of forgetting to release an Association.
- Simplifies the implementation of custom Sender/Receiver types.

Therefore, when studying the final Specification, we must distinguish between the original P3149R11 design and the changes introduced by P3815R1.

## **Introduction to associate**

### **Understanding associate**

The `std::execution::associate` function is used to create an Association between a Sender and a Scope Token.

Its general usage looks like this:

```cpp
auto associatedSender =
    std::execution::associate(sender, token);
```

This operation does not execute the Sender by itself.

Its responsibility is to create a new Sender whose lifetime is managed by the Scope.

If the Association succeeds, the resulting Sender preserves the behavior of the original Sender while establishing a lifetime relationship with the Scope.

If the Association fails, the resulting Sender completes through `set_stopped()`.

### **Differences Between associate and spawn**

These two operations have different responsibilities.

| Feature                          | associate | spawn |
| -------------------------------- | --------- | ----- |
| Creates an Association           | Yes       | Yes   |
| Immediately starts the operation | No        | Yes   |
| Return value                     | Sender    | void  |
| Supports Composition             | Yes       | No    |
| Manages Lifetime                 | Yes       | Yes   |

For example, suppose we want to associate a Sender with a Scope but delegate its execution to another part of the program.

In this situation, `associate` is a suitable choice.

However, if we want the operation to start immediately and have the Scope manage its lifetime, we use `spawn`.

### **Association Management in Operation State**

One important technical detail of this facility is when the Association is released.

The Association must not be released before the Operation State has been destroyed.

The reason is that the Operation State may still access resources protected by the Scope from within its Destructor.

Therefore, releasing the Association must be the final step in destroying the Operation State.

This prevents Race Conditions between operation completion and resource release.

## **Introduction to spawn**

### **Understanding spawn**

One of the most important facilities provided by Asynchronous Scopes is `std::execution::spawn`.

This operation receives a Sender and attempts to associate it with a Scope.

If the Association succeeds, the Sender is immediately started.

Its general usage looks like this:

```cpp
std::execution::spawn(sender, token);
```

This operation is particularly useful for executing a dynamically changing number of Tasks.

For example, suppose the number of operations that must be executed is not known in advance and is determined at runtime.

In such situations, creating a `when_all` with a fixed number of inputs is not always possible.

With `spawn`, we can dynamically create operations and manage all of them through a single Scope.

### **Using spawn**

Suppose we have several Senders that must execute on a Scheduler.

```cpp
namespace ex = std::execution;

void processItems() {
    ex::static_thread_pool pool{8};

    ex::simple_counting_scope scope;

    auto scheduler = pool.get_scheduler();

    for (int i = 0; i < 100; ++i) {
        auto sender =
            ex::on(scheduler, some_work(i));

        ex::spawn(
            std::move(sender),
            scope.get_token()
        );
    }

    std::this_thread::sync_wait(scope.join());
}
```

This example demonstrates the general usage of `spawn`.

Here:

- We create a Thread Pool.
- We create a Scope to manage the operations.
- We create one hundred asynchronous operations.
- We associate and start each operation.
- Finally, we wait for all operations to finish.

In a real implementation, we must ensure that the Senders used are compatible with the requirements of `spawn`.

### **An Important Limitation of spawn in Error Handling**

One important aspect of the `spawn` design is how it handles Errors.

This operation accepts Senders that:

- Can complete through `set_value()` without arguments.
- Can complete through `set_stopped()` when necessary.
- Cannot complete through `set_error()`.

Why does this restriction exist?

Because `spawn` is an operation with a `void` result and does not return the result of the original Sender to the caller.

If the Sender completes with an Error, there is no defined mechanism for transferring that Error to the caller.

For this reason, the standard design explicitly leaves Error handling to the programmer.

For example, we can handle Errors before passing the Sender to `spawn`:

```cpp
auto sender =
    some_work()
    | ex::let_error([](auto error) {
          log_error(error);
          return ex::just();
      });

ex::spawn(
    std::move(sender),
    scope.get_token()
);
```

In this example, any potential Error is handled before the Sender reaches `spawn`.

As a result, the final Sender can complete successfully without producing an Error.

Another important point is that `spawn` requires dynamic memory allocation for its Operation State.

The Allocator can be obtained from the Environment, and if one is not available, the default Allocator is used.

## **Introduction to spawn_future**

### **Differences Between spawn_future and spawn**

Like `spawn`, `std::execution::spawn_future` associates a Sender with a Scope and immediately starts its execution.

However, the important difference is that `spawn_future` returns another Sender that provides access to the result of the original operation.

```cpp
auto future =
    ex::spawn_future(
        sender,
        scope.get_token()
    );
```

This facility is suitable for scenarios in which we want an operation to start immediately but need its result at a later stage of the program.

The main difference can be summarized as follows:

- `spawn` is suitable for starting operations whose results are not directly needed by the caller.
- `spawn_future` is suitable for starting operations whose results must be retrieved later.

### **Managing the Operation Result**

Suppose the original operation produces a value.

In this situation, `spawn_future` returns a Sender that makes the result available to its Receiver once it is ready.

For example:

```cpp
auto future =
    ex::spawn_future(
        calculate_result(),
        scope.get_token()
    );

auto resultSender =
    std::move(future)
    | ex::then([](int result) {
          return result * 2;
      });
```

In this example, the calculation starts immediately.

We can then use the returned Sender in another Pipeline.

### **Error Handling in spawn_future**

Unlike `spawn`, `spawn_future` does not impose the restriction that the original Sender must not produce an Error.

It can accept Senders that complete through `set_value`, `set_error`, or `set_stopped`.

Therefore, Errors from the original operation are available through the returned Sender.

This creates an important difference in how the two operations are designed.

### **Abandonment in spawn_future**

One important feature of `spawn_future` is the ability to abandon an already-started operation.

Suppose the operation has started, but the consumer no longer needs its result.

If the returned Sender is destroyed, the original operation is considered Abandoned.

In this situation:

- A Stop Request is sent to the operation.
- Any result produced upon completion is discarded.
- After the operation finishes, its associated memory and States are released.
- The Association with the Scope is eventually released as well.

An important point is that Abandonment does not mean the operation stops immediately.

Due to Cooperative Cancellation, the operation may continue executing for some time.

## **Integration with Sender/Receiver**

### **The Relationship Between Asynchronous Scopes and Sender/Receiver**

One important aspect of Asynchronous Scopes is that they are designed as part of the Sender/Receiver Execution Model.

In this model, a Sender describes an asynchronous operation.

A Receiver is responsible for receiving the operation's completion result.

A Scheduler determines the Execution Context or execution environment in which the operation runs.

An Operation State stores the State required to connect and execute a Sender.

In simplified form:

```plaintext
Sender
  │
  │ connect()
  ▼
Operation State
  │
  │ start()
  ▼
Asynchronous Execution
  │
  ├── set_value()
  ├── set_error()
  └── set_stopped()
```

Asynchronous Scopes extend this model by combining it with lifetime management.

This allows operations to execute asynchronously while also being managed by a Scope.

### **Relationship with Scheduler**

The Scope itself is not responsible for selecting a Thread or Scheduler.

This is an important distinction when understanding Asynchronous Scopes.

For example, consider the following code:

```cpp
auto sender =
    ex::on(
        scheduler,
        some_work()
    );

ex::spawn(
    std::move(sender),
    scope.get_token()
);
```

The Scheduler determines where the operation executes.

The Scope, on the other hand, is responsible for managing its lifetime.

Therefore, we must distinguish between the following two responsibilities:

- Execution Scheduling
- Lifetime Management

These responsibilities are independent, but they can be used together.

### **Environment Propagation**

In Sender/Receiver, the Environment is used to propagate execution-related information between different components of an operation.

This information may include:

- Scheduler
- Stop Token
- Allocator
- Other queries related to the Execution Context

Asynchronous Scopes also use this mechanism.

For example, `counting_scope` uses `wrap` to add its internal Stop Token to the operation's Environment.

Additionally, `spawn` and `spawn_future` can obtain an Allocator from the Environment.

As a result, the resources required to execute an operation can be coordinated with its execution environment.

### **Resource Lifetime Management**

Suppose a class owns several shared resources:

```cpp
class Service {
private:
    Database database;
    ThreadPool pool;

    std::execution::counting_scope scope;
};
```

This design can be useful for managing asynchronous operations associated with the class's resources.

However, we must pay attention to Construction and Destruction order.

Class members are Constructed in the order in which they are declared and Destroyed in the reverse order.

In the example above, `scope` is Constructed after `database` and `pool`, and Destroyed before them.

This order can be appropriate for protecting resources, provided that all operations associated with the Scope have been properly Joined before the Scope is destroyed.

However, the Scope's own Destructor is not a replacement for `join()`.

If the Scope is destroyed in an invalid state, the program will terminate.

## **Practical Example: Managing HTTP Requests**

### **The Scenario**

Suppose we have an HTTP Server that continuously receives new requests.

Each request can create a separate asynchronous operation.

```plaintext
HTTP Server
│
├── Request 1
│
├── Request 2
│
├── Request 3
│
├── Request 4
│
└── ...
```

The number of requests is not known in advance.

Therefore, we must be able to create new operations dynamically.

Additionally, when the Server shuts down, we must ensure that all requests currently being processed have either completed or received a stop request.

### **Using counting_scope**

We can use `counting_scope` for this scenario.

```cpp
namespace ex = std::execution;

class HttpServer {
public:
    void start() {
        while (isRunning()) {
            auto request = acceptRequest();

            auto sender =
                handleRequest(std::move(request));

            ex::spawn(
                std::move(sender),
                scope.get_token()
            );
        }
    }

    void shutdown() {
        scope.request_stop();

        scope.close();

        std::this_thread::sync_wait(
            scope.join()
        );
    }

private:
    ex::counting_scope scope;
};
```

This code is a simplified architectural example and assumes that functions such as `acceptRequest`, `handleRequest`, and the Server execution infrastructure have already been implemented.

In this design:

- Each request creates a Sender.
- The Sender is associated with the Scope.
- The operation starts eagerly.
- The Scope tracks the number of active operations.
- During Shutdown, a Cancellation request is sent.
- The Scope is closed.
- The program waits for all associated operations to finish.

However, in a real HTTP Server, we must also manage the Connection acceptance operation separately.

Additionally, we must not Join the same Scope from within an operation that is itself associated with that Scope, as doing so can lead to Deadlock.

## **Practical Example: Executing Operations in Parallel**

### **Executing Multiple Independent Operations**

Suppose a main operation needs to retrieve information from three independent services to generate a report:

- User information
- Order information
- Payment information

We can execute these three operations concurrently.

The logical structure of the program looks like this:

```plaintext
Generate Report
│
├── Fetch Users
│
├── Fetch Orders
│
└── Fetch Payments
```

If we use Sender/Receiver, we can combine these operations using `when_all`.

However, if the number of operations is determined at runtime, using a Scope together with `spawn` provides greater flexibility.

For example:

```cpp
namespace ex = std::execution;

void generateReport(
    ex::counting_scope& scope,
    Scheduler scheduler
) {
    auto users =
        ex::on(scheduler, fetchUsers());

    auto orders =
        ex::on(scheduler, fetchOrders());

    auto payments =
        ex::on(scheduler, fetchPayments());

    ex::spawn(
        std::move(users),
        scope.get_token()
    );

    ex::spawn(
        std::move(orders),
        scope.get_token()
    );

    ex::spawn(
        std::move(payments),
        scope.get_token()
    );
}
```

In this example, the three operations start independently.

The Scope can track the completion of all three operations.

However, because `spawn` does not return the results of the operations to the caller, this approach is suitable when we only need to manage their lifetimes.

If we need to retrieve and combine the results of all three operations, it is better to use `when_all` or suitable Composition mechanisms such as `spawn_future`.

## **Practical Example: Managing Shutdown**

### **The Shutdown Problem in Asynchronous Applications**

One of the most difficult parts of designing Concurrent and Asynchronous applications is managing Shutdown.

Suppose we have an application that executes several asynchronous operations.

When the application is closing, we must:

- Prevent new operations from starting.
- Send stop requests to active operations.
- Wait for the operations to finish.
- Release shared resources.

Without proper lifetime management, the application may encounter Crashes or Race Conditions during Shutdown.

### **Implementing Shutdown with counting_scope**

We can use the following structure:

```cpp
class Application {
public:
    void shutdown() {
        scope.request_stop();

        scope.close();

        std::this_thread::sync_wait(
            scope.join()
        );

        releaseResources();
    }

private:
    std::execution::counting_scope scope;
};
```

In this example, the order of operations is important.

First, a stop request is sent.

Then, the Scope is closed to prevent new operations from being associated with it.

Next, we wait for all existing operations to finish.

Finally, the resources are released.

This structure is one of the primary use cases for Asynchronous Scopes.

## **Error Handling and Failure Propagation**

### **Differences Between Error and Cancellation**

In the Sender/Receiver model, there are three main Completion operations:

| Completion    | Description                            |
| ------------- | -------------------------------------- |
| `set_value`   | The operation completed successfully.  |
| `set_error`   | The operation completed with an Error. |
| `set_stopped` | The operation was stopped.             |

When working with Asynchronous Scopes, we must distinguish between these three states.

For example, sending a Stop Request does not necessarily mean that an Error has occurred.

Similarly, an operation completing through `set_stopped` is different from one completing through `set_value`.

### **Does counting_scope Aggregate Errors?**

One important point is that `counting_scope` is not an Error Aggregator.

Its primary responsibility is managing operation lifetimes and supporting Cancellation requests.

Therefore, we should not expect the Scope to automatically collect all Exceptions or Errors produced by its child operations.

This responsibility belongs to the Sender structure and its Composition mechanisms.

### **Error Handling with spawn**

As discussed earlier, `spawn` does not allow its input Sender to complete through `set_error`.

Therefore, Errors must be handled before the operation is passed to `spawn`.

For example:

```cpp
auto sender =
    performOperation()
    | ex::let_error([](auto error) {
          reportError(error);
          return ex::just();
      });

ex::spawn(
    std::move(sender),
    scope.get_token()
);
```

In this example, the Error is handled before entering the Scope.

### **Error Handling with spawn_future**

In contrast, `spawn_future` can propagate Errors through its returned Sender.

For this reason, we can handle operation Errors in later stages of the Pipeline.

This difference is important when designing large systems.

### **Error Aggregation**

If we want to collect Errors from several independent operations, we must use an appropriate Composition mechanism.

For example, when working with a fixed number of operations, `when_all` can be a suitable tool.

However, if the number of operations is dynamic, we must design an appropriate structure for storing and aggregating their results and Errors.

Consequently, the following responsibilities should remain separate:

- The Scope manages Lifetime.
- Sender Composition manages the combination of operations and Completion Signals.
- Error Handling manages Errors.
- Stop Tokens propagate Cancellation requests.

## **Comparing counting_scope with let_async_scope**

### **Introduction to let_async_scope**

P3149R11 also refers to another facility called `let_async_scope`, discussed in P3296.

These two facilities have related use cases, but their design goals are not identical.

`counting_scope` is suitable for managing operations created in relatively Unstructured Contexts.

In contrast, `let_async_scope` is designed for Structured workflows.

### **Comparing the Two Facilities**

| Feature                    | counting_scope              | let_async_scope          |
| -------------------------- | --------------------------- | ------------------------ |
| Scope management           | Manual                      | Automatic                |
| Dynamic operation creation | Yes                         | Yes                      |
| Join management            | Programmer's responsibility | Managed automatically    |
| Exception Safety           | Requires explicit attention | Managed by the algorithm |
| Primary use case           | Unstructured Contexts       | Structured Contexts      |

### **When Should We Use counting_scope?**

Suppose we have an existing system that uses Callbacks and different APIs to execute asynchronous operations.

In such a situation, we may not be able to convert the entire application to Structured Concurrency immediately.

In this case, `counting_scope` can serve as an entry point for managing asynchronous operations.

### **When Should We Use let_async_scope?**

If the application is designed from the beginning around Sender/Receiver and Structured operations, `let_async_scope` may be a more suitable choice.

It manages the required Scope and ensures that associated operations are Joined before the resulting Sender completes.

This makes lifetime management simpler.

## **Important Design and Usage Considerations**

### **Avoiding Deadlocks**

One possible problem when using `join` is the creation of a Deadlock.

Suppose an operation is associated with a Scope.

If that same operation attempts to Join the Scope, the Scope waits for all associated operations to finish, while the current operation is itself one of those operations.

As a result, the operation can never finish.

Therefore, the Scope should be Joined from outside the collection of operations that are being Joined.

### **Managing Lifetime Order**

The Scope must be destroyed before the resources used by its associated operations are destroyed.

For example:

```cpp
Resource resource;

std::execution::simple_counting_scope scope;

// All operations using resource must be associated with scope.

// Join before leaving this lifetime.
```

This ordering ensures that the Scope is destroyed before the Resource.

However, simply declaring variables in the correct order is not sufficient. We must also ensure that the Scope has actually reached the `joined` state or has no active Associations.

### **Forgetting to Join**

One dangerous mistake is assuming that the Scope's Destructor automatically stops or Joins its operations.

This assumption is incorrect.

If the Scope is destroyed in an invalid state, `std::terminate()` will be called.

Therefore, Join management must be part of the class's lifecycle design.

### **Assuming Immediate Cancellation**

A Cancellation request does not guarantee that operations will stop immediately.

Operations must receive the Stop Token and respond to it.

If an operation enters a long-running computation without checking its Stop Token at any point, it may continue executing for a considerable amount of time.

### **Using spawn for Blocking Operations**

The `spawn` operation is designed to start Asynchronous operations.

Therefore, we should not use Senders whose execution is Blocking without considering the Scheduler being used.

In such situations, we must use an appropriate Scheduler for executing Blocking operations.

For example, transferring the operation to a suitable Scheduler using `on` may be an appropriate choice.

### **Using spawn Incorrectly When a Result Is Needed**

Since `spawn` does not transfer the original Sender's result to the caller, we should use `spawn_future` or appropriate Composition mechanisms when the operation's result is required.

### **Ignoring Exception Safety**

Operations such as `spawn` may encounter Exceptions while preparing the Operation State or allocating memory.

When using `counting_scope` in large classes, we must ensure that function exit paths, Exceptions, and Shutdown are handled correctly.

## **Comparison with Older Approaches**

### **Comparison with std::async**

Before Asynchronous Scopes were introduced, one of the well-known facilities for executing asynchronous operations was `std::async`.

For example:

```cpp
auto future = std::async(
    std::launch::async,
    [] {
        performWork();
    }
);
```

With this approach, we receive a `std::future` that can be used to retrieve the operation's result.

However, `std::async` is not a general-purpose system for managing Scopes and dynamically created operations within the Sender/Receiver model.

In contrast, Asynchronous Scopes provide facilities for managing groups of operations, Associations, and Cancellation.

### **Comparison with Detached Threads**

With Detached Threads, an operation continues executing without a direct relationship with the lifetime of the function that created it.

```cpp
std::thread([] {
    performWork();
}).detach();
```

The main problem with this approach is the difficulty of managing the lifetimes of shared resources.

In contrast, Asynchronous Scopes make it possible to track associated operations and wait for them to finish.

### **Comparison with std::jthread**

`std::jthread`, introduced in C++20, provides Thread management with Stop Request support and automatic Joining.

However, `std::jthread` manages an individual Thread.

Asynchronous Scopes, on the other hand, are designed to manage groups of Sender/Receiver operations.

Therefore, these two facilities are not direct replacements for each other.

| Feature                          | std::thread | std::jthread | Asynchronous Scopes           |
| -------------------------------- | ----------- | ------------ | ----------------------------- |
| Thread management                | Yes         | Yes          | Not directly                  |
| Lifetime management              | Manual      | Through Join | Through Scope and Association |
| Cancellation                     | Manual      | Stop Token   | Stop Token in counting_scope  |
| Dynamic operation management     | Manual      | Manual       | Yes                           |
| Integration with Sender/Receiver | No          | No           | Yes                           |

## **Limitations and Implementation Considerations**

### **Dependency on Sender/Receiver**

Asynchronous Scopes depend on the Sender/Receiver model.

Therefore, using them effectively requires familiarity with concepts such as Sender, Receiver, Scheduler, Environment, and Operation State.

### **No Automatic Support for Ordinary Coroutines**

We should not assume that every Coroutine written using `co_await` automatically becomes managed by an Asynchronous Scope.

These facilities are designed around Sender/Receiver.

To use them in Coroutine-based architectures, appropriate compatibility mechanisms and Adapters must be available.

### **No Guarantee of Immediate Cancellation**

As discussed earlier, Cancellation is a request.

Operations must support responding to stop requests.

### **No Automatic Error Aggregation**

The Scope is not responsible for collecting Errors from child operations.

Error handling requires appropriate Composition and Error Handling mechanisms.

### **No Automatic Thread Safety for Application Resources**

If multiple operations access a shared Resource, an Asynchronous Scope only protects that Resource's lifetime.

It does not, by itself, prevent Race Conditions between operations.

We still need synchronization mechanisms such as Mutexes, Atomics, and other Synchronization techniques to protect shared data.

### **Compiler and Library Support Status**

The inclusion of a facility in the standard does not mean that every Compiler and Standard Library immediately supports it.

When using new C++26 facilities, we must check the implementation status of the Standard Library and Compiler being used.

In particular, for Asynchronous Scopes, we must also consider support for `<execution>` and Sender/Receiver.

## **Summary**

Asynchronous Scopes are an important C++26 facility for developing Concurrent and Asynchronous applications.

Their primary goal is to provide a mechanism for managing the lifetimes of dynamically created asynchronous operations.

Before this facility, one of the major challenges in asynchronous C++ programming was managing operations that continued executing after the function that created them had returned.

This problem is particularly important in large applications, Servers, and systems that execute a large number of concurrent operations.

Using Asynchronous Scopes, we can:

- Associate asynchronous operations with clearly defined Scopes.
- Track the number of active operations.
- Prevent new operations from being created after Shutdown.
- Wait for all associated operations to finish.
- Propagate Cancellation requests to active operations.
- Manage dynamically created operations within a Sender/Receiver architecture.
- Prevent shared resources from being released prematurely.

In this design, `simple_counting_scope` and `counting_scope` are the two main classes for Scope management.

The first is used for lifetime management and waiting for operations to finish.

The second provides these capabilities together with Stop Request support.

Additionally, `associate`, `spawn`, and `spawn_future` provide different ways to associate Senders with a Scope.

Finally, it is important to understand that Asynchronous Scopes are not, by themselves, a complete system for managing every aspect of Concurrency. Instead, they provide infrastructure for properly managing operation lifetimes alongside Sender/Receiver, Scheduler, Stop Token, and other Standard Library facilities.

## **References and Standardization Papers**

For a more detailed study of the design and Specification, the following resources are recommended:

- **P3149R11 – async_scope: Creating scopes for non-sequential concurrency**

  The primary paper introducing Asynchronous Scopes for C++26.

  [Read the paper](https://wg21.link/P3149R11?utm_source=chatgpt.com)
- **P3815R1 – Add scope_association concept to P3149**

  The paper introducing improvements to the Association model and the `scope_association` concept.

  [Read the paper](https://wg21.link/P3815R1?utm_source=chatgpt.com)
- **P2300 – std::execution**

  The foundational paper describing the Sender/Receiver Execution Model on which Asynchronous Scopes are based.

  [Read the P2300 papers](https://wg21.link/P2300?utm_source=chatgpt.com)
- **P3296 – let_async_scope**

  The paper related to Scope management in Structured workflows.

  [Read the paper](https://wg21.link/P3296?utm_source=chatgpt.com)
- **C++ Working Draft**

  For examining the Standard Library Specification and the latest details.

  [View the Working Draft](https://eel.is/c++draft/?utm_source=chatgpt.com)

Technical basis: P3149R11 and the changes accepted through P3815R1. The examples are intended to illustrate the architecture and API usage. Actual compilation requires checking whether the Standard Library implementation being used supports these facilities.

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>