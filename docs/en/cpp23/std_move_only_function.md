<div align="center">

[🇺🇸 English](./std_move_only_function.md) | [🇮🇷 فارسی](../../fa/cpp23/std_move_only_function.md)

</div>

---

# Introduction to std::move_only_function in C++23

## Introduction

One of the important capabilities of the C++ standard library is the ability to store and invoke Callable objects through a common interface. For example, `std::function`, introduced in C++11, allows us to store different types of Callables, such as Function Pointers, Lambda Expressions, and Function Objects, in a variable with a fixed type.

However, `std::function` has an important limitation: **the Callable stored inside it must be copyable.**

This limitation can become problematic in many modern C++ scenarios, particularly when a Lambda or Function Object owns resources that cannot be copied.

For example, consider a Lambda that owns a `std::unique_ptr` through Move Capture:

```
#include <functional>
#include <memory>

int main() {
    auto task = [ptr = std::make_unique<int>(42)]() {
        return *ptr;
    };

    // Error: The lambda is not copy-constructible.
    // std::function<int()> function = std::move(task);
}
```

In this example, the Lambda is not copyable because it contains a `std::unique_ptr`. Consequently, we cannot store it inside `std::function`.

To address this problem, C++23 introduced `std::move_only_function` to the standard library.

This class is a Type-Erased Callable Wrapper that, unlike `std::function`, does not require the stored Callable to be Copy-Constructible.

In other words, it allows us to store Callables that support Move semantics but cannot be copied.

```
#include <functional>
#include <memory>
#include <iostream>

int main() {
    auto task = [ptr = std::make_unique<int>(42)]() {
        return *ptr;
    };

    std::move_only_function<int()> function = std::move(task);

    std::cout << function() << '\n';
}
```

**Output:**

```
42
```

In this example, the Lambda is stored inside `std::move_only_function` without being copied.

This capability is particularly useful in Task Systems, Callback Systems, Event Systems, Asynchronous Programming, and systems that rely on Ownership.

## Understanding Type Erasure in std::move_only_function

To better understand this class, we should first become familiar with the concept of Type Erasure.

Suppose we have several different Callables:

```
auto first = []() {
    return 10;
};

auto second = [](int value) {
    return value * 2;
};

struct Calculator {
    int operator()() const {
        return 100;
    }
};
```

Each of these Callables has a different type.

Even two Lambda Expressions written identically do not have the same type, because every Lambda has its own unique Closure Type.

Under normal circumstances, if we want to store these Callables in a variable with a fixed type, we encounter a problem.

This is where Type Erasure becomes useful.

Type Erasure allows us to hide the actual type of an Object behind a common interface.

For example:

```
std::move_only_function<int()> task;
```

This variable can store different Callable types, provided they are compatible with the specified Signature.

In this case, the actual type of the Callable does not matter. What matters is that it can be constructed inside the Wrapper and invoked using the expected Signature.

### General Implementation Concept

Conceptually, we can divide the internal structure of such a Wrapper into three parts:

- **Storage:** A space for storing the actual Callable.
- **Invocation:** A mechanism for invoking the Callable without knowing its actual type.
- **Management:** A mechanism for managing the Callable's Lifetime, destruction, and transfer.

This is a conceptual model of the design. The C++ standard does not require implementations to use exactly this structure.

Different implementations can use different techniques, such as Virtual Dispatch, Function Pointers, or Type Erasure based on an operation table.

The important point is that all these implementation details are hidden from the user.

## Differences Between std::move_only_function and std::function

Both classes are designed to store different Callables through a common interface, but they have several important differences.

| Feature                          | `std::function`                 | `std::move_only_function` |
| -------------------------------- | ------------------------------- | ------------------------- |
| Introduced                       | C++11                           | C++23                     |
| Type Erasure                     | Yes                             | Yes                       |
| Copy Construction                | Yes                             | No                        |
| Move Construction                | Yes                             | Yes                       |
| Copy Assignment                  | Yes                             | No                        |
| Move Assignment                  | Yes                             | Yes                       |
| Supports Move-Only Callables     | No                              | Yes                       |
| Supports `const` in Signature    | No                              | Yes                       |
| Supports Ref Qualifiers          | No                              | Yes                       |
| Supports `noexcept` in Signature | No                              | Yes                       |
| Empty-state checking             | Yes                             | Yes                       |
| Invoking an empty Wrapper        | Throws `std::bad_function_call` | Undefined Behavior        |

### Difference in Copyability

The most important difference between these two classes is their Copyability.

`std::function` must be able to copy its stored Callable. Therefore, the Callable must be Copy-Constructible.

`std::move_only_function` does not have this restriction.

```
#include <functional>
#include <memory>

int main() {
    auto task = [ptr = std::make_unique<int>(100)]() {
        return *ptr;
    };

    std::move_only_function<int()> first = std::move(task);

    // Move construction
    std::move_only_function<int()> second = std::move(first);

    // Copy construction is not supported.
    // std::move_only_function<int()> third = second;
}
```

