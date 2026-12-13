<div align="center">

[🇺🇸 English](../../en/cpp23/std_source_location_improvements.md) | [🇮🇷 فارسی](./std_source_location_improvements.md)

</div>

---

# **بررسی قابلیت‌های std::source_location در ++C23**

## **مقدمه**

قابلیت `std::source_location` یکی از امکانات کاربردی Standard Library است که در استاندارد ++C20 معرفی شد. هدف اصلی آن فراهم‌کردن راهی استاندارد برای دسترسی به اطلاعات محل قرارگیری یک فراخوانی در کد منبع است؛ اطلاعاتی مانند:

- نام فایل منبع (Source File)
- شماره خط (Line Number)
- شماره ستون (Column Number)
- نام تابع (Function Name)

این قابلیت به توسعه‌دهندگان اجازه می‌دهد بدون استفاده از Macroهای سنتی مانند `__FILE__`، `__LINE__` و `__func__`، اطلاعات مربوط به محل فراخوانی توابع را به دست آورند.

**یک نکته مهم درباره ++C23:** برخلاف عنوانی که ممکن است در برخی منابع آموزشی مشاهده کنید، استاندارد ++C23 تغییر یا قابلیت جدید مستقلی برای `std::source_location` معرفی نکرده است. این کلاس همچنان همان قابلیت استانداردشده در ++C20 است و Feature Test Macro آن نیز تغییری نکرده است.

بااین‌حال، استاندارد ++C23 قابلیت‌های مرتبطی مانند `std::stacktrace` را معرفی کرده که در کنار `std::source_location` می‌توانند سیستم‌های Logging و Diagnostics پیشرفته‌تری ایجاد کنند.

در این مستند ابتدا ساختار و رفتار `std::source_location` را بررسی می‌کنیم و سپس کاربردهای حرفه‌ای، محدودیت‌ها و ارتباط آن با قابلیت‌های ++C23 را توضیح می‌دهیم.

## **معرفی std::source_location**

کلاس `std::source_location` در Header زیر تعریف شده است:

```
#include <source_location>
```

این کلاس اطلاعات مربوط به محل قرارگیری یک نقطه از کد منبع را در اختیار برنامه قرار می‌دهد.

برای مثال، فرض کنید تابعی برای ثبت پیام‌های Log نوشته‌ایم. معمولاً هنگام ثبت پیام، علاوه بر متن پیام، به نام فایل و شماره خطی که تابع از آن فراخوانی شده نیز نیاز داریم.

در روش‌های قدیمی‌تر، برای دستیابی به چنین اطلاعاتی معمولاً از Macroهای پیش‌پردازنده استفاده می‌شد:

```
#include <iostream>

void logMessage(
    const char* message,
    const char* file,
    int line)
{
    std::cout << file << ':' << line
              << " - " << message << '\n';
}

#define LOG(message) \
    logMessage(message, __FILE__, __LINE__)

int main()
{
    LOG("Application started");
}
```

در این روش، Macro هنگام Preprocessing گسترش پیدا می‌کند و اطلاعات مربوط به محل فراخوانی را به تابع ارسال می‌کند.

این روش کار می‌کند، اما استفاده گسترده از Macroها معایبی دارد:

- Macroها تابع واقعی زبان ++C نیستند.
- رفتار آن‌ها به قواعد Preprocessor وابسته است.
- Debugging و نگهداری آن‌ها می‌تواند دشوارتر باشد.
- Macroها Scope و Type Safety معمول توابع را ندارند.
- انتقال اطلاعات محل فراخوانی به توابع دیگر نیازمند طراحی جداگانه است.

کلاس `std::source_location` برای حل این مشکلات طراحی شده است.

## **ساختار داخلی و رابط عمومی کلاس**

کلاس `std::source_location` رابط عمومی کوچکی دارد:

```
namespace std {

    class source_location {
    public:

        static consteval source_location current() noexcept;

        constexpr source_location() noexcept;

        constexpr uint_least32_t line() const noexcept;

        constexpr uint_least32_t column() const noexcept;

        constexpr const char* file_name() const noexcept;

        constexpr const char* function_name() const noexcept;
    };

}
```

این کد صرفاً برای نمایش رابط عمومی کلاس است و نباید آن را پیاده‌سازی واقعی کلاس در کتابخانه استاندارد در نظر گرفت.

چهار تابع اصلی این کلاس اطلاعات محل قرارگیری کد را ارائه می‌کنند.

### **دریافت شماره خط با line**

تابع `line` شماره خطی را برمی‌گرداند که محل موردنظر در آن قرار دارد.

```
#include <iostream>
#include <source_location>

int main()
{
    const auto location = std::source_location::current();

    std::cout << location.line() << '\n';
}
```

مقدار بازگشتی از نوع `std::uint_least32_t` است و شماره خط را به‌صورت عدد صحیح بدون علامت نمایش می‌دهد.

### **دریافت شماره ستون با column**

تابع `column` شماره ستون محل موردنظر را برمی‌گرداند.

```
#include <iostream>
#include <source_location>

int main()
{
    const auto location = std::source_location::current();

    std::cout << location.column() << '\n';
}
```

این قابلیت می‌تواند در ساخت ابزارهای Diagnostics، نمایش دقیق محل خطا و ابزارهای پردازش کد منبع مفید باشد.

توجه داشته باشید که شماره ستون به نحوه محاسبه موقعیت توسط Compiler وابسته است و نباید آن را الزاماً معادل تعداد کاراکترهای Unicode یا تعداد بایت‌های فایل در نظر گرفت.

### **دریافت نام فایل با file_name**

تابع `file_name` نام فایل منبع را برمی‌گرداند.

```
#include <iostream>
#include <source_location>

int main()
{
    const auto location = std::source_location::current();

    std::cout << location.file_name() << '\n';
}
```

خروجی ممکن است چیزی شبیه این باشد:

```
main.cpp
```

البته بسته به Compiler، تنظیمات Build و نحوه کامپایل، ممکن است مسیر کامل فایل نیز برگردانده شود.

بنابراین نباید به شکل خروجی یا کامل‌بودن مسیر وابسته شوید.

### **دریافت نام تابع با function_name**

تابع `function_name` نام تابعی را که محل موردنظر در آن قرار دارد برمی‌گرداند.

```
#include <iostream>
#include <source_location>

void calculate()
{
    const auto location = std::source_location::current();

    std::cout << location.function_name() << '\n';
}

int main()
{
    calculate();
}
```

خروجی ممکن است به شکل زیر باشد:

```
void calculate()
```

نکته مهم این است که استاندارد، قالب دقیق رشته بازگشتی را مشخص نمی‌کند.

برای مثال، نام تابع ممکن است شامل موارد زیر باشد:

- Return Type
- نام تابع
- پارامترهای تابع
- اطلاعات مربوط به Template Instantiation

این موضوع به Compiler و پیاده‌سازی آن وابسته است.

در نتیجه، بهتر است از `function_name` برای نمایش اطلاعات Diagnostics استفاده کنید، نه برای استخراج نام تابع و انجام عملیات حساس به قالب رشته.

## **مفهوم مهم current و نحوه عملکرد آن**

مهم‌ترین قسمت `std::source_location` تابع `current` است.

```
static consteval source_location current() noexcept;
```

این تابع اطلاعات مربوط به محل فراخوانی خود را تولید می‌کند.

اما نکته‌ای وجود دارد که درک آن برای استفاده صحیح از این کلاس بسیار مهم است:

**محل فراخوانی current اهمیت دارد، نه صرفاً محلی که تابعی حاوی آن اجرا می‌شود.**

برای درک بهتر، مثال زیر را بررسی کنید:

```
#include <iostream>
#include <source_location>

void printLocation()
{
    const auto location = std::source_location::current();

    std::cout << location.file_name() << '\n';
    std::cout << location.line() << '\n';
}

int main()
{
    printLocation();
}
```

در این مثال، اطلاعات مربوط به محل فراخوانی `current` ثبت می‌شود؛ بنابراین خروجی به محل تعریف تابع `printLocation` اشاره می‌کند.

اما معمولاً چیزی که می‌خواهیم، محل فراخوانی تابع `printLocation` است.

برای حل این مسئله باید از Default Argument استفاده کنیم.

## **استفاده از Default Argument برای ثبت محل فراخوانی**

یکی از مهم‌ترین ویژگی‌های `std::source_location`، قابلیت استفاده از آن به‌عنوان Default Argument است.

به این ترتیب، می‌توان اطلاعات محل فراخوانی تابع را بدون ارسال صریح پارامتر دریافت کرد.

```
#include <iostream>
#include <source_location>
#include <string_view>

void logMessage(
    std::string_view message,
    const std::source_location& location =
        std::source_location::current())
{
    std::cout << location.file_name() << ':'
              << location.line() << " - "
              << message << '\n';
}

void processData()
{
    logMessage("Processing data");
}

int main()
{
    logMessage("Application started");

    processData();
}
```

در این مثال، اتفاق جالبی رخ می‌دهد.

وقتی تابع `logMessage` بدون ارسال پارامتر دوم فراخوانی می‌شود، مقدار Default Argument در محل فراخوانی تابع تعیین می‌شود.

بنابراین:

- فراخوانی اول، محل فراخوانی در `main` را ثبت می‌کند.
- فراخوانی دوم، محل فراخوانی در `processData` را ثبت می‌کند.

درواقع، دیگر نیازی نیست محل فراخوانی را با Macro یا پارامترهای دستی به تابع ارسال کنیم.

این همان کاربرد اصلی `std::source_location` است.

## **مقایسه رفتار current در محل‌های مختلف**

برای درک دقیق‌تر رفتار این قابلیت، سه حالت متفاوت را بررسی می‌کنیم.

### **حالت اول: فراخوانی مستقیم داخل تابع**

```
void logMessage()
{
    auto location = std::source_location::current();
}
```

در این حالت، اطلاعات محل قرارگیری `current` ثبت می‌شود.

### **حالت دوم: استفاده در Default Argument**

```
void logMessage(
    std::source_location location =
        std::source_location::current())
{
}
```

در این حالت، اگر آرگومان دوم ارسال نشود، اطلاعات مربوط به محل فراخوانی `logMessage` ثبت می‌شود.

### **حالت سوم: ارسال صریح source_location**

```
void logMessage(std::source_location location)
{
}

int main()
{
    logMessage(std::source_location::current());
}
```

در این حالت، اطلاعات مربوط به محل فراخوانی صریح `current` ثبت می‌شود.

این سه حالت ممکن است در ظاهر مشابه باشند، اما محل ثبت اطلاعات آن‌ها متفاوت است.

## **کاربرد در سیستم‌های Logging**

یکی از بهترین کاربردهای `std::source_location` طراحی سیستم‌های Logging است.

در پروژه‌های بزرگ، ثبت پیام بدون اطلاعات محل تولید آن معمولاً برای Debugging کافی نیست.

به‌عنوان مثال، تصور کنید چندین بخش مختلف برنامه پیام زیر را تولید می‌کنند:

```
Invalid input
```

بدون اطلاعات مربوط به فایل، خط و تابع، پیدا کردن منشأ پیام دشوار خواهد بود.

با استفاده از `std::source_location` می‌توان یک Logger ساده طراحی کرد:

```
#include <iostream>
#include <source_location>
#include <string_view>

class Logger
{
public:

    static void info(
        std::string_view message,
        const std::source_location& location =
            std::source_location::current())
    {
        write("INFO", message, location);
    }

    static void warning(
        std::string_view message,
        const std::source_location& location =
            std::source_location::current())
    {
        write("WARNING", message, location);
    }

    static void error(
        std::string_view message,
        const std::source_location& location =
            std::source_location::current())
    {
        write("ERROR", message, location);
    }

private:

    static void write(
        std::string_view level,
        std::string_view message,
        const std::source_location& location)
    {
        std::clog
            << '[' << level << "] "
            << location.file_name() << ':'
            << location.line() << " "
            << location.function_name() << " - "
            << message << '\n';
    }
};

int main()
{
    Logger::info("Application started");

    Logger::warning("Low memory");

    Logger::error("Unable to open file");
}
```

در این طراحی، تابع `write` اطلاعات دریافتی را مصرف می‌کند و هیچ نیازی به فراخوانی مجدد `current` ندارد.

این نکته اهمیت زیادی دارد؛ زیرا اگر درون `write` دوباره `current` را فراخوانی کنیم، محل اجرای `write` ثبت خواهد شد، نه محل فراخوانی Logger.

## **استفاده در توابع عمومی و کتابخانه‌ها**

یکی دیگر از کاربردهای مهم این کلاس، طراحی APIهای عمومی است.

فرض کنید کتابخانه‌ای برای مدیریت داده‌ها نوشته‌اید و می‌خواهید هنگام دریافت ورودی نامعتبر، اطلاعات محل فراخوانی را نیز در اختیار سیستم Diagnostics قرار دهید.

```
#include <iostream>
#include <source_location>
#include <stdexcept>
#include <string_view>

void validate(
    int value,
    std::source_location location =
        std::source_location::current())
{
    if (value < 0)
    {
        std::cerr
            << "Invalid value at "
            << location.file_name() << ':'
            << location.line() << '\n';

        throw std::invalid_argument("Negative value");
    }
}

int main()
{
    validate(10);

    validate(-5);
}
```

در این مثال، تابع `validate` می‌تواند بدون دریافت پارامتر اضافی از طرف فراخواننده، اطلاعات محل استفاده نادرست از API را ثبت کند.

این قابلیت در طراحی موارد زیر مفید است:

- Libraryهای عمومی
- Frameworkها
- سیستم‌های اعتبارسنجی
- سیستم‌های Assertion
- ابزارهای Diagnostics
- سیستم‌های مدیریت خطا

البته ثبت محل فراخوانی به‌تنهایی جایگزین مدیریت صحیح Exception یا Error Handling نیست.

## **کاربرد در Assertion و بررسی شرایط**

در بسیاری از پروژه‌ها، Assertion برای بررسی شرایطی استفاده می‌شود که برقرارنبودن آن‌ها نشان‌دهنده وجود یک خطای برنامه‌نویسی است.

با استفاده از `std::source_location` می‌توان یک Assertion اختصاصی طراحی کرد.

```
#include <cstdlib>
#include <iostream>
#include <source_location>
#include <string_view>

void assertion(
    bool condition,
    std::string_view message,
    std::source_location location =
        std::source_location::current())
{
    if (!condition)
    {
        std::cerr
            << "Assertion failed: "
            << message << '\n'
            << "File: " << location.file_name() << '\n'
            << "Line: " << location.line() << '\n'
            << "Function: " << location.function_name()
            << '\n';

        std::abort();
    }
}

int main()
{
    int value = -10;

    assertion(value >= 0, "Value must be non-negative");
}
```

در این طراحی، اطلاعات مربوط به محل فراخوانی Assertion به‌صورت خودکار ثبت می‌شود.

توجه داشته باشید که عبارت شرطی همچنان طبق قواعد معمول زبان ارزیابی می‌شود. برخلاف Macroهای Assertion، تابع معمولی نمی‌تواند از Preprocessor برای حذف کامل ارزیابی شرط در Buildهای Release استفاده کند.

