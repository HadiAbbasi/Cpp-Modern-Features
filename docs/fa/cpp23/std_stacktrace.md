<div align="center">

[🇺🇸 English](../../en/cpp23/std_stacktrace.md) | [🇮🇷 فارسی](./std_stacktrace.md)

</div>

---

# **معرفی std::stacktrace در ++C23**

## **مقدمه**

یکی از چالش‌های مهم در توسعه نرم‌افزارهای بزرگ، پیدا کردن منشأ خطاهایی است که در زمان اجرای برنامه اتفاق می‌افتند. گاهی اوقات برنامه در یک تابع متوقف می‌شود یا یک Exception ایجاد می‌کند، اما مشخص نیست چه مسیری از فراخوانی توابع باعث رسیدن برنامه به آن نقطه شده است.

برای درک بهتر مسئله، فرض کنید توابع زیر یکدیگر را فراخوانی می‌کنند:

```
void functionC()
{
    throw std::runtime_error("Something went wrong");
}

void functionB()
{
    functionC();
}

void functionA()
{
    functionB();
}

int main()
{
    functionA();
}
```

در این مثال، خطا داخل تابع `functionC` اتفاق می‌افتد، اما برای رسیدن به آن تابع، ابتدا `main`، سپس `functionA` و بعد `functionB` اجرا شده‌اند.

دانستن اینکه خطا در کدام خط اتفاق افتاده، همیشه برای پیدا کردن علت اصلی آن کافی نیست. گاهی لازم است بدانیم چه توابعی و با چه ترتیبی ما را به آن نقطه رسانده‌اند.

در ++C23 کتابخانه استاندارد قابلیتی به نام `std::stacktrace` معرفی شده است که دقیقاً برای همین منظور کاربرد دارد.

این قابلیت امکان تهیه تصویری از زنجیره فراخوانی توابع (Call Stack) را در زمان اجرای برنامه فراهم می‌کند.

به کمک آن می‌توان اطلاعاتی مانند موارد زیر را برای بررسی و عیب‌یابی به دست آورد:

- توابعی که در مسیر اجرای فعلی قرار دارند.
- ترتیب فراخوانی توابع.
- اطلاعات مربوط به فایل منبع و شماره خط، در صورت پشتیبانی و در دسترس بودن.
- توضیحات مربوط به هر Stack Frame.
- بخشی از مسیر اجرای برنامه که برای تحلیل یک خطا اهمیت دارد.

نکته مهم این است که `std::stacktrace` یک قابلیت از Standard Library در ++C23 است، نه یک قابلیت جدید در زبان ++C یا یک دستور زبان جدید.

## **مفهوم Call Stack و Stack Trace**

قبل از بررسی API بهتر است تفاوت دو مفهوم Call Stack و Stack Trace را مشخص کنیم.

### **مفهوم Call Stack**

هنگامی که یک تابع، تابع دیگری را فراخوانی می‌کند، اطلاعات لازم برای ادامه اجرای برنامه باید حفظ شوند.

برای مثال:

```
void third()
{
    // Current execution
}

void second()
{
    third();
}

void first()
{
    second();
}

int main()
{
    first();
}
```

در زمان اجرای `third`، زنجیره فراخوانی توابع به شکل مفهومی زیر است:

```
main()
  |
  +-- first()
        |
        +-- second()
              |
              +-- third()
```

این زنجیره بخشی از وضعیت اجرای برنامه است که به آن Call Stack گفته می‌شود.

هر بار که یک تابع فراخوانی می‌شود، معمولاً اطلاعاتی مانند آدرس بازگشت و اطلاعات مربوط به اجرای تابع در Stack نگهداری می‌شوند.

البته جزئیات دقیق پیاده‌سازی Call Stack به ABI، معماری پردازنده، Compiler و سیستم‌عامل وابسته است.

### **مفهوم Stack Trace**

اصطلاح Stack Trace به نمایش یا ثبت اطلاعاتی از زنجیره فراخوانی توابع در یک لحظه مشخص از اجرای برنامه اشاره دارد.

برای مثال، ممکن است یک Stack Trace به شکل زیر نمایش داده شود:

```
0# third() in application.exe
1# second() in application.exe
2# first() in application.exe
3# main() in application.exe
```

این خروجی صرفاً یک نمونه مفهومی است و قالب واقعی خروجی به پیاده‌سازی Standard Library و امکانات Platform وابسته است.

بنابراین:

- Call Stack به ساختار و وضعیت فراخوانی توابع در زمان اجرا اشاره دارد.
- Stack Trace تصویری از آن وضعیت برای اهدافی مانند Debugging و Diagnostics است.

کتابخانه `std::stacktrace` امکان تهیه چنین تصویری را در اختیار برنامه‌نویس قرار می‌دهد.

## **معرفی کتابخانه std::stacktrace**

برای استفاده از این قابلیت باید Header زیر را وارد کنیم:

```
#include <stacktrace>
```

این Header از استاندارد ++C23 در دسترس قرار گرفته است.

مهم‌ترین اجزای این کتابخانه عبارت‌اند از:

| نام                     | کاربرد                                   |
| ----------------------- | ---------------------------------------- |
| `std::stacktrace_entry` | نمایش یک Entry از Stack Trace            |
| `std::basic_stacktrace` | نگهداری مجموعه‌ای از Stack Trace Entryها |
| `std::stacktrace`       | نوع آماده با Allocator پیش‌فرض           |
| `std::pmr::stacktrace`  | نوع آماده با PMR Allocator               |
| `std::to_string`        | تبدیل Stack Trace به `std::string`       |
| `std::operator<<`       | ارسال Stack Trace به Output Stream       |

در ادامه هرکدام را بررسی می‌کنیم.

## **معرفی std::stacktrace_entry**

کلاس `std::stacktrace_entry` نماینده یک Evaluation در Stack Trace است.

به زبان ساده، هر Entry بخشی از اطلاعات مربوط به یک نقطه از زنجیره اجرای برنامه را نگهداری می‌کند.

برای مثال، فرض کنید Stack Trace شامل اطلاعات زیر باشد:

```
0# functionC()
1# functionB()
2# functionA()
3# main()
```

هرکدام از این موارد می‌توانند با یک شیء از نوع `std::stacktrace_entry` نمایش داده شوند.

این کلاس در Header زیر تعریف شده است:

```
#include <stacktrace>
```

### **بررسی متدهای مهم stacktrace_entry**

این کلاس چند متد برای بررسی اطلاعات مربوط به هر Entry ارائه می‌کند.

#### **بررسی description**

متد `description` توضیحی درباره Entry موردنظر برمی‌گرداند.

```
#include <iostream>
#include <stacktrace>

void printEntry(const std::stacktrace_entry& entry)
{
    std::cout << entry.description() << '\n';
}
```

مقدار بازگشتی این متد از نوع `std::string` است.

