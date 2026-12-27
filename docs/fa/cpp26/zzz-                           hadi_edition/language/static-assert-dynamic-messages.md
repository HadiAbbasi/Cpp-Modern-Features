<div align="center">

[🇺🇸 English](../../en/cpp26/static-assert-dynamic-messages.md) | [🇮🇷 فارسی](./static-assert-dynamic-messages.md)

</div>

---

# **پیام‌های تشخیصی پویا در static_assert با استفاده از محتوای تولیدشده توسط کاربر در ++C26**

## **مقدمه**

یکی از قابلیت‌های مهم ++C26 در زمینه بهبود تجربه توسعه‌دهندگان، امکان تولید پیام‌های تشخیصی (Diagnostic Messages) به‌صورت Compile-time برای دستور `static_assert` است. این قابلیت با پیشنهاد استانداردسازی **P2741R3 – User-generated static_assert messages** معرفی شده و محدودیت قدیمی استفاده از String Literal ثابت را برطرف می‌کند.

پیش از این تغییر، پیام دستور `static_assert` باید یک String Literal مشخص و ثابت در کد منبع می‌بود:

```cpp
template <typename T>
struct Container {
    static_assert(
        sizeof(T) <= 64,
        "Type is too large"
    );
};
```

این روش برای بررسی شرایط ساده مناسب است، اما در کتابخانه‌های Generic و Templateهای پیچیده محدودیت‌های قابل‌توجهی دارد.

برای مثال، فرض کنید یک کتابخانه Template بخواهد اندازه واقعی یک Type، مقدار یک Template Parameter یا Index نامعتبر را در پیام خطا نمایش دهد. با مدل قدیمی، امکان ساخت مستقیم چنین پیامی در زمان کامپایل وجود نداشت.

در نتیجه، توسعه‌دهنده معمولاً مجبور بود به پیام‌های عمومی بسنده کند:

```cpp
static_assert(
    sizeof(T) <= MaxSize,
    "Type exceeds maximum size"
);
```

در این پیام مشخص نیست:

- کدام Type باعث شکست شرط شده است؟
- اندازه واقعی Type چقدر است؟
- حداکثر اندازه مجاز چه مقداری است؟
- اختلاف بین مقدار واقعی و مقدار مورد انتظار چقدر است؟

قابلیت جدید ++C26 اجازه می‌دهد پیام `static_assert` از یک Constant Expression با ساختاری شبیه String تولید شود. بنابراین می‌توان اطلاعات وابسته به Type و Value را در پیام خطا قرار داد.

برای نمونه، با استفاده از یک Compile-time Formatting Facility می‌توان چنین پیامی تولید کرد:

```cpp
static_assert(
    sizeof(T) <= MaxSize,
    std::format(
        "Type size is {}, maximum allowed size is {}",
        sizeof(T),
        MaxSize
    )
);
```

نکته مهم این است که `P2741R3` خودش یک Formatting API جدید معرفی نمی‌کند؛ بلکه امکان استفاده از پیام‌های String-like تولیدشده در زمان کامپایل را برای `static_assert` فراهم می‌کند.

