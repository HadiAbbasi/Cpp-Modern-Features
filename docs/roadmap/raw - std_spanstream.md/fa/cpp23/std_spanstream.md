<div align="center">

[🇺🇸 English](../../en/cpp23/std_spanstream.md) | [🇮🇷 فارسی](./std_spanstream.md)

</div>

---

# معرفی std::spanstream در ++C23

## مقدمه

یکی از قابلیت‌های کاربردی اضافه‌شده به Standard Library در استاندارد ++C23، خانواده‌ی `std::spanstream` است. این قابلیت امکان انجام عملیات ورودی و خروجی (Input/Output) را مستقیماً روی یک ناحیه از حافظه (Memory Buffer) فراهم می‌کند؛ بدون اینکه برای این کار به تخصیص حافظه‌ی جداگانه یا استفاده از فایل موقت نیاز داشته باشیم.

برای درک بهتر اهمیت این قابلیت، ابتدا باید با یک مسئله‌ی رایج در برنامه‌نویسی ++C آشنا شویم.

فرض کنید یک آرایه از کاراکترها در اختیار داریم و می‌خواهیم با استفاده از امکانات استاندارد Stream، اطلاعاتی را داخل آن بنویسیم یا از آن بخوانیم.

برای مثال، ممکن است بخواهیم:

- چند مقدار عددی را به شکل متنی داخل یک Buffer بنویسیم.
- اطلاعات متنی موجود در یک آرایه را با استفاده از عملگر `>>` تجزیه کنیم.
- از امکانات Formatting و Parsing مربوط به `iostream` استفاده کنیم.
- بدون ساختن یک `std::string` جدید، اطلاعات را در یک ناحیه‌ی حافظه‌ی از قبل تخصیص‌یافته پردازش کنیم.

در نسخه‌های قدیمی‌تر ++C، برای چنین کارهایی معمولاً از `std::stringstream`، `std::istringstream` یا `std::ostringstream` استفاده می‌کردیم.

اما این Streamها مالک Buffer داخلی خود هستند و مدیریت حافظه‌ی آن‌ها مستقل از آرایه‌ای است که ممکن است از قبل در اختیار داشته باشیم.

قابلیت `std::spanstream` این محدودیت را برطرف می‌کند: به‌جای ساختن و مدیریت یک Buffer مستقل، می‌توانیم یک `std::span` را به Stream بدهیم تا عملیات ورودی و خروجی روی همان حافظه انجام شود.

**نکته‌ی مهم:** نوع `std::spanstream` یک Stream با Buffer ثابت است. بنابراین برخلاف `std::stringstream`، در صورت پر شدن Buffer نمی‌تواند به‌صورت خودکار فضای بیشتری تخصیص دهد.

## آشنایی با خانواده spanstream

قابلیت `spanstream` در Header جدید زیر تعریف شده است:

```cpp
#include <spanstream>
```

این Header چهار Class Template اصلی را در اختیار ما قرار می‌دهد:

| نوع | کاربرد |
|---|---|
| `std::basic_spanbuf` | مدیریت Buffer و عملیات سطح پایین Stream |
| `std::basic_ispanstream` | انجام عملیات ورودی از Buffer |
| `std::basic_ospanstream` | انجام عملیات خروجی روی Buffer |
| `std::basic_spanstream` | انجام هم‌زمان عملیات ورودی و خروجی |

برای استفاده‌ی معمول، نسخه‌های آماده‌ی این Classها برای `char` نیز تعریف شده‌اند:

| نوع | معادل |
|---|---|
| `std::spanbuf` | `std::basic_spanbuf<char>` |
| `std::ispanstream` | `std::basic_ispanstream<char>` |
| `std::ospanstream` | `std::basic_ospanstream<char>` |
| `std::spanstream` | `std::basic_spanstream<char>` |

همچنین نسخه‌های مبتنی بر `wchar_t` با پیشوند `w` در اختیار ما قرار دارند؛ مانند `std::wspanstream` و `std::wspanbuf`.