## **نکته مهم درباره توابع Wrapper**

یکی از اشتباهات رایج هنگام استفاده از `std::source_location`، فراموش‌کردن انتقال اطلاعات محل فراخوانی در توابع Wrapper است.

فرض کنید Logger را با تابع دیگری احاطه کرده‌ایم:

```
#include <iostream>
#include <source_location>
#include <string_view>

void log(
    std::string_view message,
    std::source_location location =
        std::source_location::current())
{
    std::cout
        << location.file_name() << ':'
        << location.line() << " - "
        << message << '\n';
}

void debug(std::string_view message)
{
    log(message);
}

int main()
{
    debug("Debug message");
}
```

در این مثال، اطلاعات ثبت‌شده مربوط به محل فراخوانی `log` درون تابع `debug` است.

بنابراین به‌جای محل فراخوانی `debug`، محل فراخوانی داخلی `log` ثبت می‌شود.

برای حل این مشکل باید `source_location` را در Wrapper نیز دریافت و به تابع بعدی منتقل کنیم:

```
#include <iostream>
#include <source_location>
#include <string_view>

void log(
    std::string_view message,
    std::source_location location =
        std::source_location::current())
{
    std::cout
        << location.file_name() << ':'
        << location.line() << " - "
        << message << '\n';
}

void debug(
    std::string_view message,
    std::source_location location =
        std::source_location::current())
{
    log(message, location);
}

int main()
{
    debug("Debug message");
}
```

اکنون محل فراخوانی `debug` ثبت می‌شود.

**قاعده مهم:** هر تابع واسطی که می‌خواهد اطلاعات محل فراخوانی تابع بالادستی را حفظ کند، باید `source_location` دریافتی را به تابع بعدی منتقل کند.

این موضوع هنگام طراحی زنجیره‌ای از توابع Logging، Diagnostics و Error Handling اهمیت زیادی دارد.

## **بررسی رفتار در Templateها**

قابلیت `std::source_location` در کنار Templateها نیز به‌خوبی قابل استفاده است.

```
#include <iostream>
#include <source_location>
#include <string_view>

template<typename T>
void process(
    const T& value,
    std::source_location location =
        std::source_location::current())
{
    std::cout
        << "Value: " << value << '\n'
        << "File: " << location.file_name() << '\n'
        << "Line: " << location.line() << '\n'
        << "Function: " << location.function_name() << '\n';
}

int main()
{
    process(100);

    process(std::string_view{"Hello"});
}
```

در این مثال، Default Argument هنگام فراخوانی تابع Template تعیین می‌شود.

بنابراین حتی اگر Compiler برای انواع مختلف، Templateهای متفاوتی ایجاد کند، اطلاعات محل فراخوانی همچنان به‌درستی قابل دریافت است.

نکته مهم این است که `source_location` اطلاعات محل فراخوانی را ارائه می‌کند، نه اطلاعات نوع Template را به‌صورت مستقل و استاندارد.

## **نکات مهم درباره عمر و نگهداری اطلاعات**

کلاس `std::source_location` یک Object کوچک برای نگهداری اطلاعات محل کد منبع است.

اما باید به چند نکته توجه کرد.

### **نگهداری اطلاعات در متغیر**

می‌توان اطلاعات دریافت‌شده را در یک متغیر نگهداری کرد:

```
#include <source_location>

int main()
{
    const auto location = std::source_location::current();

    const auto line = location.line();

    const auto file = location.file_name();
}
```

### **نگهداری در ساختارهای اطلاعاتی**

می‌توان یک نمونه از `source_location` را در ساختارهای داده‌ای ذخیره کرد:

```
#include <source_location>
#include <string>
#include <vector>

struct Diagnostic
{
    std::string message;
    std::source_location location;
};

int main()
{
    std::vector<Diagnostic> diagnostics;

    diagnostics.push_back({
        "Invalid configuration",
        std::source_location::current()
    });
}
```

