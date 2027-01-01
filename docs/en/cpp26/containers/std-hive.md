<div align="center">

[🇺🇸 English](./std-hive.md) | [🇮🇷 فارسی](../../../fa/cpp26/containers/std-hive.md)

</div>

# Learning `std::hive` 

`std::hive<T>` is useful when you **frequently insert and erase elements, don’t need insertion order, and want the addresses of surviving elements to stay stable**. It’s defined in `<hive>`. In addition to enabling C++26 mode, check that your standard library implements it.

##  How elements are stored

A hive organizes storage into **blocks, each with multiple element slots**. Unlike `std::list`, it doesn’t normally allocate a separate node for each element. Unlike `std::vector`, it doesn’t store all its elements in one contiguous region.

When you erase an element, its lifetime ends, but its slot can be reused by a later insertion:

```text
Before erasing B:  [ A ][ B ][ C ]
After erasing B:   [ A ][   ][ C ]
After inserting D: [ A ][ D ][ C ]  ← one possible outcome
```

`C` doesn’t move to fill the hole, and **`D` need not appear at the end of the iteration order**. These blocks aren’t hash-table buckets: a hash or key doesn’t determine where an element goes.

##  API and invalidation rules

- **Insertion:** `insert` copies or moves an element; `emplace` constructs it from arguments. A single-element insertion returns an iterator to the new element, but you don’t choose its position. If there’s no usable slot, the container can allocate another block.
- **Erasure:** `erase(it)` destroys the element and returns an iterator to the next element in iteration order. `clear()` destroys all elements, but an empty hive doesn’t necessarily release all its storage.
- **Iteration:** Iterators are **bidirectional**: you can use `++it` and `--it`, but not `it + n`. There’s no `operator[]`. Iteration skips empty slots.
- **Capacity:** `size()` counts live elements; `capacity()` counts allocated element slots. `reserve(n)` sets aside capacity in advance; it doesn’t impose a maximum size. `trim_capacity()` releases unused reserved blocks.
- **Block controls:** `block_capacity_limits()` reports limits for individual blocks, not for the whole container. `reshape()` changes those limits and may relocate elements to satisfy them.

**The main rule:** Insertion preserves pointers, references, and iterators to existing elements. Erasure invalidates those referring to erased elements, not surviving ones. A cached `end()` is different: insertion can invalidate it, as can erasing the last element in iteration order. If you need `end()` after a modification, get it again.

Don’t extend the address-stability guarantee to every operation. Both `shrink_to_fit()` and `reshape()` can relocate elements. Check their invalidation rules before calling them if other parts of your program hold element pointers.

##  How it compares with other containers

| Container | Choose it when… | Main trade-off |
|---|---|---|
| `std::vector` | You want dense iteration, indexing, or contiguous storage | Reallocation changes addresses; middle erasure shifts later elements |
| `std::list` | You need stable addresses **and** control over insertion position or operations such as `splice` | Separate nodes typically add overhead and reduce cache locality |
| `std::deque` | You want indexing and efficient insertion and removal at both ends | Inserting at either end preserves references to existing elements but can invalidate iterators; middle operations have different rules |
| `std::hive` | You insert and erase throughout a collection and need surviving elements to stay put | There’s no indexing, and newly inserted elements need not appear at the end |

A hive’s multi-element blocks typically give it better cache locality than a list, but its storage isn’t as dense as a vector’s. Erased slots can be reused, but many unused slots in partially occupied blocks can leave memory tied up. **Stable addresses don’t mean allocation-free insertion or predictable timing**: an insertion may still need a new block.

##  Example: an object registry with stable addresses

```cpp
#include <hive>
#include <memory>

struct Entity {
    int id;
    bool active;
};

void update_registry() {
    std::hive<Entity> entities;

    auto hero = entities.emplace(1, true);
    Entity* tracked = std::addressof(*hero);

    auto temporary = entities.emplace(2, false);
    entities.erase(temporary);

    entities.emplace(3, true); // May reuse the erased element's slot

    tracked->active = false;   // Entity 1 is still alive at the same address
}
```

This can be useful for **object registries** or **entity-component system (ECS) storage** when other parts of the program keep pointers to live objects. But an address isn’t a durable ID: once an element is erased, a different object may later occupy the same address. If handles must detect deletion and reuse, use an **ID with a generation counter** rather than a raw address. If your main workload is scanning large numbers of components in a tight loop, a dense `std::vector` may still be the better choice.

**Further reading:** [WG21 P0447R28 — `std::hive`](https://wg21.link/P0447R28)

**Takeaway:** A hive can reuse holes without moving surviving elements. In exchange, you give up indexing and guaranteed insertion order.

---
## 🤝 Contributors
<div align="center">

| GitHub | LinkedIn | Email | Site | Telegram |
|--------|----------|-------|------|----------|
| [mbr](https://github.com/mbr1376) | [mbr](https://www.linkedin.com/in/mbr1376/) | [mbr](m.roodsarabi76@gmail.com) | | [mbr](@ad1mi2n) |

</div>