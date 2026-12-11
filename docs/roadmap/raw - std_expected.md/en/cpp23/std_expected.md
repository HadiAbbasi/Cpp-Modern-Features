<div align="center">

[🇺🇸 English](./std_expected.md) | [🇮🇷 فارسی](../../fa/cpp23/std_expected.md)

</div>

---

# **Managing Operations That Do Not Return a Value**

## **Introduction to std::expected**

One interesting feature of `std::expected` is its support for using `void` as the template parameter `T`.

At first glance, using `void` in this template might seem unusual because `void` represents the absence of a value.

However, in API design, many operations do not return a meaningful result. They only need to indicate whether they succeeded or failed.

For example:

- Saving information to a file
- Deleting a database record
- Sending a network message
- Creating a directory
- Establishing a connection to a server

In such situations, there is no need to return a specific value to indicate success. We only need to know whether the operation succeeded.

For this purpose, we can use:

```
std::expected<void, Error>
```

This type means:

- On success, the operation completes successfully, and there is no specific value to return.
- On failure, error information of type `Error` is made available to the caller.

For example:

```
#include <expected>
#include <string>

std::expected<void, std::string> saveFile() {
    bool success = true;

    if (!success) {
        return std::unexpected("Failed to save file");
    }

    return {};
}
```

In this example, if the operation succeeds, `return {}` returns a successful result of type `std::expected<void, std::string>`.

If the operation fails, the error information is transferred to the caller.

### **Checking the Result of expected**

Checking success and failure in this type works exactly like it does with the regular version:

```
auto result = saveFile();

if (result) {
    std::cout << "File saved successfully\n";
} else {
    std::cerr << result.error() << '\n';
}
```

However, there is one important difference: because the successful value has type `void`, we cannot use `operator*` to retrieve a value.

Instead, we can use `value()` to check for success:

```
result.value();
```

If the object is in the Success state, this call returns without throwing an exception.

If the object is in the Error state, it throws `std::bad_expected_access<void>`.

### **Using Monadic Operations with expected**

The `void` specialization also supports Monadic Operations.

For example:

```
std::expected<void, std::string> saveFile();

std::expected<int, std::string> calculateSize();

auto result = saveFile()
    .and_then(calculateSize);
```

In this example, if saving the file succeeds, `calculateSize` is executed.

However, if saving the file fails, the next function is not executed, and the error is propagated to the final result.

We can also use `transform()`:

```
auto result = saveFile().transform(
    [] {
        return 42;
    }
);
```

If the file-saving operation succeeds, the lambda is executed, and its return value is stored as the successful value in a new `expected` object.

The resulting type is:

```
std::expected<int, std::string>
```

This capability is particularly useful when designing pipelines that begin with several operations that do not produce a specific output.

## **Changing States and Modifying Values**

### **Using the emplace Function**

The `emplace()` function constructs or replaces the successful value inside an `expected` object.

For example:

```
std::expected<std::string, std::string> result =
    std::unexpected("Previous error");

result.emplace(5, 'A');
```

In this example, the object's state changes from Error to Success, and a string containing five `A` characters is constructed.

The `emplace()` function forwards its arguments directly to the constructor of type `T`.

This approach is particularly useful when we want to discard the previous value and construct a new one.

An important point is that `emplace()` replaces the previous state. If an exception occurs while constructing the new value, the object remains in the Error state.

### **Using the swap Function**

The `swap()` function exchanges the states and values of two `expected` objects.

For example:

```
std::expected<int, std::string> first = 10;

std::expected<int, std::string> second =
    std::unexpected("Error");

first.swap(second);
```

After this operation:

- The `first` object is in the Error state.
- The `second` object is in the Success state.

In other words, the internal states and values of the two objects are exchanged.

We can also use the non-member `std::swap()` function:

```
std::swap(first, second);
```

However, swap operations have certain type requirements, and the necessary conditions must be satisfied by the corresponding `T` and `E` types.

### **Reassigning Values with operator=**

Another important feature of `std::expected` is its support for assignment.

For example:

```
std::expected<int, std::string> result = 10;

result = 20;
```

In this case, the previous successful value is replaced with the new value.

We can also move the object into the Error state:

```
result = std::unexpected("Something went wrong");
```

Or return it to the Success state:

```
result = 100;
```

