<div align="center">

[🇺🇸 English](../../en/cpp26/exception-and-constexpr-improvements.md) | [🇮🇷 فارسی](./exception-and-constexpr-improvements.md)

</div>

---

# **بهبودهای Exception و constexpr در کتابخانه استاندارد ++C26**

## **مقدمه**

یکی از جهت‌گیری‌های مهم در ++C26 گسترش قابلیت‌های `constexpr` در زبان و کتابخانه استاندارد است. هدف این تغییرات آن است که عملیات بیشتری بتوانند در زمان کامپایل (Compile Time) اجرا شوند؛ بدون اینکه توسعه‌دهندگان مجبور باشند برای دستیابی به این قابلیت‌ها، پیاده‌سازی‌های اختصاصی یا محدودتری از امکانات کتابخانه استاندارد بنویسند.

در نسخه‌های قبلی ++C، استفاده از `constexpr` عمدتاً به محاسباتی محدود می‌شد که با محدودیت‌های ارزیابی زمان کامپایل سازگار بودند. برای مثال، وجود عملیات حافظه پویا، برخی ساختارهای داده استاندارد و مکانیزم‌های مدیریت خطا می‌توانست مانع ارزیابی یک عبارت در زمان کامپایل شود.

در ++C26 چندین پیشنهاد استانداردسازی (WG21 Proposals) این محدودیت‌ها را کاهش داده‌اند. مهم‌ترین حوزه‌های این تغییرات عبارت‌اند از:

- امکان استفاده از Exception در ارزیابی زمان کامپایل.
- گسترش قابلیت‌های `constexpr` برای انواع استاندارد Exception.
- فراهم شدن امکانات بهتر برای بررسی و تشخیص Exceptionها.
- استفاده از Exception به‌عنوان مکانیزم گزارش خطا در Reflection.
- گسترش `constexpr` به Atomic Operations و Atomic References.
- افزایش تعداد الگوریتم‌های مدیریت حافظه و Containerهای قابل استفاده در زمان کامپایل.
- گسترش قابلیت‌های `constexpr` برای Smart Pointerها و Shared Ownership.

نکته مهم این است که `constexpr` شدن یک تابع به این معنا نیست که آن تابع همیشه در زمان کامپایل اجرا می‌شود. بلکه به این معناست که در صورت فراهم بودن شرایط لازم، استفاده از آن در Constant Evaluation مجاز خواهد بود.

همچنین باید میان قابلیت‌های زبان (Core Language) و قابلیت‌های کتابخانه استاندارد (Standard Library) تفاوت قائل شد. برای مثال، امکان پرتاب Exception در Constant Evaluation به تغییرات زبان وابسته است، درحالی‌که `constexpr` شدن `std::vector` یا `std::atomic` به تغییرات کتابخانه استاندارد مربوط می‌شود.

## **مفهوم Constant Evaluation و نقش constexpr**

### **تفاوت اجرای زمان کامپایل و زمان اجرا**

برای درک تغییرات ++C26 ابتدا باید مفهوم Constant Evaluation را به‌درستی بشناسیم.

در ++C، عبارت‌هایی که در شرایط مشخصی باید در زمان کامپایل ارزیابی شوند، Constant Expression نام دارند. برای مثال، یک متغیر `constexpr` باید با مقداری مقداردهی اولیه شود که امکان ارزیابی آن در زمان کامپایل وجود داشته باشد.

```cpp
constexpr int square(int value) {
    return value * value;
}

constexpr int result = square(5);
```

در این مثال، کامپایلر می‌تواند مقدار `result` را در زمان کامپایل محاسبه کند.

اما در نسخه‌های قبلی ++C، حتی اگر یک تابع با `constexpr` تعریف شده بود، تمام امکانات زبان و کتابخانه استاندارد در دسترس آن نبودند.

برای مثال، در ++C20 قابلیت‌هایی مانند Dynamic Memory Allocation و استفاده از `std::vector` در Constant Evaluation فراهم شدند، اما مدیریت Exception همچنان محدودیت مهمی محسوب می‌شد.

### **تفاوت constexpr و consteval**

در این زمینه باید دو مفهوم مهم را از یکدیگر جدا کنیم:

- `constexpr`: تابع می‌تواند در زمان کامپایل یا زمان اجرا فراخوانی شود؛ البته اجرای زمان کامپایل به شرایط فراخوانی و معتبر بودن Constant Expression وابسته است.
- `consteval`: تابع باید در Immediate Invocation در زمان کامپایل ارزیابی شود. اگر این شرط برقرار نشود، برنامه معتبر نخواهد بود.

```cpp
constexpr int add(int a, int b) {
    return a + b;
}

consteval int multiply(int a, int b) {
    return a * b;
}

int main() {
    constexpr int a = add(10, 20);

    int x = 10;
    int b = add(x, 20); // Valid: Runtime evaluation

    constexpr int c = multiply(10, 20);

    // Invalid: Runtime value cannot be used here.
    // int d = multiply(x, 20);
}
```

اهمیت این تفاوت در Exception Handling بیشتر مشخص می‌شود؛ زیرا می‌توان تابعی نوشت که در زمان کامپایل اجرا می‌شود و در صورت بروز خطا، Exception پرتاب می‌کند.

## **قابلیت‌های جدید مدیریت Exception در ++C26**

### **محدودیت‌های مدیریت Exception پیش از ++C26**

پیش از ++C26، یکی از مشکلات مهم Constant Evaluation این بود که امکان استفاده از `throw` و `try/catch` در مسیر ارزیابی زمان کامپایل وجود نداشت.

برای مثال، فرض کنید تابعی داریم که عملیات تقسیم را انجام می‌دهد:

```cpp
constexpr int divide(int numerator, int denominator) {
    if (denominator == 0) {
        throw std::invalid_argument("Division by zero");
    }

    return numerator / denominator;
}
```

در زمان اجرا، این تابع رفتار کاملاً مشخصی دارد:

- اگر مخرج صفر نباشد، نتیجه تقسیم برگردانده می‌شود.
- اگر مخرج صفر باشد، یک Exception از نوع `std::invalid_argument` پرتاب می‌شود.

اما در نسخه‌های قبلی ++C، اگر این مسیر `throw` در Constant Evaluation اجرا می‌شد، ارزیابی عبارت با شکست مواجه می‌شد؛ حتی اگر قصد داشتیم Exception را در همان مسیر مدیریت کنیم.

در نتیجه، توسعه‌دهندگان مجبور بودند برای مدیریت خطا در زمان کامپایل از روش‌هایی مانند موارد زیر استفاده کنند:

- `std::optional`
- `std::expected`
- مقادیر Sentinel
- سازوکارهای اختصاصی گزارش خطا
- ایجاد خطاهای کامپایل غیرمستقیم با استفاده از `static_assert` و Template Instantiation

این روش‌ها همچنان کاربرد دارند، اما همیشه بهترین انتخاب نیستند؛ به‌خصوص زمانی که بخواهیم منطق یکسانی برای مدیریت خطا در زمان کامپایل و زمان اجرا داشته باشیم.

### **امکان استفاده از throw و try/catch در Constant Evaluation**

پیشنهاد **P3068R6 – Allowing exception throwing in constant-evaluation** یکی از تغییرات بنیادی ++C26 است.

این پیشنهاد امکان پرتاب و مدیریت Exception را در Constant Evaluation فراهم می‌کند.

اکنون می‌توانیم تابع قبلی را به شکل زیر استفاده کنیم:

```cpp
#include <stdexcept>
#include <optional>

constexpr int divide(int numerator, int denominator) {
    if (denominator == 0) {
        throw std::invalid_argument("Division by zero");
    }

    return numerator / denominator;
}

constexpr std::optional<int> checked_divide(
    int numerator,
    int denominator
) {
    try {
        return divide(numerator, denominator);
    }
    catch (const std::invalid_argument&) {
        return std::nullopt;
    }
}

constexpr auto result1 = checked_divide(20, 5);
constexpr auto result2 = checked_divide(20, 0);
```

در این مثال:

- مقدار `result1` شامل عدد `4` است.
- مقدار `result2` برابر `std::nullopt` خواهد بود.

