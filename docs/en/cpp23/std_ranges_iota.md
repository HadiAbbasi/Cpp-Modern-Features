<div align="center">

[🇺🇸 English](./std_ranges_iota.md) | [🇮🇷 فارسی](../../fa/cpp23/std_ranges_iota.md)

</div>

---

# **A Comprehensive Guide to&#x20;**`std::ranges::iota`**&#x20;in C++23**

## **Introduction**

In C++, we sometimes need to fill a collection with consecutive values. For example, suppose we want to populate a `std::vector` with the numbers from `1` to `10`.

A traditional approach is to use a loop:

```
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers(10);

    int value = 1;

    for (auto& number : numbers) {
        number = value++;
    }

    for (const auto number : numbers) {
        std::cout << number << ' ';
    }
}
```

Output:

```
1 2 3 4 5 6 7 8 9 10
```

The C++ standard library provides a more general solution for this task: the `std::iota` algorithm.

This algorithm has been available since C++11. In C++23, a newer version named `std::ranges::iota` was added to the standard library.

Its purpose is straightforward:

- Accept an initial value.
- Start at a specified position in a Range.
- Write the current value at the current position.
- Produce the next value using the `++` operator.
- Repeat until the end of the Range is reached.

An important distinction is that `std::ranges::iota` is not the same as `std::views::iota`. Although their names are similar, they serve different purposes:

- `std::ranges::iota` is a modifying algorithm that actually writes values into an existing Range.
- `std::views::iota` creates a View that lazily provides a sequence of values without necessarily storing them in memory.

The following sections examine both related facilities so that their differences are clear.

## **Introducing std::ranges::iota**

The `std::ranges::iota` algorithm is declared in the following header:

```
#include <numeric>
```

It is available in the following namespace:

```
std::ranges::iota
```

Its job is to populate the elements of a Range with consecutive values, starting from an initial value.

### **A Simple Example**

Suppose we have a `std::vector` containing five elements and want to populate it with the values from `10` through `14`:

```
#include <iostream>
#include <numeric>
#include <vector>

int main() {
    std::vector<int> numbers(5);

    auto result = std::ranges::iota(numbers, 10);

    for (const auto number : numbers) {
        std::cout << number << ' ';
    }
}
```

Output:

```
10 11 12 13 14
```

In this example:

- The first argument is the target Range.
- The second argument is the initial value.
- The algorithm starts at the first element of the Range.
- After writing each value, it produces the next one.

As a result, the Vector's elements are populated in order with `10`, `11`, `12`, `13`, and `14`.

### **Understanding the Return Value**

An important aspect of this algorithm is its return value.

The Range-based overload returns a `std::ranges::out_value_result` object, which contains the following two members:

| Member  | Description                                                                       |
| ------- | --------------------------------------------------------------------------------- |
| `out`   | The Iterator pointing to the position reached by the algorithm after it finishes. |
| `value` | The next value remaining after all elements have been populated.                  |

Therefore, if we populate five elements starting with `10`, the result is:

```
#include <iostream>
#include <numeric>
#include <vector>

int main() {
    std::vector<int> numbers(5);

    auto result = std::ranges::iota(numbers, 10);

    std::cout << "Next value: " << result.value << '\n';
    std::cout << "Reached end: "
              << std::boolalpha
              << (result.out == numbers.end());
}
```

Output:

```
Next value: 15
Reached end: true
```

The reason is simple: the last value written to the Vector is `14`, so the next value is `15`.

This behavior is useful when we want to continue populating a Range or need access to the next value in the sequence.

## **Examining the Algorithm Overloads**

The `std::ranges::iota` algorithm has two main overloads.

### **Populating a Range Using an Iterator and Sentinel**

In this form, instead of passing the entire Range, we pass the starting Iterator and the ending Sentinel to the algorithm.

```
#include <iostream>
#include <numeric>
#include <vector>

int main() {
    std::vector<int> numbers(10);

    auto result = std::ranges::iota(
        numbers.begin(),
        numbers.end(),
        1
    );

    for (const auto number : numbers) {
        std::cout << number << ' ';
    }
}
```

Output:

```
1 2 3 4 5 6 7 8 9 10
```

This overload follows the same general design as Iterator-based algorithms in the standard library.

Its advantage is that we can target only a portion of a Container without having to pass the entire Container to the algorithm.

For example:

```
#include <iostream>
#include <numeric>
#include <vector>

int main() {
    std::vector<int> numbers(10, 0);

    std::ranges::iota(
        numbers.begin() + 3,
        numbers.begin() + 7,
        100
    );

    for (const auto number : numbers) {
        std::cout << number << ' ';
    }
}
```

