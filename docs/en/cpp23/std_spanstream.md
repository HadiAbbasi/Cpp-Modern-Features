<div align="center">

[🇺🇸 English](./std_spanstream.md) | [🇮🇷 فارسی](../../fa/cpp23/std_spanstream.md)

</div>

---

# Introduction to std::spanstream in C++23

## Introduction

One of the useful additions to the Standard Library in C++23 is the
`std::spanstream` family. It makes it possible to perform input and
output operations directly on a region of memory (a memory buffer),
without requiring a separate memory allocation or a temporary file.

To understand why this feature is useful, consider a common problem in
C++ programming.

Suppose we have an array of characters and want to use the standard
Stream facilities to write data into it or read data from it.

For example, we might want to:

-   Write several numeric values as text into a buffer.
-   Parse text stored in an array using the `>>` operator.
-   Use the formatting and parsing facilities provided by `iostream`.
-   Process data in a previously allocated memory region without
    creating a new `std::string`.

In older versions of C++, we would typically use `std::stringstream`,
`std::istringstream`, or `std::ostringstream` for these tasks.

However, these streams own their internal buffers, and their memory
management is independent of any array we might already have.

`std::spanstream` addresses this limitation: instead of creating and
managing a separate buffer, we can pass a `std::span` to the stream so
that input and output operations take place in that same memory region.

**Important:** `std::spanstream` is a stream with a fixed buffer. Unlike
`std::stringstream`, it cannot automatically allocate additional space
when the buffer becomes full.

## The spanstream Family

The `spanstream` facility is defined in the following new header:

``` cpp
#include <spanstream>
```

This header provides four main class templates:

  -----------------------------------------------------------------------
  Type                                Purpose
  ----------------------------------- -----------------------------------
  `std::basic_spanbuf`                Manages the buffer and low-level
                                      stream operations

  `std::basic_ispanstream`            Performs input operations from a
                                      buffer

  `std::basic_ospanstream`            Performs output operations to a
                                      buffer

  `std::basic_spanstream`             Performs both input and output
                                      operations
  -----------------------------------------------------------------------

For everyday use, aliases for these classes are also provided for
`char`:

  Type                 Equivalent
  -------------------- --------------------------------
  `std::spanbuf`       `std::basic_spanbuf<char>`
  `std::ispanstream`   `std::basic_ispanstream<char>`
  `std::ospanstream`   `std::basic_ospanstream<char>`
  `std::spanstream`    `std::basic_spanstream<char>`

There are also versions based on `wchar_t`, using the `w` prefix, such
as `std::wspanstream` and `std::wspanbuf`.

In terms of design, this family is similar to the traditional stream
family:

-   `ispanstream` derives from `std::basic_istream`.
-   `ospanstream` derives from `std::basic_ostream`.
-   `spanstream` derives from `std::basic_iostream`.
-   `spanbuf` derives from `std::basic_streambuf`.

Consequently, many familiar stream facilities remain available,
including the `<<` and `>>` operators, formatting capabilities, and
stream error states.

## The Main Difference Between spanstream and stringstream

To make the difference between these two families clear, consider a
simple example.

### The Traditional Approach with stringstream

Traditionally, we could use `std::ostringstream` as follows:

``` cpp
#include <iostream>
#include <sstream>
#include <string>

int main() {
    std::ostringstream stream;

    stream << "Hello " << 42;

    std::string result = stream.str();

    std::cout << result << '\n';
}
```

In this example, the stream manages the memory required to store the
output. We then use `str()` to obtain a `std::string`.

### The New Approach with spanstream

In C++23, we can provide a previously allocated buffer directly to the
stream:

``` cpp
#include <iostream>
#include <span>
#include <spanstream>

int main() {
    char buffer[64];

    std::ospanstream stream{std::span<char>{buffer}};

    stream << "Hello " << 42;

    auto result = stream.span();

    std::cout.write(result.data(),
                    static_cast<std::streamsize>(result.size()));

    std::cout << '\n';
}
```

In this example, the data is written directly into the `buffer` array.

