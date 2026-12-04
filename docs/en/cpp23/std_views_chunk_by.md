<div align="center">

[🇺🇸 English](./std_views_chunk_by.md) | [🇮🇷 فارسی](../../fa/cpp23/std_views_chunk_by.md)

</div>

---

# Introduction to `std::views::chunk_by` in C++23

## Introduction

In C++23, `std::views::chunk_by` was added to the standard library so we can split the elements of a `range` into contiguous segments based on a relationship between adjacent elements.

Suppose we have a sequence of numbers:

```cpp
{ 1, 2, 3, 10, 11, 20, 21, 22, 5 }

```

If we want to group adjacent numbers together as long as the difference between them is less than 5, we can use `std::views::chunk_by`. The result will be groups of consecutive elements, not groups of merely similar values.

```text
{ 1, 2, 3 } | { 10, 11 } | { 20, 21, 22 } | { 5 }

```

The key point is that this feature is designed to split a sequence based on the **relationship between each element and the next element**.

## The Problem `chunk_by` Solves

Sometimes we need to group elements of a sequence based on a shared characteristic of adjacent elements. For example:

* Grouping consecutive days with similar weather conditions
* Splitting logs into intervals that have the same severity level
* Detecting ascending or descending runs in a numeric sequence
* Grouping consecutive characters of the same kind
* Splitting data into chunks where a condition holds between neighboring elements

The traditional approach usually requires building a new container for each group or writing a loop with manual group-boundary management. However, `chunk_by` performs this partitioning as a `view`, so elements do not need to be copied to form the groups.

## Difference Between Grouping Adjacent Elements and General Grouping

Understanding this difference is essential for using `chunk_by` properly.

Suppose we have the following sequence:

```cpp
{ 1, 1, 2, 2, 1, 1 }

```

If our condition is that two adjacent elements are equal, the groups will be:

```text
{ 1, 1 } | { 2, 2 } | { 1, 1 }

```

The first and third groups have the same values, but because they are separated from each other in the sequence, `chunk_by` does not merge them.

In fact, `chunk_by` splits a sequence into contiguous segments. Unlike some key-based grouping approaches that place all elements with the same key into a single group even when they appear at different positions, `chunk_by` only groups contiguous neighbors.

## How `chunk_by` Works

The predicate function we pass to `chunk_by` is invoked on two adjacent elements.

If the condition evaluates to `true` for two adjacent elements, those two elements are placed in the same group. As soon as the condition becomes `false`, the current group ends and the next group begins from the second element of that comparison.

For example, with the following sequence:

```cpp
{ 2, 4, 6, 9, 11, 14 }

```

and the condition:

```cpp
[](int a, int b) {
    return b - a <= 2;
}

```

the comparisons proceed as follows:

```text
2 -> 4    true
4 -> 6    true
6 -> 9    false

9 -> 11   true
11 -> 14  false

```

As a result, the groups are:

```text
{ 2, 4, 6 } | { 9, 11 } | { 14 }

```

Note that the predicate compares the current element with the next element. Therefore, the order of the predicate's parameters matters. For example, the condition `b > a` is not the same as `a > b`.

## How to Use `chunk_by`

To use this feature, we need to include the `<ranges>` header.

```cpp
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> numbers{1, 1, 2, 2, 2, 3, 1, 1};

    auto groups = numbers | std::views::chunk_by(
        [](int a, int b) {
            return a == b;
        }
    );

    for (const auto& group : groups) {
        for (int value : group) {
            std::cout << value << ' ';
        }

        std::cout << '\n';
    }
}

```

Output:

```text
1 1
2 2 2
3
1 1

```

In this example, the predicate checks whether two adjacent elements are equal. As long as this condition holds, elements are placed in the same group.

Each outer element of `groups` is a `subrange` of the original range. These subranges refer to the original elements, and creating them does not require copying elements.

## Using the Pipe Syntax

Like many Range Adaptors in the standard library, we can use `chunk_by` with the pipe operator.

```cpp
auto groups = numbers | std::views::chunk_by(
    [](int a, int b) {
        return a == b;
    }
);

```

We can also pass the range and the predicate directly to it:

```cpp
auto groups = std::views::chunk_by(
    numbers,
    [](int a, int b) {
        return a == b;
    }
);

```

Both forms have the same purpose. The pipe form is usually more readable when chaining multiple Range Adaptors together.

## Practical Example: Detecting Ascending Runs

One interesting use of `chunk_by` is splitting a numeric sequence into sections where elements appear in ascending order.

