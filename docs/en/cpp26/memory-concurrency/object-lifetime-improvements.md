<div align="center">

[🇺🇸 English](./object-lifetime-improvements.md) | [🇮🇷 فارسی](../../../fa/cpp26/memory-concurrency/object-lifetime-improvements.md)

</div>
# **Object Lifetime and Memory Model Improvements in C++26**

This is a substantial and important C++ topic, especially if you want to understand modern C++ object semantics, low-level memory management, allocators, containers, and systems programming.

The best way to learn it is to start with the C++ object model, understand why certain low-level operations are problematic, and then study how C++26 improves the situation.

We'll approach this as an advanced C++ course, with:

- Precise language rules and terminology.
- Before-and-after C++ examples.
- Relevant WG21 proposals.
- Undefined behavior versus well-defined behavior.
- Practical applications and common pitfalls.

##  The foundation: storage duration versus object lifetime

One of the most important distinctions in C++ is:

**Having memory allocated does not necessarily mean that an object exists in that memory.**

Consider:

```cpp
#include <cstdlib>

struct Widget {
    int value;
};

int main() {
    void* memory = std::malloc(sizeof(Widget));

    // Memory has been allocated.
    // But has a Widget object been created?

    std::free(memory);
}
```

There are two separate concepts:

| Concept          | Meaning                                                                    |
| ---------------- | -------------------------------------------------------------------------- |
| Storage duration | How long the storage containing an object is available                     |
| Object lifetime  | The period during which an object exists according to the C++ object model |

An object generally begins its lifetime when:

1. Storage with suitable size and alignment is obtained.
2. Its initialization (if any) is complete.
3. Other applicable lifetime-start conditions are satisfied.

An object's lifetime can end before its underlying storage is released.

This distinction is fundamental to understanding placement `new`, unions, `std::launder`, implicit object creation, and the new lifetime facilities.

##  Storage reuse and placement`new`

Consider a common low-level operation:

```cpp
#include <new>
#include <cstdlib>

struct Widget {
    int value;
};

int main() {
    void* memory = std::malloc(sizeof(Widget));

    Widget* p = new (memory) Widget{42};

    // Widget's lifetime has started.
    // Initialization has completed.

    int x = p->value;

    p->~Widget();
    std::free(memory);
}
```

Placement `new` does two important things:

1. Creates a `Widget` object in the supplied storage.
2. Initializes that object.

The distinction becomes particularly important when the object has a non-trivial constructor or destructor.

###  Storage reuse

Storage can be reused by a different object.

```cpp
#include <new>

struct A {
    int value;
};

struct B {
    int value;
};

int main() {
    alignas(B) unsigned char storage[sizeof(B)];

    A* a = new (storage) A{10};

    // Reuse the storage for B.
    B* b = new (storage) B{20};

    // b is valid.
    // The previous A object no longer exists.

    int result = b->value;
}
```

The important lesson:

**An address is not an object.**

The same numerical address can be associated with different objects at different times.

This is why pointer validity, object identity, and lifetime are separate concerns.

##  Implicit-lifetime types and implicit object creation

C++ introduced implicit object creation rules to make low-level memory operations practical without requiring explicit placement `new` for every trivial object.

An *implicit-lifetime type* is broadly a type whose lifetime can be started through implicit object creation under the standard's rules.

Examples include:

```cpp
int
double
struct Point {
    int x;
    int y;
};
```

The important distinction is that implicit object creation does not necessarily mean initialization.

For example:

```cpp
#include <cstdlib>
#include <cstring>

struct Point {
    int x;
    int y;
};

int main() {
    Point source{10, 20};

    void* storage = std::malloc(sizeof(Point));

    std::memcpy(storage, &source, sizeof(Point));

    auto* p = static_cast<Point*>(storage);

    // Under the implicit object creation rules,
    // a suitable Point object can exist here.

    int x = p->x;

    std::free(storage);
}
```

The implicit creation rules help make this pattern well-defined, assuming the applicable object-model requirements are satisfied.