As a result, an `expected` object can move between the Success and Error states throughout its lifetime, just like an ordinary variable can be reassigned.

Of course, the availability of these assignment operations depends on the Copy and Move capabilities of the `T` and `E` types.

## **Understanding the Requirements for T and E**

### **Template Parameter Restrictions**

Although `std::expected` is a general-purpose template, not every type can be used as `T` or `E`.

In general, both types must be complete, destructible object types.

Some important restrictions include:

- Reference types cannot be used as `T` or `E`.
- Function types are not permitted.
- Array types are not permitted.
- `std::unexpected` cannot be used as an internal type.
- `std::in_place_t` and `std::unexpect_t` cannot be used as `T`.

For example:

```
std::expected<int&, std::string> result; // Invalid
```

This code is invalid because `T` cannot be a reference type.

However:

```
std::expected<void, std::string> result; // Valid
```

This is permitted because a dedicated partial specialization exists for `void`.

### **Why Does expected Not Support References?**

In the design of `std::expected`, the successful value must be stored in the object's own internal storage.

However, a reference is not an independent object capable of owning and storing a value.

Therefore, a reference cannot be used directly as the type `T`.

If we want to return a reference as the successful result, we can use `std::reference_wrapper`:

```
#include <expected>
#include <functional>
#include <string>

int value = 42;

std::expected<
    std::reference_wrapper<int>,
    std::string
> result = std::ref(value);
```

In this case, the stored value is a `std::reference_wrapper<int>` that refers to the original variable.

However, it is important to remember that this wrapper does not own the original variable. Managing its lifetime remains the programmer's responsibility.

### **Copy and Move Requirements**

One important characteristic of `std::expected` is that its capabilities largely depend on the capabilities of its internal types.

For example:

- The Copy Constructor is available when both `T` and `E` support Copy Construction.
- The Move Constructor depends on the Move Construction capabilities of the internal types.
- Copy Assignment and Move Assignment also have their own requirements.

Therefore, using a Move-only type as either `T` or `E` is perfectly possible.

For example:

```
#include <expected>
#include <memory>
#include <string>

std::expected<
    std::unique_ptr<int>,
    std::string
> createValue() {
    return std::make_unique<int>(42);
}
```

In this example, `std::unique_ptr` does not support copying, but it can still be stored inside `std::expected`.

However, the `expected` object itself will not be copyable under these circumstances.

### **Moving an expected Object**

When an `expected` object is moved, the Success or Error state of the source object does not automatically change.

For example:

```
std::expected<std::string, std::string> source = "Hello";

auto destination = std::move(source);
```

After this operation:

- The `destination` object owns the transferred value.
- The `source` object remains in the Success state.
- The internal value of `source` is left in a Moved-from state.

An important distinction is that a Moved-from internal value is not the same as an Error state.

In other words, transferring a value from one `expected` object to another does not mean that its Success state becomes empty or invalid.

Of course, the exact value of a Moved-from object depends on the contract of its internal type.

## **Exception Handling and Safety Guarantees**

### **The Difference Between Error and Exception**

One of the most important concepts to understand when working with `std::expected` is the difference between Error and Exception.

These two concepts are not the same.

In `std::expected`, the Error state is part of the object's data model.

This means that an error is stored as an ordinary value of type `E`, and no exception needs to be thrown to communicate it.

For example:

```
std::expected<int, std::string> result =
    std::unexpected("Invalid input");
```

No exception is thrown in this example.

However, some `std::expected` operations can still throw exceptions.

For example:

- `value()` throws an exception when the object is in the Error state.
- Constructing an internal value may throw an exception.
- Copy and Move operations may throw exceptions, depending on the behavior of the internal types.
- Monadic functions may propagate exceptions thrown by their callables.

Therefore, using `std::expected` does not mean completely eliminating exceptions from a program.

### **The Behavior of bad_expected_access**

The `std::bad_expected_access` type is designed to report an invalid attempt to retrieve a successful value using `value()`.

Its general structure is as follows:

```
template<class E>
class bad_expected_access;

template<>
class bad_expected_access<void>;
```

The general version derives from `std::exception` and stores the original error information.

For example:

```
try {
    int value = result.value();
}
catch (const std::bad_expected_access<std::string>& error) {
    std::cerr << error.error();
}
```

However, in the `void` specialization, the internal error is not stored, and only the general exception information is available.

### **The Never-Valueless Guarantee**

