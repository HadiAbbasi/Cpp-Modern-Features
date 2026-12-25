<div align="center">

[🇺🇸 English](./std-inplace-vector.md) | [🇮🇷 فارسی](../../fa/cpp26/std-inplace-vector.md)

</div>

---

# **Introduction to&#x20;**`std::inplace_vector`**&#x20;in C++26**

## **Introduction**

One of the challenges in C++ container design is choosing between size flexibility and control over memory allocation. Containers such as `std::vector` allow their size to change at runtime, but they generally rely on dynamic memory allocation to manage their capacity. In contrast, containers such as `std::array` store their memory directly within the object, but their number of elements is fixed from the beginning and their logical size cannot be changed at runtime.

The `std::inplace_vector` facility, introduced in the C++26 standard, is designed to combine these two characteristics: **a compile-time fixed capacity and a runtime-variable number of elements**.

This container stores the memory required for its elements within the container object itself and does not depend on separate memory allocations when adding new elements. As a result, it can be used in systems where control over memory consumption, reduced allocation overhead, and predictable runtime behavior are important.

`std::inplace_vector` is particularly useful for applications such as Embedded Systems, Real-Time Systems, bounded data processing, fixed-capacity queues, and small collections.

## **Introducing the Container Model**

### **The Concept of a Fixed-Capacity Dynamic Sequence**

`std::inplace_vector` is a Sequence Container with the following characteristics:

- Its capacity is determined at compile time.
- The number of active elements can change at runtime.
- Elements are stored contiguously in memory.
- Element storage is contained within the container object itself.
- Adding a new element does not require separate dynamic memory allocation.
- Only elements that are actually inserted into the container are constructed.

The general definition of this type is:

```cpp
template<class T, std::size_t N>
class std::inplace_vector;
```

In this definition:

- `T` is the container's element type.
- `N` is the container's fixed capacity.
- `size()` returns the number of constructed and active elements.
- `capacity()` returns the maximum number of elements the container can hold.

For example:

```cpp
#include <inplace_vector>
#include <iostream>

int main() {
    std::inplace_vector<int, 8> values;

    values.push_back(10);
    values.push_back(20);
    values.push_back(30);

    std::cout << values.size() << '\n';
    std::cout << values.capacity() << '\n';
}
```

Output:

```plaintext
3
8
```

In this example, the container has enough capacity to hold eight elements, but only three elements have been constructed.

An important point is that a capacity of eight does not mean that eight `int` objects have been constructed. Only three active elements exist; the lifetimes of the remaining storage positions have not yet begun as container elements.

### **The Concept of Inline Storage**

The most important characteristic of `std::inplace_vector` is its use of Inline Storage.

With `std::vector`, the container object typically stores management information such as its size, capacity, and a pointer to allocated memory. The elements themselves reside in separate memory, which is generally obtained through an Allocator and dynamic memory allocation.

In contrast, with `std::inplace_vector`, the storage required for up to `N` elements is part of the container object's own memory.

To better understand this, consider the following conceptual model:

```plaintext
std::inplace_vector<int, 5>

+----------------------------------+
| Container Object                 |
|                                  |
| Size: 3                          |
| Capacity: 5                      |
|                                  |
| Inline Storage:                  |
|                                  |
| +------+------+------+------+   |
| |  10  |  20  |  30  | Free |... |
| +------+------+------+------+   |
|                                  |
+----------------------------------+
```

This diagram is purely conceptual. It does not specify the actual memory layout or the order in which management information is stored.

The main advantage of this model is that adding a new element within the predefined capacity does not require a request for memory from the Heap.

However, it is important to understand that this does not necessarily mean the container object itself is small. Storage for the entire capacity is part of the object's size, even if only a few elements are active.

### **The Difference Between Storage Capacity and Element Lifetime**

One important aspect of using `std::inplace_vector` is understanding the difference between storage and object lifetime.

Suppose the following container is declared:

```cpp
std::inplace_vector<std::string, 10> names;
```

This declaration does not mean that ten `std::string` objects have been constructed.

Initially:

```cpp
names.size() == 0;
names.capacity() == 10;
```

