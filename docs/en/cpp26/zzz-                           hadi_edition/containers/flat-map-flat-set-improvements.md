<div align="center">

[🇺🇸 English](./flat-map-flat-set-improvements.md) | [🇮🇷 فارسی](../../fa/cpp26/flat-map-flat-set-improvements.md)

</div>

---

# **Improvements to&#x20;**`std::flat_map`**&#x20;and&#x20;**`std::flat_set`**&#x20;in C++26**

## **Introduction**

Flat associative containers are a family of C++ standard library containers designed to combine the lookup capabilities of associative containers with the advantages of contiguous storage.

Two important members of this family are:

- `std::flat_map`: Stores a collection of unique keys and their associated mapped values.
- `std::flat_set`: Stores an ordered collection of unique keys.

These containers provide interfaces similar to `std::map` and `std::set`, but their storage models and the performance characteristics of modification operations are significantly different.

Traditional containers such as `std::map` typically store elements in separate nodes organized in a balanced tree. In contrast, flat containers use one or more sequence containers to store their elements.

The core functionality of these containers was standardized in C++23. Subsequent implementation experience and reviews of the standard specification revealed several issues that required clarification and correction. These issues were addressed in the WG21 paper **P3567R2 — flat_meow Fixes**.

The proposed changes were incorporated into the C++26 standardization process and focus on correcting API behavior, improving range operations, refining exception specifications, and clarifying the behavior of special member functions.

Importantly, P3567R2 does not fundamentally change the underlying storage model of flat containers. Instead, it makes their standardized behavior more precise and practical.

## **Understanding the Storage Model**

### **Internal Structure of Flat Associative Containers**

Flat containers use sequence containers to store their elements.

In `std::flat_set`, keys are stored in a single sequence container. In `std::flat_map`, two independent sequence containers are used:

- A container for storing keys (Key Container).
- A container for storing mapped values (Mapped Values Container).

For example, consider the following mapping:

```
std::flat_map<int, std::string> values{
    {10, "Ten"},
    {20, "Twenty"},
    {30, "Thirty"}
};
```

Conceptually, its storage looks like this:

```
Keys Container:
[10, 20, 30]

Values Container:
["Ten", "Twenty", "Thirty"]
```

Both containers are associated through matching indices.

For example:

```
keys[0]   = 10
values[0] = "Ten"

keys[1]   = 20
values[1] = "Twenty"
```

Consequently, the relationship between a key and its mapped value depends on their positions in the two sequences.

This design has several important implications:

- Both containers must always contain the same number of elements.
- The elements in both containers must maintain a consistent ordering.
- Insertions and erasures must be performed consistently across both containers.
- Move and relocation operations must preserve the structural invariants.

### **Underlying Containers**

By default, flat containers typically use `std::vector` as their underlying storage.

However, the standard design allows the underlying container types to be specified through template arguments.

The general template structure of `std::flat_map` is:

```
template<
    class Key,
    class T,
    class Compare = std::less<Key>,
    class KeyContainer = std::vector<Key>,
    class MappedContainer = std::vector<T>
>
class flat_map;
```

With this design, the key and mapped-value sequences can use different underlying container types.

This flexibility allows developers to select storage strategies according to application requirements. However, the selected containers must satisfy the standard requirements for the operations being used.

For example, `std::deque` might be useful in certain scenarios, but not every sequence container should be assumed to support every `flat_map` operation.

### **Key Ordering and Uniqueness**

The containers `std::flat_map` and `std::flat_set` maintain their elements in an order determined by their comparator.

The default comparator is:

```
std::less<Key>
```

Therefore, keys are normally stored in ascending order.

An important detail is that key uniqueness in associative containers is determined by the comparator, not necessarily by `operator==`.

Two keys `a` and `b` are considered equivalent by the container if:

```
!comp(a, b) && !comp(b, a)
```

Consequently, the comparator must establish a valid Strict Weak Ordering.

If the comparator does not provide a consistent ordering, the container's structural assumptions are violated, and lookup and ordering operations can no longer be relied upon.

### **Multi-Key Containers**

In addition to the two primary containers, the standard also provides multi-key variants:

- `std::flat_multimap`
- `std::flat_multiset`

