<div align="center">

[🇺🇸 English](./coroutine-task-types.md) | [🇮🇷 فارسی](../../fa/cpp26/coroutine-task-types.md)

</div>

---

# **Coroutine Task Types in C++26**

## **Introduction**

The `Coroutines` feature, introduced in C++20, makes it possible to write asynchronous code using a structure similar to ordinary sequential programming. It allows a function's execution to be suspended and later resumed from the same point using the `co_await`, `co_return`, and `co_yield` keywords.

Despite this capability, C++20 did not provide a standard, general-purpose type for representing the result of a Coroutine. Consequently, different libraries developed their own task types, including `cppcoro::task`, Boost.Asio's `awaitable` type, and `folly::coro::Task`.

These differences meant that using Coroutines across different libraries often required dealing with library-specific interfaces and implementation details.

Meanwhile, C++26 introduced a new model for asynchronous programming called `Senders/Receivers`. This model provides a standard interface for composing asynchronous operations, managing Schedulers, propagating errors, and controlling operation cancellation.

In this context, WG21 proposal `P3552R3` introduced the standard `std::execution::task` type, allowing Coroutines to become a natural part of the Senders/Receivers ecosystem.

An important point is that `task` in this design is not merely a wrapper for storing a Coroutine's result; it is itself a `Sender`. Consequently, it can be used with `co_await` inside another Coroutine or incorporated into Sender-based pipelines.

This article examines the architecture of Tasks, their execution behavior, Lifetime management, Exception handling, and Cancellation, as well as their composition with Schedulers and Senders.

## **Task Architecture in C++26**

### **Coroutine vs. Task**

One important aspect of Coroutine design is that C++20 does not provide a built-in type named `Task`.

Coroutines are a language feature, and using them in practice requires an appropriate return type. This return type determines how the Coroutine's result is stored, when execution begins, who owns the Coroutine Frame, and how the result or execution error is delivered to the consumer.

For example, the following function is a Coroutine:

```cpp
#include <coroutine>

struct MyTask {
    struct promise_type {
        MyTask get_return_object() {
            return {};
        }

        std::suspend_never initial_suspend() noexcept {
            return {};
        }

        std::suspend_never final_suspend() noexcept {
            return {};
        }

        void return_void() noexcept {}

        void unhandled_exception() {
            std::terminate();
        }
    };
};

MyTask doWork() {
    co_return;
}
```

In this example, `MyTask` is responsible for providing the protocol required by a Coroutine. This protocol is implemented through the nested `promise_type` class.

However, this implementation is not yet a complete, practical Task for asynchronous programming. For example, capabilities such as delivering results to consumers, composing operations, handling Cancellation, and managing Schedulers must be designed separately.

In C++26, the standard design provides the following type to fulfill this responsibility:

```cpp
std::execution::task<T, Environment>
```

This type is both a Coroutine return type and an implementation of the `Sender` concept.

Consequently, two different programming models are connected through a single type:

- The Coroutine model, which uses `co_await` and `co_return`.
- The Sender/Receiver model, which uses `connect`, `start`, and Completion Signals.

### **Introduction to std::execution::task**

The standard `std::execution::task` type is provided through the `<execution>` header.

Its basic usage looks like this:

```cpp
#include <execution>

namespace ex = std::execution;

ex::task<int> calculate() {
    co_return 42;
}
```

In this example, `calculate` is a Coroutine that produces an `int` result.

Its general template structure is:

```cpp
namespace std::execution {

    template<
        class T = void,
        class Environment = env<>
    >
    class task;

}
```

The two template parameters have different responsibilities:

| Parameter     | Responsibility                                                                               |
| ------------- | -------------------------------------------------------------------------------------------- |
| `T`           | The type of value delivered when the Task completes                                          |
| `Environment` | Customization of Task behavior, including Scheduler, Allocator, Stop Source, and Error Types |

The first parameter specifies the result produced by the Coroutine. If `T` is `void`, the Task does not produce a value.

The second parameter allows parts of the Task's execution behavior to be controlled. By default, `env<>` is used, and many execution policies are determined through this Environment.

**Important:** `task` is not equivalent to `std::future`. A `task` is a Sender whose operations are executed through the Sender/Receiver protocol, whereas `std::future` is a standard mechanism for accessing an operation's result and waiting for its completion.

### **Task vs. Promise Type**

To understand Task architecture, it is important to distinguish between `task` and `promise_type`.

In C++ Coroutines, the compiler identifies the appropriate `promise_type` based on the function's return type and uses it to manage the Coroutine's execution lifecycle.

For example:

```cpp
struct MyTask {
    struct promise_type {
        MyTask get_return_object();

        std::suspend_always initial_suspend() noexcept;

        std::suspend_always final_suspend() noexcept;

        void return_void();

        void unhandled_exception();
    };
};
```

In this structure:

- `get_return_object` creates the object returned to the caller of the Coroutine.
- `initial_suspend` determines what happens after the Coroutine is created.
- `final_suspend` determines the Coroutine's behavior after its body finishes.
- `return_void` handles successful completion without a return value.
- `unhandled_exception` handles exceptions that are not caught inside the Coroutine body.

`std::execution::task` also has a `promise_type`, but its implementation is considerably more sophisticated than that of a simple Return Object.

This Promise must be able to turn the Coroutine into a Sender, manage its execution state, provide the appropriate Environment to child operations, and produce standard Completion Signals.

### **What It Means for a Task to Be a Sender**

The most important architectural characteristic of `std::execution::task` is that a Task is itself a Sender.

In the Sender/Receiver model, a Sender describes an asynchronous operation. A Sender generally does not begin its execution until it has been connected to a Receiver and its Operation State has been started.

