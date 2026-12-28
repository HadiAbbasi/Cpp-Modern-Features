<div align="center">

[🇺🇸 English](./trivial-unions.md) | [🇮🇷 فارسی](../../fa/cpp26/trivial-unions.md)

</div>

---

# **Trivial Unions in C++26**

## **Introduction**

One of the important changes in C++26 to the memory model and object lifetime management is the revision of the rules governing `union`.

These changes aim to simplify the use of `union` for creating uninitialized storage and implementing fixed-capacity data structures such as `std::inplace_vector`.

In earlier C++ standards, using `union` to store members with non-trivial constructors or destructors involved several restrictions. In many cases, even when the intention was simply to reserve storage for an object without constructing it immediately, the compiler would not allow the `union` to be instantiated.

To address these problems, the standardization proposal [P3074R7 – Trivial Unions](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3074r7.html?utm_source=chatgpt.com) was introduced. It was added to the C++26 Working Draft in February 2025.

Subsequently, the proposal [P3726R2 – Adjustments to Union Lifetime Rules](https://www.open-std.org/Jtc1/sc22/wg21/docs/papers/2026/p3726r2.html?utm_source=chatgpt.com) revised some of the lifetime rules to avoid problems involving constant evaluation, template arguments, and ABI compatibility.

An important point is that understanding the final C++26 behavior requires examining these two proposals together, because P3726R2 modifies some of the behavior originally proposed by P3074R7.

This tutorial first examines the previous limitations of `union`, then explores the new rules, lifetime management, practical applications, and differences from `std::variant`.

## **Understanding Union and Its Object Model**

To understand the C++26 changes, we first need to review the memory model of `union`.

In C++, a `union` is a user-defined type that places multiple members in the same shared memory region.

For example:

```cpp
union Data {
    int number;
    float decimal;
    char character;
};
```

This structure defines three members:

- `number`
- `decimal`
- `character`

Unlike a `struct`, however, memory is not allocated independently for these three members. They all share the same memory region.

Consequently, the size of a `union` is generally equal to the size of its largest member, taking the required alignment into account.

```cpp
#include <iostream>

union Data {
    int number;
    double decimal;
    char character;
};

int main() {
    std::cout << sizeof(Data) << '\n';
}
```

### **Understanding the Active Member**

One of the most important concepts when working with `union` is the concept of the active member.

At any given time, multiple members of an ordinary `union` cannot independently be active simultaneously. In the standard object model, at most one member of a particular `union` can be active.

For example:

```cpp
union Data {
    int number;
    double decimal;
};

int main() {
    Data data;

    data.number = 42;

    data.decimal = 3.14;
}
```

In this example:

- Initially, writing to `number` begins the lifetime of that member, making it the active member.
- Subsequently, writing to `decimal` begins the lifetime of `decimal` and changes the active member.

An important point is that changing the active member is not simply equivalent to changing the value of a variable. It can involve ending the lifetime of one object and beginning the lifetime of another.

This becomes particularly important when managing resources, constructors, and destructors.

## **Union Limitations Before C++26**

### **Constructor Rules Before C++26**

In C++ standards before C++26, the default constructor of a `union` was generally trivial only if all its variant members had trivial default constructors.

If even one member had a non-trivial default constructor, the implicitly declared default constructor of the `union` was defined as deleted.

For example:

```cpp
#include <string>

union Data {
    int number;
    std::string text;
};

int main() {
    Data data; // Error before C++26
}
```

The reason for this restriction is `std::string`.

The `std::string` type has a non-trivial default constructor. Consequently, under the previous rules, the compiler could not generate a trivial default constructor for `Data`.

However, this limitation did not mean that using `std::string` inside a `union` was entirely impossible. We could define a custom constructor:

```cpp
#include <string>

union Data {
    int number;
    std::string text;

    Data() {}
    ~Data() {}
};
```

Now, creating an object is possible.

However, another problem remains: the destructor defined in this example does nothing and is considered non-trivial.

As a result, even when our intention is simply to reserve storage, we are forced to define custom constructors and destructors.

This is not merely a cosmetic issue. The triviality of special member functions can affect code generation, ABI, and the cost of memory operations.

### **Destructor Rules Before C++26**

A similar restriction applied to destructors.

If one of the variant members of a `union` had a non-trivial destructor, the implicitly declared destructor of the `union` was generally defined as deleted.

For example:

```cpp
#include <string>

union Data {
    int number;
    std::string text;
};
```

The `std::string` object must be destroyed when its lifetime ends.

However, the compiler cannot automatically call the destructor of every member of the `union` without knowing which member is active.

Only the active member should be destroyed. Destroying inactive members would be incorrect.

For this reason, the previous rules did not allow the implicitly declared destructor in such situations.

### **The Problem of Using Union for Uninitialized Storage**

Suppose we want to reserve memory for an object of type `std::string`, but we do not want to execute its constructor immediately.

In other words, we want the memory to be available so that we can construct the object whenever necessary.

A simple implementation using `union` would look like this:

```cpp
#include <string>

template <typename T>
union Storage {
    T value;
};
```

However, if `T` is `std::string`, the implicitly declared default constructor and destructor of this `union` are defined as deleted under the previous standards.

As a result, we cannot simply create an object of type `Storage<std::string>`.

An older workaround was to define empty constructors and destructors:

```cpp
#include <string>

template <typename T>
union Storage {
    T value;

    Storage() {}
    ~Storage() {}
};
```

This approach makes it possible to create the storage, but it has two disadvantages:

- The constructor and destructor are no longer trivial.
- Managing the lifetime of `T` is still the programmer's responsibility.

P3074R7 was introduced specifically to address problems like these.

## **The Main Changes Introduced by P3074R7 in C++26**

The most important change introduced by P3074R7 is the simplification of the triviality rules for default constructors and destructors of `union`.

### **Trivial Default Constructor**

In C++26, the implicitly declared default constructor of a `union` can be trivial, even if some of its members have non-trivial default constructors, provided that the `union` has no default member initializers.

For example:

```cpp
#include <string>

union Data {
    int number;
    std::string text;
};

int main() {
    Data data;
}
```

This code is valid in C++26.

In this example:

- `Data` has a trivial default constructor.
- The constructor of `std::string` is not invoked.
- The lifetime of `std::string` does not begin automatically.
- Storage is provided for the `union` and its members.

Therefore, we can create a `union` whose members have complex constructors without being forced to execute those constructors immediately.

This is exactly what we need for uninitialized storage.

### **Trivial Destructor**

Another important change concerns destructors.

In C++26, the implicitly declared destructor of a `union` can also be trivial under the specified conditions, even if some of its members have non-trivial destructors.

For example:

```cpp
#include <string>

union Data {
    int number;
    std::string text;
};

int main() {
    Data data;
}
```

In this example, `Data` can have a trivial destructor.

However, an important distinction must be understood:

**A trivial destructor does not mean that the destructor of the active member is automatically invoked.**

In fact, a trivial destructor does not invoke any destructors for the members of the `union`.

Therefore, if the active member is of type `std::string`, we remain responsible for destroying it ourselves.

This is one of the most important differences between using `union` and `std::variant`.

### **Exceptions Involving Default Member Initializers**

The new rules do not mean that every constructor and destructor of every `union` will always be trivial.

For example:

```cpp
#include <string>

union Data {
    std::string text = "Hello";
};
```

In this example, the presence of a default member initializer makes the default constructor non-trivial.

Similarly, if a variant member has a default member initializer and a non-trivial destructor, the implicitly declared destructor of the `union` can be defined as deleted.

For example:

```cpp
#include <string>

union Data {
    std::string text = "Hello";
};
```

In this case, `text` must be initialized during default construction, which begins its lifetime.

Since the destructor of `std::string` must also be managed, the standard rules do not allow the implicitly declared destructor of the `union` to be treated as trivial without considering this situation.

Additionally, if the default constructor of the `union` is user-provided, its implicitly declared destructor may also be defined as deleted under the new rules.

These restrictions are intended to maintain consistency between construction and destruction behavior.

## **An Important Difference Between P3074R7 and P3726R2 Regarding Lifetime Beginning**

One of the most important aspects of this subject is a behavioral change introduced by P3726R2 relative to the original version of P3074R7.

In the original P3074R7 proposal, it was suggested that when the default constructor of a union-like class was trivial, the lifetime of its first variant member would also begin automatically if that member had an implicit-lifetime type.

However, this decision introduced several problems.

### **The Original P3074R7 Proposal**

Consider the following example:

```cpp
union Data {
    int number;
    int other;
};
```

Under the original design, creating an object of type `Data` could automatically begin the lifetime of its first member, `number`.

At first glance, this behavior seems reasonable.

However, the problem was that in some situations, programmers expected a `union` to have no active member.

For example:

```cpp
union Data {
    int number;
    int other;
};

template <Data value>
struct Holder {};

constexpr Data makeData() {
    Data data;
    return data;
}

void test(Holder<makeData()>);
```

Under the previous model, such an object could exist without an active member.

However, automatically beginning the lifetime of the first member would change the object's state. This change could affect template argument equivalence and even ABI compatibility.

### **The Final Decision in P3726R2**

The proposal [P3726R2](https://www.open-std.org/Jtc1/sc22/wg21/docs/papers/2026/p3726r2.html?utm_source=chatgpt.com) revised this behavior.

Under the revised design, default construction of a `union` does not automatically begin the lifetime of its first variant member merely because its constructor is trivial.

Therefore:

```cpp
union Data {
    int number;
    double decimal;
};

int main() {
    Data data;
}
```

In this example, creating `data` does not automatically make `number` the active member.

If we want to begin the lifetime of a specific member, we must use an appropriate mechanism.

This distinction is particularly important when designing low-level storage.

**The key takeaway:** In C++26, we must not confuse a trivial default constructor with the automatic beginning of the lifetime of the first member.

## **Understanding Object Lifetime and How It Begins**

To use `union` correctly, we need to distinguish between three concepts:

- **Storage:** The memory region reserved for holding an object.
- **Object Lifetime:** The period during which an object exists according to the C++ language rules.
- **Active Member:** A member of a `union` whose lifetime has begun and has not yet ended.

The existence of storage does not mean that an object is alive within that storage.

For example:

```cpp
#include <string>

union Data {
    int number;
    std::string text;
};

int main() {
    Data data;
}
```

In this example:

- The memory required for `Data` is provided.
- The `Data` object is created.
- However, the lifetime of `text` has not begun.
- Likewise, simply creating `data` does not automatically activate `number`.

Therefore, we cannot arbitrarily use a member without first ensuring that its lifetime has begun.

### **Explicit Lifetime Management**

In many data structures, we need to manage an object's lifetime manually.

For example:

```cpp
#include <memory>
#include <string>

union Data {
    int number;
    std::string text;
};

int main() {
    Data data;

    std::construct_at(&data.text, "Hello");

    std::destroy_at(&data.text);
}
```

In this example:

- First, the storage for `data` is created.
- Then, `std::construct_at()` constructs a `std::string` object in the storage occupied by the specified member.
- The lifetime of `text` begins, making it the active member.
- Finally, `std::destroy_at()` ends its lifetime.

An important point is that the default destructor of `Data` is not responsible for destroying `text`.

Therefore, if we forget to call `std::destroy_at()`, resource management for `std::string` will be incomplete.

## **Managing Members with Non-trivial Constructors and Destructors**

One of the most important applications of the C++26 changes is the ability to use types with non-trivial constructors or destructors more easily.

### **An Example Using std::string**

In the following example, we have a `union` containing an `int` and a `std::string`.

```cpp
#include <iostream>
#include <memory>
#include <string>

union Data {
    int number;
    std::string text;
};

int main() {
    Data data;

    std::construct_at(&data.text, "Hello C++26");

    std::cout << data.text << '\n';

    std::destroy_at(&data.text);
}
```

In this example, `Data` can be created without defining custom constructors and destructors.

Furthermore, the constructor and destructor of `std::string` are executed only when we explicitly request them.

This is particularly useful for data structures that store many objects of different types in shared storage.

### **An Example of Manual Active Member Management**

In a real implementation, we usually need to know which member is currently active.

One simple approach is to use a discriminator.

```cpp
#include <iostream>
#include <memory>
#include <string>

class Data {
private:
    union Storage {
        int number;
        std::string text;
    } storage;

    enum class Type {
        None,
        Number,
        Text
    };

    Type active = Type::None;

public:
    Data() = default;

    ~Data() {
        reset();
    }

    void setNumber(int value) {
        reset();

        storage.number = value;
        active = Type::Number;
    }

    void setText(const std::string& value) {
        reset();

        std::construct_at(&storage.text, value);
        active = Type::Text;
    }

    void reset() {
        switch (active) {
        case Type::Text:
            std::destroy_at(&storage.text);
            break;

        case Type::Number:
        case Type::None:
            break;
        }

        active = Type::None;
    }

    void print() const {
        switch (active) {
        case Type::Number:
            std::cout << storage.number << '\n';
            break;

        case Type::Text:
            std::cout << storage.text << '\n';
            break;

        case Type::None:
            std::cout << "Empty\n";
            break;
        }
    }
};

int main() {
    Data data;

    data.setNumber(42);
    data.print();

    data.setText("Hello");
    data.print();

    data.reset();
}
```

In this example, `Data` is responsible for managing the lifetimes of its internal members.

Important implementation details:

- The `active` variable identifies the currently active member.
- The previous member is destroyed before activating a new member.
- The `int` member does not require an explicit destructor call.
- The destructor of `std::string` must be invoked explicitly.
- When `Data` is destroyed, `reset()` is called.

This structure is an example of a Tagged Union.

However, this implementation is intended only to demonstrate lifetime management. A professional implementation must also correctly manage Copy and Move operations.

Other considerations include:

- Copy Constructor
- Copy Assignment Operator
- Move Constructor
- Move Assignment Operator
- Exception Safety
- Object state if construction fails

## **Understanding the Difference Between Implicit-lifetime Types and Non-trivial Types**

One important concept in the new `union` rules is the concept of an implicit-lifetime type.

This concept must not be confused with a trivial type.

A type can be an implicit-lifetime type without all its operations being trivial.

In general, implicit-lifetime types are types whose lifetimes can begin without invoking a constructor under certain language rules.

For example:

```cpp
struct Simple {
    int value;
};

struct Complex {
    std::string text;
};
```

`Simple` is an implicit-lifetime type.

However, `Complex`, given its non-trivial destructor and its class-type characteristics, is not an implicit-lifetime type.

This distinction is important because some lifetime-starting mechanisms are valid only for implicit-lifetime types.

### **Beginning a Lifetime Does Not Mean Initialization**

A common mistake is to assume that when an object's lifetime begins, its constructor is also executed.

This assumption is incorrect.

Beginning an object's lifetime and initializing it are two different concepts.

For example:

```cpp
struct Data {
    int first;
    int second;
};
```

If we begin the lifetime of a `Data` object without initializing it, we must not assume that `first` and `second` have been initialized.

In fact, its subobjects may not yet have begun their own lifetimes or may not have usable values.

Therefore:

- An object's lifetime can begin.
- Its subobjects do not necessarily begin their lifetimes.
- Its constructors are not necessarily executed.
- Initialization does not necessarily take place.

This distinction is essential when using lifetime-management APIs.

## **The New std::start_lifetime Facility in C++26**

One important change related to P3726R2 is the introduction of the `std::start_lifetime` function.

This function is designed to begin the lifetime of an aggregate of an implicit-lifetime type.

Its proposed signature is:

```cpp
namespace std {

    template<class T>
    constexpr void start_lifetime(T& r) noexcept;

}
```

This function differs significantly from previously available lifetime-management APIs.

### **How std::start_lifetime Works**

`std::start_lifetime` has the following characteristics:

- It begins only the lifetime of the specified object.
- It does not invoke the object's constructors.
- It does not perform initialization.
- It does not recursively begin the lifetimes of its subobjects.
- If the object is already within its lifetime, it does nothing.
- If the object is a member of a `union`, that member becomes the active member.

Additionally, `T` must be a complete type and an implicit-lifetime aggregate.

### **Usage Example**

```cpp
#include <memory>

struct Data {
    int first;
    int second;
};

union Storage {
    Data data;
    int value;
};

int main() {
    Storage storage;

    std::start_lifetime(storage.data);

    ::new (&storage.data.first) int(10);

    storage.data.second = 20;
}
```

In this example:

- First, `Storage` is created.
- Then, the lifetime of `storage.data` begins.
- The `data` member becomes the active member.
- `std::start_lifetime()` does not execute any constructors.
- Next, the lifetime of `first` begins using placement new.
- Finally, the value of `second` is assigned.

Notice that `std::start_lifetime()` does not, by itself, begin the lifetimes of `first` and `second`.

This characteristic allows us to manage the lifetimes of individual members independently in data structures.

### **The Difference Between std::start_lifetime and std::start_lifetime_as**

Although these two functions have similar names, they serve different purposes.

| Feature                            | `std::start_lifetime`                          | `std::start_lifetime_as`                              |
| ---------------------------------- | ---------------------------------------------- | ----------------------------------------------------- |
| Purpose                            | Begins the lifetime of an existing object      | Begins the lifetime of an object in specified storage |
| Parameter                          | `T&`                                           | `void*`                                               |
| Requires an implicit-lifetime type | Yes                                            | Yes                                                   |
| Requires an aggregate              | Yes                                            | No                                                    |
| Begins subobject lifetimes         | No                                             | Recursively for implicit-lifetime subobjects          |
| Executes constructors              | No                                             | No                                                    |
| Important use case                 | Lifetime management during constant evaluation | Creating objects in raw storage                       |

An important distinction is that `std::start_lifetime_as` was introduced before C++26 and is available in the C++23 standard library.

However, `std::start_lifetime` is a new library facility associated with the changes in P3726R2.

## **Managing Arrays Inside Union**

One important application of the new changes is implementing containers that use fixed storage.

For example, suppose we want to design a structure similar to `std::inplace_vector`.

Such a structure must be able to reserve memory for several objects in advance while allowing access only to the objects that have actually been constructed.

### **The FixedVector Implementation Problem**

Consider the following example:

```cpp
template <typename T, std::size_t N>
struct FixedVector {
    union {
        T storage[N];
    };

    std::size_t size = 0;
};
```

In this structure, an array is placed inside a shared storage region to hold the objects.

Suppose `N` is 10, but only three objects have currently been constructed in the array.

In this situation:

- Memory for 10 objects has been reserved.
- Only three elements have active lifetimes.
- The remaining seven elements have not yet been constructed.

This is exactly the behavior we expect from a fixed-capacity container.

### **The Role of std::start_lifetime in FixedVector**

Under the revised design in P3726R2, we can explicitly begin the lifetime of the array itself without automatically beginning the lifetimes of all its elements.

For example:

```cpp
#include <cstddef>
#include <memory>
#include <string>

template <typename T, std::size_t N>
struct FixedVector {
    union {
        T storage[N];
    };

    std::size_t size = 0;

    constexpr FixedVector() {
        std::start_lifetime(storage);
    }

    constexpr ~FixedVector() {
        std::destroy(storage, storage + size);
    }

    constexpr void push_back(const T& value) {
        ::new (storage + size) T(value);
        ++size;
    }
};
```

In this example:

- First, the lifetime of the array begins.
- However, the lifetimes of its individual elements do not begin automatically.
- When `push_back()` is called, a new element is constructed.
- The `size` variable tracks the number of constructed elements.
- When the container is destroyed, only the constructed elements are destroyed.

This pattern is particularly useful for implementing static and in-place containers.

An important note: the code above is an educational illustration of the lifetime changes. A complete professional container implementation must also correctly handle exceptions, Copy/Move operations, capacity overflow, and Insert/Erase operations.

### **Improvements to Constant Evaluation**

One of the goals of P3726R2 is to improve support for containers such as `std::inplace_vector` during constant evaluation.

For example:

```cpp
constexpr std::inplace_vector<int, 4> values = {1, 2};
```

In implementations that use `union` for storage, only two elements of the array may have active lifetimes.

The new constant-expression rules specify that array elements of a `union` whose lifetimes have not yet begun must not be treated as active, initialized elements.

This helps prevent constant expressions from becoming invalid because of array elements that have not been constructed.

## **Practical Applications of Trivial Unions**

The new changes are not merely about making `union` easier to write. They have important applications in data structure design and low-level systems programming.

### **Implementing In-place Containers**

Containers such as `std::inplace_vector` need to reserve their required storage in advance.

However, they do not want to execute the constructors of all elements when the container is created.

With the new rules, `union` can provide this shared storage without requiring custom constructors and destructors.

### **Implementing Memory Pools**

Memory pools typically reserve a large memory region for storing different objects.

For example:

```cpp
#include <string>

union ObjectStorage {
    int integer;
    double decimal;
    std::string text;
};
```

Such a structure can be used to provide shared storage for different object types.

However, the lifetime of each object must still be managed correctly.

### **Implementing Custom Variants**

In some systems, we need to store several different types of data in the same shared storage region.

For example:

- Integer
- Floating-point
- String
- Custom Object

In such situations, `union` can provide shared storage for all these types.

Alongside it, a discriminator identifies which type is currently active.

### **Applications in Embedded Systems**

In embedded applications, precise memory management and reducing dynamic allocations are often important.

Using `union` can help create shared storage and provide precise control over object lifetimes.

For example, in a memory-constrained system, we may want to reuse a buffer to hold different objects at different times.

However, this requires careful management of alignment, lifetime, and the active member.

### **Applications in ABI and Low-level Programming**

One of the important motivations behind P3074R7 was avoiding unnecessary costs associated with non-trivial constructors and destructors.

For example, an empty destructor may appear to do nothing, but its non-trivial nature can still affect code generation.

In some ABIs, additional information, such as an array cookie, may be required to manage arrays of objects with non-trivial destructors.

Therefore, destructor triviality is not merely a cosmetic property and can affect system layout and performance.

However, we should not assume that the new changes guarantee identical layouts for all unions or identical ABIs across all programs.

## **Comparing Union and std::variant**

An important question is why we still need `union` when `std::variant` already exists.

Both provide a way to store different types of data in shared memory, but their design philosophies are different.

### **Introduction to std::variant**

`std::variant` was added to the standard library in C++17.

It is a type-safe discriminated union.

For example:

```cpp
#include <iostream>
#include <string>
#include <variant>

int main() {
    std::variant<int, double, std::string> value;

    value = 42;

    std::cout << std::get<int>(value) << '\n';

    value = std::string("Hello");

    std::cout << std::get<std::string>(value) << '\n';
}
```

In this example, `std::variant` manages the following operations internally:

- Identifying the active alternative
- Invoking the constructor of the new alternative
- Destroying the previous alternative
- Managing exceptions during alternative changes
- Checking types when accessing stored values

Therefore, we do not need to manage all these operations manually.

### **Fundamental Differences**

| Feature                       | `union`                              | `std::variant`                      |
| ----------------------------- | ------------------------------------ | ----------------------------------- |
| Category                      | Language feature                     | Standard library type               |
| Active member management      | Manual or custom implementation      | Automatic                           |
| Type safety                   | Requires programmer management       | Type-safe                           |
| Lifetime management           | Primarily manual                     | Automatic                           |
| Support for non-trivial types | Requires correct lifetime management | Managed internally                  |
| Discriminator                 | Usually manual                       | Internal                            |
| Exception safety              | Programmer's responsibility          | Managed by the library              |
| Storage control               | Direct and low-level                 | Abstracted                          |
| Suitable for                  | Low-level storage                    | General-purpose, type-safe variants |

### **When Is Union a Better Choice?**

Using `union` makes sense when:

- We need direct control over object lifetimes.
- We want to design custom storage.
- We are implementing a container or memory pool.
- We need precise control over layout and ABI.
- We want to use low-level language facilities.

### **When Is std::variant a Better Choice?**

For most ordinary programming tasks, `std::variant` is a more suitable choice.

For example, if we want a variable that can hold one of several different types of data, it is generally better to use `std::variant`.

It allows us to delegate lifetime management and active alternative tracking to the standard library.

**Note:** Using `union` is not necessarily faster than using `std::variant`. The choice between them should be based on actual requirements involving memory control, lifetime management, type safety, and ABI.

## **Common Mistakes When Using Modern Unions**

### **Assuming the First Member Is Active**

In C++26, we must not assume that the first member of a `union` automatically becomes active after default construction.

This behavior was proposed in the original version of P3074R7, but P3726R2 revised it.

Therefore, before using a particular member, we must begin its lifetime according to the language rules.

### **Assuming the Destructor Is Invoked Automatically**

A trivial destructor for a `union` does not mean that its members are automatically destroyed.

For example:

```cpp
#include <memory>
#include <string>

union Data {
    std::string text;
};

int main() {
    Data data;

    std::construct_at(&data.text, "Hello");

    std::destroy_at(&data.text);
}
```

In this example, if we forget to destroy `text`, the resources owned by `std::string` will not be released correctly.

### **Accessing an Inactive Member**

One of the most dangerous mistakes is accessing a member whose lifetime has not begun or has already ended.

For example, suppose `text` is the active member:

```cpp
#include <memory>
#include <string>

union Data {
    int number;
    std::string text;
};

int main() {
    Data data;

    std::construct_at(&data.text, "Hello");

    int value = data.number;
}
```

In this example, we cannot read `number` as a valid `int` merely because it occupies the same memory region.

Such an operation may result in undefined behavior.

### **Forgetting Exception Management**

Suppose we want to change the active member from one type to another.

If the constructor of the new member throws an exception, we must correctly manage the discriminator and the lifetime of the previous member.

For example, we must not update the discriminator to the new type before construction succeeds.

Otherwise, the program may assume that the new object has been constructed even though its lifetime has not begun.

### **Confusing Uninitialized and Zero-initialized Objects**

When we begin an object's lifetime without initialization, we must not assume that its values are zero.

For example:

```cpp
union Data {
    int number;
};
```

Beginning the lifetime of `number` alone does not guarantee that its value is zero.

Consequently, we must initialize it or perform another valid operation to establish its value before reading it.

### **Confusing Undefined Behavior and Erroneous Behavior**

In modern C++ standards, the distinction between undefined behavior and erroneous behavior is important.

These two concepts are not identical.

- **Undefined Behavior:** The standard imposes no specific requirements on the behavior of the program.
- **Erroneous Behavior:** The program performs an operation that the standard classifies as erroneous, and the implementation may diagnose and report it.

We must also distinguish between the following situations:

- An object whose lifetime has not yet begun.
- An object whose lifetime has begun but whose value is not valid or specified.
- An object whose lifetime has ended.
- A member that is inactive within a `union`.

These situations are not equivalent from the perspective of the object model and the rules governing access to objects.

Therefore, whenever we access a member, we must ensure that its lifetime has begun and that the intended operation is valid under the standard rules.

## **Important Considerations for Professional Union Design**

When using `union` in real-world projects, several principles must be followed.

**Active Member Management:** We must always know which member is active. Using a discriminator for Tagged Unions is an appropriate approach.

**Lifetime Management:** Constructors and destructors of non-trivial members must be managed correctly.

**Exception Management:** When changing the active member, the object's state must be well-defined if construction fails.

**Copy and Move Management:** Copying the memory of a `union` does not necessarily mean correctly copying the resources of its active member. Appropriate Copy and Move operations must be designed when non-trivial types are involved.

**Alignment:** Storage must satisfy the alignment requirements of the object. A `union` naturally provides alignment suitable for its most strictly aligned member, but this must still be considered when designing custom storage.

**Avoiding Invalid Type Punning:** The fact that two members occupy the same memory region does not mean that either member can be read at any time. The active member rules, Common Initial Sequence rules, and other standard exceptions must be respected.

**Do Not Make ABI Assumptions:** Trivial constructors and destructors do not guarantee identical layouts or ABI behavior across all compilers.

## **Feature-test Macro**

To determine whether a compiler supports Trivial Unions, we can use the following feature-test macro:

```cpp
__cpp_trivial_union
```

In P3074R7, its proposed value was `202502L`.

However, P3726R2 changed this macro's value for the revised specification and proposed the new value as `2026XXL`.

We can check compiler support using the following structure:

```cpp
#include <version>

#ifdef __cpp_trivial_union
    #if __cpp_trivial_union >= 2026'000L
        // Updated trivial union support
    #elif __cpp_trivial_union >= 202502L
        // Original P3074R7 support
    #endif
#endif
```

Note that `2026XXL` in the proposal is a placeholder and must not be treated as the final feature-test macro value.

Additionally, compiler support for a feature does not necessarily mean that all related revisions are fully supported.

To check support for `std::start_lifetime`, we must also check the corresponding standard library feature-test macro:

```cpp
__cpp_lib_start_lifetime
```

This macro is proposed in P3726R2 for the new library facility.

## **Summary**

The changes to Trivial Unions in C++26 make `union` easier and more practical to use when designing low-level storage.

The most important benefits include:

- Allowing the default constructor to be trivial under the new conditions, even when members have non-trivial constructors.
- Allowing the implicitly declared destructor to be trivial under the new conditions, even when members have non-trivial destructors.
- Reducing the need for custom empty constructors and destructors.
- Simplifying the implementation of uninitialized storage.
- Making it easier to implement in-place containers.
- Improving constant evaluation support in union-based data structures.
- Introducing `std::start_lifetime` as an explicit mechanism for beginning the lifetime of an aggregate.

However, the most important point to remember is:

**A trivial union does not mean that the lifetimes of its internal members are managed automatically.**

These changes simply relax the restrictions associated with special member functions. The responsibility for correctly managing the lifetimes of non-trivial members still belongs to the programmer.

Therefore, if we need a general-purpose, type-safe variant, `std::variant` remains an appropriate choice. However, if we are designing a memory pool, fixed-capacity container, or low-level storage mechanism, the new `union` capabilities in C++26 provide valuable additional flexibility.

## **Standardization References**

For a more detailed examination of these changes, consult the original proposals:

- [**P3074R7 – Trivial Unions (was std::uninitialized\<T>)**](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3074r7.html?utm_source=chatgpt.com): The original proposal for revising the default constructor and destructor rules of `union`.
- [**P3726R2 – Adjustments to Union Lifetime Rules**](https://www.open-std.org/Jtc1/sc22/wg21/docs/papers/2026/p3726r2.html?utm_source=chatgpt.com): Revisions concerning lifetime beginning, constant evaluation, and the introduction of `std::start_lifetime`.
- [**WG21 N5007 – Hagenberg Meeting Minutes**](https://www.open-std.org/jtc1/sc22/WG21/docs/papers/2025/n5007.pdf?utm_source=chatgpt.com#page=18): Meeting documentation for the session in which P3074R7 was added to the C++26 Working Draft.

These two proposals should be studied together because P3726R2 revises some of the original rules introduced by P3074R7.

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>