<div align="center">

[🇺🇸 English](./std_ranges_fold_left.md) | [🇮🇷 فارسی](../../fa/cpp23/std_ranges_fold_left.md)

</div>

---

# **A Comprehensive Guide to std::ranges::fold_left in C++23**

## **Introduction**

One of the most common operations in programming is traversing a collection of elements and combining them to produce a final result.

For example, suppose we have a `vector` containing the following numbers:

```
std::vector<int> numbers{1, 2, 3, 4, 5};
```

We might want to:

- Calculate the sum of all elements.
- Calculate the product of the elements.
- Find the maximum or minimum value.
- Concatenate multiple strings into a single string.
- Count the number of elements that satisfy a particular condition.
- Transform a collection of objects into a more complex result.

All these examples share a common pattern:

We start with an initial value. Then, we process the elements one by one, combining the previous result with the current element to produce a new result.

In programming, this pattern is known as **Fold** or **Reduction**.

C++23 introduces a collection of Fold algorithms to the standard library, the most important of which is `std::ranges::fold_left`.

This algorithm allows us to perform repetitive element-combination operations without writing explicit loops, using a readable, standardized approach that integrates with `Ranges`.

## **What Is a Fold?**

To understand `fold_left`, we first need to understand the concept of Fold.

Suppose we have a collection of elements:

```
[1, 2, 3, 4, 5]
```

We want to calculate their sum.

A natural approach is to start with zero and then add each element to the previous result:

```
Initial Value = 0

Step 1: 0 + 1 = 1
Step 2: 1 + 2 = 3
Step 3: 3 + 3 = 6
Step 4: 6 + 4 = 10
Step 5: 10 + 5 = 15
```

The final result is 15.

The important detail is that the result of each step becomes the input to the next step.

The overall structure of this operation looks like this:

```
Initial Value
      |
      v
   Operation <--- Element 1
      |
      v
   Operation <--- Element 2
      |
      v
   Operation <--- Element 3
      |
      v
   Operation <--- Element 4
      |
      v
   Final Result
```

Mathematically, if we represent the elements of the collection as \\(x_1, x_2, \ldots, x_n\\), and the initial value as \\(init\\), the Fold operation can be expressed as:

\\[ result = f(f(f(init,x_1),x_2),\ldots,x_n) \\]

In this expression:

- `init` is the initial value.
- `f` is a binary operation.
- Each \\(x_i\\) represents an element of the collection.
- The result of each step is used as the input to the next step.

This is exactly the behavior implemented by `fold_left`.

## **Introduction to std::ranges::fold_left**

The `std::ranges::fold_left` algorithm was added to the standard library in C++23.

It is defined in the following header:

```
#include <algorithm>
```

Its general calling syntax is:

```
std::ranges::fold_left(range, init, operation);
```

The parameters are:

| Parameter   | Description                                                                    |
| ----------- | ------------------------------------------------------------------------------ |
| `range`     | A collection of elements to process.                                           |
| `init`      | The initial value for the Fold operation.                                      |
| `operation` | A binary operation that combines the previous result with the current element. |

For example, calculating the sum of a `vector` can be implemented as follows:

```
#include <algorithm>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{1, 2, 3, 4, 5};

    auto result = std::ranges::fold_left(
        numbers,
        0,
        [](int accumulator, int value) {
            return accumulator + value;
        }
    );

    std::cout << result << '\n'; // 15
}
```

In this example:

- The initial value is `0`.
- `accumulator` stores the result of combining the previously processed elements.
- `value` represents the current element in the collection.
- The Lambda produces the new accumulator value at each step.

The operation therefore proceeds as follows:

```
accumulator = 0

accumulator = 0  + 1 = 1
accumulator = 1  + 2 = 3
accumulator = 3  + 3 = 6
accumulator = 6  + 4 = 10
accumulator = 10 + 5 = 15
```

The final result is `15`.

## **How Left Fold Works**

One of the most important characteristics of `fold_left` is the order in which it performs its operations.

The algorithm starts with the first element of the collection and proceeds toward the last element.

Consider the following collection:

```
std::vector<int> numbers{10, 20, 30, 40};
```

Suppose we use subtraction as the operation:

```
auto result = std::ranges::fold_left(
    numbers,
    100,
    [](int accumulator, int value) {
        return accumulator - value;
    }
);
```

The calculation proceeds as follows:

```
100 - 10 = 90
 90 - 20 = 70
 70 - 30 = 40
 40 - 40 = 0
```

The final result is zero.

In terms of expression structure, this operation is equivalent to:

