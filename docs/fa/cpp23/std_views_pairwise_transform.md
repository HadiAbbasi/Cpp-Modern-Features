<div align="center">

[🇺🇸 English](../../en/cpp23/std_views_pairwise_transform.md) | [🇮🇷 فارسی](./std_views_pairwise_transform.md)

</div>

---

# **آموزش جامع&#x20;**`std::views::pairwise_transform`**&#x20;در ++C23**

## **مقدمه**

کتابخانه Ranges در استاندارد ++C20 و ++C23 امکانات قدرتمندی برای پردازش مجموعه‌ای از داده‌ها به شیوه‌ای Declarative و مبتنی بر Composition فراهم کرده است. یکی از قابلیت‌های کاربردی این مجموعه، Viewهایی هستند که امکان پردازش عناصر یک Range را بدون نیاز به ایجاد Container جدید فراهم می‌کنند.

قابلیت `std::views::pairwise_transform` که در استاندارد ++C23 معرفی شده است، امکان اعمال یک تابع دودویی (Binary Callable) روی هر دو عنصر متوالی از یک Range را فراهم می‌کند.

این قابلیت زمانی مفید است که نتیجه پردازش هر عنصر به عنصر بعدی آن نیز وابسته باشد؛ برای مثال:

- محاسبه اختلاف بین عناصر متوالی یک آرایه
- محاسبه تغییرات قیمت در بازه‌های زمانی متوالی
- بررسی ارتباط بین دو نقطه متوالی در یک مسیر
- محاسبه مشتق تقریبی از داده‌های گسسته
- پردازش جفت‌های متوالی در الگوریتم‌های آماری و عددی

مزیت اصلی این قابلیت آن است که می‌توان چنین عملیاتی را به شکل یک Lazy View تعریف کرد؛ یعنی نتایج فقط هنگام پیمایش محاسبه می‌شوند و نیازی به ساخت یک Container واسط نیست.

## **معرفی و جایگاه این قابلیت در استاندارد**

قابلیت `std::views::pairwise_transform` بخشی از کتابخانه استاندارد `<ranges>` است و از استاندارد ++C23 در دسترس قرار گرفته است.

این قابلیت در واقع یک Alias برای `std::views::adjacent_transform<2>` است. بنابراین از نظر رفتار، محدودیت‌ها و نحوه عملکرد، هر دو یکسان هستند.

برای استفاده از این قابلیت باید Header زیر را اضافه کنید:

```
#include <ranges>
```

فضای نام `std::views` نیز Alias مربوط به `std::ranges::views` است؛ به همین دلیل می‌توان از هر دو مسیر دسترسی استفاده کرد:

```
std::views::pairwise_transform
std::ranges::views::pairwise_transform
```

استفاده از `std::views` معمولاً رایج‌تر و خواناتر است.

### **تفاوت Pairwise و Pairwise Transform**

برای درک بهتر طراحی این قابلیت، باید آن را در کنار `std::views::pairwise` بررسی کنیم.

- قابلیت `std::views::pairwise` دو عنصر متوالی را به شکل یک جفت (Pair) در اختیار مصرف‌کننده قرار می‌دهد.
- قابلیت `std::views::pairwise_transform` دو عنصر متوالی را به یک تابع ارسال می‌کند و نتیجه اجرای آن تابع را به‌عنوان عنصر خروجی View ارائه می‌دهد.

برای مثال، اگر ورودی به شکل زیر باشد:

```
10, 20, 35, 50
```

خروجی مفهومی `pairwise` به شکل زیر خواهد بود:

```
(10, 20), (20, 35), (35, 50)
```

اما اگر از `pairwise_transform` با تابع تفریق استفاده کنیم:

```
10, 20, 35, 50
```

خروجی به شکل زیر خواهد بود:

```
10, 15, 15
```

در این مثال، تابع روی هر جفت از عناصر متوالی اجرا شده است:

```
20 - 10 = 10
35 - 20 = 15
50 - 35 = 15
```

بنابراین این قابلیت برای مواقعی مناسب است که علاوه بر دسترسی به جفت عناصر، به محاسبه یک مقدار جدید از آن‌ها نیاز داریم.

## **مفهوم عملکرد و نحوه پردازش عناصر**

### **مدل پردازش عناصر متوالی**

فرض کنید یک Range با تعداد `N` عنصر در اختیار داریم:

```
[a0, a1, a2, a3, ..., aN-1]
```

قابلیت `pairwise_transform` یک پنجره لغزان (Sliding Window) با اندازه ثابت ۲ روی این عناصر حرکت می‌دهد.

در هر مرحله، دو عنصر متوالی به تابع تبدیل ارسال می‌شوند:

```
F(a0, a1)
F(a1, a2)
F(a2, a3)
...
F(aN-2, aN-1)
```

بنابراین تعداد عناصر خروجی برابر است با:

\\[ \text{OutputSize} = \begin{cases} N-1 & N \geq 2 \\\ 0 & N < 2 \end{cases} \\]

برای مثال، اگر Range شامل ۶ عنصر باشد، دقیقاً ۵ نتیجه تولید خواهد شد.

نکته مهم این است که آخرین عنصر ورودی به‌تنهایی پردازش نمی‌شود؛ زیرا برای تشکیل یک جفت کامل به عنصر بعدی نیاز دارد.

### **مفهوم Sliding Window**

یکی از مفاهیم اصلی پشت این قابلیت، Sliding Window است.

در این روش، یک پنجره با اندازه مشخص روی داده‌ها حرکت می‌کند و در هر مرحله، بخشی از عناصر متوالی را در اختیار عملیات پردازش قرار می‌دهد.

