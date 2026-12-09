<div align="center">

[🇺🇸 English](./std_ranges_fold_right.md) | [🇮🇷 فارسی](../../fa/cpp23/std_ranges_fold_right.md)

</div>

---

# **Comprehensive Guide to std::ranges::fold_right in C++23**

## **Introduction**

One of the most common operations in programming is traversing a collection of elements and combining them to produce a final value. For example, we may want to calculate the sum of elements in a `vector`, compute their product, concatenate multiple strings, or construct a data structure using information from a collection.

In C++, algorithms such as `std::accumulate` are commonly used for these operations. Available since C++98 in the `<numeric>` header, this algorithm is one of the primary tools for performing accumulation operations.

However, there is an important consideration: elements are not always combined in the same way. Sometimes we need to process elements from beginning to end, while in other situations, the result must be calculated by grouping operations from right to left.

C++23 introduces a new family of `fold` algorithms in the Ranges library, providing more flexible ways to perform these operations.

One member of this family is `std::ranges::fold_right`, which implements the Right Fold operation.

Its purpose is to combine the elements of a Range using a right-associative grouping of operations.

This document begins by explaining the concept of Fold, then explores the differences between Left Fold and Right Fold. Finally, it examines the technical details, limitations, practical applications, and important implementation considerations of `std::ranges::fold_right`.

## **What Is Fold?**

Before exploring `fold_right`, it is helpful to understand the concept of Fold.

Suppose we have the following collection of numbers:

```
1, 2, 3, 4, 5
```

We want to combine all these numbers using a specific operation to produce a single final value.

For example, if the operation is addition, the result is:

```
1 + 2 + 3 + 4 + 5 = 15
```

During this process, instead of simply traversing the elements, we combine the result of the previous operation with the next element at each step.

This process is called **Fold**.

In simple terms, Fold is an operation that transforms a collection of elements into a single final result using a combining function and an initial value.

To understand this better, suppose the initial value is zero:

```
Initial Value = 0

0 + 1 = 1
1 + 2 = 3
3 + 3 = 6
6 + 4 = 10
10 + 5 = 15
```

The final result is 15.

An important point is that Fold is not limited to addition. Any function that can combine an accumulated value with an element can be used as a Fold operation.

Examples include:

- Adding numbers.
- Multiplying numbers.
- Concatenating strings.
- Building mathematical expressions.
- Combining multiple values into a data structure.
- Computing a result based on a previous state.

## **Differences Between Left Fold and Right Fold**

One of the most important concepts in Fold algorithms is the direction in which operations are grouped.

There are two primary types of Fold:

- Left Fold
- Right Fold

The difference becomes important when the combining operation is not associative.

### **Understanding Left Fold**

In Left Fold, the operation starts from the left, and the previous result is combined with the next element at each step.

Suppose we have the following elements:

```
1, 2, 3, 4
```

Using Left Fold with subtraction, the computation is grouped as follows:

```
(((1 - 2) - 3) - 4)
```

The calculation proceeds as follows:

```
1 - 2 = -1

-1 - 3 = -4

-4 - 4 = -8
```

Therefore, the result is `-8`.

### **Understanding Right Fold**

In Right Fold, the operations are grouped starting from the right.

Using the same elements and the same subtraction operation, the computation is grouped as follows:

```
(1 - (2 - (3 - 4)))
```

The calculation proceeds as follows:

```
3 - 4 = -1

2 - (-1) = 3

1 - 3 = -2
```

Therefore, the result is `-2`.

**Note:** In these examples, the grouping of operations changes, not the order of the elements in the collection.

### **Comparing the Structure of Both Approaches**

**Left Fold**

\\[ (((1-2)-3)-4)=-8 \\]

**Right Fold**

\\[ (1-(2-(3-4)))=-2 \\]

As you can see, even though the elements and the combining function are identical, the final results are different.

This demonstrates that the direction of Fold can directly affect the result of a computation.

### **When Does the Difference Matter?**

If the combining function is associative, the difference between left-associative and right-associative grouping generally does not affect the result.