One of the design characteristics of `std::expected` is that an object must not enter an intermediate state in which neither a valid value nor a valid error is stored.

In other words, unlike some simple Union-based designs, the object is not supposed to end up without either a successful value or an error as a result of a failed operation.

To preserve this property, the Standard Library imposes certain restrictions on some operations and internal types.

For example, the error type must satisfy the relevant requirements for non-throwing Move Construction.

This is important in the internal design of `expected`, because the implementation must preserve a valid object state when switching between Success and Error.

However, the Never-Valueless guarantee does not mean that every `expected` operation is No-Throw.

## **Comparing expected with Other Error-Handling Techniques**

### **Comparison with Exception Handling**

One important question is why we should use `std::expected` when C++ already provides Exception Handling.

To answer this, we need to understand the difference between these two approaches.

With Exception Handling, errors are transferred through the mechanism of throwing and catching exceptions:

```
int divide(int a, int b) {
    if (b == 0) {
        throw std::runtime_error("Division by zero");
    }

    return a / b;
}
```

With `std::expected`, however, we can define the error as part of the function's return type:

```
std::expected<int, std::string> divide(
    int a,
    int b
) {
    if (b == 0) {
        return std::unexpected("Division by zero");
    }

    return a / b;
}
```

A comparison of the two approaches:

| Feature                              | Exception                        | expected              |
| ------------------------------------ | -------------------------------- | --------------------- |
| Error propagation                    | Throwing an exception            | Returning a value     |
| Error represented in the return type | No                               | Yes                   |
| Requires try/catch                   | To catch exceptions              | No                    |
| Errors can be ignored                | Through indirect control flow    | Yes                   |
| Runtime cost on the successful path  | Implementation-dependent         | Generally predictable |
| Suitable for                         | Exceptional and unusual failures | Predictable failures  |

An important point is that `std::expected` does not guarantee that error handling has no runtime cost. The actual cost depends on the internal types, the Standard Library implementation, and the operations being performed.

**When is expected a better choice?**

When failure is a normal and predictable part of a function's behavior.

For example:

- A file may not exist.
- User input may be invalid.
- A network connection may fail.
- A search may find no result, and the reason for failure may matter.

**When is Exception Handling more appropriate?**

When dealing with unusual and exceptional conditions that we do not want to handle explicitly throughout every normal execution path.

For example, unexpected failures caused by violations of a program's internal invariants may still be handled using exceptions.

### **Comparison with std::optional**

As mentioned earlier, `std::optional` only represents whether a value exists.

For example:

```
std::optional<int> findUser(int id);
```

This function may return a number or no value at all.

However, the reason for the missing value is not specified.

In contrast:

```
std::expected<int, UserError> findUser(int id);
```

can communicate both the result and the reason for failure.

An important design consideration is that we should not always use `std::expected`.

If the absence of a value is a normal and expected condition in the program's logic, and no additional explanation is needed, `std::optional` is simpler and more appropriate.

### **Comparison with std::variant**

The `std::variant` type is also designed to store one of several different types.

For example:

```
std::variant<int, std::string> result;
```

This object can store either an `int` or a `std::string`.

However, `std::variant` is a general-purpose type for representing alternative types and does not have an inherent concept of Success or Error.

In contrast, `std::expected` is specifically designed to represent either a successful result or error information.

Therefore, when the problem is specifically about managing the result of an operation and its possible failure, `std::expected` is a more semantically appropriate choice.

### **Comparison with Result Types in Other Languages**

Some programming languages provide concepts similar to `std::expected`.

For example, Rust provides `Result<T, E>`, which is specifically designed to represent either a successful result or an error.

Other languages may use names such as `Either` or `Result` for this concept.

From a conceptual perspective, these types are very similar to `std::expected`.

In particular, Monadic Operations such as `and_then` and `transform` make it possible to connect different operations in a chain.

## **Practical Applications in Software Design**

### **Managing File System Operations**

One natural application of `std::expected` is managing file-related operations.

For example, suppose we have a function that reads the contents of a file.

This operation may fail for several reasons:

- The file does not exist.
- Read permissions are unavailable.
- The file is corrupted.
- The read operation encounters a system error.

We can design the function's interface as follows:

```
std::expected<std::string, std::error_code>
readFile(const std::filesystem::path& path);
```

In this design:

- The successful result is a `std::string`.
- A failure is represented by `std::error_code`.

This allows the responsibility for deciding how to handle the error to be transferred to a higher-level layer.

### **Designing APIs for Databases**

In database systems, many operations can fail.

For example:

```
std::expected<User, DatabaseError>
findUser(int id);
```

In this design, the function can return a `User` or provide error information such as:

- Connection Failure
- Query Failure
- Transaction Failure
- Permission Denied

This approach helps make the database layer's interface explicitly describe its success and failure contract.

### **Using expected in Network Programming**

In network applications, operation failures are normal.

For example:

```
std::expected<Response, NetworkError>
sendRequest(const Request& request);
```

Here, errors such as Timeout, Connection Refused, or Protocol Error can be transferred in a structured way.

We can also connect network operations to response-processing operations using Monadic Operations.

### **Using expected in Parsers and Compilers**

When designing parsers, compilers, and language-processing tools, invalid input is very common.

For example:

```
std::expected<Expression, ParseError>
parseExpression(std::string_view source);
```

In this design, if the expression is valid, an `Expression` is returned.

However, if the syntax is incorrect, information such as the error location, error type, and relevant explanation can be provided.

This approach is particularly suitable for building reusable APIs.

### **Building Pipelines with expected**

One of the most important applications of Monadic Operations is building processing pipelines.

Suppose we want to:

- Receive input.
- Convert it to a number.
- Validate the value.
- Perform calculations on it.
- Convert the result to a string.

Each step may fail.

We can design each step as an independent function:

```
std::expected<int, Error> parseInput(std::string_view input);

std::expected<int, Error> validateValue(int value);

std::expected<int, Error> calculate(int value);

std::expected<std::string, Error> formatResult(int value);
```

We can then connect these operations as follows:

```
auto result = parseInput("42")
    .and_then(validateValue)
    .and_then(calculate)
    .and_then(formatResult);
```

In this design:

- If all steps succeed, the final result is of type `std::string`.
- If any step fails, the subsequent steps are not executed.
- The first error encountered is propagated as the final result.

This structure separates the main pipeline logic from repetitive error-handling details.

## **Important Considerations, Limitations, and Common Mistakes**

### **Accessing the Value Without Checking the State**

One of the most common mistakes when using `std::expected` is accessing its internal value without checking the object's state.

For example:

```
std::expected<int, std::string> result =
    std::unexpected("Invalid input");

int value = *result; // Undefined Behavior
```

This code is incorrect because the object is in the Error state.

The correct approach is:

```
if (result) {
    int value = *result;
}
```

Alternatively, if we want to use exceptions:

```
int value = result.value();
```

Remember that `value()` throws an exception when the object is in the Error state, whereas `operator*` does not.

### **Confusing a Zero Value with an Error State**

As mentioned earlier, the state of an `expected` object is independent of its internal value.

For example:

```
std::expected<int, std::string> result = 0;
```

This object is in the Success state.

Therefore:

```
if (result) {
    // This branch executes
}
```

is correct.

We should not use the internal value to determine whether an operation succeeded or failed.

### **Overusing std::string for Errors**

Although using `std::string` to represent errors is suitable for simple examples, it may cause problems in larger projects.

For example, if several different layers of an application use the same function, comparing error messages to determine the type of failure is not a good approach.

It is better to use well-defined structures such as `enum class`, `std::error_code`, or custom error types.

### **Using expected for Every Type of Error**

We should not assume that every function in a program must return `std::expected`.

For example, a simple mathematical function that is guaranteed to succeed under its contract does not need `expected`.

Similarly, for a search function that may simply fail to find a result, `std::optional` may be a simpler and more precise choice.

Excessive use of `expected` can make interfaces more complicated and introduce unnecessary code.

### **Forgetting About Possible Exceptions**

Another mistake is assuming that using `std::expected` means no exceptions can occur in the program.

For example:

```
std::expected<int, std::string> result = 10;

auto transformed = result.transform(
    [](int value) {
        return std::vector<int>(value);
    }
);
```

Constructing a `std::vector` may throw an exception.

The `transform()` operation does not convert this exception into an Error value. Instead, it propagates the exception.

Therefore, we must determine which errors should be handled using `expected` and which should continue to be handled through Exception Handling.

### **Choosing the Correct Return Type for Monadic Operations**