در `pairwise_transform` اندازه این پنجره برابر با ۲ است:

**نمایش حرکت پنجره روی داده‌ها**

<div align="center">
  <img src="../../../assets/pairwise_transform.jpg" alt="Image" />
</div>

خانه‌های آبی در هر مرحله، دو عنصر ورودی به تابع تبدیل هستند.

این پنجره‌ها هم‌پوشانی دارند؛ به این معنا که عنصر دوم هر جفت، عنصر اول جفت بعدی خواهد بود.

### **مفهوم Lazy Evaluation**

یکی از ویژگی‌های مهم `pairwise_transform`، استفاده از مدل Lazy Evaluation است.

در این مدل، هنگام ساخت View، تمام عناصر خروجی محاسبه نمی‌شوند. بلکه عملیات تبدیل زمانی انجام می‌شود که عنصر مربوطه از طریق Iterator خوانده شود.

برای مثال:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> numbers{10, 20, 35, 50};

    auto differences = numbers
        | std::views::pairwise_transform(
            [](int a, int b) {
                std::cout << "Transforming: "
                          << a << ", " << b << '\n';

                return b - a;
            }
        );

    std::cout << "View created\n";

    for (int value : differences) {
        std::cout << "Result: " << value << '\n';
    }
}
```

خروجی:

```
View created
Transforming: 10, 20
Result: 10
Transforming: 20, 35
Result: 15
Transforming: 35, 50
Result: 15
```

همان‌طور که مشاهده می‌کنید، ساخت View باعث اجرای تابع تبدیل نمی‌شود. تابع هنگام Dereference کردن Iterator و درخواست مقدار خروجی اجرا می‌شود.

این رفتار چند مزیت مهم دارد:

- از محاسبه نتایجی که هرگز مصرف نمی‌شوند جلوگیری می‌کند.
- امکان ترکیب چند Range Adaptor را بدون ساخت Containerهای واسط فراهم می‌کند.
- برای پردازش جریان‌های داده‌ای و مجموعه‌های بزرگ مناسب است.
- امکان محدود کردن پردازش به تعداد مشخصی از نتایج را فراهم می‌کند.

البته Lazy بودن به معنی Cache شدن نتایج نیست. اگر یک عنصر خروجی چند بار Dereference شود، تابع تبدیل ممکن است چند بار اجرا شود.

## **بررسی Syntax و نحوه استفاده**

### **ساختار اصلی فراخوانی**

ساختار اصلی استفاده از این قابلیت به شکل زیر است:

```
std::views::pairwise_transform(function)
```

این شکل برای استفاده در Pipeline طراحی شده است:

```
auto result = range
    | std::views::pairwise_transform(function);
```

همچنین می‌توان Range و تابع را مستقیماً به Adaptor ارسال کرد:

```
auto result = std::views::pairwise_transform(
    range,
    function
);
```

هر دو روش از نظر معنایی معادل هستند.

### **الزامات تابع تبدیل**

تابع ارسالی باید بتواند دو آرگومان را دریافت کند؛ زیرا هر بار دو عنصر متوالی از Range به آن ارسال می‌شوند.

برای مثال:

```
auto subtract = [](int a, int b) {
    return b - a;
};
```

استفاده از این تابع به شکل زیر امکان‌پذیر است:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{5, 12, 20, 31};

    auto result = values
        | std::views::pairwise_transform(
            [](int first, int second) {
                return second - first;
            }
        );

    for (int value : result) {
        std::cout << value << ' ';
    }
}
```

خروجی:

```
7 8 11
```

نوع پارامترهای تابع باید با Reference Type عناصر Range سازگار باشد.

برای افزایش قابلیت استفاده مجدد، معمولاً می‌توان از پارامترهای Generic استفاده کرد:

```
auto operation = [](const auto& first, const auto& second) {
    return second - first;
};
```

این روش زمانی مناسب است که تابع قرار است با چند نوع داده مختلف استفاده شود.

### **استفاده از Function Object**

استفاده از Lambda تنها روش تعریف تابع تبدیل نیست. می‌توان از Function Object یا Functor نیز استفاده کرد.

```
#include <iostream>
#include <ranges>
#include <vector>

struct Difference {
    int operator()(int first, int second) const {
        return second - first;
    }
};

int main() {
    std::vector<int> values{10, 15, 25, 40};

    auto differences = values
        | std::views::pairwise_transform(Difference{});

    for (int value : differences) {
        std::cout << value << ' ';
    }
}
```

خروجی:

```
5 10 15
```

استفاده از Functor زمانی مفید است که منطق تبدیل پیچیده باشد، نیاز به نگهداری State وجود داشته باشد یا یک عملیات قرار باشد در چند قسمت برنامه مجدداً استفاده شود.

### **استفاده از Function Pointer**

امکان ارسال Function Pointer نیز وجود دارد:

```
#include <iostream>
#include <ranges>
#include <vector>

int add(int first, int second) {
    return first + second;
}

int main() {
    std::vector<int> values{1, 2, 3, 4};

    auto result = values
        | std::views::pairwise_transform(&add);

    for (int value : result) {
        std::cout << value << ' ';
    }
}
```

خروجی:

```
3 5 7
```

## **پیاده‌سازی مثال‌های کاربردی**

### **محاسبه اختلاف عناصر متوالی**