The important point is that the stream does not allocate new memory to
store the output. It uses the memory that we have provided.

Also, `span()` returns only the portion of the buffer that has been
written to, not its entire capacity.

Therefore, if the array has a capacity of 64 characters but we write
only 8 characters into it, the size of `result` will be 8.

## The Core Design of spanstream

To understand this family correctly, we need to keep one important
distinction in mind:

**The stream does not own the buffer memory.**

In fact, `std::spanstream` is simply an interface for performing stream
operations on a memory region.

This matters because `std::span` is also a non-owning view.

In other words:

-   The stream does not allocate the memory.
-   The stream does not release the memory.
-   The stream only accesses the memory provided to it.
-   The programmer is responsible for ensuring that the memory remains
    valid.
-   The buffer capacity is fixed from the beginning and does not grow
    automatically.

For example, consider the following code:

``` cpp
#include <span>
#include <spanstream>

int main() {
    char buffer[128];

    std::ospanstream stream{std::span<char>{buffer}};

    stream << "Hello World";
}
```

The `buffer` variable owns the memory, while `stream` merely uses it.

Because `buffer` and `stream` are defined in the same scope, and the
buffer is created before the stream, the stream is destroyed first when
the scope ends, followed by the buffer.

This order is important for preventing access to invalid memory.

## The Main Classes in This Family

### Introducing basic_ospanstream

The `std::basic_ospanstream` class is used to perform output operations
on a fixed buffer.

It derives from `std::basic_ostream`, so we can use the usual
output-stream facilities to write data.

Example:

``` cpp
#include <iostream>
#include <span>
#include <spanstream>

int main() {
    char buffer[128];

    std::ospanstream stream{std::span<char>{buffer}};

    stream << "Name: " << "Hadi" << '\n';
    stream << "Age: " << 35 << '\n';
    stream << "Score: " << 98.5;

    if (!stream) {
        std::cerr << "Writing failed\n";
        return 1;
    }

    const auto output = stream.span();

    std::cout.write(output.data(),
                    static_cast<std::streamsize>(output.size()));
}
```

In this example, all the data is written directly into the `buffer`
array.

We use `span()` to obtain the portion of the buffer that has been
written to.

**Note:** Unlike `std::string`, the output of this stream is not
necessarily null-terminated. If we need a C-style string, we must
provide enough space for `'\0'` and write it ourselves.

### Introducing basic_ispanstream

The `std::basic_ispanstream` class is used to perform input operations
from an existing buffer.

It derives from `std::basic_istream` and provides the usual facilities
for reading data from a stream.

For example:

``` cpp
#include <iostream>
#include <span>
#include <spanstream>
#include <string>

int main() {
    const char buffer[] = "Hadi 35 98.5";

    std::ispanstream stream{std::span<const char>{buffer}};

    std::string name;
    int age{};
    double score{};

    stream >> name >> age >> score;

    if (!stream) {
        std::cerr << "Reading failed\n";
        return 1;
    }

    std::cout << "Name: " << name << '\n';
    std::cout << "Age: " << age << '\n';
    std::cout << "Score: " << score << '\n';
}
```

In this example, the data is read directly from the array's memory.

An important point is that the buffer does not need to be writable for
input operations. That is why we can use `std::span<const char>`.

Also, using `operator>>`, as with other streams, performs parsing
according to the usual stream rules. For example, whitespace characters
are treated as delimiters when reading formatted values.

### Introducing basic_spanstream

The `std::basic_spanstream` class combines the two classes described
above.

It derives from `std::basic_iostream` and provides the ability to read
from and write to the same buffer.

For example:

``` cpp
#include <iostream>
#include <span>
#include <spanstream>
#include <string>

int main() {
    char buffer[128];

    std::spanstream stream{std::span<char>{buffer}};

    stream << "Hadi " << 35;

    if (!stream) {
        return 1;
    }

    stream.seekg(0);

    std::string name;
    int age{};

    stream >> name >> age;

    if (!stream) {
        return 1;
    }

    std::cout << name << '\n';
    std::cout << age << '\n';
}
```