Unlike their unique-key counterparts, these containers allow multiple elements with equivalent keys.

For example, `std::flat_multimap` can be useful when several records belong to the same identifier.

## **Comparison with Traditional map and set Containers**

### **Differences in Data Structures**

`std::map` and `std::set` are typically implemented using balanced trees.

This structure allows elements to be inserted and erased without requiring extensive relocation of other elements.

In contrast, flat containers use sorted sequences. Inserting an element into the middle of a sequence generally requires moving subsequent elements.

| Feature                  | `std::map` and `std::set` | `std::flat_map` and `std::flat_set`     |
| ------------------------ | ------------------------- | --------------------------------------- |
| Typical data structure   | Balanced Tree             | Sorted Sequence                         |
| Storage model            | Node-based                | Sequence-based                          |
| Lookup                   | `O(log N)`                | `O(log N)`                              |
| Single-element insertion | `O(log N)`                | Typically `O(N)`                        |
| Single-element erasure   | `O(log N)`                | Typically `O(N)`                        |
| Sequential traversal     | More limited locality     | Better locality with contiguous storage |
| Memory overhead          | Node and pointer overhead | Typically lower                         |
| Iterator stability       | Higher                    | More limited                            |
| Suitable for             | Frequent modifications    | Frequent lookups                        |

### **Differences in Lookup Complexity**

Both container families provide logarithmic lookup complexity.

In `std::map`, lookup is performed by traversing the tree structure.

In `std::flat_map`, lookup is performed using Binary Search over the sorted keys.

Consequently:

\\[ T\_{\text{lookup}} = O(\log N) \\]

However, identical asymptotic complexity does not imply identical real-world performance.

Because of contiguous storage, flat containers generally provide better Cache Locality.

## **Using flat_map and flat_set**

### **Required Headers**

To use these containers, include their corresponding standard library headers:

```
#include <flat_map>
#include <flat_set>
```

These headers are part of the C++23 standard library.

### **Using flat_map**

The following example creates a mapping from user identifiers to names:

```
#include <flat_map>
#include <iostream>
#include <string>

int main() {
    std::flat_map<int, std::string> users{
        {3, "Charlie"},
        {1, "Alice"},
        {2, "Bob"}
    };

    users[4] = "David";

    if (auto it = users.find(2); it != users.end()) {
        std::cout << it->second << '\n';
    }

    for (const auto& entry : users) {
        std::cout << entry.first << ": "
                  << entry.second << '\n';
    }
}
```

In this example, the initial elements are inserted without requiring manual sorting.

The container establishes the required ordering during construction.

### **Using flat_set**

The following example creates a collection of unique identifiers:

```
#include <flat_set>
#include <iostream>

int main() {
    std::flat_set<int> ids{
        50, 10, 30, 20, 40
    };

    ids.insert(60);
    ids.erase(30);

    for (int id : ids) {
        std::cout << id << '\n';
    }
}
```

Elements are traversed according to the container's comparator.

## **Iterator and Reference Behavior**

### **Iterator Structure in flat_map**

One important difference between `std::flat_map` and `std::map` is their iterator model.

In `std::map`, each element is stored as a pair within the internal data structure:

```
std::pair<const Key, T>
```

However, in `std::flat_map`, keys and mapped values are stored in two independent containers.

Consequently, an iterator must represent two independent sequences as a single logical sequence of key-value pairs.

This design means that `std::flat_map` iterators have proxy-like behavior.

### **Understanding Proxy References**

In a conventional container, dereferencing an iterator typically produces a genuine reference to a stored element.

However, in `std::flat_map`, dereferencing an iterator can produce a Proxy Reference that provides access to the key and mapped value stored in the two separate containers.

For example:

```
#include <flat_map>
#include <iostream>

int main() {
    std::flat_map<int, int> values{
        {1, 100},
        {2, 200}
    };

    auto it = values.begin();

    std::cout << it->first << '\n';
    std::cout << it->second << '\n';
}
```

Accessing `first` and `second` resembles working with `std::map`, but developers must not assume that `*it` is necessarily a genuine `std::pair<Key, T>&`.

This distinction is particularly important in Generic Programming.

