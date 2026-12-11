<div align="center">

[🇺🇸 English](./std_optional_improvements.md) | [🇮🇷 فارسی](../../fa/cpp23/std_optional_improvements.md)

</div>

---

# Improvements to `std::optional` in C++23

## Introduction

Since its introduction in C++17, `std::optional` has become one of the Standard Library's essential tools for handling optional values.

It allows us to express that a variable may contain a valid value or may contain no value at all, without relying on pointers, sentinel values such as `-1`, or `nullptr` to represent the absence of a value.

For example, consider a function responsible for finding a user by ID. The requested user may or may not exist in the system. In such situations, `std::optional` provides a natural way to represent this possibility:

```cpp
#include <iostream>
#include <optional>
#include <string>

std::optional<std::string> findUser(int id) {
    if (id == 10) {
        return "Hadi";
    }

    return std::nullopt;
}

int main() {
    auto user = findUser(10);

    if (user) {
        std::cout << *user << '\n';
    }
}
```

In earlier versions of C++, although `std::optional` was useful, performing multiple operations on optional values or chaining dependent operations often required writing numerous `if` statements.

C++23 improves this situation by introducing new capabilities known as **Monadic Operations**.

These operations allow us to perform different operations directly on the value contained in a `std::optional` and define appropriate behavior when no value is present, without writing repetitive conditional checks.

The most important improvements to `std::optional` in C++23 are:

- The `and_then` function
- The `transform` function
- The `or_else` function

In this document, we will examine these three operations, how they work, their differences, practical applications, limitations, and important design considerations.

## Understanding Monadic Operations

### What Are Monadic Operations?

To better understand the new capabilities, we should first examine the problem they were designed to solve.

Suppose we have a function that receives an optional integer and doubles its value if it is present.

```cpp
std::optional<int> doubleValue(std::optional<int> value) {
    if (!value) {
        return std::nullopt;
    }

    return *value * 2;
}
```

This code is perfectly valid. However, the problem becomes apparent when we want to perform several operations consecutively.

For example, suppose we have the following operations:

- Check whether a user ID is valid.
- Find the user.
- Retrieve the user's age.
- Convert the age into another value.

With the traditional approach, we must check whether a value exists at every stage:

```cpp
std::optional<int> result;

if (userId) {
    auto user = findUser(*userId);

    if (user) {
        auto age = getAge(*user);

        if (age) {
            result = calculateSomething(*age);
        }
    }
}
```

As the number of operations increases, the number of conditional checks and their nesting also increases.

Monadic Operations allow us to define operations that automatically handle the presence or absence of a value.

In simple terms, instead of asking "Does a value exist?" at every stage, we can directly connect the next operation to the result of the previous one.

In `std::optional`, C++23 introduces three primary operations for this purpose:

| Function | Responsibility |
|---|---|
| `and_then` | Executes the next operation when it returns another `optional`. |
| `transform` | Converts an existing value into a new value. |
| `or_else` | Provides an alternative `optional` when no value is present. |

An important point is that these operations execute the supplied callable only when necessary. Therefore, if the `optional` is empty, the operation chain naturally stops.

## Introducing the and_then Function

The `and_then` function is useful when we want to perform another operation based on the value contained in an `optional`, and that operation also returns a `std::optional`.

### A Simple Example

Suppose we have a function that receives an integer and returns an `optional<int>`:

```cpp
#include <optional>

std::optional<int> divide(int value) {
    if (value == 0) {
        return std::nullopt;
    }

    return 100 / value;
}
```

Now, suppose we have an `optional<int>` and want to perform the division operation using its contained value.

With the traditional approach, we must first check whether a value exists:

```cpp
std::optional<int> number = 10;

std::optional<int> result;

if (number) {
    result = divide(*number);
}
```

In C++23, we can perform the same operation using `and_then`:

```cpp
std::optional<int> number = 10;

auto result = number.and_then(divide);
```

The following happens in this example:

- If `number` contains a value, the `divide` function is executed.
- The value contained in `number` is passed to `divide`.
- The result returned by `divide` is directly returned as the result of `and_then`.
- If `number` is empty, `divide` is not executed, and the result is also an empty `optional`.