از نظر طراحی، این خانواده مشابه خانواده‌ی Streamهای سنتی است:

- نوع `ispanstream` از `std::basic_istream` مشتق شده است.
- نوع `ospanstream` از `std::basic_ostream` مشتق شده است.
- نوع `spanstream` از `std::basic_iostream` مشتق شده است.
- نوع `spanbuf` از `std::basic_streambuf` مشتق شده است.

بنابراین، بسیاری از امکانات آشنای Streamها، از جمله عملگرهای `<<` و `>>`، قابلیت‌های Formatting و وضعیت‌های خطا، همچنان قابل استفاده هستند.

## تفاوت اصلی spanstream با stringstream

برای اینکه تفاوت این دو خانواده کاملاً روشن شود، بهتر است یک مثال ساده را بررسی کنیم.

### روش قدیمی با stringstream

در روش سنتی، می‌توانستیم به شکل زیر از `std::ostringstream` استفاده کنیم:

```cpp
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

در این مثال، Stream حافظه‌ی موردنیاز برای نگهداری خروجی را مدیریت می‌کند و در نهایت با استفاده از تابع `str()` یک `std::string` دریافت می‌کنیم.

### روش جدید با spanstream

در ++C23 می‌توانیم یک Buffer از قبل تخصیص‌یافته را مستقیماً در اختیار Stream قرار دهیم:

```cpp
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

در این مثال، اطلاعات مستقیماً داخل آرایه‌ی `buffer` نوشته می‌شوند.

نکته‌ی مهم این است که Stream حافظه‌ی جدیدی برای نگهداری خروجی تخصیص نمی‌دهد و از همان حافظه‌ای استفاده می‌کند که ما در اختیارش قرار داده‌ایم.

همچنین تابع `span()` در این مثال فقط قسمت نوشته‌شده‌ی Buffer را برمی‌گرداند، نه تمام ظرفیت آرایه را.

بنابراین اگر ظرفیت آرایه ۶۴ کاراکتر باشد، اما فقط ۸ کاراکتر داخل آن نوشته باشیم، اندازه‌ی `result` برابر ۸ خواهد بود.

## مفهوم اصلی طراحی spanstream

برای درک درست این خانواده، باید یک تفاوت مهم را در نظر بگیریم:

**خود Stream مالک حافظه‌ی Buffer نیست.**

در واقع، `std::spanstream` فقط یک رابط برای انجام عملیات Stream روی یک ناحیه‌ی حافظه است.

این موضوع از آن جهت اهمیت دارد که `std::span` نیز یک Non-owning View است.

یعنی:

- حافظه توسط خود Stream تخصیص داده نمی‌شود.
- حافظه توسط Stream آزاد نمی‌شود.
- Stream فقط به حافظه‌ای که در اختیارش قرار گرفته دسترسی دارد.
- مسئولیت معتبر ماندن حافظه بر عهده‌ی برنامه‌نویس است.
- ظرفیت Buffer از ابتدا مشخص است و به‌صورت خودکار افزایش پیدا نمی‌کند.

برای مثال، در کد زیر:

```cpp
#include <span>
#include <spanstream>

int main() {
    char buffer[128];

    std::ospanstream stream{std::span<char>{buffer}};

    stream << "Hello World";
}
```

متغیر `buffer` مالک حافظه است و `stream` فقط از آن استفاده می‌کند.

از آنجا که `buffer` و `stream` در یک Scope تعریف شده‌اند و Buffer قبل از Stream ساخته شده است، هنگام خروج از Scope ابتدا Stream و سپس Buffer از بین می‌روند.

این ترتیب برای جلوگیری از استفاده از حافظه‌ی نامعتبر اهمیت دارد.

## بررسی کلاس‌های اصلی این خانواده

### معرفی basic_ospanstream

کلاس `std::basic_ospanstream` برای انجام عملیات خروجی (Output) روی یک Buffer ثابت استفاده می‌شود.

این کلاس از `std::basic_ostream` مشتق شده است؛ بنابراین می‌توانیم از امکانات متداول Stream خروجی برای نوشتن اطلاعات استفاده کنیم.