یکی از رایج‌ترین کاربردهای این قابلیت، محاسبه Difference بین عناصر متوالی است.

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> temperatures{
        18, 20, 19, 23, 27, 25
    };

    auto changes = temperatures
        | std::views::pairwise_transform(
            [](int previous, int current) {
                return current - previous;
            }
        );

    for (int change : changes) {
        std::cout << change << ' ';
    }
}
```

خروجی:

```
2 -1 4 4 -2
```

در این مثال، هر خروجی نشان‌دهنده میزان تغییر دما نسبت به اندازه‌گیری قبلی است.

این روش در تحلیل داده‌های زمانی، بررسی تغییرات سنسورها و پردازش اطلاعات مالی کاربرد دارد.

### **بررسی افزایش یا کاهش مقادیر**

گاهی هدف از مقایسه دو عنصر متوالی، محاسبه یک مقدار عددی نیست؛ بلکه می‌خواهیم بدانیم مقدار جدید نسبت به مقدار قبلی افزایش داشته است یا خیر.

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> prices{
        100, 110, 105, 120, 130
    };

    auto increased = prices
        | std::views::pairwise_transform(
            [](int previous, int current) {
                return current > previous;
            }
        );

    for (bool value : increased) {
        std::cout << std::boolalpha << value << ' ';
    }
}
```

خروجی:

```
true false true true
```

در این مثال، خروجی یک Range از مقادیر Boolean است که وضعیت افزایش قیمت را مشخص می‌کند.

### **محاسبه فاصله بین نقاط متوالی**

در برنامه‌های هندسی و پردازش مسیر، ممکن است بخواهیم فاصله بین نقاط متوالی را محاسبه کنیم.

```
#include <cmath>
#include <iostream>
#include <ranges>
#include <vector>

struct Point {
    double x;
    double y;
};

int main() {
    std::vector<Point> points{
        {0.0, 0.0},
        {3.0, 4.0},
        {6.0, 8.0},
        {6.0, 14.0}
    };

    auto distances = points
        | std::views::pairwise_transform(
            [](const Point& first, const Point& second) {
                const double dx = second.x - first.x;
                const double dy = second.y - first.y;

                return std::hypot(dx, dy);
            }
        );

    for (double distance : distances) {
        std::cout << distance << '\n';
    }
}
```

خروجی:

```
5
5
6
```

در این مثال، هر دو نقطه متوالی به تابع ارسال می‌شوند و فاصله Euclidean بین آن‌ها محاسبه می‌شود.

### **محاسبه نرخ تغییر**

در بسیاری از کاربردهای علمی و مهندسی، تنها اختلاف دو مقدار کافی نیست و به نرخ تغییر نیز نیاز داریم.

برای مثال، اگر زمان و مقدار اندازه‌گیری‌شده در اختیار داشته باشیم، می‌توانیم نرخ تغییر را با استفاده از اختلاف مقدار تقسیم بر اختلاف زمان محاسبه کنیم.

```
#include <iostream>
#include <ranges>
#include <vector>

struct Measurement {
    double time;
    double value;
};

int main() {
    std::vector<Measurement> measurements{
        {0.0, 10.0},
        {2.0, 18.0},
        {5.0, 30.0},
        {9.0, 42.0}
    };

    auto rates = measurements
        | std::views::pairwise_transform(
            [](const Measurement& previous,
               const Measurement& current) {
                const double deltaTime =
                    current.time - previous.time;

                return (current.value - previous.value)
                       / deltaTime;
            }
        );

    for (double rate : rates) {
        std::cout << rate << '\n';
    }
}
```

خروجی:

```
4
4
3
```

این مثال یک مشتق تقریبی بر اساس اختلاف محدود (Finite Difference) را برای هر بازه متوالی محاسبه می‌کند.

نکته مهم این است که در کاربردهای واقعی باید از صفر نبودن `deltaTime` اطمینان حاصل شود.

### **ترکیب با Filter**

یکی از مزیت‌های اصلی Range Adaptorها، قابلیت Composition است.

برای مثال، می‌توان ابتدا اختلاف عناصر متوالی را محاسبه کرد و سپس تنها مقادیر مثبت را نگه داشت.

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{
        10, 15, 12, 20, 18, 30
    };

    auto positiveChanges = values
        | std::views::pairwise_transform(
            [](int previous, int current) {
                return current - previous;
            }
        )
        | std::views::filter(
            [](int change) {
                return change > 0;
            }
        );

    for (int value : positiveChanges) {
        std::cout << value << ' ';
    }
}
```

خروجی:

```
5 8 12
```

در این Pipeline ابتدا اختلاف عناصر محاسبه می‌شود و سپس مقادیر منفی و صفر حذف می‌شوند.

ترتیب Adaptorها مهم است؛ زیرا Filter در این مثال روی نتایج تبدیل‌شده اعمال می‌شود، نه روی عناصر اولیه.

### **محدود کردن تعداد نتایج با Take**

گاهی تنها به تعداد مشخصی از نتایج نیاز داریم.

برای این کار می‌توان از `std::views::take` استفاده کرد:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{
        10, 20, 30, 40, 50, 60
    };

    auto result = values
        | std::views::pairwise_transform(
            [](int first, int second) {
                return second - first;
            }
        )
        | std::views::take(3);

    for (int value : result) {
        std::cout << value << ' ';
    }
}
```

خروجی:

```
10 10 10
```

در این مثال تنها سه نتیجه اول مصرف می‌شوند و محاسبه نتایج بعدی برای این پیمایش ضروری نیست.

### **تبدیل نتیجه به Container**

از آنجا که خروجی `pairwise_transform` یک View است، در صورت نیاز به نگهداری دائمی نتایج می‌توان آن را به یک Container تبدیل کرد.

