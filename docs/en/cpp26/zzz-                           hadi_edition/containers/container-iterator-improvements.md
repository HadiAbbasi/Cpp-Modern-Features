<div align="center">

[🇺🇸 English](./container-iterator-improvements.md) | [🇮🇷 فارسی](../../fa/cpp26/container-iterator-improvements.md)

</div>

---

# **Container, Iterator, and Range Improvements in C++26**

## **Introduction**

C++26 introduces a collection of important improvements across different parts of the standard library. Their primary goals are to increase flexibility, improve type safety, eliminate unnecessary costs, correct inconsistent behavior, and provide better support for generic programming.

A significant portion of these changes directly concerns containers, iterators, and ranges—the foundational components on which many standard algorithms, data structures, and higher-level libraries are built.

The importance of these improvements goes beyond adding a few new functions or overloads. Some address problems that arise in real-world projects when combining templates, concepts, smart pointers, and range-based algorithms.

For example:

- Supporting different types for searching, inserting, and erasing elements in associative containers without constructing temporary `key_type` objects.
- Enabling direct use of `std::weak_ptr` as a key in unordered containers.
- Correcting the conversion behavior of `std::basic_const_iterator` and improving iterator interoperability.
- Removing unnecessary restrictions from concepts related to indirect invocation.
- Enabling `std::optional` to behave as a range containing zero or one element.
- Adding bounds-checked element access to `std::span` through `at()`.
- Giving `std::ignore` a well-defined type and correcting several flat-container issues.

This article examines these changes from the perspectives of library design, practical usage, their impact on generic programming, and implementation considerations.

## **Standardization Proposals**

The changes discussed in this article were primarily introduced through various WG21 proposals submitted to the C++ standardization committee.

| Proposal | Main topic                                                                              |
| -------- | --------------------------------------------------------------------------------------- |
| P2363R5  | Completing heterogeneous overloads in associative containers                            |
| P1901R2  | Using `std::weak_ptr` in unordered containers                                           |
| P2836R1  | Correcting the convertibility of `std::basic_const_iterator`                            |
| P2997R1  | Removing an unnecessary common-reference requirement from indirectly invocable concepts |
| P3349R0  | Improvements related to contiguous iterators                                            |
| P3725R3  | Improvements related to `filter_view`                                                   |
| P3168R2  | Adding range support to `std::optional`                                                 |
| P2821R5  | Changes related to `std::span::at()`                                                    |
| P2968R2  | Specifying the type and behavior of `std::ignore`                                       |
| P3567R2  | Fixes for flat containers                                                               |

An important distinction is that a proposal's number and revision alone do not establish its final standardization status or the level of compiler support. Additionally, some library changes may be applied retroactively to earlier standards as defect reports.

## **Improvements to Associative Containers**

### **Understanding Heterogeneous Lookup and Heterogeneous Insertion**

One important feature introduced in earlier C++ standards was the ability to search associative containers using a type different from their `key_type`.

This capability is known as **Heterogeneous Lookup**. Its purpose is to avoid constructing unnecessary temporary objects during lookup operations.

To understand the problem, consider a `std::map` whose keys are of type `std::string`:

```
#include <iostream>
#include <map>
#include <string>
#include <string_view>

int main() {
    std::map<std::string, int, std::less<>> users{
        {"Alice", 100},
        {"Bob", 200},
        {"Charlie", 300}
    };

    std::string_view name = "Alice";

    auto it = users.find(name);

    if (it != users.end()) {
        std::cout << it->second << '\n';
    }
}
```

In this example, the map's keys are `std::string`, but the lookup operation uses `std::string_view`.

Earlier C++ standards already supported this kind of lookup through Transparent Comparators.

However, one limitation remained: not all associative-container operations supported heterogeneous lookup.

For example, in earlier standards, calling `insert_or_assign` with a `std::string_view` could require constructing a temporary `std::string`, even when the key already existed in the container.

This can affect application performance, particularly when constructing keys is expensive.

### **Changes Introduced by P2363R5**

The proposal P2363R5, titled *Extending associative containers with the remaining heterogeneous overloads*, addresses this limitation.

Its goal is to complete the set of overloads that did not previously support heterogeneous operations.

The most important additions include:

| Container                        | New operation      |
| -------------------------------- | ------------------ |
| `std::set`                       | `insert`           |
| `std::unordered_set`             | `insert`           |
| `std::map`                       | `try_emplace`      |
| `std::map`                       | `insert_or_assign` |
| `std::map`                       | `operator[]`       |
| `std::map`                       | `at`               |
| `std::unordered_map`             | `try_emplace`      |
| `std::unordered_map`             | `insert_or_assign` |
| `std::unordered_map`             | `operator[]`       |
| `std::unordered_map`             | `at`               |
| Unordered associative containers | `bucket`           |

The insertion-related operations also have hinted overloads.

An important detail is that this proposal does not introduce new heterogeneous `insert` overloads for `std::multiset`, `std::multimap`, or their unordered counterparts. These containers allow duplicate keys, so constructing a key is necessary regardless.

Similarly, `std::map` and `std::unordered_map` do not need a new heterogeneous `insert` overload because `try_emplace` already covers this use case.

### **Practical Example of Heterogeneous Insertion**

In the following example, we define a `std::map` with `std::string` keys but perform insertion and update operations using `std::string_view`.

```
#include <iostream>
#include <map>
#include <string>
#include <string_view>

int main() {
    std::map<std::string, int, std::less<>> users;

    std::string_view name = "Alice";

    users.try_emplace(name, 100);

    users.insert_or_assign("Bob", 200);

    users[name] = 150;

    std::cout << users.at(name) << '\n';
}
```

In this example, the new overloads allow the input argument to have a type different from `key_type`.

An important point is that avoiding temporary `std::string` construction does not mean eliminating `std::string` construction entirely.

If the key does not exist and a new element must be inserted, the container still needs to construct an actual object of `key_type`.

However, when the key already exists, the lookup operation can proceed without constructing a temporary object.

### **Understanding Transparent Comparators**

To use heterogeneous overloads with ordered associative containers, the comparator must support Transparent Comparison.

One of the simplest ways to achieve this is by using `std::less<>`:

```
std::map<std::string, int, std::less<>> users;
```

The difference between this type and `std::less<std::string>` lies in how the comparison parameter types are determined.

With `std::less<std::string>`, the input type is restricted to `std::string`. In contrast, `std::less<>` is a generic function object that can compare different types.

From an implementation perspective, a Transparent Comparator provides the following member:

```
using is_transparent = void;
```

The presence of this type alias informs the standard library that the comparator is designed to support comparisons between different types.

However, simply declaring `is_transparent` is not sufficient. The comparison operation must actually be valid and semantically consistent for all types being used.

For example, we can implement a custom comparator:

```
#include <string>
#include <string_view>

struct StringCompare {
    using is_transparent = void;

    bool operator()(std::string_view lhs,
                    std::string_view rhs) const noexcept {
        return lhs < rhs;
    }
};
```

We can then use it as follows:

```
std::map<std::string, int, StringCompare> users;
```

In this case, comparisons between `std::string`, `std::string_view`, and other types convertible to `std::string_view` are possible.

**Design consideration:** In ordered associative containers, the comparator must still satisfy the requirements of Strict Weak Ordering. Comparisons between different types must not introduce contradictory ordering relationships.

### **Transparent Hash and Key Equality Requirements**

The requirements are slightly different for unordered associative containers.

To enable heterogeneous operations, both of the following function objects must be transparent:

- Hash Function
- Key Equality Predicate

For example:

```
#include <string>
#include <string_view>
#include <unordered_map>

struct StringHash {
    using is_transparent = void;

    std::size_t operator()(std::string_view value) const noexcept {
        return std::hash<std::string_view>{}(value);
    }
};

struct StringEqual {
    using is_transparent = void;

    bool operator()(std::string_view lhs,
                    std::string_view rhs) const noexcept {
        return lhs == rhs;
    }
};

int main() {
    std::unordered_map<
        std::string,
        int,
        StringHash,
        StringEqual
    > users;

    users.try_emplace(std::string_view{"Alice"}, 100);

    auto it = users.find(std::string_view{"Alice"});
}
```

In this example, both Hash and Equality operate on `std::string_view`.

One of the most important design requirements here is consistency between Hash and Equality.

If two keys are equivalent according to Equality, their Hash values must also be identical:

\\[ KeyEqual(a,b)=true \implies Hash(a)=Hash(b) \\]

This rule must also hold when different types are involved.

For example, if a `std::string` and a `std::string_view` contain the same text:

- Their Equality comparison must produce `true`.
- Their Hash values must be identical.

Otherwise, the container might fail to locate equivalent keys correctly.

**Common mistake:** Using different Hash Functions for `std::string` and `std::string_view` without ensuring that equivalent values produce identical Hash results.

In unordered containers, consistency between Hash and Equality is a fundamental requirement for the correctness of the data structure.

### **Important Considerations About Conversion and Insertion**

One important design decision in P2363R5 is that Heterogeneous Insertion is not necessarily restricted to Implicit Conversion.

For example:

```
#include <map>
#include <string>
#include <string_view>

int main() {
    std::map<std::string, int, std::less<>> users;

    std::string_view name = "Alice";

    users.try_emplace(name, 100);
}
```

Constructing a `std::string` from a `std::string_view` does not rely on Implicit Conversion because the relevant constructor is `explicit`.

Nevertheless, the new overload allows the container to construct the required key directly from the input argument when necessary.

This decision provides greater flexibility for types whose conversion to `key_type` is explicit.

Naturally, the operation is not valid if `key_type` cannot be constructed from the input argument.

When designing generic APIs, it is also important to consider that adding template overloads can affect Overload Resolution in certain situations.

### **Understanding Heterogeneous Erasure**

Support for Heterogeneous Erasure was originally added to the standard through proposal P2077R2. It should not be considered a new feature introduced by P2363R5.

This capability allows an element to be erased using a key whose type differs from `key_type`.

For example:

```
#include <map>
#include <string>
#include <string_view>

int main() {
    std::map<std::string, int, std::less<>> users{
        {"Alice", 100},
        {"Bob", 200}
    };

    std::string_view name = "Alice";

    users.erase(name);
}
```

Heterogeneous `extract` is also supported for the relevant associative containers.

The primary advantage is that an element can be removed directly without constructing a temporary key.

In earlier versions, using a type such as `std::string_view` to erase a `std::string` key could require constructing a temporary `std::string`.

Therefore, combining Heterogeneous Lookup, Erasure, and Insertion in C++26 allows many associative-container operations to be performed without constructing intermediate objects.

## **Using std::weak_ptr as an Unordered Container Key**

### **The Problem with Using weak_ptr in Unordered Containers**

The `std::weak_ptr` type was introduced in C++11. It is used to maintain non-owning references to objects managed by `std::shared_ptr`.

Unlike `std::shared_ptr`, a `std::weak_ptr` does not increase ownership of an object and does not prevent that object from being destroyed.

One of the important features of `std::weak_ptr` is the ability to inspect the object's state and convert it into a `std::shared_ptr` through `lock()`.

However, before the newer changes, directly using `std::weak_ptr` as a key in `std::unordered_map` or `std::unordered_set` presented a problem.

The primary reason was the absence of standard ownership-based Hash and Equality operations for this type.

For example, the following code could not be used directly:

```
std::unordered_set<std::weak_ptr<int>> objects;
```

This was because the standard library did not provide the Hash Function and Equality operations required by the container for `std::weak_ptr`.

### **Understanding Object Identity and Ownership Identity**

To understand the solution, we must distinguish between two different concepts:

- Object Identity: Refers to the address or specific object in memory.
- Ownership Identity: Refers to the shared Control Block responsible for managing ownership of an object.

These two concepts are not always identical.

For example, using the Aliasing Constructor of `std::shared_ptr`, we can create multiple smart pointers that refer to different parts of the same object while sharing a single Control Block.

```
#include <memory>

struct Data {
    int first;
    int second;
};

int main() {
    auto owner = std::make_shared<Data>();

    std::shared_ptr<int> first(owner, &owner->first);
    std::shared_ptr<int> second(owner, &owner->second);
}
```

In this example:

- `first` refers to the `first` member.
- `second` refers to the `second` member.
- Both use the same Control Block.

Therefore, the addresses of the referenced objects are different, but their ownership identity is the same.

This distinction is important when designing Hash and Equality operations.

### **P1901R2 and Ownership-Based Hashing**

The proposal P1901R2, titled *Enabling the Use of weak_ptr as Keys in Unordered Associative Containers*, addresses this problem.

This proposal introduces two important capabilities for smart pointers:

- `owner_hash`
- `owner_equal`

These capabilities are available for both `std::shared_ptr` and `std::weak_ptr`.

The `owner_hash` function produces a Hash value based on ownership.