The typical Sender execution lifecycle looks like this:

**Sender**

Describes an operation

connect(sender, receiver)

**Operation State**

Execution state and required resources

start(operation_state)

**Operation Execution**

Asynchronous execution

**set_value**

Success

**set_error**

Error

**set_stopped**

Stopped

A Task follows the same lifecycle.

For example:

```cpp
#include <execution>
#include <iostream>

namespace ex = std::execution;

ex::task<int> calculate() {
    std::cout << "Task is running\n";
    co_return 42;
}

int main() {
    auto result = ex::sync_wait(calculate());

    if (result) {
        std::cout << std::get<0>(*result) << '\n';
    }
}
```

In this example, calling `calculate()` does not, by itself, execute the Coroutine body.

First, a Task is created. Then `sync_wait` connects it to a Receiver and starts the operation. Once the Task completes, its result becomes available to `sync_wait`.

Program output:

```plaintext
Task is running
42
```

Note that `sync_wait` is used here to simplify the example. It introduces a synchronous waiting point and should not be used indiscriminately in latency-sensitive paths or asynchronous Event Loops.

## **Lazy and Eager Execution**

### **Lazy Execution in Coroutine Tasks**

One important design decision when implementing a Task is determining when the Coroutine should begin executing.

There are two primary models:

- `Lazy Execution`
- `Eager Execution`

In the Lazy model, the Coroutine body does not execute immediately when its function is called. Instead, the Coroutine Frame is created and a Return Object is returned. Execution of the body is deferred until a consumer starts the operation.

`std::execution::task` follows this model.

For example:

```cpp
ex::task<void> printMessage() {
    std::cout << "Coroutine started\n";
    co_return;
}

int main() {
    auto task = printMessage();

    std::cout << "Task created\n";

    ex::sync_wait(std::move(task));

    std::cout << "Task completed\n";
}
```

Output:

```plaintext
Task created
Coroutine started
Task completed
```

This behavior occurs because calling `printMessage()` only creates the Task. Actual execution begins later, through connection to a Receiver and invocation of `start`.

This design provides several advantages:

- It allows asynchronous pipelines to be constructed without immediately executing their operations.
- Consumers can compose operations with other operations.
- The Scheduler and Environment can be established before execution begins.
- The time at which an operation starts can be controlled.

### **Eager Execution**

In the Eager model, the Coroutine begins executing as soon as its function is called and may continue until its first suspension point or even until completion.

At the language level, this behavior is commonly implemented using `std::suspend_never` in `initial_suspend`.

For example:

```cpp
struct EagerTask {
    struct promise_type {
        EagerTask get_return_object() {
            return {};
        }

        std::suspend_never initial_suspend() noexcept {
            return {};
        }

        std::suspend_never final_suspend() noexcept {
            return {};
        }

        void return_void() noexcept {}

        void unhandled_exception() {
            std::terminate();
        }
    };
};

EagerTask execute() {
    std::cout << "Started immediately\n";
    co_return;
}
```

In this example, the Coroutine body begins executing immediately after `execute()` is called.

However, Eager execution does not mean that the Coroutine must execute completely without suspension. It can still suspend at `co_await` expressions.

### **Lazy vs. Eager Execution**

| Feature                      | Lazy                                 | Eager                              |
| ---------------------------- | ------------------------------------ | ---------------------------------- |
| Start time                   | When the operation is started        | When the Coroutine is called       |
| Execution control            | Greater                              | More limited                       |
| Composition with Senders     | More natural                         | Requires additional considerations |
| Resource allocation          | Can be deferred or performed earlier | Usually occurs when called         |
| Risk of unintended execution | Lower                                | Higher                             |
| Typical use case             | Composable and scheduled operations  | APIs requiring immediate execution |

The choice between these models should depend on the API contract.

For example, if a function is intended to return only a description of a network operation so that it can later be composed with other operations, Lazy Execution is appropriate.

However, if the API contract guarantees that an operation begins immediately after the function is called, Eager execution may be more suitable.

## **Understanding Awaitable and Awaiter**

### **The Awaitable Concept**

In C++20, the language introduced a general protocol for waiting on different objects in Coroutine code.

This does not mean that every object can automatically be used with `co_await`. The object must satisfy the Awaitable requirements.

Generally, an Awaitable must provide access to the following three operations:

- `await_ready`
- `await_suspend`
- `await_resume`

These operations determine whether the Coroutine needs to wait, what happens when it suspends, and what value is obtained after it resumes.

### **The Awaiter Structure**

Consider the following simple Awaiter:

```cpp
#include <coroutine>
#include <iostream>

struct SimpleAwaiter {
    bool await_ready() const noexcept {
        return false;
    }

    void await_suspend(
        std::coroutine_handle<> handle
    ) const noexcept {
        std::cout << "Coroutine suspended\n";

        handle.resume();
    }

    int await_resume() const noexcept {
        return 42;
    }
};
```

In this example:

- `await_ready` returns `false`, indicating that the Coroutine should suspend.
- `await_suspend` is called when suspension occurs.
- `await_resume` is called when the Coroutine resumes and returns the value `42`.

There is an important detail in this example: calling `handle.resume()` directly from inside `await_suspend` is intended only to demonstrate the protocol. It is not an appropriate pattern for implementing real asynchronous operations. In practical implementations, an Event, Scheduler, or external operation is usually responsible for resuming the Coroutine.

### **Awaitable vs. Awaiter**

These concepts are closely related, but they are not identical.

An `Awaitable` is an object that can be used in a `co_await` expression.

An `Awaiter` is an object that implements the actual waiting protocol.

The compiler can obtain an Awaiter through several mechanisms:

- Calling `operator co_await`, if available.
- Using `await_transform` in the Promise Type, when this mechanism applies to the expression.
- Using the object itself if it directly implements the Awaiter protocol.

Therefore, every Awaiter is generally also an Awaitable, but not every Awaitable is necessarily a direct Awaiter.

### **The Role of await_transform in Task**

One important detail in the architecture of `std::execution::task` is the role of `await_transform`.

In the Task design, this mechanism allows the Promise to control the behavior of objects used with `co_await`.

In particular, Task must be able to convert Senders into Awaitables in a way that coordinates their execution with the Task's Environment and Scheduler.

This allows programmers to use Senders inside a Coroutine without manually writing the `connect` and `start` steps at every stage.

For example:

```cpp
ex::task<int> calculate() {
    int value = co_await ex::just(41);

    co_return value + 1;
}
```

In this example, `ex::just(41)` is a Sender.

The `co_await` expression allows the Sender operation to be used as part of the Coroutine's execution flow.

Once the Sender completes, its value becomes available as the result of the `co_await` expression.

This capability is one of the main reasons for designing Task as a bridge between the Coroutine and Sender/Receiver models.

### **Awaiting a Task vs. Awaiting a Sender**

In the new standard model, a Task can await another Task:

```cpp
ex::task<int> getValue() {
    co_return 100;
}

ex::task<int> calculate() {
    int value = co_await getValue();

    co_return value * 2;
}
```

A regular Sender can also be awaited:

```cpp
ex::task<int> calculate() {
    int value = co_await ex::just(100);

    co_return value * 2;
}
```

In both examples, the code is written sequentially, but the underlying operations can be asynchronous.

This capability allows programmers to use the straightforward structure of Coroutines while the underlying operations continue to follow the standard Sender/Receiver model.

## **Lifetime Management and Cancellation**

### **Understanding the Coroutine Frame**

One of the most important parts of Coroutine implementation is the concept of a `Coroutine Frame`.

When a Coroutine is created, the compiler provides storage for maintaining its execution state. This storage generally includes:

- Coroutine parameters that must remain accessible throughout its lifetime.
- Local variables that must survive suspension points.
- The Coroutine's execution state.
- Information associated with the Promise Type.
- Information required to resume the Coroutine.

This structure is commonly dynamically allocated, although the standard does not guarantee that allocation always occurs on the Heap. Under certain conditions, the compiler can eliminate or optimize the allocation.

### **Relationship Between Task and Coroutine Frame**

In the design of `std::execution::task`, the Task owns the Coroutine Handle, and the Coroutine Frame must remain valid until its execution lifecycle has finished.

A simplified representation of this relationship is:

**std::execution::task**

Return Object

Owns coroutine handle

**Coroutine Frame**

Promise Type

Local Variables

Coroutine State

Suspension Information

An important point is that a Handle is not an owner by itself. `std::coroutine_handle` provides a mechanism for accessing and controlling a Coroutine, while memory ownership is determined by the return type and Promise design.

Therefore, simply keeping a Handle somewhere in the program does not guarantee that the Coroutine Frame will remain alive.

### **Coroutine Frame Lifecycle**

The general lifecycle of a Coroutine can be understood through the following stages:

1. **Coroutine Creation**

   When the Coroutine function is called, the required Frame storage is allocated if necessary, and the Promise is constructed.
2. **Return Object Creation**

   The Task object is created through `get_return_object`, establishing its relationship with the Coroutine Frame.
3. **Initial Suspension**

   In the Lazy model, the Coroutine suspends at the Initial Suspend point.
4. **Execution Start**

   The Sender operation is connected to a Receiver and started, initiating Coroutine execution.
5. **Body Execution**

   The Coroutine can execute, suspend, and resume.
6. **Coroutine Completion**

   Success, error, or stopped completion is propagated through the corresponding Completion channel.
7. **Resource Deallocation**

   Once ownership has ended and the Operation State lifecycle is complete, the associated resources and Coroutine Frame are released.

This lifecycle does not mean that every suspension releases the Frame. The Frame must remain valid throughout all valid suspension periods.

### **Important Considerations About Operation State**

In the Sender/Receiver model, an operation becomes an Operation State after `connect` is called.

The Operation State is responsible for maintaining the information required to execute the operation and must remain alive until the operation completes.

For this reason, the following code is not correct as a general design:

```cpp
auto makeOperation() {
    auto sender = ex::just(42);

    auto operation = ex::connect(
        std::move(sender),
        MyReceiver{}
    );

    return operation;
}
```

Depending on the Receiver and Operation State types, returning an Operation State by value through Move may be valid in some designs. However, the essential requirement is that the Operation State must not be destroyed before the operation completes.

In Sender/Receiver APIs, an Operation State is generally a non-copyable object with a defined Lifetime. It should not be treated like an ordinary Future.

### **Exception Handling**

In standard Coroutines, exceptions that are not handled inside the Coroutine body are transferred to the Promise through `unhandled_exception`.

In `std::execution::task`, the default Exception handling path is integrated with the Completion Signal model.

By default, exceptions are propagated through the following Completion Signal:

```cpp
std::exception_ptr
```

Consequently, if a Coroutine encounters an unhandled exception, the Task transfers it through the `set_error` path.

For example:

```cpp
#include <execution>
#include <stdexcept>

namespace ex = std::execution;

ex::task<int> calculate() {
    throw std::runtime_error("Calculation failed");

    co_return 42;
}
```

In this example, the Coroutine completes with an Exception, and the normal result `42` is not delivered.

A Sender consumer can receive the error through its Receiver. Similarly, if another Task consumes it using `co_await`, the received error can appear as an Exception in the Coroutine's execution flow.

An important point is that Exception is not the only possible error mechanism. The Sender/Receiver model also allows other Error Types to be defined through the Environment.