در استاندارد ++C23 می‌توان از `std::ranges::to` استفاده کرد:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{
        10, 20, 35, 50
    };

    auto differences = values
        | std::views::pairwise_transform(
            [](int first, int second) {
                return second - first;
            }
        )
        | std::ranges::to<std::vector>();

    for (int value : differences) {
        std::cout << value << ' ';
    }
}
```

خروجی:

```
10 15 15
```

در این حالت، نتایج واقعاً در یک `std::vector` ذخیره می‌شوند و دیگر وابسته به عمر Range اولیه برای محاسبه مجدد نیستند.

این روش زمانی مناسب است که قرار است نتایج چندین بار استفاده شوند یا به یک Container مستقل نیاز داشته باشیم.

## **بررسی جزئیات فنی و الزامات استاندارد**

### **محدودیت نوع Range ورودی**

یکی از نکات مهم در استفاده از این قابلیت، نوع Range ورودی است.

برخلاف برخی Range Adaptorهای ساده‌تر که می‌توانند با `input_range` کار کنند، قابلیت `pairwise_transform` به یک `forward_range` نیاز دارد.

علت این محدودیت آن است که برای دسترسی به دو عنصر متوالی، پیاده‌سازی باید بتواند Iterator را به اندازه یک موقعیت جلو ببرد و عنصر بعدی را نیز بخواند، بدون آنکه امکان پیمایش مجدد از بین برود.

به همین دلیل، Range ورودی باید حداقل مفهوم `std::ranges::forward_range` را مدل کند.

چند نمونه از Rangeهای سازگار عبارت‌اند از:

- `std::vector`
- `std::array`
- `std::list`
- `std::forward_list`
- `std::views::iota`

البته سازگاری دقیق به این موضوع بستگی دارد که نوع View حاصل از Range نیز الزامات مربوطه را برآورده کند.

### **بررسی Iterator Category خروجی**

یکی از ویژگی‌های مهم `adjacent_transform_view` این است که همیشه حداقل یک `forward_range` محسوب می‌شود.

در صورت برخورداری Range اصلی از قابلیت‌های بیشتر، View خروجی نیز می‌تواند همان قابلیت‌ها را حفظ کند.

| ویژگی Range ورودی     | ویژگی View خروجی       |
| --------------------- | ---------------------- |
| `forward_range`       | همیشه پشتیبانی می‌شود  |
| `bidirectional_range` | در صورت پشتیبانی ورودی |
| `random_access_range` | در صورت پشتیبانی ورودی |
| `sized_range`         | در صورت پشتیبانی ورودی |

برای مثال، اگر ورودی یک `std::vector` باشد، خروجی نیز می‌تواند Random Access باشد.

نمونه:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{10, 20, 30, 40, 50};

    auto result = values
        | std::views::pairwise_transform(
            [](int first, int second) {
                return first + second;
            }
        );

    std::cout << result[0] << '\n';
    std::cout << result[1] << '\n';
    std::cout << result[2] << '\n';
}
```

خروجی:

```
30
50
70
```

در این مثال، امکان دسترسی مستقیم به عناصر خروجی با استفاده از `operator[]` وجود دارد.

اما نباید فرض کنیم که تمام Viewهای حاصل از `pairwise_transform` الزاماً Random Access هستند.

### **بررسی رفتار Rangeهای کوچک و خالی**

یکی از Edge Caseهای مهم، زمانی است که Range ورودی کمتر از دو عنصر داشته باشد.

اگر Range خالی باشد:

```
std::vector<int> values{};

auto result = values
    | std::views::pairwise_transform(
        [](int a, int b) {
            return a + b;
        }
    );
```

خروجی یک View خالی خواهد بود.

همین رفتار برای Range دارای تنها یک عنصر نیز برقرار است:

```
std::vector<int> values{10};

auto result = values
    | std::views::pairwise_transform(
        [](int a, int b) {
            return a + b;
        }
    );
```

در این حالت نیز هیچ جفت کاملی برای ارسال به تابع وجود ندارد.

به‌طور کلی، اگر تعداد عناصر ورودی کمتر از دو باشد، تابع تبدیل هیچ‌گاه در یک پیمایش معمول روی عناصر اجرا نمی‌شود.

### **بررسی الزامات Callable**

تابع تبدیل باید الزامات مربوط به `regular_invocable` را برآورده کند.

به‌صورت خلاصه، این مفهوم به یک Callable اشاره دارد که برای آرگومان‌های موردنظر قابل فراخوانی باشد و رفتار آن با الزامات معنایی `regular_invocable` سازگار باشد.

در این قابلیت، تابع باید با دو مقدار از نوع `std::ranges::range_reference_t<V>` قابل فراخوانی باشد.

همچنین نوع تابع باید:

- یک Object Type باشد.
- قابلیت Move Construction داشته باشد.
- از طریق یک Reference غیرثابت به تابع قابل فراخوانی باشد.
- نتیجه فراخوانی آن یک نوع قابل ارجاع معتبر باشد.

این الزامات در زمان Instantiation و بررسی Constraints توسط Compiler ارزیابی می‌شوند.

### **نکته مهم درباره const بودن تابع**

بهتر است تابع تبدیل را به شکلی طراحی کنید که بتوان آن را از طریق یک شیء غیرثابت و در صورت نیاز از طریق یک شیء ثابت فراخوانی کرد.

برای مثال:

```
auto operation = [](int first, int second) {
    return first + second;
};
```

این Lambda به‌صورت پیش‌فرض یک `operator()` ثابت دارد و برای استفاده معمول در این Adaptor مناسب است.

در مقابل، Lambdaهایی که از `mutable` استفاده می‌کنند، باید با دقت بیشتری طراحی شوند:

```
auto operation = [counter = 0](int first, int second) mutable {
    ++counter;
    return first + second;
};
```

این Lambda از نظر قابلیت فراخوانی با یک Reference غیرثابت مشکلی ندارد، اما رفتار آن دارای State داخلی است.

استفاده از چنین تابعی می‌تواند باعث شود نتیجه پردازش به ترتیب و تعداد دفعات Dereference شدن Iterator وابسته باشد.

به همین دلیل، برای عملیات‌های تبدیل معمولاً ترجیح داده می‌شود Callable تا حد امکان Stateless و بدون Side Effect باشد.

## **مدیریت Reference و Lifetime**

### **نحوه دسترسی به عناصر ورودی**

یکی از نکات مهم در استفاده حرفه‌ای از `pairwise_transform`، نحوه انتقال عناصر ورودی به تابع است.

عناصر مستقیماً از Range اصلی خوانده می‌شوند و لزوماً Copy نمی‌شوند.

برای مثال:

```
#include <iostream>
#include <ranges>
#include <string>
#include <vector>

int main() {
    std::vector<std::string> words{
        "Modern", "C++", "Ranges"
    };

    auto result = words
        | std::views::pairwise_transform(
            [](const std::string& first,
               const std::string& second) {
                return first + " " + second;
            }
        );

    for (const auto& value : result) {
        std::cout << value << '\n';
    }
}
```

خروجی:

```
Modern C++
C++ Ranges
```

در این مثال، عناصر ورودی با Reference ثابت دریافت می‌شوند و نیازی به Copy کردن رشته‌های ورودی نیست.

البته رشته خروجی جدیدی ساخته می‌شود؛ زیرا عملگر الحاق رشته‌ها یک نتیجه جدید ایجاد می‌کند.

### **تفاوت Reference ورودی و مقدار خروجی**

باید بین نوع داده‌های ورودی تابع و نوع نتیجه آن تفاوت قائل شد.

پارامترهای تابع می‌توانند Reference باشند، اما نتیجه تابع می‌تواند یک مقدار مستقل، Reference یا نوع دیگری باشد که الزامات استاندارد را برآورده می‌کند.

برای مثال، در کد زیر نتیجه یک مقدار عددی جدید است:

```
auto result = values
    | std::views::pairwise_transform(
        [](const auto& first, const auto& second) {
            return first + second;
        }
    );
```

اما اگر تابع Reference برگرداند، نتیجه View ممکن است به داده‌های Range اصلی وابسته باقی بماند.

بنابراین باید مراقب Lifetime داده‌هایی باشید که از طریق Reference در اختیار مصرف‌کننده قرار می‌گیرند.

### **مدیریت Lifetime در Rangeهای موقت**

یکی از مزایای Ranges، امکان کار با Rangeهای موقت است.

برای مثال:

```
#include <iostream>
#include <ranges>

int main() {
    auto result = std::views::iota(1, 6)
        | std::views::pairwise_transform(
            [](int first, int second) {
                return first + second;
            }
        );

    for (int value : result) {
        std::cout << value << ' ';
    }
}
```

خروجی:

```
3 5 7 9
```

در این مثال، `iota_view` به‌صورت یک Range موقت در Pipeline استفاده شده است.

کتابخانه Ranges از طریق مکانیزم‌هایی مانند `views::all` و `owning_view` مدیریت نگهداری Range ورودی را بر اساس نوع آن انجام می‌دهد.

با این حال، اگر Lambda یا Function Object به متغیرهای خارجی با Reference دسترسی داشته باشد، Lifetime آن متغیرها همچنان بر عهده برنامه‌نویس است.

برای مثال، View زیر به متغیر خارجی وابسته است:

```
#include <ranges>
#include <vector>

auto createView() {
    int offset = 10;

    std::vector<int> values{1, 2, 3, 4};

    return values
        | std::views::pairwise_transform(
            [&offset](int first, int second) {
                return first + second + offset;
            }
        );
}
```

در این مثال دو مشکل وجود دارد:

- متغیر `values` پس از پایان تابع از بین می‌رود و View نمی‌تواند به آن وابسته بماند.
- متغیر `offset` نیز پس از پایان تابع از بین می‌رود و Lambda یک Reference نامعتبر نگه می‌دارد.

بنابراین این تابع یک View نامعتبر برمی‌گرداند.

برای رفع مشکل می‌توان از مقادیر مستقل یا مالکیت مناسب داده‌ها استفاده کرد.

## **تفاوت با قابلیت‌های مشابه در Ranges**

### **مقایسه با std::views::pairwise**

قابلیت `std::views::pairwise` برای ایجاد جفت‌های متوالی طراحی شده است، در حالی که `pairwise_transform` مستقیماً نتیجه اجرای تابع روی جفت‌ها را تولید می‌کند.

نمونه استفاده از `pairwise`:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{10, 20, 30, 40};

    auto pairs = values | std::views::pairwise;

    for (auto [first, second] : pairs) {
        std::cout << first << ", " << second << '\n';
    }
}
```

خروجی:

```
10, 20
20, 30
30, 40
```

همین عملیات را می‌توان با `pairwise_transform` به شکل زیر انجام داد:

```
auto sums = values
    | std::views::pairwise_transform(
        [](int first, int second) {
            return first + second;
        }
    );