For example, with integer arithmetic:

```
(1 + 2) + 3 = 1 + (2 + 3)
```

However, for operations such as subtraction:

```
(1 - 2) - 3 != 1 - (2 - 3)
```

Therefore, we must consider the nature of the combining function when choosing a Fold algorithm.

Another important distinction is that associativity and commutativity are different properties. For example, subtraction is neither associative nor commutative. However, even an associative operation is not necessarily commutative.

## **Introduction to std::ranges::fold_right**

The `std::ranges::fold_right` algorithm was introduced in C++23 and is defined in the `<algorithm>` header.

It combines the elements of a Range using a Binary Operation and an initial value, producing a result through a Right Fold.

The algorithm has two primary overloads:

- An overload based on Iterator and Sentinel.
- An overload based on Range.

The first overload identifies the range of elements using `first` and `last`.

The second accepts the Range itself, eliminating the need to extract its iterators manually.

## **Correct Standard Signature and Required Header**

An important technical detail is that `std::ranges::fold_right` is defined in the standard `<algorithm>` header, not `<numeric>`, unlike `std::accumulate`.

Additionally, the actual exposition-only Concept used in its constraints is `indirectly-binary-right-foldable`. It is an exposition-only Concept, meaning it is used to describe the requirements of the standard and is not directly available for use in user code.

The C++23 overloads can be represented as follows:

```
#include <algorithm>

namespace std::ranges {

    template<
        std::bidirectional_iterator I,
        std::sentinel_for<I> S,
        class T,
        /* indirectly-binary-right-foldable<T, I> */ F
    >
    constexpr auto fold_right(
        I first,
        S last,
        T init,
        F f
    );

    template<
        std::ranges::bidirectional_range R,
        class T,
        /* indirectly-binary-right-foldable<T, std::ranges::iterator_t<R>> */ F
    >
    constexpr auto fold_right(
        R&& r,
        T init,
        F f
    );

}
```

The expressions inside the comments are explanatory and must not be interpreted as actual Concept syntax.

## **Understanding the Parameters of fold_right**

The `fold_right` algorithm has four primary parameters.

| Parameter | Description                               |
| --------- | ----------------------------------------- |
| `first`   | Iterator pointing to the first element    |
| `last`    | Sentinel identifying the end of the Range |
| `init`    | Initial value used by the Fold operation  |
| `f`       | Binary Operation used to combine elements |

In the Range-based overload, the `first` and `last` parameters are replaced by the Range itself.

### **The init Parameter**

The `init` parameter is the initial value from which the Fold operation begins.

For example:

```
std::vector<int> numbers{1, 2, 3, 4};

auto result = std::ranges::fold_right(
    numbers,
    10,
    std::minus{}
);
```

The computation is grouped as follows:

```
1 - (2 - (3 - (4 - 10)))
```

The result is:

```
-5
```

An important point is that the type of `init` does not necessarily have to match the type of the Range elements.

For example, we can combine a Range of integers with an initial value of type `std::string` and produce a string as the final result.

This capability is one of the important advantages of Fold algorithms over many simpler algorithms.

### **The f Parameter**

The `f` parameter is a Binary Function Object, meaning a function that accepts two arguments and produces a result.

In `fold_right`, the order of these two arguments is important:

```
f(element, accumulatedValue)
```

This means:

- The first argument is the current Range element.
- The second argument is the result accumulated from the elements to its right.

For example, consider the following function:

```
auto operation = [](int element, int accumulated) {
    return element - accumulated;
};
```

For the elements `1, 2, 3` and an initial value of zero, the computation proceeds as follows:

```
operation(3, 0) = 3

operation(2, 3) = -1

operation(1, -1) = 2
```

Therefore, the result is `2`.

Do not confuse this argument order with `fold_left`. In Right Fold, the Range element is passed as the first argument, while the accumulated result is passed as the second argument.

## **How the Algorithm Works Internally**

To better understand `fold_right`, we need to know how it processes elements from right to left without creating a reversed copy of the Range.

Suppose we have the following Range:

```
A, B, C, D
```

The initial value is `X`.

The final computation is structured as follows:

```
f(A, f(B, f(C, f(D, X))))
```

To perform this operation, the algorithm needs two capabilities:

- Moving to the end of the Range.
- Moving backward from the end toward the beginning.

This is why it requires a `Bidirectional Iterator`.

### **Processing Steps**

First, the algorithm identifies the end of the Range.

It then combines the last element with the initial value:

```
f(D, X)
```

The result is combined with the preceding element:

```
f(C, result)
```

This process continues until the first element is reached:

```
f(B, result)
```

Finally:

```
f(A, result)
```

**Function invocation order:**

1. `f(D, X)`
2. `f(C, result)`
3. `f(B, result)`
4. `f(A, result)`

The important point is that the function is invoked from the last element toward the first element, but the order of its arguments remains `element` followed by `accumulatedValue`.

### **Conceptual Implementation of the Algorithm**

To better understand the behavior, we can represent the core idea of the algorithm as follows:

```
#include <algorithm>
#include <functional>
#include <iterator>
#include <type_traits>
#include <utility>

template<typename I, typename S, typename T, typename F>
auto my_fold_right(I first, S last, T init, F f) {

    using U = std::decay_t<
        std::invoke_result_t<F&, std::iter_reference_t<I>, T>
    >;

    if (first == last)
        return U(std::move(init));

    I tail = std::ranges::next(first, last);

    U accumulated = std::invoke(
        f,
        *--tail,
        std::move(init)
    );

    while (first != tail) {
        accumulated = std::invoke(
            f,
            *--tail,
            std::move(accumulated)
        );
    }

    return accumulated;
}
```

This code is only an educational representation of the algorithm and is not a replacement for the standard implementation. This version also assumes that the Iterator satisfies the required Bidirectional Iterator properties.

There are several important points to understand about this implementation:

**First:** We use `std::ranges::next` to reach the end of the range. Then, using `--tail`, we move backward toward the beginning.

**Second:** We use `std::move` to transfer the initial value and the accumulated result into subsequent invocations. This allows types that are cheaper to move than to copy to benefit from Move Semantics.

**Third:** The type `U` is not necessarily the same as `T`. This is particularly important and will be examined in the next section.

**Fourth:** If the Range is empty, the initial value is converted to type `U` and returned.

## **Understanding the Return Type and Its Difference from init**

One important aspect of `fold_right` is the return type.

We might assume that because `init` has type `T`, the final result must also have the same type. However, this is not required.

The result type is determined by the return type of the combining function.

Conceptually, it can be expressed as follows:

```
using U = std::decay_t<
    std::invoke_result_t<
        F&,
        std::iter_reference_t<I>,
        T
    >
>;
```

In this expression:

- `F&` represents the combining function as an Lvalue Reference.
- `std::iter_reference_t<I>` represents the reference type obtained by dereferencing the Iterator.
- `T` is the type of the initial value.
- `std::invoke_result_t` determines the result type of invoking the function.
- `std::decay_t` converts the result type into its decayed form.

### **Example of Type Conversion During Fold**

Suppose we have a collection of integers and want to convert them into a string.

```
#include <algorithm>
#include <iostream>
#include <string>
#include <vector>

int main() {

    std::vector<int> numbers{1, 2, 3, 4};

    auto result = std::ranges::fold_right(
        numbers,
        std::string{"END"},
        [](int value, std::string accumulated) {
            return std::to_string(value) + " -> " + accumulated;
        }
    );

    std::cout << result << '\n';
}
```

Output:

```
1 -> 2 -> 3 -> 4 -> END
```

In this example:

- The Range elements are of type `int`.
- The initial value is of type `std::string`.
- The combining function returns `std::string`.
- The final result is also of type `std::string`.

This capability allows us to change the result type during Fold without manually converting the entire Range beforehand.

### **Important Note About Constraints**

The algorithm is not restricted to a Lambda that simply accepts two arguments.