توجه داشته باشید که محتوای دقیق Description به پیاده‌سازی وابسته است و نباید انتظار داشته باشید که تمام Compilerها خروجی کاملاً یکسانی تولید کنند.

#### **بررسی source_file**

متد `source_file` نام فایل منبعی را که Evaluation موردنظر به آن مربوط است، برمی‌گرداند.

```
void printSourceFile(const std::stacktrace_entry& entry)
{
    std::cout << entry.source_file() << '\n';
}
```

مقدار بازگشتی این متد از نوع `std::string` است.

اگر اطلاعات فایل منبع در دسترس نباشد، ممکن است رشته خالی برگردانده شود.

#### **بررسی source_line**

متد `source_line` شماره خط مرتبط با Evaluation موردنظر را برمی‌گرداند.

```
void printSourceLine(const std::stacktrace_entry& entry)
{
    std::cout << entry.source_line() << '\n';
}
```

نوع مقدار بازگشتی `std::uint_least32_t` است.

در صورت در دسترس نبودن اطلاعات شماره خط، مقدار صفر می‌تواند برگردانده شود.

بنابراین نباید فرض کنیم که برای تمام Entryها حتماً شماره خط معتبر وجود دارد.

#### **بررسی operator bool**

کلاس `std::stacktrace_entry` یک Conversion Operator صریح به `bool` دارد.

این Operator مشخص می‌کند که Entry موردنظر خالی است یا خیر.

```
void inspectEntry(const std::stacktrace_entry& entry)
{
    if (entry)
    {
        std::cout << entry.description() << '\n';
    }
    else
    {
        std::cout << "Empty stacktrace entry\n";
    }
}
```

در واقع:

- مقدار `true` نشان‌دهنده یک Entry غیرخالی است.
- مقدار `false` نشان‌دهنده یک Entry خالی است.

سازنده پیش‌فرض `std::stacktrace_entry` یک Entry خالی ایجاد می‌کند.

```
std::stacktrace_entry entry;

if (!entry)
{
    std::cout << "Entry is empty\n";
}
```

#### **بررسی native_handle**

این کلاس متدی به نام `native_handle` نیز دارد.

```
auto handle = entry.native_handle();
```

این متد Handle بومی مربوط به Entry را برمی‌گرداند.

نوع بازگشتی آن با نام `native_handle_type` مشخص می‌شود و نوع دقیق آن توسط پیاده‌سازی تعیین می‌شود.

بنابراین نمی‌توان فرض کرد که این Handle در تمام Platformها یک نوع مشخص و یکسان دارد.

این قابلیت بیشتر برای تعامل با امکانات اختصاصی سیستم‌عامل یا کتابخانه‌های سطح پایین کاربرد دارد.

در کدهای قابل‌حمل (Portable Code) بهتر است تا حد امکان از APIهای استاندارد مانند `description`، `source_file` و `source_line` استفاده شود.

### **مقایسه Entryها**

کلاس `std::stacktrace_entry` از مقایسه با `operator==` و `operator<=>` پشتیبانی می‌کند.

همچنین برای آن `std::hash` تخصصی‌سازی شده است.

بنابراین می‌توان Entryها را در ساختارهایی مانند `std::unordered_set` نیز استفاده کرد.

البته مقایسه دو Entry به معنای مقایسه نام دو تابع نیست؛ این عملیات بر اساس هویت و اطلاعات داخلی Entryها انجام می‌شود.

## **معرفی std::basic_stacktrace**

کلاس `std::basic_stacktrace` هسته اصلی کتابخانه Stack Trace است.

این کلاس یک Template است که مجموعه‌ای از `std::stacktrace_entry`ها را نگهداری می‌کند.

```
template<class Allocator>
class basic_stacktrace;
```

پارامتر Template آن یک Allocator است که باید برای نوع `std::stacktrace_entry` معتبر باشد.

به عبارت دیگر، این کلاس امکان کنترل نحوه تخصیص حافظه موردنیاز برای نگهداری Entryها را فراهم می‌کند.

### **معرفی std::stacktrace**

در بیشتر برنامه‌ها نیازی به تعریف مستقیم `std::basic_stacktrace` نداریم.

استاندارد یک Type Alias به نام `std::stacktrace` ارائه کرده است:

```
using stacktrace =
    std::basic_stacktrace<
        std::allocator<std::stacktrace_entry>
    >;
```

بنابراین نوع `std::stacktrace` در واقع همان `std::basic_stacktrace` با Allocator پیش‌فرض است.

در مثال‌های معمول بهتر است مستقیماً از `std::stacktrace` استفاده کنیم.

### **معرفی std::pmr::stacktrace**

اگر بخواهیم از امکانات Polymorphic Memory Resource استفاده کنیم، نوع دیگری نیز در اختیار داریم:

```
std::pmr::stacktrace
```

این نوع از `std::pmr::polymorphic_allocator` برای تخصیص حافظه Entryها استفاده می‌کند.

برای استفاده از آن می‌توان Header زیر را نیز وارد کرد:

```
#include <memory_resource>
```

این قابلیت زمانی اهمیت پیدا می‌کند که بخواهیم مدیریت حافظه Stack Trace را با یک Memory Resource مشخص هماهنگ کنیم.

برای مثال، می‌توان از یک Memory Resource اختصاصی برای کنترل تخصیص حافظه در بخش‌های حساس برنامه استفاده کرد.

## **نحوه دریافت Stack Trace با current**

مهم‌ترین متد در کتابخانه `std::stacktrace`، متد استاتیک `current` است.

این متد Stack Trace مربوط به Thread فعلی را در لحظه فراخوانی دریافت می‌کند.

```
#include <iostream>
#include <stacktrace>

void functionC()
{
    auto trace = std::stacktrace::current();

    std::cout << trace << '\n';
}

void functionB()
{
    functionC();
}

void functionA()
{
    functionB();
}

int main()
{
    functionA();
}
```

در این مثال، هنگام اجرای `current` در تابع `functionC`، زنجیره فراخوانی فعلی ثبت می‌شود.

خروجی احتمالی می‌تواند به شکل زیر باشد:

```
0# functionC() in application.exe
1# functionB() in application.exe
2# functionA() in application.exe
3# main() in application.exe
```

این خروجی صرفاً نمونه‌ای از شکل احتمالی Stack Trace است.

ممکن است اطلاعاتی مانند نام تابع یا شماره خط در خروجی وجود نداشته باشند.

### **نکته مهم درباره current**

متد `current` یک Snapshot از وضعیت فعلی اجرای برنامه تهیه می‌کند.

این Snapshot به‌صورت خودکار با ادامه اجرای برنامه تغییر نمی‌کند.

برای مثال:

```
#include <iostream>
#include <stacktrace>

void functionA()
{
    auto trace = std::stacktrace::current();

    std::cout << trace << '\n';
}

int main()
{
    functionA();
}
```

