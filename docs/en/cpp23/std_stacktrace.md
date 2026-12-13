<div align="center">

[🇺🇸 English](./std_stacktrace.md) | [🇮🇷 فارسی](../../fa/cpp23/std_stacktrace.md)

</div>

---

# Introduction to std::stacktrace in C++23

## Introduction

One of the major challenges in developing large software systems is identifying the origin of errors that occur at runtime. Sometimes a program stops executing inside a function or throws an exception, but it is not immediately clear which sequence of function calls led to that point.

Consider the following example:

```
void functionC()
{
    throw std::runtime_error("Something went wrong");
}

void functionB()
{
    functionC();
}

void functionA()
{
    functionB();
}

int main()
{
    functionA();
}
```

In this example, the error occurs inside `functionC`. However, to reach that function, the program first executes `main`, then `functionA`, and finally `functionB`.

Knowing the exact line where an error occurs is not always sufficient to identify its root cause. Sometimes, we need to understand which functions were called and in what order the program reached that point.

C++23 introduces a standard library facility called `std::stacktrace`, specifically designed for this purpose.

It allows us to capture a snapshot of the function call sequence (Call Stack) at runtime.

Using this facility, we can obtain information such as:

- The functions currently present in the execution path.
- The order in which functions were called.
- Source file and line number information, when supported and available.
- Descriptions associated with individual stack frames.
- A portion of the program's execution path relevant to diagnosing an error.

It is important to understand that `std::stacktrace` is a C++23 Standard Library feature, not a new C++ language feature or a new language construct.

---

## Understanding Call Stack and Stack Trace

Before examining the API, it is useful to distinguish between two concepts: Call Stack and Stack Trace.

### Understanding Call Stack

When one function calls another, the information required to resume execution must be preserved.

Consider the following example:

```
void third()
{
    // Current execution
}

void second()
{
    third();
}

void first()
{
    second();
}

int main()
{
    first();
}
```

While `third` is executing, the function call sequence can be conceptually represented as follows:

```
main()
  |
  +-- first()
        |
        +-- second()
              |
              +-- third()
```

This sequence represents part of the program's execution state and is commonly referred to as the Call Stack.

Whenever a function is called, information such as the return address and other execution-related data is typically maintained on the stack.

The exact implementation details of the Call Stack, however, depend on the ABI, processor architecture, compiler, and operating system.

### Understanding Stack Trace

The term Stack Trace refers to a representation or record of the function call sequence at a particular moment during program execution.

For example, a Stack Trace might look like this:

```
0# third() in application.exe
1# second() in application.exe
2# first() in application.exe
3# main() in application.exe
```

This is only an illustrative example. The actual output format depends on the Standard Library implementation and the capabilities of the underlying platform.

In other words:

- Call Stack refers to the structure and state of function calls during program execution.
- Stack Trace represents a snapshot of that state for purposes such as debugging and diagnostics.

The `std::stacktrace` library provides a standard way to capture such a snapshot.

---

## Introducing the std::stacktrace Library

To use this facility, include the following header:

```
#include <stacktrace>
```

This header is available starting with C++23.

The main components of this library include:

| Name                    | Purpose                                        |
| ----------------------- | ---------------------------------------------- |
| `std::stacktrace_entry` | Represents an individual Stack Trace entry     |
| `std::basic_stacktrace` | Stores a collection of Stack Trace entries     |
| `std::stacktrace`       | A convenient alias using the default allocator |
| `std::pmr::stacktrace`  | A convenient alias using a PMR allocator       |
| `std::to_string`        | Converts a Stack Trace into a `std::string`    |
| `std::operator<<`       | Writes a Stack Trace to an output stream       |

Let's examine each of these components.

---

## Introducing std::stacktrace_entry

The `std::stacktrace_entry` class represents an individual evaluation in a Stack Trace.

In simple terms, each entry stores information associated with a particular point in the program's execution sequence.

For example, suppose a Stack Trace contains the following information:

```
0# functionC()
1# functionB()
2# functionA()
3# main()
```

Each of these entries can be represented by an object of type `std::stacktrace_entry`.

This class is defined in the following header:

```
#include <stacktrace>
```

### Important stacktrace_entry Member Functions

This class provides several member functions for examining information associated with an individual entry.

#### Examining description

The `description()` member function returns a description of the corresponding entry.

```
#include <iostream>
#include <stacktrace>

void printEntry(const std::stacktrace_entry& entry)
{
    std::cout << entry.description() << '\n';
}
```

The return type of this function is `std::string`.

Keep in mind that the exact description depends on the implementation. You should not expect all compilers to produce identical output.

