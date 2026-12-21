<div align="center">

[🇺🇸 English](../../en/cpp23/std_ranges_ostream_view.md) | [🇮🇷 فارسی](./std_ranges_ostream_view.mdd)

</div>

---

# **معرفی std::ranges::ostream_view در ++C23**

قابلیت `std::ranges::ostream_view` یکی از ابزارهای کوچک اما کاربردی کتابخانه استاندارد ++C23 است که امکان نمایش عناصر یک `range` را مستقیماً در یک خروجی مبتنی بر `std::ostream` فراهم می‌کند.

این قابلیت به‌ویژه هنگام کار با `std::ranges`، الگوریتم‌های Range-based و Pipelineهایی که با استفاده از `std::views` ساخته می‌شوند، مفید است؛ زیرا اجازه می‌دهد خروجی یک Range را بدون نیاز به نوشتن حلقه‌های دستی یا تبدیل آن به یک Container جدید، مستقیماً در Stream چاپ کنیم.

هدف اصلی این قابلیت، فراهم کردن پلی میان دنیای Rangeها و سازوکار سنتی Stream Output در ++C است.

## **نکته مهم درباره وضعیت استاندارد**

پیش از بررسی جزئیات، لازم است یک نکته استانداردی را روشن کنیم: برخلاف نامی که در عنوان موضوع آمده است، **نوعی به نام&#x20;**`std::ranges::ostream_view`**&#x20;در استاندارد رسمی ++C23 وجود ندارد.**

همچنین در کتابخانه استاندارد این نسخه، کلاسی به نام `std::ranges::basic_ostream_view` یا Range Adaptor متناظر با آن تعریف نشده است. فهرست اجزای استاندارد `<ranges>` نیز چنین قابلیتی را معرفی نمی‌کند.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://timsong-cpp.github.io\&sz=32)

timsong-cpp.github.io+2



بنابراین نباید این نام را با یک قابلیت استاندارد و قابل استفاده در تمام Compilerهای سازگار با ++C23 اشتباه گرفت.

با این حال، مسئله‌ای که این نام به آن اشاره دارد کاملاً واقعی و مهم است: چگونه می‌توان یک Range را مستقیماً با `std::cout` یا سایر Streamها چاپ کرد؟

برای پاسخ به این مسئله، ابتدا باید محدودیت موجود در Rangeهای استاندارد را بشناسیم و سپس راهکارهای استاندارد و عملی آن را بررسی کنیم.

## **بررسی مسئله چاپ Rangeها در ++C**

در نسخه‌های پیش از ++C23، کتابخانه استاندارد امکان چاپ مستقیم بسیاری از Containerها و Rangeها را با استفاده از `std::cout` فراهم نمی‌کرد.

برای مثال، کد زیر معتبر نیست:

```
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{10, 20, 30, 40};

    std::cout << numbers << '\n';
}
```

دلیل این مسئله آن است که برای `std::vector`، عملگر `operator<<` به‌صورت پیش‌فرض تعریف نشده است.

البته این موضوع به معنای ناتوانی Streamها در چاپ عناصر یک Container نیست؛ بلکه باید عناصر را به‌صورت جداگانه به Stream ارسال کنیم.

### **روش سنتی با حلقه**

یکی از ساده‌ترین راهکارها استفاده از حلقه است:

```
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{10, 20, 30, 40};

    for (const auto& number : numbers) {
        std::cout << number << ' ';
    }

    std::cout << '\n';
}
```

خروجی:

```
10 20 30 40
```

این روش ساده و قابل فهم است، اما هنگامی که با Pipelineهای پیچیده Rangeها سروکار داریم، ممکن است نوشتن حلقه‌های جداگانه برای نمایش نتایج چندان مطلوب نباشد.

## **استفاده از امکانات استاندارد برای چاپ Rangeها**

در ++C20 و ++C23 چندین ابزار استاندارد وجود دارند که می‌توانند این مسئله را حل کنند. مهم‌ترین آن‌ها عبارت‌اند از:

- `std::ranges::copy`
- `std::ostream_iterator`
- `std::ostream_joiner`
- `std::format`
- `std::print`

هرکدام کاربرد و ویژگی‌های متفاوتی دارند.

### **استفاده از std::ranges::copy و std::ostream_iterator**

یکی از راهکارهای مناسب، ترکیب الگوریتم `std::ranges::copy` با Iterator خروجی `std::ostream_iterator` است.

این روش از ++C20 قابل استفاده است.

```
#include <algorithm>
#include <iostream>
#include <iterator>
#include <vector>

int main() {
    std::vector<int> numbers{10, 20, 30, 40};

    std::ranges::copy(
        numbers,
        std::ostream_iterator<int>(std::cout, " ")
    );

    std::cout << '\n';
}
```