مثال:

```cpp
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

در این مثال، تمام اطلاعات مستقیماً داخل آرایه‌ی `buffer` نوشته می‌شوند.

برای دریافت قسمت نوشته‌شده‌ی Buffer از تابع `span()` استفاده می‌کنیم.

**نکته:** برخلاف `std::string`، خروجی این Stream الزاماً Null-Terminated نیست. اگر به رشته‌ی C نیاز داشته باشیم، باید خودمان فضای کافی برای ` '\0' ` در نظر بگیریم و آن را بنویسیم.

### معرفی basic_ispanstream

کلاس `std::basic_ispanstream` برای انجام عملیات ورودی (Input) از یک Buffer موجود استفاده می‌شود.

این کلاس از `std::basic_istream` مشتق شده است و امکانات معمول خواندن اطلاعات از Stream را در اختیار ما قرار می‌دهد.

برای مثال:

```cpp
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

در این مثال، اطلاعات مستقیماً از حافظه‌ی آرایه خوانده می‌شوند.

نکته‌ی مهم این است که برای عملیات ورودی نیازی به قابل‌نوشتن بودن Buffer نداریم؛ به همین دلیل می‌توانیم از `std::span<const char>` استفاده کنیم.

همچنین باید توجه کنیم که استفاده از `operator>>` مانند سایر Streamها، عملیات Parsing را بر اساس قواعد معمول Stream انجام می‌دهد. برای مثال، فاصله‌ها به‌عنوان جداکننده‌ی مقادیر در خواندن مقادیر قالب‌بندی‌شده در نظر گرفته می‌شوند.

### معرفی basic_spanstream

کلاس `std::basic_spanstream` ترکیبی از دو کلاس قبلی است.

این کلاس از `std::basic_iostream` مشتق شده و امکان خواندن و نوشتن اطلاعات را روی یک Buffer مشترک فراهم می‌کند.

برای مثال:

```cpp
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

در این مثال ابتدا اطلاعات داخل Buffer نوشته می‌شوند و سپس با استفاده از `seekg()` موقعیت خواندن را به ابتدای Stream برمی‌گردانیم.

پس از آن می‌توانیم همان اطلاعات را از Buffer بخوانیم.

توجه کنید که موقعیت خواندن (Get Position) و موقعیت نوشتن (Put Position) دو مفهوم مستقل هستند. بنابراین تغییر موقعیت خواندن با `seekg()` لزوماً موقعیت نوشتن را تغییر نمی‌دهد.

### معرفی basic_spanbuf

کلاس `std::basic_spanbuf` لایه‌ی سطح پایین این خانواده است.

این کلاس از `std::basic_streambuf` مشتق شده و مسئول مدیریت ارتباط بین Stream و Buffer واقعی حافظه است.

در واقع، سه کلاس قبلی از این کلاس برای انجام عملیات اصلی روی Buffer استفاده می‌کنند.

در بیشتر برنامه‌ها نیازی نیست مستقیماً با `std::basic_spanbuf` کار کنیم؛ زیرا کلاس‌های `ispanstream`، `ospanstream` و `spanstream` رابط سطح بالاتری در اختیار ما قرار می‌دهند.

با این حال، اگر در حال طراحی یک Stream سفارشی یا کار با معماری `streambuf` باشیم، آشنایی با این کلاس اهمیت پیدا می‌کند.

## نحوه ساخت و مقداردهی اولیه

هر سه Stream اصلی با دریافت یک `std::span` ساخته می‌شوند. این `span` محدوده‌ی حافظه‌ای را مشخص می‌کند که Stream باید روی آن کار کند.

برای مثال، می‌توانیم از آرایه‌ی ثابت استفاده کنیم:

```cpp
#include <span>
#include <spanstream>

int main() {
    char buffer[256];

    std::ospanstream output{std::span<char>{buffer}};
}
```

همچنین می‌توانیم از حافظه‌ی یک Container مانند `std::vector<char>` استفاده کنیم:

```cpp
#include <span>
#include <spanstream>
#include <vector>

