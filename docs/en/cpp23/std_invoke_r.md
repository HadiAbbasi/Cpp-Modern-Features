<div align="center">

[🇺🇸 English](./std_invoke_r.md) | [🇮🇷 فارسی](../../fa/cpp23/std_invoke_r.md)

</div>

---

# `std::invoke_r`**&#x20;in C++23**

The `std::invoke_r` facility is one of the features added to the Standard Library in C++23. It allows a Callable to be invoked while converting its result to a specified return type.

This function is essentially an extension of `std::invoke`. In addition to providing all of its invocation capabilities, it allows the programmer to explicitly specify the expected return type of the invocation.

To understand this feature more clearly, we should first become familiar with the concept of a Callable and the role of `std::invoke`, since `std::invoke_r` is built on the same invocation mechanism.

## **Function Overview and Signature**

The `std::invoke_r` function is defined in the standard `<functional>` header and has been available since C++23.

Its standard signature is as follows:

```
template<class R, class F, class... Args>
constexpr R invoke_r(F&& f, Args&&... args)
    noexcept(std::is_nothrow_invocable_r_v<R, F, Args...>);
```

The template parameters and function arguments are:

| Parameter | Description                                       |
| --------- | ------------------------------------------------- |
| `R`       | The expected return type                          |
| `F`       | The type of the Callable                          |
| `Args...` | The types of the arguments passed to the Callable |
| `f`       | The Callable object to be invoked                 |
| `args...` | The arguments required to invoke the Callable     |

An important point is that `R` is explicitly specified as the first template parameter, while the types `F` and `Args...` are deduced by the compiler.

For example:

```
#include <functional>
#include <iostream>

int calculate(int a, int b) {
    return a + b;
}

int main() {
    double result = std::invoke_r<double>(calculate, 10, 20);

    std::cout << result << '\n';
}
```

In this example, the `calculate` function receives two integers and returns a value of type `int`. However, by using `std::invoke_r<double>`, the result of the invocation is implicitly converted to `double`.

Therefore, the program outputs `30`, but the type of the `result` variable is `double`.

## **The Main Difference Between std::invoke and std::invoke_r**

To better understand why `std::invoke_r` exists, we should first examine the differences between these two functions.

The `std::invoke` function, introduced in C++17, invokes a Callable with the specified arguments and provides the result using the Callable's actual return type.

In contrast, `std::invoke_r` not only performs the invocation but also allows the programmer to specify the expected return type.

For example:

```
#include <functional>
#include <iostream>
#include <type_traits>

int calculate(int a, int b) {
    return a + b;
}

int main() {
    auto result1 = std::invoke(calculate, 10, 20);

    auto result2 = std::invoke_r<double>(calculate, 10, 20);

    static_assert(std::is_same_v<decltype(result1), int>);
    static_assert(std::is_same_v<decltype(result2), double>);
}
```

In this example:

- `std::invoke` returns the result using its actual type, `int`.
- `std::invoke_r<double>` implicitly converts the result to `double`.

Both functions invoke exactly the same Callable with the same arguments. The execution logic of the original function does not change.

**Important:** Specifying a return type in `std::invoke_r` does not mean that `static_cast` is used to perform arbitrary conversions. The conversion must be valid according to C++ implicit conversion rules.

For example:

```
#include <functional>

int getValue() {
    return 42;
}

int main() {
    auto a = std::invoke_r<double>(getValue);

    // This conversion is not allowed.
    // auto b = std::invoke_r<void*>(getValue);
}
```

Converting `int` to `double` is valid, but an implicit conversion from `int` to `void*` is not.

Therefore, `std::invoke_r` provides greater flexibility when specifying the result type without bypassing the language's type conversion rules.

## **Understanding the Callable Concept**

One of the fundamental concepts for understanding `std::invoke_r` is the notion of a Callable.

In C++, any entity that can be invoked according to the standard `INVOKE` rules can be considered a Callable.

Contrary to a common misconception, a Callable is not limited to ordinary functions.

The most important examples of Callables include:

- Function Pointer
- Function Object or Functor
- Lambda Expression
- Member Function Pointer
- Pointer to Data Member
- `std::reference_wrapper` objects

For example:

```
#include <functional>
#include <iostream>

struct Calculator {
    int value = 100;

    int add(int x) const {
        return value + x;
    }
};

int regularFunction(int x) {
    return x * 2;
}

int main() {
    Calculator calculator;

    // Function Pointer
    auto a = std::invoke_r<double>(regularFunction, 10);

    // Lambda Expression
    auto lambda = [](int x) {
        return x * 3;
    };

    auto b = std::invoke_r<long>(lambda, 10);

    // Member Function Pointer
    auto memberFunction = &Calculator::add;

    auto c = std::invoke_r<double>(
        memberFunction,
        calculator,
        50
    );

    // Pointer to Data Member
    auto memberData = &Calculator::value;

    auto d = std::invoke_r<double>(
        memberData,
        calculator
    );

    std::cout << a << '\n';
    std::cout << b << '\n';
    std::cout << c << '\n';
    std::cout << d << '\n';
}
```

An especially important detail in this example is that even a pointer to a data member can be used as a Callable.

Of course, in this case, invocation does not mean executing a function. Instead, the specified member is accessed from the object, and the result is then converted to type `R` according to the `INVOKE<R>` rules.

This is one of the major advantages of `std::invoke` and `std::invoke_r`: programmers do not need separate invocation mechanisms for different kinds of Callables.

## **Understanding How INVOKE Works**

Behind the scenes, `std::invoke_r` uses a standard mechanism called `INVOKE<R>`.

This mechanism determines how an invocation should be performed depending on the type of Callable.

For example:

- If the Callable is a Function or Lambda, it is invoked like an ordinary function.
- If the Callable is a Member Function Pointer, the member function is invoked on the appropriate object.
- If the Callable is a Data Member Pointer, the specified member is accessed from the object.

After the invocation is performed, the result is handled according to the return type `R`.

There are two main cases:

**Case 1: The return type is not&#x20;**`void`**.**

In this case, the Callable's result must be implicitly convertible to `R`.

```
#include <functional>
#include <iostream>

int calculate() {
    return 100;
}

int main() {
    double result = std::invoke_r<double>(calculate);

    std::cout << result << '\n';
}
```

**Case 2: The return type is&#x20;**`void`**.**

In this case, the Callable's result is discarded, and only the invocation itself is performed.

```
#include <functional>
#include <iostream>

int calculate() {
    std::cout << "Function executed\n";
    return 100;
}

int main() {
    std::invoke_r<void>(calculate);
}
```

In this example, `calculate` is executed and prints the specified message, but its return value is not used.

This feature is useful when we want to invoke Callables with different return types through a common interface without depending on their return values.

## **Forwarding and Reference Semantics**

One of the important characteristics of `std::invoke_r` is its use of Forwarding References to receive the Callable and its arguments.

The function signature uses the following parameters:

```
F&& f
Args&&... args
```

The standard implementation also forwards the arguments to the Callable using `std::forward`.

This preserves the Value Categories of the arguments.

In simple terms, if an argument is passed as an Lvalue, it continues to be forwarded as an Lvalue. If it is passed as an Rvalue, its Rvalue nature is preserved.

For example:

```
#include <functional>
#include <iostream>
#include <string>

void process(std::string& value) {
    std::cout << "Lvalue\n";
}

void process(std::string&& value) {
    std::cout << "Rvalue\n";
}

int main() {
    std::string text = "Hello";

    std::invoke_r<void>(process, text);

    std::invoke_r<void>(process, std::string{"World"});
}
```

Output:

```
Lvalue
Rvalue
```

Therefore, unlike some simple Wrappers, `std::invoke_r` does not discard the Value Categories of its arguments.

The same principle applies to the Callable itself, since the `F&&` parameter is used together with `std::forward<F>`.

This characteristic is particularly important for Callables that provide different overloads based on `&` and `&&` qualifiers.

## **Return Type Conversion and Its Limitations**

One of the most important considerations when using `std::invoke_r` is the difference between Implicit Conversion and Explicit Conversion.