In this example, ownership of the Callable is transferred from `first` to `second`.

Note that moving the Wrapper does not mean copying the Callable.

### Difference in Const Correctness

One of the design issues with the older `std::function` is related to how it handles `const`.

For example:

```
#include <functional>

int main() {
    std::function<int()> function = [value = 0]() mutable {
        return ++value;
    };

    const auto& reference = function;

    int result = reference();
}
```

Although `function` is invoked through a const Reference, the internal state of the Lambda can still be modified.

This behavior occurs because making the Wrapper itself `const` does not necessarily make the stored Callable `const`.

In `std::move_only_function`, this issue is addressed by supporting `const` in the Function Signature.

```
#include <functional>

int main() {
    auto task = [value = 10]() mutable {
        return ++value;
    };

    // Error: A mutable lambda cannot be invoked as const.
    // std::move_only_function<int() const> function = std::move(task);

    std::move_only_function<int()> function = std::move(task);
}
```

Here, the Signature determines which qualifiers must be supported by the Callable.

We will examine this in more detail in the following sections.

## Understanding the Template Structure

The `std::move_only_function` class is defined in the following Header:

```
#include <functional>
```

Its general template declaration looks like this:

```
template<class... S>
class move_only_function;
```

This Template cannot be used directly. Instead, it provides a collection of Partial Specializations for different Signatures.

The general form of a Signature is:

```
std::move_only_function<R(Args...)>
```

The components of this Signature are:

- `R`: The type of value returned by the Callable.
- `Args...`: The types of parameters accepted by the Callable.

For example:

```
std::move_only_function<void()> task;

std::move_only_function<int(int)> calculator;

std::move_only_function<bool(const std::string&)> validator;

std::move_only_function<std::string(int, double)> formatter;
```

In the first example, the Callable takes no parameters and returns no value.

In the second example, it accepts an `int` and returns an `int`.

An important point is that the specified Signature must be compatible with the Callable being stored.

## Constructing and Initializing a Wrapper

The `std::move_only_function` class provides several Constructors, each serving a specific purpose.

### Constructing an Empty Wrapper

We can construct a Wrapper without a Callable:

```
#include <functional>

int main() {
    std::move_only_function<void()> task;

    if (!task) {
        // The wrapper is empty.
    }
}
```

We can also use `nullptr`:

```
std::move_only_function<void()> task = nullptr;
```

In both cases, the Wrapper will be empty.

### Initializing with a Lambda

The most common way to use this class is to store a Lambda:

```
#include <functional>
#include <iostream>

int main() {
    std::move_only_function<void()> task = []() {
        std::cout << "Task executed\n";
    };

    task();
}
```

**Output:**

```
Task executed
```

### Initializing with a Function Object

There is no restriction to using Lambda Expressions. Any compatible Callable can be stored.

```
#include <functional>
#include <iostream>

class Printer {
public:
    void operator()(int value) const {
        std::cout << value << '\n';
    }
};

int main() {
    std::move_only_function<void(int)> printer = Printer{};

    printer(100);
}
```

**Output:**

```
100
```

### Initializing with a Function Pointer

This class also supports Function Pointers:

```
#include <functional>
#include <iostream>

void printMessage() {
    std::cout << "Hello\n";
}

int main() {
    std::move_only_function<void()> task = printMessage;

    task();
}
```

### Initializing with a Member Function Pointer

A Member Function Pointer can also be stored:

```
#include <functional>
#include <iostream>

class Calculator {
public:
    int add(int a, int b) const {
        return a + b;
    }
};

int main() {
    Calculator calculator;

    std::move_only_function<int(const Calculator&, int, int)> task =
        &Calculator::add;

    std::cout << task(calculator, 10, 20) << '\n';
}
```

**Output:**

```
30
```

In this example, the Wrapper stores a Member Function Pointer and invokes it through the `INVOKE` mechanism.

## Working with Move-Only Callables

One of the most important use cases for `std::move_only_function` is storing Callables that cannot be copied because they own Move-Only resources.

### Using std::unique_ptr

Suppose we want to create a Task that owns a resource.

```
#include <functional>
#include <memory>
#include <iostream>

int main() {
    auto task = [resource = std::make_unique<int>(500)]() {
        std::cout << *resource << '\n';
    };

    std::move_only_function<void()> function = std::move(task);

    function();
}
```

In this example:

- The Lambda owns a `std::unique_ptr`.
- Consequently, the Lambda cannot be copied.
- Using `std::move`, ownership of the Lambda is transferred to the Wrapper.
- The Wrapper stores the Lambda without needing to copy it.

This is precisely the problem that `std::move_only_function` was designed to solve.

### Using std::packaged_task

A more practical example is combining this class with `std::packaged_task`.