این قابلیت در Working Draft استاندارد ++C26 پذیرفته شده است و باید آن را از قابلیت‌های کتابخانه‌ای مانند `std::format` متمایز دانست. [مشخصات و وضعیت P2741R3](https://wg21.org/mailing/2023-07/p2741r3/?utm_source=chatgpt.com).

## **مسئله اصلی و انگیزه طراحی**

### **محدودیت پیام‌های ثابت در نسخه‌های قبلی**

از زمان معرفی `static_assert` در ++C11، این دستور راهی برای بررسی شروطی بود که باید در زمان کامپایل برقرار باشند.

ساختار سنتی آن به شکل زیر است:

```cpp
static_assert(condition, "Error message");
```

در نسخه‌های پیش از ++C26، آرگومان دوم باید یک Unevaluated String مطابق قواعد زبان باشد. در عمل، رایج‌ترین و مورد انتظارترین شکل آن String Literal است.

این محدودیت در کدهای معمولی مشکل بزرگی ایجاد نمی‌کند، اما در موارد زیر به مانع تبدیل می‌شود:

- کتابخانه‌های Template-heavy
- پیاده‌سازی Containerهای Generic
- کتابخانه‌های Metaprogramming
- اعتبارسنجی Compile-time مقادیر عددی
- پیاده‌سازی Type Traits و Concepts
- APIهایی که باید خطاهای دقیق و وابسته به Template Arguments تولید کنند

برای مثال، فرض کنید یک تابع باید اندازه یک Type را با مقدار مورد انتظار مقایسه کند:

```cpp
template <typename T, std::size_t Expected>
constexpr bool ensure_size() {
    static_assert(
        sizeof(T) == Expected,
        "Unexpected type size"
    );

    return true;
}
```

اگر شرط برقرار نباشد، پیام خطا فقط یک عبارت عمومی را نمایش می‌دهد.

درحالی‌که اطلاعات لازم برای تولید یک پیام دقیق‌تر، مانند `sizeof(T)` و `Expected`، از قبل در دسترس Compiler قرار دارد.

### **راهکارهای قدیمی و مشکلات آن‌ها**

پیش از معرفی این قابلیت، توسعه‌دهندگان از چند روش جایگزین استفاده می‌کردند.

**استفاده از Macro Stringification**

در موارد محدود می‌توان نام Tokenها را با Macro به String تبدیل کرد:

```cpp
#define STRINGIFY_IMPL(x) #x
#define STRINGIFY(x) STRINGIFY_IMPL(x)

static_assert(
    sizeof(int) == 8,
    STRINGIFY(int)
);
```

این روش فقط نمایش متنی Tokenها را ممکن می‌کند و مقدار واقعی یک Constant Expression را محاسبه و به String تبدیل نمی‌کند.

**انتقال اطلاعات به Template Arguments**

روش دیگر، قرار دادن اطلاعات در Template Parameters است تا Compiler هنگام گزارش خطا، مقادیر آن‌ها را در Diagnostic نمایش دهد.

```cpp
template <std::size_t Actual, std::size_t Expected>
struct SizeCheck {
    static_assert(
        Actual == Expected,
        "Size mismatch"
    );
};

SizeCheck<4, 8> check;
```

در این حالت ممکن است Compiler مقادیر `4` و `8` را در پیام‌های جانبی خود نمایش دهد؛ اما این رفتار جایگزین یک پیام تشخیصی قابل‌کنترل نیست و قالب خروجی آن به Compiler وابسته است.

**استفاده از ابزارهای Compile-time Formatting**

کتابخانه‌هایی مانند `fmt` امکان تولید String در زمان کامپایل را فراهم کرده‌اند. بااین‌حال، پیش از P2741R3 نمی‌شد خروجی دلخواه چنین ابزاری را مستقیماً به‌عنوان پیام `static_assert` استفاده کرد.

بنابراین، راهکار جدید دو مسئله را از یکدیگر جدا می‌کند:

- تولید پیام در زمان کامپایل، که می‌تواند توسط ابزارها و کتابخانه‌ها انجام شود.
- پذیرش پیام تولیدشده توسط زبان در `static_assert`، که مسئولیت آن بر عهده قابلیت جدید است.

این جداسازی یکی از تصمیم‌های مهم طراحی P2741R3 است. [بخش Design در P2741R3](https://isocpp.org/files/papers/P2741R3.pdf?utm_source=chatgpt.com#page=5).

## **مدل جدید پیام در ++C26**

### **ساختار جدید دستور static_assert**

در ++C26 دستور `static_assert` دو شکل اصلی دارد:

```cpp
static_assert(condition);

static_assert(condition, message);
```

شکل اول برای بررسی شرط بدون پیام سفارشی استفاده می‌شود.

شکل دوم اکنون می‌تواند علاوه بر Unevaluated String سنتی، یک Expression با ساختار String-like دریافت کند.

تغییر اصلی در Grammar زبان، معرفی مفهوم `static_assert-message` است:

```cpp
static_assert-message:
    unevaluated-string
    conditional-expression
```

بنابراین، آرگومان دوم دیگر الزاماً یک String Literal نیست.

برای مثال، استفاده از یک `constexpr std::string_view` امکان‌پذیر است:

```cpp
#include <string_view>

constexpr std::string_view message =
    "The specified type is not supported";

static_assert(
    sizeof(int) == 4,
    message
);
```

این مثال از نظر ساختار پیام با مدل جدید سازگار است؛ البته اگر شرط برقرار باشد، پیام اصلاً برای تولید Diagnostic ارزیابی نمی‌شود.

### **الزامات Compile-time Message Object**

یکی از ویژگی‌های مهم طراحی P2741R3 این است که استاندارد، پیام را به یک Type مشخص مانند `std::string` یا `std::string_view` محدود نمی‌کند.

در عوض، یک Interface حداقلی برای Message Object تعریف می‌کند.

یک Message Expression سازگار باید دو عملیات زیر را ارائه دهد:

- متد `size()` که نتیجه آن به‌صورت ضمنی به `std::size_t` قابل تبدیل باشد.
- متد `data()` که نتیجه آن به‌صورت ضمنی به `const char*` قابل تبدیل باشد.

علاوه بر این، داده‌های اشاره‌شده باید شرایط Constant Evaluation تعیین‌شده در استاندارد را رعایت کنند.

به بیان ساده، ساختار مورد انتظار به این شکل است:

```cpp
struct DiagnosticMessage {
    constexpr std::size_t size() const {
        return 12;
    }

    constexpr const char* data() const {
        return "Invalid type";
    }
};
```

اکنون می‌توان از این Object به‌عنوان پیام استفاده کرد:

```cpp
static_assert(
    sizeof(int) == 4,
    DiagnosticMessage{}
);
```

ازآنجاکه شرط برقرار است، پیام تولید نمی‌شود و الزامات ارزیابی Compile-time مربوط به آن در این مورد فعال نیستند.

نکته مهم این است که وجود متدهای `size()` و `data()` به‌تنهایی کافی نیست. در زمان شکست Assertion، نتایج این متدها و داده‌های مورد اشاره باید شرایط Constant Expression را برآورده کنند.

### **بررسی الزامات size و data**

در زمان شکست `static_assert`، استاندارد مراحل زیر را برای استخراج متن پیام مشخص می‌کند:

- مقدار `M.size()` باید یک Converted Constant Expression از نوع `std::size_t` باشد.
- مقدار `M.data()` پس از تبدیل به `const char*` باید یک Core Constant Expression باشد.
- هر Character Code Unit در محدوده `[data(), data() + size())` باید یک Integral Constant Expression باشد.
- متن پیام از دقیقاً `size()` واحد کد (Code Units) تشکیل می‌شود.

در نتیجه، پیام از روی یک Null-Terminated String به‌صورت خودکار استخراج نمی‌شود؛ بلکه طول آن مستقیماً از `size()` به دست می‌آید.

این تفاوت از نظر طراحی مهم است، زیرا پیام می‌تواند شامل داده‌ای باشد که الزاماً با Null Character خاتمه پیدا نمی‌کند.

برای مثال:

```cpp
#include <cstddef>

struct DiagnosticMessage {
    constexpr std::size_t size() const {
        return 5;
    }

    constexpr const char* data() const {
        return "Hello";
    }
};

static_assert(
    sizeof(int) == 4,
    DiagnosticMessage{}
);
```

در این مثال، متن پیام دقیقاً پنج Code Unit دارد.

بنابراین، `size()` طول پیام را مشخص می‌کند و `data()` محل شروع داده را ارائه می‌دهد.

### **تفاوت String-like با Null-Terminated String**

یکی از تصمیم‌های طراحی P2741R3، استفاده از مدل `size()` و `data()` به‌جای اتکا به Null-Terminated String است.

در روش Null-Terminated، برای تشخیص پایان رشته باید داده‌ها تا رسیدن به `'\0'` پیمایش شوند.

اما در مدل جدید، طول رشته به‌صورت صریح مشخص است.

این طراحی چند مزیت دارد:

- عدم نیاز به جست‌وجوی Null Character
- امکان استفاده از `std::string_view`
- امکان نمایش زیرمجموعه‌ای از یک آرایه کاراکتری
- پشتیبانی از Custom String Types
- جلوگیری از وابستگی به یک پیاده‌سازی خاص از String

البته این قابلیت به معنای پشتیبانی مستقیم از هر نوع Range نیست.

نوع پیام باید Interface مورد انتظار را ارائه دهد و داده‌های آن نیز باید شرایط Constant Evaluation را رعایت کنند.

### **تولید پیام با constexpr و consteval**

قابلیت جدید به این معنا نیست که Compiler خودش اطلاعات موردنیاز را به String تبدیل می‌کند.

مسئولیت ساخت پیام همچنان بر عهده برنامه‌نویس یا یک کتابخانه Compile-time است.

برای تولید پیام می‌توان از ابزارهای مختلف استفاده کرد:

- `constexpr` Functions
- `consteval` Functions
- `std::string_view`
- `std::array`
- Custom Fixed-size String Types
- Compile-time String Concatenation
- Compile-time Formatting Libraries

تفاوت `constexpr` و `consteval` در این زمینه نیز اهمیت دارد.

تابع `constexpr` می‌تواند در شرایط مناسب در زمان کامپایل یا زمان اجرا ارزیابی شود؛ اما تابع `consteval` باید در یک Immediate Invocation به‌صورت Compile-time ارزیابی شود.

ازاین‌رو، برای تولید پیام‌هایی که الزاماً باید در زمان کامپایل ساخته شوند، `consteval` می‌تواند انتخاب مناسبی باشد.

نمونه زیر یک Message Object ساده را نشان می‌دهد:

```cpp
#include <cstddef>

template <std::size_t N>
struct FixedMessage {
    char buffer[N];

    constexpr std::size_t size() const {
        return N - 1;
    }

    constexpr const char* data() const {
        return buffer;
    }
};

consteval auto make_message() {
    return FixedMessage<19>{
        "Invalid dimension"
    };
}

static_assert(
    sizeof(int) == 8,
    make_message()
);
```

در این مثال، پیام در زمان کامپایل ساخته می‌شود و Object حاصل Interface موردنیاز `static_assert` را ارائه می‌کند.

استفاده از یک Type مستقل برای پیام، امکان توسعه آن را برای Concatenation، تبدیل اعداد و تولید Diagnosticهای پیچیده‌تر فراهم می‌کند.

### **تبدیل داده‌های پیام به Diagnostic Text**

باید بین تولید Message Object و نمایش نهایی Diagnostic Text تفاوت قائل شد.

فرآیند کلی به این شکل است:

**Compile-time Expression**

عبارت تولیدکننده پیام

**Message Object**

شیء دارای size() و data()

**Constant Evaluation**

استخراج طول و محتوای معتبر

**Diagnostic Text**

متنی که Compiler برای گزارش خطا در اختیار دارد

در این فرآیند، زبان شرایط استخراج متن را مشخص می‌کند؛ اما نحوه نمایش نهایی پیام، جزئیات قالب‌بندی خروجی و حتی نحوه نمایش برخی Characterهای خاص می‌تواند به Compiler وابسته باشد.

بنابراین، نباید انتظار داشت تمام Compilerها پیام را با یک قالب کاملاً یکسان نمایش دهند.

## **تولید پیام‌های وابسته به Template**

### **نمایش Template Parameterها در Diagnostic**

یکی از کاربردهای اصلی این قابلیت، تولید پیام‌هایی است که به Template Arguments وابسته هستند.

در کتابخانه‌های Generic، بسیاری از محدودیت‌ها تنها پس از Instantiation مشخص می‌شوند.

برای مثال، ممکن است یک Container فقط Typeهایی با اندازه مشخص را پشتیبانی کند.

با روش قدیمی، پیام خطا ثابت بود:

```cpp
template <typename T>
struct SmallObject {
    static_assert(
        sizeof(T) <= 8,
        "Object is too large"
    );
};
```

اما در مدل جدید می‌توان اندازه واقعی را در پیام قرار داد.

برای این منظور ابتدا به یک ابزار تبدیل عدد به String نیاز داریم.

نمونه زیر یک Compile-time Message Builder برای اعداد صحیح نامنفی ارائه می‌کند:

```cpp
#include <array>
#include <cstddef>
#include <string_view>

template <std::size_t N>
struct NumericMessage {
    std::array<char, N> buffer;
    std::size_t length;

    constexpr std::size_t size() const {
        return length;
    }

    constexpr const char* data() const {
        return buffer.data();
    }
};

consteval auto make_size_message(
    std::size_t actual,
    std::size_t expected
) {
    std::array<char, 64> buffer{};
    std::size_t pos = 0;

    constexpr std::string_view prefix = "Actual: ";
    constexpr std::string_view middle = ", Expected: ";

    for (char c : prefix) {
        buffer[pos++] = c;
    }

    auto append_number = [&](std::size_t value) {
        char digits[20]{};
        std::size_t count = 0;

        do {
            digits[count++] =
                static_cast<char>('0' + value % 10);
            value /= 10;
        } while (value != 0);

        while (count > 0) {
            buffer[pos++] = digits[--count];
        }
    };

    append_number(actual);

    for (char c : middle) {
        buffer[pos++] = c;
    }

    append_number(expected);

    return NumericMessage<64>{buffer, pos};
}

template <typename T, std::size_t Expected>
struct SmallObject {
    static_assert(
        sizeof(T) <= Expected,
        make_size_message(sizeof(T), Expected)
    );
};
```

در این مثال، تابع `make_size_message` اطلاعات عددی را در زمان کامپایل به یک آرایه کاراکتری تبدیل می‌کند.

اگر Type موردنظر از محدودیت اندازه عبور کند، Diagnostic تولیدشده می‌تواند شامل مقدار واقعی و مقدار مورد انتظار باشد.

برای مثال:

```cpp
struct LargeType {
    char data[32];
};

SmallObject<LargeType, 16> object;
```

پیام منطقی مورد انتظار به شکل زیر خواهد بود:

```plaintext
Actual: 32, Expected: 16
```

توجه کنید که این مثال از یک Builder مستقل استفاده می‌کند. P2741R3 هیچ تابع استانداردی برای تبدیل عدد به String معرفی نمی‌کند.

همچنین، اندازه Buffer باید برای بیشترین طول پیام مورد انتظار کافی باشد. در یک پیاده‌سازی عمومی‌تر بهتر است ظرفیت Buffer بر اساس طول داده‌های ورودی محاسبه شود.

### **ساخت Concepts و Constraints با پیام‌های دقیق‌تر**

قابلیت جدید در کنار Concepts و Constraints می‌تواند به بهبود تجربه استفاده از کتابخانه‌های Generic کمک کند.

بااین‌حال، باید به یک تفاوت مهم توجه داشت:

`static_assert`**&#x20;جایگزین Constraint Diagnostics نیست.**

در ++C20، Concepts امکان تعریف محدودیت‌های معنایی برای Template Parameters را فراهم کردند.

برای مثال:

```cpp
#include <concepts>
#include <type_traits>

template <typename T>
concept Numeric =
    std::integral<T> ||
    std::floating_point<T>;
```

سپس می‌توان یک API را به این Concept محدود کرد:

```cpp
template <Numeric T>
void process(T value);
```

اگر Type ورودی با Constraint سازگار نباشد، Template به دلیل عدم برآورده شدن Constraint قابل استفاده نخواهد بود.

اما پیام خطای دقیق مربوط به Constraint را Compiler تولید می‌کند و `static_assert` به‌صورت خودکار جایگزین آن نمی‌شود.

یکی از روش‌های مناسب، استفاده از `static_assert` در داخل پیاده‌سازی Template برای ارائه توضیح تکمیلی است:

```cpp
#include <concepts>
#include <type_traits>

template <typename T>
void process(T value) {
    constexpr bool supported =
        std::integral<T> ||
        std::floating_point<T>;

    static_assert(
        supported,
        "process requires an integral or floating-point type"
    );

    if constexpr (supported) {
        // Process supported values
    }
}
```

در این مثال، Template Constraint به‌صورت مستقیم روی Declaration قرار نگرفته است؛ بنابراین تابع برای Typeهای مختلف قابل Instantiation است و Assertion وظیفه گزارش محدودیت را بر عهده دارد.

اگر هدف طراحی یک API محدودشده باشد، بهتر است از Concepts استفاده شود.

اگر هدف ارائه یک Diagnostic تکمیلی پس از انتخاب یک مسیر پیاده‌سازی باشد، `static_assert` گزینه مناسبی است.

### **ترکیب پیام‌های پویا با Reflection**

یکی از زمینه‌های مهم توسعه این قابلیت، ترکیب آن با Reflection است.

P2741R3 از ابتدا با این ایده طراحی شده که قابلیت‌های دیگری مانند Reflection بتوانند اطلاعات بیشتری را برای ساخت Diagnostic در اختیار برنامه‌نویس قرار دهند.

برای مثال، تصور کنید یک کتابخانه بخواهد نام Type نامعتبر را در پیام نمایش دهد:

```plaintext
Unsupported type: CustomWidget
```

در مدل قدیمی، استخراج نام Type به‌صورت قابل‌حمل و استاندارد کار ساده‌ای نبود.

اما Reflection می‌تواند امکان دسترسی ساختاریافته به اطلاعات Type را فراهم کند.

در ++C26، Reflection نیز در قالب امکانات جدید زبان توسعه یافته است؛ بااین‌حال، APIهای Reflection و جزئیات آن باید بر اساس نسخه نهایی و امکانات پیاده‌سازی‌شده بررسی شوند.

نکته مهم این است که P2741R3 به Reflection وابسته نیست و به‌تنهایی قابل استفاده است.

ترکیب این دو قابلیت می‌تواند در موارد زیر مفید باشد:

- تولید پیام شامل نام Type
- گزارش اعضای نامعتبر یک Struct
- توضیح دلیل ناسازگاری یک Type با یک Interface
- نمایش اطلاعات مربوط به Enumها
- ساخت Diagnostic برای DSLها و Code Generatorها

### **محاسبات Compile-time برای تولید پیام**

در Metaprogramming، گاهی پیام خطا باید نتیجه چند محاسبه باشد.

برای مثال، ممکن است یک الگوریتم Compile-time مقدار واقعی یک Index را محاسبه کند و سپس آن را با محدوده مجاز مقایسه کند.

در این شرایط، می‌توان محاسبه را از تولید پیام جدا کرد:

```cpp
constexpr std::size_t calculate_limit(
    std::size_t count
) {
    return count * 2;
}
```

سپس نتیجه محاسبه را به Message Builder ارسال کرد.

این جداسازی باعث می‌شود منطق محاسباتی مستقل از نحوه نمایش پیام باقی بماند.

برای کتابخانه‌های بزرگ، توصیه می‌شود Diagnostic Generation در یک Utility مستقل پیاده‌سازی شود تا پیام‌ها قابل استفاده مجدد باشند.

## **محدودیت‌ها و قواعد استاندارد**

### **الزامات Constant Evaluation**

مهم‌ترین محدودیت این قابلیت، وابستگی آن به Constant Evaluation است.

پیام `static_assert` باید در شرایط لازم، از یک Expression قابل ارزیابی در زمان کامپایل تولید شود.

برای نمونه، کد زیر برای تولید پیام پویا مناسب نیست:

```cpp
#include <string>

std::string runtime_message() {
    return "Invalid configuration";
}

static_assert(
    sizeof(int) == 8,
    runtime_message()
);
```

دلیل مشکل این است که تابع `runtime_message` یک Runtime Function معمولی است و نتیجه آن نمی‌تواند الزامات Compile-time Message را برآورده کند.

حتی اگر یک تابع `constexpr` باشد، لزوماً هر فراخوانی آن در تمام شرایط یک Constant Expression معتبر نیست.

بنابراین، صرف افزودن `constexpr` به یک تابع، تضمین نمی‌کند که پیام تولیدشده معتبر باشد.

### **زمان ارزیابی پیام و رفتار Templateها**

یکی از نکات ظریف P2741R3، تفاوت بین Instantiation پیام و Evaluation آن است.

طبق طراحی این قابلیت، Expression تولیدکننده پیام باید از نظر زبانی بررسی و در صورت نیاز Instantiate شود؛ اما ارزیابی آن فقط زمانی انجام می‌شود که Assertion شکست بخورد.

برای مثال:

```cpp
#include <string_view>

template <auto N>
consteval std::string_view make_message() {
    return N ? "Valid" : "Invalid";
}

void test() {
    static_assert(
        true,
        make_message<false>()
    );
}
```

در این مثال، شرط `static_assert` برقرار است؛ بنابراین Message Expression برای استخراج متن پیام ارزیابی نمی‌شود.

اما این موضوع به معنای نادیده گرفتن کامل Expression نیست.

در Templateها نیز باید بین دو وضعیت تفاوت قائل شد:

- در زمان بررسی Template Definition، پیام می‌تواند Unevaluated باشد.
- هنگام Instantiation، Expression مربوط به پیام باید از نظر قواعد زبان معتبر باشد؛ حتی اگر Assertion در نهایت موفق شود.

این رفتار مانع از پنهان ماندن خطاهای موجود در کد تولیدکننده Diagnostic می‌شود.

بنابراین، نباید فرض کرد که نامعتبر بودن یک Message Builder فقط در صورت شکست Assertion مشخص خواهد شد.

### **محدودیت‌های Type و Storage**

مدل جدید به یک Type مشخص وابسته نیست، اما چند محدودیت ساختاری دارد.

| ویژگی                                       | وضعیت                                   |
| ------------------------------------------- | --------------------------------------- |
| `std::string_view`                          | قابل استفاده در صورت رعایت الزامات      |
| Custom String Type                          | قابل استفاده                            |
| `std::array<char, N>` همراه Interface مناسب | قابل استفاده                            |
| Runtime `std::string`                       | برای تولید پیام Compile-time مناسب نیست |
| Non-contiguous Range                        | پشتیبانی مستقیم ندارد                   |
| Null-Terminated String بدون `size()`        | به‌تنهایی کافی نیست                     |
| `wchar_t`                                   | در پیشنهاد P2741R3 پشتیبانی نشده است    |
| `char16_t` و `char32_t`                     | در پیشنهاد پشتیبانی نشده‌اند            |

نکته مهم این است که `std::array<char, N>` به‌تنهایی یک Message Object کامل نیست؛ زیرا باید متدهای `size()` و `data()` مورد انتظار نیز در دسترس باشند.

همچنین، طول پیام باید با محدوده معتبر داده‌های اشاره‌شده سازگار باشد.

### **تفاوت Unevaluated String با Message Object**

در مدل جدید، دو نوع پیام در کنار یکدیگر وجود دارند.

**حالت اول: Unevaluated String**

```cpp
static_assert(
    sizeof(int) == 4,
    "Invalid integer size"
);
```

در این حالت، متن به‌عنوان یک Unevaluated String در نظر گرفته می‌شود.

**حالت دوم: String-like Expression**

```cpp
#include <string_view>

constexpr std::string_view message =
    "Invalid integer size";

static_assert(
    sizeof(int) == 4,
    message
);
```

در این حالت، پیام یک Expression است و قواعد استخراج داده‌های آن اعمال می‌شوند.

این دو حالت از نظر ظاهر مشابه هستند، اما از نظر قواعد زبان و نحوه پردازش پیام یکسان نیستند.

### **قواعد Encoding و Character Types**

یکی از موضوعات مهم در طراحی P2741R3، Encoding پیام است.

در این پیشنهاد، پیام‌های تولیدشده با `char` پشتیبانی می‌شوند و متن آن‌ها بر اساس Ordinary Literal Encoding تفسیر می‌شود.

نکته مهم این است که پیشنهاد نهایی R3 از پشتیبانی `char8_t` صرف‌نظر کرده است؛ بنابراین نباید آن را به‌عنوان یک قابلیت تضمین‌شده در این Proposal معرفی کرد.

همچنین، پشتیبانی از موارد زیر در پیشنهاد ارائه نشده است:

- `wchar_t`
- `char16_t`
- `char32_t`

در نتیجه، اگر قرار است پیام شامل Characterهای غیر ASCII باشد، باید به Encoding مورد استفاده در Literalها و نحوه نمایش Diagnostic توسط Compiler توجه کرد.

از طرف دیگر، استاندارد Encoding خروجی Diagnostic را به‌صورت یکسان برای تمام Compilerها تعیین نمی‌کند.

بنابراین، ممکن است نحوه نمایش Characterهای خاص در Compilerهای مختلف متفاوت باشد.

برای کتابخانه‌های قابل‌حمل، بهتر است پیام‌های تشخیصی تا حد امکان از Characterهایی استفاده کنند که در Ordinary Literal Encoding قابل نمایش باشند.

### **محدودیت استفاده از std::format**

یکی از مثال‌های انگیزه‌بخش P2741R3 استفاده از `std::format` برای ساخت پیام‌های دقیق‌تر است.

اما باید به یک نکته اساسی توجه کرد:

**P2741R3 تابع&#x20;**`std::format`**&#x20;را&#x20;**`constexpr`**&#x20;نمی‌کند.**

این Proposal فقط امکان پذیرش یک Message Object تولیدشده در زمان کامپایل را فراهم می‌کند.

بنابراین، کد زیر را نباید بدون بررسی امکانات کتابخانه استاندارد و Compiler مورد استفاده، به‌عنوان یک نمونه قابل‌حمل ++C26 در نظر گرفت:

```cpp
#include <format>

static_assert(
    sizeof(int) == 8,
    std::format(
        "Actual size: {}",
        sizeof(int)
    )
);
```

در واقع، قابلیت Compile-time Formatting موضوع مستقلی از P2741R3 است.

کتابخانه‌های جانبی مانند `{fmt}` نیز امکانات Compile-time Formatting دارند، اما قابلیت‌های آن‌ها باید بر اساس نسخه کتابخانه و API مربوطه بررسی شوند.

برای نمونه‌های قابل‌حمل‌تر، استفاده از Custom Compile-time String Builder انتخاب مطمئن‌تری است.

## **مثال‌های کاربردی**

### **گزارش ابعاد نامعتبر در آرایه‌ها**

یکی از کاربردهای مناسب این قابلیت، اعتبارسنجی ابعاد آرایه‌ها و ساختارهای چندبعدی است.

فرض کنید یک کتابخانه برای ایجاد Matrix فقط ابعاد مثبت را قبول می‌کند و مجموع تعداد عناصر نیز نباید از یک محدودیت مشخص بیشتر شود.

در این شرایط، پیام ثابت اطلاعات کافی ارائه نمی‌کند.

می‌توان با استفاده از Message Builder، ابعاد ورودی را در Diagnostic قرار داد.

```cpp
#include <array>
#include <cstddef>
#include <string_view>

template <std::size_t Rows, std::size_t Cols>
consteval auto make_dimension_message() {
    constexpr std::string_view prefix = "Invalid dimensions";

    std::array<char, 64> buffer{};
    std::size_t pos = 0;

    for (char c : prefix) {
        buffer[pos++] = c;
    }

    buffer[pos++] = ':';
    buffer[pos++] = ' ';

    auto append_number = [&](std::size_t value) {
        char digits[20]{};
        std::size_t count = 0;

        do {
            digits[count++] =
                static_cast<char>('0' + value % 10);
            value /= 10;
        } while (value != 0);

        while (count > 0) {
            buffer[pos++] = digits[--count];
        }
    };

    append_number(Rows);

    buffer[pos++] = 'x';

    append_number(Cols);

    struct Message {
        std::array<char, 64> buffer;
        std::size_t length;

        constexpr std::size_t size() const {
            return length;
        }

        constexpr const char* data() const {
            return buffer.data();
        }
    };

    return Message{buffer, pos};
}

template <std::size_t Rows, std::size_t Cols>
struct Matrix {
    static_assert(
        Rows > 0 && Cols > 0,
        make_dimension_message<Rows, Cols>()
    );

    static constexpr std::size_t element_count =
        Rows * Cols;

    std::array<int, element_count> elements{};
};
```

در این مثال، پیام بر اساس مقادیر Template Parameters تولید می‌شود.

برای نمونه:

```cpp
Matrix<0, 5> invalid_matrix;
```

متن پیام مورد انتظار:

```plaintext
Invalid dimensions: 0x5
```

یک نکته طراحی مهم این است که بررسی سرریز (Overflow) در محاسبه `Rows * Cols` نیز باید در نظر گرفته شود.

برای مثال، اگر ابعاد بسیار بزرگ باشند، محاسبه تعداد عناصر ممکن است از محدوده `std::size_t` عبور کند.

بنابراین، در یک کتابخانه واقعی باید پیش از ضرب، شرط زیر نیز بررسی شود:

```cpp
Cols == 0 || Rows <= MaxSize / Cols
```

این کار از انجام محاسبه نامعتبر جلوگیری می‌کند.

### **گزارش Index نامعتبر**

یکی دیگر از کاربردهای مهم، گزارش Index خارج از محدوده است.

فرض کنید یک کتابخانه برای دسترسی Compile-time به عناصر یک Tuple یا آرایه از Template Parameters استفاده می‌کند.

در صورت نامعتبر بودن Index، بهتر است مقدار درخواست‌شده و محدوده مجاز در پیام نمایش داده شوند.

```cpp
#include <cstddef>
#include <array>

template <std::size_t Index, std::size_t Count>
consteval auto make_index_message() {
    std::array<char, 48> buffer{};
    std::size_t pos = 0;

    constexpr char prefix[] = "Invalid index: ";

    for (char c : prefix) {
        if (c == '\0') {
            break;
        }

        buffer[pos++] = c;
    }

    auto append_number = [&](std::size_t value) {
        char digits[20]{};
        std::size_t count = 0;

        do {
            digits[count++] =
                static_cast<char>('0' + value % 10);
            value /= 10;
        } while (value != 0);

        while (count > 0) {
            buffer[pos++] = digits[--count];
        }
    };

    append_number(Index);

    constexpr char middle[] = ", count: ";

    for (char c : middle) {
        if (c == '\0') {
            break;
        }

        buffer[pos++] = c;
    }

    append_number(Count);

    struct Message {
        std::array<char, 48> buffer;
        std::size_t length;

        constexpr std::size_t size() const {
            return length;
        }

        constexpr const char* data() const {
            return buffer.data();
        }
    };

    return Message{buffer, pos};
}

template <std::size_t Index, std::size_t Count>
struct StaticIndex {
    static_assert(
        Index < Count,
        make_index_message<Index, Count>()
    );
};
```

برای مثال:

```cpp
StaticIndex<10, 5> invalid_index;
```

پیام مورد انتظار:

```plaintext
Invalid index: 10, count: 5
```

این نوع Diagnostic برای کتابخانه‌هایی که از Compile-time Indexing استفاده می‌کنند مفید است.

البته اگر Index در Runtime مشخص شود، `static_assert` ابزار مناسبی برای اعتبارسنجی آن نیست؛ زیرا `static_assert` فقط شرایطی را بررسی می‌کند که در زمان کامپایل قابل ارزیابی باشند.

### **توضیح شکست Type Requirements**

در کتابخانه‌های Generic، گاهی لازم است مشخص شود یک Type چرا با API موردنظر سازگار نیست.

برای مثال، یک Serializer ممکن است فقط Typeهایی را قبول کند که یک عملیات مشخص را ارائه می‌دهند.

در ++C20 می‌توان این محدودیت را با Concepts تعریف کرد:

```cpp
#include <concepts>

template <typename T>
concept Serializable =
    requires(const T& value) {
        { value.serialize() } -> std::convertible_to<bool>;
    };
```

اگر بخواهیم یک پیام تکمیلی در پیاده‌سازی ارائه کنیم، می‌توانیم از `static_assert` استفاده کنیم:

```cpp
template <typename T>
constexpr void serialize_object(const T& object) {
    constexpr bool has_serialize =
        requires(const T& value) {
            { value.serialize() } ->
                std::convertible_to<bool>;
        };

    static_assert(
        has_serialize,
        "Type must provide serialize() returning a bool-compatible value"
    );

    if constexpr (has_serialize) {
        object.serialize();
    }
}
```

در این طراحی، `if constexpr` از Instantiation مسیر نامعتبر جلوگیری می‌کند.

این موضوع اهمیت زیادی دارد؛ زیرا اگر پس از یک `static_assert` ناموفق، مستقیماً عملیاتی نامعتبر روی Type انجام شود، Compiler ممکن است علاوه بر پیام موردنظر، خطاهای دیگری نیز گزارش کند.

در نسخه پیشرفته‌تر می‌توان اطلاعات بیشتری را به پیام اضافه کرد؛ برای مثال:

- نام Type
- نوع Return Value
- نوع مورد انتظار
- نام عملیات موردنیاز
- دلیل ناسازگاری Interface

برای استخراج نام واقعی Type، می‌توان از Reflection استفاده کرد، مشروط بر اینکه امکانات استانداردشده و API پیاده‌سازی موردنظر در دسترس باشند.

### **تولید Diagnostic وابسته به Value**

گاهی مشکل نه در Type، بلکه در مقدار یک Template Parameter است.

برای مثال، ممکن است یک کتابخانه فقط مقادیر توان دو را قبول کند.

```cpp
#include <cstddef>

constexpr bool is_power_of_two(std::size_t value) {
    return value != 0 &&
           (value & (value - 1)) == 0;
}

template <std::size_t Alignment>
struct AlignedStorage {
    static_assert(
        is_power_of_two(Alignment),
        "Alignment must be a non-zero power of two"
    );

    alignas(Alignment) char storage[Alignment];
};
```

در این مثال، پیام ثابت است؛ اما شرط به Value یک Template Parameter وابسته است.

با قابلیت جدید می‌توان مقدار نامعتبر را نیز به پیام اضافه کرد.

برای این منظور می‌توان از همان الگوی Compile-time Integer Formatting استفاده کرد:

```cpp
template <std::size_t Alignment>
struct AlignedStorage {
    static_assert(
        is_power_of_two(Alignment),
        make_size_message(Alignment, 16)
    );

    alignas(Alignment) char storage[Alignment];
};
```

این مثال از نظر ساختاری نشان می‌دهد که Message Builder می‌تواند اطلاعات Value-dependent را دریافت کند؛ اما متن `make_size_message` در این نمونه صرفاً یک قالب نمایشی برای گزارش مقدار است و عبارت `Expected: 16` الزام واقعی الگوریتم نیست.

در پیاده‌سازی واقعی باید پیام متناسب با محدودیت موردنظر طراحی شود.

### **تولید پیام وابسته به Type و Value**

در موارد پیشرفته‌تر، می‌توان Type و Value را به‌صورت هم‌زمان در Diagnostic استفاده کرد.

برای مثال، یک کتابخانه ممکن است فقط Typeهایی را بپذیرد که اندازه آن‌ها با یک مقدار مشخص مطابقت داشته باشد.

```cpp
template <typename T, std::size_t Expected>
struct TypeSizeValidator {
    static_assert(
        sizeof(T) == Expected,
        make_size_message(sizeof(T), Expected)
    );
};
```

در این مثال:

- `T` نوع داده مورد بررسی است.
- `Expected` مقدار مورد انتظار است.
- `sizeof(T)` مقدار واقعی را محاسبه می‌کند.
- Message Builder اختلاف بین مقدار واقعی و مورد انتظار را نمایش می‌دهد.

برای تولید نام واقعی `T` نیز می‌توان در آینده از Reflection کمک گرفت.

این الگو در کتابخانه‌های Serialization، Memory Management، SIMD و Low-level Programming کاربرد زیادی دارد.

## **طراحی کتابخانه‌های Diagnostic**

### **جداسازی منطق تولید پیام**

در یک کتابخانه حرفه‌ای بهتر است تولید Diagnostic در بخش مستقلی از کد قرار بگیرد.

برای مثال، به‌جای تکرار تبدیل عدد به String در تمام Templateها، می‌توان یک مجموعه Utility ایجاد کرد:

```cpp
namespace diagnostics {

template <typename T>
constexpr auto make_type_error();

constexpr auto make_index_error(
    std::size_t index,
    std::size_t count
);

constexpr auto make_size_error(
    std::size_t actual,
    std::size_t expected
);

}
```

این ساختار چند مزیت دارد:

- کاهش تکرار کد
- یکپارچگی پیام‌های خطا
- ساده‌تر شدن نگهداری کتابخانه
- امکان استفاده مجدد از Message Builderها
- جداسازی Validation Logic از Diagnostic Formatting

### **طراحی Fixed-size String**

یکی از الگوهای مفید برای این کار، پیاده‌سازی یک Fixed-size String Type است.

چنین Typeای می‌تواند قابلیت‌های زیر را داشته باشد:

- ذخیره String در `std::array`
- نگهداری طول واقعی متن
- Concatenation در زمان کامپایل
- تبدیل Integer به String
- اضافه کردن Prefix و Suffix
- تولید خروجی مناسب برای `static_assert`

نمونه ساده:

```cpp
#include <array>
#include <cstddef>

template <std::size_t N>
struct FixedString {
    char value[N]{};

    constexpr FixedString(const char (&text)[N]) {
        for (std::size_t i = 0; i < N; ++i) {
            value[i] = text[i];
        }
    }

    constexpr std::size_t size() const {
        return N - 1;
    }

    constexpr const char* data() const {
        return value;
    }
};

template <std::size_t N>
FixedString(const char (&)[N]) -> FixedString<N>;

constexpr FixedString message{"Unsupported operation"};

static_assert(
    sizeof(int) == 4,
    message
);
```

این الگو می‌تواند پایه‌ای برای توسعه یک Compile-time String Library باشد.

توجه کنید که این پیاده‌سازی فقط یک String ثابت را ذخیره می‌کند و هنوز قابلیت Concatenation یا تبدیل عدد ندارد.

### **مدیریت هزینه Compile-time**

تولید پیام‌های پیچیده می‌تواند هزینه Constant Evaluation را افزایش دهد.

در کتابخانه‌هایی که تعداد زیادی Template Instantiation دارند، این هزینه ممکن است قابل‌توجه باشد.

برای جلوگیری از افزایش غیرضروری زمان کامپایل، توصیه می‌شود:

- پیام‌ها فقط در صورت نیاز تولید شوند.
- از محاسبات تکراری اجتناب شود.
- Message Builderها ساده و قابل‌پیش‌بینی باشند.
- از Recursive Metaprogramming غیرضروری اجتناب شود.
- ظرفیت Stringها تا حد امکان دقیق انتخاب شود.
- اطلاعات غیرضروری در Diagnostic قرار نگیرند.

P2741R3 به موضوع Recursion نیز اشاره می‌کند. اگر تولید پیام به زنجیره‌ای از `static_assert`های تو‌در‌تو وابسته باشد، ممکن است محدودیت‌های پیاده‌سازی Compiler مانع تکمیل ارزیابی شوند.

بنابراین، تولید پیام باید از نظر عمق محاسباتی نیز کنترل شود.

## **خطاهای رایج و نکات مهم**

### **اشتباه در پیاده‌سازی Message Object**

یکی از اشتباهات رایج این است که تصور شود هر Object دارای `size()` و `data()` برای `static_assert` مناسب است.

در واقع، این دو متد باید در شرایط لازم قابلیت Constant Evaluation داشته باشند و داده‌های مورد اشاره نیز باید در زمان ارزیابی معتبر باشند.

برای مثال، استفاده از حافظه‌ای که فقط در Runtime معتبر است، نمی‌تواند یک Diagnostic Message معتبر تولید کند.

### **اشتباه در محاسبه طول پیام**

مقدار `size()` باید طول واقعی پیام را بر اساس Code Unitها مشخص کند.

اگر طول بیشتر از محدوده داده‌های معتبر باشد، استخراج پیام با مشکل مواجه خواهد شد.

همچنین نباید فرض کرد که `size()` باید شامل Null Terminator باشد؛ این مقدار باید دقیقاً طول متنی باشد که قرار است به‌عنوان پیام استخراج شود.

### **استفاده از تابع Runtime**

تابعی که به منابع Runtime وابسته است، گزینه مناسبی برای تولید پیام نیست.

برای مثال، استفاده از موارد زیر معمولاً با محدودیت‌های این قابلیت سازگار نیست:

- `std::cin`
- فایل‌های Runtime
- حافظه پویا با شرایط غیرمجاز در Constant Evaluation
- اطلاعات دریافتی از شبکه
- داده‌های وابسته به وضعیت اجرای برنامه

بهتر است تمام داده‌های موردنیاز از Template Parameters، Constant Expressions یا Compile-time Computation به دست آیند.

### **انتظار یکسان از خروجی Compilerها**

استاندارد توصیه می‌کند که Diagnostic نهایی شامل متن پیام باشد، اما قالب دقیق خروجی و نحوه نمایش آن الزاماً بین Compilerها یکسان نیست.

بنابراین، نباید از متن کامل Diagnostic به‌عنوان یک Interface قابل‌اتکا در ابزارهای خودکار استفاده کرد.

### **استفاده از پیام‌های بیش از حد طولانی**

پیام‌های طولانی ممکن است تشخیص علت اصلی خطا را دشوار کنند.

بهتر است Diagnostic شامل اطلاعاتی باشد که مستقیماً به رفع مشکل کمک می‌کنند.

برای مثال، نمایش مقدار واقعی و مقدار مورد انتظار معمولاً از یک توضیح چندخطی و عمومی مفیدتر است.

### **استفاده نادرست از static_assert برای Runtime Validation**

این قابلیت همچنان محدود به Compile-time است.

برای اعتبارسنجی مقادیر Runtime باید از روش‌هایی مانند Exception، Error Code یا `std::expected` استفاده کرد.

به‌کارگیری `static_assert` برای بررسی مقادیری که فقط هنگام اجرای برنامه مشخص می‌شوند، از نظر طراحی صحیح نیست.

## **بررسی Feature Test Macro و سازگاری Compilerها**

### **تشخیص پشتیبانی استاندارد**

برای بررسی پشتیبانی از پیام‌های User-generated در ++C26 می‌توان از Feature Test Macro زیر استفاده کرد:

```cpp
#if defined(__cpp_static_assert) && \
    __cpp_static_assert >= 202306L

#define HAS_USER_GENERATED_STATIC_ASSERT 1

#else

#define HAS_USER_GENERATED_STATIC_ASSERT 0

#endif
```

مقدار مربوط به این قابلیت به شکل زیر است:

| Feature Test Macro    | مقدار     | استاندارد |
| --------------------- | --------- | --------- |
| `__cpp_static_assert` | `200410L` | ++C11     |
| `__cpp_static_assert` | `201411L` | ++C17     |
| `__cpp_static_assert` | `202306L` | ++C26     |

مقدار `202306L` نشان‌دهنده پشتیبانی از User-generated Diagnostic Messages است. [جدول Feature Test Macros](https://en.cppreference.com/cpp/feature_test_?utm_source=chatgpt.com).

### **بررسی وضعیت پیاده‌سازی**

ازآنجاکه پشتیبانی از امکانات جدید زبان ممکن است در نسخه‌های مختلف Compilerها و Standard Libraryها متفاوت باشد، بهتر است قابلیت موردنظر مستقیماً آزمایش شود.

در زمان استفاده از این قابلیت به موارد زیر توجه کنید:

- فعال بودن حالت استاندارد ++C26
- مقدار Feature Test Macro
- پشتیبانی واقعی Compiler از P2741R3
- پشتیبانی کتابخانه مورد استفاده از Constant Evaluation موردنیاز
- تفاوت بین پشتیبانی Compiler و امکانات Standard Library

برای بررسی تغییرات پیاده‌سازی می‌توانید منابع زیر را دنبال کنید:

- [پیاده‌سازی P2741R3 در Clang](https://reviews.llvm.org/D154290?utm_source=chatgpt.com)
- [پیاده‌سازی P2741R3 در GCC](https://gcc.gnu.org/pipermail/gcc-bugs/2023-November/843321.html?utm_source=chatgpt.com)
- [مستندات static_assert در cppreference](https://en.cppreference.com/cpp/language/static_assert?utm_source=chatgpt.com)

## **مقایسه روش قدیمی و مدل جدید**

| ویژگی                             | روش سنتی                 | مدل جدید ++C26                     |
| --------------------------------- | ------------------------ | ---------------------------------- |
| پیام String Literal               | پشتیبانی                 | پشتیبانی                           |
| پیام تولیدشده در Compile-time     | پشتیبانی مستقیم ندارد    | پشتیبانی                           |
| استفاده از `std::string_view`     | پشتیبانی مستقیم ندارد    | پشتیبانی                           |
| Custom Message Type               | پشتیبانی ندارد           | پشتیبانی                           |
| نمایش مقادیر Template Parameters  | به‌صورت مستقیم ممکن نیست | امکان‌پذیر                         |
| تبدیل عدد به متن                  | نیازمند راهکار جایگزین   | امکان‌پذیر با Compile-time Builder |
| نیاز به Constant Evaluation پیام  | ندارد                    | در صورت شکست Assertion لازم است    |
| پشتیبانی مستقیم از Runtime String | ندارد                    | ندارد                              |

## **کاربردهای پیشنهادی در پروژه‌های حرفه‌ای**

### **کتابخانه‌های Generic**

در کتابخانه‌هایی که از Templateهای پیچیده استفاده می‌کنند، این قابلیت می‌تواند اطلاعات بیشتری درباره علت شکست یک Constraint یا Validation ارائه دهد.

برای مثال، می‌توان اندازه Type، مقدار Template Parameter یا محدوده مجاز را در پیام قرار داد.

### **کتابخانه‌های Serialization**

در کتابخانه‌های Serialization، اعتبارسنجی Typeها و ساختار داده‌ها اهمیت زیادی دارد.

پیام‌های تولیدشده در زمان کامپایل می‌توانند اطلاعاتی درباره Typeهای ناسازگار، عملیات پشتیبانی‌نشده یا محدودیت‌های ساختاری ارائه دهند.

### **کتابخانه‌های Compile-time Parsing**

کتابخانه‌هایی که در زمان کامپایل String، Expression یا Configuration را Parse می‌کنند، از مهم‌ترین استفاده‌کنندگان این قابلیت هستند.

برای مثال، در یک Compile-time Regex Engine می‌توان اطلاعاتی درباره الگوی نامعتبر و محل مشکل ارائه کرد.

این کاربرد از جمله موارد انگیزه‌بخش مطرح‌شده در P2741R3 است.

### **کتابخانه‌های Code Generation**

در ابزارهای تولید کد، اعتبارسنجی ورودی‌ها و ساختارهای Compile-time اهمیت زیادی دارد.

استفاده از پیام‌های وابسته به داده می‌تواند عیب‌یابی DSLها و Code Generatorها را ساده‌تر کند.

### **سیستم‌های Low-level و Embedded**

در پروژه‌های Embedded، محدودیت حافظه و اندازه Typeها اهمیت زیادی دارد.

می‌توان هنگام بررسی Alignment، اندازه ساختارها و محدودیت‌های حافظه، مقادیر واقعی را در Diagnostic نمایش داد.

## **پیشنهاد استانداردسازی P2741R3**

### **معرفی سند و هدف آن**

سند [P2741R3 – User-generated static_assert messages](https://isocpp.org/files/papers/P2741R3.pdf?utm_source=chatgpt.com#page=1) توسط Corentin Jabot تهیه شده و در تاریخ ۱۶ ژوئن ۲۰۲۳ منتشر شده است.

هدف اصلی آن، امکان استفاده از String-like Objects تولیدشده توسط کاربر به‌عنوان پیام دوم `static_assert` بود.

این پیشنهاد در نشست Varna سال ۲۰۲۳ انتخاب و وارد Working Draft استاندارد ++C26 شد.

### **تصمیم‌های مهم طراحی**

مهم‌ترین تصمیم‌های این پیشنهاد عبارت‌اند از:

- محدود نکردن پیام به Type مشخصی از Standard Library
- تعریف Interface مبتنی بر `size()` و `data()`
- استفاده از Constant Evaluation برای استخراج پیام
- پشتیبانی از Custom String Types
- عدم معرفی Formatting API جدید
- عدم وابستگی قابلیت به Reflection
- عدم پشتیبانی از Non-contiguous Ranges
- محدود کردن Character Typeهای قابل استفاده به مدل پیشنهادی

### **ارتباط با پیشنهادهای دیگر**

این قابلیت بخشی از مسیر گسترده‌تر بهبود Compile-time Diagnostics در ++C است.

چند پیشنهاد مرتبط عبارت‌اند از:

| پیشنهاد | موضوع                                                 |
| ------- | ----------------------------------------------------- |
| P2741R3 | پیام‌های تولیدشده برای `static_assert`                |
| P2758   | تولید پیام‌های تشخیصی در زمان کامپایل                 |
| P3423   | گسترش پیام‌های User-generated به سایر سازوکارهای زبان |

نکته مهم این است که P2758 پس از پذیرفته شدن P2741R3، بخش مربوط به پیام‌های User-generated در `static_assert` را کنار گذاشت و روی امکانات دیگر متمرکز شد. [سند P2758R5](https://www.open-std.org/jtc1/SC22/wg21/docs/papers/2025/p2758r5.html?utm_source=chatgpt.com).

همچنین P3423 به گسترش این مدل برای Attributeهایی مانند `[[nodiscard]]` و `[[deprecated]]` و پیام‌های `= delete` می‌پردازد؛ اما نباید پیشنهاد آن را بخشی از قابلیت استانداردشده P2741R3 دانست. [سند P3423R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3423r1.html?utm_source=chatgpt.com).

## **جمع‌بندی**

قابلیت User-generated `static_assert` Messages در ++C26 یکی از تغییرات مهم برای توسعه‌دهندگان کتابخانه‌های Generic و Metaprogramming است.

مهم‌ترین دستاورد آن، حذف محدودیت پیام‌های ثابت و امکان استفاده از Compile-time Generated Strings به‌عنوان Diagnostic Message است.

با این قابلیت می‌توان اطلاعاتی مانند اندازه واقعی Type، مقادیر Template Parameters، Index نامعتبر و سایر داده‌های محاسبه‌شده در زمان کامپایل را مستقیماً در پیام خطا قرار داد.

بااین‌حال، چند نکته اساسی باید همواره در نظر گرفته شوند:

- پیام باید Interface مبتنی بر `size()` و `data()` را ارائه کند.
- داده‌های پیام در زمان شکست Assertion باید شرایط Constant Evaluation را رعایت کنند.
- این قابلیت خودش ابزار String Formatting معرفی نمی‌کند.
- `std::format` صرفاً به دلیل معرفی P2741R3 به یک Compile-time Formatting API تبدیل نمی‌شود.
- پیام‌های تولیدشده باید از نظر Encoding و Storage معتبر باشند.
- قالب نهایی Diagnostic به پیاده‌سازی Compiler نیز وابسته است.

از دیدگاه طراحی نرم‌افزار، بهترین استفاده از این قابلیت زمانی است که Compile-time Validation با یک Diagnostic دقیق و قابل‌فهم همراه شود.

به‌خصوص در کتابخانه‌هایی که از Template، Concepts، Reflection و Compile-time Computation استفاده می‌کنند، این امکان می‌تواند تجربه توسعه‌دهندگان را به شکل محسوسی بهبود دهد.

در نهایت، P2741R3 یک ابزار جدید برای ساخت پیام نیست؛ بلکه یک قابلیت زبانی است که به ابزارهای موجود اجازه می‌دهد خروجی تولیدشده در زمان کامپایل را مستقیماً به پیام `static_assert` تبدیل کنند.

## **منابع و مراجع**

- **مقاله اصلی استانداردسازی:** [P2741R3 – User-generated static_assert messages](https://isocpp.org/files/papers/P2741R3.pdf?utm_source=chatgpt.com#page=1)
- **مستندات دستور زبان:** [cppreference – static_assert declaration](https://en.cppreference.com/cpp/language/static_assert?utm_source=chatgpt.com)
- **Feature Test Macros:** [cppreference – Feature testing](https://en.cppreference.com/cpp/feature_test_?utm_source=chatgpt.com)
- **مقاله مرتبط با Compile-time Diagnostics:** [P2758R1 – Emitting messages at compile time](https://open-std.org/JTC1/SC22/WG21/docs/papers/2023/p2758r1.html?utm_source=chatgpt.com)
- **پیشنهاد گسترش پیام‌های تولیدشده:** [P3423R1 – Extending User-Generated Diagnostic Messages](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3423r1.html?utm_source=chatgpt.com)
- **پیاده‌سازی در GCC:** [GCC implementation discussion](https://gcc.gnu.org/pipermail/gcc-bugs/2023-November/843321.html?utm_source=chatgpt.com)
- **پیاده‌سازی در Clang:** [Clang implementation review](https://reviews.llvm.org/D154290?utm_source=chatgpt.com)

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>