در اینجا Stack Trace هنگام اجرای `current` ثبت می‌شود.

اگر بعداً توابع دیگری اجرا شوند، شیء `trace` همچنان همان Snapshot قبلی را نگهداری می‌کند.

بنابراین اگر بخواهیم وضعیت جدید Call Stack را بررسی کنیم، باید دوباره `current` را فراخوانی کنیم.

## **بررسی Overloadهای متد current**

متد `current` سه Overload اصلی دارد.

### **دریافت Stack Trace کامل**

اولین Overload بدون هیچ پارامتری قابل استفاده است:

```
auto trace = std::stacktrace::current();
```

این Overload تلاش می‌کند تمام Entryهای Stack Trace فعلی را دریافت کند.

البته منظور از کامل، تمام Entryهایی است که پیاده‌سازی قادر به ارائه آن‌ها در آن لحظه است.

### **حذف تعدادی از Entryهای ابتدایی با skip**

گاهی اوقات نمی‌خواهیم اطلاعات مربوط به تابعی که `current` را فراخوانی کرده است، در خروجی وجود داشته باشد.

برای چنین شرایطی می‌توان از پارامتر `skip` استفاده کرد.

```
auto trace = std::stacktrace::current(1);
```

پارامتر `skip` تعداد Entryهایی را مشخص می‌کند که باید از ابتدای Stack Trace نادیده گرفته شوند.

برای درک بهتر، فرض کنید Stack Trace اولیه به شکل زیر باشد:

```
0# functionC()
1# functionB()
2# functionA()
3# main()
```

اگر مقدار `skip` برابر یک باشد، اولین Entry حذف می‌شود:

```
0# functionB()
1# functionA()
2# main()
```

این قابلیت برای زمانی مفید است که بخواهیم Stack Trace را از دید یک تابع بالاتر بررسی کنیم و جزئیات مربوط به Wrapper یا Logging Function را نمایش ندهیم.

### **محدود کردن عمق Stack Trace با max_depth**

Overload سوم علاوه بر `skip`، پارامتر دیگری به نام `max_depth` دریافت می‌کند.

```
auto trace = std::stacktrace::current(1, 2);
```

در این مثال:

- مقدار `skip` برابر یک است.
- مقدار `max_depth` برابر دو است.

بنابراین ابتدا یک Entry نادیده گرفته می‌شود و سپس حداکثر دو Entry دریافت می‌شود.

برای مثال:

```
Original Stack Trace:

0# functionC()
1# functionB()
2# functionA()
3# main()
```

نتیجه:

```
0# functionB()
1# functionA()
```

این قابلیت برای محدود کردن حجم اطلاعات ذخیره‌شده یا ارسال‌شده به سیستم Logging مفید است.

### **نکته مهم درباره skip و max_depth**

پارامتر `skip` و `max_depth` تعداد Entryها را کنترل می‌کنند، نه تعداد خطوط کد یا تعداد توابعی که برنامه‌نویس در کد خود نوشته است.

همچنین ممکن است به دلیل Inline شدن توابع یا سایر بهینه‌سازی‌های Compiler، Stack Trace دقیقاً مطابق ساختار ظاهری کد منبع نباشد.

در نسخه C++23 باید مراقب Overflow هنگام جمع شدن `skip` و `max_depth` نیز باشیم؛ در صورت Overflow رفتار برنامه Undefined Behavior خواهد بود.

## **بررسی متدهای دسترسی به Entryها**

از آنجا که `std::basic_stacktrace` مجموعه‌ای از Entryها را نگهداری می‌کند، می‌توان با استفاده از Iteratorها یا Index به عناصر آن دسترسی داشت.

### **استفاده از begin و end**

این دو متد امکان پیمایش Entryها را فراهم می‌کنند.

```
auto trace = std::stacktrace::current();

for (auto it = trace.begin(); it != trace.end(); ++it)
{
    std::cout << it->description() << '\n';
}
```

### **استفاده از Range-based for loop**

روش ساده‌تر استفاده از Range-based for loop است:

```
auto trace = std::stacktrace::current();

for (const auto& entry : trace)
{
    std::cout << entry.description() << '\n';
}
```

از آنجا که `std::basic_stacktrace` یک مجموعه فقط‌خواندنی از Entryها ارائه می‌کند، Iteratorهای آن نیز امکان تغییر عناصر را نمی‌دهند.

### **استفاده از rbegin و rend**

برای پیمایش معکوس می‌توان از Reverse Iteratorها استفاده کرد:

```
auto trace = std::stacktrace::current();

for (auto it = trace.rbegin(); it != trace.rend(); ++it)
{
    std::cout << it->description() << '\n';
}
```

این روش ترتیب پیمایش Entryها را معکوس می‌کند.

### **استفاده از operator[]**

برای دسترسی به یک Entry مشخص می‌توان از Index استفاده کرد:

```
auto trace = std::stacktrace::current();

if (!trace.empty())
{
    std::cout << trace[0].description() << '\n';
}
```

توجه داشته باشید که `operator[]` بررسی محدوده انجام نمی‌دهد.

بنابراین باید مطمئن باشیم Index موردنظر معتبر است.

### **استفاده از at**

اگر بخواهیم دسترسی همراه با بررسی محدوده داشته باشیم، می‌توانیم از `at` استفاده کنیم:

```
auto trace = std::stacktrace::current();

if (!trace.empty())
{
    std::cout << trace.at(0).description() << '\n';
}
```

در صورت نامعتبر بودن Index، متد `at` یک Exception از نوع `std::out_of_range` پرتاب می‌کند.

## **بررسی متدهای مدیریت اندازه**

کلاس `std::basic_stacktrace` متدهای معمول برای بررسی وضعیت مجموعه را نیز ارائه می‌کند.

```
auto trace = std::stacktrace::current();

std::cout << "Empty: " << trace.empty() << '\n';
std::cout << "Size: " << trace.size() << '\n';
std::cout << "Max Size: " << trace.max_size() << '\n';
```

کاربرد این متدها:

| متد        | کاربرد                                                                           |
| ---------- | -------------------------------------------------------------------------------- |
| `empty`    | بررسی خالی بودن Stack Trace                                                      |
| `size`     | تعداد Entryهای موجود                                                             |
| `max_size` | حداکثر تعداد Entryهای قابل نگهداری با توجه به محدودیت‌های پیاده‌سازی و Allocator |

این متدها برای بررسی نتیجه دریافت Stack Trace و جلوگیری از دسترسی نامعتبر به Entryها مفید هستند.

## **تبدیل Stack Trace به std::string**

یکی از امکانات کاربردی کتابخانه، تابع `std::to_string` است.

این تابع یک Stack Trace را به یک رشته از نوع `std::string` تبدیل می‌کند.