The `std::packaged_task` class is not copyable, so it must be transferred using Move semantics.

```
#include <functional>
#include <future>
#include <iostream>
#include <utility>

int main() {
    std::packaged_task<int()> packagedTask([] {
        return 42;
    });

    std::future<int> result = packagedTask.get_future();

    auto task = [task = std::move(packagedTask)]() mutable {
        task();
    };

    std::move_only_function<void()> function = std::move(task);

    function();

    std::cout << result.get() << '\n';
}
```

**Output:**

```
42
```

In this example, `std::move_only_function` acts as a general-purpose Wrapper for storing the Task.

This capability is particularly useful when designing Asynchronous and Task Scheduling systems.

## Understanding Qualifiers in the Signature

One of the important advantages of `std::move_only_function` over `std::function` is its support for different qualifiers in the Signature.

These qualifiers determine the conditions under which the stored Callable can be invoked.

The three main groups of qualifiers are:

- `const`
- `&` and `&&`
- `noexcept`

Combining these qualifiers allows us to define a more precise contract for a Callable.

### Understanding const in the Signature

Suppose we want a Wrapper to accept only Callables that can be invoked through a const Object.

We can use `const` for this purpose:

```
std::move_only_function<int() const> task;
```

Now, the stored Callable must be invocable through a const Object.

For example:

```
#include <functional>
#include <iostream>

int main() {
    std::move_only_function<int() const> task =
        [value = 100]() {
            return value;
        };

    const auto& reference = task;

    std::cout << reference() << '\n';
}
```

**Output:**

```
100
```

However, if the Lambda is `mutable`, it can no longer be stored in such a Wrapper:

```
auto task = [value = 0]() mutable {
    return ++value;
};

// Error: The callable cannot be invoked through a const object.
// std::move_only_function<int() const> function = std::move(task);
```

The reason is that `mutable` causes the Lambda's `operator()` to be defined as non-`const`.

Consequently, the Callable is incompatible with the expected Signature.

### Understanding Ref Qualifiers

In C++, we can use Ref Qualifiers for Member Functions.

These qualifiers determine whether a function can be invoked only through an Lvalue or an Rvalue.

For example:

```
struct Task {
    void operator()() & {
    }

    void operator()() && {
    }
};
```

In this example:

- The first overload can only be invoked through an Lvalue.
- The second overload can only be invoked through an Rvalue.

The `std::move_only_function` class uses the same concept to control how a Callable is invoked.

#### Using &

```
std::move_only_function<void() &> task;
```

This Signature specifies that the Callable must be invocable through an Lvalue.

```
#include <functional>
#include <iostream>

int main() {
    std::move_only_function<void() &> task = [] {
        std::cout << "Lvalue invocation\n";
    };

    task();

    // Error: An rvalue-qualified invocation is not available.
    // std::move(task)();
}
```

#### Using &&

```
std::move_only_function<void() &&> task;
```

This Signature specifies that the Callable must be invocable through an Rvalue.

```
#include <functional>
#include <iostream>

int main() {
    std::move_only_function<void() &&> task = [] {
        std::cout << "Rvalue invocation\n";
    };

    std::move(task)();
}
```

**Output:**

```
Rvalue invocation
```

An important point is that `&&` in this Signature does not mean that ownership of the Wrapper is transferred.

This qualifier only specifies the Value Category used when invoking the Callable.

Also, invoking a Wrapper with `&&` does not necessarily consume the Callable. That depends on the behavior of the Callable itself.

### Behavior of a Signature Without a Ref Qualifier

When no Ref Qualifier is specified in the Signature, the behavior is slightly different.

For example:

```
std::move_only_function<void()> task;
```

In this case, the Callable must be invocable through both an Lvalue and an Rvalue.

In fact, for a Signature without a Ref Qualifier, the standard specifies that the Callable is invoked as an Lvalue.

Therefore, a Callable that only provides `operator() &&` cannot be stored in a Wrapper without a Ref Qualifier.

This distinction is important when designing Stateful Function Objects.

### Understanding noexcept in the Signature

The `noexcept` keyword specifies that invoking the Callable must not throw an Exception.

For example:

```
std::move_only_function<void() noexcept> task;
```

This Wrapper only accepts Callables whose invocation is guaranteed not to throw an Exception according to the specified Signature.

```
#include <functional>
#include <iostream>

int main() {
    std::move_only_function<void() noexcept> task = []() noexcept {
        std::cout << "No exception\n";
    };

    task();
}
```

However, the following code is invalid:

```
auto task = []() {
    throw 10;
};

// Error: The callable is not nothrow-invocable.
// std::move_only_function<void() noexcept> function = task;
```

Even if the Callable never actually throws an Exception, the absence of `noexcept` in its function Signature means there is no standard guarantee that it will not throw.

Therefore, such a Callable is not suitable for a Signature containing `noexcept`.