خروجی:

```
10 20 30 40
```

در این مثال:

- `std::ranges::copy` عناصر Range را به Iterator مقصد منتقل می‌کند.
- `std::ostream_iterator` یک Output Iterator است که هر مقدار دریافتی را در Stream می‌نویسد.
- آرگومان دوم `std::ostream_iterator` مشخص‌کننده رشته‌ای است که بعد از هر عنصر نوشته می‌شود.

نکته مهم این است که `std::ostream_iterator` خودش یک Range نیست؛ بلکه یک Output Iterator است.

در نتیجه، می‌توان آن را به‌عنوان مقصد الگوریتم‌های استاندارد استفاده کرد.

### **استفاده از std::ostream_joiner**

کلاس `std::ostream_joiner` از ++C17 در دسترس است و برای نوشتن عناصر یک Range با یک Delimiter مشخص طراحی شده است.

این ابزار در مقایسه با `std::ostream_iterator` یک تفاوت کاربردی دارد: جداکننده را فقط بین عناصر می‌نویسد، نه بعد از آخرین عنصر.

```
#include <algorithm>
#include <iostream>
#include <iterator>
#include <vector>

int main() {
    std::vector<int> numbers{10, 20, 30, 40};

    std::ranges::copy(
        numbers,
        std::ostream_joiner(std::cout, ", ")
    );

    std::cout << '\n';
}
```

خروجی:

```
10, 20, 30, 40
```

این روش برای تولید خروجی‌های خواناتر، به‌خصوص هنگام چاپ لیست‌ها و مقادیر جداشده با کاما، بسیار مناسب است.

نکته دیگر اینکه `std::ostream_joiner` برخلاف `std::ostream_iterator` نیازی به مشخص کردن نوع عنصر در Template Argument ندارد؛ نوع موردنظر از مقدار ارسالی به آن استنتاج می‌شود.

## **قابلیت Range Formatting در ++C23**

یکی از امکانات مهم ++C23 که ارتباط مستقیمی با مسئله چاپ Rangeها دارد، پشتیبانی از Range Formatting در کتابخانه `<format>` است.

این قابلیت در نتیجه پیشنهاد استانداردسازی P2286R8 با عنوان Formatting of Ranges به استاندارد اضافه شد.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.open-std.org\&sz=32)

open-std.org+1



هدف این قابلیت، امکان تبدیل Rangeها به نمایش متنی استاندارد و خوانا با استفاده از `std::format` و سایر ابزارهای مبتنی بر Formatting Library است.

### **معرفی std::formatter برای Rangeها**

در ++C23 کتابخانه استاندارد برای بسیاری از انواع Range، پشتیبانی Formatting فراهم کرده است.

برای مثال:

```
#include <format>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{10, 20, 30, 40};

    std::cout << std::format("{}", numbers) << '\n';
}
```

خروجی:

```
[10, 20, 30, 40]
```

در این مثال، برخلاف روش‌های قبلی نیازی به نوشتن حلقه یا استفاده از Output Iterator نداریم.

کتابخانه استاندارد با استفاده از Specialization مربوط به `std::formatter`، عناصر Range را به شکل متنی مناسب تبدیل می‌کند.

البته پشتیبانی از Rangeها مشروط به چند ویژگی است:

- نوع موردنظر باید یک `input_range` معتبر باشد.
- مقدار `std::format_kind` برای آن نباید `std::range_format::disabled` باشد.
- نوع عناصر Range باید با Character Type موردنظر قابل Format شدن باشد.

این محدودیت‌ها در تعریف استاندارد `std::formatter` برای Rangeها مشخص شده‌اند.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://en.cppreference.com\&sz=32)

cppreference.com+1



### **معرفی std::range_formatter**

در کنار پشتیبانی مستقیم `std::formatter` از Rangeها، کلاس `std::range_formatter` نیز در ++C23 معرفی شده است.

این کلاس یک ابزار کمکی برای پیاده‌سازی Formatterهای سفارشی برای انواع Range محسوب می‌شود.

برای مثال، زمانی که یک نوع اختصاصی تعریف کرده‌ایم و می‌خواهیم نحوه نمایش آن را به‌صورت مجموعه‌ای از عناصر کنترل کنیم، می‌توانیم از این کلاس استفاده کنیم.

```
#include <format>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{10, 20, 30, 40};

    std::cout << std::format("{:n}", numbers) << '\n';
}
```

خروجی:

```
10, 20, 30, 40
```