#### Examining source_file

The `source_file()` member function returns the name of the source file associated with the corresponding evaluation.

```
void printSourceFile(const std::stacktrace_entry& entry)
{
    std::cout << entry.source_file() << '\n';
}
```

The return type of this function is `std::string`.

If source file information is unavailable, an empty string may be returned.

#### Examining source_line

The `source_line()` member function returns the source line number associated with the corresponding evaluation.

```
void printSourceLine(const std::stacktrace_entry& entry)
{
    std::cout << entry.source_line() << '\n';
}
```

Its return type is `std::uint_least32_t`.

If line number information is unavailable, zero may be returned.

Therefore, you should not assume that every entry necessarily contains a valid source line number.

#### Examining operator bool

The `std::stacktrace_entry` class provides an explicit conversion operator to `bool`.

This operator indicates whether the entry is empty or non-empty.

```
void inspectEntry(const std::stacktrace_entry& entry)
{
    if (entry)
    {
        std::cout << entry.description() << '\n';
    }
    else
    {
        std::cout << "Empty stacktrace entry\n";
    }
}
```

In other words:

- `true` indicates a non-empty entry.
- `false` indicates an empty entry.

The default constructor of `std::stacktrace_entry` creates an empty entry.

```
std::stacktrace_entry entry;

if (!entry)
{
    std::cout << "Entry is empty\n";
}
```

#### Examining native_handle

This class also provides a member function called `native_handle()`.

```
auto handle = entry.native_handle();
```

This function returns the native handle associated with the entry.

Its return type is specified by `native_handle_type`, and its exact type is implementation-defined.

Therefore, you cannot assume that this handle has the same type across all platforms.

This facility is primarily useful when interacting with platform-specific operating system capabilities or low-level libraries.

For portable code, it is generally preferable to use standard APIs such as `description()`, `source_file()`, and `source_line()` whenever possible.

### Comparing Entries

The `std::stacktrace_entry` class supports comparison through `operator==` and `operator<=>`.

A specialization of `std::hash` is also provided for this type.

As a result, entries can also be used in hash-based containers such as `std::unordered_set`.

However, comparing two entries does not mean comparing the names of their corresponding functions. The comparison is based on the identity and internal information of the entries.

---

## Introducing std::basic_stacktrace

The `std::basic_stacktrace` class is the core component of the Stack Trace library.

It is a class template that stores a collection of `std::stacktrace_entry` objects.

```
template<class Allocator>
class basic_stacktrace;
```

Its template parameter is an allocator that must be valid for the `std::stacktrace_entry` type.

In other words, this class allows us to control how memory required to store the entries is allocated.

### Introducing std::stacktrace

In most applications, there is no need to instantiate `std::basic_stacktrace` directly.

The standard library provides a type alias called `std::stacktrace`:

```
using stacktrace =
    std::basic_stacktrace<
        std::allocator<std::stacktrace_entry>
    >;
```

Therefore, `std::stacktrace` is simply `std::basic_stacktrace` instantiated with the default allocator.

For typical examples and applications, it is preferable to use `std::stacktrace` directly.

### Introducing std::pmr::stacktrace

If we want to use Polymorphic Memory Resource facilities, another type is available:

```
std::pmr::stacktrace
```

This type uses `std::pmr::polymorphic_allocator` to allocate memory for Stack Trace entries.

To use it, we can also include the following header:

```
#include <memory_resource>
```

This capability becomes useful when we want to integrate Stack Trace memory management with a specific Memory Resource.

For example, we can use a custom Memory Resource to control memory allocation in performance-sensitive parts of an application.

---

## Capturing a Stack Trace with current()

The most important member function in the `std::stacktrace` library is the static `current()` function.

It captures the Stack Trace of the current thread at the moment it is called.

```
#include <iostream>
#include <stacktrace>

void functionC()
{
    auto trace = std::stacktrace::current();

    std::cout << trace << '\n';
}

void functionB()
{
    functionC();
}

void functionA()
{
    functionB();
}

int main()
{
    functionA();
}
```

In this example, when `current()` executes inside `functionC`, the current function call sequence is captured.

A possible output might look like this:

```
0# functionC() in application.exe
1# functionB() in application.exe
2# functionA() in application.exe
3# main() in application.exe
```

This is only an illustrative example of a possible Stack Trace representation.

Information such as function names and line numbers may not always be available.

### An Important Note About current()

The `current()` function captures a snapshot of the current execution state.

This snapshot does not automatically change as the program continues executing.

For example:

```
#include <iostream>
#include <stacktrace>

void functionA()
{
    auto trace = std::stacktrace::current();

    std::cout << trace << '\n';
}

int main()
{
    functionA();
}
```

Here, the Stack Trace is captured when `current()` is called.

If additional functions execute afterward, the `trace` object continues to represent the original snapshot.

Therefore, if we need to examine the updated Call Stack, we must call `current()` again.

---

## Examining the current() Overloads

The `current()` function has three primary overloads.

### Capturing the Complete Stack Trace

The first overload can be called without any arguments:

```
auto trace = std::stacktrace::current();
```

This overload attempts to capture all entries in the current Stack Trace.

However, complete here means all entries that the implementation can provide at that moment.

### Skipping Initial Entries with skip

Sometimes, we do not want the entry associated with the function that called `current()` to appear in the output.

The `skip` parameter allows us to handle this situation.

```
auto trace = std::stacktrace::current(1);
```

The `skip` parameter specifies how many entries should be ignored from the beginning of the Stack Trace.

To understand this better, suppose the original Stack Trace looks like this:

```
0# functionC()
1# functionB()
2# functionA()
3# main()
```

If `skip` is set to one, the first entry is skipped:

```
0# functionB()
1# functionA()
2# main()
```

This is useful when we want to examine the Stack Trace from the perspective of a higher-level function and exclude details associated with a wrapper or logging function.

### Limiting Stack Trace Depth with max_depth

The third overload accepts another parameter called `max_depth`, in addition to `skip`.

```
auto trace = std::stacktrace::current(1, 2);
```

In this example:

- `skip` is set to one.
- `max_depth` is set to two.

Therefore, the first entry is skipped, and a maximum of two entries is captured.

For example:

```
Original Stack Trace:

0# functionC()
1# functionB()
2# functionA()
3# main()
```

Result:

```
0# functionB()
1# functionA()
```

This capability is useful when limiting the amount of information stored or sent to a logging system.

### An Important Note About skip and max_depth

The `skip` and `max_depth` parameters control the number of entries, not the number of source code lines or the number of functions explicitly written by the programmer.

Also, because of function inlining and other compiler optimizations, the Stack Trace may not exactly match the apparent structure of the source code.

In C++23, care must also be taken to avoid overflow when adding `skip` and `max_depth`. Overflow in this context results in undefined behavior.

---

## Accessing Stack Trace Entries

Since `std::basic_stacktrace` stores a collection of entries, we can access them using iterators or indices.

### Using begin() and end()

These two member functions allow us to iterate over the entries.

```
auto trace = std::stacktrace::current();

for (auto it = trace.begin(); it != trace.end(); ++it)
{
    std::cout << it->description() << '\n';
}
```

### Using a Range-Based for Loop

A simpler approach is to use a range-based for loop:

```
auto trace = std::stacktrace::current();

for (const auto& entry : trace)
{
    std::cout << entry.description() << '\n';
}
```

Since `std::basic_stacktrace` exposes its collection of entries as read-only, its iterators do not allow modification of the elements.

### Using rbegin() and rend()

Reverse iterators can be used when we want to traverse the entries in reverse order:

```
auto trace = std::stacktrace::current();

for (auto it = trace.rbegin(); it != trace.rend(); ++it)
{
    std::cout << it->description() << '\n';
}
```

This approach reverses the iteration order of the entries.

### Using operator[]

We can access a specific entry using an index:

```
auto trace = std::stacktrace::current();

if (!trace.empty())
{
    std::cout << trace[0].description() << '\n';
}
```

Keep in mind that `operator[]` does not perform bounds checking.

Therefore, we must ensure that the specified index is valid.

### Using at()

If we want bounds-checked access, we can use `at()`:

```
auto trace = std::stacktrace::current();

if (!trace.empty())
{
    std::cout << trace.at(0).description() << '\n';
}
```

If the specified index is invalid, `at()` throws an exception of type `std::out_of_range`.

---

## Examining Size Management Functions

The `std::basic_stacktrace` class also provides the usual member functions for examining the collection's state.

```
auto trace = std::stacktrace::current();

std::cout << "Empty: " << trace.empty() << '\n';
std::cout << "Size: " << trace.size() << '\n';
std::cout << "Max Size: " << trace.max_size() << '\n';
```

The functions have the following purposes:

| Function     | Purpose                                                                                                       |
| ------------ | ------------------------------------------------------------------------------------------------------------- |
| `empty()`    | Checks whether the Stack Trace is empty                                                                       |
| `size()`     | Returns the number of entries                                                                                 |
| `max_size()` | Returns the maximum number of entries that can be stored, subject to implementation and allocator limitations |