In this example, we first write data into the buffer and then use
`seekg()` to move the read position back to the beginning of the stream.

We can then read the same data from the buffer.

Note that the read position (Get Position) and the write position (Put
Position) are two independent concepts. Therefore, changing the read
position with `seekg()` does not necessarily change the write position.

### Introducing basic_spanbuf

The `std::basic_spanbuf` class is the low-level layer of this family.

It derives from `std::basic_streambuf` and is responsible for managing
the connection between the stream and the actual memory buffer.

The three stream classes described above use this class to perform their
underlying buffer operations.

In most applications, there is no need to work directly with
`std::basic_spanbuf`, because `ispanstream`, `ospanstream`, and
`spanstream` provide higher-level interfaces.

However, familiarity with this class is useful when designing a custom
stream or working with the `streambuf` architecture.

## Construction and Initialization

All three main stream classes are constructed with a `std::span`. This
span specifies the memory region on which the stream operates.

For example, we can use a fixed-size array:

``` cpp
#include <span>
#include <spanstream>

int main() {
    char buffer[256];

    std::ospanstream output{std::span<char>{buffer}};
}
```

We can also use the memory of a container such as `std::vector<char>`:

``` cpp
#include <span>
#include <spanstream>
#include <vector>

int main() {
    std::vector<char> buffer(256);

    std::ospanstream output{std::span<char>{buffer}};
    output << "A message";
}
```

In this case as well, `std::vector` owns the memory, and the stream
merely uses the available space.

**Important:** If the container reallocates or releases its memory, the
span and the stream that refer to the previous memory will no longer be
valid. For example, an operation that increases the capacity of a
`std::vector` may cause reallocation. Therefore, while the stream is
using the buffer, we must not perform operations that invalidate its
memory.

## The openmode Concept and How to Use It

Like other standard streams, this family also uses
`std::ios_base::openmode`.

This parameter specifies which kinds of operations the stream is allowed
to perform on the buffer.

Its most important values include:

  -----------------------------------------------------------------------
  Value                               Purpose
  ----------------------------------- -----------------------------------
  `std::ios::in`                      Enables input operations

  `std::ios::out`                     Enables output operations

  `std::ios::ate`                     Places the initial position at the
                                      end of the stream

  `std::ios::app`                     Moves the write position to the end
                                      before each write operation

  `std::ios::binary`                  Specifies binary mode

  `std::ios::trunc`                   Discards previous content from the
                                      stream's perspective when it is
                                      opened
  -----------------------------------------------------------------------

For example, if we want to create a `spanstream` that supports both
reading and writing, we can use its default mode:

``` cpp
std::spanstream stream{std::span<char>{buffer}};
```

The default mode of this class is the combination
`std::ios_base::in | std::ios_base::out`.

By contrast, the default mode of `std::ospanstream` is only `out`, while
the default mode of `std::ispanstream` is only `in`.

We can also specify the mode explicitly:

``` cpp
std::spanstream stream{
    std::span<char>{buffer},
    std::ios::in | std::ios::out
};
```

### Notes on trunc and app

The presence of `trunc` in the `openmode` set does not mean that a new
buffer is created or that the memory is cleared. This mode specifies how
the stream's contents are treated when the stream is opened; the memory
itself remains owned by the program.

Similarly, `app` causes write operations to take place at the end of the
output region. This is not the same as `ate`: `ate` moves the initial
position to the end, whereas `app` moves the position to the end before
every write.

When working with fixed buffers, choose the mode carefully because an
unsuitable combination of modes may conflict with the intended read or
write operations.

## Getting and Replacing the Buffer with span

One of the most important features of this family is the `span()` member
function.

It has two uses:

-   Obtaining a view of the buffer associated with the stream.
-   Replacing the current buffer with another memory region.

### Getting the Buffer

For an output stream, calling `span()` returns the region that has been
written to so far, not necessarily the entire capacity of the original
buffer.

