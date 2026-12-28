<div align="center">

[🇺🇸 English](./structured-bindings-improvements.md) | [🇮🇷 فارسی](../../fa/cpp26/structured-bindings-improvements.md)

</div>

---

# **Structured Bindings Improvements in C++26**

## **Introduction**

The **Structured Bindings** feature was introduced in C++17, making it possible to decompose an object into its constituent elements. This feature improves code readability, particularly when working with `std::tuple`, `std::pair`, arrays, and aggregate types.

For example, before C++17, we typically accessed the elements of a `std::pair` using `first` and `second`:

```cpp
std::pair<int, std::string> getUser();

auto user = getUser();

int id = user.first;
std::string name = user.second;
```

Since C++17, however, we can extract the object's elements directly:

```cpp
auto [id, name] = getUser();
```

Despite the widespread use of this feature, the original design had several limitations. For example:

- Structured Bindings could not be used directly in an `if` condition.
- We could not extract an unspecified number of elements from an object using a `pack`.
- We could not define an attribute independently for each binding.
- Using `constexpr` with Structured Bindings was not permitted.

C++26 introduces several important improvements to address these limitations.

The most important proposals related to these changes are:

| Proposal | Topic                                                               |
| -------- | ------------------------------------------------------------------- |
| P0963R3  | Structured Binding Declaration as a Condition                       |
| P1061R10 | Structured Bindings Can Introduce a Pack                            |
| P0609R3  | Attributes for Structured Bindings                                  |
| P2686R5  | Constexpr Structured Bindings and References to Constexpr Variables |

In the following sections, we will examine each feature in terms of language design, semantics, and practical applications.

## **Improvement 1: Using Structured Bindings in Conditions**

### **Limitations in Previous C++ Versions**

Before C++26, a Structured Binding Declaration could not be used as a condition in `if`, `while`, or `switch` statements.

For example, suppose we have a function that returns a `std::pair`:

```cpp
std::pair<int, bool> findUser();

auto [id, found] = findUser();

if (found) {
    // User was found
}
```

The problem with this approach is that the variables `id` and `found` remain accessible outside the condition, even though we may only need them inside it.

Another approach is to use an initializer in an `if` condition, which has been available since C++17:

```cpp
if (auto result = findUser(); result.second) {
    auto [id, found] = result;

    // Use id and found
}
```

This approach restricts the scope of the `result` variable, but we still have to obtain the object first and then decompose it.

### **The New Feature in C++26**

Proposal P0963R3 addresses this limitation.

Starting with C++26, we can use a Structured Binding Declaration directly as a condition:

```cpp
if (auto [id, found] = findUser()) {
    // Use id and found
}
```

In this example, we no longer need to declare an intermediate variable named `result`.

More importantly, however, the `if` condition is not necessarily determined by one of the bindings.

Instead, the condition is evaluated based on the **original object before decomposition**.

### **How the Condition Is Evaluated**

To better understand this behavior, consider the following structure:

```cpp
struct SearchResult {
    int id;
    bool found;

    explicit operator bool() const noexcept {
        return found;
    }
};
```

The following function returns an object of this type:

```cpp
SearchResult searchUser() {
    return {42, true};
}
```

We can now write:

```cpp
if (auto [id, found] = searchUser()) {
    std::cout << "User ID: " << id << '\n';
}
```

What happens in this example?

1. The `searchUser()` function is executed.
2. The resulting object is stored as the underlying entity of the Structured Binding.
3. The object's boolean value is checked using contextual conversion to `bool`.
4. The object's elements are bound to `id` and `found`.
5. If the condition evaluates to `true`, the body of the `if` statement is executed.

Therefore, the condition is determined by the `operator bool()` defined for `SearchResult`, not directly by the value of `found`.

This distinction is important because the decision about whether an operation succeeded may depend on information that is not available among the extracted elements.

For example, an algorithm may calculate its success status in advance and store it in the resulting object. In such a situation, checking the extracted elements again to determine whether the operation succeeded would be unnecessary.

### **The Difference Between the Condition and Decomposition**

One important design detail of P0963R3 is that decomposition is not performed conditionally.

For example, consider the following code:

```cpp
std::optional<int> getValue();

if (auto [value] = getValue()) {
    // Use value
}
```

We should not assume that decomposition is skipped when the `optional` is empty.

The Structured Binding must still follow the decomposition rules, and the original object is initialized before the condition is checked.

Consequently, this feature does not introduce a `conditionally destructurable` capability for types such as `std::optional`.

In other words, if a type can only expose its elements when it is valid, C++26 Structured Bindings do not automatically provide that behavior.