نکته مهم این است که Exception در زمان کامپایل پرتاب و در همان Constant Evaluation مدیریت می‌شود.

در واقع، کامپایلر می‌تواند مسیر اجرای برنامه را دنبال کند، Exception را پرتاب کند، Handler مناسب را پیدا کند و سپس اجرای تابع را ادامه دهد.

### **تفاوت Exception مدیریت‌شده و Exception مدیریت‌نشده**

یکی از نکات مهم P3068R6 این است که صرفاً امکان پرتاب Exception به معنای مجاز شدن خروج Exception مدیریت‌نشده از Constant Evaluation نیست.

به مثال زیر توجه کنید:

```cpp
constexpr int divide(int numerator, int denominator) {
    if (denominator == 0) {
        throw std::invalid_argument("Division by zero");
    }

    return numerator / denominator;
}

constexpr int result = divide(10, 0);
```

این برنامه همچنان معتبر نیست.

علت این است که Exception پرتاب‌شده هیچ Handler مناسبی ندارد که آن را مدیریت کند.

بنابراین، کامپایلر باید خطای Constant Expression را گزارش کند.

اما اگر Exception در همان مسیر Constant Evaluation گرفته شود، ارزیابی می‌تواند با موفقیت ادامه پیدا کند.

```cpp
constexpr int safe_divide(int numerator, int denominator) {
    try {
        return divide(numerator, denominator);
    }
    catch (...) {
        return -1;
    }
}

constexpr int result = safe_divide(10, 0);
```

در اینجا مقدار `result` برابر `-1` خواهد بود.

این ویژگی برای طراحی APIهایی که باید هم در زمان کامپایل و هم در زمان اجرا قابل استفاده باشند، اهمیت زیادی دارد.

### **محدودیت مهم: Exception جایگزین تمام خطاهای Constant Evaluation نیست**

نباید تصور کنیم که با اضافه شدن Exception Handling، هر خطایی در زمان کامپایل قابل مدیریت خواهد بود.

پیشنهاد P3068R6 فقط امکان استفاده از Exceptionهای صریح را فراهم می‌کند.

برای مثال:

```cpp
constexpr int read_value(const int* ptr) {
    try {
        return *ptr;
    }
    catch (...) {
        return 0;
    }
}

constexpr int result = read_value(nullptr);
```

این برنامه همچنان معتبر نیست.

زیرا Dereferencing یک Null Pointer موجب Undefined Behavior می‌شود و این خطا از نوع Exception نیست.

در نتیجه، `catch (...)` نمی‌تواند تمام خطاهای ارزیابی زمان کامپایل را به یک Exception قابل مدیریت تبدیل کند.

این تفاوت از نظر طراحی بسیار مهم است:

- `throw`: یک Exception صریح ایجاد می‌کند که امکان مدیریت آن وجود دارد.
- Undefined Behavior: یک وضعیت نامعتبر در زبان ایجاد می‌کند که با Exception Handling قابل بازیابی نیست.
- Constant Evaluation Failure: ممکن است به دلایل دیگری مانند نقض محدودیت‌های زبان یا شکست یک عملیات غیرمجاز اتفاق بیفتد.

بنابراین، Exception Handling در زمان کامپایل نباید با یک سیستم عمومی برای بازیابی از تمام خطاهای کامپایل اشتباه گرفته شود.

## **قابلیت‌های constexpr برای انواع Exception استاندارد**

### **مشکل Exception Typeها در Constant Evaluation**

با فراهم شدن امکان پرتاب و مدیریت Exception در زمان کامپایل، یک مشکل دیگر مطرح می‌شود.

فرض کنید یک Container استاندارد مانند `std::vector` بتواند در زمان کامپایل استفاده شود و در صورت دسترسی نامعتبر به یک عنصر، `std::out_of_range` پرتاب کند.

اگر خود Exception Type با محدودیت‌های Constant Evaluation سازگار نباشد، استفاده از این مکانیزم مدیریت خطا با مشکل مواجه خواهد شد.

برای حل این مسئله، پیشنهاد **P3378R2 – constexpr exception types** ارائه شد.

هدف این پیشنهاد آن است که انواع Exception استانداردی که در قابلیت‌های `constexpr` استفاده می‌شوند، خودشان نیز با Constant Evaluation سازگار باشند.

### **انواع Exception تحت پوشش**

این تغییرات انواع مختلفی از Exceptionهای استاندارد را در بر می‌گیرند؛ از جمله:

| Exception Type              | کاربرد                                                |
| --------------------------- | ----------------------------------------------------- |
| `std::exception`            | Base Class برای بسیاری از Exceptionهای استاندارد      |
| `std::bad_alloc`            | شکست تخصیص حافظه                                      |
| `std::bad_array_new_length` | طول نامعتبر آرایه در تخصیص حافظه                      |
| `std::bad_cast`             | شکست Reference `dynamic_cast`                         |
| `std::bad_typeid`           | وضعیت نامعتبر مربوط به `typeid`                       |
| `std::bad_weak_ptr`         | تلاش برای ساخت Shared Pointer از Weak Pointer نامعتبر |
| `std::logic_error`          | خطاهای منطقی                                          |
| `std::invalid_argument`     | آرگومان نامعتبر                                       |
| `std::out_of_range`         | دسترسی خارج از محدوده                                 |
| `std::runtime_error`        | خطاهای زمان اجرا                                      |
| `std::length_error`         | تجاوز از محدودیت طول                                  |

همچنین انواع دیگری از Exceptionهای کتابخانه استاندارد که در قابلیت‌های `constexpr` استفاده می‌شوند، تحت این تغییرات قرار می‌گیرند.

### **بررسی std::bad_alloc و std::bad_cast**

برای درک بهتر، دو نوع Exception مهم را بررسی می‌کنیم.

**نوع std::bad_alloc**

این Exception زمانی رخ می‌دهد که عملیات تخصیص حافظه نتواند حافظه موردنیاز را تأمین کند.

```cpp
#include <new>

constexpr const char* get_error_message() {
    std::bad_alloc error;

    return error.what();
}
```

در ++C26، عملیات مرتبط با ساخت و استفاده از این Exception می‌توانند در Constant Evaluation مجاز باشند.

**نوع std::bad_cast**

این Exception معمولاً زمانی رخ می‌دهد که یک Reference `dynamic_cast` نتواند تبدیل موردنظر را انجام دهد.

```cpp
#include <typeinfo>

struct Base {
    virtual ~Base() = default;
};

struct Derived : Base {};

constexpr bool check_exception() {
    std::bad_cast error;

    return error.what() != nullptr;
}
```

این مثال صرفاً سازگاری عملیات مربوط به خود Exception Type را نشان می‌دهد؛ نباید از آن نتیجه گرفت که تمام عملیات RTTI یا تمام کاربردهای `dynamic_cast` در زمان کامپایل مجاز شده‌اند.

### **قابلیت constexpr در متد what**

یکی از تغییرات مهم، سازگار شدن متد `what` با Constant Evaluation است.

```cpp
#include <stdexcept>

constexpr bool check_error_message() {
    std::invalid_argument error("Invalid argument");

    return error.what() != nullptr;
}

static_assert(check_error_message());
```

البته محتوای رشته بازگردانده‌شده توسط `what` برای بسیاری از Exception Typeها Implementation-defined است.

بنابراین، نباید به متن دقیق پیام خطا در پیاده‌سازی‌های مختلف وابسته شویم.

همچنین باید توجه داشت که این قابلیت به معنای امکان استفاده نامحدود از تمام Exceptionهای سفارشی در زمان کامپایل نیست. نوع سفارشی باید الزامات مربوط به Constant Evaluation را رعایت کند.

## **بررسی Exception با std::exception_ptr_cast**

### **مشکل بررسی نوع Exception در std::exception_ptr**

یکی از امکانات قدیمی کتابخانه استاندارد، `std::exception_ptr` است که از ++C11 در دسترس قرار دارد.

این نوع برای نگهداری و انتقال Exception بین بخش‌های مختلف برنامه استفاده می‌شود.

برای مثال، در برنامه‌های Asynchronous ممکن است یک Task در Thread دیگری با خطا مواجه شود و Exception آن باید به بخش دیگری از برنامه منتقل شود.

