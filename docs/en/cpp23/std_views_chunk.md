<div align="center">

[🇺🇸 English](./std_views_chunk.md) | [🇮🇷 فارسی](../../fa/cpp23/std_views_chunk.md)

</div>

---

# Introduction to std::views::chunk in C++23

## Introduction

In C++ programming, it is sometimes necessary to divide a sequence of elements into sections of a specified size. For example, we might want to process the elements of a `std::vector` in groups of four, split input data into smaller batches, or divide a sequence into consecutive parts for batch processing.

The traditional approach usually involves writing a loop, tracking the starting index of each section, calculating its end, and handling the final incomplete section. This approach is still valid, but in many cases the same logic can be expressed more declaratively and compositionally using the `Ranges` facilities introduced in C++23.

The `std::views::chunk` view, introduced in the C++23 standard, divides a sequence into consecutive, non-overlapping groups of a specified size. The result is a `view` of `view`s. In other words, instead of creating and copying several new containers, it provides ranges referring to sections of the original elements.

## The Problem std::views::chunk Solves

Suppose we have the following sequence:

```cpp
std::vector<int> values{
    10, 20, 30, 40, 50, 60, 70, 80, 90, 100
};
```

If we want to arrange the elements into groups of three, the conceptual result is:

```text
[10, 20, 30]
[40, 50, 60]
[70, 80, 90]
[100]
```

The important point is that the last group is not discarded, even if it contains fewer elements than the requested size. Therefore, `chunk` places every element in the range into a group exactly once and preserves the original order.

With manual approaches, a separate condition is often needed for the last group to prevent out-of-range access. `std::views::chunk` handles these details, allowing the code to focus on the logic for processing each group.

## Introducing std::views::chunk

The `std::views::chunk` facility is part of the standard library's `Ranges` library in C++23. It divides a range into consecutive subranges, each containing at most the specified number of elements.

The basic usage looks like this:

```cpp
auto chunks = values | std::views::chunk(3);
```

In this expression, `values` is the input range and `3` is the size of each group. Each iteration over `chunks` provides a subrange containing up to three elements.

The function-call form can also be used:

```cpp
auto chunks = std::views::chunk(values, 3);
```

Both forms produce conceptually equivalent results. The pipe form is usually more consistent with the `Ranges` programming style and is more readable when several views are chained together.

## Iterating Over Groups and Elements

The range produced by `chunk` has a two-level iteration structure: first, the groups are traversed, and then the elements within each group.

```cpp
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{
        10, 20, 30, 40, 50, 60, 70, 80, 90, 100
    };

    for (auto chunk : values | std::views::chunk(3)) {
        for (int value : chunk) {
            std::cout << value << ' ';
        }

        std::cout << '\n';
    }
}
```

Output:

```text
10 20 30
40 50 60
70 80 90
100
```

The outer loop receives one group at a time. The inner loop iterates over the elements of that group. This structure preserves the desired order without requiring us to calculate the starting and ending indices of each group manually.

### Accessing the Group Index

`chunk` does not return a group index as part of its elements. If the group index is needed for the program's logic, it can be maintained separately:

```cpp
std::size_t chunkIndex = 0;

for (auto chunk : values | std::views::chunk(3)) {
    std::cout << "Chunk " << chunkIndex++ << ": ";

    for (int value : chunk) {
        std::cout << value << ' ';
    }

    std::cout << '\n';
}
```

This approach is useful when we want to number the groups, assign an identifier to each group, or record a separate processing report for each one.

## Group Size and the Final Incomplete Group

The argument passed to `chunk` must be a positive value. Zero or a negative value is not a valid group size, so the precondition that the group size be positive must be satisfied.

If the number of elements in the range is not divisible by the group size, the final group will be smaller than the preceding groups.

For example:

```cpp
std::vector<int> values{1, 2, 3, 4, 5, 6, 7, 8};

for (auto chunk : values | std::views::chunk(3)) {
    for (int value : chunk) {
        std::cout << value << ' ';
    }

    std::cout << '\n';
}
```

Output:

```text
1 2 3
4 5 6
7 8
```

The behavior of `chunk` is not to produce only complete groups. Instead, it covers every element in the range and creates the final group using the remaining elements.

Therefore, if your algorithm can process only complete groups, you must check whether each group is complete in your program's logic. You should not assume that every group produced has exactly the requested size.

## The Nature of a View and Lazy Evaluation

One of the most important points about `std::views::chunk` is that its result is a `view`, not an independent container.

In the usual case, creating a view does not copy the input elements into new containers. Instead, the view provides subranges of the original range during iteration. As a result, creating it is generally inexpensive and avoids allocating memory to store separate copies of the elements.

