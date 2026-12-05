<div align="center">

[🇺🇸 English](./std_views_cartesian_product.md) | [🇮🇷 فارسی](../../fa/cpp23/std_views_cartesian_product.md)

</div>

---

# A Comprehensive Guide to `std::views::cartesian_product` in C++23

`std::views::cartesian_product` is a feature of the C++23 Ranges library that produces the Cartesian product of multiple `Range`s as a `View`.

It is designed for situations in which we need to examine every possible combination of elements from several collections. It can replace many nested `for` loops with a single expression while allowing the result to be composed with other `Views`, such as `filter` and `transform`.

An important characteristic of this feature is that its output is generated lazily. In other words, constructing the `View` does not store every combination in a `Container`. Each combination is made available to the program as it is needed during iteration.

## What Is a Cartesian Product?

Suppose we have the following two collections:

```cpp
std::vector<int> numbers{1, 2};
std::vector<char> letters{'A', 'B', 'C'};
```

The Cartesian product of these collections consists of every possible pair in which the first element is selected from `numbers` and the second element is selected from `letters`:

```text
(1, A)
(1, B)
(1, C)
(2, A)
(2, B)
(2, C)
```

Therefore, if the first collection contains 2 elements and the second contains 3, the number of combinations is:

\[
2 \times 3 = 6
\]

In general, if we have `n` collections with the following sizes:

\[
|R_1|,\ |R_2|,\ \ldots,\ |R_n|
\]

the number of elements in their Cartesian product is:

\[
|R_1| \times |R_2| \times \cdots \times |R_n|
\]

Each output element is a combination containing one element from every input. Consequently, when there are three inputs, each output element has three components.

## Introducing std::views::cartesian_product

This feature is defined in the standard `<ranges>` header and has been available since C++23.

```cpp
#include <ranges>
```

Its general usage looks like this:

```cpp
auto product = std::views::cartesian_product(range1, range2, range3);
```

The number of inputs is not limited to two or three. Any number of valid `Range`s can be passed to it.

Each output element contains a tuple of references to the input elements. However, when exactly two `Range`s are supplied, the output element is a `std::pair`; with any other number of inputs, `std::tuple` is used.

For example, the output for two `Range`s is conceptually similar to `std::pair<T1&, T2&>`, while the output for three `Range`s is similar to `std::tuple<T1&, T2&, T3&>`. The exact reference types depend on the element types and the `const`-qualification of the inputs.

## Comparing It with Nested Loops

Before C++23, we would typically use nested `for` loops to iterate over all combinations of several collections:

```cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{1, 2};
    std::vector<char> letters{'A', 'B', 'C'};

    for (int number : numbers) {
        for (char letter : letters) {
            std::cout << number << ", " << letter << '\n';
        }
    }
}
```

The same logic can be expressed with `std::views::cartesian_product`:

```cpp
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> numbers{1, 2};
    std::vector<char> letters{'A', 'B', 'C'};

    for (auto [number, letter] :
         std::views::cartesian_product(numbers, letters)) {
        std::cout << number << ", " << letter << '\n';
    }
}
```

Both programs produce the same output:

```text
1, A
1, B
1, C
2, A
2, B
2, C
```

The main advantage is not simply shorter code. The Ranges-based version can be easily composed with other `Views`, without requiring us to manage the nested iteration logic ourselves.

## The Order in Which Combinations Are Produced

The order in which elements are produced is important because it determines which input changes most frequently.

With `cartesian_product`, the last `Range` changes most frequently. In other words, all elements of the last `Range` are visited for the first element of the preceding `Range`; then the preceding element changes.

For example:

```cpp
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> first{1, 2};
    std::vector<int> second{10, 20};
    std::vector<int> third{100, 200};

    for (auto [a, b, c] :
         std::views::cartesian_product(first, second, third)) {
        std::cout << a << ", " << b << ", " << c << '\n';
    }
}
```

The output order is:

```text
1, 10, 100
1, 10, 200
1, 20, 100
1, 20, 200
2, 10, 100
2, 10, 200
2, 20, 100
2, 20, 200
```

In this example, `third` changes at every step. Once all its elements have been visited, `second` changes and iteration over `third` starts again. The same process eventually occurs for `first`.

This is exactly the same order as ordinary nested loops, where the first `Range` corresponds to the outer loop and the last `Range` corresponds to the innermost loop.

## Using an Arbitrary Number of Ranges