These functions are useful for checking the result of Stack Trace capture and avoiding invalid entry access.

---

## Converting a Stack Trace to std::string

One of the useful facilities provided by the library is `std::to_string()`.

This function converts a Stack Trace into a string of type `std::string`.

```
#include <iostream>
#include <stacktrace>
#include <string>

int main()
{
    auto trace = std::stacktrace::current();

    std::string result = std::to_string(trace);

    std::cout << result << '\n';
}
```

This approach is useful when we want to store a Stack Trace in a log file or send it to a logging system.

An important point is that the exact string output format is not fully standardized.

Therefore, we should not treat the output of `std::to_string()` as a fixed format that can be parsed consistently across all platforms.

Also, this function may throw implementation-dependent exceptions.

---

## Using operator<< to Display a Stack Trace

The `std::stacktrace` library also supports writing Stack Trace information to an output stream through `operator<<`.

```
#include <iostream>
#include <stacktrace>

int main()
{
    auto trace = std::stacktrace::current();

    std::cout << trace << '\n';
}
```

This is the simplest way to display a Stack Trace in the console.

We can also write an individual entry directly to a stream:

```
#include <iostream>
#include <stacktrace>

int main()
{
    auto trace = std::stacktrace::current();

    for (const auto& entry : trace)
    {
        std::cout << entry << '\n';
    }
}
```

This approach is useful when we want to process or display the information associated with each entry separately.

---

## Using std::format

Since C++20 introduced the `std::format` library, formatting support for Stack Trace types is also available in C++23.

The `std::basic_stacktrace` and `std::stacktrace_entry` classes have corresponding `std::formatter` specializations.

Therefore, we can use `std::format()` to convert a Stack Trace into a string.

```
#include <format>
#include <iostream>
#include <stacktrace>

int main()
{
    auto trace = std::stacktrace::current();

    std::string result = std::format("Stack Trace:\n{}", trace);

    std::cout << result << '\n';
}
```

An important detail is that no Stack Trace-specific Format Specifier is defined.

Instead, formatting follows the same output representation used by `std::to_string()`.

Also, using this capability requires Standard Library support for the corresponding Stack Trace formatters.

---

## Examining std::hash for Stack Trace

The `std::stacktrace` library provides `std::hash` specializations for both `std::stacktrace_entry` and `std::basic_stacktrace`.

This allows these types to be used with hash-based containers.

For example:

```
#include <iostream>
#include <stacktrace>
#include <unordered_set>

int main()
{
    std::unordered_set<std::stacktrace_entry> entries;

    auto trace = std::stacktrace::current();

    for (const auto& entry : trace)
    {
        entries.insert(entry);
    }

    std::cout << "Unique entries: " << entries.size() << '\n';
}
```

In this example, the entries in the Stack Trace are stored in a `std::unordered_set`.

However, keep in mind that the hash of an entry is not a stable identifier for its corresponding function. It should not be used to permanently identify functions across different systems.

Also, hashing a Stack Trace does not mean hashing the names of its functions or the contents of its source files.

---

## Memory Management with Custom Allocators

One important feature of `std::basic_stacktrace` is that, unlike a simple fixed API, it allows us to use custom allocators.

This capability is particularly useful in large software systems and applications where memory management is important.

For example:

```
#include <iostream>
#include <memory_resource>
#include <stacktrace>

int main()
{
    std::pmr::monotonic_buffer_resource resource;

    std::pmr::stacktrace trace =
        std::pmr::stacktrace::current(
            std::pmr::polymorphic_allocator<std::stacktrace_entry>{
                &resource
            }
        );

    std::cout << trace << '\n';
}
```

In this example, `std::pmr::monotonic_buffer_resource` is used as the Memory Resource.

As a result, the memory required to store the Stack Trace entries is managed through this resource.

### Applications of Custom Allocators

Using a custom allocator can be useful in the following situations:

- Systems that require precise control over memory allocation.
- Real-time software where allocation behavior is important.
- Embedded systems with memory constraints.
- Systems that use memory pools.
- Components that need to manage memory allocation within a specific scope.

An important point is that using a custom allocator does not eliminate all internal costs associated with capturing a Stack Trace.

Some operations involved in extracting Stack Trace information may still rely on platform-specific operating system facilities or runtime libraries.

Therefore, a custom allocator only provides control over the memory allocation used to store the entries.

---

## Using std::stacktrace for Exception Handling

One of the most important applications of Stack Trace is diagnosing errors that occur during program execution.

Suppose an exception is generated inside one of the application's internal functions.

In such situations, we may want to record the execution path along with the error message.

