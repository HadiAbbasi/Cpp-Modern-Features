<div align="center">

[🇺🇸 English](../../en/cpp23/ranges::basic_istream_view.md) | [🇮🇷 فارسی](./ranges::basic_istream_view.md)

</div>

# `std::ranges::basic_istream_view` 

`std::ranges::basic_istream_view` یک **view یک‌بارمصرف از داده‌های خوانده‌شده از یک ورودی جریانی** است؛ مثل `std::cin`، فایل یا `std::istringstream`.

این قابلیت در **C++20** معرفی شده و در C++23 هم وجود دارد. در کد معمولاً از نام کوتاه‌ترِ `std::ranges::istream_view<T>` یا آداپتور `std::views::istream<T>` استفاده می‌کنیم.

## مثال ساده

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

خروجی:

```text
10 20 30 40
```

هر بار که حلقه به عنصر بعدی می‌رود، مقدار بعدی با `operator>>` از استریم خوانده می‌شود.

## فیلتر کردن در حین خواندن

می‌توان `istream_view` را با viewهای دیگر در یک pipeline به کار برد:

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

خروجی:

```text
2 4 6
```

## خواندن کلمات

نوع `T` می‌تواند `std::string` باشد؛ در این حالت کلمات با رفتار معمول `operator>>`، یعنی جداشده با فاصله‌های سفید، خوانده می‌شوند:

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

## ذخیره‌کردن نتیجه در `vector` در C++23

C++23 تابع `std::ranges::to` را اضافه کرده تا بتوان یک range را به کانتینر تبدیل کرد:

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

در برخی کامپایلرها، پشتیبانی از `std::ranges::to` ممکن است هنوز کامل نباشد.

## نکات مهم

- `basic_istream_view` **تنبل** است: داده‌ها هنگام پیمایش خوانده می‌شوند، نه هنگام ساخت view.
- این view از نوع **input range** است؛ برای پیمایش چندباره یا عقب‌گرد طراحی نشده است.
- view به خود استریم وابسته است؛ استریم باید تا پایان پیمایش زنده بماند.
- اگر خواندن با شکست مواجه شود—مثلاً در EOF یا وقتی متن با نوع مورد انتظار سازگار نیست—پیمایش به پایان می‌رسد.
- برای streamهای wide-character، مثل `std::wistream`، از نوع عمومی `std::ranges::basic_istream_view<T, wchar_t>` استفاده می‌شود.

در استفادهٔ روزمره، معمولاً این شکل را می‌بینید:

```cpp
std::views::istream<int>(input)
```

و نام نوع underlying آن `std::ranges::basic_istream_view` است.

--- 
## 🤝 مشارکت کنندگان

<div align="center">

| GitHub | LinkedIn | Email | Site | Telegram |
|--------|----------|-------|------|----------|
| [mbr](https://github.com/mbr1376) | [mbr](https://www.linkedin.com/in/mbr1376/) | [mbr](m.roodsarabi76@gmail.com) | | [mbr](https://t.me/ad1mi2n) |

</div>