### **Cancellation Management**

In asynchronous programs, successful completion is not always the desired outcome. Sometimes the consumer no longer needs the result, or the operation must be stopped for other reasons.

For example:

- The user cancels an HTTP request.
- The network connection is lost.
- The operation exceeds its allowed execution time.
- An upstream operation is cancelled.
- The application is shutting down.

In the Sender/Receiver model, the stopped completion path is represented by:

```cpp
set_stopped()
```

In the `std::execution::task` design, Cancellation is managed through Stop Tokens and Stop Sources.

Generally, a Task has a Stop Source whose associated Stop Token can be propagated to internal operations. The internal Stop Token is also connected to the stop request received from the Receiver's Environment.

This structure makes it possible to propagate a Cancellation request from a higher-level operation to the Coroutine and its child operations.

However, one important point must be emphasized:

**Cancellation does not necessarily mean that the Coroutine terminates immediately.**

A Stop request is a cooperative mechanism. The operation must support responding to the request.

If a long-running function executes without checking for Cancellation, simply sending a Stop request will not necessarily stop it immediately.

### **Cancellation vs. Destruction**

These concepts must not be confused.

| Concept      | Description                                                                  |
| ------------ | ---------------------------------------------------------------------------- |
| Cancellation | A request to stop an operation                                               |
| Completion   | Reaching one of the operation's completion paths                             |
| Destruction  | Releasing resources and destroying the objects associated with the operation |

A Cancellation request may lead to operation completion through `set_stopped`, but these concepts are not identical.

Similarly, one must not assume that destroying a Return Object while a Coroutine is active allows its Frame to be released regardless of the operation's state.

If the Coroutine can still be resumed by an external operation or Scheduler, prematurely releasing the Frame can cause Undefined Behavior and access to freed memory.

Therefore, Cancellation must be designed with full coordination between the Coroutine, Operation State, Receiver, and Scheduler.

### **Important Considerations About Resources and References**

Since a Coroutine may suspend at different points, keeping References to objects with short Lifetimes can be dangerous.

For example:

```cpp
ex::task<void> process() {
    std::string value = "Hello";

    co_await ex::just();

    std::cout << value << '\n';
}
```

In this example, `value` is stored in the Coroutine Frame and remains valid when the Coroutine resumes.

However, if a Coroutine holds a Reference to a local variable owned by the calling function, and that function returns before the Coroutine completes, a Dangling Reference may occur.

When designing asynchronous APIs, data ownership and resource Lifetimes must be explicitly considered.

## **Composing Tasks with Senders and Receivers**

### **Why Does Combining Tasks and Senders Matter?**

One common challenge in asynchronous programming is the difference between two coding styles.

In the Coroutine style, program logic is written sequentially:

```cpp
auto user = co_await getUser();
auto orders = co_await getOrders(user.id);
auto result = co_await calculateTotal(orders);
```

In the Sender style, operations are connected using Composition algorithms:

```cpp
auto operation =
    getUser()
    | ex::let_value([](auto user) {
        return getOrders(user.id);
    });
```

Both approaches can be suitable for designing asynchronous systems.

The advantage of `std::execution::task` is that it connects these two styles.

### **Using Senders Inside a Task**

For example, suppose a Sender produces a specific value:

```cpp
ex::task<int> calculate() {
    int first = co_await ex::just(10);
    int second = co_await ex::just(20);

    co_return first + second;
}
```

In this example, two independent Senders are used inside a Coroutine.

This approach is suitable for sequential operations, meaning situations where the result of the second operation depends on the result of the first.

### **Composing Independent Operations with when_all**

If two operations do not depend on each other, it is worth considering whether they can execute concurrently.

For this purpose, the `when_all` algorithm can be used.

```cpp
ex::task<int> fetchFirst() {
    co_return 10;
}

ex::task<int> fetchSecond() {
    co_return 20;
}

ex::task<int> calculate() {
    auto [first, second] =
        co_await ex::when_all(
            fetchFirst(),
            fetchSecond()
        );

    co_return first + second;
}
```

In this example, two independent Tasks are composed using `when_all`.

The `when_all` algorithm executes the child operations concurrently within the Sender/Receiver model and makes their results available to the Coroutine after they complete.

However, actual concurrency depends on the Scheduler and the nature of the operations. Simply using `when_all` does not guarantee that the two operations will execute on different Threads.

### **Managing Dependencies Between Operations**

Suppose we have an order-processing system that first retrieves user information, then reads the user's orders, and finally calculates the total cost.

In this situation, the operations have sequential dependencies.

```cpp
ex::task<int> calculateOrderTotal() {
    auto user = co_await getUser();

    auto orders = co_await getOrders(user.id);

    int total = co_await calculateTotal(orders);

    co_return total;
}
```

This approach provides good readability because the code structure closely follows the logical order of operations.

In contrast, implementing the same logic using Sender algorithms typically involves a combination of `let_value` and `then`.

Therefore, choosing between Coroutines and Sender pipelines depends more on the program's logical structure and architectural requirements than on any fundamental difference in asynchronous execution capabilities.

### **Using Tasks in a Pipeline**

One advantage of a Task being a Sender is that it can be directly incorporated into a pipeline.

For example:

```cpp
ex::task<int> calculate() {
    co_return 21;
}

int main() {
    auto operation =
        calculate()
        | ex::then([](int value) {
            return value * 2;
        });

    auto result = ex::sync_wait(std::move(operation));

    if (result) {
        std::cout << std::get<0>(*result) << '\n';
    }
}
```

In this example:

- The `calculate` function produces a Task.
- The `then` algorithm adds a processing stage to the operation.
- `sync_wait` executes the complete operation and waits for it to finish.

