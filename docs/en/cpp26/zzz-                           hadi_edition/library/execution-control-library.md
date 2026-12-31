<div align="center">

[🇺🇸 English](./execution-control-library.md) | [🇮🇷 فارسی](../../fa/cpp26/execution-control-library.md)

</div>

---

# **The C++26 Execution Control Library**

## **Introduction**

The **Execution Control Library** is one of the most important additions to the C++26 standard library. It introduces a general-purpose, composable, and execution-resource-independent framework for managing Asynchronous and Concurrent operations.

The library is built around the **Sender/Receiver** programming model and aims to address problems commonly encountered when designing asynchronous systems using `std::future`, callbacks, and directly managed threads.

Asynchronous programming typically involves several fundamental challenges:

- Defining an asynchronous operation without executing it immediately.
- Composing multiple asynchronous operations and establishing dependencies between them.
- Executing operations on different execution resources, such as thread pools, dedicated threads, or parallel computing resources.
- Propagating values, errors, and cancellation requests between different stages.
- Managing operation lifetimes and preventing problems such as dangling references and data races.
- Changing execution contexts without directly depending on the implementation details of threads.

The new library attempts to solve these problems through a unified set of abstractions, concepts, customization points, and algorithms.

An important distinction is that this library does not mandate a general-purpose thread pool for every standard library implementation. Instead, it defines a common model and contract for interacting with execution resources. Providing schedulers and different execution resources still depends on the facilities available in the standard library implementation being used.

## **Standardization Status and Design History**

The primary foundation of this library is the **P2300 –&#x20;**`std::execution` proposal, which evolved through several revisions on its way toward standardization in C++26.

This proposal was introduced to standardize a general model for Asynchronous Execution that could support both simple operations and complex Task Graphs without depending on a particular type of scheduler.

One important point about this standardization process is that not every capability discussed during the design process necessarily entered the final standard in its original form. Some capabilities changed, some moved into separate proposals, and others were introduced in later stages.

The following proposals are relevant to this subject:

| Proposal | General topic                                          |
| -------- | ------------------------------------------------------ |
| P2300R10 | Core Sender/Receiver and Execution Control design      |
| P3325R5  | Execution-related extensions and refinements           |
| P3388R3  | Execution-related design improvements                  |
| P3396R1  | Design corrections and refinements                     |
| P3433R1  | Execution-related extensions                           |
| P3481R5  | Additional refinements and capabilities                |
| P3570R2  | Further library extensions                             |
| P3682R0  | An execution-related extension proposal                |
| P3887R1  | A more recent proposal in the evolution of the library |

To determine the exact status of each proposal, its revision and adoption status in WG21 must be checked. The presence of a proposal in the list of related documents does not mean that all its contents were accepted into the final standard.

