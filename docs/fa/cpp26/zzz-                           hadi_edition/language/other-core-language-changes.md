<div align="center">

[🇺🇸 English](../../en/cpp26/other-core-language-changes.md) | [🇮🇷 فارسی](./other-core-language-changes.md)

</div>

---

# **سایر تغییرات بنیادی زبان در ++C26**

## **مقدمه**

استاندارد ++C26 علاوه بر قابلیت‌های بزرگ و شناخته‌شده‌ای مانند Reflection، Contracts و تغییرات مرتبط با Concurrency، مجموعه‌ای از اصلاحات کوچک‌تر اما مهم را نیز در هسته زبان (Core Language) معرفی می‌کند.

این تغییرات در نگاه اول ممکن است ساده یا حتی جزئی به نظر برسند، اما بسیاری از آن‌ها با هدف حذف رفتارهای منسوخ‌شده، کاهش ابهام در قواعد زبان، جلوگیری از Undefined Behavior، بهبود قابلیت تشخیص خطاهای برنامه‌نویسی و هماهنگ‌سازی رفتار کامپایلرها طراحی شده‌اند.

اهمیت این اصلاحات برای توسعه‌دهندگان حرفه‌ای در این است که بعضی از کدهایی که در نسخه‌های قدیمی‌تر ++C معتبر بوده‌اند، در ++C26 دیگر معتبر نیستند یا معنای دقیق‌تری پیدا می‌کنند. همچنین برخی از تغییرات، قواعد موجود را شفاف‌تر می‌کنند بدون آنکه قابلیت جدیدی در اختیار برنامه‌نویس قرار دهند.

در این مستند، تغییرات موردنظر در چند حوزه بررسی می‌شوند:

- اصلاح قواعد مربوط به Enumeration و Array
- شفاف‌سازی Aggregate Initialization و Initialization در Static Storage
- اصلاح Lexing و Preprocessing
- تغییرات معنایی در Using-declarator و Contracts
- پیامدهای مهاجرت پروژه‌های قدیمی به ++C26

نکته مهم این است که همه تغییرات این مجموعه از یک جنس نیستند. برخی حذف قابلیت‌های Deprecated هستند، برخی اصلاحات قواعد استاندارد محسوب می‌شوند و برخی نیز به زیرسیستم‌های جدید زبان، مانند Contracts و Reflection، وابسته‌اند.

## **تغییرات مربوط به Enumeration و Array**

### **حذف تبدیل حسابی منسوخ‌شده در Enumeration**

پیشنهاد استانداردسازی: P2864R2 — Remove Deprecated Arithmetic Conversion on Enumerations From C++26

یکی از تغییرات ++C26 حذف تبدیل‌های حسابی منسوخ‌شده مربوط به Enumeration است. این قابلیت از مدت‌ها قبل در زبان وجود داشت، اما از ++C20 منسوخ (Deprecated) شده بود و اکنون با هدف ساده‌سازی قواعد تبدیل نوع حذف می‌شود.

#### **مشکل تبدیل ضمنی Enumeration**

در ++C، دو نوع اصلی Enumeration وجود دارد:

- Unscoped Enumeration که با `enum` تعریف می‌شود.
- Scoped Enumeration که با `enum class` تعریف می‌شود.

نوع `enum class` از ابتدا تبدیل ضمنی به انواع عددی را نمی‌پذیرفت؛ اما Unscoped Enumeration در شرایط مشخصی می‌تواند به نوع عددی تبدیل شود.

برای مثال، کد زیر در نسخه‌های قدیمی‌تر زبان معتبر بود:

```cpp
enum Color {
    Red,
    Green,
    Blue
};

enum Status {
    Success,
    Failure
};

int main() {
    Color color = Red;
    Status status = Success;

    int result = color + 10;

    bool comparison = color == status;

    return result;
}
```

مشکل اصلی این رفتار آن است که دو Enumeration مستقل، حتی اگر از نظر مفهومی هیچ ارتباطی نداشته باشند، ممکن است در برخی عملیات حسابی یا مقایسه‌ای با یکدیگر ترکیب شوند.

برای مثال، ترکیب مقدار `Color` با `Status` معمولاً از نظر معنایی منطقی نیست، اما قواعد تبدیل ضمنی قدیمی می‌توانستند چنین عملیاتی را مجاز کنند.

#### **تغییرات در ++C26**

بر اساس P2864R2، عملیات حسابی و Conditional Expressionهایی که به تبدیل منسوخ‌شده Enumeration وابسته هستند، دیگر معتبر نخواهند بود.

برای مثال:

```cpp
enum First {
    A
};

enum Second {
    B
};

int main() {
    auto x = A + B;       // Error in C++26
    auto y = A + 10;      // Error in C++26
    auto z = A + 3.14;    // Error in C++26
}
```

در این مثال‌ها، کامپایلر دیگر اجازه نمی‌دهد مقادیر Enumerationهای متفاوت یا ترکیب Enumeration و Floating-point Type از طریق تبدیل حسابی منسوخ‌شده با یکدیگر استفاده شوند.

این تغییر شامل Conditional Expressionهایی نیز می‌شود که برای تعیین نوع نتیجه به همان تبدیل‌های قدیمی وابسته‌اند.

#### **روش صحیح برای عملیات عددی**

اگر واقعاً به مقدار عددی یک Unscoped Enumeration نیاز دارید، باید تبدیل موردنظر را به‌صورت صریح انجام دهید.

روش پیشنهادی استفاده از `static_cast` است:

```cpp
enum Color {
    Red = 1,
    Green = 2,
    Blue = 3
};

int main() {
    Color color = Red;

    int numericValue = static_cast<int>(color);

    int result = numericValue + 10;

    return result;
}
```

همچنین در شرایطی که نوع عددی دقیق موردنیاز نیست و Enumeration دارای تبدیل عددی معتبر است، استفاده از Unary Plus می‌تواند باعث Integer Promotion شود:

```cpp
enum Color {
    Red = 1,
    Green = 2,
    Blue = 3
};

int main() {
    Color color = Red;

    int numericValue = +color;

    return numericValue;
}
```

البته `static_cast` معمولاً خواناتر است و در کدهای حرفه‌ای، به‌خصوص هنگام تبدیل میان انواع مختلف، انتخاب مناسب‌تری محسوب می‌شود.

#### **کاربرد و ملاحظات طراحی**

این تغییر برای پروژه‌هایی اهمیت دارد که از Enumeration به‌عنوان یک Type مستقل برای نمایش وضعیت‌ها، دسته‌بندی‌ها، تنظیمات و مقادیر محدود استفاده می‌کنند.

توصیه‌های عملی عبارت‌اند از:

- برای Enumerationهایی که نباید به‌صورت ضمنی با اعداد ترکیب شوند، از `enum class` استفاده کنید.
- برای عملیات عددی، تبدیل نوع را به‌صورت صریح انجام دهید.
- از ترکیب مستقیم مقادیر Enumerationهای نامرتبط خودداری کنید.
- اگر عملیات حسابی روی Enumeration بخشی از طراحی API است، آن را با Overload کردن Operatorهای مناسب و تعیین قواعد مشخص پیاده‌سازی کنید.

**نکته:** حذف این تبدیل‌ها به معنای حذف Unscoped Enumeration یا حذف Integer Promotionهای مجاز آن نیست. هدف، حذف مسیرهای حسابی منسوخ‌شده و مبهم است، نه از بین بردن تمام تبدیل‌های عددی مرتبط با Enumeration.