One of the important advantages of this feature is that it supports an arbitrary number of inputs.

```cpp
#include <iostream>
#include <ranges>
#include <string>
#include <vector>

int main() {
    std::vector<int> ids{1, 2};
    std::vector<std::string> colors{"Red", "Blue"};
    std::vector<char> sizes{'S', 'M', 'L'};

    for (auto [id, color, size] :
         std::views::cartesian_product(ids, colors, sizes)) {
        std::cout << id << " - " << color << " - " << size << '\n';
    }
}
```

In this example, the number of combinations is the product of the sizes of the three collections:

\[
2 \times 2 \times 3 = 12
\]

Each output element contains three values, selected in order from the three input `Range`s.

## Accessing the Output Elements

Since output elements are provided as a `pair` or `tuple`, we can use Structured Bindings to extract their components.

```cpp
for (auto [number, letter] :
     std::views::cartesian_product(numbers, letters)) {
    // Use number and letter
}
```

If we need the combination object itself instead of naming each component separately, we can use a single variable:

```cpp
for (auto combination :
     std::views::cartesian_product(numbers, letters)) {
    std::cout << combination.first << ", "
              << combination.second << '\n';
}
```

With two inputs, the combination type is `std::pair`, whose members can be accessed through `first` and `second`. With three or more inputs, the output type is `std::tuple`, which can be accessed using `std::get` or Structured Bindings.

```cpp
for (auto combination :
     std::views::cartesian_product(numbers, letters, sizes)) {
    std::cout << std::get<0>(combination) << ", "
              << std::get<1>(combination) << ", "
              << std::get<2>(combination) << '\n';
}
```

## Reference Semantics of the Output Elements

An important aspect of the design of `cartesian_product` is that its output elements are generally not independent copies of the input elements. Instead, they refer to elements in the original `Range`s.

As a result, if the input elements are mutable, we can modify them through the output combinations:

```cpp
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> numbers{1, 2};
    std::vector<char> letters{'A', 'B'};

    for (auto&& [number, letter] :
         std::views::cartesian_product(numbers, letters)) {
        number *= 10;
        letter = 'X';
    }

    for (int number : numbers) {
        std::cout << number << ' ';
    }

    std::cout << '\n';

    for (char letter : letters) {
        std::cout << letter << ' ';
    }
}
```

Output:

```text
10 20
X X
```

Notice that each element of the first `Range` appears in multiple combinations. Therefore, modifying an element may also affect what we observe in subsequent combinations, because all those combinations refer to the same original element.

For example, `numbers[0]` is used in the combinations `(1, A)` and `(1, B)`. Modifying it in the first combination also changes the value observed in the second combination.

If we do not intend to modify the original elements, we can make the `Range`s `const` or use a loop with const references:

```cpp
for (const auto& [number, letter] :
     std::views::cartesian_product(numbers, letters)) {
    // Read-only access
}
```

## Composing It with Other Views

The real power of Ranges becomes apparent when we can compose multiple `Views`.

Like other Range Adaptors, `cartesian_product` can be used in a Pipeline.

### Filtering Combinations with filter

Suppose we want to find all pairs whose elements add up to 10.

```cpp
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> first{1, 2, 3, 4, 5};
    std::vector<int> second{5, 6, 7, 8, 9};

    auto combinations =
        std::views::cartesian_product(first, second)
        | std::views::filter([](const auto& pair) {
              return pair.first + pair.second == 10;
          });

    for (auto [a, b] : combinations) {
        std::cout << a << " + " << b << '\n';
    }
}
```

Output:

```text
1 + 9
2 + 8
3 + 7
4 + 6
5 + 5
```

In this example, we first define the Cartesian product and then use `filter` to allow only the combinations that satisfy the specified condition.

### Transforming Combinations with transform

Sometimes, instead of accessing the combinations themselves, we want to obtain the result of a calculation performed on them.

```cpp
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> first{1, 2, 3};
    std::vector<int> second{10, 20};

    auto sums =
        std::views::cartesian_product(first, second)
        | std::views::transform([](const auto& pair) {
              return pair.first + pair.second;
          });

    for (int sum : sums) {
        std::cout << sum << ' ';
    }
}
```

Output:

```text
11 21 12 22 13 23
```

Note that `transform`, like other `Views`, also works lazily and produces the calculated result during iteration.

### Combining filter and transform

We can chain multiple `Views` so that combinations are filtered first and the desired result is calculated afterward.

