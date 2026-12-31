<div align="center">

[🇺🇸 English](./chrono-hashing.md) | [🇮🇷 فارسی](../../fa/cpp26/chrono-hashing.md)

</div>

---

# **Hashing Support for Chrono Value Classes in C++26**

## **Introduction**

The C++ standard library provides a collection of types for working with time, time intervals, calendar dates, and clocks through the `<chrono>` header.

Introduced in C++11, this library has gained significant capabilities in subsequent standards, particularly C++20, which introduced extensive support for Calendar and Time Zone functionality.

Despite these improvements, one limitation in earlier versions was that many value types in `std::chrono` did not provide direct support for `std::hash`.

This limitation made it difficult to use types such as `std::chrono::system_clock::time_point` and `std::chrono::year_month_day` directly as keys in hash-based containers, including `std::unordered_map` and `std::unordered_set`.

The standardization proposal **P2592R3: Hashing support for std::chrono value classes** addresses this limitation by adding `std::hash` support for a collection of `std::chrono` value types in C++26.

This feature allows us to hash time-related and calendar values directly, without having to write custom hashers for use with hash-based data structures.

It is important to note that this is a **C++26 Standard Library feature**, not a new feature of the C++ core language.

## **Understanding Hashing and the Limitations of Earlier Versions**

To understand the importance of this change, we first need to understand why `std::chrono` types need hashing support.

### **Understanding Hashing**

In C++, `std::hash<T>` generates a hash value for objects of type `T`.

This hash value is typically used to determine where data is stored in hash-based data structures such as `std::unordered_map` and `std::unordered_set`.

For example, the following code uses `std::string` as a key:

```cpp
#include <iostream>
#include <string>
#include <unordered_map>

int main() {
    std::unordered_map<std::string, int> users;

    users["Alice"] = 25;
    users["Bob"] = 30;

    std::cout << users["Alice"] << '\n';
}
```

In this example, the standard library uses `std::hash<std::string>` to calculate hash values for the `std::string` keys.

However, the problem appears when we want to use a time-related value as a key:

```cpp
#include <chrono>
#include <unordered_map>

int main() {
    using namespace std::chrono;

    std::unordered_map<system_clock::time_point, int> events;

    auto now = system_clock::now();

    events[now] = 100;
}
```

Before standard library implementations provided the support introduced by P2592R3, the code above was not portable because `std::hash` was not standardized for this type.

Consequently, the container could not calculate the hash value of its keys by default.

### **Why Comparability Is Not Enough**

An important point is that comparability and hashability are two independent properties.

For example, a type may support `operator==` and `operator<=>` but still have no `std::hash` specialization.

Hashing requires a specific contract between equality and the hash function.

The most important requirement is:

If two objects are equal, their hash values must also be equal.

Mathematically:

\\[ a == b \implies hash(a) == hash(b) \\]

However, the reverse implication is not required:

\\[ hash(a) == hash(b) \centernot\implies a == b \\]

In other words, two different values may produce the same hash value. This is called a collision.

This contract is fundamental to the design of all C++ standard hash functions, and the new `std::chrono` hashing support follows the same requirements.

## **Chrono Types Supported by Hashing**

P2592R3 adds `std::hash` support for a collection of value classes available in `std::chrono`.

These types can be divided into several main groups.

### **Support for Duration and Time Point**

The two primary templates for representing time and time intervals in `std::chrono` are:

- `std::chrono::duration`: Represents a time interval, such as seconds, milliseconds, or hours.
- `std::chrono::time_point`: Represents a point in time relative to the epoch of a specific clock.

In C++26, both types support `std::hash`.

Examples of these types include:

```cpp
#include <chrono>
#include <unordered_map>
#include <iostream>

int main() {
    using namespace std::chrono;

    std::unordered_map<milliseconds, std::string> tasks;

    tasks[milliseconds{1000}] = "Task A";
    tasks[milliseconds{2000}] = "Task B";

    auto now = system_clock::now();

    std::unordered_map<system_clock::time_point, int> events;

    events[now] = 42;

    std::cout << tasks[milliseconds{1000}] << '\n';
}
```

In this example, both `milliseconds` and `system_clock::time_point` can be used directly as keys in `std::unordered_map`.

An important detail about `duration` is that, in addition to `Rep`, its type has a template parameter named `Period`:

```cpp
template<
    class Rep,
    class Period = std::ratio<1>
>
class duration;
```

The `Rep` parameter specifies the type used to store the duration's numeric count, while `Period` defines the ratio representing each unit of time.

For example:

```cpp
using Seconds = std::chrono::duration<int>;
using Milliseconds = std::chrono::duration<int, std::milli>;
using Minutes = std::chrono::duration<int, std::ratio<60>>;
```

Therefore, hashing must be compatible with the template structure of these classes.

### **Support for Calendar Types**

Another important group consists of Calendar types, which were introduced in C++20.

These types provide structured representations of calendar components and combinations of those components.

The supported types include:

| Type                                   | Purpose                                                                  |
| -------------------------------------- | ------------------------------------------------------------------------ |
| `std::chrono::day`                     | Represents a day of the month                                            |
| `std::chrono::month`                   | Represents a month                                                       |
| `std::chrono::year`                    | Represents a year                                                        |
| `std::chrono::weekday`                 | Represents a day of the week                                             |
| `std::chrono::weekday_indexed`         | Represents a specific occurrence of a weekday within a month             |
| `std::chrono::weekday_last`            | Represents the last occurrence of a specific weekday in a month          |
| `std::chrono::month_day`               | Combines a month and a day                                               |
| `std::chrono::month_day_last`          | Combines a month and the last day of that month                          |
| `std::chrono::month_weekday`           | Combines a month and an indexed weekday                                  |
| `std::chrono::month_weekday_last`      | Combines a month and the last occurrence of a weekday                    |
| `std::chrono::year_month`              | Combines a year and a month                                              |
| `std::chrono::year_month_day`          | Represents a complete calendar date consisting of a year, month, and day |
| `std::chrono::year_month_day_last`     | Represents a year, month, and the last day of that month                 |
| `std::chrono::year_month_weekday`      | Represents a date using a weekday and its occurrence index               |
| `std::chrono::year_month_weekday_last` | Represents a date using the last occurrence of a specific weekday        |

These types allow us to represent calendar information in a structured way.

For example, instead of converting a date into a `std::string` and using that string as a key, we can use `std::chrono::year_month_day` directly.

```cpp
#include <chrono>
#include <iostream>
#include <string>
#include <unordered_map>

int main() {
    using namespace std::chrono;

    std::unordered_map<year_month_day, std::string> holidays;

    auto newYear = 2027y / January / 1d;
    auto christmas = 2027y / December / 25d;

    holidays[newYear] = "New Year";
    holidays[christmas] = "Christmas";

    std::cout << holidays[newYear] << '\n';
}
```

In this example, dates are used directly as keys, eliminating the need to convert them into strings or implement a custom hasher.

### **Support for Zoned Time and Leap Seconds**

In addition to the previously mentioned types, P2592R3 also covers two more types:

- `std::chrono::zoned_time`: Represents a time associated with a specific time zone.
- `std::chrono::leap_second`: Represents information about a leap second.

The `zoned_time` type is a class template with two primary template parameters:

```cpp
template<
    class Duration,
    class TimeZonePtr = const time_zone*
>
class zoned_time;
```

For this type to be hashable, both `Duration` and `TimeZonePtr` must be hashable.

The `leap_second` type also receives its own `std::hash` specialization.

### **Types Not Covered by This Change**

An important point is that not every type in `std::chrono` automatically becomes hashable.

For example, the following types do not receive new specializations under P2592R3:

- `std::chrono::time_zone`
- `std::chrono::time_zone_link`

The reason is that `time_zone` is not a Regular Type, and its Copyable behavior cannot be treated like that of the value classes discussed here. In typical use cases, pointers to these objects are used instead.

Therefore, we should not assume that adding this feature makes every type in `std::chrono` support `std::hash`.

## **How Hash Specializations Work**

P2592R3 defines specific conditions for enabling `std::hash` specializations for each group of types.

This distinction is important because the existence of a specialization does not necessarily mean that every instantiation of a class template is hashable.

### **Hashability Requirements for Duration**

For `std::chrono::duration`, the corresponding `std::hash` specialization is enabled only if `std::hash<Rep>` is enabled.

More precisely:

\\[ Hashable(duration\<Rep,Period>) \iff Hashable(Rep) \\]

Therefore, if the `Rep` type does not support hashing, a `duration` instantiated with that representation type will not support hashing either.