### An Important Difference Between and_then and transform

One of the most important things to understand about `and_then` is the return type of the callable passed to it.

The callable passed to `and_then` must itself return a `std::optional`.

For example:

```cpp
std::optional<int> getValue(int value) {
    return value * 2;
}

std::optional<int> number = 10;

auto result = number.and_then(getValue);
```

This example is valid because `getValue` returns an `optional<int>`.

However, if our function returns an ordinary `int`, using `and_then` is not valid:

```cpp
int doubleValue(int value) {
    return value * 2;
}

std::optional<int> number = 10;

// Compilation error
auto result = number.and_then(doubleValue);
```

The reason is that `and_then` is designed to connect operations that may themselves encounter an absent value.

Therefore, if the next function returns an `optional`, `and_then` is the appropriate choice.

## Introducing the transform Function

The `transform` function is used when we want to convert the value contained in an `optional` into another value without losing its optional nature.

### A Simple Example

Suppose we have an `optional<int>` and want to double its value.

With the traditional approach:

```cpp
std::optional<int> number = 10;

std::optional<int> result;

if (number) {
    result = *number * 2;
}
```

In C++23, we can perform the same operation using `transform`:

```cpp
std::optional<int> number = 10;

auto result = number.transform([](int value) {
    return value * 2;
});
```

The result is still a `std::optional<int>`.

The behavior is as follows:

- If `number` contains a value, the Lambda is executed, and its result is stored in a new `optional`.
- If `number` is empty, the Lambda is not executed, and the result is also empty.

### Changing the Type of the Value Inside an optional

One important application of `transform` is changing the type of the value contained in an `optional`.

For example, suppose we have an integer and want to convert it into a string:

```cpp
#include <iostream>
#include <optional>
#include <string>

int main() {
    std::optional<int> number = 123;

    auto result = number.transform([](int value) {
        return std::to_string(value);
    });

    if (result) {
        std::cout << *result << '\n';
    }
}
```

In this example:

- The original type is `std::optional<int>`.
- The transformation function returns a `std::string`.
- The return type of `transform` is `std::optional<std::string>`.

Therefore, `transform` not only converts the value but also preserves its optional nature.

### Differences Between transform and and_then

These two functions are quite similar in how they work, but there is an important difference between them.

Suppose we have a function that doubles an integer:

```cpp
int doubleValue(int value) {
    return value * 2;
}
```

We should use `transform` with this function:

```cpp
std::optional<int> number = 10;

auto result = number.transform(doubleValue);
```

However, if our function itself returns an `optional`:

```cpp
std::optional<int> divide(int value) {
    if (value == 0) {
        return std::nullopt;
    }

    return 100 / value;
}
```

We should use `and_then`:

```cpp
std::optional<int> number = 10;

auto result = number.and_then(divide);
```

The reason for this difference can be summarized as follows:

| Feature | `transform` | `and_then` |
|---|---|---|
| Callable argument | The value contained in the optional | The value contained in the optional |
| Callable return type | An ordinary value | An optional |
| Operation return type | `optional<U>` | The same optional type returned by the callable |
| Preserves the empty state | Yes | Yes |
| Executes the callable when empty | No | No |

Remembering this simple rule is enough:

- If the next function produces an ordinary value, use `transform`.
- If the next function may itself encounter an absent value and returns an `optional`, use `and_then`.

## Introducing the or_else Function

The previous two functions are used to perform operations on a value that may or may not exist.

However, sometimes we want to perform an alternative operation when no value is present.

For example, suppose we retrieve user information from a database. If the user does not exist, we want to return some default information.

The `or_else` function is designed precisely for such situations.

### A Simple Example

Suppose we have an `optional<int>`:

```cpp
std::optional<int> number = std::nullopt;
```

With the traditional approach, we must write a conditional statement to provide a fallback value:

```cpp
std::optional<int> result = number;

if (!result) {
    result = 100;
}
```

In C++23, we can use `or_else` instead:

```cpp
auto result = number.or_else([] {
    return std::optional<int>{100};
});
```

The behavior of this function is as follows:

- If `number` contains a value, that value is preserved, and the Lambda is not executed.
- If `number` is empty, the Lambda is executed, and its result is returned.

### An Important Note About the Return Type

Unlike `transform`, the callable passed to `or_else` must return a `std::optional` containing the same value type.

For example:

```cpp
std::optional<int> number = std::nullopt;

auto result = number.or_else([] {
    return std::optional<int>{100};
});
```

The following code is invalid:

```cpp
std::optional<int> number = std::nullopt;

// Compilation error
auto result = number.or_else([] {
    return 100;
});
```

This is because `or_else` is not designed to receive an ordinary value. Instead, it expects an alternative `optional`.

### Differences Between or_else and value_or

You may wonder how `or_else` differs from the existing `value_or` function.

Both are used to provide a fallback value when no value is present, but they behave differently.

For example:

```cpp
std::optional<int> number = std::nullopt;

int first = number.value_or(100);

auto second = number.or_else([] {
    return std::optional<int>{100};
});
```

The important differences are:

| Feature | `value_or` | `or_else` |
|---|---|---|
| Return type | An ordinary value `T` | `optional<T>` |
| Fallback value type | `T` or a value convertible to it | `optional<T>` |
| Fallback evaluation | The function argument is evaluated before entering the function | The callable executes only when the optional is empty |
| Preserves optional semantics | No | Yes |

An important detail about `value_or` is that its argument is normally evaluated before the function is called.

Therefore, if constructing the fallback value is expensive, using `or_else` can prevent unnecessary work.

For example:

```cpp
std::optional<int> number = 10;

auto result = number.or_else([] {
    std::cout << "Creating fallback value\n";
    return std::optional<int>{100};
});
```

In this example, because `number` contains a value, the message is not printed.

However, `value_or` cannot provide this kind of lazy evaluation with an ordinary argument.

## Combining Monadic Operations

One of the most important benefits of these functions is the ability to combine them into a chain of operations.

In fact, their main value becomes apparent when several operations depend on one another.

### A Practical Example

Suppose we want to retrieve a user's information and then extract their name.

We have three functions for this purpose:

```cpp
#include <optional>
#include <string>

struct User {
    int id;
    std::string name;
};

std::optional<User> findUser(int id) {
    if (id == 10) {
        return User{10, "Hadi"};
    }

    return std::nullopt;
}

std::optional<std::string> getUserName(const User& user) {
    if (user.name.empty()) {
        return std::nullopt;
    }

    return user.name;
}

std::string toUpperCase(std::string name) {
    for (char& ch : name) {
        if (ch >= 'a' && ch <= 'z') {
            ch -= ('a' - 'A');
        }
    }

    return name;
}
```

Now, we want to:

- Find the user.
- Retrieve the user's name.
- Convert the name to uppercase.

With the traditional approach, we must check each stage separately:

```cpp
std::optional<std::string> result;

auto user = findUser(10);

if (user) {
    auto name = getUserName(*user);

    if (name) {
        result = toUpperCase(*name);
    }
}
```

However, with C++23, we can perform the same operations as follows:

```cpp
auto result = findUser(10)
    .and_then(getUserName)
    .transform(toUpperCase);
```

In this chain:

- The `findUser` function returns an `optional<User>`.
- The `and_then` function passes the `User` value to `getUserName`.
- The result of `getUserName` is an `optional<string>`.
- The `transform` function converts the user's name to uppercase.
- The final result is an `optional<string>`.

An important point is that if any stage produces an empty `optional`, subsequent stages are not executed.

For example, if the user cannot be found, neither `getUserName` nor `toUpperCase` is executed.

This behavior allows the operation chain to handle missing values correctly without requiring nested conditional statements.

### Combining Several Different Operations

We can use all three functions in a single chain.

For example, suppose we want to transform an optional value and provide a fallback if no value is present:

```cpp
#include <iostream>
#include <optional>
#include <string>

int main() {
    std::optional<int> number = 10;

    auto result = number
        .transform([](int value) {
            return std::to_string(value * 2);
        })
        .or_else([] {
            return std::optional<std::string>{"Unknown"};
        });

    if (result) {
        std::cout << *result << '\n';
    }
}
```

In this example:

- If `number` contains a value, it is doubled and then converted into a string.
- If `number` is empty, the value `"Unknown"` is produced.
- In both cases, the final result is an `optional<string>`.

This example demonstrates how transformation and fallback handling can be combined without writing additional conditional statements.

## Understanding Lazy Evaluation

One important characteristic of Monadic Operations is that the supplied callables are executed only when needed.

This behavior is known as Lazy Evaluation.

For example:

```cpp
#include <iostream>
#include <optional>

int main() {
    std::optional<int> number = std::nullopt;

    auto result = number.transform([](int value) {
        std::cout << "Transform executed\n";
        return value * 2;
    });

    std::cout << "Finished\n";
}
```

Output:

```text
Finished
```

As you can see, the message inside the Lambda is not printed because `number` is empty and the `transform` function does not need to execute the Lambda.

The same behavior applies to `and_then` and `or_else`:

| Function | When the Callable Is Executed |
|---|---|
| `and_then` | Only when a value is present |
| `transform` | Only when a value is present |
| `or_else` | Only when no value is present |

This characteristic is particularly important when the operation is expensive or has side effects.

For example, we can perform file reading, database access, or fallback-value generation only when necessary.

However, the lazy behavior of these functions does not mean that every expression passed to them is evaluated lazily. In C++, the arguments of an ordinary function call are evaluated before entering the function.

Therefore, if an operation must be executed lazily, it should be placed inside a Callable.

## Understanding Value Categories and Move Semantics

One important consideration when using Monadic Operations professionally is how the value contained in an `optional` is passed to the callable.

The new `std::optional` operations provide four overloads to handle different Value Categories:

- `&`
- `const &`
- `&&`
- `const &&`

These overloads determine the kind of reference through which the contained value is made available to the callable.

### Using an Lvalue

Suppose we have an ordinary `optional`:

```cpp
std::optional<std::string> name = "Hadi";

auto result = name.transform([](std::string& value) {
    return value.size();
});
```

Since `name` is an Lvalue, its contained value is passed to the Lambda as an Lvalue Reference.

Therefore, we can modify the original value if necessary:

```cpp
std::optional<std::string> name = "Hadi";

name.transform([](std::string& value) {
    value += " Abbasi";
    return value.size();
});
```

In this example, the value contained in `name` is modified.

### Using Rvalues and Move Semantics

If we want to pass the contained value to the callable as an Rvalue, we can use `std::move`:

```cpp
std::optional<std::string> name = "Hadi";

auto result = std::move(name).transform([](std::string&& value) {
    return value.size();
});
```

In this case, the `&&` overload is selected, and the contained value is made available to the Lambda as an Rvalue Reference.

Keep in mind that `std::move` does not perform a move operation by itself. It only enables the appropriate overloads for Move Semantics to be selected.

If the Lambda actually moves the value, the original value may enter a Moved-from state.

Also, after moving from an `optional`, we should not assume that it has become empty. Its engagement state does not necessarily change.

### Differences Between const and Non-const

If an `optional` is `const`, even when using `std::move`, its contained value is passed as a `const T&&`.

Since many Move Constructors require `T&&`, an actual move is generally not possible in this situation, and the operation may instead result in a copy.

Therefore, when designing operations involving large objects, paying attention to Value Categories and whether the input is `const` is important.

## Technical Limitations and Considerations

### Limitations of the and_then Function

The `and_then` function must receive a Callable whose result is a specialization of `std::optional`.

For example:

```cpp
std::optional<int> validOperation(int value) {
    return value;
}
```

Using this function is valid:

```cpp
std::optional<int> number = 10;

auto result = number.and_then(validOperation);
```

However, a function that returns `int`, `std::string`, or `void` cannot be passed directly to `and_then`.