```cpp
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> first{1, 2, 3, 4};
    std::vector<int> second{1, 2, 3, 4};

    auto results =
        std::views::cartesian_product(first, second)
        | std::views::filter([](const auto& pair) {
              return pair.first < pair.second;
          })
        | std::views::transform([](const auto& pair) {
              return pair.first * pair.second;
          });

    for (int result : results) {
        std::cout << result << ' ';
    }
}
```

Output:

```text
2 3 4 6 8 12
```

In this example, only pairs whose first element is smaller than their second element are selected. The product of the two elements is then calculated.

## Using It with std::views::iota

A useful application of `cartesian_product` is composing it with `std::views::iota`.

This `View` can generate a numeric range without requiring a `Container` to store the numbers.

```cpp
#include <iostream>
#include <ranges>

int main() {
    auto digits = std::views::iota(0, 10);

    auto pairs = std::views::cartesian_product(digits, digits);

    for (auto [first, second] : pairs) {
        std::cout << first << second << '\n';
    }
}
```

This program generates all ordered pairs of digits, from `00` through `99`.

Since `iota_view` represents a bounded numeric range in this example, the number of combinations is 100.

## Exploring the Search Space and Practical Applications

This feature is useful in problems where we need to examine all possible combinations from several groups of data.

### Generating All Possible Configurations

Suppose we have a configuration system with three independent properties:

- Processor type
- Memory size
- Storage type

We can use `cartesian_product` to generate every possible configuration:

```cpp
#include <iostream>
#include <ranges>
#include <string>
#include <vector>

int main() {
    std::vector<std::string> processors{"CPU-A", "CPU-B"};
    std::vector<int> memorySizes{8, 16, 32};
    std::vector<std::string> storageTypes{"SSD", "HDD"};

    for (auto [cpu, memory, storage] :
         std::views::cartesian_product(
             processors, memorySizes, storageTypes)) {
        std::cout << cpu << ", "
                  << memory << " GB, "
                  << storage << '\n';
    }
}
```

The number of configurations is 12.

### Testing All Input Combinations

In software testing, we may need to combine several independent inputs to examine all possible test cases.

For example, we can combine a set of user roles, account states, and access levels to generate different test scenarios.

### Solving Combinatorial Problems

In combinatorics problems involving search-space generation and examining all possible combinations, this `View` can be a suitable alternative to nested loops or complex recursive code, provided that repeated elements and selection order are consistent with the problem's definition.

### Parameter Search

In simple optimization algorithms or parameter experiments, we can combine several ranges of values and pass each combination to an evaluation function.

## Constraints on Input Ranges

Not all `Range`s have the same requirements when used with `cartesian_product`.

The first `Range` is treated differently from the remaining inputs:

- The first `Range` must satisfy at least `input_range`.
- Every subsequent `Range` must satisfy at least `forward_range`.

The reason for this difference is how the algorithm iterates. Elements of the first `Range` are consumed only once during the overall iteration, whereas the subsequent `Range`s must be traversed again from the beginning for each element of the preceding `Range`.

An `input_range` does not necessarily support repeated traversal. For this reason, it is only acceptable as the first input.

By contrast, a `forward_range` supports multiple passes and is therefore required for the subsequent inputs.

For example, a range based on `std::istream_view` is generally single-pass and cannot be used as the second or a later input.

```cpp
#include <iostream>
#include <ranges>
#include <sstream>
#include <vector>

int main() {
    std::istringstream stream{"1 2 3"};
    auto input = std::ranges::istream_view<int>(stream);

    std::vector<char> letters{'A', 'B'};

    auto product =
        std::views::cartesian_product(input, letters);

    for (auto [number, letter] : product) {
        std::cout << number << ", " << letter << '\n';
    }
}
```

In this example, `input` is placed first, while the second `Range` supports repeated traversal.

## Behavior When One of the Ranges Is Empty

If even one of the input `Range`s is empty, the Cartesian product is also empty.

For example:

```cpp
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> first{1, 2, 3};
    std::vector<int> second{};

    auto product =
        std::views::cartesian_product(first, second);

    std::cout << std::ranges::distance(product);
}
```

Output:

```text
0
```

The reason is straightforward: if one of the collections has no elements, it is impossible to select a combination containing an element from every collection.

## Behavior When Called Without Arguments

There is a special and interesting case in this API: calling `std::views::cartesian_product` without any input `Range`s.

```cpp
auto product = std::views::cartesian_product();
```