Output:

```
0 0 0 100 101 102 103 0 0 0
```

In this example, only the four middle elements are populated.

The algorithm starts at the supplied Iterator and continues until it reaches the Sentinel.

### **Populating a Range Directly**

The second overload accepts an entire Range:

```
std::ranges::iota(range, initialValue);
```

For example:

```
#include <iostream>
#include <list>
#include <numeric>

int main() {
    std::list<int> values(5);

    auto result = std::ranges::iota(values, 20);

    for (const auto value : values) {
        std::cout << value << ' ';
    }
}
```

Output:

```
20 21 22 23 24
```

This overload relies on the Range concept introduced in C++20. Using it generally improves readability in modern C++ code.

The important point is that the target Range must be writable. Being iterable alone is not sufficient.

## **Understanding How the Algorithm Works**

To understand the algorithm's behavior more precisely, we can represent its basic logic as follows:

```
template <typename Iterator, typename Sentinel, typename T>
void simpleIota(Iterator first, Sentinel last, T value) {
    while (first != last) {
        *first = value;

        ++first;
        ++value;
    }
}
```

This code is only an educational representation of the algorithm's logic. It is not a complete replacement for the standard implementation or its concept requirements.

Three things happen during each iteration:

- The current value is written at the current position.
- The Iterator moves to the next element.
- The initial value is incremented.

For example, if the initial value is `5`:

| Position       | Value written | Value after increment |
| -------------- | ------------- | --------------------- |
| First element  | 5             | 6                     |
| Second element | 6             | 7                     |
| Third element  | 7             | 8                     |
| Fourth element | 8             | 9                     |
| Fifth element  | 9             | 10                    |

This table shows that the algorithm does not need a pre-existing sequence of values. Instead, it generates each next value by incrementing the current one.

## **Template Requirements and Constraints**

One important characteristic of Ranges algorithms in C++20 and C++23 is their use of Concepts to constrain acceptable types.

The `std::ranges::iota` algorithm follows this design.

### **The weakly_incrementable Concept**

The type passed as the initial value must satisfy the `std::weakly_incrementable` concept.

This concept ensures that the type supports incrementing with the Prefix Increment operator.

For example, the following types generally satisfy this requirement:

```
int
long
unsigned int
std::size_t
```

However, the algorithm is not limited to built-in numeric types.

For example, we can define a custom type that provides the `++` operator:

```
#include <iostream>
#include <numeric>
#include <vector>

struct Counter {
    int value = 0;

    Counter& operator++() {
        ++value;
        return *this;
    }
};

int main() {
    std::vector<Counter> counters(5);

    std::ranges::iota(counters, Counter{10});

    for (const auto& counter : counters) {
        std::cout << counter.value << ' ';
    }
}
```

Output:

```
10 11 12 13 14
```

This example demonstrates that the algorithm is not restricted to integers.

However, the custom type must also satisfy the other requirements of `weakly_incrementable`, including those related to `difference_type`.

### **The indirectly_writable Concept**

The Iterator used by the algorithm must also support writing the generated value to the target position.

In simple terms, the following expression must be valid for the Iterator:

```
*iterator = value;
```

For this reason, we cannot use `std::ranges::iota` to populate a read-only Range.

For example, a Range of type `std::span<const int>` cannot be used as the destination of this algorithm.

### **The output_range Concept**

For the Range overload, the Range type must satisfy the `std::ranges::output_range` concept for the value type being written.

Broadly speaking, this concept ensures that we can write the required values through the Range's Iterators.

Therefore, the algorithm is designed for writable Containers and Ranges, not arbitrary Ranges.

## **Working with Different Ranges**

One advantage of Ranges algorithms is that they are not tied to a specific Container.

Any Range that satisfies the required constraints can be used as the destination of this algorithm.

### **Using std::array**

To populate arrays with a fixed size, we can use `std::ranges::iota`:

```
#include <array>
#include <iostream>
#include <numeric>

int main() {
    std::array<int, 6> numbers{};

    std::ranges::iota(numbers, 1);

    for (const auto number : numbers) {
        std::cout << number << ' ';
    }
}
```

Output:

```
1 2 3 4 5 6
```

### **Using std::vector**

When working with `std::vector`, remember that the algorithm does not change the Container's size.

```
#include <iostream>
#include <numeric>
#include <vector>

int main() {
    std::vector<int> numbers;

    std::ranges::iota(numbers, 1);

    std::cout << numbers.size();
}
```

Output:

```
0
```

The reason is that `std::ranges::iota` only populates existing elements. It does not append elements to the Container.