Whenever an element is added, a `std::string` object is constructed in the container's internal storage.

For example:

```cpp
names.emplace_back("Alice");
names.emplace_back("Bob");
```

At this point, only two `std::string` objects exist in the container.

When elements are removed, the destructors of the corresponding objects are invoked and their lifetimes end. However, the internal storage remains owned by the container.

This distinction is important for understanding Object Lifetime, working with Non-Trivial types, and designing containers that avoid dynamic memory allocation.

## **Comparison with Common Containers**

### **Comparison with&#x20;**`std::vector`

`std::vector` is a Sequence Container whose size and capacity can change.

When its capacity is insufficient, it may allocate new memory and move or copy its existing elements to the new location.

In contrast, `std::inplace_vector` cannot increase its capacity.

| Feature                      | `std::vector`                    | `std::inplace_vector` |
| ---------------------------- | -------------------------------- | --------------------- |
| Variable size                | Yes                              | Yes                   |
| Variable capacity            | Yes                              | No                    |
| Capacity determined at       | Runtime                          | Compile time          |
| Storage                      | Usually outside the object       | Inside the object     |
| Heap allocation for elements | Usually yes                      | No                    |
| Contiguous Storage           | Yes                              | Yes                   |
| Reallocation possible        | Yes                              | No                    |
| Capacity limit               | Resource limits and `max_size()` | Value of `N`          |
| Automatic capacity growth    | Yes                              | No                    |

For example, with `std::vector`, the `reserve()` function can be used to request additional capacity:

```cpp
std::vector<int> values;
values.reserve(100);
```

However, with `std::inplace_vector`, capacity is specified through a Template Argument:

```cpp
std::inplace_vector<int, 100> values;
```

Therefore, `std::inplace_vector` is suitable when the maximum number of elements is known in advance and increasing capacity at runtime is not required.

### **Comparison with&#x20;**`std::array`

Like `std::inplace_vector`, `std::array` also uses Inline Storage.

However, there is an important difference in how these containers manage their elements.

With `std::array`, all `N` elements are part of the container, and its elements are constructed when the container is constructed.

With `std::inplace_vector`, however, the number of active elements can vary from zero up to the container's maximum capacity.

| Feature                        | `std::array` | `std::inplace_vector` |
| ------------------------------ | ------------ | --------------------- |
| Fixed capacity                 | Yes          | Yes                   |
| Variable size                  | No           | Yes                   |
| Inline Storage                 | Yes          | Yes                   |
| Number of constructed elements | `N`          | `size()`              |
| Adding elements                | No           | Yes                   |
| Removing elements              | No           | Yes                   |
| Contiguous Storage             | Yes          | Yes                   |

For example:

```cpp
#include <array>
#include <inplace_vector>

int main() {
    std::array<int, 5> fixed_values{};

    std::inplace_vector<int, 5> dynamic_values;

    dynamic_values.push_back(10);
    dynamic_values.push_back(20);
}
```

In this example, `fixed_values` contains five elements, whereas `dynamic_values` contains only two active elements.

### **Comparison with Static Vector and Small Vector**

Various libraries provide container designs with names such as `static_vector` and `small_vector`.

These names do not necessarily refer to a single standard or identical implementation. Therefore, the behavior of each library's implementation should be examined separately.

A **Static Vector** is generally a container with fixed capacity and internal storage. Its purpose and usage model are similar to those of `std::inplace_vector`.

A **Small Vector** typically uses an Inline Buffer to store a limited number of elements, but if the number of elements exceeds its internal capacity, it may switch to Heap allocation.

For example, some Small Vector implementations support moving their storage from an Inline Buffer to the Heap.

The main differences can be summarized as follows:

| Container Type        | Inline Storage | Can Grow Beyond Initial Capacity |
| --------------------- | -------------- | -------------------------------- |
| `std::inplace_vector` | Yes            | No                               |
| Static Vector         | Usually yes    | Implementation-dependent         |
| Small Vector          | Yes            | Usually yes                      |
| `std::vector`         | No             | Yes                              |

Therefore, `std::inplace_vector` should not be considered equivalent to Small Vector implementations that switch to Heap allocation when necessary.

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>