A common mistake when using `and_then()` and `transform()` is confusing the expected return type of the supplied callable.

For example:

```
auto result = expectedValue.and_then(
    [](int value) {
        return value * 2;
    }
);
```

This code is invalid because `and_then()` expects the supplied callable to return a `std::expected`.

In this situation, we should use `transform()`:

```
auto result = expectedValue.transform(
    [](int value) {
        return value * 2;
    }
);
```

Conversely, if our callable already returns an `expected`, using `transform()` may result in a nested structure such as `std::expected<std::expected<T, E>, E>`.

To avoid this problem, we must consider the callable's return type when choosing the appropriate operation.

### **Paying Attention to Lifetime in expected**

The `std::expected` type owns its internal value. However, this does not mean that it owns all the resources referenced by that value.

For example:

```
std::expected<std::string_view, std::string>
getText() {
    std::string local = "Hello";

    return local;
}
```

This code has a serious problem.

A `std::string_view` only refers to string memory and does not own it. Once the function returns, the `local` variable is destroyed, and the returned view becomes dangling.

Therefore, using `expected` does not change the usual Ownership and Lifetime rules of the language.

### **Paying Attention to Thread Safety**

`std::expected` is not automatically a Thread-safe type.

If multiple threads access a shared object and at least one of them modifies its state or internal value, appropriate synchronization must be considered.

For example, using a Mutex or other synchronization mechanisms may be necessary.

However, if each thread has its own independent `expected` object, there is no particular restriction imposed by the wrapper itself on concurrent use. Thread-safety conditions also depend on the internal types and any shared resources.

### **Limitations of error_or and value_or**

The `value_or()` and `error_or()` functions are designed to provide fallback values.

However, we must remember that the fallback argument is evaluated when the function-call expression is evaluated.

For example:

```
auto value = result.value_or(expensiveCalculation());
```

The `expensiveCalculation()` function is executed even if `result` is in the Success state.

Therefore, if generating the fallback value is expensive, using a conditional statement or an appropriate Monadic Operation may be a better choice.

Also, these functions are not designed to provide access to the actual value or error by reference. They return the value by value.

### **Limitations When Representing Multiple Error Types**

In `std::expected<T, E>`, only one error type is specified as `E`.

If an application has several different error types, we must organize them under a common Error Type.

For example:

```
using Result = std::expected<int, std::variant<
    FileError,
    NetworkError,
    DatabaseError
>>;
```

In this design, all three error types are stored using a single `std::variant`.

This approach allows us to transfer several independent error types through a single interface.

However, the complexity and actual requirements of the project should be considered before choosing this design.

## **Implementation and Performance Considerations**

### **Does expected Use Dynamic Allocation?**

One important aspect of `std::expected` is that the successful value or error value is stored in the object's own internal storage.

In other words, `std::expected` is not a Smart Pointer that necessarily allocates memory from the Heap to store its internal value.

Its conceptual model is similar to a Discriminated Union:

- Storage for either the `T` or `E` value.
- An internal state indicator that identifies which value is currently active.

Therefore, the wrapper itself does not require Dynamic Allocation to store its internal value.

However, this does not mean that its internal types cannot use the Heap.

For example:

```
std::expected<std::string, std::string> result = "Hello";
```

The `expected` object itself does not necessarily allocate memory from the Heap, but the memory behavior of `std::string` is independent of the wrapper.

### **Does expected Use a Union?**

Conceptually, `std::expected` behaves like a Discriminated Union.

However, the Standard specifies its general behavior and contract without restricting its internal implementation to a particular Union or memory structure.

Therefore, we should not make fixed assumptions about its exact memory layout or final size.

Its size and alignment depend on the internal types and the Standard Library implementation.

### **Memory Overhead of expected**

To store its internal state, the implementation must be able to determine which of the two values, `T` or `E`, is currently active.

Therefore, some additional storage may be required for the discriminator.

However, the exact amount of this overhead is not guaranteed by the Standard.

Also, if the `T` and `E` types have significantly different sizes, the required storage is generally influenced by the larger type.

For this reason, precise performance analysis requires measuring the actual type on the target compiler and Standard Library.

### **Runtime Cost of expected Compared with Exceptions**

One reason many developers are interested in `std::expected` is the predictability of its control flow.

With exceptions, error propagation is handled through the Exception Handling mechanism.