To achieve this, we can capture a Stack Trace when the error occurs.

### Capturing a Stack Trace When an Error Occurs

```
#include <iostream>
#include <stacktrace>
#include <stdexcept>

void functionC()
{
    auto trace = std::stacktrace::current();

    std::cout << "Stack Trace:\n";
    std::cout << trace << '\n';

    throw std::runtime_error("Something went wrong");
}

void functionB()
{
    functionC();
}

void functionA()
{
    functionB();
}

int main()
{
    try
    {
        functionA();
    }
    catch (const std::exception& e)
    {
        std::cerr << "Exception: " << e.what() << '\n';
    }
}
```

In this example, the Stack Trace is captured before the exception is thrown.

This is particularly important.

If we call `std::stacktrace::current()` inside a `catch` block, the resulting Stack Trace represents the execution state at that moment in the handler, not necessarily the Stack Trace associated with the original exception throw point.

By the time execution reaches the handler, stack frames belonging to functions involved in the unwinding process may already have disappeared.

Therefore, if our goal is to capture the exact execution path at the point where an error occurs, it is preferable to capture the Stack Trace at an appropriate point before stack unwinding.

### Storing a Stack Trace in a Custom Exception

A more suitable approach for large projects is to store the Stack Trace inside a custom exception type.

```
#include <exception>
#include <stacktrace>
#include <stdexcept>
#include <string>

class traced_exception : public std::runtime_error
{
public:
    explicit traced_exception(const std::string& message)
        : std::runtime_error(message),
          trace_(std::stacktrace::current(1))
    {
    }

    const std::stacktrace& trace() const noexcept
    {
        return trace_;
    }

private:
    std::stacktrace trace_;
};

void process()
{
    throw traced_exception("Processing failed");
}

int main()
{
    try
    {
        process();
    }
    catch (const traced_exception& e)
    {
        std::cerr << e.what() << '\n';
        std::cerr << e.trace() << '\n';
    }
}
```

In this example, the Stack Trace is captured when the exception object is constructed.

As a result, even after stack unwinding, the execution path information remains available to the handler.

An important detail about `current(1)` is that this design intends to exclude the stack frame associated with the exception constructor itself.

The appropriate `skip` value depends on the actual function structure and wrappers used in the project. It should be tested in the target environment.

### A Note About Nested Exceptions

C++11 introduced a facility called `std::nested_exception`, which allows an inner exception to be preserved inside another exception.

This facility is different from `std::stacktrace`.

`std::nested_exception` preserves the chain of exceptions, whereas `std::stacktrace` represents the function call sequence.

In a professional error-handling system, both can be used together:

- Use nested exceptions to preserve the chain of errors.
- Use Stack Trace to preserve the program's execution path.

These two facilities complement each other.

---

## Using Stack Trace in Logging Systems

Another important application of `std::stacktrace` is integration with logging systems.

In large software applications, recording an error message alone is not always sufficient.

For example, suppose a service encounters an error in a production environment.

If only the following message is recorded:

```
Database connection failed
```

we have very little information about the program's execution path.

However, if a Stack Trace is also stored alongside the error message, diagnosing the problem becomes much easier.

A simple error logging function could look like this:

```
#include <iostream>
#include <stacktrace>
#include <string>

void logError(const std::string& message)
{
    auto trace = std::stacktrace::current(1);

    std::cerr << "[ERROR] " << message << '\n';
    std::cerr << trace << '\n';
}

void connectToDatabase()
{
    logError("Database connection failed");
}

int main()
{
    connectToDatabase();
}
```

In this example, `skip` is used to exclude the stack frame associated with the logging function itself.

In real-world projects, it is preferable to store the Stack Trace alongside additional information such as:

- Timestamp
- Thread ID
- Error type
- Exception message
- Request ID
- Software version information

Together with the Stack Trace, this information can significantly simplify the debugging process.

---

## Using Stack Trace in Multithreaded Applications

One important aspect of `std::stacktrace` is that the Stack Trace is captured for the current thread.

In other words, calling `current()` in a thread captures the execution state of that particular thread.

For example:

```
#include <iostream>
#include <stacktrace>
#include <thread>

void worker()
{
    auto trace = std::stacktrace::current();

    std::cout << trace << '\n';
}

int main()
{
    std::thread t(worker);

    t.join();
}
```

In this example, the Stack Trace belongs to the thread executing the `worker` function.

When multiple threads are running, each thread has its own Call Stack.

Therefore, to examine the execution state of multiple threads, we must capture the Stack Trace from within each respective thread.