\\[ (((100-10)-20)-30)-40 \\]

The important point is that `fold_left` does not evaluate the expression as follows:

\\[ 100-(10-(20-(30-40))) \\]

These two expressions do not necessarily produce the same result.

Therefore, the order in which operations are performed is extremely important in Fold operations.

## **Left Fold vs. Right Fold**

In Functional Programming, two important concepts are known as `Left Fold` and `Right Fold`.

Their primary difference is the direction in which elements are combined.

Suppose we have the following collection:

```
[1, 2, 3, 4]
```

### **Left Fold**

In a Left Fold, the initial value is first combined with the first element. The result is then combined with the next element.

```
(((init + 1) + 2) + 3) + 4
```

In other words, the operation proceeds from left to right.

### **Right Fold**

In a Right Fold, elements are combined starting from the right side.

```
init + (1 + (2 + (3 + 4)))
```

In this case, the nested structure of the operation proceeds from right to left.

### **Comparing Both Approaches with a Practical Example**

To see the difference, consider subtraction as the operation.

Suppose the initial value is 100:

**Left Fold**

\\[ (((100-10)-20)-30)=40 \\]

**Right Fold**

\\[ 100-(10-(20-30))=80 \\]

As you can see, the direction in which elements are combined can change the final result.

C++23 provides the following algorithms for these two operations:

| Algorithm                 | Operation Direction |
| ------------------------- | ------------------- |
| `std::ranges::fold_left`  | Left to right       |
| `std::ranges::fold_right` | Right to left       |

The important distinction is that Left Fold and Right Fold are not simply two different traversal directions. The nested structure of the combination operations is also different.

## **Fold vs. Reduce**

One important distinction when working with combination algorithms is the difference between `Fold` and `Reduce`.

At first glance, these two concepts appear very similar, but they differ significantly in how operations are ordered.

### **The Fold Concept**

In Fold, the order in which elements are combined is specified.

For example, `fold_left` combines elements strictly from left to right:

```
(((init + a) + b) + c)
```

Therefore, if our operation is sensitive to element order or grouping, the execution order remains predictable.

### **The Reduce Concept**

The `std::reduce` algorithm has been available in the standard library since C++17.

Unlike Fold, this algorithm allows operations to be performed using different element orders and groupings.

For example, the sum of four elements might be calculated as:

```
(a + b) + (c + d)
```

Or:

```
((a + b) + c) + d
```

This flexibility makes parallel execution and various optimizations possible.

For this reason, the operation used with `reduce` must be compatible with changes in ordering and grouping. Typical examples include addition and multiplication over domains where the required algebraic properties hold.

### **Practical Comparison**

| Feature                                 | `fold_left`              | `reduce`                                    |
| --------------------------------------- | ------------------------ | ------------------------------------------- |
| Standard                                | C++23                    | C++17                                       |
| Combination order                       | Specified, left to right | May vary                                    |
| Initial value                           | Required                 | Optional across its overloads               |
| Parallel execution support              | No                       | Yes, with an appropriate Execution Policy   |
| Suitable for order-sensitive operations | Yes                      | No                                          |
| Ranges compatibility                    | Yes                      | No, the standard version is not Range-based |

For example, if we want to concatenate strings using a specific separator, element order matters, making `fold_left` a suitable choice.

However, if we want to calculate the sum of a very large number of values with the possibility of parallel execution, `reduce` may be a better choice.

## **Comparing std::ranges::fold_left with std::accumulate**

Before Fold algorithms were introduced in C++23, one of the common ways to perform this operation was `std::accumulate`.

This algorithm has been available in the standard library since C++98.

To use it, we need the following header:

```
#include <numeric>
```

Here is an example of calculating the sum of a collection:

```
#include <iostream>
#include <numeric>
#include <vector>

int main() {
    std::vector<int> numbers{1, 2, 3, 4, 5};

    auto result = std::accumulate(
        numbers.begin(),
        numbers.end(),
        0
    );

    std::cout << result << '\n'; // 15
}
```

Conceptually, `std::accumulate` and `std::ranges::fold_left` are very similar.

Both process elements from the beginning to the end of a collection, combining each element with the result of the previous step.

However, there are several important differences.

### **Differences in How the Collection Is Passed**

With `std::accumulate`, we must pass the beginning and ending Iterators of the collection:

```
std::accumulate(
    numbers.begin(),
    numbers.end(),
    0
);
```

With `std::ranges::fold_left`, we can pass the Range directly:

```
std::ranges::fold_left(
    numbers,
    0,
    std::plus{}
);
```