int main() {
    std::vector<char> buffer(256);

    std::ospanstream output{std::span<char>{buffer}};
    output << "A message";
}
```

در این حالت نیز مالک حافظه، `std::vector` است و Stream فقط از فضای موجود استفاده می‌کند.

**نکته‌ی مهم:** اگر Container حافظه‌ی خود را جابه‌جا یا آزاد کند، `span` و Streamی که به حافظه‌ی قبلی اشاره می‌کنند دیگر معتبر نخواهند بود. برای نمونه، عملیاتی مانند افزایش ظرفیت `std::vector` ممکن است باعث Reallocation شود. بنابراین تا زمانی که Stream از Buffer استفاده می‌کند، نباید عملیاتی انجام دهیم که اعتبار حافظه‌ی آن را از بین ببرد.

## مفهوم openmode و نحوه استفاده از آن

Streamهای این خانواده نیز مانند سایر Streamهای استاندارد از `std::ios_base::openmode` استفاده می‌کنند.

این پارامتر مشخص می‌کند که Stream چه نوع عملیاتی را روی Buffer مجاز می‌داند.

مهم‌ترین مقادیر آن عبارت‌اند از:

| مقدار | کاربرد |
|---|---|
| `std::ios::in` | فعال کردن عملیات ورودی |
| `std::ios::out` | فعال کردن عملیات خروجی |
| `std::ios::ate` | قرار دادن موقعیت اولیه در انتهای Stream |
| `std::ios::app` | انتقال موقعیت نوشتن به انتها پیش از هر عملیات نوشتن |
| `std::ios::binary` | تعیین حالت Binary |
| `std::ios::trunc` | حذف محتوای قبلی از دید Stream هنگام باز شدن |

برای مثال، اگر بخواهیم یک `spanstream` با قابلیت خواندن و نوشتن بسازیم، می‌توانیم از حالت پیش‌فرض استفاده کنیم:

```cpp
std::spanstream stream{std::span<char>{buffer}};
```

حالت پیش‌فرض این کلاس ترکیب `std::ios_base::in | std::ios_base::out` است.

در مقابل، حالت پیش‌فرض `std::ospanstream` فقط `out` و حالت پیش‌فرض `std::ispanstream` فقط `in` است.

همچنین می‌توانیم Mode را به‌صورت صریح مشخص کنیم:

```cpp
std::spanstream stream{
    std::span<char>{buffer},
    std::ios::in | std::ios::out
};
```

### نکته درباره trunc و app

وجود `trunc` در مجموعه‌ی `openmode` به این معنا نیست که Buffer جدیدی ساخته یا حافظه‌ی آن پاک می‌شود. این Mode رفتار محتوای Stream را هنگام شروع عملیات مشخص می‌کند؛ خود حافظه همچنان همان حافظه‌ی متعلق به برنامه است.

همچنین `app` باعث می‌شود عملیات نوشتن در انتهای ناحیه‌ی خروجی انجام شود. این رفتار با `ate` یکسان نیست: `ate` موقعیت اولیه را به انتها می‌برد، اما `app` پیش از هر نوشتن موقعیت را به انتها منتقل می‌کند.

در کاربردهای معمول Buffer ثابت، انتخاب Mode باید با دقت انجام شود؛ زیرا ترکیب نامناسب حالت‌ها می‌تواند با هدف خواندن یا نوشتن برنامه سازگار نباشد.

## دریافت و تغییر Buffer با span

یکی از مهم‌ترین قابلیت‌های این خانواده، تابع عضو `span()` است.

این تابع دو کاربرد دارد:

- دریافت یک View از Buffer مرتبط با Stream.
- جایگزین کردن Buffer فعلی با یک ناحیه‌ی حافظه‌ی دیگر.

### دریافت Buffer

در یک Stream خروجی، فراخوانی `span()` ناحیه‌ای را برمی‌گرداند که تا آن لحظه نوشته شده است؛ نه لزوماً تمام ظرفیت Buffer اولیه.

```cpp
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