```cpp
#include <exception>
#include <stdexcept>

std::exception_ptr error;

void perform_operation() {
    try {
        throw std::runtime_error("Operation failed");
    }
    catch (...) {
        error = std::current_exception();
    }
}
```

در این مثال، `std::exception_ptr` به Exception پرتاب‌شده اشاره می‌کند.

اما یک مشکل وجود دارد: `std::exception_ptr` یک نوع Opaque است و مستقیماً نمی‌توان نوع Exception ذخیره‌شده در آن را بررسی کرد.

پیش از ++C26، برای تشخیص نوع Exception باید آن را مجدداً پرتاب و با `catch` دریافت می‌کردیم:

```cpp
#include <exception>
#include <stdexcept>
#include <system_error>

bool should_retry(const std::exception_ptr& error) {
    try {
        std::rethrow_exception(error);
    }
    catch (const std::system_error& e) {
        return e.code() == std::errc::device_or_resource_busy;
    }
    catch (...) {
        return false;
    }
}
```

این روش کاملاً معتبر است، اما برای بررسی مکرر Exceptionهای ذخیره‌شده می‌تواند سربار و پیچیدگی غیرضروری ایجاد کند.

### **معرفی std::exception_ptr_cast**

پیشنهاد **P2927R3 – Inspecting exception_ptr** قابلیت جدیدی برای بررسی مستقیم نوع Exception ذخیره‌شده در `std::exception_ptr` معرفی می‌کند.

این قابلیت به ما اجازه می‌دهد بدون استفاده از `rethrow_exception` و `try/catch`، بررسی کنیم که آیا Exception ذخیره‌شده با نوع موردنظر مطابقت دارد یا خیر.

در ++C26 امضای تابع به شکل زیر است:

```cpp
#include <exception>
#include <optional>

template<class E>
constexpr std::optional<const E&>
exception_ptr_cast(const std::exception_ptr& ptr) noexcept;
```

نکته مهم این است که خروجی تابع `std::optional<const E&>` است، نه Pointer خام.

رفتار تابع به این شکل است:

- اگر Exception ذخیره‌شده با نوع موردنظر مطابقت داشته باشد، یک `optional` حاوی Reference به Exception برگردانده می‌شود.
- اگر نوع Exception مطابقت نداشته باشد، `std::nullopt` برگردانده می‌شود.
- اگر `std::exception_ptr` خالی باشد، نتیجه `std::nullopt` خواهد بود.

### **مثال استفاده از std::exception_ptr_cast**

```cpp
#include <exception>
#include <iostream>
#include <stdexcept>
#include <string>

int main() {
    std::exception_ptr error;

    try {
        throw std::runtime_error("Connection failed");
    }
    catch (...) {
        error = std::current_exception();
    }

    if (auto result =
            std::exception_ptr_cast<std::runtime_error>(error)) {
        std::cout << result->what() << '\n';
    }
    else {
        std::cout << "Unexpected exception type\n";
    }
}
```

در این مثال، تابع مستقیماً نوع Exception ذخیره‌شده را بررسی می‌کند.

اگر Exception از نوع `std::runtime_error` باشد، Reference مربوط به آن در `optional` قرار می‌گیرد.

### **بررسی کلاس‌های پایه و ارث‌بری**

یکی از قابلیت‌های مهم `std::exception_ptr_cast` پشتیبانی از قواعد Matching مربوط به Exception Handlerها است.

بنابراین، اگر یک Exception از کلاس مشتق‌شده پرتاب شده باشد، می‌توان آن را با نوع کلاس پایه نیز بررسی کرد.

```cpp
#include <exception>
#include <stdexcept>
#include <iostream>

struct CustomError : std::runtime_error {
    using std::runtime_error::runtime_error;
};

int main() {
    std::exception_ptr error =
        std::make_exception_ptr(
            CustomError("Custom failure")
        );

    if (auto result =
            std::exception_ptr_cast<CustomError>(error)) {
        std::cout << "CustomError detected\n";
    }

    if (auto result =
            std::exception_ptr_cast<std::runtime_error>(error)) {
        std::cout << result->what() << '\n';
    }
}
```

در این مثال، هر دو بررسی موفق خواهند بود.

علت این است که `CustomError` از `std::runtime_error` ارث‌بری می‌کند.

### **محدودیت‌های مهم exception_ptr_cast**

این تابع چند محدودیت مهم دارد:

- پارامتر Template باید یک Object Type معتبر برای این عملیات باشد.
- نوع‌های Pointer و Pointer-to-member برای `E` مجاز نیستند.
- تابع یک Reference ثابت به Exception برمی‌گرداند؛ بنابراین برای تغییر مستقیم Exception طراحی نشده است.
- طول عمر Reference بازگردانده‌شده به طول عمر Exception ذخیره‌شده در `exception_ptr` وابسته است.
- این تابع Exception جدیدی پرتاب نمی‌کند و صرفاً نوع Exception موجود را بررسی می‌کند.

نکته دیگری که باید در نظر گرفت این است که P2927R3 در ابتدا قابلیت بررسی Exception را معرفی کرد، اما قابلیت استفاده از آن در Constant Evaluation به تغییر تکمیلی نیاز داشت.

پیشنهاد **P3748R0 – Inspecting exception_ptr should be constexpr** این موضوع را با اضافه کردن `constexpr` به این قابلیت تکمیل کرد.

در نتیجه، `std::exception_ptr_cast` در نسخه نهایی قابلیت‌های ++C26 برای Constant Evaluation نیز قابل استفاده است.

## **محدودیت‌های constexpr در Exception Handling**

### **محدودیت طول عمر Exception Object**

یکی از مهم‌ترین محدودیت‌های P3068R6 مربوط به طول عمر Exception Object است.

در Constant Evaluation، Exception Object باید پیش از خروج از محدوده ارزیابی مربوطه از بین برود.

به بیان ساده، نمی‌توان Exception Object ایجادشده در زمان کامپایل را به شکلی نگهداری کرد که پس از پایان Constant Evaluation در زمان اجرا قابل دسترسی باشد.

این محدودیت شباهت زیادی به محدودیت Dynamic Memory Allocation در Constant Evaluation دارد.

در ++C20، تخصیص حافظه پویا در زمان کامپایل امکان‌پذیر شد، اما حافظه تخصیص‌یافته باید در پایان ارزیابی آزاد شود.

همین اصل در مورد Exception Object نیز برقرار است.

برای مثال:

```cpp
#include <exception>
#include <stdexcept>

consteval std::exception_ptr create_error() {
    try {
        throw std::runtime_error("Failure");
    }
    catch (...) {
        return std::current_exception();
    }
}

// Invalid: Exception state cannot escape constant evaluation.
constexpr auto error = create_error();
```

این مثال نشان می‌دهد که گرفتن Exception و تبدیل آن به `std::exception_ptr` به معنای امکان انتقال وضعیت آن به یک Constant Expression دائمی نیست.

بنابراین، مدیریت Exception باید در محدوده همان Constant Evaluation انجام شود.

### **تفاوت current_exception و make_exception_ptr**

در این بخش باید به تفاوت دو تابع توجه کنیم:

- `std::current_exception`: Exception فعلی در حال مدیریت را به شکل `std::exception_ptr` دریافت می‌کند.
- `std::make_exception_ptr`: یک Exception Object از روی آرگومان ورودی ایجاد می‌کند و یک `std::exception_ptr` مربوط به آن برمی‌گرداند.

در ++C26، `std::make_exception_ptr` قابلیت استفاده در Constant Evaluation را دارد.

اما وضعیت `std::current_exception` پیچیده‌تر است.

پیشنهاد P3842R2 با عنوان **A conservative fix for constexpr uncaught_exceptions() and current_exception()** تغییر مهمی در این زمینه ایجاد کرد.

در این پیشنهاد، به دلیل مشکلات سازگاری و اثرات ناخواسته تغییرات قبلی، `constexpr` از `std::current_exception` و `std::uncaught_exceptions` حذف شد.

بنابراین، نباید تصور کنیم که تمام توابع مرتبط با `exception_ptr` در ++C26 قابلیت Constant Evaluation دارند.

برای طراحی کد، بهتر است این تفاوت را در نظر بگیریم:

| قابلیت                                               | وضعیت در ++C26  |
| ---------------------------------------------------- | --------------- |
| پرتاب Exception با `throw`                           | پشتیبانی می‌شود |
| مدیریت Exception با `try/catch`                      | پشتیبانی می‌شود |
| `std::make_exception_ptr`                            | `constexpr`     |
| `std::exception_ptr_cast`                            | `constexpr`     |
| `std::current_exception`                             | غیر `constexpr` |
| `std::uncaught_exceptions`                           | غیر `constexpr` |
| نگهداری Exception Object خارج از Constant Evaluation | مجاز نیست       |

این تفکیک به‌خصوص هنگام طراحی کتابخانه‌های Generic و Compile-Time اهمیت دارد.

### **محدودیت‌های Compiler Evaluation**

حتی اگر تمام عملیات موردنظر از نظر استاندارد مجاز باشند، کامپایلر همچنان محدودیت‌هایی برای اجرای Constant Evaluation دارد.

برای مثال:

- حداکثر تعداد عملیات ارزیابی‌شده ممکن است محدود باشد.
- عمق بازگشت توابع ممکن است محدود باشد.
- میزان حافظه مورد استفاده در Constant Evaluation ممکن است محدود باشد.
- پیچیدگی الگوریتم می‌تواند باعث افزایش زمان کامپایل شود.

بنابراین، امکان استفاده از Exception در زمان کامپایل به این معنا نیست که می‌توان الگوریتم‌های بسیار سنگین را بدون توجه به منابع کامپایلر اجرا کرد.

در طراحی Compile-Time Algorithm باید Complexity، تعداد تخصیص‌های حافظه و میزان عملیات ارزیابی‌شده را نیز در نظر گرفت.

## **مدیریت خطا در Reflection**

### **چرا Reflection به Exception Handling نیاز دارد؟**

یکی از مهم‌ترین کاربردهای Exception در Constant Evaluation، مدیریت خطا در Reflection است.

قابلیت Static Reflection که برای ++C26 طراحی شده، امکان بررسی ساختار برنامه در زمان کامپایل را فراهم می‌کند.

برای مثال، می‌توانیم در زمان کامپایل:

- اعضای یک Class را استخراج کنیم.
- نام اعضا را بررسی کنیم.
- نوع داده اعضا را تشخیص دهیم.
- اطلاعات مربوط به Inheritance را استخراج کنیم.
- ساختار یک Type را بررسی کنیم.
- بر اساس اطلاعات استخراج‌شده، کد جدید تولید کنیم.

اما در این فرایند ممکن است یک Reflection Query با شکست مواجه شود.

برای مثال، فرض کنید قصد داریم نام عضوی را استخراج کنیم که وجود ندارد.

یا می‌خواهیم عملیاتی روی یک Reflection Object انجام دهیم که شرایط لازم برای آن برقرار نیست.

در چنین شرایطی، Reflection API باید بتواند خطا را به شکل مناسبی گزارش کند.

### **روش‌های مختلف مدیریت خطا در Reflection**

پیشنهاد **P3560R2 – Error Handling in Reflection** به بررسی روش‌های مختلف مدیریت خطا در Reflection می‌پردازد.

در این پیشنهاد چهار روش اصلی بررسی شده‌اند:

- بازگرداندن یک Reflection نامعتبر، مشابه رفتار `NaN` در محاسبات Floating Point.
- استفاده از `std::expected` برای بازگرداندن نتیجه یا خطا.
- شکست مستقیم Constant Evaluation.
- پرتاب Exception اختصاصی برای گزارش خطا.

هر روش مزایا و معایب خودش را دارد.

برای مثال، استفاده از `std::expected` باعث می‌شود توسعه‌دهنده پس از هر Query مجبور باشد نتیجه را بررسی کند.

از طرف دیگر، شکست مستقیم Constant Evaluation امکان بازیابی از خطا را فراهم نمی‌کند.

در نهایت، استفاده از Exception به‌عنوان مکانیزم گزارش خطا انتخاب مناسبی برای Reflection تشخیص داده شد.

علت این انتخاب آن است که Exception می‌تواند مستقل از نوع مقدار بازگشتی تابع مورد استفاده قرار گیرد.

برای مثال، یک Reflection Function ممکن است `std::meta::info` برگرداند، تابع دیگری ممکن است `std::vector` برگرداند و تابع دیگری یک `std::string_view` تولید کند.

با استفاده از Exception می‌توان تمام این توابع را بدون تغییر نوع خروجی، به یک مکانیزم مشترک گزارش خطا مجهز کرد.

### **معرفی std::meta::exception**

برای مدیریت خطاهای Reflection، نوع اختصاصی `std::meta::exception` معرفی شده است.

این نوع در Namespace مربوط به Reflection قرار دارد:

```cpp
namespace std::meta {

    class exception : public std::exception {
    public:
        consteval exception(
            std::u8string_view what,
            info from,
            std::source_location where =
                std::source_location::current()
        );

        consteval exception(
            std::string_view what,
            info from,
            std::source_location where =
                std::source_location::current()
        );

        constexpr const char* what() const noexcept override;

        consteval std::u8string_view u8what() const noexcept;

        consteval info from() const noexcept;

        consteval std::source_location where() const noexcept;
    };

}
```

این نوع اطلاعات مهمی درباره خطای رخ‌داده نگهداری می‌کند.

| Member     | کاربرد                                             |
| ---------- | -------------------------------------------------- |
| `what()`   | دریافت پیام خطا                                    |
| `u8what()` | دریافت پیام خطا با Encoding از نوع UTF-8           |
| `from()`   | دریافت Reflection Object مرتبط با خطا              |
| `where()`  | دریافت محل وقوع خطا از طریق `std::source_location` |

نکته مهم این است که Constructorهای این نوع `consteval` هستند.

بنابراین، ساخت این Exception در چارچوب Immediate Evaluation انجام می‌شود.

همچنین `std::meta::exception` یک نوع مخصوص خطاهای Reflection است و نباید آن را با Exceptionهای معمولی برنامه در زمان اجرا اشتباه گرفت.

### **نحوه گزارش خطای Reflection**

در Reflection API، توابعی که نمی‌توانند عملیات موردنظر را انجام دهند، می‌توانند `std::meta::exception` پرتاب کنند.

برای مثال، تصور کنید یک Query قصد دارد اطلاعاتی را از یک Reflection Object استخراج کند، اما آن Object شرایط لازم را ندارد.

در چنین شرایطی، Reflection API می‌تواند خطایی شامل موارد زیر گزارش کند:

- علت شکست Query
- Reflection Object مرتبط با خطا
- محل درخواست عملیات در سورس کد

این اطلاعات برای توسعه‌دهندگان کتابخانه‌های Metaprogramming بسیار مفید هستند.

زیرا به‌جای دریافت یک خطای طولانی و مبهم از کامپایلر، می‌توانند اطلاعات دقیق‌تری درباره دلیل شکست عملیات دریافت کنند.

### **قابلیت بازیابی از خطاهای Reflection**

یکی از مزایای مهم استفاده از Exception در Reflection این است که امکان بازیابی از برخی خطاها وجود دارد.

برای مثال، فرض کنید یک ابزار Metaprogramming قصد دارد اطلاعات چندین Type را استخراج کند.

اگر Query مربوط به یکی از Typeها شکست بخورد، ممکن است بخواهیم از آن خطا عبور کنیم و پردازش Typeهای بعدی را ادامه دهیم.

ساختار کلی چنین کاری به شکل زیر است:

```cpp
try {
    // Perform a reflection query.
    // Process the returned reflection information.
}
catch (const std::meta::exception& error) {
    // Handle the reflection error.
}
```

این مثال صرفاً ساختار مفهومی مدیریت خطای Reflection را نشان می‌دهد.

قابلیت بازیابی به نوع Query و شرایط آن وابسته است. تمام عملیات Reflection الزاماً قابل بازیابی نیستند.

برای مثال، پیشنهاد P3560R2 درباره برخی عملیات مانند `define_aggregate` ملاحظات خاصی دارد؛ زیرا ممکن است شکست عملیات پس از ایجاد بخشی از اثرات موردنظر اتفاق بیفتد و تضمینی برای Rollback کامل وجود نداشته باشد.