```cpp
auto chunks = values | std::views::chunk(3);
```

This expression does not, by itself, iterate over and materialize all the groups. Elements are accessed as the relevant part of the range is traversed. This behavior is part of the lazy evaluation model used by `Ranges`.

However, laziness does not mean that every operation on a view is necessarily free. The cost of iteration depends on the type of the input range, the operations being performed, and the standard library implementation.

### Observing Changes to the Original Range

Because the groups refer to elements in the original range, modifying elements through a group can also modify the corresponding elements in the original container. This depends on the reference type and whether the range is writable.

```cpp
std::vector<int> values{1, 2, 3, 4, 5, 6};

auto chunks = values | std::views::chunk(2);

for (auto chunk : chunks) {
    for (int& value : chunk) {
        value *= 10;
    }
}
```

After executing the code, `values` contains:

```text
10, 20, 30, 40, 50, 60
```

In this example, `chunk` does not create independent copies of the elements. The `value` variable is a reference to an original element, so modifying it directly affects `values`.

If you only intend to read the elements, you can use `const` or obtain the elements through const references:

```cpp
for (auto chunk : values | std::views::chunk(2)) {
    for (const int& value : chunk) {
        std::cout << value << ' ';
    }
}
```

## Input Range Requirements

`std::views::chunk` is designed for ranges that satisfy at least the `input_range` concept. However, the type of the input range affects the iteration capabilities of the resulting view.

A `forward_range` supports multiple passes and allows independent iterator states to be maintained. In contrast, an `input_range` may be suitable for only a single pass. Therefore, you should not assume that every result of `chunk`, regardless of the input range type, supports multiple passes or random access.

### The Difference Between Forward Range and Input Range

A `forward_range` supports forward iteration with multiple independent iterators. This allows an algorithm to traverse a range more than once when necessary.

An `input_range`, on the other hand, provides only the minimum capabilities required to read elements sequentially. For example, a range backed by a sequential input source may be traversable only once.

`chunk` is designed to work with the capabilities of its input range. Consequently, you should not assume that its output is a two-dimensional container with all the capabilities of a `std::vector<std::vector<T>>` merely because it has the appearance of a collection of groups.

## Combining with Other Views

One of the main advantages of `std::views::chunk` is that it can be combined with other adaptors in the `Ranges` library. These combinations allow us to express different data transformation and filtering steps without creating temporary containers.

### Combining with std::views::filter

Suppose we first want to select only even numbers and then arrange them into groups of three:

```cpp
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{
        1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12
    };

    auto result = values
        | std::views::filter([](int value) {
              return value % 2 == 0;
          })
        | std::views::chunk(3);

    for (auto chunk : result) {
        for (int value : chunk) {
            std::cout << value << ' ';
        }

        std::cout << '\n';
    }
}
```

Output:

```text
2 4 6
8 10 12
```

Here, `filter` first removes the unwanted elements, and then `chunk` divides the resulting sequence into groups. Therefore, the group sizes are determined by the number of elements remaining after filtering, not by the positions of the elements in the original range.

### Combining with std::views::transform

Each element can be transformed before grouping:

```cpp
std::vector<int> values{1, 2, 3, 4, 5, 6};

auto result = values
    | std::views::transform([](int value) {
          return value * value;
      })
    | std::views::chunk(2);

for (auto chunk : result) {
    for (int value : chunk) {
        std::cout << value << ' ';
    }

    std::cout << '\n';
}
```

Output:

```text
1 4
9 16
25 36
```

In this example, each element is first squared, and the transformed values are then placed into groups of two. The order of the adaptors matters because `chunk` groups the sequence produced by the preceding steps.

### Combining with std::views::take

To limit the number of elements that enter the grouping process, we can use `take`:

```cpp
std::vector<int> values{
    1, 2, 3, 4, 5, 6, 7, 8, 9, 10
};

auto result = values
    | std::views::take(7)
    | std::views::chunk(3);
```

The resulting groups are:

```text
1 2 3
4 5 6
7
```

In this case, only the first seven elements are included in the range, and that range is then divided into groups of three.

### How the Order of View Composition Matters

The order of operations in a view pipeline can change the result. For example, applying `filter` before `chunk` determines the number of elements in each group based on the elements that pass the filter. However, if grouping is performed first and filtering is then applied to the elements of each group, the group structure is preserved, and some groups may become smaller or even empty after filtering, depending on how the transformation and the range being traversed are handled.

Therefore, when combining adaptors, first determine whether grouping should be based on the original sequence or on the sequence produced after filtering or transformation.