در این مثال، `written.size()` تعداد کاراکترهای نوشته‌شده را نشان می‌دهد.

در Stream ورودی، `span()` نمایی از Buffer ورودی را برمی‌گرداند. در `std::ispanstream` نوع بازگشتی `std::span<const CharT>` است؛ زیرا این Stream برای خواندن طراحی شده است.

### جایگزین کردن Buffer

می‌توانیم پس از ساخت Stream، Buffer دیگری را به آن متصل کنیم:

```cpp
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

با فراخوانی Setter مربوط به `span()`، Buffer کنترل‌شده توسط `spanbuf` عوض می‌شود.

باید توجه داشت که این عملیات حافظه‌ی قبلی را آزاد نمی‌کند و هیچ‌کدام از دو Buffer نیز تحت مالکیت Stream قرار نمی‌گیرند.

همچنین پس از تعویض Buffer، نباید فرض کنیم که موقعیت‌ها و وضعیت‌های قبلی Stream دقیقاً همان چیزی هستند که برای Buffer جدید نیاز داریم. اگر لازم است از ابتدای Buffer جدید بخوانیم یا بنویسیم، موقعیت مربوطه را صریحاً با `seekg()` یا `seekp()` تنظیم کنیم.

## مدیریت موقعیت خواندن و نوشتن

از آنجا که Streamهای `spanstream` از خانواده‌ی استاندارد iostream پیروی می‌کنند، می‌توانیم از توابع معمول جابه‌جایی موقعیت استفاده کنیم.

مهم‌ترین این توابع عبارت‌اند از:

| تابع | کاربرد |
|---|---|
| `seekg()` | تغییر موقعیت خواندن |
| `seekp()` | تغییر موقعیت نوشتن |
| `tellg()` | دریافت موقعیت فعلی خواندن |
| `tellp()` | دریافت موقعیت فعلی نوشتن |

برای مثال:

```cpp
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

خروجی این برنامه `D` خواهد بود؛ زیرا موقعیت خواندن به اندیس ۳ منتقل شده است.

نکته‌ی مهم این است که موقعیت‌های Get و Put مستقل هستند. برای همین اگر پس از نوشتن بخواهیم از ابتدای داده‌ها بخوانیم، باید موقعیت خواندن را جداگانه تنظیم کنیم.

## رفتار هنگام پر شدن Buffer

یکی از مهم‌ترین تفاوت‌های `spanstream` با `stringstream`، ثابت بودن ظرفیت حافظه است.

در `stringstream`، Buffer داخلی می‌تواند در صورت نیاز رشد کند؛ اما `spanstream` چنین قابلیتی ندارد.

برای مثال:

```cpp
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

در این مثال، ظرفیت Buffer برای نگهداری کل متن کافی نیست. در نتیجه عملیات نوشتن نمی‌تواند به شکل کامل انجام شود و وضعیت خطای Stream فعال می‌شود.

بنابراین همیشه باید ظرفیت Buffer را متناسب با حداکثر خروجی مورد انتظار انتخاب کنیم و وضعیت Stream را پس از عملیات مهم بررسی کنیم.

**نکته:** پر شدن Buffer به معنی افزایش خودکار حافظه نیست. اگر به فضای بیشتری نیاز داریم، باید خودمان Buffer بزرگ‌تری تهیه کنیم و آن را به Stream متصل کنیم یا از ساختاری با ظرفیت قابل رشد مانند `std::string` استفاده کنیم.

## تفاوت spanstream و stringstream

هر دو خانواده برای انجام عملیات Stream روی داده‌های حافظه‌ای مناسب هستند، اما مدل مدیریت حافظه‌ی آن‌ها متفاوت است.

| ویژگی | `std::stringstream` | `std::spanstream` |
|---|---|---|
| Buffer | تحت مدیریت Stream | حافظه‌ی خارجی و غیرمالکیتی |
| تخصیص حافظه | امکان تخصیص و رشد Buffer | Buffer ثابت و بدون رشد خودکار |
| نیاز به حافظه‌ی اولیه | خیر | بله |
| دریافت View از داده | با `str()` معمولاً رشته دریافت می‌شود | با `span()` یک View دریافت می‌شود |
| استفاده از حافظه‌ی از قبل تخصیص‌یافته | به‌صورت مستقیم مدل اصلی آن نیست | کاربرد اصلی آن است |
| مناسب برای | پردازش عمومی رشته‌ها | پردازش روی Buffer مشخص و محدود |

### چه زمانی از spanstream استفاده کنیم؟

استفاده از `spanstream` زمانی منطقی است که:

- Buffer از قبل در اختیار ما قرار دارد.
- حداکثر اندازه‌ی داده مشخص یا قابل پیش‌بینی است.
- می‌خواهیم از امکانات `iostream` بدون ساخت Buffer مستقل استفاده کنیم.
- در مسیرهای حساس به تخصیص حافظه، می‌خواهیم از تخصیص حافظه‌ی داخلی Stream جلوگیری کنیم.
- داده‌ها در حافظه‌ی متعلق به بخش دیگری از برنامه نگهداری می‌شوند و می‌خواهیم روی همان داده‌ها عملیات Stream انجام دهیم.

### چه زمانی از spanstream استفاده نکنیم؟

اگر اندازه‌ی خروجی از قبل مشخص نیست و احتمال رشد مداوم داده وجود دارد، `std::stringstream` یا ساختارهای دیگری که امکان رشد دارند معمولاً انتخاب ساده‌تری هستند.

همچنین اگر فقط به تبدیل یک عدد به متن یا Parsing ساده‌ی یک مقدار نیاز داریم، ممکن است توابعی مانند `std::to_chars` و `std::from_chars` مناسب‌تر باشند؛ زیرا برای این کارها به ساختار کامل Stream نیاز نداریم.

## کاربردهای عملی

### قالب‌بندی خروجی در Buffer از پیش تخصیص‌یافته

فرض کنید در یک سیستم، یک Buffer ثابت از قبل در اختیار داریم و باید اطلاعاتی را به شکل متنی در آن قرار دهیم.

```cpp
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

این روش می‌تواند در ساخت پیام‌های متنی، گزارش‌ها یا قالب‌بندی داده‌هایی که باید در Buffer مشخصی قرار بگیرند مفید باشد.

### Parsing داده‌های موجود در حافظه

فرض کنید یک پیام از قبل در حافظه قرار دارد و می‌خواهیم بخش‌های آن را با قواعد معمول Stream استخراج کنیم.

```cpp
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

در این مثال، داده‌ی ورودی بدون نیاز به ساخت یک `std::istringstream` مستقل از روی رشته، مستقیماً از حافظه خوانده می‌شود.

البته توجه داشته باشید که استفاده از `std::string` برای فیلد `name` همچنان ممکن است تخصیص حافظه داشته باشد. مزیت `spanstream` این است که خود Stream برای Buffer ورودی یک کپی مستقل نمی‌سازد؛ نه اینکه کل عملیات Parsing الزاماً بدون تخصیص حافظه باشد.

## ارتباط spanstream با span

قابلیت `std::span` در ++C20 معرفی شد و هدف آن ارائه‌ی یک View سبک و غیرمالکیتی از یک دنباله‌ی پیوسته از عناصر بود.

`spanstream` در ++C23 از همین مفهوم برای اتصال Stream به حافظه استفاده می‌کند.

به بیان ساده:

- `std::span` محدوده‌ی حافظه و اندازه‌ی آن را مشخص می‌کند.
- `std::spanbuf` این محدوده را به‌عنوان Buffer مربوط به Stream مدیریت می‌کند.
- کلاس‌های `ispanstream`، `ospanstream` و `spanstream` رابط‌های سطح بالای ورودی و خروجی را فراهم می‌کنند.

بنابراین آشنایی با طول عمر و محدودیت‌های `std::span` برای استفاده‌ی صحیح از `spanstream` ضروری است.

## نکات مهم درباره طول عمر و ایمنی حافظه

از آنجا که Stream مالک Buffer نیست، طول عمر حافظه یکی از مهم‌ترین ملاحظات طراحی است.

### جلوگیری از Dangling Buffer

کد زیر خطرناک است:

```cpp
#include <span>
#include <spanstream>