For such scenarios, other suitable language features and patterns, such as Pattern Matching, are needed.

### **Examining the Order of Evaluation**

Another important consideration is the order in which the condition and decomposition are evaluated.

In the final design of this proposal, the original object is constructed first, its condition is evaluated next, and the bindings are initialized afterward.

This decision is important for avoiding problems such as accessing objects that have already been moved from.

For example, suppose a function returns an object containing two iterators, and its conversion to `bool` determines whether the range is valid.

```cpp
struct RangeResult {
    std::unique_ptr<int> first;
    std::unique_ptr<int> last;

    explicit operator bool() const noexcept {
        return first != nullptr && last != nullptr;
    }
};
```

If decomposition were performed before checking the condition, move operations on the object's elements could potentially change the state of the original object, causing the condition to produce an unexpected result.

This is why the evaluation order in P0963R3 is particularly important.

### **Scope and Lifetime Management**

In terms of scope, this feature behaves similarly to other declarations used in conditions.

The extracted variables are accessible within the scope associated with the selection statement.

For example:

```cpp
if (auto [id, found] = findUser()) {
    std::cout << id;
} else {
    std::cout << "Not found";
}

// id and found are no longer accessible here
```

In this example, `id` and `found` are accessible in both the `if` and `else` branches, but they go out of scope when the selection statement ends.

Regarding lifetime, the underlying entity remains alive until the end of the scope associated with the selection statement.

Therefore, if the initializer creates a temporary object, its lifetime is managed according to the lifetime rules applicable to Structured Bindings and conditions.

### **Using Structured Bindings in switch**

This feature is not limited to `if`; it can also be used with `switch`.

```cpp
struct Command {
    int type;
    int value;

    explicit operator int() const noexcept {
        return type;
    }
};

Command getCommand();

switch (auto [type, value] = getCommand()) {
    case 1:
        std::cout << value;
        break;

    case 2:
        std::cout << "Another command";
        break;
}
```

In this example, the value used to select a `case` is obtained from the underlying entity.

Note that, for `switch`, the conversion must satisfy the integral or enumeration conversion rules applicable to `switch`. Having an `operator bool()` alone is not sufficient to use an object in a `switch` statement.

### **Using Structured Bindings in while and for**

A Structured Binding Declaration can also be used as a condition in `while` and `for` statements.

```cpp
while (auto [value, valid] = readNext()) {
    process(value);
}
```

In this example, the condition is determined by the boolean conversion of the original object, not by the `valid` variable.

We can also use this feature in the condition of a `for` statement:

```cpp
for (; auto [value, valid] = readNext();) {
    process(value);
}
```

This feature is particularly useful for APIs that return a result object at each step.

### **Limitations and Important Considerations**

- Decomposition must still be valid for the specified type.
- The condition is evaluated based on the underlying entity, not the extracted bindings.
- Conversion to `bool` must satisfy the contextual conversion rules.
- For `switch`, the conversion rules specific to `switch` must be satisfied.
- This feature is not a replacement for Pattern Matching.
- This syntax is most appropriate when the original object itself can determine the success or status of an operation.

## **Improvement 2: Introducing Structured Binding Packs**

### **Limitations in Previous C++ Versions**

One of the most important limitations of Structured Bindings before C++26 was that the number of bindings had to be specified explicitly.

For example:

```cpp
auto tuple = std::tuple{10, 20, 30};

auto [first, second, third] = tuple;
```

If the number of tuple elements is not known when writing the code, we can no longer use Structured Bindings directly.

Suppose we have a function template that needs to calculate the sum of all elements in a tuple.

In previous C++ versions, we typically used `std::apply`, `std::index_sequence`, or a combination of template metaprogramming techniques.

For example:

```cpp
#include <tuple>
#include <utility>

template <typename Tuple, std::size_t... Is>
constexpr auto sumImpl(
    const Tuple& tuple,
    std::index_sequence<Is...>)
{
    return (std::get<Is>(tuple) + ...);
}

template <typename Tuple>
constexpr auto sum(const Tuple& tuple) {
    return sumImpl(
        tuple,
        std::make_index_sequence<
            std::tuple_size_v<Tuple>
        >{}
    );
}
```

This approach is perfectly valid, but it introduces a considerable amount of boilerplate code for many relatively simple operations.

### **The New Feature in C++26**

Proposal P1061R10 makes it possible to introduce a `pack` in a Structured Binding list.

This means that instead of specifying every binding, we can use `...`.

```cpp
auto tuple = std::tuple{10, 20, 30};

auto [...elements] = tuple;
```

