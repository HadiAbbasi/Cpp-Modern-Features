<div align="center">

[🇺🇸 English](./std-hazard-pointer.md) | [🇮🇷 فارسی](../../../fa/cpp26/memory-concurrency/std-hazard-pointer.md)

</div>

# `std::hazard_pointer`**&#x20;in C++26 — A Detailed Explanation**

`std::hazard_pointer` is a C++26 facility for **safe memory reclamation in concurrent and lock-free data structures**.

It addresses a particularly difficult problem in concurrent programming: how can one thread safely access an object while another thread removes that object from a shared data structure and wants to destroy it?

Let's explore the problem, the API, its usage, and how it compares with other memory-reclamation techniques.

##  The problem: safe memory reclamation

Consider a lock-free stack:

```cpp
template<typename T>
struct Node {
    T value;
    Node* next;
};

std::atomic<Node*> head;
```

Suppose two threads operate on this stack.

- Thread A reads `head` and obtains a pointer to a node.
- Thread B removes that node from the stack and deletes it.
- Thread A then tries to access the node.

For example:

```cpp
// Thread A
Node* p = head.load();

if (p != nullptr) {
    auto value = p->value;  // Potential use-after-free
}
```

Meanwhile:

```cpp
// Thread B
Node* p = head.exchange(nullptr);
delete p;
```

Thread A may still hold a pointer to memory that Thread B has already freed.

This is a classic **use-after-free** problem.

The important point is that removing an object from a data structure does not mean that no other thread is still accessing it.

We therefore need two separate operations:

1. Remove the object from the data structure.
2. Destroy the object only when no thread can still be using it.

Hazard pointers solve this problem.

##  What is a hazard pointer?

A hazard pointer is a mechanism that allows a thread to announce:

> I am currently accessing this object. Do not destroy it yet.

A thread publishes a pointer to the object it wants to access.

Other threads can then check whether an object is currently protected before reclaiming its memory.

The general lifecycle is:

![lifecycle](../image/hazard_pointer_lifecycle.png)
The object is destroyed after no hazard pointer protects it.

The key idea is that an object can be removed immediately but its memory is reclaimed later.

This separation is the foundation of hazard pointers.

##  The C++26 API

The standard interface is provided by:

```cpp
#include <hazard_pointer>
```

The main components are:

```cpp
std::hazard_pointer
std::hazard_pointer_obj_base
std::make_hazard_pointer()
```

The interface is intentionally small.

#### `std::hazard_pointer`

This class represents an individual hazard pointer.

A thread uses it to protect objects.

For example:

```cpp
std::hazard_pointer hp = std::make_hazard_pointer();
```

Important properties:

- It is movable.
- It is not copyable.
- It represents an owned hazard-pointer resource.
- It is normally associated with one thread at a time.

A thread that needs to protect multiple objects simultaneously generally needs multiple hazard pointers.

#### `std::make_hazard_pointer()`

This factory function creates a hazard pointer:

```cpp
auto hp = std::make_hazard_pointer();
```

It returns a usable, non-empty hazard pointer.

Creating one can allocate resources and may throw `std::bad_alloc`.

A default-constructed `std::hazard_pointer` is empty:

```cpp
std::hazard_pointer hp;
```

#### `std::hazard_pointer_obj_base`

This is a base class that makes objects eligible for hazard-pointer-based reclamation.

Its declaration is conceptually:

```cpp
template<class T, class D = std::default_delete<T>>
class hazard_pointer_obj_base;
```

A typical node derives from it:

```cpp
struct Node
    : std::hazard_pointer_obj_base<Node>
{
    int value;
    Node* next;
};
```

This allows the object to be retired:

```cpp
node->retire();
```

The object is not necessarily deleted immediately.

Instead, the implementation arranges for it to be reclaimed when no hazard pointer protects it.

You can also provide a custom deleter:

```cpp
struct NodeDeleter {
    void operator()(Node* p) const noexcept {
        // Custom destruction logic
        delete p;
    }
};

struct Node
    : std::hazard_pointer_obj_base<Node, NodeDeleter>
{
    int value;
    Node* next;
};
```
##  Protecting an object**

