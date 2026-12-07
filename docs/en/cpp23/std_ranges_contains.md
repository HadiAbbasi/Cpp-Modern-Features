<div align="center">

[🇺🇸 English](./std_ranges_contains.md) | [🇮🇷 فارسی](../../fa/cpp23/std_ranges_contains.md)

</div>

---

# `std::ranges::contains` in C++23

## Introduction

Sometimes, we only need to determine whether a specific value exists in a range. For example, we may want to check whether an ID exists in a list of users, whether a value is stored in a `std::vector`, or whether an element appears in the output of a `View`.

Before C++23, this kind of check was typically performed using `std::find` or `std::ranges::find`, followed by a comparison with the end of the range:

```cpp
auto it = std::ranges::find(values, target);
bool found = it != std::ranges::end(values);
```

This approach is perfectly valid. However, when the only goal is to determine whether a value exists, obtaining an Iterator is unnecessary. The `std::ranges::contains` algorithm was added in C++23 to express this intent directly:

```cpp
bool found = std::ranges::contains(values, target);
```

The algorithm returns a `bool` and stops searching as soon as the requested value is found.

## Introduction and Design Goals

The `std::ranges::contains` algorithm is part of the C++ standard library and belongs to the Ranges family of algorithms. It was added to C++23 through the standardization proposal [P2302R4](https://wg21.link/P2302R4) and is declared in the `<algorithm>` header.

Its primary goal is to make membership checks in a range simpler and more expressive. The same task could already be performed using `std::ranges::find` before C++23. Therefore, `contains` does not introduce an entirely new search capability to the standard algorithms; instead, it provides a clearer and more appropriate way to express a common operation.

An important point is that `std::ranges::contains` is a general-purpose algorithm for ranges. It is neither a Member Function of containers nor a feature specific to `std::vector`.

## Header and Namespace

To use this algorithm, include the following header:

```cpp
#include <algorithm>
```

The fully qualified name of the algorithm is in the `std::ranges` namespace:

```cpp
std::ranges::contains
```

For example, the following code demonstrates a simple use:

```cpp
#include <algorithm>
#include <iostream>
#include <vector>

int main() {
    const std::vector<int> numbers{10, 20, 30, 40, 50};

    const bool exists = std::ranges::contains(numbers, 30);

    std::cout << std::boolalpha << exists << '\n';
}
```

Program output:

```text
true
```

## Available Call Forms

In C++23, `std::ranges::contains` has two primary call forms: one based on an Iterator and a Sentinel, and another based directly on a Range.

### Iterator-and-Sentinel Form

In this form, the beginning and end of the range are passed to the algorithm:

```cpp
std::ranges::contains(first, last, value);
```

The parameters are:

- `first`: An Input Iterator that identifies the beginning of the range.
- `last`: A Sentinel compatible with the starting Iterator.
- `value`: The value whose presence in the range is being checked.

For example:

```cpp
#include <algorithm>
#include <array>
#include <iostream>

int main() {
    const std::array values{10, 20, 30, 40};

    const bool found = std::ranges::contains(
        values.begin(),
        values.end(),
        30
    );

    std::cout << std::boolalpha << found << '\n';
}
```

An advantage of this Overload is that the type of the ending Iterator does not have to be exactly the same as the type of the starting Iterator. It only needs to satisfy the `std::sentinel_for` concept. This is consistent with the Ranges design and is important for ranges whose Iterator and Sentinel types differ.

### Range-Based Form

In the second form, the Range itself is passed to the algorithm:

```cpp
std::ranges::contains(range, value);
```

In this case, the algorithm obtains the beginning Iterator and ending Sentinel through `std::ranges::begin` and `std::ranges::end`.

```cpp
#include <algorithm>
#include <iostream>
#include <list>

int main() {
    const std::list<int> values{3, 6, 9, 12};

    const bool found = std::ranges::contains(values, 9);

    std::cout << std::boolalpha << found << '\n';
}
```

This Overload is usually more readable in everyday code because it accepts the Range directly instead of requiring its beginning and end to be specified separately.

## How Elements Are Compared

By default, the algorithm compares each element with the requested value. This comparison is performed using `std::ranges::equal_to`.

Conceptually, the algorithm's behavior can be represented as follows:

```cpp
for (auto it = first; it != last; ++it) {
    if (*it == value) {
        return true;
    }
}

return false;
```

This snippet is intended only to explain the algorithm's idea; it is not its standard implementation. The conceptual standard behavior also supports the Ranges mechanisms and Projection.

There is an important technical difference compared with some older algorithms: the type constraints of `std::ranges::contains` are defined in terms of the Ranges library concepts. Consequently, the comparison must satisfy the requirements of `std::indirect_binary_predicate` with `std::ranges::equal_to`. Therefore, having a valid comparison expression in only one direction is not necessarily sufficient for a call to be accepted.

## The Concept of Projection

One of the useful capabilities of Ranges algorithms is their support for Projection. A Projection is a function or callable object applied to each element before the comparison takes place.

With a Projection, we can compare a particular property of each element with the requested value without modifying the data structure or writing a manual loop.

### Searching a Member of an Object

Suppose we have a collection of `User` objects and want to check whether a user with a particular ID exists in the collection.

```cpp
#include <algorithm>
#include <iostream>
#include <string>
#include <vector>

struct User {
    int id;
    std::string name;
};

int main() {
    const std::vector<User> users{
        {101, "Alice"},
        {102, "Bob"},
        {103, "Charlie"}
    };

    const bool exists = std::ranges::contains(
        users,
        102,
        &User::id
    );

    std::cout << std::boolalpha << exists << '\n';
}
```

In this example, the third argument, `&User::id`, acts as the Projection. Instead of comparing each complete `User` object with the integer `102`, the algorithm extracts the `id` Member from each element and compares that value with the requested value.

This approach is very useful when searching for a Field in a collection of Structs or Classes.

### Using a Lambda as a Projection

A Projection is not limited to a Pointer to Member. A Lambda can also be used:

```cpp
#include <algorithm>
#include <string>
#include <vector>

struct Product {
    std::string name;
    int price;
};

int main() {
    const std::vector<Product> products{
        {"Keyboard", 80},
        {"Mouse", 25},
        {"Monitor", 220}
    };

    const bool exists = std::ranges::contains(
        products,
        220,
        [](const Product& product) {
            return product.price;
        }
    );
}
```

In this example, the Lambda returns the `price` value, and the algorithm compares that value with `220`.

### Searching with Computational Projections

A Projection can perform a computation; it is not limited to directly extracting a Member:

```cpp
#include <algorithm>
#include <vector>

int main() {
    const std::vector<int> values{1, 2, 3, 4, 5};

    const bool exists = std::ranges::contains(
        values,
        9,
        [](int value) {
            return value * value;
        }
    );
}
```

In this example, the transformed values are compared with `9`. Therefore, the presence of the number `3` causes the result to be `true`.

Keep in mind that a Projection transforms each element before comparison; it does not define an independent arbitrary condition. If the required logic needs a custom Predicate, a more suitable algorithm such as `std::ranges::find_if` should be used.

## The Difference Between Projection and Predicate

When working with Ranges algorithms, it is important to understand the difference between a Projection and a Predicate.

- **Projection** extracts or computes a value or property from each element so that the algorithm can operate on it.
- **Predicate** evaluates a condition and produces a Boolean result.

The `std::ranges::contains` algorithm does not accept a custom Predicate parameter. Its final comparison is based on equality. However, a Projection can be used to determine which part or computed value of each element is compared with the target value.

For example, if the goal is to find the first product whose price is lower than a specified value, the condition is not an equality check. In this situation, `std::ranges::find_if` is more appropriate:

```cpp
#include <algorithm>
#include <vector>

struct Product {
    int price;
};

int main() {
    const std::vector<Product> products{
        {80},
        {25},
        {220}
    };

    const auto it = std::ranges::find_if(
        products,
        [](const Product& product) {
            return product.price < 50;
        }
    );

    const bool found = it != products.end();
}
```

In this example, the Predicate directly defines the required condition, and the search result is an Iterator to the element that was found.

If only a Boolean result is needed, the result of `find_if` can be compared with `std::ranges::end`. However, `contains` is not a replacement for `find_if`, because the purpose and comparison logic of these two algorithms are different.

## Relationship with std::ranges::find

The `std::ranges::contains` algorithm is closely related to `std::ranges::find` in terms of its purpose, but their return values and the intent they express are different.

| Feature | `std::ranges::contains` | `std::ranges::find` |
|---|---|---|
| Purpose | Check whether a value exists | Find the position of a value |
| Return type | `bool` | Iterator |
| Early termination | Yes, after the first match | Yes, after the first match |
| Projection | Supported | Supported |
| Custom Predicate | Not supported | Available through the `find_if` family |

If we only want to know whether a value exists, `contains` expresses our intent more directly:

```cpp
const bool found = std::ranges::contains(values, target);
```

However, if we need an Iterator to the found element, we should use `find`:

```cpp
const auto it = std::ranges::find(values, target);

if (it != std::ranges::end(values)) {
    // Use the found element
}
```

Using `contains` when we later need the Iterator would require performing the search again. Therefore, `find` is the better choice in that situation.

## Relationship with the Traditional std::find

Before Ranges were introduced, the `std::find` algorithm in the `<algorithm>` header was used to search for a value:

```cpp
#include <algorithm>
#include <vector>

int main() {
    const std::vector<int> values{10, 20, 30, 40};

    const auto it = std::find(
        values.begin(),
        values.end(),
        30
    );

    const bool found = it != values.end();
}
```

This algorithm is still valid in C++23 and has not been removed. The main difference is that `std::ranges::contains` is designed for cases where only the membership result is needed. In addition to the Iterator/Sentinel form, it also provides a Range-based Overload and supports Projection.

In modern code that uses Ranges, `std::ranges::contains` is generally a clearer choice for checking whether a value exists. However, `std::find` remains useful in legacy code and in situations where an Iterator is needed.

## Time Complexity and Search Behavior

The time complexity of this algorithm is linear:

\[
O(N)
\]

where `N` is the number of elements in the range.

According to the standard specification, the algorithm applies the Projection and comparison at most once for each element in the range. If the value is found near the beginning of the range, the search stops early.

For example, consider the following range:

```text
[10, 20, 30, 40, 50]
```

If we search for `10`, only the first element is examined. However, if the value `50` is present, all five elements may be examined. If the value does not exist at all, every element must be examined.

Therefore:

- In the best case, the search takes `O(1)` time.
- In the worst case, the search takes `O(N)` time.
- Overall, the time complexity is `O(N)`.

This algorithm provides no guarantee of logarithmic or constant-time searching, even if the Range contains sorted data.

## An Important Note About Associative Containers

The existence of `std::ranges::contains` does not mean that it should always be used to check membership in every type of container.

Some containers, such as `std::set`, `std::map`, `std::unordered_set`, and `std::unordered_map`, have their own Member Function named `contains`, which has been available since C++20.

These Member Functions use the container's internal data structure and are generally much more efficient for membership checks than linear traversal.

```cpp
#include <iostream>
#include <set>

int main() {
    const std::set<int> values{10, 20, 30, 40};

    const bool found = values.contains(30);

    std::cout << std::boolalpha << found << '\n';
}
```

For `std::set` and `std::map`, the time complexity of the Member `contains` function is typically `O(log N)`. For Unordered containers such as `std::unordered_set` and `std::unordered_map`, the average complexity is `O(1)`, while the worst-case complexity is `O(N)`.

In contrast, `std::ranges::contains` is a general-purpose algorithm that examines the elements of a Range linearly. Even if the Range comes from a `std::set`, this algorithm does not use the container's internal tree-based search capability.

Therefore, for Associative containers, it is generally better to use the container's own Member Function:

```cpp
std::set<int> values{10, 20, 30};

bool found = values.contains(20);
```

For sequential containers such as `std::vector`, `std::list`, and `std::array`, however, `std::ranges::contains` is an appropriate choice.

## Working with Views and Generated Ranges

One advantage of Ranges algorithms is that they can also work with Views. Since Views may lazily generate or transform elements, there is no need to create a separate container for the data.

For example:

```cpp
#include <algorithm>
#include <ranges>

int main() {
    auto values = std::views::iota(1, 10)
                | std::views::filter([](int value) {
                      return value % 2 == 0;
                  });

    const bool found = std::ranges::contains(values, 6);
}
```

In this example, the View provides only the even numbers in the range to the algorithm. The value `6` exists in this View, so the result is `true`.

An important point is that `contains` traverses the View to answer the query. If the View performs expensive computations, those computations are performed during traversal.

Also, if a View obtains its elements from a consumable or Single-pass Range, we must not assume that it can be traversed again from its previous state after `contains` has been executed.

## Infinite Ranges and the Risk of Non-Termination

The `std::ranges::contains` algorithm is not inherently designed only for finite ranges. In terms of its Constraints, it requires `std::ranges::input_range`, and this concept does not necessarily guarantee that a Range is finite.

For example, `std::views::iota(0)` generates an infinite sequence of integers. If the requested value exists in this sequence, the algorithm terminates after reaching that value:

```cpp
#include <algorithm>
#include <ranges>

int main() {
    auto numbers = std::views::iota(0);

    const bool found = std::ranges::contains(numbers, 100);
}
```

However, if we search for a value that never occurs in the Range, the algorithm will never reach the end of the range and will not terminate.

```cpp
#include <algorithm>
#include <ranges>

int main() {
    auto numbers = std::views::iota(0);

    const bool found = std::ranges::contains(numbers, -1);
}
```

In this example, the search for `-1` never finishes because the sequence starts at zero and has no end.

Therefore, before running the algorithm on an infinite Range, we must ensure that the requested value exists or impose a limit on the traversal.

## Working with Temporary Ranges

The Range-based Overload takes a Reference to a Range and returns only a `bool`. For this reason, a temporary Range can also be passed to it:

```cpp
#include <algorithm>
#include <vector>

int main() {
    const bool found = std::ranges::contains(
        std::vector<int>{10, 20, 30},
        20
    );
}
```

In this call, the lifetime of the temporary `std::vector` extends to the end of the Full-expression, and the algorithm performs the search before that lifetime ends.

This is an important difference from algorithms that return an Iterator. With those algorithms, we must pay attention to the lifetime of a temporary Range and whether the returned Iterator remains valid. In contrast, `contains` returns only a `bool` and does not expose an Iterator to the caller.

## Working with C Arrays and std::array

The `std::ranges::contains` algorithm is not limited to standard containers. Ordinary C arrays can also be used, provided they satisfy the Range requirements:

```cpp
#include <algorithm>

int main() {
    const int values[]{10, 20, 30, 40};

    const bool found = std::ranges::contains(values, 30);
}
```

Using `std::array` is equally straightforward:

```cpp
#include <algorithm>
#include <array>

int main() {
    const std::array<int, 4> values{10, 20, 30, 40};

    const bool found = std::ranges::contains(values, 30);
}
```

In both cases, the algorithm obtains the beginning and end of the range automatically.

## Using constexpr

Since C++23, the `std::ranges::contains` algorithm is declared `constexpr`. Therefore, it can also be used at compile time when the requirements for Constant Evaluation are satisfied.

```cpp
#include <algorithm>
#include <array>

constexpr std::array values{10, 20, 30, 40};

static_assert(std::ranges::contains(values, 30));
static_assert(!std::ranges::contains(values, 99));

int main() {
}
```

In this example, both checks are performed at compile time. If the requested value does not exist in the array, the corresponding `static_assert` fails and the program will not compile.

## Limitations and Common Mistakes

### Expecting an Iterator from contains

The return type of `std::ranges::contains` is `bool`. It does not identify the position at which the element was found.

If we need to read or modify the found element, or use its Iterator in a subsequent operation, we should use `std::ranges::find`.

### Trying to Pass a Custom Predicate

The `contains` algorithm does not accept a Predicate parameter. The optional parameter after the search value is a Projection, so it should not be confused with a Predicate.

If the goal is to evaluate a condition other than equality, algorithms such as `std::ranges::find_if` are more appropriate.

### Assuming Constant or Logarithmic Complexity

This algorithm performs a linear search. Using it with `std::set` or `std::unordered_set` does not cause it to use the internal data structure of those containers for searching.

For such containers, their own Member Functions should be considered.

### Confusing Value Search with Substring Search

The `std::ranges::contains` algorithm checks whether a specific element exists in a Range. It is not designed to check whether a contiguous Sequence of elements exists within another Sequence.

To search for a Subrange within another Range, C++23 provides the `std::ranges::contains_subrange` algorithm. To search for a Substring in `std::string`, Member Functions such as `find` can also be used.

### Ignoring the Cost of Projection

If a Projection performs an expensive computation, that operation may be executed for every element examined. As a result, the actual cost of the search is not limited to the comparisons alone.

If a Projection computes a result that would be useful to reuse, the computation cost and the possibility of storing the result should also be considered in the design.

### Assuming Every Range Can Be Traversed Repeatedly

Not every `input_range` is necessarily a multi-pass Range. Some ranges use Single-pass sources. Executing the algorithm may consume them; therefore, we should not assume that the same data can be read again from the beginning after the search without first checking the type of Range.

## Checking the Feature-test Macro

To check whether the standard library supports this feature, we can use its Feature-test Macro:

```cpp
#include <algorithm>
#include <version>

#if defined(__cpp_lib_ranges_contains) && \
    __cpp_lib_ranges_contains >= 202207L

    // std::ranges::contains is available

#endif
```

The standardized value of this Macro is `202207L`. This Macro indicates the standard library's support for the capabilities introduced by proposal P2302R4, so it can be used to detect library support for `std::ranges::contains`.

Keep in mind that selecting the C++23 language mode in a Compiler does not, by itself, guarantee that every C++23 standard library feature has been implemented. Compiler support and Standard Library support should be checked separately.

## Summary

The `std::ranges::contains` algorithm in C++23 provides a direct and readable way to check whether a value exists in a Range. It is available through the `<algorithm>` header, returns a `bool`, and uses `std::ranges::equal_to` to compare elements.

Its most important practical points are:

- Use `std::ranges::contains` when only the presence or absence of a value matters.
- If an Iterator to the found element is needed, `std::ranges::find` is a more appropriate choice.
- Use a Projection to search through Members of an Object.
- Use `std::ranges::find_if` for custom conditions that are not based on equality.
- For Associative containers, the container's own Member Function, such as `contains`, is usually more efficient.
- The algorithm has linear time complexity and stops early when it finds the requested value.
- When working with Views and infinite or Single-pass ranges, pay attention to traversal behavior and termination.

Overall, `std::ranges::contains` is a more readable alternative to the common pattern `std::ranges::find(...) != std::ranges::end(...)`. However, the choice should depend on whether a Boolean result is truly all that is needed, or whether an Iterator and additional information about the found element are required.

## References and Further Reading

- [cppreference — std::ranges::contains](https://en.cppreference.com/w/cpp/algorithm/ranges/contains)
- [WG21 — P2302R4: ranges::contains](https://wg21.link/P2302R4)
- [cppreference — Feature-test macros](https://en.cppreference.com/w/cpp/feature_test)


---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>