```cpp
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{1, 3, 5, 2, 4, 7, 6, 8, 9};

    auto groups = values | std::views::chunk_by(
        [](int current, int next) {
            return next > current;
        }
    );

    for (const auto& group : groups) {
        for (int value : group) {
            std::cout << value << ' ';
        }

        std::cout << '\n';
    }
}

```

Output:

```text
1 3 5
2 4 7
6 8 9

```

In this example, whenever the next element is greater than the current element, the two remain in the same section. Upon encountering the first failed comparison, the current section ends.

Keep in mind that this example finds contiguous ascending runs; it does not necessarily find the longest increasing subsequence across the entire dataset.

## Practical Example: Grouping Consecutive Characters

Suppose we want to group the characters of a string into contiguous groups based on their type—for example, placing letters and digits into separate groups.

```cpp
#include <cctype>
#include <iostream>
#include <ranges>
#include <string>

int main() {
    std::string text = "aaabbb12345cc!!";

    auto groups = text | std::views::chunk_by(
        [](char a, char b) {
            return std::isalpha(static_cast<unsigned char>(a)) ==
                   std::isalpha(static_cast<unsigned char>(b));
        }
    );

    for (const auto& group : groups) {
        for (char ch : group) {
            std::cout << ch;
        }

        std::cout << '\n';
    }
}

```

Output:

```text
aaabbb
12345
cc
!!

```

In this example, the condition only checks whether both characters fall into the same category according to `std::isalpha()`. Therefore, lowercase and uppercase letters, if present, can end up in the same group.

An important point is that functions like `std::isalpha()` must be called with a value of type `unsigned char` or `EOF`. The explicit cast in the example above prevents undefined behavior for negative `char` values.

## Practical Example: Grouping Records with the Same Key

Suppose we have a collection of records sorted by a field and want to group adjacent records that share the same key.

```cpp
#include <iostream>
#include <ranges>
#include <string>
#include <vector>

struct Record {
    int category;
    std::string name;
};

int main() {
    std::vector<Record> records{
        {1, "Alice"},
        {1, "Bob"},
        {2, "Charlie"},
        {2, "David"},
        {3, "Eve"}
    };

    auto groups = records | std::views::chunk_by(
        [](const Record& a, const Record& b) {
            return a.category == b.category;
        }
    );

    for (const auto& group : groups) {
        std::cout << "Category: " << group.front().category << '\n';

        for (const auto& record : group) {
            std::cout << "  " << record.name << '\n';
        }
    }
}

```

In this example, adjacent records with the same `category` are placed into the same group.

This approach is suitable when records are already sorted by the target field or arranged so that related records sit next to each other. If records with the same key are scattered across different parts of the range, `chunk_by` does not gather them into a single group.

## Difference Between `chunk_by` and `views::chunk`

The Ranges library in C++23 has two features with similar names that serve different purposes.

* `std::views::chunk`: Splits a range into chunks of a fixed size.
* `std::views::chunk_by`: Splits a range into groups of variable size based on a predicate that inspects two adjacent elements.

For example, suppose we have the following data:

```cpp
std::vector<int> values{1, 2, 3, 4, 5, 6, 7};

```

Using `chunk` with size 3:

```cpp
auto groups = values | std::views::chunk(3);

```

The groups will be:

```text
{ 1, 2, 3 } | { 4, 5, 6 } | { 7 }

```

However, using `chunk_by`, we can determine group boundaries based on a property of the data:

```cpp
auto groups = values | std::views::chunk_by(
    [](int a, int b) {
        return b - a == 1;
    }
);

```

In this example, because the difference between all adjacent elements is 1, the entire range ends up in a single group.

Therefore, choosing between the two depends on the problem: if chunk sizes are known in advance, `chunk` is appropriate; if group boundaries must be derived from the relationship between adjacent elements, `chunk_by` is the better choice.

## Range Requirements and Constraints

`std::views::chunk_by` cannot be used on every kind of range.

* The input range must be a `view` or be convertible to a `view`.
* The range must satisfy the `std::ranges::forward_range` concept.
* The predicate must be valid for comparing two adjacent elements and satisfy the conceptual requirements for binary predicates.

The `forward_range` requirement is important because the algorithm needs the ability to traverse the range again to find group boundaries. Therefore, a purely input range (`input_range`) that can only be traversed once is not sufficient for this adaptor.

Also, `chunk_by` does not require the range to be a `common_range` or a `sized_range`. Group sizes can vary, and the predicate is evaluated to determine their boundaries.

## Predicate Behavior and Important Considerations

A predicate is not just a simple function for comparing two values; its behavior directly determines group boundaries. Therefore, we should keep several points in mind when designing it.

### Comparison Direction Matters

In `chunk_by`, the predicate is called with two adjacent elements in the order they appear in the range.