One of the most important operations is:

```cpp
hp.protect(atomic_pointer);
```

Suppose we have:

```cpp
std::atomic<Node*> head;
```

We want to read the current head safely.

We can write:

```cpp
auto hp = std::make_hazard_pointer();

Node* p = hp.protect(head);
```

The `protect()` operation safely obtains and protects the pointer loaded from the atomic object.

Conceptually, it needs to ensure that:

1. The thread reads the pointer.
2. The thread publishes its intention to protect the object.
3. The thread verifies that the pointer is still valid as the current value of the atomic source.
4. If validation fails, it retries.

The exact synchronization protocol is handled by the standard-library implementation.

This is important: simply loading a pointer and storing it into a hazard record yourself is not necessarily sufficient. The publication and validation steps must be correctly synchronized with reclamation.

Once `protect()` returns a non-null pointer, the caller can safely access that object while the hazard pointer continues to protect it.

For example:

```cpp
Node* p = hp.protect(head);

if (p != nullptr) {
    int value = p->value;
}
```

The protection remains active until it is reset, replaced, or the hazard pointer is otherwise released.

## `try_protect()`

Another important operation is:

```cpp
hp.try_protect(ptr, atomic_pointer);
```

Unlike `protect()`, this operation reports whether protection was successfully established.

Conceptually:

```cpp
Node* p = nullptr;

if (hp.try_protect(p, head)) {
    // p is successfully protected
}
else {
    // Protection was not established
}
```

The distinction is:

| Operation       | Meaning                                             |
| --------------- | --------------------------------------------------- |
| `protect()`     | Obtain and protect an object, retrying as necessary |
| `try_protect()` | Attempt protection and report success or failure    |

Use `try_protect()` when your algorithm needs to control retry behavior itself.

A successful return means the object is protected. A failed return does not provide that guarantee.

##  Releasing protection

Protection can be explicitly released:

```cpp
hp.reset_protection();
```

There is also an overload that accepts a pointer:

```cpp
hp.reset_protection(nullptr);
```

The purpose is to indicate that the hazard pointer no longer protects an object.

For example:

```cpp
Node* p = hp.protect(head);

if (p != nullptr) {
    int value = p->value;
}

hp.reset_protection();
```

After protection is released, another thread may be able to reclaim the object if it has already been retired and no other hazard pointer protects it.

Do not confuse `reset_protection()` with acquiring an object safely. For that, use `protect()` or `try_protect()`.

## **7. Retiring an object**

This is another central operation:

```cpp
node->retire();
```

Retiring means:

> This object has been removed from the data structure. It can be destroyed when it is no longer protected.

Consider:

```cpp
Node* old = head.exchange(nullptr);

if (old != nullptr) {
    old->retire();
}
```

The object is logically removed, but it may remain in memory.

Why?

Because another thread may still have a hazard pointer referring to it.

The reclamation mechanism delays destruction until it is safe.

A retired object must not be retired repeatedly. Its deleter must not throw.

##  A practical example: lock-free Treiber stack

Let's put these concepts together.

We will implement a simplified Treiber stack using hazard pointers.

The stack uses an atomic pointer as its head.

###  Define the node

```cpp
#include <atomic>
#include <hazard_pointer>
#include <utility>

template<typename T>
struct Node : std::hazard_pointer_obj_base<Node<T>>
{
    T value;
    Node* next;

    explicit Node(T v)
        : value(std::move(v)),
          next(nullptr)
    {
    }
};
```

The node inherits from `hazard_pointer_obj_base`.

This allows it to be retired safely.

###  Define the stack

```cpp
template<typename T>
class LockFreeStack
{
    using node_type = Node<T>;

    std::atomic<node_type*> head{nullptr};

public:

    void push(T value)
    {
        node_type* new_node =
            new node_type(std::move(value));

        new_node->next = head.load(
            std::memory_order_relaxed
        );

        while (!head.compare_exchange_weak(
            new_node->next,
            new_node,
            std::memory_order_release,
            std::memory_order_relaxed
        ))
        {
        }
    }

    bool try_pop(T& result)
    {
        auto hp = std::make_hazard_pointer();

        node_type* old_head = hp.protect(head);

        while (old_head != nullptr)
        {
            node_type* next = old_head->next;

            if (head.compare_exchange_weak(
                old_head,
                next,
                std::memory_order_acq_rel,
                std::memory_order_acquire
            ))
            {
                result = std::move(old_head->value);

                old_head->retire();

                return true;
            }

            old_head = hp.protect(head);
        }

        return false;
    }
};
```