The `std::invoke_r` function implicitly converts the result to the specified type `R`.

Consequently, even if a conversion can be performed using `static_cast`, it does not necessarily mean that using `std::invoke_r` with that return type is valid.

For example:

```
#include <functional>

struct Number {
    explicit operator int() const {
        return 42;
    }
};

Number createNumber() {
    return {};
}

int main() {
    auto a = static_cast<int>(createNumber());

    // Invalid: explicit conversion is not an implicit conversion.
    // auto b = std::invoke_r<int>(createNumber);
}
```

In this example, the conversion from `Number` to `int` is defined as Explicit.

Therefore, `static_cast<int>` is valid, but `std::invoke_r<int>` cannot use this Explicit conversion.

This limitation is intentional and is consistent with the standard `INVOKE<R>` rules.

**Design Consideration:** If a Callable's design requires an Explicit conversion, it is better to perform that conversion inside the Callable itself and return the appropriate result.

## **Discarding the Return Value with void**

Using `std::invoke_r<void>` is not merely an ordinary type conversion. It means invoking the Callable and discarding its result.

This has an important application when designing systems that work with collections of Callbacks.

Suppose we have several Callables that produce different return types:

```
#include <functional>
#include <iostream>

int calculate(int x) {
    return x * 2;
}

double getTemperature() {
    return 25.5;
}

void printMessage() {
    std::cout << "Hello\n";
}

int main() {
    std::invoke_r<void>(calculate, 10);

    std::invoke_r<void>(getTemperature);

    std::invoke_r<void>(printMessage);
}
```

In this example, all three Callables are invoked through the same interface, regardless of their actual return types.

This feature can be useful when designing Callback Systems, Event Dispatchers, and general-purpose operation execution systems.

However, keep in mind that `void` only discards the invocation result. It does not affect the function arguments or its internal operations.

## **Reference Safety and Returning References**

One subtle and important aspect of `std::invoke_r` is its handling of References and its prevention of certain Dangling Reference situations.

Suppose a Callable produces a temporary value and we want to receive the result as a Reference.

```
#include <functional>
#include <string>

std::string createText() {
    return "Hello";
}

int main() {
    // Invalid: the result would be a dangling reference.
    // std::invoke_r<const std::string&>(createText);
}
```

In this example, `createText` returns a temporary object of type `std::string`.

If the result is converted to `const std::string&`, the Reference would bind to a Temporary.

To prevent this situation, C++23 introduces a specific restriction in the `INVOKE<R>` rules.

If converting the invocation result to the return type `R` would create a Reference from a Temporary, the operation is ill-formed.

This check is related to the following standard Trait:

```
std::reference_converts_from_temporary_v
```

This Trait was introduced in C++23 and determines whether a conversion would create a Reference from a Temporary.

An important point is that this restriction is not merely a programming recommendation. It is part of the standard rules governing the validity of an `INVOKE<R>` operation.

However, this feature is not a complete replacement for Lifetime Analysis. For example, if a Callable itself returns an invalid Reference to memory whose Lifetime has already ended, `std::invoke_r` cannot generally detect such an error.

## **Exception Handling and noexcept**

The `std::invoke_r` function supports Conditional `noexcept`.

The corresponding expression in its signature is:

```
noexcept(std::is_nothrow_invocable_r_v<R, F, Args...>)
```

This expression depends on the standard Trait `std::is_nothrow_invocable_r`.

If invoking the Callable and converting its result to `R` can both be performed without throwing an Exception, `std::invoke_r` is also `noexcept`.

Otherwise, it is not.

Consider the following example:

```
#include <functional>
#include <type_traits>

int safeFunction(int x) noexcept {
    return x * 2;
}

int unsafeFunction(int x) {
    return x * 2;
}

int main() {
    constexpr bool a =
        noexcept(std::invoke_r<double>(safeFunction, 10));

    constexpr bool b =
        noexcept(std::invoke_r<double>(unsafeFunction, 10));

    static_assert(a);
    static_assert(!b);
}
```