This expression produces a `View` containing exactly one empty `std::tuple<>`, not an empty `View`.

This behavior is mathematically consistent with the definition of the Cartesian product. The Cartesian product of zero sets contains one empty combination; this combination acts as the identity element for the Cartesian product operation.

Therefore, we must distinguish between two cases:

- Cartesian product with zero inputs: one empty combination.
- Cartesian product with at least one empty input: no combinations.

## Iterator Properties and Range Categories

The category of the output `Range` depends on the capabilities of the input `Range`s. This determines which operations can be used with the output Iterator.

### Input Range Capability

The output provides at least the `input_range` level of iteration; its exact capabilities depend on the inputs.

### Forward Range Capability

For the output to satisfy `forward_range`, the first `Range` must also be a `forward_range`. Since all subsequent inputs must already satisfy `forward_range`, this condition must hold for every input.

### Bidirectional Range Capability

The output can satisfy `bidirectional_range` if:

- The first `Range` is a `bidirectional_range`.
- All subsequent `Range`s are `bidirectional_range`s.
- All subsequent `Range`s are also `common_range`s.

The `common_range` requirement for subsequent `Range`s is important because, when moving backward, the Iterator must be able to move from the end of one `Range` to the end of the preceding `Range`.

### Random Access Range Capability

The output can satisfy `random_access_range` if all input `Range`s are `random_access_range`s and all inputs after the first are also `sized_range`s.

An important detail is that the first `Range` does not necessarily need to be a `sized_range` for this capability. Its size is not required in the same way as the sizes of the other inputs when calculating the positions of their Iterators.

### Common Range Capability

The output is a `common_range` if the first `Range` is either a `common_range` itself or both a `random_access_range` and a `sized_range`.

This requirement also differs from those for the subsequent inputs because of the special role of the first `Range`.

## Output Size and Complexity

If all input `Range`s are `sized_range`s, the output is also a `sized_range`, and its number of elements is the product of the input sizes.

For example, if three `Range`s contain 10, 20, and 30 elements respectively, the output size is:

\[
10 \times 20 \times 30 = 6000
\]

However, keep in mind that laziness does not mean that the number of combinations is small.

If the input sizes are `n`, `m`, and `k`, the number of combinations is `n × m × k`. Therefore, if every combination is traversed, the time required to process them is at least proportional to the number of output elements.

In terms of memory, the `View` itself does not allocate memory proportional to the number of combinations to store them all. Instead, it stores the underlying `Range`s and the Iterator state. The memory used by a processing function or destination `Container` is a separate matter.

## Avoiding Unnecessary Combinations

One advantage of this `View` being lazy is that we can stop processing before completing the entire traversal or use `take` to limit the number of output elements.

```cpp
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> first{1, 2, 3, 4, 5};
    std::vector<int> second{10, 20, 30, 40};

    auto limited =
        std::views::cartesian_product(first, second)
        | std::views::take(5);

    for (auto [a, b] : limited) {
        std::cout << a << ", " << b << '\n';
    }
}
```

In this example, only the first five combinations are traversed, so there is no need to iterate over all 20 combinations.

Note, however, that using `take` limits the number of output elements observed. It does not necessarily reduce the cost of preparing all of the `View`'s internal structures, but it does prevent unnecessary traversal and processing of additional elements.

## Differences Between cartesian_product and zip

Both `cartesian_product` and `zip` accept multiple `Range`s and produce output elements containing multiple components. However, their purposes and behavior are completely different.

Suppose we have the following two collections:

```cpp
std::vector<int> numbers{1, 2, 3};
std::vector<char> letters{'A', 'B', 'C'};
```

`std::views::zip` combines elements at corresponding positions:

```text
(1, A)
(2, B)
(3, C)
```

In contrast, `std::views::cartesian_product` produces every possible combination:

```text
(1, A)
(1, B)
(1, C)
(2, A)
(2, B)
(2, C)
(3, A)
(3, B)
(3, C)
```

The differences can be summarized as follows:

| Feature | `views::zip` | `views::cartesian_product` |
|---|---|---|
| Purpose | Combine elements at corresponding positions | Generate all possible combinations |
| Number of outputs | Usually the length of the shortest `Range` | The product of the sizes of the `Range`s |
| Iteration | Simultaneous and parallel | Nested |
| Use cases | Processing corresponding data | Search spaces and combinations |