In this example, `elements` is a Structured Binding Pack containing the three elements of the tuple.

This feature makes it possible to use tuple elements directly in operations based on parameter packs.

### **How to Define a Pack**

Suppose we have the following tuple:

```cpp
std::tuple<int, double, std::string> data{
    10,
    3.14,
    "Hello"
};
```

We can now use several different forms of decomposition.

```cpp
auto [...elements] = data;
```

In this case, all elements are placed in the pack named `elements`.

Another possibility is:

```cpp
auto [first, ...rest] = data;
```

In this case:

- `first` is bound to the first element.
- `rest` contains all the remaining elements.

We can also place the pack in the middle of the binding list:

```cpp
auto [first, ...middle, last] = data;
```

In this example:

- `first` is the first element.
- `middle` contains the elements between the first and last elements.
- `last` is the final element.

An important point is that, unlike in some programming languages, the pack does not necessarily have to appear at the end of the list.

### **Rules for Defining Packs**

The main rules for Structured Binding Packs are:

- Each Structured Binding Declaration can contain at most one pack.
- The pack can appear at any position in the binding list.
- The number of pack elements is determined by the number of elements in the object and the explicitly specified bindings.
- The pack can be empty.
- A Structured Binding Pack must be declared inside a templated entity.

The last point is particularly important.

In the final version of P1061R10, the ability to define a Structured Binding Pack in a non-template context was removed.

For example, the following code is not valid as a standalone declaration outside a templated entity:

```cpp
void process() {
    auto tuple = std::tuple{1, 2, 3};

    auto [...elements] = tuple;
}
```

However, we can use it inside a function template:

```cpp
template <typename Tuple>
void process(const Tuple& tuple) {
    auto [...elements] = tuple;

    // Use elements as a pack
}
```

This restriction is the result of the proposal's final design decisions. Examples from earlier versions of P1061 should not be assumed to follow the same rules as the R10 version.

### **Using Pack Expansion**

The most important application of Structured Binding Packs is the ability to use them in Pack Expansion.

For example, suppose we want to calculate the sum of all elements in a tuple.

```cpp
#include <tuple>

template <typename Tuple>
constexpr auto sum(const Tuple& tuple) {
    auto [...elements] = tuple;

    return (elements + ...);
}

int main() {
    constexpr auto values = std::tuple{10, 20, 30};

    static_assert(sum(values) == 60);
}
```

In this example:

1. The tuple elements are extracted.
2. All elements are placed in the pack named `elements`.
3. A Fold Expression is used to add all the elements together.

The following expression:

```cpp
(elements + ...)
```

is a unary right fold and is conceptually equivalent to:

```cpp
10 + (20 + 30)
```

Of course, the element types must support the `+` operator.

### **Calculating the Dot Product**

One practical application of this feature is calculating the Dot Product of two tuples.

In previous C++ versions, we typically needed `std::apply` or `std::index_sequence` to perform this operation.

With Structured Binding Packs, however, we can write a simpler implementation:

```cpp
#include <tuple>
#include <type_traits>

template <typename P, typename Q>
constexpr auto dotProduct(const P& p, const Q& q) {
    auto [...ps] = p;
    auto [...qs] = q;

    static_assert(
        sizeof...(ps) == sizeof...(qs),
        "Tuples must have the same number of elements"
    );

    return (ps * qs + ...);
}

int main() {
    constexpr auto a = std::tuple{1, 2, 3};
    constexpr auto b = std::tuple{4, 5, 6};

    static_assert(dotProduct(a, b) == 32);
}
```

In this example:

\\[ 1 \times 4 + 2 \times 5 + 3 \times 6 = 32 \\]

The `sizeof...` operator determines the number of elements in a pack.

An important point is that having the same number of elements in both packs is not sufficient to make the operation valid. The element types must also support multiplication and addition.

### **Using Pack Indexing**

Pack Indexing is another feature introduced in C++26. It makes it possible to access a specific element of a pack directly.

This feature was standardized through proposal P2662R3.

Suppose we have a pack named `elements`:

```cpp
template <typename Tuple>
constexpr auto getSecond(const Tuple& tuple) {
    auto [...elements] = tuple;

    return elements...[1];
}
```

The following expression:

```cpp
elements...[1]
```

accesses the second element of the pack.

Note that indexing starts at zero.

For example:

```cpp
template <typename Tuple>
constexpr auto getFirst(const Tuple& tuple) {
    auto [...elements] = tuple;

    return elements...[0];
}
```

This feature is useful when we need random access to a specific element of a pack.