This composition demonstrates that Task is not merely a return type specific to Coroutines. It can also work alongside the other components of standard Execution.

### **Error Handling in Task Composition**

In the Sender/Receiver model, errors are represented by an independent Completion Channel.

This capability allows errors to be handled at the pipeline level.

For example:

```cpp
auto operation =
    calculate()
    | ex::upon_error([](std::exception_ptr error) {
        try {
            std::rethrow_exception(error);
        }
        catch (const std::exception& e) {
            std::cerr << e.what() << '\n';
        }

        return -1;
    });
```

In this example, if `calculate` completes with an Exception, the `upon_error` algorithm can receive it and produce a replacement value.

Note that this example assumes the operation's Completion Signatures are compatible with the Exception type used by the Handler.

In professional API design, the exact types of Error Completions must be considered because Senders do not necessarily produce only `std::exception_ptr`.

### **Error vs. Stopped**

The Sender/Receiver model defines three primary completion paths:

| Path          | Meaning                                         |
| ------------- | ----------------------------------------------- |
| `set_value`   | The operation completed successfully            |
| `set_error`   | The operation completed with an error           |
| `set_stopped` | The operation stopped without normal completion |

This distinction is extremely important from a design perspective.

For example, in a networking system:

- Successfully receiving an HTTP response can result in `set_value`.
- A communication failure can result in `set_error`.
- A user cancelling a request can result in `set_stopped`.

Cancellation should not automatically be treated as an Exception because these two paths have different meanings and contracts.

## **Scheduler and Execution Context Management**

### **The Role of a Scheduler in Task**

In asynchronous programming, specifying when an operation executes is not sufficient; we also need to determine which Execution Context or Scheduler will execute it.

For example, an application may have several types of operations:

- I/O operations running on an Event Loop.
- Data processing running on a Thread Pool.
- CPU-intensive operations running on a Parallel Scheduler.
- UI-related operations running on the main Thread.

In the Sender/Receiver model, a Scheduler determines where an operation executes.

In `std::execution::task`, there is also a concept called `task_scheduler`, which is used to maintain the current Task's Scheduler.

The `task_scheduler` type is a Type-Erased Scheduler. This means it can represent different Scheduler types behind a common interface.

This capability allows a Task to manage child operations without depending directly on the type of a specific Concrete Scheduler.

### **starts_on vs. continues_on**

Two important algorithms for managing execution locations are:

- `starts_on`
- `continues_on`

The `starts_on` algorithm specifies that an operation should begin executing on a particular Scheduler.

In contrast, `continues_on` specifies that the continuation of an operation should execute on the requested Scheduler after the preceding stage completes.

For example:

```cpp
auto operation =
    ex::starts_on(
        threadPoolScheduler,
        ex::just(42)
    );
```

In this example, the operation is started through the specified Scheduler.

Another example:

```cpp
auto operation =
    ex::continues_on(
        someOperation,
        threadPoolScheduler
    );
```

In this example, the continuation of the operation is transferred to the requested Scheduler.

These two algorithms should not be confused. Their difference lies in the point at which the Execution Context transition takes place.

### **Understanding Scheduler Affinity**

An important feature of the standard Task design is support for Scheduler Affinity.

Scheduler Affinity means that operations inside a Coroutine should, as far as possible, continue executing on the Scheduler associated with the Task's execution.

This behavior means that programmers do not have to manually specify a Scheduler for every internal operation.

For example:

```cpp
ex::task<void> processRequest() {
    auto request = co_await readRequest();

    auto result = co_await processData(request);

    co_await writeResponse(result);
}
```

In this example, the Task can maintain the appropriate Execution Context throughout the Coroutine's execution.

However, if an awaited Sender completes on another Scheduler, an Execution Context transition may be necessary.

This is particularly important for applications that use multiple Schedulers.

### **Introduction to the affine Algorithm**

In the new Execution design, the `affine` algorithm is provided for managing Scheduler Affinity.

This algorithm attempts to complete an operation on the Scheduler associated with the operation's initiation.

An important difference from `continues_on` is that if an operation already completes on the appropriate Scheduler, an unnecessary transition may be avoided.

For example:

```cpp
auto operation =
    someOperation()
    | ex::affine;
```

Here, `affine` obtains the required Scheduler information from the Receiver's Environment.

Consequently, the Scheduler does not need to be passed separately to the algorithm.

This capability is particularly important for Task because it can simplify coordination between awaited operations and the Coroutine's current Scheduler.

### **The Role of P3941R4 and P4151R1**

Two WG21 proposals are important in the evolution of Scheduler Affinity.

**P3941R4 — Scheduler Affinity**

This proposal refined Scheduler Affinity behavior and improved details related to Execution Context transitions and Cancellation.

One important aspect is that a Stop request should not cause Cancellation-related Cleanup to execute on an inappropriate Execution Context.

**P4151R1 — Rename affine_on**

This proposal renamed the `affine_on` algorithm to `affine`.

The reason for this change was that the new algorithm interface no longer receives a Scheduler as a parameter. Instead, the Scheduler is obtained from the Receiver's Environment.

Therefore, the word `on`, which generally indicates a relationship between two objects, was no longer appropriate.

This is not merely a naming change; it reflects an evolution in the algorithm's interface design.

### **task_scheduler Support for Parallel Bulk Execution**

Another important topic related to standard Schedulers is Parallel Bulk Execution.

The `bulk` algorithm is used to execute an operation over a collection of indices or elements.

For example, suppose we want to execute a function over 1,000 elements.

In parallel execution, the Scheduler can distribute this work across multiple execution units.

However, in its initial design, `task_scheduler` could not always preserve the Parallel Bulk Scheduler capabilities of the original Scheduler.

