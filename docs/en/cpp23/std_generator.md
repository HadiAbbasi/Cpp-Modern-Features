<div align="center">

[🇺🇸 English](./std_generator.md) | [🇮🇷 فارسی](../../fa/cpp23/std_generator.md)

</div>

---

# Introduction to std::generator in C++23

## Introduction

One of the important additions to the Standard Library in C++23 is
`std::generator`, which provides a standardized and straightforward way
to implement Generator Coroutines.

In everyday programming, we commonly use Containers such as
`std::vector`, `std::list`, or `std::array` to produce and store
collections of values. With this approach, all values are generated and
stored in a Container first, after which the consumer retrieves them.

However, it is not always necessary to generate and store all values in
advance. Sometimes, it is more efficient to generate the next value only
when the consumer requests it.

For example, suppose we want to process numbers within a very large
range. Using a `std::vector` to store all these numbers could consume a
significant amount of memory, even though the consumer might only need
the first few values.

This is where the concept of **Lazy Evaluation** becomes important:
values are generated only when requested by the consumer.

`std::generator` is designed precisely for these scenarios. By using the
Coroutine mechanism introduced in C++20, it enables values to be
generated incrementally, on demand.

With `std::generator`, we can write a function that looks similar to an
ordinary function but produces multiple values over the course of its
execution instead of returning a single final result. Whenever a new
value is produced, the Coroutine suspends its execution and transfers
control back to the consumer.

## What Is a Generator?

In programming, a Generator is a function or mechanism that can produce
multiple values sequentially during a single execution.

The main difference between a Generator and an ordinary function lies in
how values are returned.

An ordinary function typically returns a single value to its caller
using `return`, after which its execution ends.

A Generator, however, can produce a value using a mechanism such as
`co_yield`, temporarily suspend its execution, and later resume from
exactly the same point.

To better understand this, suppose we want to generate the numbers 1
through 5.

With a conventional approach, we might first store all the numbers in a
`std::vector`:

``` cpp
#include <iostream>
#include <vector>

std::vector<int> generateNumbers() {
    return {1, 2, 3, 4, 5};
}

int main() {
    for (int number : generateNumbers()) {
        std::cout << number << '\\n';
    }
}
```

In this approach, all numbers are generated and stored in memory before
the loop begins.

With a Generator, however, we can produce each number only when the
consumer requests the next value.

This distinction becomes particularly important when working with large
collections, Data Streams, large files, and algorithms that generate
sequences.

## The Relationship Between Generators and Coroutines

To understand `std::generator`, we first need to understand the concept
of a Coroutine.

Coroutines were introduced into C++20, enabling us to write functions
that can suspend their execution and later resume from the exact point
where they stopped.

Unlike ordinary functions, a Coroutine does not necessarily terminate
when it reaches a suspension point.

C++ provides three important keywords for working with Coroutines:

-   `co_await`: Suspends a Coroutine until an operation or result
    becomes ready.
-   `co_yield`: Produces and provides a value while temporarily
    suspending the Coroutine.
-   `co_return`: Terminates the execution of a Coroutine.

`std::generator` uses the `co_yield` mechanism to provide values
sequentially to its consumer.

An important distinction is that `std::generator` is not a standalone
language feature. It is a Standard Library type introduced in C++23 and
built on top of the Coroutine functionality introduced in C++20.

## Defining and Using std::generator

To use `std::generator`, we need to include the following header:

``` cpp
#include <generator>
```

The general structure of a Generator definition looks like this:

``` cpp
std::generator<int> generateNumbers() {
    co_yield 1;
    co_yield 2;
    co_yield 3;
}
```

In this example, the `generateNumbers` function produces three values
sequentially.

Notice that this function uses `co_yield` instead of the ordinary
`return` statement. Each time a `co_yield` statement is executed, its
corresponding value is made available to the consumer, and the Coroutine
suspends its execution.

We can consume the generated values using a Range-based for loop:

``` cpp
#include <generator>
#include <iostream>

std::generator<int> generateNumbers() {
    co_yield 1;
    co_yield 2;
    co_yield 3;
}

int main() {
    for (int number : generateNumbers()) {
        std::cout << number << '\\n';
    }
}
```

Output:

``` text
1
2
3
```

In this example, all values are not generated when the function is
called. Instead, calling the function creates a Generator, and the
execution of the Coroutine body initially remains suspended.

When the loop starts iterating over the Generator, Coroutine execution
begins. Each subsequent request for the next value resumes execution
from the previous suspension point.

## How Lazy Evaluation Works

One of the most important characteristics of `std::generator` is its
lazy execution behavior.

Consider the following example:

``` cpp
#include <generator>
#include <iostream>

std::generator<int> generateNumbers() {
    std::cout << "Start\\n";

    co_yield 10;

    std::cout << "Generate next value\\n";

    co_yield 20;

    std::cout << "Finish\\n";
}

int main() {
    auto numbers = generateNumbers();

    std::cout << "Generator created\\n";

    auto it = numbers.begin();

    std::cout << "First value: " << *it << '\\n';

    ++it;

    std::cout << "Second value: " << *it << '\\n';

    ++it;

    std::cout << "Generator finished\\n";
}
```

Output:

``` text
Generator created
Start
First value: 10
Generate next value
Second value: 20
Finish
Generator finished
```

This output demonstrates several important points:

-   When `generateNumbers` is called, the Coroutine body is not
    executed.
-   Calling `begin()` starts Coroutine execution and continues until the
    first `co_yield` is reached.
-   Dereferencing the Iterator retrieves the current value.
-   Incrementing the Iterator resumes the Coroutine from its previous
    suspension point.
-   Once the Coroutine reaches its end, the Iterator reaches the end
    state of the Range.

Therefore, value generation is directly synchronized with the consumer's
requests.

**Important:** For this type, `begin()` does not simply return a
ready-to-use Iterator. It resumes the Coroutine to reach the first
value. Consequently, even checking whether a Generator is empty may
require executing part of the Coroutine.

## The Difference Between co_yield, return, and co_return

To use Generators correctly, we need to understand the differences
between these three keywords.

### The return Keyword

The `return` statement in an ordinary function returns a final value to
the caller and terminates the function's execution.

``` cpp
int getNumber() {
    return 10;
}
```

### The co_return Keyword

The `co_return` keyword terminates the execution of a Coroutine.

With `std::generator`, we generally do not need to return a value using
`co_return`, because this type is designed to produce a sequence of
values.

``` cpp
std::generator<int> generateNumbers() {
    co_yield 10;
    co_yield 20;

    co_return;
}
```

In this example, `co_return` simply terminates the Coroutine.

### The co_yield Keyword

The `co_yield` keyword provides a value to the consumer and temporarily
suspends the Coroutine's execution.

``` cpp
std::generator<int> generateNumbers() {
    co_yield 10;
    co_yield 20;
    co_yield 30;
}
```

In this example, three independent values are produced, and the
Coroutine suspends after each one.

  Keyword       Purpose
  ------------- ------------------------------------------------------
  `return`      Returns a result and terminates an ordinary function
  `co_return`   Terminates a Coroutine
  `co_yield`    Produces a value and suspends a Coroutine

An important detail is that `co_yield` is a Coroutine expression at the
language level. Its precise behavior is determined by the `promise_type`
of the Coroutine's return type. With `std::generator`, this behavior is
defined for producing elements of a Range.

## Generating Values Using Loops

One of the primary applications of Generators is producing sequences
whose number of elements is large or whose elements we do not want to
calculate in advance.

For example, we can generate the numbers within a range as follows:

``` cpp
#include <generator>
#include <iostream>

std::generator<int> generateRange(int start, int end) {
    for (int i = start; i <= end; ++i) {
        co_yield i;
    }
}

int main() {
    for (int number : generateRange(1, 5)) {
        std::cout << number << ' ';
    }
}
```

Output:

``` text
1 2 3 4 5
```

With this implementation, unlike using a `std::vector`, we do not need
to store all numbers in memory.

The next value is calculated only when the consumer requests the next
iteration.

## Generating Infinite Sequences

One of the interesting capabilities of Generators is that they can
produce infinite sequences.

For example, consider generating natural numbers:

``` cpp
#include <generator>
#include <iostream>

std::generator<int> naturalNumbers() {
    int number = 1;

    while (true) {
        co_yield number++;
    }
}

int main() {
    int count = 0;

    for (int number : naturalNumbers()) {
        std::cout << number << ' ';

        if (++count == 10) {
            break;
        }
    }
}
```

Output:

``` text
1 2 3 4 5 6 7 8 9 10
```

In this example, the loop inside the Generator never terminates.
However, this is not a problem because the Coroutine suspends after each
`co_yield`.

The consumer loop requests only ten values and then stops iteration
using `break`.

When the Generator's lifetime ends, its Coroutine is also destroyed.

**Note:** Infinite sequences should be used with consumers that have a
way to stop iteration. Using such a Generator with an algorithm that
expects the Range to terminate can result in infinite execution.

## Generating the Fibonacci Sequence

One suitable example for demonstrating the power of Generators is
producing the Fibonacci sequence.

With a conventional approach, we might store all values in a Container.
With a Generator, however, we can produce only the values we need.