در این مثال، علامت `n` باعث می‌شود براکت‌های ابتدا و انتهای Range نمایش داده نشوند.

### **قالب‌بندی عناصر Range**

یکی دیگر از قابلیت‌های مفید Range Formatting، امکان تعیین قالب نمایش عناصر است.

برای مثال:

```
#include <format>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{10, 20, 30, 40};

    std::cout << std::format("{::X}", numbers) << '\n';
}
```

خروجی:

```
[A, 14, 1E, 28]
```

در این مثال، قالب `X` برای تک‌تک عناصر اعمال شده و اعداد به شکل Hexadecimal نمایش داده می‌شوند.

این قابلیت زمانی مفید است که بخواهیم علاوه بر نحوه نمایش کلی Range، قالب نمایش عناصر آن را نیز کنترل کنیم.

### **قالب‌بندی انواع مختلف Range**

قابلیت Range Formatting تنها محدود به `std::vector` نیست.

بسیاری از Rangeهای استاندارد، از جمله انواع Sequence، Set و Map نیز می‌توانند از این قابلیت استفاده کنند.

برای مثال:

```
#include <format>
#include <iostream>
#include <map>
#include <set>
#include <vector>

int main() {
    std::vector<int> numbers{1, 2, 3};

    std::set<int> values{10, 20, 30};

    std::map<int, int> scores{
        {1, 100},
        {2, 200},
        {3, 300}
    };

    std::cout << std::format("{}", numbers) << '\n';
    std::cout << std::format("{}", values) << '\n';
    std::cout << std::format("{:m}", scores) << '\n';
}
```

خروجی مورد انتظار:

```
[1, 2, 3]
[10, 20, 30]
{1: 100, 2: 200, 3: 300}
```

در این مثال، قالب `m` برای نمایش Map به شکل مجموعه‌ای از Key-Valueها استفاده شده است.

پشتیبانی از انواع مختلف Range و قالب‌های مرتبط با آن‌ها در استاندارد P2286R8 و مشخصات `std::formatter` تعریف شده است.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.open-std.org\&sz=32)

open-std.org+2



## **استفاده از std::print در ++C23**

یکی دیگر از امکانات ++C23 تابع `std::print` است که امکان چاپ مستقیم مقادیر Format شده را در خروجی فراهم می‌کند.

این تابع در Header فایل `<print>` تعریف شده است.

با ترکیب `std::print` و قابلیت Range Formatting می‌توانیم بدون نیاز به `std::cout`، Rangeها را مستقیماً نمایش دهیم.

```
#include <print>
#include <vector>

int main() {
    std::vector<int> numbers{10, 20, 30, 40};

    std::print("{}\n", numbers);
}
```

خروجی:

```
[10, 20, 30, 40]
```

همچنین می‌توانیم از قالب‌های مختلف Range Formatting استفاده کنیم:

```
#include <print>
#include <vector>

int main() {
    std::vector<int> numbers{10, 20, 30, 40};

    std::print("Default: {}\n", numbers);

    std::print("Without brackets: {:n}\n", numbers);

    std::print("Hexadecimal: {::X}\n", numbers);
}
```

خروجی:

```
Default: [10, 20, 30, 40]
Without brackets: 10, 20, 30, 40
Hexadecimal: [A, 14, 1E, 28]
```

این روش برای برنامه‌هایی که از امکانات مدرن Formatting در ++C23 استفاده می‌کنند، گزینه مناسبی است.

## **بررسی تفاوت روش‌های مختلف**

روش‌های مختلفی برای نمایش Rangeها وجود دارند و انتخاب مناسب به نوع خروجی و نیاز برنامه بستگی دارد.

| روش                     | نسخه استاندارد                      | کاربرد                             |
| ----------------------- | ----------------------------------- | ---------------------------------- |
| حلقه `for`              | ++C11 و قدیمی‌تر                    | کنترل کامل روی نحوه چاپ            |
| `std::ostream_iterator` | ++C98                               | ارسال عناصر به Stream              |
| `std::ostream_joiner`   | ++C17                               | چاپ عناصر با Delimiter             |
| `std::ranges::copy`     | ++C20                               | ترکیب Rangeها با Output Iterator   |
| `std::format`           | ++C20، با Range Formatting در ++C23 | قالب‌بندی Rangeها                  |
| `std::range_formatter`  | ++C23                               | ساخت Formatter سفارشی برای Rangeها |
| `std::print`            | ++C23                               | چاپ مستقیم مقادیر Format شده       |

## **نکات مهم و محدودیت‌ها**

### **تفاوت Range Formatting با Stream Insertion**

یکی از نکات مهم این است که پشتیبانی از Range Formatting به معنای تعریف خودکار `operator<<` برای تمام Rangeها نیست.