```

در انتخاب بین این دو قابلیت باید به نوع خروجی موردنیاز توجه کرد:

- اگر به خود جفت‌ها نیاز دارید، `pairwise` انتخاب مناسبی است.
- اگر به نتیجه پردازش جفت‌ها نیاز دارید، `pairwise_transform` انتخاب مناسب‌تری است.

### **مقایسه با std::views::adjacent_transform**

قابلیت `std::views::adjacent_transform` نسخه عمومی‌تر `pairwise_transform` است.

تفاوت اصلی آن‌ها در اندازه پنجره پردازش است.

در `adjacent_transform` می‌توان تعداد عناصر پنجره را با یک پارامتر Template مشخص کرد:

```
std::views::adjacent_transform<N>(function)
```

اما در `pairwise_transform` اندازه پنجره همیشه برابر با ۲ است.

برای مثال، اگر بخواهیم سه عنصر متوالی را به تابع ارسال کنیم:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{
        1, 2, 3, 4, 5
    };

    auto result = values
        | std::views::adjacent_transform<3>(
            [](int first, int second, int third) {
                return first + second + third;
            }
        );

    for (int value : result) {
        std::cout << value << ' ';
    }
}
```

خروجی:

```
6 9 12
```

در این مثال، پنجره‌های پردازش به شکل زیر هستند:

```
(1, 2, 3)
(2, 3, 4)
(3, 4, 5)
```

بنابراین اگر اندازه پنجره باید قابل تنظیم باشد، `adjacent_transform` انتخاب مناسب‌تری است.

### **مقایسه با std::views::transform**

قابلیت `std::views::transform` هر عنصر را به‌صورت مستقل پردازش می‌کند.

در مقابل، `pairwise_transform` به دو عنصر متوالی نیاز دارد.

برای مثال:

```
auto result = values
    | std::views::transform(
        [](int value) {
            return value * 2;
        }
    );
```

در این حالت، هر عنصر به‌صورت مستقل دو برابر می‌شود.

اما در مثال زیر، هر نتیجه به دو عنصر متوالی وابسته است:

```
auto result = values
    | std::views::pairwise_transform(
        [](int first, int second) {
            return second - first;
        }
    );
```

بنابراین انتخاب بین این دو قابلیت به وابستگی یا عدم وابستگی عملیات به عناصر مجاور بستگی دارد.

### **مقایسه با std::views::zip_transform**

قابلیت `std::views::zip_transform` برای پردازش عناصر متناظر از چند Range مختلف طراحی شده است.

برای مثال، اگر دو مجموعه جداگانه داشته باشیم و بخواهیم عناصر متناظر آن‌ها را با یک تابع ترکیب کنیم، این قابلیت مناسب است.

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> first{1, 2, 3};
    std::vector<int> second{10, 20, 30};

    auto result = std::views::zip_transform(
        [](int a, int b) {
            return a + b;
        },
        first,
        second
    );

    for (int value : result) {
        std::cout << value << ' ';
    }
}
```

خروجی:

```
11 22 33
```

تفاوت اصلی این دو قابلیت در نحوه انتخاب عناصر است:

- `pairwise_transform` دو عنصر مجاور از یک Range را انتخاب می‌کند.
- `zip_transform` عناصر متناظر از چند Range را انتخاب می‌کند.

## **بررسی پیچیدگی زمانی و کارایی**

### **پیچیدگی زمانی**

ساخت یک `pairwise_transform` View به‌طور معمول هزینه‌ای ثابت دارد؛ زیرا در این مرحله عناصر ورودی پردازش نمی‌شوند.

در زمان پیمایش، برای هر عنصر خروجی یک بار تابع تبدیل فراخوانی می‌شود.

اگر تعداد عناصر ورودی برابر با `N` باشد، تعداد نتایج حداکثر `N - 1` خواهد بود.

بنابراین اگر هزینه اجرای تابع تبدیل را `F` در نظر بگیریم، هزینه کلی یک پیمایش کامل تقریباً برابر است با:

\\[ O(N \times F) \\]

در صورتی که هزینه تابع تبدیل ثابت باشد، پیچیدگی زمانی کل برابر با:

\\[ O(N) \\]

خواهد بود.

### **پیچیدگی حافظه**

این قابلیت برای نگهداری تمام نتایج خروجی به حافظه جداگانه نیاز ندارد.

View تنها اطلاعات موردنیاز برای دسترسی به Range اصلی و تابع تبدیل را نگهداری می‌کند.

بنابراین فضای اضافی ساختار View به‌صورت ثابت است:

\\[ O(1) \\]

البته این مقدار شامل حافظه‌ای که خود تابع تبدیل یا Range ورودی استفاده می‌کنند نیست.

اگر خروجی را با `std::ranges::to` به یک Container تبدیل کنید، حافظه موردنیاز برای ذخیره نتایج نیز به آن اضافه خواهد شد.

### **مقایسه با پیاده‌سازی دستی**

پیش از استاندارد ++C23، معمولاً چنین عملیاتی با Iterator یا حلقه دستی پیاده‌سازی می‌شد.

برای مثال:

```
#include <iostream>
#include <vector>