``` cpp
#include <generator>
#include <iostream>

std::generator<unsigned long long> fibonacci() {
    unsigned long long a = 0;
    unsigned long long b = 1;

    while (true) {
        co_yield a;

        auto next = a + b;
        a = b;
        b = next;
    }
}

int main() {
    int count = 0;

    for (auto number : fibonacci()) {
        std::cout << number << ' ';

        if (++count == 15) {
            break;
        }
    }
}
```

Output:

``` text
0 1 1 2 3 5 8 13 21 34 55 89 144 233 377
```

In this implementation, the calculation state is maintained in the `a`
and `b` variables.

An important detail is that these variables are not destroyed after each
`co_yield`. The Coroutine's state is preserved while suspended, and when
it is resumed, the calculations continue from the same point.

However, this example uses `unsigned long long`, which has a limited
numeric range. Eventually, Fibonacci calculations will exceed the range
representable by this type. Therefore, generating the sequence without
this numeric limitation requires a larger numeric type or an Arbitrary
Precision library.

## Using std::generator with Ranges

One of the most important advantages of `std::generator` is its
compatibility with the Ranges architecture introduced in C++20.

Since a Generator is a Range, we can use standard Range Adaptors to
filter, transform, and limit its values.

For example, suppose we want to retrieve the first ten even numbers from
a Generator:

``` cpp
#include <generator>
#include <iostream>
#include <ranges>

std::generator<int> naturalNumbers() {
    int number = 1;

    while (true) {
        co_yield number++;
    }
}

int main() {
    auto numbers = naturalNumbers()
                 | std::views::filter([](int n) {
                       return n % 2 == 0;
                   })
                 | std::views::take(10);

    for (int number : numbers) {
        std::cout << number << ' ';
    }
}
```

Output:

``` text
2 4 6 8 10 12 14 16 18 20
```

In this example:

-   `std::views::filter` allows only even numbers through.
-   `std::views::take` limits the output to ten elements.
-   The Generator is resumed only as much as the consumer needs.

This combination allows us to separate the data generation process from
the data processing logic.

In other words, the Generator is responsible for producing values, while
Range Adaptors are responsible for changing how those values are viewed
and processed.

## Comparing std::generator with std::vector

A natural question is: if we can generate a collection of values using
`std::vector`, why do we need Generators?

The answer depends on how the data is produced and consumed.

With `std::vector`, all elements are stored in memory, and we can access
them repeatedly in different ways.

With `std::generator`, however, elements are generated incrementally and
are generally intended to be consumed in a single pass.

  -----------------------------------------------------------------------
  Feature                 `std::vector`           `std::generator`
  ----------------------- ----------------------- -----------------------
  Element generation      Usually before          On demand
                          consumption             

  Stores all elements     Yes                     No

  Memory consumption      Proportional to the     Proportional to
                          number of elements      Coroutine state and
                                                  required data

  Multiple traversals     Yes                     No

  Random access           Yes                     No

  Iterator Category       Random Access           Input

  Suitable for infinite   No                      Yes
  sequences                                       

  Can be used with Ranges Yes                     Yes

  Can the Range itself be Yes                     No
  copied?                                         
  -----------------------------------------------------------------------

Therefore, Generator is not a general replacement for Containers.

If we need random access, multiple traversals, a known size, or
long-term storage of values, Containers such as `std::vector` are more
appropriate choices.

However, if our goal is to generate values on demand and consume them
incrementally, Generator can be a very suitable choice.

## Important Features of std::generator as a Range

To use `std::generator` professionally, we need to understand exactly
which Ranges concepts it models.

### The std::ranges::view Concept

The `std::generator` type derives from `std::ranges::view_interface` and
models the `std::ranges::view` concept.

In the Ranges architecture, a View is a representation of a collection
of elements that does not necessarily own all the underlying data.

For example, `std::views::filter` creates a View that exposes only
elements satisfying a condition without requiring a copy of the original
collection.

Generator is also a View, but its elements are produced through
Coroutine execution.

This allows us to connect a Generator directly to Range Adaptors.

### The std::ranges::input_range Concept

One of the most important technical details about `std::generator` is
that it models the `std::ranges::input_range` concept.

This means that it is Single-pass.

In other words, we cannot expect to traverse a Generator multiple times
from the beginning and obtain the same independent sequence each time,
as we can with `std::vector`.

For example:

``` cpp
auto numbers = generateRange(1, 5);

for (int number : numbers) {
    std::cout << number << ' ';
}

// This is not a second independent traversal.
for (int number : numbers) {
    std::cout << number << ' ';
}
```

We should not rely on the second traversal as an independent iteration
starting from the beginning.

The reason for this limitation is that a Coroutine has a unique, mutable
execution state. Each time it is resumed, its internal state changes.

For this reason, Generator Iterators also cannot be independently copied
like `std::vector` Iterators.