The exposition-only Concept `indirectly-binary-right-foldable` checks a collection of requirements related to invocation, input type compatibility, and the ability to use the Fold result in subsequent iterations.

In general, the function must be able to combine the reference type of a Range element with the initial value type and produce a result that can be used again as the accumulated value in subsequent steps.

Therefore, if the function's return type is incompatible with the input type required by subsequent invocations, the algorithm may fail to compile.

## **The Bidirectional Iterator Requirement**

One of the important differences between `fold_right` and `fold_left` is the Iterator category required by each algorithm.

The `fold_right` algorithm requires a `Bidirectional Iterator`.

This Iterator category supports both forward and backward traversal.

For example:

| Container           | Iterator Category | Supported |
| ------------------- | ----------------- | --------- |
| `std::vector`       | Random Access     | Yes       |
| `std::deque`        | Random Access     | Yes       |
| `std::list`         | Bidirectional     | Yes       |
| `std::map`          | Bidirectional     | Yes       |
| `std::set`          | Bidirectional     | Yes       |
| `std::string`       | Random Access     | Yes       |
| `std::forward_list` | Forward           | No        |
| `std::istream_view` | Input             | No        |

The reason for this restriction is that the algorithm must be able to move from the end of the Range toward its beginning.

### **Why Is a Forward Iterator Not Sufficient?**

Suppose we use `std::forward_list`.

This Container only supports forward traversal.

As a result, we cannot directly move from the last element to its predecessor.

To perform a Right Fold on such a Range, we can first store its elements in a suitable Container and then perform the operation.

For example:

```
#include <algorithm>
#include <forward_list>
#include <vector>

int main() {

    std::forward_list<int> values{1, 2, 3, 4};

    std::vector<int> temporary(
        values.begin(),
        values.end()
    );

    auto result = std::ranges::fold_right(
        temporary,
        0,
        [](int value, int accumulated) {
            return value - accumulated;
        }
    );
}
```

This approach introduces additional memory overhead because a temporary Container must be created.

Therefore, if the original Range does not support backward traversal, we should consider whether Right Fold is actually necessary or whether another approach would be more appropriate.

## **Practical Examples**

Now that we understand the algorithm's internal mechanism, let's explore some practical applications.

### **Example: Subtraction from Right to Left**

In this example, we will examine the practical difference between `fold_right` and `fold_left`.

```
#include <algorithm>
#include <iostream>
#include <vector>

int main() {

    std::vector<int> numbers{10, 5, 2};

    auto left = std::ranges::fold_left(
        numbers,
        0,
        [](int accumulated, int value) {
            return accumulated - value;
        }
    );

    auto right = std::ranges::fold_right(
        numbers,
        0,
        [](int value, int accumulated) {
            return value - accumulated;
        }
    );

    std::cout << "Left Fold: " << left << '\n';
    std::cout << "Right Fold: " << right << '\n';
}
```

Output:

```
Left Fold: -17
Right Fold: 7
```

The Left Fold computation is:

```
((0 - 10) - 5) - 2 = -17
```

The Right Fold computation is:

```
10 - (5 - (2 - 0)) = 7
```

This example clearly demonstrates that the direction of operation grouping and the argument order of the combining function differ between the two algorithms.

### **Example: String Concatenation**

One suitable application of Right Fold is constructing strings when the order of concatenation matters.

```
#include <algorithm>
#include <iostream>
#include <string>
#include <vector>

int main() {

    std::vector<std::string> words{
        "C++",
        "Ranges",
        "Fold"
    };

    auto result = std::ranges::fold_right(
        words,
        std::string{"End"},
        [](const std::string& word,
           const std::string& accumulated) {

            return word + " -> " + accumulated;
        }
    );

    std::cout << result << '\n';
}
```

Output:

```
C++ -> Ranges -> Fold -> End
```

In this example, each element is combined with the result of processing the elements to its right.

This allows the original order of the elements to be preserved in the resulting string.

### **Example: Calculating the Product of Elements**

We can also use `fold_right` for associative operations such as multiplication.