std::ospanstream createStream() {
    char buffer[64];
    std::ospanstream stream{std::span<char>{buffer}};

    stream << "Hello";
    return stream;
}
```

در این مثال، آرایه‌ی `buffer` با پایان تابع از بین می‌رود؛ اما Stream بازگردانده‌شده همچنان به حافظه‌ی آن اشاره می‌کند.

در نتیجه، استفاده از Stream بازگشتی باعث دسترسی به حافظه‌ی نامعتبر خواهد شد.

راه‌حل این است که مالک حافظه را در Scopeای نگه داریم که طول عمر آن از Stream کوتاه‌تر نباشد؛ یا مالکیت حافظه و Stream را در یک ساختار با طراحی صحیح کنار هم قرار دهیم.

### جلوگیری از Reallocation

اگر Buffer از `std::vector` گرفته شده باشد، عملیاتی که باعث Reallocation شود می‌تواند اشاره‌گر ذخیره‌شده در `span` را نامعتبر کند.

پس تا زمانی که Stream به حافظه‌ی Vector متصل است، نباید ظرفیت آن را به شکلی تغییر دهیم که حافظه جابه‌جا شود.

### ملاحظات Thread Safety

خود `spanstream` مالکیت یا سازوکار Synchronization برای حافظه‌ی مشترک فراهم نمی‌کند.

اگر چند Stream به نواحی حافظه‌ی هم‌پوشان دسترسی داشته باشند و دست‌کم یکی از آن‌ها در حال نوشتن باشد، دسترسی هم‌زمان بدون Synchronization مناسب می‌تواند Data Race ایجاد کند.

بنابراین در برنامه‌های Multi-threaded باید دسترسی به Buffer مشترک را به‌درستی مدیریت کنیم.

## حرکت دادن و کپی کردن Stream

کلاس‌های این خانواده Copyable نیستند؛ یعنی Copy Constructor و Copy Assignment آن‌ها حذف شده است.

اما عملیات Move برای آن‌ها پشتیبانی می‌شود.

برای مثال:

```cpp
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

در این مثال Stream با استفاده از Move Construction به شیء دیگری منتقل می‌شود.

با این حال، Move کردن Stream به معنی انتقال مالکیت Buffer نیست. حافظه همچنان متعلق به مالک اصلی آن است و باید در تمام مدت استفاده‌ی Stream معتبر باقی بماند.

همچنین نباید پس از Move کردن، بدون بررسی وضعیت شیء مبدأ از آن استفاده کنیم؛ زیرا وضعیت آن پس از Move برای استفاده‌ی عادی تضمین نشده است.

## دسترسی به Buffer داخلی با rdbuf

مانند سایر Streamهای استاندارد، می‌توانیم به Buffer سطح پایین Stream نیز دسترسی داشته باشیم.

تابع `rdbuf()` اشاره‌گری به شیء `std::basic_spanbuf` داخلی را برمی‌گرداند.

برای مثال:

```cpp
#include <span>
#include <spanstream>

int main() {
    char buffer[128];

    std::spanstream stream{std::span<char>{buffer}};

    auto* bufferObject = stream.rdbuf();

    (void)bufferObject;
}
```

این قابلیت زمانی مفید است که بخواهیم با رابط سطح پایین Stream Buffer کار کنیم.

در استفاده‌های معمول، بهتر است از رابط خود Stream استفاده کنیم و فقط زمانی سراغ `rdbuf()` برویم که واقعاً به امکانات سطح پایین‌تر نیاز داشته باشیم.

## بررسی پشتیبانی کامپایلر و کتابخانه استاندارد

وجود پشتیبانی از استاندارد زبان ++C23 به‌تنهایی تضمین نمی‌کند که تمام قابلیت‌های Library آن نیز در نسخه‌ی مورد استفاده پیاده‌سازی شده باشند.