However, the index must be a valid constant expression of type `std::size_t`, and it must be within the range of the pack's number of elements.

For example, accessing an out-of-range index results in a compilation error.

```cpp
template <typename Tuple>
constexpr auto getElement(const Tuple& tuple) {
    auto [...elements] = tuple;

    return elements...[10];
}
```

If the tuple contains fewer than 11 elements, this code is not valid.

### **Using Expansion Statements**

Another important C++26 feature is the introduction of Expansion Statements with the new `template for` syntax.

This feature is proposed in P1306R5.

Expansion Statements make it possible to expand a set of statements for every element of a structure whose number of elements is known at compile time.

For example:

```cpp
#include <iostream>
#include <tuple>

int main() {
    auto values = std::tuple{
        10,
        20,
        30,
        40
    };

    template for (auto value : values) {
        std::cout << value << '\n';
    }
}
```

In this example, the body of `template for` is expanded separately for each element of the tuple.

An important point is that `template for` is not an ordinary runtime loop. It is an expansion statement that expands the program's structure at compile time.

This feature is also not limited to tuples; it can be used with types that support decomposition.

For example:

```cpp
struct Point {
    int x;
    int y;
    int z;
};

int main() {
    Point point{10, 20, 30};

    template for (const auto& value : point) {
        std::cout << value << '\n';
    }
}
```

In this example, the members of `Point` are processed in order.

Note that `template for` can also be used independently of Structured Binding Packs.

Nevertheless, combining these two features provides powerful capabilities for generic programming.

### **A Simpler Implementation of std::apply**

One interesting application of Structured Binding Packs is simplifying the implementation of `std::apply`.

In previous C++ versions, extracting tuple elements and passing them to a callable typically required `std::index_sequence` and `std::get`.

With the new feature, we can use a simpler structure:

```cpp
#include <functional>
#include <tuple>
#include <utility>

template <typename F, typename Tuple>
constexpr decltype(auto) apply(F&& function, Tuple&& tuple) {
    auto&& [...elements] = tuple;

    return std::invoke(
        std::forward<F>(function),
        std::forward_like<Tuple>(elements)...
    );
}
```

In this implementation:

- All tuple elements are extracted into a pack.
- Pack Expansion is used to pass all the elements.
- `std::forward_like` is used to preserve the appropriate reference qualification and value category of the elements.

This example demonstrates that Structured Binding Packs can also be useful when implementing certain general-purpose standard library utilities.

However, this code is an educational example of the implementation idea and should not be considered a complete, direct replacement for `std::apply` in the standard library.

### **Limitations of Structured Binding Packs**

There are several important points to consider when using this feature:

- Each declaration can contain only one Structured Binding Pack.
- The pack must be defined inside a templated entity.
- The number of pack elements depends on the structured binding size of the original type.
- When using Fold Expressions, the restrictions related to operators and empty packs must be considered.
- Pack Indexing requires a compile-time constant index.
- This feature does not, by itself, replace all the capabilities of `std::tuple`, `std::apply`, or `std::index_sequence`.

## **Improvement 3: Attribute Support for Structured Bindings**

### **Limitations in Previous C++ Versions**

C++17 allowed attributes to be used in a Structured Binding Declaration.

For example:

```cpp
[[maybe_unused]]
auto [id, name] = getUser();
```

However, in this case, the attribute applied to the underlying entity rather than independently to each binding.

As a result, it was not possible to specify an attribute for a particular element.

Proposal P0609R3 addresses this limitation.

### **The New Feature in C++26**

Starting with C++26, we can place an attribute directly after the name of each binding.

For example:

```cpp
auto [id, name [[maybe_unused]]] = getUser();
```

In this example, the attribute applies only to the binding named `name`.

Therefore, if `name` is not used, the compiler can suppress the corresponding unused-variable warning according to the semantics of `maybe_unused`.

### **Using Different Attributes**

This feature is not limited to `[[maybe_unused]]`.

In fact, P0609R3 makes it possible to use standard and implementation-specific attributes for each binding, provided that each attribute is compatible with the relevant context and its associated rules.

For example, a compiler may provide implementation-specific attributes for static analysis or thread safety.

```cpp
auto [data, lock [[vendor::guarded_by(mutex)]]] = getData();
```

This example is intended only to demonstrate the syntax for implementation-specific attributes. The attribute's name and semantics depend on the compiler or tool being used.

### **The Difference Between Declaration Attributes and Binding Attributes**

In this version, we must distinguish between two different locations for attributes.

```cpp
[[maybe_unused]]
auto [id, name] = getUser();
```

In this case, the attribute applies to the declaration.