An important point is that `std::stacktrace::current()` is not an API for capturing an arbitrary Stack Trace from another thread.

Capturing Stack Traces from other threads requires platform-specific operating system facilities or a debugger.

---

## Comparing std::stacktrace with std::source_location

One important capability available before C++23 was `std::source_location`, introduced in C++20.

At first glance, these two facilities may appear similar, but they serve different purposes.

### Introducing std::source_location

The `std::source_location` class stores information about a specific location in the source code.

This information can include:

- File name
- Function name
- Line number
- Column number

For example:

```
#include <iostream>
#include <source_location>

void logMessage(
    const std::source_location& location =
        std::source_location::current())
{
    std::cout << location.file_name() << '\n';
    std::cout << location.function_name() << '\n';
    std::cout << location.line() << '\n';
}

int main()
{
    logMessage();
}
```

In this example, a default argument allows us to capture information about the location from which `logMessage` was called.

### The Main Differences

The fundamental difference between these two facilities lies in the type of information they provide.

| Feature                                 | `std::source_location` | `std::stacktrace`                    |
| --------------------------------------- | ---------------------- | ------------------------------------ |
| Introduced in                           | C++20                  | C++23                                |
| File information                        | Yes                    | If available                         |
| Line number                             | Yes                    | If available                         |
| Function name                           | Yes                    | Implementation-dependent             |
| Function call sequence                  | No                     | Yes                                  |
| Call Stack capture                      | No                     | Yes                                  |
| Captures information from the call site | Yes                    | Captures the current execution state |
| Useful for logging                      | Yes                    | Yes                                  |

### When Should You Use Each One?

If we only need to know which file and line called a function, `std::source_location` is an appropriate choice.

However, if we want to examine the program's execution path leading to a particular point, `std::stacktrace` is more suitable.

In many professional systems, both facilities can be used together.

For example, `source_location` can record the call site of a logging function, while `stacktrace` provides the complete execution path.

---

## Limitations and Important Considerations When Using Stack Trace

Despite its many applications, `std::stacktrace` has limitations that should be considered when designing professional software.

### Platform Dependency

The C++ standard defines the Stack Trace API, but the details of extracting information depend on the implementation.

As a result, two different compilers may produce different output for the same program.

For example, function names, file information, and output formatting may differ.

### Dependency on Symbol Information

Displaying function names and accurate source file information may require Symbol Information.

On many systems, this information is made available through Debug Symbols.

If the program is compiled without suitable Symbol Information, the Stack Trace may display only memory addresses.

Therefore, to obtain more useful information, we should examine the compiler and linker settings related to Debug Information.

### Effects of Optimization

Compiler optimizations can change the appearance of a Stack Trace.

For example, when a function is inlined, its corresponding frame may not appear in the Stack Trace in the way we expect.

Similarly, Tail Call Optimization may eliminate certain frames that would otherwise normally appear in the execution sequence.

As a result, we should not always consider a Stack Trace an exact representation of the apparent source code structure.

### Runtime Overhead

Capturing a Stack Trace can be a relatively expensive operation.

This operation may involve:

- Stack unwinding
- Extracting return addresses
- Symbol resolution
- Accessing debugging information
- Allocating memory for entries

The exact cost depends on the platform and implementation.

Therefore, we should avoid capturing Stack Traces in frequently executed code paths without measuring the performance impact.

### The Possibility of an Empty Stack Trace

One important detail of the standard is that `current()` is declared `noexcept`.

If memory allocation required to create the Stack Trace fails, an empty Stack Trace is returned.

Therefore, we should not assume that every call to `current()` necessarily produces a non-empty Stack Trace.

For example:

```
auto trace = std::stacktrace::current();

if (trace.empty())
{
    std::cerr << "Stack trace is unavailable\n";
}
else
{
    std::cerr << trace << '\n';
}
```

This check is particularly important in production systems.

### Using Stack Trace in a Signal Handler

A common mistake is assuming that `std::stacktrace::current()` can be called under any circumstances, including inside operating system Signal Handlers.

This assumption is incorrect.

The standard does not guarantee that Stack Trace operations are asynchronous-signal-safe.

Therefore, we should not use this facility inside Signal Handlers subject to Async-Signal-Safety requirements without first examining the guarantees provided by the target platform.

### Using Stack Trace During Memory Exhaustion

If a program is experiencing severe memory exhaustion, capturing and converting a Stack Trace into a string may encounter limitations.

In particular, `std::to_string()` may throw exceptions.

We should also not expect all Symbol Resolution operations to remain reliable under critical resource constraints.

In sensitive systems, it is preferable to design an independent and resilient logging path for reporting critical errors.