int main() {
    std::vector<int> values{
        10, 20, 35, 50
    };

    for (auto it = values.begin();
         it != values.end() && std::next(it) != values.end();
         ++it) {

        auto next = std::next(it);

        std::cout << (*next - *it) << ' ';
    }
}
```

این روش کاملاً معتبر است و همچنان در برخی شرایط می‌تواند مناسب باشد.

اما استفاده از `pairwise_transform` مزایای زیر را دارد:

- کد کوتاه‌تر و بیانگرتر است.
- منطق پردازش از مکانیزم پیمایش جدا می‌شود.
- قابلیت Composition با سایر Range Adaptorها وجود دارد.
- نیازی به مدیریت دستی Iteratorها نیست.
- امکان استفاده مجدد از Pipeline فراهم می‌شود.

با این حال، استفاده از View الزاماً به معنی سریع‌تر بودن برنامه نیست. در کاربردهای حساس به Performance باید Benchmark انجام شود.

## **نکات مهم و اشتباهات رایج**

### **اشتباه در ترتیب آرگومان‌ها**

یکی از اشتباهات رایج، فرض کردن ترتیب خاصی برای آرگومان‌های تابع تبدیل است.

در هر مرحله، ابتدا عنصر قبلی و سپس عنصر بعدی ارسال می‌شود.

بنابراین:

```
[](int previous, int current) {
    return current - previous;
}
```

با:

```
[](int previous, int current) {
    return previous - current;
}
```

نتایج متفاوتی تولید می‌کند.

در محاسباتی مانند اختلاف، مشتق تقریبی و نرخ تغییر، ترتیب آرگومان‌ها اهمیت زیادی دارد.

### **اشتباه در فرض تعداد خروجی‌ها**

تعداد عناصر خروجی برابر با تعداد عناصر ورودی نیست.

برای یک Range شامل `N` عنصر، تعداد نتایج `N - 1` خواهد بود، مشروط بر اینکه `N` حداقل ۲ باشد.

این موضوع هنگام دسترسی با Index یا تخصیص حافظه برای خروجی اهمیت دارد.

### **اشتباه در استفاده از Input Range**

نباید تصور کنید هر Range قابل پیمایش را می‌توان به این Adaptor ارسال کرد.

برای مثال، یک `std::ranges::istream_view` معمولی تنها `input_range` است و الزامات `forward_range` را برآورده نمی‌کند.

بنابراین استفاده مستقیم از آن با `pairwise_transform` معتبر نیست.

اگر داده‌ها از یک Stream دریافت می‌شوند، باید ابتدا از راهکاری استفاده کنید که داده‌ها را در ساختاری با قابلیت Forward Iteration نگهداری کند؛ مانند یک Container مناسب.

### **اشتباه در فرض Cache شدن نتایج**

ساخت View به معنی ذخیره نتایج محاسبه‌شده نیست.

برای مثال:

```
auto result = values
    | std::views::pairwise_transform(
        [](int first, int second) {
            return first + second;
        }
    );
```

اگر یک عنصر خروجی چندین بار خوانده شود، تابع تبدیل ممکن است چندین بار برای همان جفت اجرا شود.

بنابراین اگر تابع تبدیل هزینه محاسباتی زیادی دارد یا دارای Side Effect است، باید این موضوع را در طراحی برنامه در نظر بگیرید.

### **تغییر Range اصلی هنگام استفاده از View**

از آنجا که View به Range اصلی وابسته است، تغییر داده‌های اصلی می‌تواند روی نتایج بعدی تأثیر بگذارد.

برای مثال:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{10, 20, 30};

    auto result = values
        | std::views::pairwise_transform(
            [](int first, int second) {
                return first + second;
            }
        );

    values[1] = 100;

    for (int value : result) {
        std::cout << value << ' ';
    }
}
```

خروجی:

```
110 130
```

در این مثال، View پس از تغییر داده‌های اصلی پیمایش شده است؛ بنابراین مقادیر جدید را مشاهده می‌کند.

توجه داشته باشید که تغییر اندازه Containerهایی مانند `std::vector` ممکن است باعث Invalid شدن Iteratorها و Referenceهای موجود شود. در نتیجه، نباید در حین استفاده از View عملیاتی انجام دهید که اعتبار Iteratorهای Range اصلی را از بین می‌برد.

### **استفاده از عملیات دارای Side Effect**

بهتر است تابع تبدیل صرفاً مسئول محاسبه نتیجه باشد.

برای مثال، عملیات‌هایی مانند چاپ اطلاعات، تغییر State خارجی یا افزایش شمارنده در داخل تابع تبدیل می‌توانند رفتار برنامه را به نحوه و تعداد دفعات پیمایش وابسته کنند.

چون View از Lazy Evaluation استفاده می‌کند، زمان اجرای تابع دقیقاً به زمان مصرف نتایج وابسته است.

بنابراین برای عملیات‌هایی که باید دقیقاً یک بار اجرا شوند، بهتر است نتیجه View را در یک Container مستقل Materialize کنید و سپس عملیات موردنظر را روی آن انجام دهید.

## **محدودیت‌ها و ملاحظات طراحی**

### **عدم پشتیبانی از اندازه پنجره دلخواه**

قابلیت `pairwise_transform` فقط برای پنجره‌های دو‌عنصری طراحی شده است.

اگر به سه، چهار یا تعداد بیشتری عنصر متوالی نیاز دارید، باید از `std::views::adjacent_transform<N>` استفاده کنید.

### **عدم ایجاد خروجی مستقل**

خروجی این قابلیت یک View است، نه یک Container.

بنابراین نتایج در زمان پیمایش محاسبه می‌شوند و به‌صورت پیش‌فرض ذخیره نمی‌شوند.

اگر به خروجی مستقل نیاز دارید، باید از Container یا Range Conversion استفاده کنید.

### **وابستگی به Range اصلی**

اگر Range اصلی یک Container باشد و View از آن Reference نگهداری کند، عمر View نباید از عمر Container بیشتر شود.

همچنین باید از اعتبار Iteratorها و Referenceهای مربوط به Container اطمینان حاصل کنید.

### **محدودیت Forward Iteration**

این Adaptor برای Rangeهایی که تنها قابلیت Input Iteration دارند مناسب نیست.

بنابراین در طراحی Pipelineهای مبتنی بر Stream باید به Iterator Category ورودی توجه شود.

### **احتمال اجرای مجدد تابع تبدیل**