## Practical Applications

### Batch Processing

A common use of `chunk` is dividing large amounts of data into smaller batches. For example, we might want to send identifiers to a service in batches of 100 or process a specified number of records at a time.

```cpp
std::vector<int> recordIds = /* ... */;

for (auto batch : recordIds | std::views::chunk(100)) {
    processBatch(batch);
}
```

In this example, `processBatch` must accept a range compatible with the type of group produced. It must also be able to handle the final batch when it contains fewer than 100 elements.

### Processing Pixels or Multi-Channel Data

If image data is stored as a flat sequence and each pixel consists of three consecutive values representing color channels, groups of three can be used to traverse the data structure:

```cpp
std::vector<unsigned char> rgbData{
    255, 0, 0,
    0, 255, 0,
    0, 0, 255
};

for (auto pixel : rgbData | std::views::chunk(3)) {
    // Process one RGB pixel
}
```

In this example, each group represents one RGB pixel. However, this approach is correct only when the number of data elements is consistent with the expected structure. If the number of elements is not a multiple of three, the final group will be incomplete and the program must handle it.

### Dividing Work Across Processing Stages

In a data-processing pipeline, we can first filter or transform the data and then divide the output into smaller groups. This is useful for batch processing, but `chunk` itself does not perform parallelization. If the groups are to be processed by separate threads, thread coordination, safe access to the data, and management of the range's lifetime remain the program's responsibility.

## Differences Between chunk and Similar Facilities

The `Ranges` library provides several facilities that may initially look similar to `chunk`, but their purposes and behaviors differ.

### Comparison with std::views::chunk_by

The `std::views::chunk_by` facility, also introduced in C++23, groups adjacent elements according to a predicate. With this facility, the group size is not specified in advance; the predicate's result determines where group boundaries occur.

For example:

```cpp
std::vector<int> values{1, 3, 5, 2, 4, 7, 9, 8};

auto groups = values
    | std::views::chunk_by([](int left, int right) {
          return left % 2 == right % 2;
      });
```

In this example, adjacent elements remain in the same group as long as they have the same parity. The conceptual result is:

```text
[1, 3, 5]
[2, 4]
[7, 9]
[8]
```

The main difference between these two facilities is their grouping criterion:

- `chunk` creates groups based on a fixed size.
- `chunk_by` creates groups based on a relationship between adjacent elements.

### Comparison with std::views::slide

The `std::views::slide` facility, introduced in C++23, produces windows of a specified size. As it moves through the range, the windows typically advance by one element and overlap with one another.

For example, if the window size is three, the conceptual result for the following sequence is:

```text
[1, 2, 3]
[2, 3, 4]
[3, 4, 5]
[4, 5, 6]
```

By contrast, `chunk(3)` produces the following groups for the same sequence:

```text
[1, 2, 3]
[4, 5, 6]
```

Therefore, `slide` is suitable for analyzing moving windows, such as calculating a moving average or examining overlapping subsequences. `chunk`, on the other hand, is designed to divide a sequence into independent, non-overlapping sections.

### Comparison with Manual Splitting and Nested Containers

Another way to group elements is to create a `std::vector<std::vector<T>>` or a similar container. This approach is appropriate when you need independent ownership of the groups, persistent storage, or the ability to resize and move them independently.

However, `std::views::chunk` usually provides only views into the original range and does not, by itself, copy the data into separate containers. Therefore, the choice between these approaches depends on the program's requirements:

- If you only need to iterate over consecutive groups, `chunk` is a simple and inexpensive choice.
- If each group must be stored independently of the original range, you should materialize the groups into an appropriate container.
- If the groups must remain valid after the original range is modified or destroyed, a view is not a suitable choice for long-term storage.

## Limitations and Important Considerations

### View Validity and the Lifetime of the Original Range

A view produced by `chunk` generally depends on the original range. If the original range is destroyed, iterators or views that depend on it may become dangling.

For example, you should not create a view from a local container and then keep it for use after that container's lifetime has ended.

```cpp
auto makeChunks() {
    std::vector<int> values{1, 2, 3, 4, 5, 6};

    return values | std::views::chunk(2);
}
```

In this example, the local container `values` is destroyed when the function returns. Consequently, the returned view can no longer access its elements validly.

If the result must be independent of the original range's lifetime, you should keep the data in an owner with an appropriate lifetime or store the grouped result in an independent container.

### Modifying the Structure of the Original Range

Modifying the values of elements in the original range can be observed through the groups, provided the references remain valid. However, operations that change the container's structure, such as adding or removing elements from a `std::vector`, may invalidate iterators and references.