```cpp
[](int a, int b) {
    return b > a;
}

```

This predicate forms ascending runs. If we swap the parameter order, its behavior changes to detecting descending runs.

### The Predicate Should Be Stable and Predictable

It is better for the predicate to be a function without side effects whose result for identical inputs does not change while using the view.

Avoid writing predicates that depend on mutable external variables, time, random state, or side effects. Changing the predicate's result can make group boundaries inconsistent across different traversals.

### The Predicate Is Not Necessarily an Equivalence Relation

Using `chunk_by` does not require the predicate to be an equivalence relation such as equality. The condition can be asymmetric; for example, `b > a` is not a symmetric relation, yet it works well for forming ascending runs.

This is one of the key differences between `chunk_by` and algorithms designed for grouping by key or equivalence relation.

### The Condition Is Only Checked Between Adjacent Elements

For example, if the condition is equality, the algorithm does not compare the first element with all subsequent elements. Only the relationship between neighboring elements determines whether a group continues or ends.

## Lazy Evaluation and View Semantics

One of the key characteristics of `std::views::chunk_by` is that it produces a `view`, not a new container.

This means:

* Elements of the underlying range are not copied.
* Groups are presented as subranges of the original range.
* Creating the view does not mean constructing and storing all groups up front.
* Iterating through the groups triggers predicate evaluation where needed.

For example:

```cpp
auto groups = values | std::views::chunk_by(predicate);

```

At this stage, a view has been constructed, but all groups are not stored in a `std::vector<std::vector<...>>`.

This behavior is useful for processing large datasets because it avoids unnecessary memory allocations and element copies.

Of course, being lazy does not mean computation is free. During iteration, the predicate is executed to determine boundaries, and its cost depends on the complexity of the predicate and how the view is used.

## Modifying the Underlying Range and Iterator Validity

Because `chunk_by` is a view over an underlying range, the lifetime and validity of the underlying range are very important.

The underlying range must remain valid for as long as we use the view and its subranges. In addition, if the underlying range is modified in a way that invalidates iterators or boundaries stored by the view, using the view can become invalid or exhibit unreliable behavior.

In particular, avoid structural modifications to the underlying container—such as operations that relocate elements or invalidate iterators—while using the view.

Modifying element values can also change the predicate's result and therefore alter the logical group boundaries. Thus, during iteration, it is best not to modify data that plays a role in determining group boundaries.

## Accessing Elements of Each Group

Each group we get from `chunk_by` is a subrange. Therefore, we can iterate over it like any other range.

```cpp
for (auto group : groups) {
    for (auto& element : group) {
        // Process each element
    }
}

```

In this example, `group` is a subrange of the underlying data. Copying the small subrange object does not mean copying its elements.

If we want to modify the underlying elements, we can use an appropriate reference; of course, this should be done according to the range type and the program's needs.

Also, if we only need the number of elements in a group, we can use appropriate range operations, though we should not assume that the size of every group is known in advance.

## Time Complexity and Performance Considerations

To split a range into groups, the predicate must be evaluated at the boundaries between adjacent elements. In a typical full traversal, the number of comparisons needed is proportional to the number of elements in the range; that is, for a range with `N` elements, a linear order of comparisons will be required overall.

However, the actual cost depends on:

* The execution cost of the predicate
* The iterator category of the underlying range
* The number of times the view is traversed
* How iterators and subranges are used
* Not mutating data on which the predicate bases its decisions

If the predicate performs heavy calculations, it is better to keep it as simple and inexpensive as possible. Also, if the grouping result is going to be used repeatedly and the underlying data is constant, materializing the result into a container may be a good choice.

## When Not to Use `chunk_by`

Despite how useful this feature is, it is not always the best choice.

* If group sizes are fixed, `std::views::chunk` is a more natural choice.
* If all elements with the same key must be placed in one group even when in non-adjacent positions, `chunk_by` alone is not enough.
* If the range is an `input_range` and not a `forward_range`, this adaptor cannot be used.
* If we need independent groups that own their data, we should store the result in appropriate containers.
* If the predicate is unstable or has side effects, using it can cause difficult and unpredictable behavior.

## Summary

`std::views::chunk_by` in C++23 provides a standard and readable way to split a `range` into contiguous segments based on the relationship between adjacent elements.

The most important point in using it is that the predicate determines whether the next element should stay in the current group or start a new group.

This feature creates a lazy `view` and does not copy elements into a new container. For this reason, it is a practical option for processing sequences, analyzing consecutive data segments, and grouping sorted records.

Finally, keep in mind its main difference from `std::views::chunk`: `chunk` splits by a fixed size, whereas `chunk_by` derives group boundaries from the relationship between adjacent elements.

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>