This example demonstrates the central idea, but it is not a complete production-ready stack. In particular, it does not implement a destructor or shutdown protocol.

For this example, assume `T` is nothrow move-assignable so that moving the value after successfully removing the node cannot throw.

###  How does&#x20;**`try_pop()`**&#x20;work?

Let's examine the important operations.

First:

```cpp
auto hp = std::make_hazard_pointer();
```

The thread obtains a hazard pointer.

Next:

```cpp
node_type* old_head = hp.protect(head);
```

It safely obtains and protects the current head node.

Then:

```cpp
node_type* next = old_head->next;
```

It reads the next pointer.

This is safe because `old_head` is protected. The `next` pointer is initialized before publication and is never modified afterward.

Next:

```cpp
head.compare_exchange_weak(
    old_head,
    next,
    std::memory_order_acq_rel,
    std::memory_order_acquire
);
```

The thread attempts to remove the node from the stack.

If the compare-and-exchange succeeds, the node is no longer part of the stack.

But it is not necessarily safe to delete it.

Another thread may still be accessing it.

Therefore:

```cpp
old_head->retire();
```

The node is retired instead of immediately deleted.

The reclamation mechanism will destroy it when it is no longer protected.

This is the essential difference between hazard-pointer-based reclamation and immediate deletion.

##  Memory ordering considerations

Hazard pointers do not eliminate the need to understand the C++ memory model.

Consider the `push()` operation:

```cpp
head.compare_exchange_weak(
    new_node->next,
    new_node,
    std::memory_order_release,
    std::memory_order_relaxed
);
```

The release operation publishes the newly initialized node.

A reader that obtains the node through the appropriate synchronization protocol can safely observe its initialized fields.

The `protect()` operation handles the synchronization needed to safely establish protection.

The successful removal in `try_pop()` uses:

```cpp
std::memory_order_acq_rel
```

The failure ordering is:

```cpp
std::memory_order_acquire
```

These choices are part of the algorithm's synchronization design.

The important lesson is:

**Hazard pointers solve safe memory reclamation, not every synchronization problem in a concurrent algorithm.**

You still need to reason carefully about publication, visibility, atomic operations, and data races.

##  Hazard pointers and the ABA problem

The ABA problem is a classic issue in lock-free programming.

Imagine the following sequence:

1. A thread reads pointer A.
2. Another thread removes A.
3. The memory occupied by A is reclaimed.
4. The allocator reuses the same address for another object.
5. The pointer value becomes A again.

The first thread may incorrectly assume that nothing has changed because the pointer value is still A.

Hazard pointers help prevent this particular form of ABA caused by premature memory reuse.

If a thread protects an object, that object cannot be reclaimed while the protection remains active.

Consequently, its memory cannot be safely reused for another object during that period.

However, hazard pointers do not solve every possible ABA problem.

For example, a logical state can change from A to B and back to A without the original object being destroyed.

In such cases, tagged pointers or version counters may still be necessary.

##  How does reclamation work internally?

A typical hazard-pointer implementation maintains two important kinds of information:

- Hazard records: pointers currently protected by threads.
- Retired objects: objects removed from data structures but not yet reclaimed.

Conceptually, reclamation works like this:

```cpp
for (Node* retired : retired_list)
{
    if (!is_protected(retired))
    {
        delete retired;
    }
}
```

The actual standard-library implementation is responsible for the appropriate synchronization and reclamation protocol.

A simple scanning implementation compares retired objects against active hazard records.

If there are:

- `R` retired objects
- `H` active hazard records

a straightforward scan may require approximately:

\\[ O(R \times H) \\]

comparisons.

More sophisticated implementations can optimize this process.

An important property of hazard pointers is that a stalled reader generally delays reclamation of the particular objects it protects, rather than preventing reclamation of all retired objects.