این روش برای ساخت سیستم‌های Diagnostics و نگهداری اطلاعات خطا مفید است.

بااین‌حال، باید توجه داشت که `file_name()` و `function_name()` اشاره‌گر به رشته‌های متعلق به پیاده‌سازی هستند. برای نگهداری مستقل و بلندمدت داده‌ها در قالبی مانند فایل یا شبکه، بهتر است اطلاعات رشته‌ای موردنیاز را در `std::string` کپی کنید.

همچنین `std::source_location` یک شناسه یکتای قابل‌حمل برای فایل، تابع یا محل کد نیست.

## **تفاوت std::source_location با Macroهای قدیمی**

مقایسه این کلاس با Macroهای سنتی می‌تواند به درک بهتر مزایای آن کمک کند.

| ویژگی                              | `std::source_location` | `__FILE__` و `__LINE__`   |
| ---------------------------------- | ---------------------- | ------------------------- |
| استاندارد                          | ++C20                  | Preprocessor              |
| دریافت نام فایل                    | دارد                   | دارد                      |
| دریافت شماره خط                    | دارد                   | دارد                      |
| دریافت شماره ستون                  | دارد                   | ندارد                     |
| دریافت نام تابع                    | دارد                   | با Macro جداگانه          |
| نیاز به Macro اختصاصی              | ندارد                  | معمولاً دارد              |
| قابلیت استفاده در Default Argument | دارد                   | مستقیماً به این شکل ندارد |
| Type Safety                        | دارد                   | ندارد                     |
| امکان انتقال به توابع دیگر         | دارد                   | نیازمند طراحی جداگانه     |

البته Macroهای قدیمی همچنان کاربرد دارند و حذف نشده‌اند.

برای مثال، در بعضی شرایط خاص مانند ساخت ابزارهای Preprocessor-based یا Assertionهایی که باید در زمان کامپایل حذف شوند، Macroها همچنان انتخاب مناسبی هستند.

بنابراین `std::source_location` جایگزین تمام کاربردهای Macroهای قدیمی نیست.

## **محدودیت‌های std::source_location**

با وجود کاربردهای فراوان، این کلاس محدودیت‌هایی دارد که در طراحی سیستم‌های حرفه‌ای باید در نظر گرفته شوند.

### **وابستگی اطلاعات به Compiler**

قالب رشته‌های بازگشتی توسط استاندارد به‌صورت دقیق تعیین نشده است.

بنابراین ممکن است خروجی `function_name` در Compilerهای مختلف متفاوت باشد.

همچنین مسیر فایل ممکن است با تنظیمات Build تغییر کند.

### **عدم تضمین مسیر کامل فایل**

تابع `file_name` الزاماً مسیر کامل فایل را برنمی‌گرداند.

بنابراین اگر سیستم شما برای تشخیص فایل به مسیر مطلق نیاز دارد، باید راهکار مستقلی برای مدیریت مسیرها در نظر بگیرید.

### **عدم ارائه Stack Trace**

کلاس `std::source_location` فقط اطلاعات مربوط به یک نقطه از کد را ارائه می‌کند.

این کلاس به‌تنهایی نمی‌تواند زنجیره توابعی را که منجر به رسیدن برنامه به آن نقطه شده‌اند نمایش دهد.

برای دریافت Stack Trace باید از راهکارهای دیگری استفاده کرد.

### **عدم تضمین قالب ثابت برای نام تابع**

نباید از خروجی `function_name` برای Parsing نام توابع یا ساخت سیستم‌هایی که به قالب دقیق نام تابع وابسته هستند استفاده کرد.

### **محدودیت در استفاده از اطلاعات پس از Build**

اطلاعات مربوط به Source Location به فایل و کدی وابسته هستند که برنامه از روی آن‌ها کامپایل شده است.