Consequently, algorithms that require a `forward_range` or a stronger
Range category cannot necessarily operate directly on a Generator.

For example, `std::ranges::max_element` requires a Forward Range and
cannot be applied directly to `std::generator`.

If we need such operations, we must first store the values in an
appropriate Container.

### The Difference Between Input Iterator and Forward Iterator

To better understand the limitation above, let's examine the differences
between these two Iterator categories.

An **Input Iterator** is designed to read a sequence in a Single-pass
manner. The consumer can read the current value and advance to the next
one.

A **Forward Iterator**, however, supports multiple independent
traversals. It can also be copied, with each copy advancing
independently of the others.

For example, `std::vector` Iterators are Random Access Iterators and
provide all the capabilities of Forward Iterators as well.

However, `std::generator` Iterators are Input Iterators.

This distinction is not merely a superficial limitation. It follows
directly from the Coroutine execution model and its state management.

## Managing Values by Reference in std::generator

One important capability of `std::generator` is its ability to produce
values by Reference.

So far, our examples have used `std::generator<int>`. In this case, the
Generator provides values to the consumer by Value.

However, sometimes we do not want to copy large objects for every
element. In such situations, we can use References.

For example:

``` cpp
#include <generator>
#include <iostream>
#include <vector>

std::generator<int&> generateReferences(std::vector<int>& values) {
    for (int& value : values) {
        co_yield value;
    }
}

int main() {
    std::vector<int> numbers{10, 20, 30};

    for (int& number : generateReferences(numbers)) {
        number *= 2;
    }

    for (int number : numbers) {
        std::cout << number << ' ';
    }
}
```

Output:

``` text
20 40 60
```

In this example, instead of producing copies of the elements, the
Generator provides References to the original `std::vector` elements.

Consequently, modifying a value received by the consumer directly
modifies the corresponding value in the original Container.

### Using const Reference

If our goal is only to read elements and we do not want the consumer to
be able to modify them, we can use `const T&`.

``` cpp
#include <generator>
#include <iostream>
#include <string>
#include <vector>

std::generator<const std::string&> generateNames(
    const std::vector<std::string>& names
) {
    for (const auto& name : names) {
        co_yield name;
    }
}

int main() {
    std::vector<std::string> names{
        "Alice",
        "Bob",
        "Charlie"
    };

    for (const auto& name : generateNames(names)) {
        std::cout << name << '\n';
    }
}
```

In this case, elements are provided to the consumer without being
copied, and they cannot be modified through the generated References.

**Important Lifetime Consideration:** Using References in a Generator
requires careful attention to the lifetime of the referenced objects.
The Generator does not own the objects it references. Therefore, the
original objects must remain alive for as long as the References are
being used.

### The Difference Between std::generator`<T>`{=html} and std::generator\<T&\>

These two types differ in how they provide elements:

  -----------------------------------------------------------------------
  Type                                Behavior
  ----------------------------------- -----------------------------------
  `std::generator<T>`                 Produces elements by Value

  `std::generator<T&>`                Provides elements by Mutable
                                      Reference

  `std::generator<const T&>`          Provides elements by Read-only
                                      Reference
  -----------------------------------------------------------------------

The choice between these forms depends on the data type and the
consumer's requirements.

For small and simple data types, producing values is generally a
suitable choice.

For large objects or situations where modifications must affect the
original data, References may be more appropriate.

However, using References does not always mean better performance,
because we must also manage Lifetime and data ownership.

## Producing Values from Other Generators with ranges::elements_of

One important feature of `std::generator` is its support for producing
values from another Range or Generator.

This capability is provided through `std::ranges::elements_of`.

To understand why this is useful, suppose we have a Generator that
produces numbers within a range, and we want another Generator that
provides the outputs of multiple Generators sequentially.

One straightforward approach is to use nested loops:

``` cpp
#include <generator>
#include <iostream>

std::generator<int> generateRange(int start, int end) {
    for (int i = start; i <= end; ++i) {
        co_yield i;
    }
}

std::generator<int> generateAll() {
    for (int number : generateRange(1, 3)) {
        co_yield number;
    }

    for (int number : generateRange(7, 9)) {
        co_yield number;
    }
}

int main() {
    for (int number : generateAll()) {
        std::cout << number << ' ';
    }
}
```

Output:

``` text
1 2 3 7 8 9
```

This approach is perfectly valid. However, `std::generator` provides a
dedicated feature for this purpose that can simplify the code.

### Introducing std::ranges::elements_of

Using `std::ranges::elements_of`, we can tell a Generator to produce the
elements of another Range as its own output.

In other words, instead of producing each element of an inner Generator
again using `co_yield`, we can delegate an entire Range to the current
Generator as a sequence.