This issue was addressed in WG21 proposal `P3927R2`.

The proposal allows `task_scheduler` to manage Bulk operations using the Backend capabilities of the underlying Parallel Scheduler.

As a result, Type Erasure should not cause Parallel Execution capabilities to be lost during Bulk operations.

This is important for applications that use Task alongside Parallel algorithms.

## **Memory and Allocator Management in Task**

### **Memory Allocation for the Coroutine Frame**

As discussed earlier, a Coroutine Frame may require Dynamic Memory Allocation to maintain the Coroutine's execution state.

In simple designs, this memory is generally obtained through the Coroutine's memory allocation mechanism.

However, using the Global Heap is not always appropriate in professional systems.

For example:

- Real-Time systems may require predictable memory allocation.
- Embedded systems may have memory limitations.
- High-Performance applications may use Memory Pools.
- Systems with large numbers of Coroutines may need to control Allocation Overhead.

For this reason, Allocator support is important in Task design.

### **Introduction to P3980R1**

WG21 proposal `P3980R1`, titled *Task's Allocator Use*, refined how Task uses Allocators.

In this design, two types of memory allocation must be distinguished:

- Memory allocation for the Coroutine Frame.
- Memory allocation for the Environment of child operations.

These two allocations do not necessarily need to use the same Allocator.

The Coroutine Frame Allocator can be specified when the Coroutine is called.

For example:

```cpp
#include <execution>
#include <memory>
#include <memory_resource>

namespace ex = std::execution;

ex::task<int> calculate(
    std::allocator_arg_t,
    std::pmr::polymorphic_allocator<std::byte> allocator,
    int value
) {
    co_return value * 2;
}

int main() {
    std::pmr::monotonic_buffer_resource resource;

    auto allocator =
        std::pmr::polymorphic_allocator<std::byte>{
            &resource
        };

    auto task = calculate(
        std::allocator_arg,
        allocator,
        21
    );
}
```

In this example, an Allocator is explicitly provided for allocating the Coroutine Frame.

Note that this example only creates the Task; it does not start its operation.

Also, in the final version discussed by P3980R1, placing `allocator_arg` at the beginning of the Coroutine's parameters is emphasized.

### **Difference Between Frame Allocator and Environment Allocator**

One important aspect of P3980R1 is that the Allocator used for the child operation's Environment can be obtained from the Receiver's Environment.

Therefore, two responsibilities are separated:

| Allocator Type        | Source                                           | Purpose                                     |
| --------------------- | ------------------------------------------------ | ------------------------------------------- |
| Frame Allocator       | When the Coroutine is called                     | Allocating the Coroutine Frame              |
| Environment Allocator | From the Receiver's Environment during `connect` | Providing an Allocator for child operations |

This separation provides greater flexibility.

For example, the Coroutine Frame may use a dedicated Memory Pool, while child operations use the Allocator provided by another execution system.

### **Important Considerations About Memory Resources**

When using `std::pmr::polymorphic_allocator`, the Lifetime of the Memory Resource must be coordinated with the Coroutine Frame's Lifetime.

In the previous example, if `resource` is destroyed before the Coroutine Frame is released, deallocating memory through the Allocator can result in Undefined Behavior.

Therefore, the Memory Resource must remain valid until all allocations that depend on it have been released.

This is particularly important when designing systems that manage large numbers of Tasks.

## **Practical Examples and API Design**

### **Designing an Asynchronous Function**

Suppose we are designing a library for retrieving information from a network service.

One of the library's goals should be to provide a simple API that does not require consumers to understand the internal details of the Scheduler or network operations.

For example, the interface could look like this:

```cpp
ex::task<User> getUser(int userId);

ex::task<std::vector<Order>> getOrders(int userId);

ex::task<int> calculateTotal(
    const std::vector<Order>& orders
);
```

In this design, each function returns a Task.

The consumer can compose them sequentially:

```cpp
ex::task<int> getUserTotal(int userId) {
    auto user = co_await getUser(userId);

    auto orders = co_await getOrders(user.id);

    co_return co_await calculateTotal(orders);
}
```

This approach keeps the library's interface simple and understandable.

However, a real implementation must make decisions about data ownership, Error Types, Cancellation, and Scheduler transitions.

### **Designing a Task with Error Handling**

In professional API design, it is useful to specify which types of errors can be produced by an asynchronous function.

For example, a network operation may encounter the following errors:

- Connection Failure
- Timeout
- Authentication Failure
- Invalid Response

In the standard Task design, the default Exception path uses `std::exception_ptr`. However, Error Types can be customized through the Environment.

A custom Environment has the following general structure:

```cpp
struct custom_environment {
    using error_types =
        ex::completion_signatures<
            ex::set_error_t(std::error_code)
        >;
};
```

A Task using this Environment can be declared as follows:

```cpp
ex::task<int, custom_environment> performOperation() {
    co_return 42;
}
```

In this design, the Task's set of Error Completions is determined through the Environment.

This capability is useful for libraries that use Error Codes or custom error types instead of Exceptions.

However, a real implementation must ensure that the error paths produced by the Coroutine and its internal Senders are compatible with the declared Completion Signatures.

### **Using Task in a Multi-Stage API**

Suppose we have an image-processing system consisting of three stages:

- Loading an image.
- Processing the image.
- Saving the result.

Each stage can be designed as an independent Task:

```cpp
ex::task<Image> loadImage(std::string path);

ex::task<Image> processImage(Image image);

ex::task<void> saveImage(
    const Image& image,
    std::string path
);
```

We can then compose these stages in a Coroutine:

```cpp
ex::task<void> runPipeline() {
    auto image = co_await loadImage("input.png");

    auto processed =
        co_await processImage(std::move(image));

    co_await saveImage(
        processed,
        "output.png"
    );
}
```