بنابراین، استفاده از Exception در Reflection به معنای تضمین Transactional Behavior برای تمام عملیات نیست.

## **گسترش constexpr در Atomic Operations**

### **محدودیت Atomic در Constant Evaluation**

یکی از تغییرات جالب ++C26 مربوط به `std::atomic` و `std::atomic_ref` است.

این قابلیت توسط پیشنهاد **P3309R3 – constexpr atomic and atomic_ref** مطرح شده است.

در نسخه‌های قبلی ++C، بسیاری از عملیات Atomic در Constant Evaluation قابل استفاده نبودند.

این محدودیت باعث می‌شد توسعه‌دهندگان برای نوشتن یک الگوریتم که هم در زمان اجرا و هم در زمان کامپایل قابل استفاده باشد، مجبور شوند دو پیاده‌سازی جداگانه ایجاد کنند.

برای مثال، یک الگوریتم ممکن بود در زمان اجرا از `std::atomic` استفاده کند، اما در نسخه Compile-Time به یک متغیر معمولی و الگوریتم متفاوت نیاز داشته باشد.

هدف P3309R3 کاهش این تفاوت است.

### **معرفی constexpr برای std::atomic**

در ++C26 بسیاری از عملیات `std::atomic` قابلیت `constexpr` دریافت کرده‌اند.

برای مثال:

```cpp
#include <atomic>

constexpr int calculate() {
    std::atomic<int> counter{10};

    counter.fetch_add(5);

    return counter.load();
}

static_assert(calculate() == 15);
```

در این مثال:

- یک Atomic Variable ایجاد می‌شود.
- با `fetch_add` مقدار آن افزایش پیدا می‌کند.
- با `load` مقدار نهایی خوانده می‌شود.
- کل عملیات در Constant Evaluation انجام می‌شود.

این قابلیت باعث می‌شود بتوانیم یک الگوریتم را بدون نیاز به پیاده‌سازی جداگانه برای Compile Time و Runtime طراحی کنیم.

### **قابلیت constexpr در std::atomic_ref**

نوع `std::atomic_ref` که از ++C20 معرفی شده است، امکان انجام عملیات Atomic روی یک Object موجود را فراهم می‌کند.

تفاوت اصلی آن با `std::atomic` این است که به‌جای نگهداری مستقل مقدار، عملیات Atomic را روی Object موردنظر انجام می‌دهد.

برای مثال:

```cpp
#include <atomic>

constexpr int calculate() {
    int value = 10;

    std::atomic_ref<int> atomic_value(value);

    atomic_value.fetch_add(5);

    return value;
}

static_assert(calculate() == 15);
```

در این مثال، `std::atomic_ref` به متغیر `value` متصل شده است.

سپس عملیات Atomic روی همان متغیر انجام می‌شود.

نکته مهم این است که محدودیت‌های عمومی `std::atomic_ref` همچنان برقرار هستند؛ از جمله شرایط مربوط به Lifetime و Alignment شیء موردنظر.

### **رفتار Atomic در Constant Evaluation**

یکی از نکات جالب P3309R3 این است که Constant Evaluation در یک محیط تک‌نخی (Single-threaded) انجام می‌شود.

بنابراین، Atomic Operations در زمان کامپایل همان معنای هم‌زمانی واقعی در Runtime را ندارند.

برای مثال، Memory Order در Constant Evaluation نیازی به ایجاد Synchronization بین Threadهای واقعی ندارد.

همچنین عملیات `wait` و `notify` در محیط Constant Evaluation رفتار متناسب با اجرای تک‌نخی دارند:

- عملیات `notify` می‌تواند بدون انجام کار هم‌زمانی واقعی اجرا شود.
- عملیات `wait` در صورتی که مقدار مورد انتظار تغییر نکند، ممکن است باعث شکست Constant Evaluation شود.

در واقع، انتظار نامحدود در زمان کامپایل نمی‌تواند به شکل یک عملیات موفق و قابل ارزیابی ادامه پیدا کند.

### **محدودیت‌های constexpr برای Atomic**

نباید تصور کنیم که تمام قابلیت‌های Atomic بدون محدودیت در زمان کامپایل قابل استفاده هستند.

برای مثال:

- Overloadهای دارای `volatile` در این تغییرات `constexpr` نشده‌اند.
- `is_lock_free` همچنان تابعی غیر `constexpr` است.
- قابلیت‌های واقعی Thread Synchronization در زمان کامپایل وجود ندارند.
- اجرای چند Thread واقعی در Constant Evaluation امکان‌پذیر نیست.

دلیل غیر `constexpr` بودن `is_lock_free` این است که نتیجه آن می‌تواند به محیط اجرایی و ویژگی‌های سخت‌افزار وابسته باشد.

بنابراین، نمی‌توان انتظار داشت که کامپایلر در زمان کامپایل اطلاعات واقعی مربوط به Lock-free بودن یک Atomic Operation در محیط Runtime را مشخص کند.

### **کاربردهای عملی Atomic در Constant Evaluation**

این تغییر برای طراحی ساختارهای داده و الگوریتم‌هایی که از Atomic برای مدیریت وضعیت استفاده می‌کنند مفید است.

برای مثال:

- Persistent Data Structures
- الگوریتم‌های پردازش داده با Counter
- ساختارهای مبتنی بر Atomic Pointer
- پیاده‌سازی کتابخانه‌های Generic که باید در Compile Time و Runtime قابل استفاده باشند.

البته اجرای یک الگوریتم با Atomic در Constant Evaluation به معنای امکان اجرای موازی واقعی آن نیست.

## **گسترش constexpr در الگوریتم‌های مدیریت حافظه**

### **معرفی Specialized Memory Algorithms**

کتابخانه استاندارد ++C مجموعه‌ای از الگوریتم‌ها را برای مدیریت حافظه و ساخت Object در حافظه خام (Raw Memory) ارائه می‌کند.

این الگوریتم‌ها در Header مربوط به `<memory>` قرار دارند.

برای مثال:

- `std::uninitialized_copy`
- `std::uninitialized_move`
- `std::uninitialized_fill`
- `std::uninitialized_value_construct`
- `std::uninitialized_default_construct`
- `std::destroy`
- `std::destroy_at`
- `std::destroy_n`

کاربرد این الگوریتم‌ها ساخت یا تخریب Objectها در حافظه‌ای است که از قبل برای آن‌ها فراهم شده، اما لزوماً هنوز Objectای در آن ساخته نشده است.

پیشنهاد **P3508R0 – Wording for constexpr for specialized memory algorithms** متن استانداردسازی مربوط به گسترش `constexpr` برای این دسته از الگوریتم‌ها را ارائه می‌کند.

این پیشنهاد بر پایه کار قبلی P2283R2 شکل گرفته است.

### **تفاوت Raw Memory و Object Lifetime**

برای درک کاربرد این الگوریتم‌ها، باید تفاوت بین تخصیص حافظه و ساخت Object را بشناسیم.

فرض کنید یک حافظه خام برای نگهداری پنج Object از نوع `int` در اختیار داریم.

صرف تخصیص حافظه به این معنا نیست که Objectهای موردنظر در آن ساخته شده‌اند.

```cpp
#include <memory>
#include <cstddef>

constexpr int calculate() {
    alignas(int) std::byte storage[sizeof(int) * 3];

    int* ptr = reinterpret_cast<int*>(storage);

    std::uninitialized_value_construct_n(ptr, 3);

    int result = ptr[0] + ptr[1] + ptr[2];

    std::destroy_n(ptr, 3);

    return result;
}
```

این مثال مفهوم موردنظر را نشان می‌دهد، اما به‌تنهایی نباید آن را به‌عنوان تضمین قابلیت اجرای کامل در همه پیاده‌سازی‌های ++C26 در نظر گرفت؛ زیرا عملیات Pointer Conversion، قواعد Lifetime و محدودیت‌های ارزیابی نیز باید رعایت شوند.

نکته اصلی این است که عملیات ساخت Object و تخریب آن، دو مرحله مستقل از تخصیص حافظه هستند.

### **اهمیت constexpr در این الگوریتم‌ها**