``` cpp
#include <generator>
#include <iostream>
#include <ranges>

std::generator<int> generateRange(int start, int end) {
    for (int i = start; i <= end; ++i) {
        co_yield i;
    }
}

std::generator<int> generateAll() {
    co_yield std::ranges::elements_of(generateRange(1, 3));

    co_yield std::ranges::elements_of(generateRange(7, 9));
}

int main() {
    for (int number : generateAll()) {
        std::cout << number << ' ';
    }
}
```

Output:

``` text
1 2 3 7 8 9
```

In this example, the outer Generator first produces all elements of the
first Generator. Once that Generator finishes, it proceeds to the second
one.

An important detail is that `elements_of` treats a Range as a collection
of elements to be produced, rather than producing the Range itself as a
single element.

### The Difference Between co_yield and elements_of

To better understand the two approaches, consider the following:

``` cpp
co_yield value;
```

In this case, a single value is provided to the consumer.

However, with the following:

``` cpp
co_yield std::ranges::elements_of(range);
```

The elements of the specified Range are provided as Generator output,
one after another.

This capability is particularly useful for combining multiple sequences
and implementing recursive algorithms.

## Implementing Recursive Algorithms with std::generator

One very important application of `std::generator` is implementing
recursive traversal algorithms.

For example, suppose we have a Binary Tree and want to produce its
elements using Inorder Traversal.

With a conventional approach, we can write a recursive function that
stores the elements in a Container.

With Generator, however, we can produce each element exactly when it is
encountered during traversal.

``` cpp
#include <generator>
#include <iostream>
#include <ranges>

template<typename T>
struct Tree {
    T value;
    Tree* left = nullptr;
    Tree* right = nullptr;

    std::generator<const T&> inorder() const {
        if (left) {
            co_yield std::ranges::elements_of(left->inorder());
        }

        co_yield value;

        if (right) {
            co_yield std::ranges::elements_of(right->inorder());
        }
    }
};

int main() {
    Tree<int> nodes[] = {
        {4, nodes + 1, nodes + 2},
        {2, nodes + 3, nodes + 4},
        {6, nodes + 5, nodes + 6},
        {1},
        {3},
        {5},
        {7}
    };

    for (const int& value : nodes[0].inorder()) {
        std::cout << value << ' ';
    }
}
```

Output:

``` text
1 2 3 4 5 6 7
```

In this example:

-   We first traverse the left Subtree.
-   We then produce the value of the current Node.
-   Finally, we traverse the right Subtree.

An important detail is that this implementation does not require an
intermediate Container to store the traversal output.

### Why Is elements_of Useful for Recursion?

Suppose that, in a recursive algorithm, each function invocation
produces its own Generator.

In such situations, the parent Generator must be able to provide the
output of the child Generator sequentially.

`std::ranges::elements_of` is designed precisely for combining these
sequences.

Internally, `std::generator` uses a Stack to manage active and nested
Generators. When a Range is delegated using `elements_of`, the Generator
associated with that Range is added to this structure. Once it finishes,
execution of the previous Generator resumes.

This design makes it possible to implement recursion without requiring
repetitive loops to forward individual values.

## Memory Management in std::generator

One important topic when working with Coroutines is memory management
and the preservation of execution state.

In an ordinary function, local variables are typically stored on the
Stack associated with the function call, and their lifetime ends when
the function returns.

A Coroutine, however, can suspend in the middle of its execution and
resume later. Therefore, the state required to continue execution must
be preserved even after the initial function call has returned.

For this reason, Coroutines use a mechanism called **Coroutine State**.

This state contains the information required to resume the Coroutine,
including local variables that must remain accessible after suspension.

### Coroutine Frame Memory

Coroutine execution state is typically stored in memory known as the
Coroutine Frame.

This memory contains information such as:

-   Coroutine execution state
-   Local variables required after suspension
-   Information related to Resume and Suspend
-   Information associated with the Promise and result management

In typical implementations, the Coroutine Frame is allocated
dynamically. However, the standard also permits optimizations such as
allocation elision under specified conditions.

Therefore, we should not assume that every `co_yield` causes a new
memory allocation.

Instead, the Coroutine state is maintained throughout its lifetime, and
each time the Coroutine is resumed, execution continues using the
previously preserved state.

### When Is Memory Released?

When the lifetime of a `std::generator` object ends, its associated
Coroutine resources are also released.

If the Generator contains nested Generators, the management of their
active execution structure is also handled by the standard
implementation.

This demonstrates the importance of RAII when designing Generators.

We should manage Generator ownership clearly and avoid retaining
Iterators whose lifetime extends beyond that of their original
Generator.

## Using Allocators with std::generator