This design provides an important advantage: each stage has a clearly defined responsibility and can be developed, tested, and reused independently.

If necessary, each stage can also be converted into a Sender Pipeline and composed using standard Execution algorithms.

### **Choosing Between Sequential and Parallel Composition**

When designing a Pipeline, we must consider whether operations depend on one another.

For example, image loading, processing, and saving are sequentially dependent stages.

However, if we want to process two independent images, we can use Parallel Composition.

```cpp
ex::task<void> processImages() {
    auto [first, second] =
        co_await ex::when_all(
            processImage(loadFirstImage()),
            processImage(loadSecondImage())
        );
}
```

This snippet illustrates the general structure of Composition. For practical use, the input and output types of the functions must be compatible, and the loading operations must be started and managed correctly.

In practice, the choice between Sequential and Parallel execution should be based on the Dependency Graph of operations, not merely on the desire to use Parallelism.

## **Comparing Standard Task with Other Libraries**

### **Comparison with std::future**

`std::future` has been available in the standard library since C++11.

It is used to retrieve the result of an operation and wait for its completion.

For example:

```cpp
#include <future>

std::future<int> calculate() {
    return std::async(
        std::launch::async,
        [] {
            return 42;
        }
    );
}
```

In contrast, the C++26 standard Task integrates Coroutine functionality with the Sender/Receiver model.

| Feature               | std::future                                              | std::execution::task                    |
| --------------------- | -------------------------------------------------------- | --------------------------------------- |
| Standardized          | C++11                                                    | C++26                                   |
| Coroutine Return Type | No                                                       | Yes                                     |
| Lazy Execution        | Depends on the Future's source and Launch Policy         | Yes                                     |
| Composition           | Limited, without general standard composition algorithms | Supports Sender Algorithms              |
| Scheduler Integration | Limited                                                  | Integrated with Execution               |
| Cancellation          | No general standard Stop interface                       | Based on Stop Token and Sender/Receiver |
| Completion Model      | Value or Exception                                       | Value, Error, and Stopped               |

An important point is that `std::future` and `std::execution::task` are not complete replacements for one another.

`std::future` remains useful in scenarios that simply require an awaitable result.

However, Task is better suited to building composable asynchronous systems.

### **Comparison with cppcoro::task**

The cppcoro library is a well-known project that provides Coroutine support in C++.

Before Task became standardized in C++26, this library provided facilities for writing asynchronous code.

Its `cppcoro::task<T>` type is conceptually designed to return the result of a Coroutine.

However, it should not be considered exactly equivalent to `std::execution::task<T>`.

The key difference between them lies in their Composition and Integration models:

- `cppcoro::task` uses the library's own design.
- `std::execution::task` is a standard Sender and integrates with the `std::execution` ecosystem.

### **Comparison with Boost.Asio::awaitable**

The Boost.Asio library provides the following type for Coroutines:

```cpp
boost::asio::awaitable<T>
```

This type is designed for asynchronous programming within the Boost.Asio environment.

For example:

```cpp
boost::asio::awaitable<void> process() {
    auto executor =
        co_await boost::asio::this_coro::executor;

    co_return;
}
```

One important characteristic of Boost.Asio is its close integration of Coroutines with its Executor and I/O models.

In contrast, `std::execution::task` is designed around the standard Sender/Receiver model.

Therefore, if a project depends on Boost.Asio's networking facilities, using `awaitable` remains a natural choice.

### **Comparison with folly::coro::Task**

The Folly library also provides its own `folly::coro::Task<T>` type.

This Task is designed for use within Folly's asynchronous ecosystem.

Folly provides capabilities such as Cancellation management, Scheduler integration, and interaction with its other internal facilities.

Consequently, choosing between `folly::coro::Task` and the standard Task should depend on the overall architecture of the system.

### **Overall Comparison**

| Feature                     | std::execution::task | cppcoro::task       | Boost.Asio::awaitable | folly::coro::Task      |
| --------------------------- | -------------------- | ------------------- | --------------------- | ---------------------- |
| External Library Dependency | No                   | Yes                 | Yes                   | Yes                    |
| Standardized                | C++26                | No                  | No                    | No                     |
| Lazy Execution              | Yes                  | Yes                 | Yes                   | Yes                    |
| Coroutine Support           | Yes                  | Yes                 | Yes                   | Yes                    |
| Sender Integration          | Native               | Requires an Adapter | Requires Integration  | Requires Integration   |
| Scheduler Integration       | std::execution       | Library-specific    | Asio Executor         | Folly Executor         |
| Cancellation                | Stop Token           | Depends on API      | Cancellation State    | Cancellation Framework |

**Note:** This table provides a conceptual comparison. The details of Cancellation, Scheduler integration, and Lifetime management may differ between library versions.

## **Related WG21 Proposals**

The five WG21 papers relevant to this topic each cover a different part of the design and evolution of standard Task.

### **P3552R3 — Add a Coroutine Task Type**