After such modifications, you should not use previously obtained views or iterators without checking the invalidation rules of the container.

### Do Not Assume Random Access

The type of the resulting view and the capabilities of its iterators depend on the properties of the input range. If the input range is not a `random_access_range`, you should not expect groups or elements to be accessible through random indexing with constant-time complexity.

Even if the input range provides stronger capabilities, it is better to rely only on the capabilities guaranteed by the standard contracts of the types being used, rather than on behavior observed in a particular implementation.

### The Final Group May Be Incomplete

A common mistake is to assume that all groups have the same size. This assumption is correct only when the number of elements in the range is divisible by the group size.

If the processing function for each group requires a fixed number of elements, you must check the group size or prepare the data appropriately before grouping it.

### The Group Size Must Be Valid

The group size must be positive. Zero is not a valid size for grouping. Therefore, if the size is obtained from user input or runtime configuration, validate it before creating the view.

```cpp
std::size_t chunkSize = getChunkSize();

if (chunkSize == 0) {
    throw std::invalid_argument("Chunk size must be positive");
}

auto chunks = values | std::views::chunk(chunkSize);
```

In this example, the input is validated before the view is created, ensuring that the positive-size precondition is satisfied.

### Copying a Group Is Not the Same as Copying Its Elements

In the following loop:

```cpp
for (auto chunk : values | std::views::chunk(3)) {
    // Use chunk
}
```

The `chunk` variable receives the view corresponding to the group. This does not mean that all elements in that group are copied. If you need independent copies of the elements, you must explicitly place them into a new container.

## Converting Groups into Independent Containers

If you need independent data rather than a view, you can copy the elements of each group into a new container:

```cpp
#include <ranges>
#include <vector>

std::vector<int> values{1, 2, 3, 4, 5, 6, 7};

std::vector<std::vector<int>> result;

for (auto chunk : values | std::views::chunk(3)) {
    result.emplace_back(chunk.begin(), chunk.end());
}
```

Now, `result` is an independent `std::vector<std::vector<int>>`. The elements of each group are stored in the memory owned by the inner containers, and their lifetime no longer depends on `values`.

However, this approach incurs memory allocation and element-copying costs. If you only intend to iterate over and process the groups, keeping the view is usually more suitable than creating nested containers.

## Performance Considerations

`std::views::chunk` does not, by itself, create a new container to store all the groups and their elements. Therefore, it can avoid unnecessary copying and memory allocation. However, this does not mean that all operations on it have the same time complexity in every situation.

Iteration cost depends on the type of the input range and the capabilities of its iterators. In addition, preceding adaptors in a pipeline, such as `filter` or `transform`, may introduce computational costs during iteration.

For performance-sensitive applications, consider the following:

- Avoid materializing groups into separate containers when you do not actually need independent ownership.
- If the number of groups or their sizes matter to the algorithm, examine the complexity of the operations being used in the context of the range type.
- Do not keep a view after the lifetime of the original range has ended.
- If the groups are to be processed in parallel, make an explicit decision about concurrent access safety and data ownership.
- Avoid assuming that all ranges support random access or multiple passes.

## Compiler Support and the Standard Version

`std::views::chunk` is a standard library feature introduced in C++23. Therefore, using it requires both a compiler that supports C++23 and a standard library implementation that provides this feature.

Enabling the C++23 language mode alone does not guarantee that the installed standard library version implements all C++23 library features. In real-world projects, check the support status of both the compiler and the standard library implementation being used.

The required header for this facility is `<ranges>`:

```cpp
#include <ranges>
```

For the examples in this document that use `std::vector`, console output, or exceptions, the corresponding headers must also be included.

## Summary

The `std::views::chunk` facility in C++23 provides a standard, declarative way to divide a range into consecutive, non-overlapping groups containing at most a specified number of elements.

The most important points about this facility are:

- `chunk` produces a view of groups and generally does not copy elements into separate containers.
- The final group may be smaller than the requested size and is not discarded.
- The group size must be positive.
- The iteration capabilities of the resulting view depend on the type of the input range.
- This facility can be combined with adaptors such as `filter`, `transform`, and `take`.
- Unlike `chunk_by`, `chunk` uses a fixed size as its grouping criterion.
- Unlike `slide`, the groups produced by `chunk` do not overlap.
- The lifetime of the view depends on the original range, so dangling views and iterator invalidation must be avoided.

Overall, whenever the goal is to divide a sequence into consecutive groups of a specified size without needing independent copies of the data, `std::views::chunk` can be a readable and suitable solution in a `Ranges`-based design.

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>