To create a Vector containing ten elements, we must first specify its size:

```
#include <numeric>
#include <vector>

int main() {
    std::vector<int> numbers(10);

    std::ranges::iota(numbers, 1);
}
```

In this case, the ten existing elements are populated with the values from `1` through `10`.

### **Using std::list and std::forward_list**

The algorithm is not limited to Containers that provide random access.

For example, `std::list` and `std::forward_list` can also be used as destinations:

```
#include <forward_list>
#include <iostream>
#include <numeric>

int main() {
    std::forward_list<int> numbers(5);

    std::ranges::iota(numbers, 50);

    for (const auto number : numbers) {
        std::cout << number << ' ';
    }
}
```

Output:

```
50 51 52 53 54
```

Because the algorithm only needs forward movement and the ability to write values, it does not require Random Access.

## **Comparing std::ranges::iota with std::iota in C++11**

Before Ranges were introduced, the `std::iota` algorithm had been available since C++11 for exactly this purpose.

This older algorithm is still part of the standard and has not been removed.

Example:

```
#include <numeric>
#include <vector>

int main() {
    std::vector<int> numbers(10);

    std::iota(numbers.begin(), numbers.end(), 1);
}
```

The newer version:

```
#include <numeric>
#include <vector>

int main() {
    std::vector<int> numbers(10);

    std::ranges::iota(numbers, 1);
}
```

The main differences between the two algorithms are:

| Feature                                              | `std::iota`                                   | `std::ranges::iota`           |
| ---------------------------------------------------- | --------------------------------------------- | ----------------------------- |
| Standard version                                     | C++11                                         | C++23                         |
| Header                                               | `<numeric>`                                   | `<numeric>`                   |
| Accepts an Iterator and Sentinel                     | No; it accepts two Iterators of the same type | Yes                           |
| Accepts a Range directly                             | No                                            | Yes                           |
| Uses Concepts                                        | No                                            | Yes                           |
| Return value                                         | Final Iterator                                | Final Iterator and next value |
| Supports a Sentinel different from the Iterator type | No                                            | Yes                           |

The important point is that the newer version is not merely a syntactic change. It is designed to work with the Ranges and Concepts model.

### **The Return Value of the Older Version**

The older version returns only the final Iterator:

```
auto result = std::iota(
    numbers.begin(),
    numbers.end(),
    1
);
```

The Ranges version provides both the final Iterator and the next value in the sequence:

```
auto result = std::ranges::iota(numbers, 1);

int nextValue = result.value;
```

This difference can be useful when designing algorithms that populate a Range in multiple stages.

## **The Important Difference Between std::views::iota and std::ranges::iota**

One of the most important related topics is the difference between this algorithm and `std::views::iota`.

These facilities have similar names and broadly related goals, but their designs and usage are quite different.

### **Introducing std::views::iota**

`std::views::iota` was introduced in C++20.

Instead of populating an existing Container, it provides a sequence of values as a View.

For example:

```
#include <iostream>
#include <ranges>

int main() {
    auto numbers = std::views::iota(1, 11);

    for (const auto number : numbers) {
        std::cout << number << ' ';
    }
}
```

Output:

```
1 2 3 4 5 6 7 8 9 10
```

No `std::vector` or other Container has been created in this example.

In fact, `std::views::iota` creates a Range that provides the requested values as it is traversed.

### **Comparing the Behavior of the Two Facilities**

To make the difference clear, consider these two examples.

**Populating an existing Container with std::ranges::iota:**

```
#include <numeric>
#include <vector>

int main() {
    std::vector<int> numbers(5);

    std::ranges::iota(numbers, 1);
}
```

In this example, five actual elements exist in memory, and the algorithm modifies their values.

**Generating a sequence with std::views::iota:**

```
#include <ranges>

int main() {
    auto numbers = std::views::iota(1, 6);
}
```

In this example, we have a View that describes the sequence `1` through `5`.

No Container is created to store these five numbers.

The main differences are:

| Feature                          | `std::ranges::iota`                             | `std::views::iota` |
| -------------------------------- | ----------------------------------------------- | ------------------ |
| Introduced in                    | C++23                                           | C++20              |
| Nature                           | Algorithm                                       | View               |
| Modifies an existing Container   | Yes                                             | No                 |
| Requires a destination Container | Yes                                             | No                 |
| Lazily generates values          | No                                              | Yes                |
| Stores elements in memory        | In the destination Range                        | Not by default     |
| Supports an infinite sequence    | No, because the destination has a defined range | Yes                |
| Can be composed with other Views | It is not itself a View                         | Yes                |

### **Generating an Infinite Sequence**

