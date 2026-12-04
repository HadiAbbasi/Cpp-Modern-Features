<div align="center">

[🇺🇸 English](./range_find_last.md) | [🇮🇷 فارسی](../../fa/cpp23/range_find_last.md)

</div>

#  `resize_and_overwrite` 

`std::string::resize_and_overwrite` is a useful C++23 feature for writing directly into a string’s internal buffer. It can avoid initializing the buffer with `'\0'` before you overwrite it.

##  The problem it solves

Suppose a C-style function writes data into a caller-provided buffer:

```cpp
int c_api_read_data(char* buffer, int max_len);
```

Before C++23, one common approach was to resize a string first:

```cpp
std::string s;
s.resize(max_size); // Initializes the characters
int actual_size = c_api_read_data(s.data(), max_size);
s.resize(actual_size);
```

The initial `resize` may initialize the characters that the C function will immediately overwrite.

##  Using `resize_and_overwrite`

The operation receives a pointer to the string’s buffer and the requested size. It writes data and returns the number of characters that should remain in the string.

```cpp
template<class Operation>
constexpr void resize_and_overwrite(size_type count, Operation op);
```

The operation has this general form:

```cpp
[](char* p, std::size_t n) -> std::size_t {
    // Write characters into p.
    // Return the number of characters written.
}
```

- `p` points to the string’s writable buffer.
- `n` is the requested size.
- The returned value becomes the string’s final size.

##  Example: formatting with `snprintf`

```cpp
#include <cstdio>
#include <iostream>
#include <string>

int main() {
    std::string s;
    const int user_id = 42;
    const char* user_name = "Ali";

    s.resize_and_overwrite(64, [user_id, user_name](char* buf, std::size_t count) {
        int written = std::snprintf(
            buf, count, "User[id=%d, name=%s]", user_id, user_name
        );

        if (written < 0 || static_cast<std::size_t>(written) >= count) {
            return std::size_t{0};
        }

        return static_cast<std::size_t>(written);
    });

    std::cout << s << '\n';
    std::cout << "Length: " << s.size() << '\n';
}
```

`snprintf` returns the number of characters it *would* have written, not counting the terminating null character. The example checks that the result fits before returning it as the string’s size.

##  Example: reading into the string’s buffer

```cpp
#include <algorithm>
#include <cstring>
#include <iostream>
#include <string>

int simulated_c_read(char* dest, int max_len) {
    const char* source = "Hello from a C API!";
    int len = std::min(max_len, static_cast<int>(std::strlen(source)));
    std::memcpy(dest, source, static_cast<std::size_t>(len));
    return len;
}

int main() {
    std::string data;
    constexpr std::size_t max_buffer = 1024;

    data.resize_and_overwrite(max_buffer, [](char* p, std::size_t n) {
        int bytes_read = simulated_c_read(p, static_cast<int>(n));
        return static_cast<std::size_t>(bytes_read);
    });

    std::cout << "Data: " << data << '\n';
    std::cout << "Size: " << data.size() << '\n';
}
```

##  Important rules

1. **Return a valid size.** The returned value must be between `0` and `count`, inclusive. Returning a larger value results in undefined behavior.
2. **Do not read unwritten characters.** Treat the buffer as uninitialized for reading; write to a character before using its value.
3. **The string remains null-terminated.** After the operation finishes, the string places a `'\0'` at `data()[size()]`.
4. **Handle errors carefully.** If the operation can fail, return a valid size—often `0`—or handle the error in a way appropriate to your application.

## Summary

`resize_and_overwrite` lets code write directly into a `std::string` buffer and then specify how many characters are valid. It is especially useful with C APIs and can avoid unnecessary initialization or an intermediate buffer.

---

## 🤝 Contributors
<div align="center">

| GitHub | LinkedIn | Email | Site | Telegram |
|--------|----------|-------|------|----------|
| [mbr](https://github.com/mbr1376) | [mbr](https://www.linkedin.com/in/mbr1376/) | [mbr](m.roodsarabi76@gmail.com) | | [mbr](@ad1mi2n) |

</div>