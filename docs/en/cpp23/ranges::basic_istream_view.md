<div align="center">

[🇺🇸 English](./ranges::basic_istream_view.md) | [🇮🇷 فارسی](../../fa/cpp23/ranges::basic_istream_view.md)

</div>

# `std::ranges::basic_istream_view` 

`std::ranges::basic_istream_view` provides a single-pass view over values read from an input stream, such as `std::cin`, a file, or `std::istringstream`.

Introduced in C++20 and fully available in C++23, it is most commonly used through the shorthand `std::ranges::istream_view<T>` or the range adaptor `std::views::istream<T>`.

## Simple Example

```cpp
#include <iostream>
#include <ranges>
#include <sstream>

int main() {
    std::istringstream input{"10 20 30 40"};

    auto numbers = std::views::istream<int>(input);

    for (int n : numbers) {
        std::cout << n << ' ';
    }
}
```

Output:

```text
10 20 30 40
```

Each time the loop advances, the next value is read from the stream using `operator>>`.

## Filtering During Read

You can combine `istream_view` with other views in a pipeline:

```cpp
#include <iostream>
#include <ranges>
#include <sstream>

int main() {
    std::istringstream input{"1 2 3 4 5 6 7 8"};

    auto result = std::views::istream<int>(input)
                | std::views::filter([](int n) { return n % 2 == 0; })
                | std::views::take(3);

    for (int n : result) {
        std::cout << n << ' ';
    }
}
```

Output:

```text
2 4 6
```

## Reading Words

The type `T` can be `std::string`. In this case, words are read using the standard whitespace-delimited `operator>>`:

```cpp
#include <iostream>
#include <ranges>
#include <sstream>
#include <string>

int main() {
    std::istringstream input{"red green blue"};

    for (const std::string& word : std::views::istream<std::string>(input)) {
        std::cout << word << '\n';
    }
}
```

## Collecting into a `std::vector` in C++23

C++23 introduces `std::ranges::to` to collect any range directly into a container:

```cpp
#include <ranges>
#include <sstream>
#include <vector>

int main() {
    std::istringstream input{"10 20 30 40"};

    auto numbers = std::views::istream<int>(input)
                 | std::ranges::to<std::vector<int>>();
}
```

## Key Characteristics

- **Lazy evaluation:** Values are read during iteration, not when the view is constructed.
- **Single-pass / Input range:** It is designed for forward-only iteration and cannot be traversed backward or multiple times.
- **Lifetime dependency:** The underlying stream must remain alive for the entire lifetime of the view.
- **Automatic termination:** Iteration ends automatically upon reaching EOF or when a read operation fails (e.g., input type mismatch).
- **Wide characters:** For wide-character streams like `std::wistream`, use the underlying template directly: `std::ranges::basic_istream_view<T, wchar_t>`.

In everyday code, you will typically see the range adaptor form:

```cpp
std::views::istream<int>(input)
```

While `std::ranges::basic_istream_view` serves as the underlying class template.


---

## 🤝 Contributors
<div align="center">

| GitHub | LinkedIn | Email | Site | Telegram |
|--------|----------|-------|------|----------|
| [mbr](https://github.com/mbr1376) | [mbr](https://www.linkedin.com/in/mbr1376/) | [mbr](m.roodsarabi76@gmail.com) | | [mbr](@ad1mi2n) |

</div>