However:

```cpp
auto [id, name [[maybe_unused]]] = getUser();
```

In this case, the attribute applies specifically to the binding named `name`.

This distinction is particularly important for static analysis tools, diagnostics, and compiler-specific annotations.

### **Important Considerations**

- Attributes associated with individual bindings must appear after the name of the corresponding binding.
- Declaration-level attributes can still be used.
- Each attribute must be compatible with its context.
- This feature does not change the fundamental decomposition mechanism.
- Its primary purpose is to provide more control over diagnostics and annotations for individual bindings.

## **Improvement 4: constexpr Structured Bindings Support**

### **Limitations in Previous C++ Versions**

In previous C++ versions, it was not possible to declare a Structured Binding using `constexpr`.

For example, the following code is not valid in C++23:

```cpp
constexpr auto [x, y] = std::pair{10, 20};
```

This limitation was inconvenient in certain compile-time programming scenarios.

For example, suppose a function or algorithm needs to extract the elements of a tuple at compile time and perform calculations based on them.

In such situations, being able to use Structured Bindings directly could simplify the code.

### **The New Feature in C++26**

Proposal P2686R5 makes it possible to use `constexpr` with Structured Bindings.

Consequently, the following code will be valid in C++26:

```cpp
#include <utility>

constexpr auto [x, y] = std::pair{10, 20};

static_assert(x == 10);
static_assert(y == 20);
```

The bindings `x` and `y` can now be used in constant expressions.

This is particularly important for template metaprogramming and compile-time computation.

### **Using Structured Bindings with Aggregate Types**

This feature is also useful for aggregates.

```cpp
struct Point {
    int x;
    int y;
};

constexpr Point point{10, 20};

constexpr auto [x, y] = point;

static_assert(x == 10);
static_assert(y == 20);
```

In this example, both bindings can be used at compile time.

### **Using Structured Bindings in constexpr Functions**

One important application of this feature is using Structured Bindings inside `constexpr` functions.

```cpp
struct Point {
    int x;
    int y;
};

constexpr int calculateDistanceSquared(Point point) {
    constexpr auto [x, y] = point;

    return x * x + y * y;
}

static_assert(
    calculateDistanceSquared({3, 4}) == 25
);
```

In this example, the elements of `Point` are extracted, and the calculation is performed at compile time.

However, it is important to understand that allowing `constexpr` in a declaration does not guarantee constant evaluation for every input or expression. All general constant-expression restrictions must still be satisfied.

### **The Relationship with constexpr References**

One important aspect of P2686R5 is that its changes are not limited to Structured Bindings.

This proposal also changes the rules related to `constexpr` references and pointers.

In previous C++ versions, a `constexpr` reference could not generally refer to objects with automatic storage duration.

For example:

```cpp
void test() {
    int value = 10;

    constexpr int& ref = value;
}
```

This code was not valid under previous standards.

However, P2686R5 reduces this limitation by introducing an approach based on **Symbolic Addressing**.

With this approach, during constant evaluation, a reference identifies a specific object without necessarily being treated merely as a constant memory address.

Consequently, the example above will be valid in C++26.

### **Understanding Symbolic Addressing**

To better understand this concept, we need to consider the difference between an object's address and the identity of the object itself.

Suppose we have the following function:

```cpp
void test() {
    int value = 10;

    constexpr int* ptr = &value;
}
```

From a memory-address perspective, the value of `&value` may differ between executions because the object has automatic storage duration.

However, during constant evaluation, it is possible to track the specific object to which a reference or pointer refers.

The Symbolic Addressing approach makes it possible to preserve this information.

Consequently, constant evaluation can treat the identity of an object independently of its physical memory address.

This change is not limited to Structured Bindings; it also affects the behavior of `constexpr` pointers and references.

### **Limitations of constexpr References**

Despite the increased flexibility, some restrictions still apply.

For example:

- A `constexpr` reference associated with automatic storage duration cannot be used beyond the lifetime of its original object.
- A reference that depends on a local object cannot be used as the initializer of a static variable.
- Restrictions related to `thread_local` must still be respected.
- The use of automatic variables in lambdas remains subject to capture rules and constant-evaluation requirements.
- The changes introduced by P2686R5 do not make dangling references valid.

For example, the following code still has a problem:

```cpp
int& getReference(int value) {
    return value;
}

void test() {
    constexpr int& ref = getReference(10);
}
```

The reason is that the resulting reference refers to an object whose lifetime is no longer valid.

### **The Difference Between constexpr Structured Bindings for Arrays and Tuples**

One important detail of P2686R5 concerns the different decomposition models used by different types.