```
#include <iostream>
#include <stacktrace>
#include <string>

int main()
{
    auto trace = std::stacktrace::current();

    std::string result = std::to_string(trace);

    std::cout << result << '\n';
}
```

این روش زمانی مفید است که بخواهیم Stack Trace را در یک فایل Log ذخیره کنیم یا به یک سیستم Logging ارسال کنیم.

نکته مهم این است که قالب رشته خروجی توسط استاندارد به شکل کاملاً ثابتی تعریف نشده است.

بنابراین نباید خروجی `std::to_string` را به‌عنوان یک Format ثابت و قابل‌تجزیه در تمام Platformها در نظر بگیریم.

همچنین این تابع ممکن است Exceptionهای وابسته به پیاده‌سازی پرتاب کند.

## **استفاده از operator**

\#include \<stacktrace>

int main()\
{\
auto trace = std::stacktrace::current();

std::cout << trace << '\n';\
}

````

این روش ساده‌ترین راه برای نمایش Stack Trace در Console است.

همچنین می‌توان مستقیماً یک Entry را به Stream ارسال کرد:

```cpp
#include <iostream>
#include <stacktrace>

int main()
{
    auto trace = std::stacktrace::current();

    for (const auto& entry : trace)
    {
        std::cout << entry << '\n';
    }
}
````

این روش زمانی مفید است که بخواهیم اطلاعات هر Entry را جداگانه پردازش یا نمایش دهیم.

## **استفاده از std::format**

از آنجا که ++C20 کتابخانه `std::format` را معرفی کرده است، قابلیت Formatting در استاندارد ++C23 برای Stack Trace نیز در نظر گرفته شده است.

کلاس `std::basic_stacktrace` و `std::stacktrace_entry` دارای `std::formatter` هستند.

بنابراین می‌توان از `std::format` برای تبدیل Stack Trace به رشته استفاده کرد.

```
#include <format>
#include <iostream>
#include <stacktrace>

int main()
{
    auto trace = std::stacktrace::current();

    std::string result = std::format("Stack Trace:\n{}", trace);

    std::cout << result << '\n';
}
```

نکته مهم این است که برای Stack Trace، Format Specifier اختصاصی تعریف نشده است.

در واقع Formatting آن مطابق خروجی `std::to_string` انجام می‌شود.

همچنین برای استفاده از این قابلیت باید پشتیبانی Standard Library از Formatterهای مربوط به Stack Trace وجود داشته باشد.

## **بررسی std::hash برای Stack Trace**

کتابخانه `std::stacktrace` برای دو کلاس `std::stacktrace_entry` و `std::basic_stacktrace`، تخصصی‌سازی‌هایی برای `std::hash` ارائه می‌کند.

این موضوع امکان استفاده از آن‌ها را در ساختارهای Hash-based فراهم می‌کند.

برای مثال:

```
#include <iostream>
#include <stacktrace>
#include <unordered_set>

int main()
{
    std::unordered_set<std::stacktrace_entry> entries;

    auto trace = std::stacktrace::current();

    for (const auto& entry : trace)
    {
        entries.insert(entry);
    }

    std::cout << "Unique entries: " << entries.size() << '\n';
}
```

در این مثال، Entryهای موجود در Stack Trace داخل یک `std::unordered_set` ذخیره می‌شوند.

البته توجه داشته باشید که Hash یک Entry، یک شناسه پایدار برای تابع مربوطه نیست و نباید از آن برای شناسایی دائمی توابع در سیستم‌های مختلف استفاده کرد.

همچنین Hash یک Stack Trace به معنای Hash کردن نام توابع یا محتوای فایل‌های منبع نیست.

## **مدیریت حافظه با Allocator اختصاصی**

یکی از ویژگی‌های مهم `std::basic_stacktrace` این است که برخلاف یک API ساده و ثابت، امکان استفاده از Allocator اختصاصی را فراهم می‌کند.

این قابلیت به‌خصوص در نرم‌افزارهای بزرگ و سیستم‌هایی که مدیریت حافظه اهمیت زیادی دارد، کاربردی است.

برای مثال:

```
#include <iostream>
#include <memory_resource>
#include <stacktrace>

int main()
{
    std::pmr::monotonic_buffer_resource resource;

    std::pmr::stacktrace trace =
        std::pmr::stacktrace::current(
            std::pmr::polymorphic_allocator<std::stacktrace_entry>{
                &resource
            }
        );

    std::cout << trace << '\n';
}
```

در این مثال از `std::pmr::monotonic_buffer_resource` به‌عنوان Memory Resource استفاده شده است.

در نتیجه، حافظه موردنیاز برای نگهداری Entryهای Stack Trace از طریق این Resource مدیریت می‌شود.

### **کاربرد Allocator اختصاصی**

استفاده از Allocator اختصاصی می‌تواند در شرایط زیر مفید باشد:

- سیستم‌هایی که به کنترل دقیق تخصیص حافظه نیاز دارند.
- نرم‌افزارهای Real-time که مدیریت تخصیص حافظه در آن‌ها اهمیت دارد.
- سیستم‌های Embedded با محدودیت حافظه.
- سیستم‌هایی که از Memory Pool استفاده می‌کنند.
- بخش‌هایی از برنامه که می‌خواهند تخصیص حافظه را در یک محدوده مشخص مدیریت کنند.

نکته مهم این است که استفاده از Allocator اختصاصی به معنای حذف تمام هزینه‌های داخلی تهیه Stack Trace نیست.

بخش‌هایی از عملیات مربوط به استخراج اطلاعات Stack Trace ممکن است از امکانات اختصاصی سیستم‌عامل یا کتابخانه‌های Runtime استفاده کنند.

بنابراین Allocator اختصاصی فقط کنترل تخصیص حافظه مربوط به نگهداری Entryها را فراهم می‌کند.

## **کاربرد std::stacktrace در مدیریت Exception**

یکی از مهم‌ترین کاربردهای Stack Trace، بررسی خطاهایی است که در زمان اجرای برنامه رخ می‌دهند.

فرض کنید یک Exception در یکی از توابع داخلی برنامه ایجاد شده باشد.

در چنین شرایطی، ممکن است بخواهیم علاوه بر پیام خطا، مسیر اجرای برنامه را نیز ثبت کنیم.

برای این منظور می‌توان Stack Trace را هنگام وقوع خطا دریافت کرد.

### **ثبت Stack Trace هنگام وقوع خطا**

```
#include <iostream>
#include <stacktrace>
#include <stdexcept>

void functionC()
{
    auto trace = std::stacktrace::current();

    std::cout << "Stack Trace:\n";
    std::cout << trace << '\n';

    throw std::runtime_error("Something went wrong");
}

void functionB()
{
    functionC();
}

void functionA()
{
    functionB();
}