One advanced detail of `std::generator` is its support for Allocators.

The class template is defined as follows:

``` cpp
template<
    class Ref,
    class V = void,
    class Allocator = void
>
class generator;
```

There are three template parameters:

  Parameter     Description
  ------------- ------------------------------------------------------------
  `Ref`         The type of Reference or the type used to provide elements
  `V`           The Value type of the elements; defaults to `void`
  `Allocator`   The Allocator used to manage Coroutine memory

In ordinary usage, we specify only the first parameter:

``` cpp
std::generator<int>
```

However, in specific situations, we can also specify an Allocator.

For example, the Standard Library provides the following type:

``` cpp
std::pmr::generator<int>
```

This type belongs to the `std::pmr` Namespace and is essentially the
following Alias:

``` cpp
namespace std::pmr {
    template<class Ref, class V = void>
    using generator =
        std::generator<
            Ref,
            V,
            std::pmr::polymorphic_allocator<>
        >;
}
```

This capability is useful for applications that use PMR and custom
Memory Resources.

For example:

``` cpp
#include <generator>
#include <memory_resource>
#include <iostream>

std::pmr::generator<int> generateNumbers() {
    co_yield 10;
    co_yield 20;
    co_yield 30;
}

int main() {
    for (int number : generateNumbers()) {
        std::cout << number << ' ';
    }
}
```

In this example, we use the PMR version of Generator.

However, simply using `std::pmr::generator` does not mean that a
particular Memory Resource is automatically selected. To control the
memory resource, we must also consider the Allocator mechanism and how
it is propagated to the Coroutine.

Additionally, custom Allocators must satisfy the requirements imposed on
Allocators by the Standard Library.

## Exception Handling in std::generator

One topic that should be considered when working with Coroutines is how
exceptions are handled.

Suppose an exception occurs while generating one of the values:

``` cpp
#include <generator>
#include <iostream>
#include <stdexcept>

std::generator<int> generateNumbers() {
    co_yield 10;
    co_yield 20;

    throw std::runtime_error("Generation failed");

    co_yield 30;
}

int main() {
    try {
        for (int number : generateNumbers()) {
            std::cout << number << '\\n';
        }
    }
    catch (const std::exception& ex) {
        std::cout << "Exception: " << ex.what() << '\\n';
    }
}
```

Output:

``` text
10
20
Exception: Generation failed
```

In this example, the first two values are generated successfully.
However, when the consumer requests the next value, an exception occurs.

An important detail is that the exception is observed at the point where
the consumer resumes the Coroutine.

In other words, Generators allow exceptions that occur inside the
Coroutine body to be propagated to the consumer.

Internally, the Generator's `promise_type` provides a mechanism for
handling exceptions and stores any unhandled exception so that it can be
rethrown to the consumer when the Coroutine is resumed.

Therefore, if the data generation operation can throw exceptions,
appropriate exception handling should also be implemented on the
consumer side.

## Important Considerations About Lifetime and References

One of the most common mistakes when working with Coroutines is
overlooking the lifetime of parameters and objects used inside a
Coroutine.

Consider the following function:

``` cpp
#include <generator>
#include <string>

std::generator<char> characters(const std::string& text) {
    for (char ch : text) {
        co_yield ch;
    }
}
```

Now consider using it as follows:

``` cpp
auto chars = characters(std::string{"Hello"});

for (char ch : chars) {
    // Process character
}
```

This introduces a Lifetime problem.

The temporary `std::string{"Hello"}` is destroyed at the end of the
function-call expression, even though the Coroutine has not yet executed
or may still need to access it later.

Consequently, when the Coroutine is resumed, the Reference associated
with `text` may be dangling.

### Using Pass by Value as a Solution

In such situations, it is better to receive the parameter by Value:

``` cpp
#include <generator>
#include <string>

std::generator<char> characters(std::string text) {
    for (char ch : text) {
        co_yield ch;
    }
}
```

In this case, the Value parameter is stored in the Coroutine State and
does not disappear when the calling function returns.

Therefore, the Coroutine can access it when needed.

Of course, this does not mean that we should always receive every
parameter by Value.

If we use References, we must guarantee that the original object remains
alive until the Coroutine has finished using it.

**Important Rule:** Reference parameters in Coroutines must be managed
with the same care that we apply to object lifetimes when designing
Asynchronous APIs and Callbacks.

## Comparing Synchronous Generators with Asynchronous Coroutines

We must understand that `std::generator` is designed for producing
synchronous sequences.

This means that when the consumer requests the next value, the Coroutine
executes until it reaches the next value or completes its execution.

However, this behavior differs from Asynchronous Coroutines.

For example, suppose we want to receive data from a network and provide
each piece of data to the consumer as soon as it becomes available.