For example:

```cpp
std::chrono::milliseconds
```

uses `long long` or `int` as its representation type, and these types support hashing.

However, if we use a custom type as `Rep`, that type must also have an enabled hash specialization.

### **Hashability Requirements for Time Point**

The requirements for `std::chrono::time_point` are similar.

Its `std::hash` specialization is enabled only if `std::hash<Duration>` is enabled.

\\[ Hashable(time\\\_point\<Clock,Duration>) \iff Hashable(Duration) \\]

An interesting detail is that hashing the `Clock` type itself is not required by this condition.

For example, the following type supports hashing:

```cpp
std::chrono::time_point<
    std::chrono::system_clock,
    std::chrono::system_clock::duration
>
```

This is because its `Duration` type is hashable.

### **Hashability Requirements for Zoned Time**

For `std::chrono::zoned_time`, both template parameters must support hashing:

\\[ \begin{aligned} &Hashable(zoned\\\_time\<Duration,TimeZonePtr>)\\\ &\iff Hashable(Duration) \land Hashable(TimeZonePtr) \end{aligned} \\]

This requirement is logical because a `zoned_time` value consists of information about both a time value and its associated time zone.

### **noexcept Guarantees**

One important aspect of this change concerns whether hash functions are guaranteed to be `noexcept`.

The standard does not guarantee that the hash operations for the following specializations are `noexcept`:

- `std::hash<std::chrono::duration>`
- `std::hash<std::chrono::time_point>`
- `std::hash<std::chrono::zoned_time>`

However, the specializations for Calendar types and `leap_second` provide an `operator()` with a `noexcept` guarantee.

This distinction is important when designing generic code and evaluating exception guarantees.

## **Important Considerations for Equality and Hash Consistency**

One of the most important aspects of hash design is maintaining the relationship between equality and hash values.

### **Equal Values Must Produce Equal Hashes**

Suppose we have two `std::chrono::duration` values:

```cpp
using namespace std::chrono;

seconds a{10};
seconds b{10};
```

Since these two values are equal:

```cpp
assert(a == b);
```

Their hash values must also be equal:

```cpp
auto h1 = std::hash<seconds>{}(a);
auto h2 = std::hash<seconds>{}(b);

assert(h1 == h2);
```

This behavior is one of the fundamental requirements of the `Cpp17Hash` requirements that standard hash functions must satisfy.

### **Duration Types with Different Units**

One subtle aspect of `std::chrono` is that two Duration values with different units can be equal in terms of the time they represent.

For example:

```cpp
using namespace std::chrono;

milliseconds a{1000};
seconds b{1};

assert(a == b);
```

Both values represent one second.

However, we must not assume that their hash values will necessarily be identical, even within a particular implementation.

The reason is that these are two different types:

```cpp
std::hash<std::chrono::milliseconds>
std::hash<std::chrono::seconds>
```

These are independent specializations, and the standard does not require their hash values to be identical for temporally equivalent values.

In fact, P2592R3 deliberately does not specify exactly how the hash of a `duration` must be calculated. This allows implementations to use information such as `Rep`, the stored count, and `Period` in their hashing algorithms.

Therefore, if we need identical hash values for different time units, we should first convert all values to a common type.

For example:

```cpp
#include <chrono>
#include <cassert>
#include <unordered_set>

int main() {
    using namespace std::chrono;

    std::unordered_set<milliseconds> durations;

    durations.insert(milliseconds{1000});

    assert(durations.contains(seconds{1}));
}
```

In this example, `contains()` receives a value of type `seconds`. However, because an implicit conversion from `seconds` to `milliseconds` is permitted, the input value is first converted to the container's key type.

Consequently, the lookup operation is performed using the same `milliseconds` type.

### **No Direct Support for Heterogeneous Hashing**

P2592R3 does not directly enable Heterogeneous Hashing for the newly supported specializations.

Heterogeneous Lookup generally requires the hash function to provide a member type named `is_transparent`.

For example:

```cpp
struct TransparentHash {
    using is_transparent = void;

    // Hashing overloads would be provided here.
};
```

However, the specializations introduced by P2592R3 do not provide this member.

Therefore, we cannot expect to search a container directly using all temporally equivalent types without converting them first.

This design avoids a potential problem: two values of different types may compare equal while producing different hash values.