اگر فایل‌های منبع جابه‌جا شوند یا در محیط اجرا در دسترس نباشند، اطلاعات ثبت‌شده ممکن است برای Debugging مستقیم کافی نباشند.

## **ارتباط std::source_location با قابلیت‌های ++C23**

همان‌طور که در مقدمه اشاره شد، استاندارد ++C23 تغییر مستقیمی در رابط عمومی `std::source_location` ایجاد نکرده است.

بااین‌حال، یکی از قابلیت‌های مهم جدید این استاندارد، کتابخانه `std::stacktrace` است.

این کتابخانه در Header زیر قرار دارد:

```
#include <stacktrace>
```

کلاس `std::stacktrace` امکان نمایش اطلاعات Stack Trace را فراهم می‌کند.

تفاوت اساسی این دو قابلیت به شرح زیر است:

- `std::source_location` محل مشخصی از کد منبع را ثبت می‌کند.
- `std::stacktrace` اطلاعات مربوط به زنجیره اجرای توابع را نمایش می‌دهد.

به زبان ساده، `source_location` می‌تواند بگوید یک خطای مشخص در کدام فایل و خط رخ داده است؛ اما `stacktrace` می‌تواند اطلاعاتی درباره مسیر اجرای برنامه تا رسیدن به آن نقطه ارائه کند.

ترکیب این دو قابلیت می‌تواند در طراحی سیستم‌های پیشرفته Diagnostics مفید باشد.

### **آشنایی با std::stacktrace**

یک مثال ساده از استفاده این کتابخانه:

```
#include <iostream>
#include <stacktrace>

void printStackTrace()
{
    std::cout << std::stacktrace::current();
}

void process()
{
    printStackTrace();
}

int main()
{
    process();
}
```

در صورت پشتیبانی Compiler و Standard Library، خروجی می‌تواند شامل اطلاعاتی درباره توابع موجود در Stack باشد.

البته پشتیبانی از Stack Trace به ابزارهای کامپایل، Linker و امکانات Runtime وابسته است و نباید آن را در تمام محیط‌ها تضمین‌شده فرض کرد.

### **ترکیب std::source_location و std::stacktrace**

می‌توان هر دو قابلیت را در یک سیستم Diagnostics به کار برد:

```
#include <iostream>
#include <source_location>
#include <stacktrace>
#include <string_view>

void reportError(
    std::string_view message,
    std::source_location location =
        std::source_location::current())
{
    std::cerr
        << "Error: " << message << '\n'
        << "File: " << location.file_name() << '\n'
        << "Line: " << location.line() << '\n'
        << "Function: " << location.function_name() << '\n';

    std::cerr
        << "Stack Trace:\n"
        << std::stacktrace::current();
}

int main()
{
    reportError("Unexpected application state");
}
```

در این طراحی:

- `source_location` محل فراخوانی تابع `reportError` را ثبت می‌کند.
- `stacktrace` اطلاعات Stack مربوط به محل اجرای تابع را ارائه می‌کند.

این دو اطلاعات مکمل یکدیگر هستند، نه جایگزین یکدیگر.

توجه کنید که Stack Trace نمایش‌داده‌شده ممکن است به دلیل Optimization، Inlining و محدودیت‌های محیط اجرا دقیقاً مطابق ساختار ظاهری کد منبع نباشد.

همچنین دریافت Stack Trace معمولاً هزینه بیشتری نسبت به نگهداری یک `source_location` دارد؛ بنابراین بهتر است در بخش‌هایی استفاده شود که واقعاً به آن نیاز دارید.

## **بررسی Feature Test Macro**

برای بررسی پشتیبانی Standard Library از `std::source_location` می‌توان از Feature Test Macro مربوط به آن استفاده کرد.

نام این Macro به شکل زیر است:

```
__cpp_lib_source_location
```

مقدار استاندارد آن:

```
201907L
```