برای بررسی پشتیبانی از `spanstream` می‌توانیم از Feature-Test Macro زیر استفاده کنیم:

```cpp
#include <version>

#if defined(__cpp_lib_spanstream) && __cpp_lib_spanstream >= 202106L
    // std::spanstream is available
#else
    #error "std::spanstream is not supported by this standard library"
#endif
```

مقدار استاندارد این Macro برابر `202106L` است.

بنابراین هنگام استفاده از این قابلیت باید هم Compiler و هم پیاده‌سازی Standard Library مورد استفاده از آن پشتیبانی کنند.

## مقایسه با روش‌های جایگزین

`spanstream` تنها راه کار با Buffer حافظه نیست. بسته به مسئله، ابزارهای دیگری نیز ممکن است انتخاب مناسب‌تری باشند.

| ابزار | کاربرد اصلی | ویژگی مهم |
|---|---|---|
| `std::stringstream` | خواندن و نوشتن داده‌ی متنی در حافظه | مدیریت و رشد Buffer توسط Stream |
| `std::spanstream` | عملیات Stream روی حافظه‌ی از قبل تخصیص‌یافته | Buffer ثابت و غیرمالکیتی |
| `std::string_view` | مشاهده‌ی غیرمالکیتی متن | فاقد قابلیت Stream و نوشتن |
| `std::span` | مشاهده‌ی غیرمالکیتی دنباله‌ی پیوسته | فاقد قابلیت Parsing و Formatting |
| `std::to_chars` | تبدیل مقدار به متن | بدون نیاز به Stream و با کنترل مستقیم Buffer |
| `std::from_chars` | تبدیل متن به مقدار | Parsing مستقیم از محدوده‌ی حافظه |

نکته این است که `spanstream` جایگزین همه‌ی این ابزارها نیست. ارزش اصلی آن زمانی مشخص می‌شود که به رابط Stream نیاز داریم، اما می‌خواهیم Buffer را خودمان تأمین و کنترل کنیم.

## جمع‌بندی

خانواده‌ی `std::spanstream` در ++C23 راهی استاندارد برای انجام عملیات Input و Output روی یک ناحیه‌ی حافظه‌ی از پیش تخصیص‌یافته فراهم می‌کند.

مهم‌ترین ویژگی‌های آن عبارت‌اند از:

- استفاده از حافظه‌ی خارجی از طریق `std::span`.
- عدم مالکیت Buffer توسط Stream.
- عدم رشد خودکار ظرفیت Buffer.
- پشتیبانی از امکانات معمول `iostream`.
- امکان خواندن، نوشتن یا انجام هر دو عملیات با توجه به نوع Stream.
- دریافت و تعویض Buffer با استفاده از `span()`.
- مناسب بودن برای سناریوهایی که Buffer از قبل مشخص است و کنترل تخصیص حافظه اهمیت دارد.

در مقابل، برنامه‌نویس باید طول عمر Buffer، ظرفیت آن، وضعیت خطای Stream و دسترسی هم‌زمان به حافظه را مدیریت کند.

به‌طور خلاصه، اگر به امکانات استاندارد Stream نیاز دارید اما نمی‌خواهید Stream مالک Buffer باشد یا برای آن حافظه‌ی جداگانه‌ای مدیریت کند، `std::spanstream` یکی از ابزارهای مهم و کاربردی ++C23 است.

## منابع

- [cppreference: std::basic_spanstream](https://en.cppreference.com/w/cpp/io/basic_spanstream)
- [cppreference: std::basic_spanbuf](https://en.cppreference.com/w/cpp/io/basic_spanbuf)
- [cppreference: std::basic_spanstream::span](https://en.cppreference.com/w/cpp/io/basic_spanstream/span)
- [cppreference: Header <spanstream>](https://en.cppreference.com/w/cpp/header/spanstream)
- [C++ Standard Proposal P0448R4: A strstream replacement using span](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2021/p0448r4.html)


---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>