Another point is that the returned `optional` does not necessarily have to be the same type as the original `optional`.

For example:

```cpp
std::optional<int> number = 10;

auto result = number.and_then([](int value) {
    return std::optional<std::string>{
        std::to_string(value)
    };
});
```

Here, the input type is `optional<int>`, while the output type is `optional<string>`.

### Limitations of the transform Function

The `transform` function must produce a valid value that can be stored inside a `std::optional`.

Therefore, the Callable's return type must not be `void`, a Reference, an Array, `std::nullopt_t`, or `std::in_place_t`.

For example, the following code is invalid:

```cpp
std::optional<int> number = 10;

// Invalid: transform cannot store void in optional.
auto result = number.transform([](int value) {
    std::cout << value;
});
```

This is because the Lambda does not return a value, and its return type is `void`.

If our goal is simply to execute a side-effecting operation, we can use `and_then` and return an appropriate `optional` at the end, provided that this design is consistent with the program's logic.

Also, note that `transform` is not designed to produce References. If the transformation function returns a Reference, we cannot expect the result to be an `optional` containing that Reference.

### Limitations of the or_else Function

The `or_else` function must return an `optional` containing the same value type as the original one.

For example, if the original type is `optional<int>`, the fallback function must also return `optional<int>`.

This function also has restrictions related to Copy and Move Construction:

- For the `const &` overload, the contained type must be Copy Constructible.
- For the `&&` overload, the contained type must be Move Constructible.

These requirements exist because when a value is present, the function must be able to return the original `optional` as its result.

### Exception Handling

The `and_then`, `transform`, and `or_else` functions do not guarantee that the supplied Callable executes without throwing an exception.

If the Callable throws an exception, that exception propagates to the caller.

For example:

```cpp
std::optional<int> number = 10;

auto result = number.transform([](int value) {
    if (value < 0) {
        throw std::runtime_error("Invalid value");
    }

    return value * 2;
});
```

If the Lambda executes and throws an exception, the result will not be an empty `optional`. Instead, the exception propagates to the caller.

Therefore, we must distinguish between two concepts:

- An absent value in an `optional`.
- An exception occurring while an operation is being executed.

These two situations are semantically different.

## Comparing std::optional with std::expected

C++23 also introduces another type called `std::expected` into the Standard Library, which is designed for handling operations that may fail.

You may wonder when to use `std::optional` and when to use `std::expected`.

The answer depends on the kind of information we want to provide when an operation fails.

### Using std::optional

If we only care whether a value exists, `std::optional` is an appropriate choice.

For example:

```cpp
std::optional<User> findUser(int id);
```

Here, the user may or may not be found.

If the user does not exist, we do not necessarily need to report any additional reason.

### Using std::expected

However, if we want to provide the reason for an operation's failure in addition to its result, `std::expected` is a more appropriate choice.

```cpp
#include <expected>
#include <string>

std::expected<User, std::string> findUser(int id) {
    if (id <= 0) {
        return std::unexpected("Invalid user ID");
    }

    if (id != 10) {
        return std::unexpected("User not found");
    }

    return User{10, "Hadi"};
}
```

In this example, we have two different reasons for failure, and we can report each one separately.

The `std::expected` type also provides Monadic Operations similar to `and_then`, `transform`, and `or_else` in C++23. However, the meaning of `or_else` in `expected` differs from its meaning in `optional`: it is used to handle the error path.

| Feature | `std::optional` | `std::expected` |
|---|---|---|
| Represents a successful value | Yes | Yes |
| Represents an absent value or failure | Yes | Yes |
| Stores the reason for an error | No | Yes |
| Monadic Operations | Yes, since C++23 | Yes, since C++23 |
| Primary use case | A value may or may not be present | An operation may fail with a specific error |

In general, if the absence of a value is a natural state in the program's logic, `std::optional` is appropriate. If an operation's failure requires reporting its cause, `std::expected` is a better choice.

## Compatibility with C++23

These new `std::optional` operations are part of the C++23 Standard Library. Using them requires both the compiler and the standard library implementation to support these features.