``` cpp
#include <iostream>
#include <span>
#include <spanstream>

int main() {
    char buffer[64];

    std::ospanstream stream{std::span<char>{buffer}};
    stream << "Hello";

    const auto written = stream.span();

    std::cout << "Written size: " << written.size() << '\n';
    std::cout.write(written.data(),
                    static_cast<std::streamsize>(written.size()));
}
```

In this example, `written.size()` indicates the number of characters
written.

For an input stream, `span()` returns a view of the input buffer. In
`std::ispanstream`, the return type is `std::span<const CharT>` because
this stream is designed for reading.

### Replacing the Buffer

After constructing a stream, we can attach a different buffer to it:

``` cpp
#include <iostream>
#include <span>
#include <spanstream>

int main() {
    char first[32];
    char second[64];

    std::ospanstream stream{std::span<char>{first}};
    stream << "First buffer";

    stream.span(std::span<char>{second});
    stream << "Second buffer";

    const auto result = stream.span();

    std::cout.write(result.data(),
                    static_cast<std::streamsize>(result.size()));
}
```

Calling the `span()` setter replaces the buffer controlled by `spanbuf`.

Keep in mind that this operation does not release the previous memory,
and neither buffer becomes owned by the stream.

Also, after replacing the buffer, do not assume that the stream's
previous positions and state are necessarily suitable for the new
buffer. If you need to read or write from the beginning of the new
buffer, explicitly set the relevant position using `seekg()` or
`seekp()`.

## Managing Read and Write Positions

Because `spanstream` streams follow the standard iostream family, we can
use the usual position-management functions.

The most important functions are:

  Function    Purpose
  ----------- ------------------------------------
  `seekg()`   Changes the read position
  `seekp()`   Changes the write position
  `tellg()`   Returns the current read position
  `tellp()`   Returns the current write position

For example:

``` cpp
#include <iostream>
#include <span>
#include <spanstream>

int main() {
    char buffer[64];

    std::spanstream stream{std::span<char>{buffer}};
    stream << "ABCDEFGHIJ";

    stream.seekg(3);

    char value{};
    stream.get(value);

    std::cout << value << '\n';
}
```

The output of this program is `D`, because the read position has been
moved to index 3.

The important point is that the Get and Put positions are independent.
Therefore, if we want to read from the beginning after writing, we must
set the read position separately.

## Behavior When the Buffer Becomes Full

One of the most important differences between `spanstream` and
`stringstream` is the fixed memory capacity.

With `stringstream`, the internal buffer can grow when necessary.
`spanstream` does not provide this capability.

For example:

``` cpp
#include <iostream>
#include <span>
#include <spanstream>

int main() {
    char buffer[8];

    std::ospanstream stream{std::span<char>{buffer}};

    stream << "This text is too long";

    if (!stream) {
        std::cout << "Buffer capacity was exceeded\n";
    }
}
```

In this example, the buffer does not have enough capacity to hold the
entire text. As a result, the write operation cannot complete
successfully, and the stream's error state is set.

Therefore, we should always choose a buffer capacity that is appropriate
for the maximum expected output and check the stream state after
important operations.

**Note:** A full buffer does not cause memory to grow automatically. If
we need more space, we must provide a larger buffer ourselves and attach
it to the stream, or use a growable structure such as `std::string`.

## Differences Between spanstream and stringstream

Both families are suitable for performing stream operations on in-memory
data, but their memory-management models are different.

  -----------------------------------------------------------------------
  Feature                 `std::stringstream`     `std::spanstream`
  ----------------------- ----------------------- -----------------------
  Buffer                  Owned and managed by    External, non-owning
                          the stream              memory

  Memory allocation       The buffer can be       Fixed buffer with no
                          allocated and grown     automatic growth

  Requires an initial     No                      Yes
  buffer                                          

  Obtaining a view of the `str()` typically       `span()` returns a view
  data                    returns a string        

  Using previously        Not its primary usage   Its primary use case
  allocated memory        model                   

  Suitable for            General string          Processing within a
                          processing              specified, bounded
                                                  buffer
  -----------------------------------------------------------------------

### When Should We Use spanstream?

Using `spanstream` makes sense when:

-   A buffer is already available.
-   The maximum data size is known or predictable.
-   We want to use `iostream` facilities without creating a separate
    buffer.
-   We want to avoid allocations performed internally by the stream in
    allocation-sensitive paths.
-   Data is stored in memory owned by another part of the program, and
    we want to perform stream operations on that same data.

### When Should We Avoid spanstream?

If the output size is not known in advance and the data may grow
continuously, `std::stringstream` or other growable structures are
usually simpler choices.

Also, if we only need to convert a number to text or parse a simple
value, functions such as `std::to_chars` and `std::from_chars` may be
more suitable because these tasks do not require the full stream
infrastructure.

## Practical Applications

### Formatting Output into a Preallocated Buffer

Suppose a system already provides a fixed buffer, and we need to place
formatted information into it.

``` cpp
#include <span>
#include <spanstream>

int main() {
    char buffer[128];

    std::ospanstream output{std::span<char>{buffer}};

    output << "UserId=" << 1205
           << ", Active=" << true;

    if (!output) {
        return 1;
    }

    const auto message = output.span();

    // message refers to the formatted data in buffer
}
```

This approach can be useful for building text messages, reports, or
formatted data that must fit into a specified buffer.

### Parsing Data Already in Memory

Suppose a message is already stored in memory, and we want to extract
its fields using the usual stream rules.

``` cpp
#include <span>
#include <spanstream>
#include <string>

struct User {
    std::string name;
    int age{};
};

int main() {
    const char data[] = "Hadi 35";

    std::ispanstream input{std::span<const char>{data}};

    User user;

    if (!(input >> user.name >> user.age)) {
        return 1;
    }
}
```

In this example, the input data is read directly from memory without
creating a separate `std::istringstream` from the string.

However, note that using `std::string` for the `name` field may still
allocate memory. The advantage of `spanstream` is that the stream itself
does not create an independent copy of the input buffer; it does not
mean that the entire parsing operation is necessarily allocation-free.

## The Relationship Between spanstream and span

`std::span` was introduced in C++20 to provide a lightweight, non-owning
view of a contiguous sequence of elements.

`spanstream` in C++23 uses this same concept to connect a stream to
memory.

In simple terms:

-   `std::span` specifies the memory region and its size.
-   `std::spanbuf` manages this region as the stream's buffer.
-   `ispanstream`, `ospanstream`, and `spanstream` provide the
    high-level input and output interfaces.

Therefore, understanding the lifetime and limitations of `std::span` is
essential for using `spanstream` correctly.

## Important Considerations for Lifetime and Memory Safety

Because the stream does not own the buffer, the lifetime of the memory
is one of the most important design considerations.

### Avoiding a Dangling Buffer

The following code is dangerous:

``` cpp
#include <span>
#include <spanstream>

std::ospanstream createStream() {
    char buffer[64];
    std::ospanstream stream{std::span<char>{buffer}};

    stream << "Hello";
    return stream;
}
```

In this example, the `buffer` array is destroyed when the function
returns, but the returned stream still refers to that memory.

Consequently, using the returned stream results in access to invalid
memory.

The solution is to keep the memory owner in a scope whose lifetime is at
least as long as the stream's, or to place the memory owner and the
stream together in a correctly designed structure.

### Avoiding Reallocation

If the buffer comes from a `std::vector`, an operation that causes
reallocation can invalidate the pointer stored in the span.

Therefore, while the stream is connected to the vector's memory, we must
not change its capacity in a way that moves the memory.

### Thread-Safety Considerations

`spanstream` does not provide ownership or synchronization mechanisms
for shared memory.

If multiple streams access overlapping memory regions and at least one
of them writes to that memory, concurrent access without appropriate
synchronization can cause a data race.

Therefore, in multithreaded programs, access to a shared buffer must be
managed correctly.

## Moving and Copying Streams

The classes in this family are not copyable; their copy constructors and
copy-assignment operators are deleted.

However, move operations are supported.

For example:

``` cpp
#include <span>
#include <spanstream>
#include <utility>

int main() {
    char buffer[128];

    std::ospanstream first{std::span<char>{buffer}};
    first << "Hello";

    std::ospanstream second{std::move(first)};
}
```