منبع اصلی: [P2864R2 — Remove Deprecated Arithmetic Conversion on Enumerations](https://wg21.link/P2864R2?utm_source=chatgpt.com).

### **حذف مقایسه‌های منسوخ‌شده Array**

پیشنهاد استانداردسازی: P2865R6 — Remove Deprecated Array Comparisons from C++26

یکی دیگر از تغییرات مهم ++C26 مربوط به مقایسه مستقیم Arrayها است.

در ++C، آرایه‌های داخلی (Built-in Arrays) در بسیاری از Expressionها به Pointer به اولین عنصر خود تبدیل می‌شوند. این رفتار با نام Array-to-Pointer Decay شناخته می‌شود.

مشکل زمانی ایجاد می‌شود که برنامه‌نویس تصور کند مقایسه دو آرایه با Operatorهایی مانند `==` یا `!=` محتوای آن‌ها را مقایسه می‌کند.

#### **رفتار قدیمی**

برای مثال:

```cpp
int main() {
    int first[] = {1, 2, 3};
    int second[] = {1, 2, 3};

    bool result = first == second;

    return result;
}
```

در این کد، مقایسه به‌صورت مقایسه Pointerها انجام می‌شود، نه مقایسه عناصر آرایه.

بنابراین، حتی اگر محتوای دو آرایه یکسان باشد، نتیجه مقایسه لزوماً `true` نخواهد بود.

در واقع، دو آرایه مستقل معمولاً در دو محل متفاوت از حافظه قرار دارند و Pointerهای حاصل از Array-to-Pointer Decay به دو آدرس متفاوت اشاره می‌کنند.

#### **وضعیت در نسخه‌های مختلف زبان**

مقایسه‌های Array در ++C20 منسوخ شدند. دلیل اصلی این بود که طراحی مقایسه‌ها در ++C20، به‌خصوص با معرفی Spaceship Operator، نیازمند قواعد مشخص‌تری برای جلوگیری از تبدیل‌های ضمنی گمراه‌کننده بود.

استاندارد ++C26 این مقایسه‌های منسوخ‌شده را حذف می‌کند.

بنابراین، کدی که برای مقایسه دو Array به تبدیل ضمنی آن‌ها به Pointer متکی باشد، دیگر نباید به‌عنوان کد قابل‌حمل و معتبر ++C26 در نظر گرفته شود.

#### **مقایسه صحیح محتویات Array**

برای مقایسه محتوای دو Array، روش مناسب استفاده از الگوریتم‌های استاندارد یا Containerهای استاندارد است.

برای مثال، در ++C20 و نسخه‌های جدیدتر می‌توان از `std::ranges::equal` استفاده کرد:

```cpp
#include <array>
#include <ranges>

int main() {
    std::array<int, 3> first{1, 2, 3};
    std::array<int, 3> second{1, 2, 3};

    bool result = std::ranges::equal(first, second);

    return result ? 0 : 1;
}
```

همچنین برای Built-in Arrayها می‌توان از `std::ranges::equal` استفاده کرد:

```cpp
#include <algorithm>
#include <ranges>

int main() {
    int first[] = {1, 2, 3};
    int second[] = {1, 2, 3};

    bool result = std::ranges::equal(first, second);

    return result ? 0 : 1;
}
```

این روش عناصر دو Range را با استفاده از Equality Comparison مقایسه می‌کند.

در پروژه‌هایی که از قبل ++C17 یا نسخه‌های قدیمی‌تر را هدف قرار می‌دهند، `std::equal` نیز گزینه مناسبی است:

```cpp
#include <algorithm>

int main() {
    int first[] = {1, 2, 3};
    int second[] = {1, 2, 3};

    bool result = std::equal(
        std::begin(first),
        std::end(first),
        std::begin(second),
        std::end(second)
    );

    return result ? 0 : 1;
}
```

#### **مقایسه Pointer و مقایسه محتوا**

باید میان دو مفهوم زیر تفاوت قائل شد:

| عملیات                  | مفهوم                                       |
| ----------------------- | ------------------------------------------- |
| Pointer Comparison      | مقایسه آدرس‌ها یا روابط مجاز میان Pointerها |
| Element-wise Comparison | مقایسه مقدار عناصر                          |
| Range Equality          | بررسی برابری عناصر و طول دو Range           |

اگر هدف بررسی یکسان بودن محتوا است، مقایسه Pointerها راه‌حل مناسبی نیست.

همچنین استفاده از `std::memcmp` همیشه جایگزین صحیحی برای مقایسه عناصر نیست؛ زیرا برابری نمایش باینری اشیا لزوماً معادل برابری معنایی آن‌ها نیست. Padding، نمایش داخلی Floating-point و نوع داده عناصر می‌توانند نتیجه را تحت تأثیر قرار دهند.

#### **نکته درباره Null Pointer Constant**

حذف Array Comparison را نباید به‌معنای حذف تمام مقایسه‌های مربوط به Pointerها دانست.

P2865R6 به‌طور مشخص رفتارهای منسوخ‌شده مقایسه Arrayها را هدف قرار می‌دهد و در بررسی تغییرات، مسئله مقایسه با Null Pointer Constant نیز جداگانه مورد توجه قرار گرفته است.

بنابراین، در مهاجرت کدها باید میان Array-to-Pointer Comparison و مقایسه معتبر Pointer با `nullptr` تفاوت قائل شد.

منبع اصلی: [P2865R6 — Remove Deprecated Array Comparisons](https://wg21.link/P2865R6?utm_source=chatgpt.com).

## **تغییرات Initialization و Aggregate Rules**

### **شفاف‌سازی Brace Elision در Aggregate Initialization**

پیشنهاد استانداردسازی: P3106R1 — Clarifying rules for brace elision in aggregate initialization

Aggregate Initialization یکی از مکانیزم‌های مهم زبان ++C برای مقداردهی مستقیم اشیای Aggregate است.

این قابلیت از نسخه‌های اولیه زبان وجود داشته و در ++C11 با گسترش قواعد Aggregate و List Initialization اهمیت بیشتری پیدا کرده است.

یکی از ویژگی‌های آن، امکان حذف برخی Braceهای داخلی هنگام مقداردهی اعضای Aggregate است. این رفتار با نام Brace Elision شناخته می‌شود.

#### **مفهوم Brace Elision**

فرض کنید ساختار زیر را داریم:

```cpp
struct Point {
    int x;
    int y;
};

struct Rectangle {
    Point topLeft;
    Point bottomRight;
};
```

روش صریح مقداردهی به این ساختار به شکل زیر است:

```cpp
int main() {
    Rectangle rectangle{
        {0, 0},
        {100, 100}
    };
}
```

اما ++C اجازه می‌دهد Braceهای داخلی در شرایط مشخصی حذف شوند:

```cpp
int main() {
    Rectangle rectangle{
        0, 0,
        100, 100
    };
}
```

در این حالت، کامپایلر عناصر Initializer List را به‌ترتیب میان Subobjectهای Aggregate توزیع می‌کند.

این رفتار می‌تواند کد را کوتاه‌تر کند، اما در Aggregateهای تو در تو گاهی تشخیص اینکه هر مقدار به کدام Subobject اختصاص می‌یابد دشوار می‌شود.

#### **مشکل قواعد قدیمی**

پیشنهاد P3106R1 برای حل یک ابهام در متن استاندارد ارائه شد که به Core Working Group Issue شماره 2149 مربوط است.

مشکل اصلی به ارتباط میان تعداد عناصر Initializer List، تعداد اعضای Aggregate و تعیین اندازه Arrayهایی با Bound نامشخص مربوط می‌شد.

در بعضی شرایط، قواعد استاندارد به‌گونه‌ای نوشته شده بودند که انگار هر عنصر Initializer List مستقیماً یک عضو Aggregate را مقداردهی می‌کند؛ درحالی‌که با فعال شدن Brace Elision، یک عنصر ظاهری می‌تواند بخشی از مقداردهی Subobjectهای داخلی باشد.

بنابراین، رابطه ساده یک‌به‌یک میان عناصر Initializer List و اعضای سطح بالای Aggregate همیشه برقرار نیست.

#### **مثال مهم با Arrayهای چندبعدی**

کد زیر را در نظر بگیرید:

```cpp
int values[][2] = {
    1, 2,
    3, 4,
    5, 6
};
```

در این مثال، Array بیرونی اندازه مشخصی ندارد و کامپایلر باید اندازه آن را از Initializer تعیین کند.

با توجه به اندازه Array داخلی که برابر با دو عنصر است، مقادیر به این شکل گروه‌بندی می‌شوند:

```cpp
int values[3][2] = {
    {1, 2},
    {3, 4},
    {5, 6}
};
```

در نتیجه، اندازه Array بیرونی برابر با سه خواهد بود.

نکته اصلی P3106R1 این است که قواعد تعیین تعداد عناصر و Brace Elision باید با همین رفتار مورد انتظار و پیاده‌سازی رایج کامپایلرها سازگار باشند.

#### **تغییر در ++C26**

این پیشنهاد با هدف تغییر رفتار طراحی زبان ارائه نشده است؛ بلکه هدف آن شفاف‌سازی و اصلاح متن استاندارد است.

P3106R1 به‌عنوان Defect Report برای اصلاح Core Issue 2149 پذیرفته شد.

در نتیجه، این تغییر از نظر ماهیت بیشتر یک اصلاح در تفسیر قواعد موجود محسوب می‌شود تا یک قابلیت جدید که فقط در ++C26 قابل استفاده باشد.

#### **توصیه‌های عملی**

برای جلوگیری از خطاهای ناشی از Brace Elision، بهتر است در Aggregateهای پیچیده از Braceهای صریح استفاده کنید.

برای مثال:

```cpp
struct Matrix {
    int data[2][2];
};

int main() {
    Matrix matrix{
        {
            {1, 2},
            {3, 4}
        }
    };
}
```

این روش چند مزیت دارد:

- ساختار داده به‌صورت واضح قابل مشاهده است.
- ارتباط میان مقادیر و Subobjectها مشخص است.
- احتمال اشتباه در تغییر ترتیب اعضا کاهش می‌یابد.
- کد برای سایر توسعه‌دهندگان قابل‌فهم‌تر می‌شود.

**نکته:** Brace Elision همچنان یک قابلیت معتبر زبان است و P3106R1 آن را حذف نمی‌کند. این پیشنهاد صرفاً قواعد موجود را دقیق‌تر می‌کند.

منبع اصلی: [P3106R1 — Clarifying rules for brace elision](https://wg21.link/P3106R1?utm_source=chatgpt.com).

### **اختصاص Static Storage به Braced Initializers**

پیشنهاد استانداردسازی: P2752R3 — Static storage for braced initializers

یکی از تغییرات جالب ++C26 مربوط به نحوه ذخیره‌سازی Backing Arrayهای مورد استفاده توسط `std::initializer_list` است.

این تغییر بیشتر بر رفتار پیاده‌سازی و کارایی برنامه تأثیر می‌گذارد و معمولاً نیازی به تغییر کدهای موجود ندارد.

#### **آشنایی با std::initializer_list**

نوع `std::initializer_list<T>` از ++C11 معرفی شد و امکان انتقال مجموعه‌ای از مقادیر به Constructorها و توابع را فراهم کرد.

برای مثال:

```cpp
#include <initializer_list>
#include <vector>

int main() {
    std::vector<int> numbers{1, 2, 3, 4, 5};
}
```

در این مثال، Constructor مربوط به `std::vector` می‌تواند مقادیر ورودی را از طریق `std::initializer_list<int>` دریافت کند.

اما نکته مهم این است که `std::initializer_list` خودش یک Container مالک داده نیست.

در واقع، این نوع معمولاً یک View سبک از یک Array موقت شامل عناصر `const T` است.

#### **نحوه پیاده‌سازی سنتی**

استاندارد، ساخت `std::initializer_list` را به‌صورت مفهومی مشابه ایجاد یک Array موقت تعریف می‌کند.

برای مثال:

```cpp
#include <initializer_list>

void process(std::initializer_list<int> values);

int main() {
    process({1, 2, 3});
}
```

پیاده‌سازی مفهومی این کد تقریباً مشابه کد زیر است:

```cpp
#include <initializer_list>

void process(std::initializer_list<int> values);

int main() {
    const int backingArray[3] = {1, 2, 3};

    process({
        backingArray,
        backingArray + 3
    });
}
```

البته این کد صرفاً برای نمایش مدل مفهومی است و Constructor واقعی `std::initializer_list` عمومی نیست که برنامه‌نویس بتواند مستقیماً آن را با دو Pointer فراخوانی کند.

در مدل سنتی، Backing Array معمولاً طول عمر موقت دارد و طول عمر آن با قواعد Lifetime Extension مدیریت می‌شود.

#### **مشکل کارایی**

فرض کنید یک تابع به شکل زیر تعریف شده باشد:

```cpp
#include <vector>

void process(std::vector<int> values);

int main() {
    process({1, 2, 3, 4, 5});
}
```

در چنین شرایطی، پیاده‌سازی سنتی ممکن است شامل مراحل زیر باشد:

- ایجاد Backing Array برای Initializer List
- مقداردهی عناصر Array
- ساخت Vector و انتقال یا کپی عناصر به حافظه داخلی آن
- پایان Lifetime مربوط به Backing Array

این فرآیند می‌تواند باعث مصرف Stack Space و انجام عملیات اضافی شود.

البته تعداد واقعی Copyها و Moveها به نوع داده، Constructorها و Optimizationهای کامپایلر بستگی دارد.

#### **راهکار ارائه‌شده در P2752R3**

این پیشنهاد امکان قرار گرفتن Backing Array در Static Storage را فراهم می‌کند، مشروط بر اینکه شرایط لازم برای Static Initialization عناصر برقرار باشد.

به‌عبارت دیگر، اگر تمام عناصر Backing Array به‌گونه‌ای مقداردهی شوند که نیازمند Dynamic Initialization نباشند، پیاده‌سازی می‌تواند Array را در Static Storage قرار دهد.

برای مثال:

```cpp
#include <initializer_list>

void process(std::initializer_list<int> values);

void example() {
    process({1, 2, 3, 4, 5});
}
```

در این مثال، عناصر از نوع `int` هستند و مقادیر آن‌ها برای Static Initialization مناسب‌اند.

در نتیجه، امکان استفاده از Backing Array با Static Storage Duration فراهم می‌شود.

#### **محدودیت مهم: Static Storage به معنای Lifetime نامحدود API نیست**

یکی از مهم‌ترین نکات این تغییر، تفاوت میان Storage Duration و Lifetime مورد انتظار در قرارداد یک تابع است.

نباید تصور کرد که هر `std::initializer_list` در ++C26 الزاماً دارای Backing Array با Lifetime نامحدود خواهد بود.

P2752R3 به‌طور مشخص درباره امکان Static Storage برای Backing Arrayهایی صحبت می‌کند که شرایط لازم را دارند.

همچنین این پیشنهاد قرار نیست قراردادهای Lifetime مربوط به `std::initializer_list` را به‌گونه‌ای تغییر دهد که نگهداری Reference یا Iterator پس از پایان Lifetime مجاز شود.

برای مثال:

```cpp
#include <initializer_list>

std::initializer_list<int> saved;

void store(std::initializer_list<int> values) {
    saved = values;
}
```

نگهداری چنین Viewی به‌صورت مستقل از Lifetime داده پشتیبان، طراحی ایمنی نیست و نباید به Static Storage Optimization احتمالی متکی باشد.

#### **ملاحظات مربوط به Mutable Members**

یکی از نکات فنی مورد بررسی در این پیشنهاد، رفتار Memberهایی است که با `mutable` تعریف شده‌اند.

از آنجا که عناصر Backing Array از نوع `const T` هستند، وجود `mutable` در Memberهای یک Class می‌تواند در تحلیل قابلیت قرارگیری Array در حافظه Static و رفتارهای قابل مشاهده برنامه اهمیت داشته باشد.

به همین دلیل، نباید صرفاً بر اساس ثابت بودن مقادیر اولیه نتیجه گرفت که هر نوع داده‌ای بدون محدودیت برای این Optimization مناسب است.

#### **تفاوت با Constexpr**

قرار گرفتن یک Backing Array در Static Storage الزاماً به معنای اجرای عملیات در Compile Time نیست.

این دو مفهوم مستقل هستند:

| مفهوم                   | کاربرد                                                            |
| ----------------------- | ----------------------------------------------------------------- |
| Static Storage Duration | تعیین مدت و محل مفهومی نگهداری شیء                                |
| Constant Initialization | مقداردهی اولیه در مرحله Static Initialization                     |
| Constant Expression     | محدودیت‌های ارزیابی Expression در Compile Time                    |
| Constexpr               | مکانیزم زبان برای تعریف اشیا و توابع قابل ارزیابی در Compile Time |

بنابراین، Static Storage for Braced Initializers را نباید با `constexpr std::initializer_list` یا Compile-time Evaluation یکسان دانست.

#### **چه زمانی اهمیت دارد؟**

این تغییر برای APIهایی که به‌طور گسترده از `std::initializer_list` استفاده می‌کنند اهمیت دارد؛ به‌خصوص در موارد زیر:

- Constructorهای Containerها
- توابعی که مجموعه‌ای از مقادیر ثابت دریافت می‌کنند
- Initializationهای تکرارشونده در مسیرهای حساس به Performance
- برنامه‌های Embedded با محدودیت Stack Space

با این حال، انتخاب `std::initializer_list` باید بر اساس نیاز API انجام شود، نه صرفاً انتظار کاهش هزینه حافظه.

برای مثال، اگر نیاز به Move کردن عناصر غیرقابل‌کپی دارید، `std::initializer_list` معمولاً انتخاب مناسبی نیست؛ زیرا عناصر Backing Array از نوع `const` هستند.

منبع اصلی: [P2752R3 — Static storage for braced initializers](https://wg21.link/P2752R3?utm_source=chatgpt.com).

## **تغییرات Lexing و Preprocessing**

### **حذف Undefined Behavior از فرآیند Lexing**

پیشنهاد استانداردسازی: P2621R3 — UB? In My Lexer?

یکی از اهداف مهم طراحی زبان‌های برنامه‌نویسی، مشخص بودن رفتار کامپایلر هنگام پردازش Source Code است.

در ++C، فرآیند ترجمه (Translation) شامل چند مرحله است که Lexing و Preprocessing از مراحل اولیه و بسیار مهم آن‌ها هستند.

P2621R3 با هدف حذف برخی موارد Undefined Behavior از فرآیند Lexing ارائه شده است.

#### **مشکل Undefined Behavior در Lexing**

در ++C، Undefined Behavior معمولاً به عملیاتی اشاره دارد که استاندارد هیچ محدودیتی برای رفتار پیاده‌سازی در مورد آن تعیین نمی‌کند.

این مفهوم بیشتر در ارتباط با اجرای برنامه شناخته شده است؛ اما یکی از نکات جالب P2621R3 این است که حتی پردازش Source Code نیز در بعضی شرایط می‌توانست به Undefined Behavior منجر شود.

برای مثال، ترکیب Line Splicing با Universal Character Name می‌توانست چنین وضعیتی ایجاد کند.

#### **آشنایی با Translation Phases**

برای درک بهتر این تغییر، باید دو مرحله ابتدایی Translation را بشناسیم.

در مرحله اول، کاراکترهای Source File به Character Set مورد استفاده در ترجمه تبدیل می‌شوند و برخی پردازش‌های اولیه انجام می‌گیرند.

در مرحله دوم، Backslash در انتهای خط، همراه با Newline، باعث اتصال خطوط فیزیکی به یک Logical Source Line می‌شود.

این رفتار با نام Line Splicing شناخته می‌شود.

برای مثال:

```cpp
int value = 10 + \
            20;
```

از دید پردازشگر، این کد تقریباً مشابه کد زیر است:

```cpp
int value = 10 + 20;
```

این تبدیل پیش از Tokenization معمول انجام می‌شود.

#### **Universal Character Name چیست؟**

Universal Character Name یا UCN روشی برای نمایش کاراکترهای Unicode در Source Code است.

برای مثال:

```cpp
int \u03B1 = 10;
```

در این کد، `\u03B1` نمایانگر یک Unicode Code Point است.

اکنون فرض کنید Universal Character Name در نتیجه Line Splicing تشکیل شود:

```cpp
int \u\
03B1 = 10;
```

در این وضعیت، ترکیب خطوط می‌تواند یک UCN معتبر ایجاد کند.

در متن استاندارد قبلی، برخی از این وضعیت‌ها به‌عنوان Undefined Behavior مشخص شده بودند.

#### **مشکل دوم: تشکیل UCN توسط Macro Expansion**

مسئله دیگر زمانی رخ می‌دهد که Token Pasting با Operator یعنی `##` باعث ایجاد دنباله‌ای شود که از نظر قواعد Lexing به UCN تبدیل می‌شود.

برای مثال:

```cpp
#define CONCAT(x, y) x ## y

int main() {
    int value = 0;

    // Illustrative preprocessing example
}
```

در مثال‌های رسمی P2621R3، این موضوع با ترکیب Backslash و دنباله UCN در Macro Expansion بررسی شده است.

مشکل اصلی این است که قواعد Lexing باید به‌طور مشخص تعیین کنند که چنین دنباله‌هایی چگونه پردازش می‌شوند.

#### **راهکار P2621R3**

این پیشنهاد برخی از وضعیت‌هایی را که قبلاً Undefined Behavior محسوب می‌شدند، به‌صورت مشخص تعریف می‌کند یا در صورت نیاز آن‌ها را Ill-formed می‌سازد.

مهم‌ترین موارد عبارت‌اند از:

- مشخص کردن رفتار Universal Character Name تشکیل‌شده از طریق Line Splicing
- مشخص کردن رفتار UCN تشکیل‌شده در نتیجه Token Pasting
- حذف Undefined Behavior مربوط به برخی Source Fileهای ناقص

برای مثال، در مورد UCN تشکیل‌شده از طریق Line Splicing، رفتار معتبر تعریف می‌شود.

همچنین Source File غیرخالی که به Newline ختم نمی‌شود، طبق قواعد جدید طوری پردازش می‌شود که یک Newline اضافی در انتهای آن وجود داشته باشد.

#### **چرا این تغییر مهم است؟**

این اصلاح چند مزیت مهم دارد:

- رفتار Preprocessor قابل‌پیش‌بینی‌تر می‌شود.
- اختلاف رفتار کامپایلرها در بعضی شرایط کاهش می‌یابد.
- استاندارد دیگر برای برخی ورودی‌های Source Code به Undefined Behavior متکی نیست.
- پیاده‌سازی Compiler Frontend ساده‌تر و هماهنگ‌تر می‌شود.

#### **تأثیر بر توسعه‌دهندگان**

بیشتر پروژه‌های معمولی نیازی به تغییر کد ندارند.

بااین‌حال، توسعه‌دهندگان ابزارهای زیر باید به این تغییر توجه کنند:

- Compiler Frontendها
- Preprocessorها
- Source Code Generatorها
- ابزارهای Macro Metaprogramming
- ابزارهای تحلیل و تبدیل Source Code

**نکته:** P2621R3 به معنای حذف تمام Undefined Behaviorهای مربوط به Lexing نیست. این پیشنهاد مجموعه مشخصی از موارد را اصلاح می‌کند و حذف تمام Undefined Behaviorهای زبان همچنان موضوعی گسترده‌تر است.

منبع اصلی: [P2621R3 — UB? In My Lexer?](https://wg21.link/P2621R3?utm_source=chatgpt.com).

### **نامعتبر شدن String Literalهای دارای کاراکتر غیرقابل‌کدگذاری**

پیشنهاد استانداردسازی: P1854R4 — Making non-encodable string literals ill-formed

مدیریت Encoding یکی از موضوعات پیچیده در ++C است.

این زبان امکان استفاده از Character و String Literalهای مختلف را فراهم می‌کند، اما Encoding مورد استفاده برای نمایش کاراکترها به نوع Literal و محیط پیاده‌سازی وابسته است.

P1854R4 با هدف جلوگیری از ابهام در Encoding و مشخص کردن وضعیت کاراکترهای غیرقابل‌نمایش ارائه شده است.

#### **مفهوم Literal Encoding**

در ++C، انواع مختلف String Literal وجود دارند:

| نوع Literal | پیشوند      | نوع Character |
| ----------- | ----------- | ------------- |
| Ordinary    | بدون پیشوند | `char`        |
| UTF-8       | `u8`        | `char8_t`     |
| UTF-16      | `u`         | `char16_t`    |
| UTF-32      | `U`         | `char32_t`    |
| Wide        | `L`         | `wchar_t`     |

برای مثال:

```cpp
const char* ordinary = "Hello";

const char8_t* utf8 = u8"Hello";

const char16_t* utf16 = u"Hello";

const char32_t* utf32 = U"Hello";

const wchar_t* wide = L"Hello";
```

هر نوع Literal دارای قواعد Encoding مشخصی است.

برای نمونه، Ordinary String Literal از Execution Encoding استفاده می‌کند و UTF-8 String Literal از UTF-8 Encoding استفاده می‌کند.

#### **مشکل کاراکترهای غیرقابل‌کدگذاری**

فرض کنید Source Code شامل یک کاراکتر Unicode باشد که در Literal Encoding مورد استفاده قابل نمایش نیست.

در چنین شرایطی، کامپایلر باید بداند که تبدیل آن کاراکتر به Encoding مقصد چگونه انجام می‌شود.

در نسخه‌های قبلی استاندارد، برخی از این موارد در دسته Conditionally-supported قرار می‌گرفتند.

این وضعیت به این معنا بود که پیاده‌سازی می‌توانست پشتیبانی از چنین مواردی را نپذیرد یا رفتار خاصی برای آن‌ها داشته باشد.

در نتیجه، یک Source File ممکن بود روی یک کامپایلر پذیرفته شود، اما روی کامپایلر دیگر با خطا مواجه شود.

#### **تغییر P1854R4**

این پیشنهاد کاراکترهایی را که در Literal Encoding قابل نمایش نیستند، در Character Literalها و String Literalهای مربوط، به‌عنوان موارد Ill-formed مشخص می‌کند.

برای مثال، اگر یک Ordinary String Literal حاوی کاراکتری باشد که در Execution Encoding قابل نمایش نیست، برنامه دیگر نمی‌تواند به پشتیبانی اختیاری کامپایلر متکی باشد.

این موضوع به‌خصوص برای کاراکترهای غیر ASCII اهمیت دارد.

#### **تفاوت Encodingها**

باید توجه داشت که غیرقابل‌کدگذاری بودن یک کاراکتر به معنای نامعتبر بودن آن در تمام String Literalها نیست.

برای مثال، یک کاراکتر Unicode ممکن است در Ordinary String Literal قابل نمایش نباشد، اما در UTF-8 String Literal معتبر باشد.

به همین دلیل، استفاده صحیح از Literal Prefixها اهمیت زیادی دارد.

برای مثال:

```cpp
#include <string_view>

int main() {
    std::u8string_view message = u8"سلام";

    return message.empty();
}
```

این کد از UTF-8 String Literal استفاده می‌کند و برای نگهداری آن از `std::u8string_view` استفاده شده است.

در ++C20، نوع `char8_t` و UTF-8 String Literal با پیشوند `u8` معرفی شدند.

#### **نکته درباره Unicode Escape Sequence**

وجود Escape Sequence به‌تنهایی تضمین نمی‌کند که هر نوع Literal بتواند مقدار موردنظر را نمایش دهد.

برای مثال، این دو مفهوم باید از یکدیگر جدا شوند:

- Encoding یک کاراکتر واقعی در Source File
- مقداردهی Code Unitها با Numeric Escape Sequence

P1854R4 علاوه بر محدودیت‌های مربوط به کاراکترهای غیرقابل‌کدگذاری، محدودیت‌هایی را نیز برای Multi-character Literalها در نظر می‌گیرد تا ابهام بصری ناشی از Graphemeهای تشکیل‌شده از چند Code Point کاهش یابد.

بنابراین، نباید تمام مشکلات Encoding را با جایگزین کردن کاراکترهای واقعی با Escape Sequence حل‌شده فرض کرد.

#### **توصیه‌های عملی**

برای پروژه‌هایی که با متن چندزبانه سروکار دارند:

- Encoding فایل‌های Source Code را به‌صورت یکپارچه روی UTF-8 تنظیم کنید.
- برای داده‌های UTF-8 از `u8` Literal استفاده کنید.
- میان `char`، `char8_t` و `wchar_t` تفاوت قائل شوید.
- Encoding مربوط به ورودی و خروجی برنامه را به‌صورت مستقل مدیریت کنید.
- به Encoding پیش‌فرض سیستم‌عامل یا کامپایلر وابستگی غیرضروری ایجاد نکنید.

**نکته:** UTF-8 بودن Source File به معنای UTF-8 بودن خودکار تمام String Literalهای برنامه نیست. Encoding مربوط به Literal و Encoding مربوط به فایل منبع دو مفهوم مستقل هستند.

منابع:

- [P1854R4 — Making non-encodable string literals ill-formed](https://wg21.link/P1854R4?utm_source=chatgpt.com)
- [C++ String Literals](https://en.cppreference.com/w/cpp/language/string_literal?utm_source=chatgpt.com).

### **معرفی Oxford Variadic Comma**

پیشنهاد استانداردسازی: P3176R1 — The Oxford variadic comma

یکی از تغییرات کوچک اما کاربردی ++C26 مربوط به Syntax توابع Variadic از نوع C-style است.

در ++C، توابع Variadic به توابعی گفته می‌شود که می‌توانند تعداد متغیری از Argumentها را دریافت کنند.

این قابلیت از نسخه‌های اولیه زبان وجود داشته و یکی از کاربردهای شناخته‌شده آن پیاده‌سازی توابعی مانند `printf` است.

#### **Syntax قدیمی**

در برخی نسخه‌های قدیمی ++C، امکان تعریف تابع Variadic بدون Comma پیش از Ellipsis وجود داشت:

```cpp
int printValues(int count...);
```

این Syntax از نظر تاریخی در ++C وجود داشته است، اما با Syntax استاندارد زبان C سازگار نیست.

در زبان C، برای تعریف Variadic Function وجود Comma پیش از Ellipsis الزامی است.

بنابراین، Syntax زیر شکل استاندارد و قابل‌حمل محسوب می‌شود:

```cpp
int printValues(int count, ...);
```

#### **تغییر P3176R1**

این پیشنهاد Syntax مربوط به Ellipsis بدون Comma را Deprecated می‌کند.

بنابراین، کد زیر در ++C26 منسوخ است:

```cpp
int oldStyle(int count...);
```

درحالی‌که کد زیر معتبر و توصیه‌شده است:

```cpp
int modernStyle(int count, ...);
```

همچنین تعریف تابع Variadic بدون هیچ Parameter مشخصی همچنان معتبر است:

```cpp
int logMessage(...);
```

#### **تفاوت با Variadic Templates**

یکی از اشتباهات رایج، تصور این است که این تغییر روی Variadic Templates نیز تأثیر می‌گذارد.

درحالی‌که این دو مکانیزم کاملاً متفاوت هستند.

Variadic Templates در ++C11 معرفی شدند و امکان دریافت مجموعه‌ای از Template Parameterها یا Function Argumentها را فراهم می‌کنند.

برای مثال:

```cpp
template <typename... Args>
void printAll(Args... args) {
    // Process the parameter pack
}
```

در این مثال، Ellipsis بخشی از Syntax مربوط به Parameter Pack است و به Ellipsis مربوط به C-style Variadic Function ارتباطی ندارد.

بنابراین، کدهای Variadic Template تحت تأثیر Deprecation این پیشنهاد قرار نمی‌گیرند.

#### **مقایسه Syntaxها**

| Syntax                               | وضعیت               |
| ------------------------------------ | ------------------- |
| `void f(int, ...);`                  | معتبر               |
| `void f(...);`                       | معتبر               |
| `void f(int...);`                    | Deprecated در ++C26 |
| `template<class... T> void f(T...);` | معتبر               |
| `void f(auto...);`                   | معتبر از ++C20      |

#### **چرا Comma اهمیت دارد؟**

استفاده اجباری از Comma چند مزیت دارد:

- هماهنگی بیشتر با زبان C
- کاهش ابهام در تشخیص Ellipsis
- Syntax یکپارچه‌تر برای Function Declarationها
- آزادسازی فضای نحوی برای توسعه‌های احتمالی آینده

نکته دیگر این است که P3176R1 به‌جای حذف فوری Syntax قدیمی، Deprecation را انتخاب کرده است.

بنابراین، وجود این Syntax در کدهای قدیمی لزوماً به معنای خطای کامپایل نیست، اما بهتر است پیش از حذف کامل آن در نسخه‌های آینده، اصلاح شود.

#### **نکته طراحی**

در کدهای مدرن ++C بهتر است برای طراحی APIهای Variadic از Variadic Templates استفاده کنید، مگر اینکه واقعاً به C-style Variadic Function نیاز داشته باشید.

Variadic Templates مزایایی مانند Type Safety، قابلیت استفاده در Compile Time و امکان Forwarding صحیح Argumentها را فراهم می‌کنند.

برای مثال:

```cpp
#include <utility>

template <typename... Args>
void process(Args&&... args) {
    // Process arguments with perfect forwarding
    (void)sizeof...(args);
}
```

این روش نسبت به C-style Variadic Functionها ایمن‌تر و انعطاف‌پذیرتر است.

منبع اصلی: [P3176R1 — The Oxford variadic comma](https://wg21.link/P3176R1?utm_source=chatgpt.com).

## **سایر تغییرات معنایی زبان**

### **شفافیت انتخابی Using-declaratorها**

پیشنهاد استانداردسازی: P4466R2 — Selectively transparent using-declarators

یکی از تغییرات مرتبط با Reflection در ++C26 به نحوه رفتار `using-declarator`ها هنگام انجام Reflection مربوط می‌شود.

برای درک این تغییر، ابتدا باید نقش `using-declaration` و ارتباط آن با Name Lookup را بررسی کنیم.

#### **آشنایی با Using-declaration**

در ++C، دستور `using` می‌تواند نام یک Entity را از Scope دیگری وارد Scope فعلی کند.

برای مثال:

```cpp
namespace Library {
    void process();
}

namespace Application {
    using Library::process;

    void run() {
        process();
    }
}
```

در این مثال، تابع `process` از Namespace مربوط به `Library` در Scope مربوط به `Application` قابل دسترسی شده است.

این دستور تابع جدیدی ایجاد نمی‌کند؛ بلکه نام تابع موجود را در Scope دیگری قابل استفاده می‌سازد.

#### **مشکل در Reflection**

قابلیت Reflection در ++C26 امکان بررسی اطلاعات ساختاری برنامه را در Compile Time فراهم می‌کند.

این قابلیت با استفاده از Reflection Operator و امکانات موجود در `std::meta` کار می‌کند.

برای مثال:

```cpp
#include <meta>

namespace Library {
    void process();
}

constexpr std::meta::info reflected =
    ^^Library::process;
```

در این مثال، Reflection مربوط به تابع `process` تولید می‌شود.

اما هنگام استفاده از Moduleها، ممکن است یک Library Entity از طریق `using-declaration` در Namespace دیگری Export شود.

در چنین شرایطی، Reflection روی نام Exportشده ممکن است به‌جای Entity اصلی، با خود `using-declarator` مواجه شود.

در نسخه اولیه قواعد Reflection، گرفتن Reflection مستقیم از چنین `using-declarator`هایی مجاز نبود.

این موضوع باعث ایجاد تفاوت میان بعضی الگوهای مبتنی بر `#include` و `import` می‌شد.

#### **راهکار P4466R2**

این پیشنهاد یک استثنای محدود برای Reflection روی `using-declarator`ها ایجاد می‌کند.

طبق این طراحی، اگر نام معرفی‌شده توسط `using-declarator` در همان Namespace یا در Namespaceهای Inline و Unnamed مربوط، بدون نیاز به آن `using-declarator` نیز به Entity اصلی اشاره کند، Reflection می‌تواند به Entity اصلی دسترسی پیدا کند.

برای مثال:

```cpp
namespace Library {
    void process();

    using Library::process;
}

constexpr std::meta::info reflected =
    ^^Library::process;
```

در این مثال، Reflection به تابع اصلی اشاره می‌کند.

همچنین این وضعیت در حضور Inline Namespace نیز می‌تواند معتبر باشد:

```cpp
namespace Library {
    inline namespace Version {
        void process();
    }

    using Version::process;
}

constexpr std::meta::info reflected =
    ^^Library::process;
```

این رفتار به‌خصوص برای Libraryهایی اهمیت دارد که از Inline Namespace برای مدیریت Versioning استفاده می‌کنند.

#### **مواردی که همچنان مجاز نیستند**

شفافیت معرفی‌شده در این پیشنهاد عمومی نیست.

برای مثال، اگر یک Entity از Namespace دیگری وارد Namespace فعلی شود، صرف وجود یک `using-declaration` به معنای امکان Reflection روی آن نیست:

```cpp
namespace Library {
    void process();
}

using Library::process;

// This reflection remains ill-formed under P4466R2.
constexpr std::meta::info reflected = ^^process;
```

همچنین Using-declarationهای مربوط به Base Classها به‌صورت خودکار مشمول این شفافیت نمی‌شوند:

```cpp
struct Base {
    void process();
};

struct Derived : Base {
    using Base::process;
};

// This reflection remains ill-formed.
constexpr std::meta::info reflected = ^^Derived::process;
```

#### **تفاوت Transparency و Entity Identity**

نکته مهم این است که Reflection-transparent بودن یک `using-declarator` به معنای حذف کامل آن از اطلاعات ساختاری برنامه نیست.

در واقع، هدف این است که Reflection مستقیم از نامی که در Scope موردنظر به Entity اصلی اشاره می‌کند، بتواند خود Entity اصلی را شناسایی کند.

بااین‌حال، امکانات ساختاری Reflection ممکن است همچنان بتوانند اطلاعات مربوط به `using-declarator` را از طریق روش‌های مناسب برای پیمایش اعضای Scope مشاهده کنند.

این تفاوت برای توسعه‌دهندگان ابزارهای Code Generation، Library Introspection و Metaprogramming اهمیت زیادی دارد.

#### **کاربردهای عملی**

این تغییر برای موارد زیر مفید است:

- Libraryهایی که از Inline Namespace استفاده می‌کنند.
- Moduleهایی که Entityهای استاندارد یا سفارشی را با `using-declaration` Export می‌کنند.
- ابزارهای Reflection برای بررسی APIها.
- ابزارهای تولید خودکار Binding و Wrapper.
- سیستم‌های Compile-time Introspection.

**نکته:** P4466R2 یک تغییر محدود در تعامل Reflection و Name Lookup است. این پیشنهاد به معنای امکان Reflection آزادانه از تمام `using-declaration`ها نیست.

منبع اصلی: [P4466R2 — Selectively transparent using-declarators](https://wg21.link/P4466R2?utm_source=chatgpt.com).

### **برچسب Always-Enforced برای Contract Evaluation**

پیشنهاد استانداردسازی: P4451R2 — Early Adoption of an Always-Enforced Label

Contracts یکی از قابلیت‌های مهم ++C26 برای بیان و بررسی شروط مرتبط با عملکرد توابع هستند.

هدف Contracts این است که برنامه‌نویس بتواند انتظارات مربوط به ورودی، خروجی و شرایط اجرای یک تابع را در خود Declaration آن بیان کند.

P4451R2 به یکی از مسائل مهم این قابلیت می‌پردازد: چگونه می‌توان تضمین کرد که یک Contract Assertion تحت هیچ تنظیمات Build نادیده گرفته نشود و در صورت نقض، اجرای برنامه متوقف شود؟

#### **آشنایی با Contract Assertions**

در طراحی Contracts، سه مکانیزم اصلی برای تعریف Assertion وجود دارد:

- Precondition برای مشخص کردن شرایط لازم پیش از اجرای تابع
- Postcondition برای مشخص کردن شرایط مورد انتظار پس از اجرای تابع
- `contract_assert` برای بررسی یک شرط در محل مشخصی از بدنه تابع

برای مثال:

```cpp
int divide(int numerator, int denominator)
    pre(denominator != 0)
{
    return numerator / denominator;
}
```

در این مثال، Precondition مشخص می‌کند که مقدار `denominator` نباید صفر باشد.

این قرارداد، بخشی از طراحی API است و مشخص می‌کند فراخواننده تابع چه مسئولیتی دارد.

#### **مشکل Evaluation Semantic**

یکی از ویژگی‌های مهم طراحی Contracts در ++C26 این است که Evaluation Semantic یک Assertion می‌تواند تحت تأثیر تنظیمات پیاده‌سازی و Build قرار بگیرد.

در طراحی پایه Contracts، رفتارهای مختلفی برای بررسی یا مدیریت نقض قرارداد در نظر گرفته شده‌اند.

از جمله:

| Evaluation Semantic | رفتار کلی                               |
| ------------------- | --------------------------------------- |
| `ignore`            | عدم ارزیابی Assertion                   |
| `observe`           | مشاهده نقض قرارداد بدون الزام به توقف   |
| `enforce`           | مدیریت نقض با رفتار خاتمه‌دهنده         |
| `quick_enforce`     | مدیریت سریع‌تر نقض با رفتار خاتمه‌دهنده |

جزئیات دقیق رفتار این Semanticها در استاندارد Contracts مشخص می‌شود.

مشکل این است که اگر انتخاب Semantic صرفاً در سطح Build انجام شود، نویسنده Library نمی‌تواند در خود Source Code مشخص کند که یک Assertion خاص حتماً باید اجرا شود.

برای مثال، یک Precondition امنیتی ممکن است برای صحت عملکرد تابع حیاتی باشد و نادیده گرفتن آن قابل‌قبول نباشد.

#### **راهکار P4451R2**

این پیشنهاد امکان استفاده از یک Label استاندارد برای محدود کردن Evaluation Semantic به رفتارهای خاتمه‌دهنده را معرفی می‌کند.

نام این Label به شکل زیر است:

`std::contracts::controls::enforced`

برای استفاده از آن، Syntax مربوط به Contract Assertion به شکل زیر توسعه پیدا می‌کند:

```cpp
#include <contracts>

int divide(int numerator, int denominator)
    pre<std::contracts::controls::enforced>(
        denominator != 0
    )
{
    return numerator / denominator;
}
```

در این مثال، Precondition با Label مربوط به `enforced` مشخص شده است.

در نتیجه، Assertion نمی‌تواند به‌صورت `ignore` یا `observe` اجرا شود و Evaluation Semantic آن باید از میان Semanticهای خاتمه‌دهنده انتخاب شود.

#### **استفاده در Postcondition**

این Label برای Postcondition نیز قابل استفاده است:

```cpp
#include <contracts>

int calculate(int value)
    pre<std::contracts::controls::enforced>(
        value > 0
    )
    post<std::contracts::controls::enforced>(
        result : result > 0
    )
{
    return value * 2;
}
```

در این مثال، هم شرط ورودی و هم شرط خروجی باید با Semantic خاتمه‌دهنده بررسی شوند.

#### **استفاده در contract_assert**

همچنین می‌توان از این قابلیت برای Assertionهای داخل بدنه تابع استفاده کرد:

```cpp
#include <contracts>

void process(int value) {
    contract_assert<
        std::contracts::controls::enforced
    >(value >= 0);

    // Process the value
}
```

این روش برای بررسی Invariantها و شرایطی که در نقاط مشخصی از اجرای تابع باید برقرار باشند کاربرد دارد.

#### **استفاده از Namespace Alias**

از آنجا که Label از طریق Name Lookup معمولی پیدا می‌شود، استفاده از Namespace Alias نیز امکان‌پذیر است:

```cpp
#include <contracts>

namespace contract_controls =
    std::contracts::controls;

int process(int value)
    pre<contract_controls::enforced>(value > 0)
{
    return value;
}
```

این روش می‌تواند در کدهایی که تعداد زیادی Contract دارند، خوانایی را بهبود دهد.

#### **تفاوت با Enforcement معمولی**

باید توجه داشت که استفاده از `enforced` صرفاً یک پیشنهاد برای کامپایلر نیست.

هدف آن محدود کردن انتخاب Evaluation Semantic است؛ بنابراین، تنظیمات Build نباید بتوانند Assertion علامت‌گذاری‌شده را به حالتی تغییر دهند که امکان ادامه اجرای برنامه پس از نقض آن وجود داشته باشد.

این ویژگی برای قراردادهایی که نقض آن‌ها باید به توقف اجرای برنامه منجر شود، اهمیت زیادی دارد.

#### **محدودیت‌ها و ملاحظات طراحی**

استفاده از Always-Enforced Assertion باید با دقت انجام شود.

چند نکته مهم عبارت‌اند از:

- Assertionهای خاتمه‌دهنده می‌توانند بر قابلیت بازیابی برنامه تأثیر بگذارند.
- بررسی مداوم Contractهای پرهزینه ممکن است Performance را کاهش دهد.
- استفاده بیش‌ازحد از Assertionهای خاتمه‌دهنده می‌تواند رفتار برنامه را در برابر خطاهای قابل‌بازیابی سخت‌گیرانه کند.
- Contractها جایگزین کامل Exception Handling یا Input Validation در مرزهای اعتماد نیستند.
- در APIهای عمومی باید مسئولیت Preconditionها و شرایط نقض قرارداد به‌وضوح مشخص شود.

همچنین، Contracts باید برای بیان شروط منطقی و بررسی آن‌ها استفاده شوند، نه برای اجرای عملیات دارای Side Effect.

**نکته استانداردسازی:** P4451R2 یک توسعه تکمیلی بر پایه Contracts است. این پیشنهاد در نوامبر ۲۰۲۶ با نام نهایی `std::contracts::controls::enforced` بازبینی شد و در مسیر استانداردسازی ++C26 قرار گرفت. برای بررسی وضعیت نهایی آن باید Revision و وضعیت Working Draft مربوط به استاندارد را نیز در نظر گرفت.

منابع:

- [P4451R2 — Early Adoption of an Always-Enforced Label](https://wg21.link/P4451R2?utm_source=chatgpt.com)
- [P3400R5 — Contract Assertion Controls](https://wg21.link/P3400R5?utm_source=chatgpt.com).

### **اصلاح Const-ification در Splice Expressionهای Contract**

پیشنهاد استانداردسازی: P3598R0 — CWG 3158: const-ification of Splice Expressions

یکی از موضوعات پیشرفته در تعامل Reflection و Contracts، نحوه برخورد با متغیرهایی است که در Contract Assertion مورد دسترسی قرار می‌گیرند.

این مسئله به مفهومی به نام Const-ification مربوط می‌شود.

#### **مفهوم Const-ification**

در طراحی Contracts، برای جلوگیری از تغییر ناخواسته وضعیت برنامه هنگام ارزیابی Assertion، قواعدی وجود دارند که در شرایط مشخص نوع متغیرهای خارجی را به‌صورت `const` در نظر می‌گیرند.

برای مثال:

```cpp
void process(int value)
    pre((++value, true))
{
}
```

در این مثال، تلاش برای تغییر متغیر پارامتر در Precondition مجاز نیست.

این محدودیت کمک می‌کند که ارزیابی Contract باعث تغییر وضعیت برنامه نشود.

#### **مشکل Splice Expression**

Reflection در ++C26 امکان ایجاد Expression از طریق Splice Operator را نیز فراهم می‌کند.

این Syntax به شکل زیر است:

```cpp
[: reflection :]
```

برای مثال:

```cpp
#include <meta>

void process(int value)
    pre(([:^^value:] > 0))
{
}
```

در این مثال، Splice Expression از Reflection مربوط به متغیر `value` برای ایجاد یک Expression استفاده می‌کند.

مشکل CWG 3158 این بود که قواعد اولیه Splice Expression به‌طور کامل همان Const-ification مربوط به Id-expressionها را اعمال نمی‌کردند.

#### **نمونه مشکل**

کد زیر تفاوت رفتاری موردنظر را نشان می‌دهد:

```cpp
#include <meta>

void process(int value)
    pre((++value, true))
    pre((++[:^value:], true))
{
}
```

در این مثال، Id-expression مربوط به `value` به‌صورت `const` در نظر گرفته می‌شود و تغییر آن خطا خواهد بود.

اما Splice Expression مربوط به همان متغیر در قواعد اولیه می‌توانست بدون اعمال همان محدودیت عمل کند.

این تفاوت باعث می‌شد Reflection به مسیری برای دور زدن ناخواسته محدودیت‌های مربوط به Const-ification تبدیل شود.

#### **راهکار CWG 3158**

P3598R0 پیشنهاد می‌کند زمانی که Splice Expression در یک Contract Assertion به Reflection مربوط به یک Variable یا Structured Binding اشاره می‌کند، همان قواعد Const-ification مربوط به Id-expression اعمال شوند.

به‌عبارت دیگر، اگر متغیر موردنظر خارج از Contract Assertion تعریف شده باشد، نوع حاصل از Splice Expression نیز باید با اضافه شدن `const` اصلاح شود.

این تغییر باعث می‌شود رفتار دو روش زیر از نظر محدودیت تغییر وضعیت سازگار باشد:

- دسترسی مستقیم از طریق Id-expression
- دسترسی غیرمستقیم از طریق Splice Expression

#### **اهمیت جلوگیری از تغییر وضعیت Containerها**

یکی از کاربردهای مهم این اصلاح، جلوگیری از تغییر ناخواسته وضعیت Containerها در Contract Assertion است.

برای مثال، فرض کنید تابعی به شکل زیر طراحی شده باشد:

```cpp
#include <map>

void process(std::map<int, int>& values, int key)
    pre(values[key] >= 0)
{
}
```

در این مثال، `operator[]` مربوط به `std::map` می‌تواند در صورت نبودن Key، یک Element جدید ایجاد کند.

بنابراین، استفاده از این Expression در Precondition می‌تواند باعث تغییر وضعیت Container شود.

اگر Const-ification به‌درستی اعمال شود، دسترسی تغییردهنده به Container از طریق چنین Assertionی مجاز نخواهد بود.

این موضوع اهمیت زیادی دارد؛ زیرا Contract Assertion باید برای بررسی شرط استفاده شود، نه برای تغییر وضعیت برنامه.

#### **تفاوت با Reflection**

نکته مهم این است که این تغییر به معنای تغییر ماهیت Reflection نیست.

Reflection همچنان اطلاعات مربوط به Entityها را در Compile Time فراهم می‌کند.

اصلاح موردنظر مربوط به Expression حاصل از Splicing است؛ یعنی زمانی که Reflection به یک Expression واقعی در متن Contract تبدیل می‌شود.

بنابراین، نباید Const-ification را با تغییر نوع Reflection Metadata اشتباه گرفت.

#### **محدودیت و نکات کاربردی**

- این اصلاح به Variable و Structured Binding مربوط است.
- هدف آن هماهنگ‌سازی رفتار Splice Expression با Id-expression است.
- Const-ification به‌تنهایی تمام Side Effectهای احتمالی یک Contract را حذف نمی‌کند.
- توابعی که در Assertion فراخوانی می‌شوند نیز باید از نظر Side Effect بررسی شوند.
- استفاده از Reflection نباید به‌عنوان راهی برای دور زدن محدودیت‌های Contract در نظر گرفته شود.

**نکته استانداردسازی:** P3598R0 سندی مرتبط با CWG Issue 3158 است که راه‌حل و اصلاح پیشنهادی را مستند می‌کند. نباید صرفاً به دلیل انتشار این Revision، آن را با یک Feature مستقل و کاملاً جدید Reflection اشتباه گرفت.

منابع:

- [P3598R0 — CWG 3158](https://wg21.link/P3598R0?utm_source=chatgpt.com)
- [P2996 — Reflection for C++26](https://wg21.link/P2996R13?utm_source=chatgpt.com).

## **مهاجرت و سازگاری با نسخه‌های قبلی**

### **بررسی Source Compatibility**

یکی از مهم‌ترین موضوعات هنگام استفاده از ++C26، بررسی کدهایی است که در نسخه‌های قبلی زبان معتبر بوده‌اند اما در نسخه جدید Deprecated یا Ill-formed شده‌اند.

تمام تغییرات بررسی‌شده تأثیر یکسانی بر Source Compatibility ندارند.

برای مثال، حذف Arithmetic Conversionهای Enumeration می‌تواند مستقیماً باعث خطای کامپایل شود؛ درحالی‌که Static Storage for Braced Initializers عمدتاً یک تغییر در نحوه پیاده‌سازی است.

#### **دسته‌بندی تأثیر تغییرات**

| تغییر                                     | نوع تأثیر                          | اقدام پیشنهادی                           |
| ----------------------------------------- | ---------------------------------- | ---------------------------------------- |
| حذف Arithmetic Conversion در Enumeration  | شکستن Source Compatibility         | استفاده از تبدیل صریح                    |
| حذف Array Comparisons                     | شکستن Source Compatibility         | استفاده از Range Algorithms              |
| Brace Elision                             | اصلاح قواعد موجود                  | بررسی Aggregate Initializationهای پیچیده |
| Static Storage برای Initializer List      | عمدتاً تغییر پیاده‌سازی            | بررسی وابستگی‌های Lifetime               |
| حذف UB در Lexing                          | اصلاح رفتار پردازش Source          | بررسی ابزارهای تولید کد                  |
| Non-encodable String Literals             | سخت‌گیرانه‌تر شدن اعتبارسنجی       | بررسی Encoding فایل‌ها                   |
| Oxford Variadic Comma                     | Deprecation                        | افزودن Comma                             |
| Selectively Transparent Using-declarators | توسعه Reflection                   | بررسی کدهای مبتنی بر Modules             |
| Always-Enforced Label                     | توسعه Contracts                    | بررسی طراحی Contractها                   |
| Splice Const-ification                    | اصلاح رفتار Reflection و Contracts | بررسی Assertionهای مبتنی بر Reflection   |

#### **مهاجرت Enumerationها**

در پروژه‌های قدیمی، بهتر است تمام Expressionهایی که از ترکیب مستقیم Enumeration و اعداد یا Enumerationهای متفاوت استفاده می‌کنند بررسی شوند.

برای مثال:

```cpp
enum ErrorCode {
    Success = 0,
    Failure = 1
};

enum Priority {
    Low = 1,
    High = 2
};

int main() {
    ErrorCode error = Failure;

    // Explicit conversion
    int numericError = static_cast<int>(error);

    return numericError;
}
```

اگر عملیات حسابی روی Enumeration در بخش‌های مختلف برنامه تکرار شده است، می‌توان یک تابع تبدیل مشخص برای آن تعریف کرد.

#### **مهاجرت Array Comparisons**

در پروژه‌هایی که از Built-in Array استفاده می‌کنند، باید مقایسه‌های مستقیم Array بررسی شوند.

برای مقایسه محتوای Array، استفاده از `std::ranges::equal` در ++C20 و نسخه‌های جدیدتر توصیه می‌شود.

همچنین اگر هدف مقایسه آدرس باشد، بهتر است Pointer موردنظر به‌صورت صریح و مستقل از Array Comparison مورد استفاده قرار گیرد.

#### **مهاجرت Variadic Functionها**

در پروژه‌های قدیمی، جست‌وجوی Patternهایی مانند موارد زیر مفید است:

```cpp
void log(int count...);
```

و تبدیل آن‌ها به Syntax استاندارد:

```cpp
void log(int count, ...);
```

این تغییر ساده است و معمولاً هیچ تأثیری بر رفتار Runtime ندارد.

#### **مهاجرت String Literalها**

برای پروژه‌های چندزبانه، بررسی موارد زیر اهمیت زیادی دارد:

- Encoding فایل‌های Source Code
- تفاوت میان Ordinary و UTF String Literalها
- استفاده صحیح از `char8_t`
- تبدیل Encoding در مرزهای ورودی و خروجی
- استفاده از Escape Sequenceهای مناسب

بهتر است Encoding فایل‌های پروژه در Build System و Editor به‌صورت یکپارچه مدیریت شود.

### **بررسی Diagnostics و تفاوت کامپایلرها**

یکی از نکات مهم در استفاده از ++C26 این است که پشتیبانی کامپایلرها از قابلیت‌های جدید هم‌زمان و یکسان نیست.

همچنین باید میان موارد زیر تفاوت قائل شد:

- پیاده‌سازی کامل یک Proposal
- پیاده‌سازی ناقص یا Partial
- پشتیبانی در یک Compiler Version خاص
- پذیرش یک Defect Report برای نسخه‌های قبلی
- ارائه Diagnostic برای Syntax منسوخ‌شده

برای مثال، یک کامپایلر ممکن است P2864R2 را پیاده‌سازی کرده باشد، اما هنوز P4466R2 را پشتیبانی نکند.

بنابراین، صرف استفاده از گزینه‌ای مانند `-std=c++26` یا `-std=c++2c` تضمین نمی‌کند که تمام قابلیت‌های استاندارد در دسترس باشند.

#### **تفاوت Deprecation و Error**

یکی از اشتباهات رایج در بررسی Diagnostics این است که هر Warning مربوط به یک Feature منسوخ‌شده به‌عنوان خطای قطعی نسخه جدید در نظر گرفته شود.

درحالی‌که این دو وضعیت متفاوت هستند:

| وضعیت                  | مفهوم                                                  |
| ---------------------- | ------------------------------------------------------ |
| Valid                  | برنامه مطابق استاندارد معتبر است                       |
| Deprecated             | برنامه هنوز معتبر است، اما استفاده از آن توصیه نمی‌شود |
| Ill-formed             | برنامه قواعد زبان را نقض می‌کند                        |
| Undefined Behavior     | استاندارد رفتار مشخصی برای اجرای برنامه تضمین نمی‌کند  |
| Implementation-defined | پیاده‌سازی باید رفتار انتخاب‌شده را مستند کند          |
| Unspecified            | استاندارد یکی از چند رفتار مجاز را مشخص نکرده است      |

برای مثال، Syntax قدیمی C-style Variadic بدون Comma در ++C26 Deprecated است؛ اما Syntax دارای Comma همچنان معتبر است.

در مقابل، عملیات حسابی مبتنی بر Arithmetic Conversionهای حذف‌شده Enumeration دیگر قابل اتکا نیستند.

#### **استفاده از Compiler Feature Matrix**

برای بررسی وضعیت واقعی پشتیبانی می‌توان از منابع زیر استفاده کرد:

- [cppreference — C++26 Compiler Support](https://en.cppreference.com/w/cpp/compiler_support/26?utm_source=chatgpt.com)
- [GCC C++ Status](https://gcc.gnu.org/projects/cxx-status.html?utm_source=chatgpt.com)
- [Clang C++ Status](https://clang.llvm.org/cxx_status.html?utm_source=chatgpt.com)
- [WG21 Paper Index](https://wg21.link/?utm_source=chatgpt.com)

به‌خصوص برای پروژه‌های بزرگ، بهتر است Compiler Version مورد استفاده در CI و نسخه کامپایلر توسعه‌دهندگان به‌صورت مشخص کنترل شود.

#### **فعال کردن Warningها**

برای شناسایی مشکلات احتمالی هنگام مهاجرت، فعال کردن Warningهای مرتبط با Deprecation و Type Conversion مفید است.

برای مثال، در GCC و Clang می‌توان از تنظیمات زیر استفاده کرد:

```bash
g++ -std=c++26 \
    -Wall \
    -Wextra \
    -Wdeprecated \
    -Wconversion \
    -pedantic \
    main.cpp
```

البته نام گزینه‌ها و میزان پوشش Diagnosticها ممکن است میان کامپایلرها متفاوت باشد.

همچنین Warningها جایگزین تست با استاندارد و Compiler Version هدف نیستند.

### **تفاوت Defect Report و Feature جدید ++C26**

یکی از مهم‌ترین نکات برای درک تغییرات ++C26، تشخیص تفاوت میان Defect Report و Language Evolution Proposal است.

این دو مفهوم از نظر هدف و تأثیر بر نسخه‌های قبلی استاندارد متفاوت هستند.

#### **مفهوم Defect Report**

Defect Report یا DR برای اصلاح مشکلی در متن استاندارد منتشرشده ارائه می‌شود.

این مشکلات ممکن است شامل موارد زیر باشند:

- ابهام در متن استاندارد
- تناقض میان دو بخش استاندارد
- توصیف ناقص یک رفتار
- اختلاف میان Intent کمیته و متن استاندارد
- اشکال در قواعد زبان یا Library

در بسیاری از موارد، اصلاحات DR به نسخه‌های قبلی استاندارد نیز اعمال می‌شوند.

برای مثال، اگر یک DR مربوط به ++C11 پذیرفته شود، ممکن است کامپایلرها آن اصلاح را حتی در حالت کامپایل ++C11 نیز اعمال کنند.

به همین دلیل، رفتار واقعی کامپایلر همیشه دقیقاً محدود به متن اولیه نسخه‌ای که با `-std` انتخاب شده است، نیست.

#### **مفهوم Feature Proposal**

در مقابل، Feature Proposal برای اضافه کردن قابلیت جدید یا تغییر تکاملی زبان ارائه می‌شود.

این پیشنهاد ممکن است:

- Syntax جدید معرفی کند.
- رفتار یک Expression را تغییر دهد.
- قابلیت جدیدی به Reflection اضافه کند.
- محدودیت‌های یک مکانیزم موجود را اصلاح کند.
- یک قابلیت Deprecated را حذف کند.

همه Feature Proposalها الزاماً DR نیستند و نباید فرض کرد که تغییرات آن‌ها به نسخه‌های قدیمی استاندارد نیز تعلق دارند.

#### **دسته‌بندی پیشنهادهای بررسی‌شده**

| Proposal | موضوع                                     | ماهیت تغییر           |
| -------- | ----------------------------------------- | --------------------- |
| P2864R2  | حذف Arithmetic Conversion در Enumeration  | حذف قابلیت Deprecated |
| P2865R6  | حذف Array Comparisons                     | حذف قابلیت Deprecated |
| P3106R1  | شفاف‌سازی Brace Elision                   | Defect Report         |
| P2752R3  | Static Storage برای Braced Initializers   | Defect Report         |
| P2621R3  | حذف UB از Lexing                          | اصلاح قواعد زبان      |
| P1854R4  | String Literalهای غیرقابل‌کدگذاری         | Defect Report         |
| P3176R1  | Oxford Variadic Comma                     | Deprecation           |
| P4466R2  | Selectively Transparent Using-declarators | توسعه Reflection      |
| P4451R2  | Always-Enforced Label                     | توسعه Contracts       |
| P3598R0  | Const-ification در Splice Expression      | اصلاح CWG Issue       |

نکته مهم این است که وضعیت نهایی هر Proposal باید بر اساس Revision و Disposition آن در WG21 بررسی شود. صرف انتشار یک Paper به معنای پذیرش قطعی آن در استاندارد نیست.

#### **چرا این تفاوت برای توسعه‌دهندگان مهم است؟**

فرض کنید یک پروژه با Compiler جدید در حالت ++C20 کامپایل می‌شود، اما رفتار آن با انتظار شما از متن اولیه استاندارد ++C20 تفاوت دارد.

یکی از دلایل احتمالی این مسئله، اعمال Defect Reportهای جدید توسط کامپایلر است.

در نتیجه:

- برای بررسی رفتار زبان باید نسخه استاندارد و DRهای اعمال‌شده را بشناسید.
- برای تشخیص قابلیت‌های جدید باید Proposalهای پذیرفته‌شده را بررسی کنید.
- برای سازگاری میان کامپایلرها باید به Compiler Support Matrix توجه کنید.
- برای انتشار Library باید از وابستگی به رفتارهای غیرقابل‌حمل خودداری کنید.

## **توصیه‌های عملی برای پروژه‌های حرفه‌ای**

### **بررسی کدهای موجود پیش از مهاجرت**

برای مهاجرت یک پروژه بزرگ به ++C26، بهتر است ابتدا یک بررسی ایستا روی Source Code انجام شود.

موارد زیر از اولویت بیشتری برخوردار هستند:

- مقایسه مستقیم Built-in Arrayها
- عملیات حسابی روی Enumerationهای متفاوت
- ترکیب Enumeration و Floating-point
- تعریف C-style Variadic Function بدون Comma
- String Literalهای وابسته به Execution Encoding
- استفاده از Reflection در کدهای مبتنی بر Module
- Contract Assertionهای دارای Side Effect
- وابستگی‌های غیرمستقیم به Lifetime مربوط به `std::initializer_list`

### **طراحی تست‌های سازگاری**

بهتر است برای بخش‌های حساس پروژه، تست‌های مستقلی برای نسخه‌های مختلف استاندارد ایجاد شود.

برای مثال:

```bash
# C++20
g++ -std=c++20 -Wall -Wextra main.cpp

# C++23
g++ -std=c++23 -Wall -Wextra main.cpp

# C++26
g++ -std=c++26 -Wall -Wextra main.cpp
```

توجه داشته باشید که گزینه استاندارد در کامپایلرهای مختلف ممکن است نام متفاوتی داشته باشد؛ برای مثال بعضی نسخه‌ها از `-std=c++2c` استفاده می‌کنند.

همچنین باید Compiler Version و میزان پیاده‌سازی قابلیت‌های موردنیاز در CI مشخص باشد.

### **اولویت‌بندی تغییرات**

برای مدیریت بهتر مهاجرت، می‌توان تغییرات را در سه گروه قرار داد:

| اولویت | تغییرات                           | دلیل                                |
| ------ | --------------------------------- | ----------------------------------- |
| بالا   | Enumeration و Array Comparisons   | احتمال ایجاد خطای کامپایل           |
| بالا   | String Encoding و Variadic Syntax | مشکلات سازگاری و Portability        |
| متوسط  | Lexing و Brace Elision            | اصلاح قواعد و بررسی ابزارها         |
| متوسط  | Initializer List Storage          | ملاحظات Performance و Lifetime      |
| تخصصی  | Reflection و Contracts            | وابستگی به قابلیت‌های پیشرفته ++C26 |

این دسته‌بندی صرفاً یک پیشنهاد برای برنامه‌ریزی مهاجرت است و اولویت واقعی باید با توجه به معماری و میزان استفاده پروژه از هر قابلیت تعیین شود.

## **منابع و مستندات استانداردسازی**

برای مطالعه دقیق‌تر تغییرات، بهتر است مستقیماً به Paperهای WG21 مراجعه شود. این اسناد شامل Motivation، Design Considerations، Proposed Wording، Revision History و در برخی موارد Implementation Experience هستند.

| Paper                                                       | عنوان                                                              |
| ----------------------------------------------------------- | ------------------------------------------------------------------ |
| [P2864R2](https://wg21.link/P2864R2?utm_source=chatgpt.com) | Remove Deprecated Arithmetic Conversion on Enumerations From C++26 |
| [P2865R6](https://wg21.link/P2865R6?utm_source=chatgpt.com) | Remove Deprecated Array Comparisons from C++26                     |
| [P3106R1](https://wg21.link/P3106R1?utm_source=chatgpt.com) | Clarifying rules for brace elision in aggregate initialization     |
| [P2752R3](https://wg21.link/P2752R3?utm_source=chatgpt.com) | Static storage for braced initializers                             |
| [P2621R3](https://wg21.link/P2621R3?utm_source=chatgpt.com) | UB? In My Lexer?                                                   |
| [P1854R4](https://wg21.link/P1854R4?utm_source=chatgpt.com) | Making non-encodable string literals ill-formed                    |
| [P3176R1](https://wg21.link/P3176R1?utm_source=chatgpt.com) | The Oxford variadic comma                                          |
| [P4466R2](https://wg21.link/P4466R2?utm_source=chatgpt.com) | Selectively transparent using-declarators                          |
| [P4451R2](https://wg21.link/P4451R2?utm_source=chatgpt.com) | Early Adoption of an Always-Enforced Label                         |
| [P3598R0](https://wg21.link/P3598R0?utm_source=chatgpt.com) | CWG 3158 — const-ification of Splice Expressions                   |

## **جمع‌بندی**

تغییرات بررسی‌شده در این مستند نشان می‌دهند که توسعه ++C26 فقط به اضافه کردن قابلیت‌های بزرگ و جدید محدود نیست؛ بلکه بخش مهمی از تکامل زبان از طریق اصلاح رفتارهای قدیمی، حذف قابلیت‌های منسوخ‌شده و دقیق‌تر کردن قواعد موجود انجام می‌شود.

مهم‌ترین نکاتی که توسعه‌دهندگان باید به خاطر داشته باشند عبارت‌اند از:

- **Enumeration:** تبدیل‌های حسابی منسوخ‌شده حذف می‌شوند و برای عملیات عددی باید از تبدیل صریح استفاده کرد.
- **Array:** مقایسه مستقیم Arrayها دیگر روش قابل‌قبولی برای مقایسه محتوا نیست و باید از الگوریتم‌های استاندارد استفاده شود.
- **Aggregate Initialization:** قواعد Brace Elision شفاف‌تر می‌شوند، بدون آنکه خود این قابلیت حذف شود.
- **Initializer List:** امکان استفاده از Static Storage برای Backing Arrayهای واجد شرایط فراهم می‌شود و می‌تواند به بهبود پیاده‌سازی کمک کند.
- **Lexing:** برخی موارد Undefined Behavior در پردازش Source Code حذف می‌شوند.
- **String Encoding:** استفاده از کاراکترهای غیرقابل‌کدگذاری در Literalهای مربوط، با محدودیت‌های سخت‌گیرانه‌تری مواجه می‌شود.
- **Variadic Functions:** Syntax بدون Comma پیش از Ellipsis منسوخ می‌شود.
- **Reflection:** دسترسی Reflection به برخی Using-declaratorها انعطاف‌پذیرتر می‌شود.
- **Contracts:** قابلیت مشخص کردن Assertionهای Always-Enforced توسعه پیدا می‌کند.
- **Splice Expressions:** قواعد Const-ification با رفتار Id-expressionها هماهنگ‌تر می‌شوند.

در مجموع، این اصلاحات به سمت زبانی قابل‌پیش‌بینی‌تر، سازگارتر و دارای قواعد دقیق‌تر حرکت می‌کنند.

برای توسعه‌دهندگان حرفه‌ای، مهم‌ترین اقدام این است که مهاجرت به ++C26 صرفاً به تغییر Compiler Flag محدود نشود. بررسی Source Compatibility، کنترل Encoding، حذف وابستگی به رفتارهای Deprecated، تست کردن کد با Compilerهای مختلف و بررسی Defect Reportهای پذیرفته‌شده، بخش‌های ضروری این مهاجرت هستند.

++C26 علاوه بر معرفی امکانات جدید، فرصتی برای بازنگری در الگوهای قدیمی برنامه‌نویسی و استفاده از طراحی‌های ایمن‌تر و قابل‌حمل‌تر فراهم می‌کند.

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>