int main()
{
    try
    {
        functionA();
    }
    catch (const std::exception& e)
    {
        std::cerr << "Exception: " << e.what() << '\n';
    }
}
```

در این مثال، Stack Trace پیش از پرتاب Exception ثبت می‌شود.

این نکته اهمیت زیادی دارد.

اگر در بلوک `catch` متد `std::stacktrace::current` را فراخوانی کنیم، Stack Trace مربوط به وضعیت اجرای همان لحظه در Handler دریافت می‌شود، نه لزوماً Stack Trace مربوط به نقطه‌ای که Exception در آن پرتاب شده است.

در واقع هنگام رسیدن به Handler، ممکن است Stack Frameهای توابعی که در مسیر Unwinding قرار داشته‌اند، دیگر وجود نداشته باشند.

بنابراین اگر هدف ما ثبت مسیر دقیق وقوع خطاست، بهتر است Stack Trace را در نقطه مناسب و قبل از Unwinding ذخیره کنیم.

### **ذخیره Stack Trace در Exception اختصاصی**

یکی از روش‌های مناسب‌تر برای پروژه‌های بزرگ، نگهداری Stack Trace در یک Exception اختصاصی است.

```
#include <exception>
#include <stacktrace>
#include <stdexcept>
#include <string>

class traced_exception : public std::runtime_error
{
public:
    explicit traced_exception(const std::string& message)
        : std::runtime_error(message),
          trace_(std::stacktrace::current(1))
    {
    }

    const std::stacktrace& trace() const noexcept
    {
        return trace_;
    }

private:
    std::stacktrace trace_;
};

void process()
{
    throw traced_exception("Processing failed");
}

int main()
{
    try
    {
        process();
    }
    catch (const traced_exception& e)
    {
        std::cerr << e.what() << '\n';
        std::cerr << e.trace() << '\n';
    }
}
```

در این مثال، Stack Trace هنگام ساخت Exception ذخیره می‌شود.

به این ترتیب، حتی پس از Unwinding شدن Stack، اطلاعات مربوط به مسیر اجرای برنامه در اختیار Handler قرار دارد.

نکته مهم درباره `current(1)` این است که در این طراحی قصد داریم Frame مربوط به تابع سازنده Exception را از Stack Trace حذف کنیم.

مقدار مناسب `skip` به ساختار واقعی توابع و Wrapperهای پروژه وابسته است و بهتر است در محیط هدف آزمایش شود.

### **نکته درباره Nested Exception**

در ++C11 قابلیتی به نام `std::nested_exception` معرفی شده است که امکان نگهداری Exception داخلی در یک Exception دیگر را فراهم می‌کند.

این قابلیت با `std::stacktrace` متفاوت است.

`std::nested_exception` زنجیره Exceptionها را نگهداری می‌کند، درحالی‌که `std::stacktrace` مسیر فراخوانی توابع را نمایش می‌دهد.

در یک سیستم Error Handling حرفه‌ای می‌توان از هر دو استفاده کرد:

- برای حفظ زنجیره خطاها از Nested Exception استفاده کنیم.
- برای حفظ مسیر اجرای برنامه از Stack Trace استفاده کنیم.

این دو قابلیت مکمل یکدیگر هستند.

## **کاربرد Stack Trace در سیستم Logging**

یکی دیگر از کاربردهای مهم `std::stacktrace`، استفاده در سیستم Logging است.

در نرم‌افزارهای بزرگ، ثبت پیام خطا به‌تنهایی همیشه کافی نیست.

برای مثال، فرض کنید یک سرویس در محیط Production با خطایی مواجه می‌شود.

اگر فقط پیام زیر ثبت شده باشد:

```
Database connection failed
```

اطلاعات چندانی درباره مسیر اجرای برنامه نداریم.

اما اگر Stack Trace نیز همراه پیام خطا ذخیره شود، بررسی مشکل ساده‌تر خواهد شد.

یک تابع ساده برای ثبت خطا می‌تواند به شکل زیر باشد:

```
#include <iostream>
#include <stacktrace>
#include <string>

void logError(const std::string& message)
{
    auto trace = std::stacktrace::current(1);

    std::cerr << "[ERROR] " << message << '\n';
    std::cerr << trace << '\n';
}

void connectToDatabase()
{
    logError("Database connection failed");
}

int main()
{
    connectToDatabase();
}
```

در این مثال، از `skip` برای حذف Frame مربوط به خود تابع Logging استفاده شده است.

در پروژه‌های واقعی بهتر است Stack Trace همراه اطلاعات دیگری مانند موارد زیر ذخیره شود:

- Timestamp
- Thread ID
- نوع خطا
- پیام Exception
- شناسه درخواست (Request ID)
- اطلاعات مربوط به نسخه نرم‌افزار

این اطلاعات در کنار Stack Trace می‌توانند فرایند عیب‌یابی را بسیار ساده‌تر کنند.

## **کاربرد Stack Trace در برنامه‌های چندنخی**

یکی از نکات مهم در طراحی `std::stacktrace` این است که Stack Trace مربوط به Thread فعلی دریافت می‌شود.

به عبارت دیگر، فراخوانی `current` در یک Thread، وضعیت اجرای همان Thread را ثبت می‌کند.

برای مثال:

```
#include <iostream>
#include <stacktrace>
#include <thread>

void worker()
{
    auto trace = std::stacktrace::current();

    std::cout << trace << '\n';
}

int main()
{
    std::thread t(worker);

    t.join();
}
```

در این مثال، Stack Trace مربوط به Thread اجراکننده تابع `worker` دریافت می‌شود.

اگر چند Thread داشته باشیم، هرکدام Call Stack مستقل خود را دارند.

بنابراین برای بررسی وضعیت اجرای چند Thread باید از داخل هر Thread، Stack Trace همان Thread را دریافت کنیم.

نکته مهم این است که `std::stacktrace::current` یک API برای دریافت Stack Trace دلخواه از Thread دیگر نیست.

همچنین دریافت Stack Trace از Threadهای دیگر نیازمند امکانات اختصاصی سیستم‌عامل یا Debugger است.

## **تفاوت std::stacktrace با std::source_location**

یکی از قابلیت‌های مهمی که پیش از ++C23 در اختیار برنامه‌نویسان قرار گرفته بود، `std::source_location` در ++C20 است.

ممکن است در نگاه اول این دو قابلیت مشابه به نظر برسند، اما کاربرد آن‌ها متفاوت است.

### **معرفی std::source_location**

کلاس `std::source_location` اطلاعات مربوط به یک محل مشخص در کد منبع را نگهداری می‌کند.

این اطلاعات می‌تواند شامل موارد زیر باشد:

- نام فایل
- نام تابع
- شماره خط
- شماره ستون

برای مثال:

```
#include <iostream>
#include <source_location>

void logMessage(
    const std::source_location& location =
        std::source_location::current())
{
    std::cout << location.file_name() << '\n';
    std::cout << location.function_name() << '\n';
    std::cout << location.line() << '\n';
}