This makes the newer algorithm more consistent with the Ranges architecture introduced in C++20.

### **Differences in the Result Type**

One important difference between these algorithms concerns Type Deduction.

With `std::accumulate`, the type of the initial value determines the accumulator type.

For example:

```
std::vector<double> values{1.5, 2.5, 3.5};

auto result = std::accumulate(
    values.begin(),
    values.end(),
    0
);
```

In this example, the initial value has type `int`. Therefore, accumulation is performed using `int`, and the fractional parts of the values are lost during the calculations.

The result is `6`, not `7.5`.

However, `fold_left` determines its result type based on the result type of the binary operation.

```
std::vector<double> values{1.5, 2.5, 3.5};

auto result = std::ranges::fold_left(
    values,
    0,
    [](auto accumulator, double value) {
        return accumulator + value;
    }
);
```

In this example, the binary operation returns `double`, so the final result is `7.5`.

However, keep in mind that the initial value's type still matters when determining the operation's type compatibility.

### **Differences in Algorithm Constraints**

`std::accumulate` requires a pair of Iterators representing the beginning and end of the range. Its interface does not support a distinct Sentinel type.

In contrast, `fold_left` uses `std::input_iterator` and `std::sentinel_for`.

Additionally, `fold_left` works directly with Range types and can operate with a Sentinel whose type differs from the Iterator type.

### **Final Comparison**

| Feature                       | `std::accumulate`     | `std::ranges::fold_left`             |
| ----------------------------- | --------------------- | ------------------------------------ |
| Standard                      | C++98                 | C++23                                |
| Header                        | `<numeric>`           | `<algorithm>`                        |
| Direct Range support          | No                    | Yes                                  |
| Iterator and Sentinel support | Iterator and Iterator | Iterator and Sentinel                |
| Operation direction           | Left to right         | Left to right                        |
| Result type                   | Based on type `T`     | Based on the operation's result type |
| `constexpr` support           | Yes                   | Yes                                  |
| Input Iterator support        | Yes                   | Yes                                  |

In modern C++23 projects, `std::ranges::fold_left` is an excellent choice when a left-associative Fold operation is needed.

However, `std::accumulate` remains useful in projects targeting older C++ standards or when compatibility with existing APIs is important.

## **Understanding the Result Type of fold_left**

One of the most important characteristics of `fold_left` is how it determines its result type.

The result type of this algorithm is not necessarily the same as the type of its initial value.

Consider the following example:

```
#include <algorithm>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{1, 2, 3, 4, 5};

    auto result = std::ranges::fold_left(
        numbers,
        0,
        [](double accumulator, int value) {
            return accumulator + value + 0.5;
        }
    );

    std::cout << result << '\n';
}
```

In this example:

- The initial value has type `int`.
- The `accumulator` parameter has type `double`.
- The Lambda's return type is `double`.

Therefore, the final result also has type `double`.

Generally, if we represent the result type of the binary operation as \\(U\\), the Fold result type is the decayed type of the operation's result:

\\[ U = std::decay_t\<decltype(f(init, element))> \\]

This expression is provided to illustrate the concept. The actual algorithm constraints are enforced through the internal Concept `indirectly-binary-left-foldable`.

### **An Important Note About Type Conversion**

At every step, the result of the operation must be compatible with the type required by the next step.

Therefore, we cannot assume that arbitrary conversions will happen automatically simply by changing the Lambda parameter type.

For example, if the initial value has a type that cannot be converted to the operation's required input type, the algorithm may not be callable.

Similarly, if the operation produces a result that cannot be used as the accumulator in subsequent steps, the algorithm's type constraints will prevent compilation.

## **Practical Applications of fold_left**

So far, we have examined the fundamental concepts behind the algorithm. Let's now look at several practical applications.

### **Calculating the Sum of Elements**

One of the simplest applications of Fold is calculating the sum of a collection's elements.

```
#include <algorithm>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{10, 20, 30, 40, 50};

    auto sum = std::ranges::fold_left(
        numbers,
        0,
        [](int accumulator, int value) {
            return accumulator + value;
        }
    );

    std::cout << sum << '\n'; // 150
}
```

In this example, each element is added to the previous result.

Of course, `std::accumulate` can also be used for this straightforward operation.

### **Calculating the Product of Elements**

By changing the binary operation, we can calculate the product of all elements.

```
#include <algorithm>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{2, 3, 4, 5};

    auto product = std::ranges::fold_left(
        numbers,
        1,
        [](int accumulator, int value) {
            return accumulator * value;
        }
    );

    std::cout << product << '\n'; // 120
}
```