از آنجا که نتایج Cache نمی‌شوند، Dereferenceهای تکراری می‌توانند محاسبات را تکرار کنند.

این موضوع برای تابع‌های دارای Side Effect یا عملیات‌های پرهزینه اهمیت ویژه‌ای دارد.

## **بررسی پشتیبانی Compilerها**

قابلیت `std::views::pairwise_transform` متعلق به استاندارد ++C23 است؛ بنابراین برای استفاده از آن به Compiler و Standard Library دارای پشتیبانی مناسب از C++23 Ranges نیاز دارید.

صرفاً فعال کردن گزینه زبان C++23 در Compiler تضمین نمی‌کند که تمام قابلیت‌های کتابخانه استاندارد در دسترس باشند.

برای بررسی وجود این قابلیت می‌توان از Feature-test Macro زیر استفاده کرد:

```
#include <ranges>

#ifndef __cpp_lib_ranges_zip
#error "C++23 ranges zip facilities are not supported"
#endif

#if __cpp_lib_ranges_zip < 202110L
#error "Insufficient ranges zip support"
#endif
```

مقدار `202110L` برای مجموعه قابلیت‌هایی مانند موارد زیر تعریف شده است:

- `std::ranges::zip_view`
- `std::ranges::zip_transform_view`
- `std::ranges::adjacent_view`
- `std::ranges::adjacent_transform_view`

از آنجا که `pairwise_transform` بخشی از همین مجموعه است، این Macro برای بررسی پشتیبانی کتابخانه‌ای مرتبط مفید است.

نکته مهم این است که پشتیبانی زبان و پشتیبانی Standard Library دو موضوع جداگانه هستند. همچنین ممکن است نسخه‌های مختلف یک Compiler، بسته به نسخه کتابخانه استاندارد همراه آن، وضعیت پشتیبانی متفاوتی داشته باشند.

برای بررسی وضعیت دقیق پشتیبانی باید مستندات Compiler و Standard Library مورد استفاده را بررسی کنید.

## **راهنمای انتخاب قابلیت مناسب**

برای انتخاب درست بین Range Adaptorهای مرتبط، جدول زیر می‌تواند مفید باشد:

| نیاز برنامه                          | قابلیت پیشنهادی                |
| ------------------------------------ | ------------------------------ |
| پردازش مستقل هر عنصر                 | `views::transform`             |
| دریافت جفت عناصر متوالی              | `views::pairwise`              |
| پردازش دو عنصر متوالی                | `views::pairwise_transform`    |
| پردازش N عنصر متوالی                 | `views::adjacent_transform<N>` |
| دریافت پنجره‌های متوالی              | `views::adjacent<N>`           |
| پردازش عناصر متناظر چند Range        | `views::zip_transform`         |
| دریافت پنجره‌های لغزان               | `views::slide`                 |
| تقسیم داده‌ها به بخش‌های غیرهم‌پوشان | `views::chunk`                 |

## **جمع‌بندی**

قابلیت `std::views::pairwise_transform` یکی از ابزارهای کاربردی کتابخانه Ranges در استاندارد ++C23 است که امکان پردازش مستقیم دو عنصر متوالی از یک Range را فراهم می‌کند.

این قابلیت در واقع نسخه تخصصی `std::views::adjacent_transform<2>` است و برای عملیاتی طراحی شده که نتیجه آن‌ها به دو عنصر مجاور وابسته است.

مهم‌ترین ویژگی‌های آن عبارت‌اند از:

- استفاده از Sliding Window با اندازه ثابت ۲
- پشتیبانی از Lazy Evaluation
- عدم نیاز به ساخت Container واسط
- امکان Composition با Range Adaptorهای دیگر
- پشتیبانی از Forward، Bidirectional و Random Access Iteration متناسب با قابلیت Range ورودی
- تولید دقیقاً یک نتیجه کمتر از تعداد عناصر ورودی، در صورت داشتن حداقل دو عنصر
- امکان استفاده از Lambda، Functor و Function Pointer

از طرف دیگر، محدودیت‌هایی مانند نیاز به `forward_range`، عدم Cache شدن نتایج و وابستگی به Lifetime داده‌های ورودی باید در طراحی نرم‌افزار در نظر گرفته شوند.

در مجموع، هر زمان که لازم باشد دو عنصر متوالی از یک مجموعه را با یکدیگر مقایسه یا پردازش کنید، `std::views::pairwise_transform` می‌تواند جایگزینی خوانا و مدرن برای حلقه‌های دستی و مدیریت مستقیم Iteratorها باشد.

## **منابع و مراجع**

برای مطالعه جزئیات بیشتر و بررسی تعریف استاندارد، منابع زیر پیشنهاد می‌شوند:

- [cppreference – std::ranges::adjacent_transform_view و std::views::pairwise_transform](https://en.cppreference.com/w/cpp/ranges/adjacent_transform_view?utm_source=chatgpt.com)
- [cppreference – std::ranges::adjacent_view و std::views::pairwise](https://en.cppreference.com/w/cpp/ranges/adjacent_view?utm_source=chatgpt.com)
- [cppreference – Ranges Library](https://en.cppreference.com/w/cpp/ranges?utm_source=chatgpt.com)
- [ISO C++ – C++23 Standard](https://www.iso.org/standard/83626.html?utm_source=chatgpt.com)
- [C++ Standard Draft – Working Draft](https://eel.is/c++draft/range.adjacent.transform?utm_source=chatgpt.com)

برای بررسی جزئیات رسمی رفتار این قابلیت، بخش `[range.adjacent.transform]` از استاندارد ++C23 مرجع اصلی محسوب می‌شود.

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>