For example, code that specifically requires a genuine reference to `std::pair` might not be compatible with `std::flat_map` iterators.

### **Key and Mapped-Value Mutability**

Keys in `std::flat_map` cannot be modified through iterators.

This restriction prevents modifications that could invalidate the container's internal ordering.

In contrast, the mapped value associated with a key can be modified.

For example:

```
#include <flat_map>

int main() {
    std::flat_map<int, int> values{
        {1, 100}
    };

    values.begin()->second = 200;
}
```

This operation modifies the mapped value without changing the ordering of the keys.

If a key needs to be changed, an appropriate structural operation, such as erasing and reinserting the element, must be used.

## **Constructing Containers with Initializer Lists and Ranges**

### **Construction with Initializer Lists**

Flat containers support construction from initializer lists.

```
#include <flat_map>
#include <string>

int main() {
    std::flat_map<int, std::string> status{
        {200, "OK"},
        {404, "Not Found"},
        {500, "Internal Server Error"}
    };
}
```

In this case, the initial input order does not matter. The container sorts the elements according to its comparator.

For duplicate keys in unique-key containers, developers should not assume which element will be retained without checking the constructor overload and its corresponding standard specification.

If duplicate keys are possible, it is better to implement the desired selection policy explicitly.

### **Construction from Iterator Ranges**

Construction from iterator ranges is also supported.

```
#include <flat_set>
#include <vector>

int main() {
    std::vector<int> input{
        8, 3, 5, 3, 1
    };

    std::flat_set<int> values(
        input.begin(),
        input.end()
    );
}
```

This approach is useful when data is received from another container.

### **Using Ranges in C++23**

With the introduction of Range capabilities in C++23, constructing and inserting elements from ranges has become increasingly important.

For example:

```
#include <flat_set>
#include <vector>

int main() {
    std::vector<int> input{
        10, 20, 30, 40
    };

    std::flat_set<int> values;

    values.insert_range(input);
}
```

The `insert_range` operation allows a collection of elements to be inserted at once.

However, if the input range is not sorted, the container must perform the necessary sorting and merging operations.

This behavior is one of the areas addressed by P3567R2.

## **Performance and Cache Locality**

### **Benefits of Contiguous Storage**

One of the main motivations behind flat containers is improved processor cache utilization.

In Node-based containers, each node is typically connected to other nodes through pointers.

This structure can cause accesses to different elements to involve scattered memory locations.

In contrast, `std::flat_map` and `std::flat_set` use `std::vector` by default.

As a result, elements are stored more compactly in memory.

Potential benefits include:

- Reduced Pointer Chasing
- Better Cache Line utilization
- Improved Sequential Access
- Lower memory overhead
- Better traversal performance for large collections

However, these benefits depend on the workload and data size and should be evaluated through realistic benchmarks.

### **Binary Search Performance**

Lookup operations in flat containers are generally performed using Binary Search.

For a collection containing `N` elements, the required number of comparisons is logarithmic:

\\[ O(\log N) \\]

This algorithm is highly efficient in terms of comparison count.

However, Binary Search does not access memory sequentially and can still produce Cache Misses in large collections.

Therefore, better Cache Locality compared with tree-based containers does not mean that Cache Miss costs are eliminated entirely.

### **Insertion and Erasure Costs**

In flat containers, inserting an element into the middle of a sequence generally requires moving subsequent elements.

For example:

```
Before:
[10, 20, 30, 40, 50]

Insert 25:

After:
[10, 20, 25, 30, 40, 50]
```

Several elements must be relocated during this operation.

Consequently, single-element insertion and erasure typically have linear complexity:

\\[ O(N) \\]

In `std::flat_map`, this becomes more complicated because both the key and mapped-value containers must remain synchronized.

As a result, single-element insertions and erasures can become expensive in workloads with frequent modifications.

## **Managing Invalidation**

### **Iterator Behavior**

One of the most important considerations when using flat containers is Iterator Invalidation.

In containers that use `std::vector`, insertion operations can trigger Reallocation.

When this happens, the previous storage is released and the elements are transferred to a new memory location.

As a result, previously obtained iterators, pointers, and references may become invalid.

Even without Reallocation, inserting or erasing elements in the middle of a sequence can change the positions of existing elements.