با گسترش `constexpr`، الگوریتم‌هایی که قبلاً فقط در Runtime قابل استفاده بودند، اکنون می‌توانند در Constant Evaluation نیز به کار گرفته شوند.

این قابلیت برای پیاده‌سازی موارد زیر اهمیت دارد:

- Containerهای سفارشی
- Memory Poolها
- Allocatorهای اختصاصی
- ساختارهای داده مبتنی بر Raw Storage
- کتابخانه‌های Compile-Time

همچنین با اضافه شدن `constexpr` placement new در ++C26، امکانات بیشتری برای مدیریت Object Lifetime در Constant Evaluation فراهم شده است.

پیشنهاد P3508R0 به‌روزرسانی متن استاندارد الگوریتم‌ها را با توجه به این قابلیت زبان انجام می‌دهد.

### **تفاوت با std::construct_at**

تابع `std::construct_at` از ++C20 برای ساخت Object در محل مشخصی از حافظه در دسترس است.

```cpp
#include <memory>

constexpr int calculate() {
    alignas(int) unsigned char storage[sizeof(int)];

    int* ptr = reinterpret_cast<int*>(storage);

    std::construct_at(ptr, 42);

    int result = *ptr;

    std::destroy_at(ptr);

    return result;
}
```

این مثال نیز برای توضیح مفهومی است و قابلیت اجرای آن در Constant Evaluation به معتبر بودن عملیات تبدیل Pointer و سایر قواعد Core Language وابسته است.

تفاوت اصلی این دو سطح از API چنین است:

- `std::construct_at`: ساخت یک Object مشخص در یک محل حافظه.
- Specialized Memory Algorithms: اجرای عملیات گروهی مانند ساخت، کپی، انتقال و تخریب چندین Object.

این دو قابلیت مکمل یکدیگر هستند و برای طراحی Containerهای حرفه‌ای اهمیت زیادی دارند.

## **گسترش constexpr در Containerها و Adaptors**

### **محدودیت Containerهای استاندارد پیش از ++C26**

در ++C20، قابلیت `constexpr` برای `std::vector` و `std::string` گسترش پیدا کرد.

این تغییر بسیار مهم بود؛ زیرا امکان استفاده از Dynamic Memory Allocation در Constant Evaluation فراهم شده بود.

اما بسیاری از Containerهای دیگر همچنان امکان استفاده کامل در زمان کامپایل را نداشتند.

پیشنهاد **P3372R3 – constexpr containers and adaptors** با هدف گسترش این قابلیت به سایر Containerها و Adaptors ارائه شد.

هدف اصلی این پیشنهاد نزدیک کردن تجربه برنامه‌نویسی Compile-Time به Runtime است.

### **Containerهای تحت پوشش**

بر اساس P3372R3، Containerها و Adaptors زیر در محدوده گسترش `constexpr` قرار می‌گیرند:

| Container / Adaptor       | نسخه قبلی          | قابلیت جدید           |
| ------------------------- | ------------------ | --------------------- |
| `std::array`              | ++C11 / ++C14      | از قبل پشتیبانی می‌شد |
| `std::vector`             | ++C20              | از قبل پشتیبانی می‌شد |
| `std::string`             | ++C20              | از قبل پشتیبانی می‌شد |
| `std::deque`              | فاقد پشتیبانی کامل | ++C26                 |
| `std::list`               | فاقد پشتیبانی کامل | ++C26                 |
| `std::forward_list`       | فاقد پشتیبانی کامل | ++C26                 |
| `std::map`                | فاقد پشتیبانی کامل | ++C26                 |
| `std::multimap`           | فاقد پشتیبانی کامل | ++C26                 |
| `std::set`                | فاقد پشتیبانی کامل | ++C26                 |
| `std::multiset`           | فاقد پشتیبانی کامل | ++C26                 |
| `std::unordered_map`      | فاقد پشتیبانی کامل | ++C26                 |
| `std::unordered_multimap` | فاقد پشتیبانی کامل | ++C26                 |
| `std::unordered_set`      | فاقد پشتیبانی کامل | ++C26                 |
| `std::unordered_multiset` | فاقد پشتیبانی کامل | ++C26                 |
| `std::stack`              | فاقد پشتیبانی کامل | ++C26                 |
| `std::queue`              | فاقد پشتیبانی کامل | ++C26                 |
| `std::priority_queue`     | فاقد پشتیبانی کامل | ++C26                 |
| `std::flat_map`           | فاقد پشتیبانی کامل | ++C26                 |
| `std::flat_multimap`      | فاقد پشتیبانی کامل | ++C26                 |
| `std::flat_set`           | فاقد پشتیبانی کامل | ++C26                 |
| `std::flat_multiset`      | فاقد پشتیبانی کامل | ++C26                 |

توجه کنید که هدف این تغییرات `std::hive` نیست و این Container در محدوده P3372R3 قرار ندارد.

### **مثال استفاده از std::map در زمان کامپایل**

یکی از کاربردهای جالب این تغییر، استفاده از Associative Containerها در Constant Evaluation است.

```cpp
#include <map>
#include <string_view>

constexpr int calculate() {
    std::map<std::string_view, int> scores;

    scores["Alice"] = 90;
    scores["Bob"] = 85;
    scores["Charlie"] = 95;

    return scores["Alice"] +
           scores["Bob"] +
           scores["Charlie"];
}

static_assert(calculate() == 270);
```

در این مثال، یک `std::map` ساخته می‌شود و مقادیر آن در زمان کامپایل مقداردهی می‌شوند.

همچنین عملیات Insert و Lookup در Constant Evaluation انجام می‌شوند.

### **مثال استفاده از std::unordered_map**

برای `std::unordered_map` نیز امکان استفاده در Constant Evaluation فراهم شده است.

اما یک محدودیت مهم وجود دارد.

در پیشنهاد P3372R3، `std::hash` به‌صورت عمومی به `constexpr` تبدیل نشده است.

علت این موضوع به الزامات Hash Function در استاندارد مربوط می‌شود.

برای مثال، پیاده‌سازی‌های Hash می‌توانند از Hash Salting برای مقابله با حملات Hash Collision استفاده کنند.

این رفتار با محاسبه یک Hash ثابت و قابل ارزیابی در زمان کامپایل به‌سادگی سازگار نیست.

در نتیجه، برای استفاده از Unordered Containerها در Constant Evaluation معمولاً باید یک Hash Function مناسب و `constexpr` ارائه کنیم.

```cpp
#include <unordered_map>
#include <string_view>

struct StringHash {
    constexpr std::size_t operator()(
        std::string_view value
    ) const noexcept {
        std::size_t hash = 14695981039346656037ull;

        for (char ch : value) {
            hash ^= static_cast<unsigned char>(ch);
            hash *= 1099511628211ull;
        }

        return hash;
    }
};

constexpr int calculate() {
    std::unordered_map<
        std::string_view,
        int,
        StringHash
    > values;

    values["A"] = 10;
    values["B"] = 20;

    return values["A"] + values["B"];
}

static_assert(calculate() == 30);
```

در این مثال، Hash Function به‌صورت `constexpr` پیاده‌سازی شده است.

این الگوریتم از خانواده FNV-1a است و صرفاً برای نمایش نحوه استفاده از Hash Function سفارشی در زمان کامپایل ارائه شده است.

### **محدودیت مهم: Dynamic Allocation و Non-transient Allocation**

یکی از نکات مهم درباره `constexpr` شدن Containerها این است که این تغییر به معنای مجاز شدن نگهداری نامحدود حافظه تخصیص‌یافته در Constant Expression نیست.

برای مثال:

```cpp
#include <vector>

constexpr int calculate() {
    std::vector<int> values;

    values.push_back(10);
    values.push_back(20);
    values.push_back(30);

    return values[0] + values[1] + values[2];
}

static_assert(calculate() == 60);
```

این مثال معتبر است؛ زیرا حافظه تخصیص‌یافته توسط `std::vector` پیش از پایان Constant Evaluation آزاد می‌شود.

اما ساخت یک Container دارای حافظه پویا و نگهداری مستقیم آن در یک `constexpr` Variable همچنان با محدودیت‌های Constant Evaluation روبه‌رو است.

```cpp
#include <vector>

// Invalid: The dynamic allocation cannot escape evaluation.
constexpr std::vector<int> values{10, 20, 30};
```

