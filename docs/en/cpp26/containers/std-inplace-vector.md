<div align="center">

[🇺🇸 English](./std-inplace-vector.md) | [🇮🇷 فارسی](../../../fa/cpp26/containers/std-inplace-vector.md)

</div>

# Learning `std::inplace_vector` 

`std::inplace_vector<T, N>` is a **contiguous sequence with a runtime size and a compile-time capacity**. It stores its elements inside the container object. The key distinction from `std::array<T, N>` is that **only `size()` elements are alive**, not all `N`.

```cpp
#include <inplace_vector>
#include <string>

std::inplace_vector<std::string, 4> names; // No strings constructed yet
names.emplace_back("Ada");                // Constructs one string in place
names.emplace_back("Grace");              // Constructs a second string
names.pop_back();                         // Destroys "Grace"

// names.size() == 1
// names.capacity() == 4
```

The **container** does not allocate memory for element storage, but an **element** can still allocate. For example, a long `std::string` may allocate its own character buffer.

##  Choose the right container

| Container | Number of live elements | Where elements live | When to choose it |
|---|---|---|---|
| `std::array<T, N>` | Always `N` | Inside the object | All slots are always elements |
| `std::vector<T>` | Changes at runtime | In a separately allocated buffer, when it has storage | The bound is unknown, or reserving space for it in every object is too expensive |
| `std::inplace_vector<T, N>` | Changes from `0` to `N` | Inside the object | You know the maximum and want growth without allocating element storage |
| `static_vector`-style library type | Usually changes from `0` to `N` | Usually inside the object | You need a similar design on an older toolchain; check that library’s overflow and invalidation rules |

`std::static_vector` is not the standard spelling. The C++26 type is `std::inplace_vector`, in `<inplace_vector>`; check your standard library’s support as well as your compiler mode.

##  Learn the API through its failure modes

- **Inspect:** `size()`, `empty()`, `capacity()`, and `max_size()`. Capacity never changes. Use `operator[]` only for an existing element; `at()` checks the index and throws `std::out_of_range`.
- **Append:** `push_back` copies or moves an element; `emplace_back` constructs it from arguments. If the container is full, both throw **`std::bad_alloc`**, even though the container did not attempt a heap allocation.
- **Try to append:** `try_push_back` and `try_emplace_back` return a pointer to the new element on success or `nullptr` if full. They can still propagate exceptions from constructing an element. Also, function arguments are evaluated before the call: `try_emplace_back(make_value())` still calls `make_value()` when full.
- **Append with a precondition:** `unchecked_push_back` and `unchecked_emplace_back` require spare capacity. Use them only when the surrounding code guarantees it.
- **Insert, erase, and resize:** `insert` and `emplace` can shift elements to make room; `erase` shifts surviving elements down. Shrinking with `resize` destroys trailing elements; growing constructs new ones and cannot exceed capacity. Check the exception guarantees for the particular operation—middle insertion can involve throwing element moves or assignments.

### Iterator and reference invalidation

Think **“no reallocation,” not “nothing ever moves.”**

- A successful append preserves iterators, pointers, and references to **existing elements**, but invalidates the old `end()`.
- Middle insertion invalidates handles at and after the insertion point. Erasure invalidates handles at and after the erasure point. Handles strictly before the affected position remain valid.
- Moving the container does not transfer an external buffer. A pointer into the source is not a pointer into the destination. Don’t assume that move or swap preserves element identity the way a buffer transfer can.

## 3. Understand lifetime, cost, and ownership

The container owns its inline storage and has **no allocator template parameter**. Inline does not necessarily mean stack: if the container is a member of a heap-allocated object, its element storage is part of that object on the heap.

Non-trivial types such as `std::string` and move-only types such as `std::unique_ptr<T>` are supported, subject to the requirements of the operations you call. An empty container does not need to default-construct `N` elements; growing with `resize(n)` does need to construct new elements without an explicit value. Appending to spare capacity need not move old elements, but moving the **whole container** generally involves moving its live elements rather than stealing a buffer.

The trade-off is that every instance reserves space for `N` elements even when empty. That can improve locality and eliminate buffer allocation during growth, but a large `N` can inflate object size, stack use, and the memory footprint of enclosing structures. Changing `N` changes the type and can change the layout of types that embed it—important at ABI boundaries. And for real-time work, **bounded storage is not a timing guarantee**: element constructors, destructors, and moves still need to meet your timing and allocation constraints.

## Practice: a bounded work list

```cpp
#include <inplace_vector>

struct Job {
    int id;
    int priority;

    Job(int id, int priority) noexcept : id(id), priority(priority) {}
};

class PendingJobs {
public:
    // A full list is an expected condition, not an exception.
    bool submit(int id, int priority) {
        return jobs_.try_emplace_back(id, priority) != nullptr;
    }

private:
    std::inplace_vector<Job, 16> jobs_;
};
```

A useful exercise: fill the list, verify that the next submission returns `false`, then add a removal operation and verify that a new submission succeeds. If you need a **FIFO** with frequent front removal, a fixed-capacity ring buffer is usually a better fit: `erase(begin())` on an `inplace_vector` shifts the remaining jobs.

## How the WG21 papers fit together

- **[P0843R14 — `inplace_vector`](https://wg21.link/P0843R14):** Start here for the container’s motivation, API, and design choices.
- **[P3074R7 — trivial unions](https://wg21.link/P3074R7):** Read this next for the language-level storage problem: how an implementation can reserve space for objects without making all those objects live, including in constant evaluation. It’s about the machinery behind the abstraction, not an extra API you need to use it.

The mental model to keep: **`capacity()` tells you how many elements can fit; `size()` tells you how many objects exist.**

---
## 🤝 Contributors
<div align="center">

| GitHub | LinkedIn | Email | Site | Telegram |
|--------|----------|-------|------|----------|
| [mbr](https://github.com/mbr1376) | [mbr](https://www.linkedin.com/in/mbr1376/) | [mbr](m.roodsarabi76@gmail.com) | | [mbr](@ad1mi2n) |

</div>