The `owner_equal` function determines whether two smart pointers are equivalent in terms of ownership.

In C++26, in addition to the member functions, two standard function objects are also available:

- `std::owner_hash`
- `std::owner_equal`

These function objects are designed for direct use in containers.

### **Using weak_ptr in unordered_set**

```
#include <iostream>
#include <memory>
#include <unordered_set>

int main() {
    std::unordered_set<
        std::weak_ptr<int>,
        std::owner_hash,
        std::owner_equal
    > objects;

    auto shared = std::make_shared<int>(42);

    std::weak_ptr<int> weak = shared;

    objects.insert(weak);

    std::cout << objects.size() << '\n';
}
```

In this example:

- The container's keys are of type `std::weak_ptr<int>`.
- The Hash Function is calculated based on ownership.
- Equality is also determined based on ownership.

As a result, there is no longer a need to implement custom Hash Functions and Equality Predicates.

### **Searching with shared_ptr**

One important advantage of the design introduced by P1901R2 is the ability to use different smart-pointer types for lookup.

For example, a container might store `std::weak_ptr` keys while we have a `std::shared_ptr` available when performing a search.

```
#include <memory>
#include <unordered_set>

int main() {
    std::unordered_set<
        std::weak_ptr<int>,
        std::owner_hash,
        std::owner_equal
    > objects;

    auto shared = std::make_shared<int>(42);

    objects.insert(shared);

    auto it = objects.find(shared);
}
```

In this example, `std::owner_hash` and `std::owner_equal` can be used with both `std::shared_ptr` and `std::weak_ptr`.

Therefore, lookup is performed based on ownership, without requiring conversion of `shared_ptr` to `weak_ptr` before searching.

### **Important Considerations About Ownership-Based Equality**

Using Ownership-based Equality has several important implications:

**First:** Two pointers referring to different objects may be equivalent in terms of ownership.

**Second:** Two pointers referring to the same address are not necessarily equivalent in terms of ownership.

**Third:** The expiration of a `weak_ptr` does not automatically make its ownership identity equivalent to that of other expired pointers.

**Fourth:** If two pointers are equivalent in terms of ownership, their Hash values must also be equal.

**Fifth:** This capability does not keep an object alive in memory. A `weak_ptr` remains a non-owning reference.

Consequently, this capability is particularly useful for caches, object registries, graphs containing non-owning relationships, and data structures that need to identify objects based on their Control Blocks.

**Design consideration:** If your goal is to identify an object's value or contents, Ownership-based Equality is not the appropriate choice. This capability compares ownership identity, not object-content equality.

## **Iterator and Range Concept Improvements**

### **Correcting std::basic_const_iterator Convertibility**

The `std::basic_const_iterator` facility was introduced in C++23.

Its purpose is to provide an Iterator Adapter that offers read-only access to the elements of a range.

In other words, this adapter allows an existing iterator to be used in a way that prevents modification of elements through dereferencing.

For example:

```
#include <iterator>
#include <vector>

int main() {
    std::vector<int> values{10, 20, 30};

    std::basic_const_iterator it{values.begin()};

    // Read access
    int value = *it;
}
```

In this example, although the original iterator allows modification of the vector's elements, the new iterator provides constant access.

However, the original design had a problem related to Convertibility.

Many standard iterators support conversion from a regular iterator to its corresponding `const_iterator`.

For example:

```
std::vector<int>::iterator
std::vector<int>::const_iterator
```

Conversion from the first type to the second is supported.

However, `std::basic_const_iterator` did not sufficiently follow the convertibility properties of its underlying iterator type.

### **Changes Introduced by P2836R1**

The proposal P2836R1, titled *std::basic_const_iterator should follow its underlying type's convertibility*, corrects this problem.

The goal is to allow `std::basic_const_iterator` to convert to other constant iterators, provided that the underlying iterator also supports the appropriate conversion.

Conceptually, the conversion condition is:

```
std::convertible_to<Iterator, CI>
```

Additionally, the destination must be a Constant Iterator.

This restriction is important because the new conversion must not allow Constness to be lost.

For example, implicitly converting a `basic_const_iterator` into a mutable iterator must not be permitted.

Furthermore, to prevent ambiguity during Overload Resolution, `basic_const_iterator` itself is excluded from the destinations of this conversion.

### **Why This Change Matters for Generic Programming**

Consider a generic function that can work with different iterator types:

```
#include <iterator>

template <typename Iterator>
void process(Iterator first, Iterator last) {
    // Generic processing
}
```

In designs like this, the ability to convert iterators into their corresponding constant types is important.

Without appropriate Convertibility, a generic algorithm might work with standard iterators but encounter limitations when used with `basic_const_iterator`.

The correction introduced by P2836R1 improves the compatibility of iterator adapters with the conversion model used by standard iterators.

**Important:** This change does not mean that every iterator can be converted into every `const_iterator`. Conversion still depends on the convertibility of the underlying type and the requirements for Constant Iterators.

### **Removing the Common Reference Requirement from Indirectly Invocable Concepts**

One important change to standard-library concepts concerns the requirements for Indirect Invocation.

To understand this change, we first need to understand `indirectly_readable` and how it differs from directly invoking a function object.

In generic algorithms, dereferencing an iterator may produce an ordinary Reference, an Rvalue Reference, or even a type different from its `value_type`.

For example:

```
struct Item {
    void process();
};

struct Iterator {
    using value_type = Item;
    using difference_type = std::ptrdiff_t;
    using iterator_category = std::input_iterator_tag;

    Item&& operator*() const;

    Iterator& operator++();
    void operator++(int);

    bool operator==(const Iterator&) const;
};
```

In this example, dereferencing the iterator produces an `Item&&`.

Therefore:

- `value_type` is `Item`.
- `reference` is `Item&&`.

This type of iterator can be useful in certain scenarios, such as ranges that provide objects in a move-oriented manner.

### **The Common Reference Requirement Problem**

Some Indirectly Invocable Concepts required the existence of a Common Reference in addition to checking whether a function object could be invoked with the different types associated with an iterator.

This requirement was not necessary in every situation.

For example, a function object might be directly callable with the actual Reference produced by an iterator, but the corresponding concept could still fail because no suitable Common Reference existed.

As a result, code using an algorithm such as `std::ranges::for_each` might be rejected even though an ordinary `for` loop could successfully perform the same operation.

### **Changes Introduced by P2997R1**

The proposal P2997R1, titled *Removing the common reference requirement from the indirectly invocable concepts*, removes this restriction.