بنابراین، تفاوت مهمی میان این دو وضعیت وجود دارد:

- استفاده موقت از Dynamic Container در یک Constant Evaluation و آزادسازی حافظه پیش از پایان آن.
- تلاش برای نگهداری حافظه تخصیص‌یافته به‌عنوان بخشی از یک Constant Expression دائمی.

این محدودیت در P3372R3 تغییر داده نشده است.

### **کاربردهای عملی constexpr Containers**

این گسترش می‌تواند کاربردهای زیادی در طراحی نرم‌افزار داشته باشد:

- ساخت Lookup Tableهای پیچیده در زمان کامپایل.
- پیاده‌سازی Compile-Time Parserها.
- ساخت Symbol Table برای ابزارهای Metaprogramming.
- پردازش داده‌های ثابت با استفاده از Associative Containerها.
- پیاده‌سازی الگوریتم‌های Graph و Search در زمان کامپایل.
- طراحی ساختارهای داده Generic که بدون تغییر در Runtime و Compile Time قابل استفاده باشند.

نکته مهم این است که استفاده از Containerهای پیچیده در زمان کامپایل باید با توجه به Complexity و محدودیت‌های کامپایلر انجام شود.

## **گسترش constexpr در Shared Ownership**

### **محدودیت Smart Pointerها پیش از ++C26**

از ++C11، Smart Pointerها بخش مهمی از مدیریت حافظه در ++C بوده‌اند.

دو نوع مهم آن‌ها عبارت‌اند از:

- `std::unique_ptr`
- `std::shared_ptr`

در ++C20، قابلیت Dynamic Allocation در Constant Evaluation گسترش پیدا کرد.

سپس در ++C23، بخش مهمی از قابلیت‌های `std::unique_ptr` نیز `constexpr` شد.

اما `std::shared_ptr` همچنان محدودیت داشت.

این موضوع باعث می‌شد استفاده از Shared Ownership در طراحی ساختارهای داده‌ای که باید هم در Runtime و هم در Constant Evaluation قابل استفاده باشند، دشوار باشد.

پیشنهاد **P3037R6 – constexpr std::shared_ptr and friends** برای رفع این محدودیت ارائه شد.

### **معرفی constexpr برای std::shared_ptr**

در ++C26، قابلیت‌های بیشتری از `std::shared_ptr` و اجزای مرتبط با آن برای Constant Evaluation قابل استفاده شده‌اند.

برای مثال:

```cpp
#include <memory>

constexpr int calculate() {
    auto value = std::make_shared<int>(42);

    return *value;
}

static_assert(calculate() == 42);
```

در این مثال:

- یک `std::shared_ptr` ساخته می‌شود.
- حافظه موردنیاز برای نگهداری Object تخصیص داده می‌شود.
- مقدار Object خوانده می‌شود.
- با پایان تابع، Shared Pointer از بین می‌رود.
- Reference Count به صفر می‌رسد و حافظه آزاد می‌شود.

بنابراین، این عملیات می‌تواند در Constant Evaluation انجام شود.

### **بررسی Shared Ownership در زمان کامپایل**

اهمیت اصلی این قابلیت فقط به ساخت یک `shared_ptr` محدود نمی‌شود.

برای مثال، در ساختارهای داده پیچیده ممکن است چند Object مالکیت مشترکی نسبت به یک Resource داشته باشند.

```cpp
#include <memory>

struct Data {
    int value;
};

constexpr int calculate() {
    auto first = std::make_shared<Data>();
    first->value = 100;

    auto second = first;

    second->value += 50;

    return first->value;
}

static_assert(calculate() == 150);
```

در این مثال، دو `shared_ptr` به یک Object اشاره می‌کنند.

تغییر مقدار از طریق `second` در `first` نیز قابل مشاهده است؛ زیرا هر دو Pointer مالکیت مشترک یک Object را دارند.

این مثال نشان می‌دهد که Shared Ownership نیز می‌تواند در طراحی ساختارهای داده Compile-Time کاربرد داشته باشد.

### **قابلیت constexpr در std::weak_ptr**

نوع `std::weak_ptr` برای نگهداری یک Reference غیرمالکیتی به Object تحت مدیریت `std::shared_ptr` استفاده می‌شود.

در ++C26 قابلیت‌های مرتبط با `std::weak_ptr` نیز گسترش پیدا کرده‌اند.

برای مثال:

```cpp
#include <memory>

struct Data {
    int value;
};

constexpr int calculate() {
    auto owner = std::make_shared<Data>();
    owner->value = 42;

    std::weak_ptr<Data> observer = owner;

    auto locked = observer.lock();

    return locked ? locked->value : 0;
}

static_assert(calculate() == 42);
```

در این مثال:

- `owner` مالک Object است.
- `observer` فقط یک Reference غیرمالکیتی نگهداری می‌کند.
- با `lock` می‌توان یک Shared Pointer جدید دریافت کرد.
- در صورت معتبر بودن مالکیت، Object قابل دسترسی خواهد بود.

### **ارتباط constexpr shared_ptr با Atomic Shared Ownership**

پیشنهاد P3037R6 علاوه بر `std::shared_ptr` و `std::weak_ptr`، به Specializationهای مرتبط با Atomic نیز توجه دارد.

این موضوع با پیشنهاد P3309R3 ارتباط نزدیکی دارد.

در نتیجه، گسترش قابلیت‌های `constexpr` برای Atomic و Smart Pointerها در کنار یکدیگر امکان طراحی ساختارهای داده پیشرفته‌تری را فراهم می‌کند.

البته باید میان قابلیت‌های `std::atomic<std::shared_ptr<T>>` و `std::atomic<std::weak_ptr<T>>` و قابلیت‌های عمومی `std::atomic` تفاوت قائل شد.

### **محدودیت‌های Shared Ownership در Constant Evaluation**

با وجود گسترش این قابلیت، چند نکته همچنان مهم هستند:

- حافظه تخصیص‌یافته باید پیش از پایان Constant Evaluation آزاد شود.
- Referenceهای باقی‌مانده نباید به Objectهای خارج‌شده از Lifetime اشاره کنند.
- Custom Deleter باید با الزامات Constant Evaluation سازگار باشد.
- نگهداری Shared Ownership دائمی در یک Constant Expression همچنان با محدودیت‌های Dynamic Allocation مواجه است.
- امکان استفاده از `shared_ptr` در Constant Evaluation به معنای امکان اجرای Thread Synchronization واقعی نیست.

بنابراین، `constexpr std::shared_ptr` ابزاری برای ساده‌تر کردن مدیریت حافظه در Compile Time است، نه راهی برای حذف محدودیت‌های اساسی Constant Evaluation.

## **بررسی ارتباط پیشنهادهای استانداردسازی**

تغییرات مطرح‌شده در این مقاله حاصل یک پیشنهاد واحد نیستند. چندین Proposal مختلف از WG21 در کنار یکدیگر این قابلیت‌ها را تکمیل کرده‌اند.

جدول زیر ارتباط هر پیشنهاد با قابلیت مربوطه را نشان می‌دهد.

| Proposal | موضوع                                              | نقش در ++C26                                                   |
| -------- | -------------------------------------------------- | -------------------------------------------------------------- |
| P3068R6  | Exception Throwing in Constant Evaluation          | امکان پرتاب و مدیریت Exception در زمان کامپایل                 |
| P3378R2  | constexpr Exception Types                          | سازگار کردن Exception Typeهای استاندارد با Constant Evaluation |
| P2927R3  | Inspecting exception_ptr                           | بررسی نوع Exception ذخیره‌شده                                  |
| P3560R2  | Error Handling in Reflection                       | استفاده از Exception برای گزارش خطا در Reflection              |
| P3309R3  | constexpr atomic and atomic_ref                    | گسترش Constant Evaluation به Atomic Operations                 |
| P3508R0  | constexpr Specialized Memory Algorithms            | گسترش قابلیت‌های مدیریت حافظه در زمان کامپایل                  |
| P3372R3  | constexpr Containers and Adaptors                  | گسترش قابلیت Containerها و Adaptors                            |
| P3037R6  | constexpr shared_ptr and friends                   | پشتیبانی از Shared Ownership در Constant Evaluation            |
| P3842R2  | Conservative fix for constexpr exception functions | اصلاح محدودیت‌های مربوط به برخی توابع Exception                |