In this example, `safeFunction` is declared with the `noexcept` specifier. Therefore, invoking it and converting its result to `double` are also guaranteed not to throw an Exception.

However, `unsafeFunction` does not provide such a guarantee.

**Important:** Conditional `noexcept` is not limited to the Callable itself. The conversion of the return value must also be considered when determining whether the operation is non-throwing.

For example, the Callable itself might not throw any Exceptions, but converting its result to the requested type could potentially throw.

In such circumstances, `std::invoke_r` is not `noexcept` either.

Also, declaring this function `noexcept` does not mean that Exceptions are prevented. If the function or the conversion operation throws an Exception during a non-`noexcept` invocation, that Exception is propagated to the caller.

## **Relationship with Type Traits**

One of the important advantages of `std::invoke_r` is its direct compatibility with standard Type Traits.

Several Traits for checking the invocability of Callables were introduced in C++17 and continue to play an important role when using `std::invoke_r` in C++23.

The most important ones are:

| Trait                           | Purpose                                                                   |
| ------------------------------- | ------------------------------------------------------------------------- |
| `std::is_invocable`             | Checks whether a Callable can be invoked                                  |
| `std::is_invocable_v`           | Variable Template version of the previous Trait                           |
| `std::is_invocable_r`           | Checks whether a Callable can be invoked with a specified return type     |
| `std::is_invocable_r_v`         | Variable Template version of the previous Trait                           |
| `std::is_nothrow_invocable`     | Checks whether an invocation is non-throwing                              |
| `std::is_nothrow_invocable_v`   | Variable Template version of the previous Trait                           |
| `std::is_nothrow_invocable_r`   | Checks whether an invocation with a specified return type is non-throwing |
| `std::is_nothrow_invocable_r_v` | Variable Template version of the previous Trait                           |

In fact, the primary condition for `std::invoke_r` to participate in Overload Resolution is that the following expression evaluates to `true`:

```
std::is_invocable_r_v<R, F, Args...>
```

For example:

```
#include <functional>
#include <type_traits>

int calculate(int x) {
    return x * 2;
}

struct ExplicitNumber {
    explicit operator int() const {
        return 10;
    }
};

ExplicitNumber getNumber() {
    return {};
}

int main() {
    static_assert(
        std::is_invocable_r_v<double, decltype(calculate)&, int>
    );

    static_assert(
        !std::is_invocable_r_v<void*, decltype(calculate)&, int>
    );

    static_assert(
        !std::is_invocable_r_v<int, decltype(getNumber)&>
    );
}
```

Three different situations are examined in this example:

- Invoking `calculate` with a `double` return type is valid.
- Converting the result of `calculate` to `void*` is invalid.
- Converting the result of `getNumber` to `int` is also invalid because the Conversion Operator is Explicit.

These Traits are extremely valuable when designing Generic Libraries because they allow us to check whether a Callable can be invoked and its result converted before actually executing it.

## **Applications in Generic Programming**

One of the important applications of `std::invoke_r` is the design of Generic Functions and Template Libraries.

Suppose we want to design a general-purpose function that accepts any type of Callable, passes the required arguments to it, and provides the result using a specified return type.

Without `std::invoke_r`, we would have to manage the Callable invocation and result conversion separately.

However, with this feature, these operations can be combined into a single standard interface.

```
#include <functional>
#include <iostream>
#include <string>
#include <utility>

template<typename R, typename F, typename... Args>
R execute(F&& callable, Args&&... args) {
    return std::invoke_r<R>(
        std::forward<F>(callable),
        std::forward<Args>(args)...
    );
}

int main() {
    auto a = execute<double>(
        [](int x, int y) {
            return x + y;
        },
        10,
        20
    );

    auto b = execute<std::string>(
        [] {
            return "Hello C++23";
        }
    );

    execute<void>(
        [] {
            std::cout << "Operation completed\n";
        }
    );

    std::cout << a << '\n';
    std::cout << b << '\n';
}
```

In this example, the `execute` function is designed independently of the Callable's actual type and return type.

It can accept a Lambda, Function Pointer, or Functor and handle the result according to the specified type `R`.