With this change, the `iter_common_reference_t` requirement for invocation is removed from the affected concepts.

These concepts include:

- `std::indirectly_unary_invocable`
- `std::indirectly_regular_unary_invocable`
- `std::indirect_binary_predicate`
- `std::indirect_equivalence_relation`
- `std::indirect_strict_weak_order`

This change allows generic algorithms to work more naturally with iterators that produce unusual Reference types.

An important point is that Common Reference requirements are not removed from all parts of Ranges.

Any algorithm or view that genuinely requires a Common Reference must still satisfy that requirement independently. For example, some operations related to `join_with`, `concat`, and `as_const` require such a relationship.

### **Practical Example with Ranges**

Suppose we have a range whose iterator produces an Rvalue Reference when dereferenced.

```
#include <algorithm>
#include <ranges>

struct Item {
    void process() {
        // Process the item
    }
};

struct Iterator {
    using value_type = Item;
    using difference_type = std::ptrdiff_t;
    using iterator_category = std::input_iterator_tag;

    Item&& operator*() const;

    Iterator& operator++();
    void operator++(int);

    bool operator==(const Iterator&) const;
};

struct Range {
    Iterator begin();
    Iterator end();
};

void process(Range& range) {
    std::ranges::for_each(range, [](auto&& item) {
        item.process();
    });
}
```

This example conceptually demonstrates why removing an unnecessary Common Reference requirement is important.

Under the previous requirements, code like this could be rejected because of the concept restriction, even though the function object was callable with the actual Reference produced by the iterator.

However, this change does not remove all `indirectly_readable` or invocation requirements. It only eliminates the additional Common Reference restriction.

### **Converting Contiguous Iterators to Pointers**

One important iterator feature introduced in C++20 is the `std::contiguous_iterator` concept.

This concept guarantees that the elements of a range are stored contiguously in memory.

In simple terms, if `it` is a Contiguous Iterator, accessing the next element through pointer arithmetic must be consistent with accessing it through iterator arithmetic.

The conceptual relationship can be expressed as:

\\[ \*(it+n) = \*(std::to\\\_address(it)+n) \\]

The `std::to_address` function is used to obtain a pointer from a Contiguous Iterator.

For example:

```
#include <iterator>
#include <vector>

int main() {
    std::vector<int> values{10, 20, 30, 40};

    auto it = values.begin();

    int* ptr = std::to_address(it);

    int value = ptr[2];
}
```

In this example, `std::to_address` returns the address of the element referenced by the iterator.

However, there was an issue in the standard-library specification: despite guaranteeing that a range is contiguous, the standard did not sufficiently enable library implementations to use this guarantee to replace iterator operations with pointer operations.

### **Changes Introduced by P3349R0**

The proposal P3349R0, titled *Converting contiguous iterators to pointers*, addresses this subject.

Its goal is to enable more efficient use of Contiguous Iterators in standard-library implementations.

For example, an algorithm such as `std::copy` may, under suitable conditions, use the beginning and ending memory addresses instead of incrementing iterators sequentially.

In such situations, lower-level operations such as `std::memmove` or `std::memcpy` may also become possible, provided that the requirements concerning data types, memory overlap, and algorithm semantics allow them.

The central idea of this proposal is to allow a library implementation to convert a Non-empty Contiguous Range into a pointer-based range:

```
auto* first = std::to_address(std::ranges::begin(range));

auto* last = first + std::ranges::size(range);
```

This code is only a conceptual representation of the conversion. A standard-library implementation must satisfy the necessary conditions before performing such a substitution.

### **Important Implications for Custom Iterator Authors**

This change introduces an important design consideration.

If your custom iterator models `std::contiguous_iterator`, you must not rely on side effects occurring every time the iterator is incremented or dereferenced.

For example, you must not assume that a standard algorithm will always increment every iterator sequentially.

Similarly, you should not place essential application logic inside the `operator++` or `operator*` of a Contiguous Iterator.

The implementation is permitted to use pointer arithmetic under the specified conditions and may therefore avoid executing all those iterator operations.

**Design consideration:** A Contiguous Iterator must genuinely behave like an iterator over contiguous storage, rather than merely resembling a Random Access Iterator.

### **Safer Extensions to filter_view**

The `std::views::filter` capability was introduced in C++20 and is used to select elements from a range according to a Predicate.

For example:

```
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{1, 2, 3, 4, 5, 6};

    auto even = values | std::views::filter([](int value) {
        return value % 2 == 0;
    });

    for (int value : even) {
        // Process even values
    }
}
```

This view exposes only the elements for which the Predicate evaluates to `true`.

Despite its apparent simplicity, `filter_view` has certain restrictions and behaviors that can cause Undefined Behavior or unexpected errors in more complex code.

### **The Problem with Modifying Elements That No Longer Satisfy the Predicate**

Suppose we have a collection of objects and use a Filter to select only objects satisfying a particular condition.

```
auto dead = [](const auto& monster) {
    return monster.isDead();
};

for (auto& monster : monsters | std::views::filter(dead)) {
    monster.bringBackToLive();
}
```

In this example, after `bringBackToLive` executes, the Predicate may no longer be satisfied for the corresponding object.

This issue is related to how `filter_view` is implemented and how iterator positions are cached.

In earlier versions, modifying an object in a way that caused it to violate the Predicate could result in Undefined Behavior.

Combining `filter_view` with other views, such as `reverse` and `as_rvalue`, could also introduce more problematic behavior.

### **The Const Iteration Problem**

Another limitation of `filter_view` was that, under certain conditions, iterating over a Filter View through a constant reference was not possible.

For example:

```
#include <ranges>
#include <string>
#include <vector>

void process(const auto& range) {
    for (const auto& value : range) {
        // Process value
    }
}

int main() {
    std::vector<std::string> names{
        "Alice",
        "Bob",
        "Charlie"
    };

    auto large = [](const auto& name) {
        return name.size() > 3;
    };

    auto filtered = names | std::views::filter(large);

    process(filtered);
}
```

In earlier versions, code like this could be invalid because `filter_view` did not provide an appropriate `begin() const`.

### **Changes Introduced by P3725R3**

The proposal P3725R3, titled *Filter View Extensions for Safer Use*, was introduced to reduce these problems.

The final revision considered in this proposal presents two major changes:

**Adding Const begin and end**

For Filter Views satisfying the required conditions, `const begin()` and `const end()` overloads are provided.

This allows a Filter View to be iterated through a constant reference when the necessary conditions are met.