Consequently, combining them directly in a hash table with a shared hash function could violate the requirements imposed on the container.

## **Handling Invalid Values in Calendar Types**

One interesting aspect of the P2592R3 design is how it handles invalid values or values with an Unspecified State.

Unlike many date types in other libraries, `std::chrono` Calendar types do not necessarily represent a valid calendar date in every situation.

### **Understanding Unspecified State**

For example, `std::chrono::day` is used to store a day of the month.

Valid values of this type fall within a defined range. However, its constructor does not necessarily validate the input value.

```cpp
#include <chrono>

int main() {
    std::chrono::day validDay{15};
    std::chrono::day invalidDay{1234};

    bool valid = validDay.ok();
    bool invalid = invalidDay.ok();
}
```

In this example, the value `1234` does not cause Undefined Behavior. Instead, the constructed object has an unspecified state.

Similarly, combining invalid Calendar values can produce an unspecified state.

For example:

```cpp
#include <chrono>

int main() {
    using namespace std::chrono;

    day d{1234};

    month_day md = April / d;

    year_month_day ymd = 2027y / md;

    bool valid = ymd.ok();
}
```

In this sequence, an invalid `day` value can propagate into the subsequent combined values.

### **Hashing Invalid Values**

P2592R3 specifies that hashing a Calendar Value with an Unspecified State must not cause Undefined Behavior.

In such situations, the resulting hash value may itself be unspecified.

However, one important requirement still applies:

**Even for values with an Unspecified State, the Equality and Hash contract must be respected.**

In other words, if two values compare equal, their hash values must also be equal.

For example:

```cpp
#include <chrono>
#include <cassert>
#include <functional>

int main() {
    std::chrono::day d{1234};

    auto h1 = std::hash<std::chrono::day>{}(d);
    auto h2 = std::hash<std::chrono::day>{}(d);

    assert(h1 == h2);
}
```

Despite the invalid `day` value, hashing the same object must produce a consistent result.

It is important to understand that an unspecified hash value does not mean that arbitrary behavior or violations of the hashing requirements are permitted.

### **Difference Between Unspecified Value and Undefined Behavior**

In this context, we should distinguish between two important C++ standard concepts:

- **Undefined Behavior:** The standard imposes no requirements on the program's behavior under those conditions.
- **Unspecified Value:** The standard allows the implementation to choose one of several possible results without requiring a particular choice.

In the design of Calendar types, having an Unspecified State does not mean that the behavior is Undefined Behavior.

Therefore, we should not assume that hashing an invalid date necessarily results in Undefined Behavior.

Nevertheless, in real-world applications, it is generally better to validate dates before storing them in containers:

```cpp
#include <chrono>
#include <unordered_map>
#include <string>

int main() {
    using namespace std::chrono;

    std::unordered_map<year_month_day, std::string> events;

    year_month_day date = 2027y / January / 15d;

    if (date.ok()) {
        events[date] = "Meeting";
    }
}
```

This prevents invalid data from entering the application's primary data structures.

## **Practical Applications of Chrono Hashing in C++**

Support for hashing `std::chrono` types is more than a syntactic convenience. It has important applications when designing systems that work with time-related data.

### **Using Time Point as a Key**

One common application is storing events according to their occurrence time.

For example, in an Event Logging system, we may want to store information associated with each Timestamp in a hash table.

```cpp
#include <chrono>
#include <unordered_map>
#include <string>
#include <iostream>

int main() {
    using namespace std::chrono;

    using Timestamp = system_clock::time_point;

    std::unordered_map<Timestamp, std::string> logs;

    auto event1 = system_clock::now();

    logs[event1] = "Application started";

    auto event2 = event1 + seconds{10};

    logs[event2] = "User logged in";

    for (const auto& [timestamp, message] : logs) {
        std::cout << message << '\n';
    }
}
```

In this example, each Timestamp is stored as an independent key in the hash table.

### **Using Calendar Values for Indexing**

In reservation management, calendar applications, scheduling systems, and holiday management, we may want to organize information by date.

For example, we can use `year_month_day` to create an index:

```cpp
#include <chrono>
#include <unordered_map>
#include <vector>
#include <string>

int main() {
    using namespace std::chrono;

    std::unordered_map<
        year_month_day,
        std::vector<std::string>
    > appointments;

    auto date1 = 2027y / January / 10d;
    auto date2 = 2027y / January / 15d;

    appointments[date1].push_back("Meeting A");
    appointments[date1].push_back("Meeting B");

    appointments[date2].push_back("Meeting C");
}
```

In this structure, each date is an independent key that can store multiple appointments.

### **Using Chrono Values in Caches**

One important application of hash tables is cache implementation.

Suppose we have a computational system that retrieves information about a time interval from an external source.

If a request for the same time interval has already been processed, we can retrieve the result from the cache and avoid repeating the operation.

```cpp
#include <chrono>
#include <unordered_map>
#include <string>

int main() {
    using namespace std::chrono;

    using TimeRange = seconds;

    std::unordered_map<TimeRange, std::string> cache;

    cache[TimeRange{3600}] = "Cached hourly statistics";

    auto requestedRange = TimeRange{3600};

    if (auto it = cache.find(requestedRange);
        it != cache.end()) {
        // Use cached data
        auto result = it->second;
    }
}
```

In this example, a duration is used as the cache key.

However, in a real-world system, a cache key may consist of several parameters, such as the report type, user ID, and time interval.

In such cases, we can define a custom struct and provide an appropriate hash function for it.

### **Design Considerations for Time-Based Caches**

When designing time-based caches, several considerations should be taken into account:

- **Time Precision:** If the cache operates at millisecond precision, we should not convert values to seconds without considering the system's requirements.
- **Clock Type:** `system_clock` and `steady_clock` have different semantics and should not be used interchangeably.
- **Time Range:** Representing an interval usually requires two values, Start and End. Equality and hashing for their combination must be designed accordingly.
- **Cache Expiration:** Hashing a time value does not provide an expiration mechanism. Expiration management must be implemented separately.

## **Using Custom Hashers Before C++26**

Before P2592R3 became part of the standard library, using `std::chrono` types in hash-based containers required defining custom hashers.

This remains important for projects using older versions of the standard library.

### **Implementing a Custom Hasher for Duration**

A simple approach is to hash the value returned by `count()`.

```cpp
#include <chrono>
#include <functional>
#include <unordered_set>

struct DurationHash {
    template<class Rep, class Period>
    std::size_t operator()(
        const std::chrono::duration<Rep, Period>& value
    ) const {
        return std::hash<Rep>{}(value.count());
    }
};

int main() {
    using namespace std::chrono;

    std::unordered_set<
        milliseconds,
        DurationHash
    > durations;

    durations.insert(milliseconds{1000});
    durations.insert(milliseconds{2000});
}
```

In this example, we first retrieve the duration's numeric count using `count()` and then convert it into a hash value using `std::hash<Rep>`.

This approach can be suitable for a container with a fixed key type, such as `milliseconds`.

However, it has an important limitation:

This hasher does not take the `Period` parameter into account when calculating the hash.

Consequently, if we use a shared hasher for different duration types, we must ensure that the hash and equality operations remain consistent.

For example, `1000ms` and `1s` represent the same duration, but directly hashing their `count()` values produces different results.

Therefore, if multiple time units are expected to coexist in a hash table with a shared equality operation, we must first define a common and precise representation for them.

### **Implementing a Custom Hasher for Time Point**

For `time_point`, we can use its associated Duration:

```cpp
#include <chrono>
#include <functional>
#include <unordered_map>
#include <string>

struct TimePointHash {
    template<class Clock, class Duration>
    std::size_t operator()(
        const std::chrono::time_point<Clock, Duration>& value
    ) const {
        return std::hash<Duration>{}(value.time_since_epoch());
    }
};

int main() {
    using namespace std::chrono;

    using Timestamp = system_clock::time_point;

    std::unordered_map<
        Timestamp,
        std::string,
        TimePointHash
    > events;

    events[system_clock::now()] = "Application started";
}
```

In this implementation, we first retrieve the Duration associated with the `time_point` using `time_since_epoch()` and then hash it.

Since the container has a fixed key type, this approach can be used for that particular type.

### **Implementing a Custom Hasher for Calendar Types**

For Calendar types, we can also hash the individual components of a date.

For example, a simple hasher for `year_month_day`:

```cpp
#include <chrono>
#include <functional>
#include <unordered_map>
#include <string>

struct DateHash {
    std::size_t operator()(
        const std::chrono::year_month_day& date
    ) const noexcept {
        auto h1 = std::hash<int>{}(int(date.year()));
        auto h2 = std::hash<unsigned>{}(unsigned(date.month()));
        auto h3 = std::hash<unsigned>{}(unsigned(date.day()));

        auto seed = h1;

        seed ^= h2 + 0x9e3779b9 + (seed << 6) + (seed >> 2);
        seed ^= h3 + 0x9e3779b9 + (seed << 6) + (seed >> 2);

        return seed;
    }
};

int main() {
    using namespace std::chrono;

    std::unordered_map<
        year_month_day,
        std::string,
        DateHash
    > events;

    auto date = 2027y / January / 15d;

    if (date.ok()) {
        events[date] = "Important event";
    }
}
```

In this example, we first hash the year, month, and day components separately, then combine the resulting hash values into a single value using a hash-combination technique.

The important point is that the hash-combination algorithm must remain consistent with the equality semantics of the target type.

For example, if a type can represent the same logical value using multiple different representations, we must not hash its raw representation without first considering its equality semantics.

Also, this implementation assumes that invalid dates are filtered out before they enter the container.

## **Checking the Feature-Test Macro**

To determine whether the standard library supports new features, we can use Feature-Test Macros.

For the hashing support of `std::chrono` types, the following macro is used:

```cpp
__cpp_lib_chrono
```

The value associated with the P2592R3 feature is:

```cpp
202306L
```

This value indicates the addition of hashing support for `std::chrono` value classes.

### **Checking Support at Compile Time**

To determine whether the standard library implementation provides this feature, we can use the following code:

```cpp
#include <chrono>
#include <version>

#if defined(__cpp_lib_chrono) && __cpp_lib_chrono >= 202306L

    #define HAS_CHRONO_HASH_SUPPORT 1

#else

    #define HAS_CHRONO_HASH_SUPPORT 0

#endif

int main() {
#if HAS_CHRONO_HASH_SUPPORT
    // C++26 chrono hashing is available
#else
    // Use custom hashers
#endif
}
```

In this example, if the macro's value is at least `202306L`, the feature is available in the standard library.

An important detail is that `__cpp_lib_chrono` already existed for other Chrono library features.

For example, the value `201907L` is associated with Calendar and Time Zone functionality in C++20.

Therefore, simply checking whether this macro is defined does not indicate support for the new hashing feature. Its value must also be checked.

### **Difference Between Language Standard and Library Support**

A common mistake is to assume that selecting the C++26 language standard in a compiler guarantees complete support for the new standard library features.

In reality, two independent aspects must be considered:

- **Language Mode:** Determines which version of the C++ language the compiler uses.
- **Standard Library Implementation:** Determines which standard library features have actually been implemented.

For example, a compiler may support the C++26 language standard while the accompanying standard library version has not yet implemented all the new library features.

Therefore, checking the Feature-Test Macro is a more reliable way to determine whether the feature is available at compile time.

## **Compiler and Standard Library Implementation Support**

Support for P2592R3 depends on the standard library implementation, not merely the compiler's name.

According to the published information available at the time this document was written, the reported support status is as follows:

| Implementation  | Reported Version with Support                                  |
| --------------- | -------------------------------------------------------------- |
| GCC / libstdc++ | GCC 16                                                         |
| Clang / libc++  | libc++ 22                                                      |
| MSVC STL        | No supported version identified in the referenced status table |

Important notes about this table:

- **GCC:** The P2592R3 implementation was added to the GCC 16 development branch through a commit dated November 2025.
- **Clang:** The feature is listed as Complete in the C++26 status of libc++ version 22.
- **MSVC:** The absence of a specific version in the support table does not, by itself, prove that the feature has not been implemented.

For actual use, the compiler version, standard library version, and Feature-Test Macro value should all be checked.

## **Limitations and Design Considerations**

Despite the addition of standard hashing support, several considerations remain important when designing professional C++ systems.

### **Hash Values Are Not Stable**

One of the most important points is that the C++ standard does not guarantee that the hash value of an object will remain the same across different program executions.

For example, we should not store the hash of a `time_point` in a database and expect the same hash to be produced when the program runs again.

Standard hash functions are designed for use in in-memory data structures such as `std::unordered_map`, not for generating permanent identifiers or performing serialization.

Therefore:

- **Appropriate:** Using hashes for lookup and indexing in memory.
- **Inappropriate:** Using hashes as permanent identifiers in a database.
- **Inappropriate:** Using hashes as substitutes for actual timestamps.
- **Inappropriate:** Comparing hash values generated by different standard library implementations.

If we need a stable identifier, we must define a representation that is explicit and independent of the implementation.

### **Different Clock Types**

The `time_point` type has a `Clock` template parameter in addition to its Duration parameter.

For example:

```cpp
std::chrono::system_clock::time_point
std::chrono::steady_clock::time_point
```

These two types have different semantics, even if their internal representations happen to be similar.

`system_clock` is used to represent calendar time and interact with the system clock, whereas `steady_clock` is suitable for measuring time intervals and operations that require a monotonic clock.

Therefore, we should not compare values from these two clocks based solely on their hashes or internal representations.

### **Key Mutability**

As with other hash tables, modifying a key after it has been inserted into a container can make the internal hash table structure inconsistent.

The types discussed in this proposal are value types and are generally used as independent, immutable keys.

However, if we define a custom struct containing time-related information, we must ensure that the values affecting its equality and hashing do not change while the object is stored in the container.

### **Hash Collisions**

There is no guarantee that two different values will produce different hash values.

For example:

\\[ a \neq b \\]

does not necessarily imply:

\\[ hash(a) \neq hash(b) \\]

For this reason, `std::unordered_map` uses equality in addition to the hash function to determine whether keys are actually equal.

Therefore, we should never use a hash value alone to determine whether two timestamps or dates are equal.

## **Comparison Before and After C++26**

The main changes introduced by P2592R3 can be summarized as follows:

| Feature                | Before C++26                                       | C++26                   |
| ---------------------- | -------------------------------------------------- | ----------------------- |
| Hashing `duration`     | Required a custom hasher                           | Standard support        |
| Hashing `time_point`   | Required a custom hasher                           | Standard support        |
| Hashing Calendar Types | Required a custom hasher                           | Standard support        |
| Hashing `zoned_time`   | Required a custom hasher                           | Standard support        |
| Hashing `leap_second`  | Required a custom hasher                           | Standard support        |
| Heterogeneous Hashing  | No direct support                                  | Still no direct support |
| Feature-Test Macro     | Value `202306L` was not available for this feature | Value `202306L`         |

Note that *before C++26* refers to the standardized behavior. Some implementations may have provided extensions or implementation-specific functionality.

## **Summary**

The **P2592R3** proposal is a practical C++26 standard library improvement that introduces `std::hash` support for important `std::chrono` value classes.

The main results of this change include:

- **Direct Use of Time-Related Types:** Custom hashers are no longer required to use `duration` and `time_point` in `std::unordered_map` and `std::unordered_set`.
- **Calendar Type Support:** Types such as `year_month_day` and `month_day` are now directly hashable.
- **Zoned Time Support:** The `zoned_time` type also supports hashing under specific conditions.
- **Equality Consistency:** All newly introduced specializations must satisfy the fundamental hashing contract.
- **Handling Unspecified States:** Hashing invalid Calendar Values must not cause Undefined Behavior.
- **Feature Detection:** Support for this feature can be checked using `__cpp_lib_chrono >= 202306L`.

Overall, this change makes using `std::chrono` types in modern C++ data structures more natural, straightforward, and consistent with other value types in the standard library.

## **References**

- **WG21 Proposal:** [P2592R3 – Hashing support for std::chrono value classes](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2592r3.html?utm_source=chatgpt.com)
- **cppreference:** [std::hash for std::chrono](https://www.cppreference.com/Template%3Acpp/chrono/hash?utm_source=chatgpt.com)
- **cppreference:** [C++26 Standard Library Features](https://en.cppreference.com/w/cpp/26?utm_source=chatgpt.com)
- **libc++:** [C++26 Status](https://libcxx.llvm.org/Status/Cxx26.html?utm_source=chatgpt.com)
- **GCC:** [libstdc++ implementation of P2592R3](https://gcc.gnu.org/pipermail/libstdc%2B%2B-cvs/2025q4/044064.html?utm_source=chatgpt.com)

The primary standardization reference for this feature is P2592R3, which describes the design decisions, hashing requirements, handling of invalid values, and proposed changes to the standard library.

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>