With `expected`, however, the error state is part of the function's return value, and the program can check it directly.

This difference is important in systems where operation failures are part of the normal execution flow.

However, we should not conclude that `expected` is always faster than exceptions simply because of the way it handles errors.

Actual performance depends on factors such as:

- The internal data types.
- The number of Copy and Move operations.
- The complexity of the Error Type.
- The number of state checks.
- The use of Monadic Operations.
- Compiler optimizations.
- The Standard Library implementation.

Therefore, choosing between these two approaches should be based on software design requirements and actual performance measurements.

## **Compiler Support and Feature Test Macro**

### **Required Standard Version**

The `std::expected` type was added to the C++23 standard.

To use it, both the compiler and the Standard Library must support this feature.

An important point is that compiler support for a particular Standard Version does not necessarily mean that every feature of that version has been fully implemented in its accompanying Standard Library.

Therefore, we must check the versions of both the compiler and the Standard Library being used.

### **Checking the Feature Test Macro**

We can use the following Feature Test Macro to check support for `std::expected`:

```
#include <expected>
#include <version>

#if defined(__cpp_lib_expected) && __cpp_lib_expected >= 202202L

    // std::expected is available

#endif
```

The initial value of this macro for the core `std::expected` functionality is `202202L`.

However, Monadic Operations were finalized for C++23 with the value `202211L`.

To check for their availability, we can write:

```
#include <expected>
#include <version>

#if defined(__cpp_lib_expected) && __cpp_lib_expected >= 202211L

    // Monadic operations are available

#endif
```

This approach is useful for Standard Library implementations that may have implemented only part of the functionality related to `expected`.

### **Compiling a Program with C++23**

To compile a program with GCC or Clang, we can use the following option:

```
g++ -std=c++23 main.cpp -o main
```

Or:

```
clang++ -std=c++23 main.cpp -o main
```

With Microsoft Visual C++, we can also set the language standard to `/std:c++latest` or the appropriate standard option for the version being used.

However, the compiler option alone does not guarantee support for `std::expected`. The Standard Library must also implement the required functionality.

## **A Complete Practical Example**

To summarize the material, let's examine a relatively realistic example.

Suppose we have an application that receives a user's input, converts the user ID into a number, validates it, and finally retrieves the user's information.

In this design, each step may fail.

First, we define a common error type:

```
#include <expected>
#include <iostream>
#include <string>
#include <string_view>
#include <charconv>

enum class UserError {
    EmptyInput,
    InvalidNumber,
    InvalidId,
    UserNotFound
};
```

Next, we implement the function that converts a string into a number:

```
std::expected<int, UserError> parseId(
    std::string_view text
) {
    if (text.empty()) {
        return std::unexpected(UserError::EmptyInput);
    }

    int id{};

    auto [ptr, ec] = std::from_chars(
        text.data(),
        text.data() + text.size(),
        id
    );

    if (ec != std::errc{} || ptr != text.data() + text.size()) {
        return std::unexpected(UserError::InvalidNumber);
    }

    return id;
}
```

This function uses `std::from_chars` to convert the string into a number without requiring exceptions.

Next, we define the ID validation function:

```
std::expected<int, UserError> validateId(int id) {
    if (id <= 0) {
        return std::unexpected(UserError::InvalidId);
    }

    return id;
}
```

Now, we define a structure for the user's information:

```
struct User {
    int id;
    std::string name;
};
```

Then, we implement the function that retrieves the user's information:

```
std::expected<User, UserError> findUser(int id) {
    if (id != 10) {
        return std::unexpected(UserError::UserNotFound);
    }

    return User{
        10,
        "Ali"
    };
}
```

Finally, we can connect all the operations using `and_then()`:

```
int main() {
    std::string input = "10";

    auto result = parseId(input)
        .and_then(validateId)
        .and_then(findUser);

    if (result) {
        std::cout << "User ID: " << result->id << '\n';
        std::cout << "User Name: " << result->name << '\n';
    } else {
        switch (result.error()) {
            case UserError::EmptyInput:
                std::cerr << "Input is empty\n";
                break;

            case UserError::InvalidNumber:
                std::cerr << "Invalid number\n";
                break;

            case UserError::InvalidId:
                std::cerr << "Invalid user ID\n";
                break;

            case UserError::UserNotFound:
                std::cerr << "User not found\n";
                break;
        }
    }
}
```