**Important:** Having `noexcept` in the Signature establishes a real contract, not merely an optimization.

If a function invoked under a `noexcept` contract throws an Exception, the program terminates through `std::terminate`.

### Combining Qualifiers

Different qualifiers can be combined.

For example:

```
std::move_only_function<void() const & noexcept> task;
```

This Signature means:

- The Callable must be invocable through a const Object.
- Invocation must take place through an Lvalue.
- Invocation must not throw an Exception.

Some additional examples:

```
std::move_only_function<int() const> first;

std::move_only_function<void() &> second;

std::move_only_function<void() && noexcept> third;

std::move_only_function<bool(int) const & noexcept> fourth;
```

Overall, `std::move_only_function` supports all combinations of the following qualifiers:

| Qualifier    | Purpose                                               |
| ------------ | ----------------------------------------------------- |
| No qualifier | Invocation through an Lvalue                          |
| `const`      | Invocation through a const Lvalue                     |
| `&`          | Restrict invocation to Lvalues                        |
| `const &`    | Restrict invocation to const Lvalues                  |
| `&&`         | Restrict invocation to Rvalues                        |
| `const &&`   | Restrict invocation to const Rvalues                  |
| `noexcept`   | Guarantee that invocation does not throw              |
| Combinations | Control multiple invocation conditions simultaneously |

Note that `volatile` is not among the supported qualifiers of this class.

## Advanced Constructors with std::in_place_type

In addition to its regular Constructors, this class provides two Constructors based on `std::in_place_type`.

These Constructors are useful when we want to construct a Callable directly inside the Wrapper.

### Using a Regular Constructor

Under normal circumstances, we first construct the Callable and then transfer it to the Wrapper:

```
auto task = [value = 100]() {
    return value;
};

std::move_only_function<int()> function = std::move(task);
```

In this case, the Lambda is constructed first, and then the Wrapper is initialized from it.

### Using std::in_place_type

Using `std::in_place_type`, we can specify the Callable's type and directly invoke its Constructor with the required arguments.

```
#include <functional>
#include <iostream>

class Calculator {
public:
    explicit Calculator(int value)
        : value_(value) {
    }

    int operator()() const {
        return value_ * 2;
    }

private:
    int value_;
};

int main() {
    std::move_only_function<int()> function(
        std::in_place_type<Calculator>,
        50
    );

    std::cout << function() << '\n';
}
```

**Output:**

```
100
```

In this example, the Wrapper directly constructs an Object of type `Calculator` and stores it as the Callable.

The advantage of this approach is that we do not need to construct a temporary Object and then transfer it to the Wrapper.

### Supporting Non-Movable Callables

One interesting aspect of `std::move_only_function` is that the stored Callable does not necessarily have to be Move-Constructible.

To understand this, consider the following class:

```
class ImmovableTask {
public:
    explicit ImmovableTask(int value)
        : value_(value) {
    }

    ImmovableTask(const ImmovableTask&) = delete;
    ImmovableTask(ImmovableTask&&) = delete;

    void operator()() const {
        std::cout << value_ << '\n';
    }

private:
    int value_;
};
```

This class supports neither Copy nor Move operations.

Nevertheless, we can construct it directly inside `std::move_only_function`:

```
#include <functional>
#include <iostream>

int main() {
    std::move_only_function<void()> task(
        std::in_place_type<ImmovableTask>,
        100
    );

    task();
}
```

**Output:**

```
100
```

This capability is possible because moving the Wrapper is different from moving the Callable stored inside it.

When the Wrapper is moved, it must transfer ownership and access to the Callable. However, the standard does not require the Callable itself to be Move-Constructible.

For such Callables, an implementation can use suitable Storage that allows the Wrapper to be transferred without moving the actual Object.

This is an implementation detail, and the standard does not specify the exact storage mechanism.

**Note:** Using `std::in_place_type` to construct such Objects directly is particularly important because we cannot first construct a non-movable Object and then transfer it to the Wrapper using the regular Constructor.

## Managing the Empty State

Like `std::function`, the `std::move_only_function` class can also be in an Empty state.

We can use `operator bool` to check this condition.

```
#include <functional>
#include <iostream>

int main() {
    std::move_only_function<void()> task;

    if (task) {
        task();
    } else {
        std::cout << "Task is empty\n";
    }
}
```

**Output:**

```
Task is empty
```

We can also compare it with `nullptr`:

```
std::move_only_function<void()> task;

if (task == nullptr) {
    // The wrapper is empty.
}
```

### The Danger of Invoking an Empty Wrapper

One of the most important behavioral differences between `std::move_only_function` and `std::function` concerns invoking an empty Wrapper.

In `std::function`, invoking an empty Object throws `std::bad_function_call`.

However, invoking an empty `std::move_only_function` results in Undefined Behavior.

For example:

```
std::move_only_function<void()> task;

// Undefined Behavior
task();
```

Therefore, before invoking it, we must make sure that the Wrapper contains a Callable.

```
if (task) {
    task();
}
```

This difference is important when designing APIs.

If a Wrapper can be empty under certain conditions, we should explicitly handle that state.

## Managing Ownership with Move Semantics

Since `std::move_only_function` is a Move-Only type, its ownership is managed through Move Semantics.

### Transferring a Wrapper to Another Wrapper

```
#include <functional>
#include <iostream>

int main() {
    std::move_only_function<void()> first = [] {
        std::cout << "Hello\n";
    };

    std::move_only_function<void()> second = std::move(first);

    if (!first) {
        std::cout << "First is empty\n";
    }

    if (second) {
        second();
    }
}
```

**Output:**

```
First is empty
Hello
```

After Move Construction, the destination Wrapper owns the Callable.

The source Wrapper remains in a valid but unspecified state. In this example, the practical result is that the source Wrapper becomes empty.

### Transferring with Move Assignment

In addition to Move Construction, we can also use Move Assignment:

```
std::move_only_function<void()> first = [] {
    std::cout << "First\n";
};

std::move_only_function<void()> second;

second = std::move(first);
```

In this case, the previous Callable stored in `second`, if any, is destroyed, and ownership of the Callable stored in `first` is transferred to it.

### Clearing the Callable

We can remove the stored Callable by assigning `nullptr`:

```
std::move_only_function<void()> task = [] {
    std::cout << "Hello\n";
};

task = nullptr;
```

We can also directly replace the existing Callable with a new one:

```
task = [] {
    std::cout << "New task\n";
};
```

In this case, the previous Callable is destroyed and replaced by the new one.

## Understanding Swap

The `std::move_only_function` class provides a Member Function named `swap`.

This function exchanges the contents of two Wrappers.

```
#include <functional>
#include <iostream>

int main() {
    std::move_only_function<void()> first = [] {
        std::cout << "First\n";
    };

    std::move_only_function<void()> second = [] {
        std::cout << "Second\n";
    };

    first.swap(second);

    first();
    second();
}
```

**Output:**

```
Second
First
```

We can also use the standard `std::swap` overload:

```
std::swap(first, second);
```

The Swap operation is performed without throwing Exceptions.

This capability is useful in resource-management algorithms and Containers that require their elements to be exchanged.

## Understanding Storage and Small Object Optimization

One important aspect of designing Function Wrappers is how the Callable is stored.

In general, an implementation of a Wrapper can store a Callable in two ways:

- Store it directly inside the Wrapper's own memory.
- Store it in Dynamic memory and keep a Pointer to it.

The first approach is commonly known as Small Object Optimization, or SOO.

### Understanding Small Object Optimization

Suppose we have a very small Lambda:

```
auto task = [] {
    return 42;
};
```

Since this Lambda has no Captures, its Object size is typically very small.

An implementation can store such Callables directly inside the Wrapper's internal storage, avoiding Dynamic Allocation.

However, if a Callable is larger, the implementation may need to store it in Dynamic memory.

For example:

```
auto task = [data = std::array<int, 1000>{}] {
    return data[0];
};
```

This Lambda requires more storage because it contains a large Array.

### Is Small Object Optimization Guaranteed?

The standard allows implementations to use Small Object Optimization, but it does not specify the size of the internal Buffer or its exact threshold.

However, there is an important requirement in the standard:

An implementation must support Small Object Optimization for Function Pointers and specializations of `std::reference_wrapper`.

For other types that are to be stored using this optimization, the condition `std::is_nothrow_move_constructible_v<T>` must also be satisfied.

Therefore, we cannot conclude that a Callable will be stored without Dynamic Allocation merely because its size is small.

**Important:** If Performance is critical to your system, do not assume that every small Callable is stored without Dynamic Allocation. The exact Storage behavior depends on the Standard Library implementation.

## Understanding Ownership and References in Callables

One important consideration when using `std::move_only_function` is understanding the difference between storing a Callable as an Owned Object and storing it through a Reference.

Under normal circumstances, the Wrapper constructs an independent Object from the Callable and takes ownership of it.

However, we can also use `std::ref` to make the Wrapper hold a Reference to an existing Callable.

```
#include <functional>
#include <iostream>

int main() {
    auto task = [] {
        std::cout << "Executed\n";
    };

    std::move_only_function<void()> function = std::ref(task);

    function();
}
```

In this example, the Wrapper does not own the Lambda. Instead, it stores a `std::reference_wrapper` that refers to the original Lambda.

This has several important consequences:

- The Lambda's Lifetime must exceed the Wrapper's Lifetime.
- Destroying the Wrapper does not destroy the original Lambda.
- Changes to the original Lambda can be observed through the Reference.
- If the Lambda is destroyed before the Wrapper, using the Wrapper can result in Undefined Behavior.