One interesting capability of `std::views::iota` is the ability to create an infinite sequence.

For example:

```
#include <iostream>
#include <ranges>

int main() {
    auto numbers = std::views::iota(1);

    for (const auto number : numbers | std::views::take(10)) {
        std::cout << number << ' ';
    }
}
```

Output:

```
1 2 3 4 5 6 7 8 9 10
```

In this example, `std::views::iota(1)` creates an infinite sequence of integers.

However, because such a sequence has no end, we use `std::views::take(10)` to obtain only its first ten values.

This usage is particularly useful when designing pipelines based on Ranges.

### **Combining std::views::iota with Other Views**

One of the strengths of Views is that they can be composed with one another.

For example, we can generate a sequence of numbers, select the even numbers, and then display them:

```
#include <iostream>
#include <ranges>

int main() {
    auto evenNumbers =
        std::views::iota(1, 21)
        | std::views::filter([](int value) {
            return value % 2 == 0;
        });

    for (const auto number : evenNumbers) {
        std::cout << number << ' ';
    }
}
```

Output:

```
2 4 6 8 10 12 14 16 18 20
```

In this example, no algorithm is used to populate a Container. Instead, we create a pipeline for generating and filtering values.

### **Converting a View into a Container**

Sometimes our goal is to generate a sequence with `std::views::iota` and then store it in a Container.

In C++23, we can use the Range Constructor support in `std::vector`:

```
#include <ranges>
#include <vector>

int main() {
    std::vector<int> numbers(
        std::from_range,
        std::views::iota(1, 11)
    );
}
```

In this example, the generated View is used as the input for constructing the Vector.

However, if we already have a Container with a specified size and simply want to populate its elements with consecutive values, `std::ranges::iota` is the more direct choice.

## **Important Details About the Return Value and Iterator**

### **Behavior with an Empty Range**

If the Range is empty, the algorithm writes no values, and the initial value is not incremented.

```
#include <iostream>
#include <numeric>
#include <vector>

int main() {
    std::vector<int> numbers;

    auto result = std::ranges::iota(numbers, 100);

    std::cout << result.value;
}
```

Output:

```
100
```

This behavior is expected because there are no elements to populate.

### **Continuing Population in Multiple Stages**

An interesting use of the return value is continuing a sequence across multiple sections.

Suppose we have a Vector containing ten elements and want to populate the first five elements and the next five elements in two stages.

```
#include <iostream>
#include <numeric>
#include <vector>

int main() {
    std::vector<int> numbers(10);

    auto firstResult = std::ranges::iota(
        numbers.begin(),
        numbers.begin() + 5,
        1
    );

    auto secondResult = std::ranges::iota(
        firstResult.out,
        numbers.end(),
        firstResult.value
    );

    for (const auto number : numbers) {
        std::cout << number << ' ';
    }

    std::cout << "\nNext value: " << secondResult.value;
}
```

Output:

```
1 2 3 4 5 6 7 8 9 10
Next value: 11
```

The important point in this example is the use of the two members, `out` and `value`:

- The `out` member identifies the starting position for the next stage.
- The `value` member provides the initial value for the next stage.

This allows us to perform several consecutive population operations without recalculating the Iterator or initial value.

### **An Important Note About Temporary Ranges**

For the Range overload, the type of the returned Iterator depends on the Borrowed Range property.

For example, if we pass an Lvalue such as an ordinary Vector, the actual Iterator can be obtained from the result:

```
std::vector<int> numbers(5);

auto result = std::ranges::iota(numbers, 1);

// result.out is a valid vector iterator
```

However, if we pass a Temporary Range:

```
auto result = std::ranges::iota(
    std::vector<int>(5),
    1
);
```

In this case, the `out` member has the type `std::ranges::dangling`, because the temporary Vector is destroyed after the full expression ends.

The population operation itself has already been performed; we simply do not receive an Iterator that can be used later to access the temporary Range.

This is an important aspect of the Ranges design introduced in C++20 and used by later C++ standards.

## **Time Complexity and Performance**

The time complexity of `std::ranges::iota` is linear.

If the Range contains \\(N\\) elements:

\\[ T(N) = O(N) \\]

This is because the algorithm must traverse and populate every element in the Range exactly once.

In terms of operations, each element requires:

- One write operation.
- One increment of the Iterator.
- One increment of the initial value.

Therefore, the number of operations is proportional to the number of elements in the Range.

Since the algorithm does not require Random Access, it can work with different kinds of Iterators.

As a result, it can also be used with Containers such as `std::list`.

However, the final performance still depends on the target Container, the behavior of its Iterator, and the cost of incrementing the initial-value type.