In such situations, we may need to use `co_await` to wait for an
Asynchronous operation.

However, `std::generator` is not designed for such Coroutines.

In particular, we should not expect to execute an Asynchronous operation
using `co_await` inside the body of a `std::generator` Coroutine.

Asynchronous scenarios require other Abstractions capable of managing
asynchronous operations, Schedulers, and Coroutine resumption.

Therefore:

  Feature                                 std::generator
  --------------------------------------- ----------------
  Execution model                         Synchronous
  Lazy generation                         Yes
  Supports co_yield                       Yes
  Supports co_await                       No
  Suitable for synchronous Data Streams   Yes
  Suitable for asynchronous Network I/O   No

This distinction is very important from a design perspective because
being a Coroutine does not automatically mean that a type provides
Asynchronous execution.

## Performance Considerations

Using `std::generator` can reduce memory consumption in many scenarios.
However, we should not assume that it is always faster than Containers.

To understand this better, we need to examine its different costs.

### Performance Advantages

**1. Reduced Need to Store All Elements**

In many algorithms, we do not need to keep the entire output in memory.

A Generator produces only the required value and can therefore reduce
memory consumption.

**2. Avoiding Unnecessary Computations**

If the consumer needs only a few initial elements, a Generator can avoid
producing the remaining elements.

For example, if we have a sequence containing one million elements but
consume only the first ten, there is no need to calculate all one
million elements.

**3. Separation of Production and Consumption**

A Generator allows us to separate data generation logic from data
processing logic.

In complex software designs, this can help reduce dependencies and
improve reusability.

### Performance Costs

**1. Resume and Suspend Overhead**

Each time a Coroutine suspends and resumes, operations associated with
managing its execution state are performed.

Compared with a simple ordinary loop, these operations can introduce
additional overhead.

**2. Coroutine State Management Overhead**

In many implementations, the Coroutine Frame is allocated dynamically.

This can introduce memory allocation and deallocation costs.

**3. Single-pass Limitation**

Since Generator is an Input Range, we cannot use capabilities such as
multiple traversals and random access in the same way as we can with a
Container.

As a result, some algorithms may require us to store the output in a
Container.

### Is Generator Always Better Than Vector?

No.

Suppose we want to generate one million numbers and then sort, search,
and process them multiple times.

In such situations, storing the data in a `std::vector` may be a more
appropriate choice.

However, if the goal is to process a Data Stream and consume its values
only once, Generator may be a better choice.

Therefore, the choice between Generator and Container should be based on
the data consumption pattern, storage requirements, number of
traversals, and computational costs.

## Practical Applications of std::generator

The `std::generator` feature can be used in various scenarios.

### Processing Large Files

Suppose we have a multi-gigabyte text file and want to process its lines
one by one.

Storing all lines in a `std::vector<std::string>` could consume a
significant amount of memory.

With Generator, we can produce lines incrementally:

``` cpp
#include <generator>
#include <fstream>
#include <string>

std::generator<std::string> readLines(const std::string& filename) {
    std::ifstream file(filename);

    std::string line;

    while (std::getline(file, line)) {
        co_yield line;
    }
}

int main() {
    for (const auto& line : readLines("large.txt")) {
        // Process each line
    }
}
```

In this example, each line is read when the consumer requests it.

However, if the file cannot be opened, this implementation simply
produces an empty Generator. In professional applications, it is better
to handle file-opening and reading errors explicitly.

### Traversing Trees and Graphs

In tree and Graph traversal algorithms, Generator can provide elements
incrementally.

For example:

-   Inorder Traversal
-   Preorder Traversal
-   Postorder Traversal
-   Traversing large trees
-   Generating paths in a Graph

In these scenarios, `std::ranges::elements_of` can be particularly
useful for combining the results of recursive calls.

### Generating Test Data

We can use Generators to produce collections of test data:

``` cpp
#include <generator>
#include <random>
#include <cstdint>

std::generator<std::uint32_t> randomNumbers(std::uint32_t seed) {
    std::mt19937 engine(seed);

    std::uniform_int_distribution<std::uint32_t> distribution(1, 1000);

    while (true) {
        co_yield distribution(engine);
    }
}
```

In this example, random numbers are generated on demand.

The consumer can retrieve as many numbers as it needs.

### Processing Data Streams

In systems where data is produced incrementally, Generator can be used
to build a synchronous Pipeline.

For example:

-   Data generation
-   Data filtering
-   Data transformation
-   Data processing
-   Providing results to the consumer

Combining Generator with Range Adaptors makes it possible to implement
such Pipelines using readable and concise code.

However, for actual Asynchronous Streams, such as network messages or
asynchronous Events, we must use appropriate Asynchronous Abstractions.