Therefore, when designing systems in which Ownership is important, we must carefully choose between these two approaches.

## Practical Applications of std::move_only_function

Now that we have examined the main capabilities of this class, let's look at some practical applications.

### Designing a Task Queue

One important application of this class is storing different Tasks in a Queue.

Suppose we have a Task Queue that needs to store different types of Tasks.

Some Tasks may be simple Lambdas, while others may own Move-Only resources.

Using `std::function` in such situations introduces a limitation.

However, with `std::move_only_function`, we can store all these Tasks in a common Container.

```
#include <functional>
#include <memory>
#include <queue>
#include <iostream>

int main() {
    std::queue<std::move_only_function<void()>> tasks;

    tasks.push([] {
        std::cout << "Simple task\n";
    });

    tasks.push([resource = std::make_unique<int>(100)] {
        std::cout << *resource << '\n';
    });

    tasks.push([] {
        std::cout << "Another task\n";
    });

    while (!tasks.empty()) {
        auto task = std::move(tasks.front());

        tasks.pop();

        task();
    }
}
```

**Output:**

```
Simple task
100
Another task
```

In this example, the Queue can store Tasks with different types.

One of the Tasks also contains a `std::unique_ptr` and cannot be copied.

By using `std::move_only_function`, we no longer require Tasks to be Copyable.

### Designing an Event System

When designing Event Systems, we often need to store different Callbacks in a Container.

For example:

```
#include <functional>
#include <vector>
#include <memory>
#include <iostream>

class EventSystem {
public:
    void subscribe(std::move_only_function<void()> callback) {
        callbacks_.push_back(std::move(callback));
    }

    void publish() {
        for (auto& callback : callbacks_) {
            callback();
        }
    }

private:
    std::vector<std::move_only_function<void()>> callbacks_;
};

int main() {
    EventSystem events;

    events.subscribe([] {
        std::cout << "First callback\n";
    });

    events.subscribe([resource = std::make_unique<int>(200)] {
        std::cout << *resource << '\n';
    });

    events.publish();
}
```

**Output:**

```
First callback
200
```

In this design, the Event System owns the registered Callbacks.

Therefore, ownership is transferred to the system when a Callback is registered.

This pattern is particularly useful when designing Callback Registries and Event-Driven Systems.

However, a real-world Event System must also independently address concerns such as Unsubscribe, Lifetime management, Thread Safety, and preventing calls to destroyed Callbacks.

### Designing a State Machine

Another application of this class is storing different behaviors in a State Machine.

Suppose each State has its own behavior, and we want to store the behavior of the current State as a Callable.

```
#include <functional>
#include <iostream>
#include <memory>

int main() {
    std::move_only_function<void()> currentState;

    currentState = [resource = std::make_unique<int>(10)] {
        std::cout << "State A: " << *resource << '\n';
    };

    currentState();

    currentState = [] {
        std::cout << "State B\n";
    };

    currentState();
}
```

**Output:**

```
State A: 10
State B
```

In this example, we can manage the behavior of the current State without having to create a Class Hierarchy.

However, for more complex State Machines, `std::variant`, Polymorphic classes, or other Design Patterns may be more appropriate choices.

## Comparison with Other Callable Wrappers

C++ provides several tools for storing and transferring Callables.

Choosing the right one depends on the requirements of the design.

### Comparison with std::function

The `std::function` class is suitable when we need a Callable Wrapper that supports Copy operations.

In contrast, `std::move_only_function` is designed for scenarios in which a Callable may be Move-Only or we want the Wrapper to have exclusive ownership.

For example:

```
std::function<void()> copyableTask;

std::move_only_function<void()> moveOnlyTask;
```

If there is no need to copy the Wrapper or its Callable, `std::move_only_function` is generally a more suitable choice.

However, if we need to copy a Callback between multiple independent parts of a program, `std::function` may be the appropriate choice.

### Comparison with std::function_ref in C++26

In C++26, `std::function_ref` was added to the standard library.

Its main difference from the previous two classes is Ownership.

The `std::function_ref` class is a Non-Owning Callable Wrapper.

This means it does not take ownership of the Callable. Instead, it provides a common interface for invoking an existing Callable.

For example:

```
#include <functional>

void execute(std::function_ref<void()> callback) {
    callback();
}

int main() {
    auto task = [] {
    };

    execute(task);
}
```

In this example, the `execute` function does not own the Lambda.

Therefore, the Callable's Lifetime must remain valid throughout its use.

Overall comparison:

| Feature                               | `std::function` | `std::move_only_function`                | `std::function_ref` |
| ------------------------------------- | --------------- | ---------------------------------------- | ------------------- |
| Introduced                            | C++11           | C++23                                    | C++26               |
| Type Erasure                          | Yes             | Yes                                      | Yes                 |
| Ownership                             | Yes             | Yes                                      | No                  |
| Copyable Wrapper                      | Yes             | No                                       | Yes                 |
| Movable Wrapper                       | Yes             | Yes                                      | Yes                 |
| Supports Move-Only Callables          | No              | Yes                                      | Yes                 |
| Requires external Lifetime management | Generally no    | Generally no                             | Yes                 |
| Signature Qualifier support           | Limited         | Full within the standard's supported set | More limited        |

An important point is that the Copyability of `std::function_ref` does not mean that the original Callable is copied. Only the non-owning Wrapper is copied.

Also, `std::function_ref` is not designed for long-term storage of Callbacks whose Lifetimes are independent of the original Callable.

### Comparison with Template Parameters

Sometimes we do not need Type Erasure at all.

For example, we can design a function as a Template:

```
template<typename F>
void execute(F&& callback) {
    callback();
}
```

In this case, the actual type of the Callable is known at Compile Time.

Advantages of this approach include:

- Invocation can generally be inlined.
- No Type Erasure is performed.
- It may have lower Runtime overhead.
- No Dynamic Allocation is required by a Callable Wrapper.

However, it has an important limitation: every Callable type results in a separate Template instantiation.

In contrast, `std::move_only_function` allows us to store different Callable types behind a single fixed type.

Therefore, choosing between these approaches depends on the system's architecture.

| Use Case                                                 | Suitable Choice           |
| -------------------------------------------------------- | ------------------------- |
| The actual Callable type is known at Compile Time        | Template                  |
| Different Callables must be stored under one common type | `std::move_only_function` |
| The Callable must be Copyable                            | `std::function`           |
| Only a non-owning Reference to a Callable is needed      | `std::function_ref`       |

## Limitations and Important Considerations

Despite its useful capabilities, `std::move_only_function` has limitations that must be considered when designing a system.

### No Support for Copy Operations

This class is intentionally not Copyable.

Therefore, it cannot be directly used in situations that require copying elements.

For example:

```
std::move_only_function<void()> first = [] {
};

// Error: Copy construction is deleted.
// auto second = first;
```

If we genuinely need multiple independent owners of a Callback, we should consider a different design.

For example, we can use `std::shared_ptr` to share ownership of a Callable:

```
#include <functional>
#include <memory>

int main() {
    auto task = std::make_shared<std::move_only_function<void()>>(
        [] {
        }
    );

    auto first = task;
    auto second = task;
}
```

In this example, the Wrapper itself remains Move-Only, but ownership is shared between multiple parts of the program through `std::shared_ptr`.

Of course, this approach also introduces the cost and complexity of managing Shared Ownership.

### Undefined Behavior When Empty

As explained earlier, invoking an empty Wrapper results in Undefined Behavior.

Therefore, we must not invoke it without checking its state.

### Type Erasure Overhead

Using Type Erasure may introduce costs such as:

- Indirect Function Calls
- Dynamic Memory Allocation
- Object-management complexity
- Reduced opportunities for Inlining

However, the extent of these costs depends on the Callable, its size, and the Standard Library implementation.

Therefore, we should not assume that `std::move_only_function` is always faster than `std::function`.

### No Direct Access to the Actual Callable Type

Unlike some custom Type Erasure utilities, this class does not provide a standard API for retrieving the actual type of the stored Callable.

For example, Member Functions such as `target_type()` and `target()`, which are available in `std::function`, are not provided by `std::move_only_function`.

This design decision helps simplify the interface and reduces its dependence on RTTI.

If your system needs to inspect the actual type of a Callback, you must manage that information separately in your own design.

### Lifetime Management with Reference Wrappers

If we store a Callable using `std::ref`, the Wrapper does not own the original Object.

Therefore, we must manage the Lifetime of that Object independently.

### Be Careful with Reference Return Types

If the Wrapper's Signature returns a Reference, the Callable must also provide a suitable Reference to return.

For example, the following code is invalid:

```
std::move_only_function<const int&()> task =
    [] {
        return 42;
    };
```

The reason is that the Lambda returns a temporary `int` value, whereas the Wrapper expects a Reference.

Therefore, a valid Reference to that temporary value cannot be provided.

This is an important consideration when designing Callbacks that return References.

## Thread Safety Considerations

The `std::move_only_function` class is not, by itself, a Thread-Safe mechanism for executing Callables.

For example, if multiple Threads invoke a shared Wrapper simultaneously, safety depends on the behavior of the stored Callable.

Also, if one Thread modifies or destroys a Wrapper while another Thread invokes it simultaneously, a Data Race may occur without proper Synchronization.

For example:

```
#include <functional>
#include <mutex>

class TaskManager {
public:
    void setTask(std::move_only_function<void()> task) {
        std::lock_guard lock(mutex_);

        task_ = std::move(task);
    }

    void execute() {
        std::move_only_function<void()> localTask;

        {
            std::lock_guard lock(mutex_);

            localTask = std::move(task_);
        }

        if (localTask) {
            localTask();
        }
    }

private:
    std::mutex mutex_;
    std::move_only_function<void()> task_;
};
```