int main()
{
    logMessage();
}
```

در این مثال، به کمک Default Argument، اطلاعات محل فراخوانی تابع `logMessage` دریافت می‌شود.

### **تفاوت اصلی**

تفاوت بنیادی این دو قابلیت در نوع اطلاعاتی است که ارائه می‌کنند.

| ویژگی                          | `std::source_location` | `std::stacktrace`    |
| ------------------------------ | ---------------------- | -------------------- |
| معرفی در استاندارد             | ++C20                  | ++C23                |
| اطلاعات فایل                   | بله                    | در صورت دسترسی       |
| شماره خط                       | بله                    | در صورت دسترسی       |
| نام تابع                       | بله                    | وابسته به پیاده‌سازی |
| نمایش زنجیره توابع             | خیر                    | بله                  |
| ثبت Call Stack                 | خیر                    | بله                  |
| دریافت اطلاعات از محل فراخوانی | بله                    | از وضعیت اجرای فعلی  |
| امکان استفاده در Logging       | بله                    | بله                  |

### **چه زمانی از کدام استفاده کنیم؟**

اگر فقط بخواهیم بدانیم یک تابع از کدام فایل و خط فراخوانی شده است، `std::source_location` انتخاب مناسبی است.

اما اگر بخواهیم مسیر اجرای برنامه را تا یک نقطه مشخص بررسی کنیم، `std::stacktrace` ابزار مناسب‌تری است.

در بسیاری از سیستم‌های حرفه‌ای می‌توان از هر دو استفاده کرد.

برای مثال، `source_location` اطلاعات محل فراخوانی یک تابع Logging را ثبت کند و `stacktrace` نیز مسیر کامل اجرای برنامه را ارائه دهد.

## **محدودیت‌ها و نکات مهم در استفاده از Stack Trace**

با وجود کاربردهای فراوان، `std::stacktrace` محدودیت‌هایی دارد که در طراحی نرم‌افزارهای حرفه‌ای باید به آن‌ها توجه کرد.

### **وابستگی به Platform**

استاندارد ++C API مربوط به Stack Trace را تعریف کرده است، اما جزئیات استخراج اطلاعات به پیاده‌سازی وابسته هستند.

به همین دلیل، ممکن است دو Compiler مختلف خروجی متفاوتی برای یک برنامه تولید کنند.

برای مثال، نام توابع، اطلاعات فایل و قالب خروجی ممکن است متفاوت باشند.

### **وابستگی به Symbol Information**

برای نمایش نام توابع و اطلاعات دقیق مربوط به فایل منبع، ممکن است به Symbol Information نیاز داشته باشیم.

در بسیاری از سیستم‌ها این اطلاعات از طریق Debug Symbols در اختیار ابزارهای Runtime قرار می‌گیرند.

اگر برنامه بدون Symbol Information مناسب کامپایل شده باشد، ممکن است Stack Trace فقط آدرس‌های حافظه را نمایش دهد.

بنابراین برای دریافت اطلاعات بهتر، باید تنظیمات Debug Information مربوط به Compiler و Linker را بررسی کنیم.

### **تأثیر Optimization**

بهینه‌سازی‌های Compiler می‌توانند شکل Stack Trace را تغییر دهند.

برای مثال، در صورت Inline شدن یک تابع، ممکن است Frame مربوط به آن تابع به شکل مورد انتظار در Stack Trace دیده نشود.

همچنین Tail Call Optimization می‌تواند باعث حذف برخی Frameهای معمول از مسیر اجرای برنامه شود.

در نتیجه، نباید Stack Trace را همیشه بازنمایی دقیق ساختار ظاهری کد منبع در نظر بگیریم.

### **هزینه اجرایی**

تهیه Stack Trace می‌تواند عملیاتی نسبتاً پرهزینه باشد.

این عملیات ممکن است شامل موارد زیر باشد:

- پیمایش Stack
- استخراج آدرس‌های بازگشت
- Symbol Resolution
- دسترسی به اطلاعات Debug
- تخصیص حافظه برای Entryها

هزینه دقیق به Platform و پیاده‌سازی وابسته است.

بنابراین بهتر است از ثبت Stack Trace در مسیرهایی که به تعداد بسیار زیاد اجرا می‌شوند، بدون اندازه‌گیری Performance خودداری کنیم.

### **امکان دریافت Stack Trace خالی**

یکی از نکات مهم استاندارد این است که متد `current` دارای `noexcept` است.

در صورتی که تخصیص حافظه موردنیاز برای ایجاد Stack Trace موفق نباشد، یک Stack Trace خالی برگردانده می‌شود.

بنابراین نباید فرض کنیم که هر بار فراخوانی `current` حتماً یک Stack Trace غیرخالی تولید می‌کند.

برای مثال:

```
auto trace = std::stacktrace::current();

