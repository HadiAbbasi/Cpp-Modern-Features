<div align="center">

[🇺🇸 English](../../en/cpp23/invoke_r.md) | [🇮🇷 فارسی](./invoke_r.md)

</div>

# `std::invoke_r`

یکی از قابلیت‌های کاربردی C++23 تابع `std::invoke_r` است که برای فراخوانی یک Callable و تبدیل نتیجه آن به یک نوع مشخص استفاده می‌شود.

این تابع در هدر زیر قرار دارد:

```cpp
#include <functional>
```

برای درک کامل آن، ابتدا باید با مفهوم `Callable` و تابع `std::invoke` آشنا شویم.

##  ابتدا Callable چیست؟

در C++ به هر چیزی که بتوان آن را مانند یک تابع فراخوانی کرد، Callable می‌گوییم.

مهم‌ترین انواع Callable عبارت‌اند از:

**1. Function**

```cpp
int add(int a, int b) {
    return a + b;
}
```

**2. Lambda**

```cpp
auto multiply = [](int a, int b) {
    return a * b;
};
```

**3. Function Object**

```cpp
struct Calculator {
    int operator()(int a, int b) const {
        return a + b;
    }
};
```

**4. Pointer to Member Function**

```cpp
struct MyClass {
    int get_value() const {
        return 42;
    }
};
```

یکی از اهداف `std::invoke` این است که بتواند تمام این موارد را با یک روش یکسان فراخوانی کند.

##  آشنایی با std::invoke

تابع `std::invoke` در C++17 معرفی شد.

مثال:

```cpp
#include <iostream>
#include <functional>

int add(int a, int b) {
    return a + b;
}

int main() {
    auto result = std::invoke(add, 10, 20);

    std::cout << result;
}
```

Output:

```txt
30
```

به‌جای فراخوانی مستقیم تابع:

```cpp
add(10, 20);
```

می‌توانیم بنویسیم:

```cpp
std::invoke(add, 10, 20);
```

اما `std::invoke` یک قابلیت مهم دیگر هم دارد: می‌تواند Member Function و Member Variable را نیز فراخوانی یا دسترسی دهد.

مثال:

```cpp
#include <iostream>
#include <functional>

class Person {
public:
    int age = 25;

    void say_hello() const {
        std::cout << "Hello!\n";
    }
};

int main() {
    Person p;

    std::invoke(&Person::say_hello, p);

    auto age = std::invoke(&Person::age, p);

    std::cout << age;
}
```

Output:

```txt
Hello!
25
```

##  حالا مشکل std::invoke چیست؟

فرض کن تابعی داریم که یک عدد `double` برمی‌گرداند:

```cpp
double calculate() {
    return 10.75;
}
```

حالا می‌خواهیم نتیجه آن را به `int` تبدیل کنیم.

با `std::invoke`:

```cpp
int result = std::invoke(calculate);
```

این کار امکان‌پذیر است، اما نوع خروجی تابع `std::invoke` همچنان همان نوع اصلی نتیجه Callable است.

در واقع تبدیل به `int` هنگام مقداردهی متغیر انجام می‌شود.

اگر بخواهیم یک تابع Generic بنویسیم که خودش نوع خروجی را مشخص کند، به قابلیت دیگری نیاز داریم.

اینجاست که `std::invoke_r` وارد می‌شود.

##  آشنایی با std::invoke_r در C++23

ساختار کلی:

```cpp
std::invoke_r<R>(callable, args...);
```

در اینجا:

- `R` نوع خروجی موردنظر است.
- `callable` تابع یا هر شیء قابل فراخوانی است.
- `args...` آرگومان‌های موردنیاز Callable هستند.

مثال:

```cpp
#include <iostream>
#include <functional>

double calculate() {
    return 10.75;
}

int main() {
    int result = std::invoke_r<int>(calculate);

    std::cout << result;
}
```

Output:

```txt
10
```