In this example, the initial value should be `1`, because multiplying a number by one does not change its value.

### **Calculating a Conditional Sum**

Another useful application of Fold is calculating the sum of elements that satisfy a particular condition.

Suppose we want to sum only the even numbers:

```
#include <algorithm>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{1, 2, 3, 4, 5, 6, 7, 8};

    auto sum = std::ranges::fold_left(
        numbers,
        0,
        [](int accumulator, int value) {
            return accumulator + (value % 2 == 0 ? value : 0);
        }
    );

    std::cout << sum << '\n'; // 20
}
```

In this example, the Lambda checks whether the current value is even.

If it is even, it is added to the accumulator. Otherwise, zero is added.

### **Counting Elements That Satisfy a Condition**

We can use Fold to count the number of positive values:

```
#include <algorithm>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{-2, 5, 0, 8, -4, 3, 7};

    auto count = std::ranges::fold_left(
        numbers,
        0,
        [](int accumulator, int value) {
            return accumulator + (value > 0 ? 1 : 0);
        }
    );

    std::cout << count << '\n'; // 4
}
```

In this example, the accumulator stores the number of positive elements.

### **Concatenating Strings**

One interesting application of Fold is combining multiple strings into a single string.

```
#include <algorithm>
#include <iostream>
#include <string>
#include <vector>

int main() {
    std::vector<std::string> words{
        "Modern",
        "C++",
        "Programming"
    };

    auto result = std::ranges::fold_left(
        words,
        std::string{},
        [](std::string accumulator, const std::string& word) {
            if (!accumulator.empty()) {
                accumulator += ' ';
            }

            accumulator += word;
            return accumulator;
        }
    );

    std::cout << result << '\n';
    // Modern C++ Programming
}
```

In this example, the strings are concatenated in order, with a space between each one.

The important detail is that the original element order is preserved, so the final result follows the order of the input Range.

### **Building a New Data Structure**

Fold is not limited to mathematical operations.

We can also use it to construct a new object from the elements of a collection.

For example, suppose we want to collect information about several users in an `unordered_map`.

```
#include <algorithm>
#include <iostream>
#include <string>
#include <unordered_map>
#include <vector>

struct User {
    int id;
    std::string name;
};

int main() {
    std::vector<User> users{
        {1, "Ali"},
        {2, "Sara"},
        {3, "Reza"}
    };

    auto result = std::ranges::fold_left(
        users,
        std::unordered_map<int, std::string>{},
        [](auto accumulator, const User& user) {
            accumulator.emplace(user.id, user.name);
            return accumulator;
        }
    );

    for (const auto& [id, name] : result) {
        std::cout << id << ": " << name << '\n';
    }
}
```

In this example, the accumulator is an `unordered_map`.

At each step, the current user's information is added to the map, and the map is returned as the result of that step.

However, for large collections, we must consider the cost of moving and copying the accumulator. This issue is discussed in the Performance section.

## **Handling the Initial Value and Empty Ranges**

One important detail of `fold_left` is its behavior when given an empty Range.

Suppose a collection contains no elements:

```
std::vector<int> numbers;
```

In this case, the algorithm performs no operations and directly returns the initial value.

```
auto result = std::ranges::fold_left(
    numbers,
    100,
    std::plus{}
);
```

The result is:

```
100
```

This behavior is logical because there are no elements to combine with the initial value.

### **Choosing an Appropriate Initial Value**

Choosing the initial value is important.

For addition, zero is an appropriate initial value:

```
std::ranges::fold_left(numbers, 0, std::plus{});
```

For multiplication, one is an appropriate initial value:

```
std::ranges::fold_left(numbers, 1, std::multiplies{});
```

In mathematics and algebra, these values are known as **Identity Elements**.

An Identity Element is a value that does not change another value when combined with it using a particular operation.

For example:

\\[ a + 0 = a \\]

\\[ a \times 1 = a \\]

However, `fold_left` does not necessarily require an Identity Element. Any initial value that makes sense for the problem can be used.

For example, calculating a sum with a predefined base value or computing a result that depends on an initial state does not require an Identity Element.

## **Understanding the Accumulator**

In the previous examples, we repeatedly used a variable named `accumulator`.

The accumulator is simply the value that stores the result of previous calculations.

For example, when calculating a sum:

```
numbers = [2, 4, 6, 8]

init = 0

Step 1: accumulator = 0 + 2 = 2
Step 2: accumulator = 2 + 4 = 6
Step 3: accumulator = 6 + 6 = 12
Step 4: accumulator = 12 + 8 = 20
```