## Limitations and Common Mistakes

There are several important points to consider when using
`std::generator`.

### Assuming Generator Is a Container

Generator is not a Container.

It is simply a View of values produced by a Coroutine.

Therefore, we should not expect it to provide capabilities such as
`operator[]`, a general-purpose `size()`, or random access.

### Assuming Generator Supports Multiple Traversals

Generator is a Single-pass Range.

If we need multiple traversals, we must store the output in a Container.

### Ignoring Lifetime

If a Generator holds References to external objects, we must ensure that
those objects remain alive throughout the Generator's use.

This is especially important for Reference parameters and temporary
objects.

### Assuming Generator Provides Asynchronous Execution

`std::generator` is a synchronous Generator.

We should not use it as a replacement for Task or Async Generator
abstractions when implementing Asynchronous operations.

### Using Infinite Sequences Without a Termination Condition

If a Generator produces an infinite sequence, the consumer must have a
way to stop iteration.

Otherwise, the consumer loop may never terminate.

### Assuming Lazy Evaluation Always Improves Performance

Lazy Evaluation can prevent unnecessary computations, but it also
introduces Resume and Suspend overhead.

Therefore, for very simple and frequently executed operations,
performance should be measured under realistic conditions.

## Compiler Support and Feature Test Macro

`std::generator` is part of the C++23 Standard Library.

However, support for a language standard does not necessarily mean that
every feature of its Standard Library has been implemented.

For this reason, when using `std::generator`, we must check both the
Compiler and the Standard Library implementation.

The standard provides the following Macro for detecting support for this
feature:

``` cpp
__cpp_lib_generator
```

The standardized value of this Macro is:

``` cpp
202207L
```

We can check it using the following code:

``` cpp
#include <version>

#if defined(__cpp_lib_generator) && __cpp_lib_generator >= 202207L
    #define HAS_STD_GENERATOR 1
#else
    #define HAS_STD_GENERATOR 0
#endif
```

Of course, to actually use `std::generator`, the corresponding header
must also be available:

``` cpp
#include <generator>
```

### Compiler Support Status

At the time this document was prepared, the general support status was
as follows:

  -----------------------------------------------------------------------
  Compiler / Standard Library         Status
  ----------------------------------- -----------------------------------
  GCC 14 and newer                    Supported in libstdc++

  MSVC                                Supported in Visual Studio 2022
                                      version 17.13 and newer

  Clang                               Depends on the version and the
                                      Standard Library implementation
                                      being used
  -----------------------------------------------------------------------

An important distinction is that Clang and libc++ are two different
projects. A particular version of Clang may support C++20 Coroutines,
while the version of libc++ distributed with it may not yet implement
`std::generator`.

Therefore, checking only the Compiler version is insufficient.

For verification, it is better to check the Feature Test Macro and
compile a small program that includes the corresponding header.

Compiler support references:

-   [cppreference -- C++23 Compiler
    Support](https://en.cppreference.com/w/cpp/compiler_support/23.html)
-   [Microsoft C++ Team -- std::generator
    Support](https://devblogs.microsoft.com/cppblog/)

## Conclusion

`std::generator` is one of the useful features added to the C++23
Standard Library. Using Coroutines introduced in C++20, it enables Lazy
and incremental generation of sequences of values.

Its most important features include:

-   Producing values using `co_yield`.
-   Suspending and resuming Coroutine execution.
-   Generating values on demand.
-   Compatibility with the Ranges architecture.
-   Supporting References to avoid unnecessary copying.
-   Producing infinite sequences.
-   Combining Generators using `std::ranges::elements_of`.
-   Implementing recursive algorithms such as tree traversal.
-   Supporting Allocators and PMR.

However, we must also understand its limitations:

-   Generator is a Single-pass Range.
-   Its Iterators do not support independent traversal like Forward
    Iterators.
-   It is designed for synchronous operations.
-   Lifetime management is especially important when using References.
-   Resume and Suspend operations can introduce performance overhead.

Ultimately, `std::generator` should be considered a tool for incremental
data generation and processing, rather than a replacement for Containers
or every type of Coroutine.

------------------------------------------------------------------------

## References

-   [cppreference --
    std::generator](https://en.cppreference.com/w/cpp/coroutine/generator.html)
-   [cppreference -- Header
    `<generator>`](https://en.cppreference.com/w/cpp/header/generator.html)
-   [WG21 -- P2502R2:
    std::generator](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2022/p2502r2.pdf)
-   [Microsoft C++ Team -- std::generator: Standard Library Coroutine
    Support](https://devblogs.microsoft.com/cppblog/)
-   [cppreference -- C++23
    Features](https://en.cppreference.com/w/cpp/23.html)


---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>