In this example, operations that modify or transfer ownership of the Wrapper are protected by a Mutex.

An important point is that the Callback is executed outside the Lock's scope.

This design is generally better than invoking the Callback directly while holding the Lock, because the Callback may perform lengthy operations or call back into the same system.

However, this example is only a simple Synchronization pattern. The Thread Safety of the Callable itself must still be considered separately.

## Understanding the Feature-Test Macro

We can use a Feature-Test Macro to check whether the Standard Library supports `std::move_only_function`.

The name of this Macro is:

```
__cpp_lib_move_only_function
```

Its standardized value is:

```
202110L
```

We can check it in our code as follows:

```
#include <functional>

#if defined(__cpp_lib_move_only_function) && \
    __cpp_lib_move_only_function >= 202110L

    // std::move_only_function is available.

#endif
```

This Macro can also be checked through the `<version>` Header:

```
#include <version>

#ifdef __cpp_lib_move_only_function
    // Feature is supported.
#endif
```

Keep in mind that compiler support for a particular C++ standard version does not necessarily mean that every feature of that standard has been fully implemented in the accompanying Standard Library.

Therefore, it is better to check the support provided by the Standard Library in addition to the language version.

## Common Mistakes

There are several common mistakes when using `std::move_only_function` that we should avoid.

### Assuming That a Move-Only Wrapper Consumes the Callable When Invoked

This assumption is incorrect.

Being Move-Only simply means that the Wrapper itself cannot be copied.

For example:

```
std::move_only_function<void()> task = [] {
};

task();
task();
```

In this example, the Callable is invoked twice.

To consume a Callable during invocation, we must design the desired behavior into the Callable itself or use an appropriate Ref Qualifier.

### Assuming That && Transfers Ownership of the Wrapper

In the following Signature:

```
std::move_only_function<void() &&> task;
```

The `&&` is a Ref Qualifier that specifies that the Callable must be invoked through an Rvalue.

This is different from Move Construction or Move Assignment.

### Forgetting to Check Whether the Wrapper Is Empty

Invoking an empty Wrapper results in Undefined Behavior.

Therefore, if an empty state is possible in our program's logic, we must check its state before invoking it.

### Assuming That All Small Callables Are Stored Without Allocation

Small Object Optimization depends on the Implementation.

The size of a Callable alone is not sufficient to guarantee that no Dynamic Allocation will occur.

### Using std::ref Without Managing Lifetime

If the Wrapper only stores a Reference to a Callable, we must ensure that the original Object is not destroyed before we finish using the Wrapper.

### Using noexcept Without Checking the Callable

If the Signature contains `noexcept`, the Callable must genuinely be compatible with that contract.

We should not add this qualifier merely to reduce Runtime overhead without considering the Callable's actual behavior.

## Summary

The `std::move_only_function` class is one of the important C++23 Standard Library features for managing Callables.

It addresses many of the limitations of `std::function` in scenarios involving Move Semantics.

Its most important capabilities include:

- Supporting Move-Only Callables.
- Supporting Lambdas that contain `std::unique_ptr` or other non-copyable resources.
- Supporting `const` in Function Signatures.
- Supporting the `&` and `&&` Ref Qualifiers.
- Supporting `noexcept`.
- Allowing direct Callable construction through `std::in_place_type`.
- Supporting non-movable Callables through direct construction.
- Providing Type Erasure without requiring Copyability.

From a design perspective, `std::move_only_function` is suitable for systems in which exclusive ownership of a Callable is important and there is no need to copy Callbacks.

For example, it can be used in Task Queues, Event Systems, Callback Registries, and Asynchronous Programming.

However, if we need to copy Callables, `std::function` remains an appropriate choice.

If we only need a non-owning Reference to a Callable, `std::function_ref` in C++26 may be a better choice.

Ultimately, choosing between these tools should depend on Ownership, Lifetime, Performance, and the overall architecture of the system.

---

## References and Further Reading

- [cppreference - std::move_only_function](https://en.cppreference.com/w/cpp/utility/functional/move_only_function)
- [WG21 - P0288R9: move_only_function](https://www.open-std.org/JTC1/SC22/WG21/docs/papers/2021/p0288r9.html)
- [cppreference - std::function](https://en.cppreference.com/w/cpp/utility/functional/function)
- [cppreference - std::function_ref](https://en.cppreference.com/w/cpp/utility/functional/function_ref)
- [cppreference - std::in_place_type](https://en.cppreference.com/w/cpp/utility/in_place)
- [cppreference - Compiler Support for C++23](https://en.cppreference.com/w/cpp/compiler_support/23)

Correct the C++23 technical inaccuraciesStandardize inconsistent technical capitalization

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>