In short, if we want to combine the first element of each collection with one another, `zip` is appropriate. If we want every possible selection, we should use `cartesian_product`.

## Converting the Output to a Container

Sometimes we need to store the generated combinations in a `Container` for later use.

`cartesian_product` does not do this itself, but we can convert its output to a `Container` using other tools.

In C++23, we can use `std::ranges::to`:

```cpp
#include <ranges>
#include <utility>
#include <vector>

int main() {
    std::vector<int> first{1, 2};
    std::vector<int> second{10, 20};

    auto combinations =
        std::views::cartesian_product(first, second)
        | std::ranges::to<std::vector>();
}
```

In this example, the output is stored in a `std::vector`. The destination `Container` stores the output values, rather than the temporary references used while iterating over the `View`.

If we do not need to store the results, it is preferable to iterate over the `View` directly to avoid unnecessary memory allocation and data copying.

## Lifetime of the Input Ranges

One important consideration when using `Views` is managing the lifetimes of the objects on which a `View` depends.

When an existing `Container` is passed to `cartesian_product`, the `View` generally observes it through a `ref_view`. Therefore, the original `Container` must remain alive for as long as the `View` is being used.

For example:

```cpp
#include <ranges>
#include <vector>

int main() {
    std::vector<int> numbers{1, 2, 3};
    std::vector<char> letters{'A', 'B'};

    auto product =
        std::views::cartesian_product(numbers, letters);

    // The source containers are still alive here.
}
```

However, if a temporary `Range` is passed to the function, the `views::all` mechanism can store it in an `owning_view`. In that case, the `View` owns the temporary `Range`.

Even so, we should not assume that every `cartesian_product_view` is necessarily independent of external objects. If its inputs are observed by reference, their lifetimes must still be respected.

We must also avoid using an Iterator or Reference obtained from the `View` after the `View` or its underlying objects have been destroyed.

## Important Notes and Common Mistakes

- The number of outputs is the product of the sizes of all input `Range`s and can become very large.
- The last `Range` changes most frequently during iteration.
- Only the first `Range` can be an ordinary `input_range`; the remaining inputs must be `forward_range`s.
- The output generally contains references to the original elements, so modifying it can modify the original data.
- If any input `Range` is empty, the output is also empty.
- Calling the function without arguments produces one empty combination, not zero combinations.
- When using `filter` and `transform`, keep the lazy nature of the Pipeline in mind and avoid unnecessary result storage.
- The original `Container`s must remain alive at least until the `View` is no longer used.
- Using `cartesian_product` to generate all combinations does not mean that the algorithm avoids the combinatorial explosion in the number of combinations.

## Checking Compiler Support

This feature is part of the C++23 standard. To use it, we need a compiler whose standard library implementation supports `cartesian_product`.

We can check for standard library support using the following Feature-test Macro:

```cpp
#include <ranges>

#if defined(__cpp_lib_ranges_cartesian_product) && \
    __cpp_lib_ranges_cartesian_product >= 202207L

// cartesian_product is available

#endif
```

The standardized value of this Macro is `202207L`.

Keep in mind that support for the C++23 language standard and support for all C++23 standard library features do not necessarily arrive at the same time. Therefore, merely enabling the C++23 compiler option does not guarantee that the standard library being used has implemented this feature.

## Summary

`std::views::cartesian_product` is a powerful feature of the C++23 Ranges library that makes it simple and readable to generate the Cartesian product of multiple `Range`s.

Its most important characteristics include:

- Generating every possible combination of elements from multiple `Range`s.
- Supporting an arbitrary number of inputs.
- Producing output lazily without requiring all combinations to be stored.
- Composing with `filter`, `transform`, `take`, and other `Views`.
- Providing combinations as `std::pair` or `std::tuple` elements containing references.
- Supporting different kinds of `Range`s, subject to specific requirements for their categories and iteration capabilities.
- Being useful for generating search spaces, combinatorial testing, parameter experiments, and combinatorics problems.

Ultimately, `cartesian_product` is an appropriate choice when the goal is to examine every possible combination of elements from multiple collections. If we only need to combine elements at corresponding positions, `std::views::zip` is the better choice.

## References

- [cppreference — std::views::cartesian_product](https://en.cppreference.com/w/cpp/ranges/cartesian_product_view)
- [WG21 — P2374R4: views::cartesian_product](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2022/p2374r4.html)
- [cppreference — std::views::zip](https://en.cppreference.com/w/cpp/ranges/zip_view)


---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>