This issue applies to both the key and mapped-value containers in `std::flat_map`.

### **Comparison with std::map**

In `std::map`, inserting an element generally does not invalidate existing iterators or references.

Erasing an element typically invalidates only iterators and references associated with the erased element.

`std::flat_map` does not provide the same level of stability.

Therefore, if an application needs to retain iterators or references over extended periods, container selection requires additional consideration.

### **An Important Note About Underlying Containers**

Invalidation behavior does not depend exclusively on the flat container itself. The type of its underlying containers also matters.

For example, using a sequence container with different memory-management characteristics can change certain invalidation details.

Therefore, when selecting an underlying container, developers should consider the standard requirements, operation semantics, and actual application needs.

## **P3567R2 Improvements in C++26**

### **Introducing the Paper**

The paper **P3567R2 — flat_meow Fixes** proposes a collection of corrections for standard flat containers.

This paper addresses several issues identified in the earlier P2767R2 proposal.

Its main areas of focus include:

- Correcting `insert_range` behavior
- Adding overloads based on `sorted_unique`
- Adding overloads based on `sorted_equivalent`
- Correcting the exception specification of `swap`
- Clarifying the behavior of special member functions
- Improving element transfer behavior in range operations

Rather than changing the fundamental container design, these changes address existing problems in the API and standard wording.

### **Correcting LWG 4000**

One of the important issues addressed by this paper is LWG 4000.

This issue concerns the Effects specification of `flat_map::insert_range`.

The previous wording did not correctly specify how input elements should be traversed and transferred into the two independent containers.

More specifically, using `const auto&` in the previous specification was not suitable for expressing the intended transfer of elements into separate containers.

This could prevent the expected element-transfer behavior from being properly specified.

P3567R2 corrects the specification so that input elements are processed more appropriately.

Conceptually, the corrected operation involves the following steps:

- Traversing the input elements using `ranges::for_each`
- Extracting the key and mapped value from each element
- Transferring the elements into their corresponding containers
- Sorting the new elements according to the comparator
- Merging the new elements with the existing elements
- Removing duplicate keys in unique-key containers

This correction is particularly important for using Move Semantics with input ranges.

### **Adding insert_range with sorted_unique**

One of the important changes in P3567R2 is the addition of overloads that directly support inserting sorted and unique ranges.

Before this correction, the range-based interface was incomplete for this scenario.

For unique-key containers, the new overload uses `std::sorted_unique_t`.

For multi-key containers, `std::sorted_equivalent_t` is used.

The following example demonstrates its usage with `std::flat_set`:

```
#include <flat_set>
#include <vector>

int main() {
    std::vector<int> sorted_values{
        1, 3, 5, 7, 9
    };

    std::flat_set<int> values;

    values.insert_range(
        std::sorted_unique,
        sorted_values
    );
}
```

In this example, the input is already sorted and unique.

The container can therefore use this information to perform the operation more efficiently.

### **Using the Feature with flat_map**

The same capability is also available for `std::flat_map`.

```
#include <flat_map>
#include <utility>
#include <vector>

int main() {
    std::vector<std::pair<int, int>> entries{
        {1, 100},
        {3, 300},
        {5, 500}
    };

    std::flat_map<int, int> values;

    values.insert_range(
        std::sorted_unique,
        entries
    );
}
```

An important detail is that ordering must be determined by the keys and the container's comparator.

The tag does not perform sorting. Instead, it represents a contract about the state of the input range.

If the input is not actually sorted and unique, using this overload is invalid.

### **Correcting flat_set::insert_range**

Another important correction in the paper concerns how elements are transferred by `std::flat_set::insert_range`.

The previous specification used `const auto&`, which could restrict element transfer.

The revised specification uses Forwarding References and `std::forward`.

This change allows elements to be moved instead of copied when the input type and value category permit it.

This is particularly important for types with expensive copy operations or move-only types.

However, actual move behavior still depends on the capabilities of the element type and the input range's value category.

### **Correcting noexcept in swap**

Another issue concerned the `swap` specification for flat containers.

In the previous version, `swap` was specified without a conditional `noexcept`.

This could become problematic when swapping the underlying containers or comparator could potentially throw an exception.