This example demonstrates several important features of `std::expected` in practice:

- Each function has a specific and independent responsibility.
- Errors are transferred in a type-safe manner.
- Each step can stop the execution of subsequent operations.
- There is no need to repeatedly check the result after every function call.
- The caller ultimately receives a single result.
- Error-handling logic is separated from the main operational logic.

An important point in this design is that the same error type is used throughout all stages. This is why we can use `and_then()` so easily.

If different stages use different error types, we must perform the appropriate error type conversions.

## **Additional Design Considerations**

### **Comparing expected Objects**

The `std::expected` type supports the comparison operator `operator==`.

If two objects are in the Success state, their successful values are compared.

If both objects are in the Error state, their error values are compared.

However, if one object is in the Success state and the other is in the Error state, the comparison returns `false`.

For example:

```
std::expected<int, std::string> first = 10;
std::expected<int, std::string> second = 10;

std::expected<int, std::string> third =
    std::unexpected("Error");

std::cout << (first == second); // true
std::cout << (first == third);  // false
```

Of course, the internal types must support the required comparison operation.

### **Does expected Have a reset Function?**

No. Unlike `std::optional`, the `std::expected` type does not have a `reset()` function.

The reason is that `std::expected`, unlike `std::optional`, does not have an empty state.

If we want to invalidate the successful value, we must move the object into an Error state:

```
std::expected<int, std::string> result = 42;

result = std::unexpected("Value is no longer available");
```

This way, the object continues to maintain one of its two valid states.

### **Is expected Suitable for Managing Multi-Stage Operations?**

Yes. This is actually one of its most important advantages.

Using `and_then()`, `transform()`, and other Monadic Operations, we can connect independent operations without repeatedly writing conditions to check for errors.

However, we should not use this capability to create excessively complicated chains.

If a pipeline becomes too long and its readability decreases, splitting it into several independent functions may be a better choice.

## **Summary**

The `std::expected` type is one of the valuable features introduced in the C++23 standard library for designing modern APIs and managing errors explicitly.

It allows us to store a successful result and error information in a single type-safe structure.

The most important points to remember are:

- `std::expected<T, E>` always stores either a value of type `T` or an error of type `E`.
- `std::unexpected` is used to construct and transfer the Error state.
- `std::unexpect` and `std::in_place` allow direct construction of internal values.
- `has_value()` and `operator bool` indicate whether the operation succeeded.
- `operator*` and `operator->` provide access to the successful value and have undefined behavior when the object is in the Error state.
- `value()` throws an exception when no successful value is available.
- `error()` provides access to the stored error information.
- `value_or()` and `error_or()` provide fallback values.
- `std::expected<void, E>` is suitable for operations that do not return a specific value.
- Monadic Operations make it possible to chain operations and manage errors.
- `std::expected` is not a complete replacement for Exception Handling and should be used according to the nature of the error.

**Design Recommendation:** In modern C++ projects, using `std::expected` for predictable errors that are part of a function's contract can make interfaces clearer, reduce reliance on Exception Handling, and provide better separation between operational logic and error-handling logic.

## **References**

For further study and a deeper understanding of the standard's details, the following resources are recommended:

- [cppreference – std::expected](https://en.cppreference.com/w/cpp/utility/expected?utm_source=chatgpt.com) — A reference for the functions, constructors, requirements, and behavior of this type.
- [P0323R12 – std::expected](https://www.open-std.org/JTC1/SC22/WG21/docs/papers/2022/p0323r12.html?utm_source=chatgpt.com) — The original proposal for standardizing `std::expected`.
- [P2505R5 – Monadic Functions for std::expected](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2022/p2505r5.html?utm_source=chatgpt.com) — Details about the design of Monadic Operations.
- [P2549R1 – std::unexpected should have error() as member accessor](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2022/p2549r1.html?utm_source=chatgpt.com) — The rationale behind using `error()` in `std::unexpected`.
- [C++23 – New Library Features](https://en.cppreference.com/w/cpp/23?utm_source=chatgpt.com) — An overview of the new standard library features introduced in C++23.

**Final Takeaway:** If we want to summarize the concept of `std::expected` in a single sentence:

`std::expected<T, E>` allows us to define the success or failure of an operation as part of its return type, rather than reporting failure through a separate mechanism such as exceptions or sentinel values.

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>