Therefore, the accumulator is updated at every step.

An important detail is that the accumulator does not necessarily have to be the same type as the elements in the Range.

For example:

```
std::vector<int> numbers{1, 2, 3, 4, 5};

auto result = std::ranges::fold_left(
    numbers,
    std::string{},
    [](std::string accumulator, int value) {
        accumulator += std::to_string(value);
        return accumulator;
    }
);
```

In this example:

- The Range elements are of type `int`.
- The accumulator is of type `std::string`.
- The final result is also of type `std::string`.

The output is:

```
12345
```

This is one of the most important features of Fold: it allows us to transform the information in a collection into a completely different data structure.

## **Understanding the fold_left Overloads**

The `std::ranges::fold_left` algorithm provides two main calling forms.

### **Using a Range**

In this form, we pass the Range itself to the algorithm:

```
auto result = std::ranges::fold_left(
    numbers,
    0,
    std::plus{}
);
```

Internally, this overload uses `ranges::begin` and `ranges::end` to obtain the range boundaries.

### **Using an Iterator and Sentinel**

In this form, we specify the range using an Iterator to the beginning and a Sentinel representing the end:

```
auto result = std::ranges::fold_left(
    numbers.begin(),
    numbers.end(),
    0,
    std::plus{}
);
```

The advantage of this approach is that we can process only a portion of a collection.

For example:

```
auto result = std::ranges::fold_left(
    numbers.begin() + 1,
    numbers.begin() + 4,
    0,
    std::plus{}
);
```

In this example, only the elements in the following range are processed:

```
[1, 2, 3]
```

Of course, this example assumes that `numbers` has a random-access Iterator and contains at least four elements.

An important detail is that the Sentinel type in the second overload does not necessarily have to be the same as the Iterator type.

This characteristic is consistent with the Ranges design introduced in C++20 and allows the algorithm to work with different Iterator and Sentinel types.

## **Understanding Iterator Requirements**

The `fold_left` algorithm requires an `input_range` or a pair consisting of an `input_iterator` and a `sentinel_for`.

This is important because, unlike some older algorithms, the Range does not have to be a `Forward Range` or a `Random Access Range`.

For example, it can operate on an Input Range that produces elements incrementally.

```
#include <algorithm>
#include <iostream>
#include <ranges>

int main() {
    auto numbers = std::views::iota(1, 6);

    auto result = std::ranges::fold_left(
        numbers,
        0,
        std::plus{}
    );

    std::cout << result << '\n'; // 15
}
```

In this example, `std::views::iota` produces a Range containing the numbers 1 through 5.

An interesting detail is that we do not need to construct a `vector` or store all the elements in memory to use `fold_left`.

The algorithm can retrieve and process elements incrementally.

This is particularly useful when working with Lazily generated data.

However, the Range must be bounded and capable of reaching its end. Using an infinite Range without a stopping mechanism will prevent the Fold operation from completing.

## **Understanding Binary Operation Constraints**

The operation passed to `fold_left` must satisfy certain requirements.

It must be capable of receiving two values:

- The accumulator value.
- The current Range element.

It must then produce a valid result that can be used in the next step.

In C++23, these requirements are specified through the internal Concept:

```
indirectly-binary-left-foldable
```

This Concept is not intended to be used directly as part of the public API. It is defined in the standard to specify the algorithm's constraints.

Conceptually, several important requirements apply:

- The operation must be callable with the accumulator type and the value obtained from dereferencing the Iterator.
- The operation's result must be usable in the next Fold step.
- The result type must satisfy the required Move and Conversion constraints.
- The operation must satisfy the necessary invocation requirements for the expected argument types.

For this reason, a Lambda might appear valid at first glance but still fail to compile when used with `fold_left`, because its return type is incompatible with subsequent Fold steps.

## **Performance and Memory Management**

One important consideration when using Fold professionally is the cost associated with the accumulator.

In simple examples, the accumulator is usually an integer or floating-point value, so transferring it has negligible cost.

However, when the accumulator is a large object such as `std::string`, `std::vector`, or `std::unordered_map`, the situation is different.

### **The Cost of Transferring the Accumulator**

Consider the following operation:

```
auto result = std::ranges::fold_left(
    numbers,
    std::string{},
    [](std::string accumulator, int value) {
        accumulator += std::to_string(value);
        return accumulator;
    }
);
```

In this example, the accumulator is received by value.

As a result, Move operations and sometimes memory allocations can affect the algorithm's performance.