**Correcting Undefined Behavior Conditions When Modifying Elements**

The rules concerning modifications made through Filter View iterators are clarified.

In the newer revision, modifying an element so that it no longer satisfies the Predicate is not considered Undefined Behavior solely because of that modification, in situations where the element is not evaluated again.

However, this does not mean that every kind of mutation is permitted when using Filter Views. Iterator validity, Predicate evaluation order, and the requirements imposed on the view still matter.

### **Important Note About as_input**

In earlier revisions, approaches for using a view with Input-only behavior were also discussed.

In later revisions, the name `to_input` was changed to `as_input`, and its standardization proceeded separately.

Therefore, `std::views::as_input` should not be confused with a feature introduced by P3725R3.

These two topics are conceptually related, but they belong to different proposals.

### **Design Considerations When Using filter_view**

To use Filter Views more safely:

- Keep Predicates as Pure as possible and avoid Side Effects.
- Avoid modifying elements in ways that affect the Predicate without understanding the exact semantics.
- Pay attention to the order of views in complex pipelines.
- Examine iterator behavior when combining `filter` with `reverse`, `as_rvalue`, and other adaptors.
- Do not assume that iterator positions remain unchanged when the underlying data is modified.

**Important:** Adding Const Iteration does not make the underlying data immutable. A view being `const` and the elements of its range being `const` are two different concepts.

## **Container and Range Utility Improvements**

### **Adding Range Support to std::optional**

One of the practical improvements in C++26 is the addition of Range Support to `std::optional`.

The `std::optional` facility was introduced in C++17 and is used to represent a value that may or may not exist.

For example:

```
std::optional<int> value = 42;
```

Normally, accessing an Optional value requires checking its state:

```
if (value.has_value()) {
    process(*value);
}
```

This approach is perfectly valid, but when working with Ranges and View Pipelines, a more unified mechanism is useful.

For example, suppose a function returns a value through an Optional:

```
std::optional<std::string> getName();
```

Now imagine that we want to process a collection of objects and extract only the values that are actually present. We need a convenient way to convert Optional objects into Ranges.

### **Changes Introduced by P3168R2**

The proposal P3168R2, titled *Give std::optional Range Support*, adds this capability directly to `std::optional`.

With this change, `std::optional<T>` behaves like a range containing zero or one element.

Therefore:

- If the Optional contains a value, the range contains one element.
- If the Optional is empty, the range contains no elements.

For this purpose, the following functions are added:

```
constexpr iterator begin() noexcept;

constexpr const_iterator begin() const noexcept;

constexpr iterator end() noexcept;

constexpr const_iterator end() const noexcept;
```

The iterator types are Implementation-defined in the standard specification, but they must model the `std::contiguous_iterator` concept.

Their References are `T&` and `const T&`, respectively.

Another important point is that any operation that initializes or destroys the contained value invalidates all iterators associated with that Optional.

### **Using optional as a Range**

```
#include <iostream>
#include <optional>
#include <ranges>
#include <string>
#include <vector>

struct Person {
    std::optional<std::string> eyeColor;
};

int main() {
    std::vector<Person> people{
        {"Blue"},
        {std::nullopt},
        {"Brown"},
        {"Green"}
    };

    auto colors = people
        | std::views::transform([](const Person& person) {
            return person.eyeColor;
        })
        | std::views::join;

    for (const auto& color : colors) {
        std::cout << color << '\n';
    }
}
```

In this example, `transform` produces an Optional for each Person.

Then, `join` combines the contents of the inner ranges into a single range.

Since each Optional can contain zero or one element, the final result includes only colors that actually exist.

Without Range Support, achieving the same result would generally require an additional View or conditional logic.

### **Using optional in More Complex Pipelines**

Suppose a function returns an Optional value when extracting user information:

```
#include <optional>
#include <ranges>
#include <string>
#include <vector>

struct User {
    std::optional<std::string> email;
};

int main() {
    std::vector<User> users;

    auto emails = users
        | std::views::transform([](const User& user) {
            return user.email;
        })
        | std::views::join
        | std::views::filter([](const std::string& email) {
            return email.ends_with(".com");
        });

    for (const auto& email : emails) {
        // Process email
    }
}
```

In this pipeline:

- `transform` extracts the Optional values.
- `join` converts the Optionals into a continuous range containing only the available values.
- `filter` selects only the values that satisfy the specified condition.

This approach is particularly useful in Data Processing and Functional-style Programming.

### **Limitations and Important Considerations for optional Ranges**

Range Support does not turn `std::optional` into an ordinary container.

It remains an object that can contain at most one value.

The following points should also be considered:

- Optional iterators remain valid only while no operation modifies or destroys the contained value.
- This capability also works with empty Optionals, which produce empty ranges.
- Being a Range does not imply that Optional provides `size()` or other operations available on standard containers.
- Iterators and Const Iterators continue to respect their corresponding Constness properties.

**Design consideration:** When a function returns an Optional and you want to consume its result directly in a Range Pipeline, this capability can significantly simplify the code.

### **Adding std::span::at()**

The `std::span` type was introduced in C++20.

It is a Non-owning View over a contiguous region of memory.

In simple terms, `std::span` does not own the memory. It only stores the information required to access the elements of a range.

One of its important features is the ability to access elements efficiently through `operator[]`.

However, in earlier versions, access through `operator[]` did not perform Bounds Checking.

For example:

```
#include <span>
#include <vector>

int main() {
    std::vector<int> values{10, 20, 30};

    std::span<int> view{values};

    int value = view[10];
}
```

In this example, accessing an invalid index can result in Undefined Behavior.

In many situations, programmers prefer receiving an Exception when accessing an invalid index rather than encountering Undefined Behavior.

### **Changes Introduced by P2821R5**

The proposal P2821R5, titled *span.at()*, adds a new Member Function to `std::span`:

```
constexpr reference at(size_type idx) const;
```

Like `operator[]`, this function returns a Reference to the requested element. However, it checks whether the index is valid before performing the access.

If the index is outside the valid range, an Exception of type `std::out_of_range` is thrown.

### **Practical Example of Using span.at()**

```
#include <iostream>
#include <span>
#include <vector>

int main() {
    std::vector<int> values{10, 20, 30};

    std::span<int> view{values};

    try {
        std::cout << view.at(1) << '\n';
        std::cout << view.at(10) << '\n';
    }
    catch (const std::out_of_range& error) {
        std::cout << error.what() << '\n';
    }
}
```

In this example:

- Accessing index `1` is valid.
- Accessing index `10` throws `std::out_of_range`.

### **Comparing operator[] and at()**

| Feature                | `operator[]`              | `at()`                             |
| ---------------------- | ------------------------- | ---------------------------------- |
| Element access         | Yes                       | Yes                                |
| Bounds Checking        | No                        | Yes                                |
| Invalid index behavior | Undefined Behavior        | Throws an Exception                |
| Bounds-checking cost   | Not guaranteed            | Bounds checking is required        |
| Primary use case       | Access with a valid index | Access requiring bounds validation |

An important point is that Bounds Checking does not make `std::span` completely safe.

Since `span` does not own its memory, if the underlying memory has been deallocated or its Lifetime has ended, even accessing a valid index can still be invalid.

Additionally, in the version proposed by P2821R5, this capability depends on the Hosted Environment because throwing Exceptions is not necessarily available in a Freestanding Environment.

**Design consideration:** In APIs where indices come from external input, files, networks, or users, `at()` may be a more appropriate choice. For Performance-critical paths where index validity is already guaranteed, `operator[]` remains useful.

### **Specifying the Type of std::ignore**

The `std::ignore` variable has been part of the standard library since C++11.

Its primary purpose is to ignore an element when unpacking a Tuple using `std::tie`.

For example:

```
#include <iostream>
#include <tuple>
#include <string>

int main() {
    int age;
    std::string name;

    std::tie(age, std::ignore, name) =
        std::make_tuple(30, 175.5, "Alice");

    std::cout << age << '\n';
    std::cout << name << '\n';
}
```

In this example, the second element of the Tuple is ignored.

However, in earlier versions, the exact type of `std::ignore` was specified as Unspecified.

Additionally, using it as the left-hand side of an Assignment outside the `std::tie` use case was not sufficiently specified by the standard.

### **Changes Introduced by P2968R2**

The proposal P2968R2, titled *Make std::ignore a first-class object*, addresses this ambiguity.

With this change, the type of `std::ignore` becomes an Exposition-only Type with well-defined behavior.

Its conceptual definition is as follows:

```
struct ignore_type {
    constexpr const ignore_type&
    operator=(const auto&) const noexcept {
        return *this;
    }
};

inline constexpr ignore_type ignore;
```

This definition is a conceptual representation of the standard specification. Programmers are not expected to define it again in their own code.

The most important characteristics of this change include:

- The type of `std::ignore` has well-defined behavior.
- Assigning a value of any type to it has no effect.
- The Assignment operator is defined as `constexpr`.
- The Assignment operation is `noexcept`.
- Using `std::ignore` is no longer limited to `std::tie`.
- Its availability through the `<utility>` header is also guaranteed.

This proposal also resolves LWG2933 and formally specifies the behavior of `std::ignore` when used as the left-hand side of an Assignment.

### **Using std::ignore Outside std::tie**

```
#include <iostream>
#include <tuple>

int calculateValue() {
    return 42;
}

int main() {
    std::ignore = calculateValue();

    std::cout << "Execution completed\n";
}
```

In this example, the function result is evaluated but no value is stored.

However, if the only intention is to discard the result of an Expression, casting it to `void` remains an appropriate approach:

```
(void)calculateValue();
```

Similarly, if a variable is declared but intentionally not used, the `[[maybe_unused]]` Attribute may be a more appropriate choice.

**Important:** The change introduced by P2968R2 is a Defect Report, and its behavior is intended to apply retroactively to earlier standards. Therefore, it should not be considered exclusively a C++26 feature.

## **Flat Container Fixes**

### **Understanding Flat Associative Containers**

Flat Containers were added to the standard library in C++23.

This family includes four primary types:

- `std::flat_map`
- `std::flat_multimap`
- `std::flat_set`
- `std::flat_multiset`

The purpose of these containers is to provide associative data structures using contiguous storage.

For example, unlike `std::map`, which is typically implemented using tree-based structures such as a Red-Black Tree, `std::flat_map` uses underlying containers to store keys and values.

As a result, Flat Containers can benefit from:

- Better Cache Locality.
- Reduced Pointer Indirection overhead.
- Lower memory-allocation costs in certain scenarios.
- Good performance for relatively small datasets or workloads with frequent Lookup operations.

However, insertion and removal can be more expensive because elements may need to be moved within contiguous storage.

### **Changes Introduced by P3567R2**

The proposal P3567R2, titled *flat_meow Fixes*, introduces a collection of corrections and improvements related to Flat Containers.

This proposal was developed based on the experience of implementing `flat_map` in libc++ and follows some of the corrections proposed by P2767R2.

Its primary goal is to address identified problems in the design and specification of Flat Containers without introducing controversial design changes.

### **Fixing flat_map::insert_range**

One of the issues examined concerns `flat_map::insert_range`.

This function is used to insert a collection of elements from a Range.

In the previous specification, the way elements were processed could introduce problems related to converting input elements and moving values.

The correction introduced by P3567R2 specifies the use of `value_type` and `ranges::for_each` for processing the input.

Conceptually, the insertion operation looks like this:

```
ranges::for_each(rg, [&](value_type element) {
    keys.insert(keys.end(), std::move(element.first));
    values.insert(values.end(), std::move(element.second));
});
```

The newly inserted elements are then sorted, merged with the existing elements, and duplicate keys are removed according to the container's requirements.

This correction is particularly important for maintaining consistency between the key container and the mapped-value container.

### **Correcting the noexcept Condition of swap**

Another important correction concerns the behavior of `swap`.

In the previous specification, some `swap` operations in Flat Containers were defined as Unconditionally `noexcept`.

This could cause problems because the underlying containers or comparator might throw Exceptions during a Swap operation.

In such situations, the implementation would have to suppress the Exception or terminate the program through `std::terminate`.

P3567R2 corrects this behavior by making `noexcept` depend on the actual properties of the internal components.

For example, the conceptual condition for `flat_map` is:

```
noexcept(
    std::is_nothrow_swappable_v<key_container_type> &&
    std::is_nothrow_swappable_v<mapped_container_type> &&
    std::is_nothrow_swappable_v<key_compare>
)
```

Consequently, if the internal components cannot be swapped without throwing an Exception, `swap` itself will not necessarily be `noexcept`.

This change makes Exception Safety behavior more consistent.

### **Completing insert_range Overloads with sorted_unique**

Another correction is the addition of `insert_range` overloads that accept the `sorted_unique` tag.