##  Hazard pointers vs. RCU vs. Epoch-based reclamation

These techniques solve a similar problem, but their approaches are different.

| Feature          | Hazard Pointers                         | RCU                                 | Epoch-Based Reclamation       |
| ---------------- | --------------------------------------- | ----------------------------------- | ----------------------------- |
| Protection model | Protect individual objects              | Protect read-side critical sections | Protect epochs                |
| Reader overhead  | Publish hazard pointer                  | Enter read-side section             | Register or maintain epoch    |
| Reclamation      | When no hazard protects object          | After a grace period                | After relevant epochs advance |
| Stalled reader   | Delays reclamation of protected objects | Can delay a grace period            | Can delay reclamation broadly |
| Best suited for  | Fine-grained protection                 | Read-heavy workloads                | Many concurrent structures    |

### **Hazard pointers**

A thread explicitly protects the objects it accesses.

This is useful when readers may remain active for unpredictable periods.

### **RCU**

RCU stands for Read-Copy-Update.

Readers enter read-side critical sections. Writers publish updated versions and defer reclamation until readers that could have observed the old version have finished.

RCU is especially attractive for read-mostly workloads.

### **Epoch-based reclamation**

Threads announce which epoch they are operating in.

Objects are reclaimed only after the system has advanced sufficiently beyond the epoch in which they were retired.

A stalled participant can prevent reclamation of many objects.

The best choice depends on the workload, latency requirements, and implementation complexity.

##  Hazard pointers `std::shared_ptr`

You might ask:

Why not simply use `std::shared_ptr`?

For example:

```cpp
std::atomic<std::shared_ptr<Node>> head;
```

This can simplify lifetime management considerably.

However, shared ownership has different costs and semantics:

- Reference-count updates can introduce contention.
- Atomic shared-pointer operations are not necessarily lock-free.
- Reference-count traffic can be expensive in highly concurrent workloads.
- Shared ownership may be unnecessary when only temporary protection is required.

Hazard pointers provide a different model: a thread announces which object it is currently accessing, without maintaining a reference count for every access.

They are particularly useful when designing low-overhead concurrent data structures.

###  Limitations and practical considerations

There are several details worth remembering.

**1. Protection must be established correctly.**

Do not replace `protect()` with an ordinary load followed by a hazard-record store. The validation and synchronization protocol matters.

**2. One hazard pointer protects one object at a time.**

If an algorithm needs to access two independently reclaimable objects simultaneously, it may need two hazard pointers.

**3. Reclamation is deferred.**

Calling `retire()` does not mean that the object's destructor runs immediately.

**4. Shutdown requires care.**

Before destroying a data structure, stop and join threads that may still access it. Also ensure that resources used by deferred deleters remain alive until reclamation is complete.

**5. Hazard pointers do not automatically solve ABA.**

They prevent premature reclamation of protected objects, but logical ABA may still need a separate solution.



##  Feature-test macro

For checking library support, the feature-test macro is:

```cpp
__cpp_lib_hazard_pointer
```

The C++26 feature-test value is:

```cpp
202306L
```

You can check it like this:

```cpp
#include <version>

#if defined(__cpp_lib_hazard_pointer) && \
    __cpp_lib_hazard_pointer >= 202306L

    // Hazard pointers are supported.

#endif
```



### Final takeaway

`std::hazard_pointer` provides a standardized way to manage object lifetimes in concurrent data structures.

Its central principle is simple:

**Removing an object from a data structure and destroying that object are two different operations.**

A hazard pointer lets a thread announce which object it is using, while allowing other threads to remove objects without destroying memory that is still in use.

This makes hazard pointers a powerful building block for lock-free stacks, linked lists, queues, and other concurrent data structures.

## 🤝 Contributors
<div align="center">

| GitHub | LinkedIn | Email | Site | Telegram |
|--------|----------|-------|------|----------|
| [mbr](https://github.com/mbr1376) | [mbr](https://www.linkedin.com/in/mbr1376/) | [mbr](m.roodsarabi76@gmail.com) | | [mbr](@ad1mi2n) |

</div>