This does not necessarily mean that the entire string is copied at every step. Compiler optimizations and Move Semantics can reduce the associated costs.

Nevertheless, the actual cost should be measured when working with large data.

### **Using a Reference to Reduce Costs**

An alternative is to receive the accumulator by reference and modify the same object.

```
auto result = std::ranges::fold_left(
    numbers,
    std::string{},
    [](std::string& accumulator, int value) -> std::string& {
        accumulator += std::to_string(value);
        return accumulator;
    }
);
```

However, this approach has an important limitation.

The `fold_left` algorithm uses a decayed type for its result, and its Concept constraints must also be satisfied. Therefore, simply returning a reference to the accumulator does not mean that we can expect the algorithm to produce a reference result.

In such situations, it is better to use a Reference Wrapper to maintain an external state, or simply use a regular loop.

For example:

```
std::string result;

for (int value : numbers) {
    result += std::to_string(value);
}
```

When the goal is simply to modify an existing object, this approach is often simpler and clearer.

### **Avoiding Unnecessary Copies**

When working with large accumulators, consider the following points:

- Avoid creating unnecessary temporary objects whenever possible.
- Reserve memory capacity in advance when appropriate.
- Examine the Move and Copy costs associated with Lambda parameters.
- Consider using a regular loop for operations involving complex state.

Using Fold does not automatically make a program faster.

Its primary purpose is to express element-combination operations clearly.

## **constexpr Support in fold_left**

One important capability of `fold_left` is that it is declared `constexpr`.

This means that, under suitable conditions, it can be used in compile-time calculations.

For example:

```
#include <algorithm>
#include <array>

constexpr auto numbers = std::array{1, 2, 3, 4, 5};

constexpr int result = std::ranges::fold_left(
    numbers,
    0,
    [](int accumulator, int value) {
        return accumulator + value;
    }
);

static_assert(result == 15);

int main() {}
```

In this example:

- The Range is declared as `constexpr`.
- The Lambda operation can also be evaluated at compile time.
- The Fold result is calculated during compile-time evaluation.
- `static_assert` verifies the correctness of the result.

However, the fact that a function is `constexpr` does not mean that every operation can be executed at compile time.

All operations involved, as well as the accumulator type, must satisfy the requirements for Constant Evaluation.

## **Operation Ordering and Side Effects**

One important consideration when using `fold_left` is how it behaves when Side Effects are involved.

Suppose a Lambda performs an additional operation besides calculating the result:

```
auto result = std::ranges::fold_left(
    numbers,
    0,
    [](int accumulator, int value) {
        std::cout << value << '\n';
        return accumulator + value;
    }
);
```

In this example, each element is printed as it is processed.

Because `fold_left` is a sequential Left Fold, calls to the binary operation occur in the order of the elements in the Range.

Therefore, the elements are printed in traversal order.

Nevertheless, it is generally better to design Fold operations without unnecessary Side Effects.

Why?

When a Lambda is responsible not only for producing a result but also for modifying external state, writing to files, sending messages, or changing other objects, code readability and testability can suffer.

In many situations, it is better to keep computational operations separate from Side Effects.

## **The C++23 Fold Algorithm Family**

C++23 did not introduce only `fold_left`. It added a collection of related algorithms to the standard library.

Understanding these algorithms helps us choose the right tool for different situations.

| Algorithm                   | Combination Direction | Initial Value  | Result Type                               |
| --------------------------- | --------------------- | -------------- | ----------------------------------------- |
| `fold_left`                 | Left to right         | Provided value | Fold result                               |
| `fold_right`                | Right to left         | Provided value | Fold result                               |
| `fold_left_first`           | Left to right         | First element  | `std::optional`                           |
| `fold_right_last`           | Right to left         | Last element   | `std::optional`                           |
| `fold_left_with_iter`       | Left to right         | Provided value | Result together with an Iterator          |
| `fold_left_first_with_iter` | Left to right         | First element  | Optional result together with an Iterator |

Let's examine the important differences between these algorithms.

### **Introducing fold_left_first**

Sometimes we do not want to provide an initial value to the algorithm.

For example, suppose we want to calculate the sum of a collection but do not want to explicitly specify zero as the initial value.

In this situation, we can use `fold_left_first`.

```
#include <algorithm>
#include <iostream>
#include <optional>
#include <vector>

int main() {
    std::vector<int> numbers{10, 20, 30, 40};

    auto result = std::ranges::fold_left_first(
        numbers,
        std::plus{}
    );

    if (result) {
        std::cout << *result << '\n'; // 100
    }
}
```

In this algorithm, the first element of the collection is used as the initial value.