if (trace.empty())
{
    std::cerr << "Stack trace is unavailable\n";
}
else
{
    std::cerr << trace << '\n';
}
```

این بررسی در سیستم‌های Production اهمیت زیادی دارد.

### **استفاده در Signal Handler**

یکی از اشتباهات رایج این است که تصور کنیم می‌توانیم در هر شرایطی، حتی داخل Signal Handlerهای سیستم‌عامل، `std::stacktrace::current` را فراخوانی کنیم.

چنین فرضی صحیح نیست.

استاندارد تضمین نمی‌کند که عملیات مربوط به Stack Trace در محیط‌های Asynchronous Signal-safe باشد.

بنابراین نباید بدون بررسی تضمین‌های Platform، از این قابلیت در Signal Handlerهایی که محدودیت Async-Signal-Safety دارند استفاده کنیم.

### **استفاده در شرایط بحرانی حافظه**

اگر برنامه با کمبود شدید حافظه مواجه شده باشد، دریافت و تبدیل Stack Trace به رشته ممکن است با محدودیت‌هایی روبه‌رو شود.

به‌خصوص تابع `std::to_string` ممکن است Exception پرتاب کند.

همچنین نباید انتظار داشته باشیم که تمام عملیات Symbol Resolution در شرایط بحرانی بدون مشکل انجام شوند.

در سیستم‌های حساس، بهتر است برای گزارش خطاهای بحرانی، یک مسیر Logging مستقل و مقاوم در برابر کمبود منابع نیز طراحی شود.

### **استفاده در Terminate Handler**

در ++C می‌توان برای مدیریت شرایطی که برنامه به `std::terminate` می‌رسد، از Terminate Handler استفاده کرد.

در چنین شرایطی ممکن است بخواهیم Stack Trace را برای ثبت اطلاعات خطا دریافت کنیم.

اما باید توجه داشت که اجرای Terminate Handler به معنای تضمین در دسترس بودن تمام امکانات Runtime نیست.

برای مثال، اگر Terminate در نتیجه خرابی حافظه یا خطای شدید Runtime اتفاق افتاده باشد، فراخوانی امکاناتی مانند تخصیص حافظه یا Symbol Resolution ممکن است قابل‌اعتماد نباشد.

بنابراین استفاده از Stack Trace در Terminate Handler باید با توجه به محدودیت‌های Platform و شرایط وقوع خطا طراحی شود.

## **مقایسه std::stacktrace با Boost.Stacktrace**

پیش از معرفی `std::stacktrace` در ++C23، یکی از کتابخانه‌های شناخته‌شده برای دریافت Stack Trace در ++C، کتابخانه Boost.Stacktrace بود.

این کتابخانه همچنان برای پروژه‌هایی که به پشتیبانی از نسخه‌های قدیمی‌تر ++C یا امکانات اختصاصی‌تر نیاز دارند، می‌تواند کاربردی باشد.

مقایسه کلی:

| ویژگی                      | std::stacktrace               | Boost.Stacktrace             |
| -------------------------- | ----------------------------- | ---------------------------- |
| وابستگی                    | Standard Library              | کتابخانه Boost               |
| نسخه استاندارد             | ++C23                         | مستقل از نسخه استاندارد زبان |
| قابلیت حمل                 | وابسته به پشتیبانی پیاده‌سازی | وابسته به Backend            |
| کنترل جزئیات               | API استاندارد                 | امکانات و APIهای اختصاصی     |
| مدیریت Entryها             | `stacktrace_entry`            | `frame`                      |
| استفاده در پروژه‌های قدیمی | نیازمند پشتیبانی ++C23        | مناسب‌تر                     |

### **چه زمانی از std::stacktrace استفاده کنیم؟**

اگر پروژه از ++C23 پشتیبانی می‌کند و قابلیت‌های استاندارد برای نیازهای ما کافی هستند، استفاده از `std::stacktrace` انتخاب مناسبی است.

مزیت اصلی آن این است که برای استفاده از این قابلیت نیازی به افزودن وابستگی خارجی نداریم.

### **چه زمانی Boost.Stacktrace مناسب‌تر است؟**

اگر پروژه باید با Compilerها یا Standard Libraryهایی اجرا شود که از `std::stacktrace` پشتیبانی نمی‌کنند، Boost.Stacktrace می‌تواند انتخاب مناسبی باشد.

همچنین اگر به امکانات خاصی نیاز داشته باشیم که در API استاندارد وجود ندارند، بهتر است قابلیت‌های Boost را بررسی کنیم.

## **بررسی پشتیبانی Compilerها و Standard Libraryها**

یکی از نکات مهم در استفاده از `std::stacktrace` این است که پشتیبانی از یک استاندارد زبانی لزوماً به معنای پشتیبانی کامل از تمام قابلیت‌های Standard Library آن استاندارد نیست.

برای مثال، ممکن است یک Compiler قابلیت‌های زبانی ++C23 را پشتیبانی کند، اما کتابخانه استاندارد همراه آن هنوز تمام قابلیت‌های `<stacktrace>` را پیاده‌سازی نکرده باشد.

وضعیت پشتیبانی این قابلیت به Compiler و Standard Library مورد استفاده وابسته است.

در جدول پشتیبانی cppreference، وضعیت Stacktrace به‌صورت کلی به شکل زیر گزارش شده است:

| پیاده‌سازی      | وضعیت گزارش‌شده                                      |
| --------------- | ---------------------------------------------------- |
| GCC / libstdc++ | پشتیبانی جزئی از GCC 12 و پشتیبانی از GCC 14         |
| Clang / libc++  | پشتیبانی در نسخه‌های ذکرشده هنوز کامل گزارش نشده است |
| MSVC STL        | پشتیبانی از Visual Studio 2022 نسخه 19.34            |

این جدول وضعیت گزارش‌شده در صفحه Compiler Support است و نباید آن را تضمین پشتیبانی تمام نسخه‌های بعدی یا تمام ترکیب‌های Compiler و Standard Library دانست.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.cppreference.com\&sz=32)

cppreference.com+1



### **بررسی پشتیبانی در زمان کامپایل**

برای تشخیص پشتیبانی از Stack Trace می‌توان از Feature Test Macro زیر استفاده کرد:

```
#include <version>

#ifdef __cpp_lib_stacktrace
    // Stacktrace library is available
#endif
```

مقدار Feature Test Macro مربوط به این قابلیت برابر است با:

```
__cpp_lib_stacktrace == 202011L
```

البته برای استفاده از قابلیت باید Header مربوطه نیز در دسترس باشد.

یک نمونه کامل:

```
#include <iostream>
#include <version>

#ifdef __cpp_lib_stacktrace
    #include <stacktrace>
#endif

int main()
{
#ifdef __cpp_lib_stacktrace
    std::cout << std::stacktrace::current() << '\n';
#else
    std::cout << "Stacktrace is not supported\n";
#endif
}
```

توجه داشته باشید که Feature Test Macro فقط وضعیت پشتیبانی کتابخانه را مشخص می‌کند و به‌تنهایی تضمین نمی‌کند که Symbol Resolution در زمان اجرا تمام اطلاعات موردنیاز را ارائه دهد.

## **تنظیمات کامپایل و لینک**

برای استفاده از قابلیت‌های ++C23 باید Compiler را در حالت مناسب قرار دهیم.

برای مثال، در GCC می‌توان از گزینه زیر استفاده کرد:

```
g++ -std=c++23 main.cpp -o app
```

در بعضی محیط‌ها ممکن است علاوه بر تنظیم Standard Version، نیاز به تنظیمات اضافی برای Linker یا کتابخانه‌های Runtime وجود داشته باشد.

این موضوع به نسخه Compiler و سیستم‌عامل وابسته است.

### **تنظیمات Debug Information**

برای دریافت اطلاعات بهتر در زمان Debugging، معمولاً باید Debug Information را نیز فعال کنیم.

برای مثال:

```
g++ -std=c++23 -g main.cpp -o app
```

در این دستور:

- گزینه `-std=c++23` استاندارد مورد استفاده را مشخص می‌کند.
- گزینه `-g` اطلاعات Debug را تولید می‌کند.

برای بررسی رفتار برنامه در حالت Debug و Release بهتر است هر دو حالت را آزمایش کنیم.

همچنین باید توجه داشت که فعال کردن `-g` به‌تنهایی تضمین نمی‌کند که تمام نام توابع و اطلاعات فایل در Stack Trace نمایش داده شوند.

## **طراحی یک تابع Logging برای Stack Trace**

در یک پروژه حرفه‌ای بهتر است به‌جای پراکنده کردن کدهای مربوط به Stack Trace در قسمت‌های مختلف برنامه، یک تابع یا کلاس مشخص برای این کار طراحی کنیم.

برای مثال:

```
#include <iostream>
#include <stacktrace>
#include <string>