The primary design document is [P2300R10 – `std::execution`](https://wg21.link/P2300R10?utm_source=chatgpt.com).

## **Overall Architecture of the Execution Control Library**

### **What Is the Sender/Receiver Model?**

To understand the new architecture, we first need to become familiar with its three fundamental concepts:

- **Sender:** A description of an asynchronous operation that specifies what work should be performed and what results it may produce.
- **Receiver:** The destination that receives the operation's result. A Receiver defines what happens when an operation completes successfully, encounters an error, or is stopped.
- **Operation State:** An object that stores the state and information required to execute an operation.

The relationship between these three concepts can be illustrated as follows:

<div align="center">
  <img src="../../../../assets/cpp26-execution-control-library-01.jpg" alt="Image" />
</div>

In this architecture, a Sender is not independently responsible for executing an operation. Its responsibility is to describe the work and provide a way to connect that work to a Receiver.

Similarly, a Receiver is not necessarily an ordinary callback. It is an abstraction with a defined contract that can also provide the execution environment required by a Sender.

### **The Sender Concept**

A Sender can be viewed as a description of an asynchronous operation.

For example, suppose we want to define a simple operation that produces the value 42:

```cpp
#include <execution>

namespace ex = std::execution;

int main() {
    auto sender = ex::just(42);
}
```

In this example, `just` creates a Sender that, when executed, sends the value 42 through its success completion channel.

The important point is that constructing a Sender does not mean that the operation has been executed.

```cpp
auto sender = ex::just(42);
```

At this stage, we have only created a description of an operation.

This allows us to define and compose different operations first and execute them at an appropriate time later.

Senders can provide information such as:

- The set of possible Completion Signatures.
- The Scheduler associated with the operation.
- Execution Environment properties.
- Information required by algorithms to determine how operations can be composed.

### **The Receiver Concept**

A Receiver is the destination to which a Sender delivers its results.

In this model, there are three primary completion channels:

| Channel | Completion function | Meaning                                                                                 |
| ------- | ------------------- | --------------------------------------------------------------------------------------- |
| Success | `set_value`         | The operation completed successfully.                                                   |
| Error   | `set_error`         | The operation completed with an error.                                                  |
| Stopped | `set_stopped`       | The operation was stopped without completing successfully or through an ordinary error. |

This distinction is important because cancellation does not necessarily represent an error.

For example, if a user cancels a file download, this event is not necessarily an error. The operation may complete through the `set_stopped` channel.

In addition to receiving results, a Receiver provides an Execution Environment that operations can access. This environment may expose information such as a Stop Token, Scheduler, or Allocator.

### **The Operation State Concept**

After a Sender and Receiver are connected, an Operation State is created.

This object stores the information required to execute the operation, such as:

- The operation's internal state.
- Information needed to continue execution.
- The Receiver connected to the operation.
- The state of child operations in an asynchronous chain.
- Resources and information required for completion.

The connection and execution process looks like this:

```cpp
#include <execution>
#include <iostream>

namespace ex = std::execution;

int main() {
    auto sender = ex::just(42)
        | ex::then([](int value) {
            return value * 2;
        });

    auto operation = ex::connect(
        std::move(sender),
        /* receiver */
    );

    ex::start(operation);
}
```

This code illustrates the conceptual connection structure. It is not a complete compilable program because the Receiver has not been supplied.

An important property of Operation State is that it must remain alive until the operation completes.

Furthermore, its address must remain stable after the operation has started. Moving or destroying it while execution is in progress can result in invalid behavior.

### **The Scheduler and Execution Resource Concepts**

One of the library's primary goals is to separate the logic of performing work from the location where that work executes.

In this architecture, two different concepts are involved.

**Execution Resource**

An Execution Resource is a resource that manages Execution Agents.

Examples include:

- A specific thread.
- A thread pool.
- An event loop.
- A GPU-based computing resource.
- A dedicated execution context.

**Scheduler**

A Scheduler is a lightweight handle used to schedule operations on an Execution Resource.

It specifies which execution resource should be used without requiring the operation's underlying logic to know the implementation details of that resource.

For example, a computational operation can execute on a thread pool or another scheduler without changing its core logic.

This separation allows us to make a Task Graph independent of the underlying execution infrastructure.

### **The Difference Between a Sender and a Scheduler**

These two concepts should not be confused.

| Property                          | Sender                 | Scheduler                                      |
| --------------------------------- | ---------------------- | ---------------------------------------------- |
| Primary responsibility            | Describes an operation | Determines where an operation executes         |
| Main output                       | Completion Signatures  | A Sender produced by scheduling                |
| Dependency on execution resources | May depend on them     | Directly associated with an Execution Resource |
| Role in a Task Graph              | Represents work        | Determines where parts of the work execute     |

To obtain a Sender from a Scheduler, we use `schedule`:

```cpp
auto sender = ex::schedule(scheduler);
```

This Sender completes when the scheduling operation associated with that Scheduler has been performed.

## **Connecting and Executing Operations**

### **Understanding connect**

The `connect` function connects a Sender and a Receiver and returns the resulting Operation State.

Its general structure is:

```cpp
auto operation = ex::connect(
    sender,
    receiver
);
```

At this stage, the operation has not started yet.

This separation allows the implementation to prepare all the information required for execution before starting the operation.

The type of Operation State can depend on the connected Sender and Receiver and is generally a specific type known at compile time.

### **Understanding start**

The `start` function begins execution of the connected operation:

```cpp
ex::start(operation);
```

After this point, the operation can execute asynchronously and eventually send one of the Completion Signals to the Receiver.

An important distinction is that `start` establishes a defined starting point for the operation. It does not guarantee that the operation will execute on a newly created thread.

The Scheduler may execute it on the current thread, enqueue it in a thread pool, or use another execution resource.

### **Understanding get_env**

The `get_env` function retrieves the execution environment associated with an object.

```cpp
auto environment = ex::get_env(receiver);
```

In this model, a Receiver provides an environment from which a Sender can obtain the information it needs through standard queries.

For example, an operation may need to retrieve the Stop Token associated with a Receiver so that it can respond to cancellation requests.

The important point is that `get_env` does not return a general-purpose object containing every possible piece of execution information. Instead, it returns a queryable object that supports specific queries.

### **The Difference Between Creating, Connecting, and Starting an Operation**

These three stages are among the most important concepts in the library's design:

| Stage      | Operation       | Result                         |
| ---------- | --------------- | ------------------------------ |
| Definition | Create a Sender | Description of the work        |
| Connection | `connect`       | Creation of an Operation State |
| Execution  | `start`         | Beginning of execution         |

This design provides more precise control over when operations begin and how they are composed.

## **Understanding Completion Signatures**

### **Definition of a Completion Signature**

Every Sender must specify the channels through which it can complete and the types of information it can deliver.

This information is expressed through Completion Signatures.

For example, suppose a Sender can produce one of the following outcomes:

```cpp
set_value(int)
set_error(std::exception_ptr)
set_stopped()
```

This means that:

- On success, an `int` is delivered.
- On error, a `std::exception_ptr` is delivered.
- On cancellation, no value is delivered.

In practice, Completion Signatures describe the possible completion types of an asynchronous operation.

### **The Three Operation Completion Channels**

<div align="center">
  <img src="../../../../assets/cpp26-execution-control-library-02.jpg" alt="Image" />
</div>

### **The Success Channel: set_value**

When an operation completes successfully, the Sender uses `set_value` to deliver its result to the Receiver.

This channel can contain one or more values.

For example:

```cpp
set_value(int, std::string)
```

This means that the operation can deliver an integer and a string as its result.

### **The Error Channel: set_error**

When an error occurs, the Sender uses `set_error`.

The error type can vary depending on the Sender's design.

For example:

```cpp
set_error(std::exception_ptr)
```

Or:

```cpp
set_error(std::error_code)
```

This allows us to transfer error information using an appropriate type without forcing every operation to use the same error representation.

### **The Stopped Channel: set_stopped**

When an operation is stopped because of a cancellation request or a similar condition, it can use `set_stopped`.

This channel is semantically different from the error channel.

For example, if a download operation is stopped at the user's request, it should not necessarily be treated as a network error.

### **Understanding completion_signatures**

Completion Signatures are described using structures related to `completion_signatures`.

```cpp
using signatures = ex::completion_signatures<
    ex::set_value_t(int),
    ex::set_error_t(std::exception_ptr),
    ex::set_stopped_t()
>;
```

This type information is used at compile time to check compatibility between Senders and Receivers.

Facilities such as `completion_signatures_of_t` also allow the Completion Signatures of a Sender to be extracted.

### **Completion Signatures vs. Return Types**

In ordinary functions, the Return Type generally specifies the type of the successful result.

However, knowing only the success result type is insufficient for an asynchronous operation.

We also need to know:

- What types of values can be delivered?
- What errors can occur?
- Can the operation be stopped?
- Does the output type depend on the Execution Environment?

For this reason, Completion Signatures provide richer information than an ordinary Return Type.

## **Lazy and Eager Execution**

### **Understanding Lazy Execution**

One of the important characteristics of Sender design is Lazy Execution.

In this model, constructing a Sender or composing it with Adaptors does not start the operation.

For example:

```cpp
auto sender = ex::just(10)
    | ex::then([](int value) {
        return value * 2;
    });
```

At this stage, we have only defined a chain of operations.

The chain does not execute normally until the Sender is connected to a Receiver and the resulting Operation State is started.

This characteristic provides several important advantages:

- The entire chain can be optimized before execution.
- Unintended operation startup can be avoided.
- The Execution Environment can be established before execution.
- Cancellation can be managed more effectively.
- The need to allocate memory and create independent tasks for every stage can be reduced.

### **Understanding Eager Execution**

In the Eager model, an operation generally starts immediately after its creation or after the corresponding API is called.

For example, in some callback-based or future-based APIs, submitting a request to a service can start the operation immediately.

This behavior is useful in certain situations, but it can make controlling the execution start time and composing operations more difficult.

### **Are All Senders Lazy?**

In the standard design, ordinary Sender Factories and Sender Adaptors are designed around Lazy Execution.

However, it is important to distinguish between constructing a Sender and executing an internal operation. A Sender may represent an operation involving an external resource that is already active. Lazy Sender construction does not necessarily mean that every external component is also lazy.

A Sender can also serve as an abstraction for connecting to an operation that has already started in another system.

## **Sender Factories and Sender Adaptors**

### **Introducing Sender Factories**

A Sender Factory creates a new Sender and generally serves as the starting point of an asynchronous Task Graph.

Some important factories include:

| Factory        | Purpose                                          |
| -------------- | ------------------------------------------------ |
| `just`         | Produces one or more values                      |
| `just_error`   | Produces an error result                         |
| `just_stopped` | Produces a stopped result                        |
| `schedule`     | Creates a scheduling operation on a Scheduler    |
| `read_env`     | Reads information from the Execution Environment |

For example:

```cpp
auto sender = ex::just(10, 20, 30);
```

This Sender delivers three values through the success channel.

### **Introducing Sender Adaptors**

A Sender Adaptor receives one or more Senders and creates a new Sender that modifies their behavior or combines them.

For example, `then` allows a function to execute after the preceding Sender completes successfully.

```cpp
auto sender = ex::just(10)
    | ex::then([](int value) {
        return value * 3;
    });
```

The result is a new Sender that produces the value 30.

### **Using the Pipe Operator**

Most Sender Adaptors support Pipe Syntax.

```cpp
auto sender = ex::just(10)
    | ex::then([](int value) {
        return value + 5;
    })
    | ex::then([](int value) {
        return value * 2;
    });
```

This chain is logically equivalent to executing two consecutive processing stages:

- First, 5 is added to the value 10.
- Then, the result is multiplied by 2.

The final result is therefore 30.

The advantage of this approach is improved readability and the ability to build larger Task Graphs without deeply nested callbacks.

### **Composing Adaptors**

Adaptor Closures can be created independently and reused.

```cpp
auto transform = ex::then([](int value) {
    return value * 2;
});

auto validate = ex::then([](int value) {
    return value > 10;
});

auto pipeline = transform | validate;

auto sender = ex::just(8) | pipeline;
```

In this example, two processing stages are composed into a reusable Pipeline.

Note that this example only demonstrates the logical composition of Adaptors. The final result type is `bool`.

## **Processing Operations with then and Handling Results**

### **Introducing then**

One of the most frequently used Adaptors in the library is `then`.

This Adaptor executes a specified function when the input Sender completes through the success channel.

```cpp
auto sender = ex::just(21)
    | ex::then([](int value) {
        return value * 2;
    });
```

In this example, the value 21 is received and the value 42 is produced.

The important point is that `then` is designed to process the success channel.

If the input Sender completes through `set_error` or `set_stopped`, the `then` function is not executed normally.

### **Introducing upon_error**

The `upon_error` Adaptor is used to process the error channel.

```cpp
auto sender = ex::just_error(
        std::make_error_code(std::errc::invalid_argument)
    )
    | ex::upon_error([](std::error_code error) {
        return error.message();
    });
```

In this example, the incoming error is received and converted into a string.

Note that `upon_error` can transform an error completion into a successful completion because its function may return an ordinary value.

However, if the error-handling function itself throws an exception, the result can become an error completion again.

### **Introducing upon_stopped**

The `upon_stopped` Adaptor is used to handle the cancellation channel.

```cpp
auto sender = ex::just_stopped()
    | ex::upon_stopped([] {
        return -1;
    });
```

In this example, the stopped operation is replaced with an alternative value and converted into a successful completion.

This approach is useful when cancellation needs to be converted into a result that can be processed further.

### **Comparing the Three Adaptors**

| Adaptor        | Input completion channel | Purpose                     |
| -------------- | ------------------------ | --------------------------- |
| `then`         | Value                    | Process a successful result |
| `upon_error`   | Error                    | Handle an error             |
| `upon_stopped` | Stopped                  | Handle cancellation         |

These three Adaptors allow us to manage different completion channels without writing a complicated callback.

## **The let Family and Dependent Asynchronous Operations**

### **The Problem with then in Multi-Stage Operations**

Suppose the first stage receives an identifier, and the second stage must create a new network request based on that identifier.

In this situation, the function used by the second stage returns a Sender itself.

Using `then` alone causes the function's result to become a nested Sender.

However, we want the new Sender to execute as part of the same asynchronous chain, with its result passed to the next stage of the Pipeline.

For this purpose, we use the `let_*` family.

### **Introducing let_value**

This Adaptor is used when the next operation depends on the successful result of the preceding operation.

```cpp
auto sender = ex::just(100)
    | ex::let_value([](int user_id) {
        return fetch_user_data(user_id);
    });
```

In this example:

- First, the user identifier is produced.
- Then, `fetch_user_data` is called with that identifier.
- The Sender returned by this function is connected to the chain.
- The result of the new operation becomes the result of the next Pipeline stage.

This capability is particularly important for building dependent asynchronous operations.

### **Introducing let_error**

`let_error` is used when we want to create a new asynchronous operation based on an error produced by a Sender.

```cpp
auto sender = request_data()
    | ex::let_error([](std::exception_ptr error) {
        return recover_from_error(error);
    });
```

In this example, if an error occurs, a recovery operation is executed.

### **Introducing let_stopped**

`let_stopped` is used to create a new operation in response to a stopped completion.

```cpp
auto sender = perform_operation()
    | ex::let_stopped([] {
        return cleanup_operation();
    });
```

This approach is useful for performing cleanup or executing an alternative operation after cancellation.

### **The Difference Between then and let_value**

This is one of the most important distinctions when using the library.

Suppose `calculate` returns an ordinary value, while `fetch` produces a Sender.

| Function behavior                          | Appropriate Adaptor |
| ------------------------------------------ | ------------------- |
| A function that returns an ordinary result | `then`              |
| A function that returns a new Sender       | `let_value`         |

Therefore, when a stage leads to another asynchronous operation, the `let_*` family is generally the appropriate choice.

## **Combining Concurrent Operations with when_all**

### **Introducing when_all**

One of the important capabilities of Execution Control is the ability to execute multiple independent operations and combine their results.

For this purpose, we use `when_all`.

Suppose we want to retrieve user information, the user's orders, and their account balance independently.

```cpp
auto sender = ex::when_all(
    fetch_user(),
    fetch_orders(),
    fetch_balance()
);
```

In this example, three independent Senders are passed to `when_all`.

The algorithm combines them into a single operation that completes after its child operations have completed.

If all operations succeed, their resulting values are delivered together through the success channel.

### **The Difference Between Parallel and Concurrent Execution**

An important point is that `when_all` does not, by itself, guarantee that operations will execute on different threads.

The algorithm provides a way to combine independent operations, but their actual execution locations and behavior depend on the Senders and Schedulers being used.

For example, if three Senders execute on a single-threaded Scheduler, their operations may execute serially.

Therefore:

- `when_all` is responsible for combining and coordinating operation completion.
- The Scheduler determines the execution resource.
- Parallel Execution depends on the capabilities and guarantees of that execution resource.

### **Error Handling in when_all**

If one of the child operations encounters an error, the combined operation can complete through the error channel.

Cancellation is also important in combined operations.

A correct design must determine what happens to the remaining operations when one operation fails and whether they can be stopped.

We should not assume that an error automatically causes all other operations to stop immediately.

### **when_all_with_variant**

Alongside `when_all`, the `when_all_with_variant` algorithm is also useful for combining Senders with different Completion Signature structures.

This capability becomes important when child operations have different result types and we want to represent their result alternatives using a Variant.

### **when_all vs. Parallel Loop Execution**

`when_all` is suitable for combining multiple independent Senders.

However, if we want to perform the same operation on a large number of elements in a collection, Bulk Execution is generally a more appropriate option.

## **Managing Execution Contexts and Scheduler Transfers**

One of the most important capabilities of the Execution Control Library is the ability to transfer operation execution from one Execution Resource to another.

To understand this capability, we need to recognize that an asynchronous operation may consist of several stages, each requiring a different execution resource.

For example, in a Server application:

- Receiving network data may take place on an I/O Context.
- Processing data may take place on a CPU Thread Pool.
- Updating the UI may take place on the Main Thread.

In these situations, controlled transfers between Schedulers become important.

### **Introducing starts_on**

The `starts_on` algorithm specifies the Scheduler used when starting the execution of a Sender.

```cpp
auto sender = ex::starts_on(
    scheduler,
    ex::just(100)
        | ex::then([](int value) {
            return value * 2;
        })
);
```

In this example, the internal operation begins through the specified Scheduler.

In simple terms, `starts_on` moves the starting point of a section of a Task Graph to a specific Execution Resource.

### **Introducing continues_on**

The `continues_on` algorithm transfers the execution of subsequent operations to another Scheduler.

```cpp
auto sender = ex::schedule(cpu_scheduler)
    | ex::then([] {
        return load_data();
    })
    | ex::continues_on(io_scheduler)
    | ex::then([](auto data) {
        return process_io_result(data);
    });
```

In this example, after the preceding stage completes, the continuation is scheduled on the destination Scheduler.

The important point is that `continues_on` is not simply a command to change threads. It creates a new Sender whose completion depends on scheduling the continuation on the destination Scheduler.

Furthermore, transferring execution to another Scheduler may involve queueing, synchronization, and data transfers between execution contexts.

### **The Difference Between starts_on and continues_on**

| Property                | `starts_on`                                | `continues_on`                                         |
| ----------------------- | ------------------------------------------ | ------------------------------------------------------ |
| Purpose                 | Determines where a Sender begins execution | Determines where the operation continues and completes |
| Use case                | Starting a section on a specific Scheduler | Transferring a Pipeline continuation                   |
| Position                | At the beginning of a section              | Between different stages                               |
| Requires new scheduling | For starting the operation                 | For transferring the continuation                      |

### **The Renaming of transfer**

In earlier revisions of the P2300 design, an algorithm named `transfer` existed.

In the final P2300R10 revision, its name was changed to `continues_on`.

Therefore, code targeting the final standardized API should use `continues_on` rather than treating `transfer` as the standardized name of this capability in C++26.

### **Introducing on**

The `on` algorithm is designed to execute a Sender on a specified Scheduler and manage the return to the previous Scheduler.

```cpp
auto sender = ex::on(
    cpu_scheduler,
    ex::just(100)
        | ex::then([](int value) {
            return value * 2;
        })
);
```

Conceptually, this algorithm combines the initial transfer of execution to the destination Scheduler with the return of the outer continuation to the originating Scheduler.

The important difference between `on` and `starts_on` is that `on` does not only change where the operation begins; it also manages the behavior of returning from the destination Execution Context.

### **Introducing schedule_from**

The `schedule_from` algorithm is used to control how an operation exits one Scheduler and schedules its completion on that Scheduler.

This capability is useful in more advanced implementations where the details of Execution Context transfers matter.

For ordinary Pipeline usage, `starts_on` and `continues_on` are often clearer choices.

## **Bulk Execution and Batch Operations**

### **Understanding Bulk Execution**

In many applications, the same operation must be performed on a large number of elements.

Examples include:

- Processing millions of records.
- Computing image properties.
- Running an algorithm over a collection of data.
- Batch-processing requests.
- Scientific and numerical computations.

In these situations, creating an independent Sender for every element may introduce considerable overhead.

The `bulk` algorithm is designed for such use cases.

### **Introducing bulk**

The `bulk` algorithm receives a Sender and a processing function and provides a mechanism for performing batch operations.

```cpp
auto sender = ex::schedule(cpu_scheduler)
    | ex::bulk(
        1000,
        [](std::size_t index) {
            process_item(index);
        }
    );
```

In this example, a processing operation is defined for a range of indices.

The actual execution of iterations depends on the Scheduler and its associated customization.

For example, a parallel Scheduler may distribute iterations across multiple Execution Agents.

### **Is bulk Always Parallel?**

No.

Using `bulk` alone does not guarantee that operations will execute on multiple threads.

This capability allows a Scheduler to implement bulk execution in a way that is appropriate for its execution resource.

For example:

- One Scheduler may execute operations serially.
- Another Scheduler may use multiple threads.
- A hardware-oriented Backend may transfer bulk execution to a GPU.

### **Important Bulk Processing Considerations**

When designing a Bulk function, consider the following:

- Operations associated with different indices should be independent whenever possible.
- Avoid unsynchronized concurrent access to shared data.
- Consider the cost of task creation and data transfers.
- Avoid False Sharing in data structures that are sensitive to Cache behavior.
- Verify Exception and Cancellation behavior against the algorithm and Scheduler contracts.

### **Introducing bulk_chunked and bulk_unchunked**

The Execution Control algorithm set also includes `bulk_chunked` and `bulk_unchunked` for expressing different forms of batch processing.

These facilities allow an implementation to control whether work is divided into chunks or executed without this form of chunking.

The choice depends on data size, scheduling overhead, and the architecture of the Execution Resource.

## **Sharing Operations and Split**

### **Understanding Sender Sharing**

In some applications, an expensive operation must execute only once, while its result needs to be made available to multiple consumers.

Examples include:

- Retrieving the same information from a Server.
- Loading a large file.
- Computing an expensive result.
- Producing a shared Cache Entry.

In the original P2300 design, the `split` algorithm was intended to provide a way to share a Sender's result.

However, the standardization status of this capability changed.

### **The Status of split in C++26**

The P3682R0 proposal, titled `Remove std::execution::split`, specifically proposed removing `split` from the design.

Therefore, we should not assume that `split` is part of the final standardized C++26 API.

We must also distinguish between sharing a result and executing a Sender multiple times.

Senders can be Single-shot or Multi-shot. This depends on the contract and restrictions of the particular Sender type.

To genuinely share an operation among multiple consumers, we must use capabilities available in the implementation or suitable abstractions for managing shared results.

### **Understanding P3570R2 and Optional Variants**

The P3570R2 proposal, titled `Optional Variants in Sender/Receiver`, addresses optional result representation and the distinction between Optional Values and Completion Signature structures.

This subject matters when designing APIs because we need to distinguish whether the absence of a result represents:

- A valid Value.
- An Error channel.
- Or a Stopped channel.

These three concepts must not be confused.

## **Managing Execution Environments**

One of the important parts of the Sender/Receiver architecture is the Execution Environment.

An Execution Environment is a collection of information and available queries that Sender operations and their internal components can access.

### **Why Is the Execution Environment Important?**

Suppose an asynchronous operation needs the following information:

- A Stop Token for Cancellation.
- A Scheduler for executing the next stage.
- An Allocator for memory allocation.
- Execution Domain information.
- Forward Progress information.

If every Sender had to receive these details as separate parameters, API design would become complicated and difficult to extend.

The Execution Environment solves this problem by providing a shared abstraction.

### **Understanding Queries**

In this architecture, a Query is a specific object that extracts the requested information from a queryable object.

For example:

```cpp
auto stop_token = ex::get_stop_token(
    ex::get_env(receiver)
);
```

In this example, the Receiver's environment is retrieved first, and then its Stop Token is extracted.

This design allows new queries to be introduced without changing the primary Sender and Receiver interfaces.

### **Introducing get_env**

The `get_env` function retrieves the environment associated with an object.

```cpp
auto env = ex::get_env(sender);
```

Or:

```cpp
auto env = ex::get_env(receiver);
```

An important point is that an Environment is not a general-purpose object containing a fixed set of fields.

It can support different queries, and a Sender should only depend on queries that it understands and whose contracts it supports.

### **Introducing env and prop**

Facilities such as `env` and `prop` are used to construct an Environment.

`prop` packages a Query and its associated value into a queryable object.

`env` can combine multiple queryable objects.

A conceptual example:

```cpp
auto environment = ex::env(
    ex::prop(
        ex::get_scheduler,
        scheduler
    )
);
```

This example demonstrates how a Scheduler can be placed into an Environment as a Property.

The details of Query types and their composition constraints must match the standard API and the implementation being used.

### **Introducing read_env**

The `read_env` algorithm allows us to retrieve Receiver environment information through a Sender.

```cpp
auto sender = ex::read_env(ex::get_scheduler);
```

When this Sender is connected and executed, it obtains the requested query from the Receiver's Environment.

This capability is particularly useful for building operations that depend on their execution environment.

### **Introducing write_env**

The `write_env` Adaptor allows us to modify or add information to the Environment visible to an internal Sender.

For example, we can construct an environment in which an internal Sender receives a different response to a specific query.

This capability is important when implementing advanced Adaptors and controlled propagation of environment information.

### **Introducing unstoppable**

The `unstoppable` Adaptor is used to limit the effect of external Cancellation on a Sender.

It allows us to protect a specific section of an operation from external cancellation requests.

For example, suppose a sensitive operation is performing the final registration of a transaction. In some designs, we may want an external cancellation request to be prevented from interrupting this stage after the Commit process has started.

However, `unstoppable` should not replace proper Transaction, Rollback, or resource-management design.

This capability also does not mean that an operation is impossible to stop under every external circumstance, such as process shutdown or hardware failure.

## **Cancellation and Stop Token Management**

### **Understanding Cancellation**

In asynchronous systems, the ability to cancel operations is one of the most important design requirements.

For example:

- A user cancels a download request.
- A Server disconnects a Client before a request completes.
- A large operation is no longer needed.
- The main operation fails, and dependent operations must be stopped.

The Execution Control Library uses the Stop Token model introduced in C++20 and applies it within the Sender/Receiver framework.

### **The Relationship Between Stop Tokens and the Execution Environment**

In this architecture, a Sender can obtain a Stop Token from the Receiver's Execution Environment.

```cpp
auto token = ex::get_stop_token(
    ex::get_env(receiver)
);
```

This Token allows the operation to check whether a cancellation request has been made.

### **Cancellation Is a Concurrent Event**

One of the most important design considerations is that Cancellation can race with operation execution.

For example:

- An operation may complete at almost the same time as a cancellation request.
- A cancellation request may arrive after the operation has completed.
- Several child operations may be stopping simultaneously.
- An operation may be in a stage that cannot be cancelled.

Therefore, a Cancellation Request does not necessarily mean that the operation will stop immediately.

The operation must be able to respond to the request.

### **Cancellation vs. Error**

| Concept | Meaning                                             |
| ------- | --------------------------------------------------- |
| Error   | The operation failed because an error occurred.     |
| Stopped | The operation was stopped before normal completion. |
| Value   | The operation completed successfully.               |

This distinction is essential when designing reliable APIs.

### **Cancellation in Combined Operations**

A Task Graph may contain several child operations executing concurrently.

If one of them is stopped or encounters an error, we must determine what should happen to the remaining operations.

A correct design generally requires:

- Propagating Stop Requests to dependent operations.
- Preventing premature resource release.
- Completing Operation States correctly.
- Preventing multiple Completion Signals from being sent.
- Managing operations that are still active when Cancellation occurs.

## **Operation and Resource Lifetime Management**

### **Operation State Lifetime**

One of the most important responsibilities when using Sender/Receiver is correctly managing the lifetime of Operation States.

In the new model, an Operation State must remain alive until the operation completes.

For example, the following code is dangerous from a design perspective:

```cpp
void start_work() {
    auto operation = ex::connect(
        create_sender(),
        create_receiver()
    );

    ex::start(operation);
}
```

In this example, the local `operation` variable is destroyed when the function exits, even though the asynchronous operation may still be running.

This can result in access to invalid memory and Undefined Behavior.

### **Managing Lifetime**

The Operation State must be stored in an owner whose lifetime is sufficiently long.

For example:

```cpp
struct Task {
    decltype(
        ex::connect(
            create_sender(),
            create_receiver()
        )
    ) operation;
};
```

This example illustrates the conceptual ownership structure. In an actual design, the Sender and Receiver types and their Operation State construction must be compatible.

Common approaches to managing lifetime include:

- Storing the Operation State in an object with a defined lifetime.
- Using an Asynchronous Scope to manage a collection of operations.
- Using controlled shared ownership when necessary.
- Using resource-management structures appropriate to the Scheduler architecture.

### **Understanding Asynchronous Scope**

In complex applications, a parent operation may create several child operations.

Manually managing the lifetime of all these operations can become difficult.

The concept of Asynchronous Scope is important for managing collections of asynchronous operations and coordinating their completion.

The standard design includes facilities such as:

- `simple_counting_scope`
- `counting_scope`
- `scope_token`
- `scope_association`
- `spawn`

For example, a Scope can track the number of active operations and provide a way to wait for their completion.

These facilities help implement Structured Concurrency.

### **Understanding Structured Concurrency**

In traditional programming, a function may create several threads or tasks and then terminate without carefully managing their lifetimes.

This can lead to detached tasks, access to destroyed resources, and complicated shutdown problems.

Structured Concurrency attempts to make the relationship between parent and child operations explicit and manageable.

Typically:

- The parent operation is responsible for creating and managing its child operations.
- Child operations should not outlive their ownership scope without an explicit contract.
- Scope completion must be consistent with the state of its associated operations.
- Cancellation should be propagated and managed throughout the operation structure.

This model is particularly important for Servers, request processing, and systems with large Task Graphs.

### **Allocator Management in Operation States**

In high-performance systems, a large number of Operation States can introduce memory-allocation overhead.

For this reason, Allocator support for Operation States has been an important subject in the library's development.

The P3433R1 proposal, titled `Allocator Support for Operation States`, addresses this topic.

This capability is particularly important for systems that create very large numbers of short-lived operations.

For example, using a dedicated Memory Pool or Allocator can help reduce allocation and deallocation costs.

However, we should not assume that every Sender implementation necessarily performs a Heap Allocation for every operation. One of the design goals is to allow optimization and storage of States in appropriate structures.

## **Exception and Error Handling**

### **Exception Behavior in Sender Pipelines**

Exceptions can occur at different stages of asynchronous operations:

- During Sender construction.
- When connecting a Sender to a Receiver.
- When starting an operation.
- During execution of a processing function.
- During memory allocation.
- When transferring a result to the next stage.

The library defines contracts for handling these situations.

In general, an exception thrown by a function such as the function passed to `then` is propagated through the error channel.

For example:

```cpp
auto sender = ex::just(10)
    | ex::then([](int value) -> int {
        if (value < 0) {
            throw std::runtime_error("Invalid value");
        }

        return value * 2;
    });
```

In this example, if an exception is thrown, the operation can complete through the error channel.

### **Exception vs. Error Completion**

These two concepts should not be confused.

An Exception is a C++ language mechanism for propagating errors.

An Error Completion is a library mechanism for reporting the failure of an asynchronous operation.

For example, an operation may complete through the Error channel using a `std::error_code` without throwing an Exception.

Therefore, not every Error Completion is necessarily caused by an Exception.

### **Using exception_ptr**

One commonly used type for transferring exceptions between asynchronous stages is `std::exception_ptr`.

```cpp
auto sender = ex::just_error(
    std::make_exception_ptr(
        std::runtime_error("Operation failed")
    )
);
```

The original exception can be retrieved and examined again during error handling.

### **Important Considerations for Exceptions Inside Callbacks**

If a function executed by an Adaptor throws an exception, its behavior must be examined within the contract of that Adaptor.

However, if an exception escapes through a path that is outside the error-handling contract, it may result in `std::terminate`.

In particular, custom Receiver implementations should avoid throwing exceptions from Completion Functions.

## **Implementing a Custom Receiver**

So far, we have primarily used the built-in Sender Factories and Adaptors.

However, one of the important capabilities of this library is the ability to design custom Senders and Receivers.

To understand this better, let's first examine a simple Receiver.

```cpp
#include <execution>
#include <iostream>
#include <exception>
#include <utility>

namespace ex = std::execution;

struct MyReceiver {
    void set_value(int value) noexcept {
        std::cout << "Result: " << value << '\n';
    }

    void set_error(std::exception_ptr error) noexcept {
        try {
            std::rethrow_exception(error);
        }
        catch (const std::exception& e) {
            std::cout << "Error: " << e.what() << '\n';
        }
    }

    void set_stopped() noexcept {
        std::cout << "Operation stopped\n";
    }

    auto get_env() const noexcept {
        return ex::empty_env{};
    }
};
```

This example demonstrates the general appearance of a Receiver interface. However, a complete standard Receiver must satisfy the requirements of the Receiver concept and provide Completion Signatures compatible with the connected Sender.

In the standard model, Completion Functions are defined as Customization Point Objects.

For this reason, simply defining Member Functions with the same names in a Receiver does not necessarily constitute a correct implementation of the standard contract.

### **Understanding Customization Point Objects**

In the Execution Control Library, many of the primary operations are designed as Customization Point Objects, or CPOs.

Examples include:

- `connect`
- `start`
- `set_value`
- `set_error`
- `set_stopped`
- `get_env`

The advantage of this design is that it allows customization through standardized mechanisms.

For example, `connect` can dispatch to the appropriate implementation through the interface defined for the Sender and Receiver.

This approach allows the library to use Template-based polymorphism without requiring mandatory inheritance or general-purpose Virtual Functions.

### **Advantages of CPOs**

- Customization without requiring a Base Class.
- Compatibility with Generic Programming.
- Compile-time verification of requirements.
- Reduced dependency on Runtime Dispatch.
- Better optimization opportunities for the Compiler.

### **An Important Note About connect and Exceptions**

The P3388R3 proposal, titled `When Do You Know connect Doesn't Throw?`, addresses a subtle issue in the Exception contract of operation connection.

When designing Senders, we should not assume that every invocation of `connect` is guaranteed not to throw.

Its behavior depends on the contracts of the Sender and Receiver and their associated type requirements.

This is particularly important when designing Generic Libraries.

## **Practical Examples and Applications**

### **Executing Operations with run_loop**

One of the execution resources provided by this library is `run_loop`.

This type provides an Event Loop with a thread-safe Multiple Producer / Single Consumer queue.

It can be used to make one thread responsible for executing scheduled operations.

```cpp
#include <execution>
#include <iostream>
#include <thread>
#include <string>

namespace ex = std::execution;

int main() {
    ex::run_loop loop;

    std::jthread worker([&](std::stop_token token) {
        std::stop_callback callback(
            token,
            [&] {
                loop.finish();
            }
        );

        loop.run();
    });

    auto sender = ex::schedule(loop.get_scheduler())
        | ex::then([] {
            return std::string("Hello from run_loop");
        });

    auto result = std::this_thread::sync_wait(
        std::move(sender)
    );

    if (result) {
        auto [message] = std::move(*result);
        std::cout << message << '\n';
    }

    return 0;
}
```

In this example:

- A `run_loop` is created.
- A thread is made responsible for running the Event Loop.
- The Scheduler associated with the Loop is retrieved.
- `schedule` creates a Sender on that Scheduler.
- `then` adds a processing stage.
- `sync_wait` retrieves the operation's result.

In this example, `sync_wait` causes the calling thread to wait until the operation completes.

An important point is that `sync_wait` is useful for connecting asynchronous code to synchronous code. However, excessive use of it in asynchronous execution paths can introduce Blocking and reduce performance.

### **Designing an Asynchronous I/O Pipeline**

Suppose a Server application needs to receive user information, retrieve the user's orders, and finally process the result.

We can design the following Pipeline:

```cpp
auto sender =
    read_user_request()
    | ex::let_value([](Request request) {
        return fetch_user(request.user_id);
    })
    | ex::let_value([](User user) {
        return fetch_orders(user.id);
    })
    | ex::then([](Orders orders) {
        return calculate_total(orders);
    });
```

In this example:

- The first operation receives a Request.
- The second stage asynchronously retrieves the user's information.
- The third stage retrieves the user's orders based on that information.
- The final stage calculates the total order value.

Note that `read_user_request`, `fetch_user`, and `fetch_orders` are hypothetical functions that must return Senders compatible with the standard.

The standard Execution Control Library does not provide a complete HTTP, Socket, or asynchronous File I/O API by itself. These operations must be provided by a networking library, the operating system, or an appropriate Backend.

### **Parallel Data Processing**

Suppose we have a collection of numbers and want to perform an operation on every element.

Bulk Execution can be used for this purpose.

```cpp
#include <execution>
#include <iostream>
#include <vector>
#include <numeric>

namespace ex = std::execution;

int main() {
    constexpr std::size_t count = 100000;

    std::vector<int> values(count);

    std::iota(
        values.begin(),
        values.end(),
        1
    );

    auto scheduler = ex::get_parallel_scheduler();

    auto sender = ex::schedule(scheduler)
        | ex::bulk(
            values.size(),
            [&values](std::size_t index) {
                values[index] *= 2;
            }
        );

    std::this_thread::sync_wait(std::move(sender));

    std::cout << values.front() << '\n';
    std::cout << values.back() << '\n';
}
```

In this example, a Parallel Scheduler is used.

Each iteration modifies an independent element of the Vector.

Because each index is modified by only one iteration, this structure does not introduce a data race through concurrent writes to the same element.

However, this example depends on the implementation supporting `get_parallel_scheduler` and `bulk`.

We should also note that the existence of a Parallel Scheduler in the standard does not mean that all Compilers and Standard Libraries provide identical support for it.

## **Comparing Future, Coroutine, and Callback Approaches**

The new library is not an obligatory replacement for every existing asynchronous programming technique.

Each approach has its own goals and advantages.

### **Comparing with std::future**

The `std::future` type, introduced in C++11, is designed to retrieve the result of an operation that may become available in the future.

```cpp
#include <future>
#include <iostream>

int main() {
    auto future = std::async(
        std::launch::async,
        [] {
            return 42;
        }
    );

    std::cout << future.get() << '\n';
}
```

This approach is suitable for many simple operations.

However, `std::future` has several limitations:

- Composing multiple Futures is not straightforward in the standard library.
- It does not provide general, unified Cancellation management.
- It does not provide a defined model for transferring Execution Contexts.
- Building complex Task Graphs with it is difficult.
- Multi-stage operations with dependencies require callbacks or additional abstractions.

In contrast, Sender/Receiver allows operations to be composed directly.

### **Comparing with Coroutines**

The Coroutine capability introduced in C++20 allows asynchronous code to be written in a structure similar to synchronous code using keywords such as `co_await`, `co_yield`, and `co_return`.

For example:

```cpp
Task<int> calculate() {
    int value = co_await fetch_value();

    co_return value * 2;
}
```

The advantage of Coroutines is that they make asynchronous control flow more readable.

However, Coroutines alone do not provide a complete model for Schedulers, Cancellation, Composition, and Execution Resources.

Sender/Receiver provides a library-level model for these concerns.

These two approaches are not absolute competitors.

In fact, a Coroutine can be built on top of Sender/Receiver infrastructure, and the C++26 `std::execution::task` type is also intended to connect these two models.

### **Comparing with Callbacks**

In the callback-based approach, a function is supplied to an operation so that it can be invoked after the operation completes.

```cpp
void fetch_data(
    std::function<void(int)> callback
) {
    // Perform asynchronous operation
}
```

This approach is simple and flexible, but as the number of stages increases, Callback Nesting and error management become more complicated.

Sender/Receiver attempts to manage the same operations through a composable model with explicitly defined Completion Signatures.

### **Comparison Table**

| Feature                 | Future                    | Coroutine                  | Callback       | Sender/Receiver          |
| ----------------------- | ------------------------- | -------------------------- | -------------- | ------------------------ |
| Operation composition   | Limited                   | Suitable                   | Manual         | Highly suitable          |
| Lazy Execution          | Limited                   | Depends on Coroutine Type  | Depends on API | Fundamental design model |
| Scheduler Abstraction   | Limited                   | Depends on Promise/Library | Depends on API | Standardized             |
| Cancellation            | No general unified model  | Depends on design          | Depends on API | Standard Stopped model   |
| Error handling          | Usually Exception-based   | Exception and Awaitable    | Manual         | Value/Error/Stopped      |
| Parallel Composition    | Requires additional tools | Requires additional tools  | Manual         | Composition algorithms   |
| Compile-time complexity | Usually lower             | Medium to high             | Usually lower  | Can be high              |

### **When Should Each Approach Be Used?**

- For a simple operation that produces a single future result, `std::future` can still be an appropriate choice.
- For writing asynchronous logic with syntax similar to synchronous code, Coroutines are a suitable option.
- For simple and lightweight APIs, Callbacks remain useful.
- For building complex Task Graphs, transferring between Schedulers, managing Completion, and composing parallel operations, Sender/Receiver provides more powerful facilities.

## **Execution Domains and Forward Progress**

### **Understanding Execution Domain**

In the library's design, an Execution Domain specifies the execution model and rules under which a group of operations is processed.

For example, operations associated with a Scheduler may require specific optimizations.

For this reason, the library provides facilities for determining and transforming operation Domains.

Related components include:

- `default_domain`
- `indeterminate_domain`
- `transform_sender`
- `apply_sender`

These facilities are primarily important for developers implementing infrastructure libraries and advanced Sender Algorithms.

### **Understanding Forward Progress**

In Concurrent programming, knowing that an operation executes on a thread is not sufficient.

We also need to understand what guarantees exist regarding the progress of an Execution Agent.

C++ provides concepts such as Forward Progress Guarantees to describe this behavior.

The Execution Control Library also allows information about Forward Progress to be obtained through Scheduler queries.

The main categories of these guarantees include:

- **Concurrent Forward Progress:** An execution agent has guarantees about making progress independently of other agents.
- **Parallel Forward Progress:** Execution agents can make progress in parallel.
- **Weakly Parallel Forward Progress:** Weaker progress guarantees apply, and the execution of an agent may depend on scheduling conditions.

These distinctions matter when designing high-performance systems because executing an algorithm on multiple Execution Agents does not necessarily mean that all of them have identical progress guarantees.

## **Additional Standard Library Capabilities**

### **Introducing run_loop**

The `run_loop` class provides an Execution Resource based on an MPSC queue.

MPSC stands for Multiple Producer / Single Consumer.

This means that multiple threads can enqueue operations, while a single consumer retrieves and executes them.

This structure is useful for implementing simple Event Loops and transferring operations to a dedicated thread.

### **Introducing inline_scheduler**

This Scheduler executes operations in the current Execution Context and is useful when there is no need to transfer an operation to another thread or queue.

Using such a Scheduler can help avoid unnecessary scheduling overhead.

### **Introducing parallel_scheduler**

The `parallel_scheduler` capability is designed to provide a Scheduler that supports parallel execution.

This Scheduler can serve as the foundation for Bulk Operations and parallel processing.

With this model, programmers delegate operations to a Scheduler instead of managing threads directly.

### **Introducing task**

In C++26, the `std::execution::task` type is intended to combine the Coroutine model with Sender/Receiver.

This capability allows programmers to use Coroutine syntax to define asynchronous operations while interacting with the Execution Control infrastructure.

This is important because Sender/Receiver and Coroutines can complement each other rather than compete.

### **Introducing sync_wait**

Sometimes we need to retrieve the result of an asynchronous operation from a synchronous section of a program.

For this purpose, we use `std::this_thread::sync_wait`.

```cpp
auto sender = ex::just(20)
    | ex::then([](int value) {
        return value * 2;
    });

auto result = std::this_thread::sync_wait(
    std::move(sender)
);

if (result) {
    auto [value] = std::move(*result);
}
```

This function blocks the calling thread until the operation completes.

If the operation completes successfully, the result is provided as an Optional containing a Tuple.

If the operation completes through the Stopped channel, the result may be empty.

If the operation completes through the Error channel, the corresponding exception can be rethrown on the consumer side.

Therefore, `sync_wait` is suitable for retrieving results, but it should not be confused with a fully asynchronous execution mechanism.

### **Introducing spawn and spawn_future**

In asynchronous operation design, we sometimes need to execute a Sender within a specific Scope without necessarily consuming its result immediately in the same Pipeline.

Capabilities such as `spawn` and `spawn_future` are useful for these patterns.

They help manage child operations and the relationship between Scopes and Tasks.

Their use must be accompanied by correct management of operation lifetime and completion.

## **Important Design Considerations and Common Mistakes**

### **Assuming that when_all Always Executes in Parallel**

Using `when_all` does not guarantee that operations will execute on multiple threads.

Parallel Execution requires selecting an appropriate Scheduler and Execution Resource.

### **Destroying an Operation State Too Early**

An Operation State must not be destroyed before its operation completes.

This is one of the most important memory-safety requirements in this model.

### **Assuming That Operations Stop Immediately**

Sending a Stop Request does not mean that every operation stops immediately.

An operation must be able to respond to the Cancellation request, and its completion state must be managed correctly.

### **Using then for Nested Operations**

If a function passed to `then` returns another Sender, we should not expect its result to be automatically handled as a flattened operation.

For this purpose, we use `let_value`.

### **Continuing Execution on the Wrong Scheduler**

We must correctly understand the difference between `starts_on` and `continues_on`.

The former determines where an operation begins, while the latter transfers its continuation to another Scheduler.

### **Using References to Temporary Objects**

If a Sender or Callback accesses a local variable through a Reference, we must ensure that the variable remains alive until the asynchronous operation completes.

This issue is even more important in asynchronous operations than in ordinary synchronous code.

### **Assuming That All Schedulers Are Identical**

Different Schedulers may have different Forward Progress Guarantees, scheduling behavior, and properties.

We should not assume that all Schedulers behave identically.

### **Excessive Use of Blocking**

Repeated use of `sync_wait` in an asynchronous system can eliminate many of the advantages of Asynchronous Execution.

Operations should preferably be composed into Sender Pipelines, with Blocking restricted to appropriate boundaries in the application.

### **Assuming Full I/O Support**

The `std::execution` library is a general-purpose framework for Execution Control, not a complete Networking or Asynchronous File I/O library.

An appropriate Backend is still required to perform I/O operations.

## **Implementation Limitations and Challenges**

### **Template Complexity**

One of the most important challenges of Sender/Receiver is Template complexity.

Because the types of Senders, Receivers, and Operation States can depend on Completion Signatures and Environments, composing multiple Adaptors can produce extremely complex types.

This can introduce several problems:

- Increased Compilation time.
- Increased Compiler memory consumption.
- Complicated Template errors.
- More difficult Debugging.
- Increased complexity when designing Generic Libraries.

### **Diagnostics Challenges**

In systems that use deeply nested Templates, a small error in one stage of a Pipeline can produce long and complicated Compiler diagnostics.

The P3557R3 proposal, titled `High-Quality Sender Diagnostics with constexpr Exceptions`, also addresses improving the quality of diagnostics in this area.

This demonstrates that developer experience and the readability of Compilation errors have been important concerns in the evolution of this library.

### **Dependency on the Standard Library**

The existence of a feature in the standard does not mean that it immediately becomes available in every Compiler.

To use the library in practice, we must examine three separate aspects:

- Compiler support for the C++26 language standard.
- Standard Library support for the `<execution>` header.
- Actual implementation of the algorithms and Schedulers required by the application.

A Compiler may support some C++26 language features while the Standard Library being used still lacks parts of Execution Control.

### **No Mandatory General-Purpose Thread Pool**

One important aspect of the P2300 design is that it does not mandate a universal general-purpose thread pool for every standard library implementation.

This decision allows the library to work with different Execution Resources.

However, it also means that programmers must check whether the required Scheduler is available in their chosen Toolchain and Standard Library.

### **Scheduler Transfer Costs**

Transferring operations between Schedulers may involve:

- Enqueuing a Task.
- Synchronization.
- Changing the Execution Context.
- Transferring data between threads.
- Resource-management overhead.

Therefore, we should not assume that using `continues_on` or `starts_on` always improves performance.

In some cases, executing an operation within the same Execution Context is significantly more efficient.

### **Complexity of Long-Running Operation Management**

Long-running operations, child Tasks, and operations that may continue independently require careful management of Scopes and Lifetimes.

Incorrect use of these capabilities can lead to problems such as Resource Leaks, operations remaining active after shutdown, and access to destroyed resources.

## **Compiler Support and Practical Availability**

### **Checking Implementation Support**

Feature Test Macros can be used to examine Standard Library support.

The primary Macro associated with Sender/Receiver is:

```cpp
__cpp_lib_senders
```

Its initial value is:

```cpp
202406L
```

A later value is also associated with newer capabilities:

```cpp
202506L
```

The following Macros have also been introduced for certain additional capabilities:

| Macro                          | Value     | Capability                        |
| ------------------------------ | --------- | --------------------------------- |
| `__cpp_lib_senders`            | `202406L` | Initial Sender/Receiver support   |
| `__cpp_lib_senders`            | `202506L` | Additional Execution capabilities |
| `__cpp_lib_parallel_scheduler` | `202506L` | Parallel Scheduler                |
| `__cpp_lib_counting_scope`     | `202506L` | Asynchronous Scope                |
| `__cpp_lib_task`               | `202506L` | Coroutine Task                    |

We can check support using the following code:

```cpp
#include <version>

#ifdef __cpp_lib_senders
    #if __cpp_lib_senders >= 202406L
        // Basic sender support is available
    #endif
#endif
```

Note that Feature Test Macro checks should be performed alongside the documentation for the Standard Library version being used.

The presence of a Macro alone does not guarantee that every capability required by your application is available in a particular implementation.

### **Using Alternative Implementations**

When full support for the standard library is unavailable, independent implementations can be used.

Some important related projects include:

- [NVIDIA stdexec](https://github.com/NVIDIA/stdexec?utm_source=chatgpt.com)
- [Beman Project Execution](https://github.com/bemanproject/execution?utm_source=chatgpt.com)
- [libunifex](https://github.com/facebookexperimental/libunifex?utm_source=chatgpt.com)

The `stdexec` project is particularly important because it provides extensive practical experience and an implementation of the Sender/Receiver model.

However, the APIs provided by these projects may differ from the final standard API.

Therefore, code based on one implementation should not be assumed to be directly equivalent to the standardized API without checking compatibility.

## **Related WG21 Proposals**

For deeper study, it is useful to examine the library's design and development documents by subject.

| Proposal                                                      | Title                                         | Significance                                                 |
| ------------------------------------------------------------- | --------------------------------------------- | ------------------------------------------------------------ |
| [P2300R10](https://wg21.link/P2300R10?utm_source=chatgpt.com) | `std::execution`                              | Main Sender/Receiver design and fundamental algorithms       |
| [P3325R5](https://wg21.link/P3325R5?utm_source=chatgpt.com)   | A Utility for Creating Execution Environments | Creating Execution Environments                              |
| [P3388R3](https://wg21.link/P3388R3?utm_source=chatgpt.com)   | When Do You Know `connect` Doesn't Throw?     | Exception guarantees of `connect`                            |
| [P3396R1](https://wg21.link/P3396R1?utm_source=chatgpt.com)   | `std::execution` Wording Fixes                | Corrections to the standard wording                          |
| [P3433R1](https://wg21.link/P3433R1?utm_source=chatgpt.com)   | Allocator Support for Operation States        | Memory allocation management for Operation States            |
| [P3481R5](https://wg21.link/P3481R5?utm_source=chatgpt.com)   | `std::execution::bulk()` Issues               | Bulk Execution issues and refinements                        |
| [P3570R2](https://wg21.link/P3570R2?utm_source=chatgpt.com)   | Optional Variants in Sender/Receiver          | The relationship between Optional and Variant and Completion |
| [P3682R0](https://wg21.link/P3682R0?utm_source=chatgpt.com)   | Remove `std::execution::split`                | Proposal to examine and remove Split                         |
| [P3887R1](https://wg21.link/P3887R1?utm_source=chatgpt.com)   | Make `when_all` A Ronseal Algorithm           | Refinements and clarification of `when_all` behavior         |

An important point is that these proposals are not all of the same nature. Some introduce new capabilities, some address design problems, and others propose removing or changing previously existing capabilities.

In particular, P3682R0 demonstrates that studying early versions of P2300 without examining subsequent changes can lead to using APIs that are not present in the final design.

To follow standardization progress and subsequent changes, the [official WG21 paper index](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/?utm_source=chatgpt.com) is also useful.

## **Conclusion**

The Execution Control Library in C++26 represents an important evolution in the way asynchronous and concurrent systems are designed and implemented.

Its primary achievement is providing a general model for describing, composing, scheduling, and managing asynchronous operations.

In this model:

- A Sender is responsible for describing an operation.
- A Receiver is responsible for receiving results and providing an Execution Environment.
- An Operation State stores the information required to execute an operation.
- A Scheduler determines where an operation executes.
- Completion Signatures describe the success, error, and cancellation channels.
- Sender Adaptors make it possible to construct complex Task Graphs.
- The Execution Environment transfers execution-related information between different components.
- Asynchronous Scopes help manage the lifetime and relationships of child operations.

The most important advantage of this architecture is the separation of computational logic from the underlying execution infrastructure.

Instead of requiring programmers to work directly with threads, mutexes, callbacks, and queues throughout the application, they can define operations as Senders and delegate their execution strategy to Schedulers and Execution Resources.

However, this library does not replace every existing tool. For example, Coroutines remain extremely useful for expressing asynchronous logic, and `std::future` is still appropriate for simple scenarios.

But when dealing with complex Task Graphs, Parallel Processing, Cancellation, resource management, and transfers between different Execution Contexts, the Sender/Receiver model provides significantly more extensive capabilities.

**Final Note:** For a professional C++ developer, learning Execution Control is not simply about learning a few new APIs. It is about understanding a new model for designing Concurrent and Asynchronous systems that can serve as the foundation for many future C++ libraries and infrastructure components.

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>