This capability is useful when the input Range is already sorted according to the comparator used by the container and contains no duplicate keys.

For example, the general usage looks like this:

```
#include <flat_map>
#include <vector>
#include <utility>

int main() {
    std::vector<std::pair<int, int>> values{
        {1, 100},
        {2, 200},
        {3, 300}
    };

    std::flat_map<int, int> data;

    data.insert_range(std::sorted_unique, values);
}
```

In this example, the input is already sorted and contains no duplicate keys.

Using this overload allows the container to take advantage of the information about the input's ordering.

However, the `sorted_unique` tag represents a semantic guarantee provided by the programmer, not an operation that automatically sorts the data.

If the input Range does not actually satisfy the required conditions, the container should not be expected to correct it automatically.

### **Fixing flat_set::insert_range**

P3567R2 also introduces corrections to `flat_set::insert_range`.

The purpose of these corrections is to improve consistency between `flat_set` and the other Flat Containers and address problems in the previous specification.

### **Fixing Special Member Functions**

Another part of the proposal concerns the Special Member Functions of Flat Containers.

Some of these functions were not specified precisely enough in the original specification.

This could lead to differences in behavior between implementations or ambiguity concerning the details of Copy, Move, and Assignment operations.

The corrections in this section aim to specify the behavior of Special Member Functions more precisely based on the internal components of each container.

### **Performance Considerations for Flat Containers**

Despite the new corrections, choosing a Flat Container should still be based on the actual Workload.

| Feature           | `std::map`                                        | `std::flat_map`      |
| ----------------- | ------------------------------------------------- | -------------------- |
| Typical structure | Balanced tree                                     | Contiguous storage   |
| Cache Locality    | Generally lower                                   | Generally better     |
| Lookup            | \\(O(\log n)\\)                                   | \\(O(\log n)\\)      |
| Insertion         | \\(O(\log n)\\)                                   | Typically \\(O(n)\\) |
| Removal           | \\(O(\log n)\\)                                   | Typically \\(O(n)\\) |
| Element movement  | Usually unnecessary                               | May be required      |
| Pointer Stability | Consistent with Node-based Container requirements | More limited         |

The insertion and removal complexities shown in the table represent general typical cases. They depend on the operation, underlying containers, and specific conditions.

**Design consideration:** If a dataset is read much more frequently than it is modified, a Flat Container may be a suitable choice. However, if frequent insertion and removal are priorities, the cost of moving elements must also be considered.

## **Practical Implications for C++ Projects**

### **Better Generic Algorithm Compatibility**

One of the most important results of these improvements is increased compatibility between Generic Algorithms and different iterator and range types.

When designing a Generic Library, we generally expect algorithms to work with different ranges without depending on the specific container type.

In practice, however, differences such as the following can introduce limitations:

- Differences between `iterator` and `const_iterator`.
- Differences between `value_type` and `reference`.
- Iterators producing Rvalue References.
- Differences in iterator convertibility.
- The presence or absence of a Common Reference.
- The specific behavior of Lazy Views such as `filter_view`.

The changes introduced by P2836R1 and P2997R1 help reduce these limitations.

For example, a Generic Library supporting different iterators should no longer assume without justification that all iterators produce References with a single Common Reference type.

Instead, it should check only the requirements that are genuinely necessary for the algorithm in question.

### **Understanding Iterator Invalidation**

One important topic when working with containers and ranges is Iterator Invalidation.

Iterator Invalidation occurs when an iterator, Reference, or Pointer no longer refers to the previously expected valid element.

This behavior differs between container types.

| Container            | Operation                      | Possible consequence                                                 |
| -------------------- | ------------------------------ | -------------------------------------------------------------------- |
| `std::vector`        | Reallocation                   | All previous iterators and References become invalid                 |
| `std::vector`        | Insertion without Reallocation | Iterators and References after the insertion position become invalid |
| `std::map`           | Element insertion              | Existing iterators remain valid                                      |
| `std::map`           | Element removal                | The iterator referring to the erased element becomes invalid         |
| `std::unordered_map` | Rehash                         | Iterators become invalid                                             |
| `std::unordered_map` | Element removal                | The iterator referring to the erased element becomes invalid         |
| `std::flat_map`      | Insertion or removal           | Iterators and References may become invalid due to storage movement  |

This subject is also important when working with Views.

For example, if a `filter_view` is created over a `vector` and an operation subsequently causes Reallocation, the previous iterators associated with that View must not be used.

Similarly, in `std::optional`, any operation that initializes or destroys the contained value invalidates the iterators associated with that Optional.

### **Understanding Const-Correctness**

The changes to iterators and Filter Views demonstrate that Const-Correctness in Generic Programming is not limited to whether element values are constant.

We must distinguish between the following concepts:

- A const Container.
- A const View.
- A const Iterator.
- A const Reference produced by Dereferencing.
- Immutable underlying data.

For example, a `const filter_view` does not necessarily mean that the underlying elements are Constant.

Similarly, `std::basic_const_iterator` allows access to elements through an iterator to be restricted without necessarily making the container itself or the underlying data immutable.

These distinctions must be managed correctly when designing public APIs.

### **Performance Improvements and Fewer Temporary Objects**

Some of the C++26 changes directly affect Performance.

The most important examples include:

**Heterogeneous Operations**

Using P2363R5, many associative-container operations can be performed without constructing temporary keys.

This is particularly important for keys such as `std::string` and types such as `std::string_view`.

**Contiguous Iterator Optimization**

By relying on the guarantees provided by contiguous iterators, standard-library implementations can use pointer arithmetic and optimized memory operations when appropriate.

**Flat Container Improvements**

The Flat Container corrections make the specifications more precise and improve the ability to implement and use these data structures.

**Optional Range Support**

Range Support for `std::optional` reduces the need for additional adapters and conditional logic.

However, it is important to understand that not all these changes necessarily make every program execute faster. Their actual impact depends on the data types, algorithms, compiler, and Workload.

## **Migration to C++26 and Compiler Compatibility**

### **Checking Feature-Test Macros**

One of the best approaches for managing new standard-library capabilities is to use Feature-Test Macros.

These macros allow us to check whether a particular capability is available in the standard library being used before relying on it.

For example, Range Support for `std::optional` has the following macro:

```
__cpp_lib_optional_range_support
```

Ownership-based Hashing and Equality for smart pointers use the following macro:

```
__cpp_lib_smart_ptr_owner_equality
```

The macro below is also proposed for changes related to Filter Views:

```
__cpp_lib_ranges_filter
```