class StackTraceLogger
{
public:
    static void log(const std::string& message)
    {
        auto trace = std::stacktrace::current(1);

        std::cerr << "[ERROR] " << message << '\n';

        if (trace.empty())
        {
            std::cerr << "Stack trace unavailable\n";
            return;
        }

        std::cerr << trace << '\n';
    }
};

void processData()
{
    StackTraceLogger::log("Data processing failed");
}

int main()
{
    processData();
}
```

این طراحی چند مزیت دارد:

- منطق دریافت Stack Trace در یک نقطه متمرکز می‌شود.
- امکان تغییر Backend مربوط به Logging ساده‌تر خواهد بود.
- می‌توان محدودیت عمق Stack Trace را در یک نقطه مدیریت کرد.
- امکان اضافه کردن Timestamp و Thread ID فراهم می‌شود.
- می‌توان در آینده خروجی را به فایل یا سیستم Logging خارجی ارسال کرد.

البته در یک سیستم Logging واقعی بهتر است مسئولیت ثبت پیام، مدیریت خروجی، مدیریت Threadها و دریافت Stack Trace به‌صورت ماژولار طراحی شوند.

همچنین باید هزینه دریافت Stack Trace در مسیرهای پرتکرار اندازه‌گیری شود.

## **نکات طراحی در پروژه‌های حرفه‌ای**

استفاده صحیح از `std::stacktrace` فقط به شناخت APIهای آن محدود نمی‌شود.

در پروژه‌های بزرگ، چند نکته معماری نیز اهمیت زیادی دارند.

### **دریافت Stack Trace فقط در زمان نیاز**

تهیه Stack Trace ممکن است هزینه اجرایی قابل‌توجهی داشته باشد.

بنابراین بهتر است در مسیرهای عادی اجرای برنامه، بدون دلیل مشخص این عملیات را انجام ندهیم.

برای مثال، دریافت Stack Trace در زمان وقوع خطا، در مقایسه با دریافت آن در هر فراخوانی عادی یک تابع، معمولاً انتخاب منطقی‌تری است.

### **محدود کردن عمق Stack Trace**

در بسیاری از موارد نیازی به ذخیره تمام Entryها نداریم.

می‌توانیم با استفاده از `skip` و `max_depth` حجم اطلاعات را محدود کنیم.

این موضوع به‌خصوص هنگام ارسال اطلاعات خطا به سرورهای Logging اهمیت دارد.

### **عدم وابستگی به قالب خروجی**

خروجی `std::to_string` و `operator<<` را نباید یک Format ثابت و قابل‌اتکا برای تمام Platformها در نظر بگیریم.

اگر قصد داریم اطلاعات Stack Trace را به‌صورت ساختاریافته ذخیره کنیم، بهتر است Entryها را جداگانه پیمایش کنیم و اطلاعات موردنیاز را از متدهای مربوطه دریافت کنیم.

البته در این روش نیز باید آماده نبودن برخی اطلاعات مانند نام فایل یا شماره خط را در نظر بگیریم.

### **حفظ اطلاعات Stack Trace در زمان مناسب**

اگر قصد داریم مسیر اجرای برنامه در زمان وقوع Exception را ثبت کنیم، نباید دریافت Stack Trace را بدون توجه به Unwinding شدن Stack به زمان رسیدن به `catch` موکول کنیم.

بهتر است اطلاعات در نقطه مناسب ذخیره شوند و در صورت نیاز همراه Exception منتقل شوند.

### **توجه به اطلاعات حساس**

Stack Trace ممکن است اطلاعاتی درباره ساختار داخلی نرم‌افزار، نام فایل‌ها، مسیرهای نصب، نام ماژول‌ها یا جزئیات اجرای برنامه افشا کند.

بنابراین هنگام ارسال Stack Trace به سرویس‌های خارجی یا ثبت آن در Logهای قابل‌دسترسی، باید ملاحظات امنیتی و حریم خصوصی را در نظر بگیریم.

## **جمع‌بندی**

کتابخانه `std::stacktrace` یکی از قابلیت‌های کاربردی Standard Library در ++C23 است که امکان دریافت و بررسی زنجیره فراخوانی توابع را در زمان اجرای برنامه فراهم می‌کند.

پیش از معرفی این قابلیت، برنامه‌نویسان برای انجام این کار معمولاً به امکانات اختصاصی سیستم‌عامل، کتابخانه‌هایی مانند Boost.Stacktrace یا ابزارهای Debugging وابسته بودند.

اما با معرفی `<stacktrace>`، یک API استاندارد برای این منظور در اختیار برنامه‌نویسان قرار گرفته است.

مهم‌ترین اجزای این کتابخانه عبارت‌اند از:

- `std::stacktrace_entry` برای نمایش یک Entry از Stack Trace.
- `std::basic_stacktrace` برای نگهداری مجموعه‌ای از Entryها.
- `std::stacktrace` برای استفاده از Allocator پیش‌فرض.
- `std::pmr::stacktrace` برای استفاده از PMR Allocator.
- `std::stacktrace::current` برای دریافت Stack Trace فعلی.
- `std::to_string` برای تبدیل Stack Trace به رشته.
- `std::operator<<` برای نمایش اطلاعات در Output Stream.

از مهم‌ترین کاربردهای این قابلیت می‌توان به موارد زیر اشاره کرد:

- Debugging
- Error Handling
- Exception Diagnostics
- Logging
- بررسی خطاهای Runtime
- عیب‌یابی نرم‌افزارهای چندنخی

در نهایت باید به این نکته توجه داشته باشیم که `std::stacktrace` یک ابزار استاندارد برای Diagnostics است، اما اطلاعاتی که ارائه می‌کند به Platform، Compiler، Standard Library، Symbol Information و تنظیمات Build وابسته هستند.

بنابراین در طراحی نرم‌افزارهای حرفه‌ای بهتر است این قابلیت را به‌عنوان بخشی از زیرساخت Logging و Diagnostics در نظر بگیریم، نه ابزاری که در تمام شرایط و روی تمام سیستم‌ها خروجی کاملاً یکسان و تضمین‌شده تولید می‌کند.

## **منابع و مراجع**

- [cppreference - std::stacktrace](https://en.cppreference.com/w/cpp/utility/basic_stacktrace?utm_source=chatgpt.com)
- [cppreference - std::stacktrace_entry](https://en.cppreference.com/w/cpp/utility/stacktrace_entry?utm_source=chatgpt.com)
- [cppreference - Header `<stacktrace>`](https://en.cppreference.com/w/cpp/header/stacktrace?utm_source=chatgpt.com)
- [cppreference - Compiler Support](https://en.cppreference.com/w/cpp/compiler_support?utm_source=chatgpt.com)
- [Boost.Stacktrace Documentation](https://www.boost.org/doc/libs/release/doc/html/stacktrace.html?utm_source=chatgpt.com)

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>