However, implicit object creation does not call arbitrary constructors, and it does not make arbitrary non-trivial types safe to manipulate as raw bytes.

### Important distinction

| Operation                | Purpose                                                                  |
| ------------------------ | ------------------------------------------------------------------------ |
| Implicit object creation | Starts suitable implicit-lifetime objects                                |
| Placement `new`          | Explicitly creates and initializes an object                             |
| `std::start_lifetime_as` | Starts an object's lifetime while preserving its existing representation |
| `std::start_lifetime`    | Explicitly starts the lifetime of an existing object                     |
| `std::launder`           | Obtains a usable pointer to an existing object under specific conditions |

These facilities solve different problems. They are not interchangeable.

##  C++26 lifetime facilities**

This is where the subject becomes especially interesting.

### `std::start_lifetime`

Header: `<memory>`

The C++26 facility has this function-template declaration:

```cpp
template<class T>
constexpr void start_lifetime(T& r) noexcept;
```

There is **one function-template overload**, rather than a family of overloads.

Its purpose is to begin the lifetime of the object denoted by the reference.

Example:

```cpp
#include <memory>

struct Data {
    int x;
    int y;
};

int main() {
    Data data;

    std::start_lifetime(data);

    // The lifetime of data has been started.
}
```

Important properties:

- It does not initialize the object.
- It does not initialize subobjects.
- If the object's lifetime has already started, it has no effect.
- If the reference denotes a union member, that member becomes active.
- It is not a replacement for a constructor.

The subtle point is that starting an object's lifetime and initializing its value are separate operations.


### `std::is_within_lifetime`

Header: `<type_traits>`

Declaration:

```cpp
template<class T>
consteval bool is_within_lifetime(const T* ptr) noexcept;
```

This function checks whether the pointed-to object is within its lifetime.

Its most interesting application is union introspection during constant evaluation.

Consider:

```cpp
#include <type_traits>

union Value {
    int i;
    float f;
};

constexpr bool example() {
    Value v{.i = 42};

    return std::is_within_lifetime(&v.i);
}

static_assert(example());
```

The function is particularly useful because reading an inactive union member is not a valid general-purpose way to determine which member is active.

Unlike a runtime state flag, `std::is_within_lifetime` is a compile-time facility.

There are restrictions on which pointers can be inspected during constant evaluation. In particular, the pointed-to object must be usable in constant expressions or its complete object's lifetime must have begun within the constant evaluation.


### `std::launder`

These functions address different questions.

| Facility                  | Question it answers                                                                      |
| ------------------------- | ---------------------------------------------------------------------------------------- |
| Placement `new`           | Can I explicitly create an object here?                                                  |
| `std::start_lifetime`     | Can I begin this object's lifetime?                                                      |
| `std::start_lifetime_as`  | Can I start an object's lifetime in existing storage while retaining its representation? |
| `std::launder`            | Can I obtain a pointer to an existing object at this address?                            |
| `std::is_within_lifetime` | Is the pointed-to object currently within its lifetime?                                  |

A critical rule:

`std::launder` does not create an object, initialize memory, or resurrect an object whose lifetime has ended.

It cannot repair an invalid lifetime transition.

##  Erroneous behavior versus undefined behavior

This is another major C++26 change.

Historically, programmers often described uninitialized reads as undefined behavior. C++26 introduces a more nuanced distinction.

Consider:

```cpp
int main() {
    int x;

    int y = x;
}
```

For an ordinary automatic-storage variable such as `x`, its uninitialized value is generally indeterminate under the pre-existing rules. Reading it in this example produces undefined behavior.

C++26 introduces the concept of *erroneous values* and *erroneous behavior* for applicable cases.

The distinction:

| Property                  | Undefined behavior | Erroneous behavior                |
| ------------------------- | ------------------ | --------------------------------- |
| Standard classification   | Undefined          | Erroneous                         |
| Implementation response   | No requirements    | May diagnose                      |
| Program correctness       | Invalid behavior   | Still erroneous                   |
| Optimization implications | Very broad freedom | Different, more constrained model |