### Using Stack Trace in a Terminate Handler

C++ allows us to install a Terminate Handler to handle situations in which the program reaches `std::terminate`.

In such situations, we may want to capture a Stack Trace to record diagnostic information.

However, it is important to understand that executing a Terminate Handler does not guarantee that all Runtime facilities will remain available.

For example, if termination occurs because of memory corruption or a severe Runtime failure, operations involving memory allocation or Symbol Resolution may not be reliable.

Therefore, using Stack Trace inside a Terminate Handler must be designed with the limitations of the target platform and the circumstances of the failure in mind.

---

## Comparing std::stacktrace with Boost.Stacktrace

Before `std::stacktrace` was introduced in C++23, one of the well-known libraries for obtaining Stack Traces in C++ was Boost.Stacktrace.

This library remains useful for projects that need to support older C++ standards or require more specialized capabilities.

A general comparison is provided below:

| Feature                        | std::stacktrace                   | Boost.Stacktrace                             |
| ------------------------------ | --------------------------------- | -------------------------------------------- |
| Dependency                     | Standard Library                  | Boost library                                |
| Standard version               | C++23                             | Independent of the language standard version |
| Portability                    | Depends on implementation support | Depends on the selected backend              |
| Control over details           | Standardized API                  | Specialized APIs and capabilities            |
| Entry management               | `stacktrace_entry`                | `frame`                                      |
| Suitability for older projects | Requires C++23 support            | More suitable                                |

### When Should You Use std::stacktrace?

If a project supports C++23 and the standard capabilities are sufficient for its requirements, `std::stacktrace` is an appropriate choice.

Its main advantage is that it provides this functionality without requiring an additional external dependency.

### When Is Boost.Stacktrace More Suitable?

If a project must work with compilers or Standard Library implementations that do not support `std::stacktrace`, Boost.Stacktrace can be a suitable alternative.

Also, if we need specific capabilities that are not available through the standard API, it is worth examining the features provided by Boost.

---

## Examining Compiler and Standard Library Support

One important consideration when using `std::stacktrace` is that compiler support for a particular language standard does not necessarily imply complete support for every Standard Library feature introduced in that standard.

For example, a compiler may support C++23 language features while the Standard Library implementation distributed with it has not yet implemented all the capabilities of `<stacktrace>`.

Support depends on the compiler and Standard Library implementation being used.

According to the compiler support information reported by cppreference, the general status of Stack Trace support is as follows:

| Implementation  | Reported Support Status                                         |
| --------------- | --------------------------------------------------------------- |
| GCC / libstdc++ | Partial support in GCC 12 and support in GCC 14                 |
| Clang / libc++  | Support was still reported as incomplete in the listed versions |
| MSVC STL        | Support starting with Visual Studio 2022 version 19.34          |

This table reflects the reported status in the Compiler Support documentation. It should not be considered a guarantee of support for all subsequent versions or every combination of compiler and Standard Library.

### Checking Support at Compile Time

We can use the following Feature Test Macro to detect support for Stack Trace:

```
#include <version>

#ifdef __cpp_lib_stacktrace
    // Stacktrace library is available
#endif
```

The Feature Test Macro value for this capability is:

```
__cpp_lib_stacktrace == 202011L
```

However, the corresponding header must also be available to use the feature.

A complete example:

```
#include <iostream>
#include <version>

#ifdef __cpp_lib_stacktrace
    #include <stacktrace>
#endif

int main()
{
#ifdef __cpp_lib_stacktrace
    std::cout << std::stacktrace::current() << '\n';
#else
    std::cout << "Stacktrace is not supported\n";
#endif
}
```

Keep in mind that the Feature Test Macro only indicates library support. It does not guarantee that Symbol Resolution will provide all the required information at runtime.

---

## Compilation and Linking Configuration

To use C++23 features, we must configure the compiler to use the appropriate language standard.

For example, with GCC, we can use the following command:

```
g++ -std=c++23 main.cpp -o app
```

In some environments, additional linker or runtime library configuration may be required.

This depends on the compiler version and operating system.

### Debug Information Configuration

To obtain more useful information during debugging, we typically need to enable Debug Information as well.

For example:

```
g++ -std=c++23 -g main.cpp -o app
```

In this command:

- `-std=c++23` specifies the C++ standard to use.
- `-g` generates debugging information.

It is preferable to test the application in both Debug and Release configurations.

Also, keep in mind that enabling `-g` alone does not guarantee that all function names and source file information will appear in the Stack Trace.

---

## Designing a Logging Function for Stack Trace