```
#include <algorithm>
#include <functional>
#include <iostream>
#include <vector>

int main() {

    std::vector<int> numbers{2, 3, 4, 5};

    auto result = std::ranges::fold_right(
        numbers,
        1,
        std::multiplies{}
    );

    std::cout << result << '\n';
}
```

Output:

```
120
```

The computation is:

```
2 * (3 * (4 * (5 * 1)))
```

Since integer multiplication is associative, the result of this example is also the same when using Left Fold.

### **Example: Using Projection with a View**

One advantage of Ranges algorithms is that they can be used directly with Views.

Suppose we have a collection of `std::pair` objects and want to include only the `second` value of each pair in the computation.

```
#include <algorithm>
#include <iostream>
#include <ranges>
#include <utility>
#include <vector>

int main() {

    std::vector<std::pair<char, int>> data{
        {'A', 2},
        {'B', 3},
        {'C', 4}
    };

    auto result = std::ranges::fold_right(
        data | std::views::values,
        1,
        [](int value, int accumulated) {
            return value * accumulated;
        }
    );

    std::cout << result << '\n';
}
```

Output:

```
24
```

In this example, `std::views::values` creates a View that exposes only the `second` values of the pairs.

An important point is that we do not need to create a new `vector` containing those values.

The View operates non-owningly on the existing data, and `fold_right` uses it directly as its input Range.

## **Behavior with an Empty Range**

One important consideration when using Fold algorithms is their behavior when the Range is empty.

With `fold_right`, if the Range contains no elements, the combining function is never invoked.

In this case, the initial value is converted to the result type `U` and returned.

For example:

```
#include <algorithm>
#include <iostream>
#include <vector>

int main() {

    std::vector<int> numbers;

    auto result = std::ranges::fold_right(
        numbers,
        100,
        [](int value, int accumulated) {
            return value + accumulated;
        }
    );

    std::cout << result << '\n';
}
```

Output:

```
100
```

This behavior is important because, unlike algorithms that use an existing element from the collection as the initial value, `fold_right` always requires an explicit initial value.

### **Difference Between fold_right and fold_right_last**

C++23 also introduces another algorithm named `std::ranges::fold_right_last`.

The primary difference between these two algorithms is how the initial value is determined.

- `fold_right` uses an initial value supplied by the programmer.
- `fold_right_last` uses the last element of the Range as its initial value.

For example:

```
#include <algorithm>
#include <iostream>
#include <vector>

int main() {

    std::vector<int> numbers{10, 20, 30};

    auto result = std::ranges::fold_right_last(
        numbers,
        [](int value, int accumulated) {
            return value - accumulated;
        }
    );

    if (result)
        std::cout << *result << '\n';
}
```

Output:

```
20
```

The computation is:

```
10 - (20 - 30) = 20
```

Unlike `fold_right`, `fold_right_last` cannot produce an ordinary result of type `U` when the Range is empty. Therefore, its return type is `std::optional<U>`.

If the Range is empty, the result is `std::nullopt`.

Consequently, if we do not have an explicit initial value and want the first step of the computation to start with the last available element, `fold_right_last` is an appropriate choice.

## **Comparing fold_right with Other Fold Algorithms**

C++23 introduces several algorithms for performing Fold operations.

Understanding their differences helps us choose the appropriate algorithm for a particular problem.

| Algorithm                      | Processing Direction | Initial Value | Result Type        |
| ------------------------------ | -------------------- | ------------- | ------------------ |
| `std::ranges::fold_left`       | Left to right        | User-provided | `U`                |
| `std::ranges::fold_right`      | Right to left        | User-provided | `U`                |
| `std::ranges::fold_left_first` | Left to right        | First element | `std::optional<U>` |
| `std::ranges::fold_right_last` | Right to left        | Last element  | `std::optional<U>` |
| `std::accumulate`              | Left to right        | User-provided | `T`                |

### **Difference from std::accumulate**

The `std::accumulate` algorithm has been available since C++98 in the `<numeric>` header.

It processes the elements of a range from beginning to end.

For example:

```
#include <numeric>
#include <vector>

int main() {

    std::vector<int> numbers{1, 2, 3, 4};

    auto result = std::accumulate(
        numbers.begin(),
        numbers.end(),
        0,
        [](int accumulated, int value) {
            return accumulated + value;
        }
    );
}
```

The important differences between these algorithms are as follows:

**Difference in operation direction:** The `std::accumulate` algorithm always performs a Left Fold, whereas `fold_right` performs a Right Fold.

**Difference in Iterator requirements:** `std::accumulate` requires an Input Iterator, whereas `fold_right` requires a Bidirectional Iterator.

**Difference in result type:** In `std::accumulate`, the accumulated value is determined by the initial value type `T`. In `fold_right`, the result type can differ from the initial value type.

**Difference in Ranges support:** `fold_right` provides a Range-based overload directly, whereas `std::accumulate` operates using Iterators.

### **Difference from std::reduce**

The `std::reduce` algorithm was introduced in C++17.

It is also used to combine the elements of a collection, but it has an important difference from sequential Fold algorithms.

In `std::reduce`, the execution order and grouping of operations are not guaranteed to follow either Left Fold or Right Fold semantics.

For this reason, `std::reduce` is not suitable for operations that depend on a specific grouping order.

For example, consider subtraction:

```
(10 - 5) - 2 = 3
```

However:

```
10 - (5 - 2) = 7
```

In situations where grouping order matters, we should use an appropriate algorithm such as `fold_left` or `fold_right`.

Another important point is that `std::reduce` has requirements related to associativity and commutativity for the combining operation to be used correctly.

## **Complexity and Performance**

The `std::ranges::fold_right` algorithm invokes the combining function exactly once for each element in the Range.

Therefore, if the number of elements is `N`:

\\[ \text{Function Calls} = N \\]

In terms of the number of combining operations, its time complexity is:

\\[ O(N) \\]

In terms of additional space, the algorithm requires only a constant amount of auxiliary storage for the accumulated result and Iterators:

\\[ O(1) \\]

However, this does not include any memory overhead that might be introduced by the combining function or the result type itself.

### **Is fold_right Slower Than fold_left?**

Not necessarily.

Both algorithms invoke the combining function `N` times for a Range containing `N` elements.

However, differences in Iterator requirements and traversal behavior can affect real-world performance.

With `fold_right`, we first reach the end of the Range and then traverse toward the beginning.

With `fold_left`, traversal starts at the beginning and proceeds toward the end.

Therefore, if the Range is backed by a type for which backward traversal has a higher cost, this difference may become relevant.

However, for standard Containers such as `std::vector` and `std::list`, we should not automatically assume that one algorithm is faster than the other based solely on its traversal direction.

The choice should be based on the semantic requirements of the operation, not merely on traversal direction.

## **Important Considerations and Common Mistakes**

### **Using the Wrong Lambda Argument Order**

One of the most common mistakes when using `fold_right` is writing the combining function parameters in the wrong order.

With `fold_left`, the function is typically written as follows:

```
[](int accumulated, int value) {
    return accumulated + value;
}
```

However, with `fold_right`, the order is:

```
[](int value, int accumulated) {
    return value + accumulated;
}
```

This distinction is particularly important for non-associative operations.

### **Incorrectly Assuming That the Range Is Reversed**

Using `fold_right` does not mean that the algorithm first creates a reversed copy of the Range.

The algorithm directly uses the capabilities of a Bidirectional Iterator and processes elements from the end toward the beginning.

Therefore, there is no need to create a new Container or copy the elements.

### **Forgetting the Iterator Requirement**

If a Range only supports a `Forward Iterator`, `fold_right` cannot be used directly.

For example, `std::forward_list` and some Views based on data streams have this limitation.

### **Confusing Function Invocation Order with Element Order in the Result**

In `fold_right`, the combining function is invoked from the last element toward the first element.

However, this does not necessarily mean that the elements will appear in reverse order in the final result.

For example, when concatenating strings, we can produce a result that preserves the original element order.

### **Being Careful with Side Effects**