C++26 also introduces the `[[indeterminate]]` attribute, which lets programmers explicitly request indeterminate initial values in applicable cases.

For example:

```cpp
int main() {
    [[indeterminate]] int x;

    // x has an indeterminate value.
    // Reading it can cause undefined behavior.
}
```

Do not confuse `[[indeterminate]]` with a mechanism for suppressing initialization bugs. It is an explicit object-model control.

##  Union lifetime transitions

Unions are one of the most important applications of the improved lifetime model.

```cpp
#include <memory>
#include <type_traits>

union Storage {
    int number;
    double decimal;
};

int main() {
    Storage s;

    std::start_lifetime(s.number);

    s.number = 100;

    // number is the active member.
    bool active = std::is_within_lifetime(&s.number);
}
```

Now consider switching members:

```cpp
s.decimal = 3.14;
```

Union member transitions have specific lifetime rules. Assignment is not universally sufficient to activate every possible member, particularly when class types and non-trivial special members are involved.

The important questions are:

1. Has the union member's lifetime started?
2. Is the member active?
3. Have its subobjects' lifetimes started?
4. Has the member been initialized?
5. Is accessing the member permitted?

These are separate questions.

C++26's union lifetime improvements are particularly relevant here.

##  Advanced topics you should master

After understanding the fundamentals, these topics deserve individual study.

| Topic                 | What you need to understand                                                          |
| --------------------- | ------------------------------------------------------------------------------------ |
| Alignment             | Why allocated storage must satisfy `alignof(T)`                                      |
| Aliasing              | Which glvalues may access an object's stored value                                   |
| Provenance            | How pointers relate to storage and object identity                                   |
| Object representation | When copying bytes between objects is valid                                          |
| Allocators            | How allocation and construction are separated                                        |
| Containers            | How vector-like containers manage uninitialized capacity                             |
| Serialization         | Why receiving bytes is not necessarily object construction                           |
| Memory mapping        | Why a mapped address does not automatically establish every required object lifetime |
| Concurrency           | Why ending an object's lifetime while another thread accesses it is dangerous        |
| Reclamation           | How hazard pointers, epochs, and RCU protect object lifetime                         |

A particularly important distinction for systems programmers:

**Allocated storage, valid object representation, and a live C++ object are three different things.**

This matters when implementing custom allocators, binary parsers, shared-memory systems, and memory-mapped data structures.

##  Your WG21 reading list

Here are the papers you identified. Read the actual revisions rather than relying exclusively on summaries.

| Paper                                                       | Reading focus                                  |
| ----------------------------------------------------------- | ---------------------------------------------- |
| [P3726R2](https://wg21.link/P3726R2?utm_source=chatgpt.com) | Adjustments to union lifetime rules            |
| [P2641R4](https://wg21.link/P2641R4?utm_source=chatgpt.com) | Checking whether a union alternative is active |
| [P2795R5](https://wg21.link/P2795R5?utm_source=chatgpt.com) | Erroneous behavior for uninitialized reads     |
| [P3684R1](https://wg21.link/P3684R1?utm_source=chatgpt.com) | Additional object-model proposal               |
| [P2752R3](https://wg21.link/P2752R3?utm_source=chatgpt.com) | Additional object-model proposal               |

For the first two, pay particular attention to the relationship between active union members, object lifetime, and constant evaluation.

Also study the existing C++23 facilities:

- `std::start_lifetime_as`
- `std::start_lifetime_as_array`
- `std::is_implicit_lifetime`

They provide essential background for understanding the C++26 additions.

##  Recommended learning sequence

I recommend studying this in eight lessons, progressing from basic object semantics to advanced systems programming.

## 🤝 Contributors
<div align="center">

| GitHub | LinkedIn | Email | Site | Telegram |
|--------|----------|-------|------|----------|
| [mbr](https://github.com/mbr1376) | [mbr](https://www.linkedin.com/in/mbr1376/) | [mbr](m.roodsarabi76@gmail.com) | | [mbr](@ad1mi2n) |

</div>