In this example, the stream is transferred to another object using move
construction.

However, moving the stream does not transfer ownership of the buffer.
The memory still belongs to its original owner and must remain valid for
as long as the stream uses it.

Also, we should not use the moved-from object for ordinary operations
without considering its state, because its state after a move is not
guaranteed to be suitable for normal use.

## Accessing the Internal Buffer with rdbuf

As with other standard streams, we can also access the stream's
low-level buffer.

The `rdbuf()` function returns a pointer to the internal
`std::basic_spanbuf` object.

For example:

``` cpp
#include <span>
#include <spanstream>

int main() {
    char buffer[128];

    std::spanstream stream{std::span<char>{buffer}};

    auto* bufferObject = stream.rdbuf();

    (void)bufferObject;
}
```

This capability is useful when we need to work with the low-level
stream-buffer interface.

For ordinary use, it is better to use the stream's own interface and
access `rdbuf()` only when lower-level functionality is actually
required.

## Checking Compiler and Standard Library Support

Support for the C++23 language standard does not, by itself, guarantee
that every library feature from that standard has been implemented in
the version being used.

To check for `spanstream` support, we can use the following feature-test
macro:

``` cpp
#include <version>

#if defined(__cpp_lib_spanstream) && __cpp_lib_spanstream >= 202106L
    // std::spanstream is available
#else
    #error "std::spanstream is not supported by this standard library"
#endif
```

The standardized value of this macro is `202106L`.

Therefore, when using this feature, both the compiler and the Standard
Library implementation must support it.

## Comparison with Alternative Approaches

`spanstream` is not the only way to work with memory buffers. Depending
on the problem, other tools may be a better choice.

  -----------------------------------------------------------------------
  Tool                    Primary purpose         Key characteristic
  ----------------------- ----------------------- -----------------------
  `std::stringstream`     Reading and writing     The stream manages and
                          text data in memory     grows its buffer

  `std::spanstream`       Stream operations on    Fixed, non-owning
                          preallocated memory     buffer

  `std::string_view`      Non-owning view of text No stream or write
                                                  capabilities

  `std::span`             Non-owning view of a    No parsing or
                          contiguous sequence     formatting capabilities

  `std::to_chars`         Converting a value to   No stream required;
                          text                    direct buffer control

  `std::from_chars`       Converting text to a    Parses directly from a
                          value                   memory range
  -----------------------------------------------------------------------

The key point is that `spanstream` is not a replacement for all these
tools. Its main value becomes apparent when we need the stream interface
but want to provide and control the buffer ourselves.

## Summary

The `std::spanstream` family in C++23 provides a standard way to perform
input and output operations on a previously allocated memory region.

Its most important characteristics include:

-   Uses external memory through `std::span`.
-   The stream does not own the buffer.
-   The buffer capacity does not grow automatically.
-   Supports the usual `iostream` facilities.
-   Supports reading, writing, or both, depending on the stream type.
-   Allows the buffer to be retrieved or replaced using `span()`.
-   Is suitable for scenarios where the buffer is already specified and
    control over memory allocation matters.

On the other hand, the programmer must manage the buffer's lifetime and
capacity, the stream's error state, and concurrent access to the memory.

In short, if you need standard stream facilities but do not want the
stream to own or independently manage the buffer, `std::spanstream` is
an important and useful feature of C++23.

## References

-   [cppreference:
    std::basic_spanstream](https://en.cppreference.com/w/cpp/io/basic_spanstream)
-   [cppreference:
    std::basic_spanbuf](https://en.cppreference.com/w/cpp/io/basic_spanbuf)
-   [cppreference:
    std::basic_spanstream::span](https://en.cppreference.com/w/cpp/io/basic_spanstream/span)
-   [cppreference: Header
    `<spanstream>`{=html}](https://en.cppreference.com/w/cpp/header/spanstream)
-   [C++ Standard Proposal P0448R4: A strstream replacement using
    span](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2021/p0448r4.html)


---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>