For example, if `swap` is called inside a `noexcept` function and an exception is propagated, the program encounters `std::terminate`.

P3567R2 changes the `swap` specification to use Conditional `noexcept`.

For `std::flat_map`, the condition checks whether the following components are nothrow-swappable:

- The key container
- The mapped-value container
- The comparator

For `std::flat_set`, the underlying container and comparator are also included in the condition.

As a result, the `noexcept` status becomes more consistent with the actual capabilities of the internal components.

This correction is particularly important for Generic Programming and template library design.

### **Correcting Special Member Functions**

One important topic in P3567R2 is the behavior of special member functions when exceptions occur.

In flat containers, two internal containers must always maintain shared structural invariants.

For example, in `std::flat_map`:

- The number of keys and mapped values must be equal.
- The key ordering must remain valid.
- The association between key and mapped-value indices must be preserved.

If a Move Constructor or Move Assignment operation throws an exception while transferring elements, the internal state of the source or destination container could become invalid.

P3567R2 specifies that if these operations exit by throwing an exception, the structural invariants of the relevant argument objects must be restored.

This is particularly important for move operations because both the destination and source objects must remain structurally valid.

Restoring invariants does not necessarily mean preserving all elements.

Under certain circumstances, clearing a container may be used as a way to restore a valid state.

Therefore, this correction should not be confused with the Strong Exception Guarantee.

### **Feature-Test Macros**

The following feature-test macros are used to detect capabilities related to flat containers:

```
__cpp_lib_flat_map
__cpp_lib_flat_set
```

The value associated with the P3567R2 improvements is:

```
202511L
```

The following code can be used to check library support:

```
#include <version>

#if defined(__cpp_lib_flat_map) && \
    __cpp_lib_flat_map >= 202511L

// P3567R2 flat_map updates are available

#endif

#if defined(__cpp_lib_flat_set) && \
    __cpp_lib_flat_set >= 202511L

// P3567R2 flat_set updates are available

#endif
```

Note that feature-test macros indicate standard library capabilities, not merely compiler support for the language.

Additionally, an implementation may provide these corrections as Defect Reports in older language modes.

## **Practical Applications and Container Selection**

### **Suitable for Read-Heavy Workloads**

Flat containers can be a good choice for workloads where the number of lookups is significantly higher than the number of modifications.

Practical examples include:

- Application configuration tables
- Read-only indexes
- Identifier-to-information mappings
- Fixed or nearly fixed collections
- Metadata loaded during application startup
- Data that is periodically rebuilt

In these applications, the initial sorting cost can be justified by the large number of subsequent lookup operations.

### **Unsuitable for Mutation-Heavy Workloads**

If an application frequently inserts and erases elements, `std::map` and `std::set` may be better choices.

The primary reason is the cost of relocating elements in flat containers.

Additionally, if iterators and references must remain valid throughout extended periods, Node-based structures provide an important advantage.

### **Batch Construction and Initial Sorting**

One of the most effective ways to use flat containers is through batch construction.

In this approach, data is first collected in a temporary container, then sorted and deduplicated before being transferred into the flat container.

Example:

```
#include <algorithm>
#include <flat_map>
#include <ranges>
#include <utility>
#include <vector>

int main() {
    std::vector<std::pair<int, int>> data{
        {5, 500},
        {1, 100},
        {3, 300}
    };

    std::ranges::sort(
        data,
        {},
        &std::pair<int, int>::first
    );

    auto last = std::ranges::unique(
        data,
        {},
        &std::pair<int, int>::first
    ).begin();

    data.erase(last, data.end());

    std::flat_map<int, int> index;

    index.insert_range(
        std::sorted_unique,
        data
    );
}
```

In this example, the data is first sorted by key.

Duplicate keys are then removed, and the resulting range is inserted into the container using `sorted_unique`.

In real-world applications, the policy for selecting a mapped value when duplicate keys exist should also be explicitly defined.

### **Using a Custom Comparator**

When using a custom comparator, the input must be sorted according to that comparator.

For example:

```
#include <flat_set>
#include <functional>
#include <vector>

int main() {
    std::vector<int> values{
        9, 7, 5, 3, 1
    };

    std::flat_set<int, std::greater<>> result;

    result.insert_range(
        std::sorted_unique,
        values
    );
}
```