Since `fold_right` invokes the combining function from right to left, the order of Side Effects inside the function also differs from `fold_left`.

For example, if a Lambda records a value in an external variable during each invocation, the values will be recorded from the last element toward the first element.

For this reason, the combining function should preferably be a Pure Function whenever possible. In other words, its result should depend on its input arguments, without unnecessary Side Effects.

### **Considering Copy and Move Costs**

The algorithm uses Move Semantics to transfer the accumulated value.

However, if the Lambda receives its arguments by value, the construction and movement of temporary objects, along with compiler optimizations, can affect the overall cost.

For large and complex types, the way arguments are received and the return type of the function should be designed carefully.

It is important to note that receiving an argument by Reference does not mean that we can safely retain a result that depends on a temporary object without considering its Lifetime.

## **Standard Features and Compiler Support**

Fold algorithms were introduced in C++23. We can use a Feature-Test Macro to check whether the standard library supports them.

The macro for this family of algorithms is:

```
__cpp_lib_ranges_fold
```

Its standardized value is:

```
202207L
```

We can check for support using the following code:

```
#include <algorithm>
#include <version>

#if defined(__cpp_lib_ranges_fold) && \
    __cpp_lib_ranges_fold >= 202207L

    // Ranges fold algorithms are available.

#else

    #error "C++23 ranges fold algorithms are not supported"

#endif
```

Keep in mind that C++23 language support and support for all its standard library features are two different things. Therefore, even if a compiler supports C++23, the version of the standard library distributed with it may not yet provide these algorithms.

## **When Should You Use fold_right?**

The `fold_right` algorithm is an appropriate choice when the result of a computation depends on right-associative grouping.

Some suitable applications include:

- Constructing strings and expressions that must be combined from right to left.
- Implementing non-associative mathematical operations with a specific grouping.
- Structuring and combining data using Right Associative operations.
- Implementing certain operations related to Functional Programming.
- Transforming a collection of elements into a single value with a specific combination order.

On the other hand, if your operation is associative and you do not specifically need Right Fold, `fold_left` may also be an appropriate choice.

Similarly, if your only goal is to calculate the sum of numbers, you do not necessarily need `fold_right`. You can use `std::accumulate` or another suitable algorithm instead.

## **Summary**

The `std::ranges::fold_right` algorithm is one of the features introduced in C++23 that provides a direct implementation of Right Fold with Ranges support.

Its most important characteristics include:

- Performing combination operations with right-to-left grouping.
- Supporting Bidirectional Iterators and Bidirectional Ranges.
- Accepting different Lambdas and Function Objects.
- Allowing the Range element type, initial value type, and final result type to differ.
- Using Move Semantics to manage the accumulated value.
- Eliminating the need to create a reversed copy of the Range.
- Providing linear time complexity and exactly one combining function invocation per Range element.

The most important point to remember when using this algorithm is the difference in combining function argument order compared with `fold_left`:

```
// Left Fold
[](auto accumulated, auto element) {
    return operation(accumulated, element);
}
```

```
// Right Fold
[](auto element, auto accumulated) {
    return operation(element, accumulated);
}
```

Ultimately, choosing between Left Fold and Right Fold should depend on the actual semantics of the operation and the required order in which elements must be combined.

## **References**

- [cppreference – std::ranges::fold_right](https://en.cppreference.com/w/cpp/algorithm/ranges/fold_right?utm_source=chatgpt.com)
- [cppreference – std::ranges::fold_left](https://en.cppreference.com/w/cpp/algorithm/ranges/fold_left?utm_source=chatgpt.com)
- [cppreference – std::ranges::fold_right_last](https://en.cppreference.com/w/cpp/algorithm/ranges/fold_right_last?utm_source=chatgpt.com)
- [cppreference – std::accumulate](https://en.cppreference.com/w/cpp/algorithm/accumulate?utm_source=chatgpt.com)
- [C++ Standard – Fold Operations (27.6.18)](https://eel.is/c++draft/alg.fold?utm_source=chatgpt.com)

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>