For Structured Bindings involving arrays and classes, bindings are connected to the subobjects of the underlying entity in a specific way.

However, for tuple-like types, the decomposition protocol uses `std::tuple_size`, `std::tuple_element`, and `get`.

This distinction becomes important during constant evaluation.

For example, in a tuple with automatic storage duration, the bindings may depend on references to elements of the original object.

For this reason, simply allowing the `constexpr` keyword was not sufficient. More fundamental changes to constant-evaluation and reference rules were necessary.

P2686R5 addresses this issue through the Symbolic Addressing approach.

## **Reviewing the Fundamental Rules of Structured Bindings**

To use the new features professionally, it is also useful to review the fundamental rules of Structured Bindings.

These rules have existed since C++17, and the C++26 changes primarily extend them.

### **Decomposing Arrays**

When the initializer is an array, the number of bindings must match the number of elements in the array.

```cpp
int values[] = {10, 20, 30};

auto [a, b, c] = values;
```

In this case, the underlying entity is a new array initialized from the initializer.

If we use a reference:

```cpp
int values[] = {10, 20, 30};

auto& [a, b, c] = values;

a = 100;
```

Changing `a` also changes the first element of the original array.

### **Decomposing Tuple-like Types**

For tuple-like types, the decomposition rules are determined by the following components:

- `std::tuple_size`
- `std::tuple_element`
- The `get` function

For example:

```cpp
#include <tuple>

std::tuple<int, double, std::string> data{
    10,
    3.14,
    "Hello"
};

auto [id, value, name] = data;
```

In this case, the elements are extracted through the tuple-like decomposition protocol.

This protocol is not limited to `std::tuple` and `std::pair`. User-defined types can also support it.

### **Decomposing Class Types**

For class types, if the requirements for class decomposition are satisfied, the bindings are connected to the non-static data members.

```cpp
struct User {
    int id;
    std::string name;
};

User user{10, "Hadi"};

auto [id, name] = user;
```

An important point is that, for direct class decomposition, the relevant members must satisfy the required access and structural conditions.

More specifically, all non-static data members must belong to the same class and have the same access control, and the class must not have a base class through inheritance.

### **The Difference Between Copy and Reference**

One important aspect of Structured Bindings is that the bindings are not necessarily reference types, even though they behave like aliases to the elements of the underlying entity.

For example:

```cpp
struct Point {
    int x;
    int y;
};

Point point{10, 20};

auto [x, y] = point;
```

In this example, the underlying entity is an independent object initialized from `point`.

Therefore, changing `x` does not change `point.x`.

However, in the following case:

```cpp
auto& [x, y] = point;

x = 100;
```

The bindings are connected to the elements of the original object, so changes to them are reflected in that object.

We can also use `auto&&` to design more flexible behavior for generic code:

```cpp
template <typename T>
void process(T&& value) {
    auto&& [first, second] = value;
}
```

In this example, we must pay attention to value categories and reference collapsing.

### **const Behavior**

As with other declarations, qualifiers associated with the underlying entity affect the behavior of the bindings.

```cpp
const std::pair<int, int> values{10, 20};

auto [first, second] = values;
```

In this example, because `auto` is used without a reference, the underlying entity is an independent object initialized from the original constant object.

However:

```cpp
const auto& [first, second] = values;
```

In this case, the bindings are connected to the elements of the original object, and modifying them is not possible.

## **Practical Applications of the New Features**

### **Application in Map Lookup**

One common application of Structured Bindings is working with `std::map` and `std::unordered_map`.

For example:

```cpp
#include <iostream>
#include <unordered_map>

int main() {
    std::unordered_map<int, std::string> users;

    if (auto [iter, inserted] = users.try_emplace(10, "Hadi")) {
        std::cout << "Inserted: " << iter->second;
    } else {
        std::cout << "Already exists";
    }
}
```

In this example, `try_emplace` returns a `std::pair` containing an iterator and the insertion status.

An important point is that `std::pair` does not implicitly convert to `bool`.

Therefore, the code above is not valid as written.

To use this API correctly, we must use an initializer condition and check the second member:

```cpp
if (auto [iter, inserted] = users.try_emplace(10, "Hadi");
    inserted) {
    std::cout << "Inserted: " << iter->second;
}
```

This example still uses the older C++17 syntax and demonstrates that the new C++26 Structured Binding condition is useful only when the underlying object itself supports conversion to `bool`.

To demonstrate a direct application of the new feature, we can design a wrapper:

```cpp
#include <unordered_map>
#include <string>

struct InsertResult {
    std::unordered_map<int, std::string>::iterator iter;
    bool inserted;

    explicit operator bool() const noexcept {
        return inserted;
    }
};

InsertResult insertUser(
    std::unordered_map<int, std::string>& users,
    int id,
    std::string name)
{
    auto [iter, inserted] = users.try_emplace(id, std::move(name));

    return {iter, inserted};
}
```

We can now write:

```cpp
if (auto [iter, inserted] = insertUser(users, 10, "Hadi")) {
    // Insertion succeeded
    std::cout << iter->second;
}
```

In this example, the condition is evaluated using the `operator bool()` of `InsertResult`.

### **Application with Optional-like Results**

The new condition feature can be useful for APIs that return result objects.

For example, we can design a type similar to `std::expected` that uses `operator bool()` to indicate whether an operation succeeded.

```cpp
struct ParseResult {
    int value;
    bool success;

    explicit operator bool() const noexcept {
        return success;
    }
};

ParseResult parseInteger();

if (auto [value, success] = parseInteger()) {
    // Use the parsed value
} else {
    // Handle parsing failure
}
```

In this example, the condition is evaluated based on the object's internal `success` state. The important point, however, is that the bindings are available without having to declare an intermediate variable.

Of course, this type of API must be designed so that decomposition is valid in all its valid states.

### **Application in Generic Programming**

Structured Binding Packs can significantly reduce the complexity of generic programming.

For example, suppose a template function needs to calculate the sum of a tuple's elements:

```cpp
template <typename Tuple>
constexpr auto sumTuple(const Tuple& tuple) {
    auto [...elements] = tuple;

    return (elements + ...);
}
```

In this example, we no longer need `std::index_sequence` or a separate helper function.

We can also design algorithms that work with tuples, pairs, arrays, and decomposable aggregate types.

However, the specified type must support the Structured Binding rules.

## **Comparing the New Features with Previous C++ Versions**

The following table summarizes the most important changes.

| Feature                                           | Before C++26 | C++26   |
| ------------------------------------------------- | ------------ | ------- |
| Using Structured Bindings in an `if` condition    | Not allowed  | Allowed |
| Using Structured Bindings in a `switch` condition | Not allowed  | Allowed |
| Using Structured Bindings in a `while` condition  | Not allowed  | Allowed |
| Using Structured Bindings in a `for` condition    | Not allowed  | Allowed |
| Introducing a Structured Binding Pack             | Not allowed  | Allowed |
| Pack Expansion on bindings                        | Not allowed  | Allowed |
| Pack Indexing on a Structured Binding Pack        | Not allowed  | Allowed |
| Independent attribute for each binding            | Not allowed  | Allowed |
| `constexpr` Structured Bindings                   | Not allowed  | Allowed |

## **Examining Feature-test Macros**

To check whether a compiler supports the new features, we can use Feature-test Macros.

For Structured Bindings, the primary macro is:

```cpp
__cpp_structured_bindings
```

The values associated with the C++26 changes are:

| Value     | Feature                                       |
| --------- | --------------------------------------------- |
| `201606L` | Structured Bindings in C++17                  |
| `202403L` | Attributes for Structured Bindings            |
| `202406L` | Structured Binding Declaration as a Condition |
| `202411L` | Structured Binding Packs                      |

For example, we can check for support for Attributes:

```cpp
#if defined(__cpp_structured_bindings) && \
    __cpp_structured_bindings >= 202403L

    // Structured binding attributes are supported

#endif
```

To check for Structured Binding Packs:

```cpp
#if defined(__cpp_structured_bindings) && \
    __cpp_structured_bindings >= 202411L

    // Structured binding packs are supported

#endif
```

An important point is that a macro may have a newer value that also includes previously introduced features.

Therefore, using a `>=` comparison instead of checking for an exact value is generally more appropriate.

### **Checking constexpr Structured Bindings**

The P2686R5 proposal for `constexpr` Structured Bindings depends not only on changes related to `__cpp_structured_bindings`, but also on changes to the macros associated with `constexpr`.

Consequently, checking only the values associated with Attributes or Structured Binding Packs is not sufficient to verify full support for this feature.

It is better to check the documentation of the compiler being used and the Feature-test Macros associated with its version.

## **Compiler Support Status**

Since C++26 features are being implemented gradually in compilers, support for all these features is not uniform.

According to the information published in the cppreference Compiler Support table, the status of the major compiler versions is reported as follows:

| Feature                           | GCC          | Clang        | EDG         |
| --------------------------------- | ------------ | ------------ | ----------- |
| Structured Bindings as Conditions | 15           | 21           | 6 (partial) |
| Structured Binding Packs          | 16           | 21           | 6.9         |
| constexpr Structured Bindings     | 16 (partial) | 22 (partial) | 6.7         |

For Attributes, the implementation status of P0609R3 should be checked separately in the compiler support table.

An important point is that partial support does not mean that all the semantics required by the standard have been fully implemented.

Furthermore, the compiler version alone is not a sufficient criterion, since a feature may only be enabled in an experimental language mode.

To use the new features, we generally need to enable the C++26 mode.

For example, with GCC:

```bash
g++ -std=c++26 main.cpp -o main
```

And with Clang:

```bash
clang++ -std=c++2c main.cpp -o main
```

The name of the C++26 mode may change across different compiler versions.

To find the latest implementation status, you can consult the following resources:

- [GCC C++ Standards Support](https://gcc.gnu.org/projects/cxx-status.html?utm_source=chatgpt.com)
- [Clang C++ Standards Status](https://clang.llvm.org/cxx_status.html?utm_source=chatgpt.com)
- [cppreference Compiler Support for C++26](https://en.cppreference.com/w/cpp/compiler_support/26?utm_source=chatgpt.com)

## **Design Considerations and Best Practices**

The new Structured Binding features provide programmers with more capabilities, but they should be used with consideration for API design and code readability.

### **Choosing the Right Approach for Conditions**

Using Structured Bindings in a condition is appropriate when the underlying object itself can determine the success or validity of an operation.

If the condition is determined solely by one of the bindings, using an initializer condition from C++17 may still be a better choice.

For example:

```cpp
if (auto [value, success] = getResult(); success) {
    process(value);
}
```

In this case, the condition is determined directly by the binding named `success`.

### **Avoiding Unnecessary Packs**

Structured Binding Packs are very useful for generic programming and algorithms that work with a variable number of elements.

However, for tuples whose number of elements is already known, using explicit names is usually more readable.

For example:

```cpp
auto [x, y, z] = getPoint();
```

In this case, it is more readable than:

```cpp
auto [...elements] = getPoint();
```

because the role of each element is clear.

### **Paying Attention to Value Categories**

When using `auto`, `auto&`, and `auto&&`, we must pay attention to the behavior of the underlying entity.

For example, using `auto` may create an independent object, whereas using `auto&` connects the bindings to the original object.

This is particularly important in generic code, especially when working with move-only types.

### **Paying Attention to Template Context**

Since Structured Binding Packs must be declared inside a templated entity, we must choose their declaration context carefully when designing generic APIs.

We should not assume that a pack can be introduced in every scope or in every ordinary function.

## **Conclusion**

The Structured Bindings improvements in C++26 are more than just a few additional syntax features. They provide important capabilities for improving API design, generic programming, and compile-time computation.

The most important contributions of these changes are:

- **P0963R3:** Allows Structured Binding Declarations to be used as conditions in `if`, `switch`, `while`, and `for` statements.
- **P1061R10:** Allows Structured Binding Packs to be introduced and used in Pack Expansion.
- **P0609R3:** Allows an attribute to be assigned independently to each binding.
- **P2686R5:** Enables `constexpr` Structured Bindings and changes the rules for `constexpr` references through Symbolic Addressing.

In addition to these features, combining Structured Binding Packs with Pack Indexing and Expansion Statements provides new capabilities for designing generic algorithms and compile-time operations.

These changes can be particularly useful in projects that rely heavily on `std::tuple`, `std::pair`, aggregate types, and template metaprogramming. They can reduce boilerplate code and improve implementation readability.

## **References and Standardization Proposals**

For a detailed study of the semantics and standard wording, the following primary resources are recommended:

- [P0963R3 – Structured Binding Declaration as a Condition](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p0963r3.html?utm_source=chatgpt.com)
- [P1061R10 – Structured Bindings Can Introduce a Pack](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p1061r10.html?utm_source=chatgpt.com)
- [P0609R3 – Attributes for Structured Bindings](https://isocpp.org/files/papers/P0609R3.pdf?utm_source=chatgpt.com)
- [P2686R5 – Constexpr Structured Bindings and References to Constexpr Variables](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2686r5.pdf?utm_source=chatgpt.com)
- [P2662R3 – Pack Indexing](https://wg21.link/P2662R3?utm_source=chatgpt.com)
- [P1306R5 – Expansion Statements](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p1306r5.html?utm_source=chatgpt.com)
- [cppreference – Structured Binding Declaration](https://en.cppreference.com/w/cpp/language/structured_binding?utm_source=chatgpt.com)

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>