In a professional project, instead of scattering Stack Trace-related code throughout the application, it is preferable to design a dedicated function or class for this purpose.

For example:

```
#include <iostream>
#include <stacktrace>
#include <string>

class StackTraceLogger
{
public:
    static void log(const std::string& message)
    {
        auto trace = std::stacktrace::current(1);

        std::cerr << "[ERROR] " << message << '\n';

        if (trace.empty())
        {
            std::cerr << "Stack trace unavailable\n";
            return;
        }

        std::cerr << trace << '\n';
    }
};

void processData()
{
    StackTraceLogger::log("Data processing failed");
}

int main()
{
    processData();
}
```

This design provides several benefits:

- Stack Trace capture logic is centralized.
- Changing the logging backend becomes easier.
- Stack Trace depth can be managed in one place.
- Timestamp and Thread ID information can be added.
- The output can later be redirected to a file or an external logging system.

However, in a real-world logging system, it is preferable to design message recording, output management, thread management, and Stack Trace capture as modular responsibilities.

The performance cost of capturing Stack Traces in frequently executed code paths should also be measured.

---

## Design Considerations for Professional Projects

Using `std::stacktrace` correctly involves more than simply understanding its API.

Several architectural considerations are also important in large projects.

### Capture Stack Trace Only When Necessary

Capturing a Stack Trace can introduce noticeable runtime overhead.

Therefore, we should avoid performing this operation in normal execution paths without a specific reason.

For example, capturing a Stack Trace when an error occurs is generally more reasonable than capturing one during every ordinary function call.

### Limit Stack Trace Depth

In many situations, we do not need to store every entry.

We can limit the amount of captured information using `skip` and `max_depth`.

This is particularly important when sending error information to logging servers.

### Avoid Depending on the Output Format

The output of `std::to_string()` and `operator<<` should not be treated as a fixed format that is guaranteed to remain identical across all platforms.

If we intend to store Stack Trace information in a structured format, it is preferable to iterate over the entries individually and retrieve the required information through their member functions.

However, this approach must also account for unavailable information, such as missing file names or line numbers.

### Preserve Stack Trace Information at the Appropriate Time

If we intend to record the program's execution path at the moment an exception occurs, we should not postpone Stack Trace capture until execution reaches a `catch` block without considering stack unwinding.

It is preferable to capture the information at the appropriate point and preserve it alongside the exception when necessary.

### Consider Sensitive Information

A Stack Trace may expose information about the internal structure of software, source file names, installation paths, module names, or implementation details.

Therefore, when sending Stack Traces to external services or recording them in publicly accessible logs, security and privacy considerations must be taken into account.

---

## Summary

The `std::stacktrace` library is a useful C++23 Standard Library facility that allows us to capture and examine the function call sequence during program execution.

Before this capability was introduced, developers typically relied on platform-specific operating system facilities, libraries such as Boost.Stacktrace, or debugging tools to accomplish this task.

With the introduction of `<stacktrace>`, a standard API is now available for this purpose.

The most important components of this library are:

- `std::stacktrace_entry` for representing an individual Stack Trace entry.
- `std::basic_stacktrace` for storing a collection of entries.
- `std::stacktrace` for using the default allocator.
- `std::pmr::stacktrace` for using a PMR allocator.
- `std::stacktrace::current` for capturing the current Stack Trace.
- `std::to_string` for converting a Stack Trace into a string.
- `std::operator<<` for displaying Stack Trace information through an output stream.

Some of the most important applications of this capability include:

- Debugging
- Error Handling
- Exception Diagnostics
- Logging
- Runtime Error Investigation
- Diagnosing Multithreaded Applications

Finally, it is important to remember that `std::stacktrace` is a standard diagnostics facility, but the information it provides depends on the platform, compiler, Standard Library, Symbol Information, and build configuration.

Therefore, in professional software development, it is preferable to consider this capability part of the application's logging and diagnostics infrastructure rather than an API that guarantees identical and complete output under every circumstance and on every system.

---

## References

- [cppreference - std::stacktrace](https://en.cppreference.com/w/cpp/utility/basic_stacktrace)
- [cppreference - std::stacktrace_entry](https://en.cppreference.com/w/cpp/utility/stacktrace_entry)
- [cppreference - Header `<stacktrace>`](https://en.cppreference.com/w/cpp/header/stacktrace)
- [cppreference - Compiler Support](https://en.cppreference.com/w/cpp/compiler_support)
- [Boost.Stacktrace Documentation](https://www.boost.org/doc/libs/release/doc/html/stacktrace.html)

Resolve consistency in technical capitalization

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>