برای مثال، کد زیر همچنان در ++C23 به‌صورت استاندارد معتبر نیست:

```
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{1, 2, 3};

    std::cout << numbers << '\n';
}
```

علت این است که `std::formatter` و `operator<<` دو سازوکار متفاوت هستند.

- `std::formatter` برای تبدیل مقادیر به نمایش متنی در Formatting Library استفاده می‌شود.
- `operator<<` برای ارسال مقادیر به Streamهای خروجی استفاده می‌شود.

بنابراین اضافه شدن پشتیبانی از Range Formatting در ++C23، محدودیت قدیمی Stream Insertion را به‌صورت خودکار برطرف نمی‌کند.

### **محدودیت قابلیت Formatting برای بعضی Viewها**

هرچند ++C23 پشتیبانی گسترده‌ای از Range Formatting فراهم کرده است، اما نباید تصور کنیم تمام Viewها بدون هیچ محدودیتی قابل Format شدن هستند.

برای مثال، برخی Viewها مانند `std::views::filter` ممکن است در حالت `const` قابل پیمایش نباشند.

از طرف دیگر، Formatter استاندارد برای Rangeها باید الزامات مربوط به Formatting و پیمایش Range را برآورده کند.

بنابراین ممکن است یک Range در حلقه معمولی به‌درستی کار کند، اما مستقیماً قابل استفاده در `std::format` نباشد.

### **نیاز به پشتیبانی Compiler و Standard Library**

یکی دیگر از نکات مهم، تفاوت میان پشتیبانی زبان و پشتیبانی کتابخانه استاندارد است.

حتی اگر Compiler از حالت ++C23 پشتیبانی کند، لزوماً تمام امکانات کتابخانه استاندارد این نسخه را پیاده‌سازی نکرده است.

به‌خصوص قابلیت Range Formatting در پیاده‌سازی‌های مختلف ممکن است وضعیت متفاوتی داشته باشد.

برای بررسی پشتیبانی می‌توان از Feature-Test Macro مربوط به Range Formatting استفاده کرد:

```
#include <format>
#include <iostream>

int main() {
#ifdef __cpp_lib_format_ranges
    std::cout << "Range formatting is supported.\n";
#else
    std::cout << "Range formatting is not supported.\n";
#endif
}
```

ماکروی `__cpp_lib_format_ranges` برای بررسی پشتیبانی کتابخانه استاندارد از Range Formatting در دسترس است.

## **جمع‌بندی**

قابلیت موردبحث یعنی `std::ranges::ostream_view` در استاندارد رسمی ++C23 وجود ندارد و نباید آن را با یک API استاندارد اشتباه گرفت.

با این حال، ++C23 امکانات مهمی برای حل مسئله نمایش Rangeها ارائه کرده است.

مهم‌ترین آن‌ها عبارت‌اند از:

- استفاده از `std::ranges::copy` همراه با `std::ostream_iterator` برای ارسال مستقیم عناصر به Stream.
- استفاده از `std::ostream_joiner` برای نمایش عناصر با جداکننده مشخص.
- استفاده از `std::format` و Range Formatting برای تبدیل Rangeها به نمایش متنی استاندارد.
- استفاده از `std::range_formatter` برای پیاده‌سازی Formatterهای اختصاصی.
- استفاده از `std::print` برای چاپ مستقیم Rangeهای قابل Format شدن.

در نهایت، اگر هدف صرفاً چاپ عناصر یک Range در `std::cout` باشد، ترکیب `std::ranges::copy` و `std::ostream_joiner` راهکاری ساده و استاندارد است.

اما اگر به Formatting پیشرفته‌تر، کنترل قالب نمایش عناصر و قابلیت‌های مدرن خروجی نیاز داشته باشیم، امکانات Range Formatting در ++C23 انتخاب مناسب‌تری خواهند بود.

**منابع فنی برای مطالعه بیشتر**

- [C++ Standard Draft – Ranges Library](https://timsong-cpp.github.io/cppwp/std23/ranges?utm_source=chatgpt.com)
- [P2286R8 – Formatting of Ranges](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2022/p2286r8.html?utm_source=chatgpt.com)
- [std::formatter for Ranges – cppreference](https://en.cppreference.com/w/cpp/utility/format/ranges_formatter?utm_source=chatgpt.com)
- [std::range_formatter – cppreference](https://en.cppreference.com/w/cpp/utility/format/range_formatter?utm_source=chatgpt.com)
- [Formatting Library – cppreference](https://en.cppreference.com/w/cpp/utility/format?utm_source=chatgpt.com)

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>