دقت کن که این بار نوع خروجی توسط `std::invoke_r<int>` مشخص شده است.

##  تفاوت std::invoke و std::invoke_r

| ویژگی                       | `std::invoke`      | `std::invoke_r` |
| --------------------------- | ------------------ | --------------- |
| فراخوانی Callable           | بله                | بله             |
| پشتیبانی از Member Function | بله                | بله             |
| مشخص کردن نوع خروجی         | خیر                | بله             |
| تبدیل نتیجه به نوع دلخواه   | خیر، به‌صورت داخلی | بله             |
| معرفی در C++                | C++17              | C++23           |

مثال مقایسه:

```cpp
#include <functional>
#include <iostream>

double get_value() {
    return 42.8;
}

int main() {

    auto a = std::invoke(get_value);

    auto b = std::invoke_r<int>(get_value);

    std::cout << a << '\n'; // 42.8
    std::cout << b << '\n'; // 42
}
```

##  کاربرد مهم invoke_r در Template Programming

یکی از کاربردهای جالب `std::invoke_r` در نوشتن Generic Functionها است.

فرض کن می‌خواهیم تابعی بنویسیم که هر Callable را دریافت کند و نتیجه آن را به نوع مشخصی تبدیل کند.

```cpp
#include <functional>
#include <iostream>
#include <utility>

template<typename R, typename F, typename... Args>
R execute(F&& func, Args&&... args) {

    return std::invoke_r<R>(
        std::forward<F>(func),
        std::forward<Args>(args)...
    );
}

int main() {

    auto lambda = [](double x) {
        return x * 2;
    };

    int result = execute<int>(lambda, 10.5);

    std::cout << result;
}
```

Output:

```txt
21
```

در این مثال:

- `F` نوع Callable را مشخص می‌کند.
- `Args...` نوع آرگومان‌ها را مشخص می‌کنند.
- `R` نوع خروجی موردنظر را مشخص می‌کند.
- `std::forward` ویژگی‌های آرگومان‌ها را حفظ می‌کند.
- `std::invoke_r` Callable را فراخوانی کرده و نتیجه را به `R` تبدیل می‌کند.

##  تفاوت بسیار مهم: void در invoke_r

یکی از ویژگی‌های مهم `std::invoke_r` این است که می‌توانیم `void` را به‌عنوان نوع خروجی مشخص کنیم.

مثال:

```cpp
#include <functional>
#include <iostream>

int calculate() {
    std::cout << "Calculating...\n";
    return 100;
}

int main() {

    std::invoke_r<void>(calculate);

}
```

Output:

```txt
Calculating...
```

در این حالت تابع اجرا می‌شود، اما نتیجه آن نادیده گرفته می‌شود.

این قابلیت برای Generic Programming بسیار کاربردی است.

##  محدودیت‌های std::invoke_r

هر تبدیلی مجاز نیست.

**مثلاً:**

```cpp
#include <functional>
#include <string>

int get_number() {
    return 42;
}

int main() {

    auto result = std::invoke_r<std::string>(get_number);

}
```

این کد در C++23 معتبر نیست؛ زیرا تبدیل ضمنی مناسبی از `int` به `std::string` وجود ندارد.

نکته فنی مهم: `std::invoke_r` برای تبدیل نتیجه از قواعد implicit conversion استفاده می‌کند، نه تبدیل‌های صریح مانند `static_cast`.

همچنین اگر `R` برابر `void` باشد، نتیجه Callable نادیده گرفته می‌شود.


--- 
## 🤝 مشارکت کنندگان

<div align="center">

| GitHub | LinkedIn | Email | Site | Telegram |
|--------|----------|-------|------|----------|
| [mbr](https://github.com/mbr1376) | [mbr](https://www.linkedin.com/in/mbr1376/) | [mbr](m.roodsarabi76@gmail.com) | | [mbr](https://t.me/ad1mi2n) |

</div>