In this example, descending order is specified through the comparator.

Therefore, using `sorted_unique` is valid only when the input is sorted and unique according to that same ordering.

## **Limitations and Common Mistakes**

### **Incorrect Assumptions About Iterator Stability**

The iterator stability of `std::map` must not be assumed to apply to `std::flat_map`.

Insertion and erasure operations may relocate elements or trigger Reallocation.

Therefore, previous iterators and references should not be used after modifying operations without checking the applicable standard guarantees.

### **Incorrect Use of sorted_unique**

Using `std::sorted_unique` does not request the container to sort the input.

The tag declares that the input is already sorted and unique.

If this condition is not satisfied, developers should not expect the container to detect or correct the problem.

### **Incorrect Assumptions About Genuine References**

In `std::flat_map`, developers should not assume that dereferencing an iterator always produces a genuine reference to `std::pair`.

Proxy References are part of the container's design.

This distinction is important when writing Generic Code, templates, and algorithms that require specific reference types.

### **Ignoring Insertion Costs**

The `O(log N)` lookup complexity must not be confused with insertion complexity.

Insertion and erasure in the middle of a sequence are typically `O(N)`.

If a workload involves frequent modifications, the actual performance cost should be measured.

### **Confusing Exception Safety with Data Preservation**

The P3567R2 corrections focus on maintaining valid container invariants.

This does not necessarily mean that all elements are preserved after an exception.

Consequently, error-recovery logic should not rely on the assumption that all data remains available.

## **Final Container Selection Guide**

Choosing between flat and Node-based containers should be based on the application's actual usage patterns.

| Application Requirement             | Recommended Choice                          |
| ----------------------------------- | ------------------------------------------- |
| Frequent lookups                    | `std::flat_map` / `std::flat_set`           |
| Fast sequential traversal           | Flat containers                             |
| Better Cache Locality               | Generally flat containers                   |
| Frequent insertions and erasures    | `std::map` / `std::set`                     |
| Greater Iterator Stability          | Generally `std::map` / `std::set`           |
| Batch construction from sorted data | Flat containers                             |
| Storing duplicate keys              | `std::flat_multimap` / `std::flat_multiset` |

Neither option is universally optimal.

Data size, key type, comparator cost, allocator, underlying container type, and the ratio of read operations to write operations can all affect the result.

For this reason, benchmarking with the application's actual data and access patterns remains essential.

## **Summary**

The containers `std::flat_map` and `std::flat_set` are important additions to the C++23 standard library. By using sequence-based storage, they provide logarithmic lookup complexity and better cache utilization in many workloads.

However, insertion and erasure in the middle of a sequence are typically linear operations, and iterator and reference stability is more limited than in Node-based containers.

The P3567R2 paper introduces several important corrections as part of the C++26 standardization process:

- Correcting the specification of `flat_map::insert_range`
- Adding `insert_range` overloads using `sorted_unique`
- Adding `insert_range` overloads using `sorted_equivalent`
- Improving Move Semantics in `flat_set::insert_range`
- Correcting Conditional `noexcept` in `swap`
- Clarifying the behavior of Special Member Functions when exceptions occur
- Improving the guarantees for preserving structural invariants

Ultimately, flat containers are excellent choices when applications perform frequent lookups and relatively few modifications.

However, for Mutation-heavy workloads or applications that require stable iterators and references, `std::map` and `std::set` remain important and often more suitable alternatives.

## **References and Standardization Resources**

- [P3567R2 — flat_meow Fixes](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3567r2.html?utm_source=chatgpt.com)
- [P2767R2 — flat_map/flat_set omnibus](https://wg21.link/p2767r2?utm_source=chatgpt.com)
- [LWG 4000 — flat_map::insert_range's Effects is not quite right](https://wg21.link/lwg4000?utm_source=chatgpt.com)
- [cppreference — std::flat_map](https://en.cppreference.com/w/cpp/container/flat_map?utm_source=chatgpt.com)
- [cppreference — std::flat_set](https://en.cppreference.com/w/cpp/container/flat_set?utm_source=chatgpt.com)

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>