## **Limitations and Common Mistakes**

### **Incorrectly Assuming That the Container's Size Changes**

A common mistake is to assume that `std::ranges::iota` creates the storage needed for the values.

This algorithm does not change the size of a Container.

For example, the following code does not generate any elements:

```
std::vector<int> numbers;

std::ranges::iota(numbers, 1);
```

This is because the Vector is empty.

If we need a Container with a specific number of elements, we must create or resize it first.

### **The Risk of Integer Overflow**

One important consideration when using this algorithm is Integer Overflow.

For example:

```
#include <limits>
#include <numeric>
#include <vector>

int main() {
    std::vector<int> numbers(2);

    std::ranges::iota(
        numbers,
        std::numeric_limits<int>::max()
    );
}
```

This example has a problem: after writing `INT_MAX`, the algorithm increments the initial value.

In C++, incrementing a Signed Integer beyond the range representable by its type results in Undefined Behavior.

Therefore, even if the last value we need is representable, we must also account for the increment performed after writing the final element.

To avoid this problem:

- Check the range of generated values in advance.
- Use a data type with a suitable range.
- If necessary, use an unsigned type or a custom type with controlled increment behavior.

However, remember that unsigned types also wrap around when they exceed their maximum value, and that behavior is not necessarily appropriate for every problem.

### **Choosing the Wrong Iterator**

Because the algorithm must write values to the destination elements, read-only Iterators cannot be used.

For example, we cannot use a Range of type `std::span<const int>` as the destination.

The Iterator must also support forward movement through the Prefix Increment operator.

### **Considering Increment Behavior in Custom Types**

If we use a custom type as the initial value, we must ensure that its `++` operator behaves as expected.

The algorithm assumes that incrementing the current value produces the next value in the sequence.

If the Increment operator in a custom class has unexpected behavior, the algorithm's output will follow that behavior as well.

## **When Should You Use std::ranges::iota?**

This algorithm is appropriate when:

- We have an existing Container or Range and want to populate its elements with consecutive values.
- We want to populate a specific portion of a Container with a sequence of values.
- We need the next value in the sequence after the operation finishes.
- We want to replace repetitive loops with a standard algorithm.
- We want to use the Ranges capabilities available in modern C++23 code.

However, it is not the right choice in the following situations:

- We want to create a Container from scratch with a specific number of elements, but its storage has not yet been created.
- We want to generate an infinite sequence of values.
- We want to process values lazily without storing them in memory.
- We want to generate values using a complex condition or a different generation algorithm.

In such cases, `std::views::iota`, `std::generate`, or other standard algorithms may be more appropriate.

## **Comparing std::ranges::iota with std::generate**

The `std::generate` algorithm can also be used to populate the elements of a Range, but its value-generation mechanism is different.

With `std::ranges::iota`, the next value is generated by incrementing the current value.

With `std::ranges::generate`, a Generator Callable is invoked at each step, and its return value is written to the destination element.

For example:

```
#include <numeric>
#include <vector>

int main() {
    std::vector<int> numbers(5);

    int value = 10;

    std::ranges::generate(numbers, [&value] {
        return value++ * 2;
    });
}
```

The generated values are:

```
20 22 24 26 28
```

The main differences are:

| Feature                        | `std::ranges::iota`                  | `std::ranges::generate` |
| ------------------------------ | ------------------------------------ | ----------------------- |
| Value-generation method        | Increment the previous value         | Invoke a Generator      |
| Accepts an initial value       | Yes                                  | No                      |
| Can generate non-linear values | Limited to the behavior of Increment | Yes                     |
| Requires a Callable            | No                                   | Yes                     |
| Can use internal state         | Through the value type               | Through the Generator   |

Therefore, if we simply need a consecutive sequence, `std::ranges::iota` is simpler and more direct.

However, if the value-generation logic is more complex, `std::ranges::generate` is a better choice.

## **Summary**

The `std::ranges::iota` algorithm in C++23 is a modern version of the older `std::iota` algorithm, redesigned to work with the Ranges architecture.

It accepts a writable Range and an initial value, then populates all elements with consecutive values.

Its most important features include:

- Support for Iterator and Sentinel.
- The ability to accept a Range directly.
- The use of Concepts to constrain acceptable input types.
- Support for custom data types that satisfy the increment requirements.
- Returning both the final Iterator and the next value in the sequence.
- No requirement for a Random Access Iterator.

Ultimately, the most important distinction to remember is:

- `std::ranges::iota` is used to populate elements that already exist in a Range.
- `std::views::iota` is used to generate a sequence of values as a View.

These two facilities complement each other, and each is designed for a different problem.

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>