However, keep in mind that using `std::invoke_r` does not make every possible conversion valid. All Implicit Conversion restrictions and `INVOKE<R>` rules still apply.

### **Applications in Callback System Design**

One practical scenario for using `std::invoke_r` is designing Callback Systems that require a specific return-type contract.

Suppose a system is responsible for executing different Callbacks, but it does not care about the values they return.

In this situation, all Callbacks can be invoked with a `void` return type.

```
#include <functional>
#include <iostream>
#include <string>
#include <utility>

template<typename F, typename... Args>
void executeCallback(F&& callback, Args&&... args) {
    std::invoke_r<void>(
        std::forward<F>(callback),
        std::forward<Args>(args)...
    );
}

int main() {
    executeCallback([] {
        std::cout << "First callback\n";
    });

    executeCallback([] {
        return 100;
    });

    executeCallback([](const std::string& message) {
        std::cout << message << '\n';
        return true;
    }, std::string{"Third callback"});
}
```

In this example, the Callbacks can produce different return types, but the system's public interface only deals with `void` operations.

This approach is useful in Event Dispatchers, Task Processing Systems, and general-purpose operation execution mechanisms.

However, if we want to store Callbacks in a Container, concerns such as Type Erasure, Callable ownership, and Signature compatibility must be handled separately. `std::invoke_r` does not take responsibility for these aspects.

## **Applications with Member Function Pointers**

As mentioned earlier, one of the important capabilities of `std::invoke_r` is its support for Member Function Pointers.

This is particularly important in Generic Programming because both ordinary Function Pointers and Member Function Pointers can be handled through a single mechanism without writing separate Overloads for them.

For example:

```
#include <functional>
#include <iostream>

class User {
public:
    int age = 30;

    int getAge() const {
        return age;
    }
};

int main() {
    User user;

    auto memberFunction = &User::getAge;

    auto result1 = std::invoke_r<double>(
        memberFunction,
        user
    );

    auto memberData = &User::age;

    auto result2 = std::invoke_r<double>(
        memberData,
        user
    );

    std::cout << result1 << '\n';
    std::cout << result2 << '\n';
}
```

In this example, both types of Member Pointer are invoked through the same interface.

An important point is that when using a Member Function Pointer, the target object must be passed as the next argument.

The same rule applies when accessing a Data Member.

### **Using a Pointer to an Object**

The `INVOKE` mechanism is not limited to direct objects. It can also handle pointers to objects.

```
#include <functional>
#include <iostream>

class Calculator {
public:
    int multiply(int x) const {
        return x * 10;
    }
};

int main() {
    Calculator calculator;

    Calculator* ptr = &calculator;

    auto memberFunction = &Calculator::multiply;

    auto result = std::invoke_r<double>(
        memberFunction,
        ptr,
        5
    );

    std::cout << result << '\n';
}
```

In this example, instead of passing the object itself, we pass its pointer to `std::invoke_r`.

The `INVOKE` mechanism correctly determines that the Member Function must be invoked on the pointed-to object.

### **Using std::reference_wrapper**

Another supported case is the use of `std::reference_wrapper`.

```
#include <functional>
#include <iostream>

class Calculator {
public:
    int add(int x) const {
        return x + 100;
    }
};

int main() {
    Calculator calculator;

    auto memberFunction = &Calculator::add;

    auto result = std::invoke_r<double>(
        memberFunction,
        std::ref(calculator),
        50
    );

    std::cout << result << '\n';
}
```

In this example, `std::ref` creates a `std::reference_wrapper`, and `std::invoke_r` can use it to access the original object.

This feature is useful in situations where a Reference to an object needs to be stored in structures such as Containers or Wrappers.

## **Difference Between std::invoke_r and static_cast**

A natural question might arise: if the primary purpose of `std::invoke_r` is to convert the return type, why not simply use `static_cast`?

In fact, `static_cast` and `std::invoke_r` serve different purposes.

`static_cast` performs a type conversion, whereas `std::invoke_r` is also responsible for invoking the Callable.

For example:

```
#include <functional>
#include <iostream>

int calculate(int x) {
    return x * 2;
}

int main() {
    double a = static_cast<double>(calculate(10));

    double b = std::invoke_r<double>(calculate, 10);

    std::cout << a << '\n';
    std::cout << b << '\n';
}
```

In this example, both approaches produce the same result.

However, the main difference becomes apparent when the Callable is a Member Function Pointer or another type of Callable.

In such situations, `std::invoke_r` handles both the invocation and the result conversion.

Of course, using `static_cast` inside a generic Wrapper is still possible, but it is not fully equivalent to the `INVOKE<R>` rules, particularly regarding Implicit Conversion, Reference Safety, and Member Pointer invocation.

## **Difference Between std::invoke_r and std::invoke_result**

Another related facility is `std::invoke_result`, which was introduced in C++17.

This Trait determines the result type of invoking a Callable without actually executing it.

For example:

```
#include <functional>
#include <type_traits>

int calculate(int x) {
    return x * 2;
}

int main() {
    using Result = std::invoke_result_t<
        decltype(calculate)&,
        int
    >;

    static_assert(std::is_same_v<Result, int>);
}
```

In this example, the actual return type of `calculate` is `int`.

However, if we want to determine whether the result of this function can be implicitly converted to `double`, we should use `std::is_invocable_r`.

Therefore, the differences between these facilities can be summarized as follows:

| Facility                      | Responsibility                                                            |
| ----------------------------- | ------------------------------------------------------------------------- |
| `std::invoke`                 | Invokes a Callable                                                        |
| `std::invoke_r`               | Invokes a Callable while handling a specified return type                 |
| `std::invoke_result`          | Extracts the actual result type of an invocation                          |
| `std::is_invocable`           | Checks whether an invocation is valid                                     |
| `std::is_invocable_r`         | Checks whether an invocation is valid with a specified return type        |
| `std::is_nothrow_invocable_r` | Checks whether an invocation with a specified return type is non-throwing |

Together, these facilities provide powerful tools for designing Generic Libraries.

## **Using Concepts**

Concepts were introduced in C++20 and provide a more readable way to express Template constraints.

Using Concepts, we can check whether a Callable is compatible with the specified arguments and expected return type.

For example:

```
#include <concepts>
#include <functional>
#include <type_traits>
#include <utility>

template<typename F, typename R, typename... Args>
concept InvocableAs =
    std::is_invocable_r_v<R, F, Args...>;

template<typename R, typename F, typename... Args>
requires InvocableAs<F, R, Args...>
R execute(F&& callable, Args&&... args) {
    return std::invoke_r<R>(
        std::forward<F>(callable),
        std::forward<Args>(args)...
    );
}

int main() {
    auto result = execute<double>(
        [](int x) {
            return x * 2;
        },
        10
    );
}
```

In this example, the `InvocableAs` Concept specifies that the Callable must be invocable with the provided arguments and that its result must be implicitly convertible to type `R`.

Consequently, if the Callable is incompatible with the expected contract, the Template constraint will not be satisfied.

For simple examples, however, we can use the standard Trait directly, without defining a new Concept.

A custom Concept becomes more useful when we want to apply the same constraint under a consistent name and contract across different parts of a Library.

## **constexpr and Compile-Time Evaluation**

The `std::invoke_r` function was introduced in C++23 with the `constexpr` specifier.

Therefore, it can be used during compile-time evaluation when the necessary conditions are satisfied.

For example:

```
#include <functional>

constexpr int calculate(int x) {
    return x * 2;
}

constexpr double result =
    std::invoke_r<double>(calculate, 10);

static_assert(result == 20.0);
```

In this example, both the function invocation and the result conversion are performed at compile time.

However, the fact that `std::invoke_r` is `constexpr` does not mean that every Callable can necessarily be executed at compile time.

The Callable, its arguments, and all operations involved must satisfy the requirements for Constant Evaluation.

## **Feature-test Macro**

To determine whether a Standard Library implementation supports `std::invoke_r`, we can use its standard Feature-test Macro.

The name of this Macro is:

```
__cpp_lib_invoke_r
```

Its standardized value is `202106L`.

For example:

```
#include <functional>

#if defined(__cpp_lib_invoke_r) && \
    __cpp_lib_invoke_r >= 202106L

    #define HAS_STD_INVOKE_R 1

#else

    #define HAS_STD_INVOKE_R 0

#endif

int main() {
    return HAS_STD_INVOKE_R ? 0 : 1;
}
```

This approach is particularly useful when a Library is intended to work with different Standard Library implementations.

An important point is that support for a language standard and support for Standard Library features are not always exactly the same.

Therefore, simply enabling C++23 mode in the Compiler does not guarantee that all new Standard Library features are available.

It is better to use the corresponding Feature-test Macro to check whether `std::invoke_r` is supported.

## **Important Notes and Common Mistakes**

There are several points to consider when using `std::invoke_r`, especially when designing professional C++ code.

### **Confusing Implicit Conversion with Explicit Conversion**

The most important mistake is assuming that `std::invoke_r` performs every conversion that would be possible with `static_cast`.

As discussed earlier, the result conversion must be valid according to the Implicit Conversion rules.

### **Forgetting the Object Argument for Member Pointers**

When using a Member Function Pointer or Data Member Pointer, the target object must also be passed as an argument.

For example:

```
std::invoke_r<double>(&Calculator::add, calculator, 10);
```

Here, `calculator` is the object on which the member function is invoked.

### **Misunderstanding void**

Using `std::invoke_r<void>` does not prevent the Callable from being executed. The Callable is fully invoked, and only its result is ignored.

### **Ignoring Reference Lifetimes**

If the return type `R` is a Reference, the Lifetime of the target object must be considered.

C++23 rejects certain dangerous conversions from Temporaries to References, but this does not replace proper Lifetime management in program design.

### **Using invoke_r Unnecessarily**

If the goal is simply to invoke a Callable and obtain its actual result, `std::invoke` is the more natural choice.

Using `std::invoke_r` makes more sense when a specific return type is part of your design contract.

## **Limitations and Design Considerations**

Despite its useful capabilities, `std::invoke_r` does not take responsibility for several other concerns:

- It does not store or manage ownership of the Callable.
- It does not perform Type Erasure for Callables.
- It does not automatically enable Explicit conversions.
- It is not responsible for managing the Lifetimes of arguments or objects used by the Callable.
- It does not handle or suppress Exceptions thrown by the Callable.
- It does not provide any guarantee of Thread Safety for Callable operations.
- It is not a replacement for `std::function`, `std::move_only_function`, or other Function Wrappers.

It is also important to understand that using `std::invoke_r` does not necessarily make a program execute faster than using `std::invoke`. These two functions are essentially different interfaces to the same standard invocation mechanism. The choice between them should be based on the requirements of the design.

## **Summary**

The `std::invoke_r` function is a useful addition to the Standard Library in C++23. It allows different types of Callables to be invoked while explicitly specifying the expected return type.

Its main advantage is combining the capabilities of `std::invoke` with control over the result type in a single standard interface.

This feature is particularly valuable in the following areas:

- Generic Programming
- Template Library Design
- Callback Systems
- Event Dispatchers
- Function Adaptation
- Member Function Pointer Handling
- Designing general-purpose interfaces with a specified return-type contract

Ultimately, if we want to summarize the difference between these two functions in a single sentence:

`std::invoke` **invokes a Callable and returns its actual result, whereas** `std::invoke_r` **performs the same operation using a specified return type and following the Implicit Conversion rules.**

## **References**

The following resources are recommended for studying the standard details and exploring additional examples:

- [cppreference – std::invoke, std::invoke_r](https://en.cppreference.com/w/cpp/utility/functional/invoke?utm_source=chatgpt.com)
- [C++ Standard Draft – Invoke Functions](https://eel.is/c++draft/func.invoke?utm_source=chatgpt.com)
- [C++ Standard Draft – Function Objects and INVOKE](https://eel.is/c++draft/func.require?utm_source=chatgpt.com)
- [cppreference – Callable](https://en.cppreference.com/w/cpp/named_req/Callable?utm_source=chatgpt.com)

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>