Therefore, the operation starts with the second element.

The calculation proceeds as follows:

```
10 + 20 = 30
30 + 30 = 60
60 + 40 = 100
```

The important detail is that if the Range is empty, there is no initial value. Therefore, the result has type `std::optional` and contains `std::nullopt`.

### **Introducing fold_right**

The `fold_right` algorithm is similar to `fold_left`, except that it combines elements from right to left.

```
#include <algorithm>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{10, 20, 30};

    auto result = std::ranges::fold_right(
        numbers,
        100,
        [](int value, int accumulator) {
            return value - accumulator;
        }
    );

    std::cout << result << '\n';
}
```

The order of the operation's parameters is also different from `fold_left`.

With `fold_left`, the operation has the following form:

```
operation(accumulator, value);
```

However, with `fold_right`, the operation has the following form:

```
operation(value, accumulator);
```

This difference follows from the structure of Right Fold.

### **Introducing fold_right_last**

This algorithm is similar to `fold_right`, but it does not require an initial value.

Instead, the last element of the Range is used as the initial value.

If the Range is empty, the result contains `std::nullopt`.

```
#include <algorithm>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{10, 20, 30};

    auto result = std::ranges::fold_right_last(
        numbers,
        [](int value, int accumulator) {
            return value - accumulator;
        }
    );

    if (result) {
        std::cout << *result << '\n';
    }
}
```

This algorithm is useful when we need a Right Fold operation but do not want to specify a separate initial value.

### **Introducing fold_left_with_iter**

Sometimes we need the Iterator at the end of the processed Range in addition to the Fold result.

The `fold_left_with_iter` algorithm is designed for this situation.

```
#include <algorithm>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{1, 2, 3, 4, 5};

    auto result = std::ranges::fold_left_with_iter(
        numbers,
        0,
        std::plus{}
    );

    std::cout << result.value << '\n'; // 15

    if (result.in == numbers.end()) {
        std::cout << "Range processed completely\n";
    }
}
```

The result of this algorithm is an object of type `std::ranges::in_value_result`, which contains two important members:

- `in`: The Iterator corresponding to the end of processing.
- `value`: The Fold result.

In the Range overload, the output Iterator type is determined through `borrowed_iterator_t`.

This is important when managing the lifetime of a Range.

For example, if a Temporary Range is passed to the algorithm, we cannot expect the returned Iterator to refer to a temporary object that no longer exists.

In such situations, the output Iterator type may be `std::ranges::dangling`.

### **Introducing fold_left_first_with_iter**

This algorithm combines the capabilities of `fold_left_first` and `fold_left_with_iter`.

In other words, it performs a Left Fold without an explicit initial value and also returns the Iterator at the end of processing.

```
#include <algorithm>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{1, 2, 3, 4, 5};

    auto result = std::ranges::fold_left_first_with_iter(
        numbers,
        std::plus{}
    );

    if (result.value) {
        std::cout << *result.value << '\n'; // 15
    }

    if (result.in == numbers.end()) {
        std::cout << "Range processed completely\n";
    }
}
```

In this algorithm, the `value` member has type `std::optional` because the Range might be empty.

## **fold_left vs. fold_left_first**

One common mistake is assuming that these two algorithms are identical.

Their primary difference is how the operation starts.

For example, with `fold_left`, we must specify the initial value:

```
auto result = std::ranges::fold_left(
    numbers,
    0,
    std::plus{}
);
```

However, with `fold_left_first`, the first element of the collection is used as the initial value:

```
auto result = std::ranges::fold_left_first(
    numbers,
    std::plus{}
);
```

This distinction becomes particularly important when:

- The data type does not have a natural or well-defined initial value.
- We want to preserve the first element without combining it with an artificial value.
- The Range might be empty.
- We want to represent an empty Range using `std::optional`.

## **Important Considerations and Common Mistakes**

### **Choosing an Inappropriate Initial Value Type**

One of the most common mistakes is choosing an initial value with an inappropriate type.

For example, when performing floating-point calculations, choosing an initial value of type `int` may cause unintended conversions.

It is better to choose an initial value whose type matches the intended calculations.

### **Assuming Fold and Reduce Are Identical**

These algorithms differ significantly in the order in which operations are performed.

If our operation is sensitive to element ordering, using `std::reduce` may produce a different result.

### **Using Fold for Complex Operations with Side Effects**

If a Lambda is responsible for modifying several external objects, managing resources, or performing complex operations, a regular loop may be more readable and maintainable.

### **Ignoring Empty Ranges**

