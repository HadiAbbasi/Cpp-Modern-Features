<div align="center">

[🇺🇸 English](../../en/cpp23/resize_and_overwrite.md) | [🇮🇷 فارسی](./resize_and_overwrite.md)

</div>

# std::string::resize_and_overwrite

متد **`std::string::resize_and_overwrite`** یکی از کاربردی‌ترین و بهترین ویژگی‌هایی است که در **C++23** معرفی شد. این تابع به‌طور خاص برای حل یک مشکل قدیمی و پرهزینه در C++ طراحی شده است: **انتقال داده‌ها از APIهای سبک زبان C یا بافرهای خارجی به داخل `std::string` بدون تخصیص حافظه اضافی یا مقداردهی اولیه بیهوده (Zero-initialization).**

---

##  مشکل قبلی چه بود؟

فرض کنید می‌خواستید تابعی به سبک C را صدا بزنید که یک بافر می‌گیرد و آن را پر می‌کند (مانند `snprintf`، توابع سیستم‌عامل مثل `GetModuleFileName` در ویندوز، یا توابع رمزنگاری/فشرده‌سازی):

```cpp
// یک تابع فرضی C
int c_api_read_data(char* buffer, int max_len);
```

در C++20 و قبل از آن، دو راه داشتید:
1. **روش دو مرحله‌ای با بافر موقت:**
   ابتدا یک آرایه محلی یا `std::vector` می‌ساختید، تابع C را صدا می‌زدید، و سپس داده را در یک `std::string` کپی می‌کردید (هزینه کپی اضافی).
2. **روش تغییر اندازه مستقیم (`resize`):**
   ```cpp
   std::string s;
   s.resize(max_size); // ❌ مشکل: تمام این فضا ابتدا با کاراکتر '\0' پر می‌شد (overhead بیهوده)
   int actual_len = c_api_read_data(s.data(), max_size);
   s.resize(actual_len); // دوباره resize برای اندازه واقعی
   ```
   ایراد این روش این بود که `resize` معمولی حافظه را با کاراکتر تهی (`\0`) پر می‌کرد (تایم و رم هدر می‌رفت) و سپس تابع C روی آن مقادیر بازنویسی می‌کرد.


##  راه‌حل  متد `resize_and_overwrite`

این تابع حافظه رشته را به اندازه مورد نظر افزایش می‌دهد **بدون اینکه آن را با کاراکتر صفر پر کند**، سپس یک لامبدا (Callable) به شما می‌دهد که در آن کار نوشتن را انجام دهید و در نهایت طول واقعی داده‌های نوشته‌شده را برگردانید.

### ساختار کلی (Signature):
```cpp
template<class Operation>
constexpr void resize_and_overwrite(size_type count, Operation op);
```

### سازوکار لامبدا (`Operation`):
لامبدای شما باید دو پارامتر بگیرد و یک مقدار عددی برگرداند:
```cpp
auto op = [](char* p, std::size_t n) -> std::size_t {
};
```

## مثال‌های کاربردی

### مثال ۱: کار با `snprintf`
```cpp
#include <string>
#include <cstdio>
#include <iostream>

int main() {
    std::string s;
    const int user_id = 42;
    const char* user_name = "Ali";

    s.resize_and_overwrite(64, [user_id, user_name](char* buf, std::size_t count) {
        int written = std::snprintf(buf, count, "User[id=%d, name=%s]", user_id, user_name);
        if (written < 0) return std::size_t{0};
        return static_cast<std::size_t>(written);
    });
    std::cout << s << '\n';
    std::cout << "Length: " << s.length() << '\n';
}
```

### مثال ۲: خواندن از سوکت، فایل یا بافر C
```cpp
#include <string>
#include <iostream>
#include <algorithm>
#include <cstring>

int simulated_c_read(char* dest, int max_len) {
    const char* source = "Hello from low-level C API!";
    int len = std::min<int>(max_len, std::strlen(source));
    std::memcpy(dest, source, len);
    return len; // تعداد بایت‌های خوانده‌شده
}

int main() {
    std::string data;
    constexpr std::size_t max_buffer = 1024;

    data.resize_and_overwrite(max_buffer, [](char* p, std::size_t n) {
        // مستقیماً اشاره‌گر داخلی رشته را به تابع C می‌دهیم
        int bytes_read = simulated_c_read(p, static_cast<int>(n));
        return static_cast<std::size_t>(bytes_read);
    });

    std::cout << "Data: " << data << '\n';
    std::cout << "Size: " << data.size() << '\n';
}
```

## قوانین و نکات بسیار مهم (برای جلوگیری از Undefined Behavior)

1. **طول بازگشتی (`r`):**
   مقداری که لامبدا برمی‌گرداند باید مقداری بین `0` تا `count` (همان آرگومان اول) باشد:
   $$\text{0} \le r \le \text{count}$$
   اگر مقداری بزرگ‌تر از `count` برگردانید، رفتار نامشخص (**Undefined Behavior**) خواهد بود.
2. **کاراکتر پایان (`\0`):**
   شما نیازی نیست نگران کاراکتر `\0` پایانی (Null-terminator) باشید؛ خود `resize_and_overwrite` بعد از اتمام لامبدا، کاراکتر `\0` را در موقعیت `p[r]` قرار می‌دهد.
3. **عدم خواندن داده‌های پر نشده:**
   بافری که تحویل می‌گیرید (`p`) مقداردهی اولیه نشده است. خواندن از آن قبل از نوشتن داده داخلش منجر به خواندن زباله (Uninitialized Memory) می‌شود.
4. **خروج با استثنا (Exception):**
   اگر لامبدای شما یک `exception` پرتاب کند، وضعیت و مقدار طول رشته تغییر نمی‌کند و امن است.


## جمع‌بندی مزایا

* **Zero-copy:** دیگر نیازی به آرایه‌های موقت واسط نیست.
* **No Zero-initialization Overhead:** حافظه بیهوده با بایت‌های صفر پر نمی‌شود.
* **Modern & Clean:** کد به‌صورت محلی (Encapsulated) درون لامبدا مدیریت می‌شود و از شلختگی کدهای سبک C جلوگیری می‌کند.

--- 
## 🤝 مشارکت کنندگان

<div align="center">

| GitHub | LinkedIn | Email | Site | Telegram |
|--------|----------|-------|------|----------|
| [mbr](https://github.com/mbr1376) | [mbr](https://www.linkedin.com/in/mbr1376/) | [mbr](m.roodsarabi76@gmail.com) | | [mbr](https://t.me/ad1mi2n) |

</div>