برای بررسی آن می‌توان از کد زیر استفاده کرد:

```
#include <version>

#if defined(__cpp_lib_source_location) && \
    __cpp_lib_source_location >= 201907L

#include <source_location>

#endif
```

نکته مهم این است که این Macro نشان‌دهنده پشتیبانی از قابلیت معرفی‌شده در ++C20 است و در ++C23 مقدار جدیدی برای آن تعریف نشده است.

همچنین وجود Macro به‌تنهایی به معنای پشتیبانی کامل از تمام قابلیت‌های موردنیاز پروژه نیست؛ باید نسخه Compiler و Standard Library را نیز بررسی کنید.

## **نکات طراحی و بهترین روش‌های استفاده**

برای استفاده حرفه‌ای از `std::source_location` رعایت چند نکته اهمیت دارد.

- **استفاده از Default Argument:** معمولاً بهترین روش برای دریافت محل فراخوانی یک تابع عمومی است.
- **انتقال اطلاعات در Wrapperها:** اگر تابعی واسط دارید، `source_location` را دریافت کرده و به تابع بعدی منتقل کنید.
- **عدم فراخوانی مجدد current:** در تابعی که اطلاعات محل فراخوانی را دریافت کرده است، نباید برای جایگزین‌کردن آن دوباره `current` را فراخوانی کنید.
- **عدم وابستگی به قالب رشته‌ها:** خروجی `function_name` و `file_name` را برای Parsing حساس به Compiler استفاده نکنید.
- **کپی‌کردن اطلاعات موردنیاز:** اگر قرار است اطلاعات برای مدت طولانی یا خارج از برنامه نگهداری شوند، رشته‌های موردنیاز را کپی کنید.
- **توجه به هزینه Stack Trace:** برای ثبت ساده محل خطا، استفاده از `source_location` معمولاً کافی است و نیازی به جمع‌آوری Stack Trace نیست.
- **توجه به امنیت اطلاعات:** مسیر فایل‌ها ممکن است ساختار داخلی سیستم Build یا مسیرهای محیط توسعه را آشکار کند. در برنامه‌های منتشرشده بهتر است اطلاعات حساس مسیرها مدیریت شوند.

## **جمع‌بندی**

قابلیت `std::source_location` یکی از ابزارهای مفید Standard Library در ++C20 است که دریافت اطلاعات مربوط به محل قرارگیری کد منبع را بدون نیاز به Macroهای اختصاصی امکان‌پذیر می‌کند.

مهم‌ترین کاربرد آن استفاده در Default Argument توابعی مانند Logger، Assertion، Diagnostics و APIهای عمومی است.

نکته کلیدی در استفاده از این کلاس، درک رفتار `current` و تفاوت محل فراخوانی آن با محل اجرای تابعی است که این قابلیت را در اختیار دارد.

از طرف دیگر، ++C23 با معرفی `std::stacktrace` ابزار مکمل قدرتمندی برای جمع‌آوری اطلاعات مربوط به مسیر اجرای برنامه فراهم کرده است.

بنابراین اگرچه `std::source_location` در ++C23 به‌صورت مستقیم توسعه پیدا نکرده، ترکیب آن با امکانات جدید این استاندارد می‌تواند به طراحی سیستم‌های Diagnostics حرفه‌ای‌تر و قابل‌نگهداری‌تر کمک کند.

## **منابع و مراجع**

- [cppreference – std::source_location](https://en.cppreference.com/w/cpp/utility/source_location?utm_source=chatgpt.com)
- [WG21 – P1208R6: Source Location](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1208r6.pdf?utm_source=chatgpt.com)
- [cppreference – std::stacktrace](https://en.cppreference.com/w/cpp/utility/stacktrace?utm_source=chatgpt.com)
- [cppreference – Library Feature Test Macros](https://en.cppreference.com/w/cpp/utility/feature_test?utm_source=chatgpt.com)

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>