With `fold_left`, the initial value is returned when the Range is empty.

However, with `fold_left_first` and `fold_right_last`, an empty Range is represented using `std::optional`.

This distinction must be considered when designing the code.

### **Assuming fold_left Supports Parallel Execution**

The `fold_left` algorithm is sequential and does not provide an overload that accepts an Execution Policy for parallel execution.

If parallel Reduction is the goal, other algorithms such as `std::reduce` should be considered.

### **Ignoring the Cost of Large Accumulators**

If the accumulator is a large object, the cost of moving, copying, and allocating memory can affect performance.

In such situations, we should examine the actual implementation and avoid making decisions based solely on shorter-looking code.

## **Time Complexity**

The time complexity of `fold_left` depends on the number of elements in the Range.

If we represent the number of elements as \\(n\\), the binary operation is invoked exactly once for each element.

Therefore:

\\[ Time\ Complexity = O(n) \\]

However, this complexity considers only the number of invocations of the operation.

If the binary operation itself has a higher complexity, the actual execution cost of the algorithm will also increase.

For example, if we construct a large string at every step, copying and memory allocation costs may cause the actual complexity to exceed \\(O(n)\\).

In terms of the number of operation invocations:

| Number of Elements | Number of Operation Invocations |
| ------------------ | ------------------------------- |
| 0                  | 0                               |
| 1                  | 1                               |
| 5                  | 5                               |
| 100                | 100                             |
| \\(n\\)            | \\(n\\)                         |

## **Compiler Support**

Since `std::ranges::fold_left` is part of the C++23 standard, we need a compiler whose accompanying standard library implements this feature.

An important distinction is that compiler support for C++23 language features and support for all C++23 standard library features are not necessarily the same.

A compiler may support certain language features while the version of its accompanying standard library does not yet provide the Fold algorithms.

We can check support for this feature using the following Feature-Test Macro:

```
#include <algorithm>

#if defined(__cpp_lib_ranges_fold) && __cpp_lib_ranges_fold >= 202207L
    // C++23 Ranges Fold algorithms are available
#else
    #error "Ranges Fold algorithms are not supported"
#endif
```

The Feature-Test Macro value for this functionality is `202207L`.

We can also check support using the documentation for the standard library implementation and compiler support tables.

## **Summary**

The `std::ranges::fold_left` algorithm is a useful addition to the C++23 standard library.

It provides a general-purpose mechanism for combining the elements of a Range sequentially, from left to right.

Its most important characteristics include:

- Direct support for Ranges or Iterator and Sentinel pairs.
- Compatibility with different types of Input Range.
- An initial value specified by the programmer.
- The ability to use an accumulator type different from the Range element type.
- Result type deduction based on the binary operation's return type.
- `constexpr` support.
- Compatibility with Lambdas and Function Objects.
- Support for both mathematical calculations and the construction of complex data structures.
- Guaranteed left-to-right operation ordering.

Alongside this algorithm, understanding `fold_right`, `fold_left_first`, `fold_right_last`, and `fold_left_with_iter` is also important because each is designed for different situations.

Ultimately, choosing between `fold_left`, `std::accumulate`, `std::reduce`, and a regular loop should depend on the actual requirements of the problem, operation ordering, data types, performance, and code readability.

`fold_left` is not intended to replace every loop in a program. Instead, it provides a standardized and powerful way to express element-combination operations clearly.

## **References**

- [cppreference – std::ranges::fold_left](https://en.cppreference.com/w/cpp/algorithm/ranges/fold_left?utm_source=chatgpt.com)
- [cppreference – std::ranges::fold_right](https://en.cppreference.com/w/cpp/algorithm/ranges/fold_right?utm_source=chatgpt.com)
- [cppreference – std::ranges::fold_left_first](https://en.cppreference.com/w/cpp/algorithm/ranges/fold_left_first?utm_source=chatgpt.com)
- [cppreference – std::ranges::fold_left_with_iter](https://en.cppreference.com/w/cpp/algorithm/ranges/fold_left_with_iter?utm_source=chatgpt.com)
- [cppreference – std::accumulate](https://en.cppreference.com/w/cpp/algorithm/accumulate?utm_source=chatgpt.com)
- [cppreference – std::reduce](https://en.cppreference.com/w/cpp/algorithm/reduce?utm_source=chatgpt.com)
- [C++ Working Draft](https://eel.is/c++draft/algorithms?utm_source=chatgpt.com)
- [C++ Standard – WG21](https://www.open-std.org/jtc1/sc22/wg21/?utm_source=chatgpt.com)

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>