[Read the full P3552R3 proposal](https://wg21.link/P3552R3?utm_source=chatgpt.com)

This is the primary proposal related to `std::execution::task`.

Its goal is to introduce a standard type for returning Coroutine results and integrating Coroutines with the Sender/Receiver model.

Its main topics include:

- Defining `std::execution::task<T, Environment>`.
- Introducing a dedicated Promise Type.
- Supporting Lazy Execution.
- Making Task a Sender.
- Supporting Completion Signatures.
- Managing Exceptions and Cancellation.
- Integrating Task with Schedulers and Environments.
- Allowing Senders to be awaited inside Coroutines.

This proposal was adopted for inclusion in C++26 in June 2025.

### **P3980R1 — Task's Allocator Use**

[Read the full P3980R1 proposal](https://wg21.link/P3980R1?utm_source=chatgpt.com)

This proposal addresses improvements to how Task uses Allocators.

Its main changes include:

- Specifying the position of `allocator_arg`.
- Supporting a dedicated Allocator for the Coroutine Frame.
- Separating the Frame Allocator from the Environment Allocator.
- Obtaining the Environment Allocator from the Receiver during `connect`.

These changes are particularly important for systems that require precise memory management.

### **P3927R2 — task_scheduler Support for Parallel Bulk Execution**

[Read the full P3927R2 proposal](https://wg21.link/P3927R2?utm_source=chatgpt.com)

This proposal focuses on improving `task_scheduler`.

The main problem was that Type Erasure in `task_scheduler` could not always preserve the Parallel Bulk Execution capabilities of the original Scheduler.

The proposal enables better utilization of the underlying Parallel Scheduler's Backend capabilities.

As a result, Task can also benefit from Parallel Execution when used alongside Bulk operations.

### **P3941R4 — Scheduler Affinity**

[Read the full P3941R4 proposal](https://wg21.link/P3941R4?utm_source=chatgpt.com)

This proposal refines Scheduler Affinity behavior.

Its important topics include:

- Better coordination between the Scheduler and Environment.
- Avoiding unnecessary Execution Context transitions.
- Refining Cancellation behavior during scheduled operations.
- Ensuring that Cleanup executes on the appropriate Execution Context.

This proposal plays an important role in the evolution of the `affine` algorithm.

### **P4151R1 — Rename affine_on**

[Read the full P4151R1 proposal](https://wg21.link/P4151R1?utm_source=chatgpt.com)

This proposal renames the `affine_on` algorithm to `affine`.

The primary reason for this change is the evolution of the algorithm's interface.

In the new design, the Scheduler is no longer received as a parameter. Instead, it is obtained from the Receiver's Environment.

This naming change reflects the evolution of the Scheduler Affinity design.

## **Limitations and Important Design Considerations**

### **Task Is Not a Universal Solution for Every Asynchronous Requirement**

Despite the introduction of a standard Task in C++26, it should not be assumed that this type is the most appropriate choice for every asynchronous scenario.

For example:

- A networking library may require specialized Executor control.
- A game engine may need custom Frame and memory management.
- A Real-Time system may require specialized Scheduling policies.
- An Embedded system may need strict Allocation limitations.

In these situations, a custom Task type may be a better choice.

Standardizing a Task type does not eliminate the need for other Task types.

### **Coroutine Lifetime Limitations**

One of the most dangerous mistakes in Task design is ignoring the Lifetime of the Coroutine Frame.

This is particularly important when a Coroutine uses resources such as:

- References to local variables.
- Pointers to external objects.
- Network resources.
- Files and operating system Handles.
- Dedicated Memory Resources.

We must ensure that these resources remain valid for as long as the Coroutine needs them.

### **Cancellation Limitations**

A Cancellation request does not necessarily stop an operation immediately.

If an operation inside a Coroutine does not respond to Cancellation, it may continue executing.

Therefore, designing reliable asynchronous systems requires Cooperative Cancellation that is coordinated with internal operations.

### **Scheduler Limitations**

Using Task does not mean that every Task necessarily executes on a separate Thread.

The Scheduler determines how operations are executed and may use a Thread Pool, Event Loop, or another Execution Context.

Furthermore, `sync_wait` can block the calling execution context and should not be used in asynchronous paths without considering the system's architecture.

### **Compiler and Implementation Compatibility**

Standardizing a feature does not mean that every Compiler and Standard Library immediately supports it.

For practical use, the following should be checked:

- Compiler support for C++26.
- Implementation of the `<execution>` header.
- Implementation of `std::execution::task`.
- Support for Sender/Receiver and the required algorithms.
- Implementation status of related refinement proposals.

The following resources can be used to investigate implementation status:

- [cppreference: std::execution::task](https://en.cppreference.com/w/cpp/execution/task?utm_source=chatgpt.com)
- [Track Task implementation in libc++](https://github.com/llvm/llvm-project/issues/148182?utm_source=chatgpt.com)
- [The stdexec project](https://github.com/NVIDIA/stdexec?utm_source=chatgpt.com)

An important point is that `stdexec` is an important reference and experimental implementation of the Sender/Receiver model. However, its details should not automatically be assumed to be identical to the final standardized API.

## **Summary**

The `std::execution::task` facility is one of the important components of the asynchronous programming ecosystem in C++26.

It bridges the gap between Coroutines introduced in C++20 and the Sender/Receiver model.

The most important benefits of this design include:

- Providing a standard Task type for Coroutines.
- Using Lazy Execution to control when operations begin.
- Allowing Senders to be used inside Coroutines through `co_await`.
- Allowing Tasks to participate in Sender pipelines.
- Supporting Value, Error, and Stopped Completion.
- Managing Cancellation through Stop Tokens.
- Integrating with Schedulers and Execution Environments.
- Supporting control over Coroutine Frame memory allocation.
- Enabling both Sequential and Parallel operation composition.

From an architectural perspective, the most important point is that Coroutines and Sender/Receiver are not competing approaches to asynchronous programming.

Coroutines provide a way to express operation logic, while Sender/Receiver provides a general model for describing, composing, and executing asynchronous operations.

`std::execution::task` connects these two models and allows programmers to combine the simplicity of Coroutines with the Composition and Scheduling capabilities of the Sender/Receiver model.

For this reason, understanding standard Task is valuable for developers working on multithreaded systems, game engines, networking infrastructure, parallel processing, and asynchronous libraries.

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>