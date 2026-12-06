<div align="center">

[🇺🇸 English](../../en/cpp23/forward_like.md) | [🇮🇷 فارسی](./forward_like.md.md)

</div>

# std::forward_like

یکی از قابلیت‌های جالب C++23 تابع `std::forward_like` است که برای **انتقال ویژگی‌های&#x20;**`const`**،&#x20;**`volatile`**&#x20;و reference از یک نوع به یک متغیر دیگر** استفاده می‌شود.

این تابع در هدر زیر قرار دارد:

```cpp
#include <utility>
```

بیایید قدم‌به‌قدم یاد بگیریم چرا به آن نیاز داریم و چطور از آن استفاده کنیم.

## 1. ابتدا مشکل را درک کنیم

فرض کن یک کلاس داریم:

```cpp
class Widget {
public:
    void process() & {
        std::cout << "Lvalue\n";
    }

    void process() && {
        std::cout << "Rvalue\n";
    }
};
```

دو overload داریم:

- `process() &` برای lvalue
- `process() &&` برای rvalue

حالا یک template function می‌نویسیم:

```cpp
template<typename T>
void wrapper(T&& value) {
    value.process();
}
```

مشکل چیست؟

حتی اگر یک rvalue به تابع بدهیم، عبارت `value` داخل تابع یک lvalue است!

بنابراین:

```cpp
Widget w;

wrapper(w);      // Lvalue
wrapper(Widget{}); // باز هم Lvalue!
```

برای حل این مشکل از `std::forward` استفاده می‌کنیم:

```cpp
template<typename T>
void wrapper(T&& value) {
    std::forward<T>(value).process();
}
```

حالا value category حفظ می‌شود.

اما یک مسئله دیگر وجود دارد...

##  مشکل&#x20;**`std::forward`**&#x20;در اعضای کلاس**

فرض کن کلاس زیر را داریم:

```cpp
class Container {
public:
    Widget value;

    Widget& get() & {
        return value;
    }

    const Widget& get() const& {
        return value;
    }

    Widget&& get() && {
        return std::move(value);
    }
};
```

حالا می‌خواهیم یک تابع بنویسیم که عضو `value` را بر اساس نوع خود شیء برگرداند.

مثلاً:

```cpp
Container c;
const Container cc;

auto& a = c.value;
auto& b = cc.value;
```

اگر تابعی داشته باشیم که بخواهد ویژگی‌های نوع شیء اصلی را به عضو آن منتقل کند، باید خودش `const` بودن و lvalue/rvalue بودن را تشخیص دهد.

اینجاست که `std::forward_like` وارد می‌شود.

##  آشنایی با std::forward_like

ساختار کلی:

```cpp
std::forward_like<T>(value);
```

این تابع ویژگی‌های cv و reference نوع `T` را به نوع expression مربوط به `value` منتقل می‌کند.

**مثال:**

```cpp
#include <iostream>
#include <utility>
#include <type_traits>

int main() {
    int x = 10;

    auto&& a = std::forward_like<int&>(x);

    static_assert(
        std::is_same_v<decltype(a), int&>
    );
}
```

در این مثال:

- `T = int&`
- متغیر `x` یک lvalue است.
- نتیجه `int&` است.

### مثال مهم: تبدیل lvalue به rvalue

```cpp
int x = 10;

auto&& a = std::forward_like<int&&>(x);

static_assert(
    std::is_same_v<decltype(a), int&&>
);
```

با اینکه `x` یک lvalue است، `forward_like<int&&>` آن را به یک xvalue تبدیل می‌کند.

### **مثال const**

```cpp
int x = 10;

auto&& a = std::forward_like<const int&>(x);

static_assert(
    std::is_same_v<decltype(a), const int&>
);
```

در اینجا `const` نیز منتقل شده است.

##  تفاوت std::forward و std::forward_like

| ویژگی                               | `std::forward` | `std::forward_like` |
| ----------------------------------- | -------------- | ------------------- |
| حفظ lvalue/rvalue                   | بله            | بله                 |
| انتقال const                        | براساس T       | براساس T            |
| مناسب perfect forwarding            | بله            | کاربرد متفاوت       |
| انتقال ویژگی نوع یک شیء به شیء دیگر | خیر            | بله                 |

نکته مهم: `std::forward` برای perfect forwarding طراحی شده است، اما `std::forward_like` برای شبیه‌سازی ویژگی‌های reference و cv یک نوع دیگر روی یک expression استفاده می‌شود.

## **5. کاربرد واقعی در کلاس‌ها**

این مثال یکی از کاربردهای اصلی `forward_like` است:

```cpp
#include <iostream>
#include <utility>
#include <type_traits>

class MyClass {
private:
    int value = 42;

public:
    template<typename Self>
    static decltype(auto) get_value(Self&& self) {
        return std::forward_like<Self>(self.value);
    }
};
```

استفاده:

```cpp
int main() {
    MyClass obj;

    static_assert(
        std::is_same_v<
            decltype(MyClass::get_value(obj)),
            int&
        >
    );

    static_assert(
        std::is_same_v<
            decltype(MyClass::get_value(std::move(obj))),
            int&&
        >
    );

    const MyClass cobj;

    static_assert(
        std::is_same_v<
            decltype(MyClass::get_value(cobj)),
            const int&
        >
    );
}
```

اینجا اتفاق مهمی می‌افتد:

- اگر `self` یک lvalue باشد، عضو هم lvalue reference می‌شود.
- اگر `self` یک const lvalue باشد، عضو هم const lvalue reference می‌شود.
- اگر `self` یک rvalue باشد، عضو هم rvalue reference می‌شود.

در واقع `forward_like` کمک می‌کند رفتار اعضای کلاس با value category شیء اصلی هماهنگ باشد.

--- 
## 🤝 مشارکت کنندگان

<div align="center">

| GitHub | LinkedIn | Email | Site | Telegram |
|--------|----------|-------|------|----------|
| [mbr](https://github.com/mbr1376) | [mbr](https://www.linkedin.com/in/mbr1376/) | [mbr](m.roodsarabi76@gmail.com) | | [mbr](https://t.me/ad1mi2n) |

</div>