نکته مهم درباره P3842R2 این است که این پیشنهاد در ادامه بررسی مشکلات سازگاری، تصمیم به حذف `constexpr` از برخی توابع مانند `std::current_exception` و `std::uncaught_exceptions` را مطرح کرد. بنابراین، نباید نسخه‌های اولیه پیشنهادهای Exception را با وضعیت نهایی استاندارد اشتباه گرفت.

همچنین P2927R3 قابلیت `std::exception_ptr_cast` را معرفی کرد و P3748R0 آن را برای Constant Evaluation نیز آماده کرد.

برای مطالعه مستندات اصلی، لینک پیشنهادهای زیر منابع مناسبی هستند:

- [P3068R6 – Allowing exception throwing in constant-evaluation](https://wg21.link/P3068R6?utm_source=chatgpt.com)
- [P3378R2 – constexpr exception types](https://wg21.link/P3378R2?utm_source=chatgpt.com)
- [P2927R3 – Inspecting exception_ptr](https://wg21.link/P2927R3?utm_source=chatgpt.com)
- [P3560R2 – Error Handling in Reflection](https://wg21.link/P3560R2?utm_source=chatgpt.com)
- [P3309R3 – constexpr atomic and atomic_ref](https://wg21.link/P3309R3?utm_source=chatgpt.com)
- [P3508R0 – constexpr specialized memory algorithms](https://wg21.link/P3508R0?utm_source=chatgpt.com)
- [P3372R3 – constexpr containers and adaptors](https://wg21.link/P3372R3?utm_source=chatgpt.com)
- [P3037R6 – constexpr std::shared_ptr and friends](https://wg21.link/P3037R6?utm_source=chatgpt.com)
- [P3842R2 – A conservative fix for constexpr exception functions](https://wg21.link/P3842R2?utm_source=chatgpt.com)

## **نکات مهم برای توسعه‌دهندگان حرفه‌ای**

### **یکسان‌سازی کد Runtime و Compile-Time**

یکی از مهم‌ترین دستاوردهای این تغییرات، کاهش فاصله میان برنامه‌نویسی Runtime و Compile-Time است.

در نسخه‌های قبلی ++C، توسعه‌دهندگان گاهی مجبور بودند برای استفاده از یک الگوریتم در زمان کامپایل، نسخه ساده‌تر یا متفاوتی از آن بنویسند.

اما اکنون می‌توانیم از امکانات بیشتری مانند موارد زیر در یک پیاده‌سازی مشترک استفاده کنیم:

- Exception Handling
- Dynamic Containers
- Atomic Operations
- Shared Ownership
- Specialized Memory Algorithms

این موضوع به کاهش تکرار کد و ساده‌تر شدن طراحی کتابخانه‌های Generic کمک می‌کند.

### **تفاوت constexpr بودن با تضمین اجرای زمان کامپایل**

یکی از اشتباهات رایج این است که تصور کنیم اگر تابعی `constexpr` باشد، کامپایلر الزاماً باید آن را در زمان کامپایل اجرا کند.

در واقع، `constexpr` فقط امکان Constant Evaluation را فراهم می‌کند.

اگر تابع با آرگومان‌های Runtime فراخوانی شود، می‌تواند در زمان اجرا نیز اجرا شود.

بنابراین، هنگام طراحی API باید مشخص کنیم که آیا اجرای زمان کامپایل ضروری است یا صرفاً یک قابلیت اختیاری محسوب می‌شود.

### **اهمیت Feature-Test Macroها**

برای نوشتن کتابخانه‌هایی که باید با چند نسخه از کامپایلر و Standard Library سازگار باشند، بهتر است از Feature-Test Macroها استفاده کنیم.

برای مثال:

```cpp
#include <version>

#ifdef __cpp_lib_constexpr_exceptions
    // Constexpr exception support is available.
#endif
```

البته وجود Macro به‌تنهایی تضمین نمی‌کند که تمام قابلیت‌های مرتبط با Exception در یک پیاده‌سازی به‌صورت کامل در دسترس باشند.

برای بررسی قابلیت‌های خاص، باید Feature-Test Macro مربوط به همان قابلیت را نیز بررسی کنیم.

همچنین باید توجه داشت که پشتیبانی کامپایلر از یک ویژگی زبانی و پشتیبانی Standard Library از آن، دو موضوع جداگانه هستند.

بنابراین، برای استفاده عملی از قابلیت‌های ++C26 بهتر است وضعیت هر دو بخش را بررسی کنیم.

### **توجه به هزینه کامپایل**

گسترش Constant Evaluation به معنای انتقال بخشی از محاسبات Runtime به زمان کامپایل است.

این موضوع می‌تواند مزایای زیادی داشته باشد، اما در عین حال ممکن است زمان کامپایل و مصرف حافظه کامپایلر را افزایش دهد.

برای مثال، استفاده از `std::map` یا `std::unordered_map` در یک الگوریتم Compile-Time پیچیده ممکن است هزینه بیشتری نسبت به یک Array ساده داشته باشد.

بنابراین:

- ساختار داده را متناسب با مسئله انتخاب کنید.
- از Dynamic Allocation غیرضروری اجتناب کنید.
- Complexity الگوریتم را در نظر بگیرید.
- از Recursion عمیق و محاسبات غیرضروری در زمان کامپایل پرهیز کنید.
- قابلیت‌های Constant Evaluation را برای عملیات واقعاً قابل پیش‌محاسبه استفاده کنید.

## **جمع‌بندی**

تغییرات مربوط به Exception و `constexpr` در ++C26 را می‌توان یکی از گام‌های مهم در تکامل Compile-Time Programming دانست.

در نسخه‌های قبلی، با وجود پیشرفت‌های ++C20 و ++C23 در زمینه Dynamic Allocation، Containerها و Smart Pointerها، همچنان محدودیت‌هایی در مدیریت خطا و استفاده از برخی امکانات کتابخانه استاندارد وجود داشت.

اما تغییرات ++C26 این فاصله را تا حد زیادی کاهش داده‌اند.

مهم‌ترین دستاوردهای این مجموعه عبارت‌اند از:

- امکان استفاده از `throw` و `try/catch` در Constant Evaluation.
- سازگار شدن Exception Typeهای استاندارد با `constexpr`.
- امکان بررسی مستقیم Exceptionهای ذخیره‌شده با `std::exception_ptr_cast`.
- استفاده از Exception برای مدیریت خطاهای Static Reflection.
- گسترش `constexpr` به `std::atomic` و `std::atomic_ref`.
- افزایش الگوریتم‌های مدیریت حافظه قابل استفاده در زمان کامپایل.
- گسترش قابلیت Containerها و Adaptors استاندارد.
- فراهم شدن امکان استفاده از `std::shared_ptr` و `std::weak_ptr` در Constant Evaluation.

با این حال، محدودیت‌هایی مانند Lifetime، Dynamic Allocation، نبود Thread Synchronization واقعی در Constant Evaluation و محدودیت منابع کامپایلر همچنان باید در طراحی نرم‌افزار در نظر گرفته شوند.

در نهایت، جهت‌گیری اصلی ++C26 این است که توسعه‌دهنده بتواند تا حد امکان از همان کد و همان امکانات کتابخانه استاندارد، هم در زمان کامپایل و هم در زمان اجرا استفاده کند؛ بدون اینکه مجبور باشد برای هر محیط، یک پیاده‌سازی مستقل ایجاد کند.

*منابع تکمیلی برای بررسی وضعیت ویژگی‌ها:*

- [cppreference – C++26 features](https://en.cppreference.com/cpp/26?utm_source=chatgpt.com)
- [cppreference – std::exception_ptr_cast](https://en.cppreference.com/cpp/error/exception_ptr_cast?utm_source=chatgpt.com)
- [C++ Pulse – Library constexpr-ification](https://cpplang.io/feature/lib-constexpr-26?utm_source=chatgpt.com)
- [WG21 – Error Handling in Reflection](https://open-std.org/JTC1/SC22/WG21/docs/papers/2025/p3560r2.html?utm_source=chatgpt.com)

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>