### Checking the Feature Test Macro

To detect whether the standard library supports Monadic Operations, we can use the following macro:

```cpp
#include <optional>

#if defined(__cpp_lib_optional) && __cpp_lib_optional >= 202110L

// Monadic operations are available.

#else

// Monadic operations are not available.

#endif
```

The Feature Test Macro value associated with this functionality is:

```cpp
__cpp_lib_optional == 202110L
```

This macro can also be checked by including the `<version>` header.

Note that simply selecting the `-std=c++23` compiler option does not guarantee that every C++23 Standard Library feature has been implemented in the version being used.

Therefore, it is better to check standard library support in addition to the selected language standard.

### Features That Should Not Be Confused with C++23

C++23 did not introduce every capability currently available for `std::optional`.

For example, the following features belong to C++26:

- Range support, allowing `std::optional` to be used as a Range containing zero or one element.
- The `std::optional<T&>` specialization for storing References.

Therefore, these features should not be considered part of the C++23 improvements.

The primary focus of the C++23 improvements to `std::optional` is the introduction of Monadic Operations.

## Important Design and Usage Considerations

### Use transform for Transformation Operations

If your goal is simply to transform the contained value into another value, it is better to use `transform`.

For example:

```cpp
std::optional<int> number = 10;

auto result = number.transform([](int value) {
    return value * 2;
});
```

Using `and_then` for this kind of operation is not appropriate because the transformation function does not need to produce another `optional`.

### Use and_then for Chained Operations

If the next operation may encounter an absent value, it is better to use `and_then`.

For example:

```cpp
std::optional<User> user = findUser(10);

auto result = user.and_then(getUserName);
```

This approach ensures that if the previous result is empty, the next operation is not executed.

### Use or_else to Provide Fallback Values

If you want to perform an alternative operation when no value is present, `or_else` is an appropriate choice.

The lazy behavior of this function is particularly useful when generating the fallback value is expensive.

### Avoid Overly Complex Chains

Although Monadic Operations make it possible to write long operation chains, we should not sacrifice code readability just to make the code shorter.

For example, if a chain contains many complex Lambdas, it may be better to move some operations into separate functions.

The primary goal of these features is to simplify the handling of data flow and absent values, not merely to reduce the number of lines of code.

### Pay Attention to Side Effects

Since Callable execution depends on the state of the `optional`, some operations may never execute.

Therefore, if you perform operations such as writing to a file, changing an object's state, or sending a network request inside a Lambda, you must account for this behavior.

Whenever possible, these functions should be used for data transformation and processing, while side effects should be managed explicitly and predictably.

## Summary

C++23 makes `std::optional` considerably more flexible by introducing three functions: `and_then`, `transform`, and `or_else`.

Each of these functions has a specific responsibility:

| Function | Primary Purpose |
|---|---|
| `and_then` | Executes the next operation when its result is an `optional`. |
| `transform` | Converts the contained value into a new value. |
| `or_else` | Produces an alternative `optional` when no value is present. |

The most important benefit of these features is the ability to combine different operations without repeatedly writing conditional checks to determine whether a value exists.

As a result, code involving multiple stages of optional-value processing can become more readable, structured, and straightforward.

However, these features are not a complete replacement for `if` statements. When program logic is complex or requires handling multiple distinct execution paths, ordinary conditional statements remain an appropriate choice.

Ultimately, these three functions should be considered tools for expressing data-processing flows more clearly in modern C++.

## References

- [cppreference — std::optional](https://en.cppreference.com/w/cpp/utility/optional)
- [cppreference — std::optional::and_then](https://en.cppreference.com/w/cpp/utility/optional/and_then)
- [cppreference — std::optional::transform](https://en.cppreference.com/w/cpp/utility/optional/transform)
- [cppreference — std::optional::or_else](https://en.cppreference.com/w/cpp/utility/optional/or_else)
- [WG21 — P0798R8: Monadic Operations for std::optional](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2021/p0798r8.html)
- [C++ Working Draft — Optional Objects](https://eel.is/c++draft/optional)

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>