These macros are generally accessed by including the `<version>` header.

For example:

```
#include <version>

#ifdef __cpp_lib_optional_range_support

#include <optional>
#include <ranges>

#endif
```

The values of Feature-Test Macros should be checked against the documentation for the specific standard-library version being used.

### **Understanding the Difference Between a Compiler and a Standard Library**

One common mistake when migrating to C++26 is assuming that enabling the C++26 language standard automatically makes all new features available.

However, three separate aspects must be distinguished:

- Compiler support for language features.
- Standard-library support for library features.
- Implementation of Defect Reports and corrections to earlier standards.

For example, a compiler may support new C++26 syntax while the accompanying standard-library version has not yet implemented some of the new overloads.

Additionally, some capabilities are gradually introduced into newer versions of libstdc++, libc++, and MSVC STL.

Therefore, checking only the compiler version is not sufficient.

### **Recommended Migration Strategy**

When migrating existing projects, it is better to introduce these changes gradually.

**First:** Examine the new Heterogeneous Operations in containers whose keys are expensive to construct.

**Next:** In data structures that use `std::weak_ptr` to maintain non-owning relationships, evaluate whether Ownership-based Hashing is appropriate.

**Then:** Review the project's Generic Algorithms and custom Iterator Adapters for compatibility with the new concept requirements.

**Additionally:** In Range-based Pipelines, consider using Optional Range Support to eliminate unnecessary adapters.

**Finally:** Review index-based access to `std::span` and evaluate using `at()` in areas where indices come from untrusted input.

### **Important Considerations for Library Authors**

If you are developing a public Library, several considerations are particularly important:

- Use `std::less<>` instead of comparators restricted to a single type when Heterogeneous Comparison is required.
- Ensure consistency between Hash and Equality for all relevant type combinations in Unordered Containers.
- Follow the actual Iterator Concept requirements when designing custom iterators.
- Do not rely on side effects from Increment and Dereference operations in Contiguous Iterators.
- Carefully examine Mutation and Iterator Invalidation behavior for Lazy Views.
- Use Feature-Test Macros to control which capabilities are available.
- Do not assume that all compilers and standard libraries support every capability at the same time.

## **Conclusion**

The changes related to containers, iterators, and ranges in C++26 are highly significant for modern library design and development.

A substantial portion of these changes does not introduce entirely new data structures or algorithms. Instead, it removes existing limitations in the standard library.

The most important benefits include:

| Feature | Main benefit                                                                            |
| ------- | --------------------------------------------------------------------------------------- |
| P2363R5 | Completing Heterogeneous Operations and reducing temporary key construction             |
| P1901R2 | Enabling `std::weak_ptr` in Unordered Containers based on Ownership                     |
| P2836R1 | Improving Convertibility in `std::basic_const_iterator`                                 |
| P2997R1 | Removing an unnecessary Common Reference requirement from Indirectly Invocable Concepts |
| P3349R0 | Enabling Contiguous Iterator optimizations through pointer operations                   |
| P3725R3 | Improving Const Iteration and making `filter_view` safer to use                         |
| P3168R2 | Turning `std::optional` into a Range containing zero or one element                     |
| P2821R5 | Adding Bounds Checking to `std::span` through `at()`                                    |
| P2968R2 | Specifying the type and behavior of `std::ignore`                                       |
| P3567R2 | Fixing specification issues and completing Flat Container operations                    |

Overall, the direction of these improvements can be summarized through three primary goals:

**First, more powerful Generic Programming:** By reducing unnecessary concept restrictions and improving iterator and range compatibility.

**Second, better Performance:** By reducing temporary objects and providing more optimization opportunities for standard-library implementations.

**Third, safer and more predictable APIs:** By improving Bounds Checking, Const-Correctness, Iterator Invalidation, and container specifications.

For professional C++ developers, the primary value of these improvements lies in how they work together. They make it possible to design libraries with fewer dependencies on implementation details, better compatibility with different data types, and more predictable behavior.

## **Standardization References and Resources**

For further technical details and the original proposal documents, the following resources are recommended:

- [P2363R5 — Extending associative containers with the remaining heterogeneous overloads](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2363r5.html?utm_source=chatgpt.com)
- [P1901R2 — Enabling the Use of weak_ptr as Keys in Unordered Associative Containers](https://www.open-std.org/Jtc1/sc22/WG21/docs/papers/2023/p1901r2.html?utm_source=chatgpt.com)
- [P2836R1 — std::basic_const_iterator should follow its underlying type's convertibility](https://wg21.org/mailing/2023-07/p2836r1/?utm_source=chatgpt.com)
- [P2997R1 — Removing the common reference requirement from the indirectly invocable concepts](https://www9.open-std.org/JTC1/SC22/WG21/docs/papers/2024/p2997r1.html?utm_source=chatgpt.com)
- [P3349R0 — Converting contiguous iterators to pointers](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3349r0.html?utm_source=chatgpt.com)
- [P3725R3 — Filter View Extensions for Safer Use](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3725r3.pdf?utm_source=chatgpt.com)
- [P3168R2 — Give std::optional Range Support](https://www.open-std.org/Jtc1/SC22/WG21/docs/papers/2024/p3168r2.html?utm_source=chatgpt.com)
- [P2821R5 — span.at()](https://www.open-std.org/Jtc1/SC22/WG21/docs/papers/2023/p2821r5.html?utm_source=chatgpt.com)
- [P2968R2 — Make std::ignore a first-class object](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2968r2.html?utm_source=chatgpt.com)
- [P3567R2 — flat_meow Fixes](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3567r2.html?utm_source=chatgpt.com)

The following resources are also useful for checking the implementation status of features across different compilers and standard libraries:

- [C++26 Compiler Support — cppreference](https://en.cppreference.com/w/cpp/compiler_support/26?utm_source=chatgpt.com)
- [WG21 — C++ Standards Committee](https://www.open-std.org/jtc1/sc22/wg21/?utm_source=chatgpt.com)
- [GCC — libstdc++](https://gcc.gnu.org/onlinedocs/libstdc++/?utm_source=chatgpt.com)
- [LLVM — libc++](https://libcxx.llvm.org/?utm_source=chatgpt.com)
- [Microsoft STL](https://github.com/microsoft/STL?utm_source=chatgpt.com)

**Note:** A proposal revision does not necessarily mean that all its contents have been finally adopted. Before using these features in Production projects, independently verify the final status of each change, the relevant standard version, and the level of support provided by the standard library being used.

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>