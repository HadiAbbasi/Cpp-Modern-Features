<div align="center">

[🇺🇸 English](../../en/cpp26/template-and-constraint-improvements.md) | [🇮🇷 فارسی](./template-and-constraint-improvements.md)

</div>

---

# **بهبودهای Template و Constraint در ++C26**

## **مقدمه**

استاندارد ++C26 تغییرات مهمی در سیستم Template، مکانیزم Constraints، نحوه تشخیص برتری Overloadها و امکانات مربوط به Variadic Templates ایجاد می‌کند.

بخشی از این تغییرات با هدف افزایش قدرت Generic Programming طراحی شده‌اند و بخشی دیگر مشکلاتی را برطرف می‌کنند که در استانداردهای قبلی، به‌خصوص ++C20 و ++C23، هنگام استفاده از `Concepts`، `Fold Expressions` و `Template Template Parameters` وجود داشتند.

نکته مهم این است که تمام این تغییرات از یک جنس نیستند:

- بعضی از آن‌ها قابلیت‌های جدیدی به زبان اضافه می‌کنند.
- بعضی قواعد موجود در زبان را دقیق‌تر می‌کنند.
- بعضی دیگر رفتارهای مبهم یا نامطلوب قبلی را اصلاح می‌کنند.
- تعدادی نیز مربوط به Standard Library هستند، نه مستقیماً Core Language.

در این مقاله، تغییرات را از مبانی تا کاربردهای پیشرفته بررسی می‌کنیم و برای هرکدام مثال‌های عملی ارائه می‌دهیم.

## **تغییرات مهم در Template Parameters**

### **معرفی Concept Template Parameters**

یکی از محدودیت‌های قدیمی سیستم Template در ++C این بود که می‌توانستیم یک Template را به‌عنوان Template Parameter دریافت کنیم، اما این قابلیت عملاً به Class Templateها و Alias Templateها محدود بود.

برای مثال، کد زیر کاملاً معتبر است:

```cpp
template<template<typename> typename Container>
struct Storage {
    Container<int> values;
};

template<typename T>
using Vector = std::vector<T>;

Storage<Vector> storage;
```

در این مثال، `Container` یک Template Template Parameter است و می‌تواند یک Template را دریافت کند.

اما در استانداردهای قبلی، نمی‌توانستیم یک `Concept` را به همین شکل به‌عنوان Template Parameter دریافت کنیم.

برای درک بهتر محدودیت، فرض کنید Concept زیر را تعریف کرده‌ایم:

```cpp
#include <concepts>

template<typename T>
concept Numeric = std::integral<T> || std::floating_point<T>;
```

اکنون می‌خواهیم یک Template عمومی طراحی کنیم که Concept مورد استفاده برای اعتبارسنجی نوع داده را از بیرون دریافت کند.

در ++C20 و ++C23 چنین امکانی به‌صورت مستقیم وجود نداشت.

پیشنهاد **P2841R7 – Concept and variable-template template-parameters** این محدودیت را برطرف می‌کند و در ++C26 امکان دریافت Concept به‌عنوان Template Parameter را فراهم می‌سازد.

شکل کلی تعریف آن به این صورت است:

```cpp
template<
    template<typename T> concept C
>
struct Validator {
    template<typename T>
    static constexpr bool check = C<T>;
};
```

اکنون می‌توانیم Concept موردنظر را مستقیماً به Template ارسال کنیم:

```cpp
#include <concepts>

template<typename T>
concept Numeric = std::integral<T> || std::floating_point<T>;

template<
    template<typename T> concept C
>
struct Validator {
    template<typename T>
    static constexpr bool check = C<T>;
};

using NumericValidator = Validator<Numeric>;

static_assert(NumericValidator::check<int>);
static_assert(NumericValidator::check<double>);
static_assert(!NumericValidator::check<std::string>);
```

در این مثال، `C` یک Concept Template Parameter است.

بنابراین، `Validator` دیگر به یک Concept مشخص وابسته نیست و می‌تواند با Conceptهای مختلف کار کند.

#### **چرا این قابلیت اهمیت دارد؟**

این قابلیت چند مزیت مهم دارد:

- کاهش وابستگی Templateهای عمومی به Conceptهای مشخص.
- افزایش قابلیت استفاده مجدد از Generic Components.
- امکان طراحی Frameworkهایی که سیاست اعتبارسنجی را از بیرون دریافت می‌کنند.
- کاهش نیاز به ساختارهای واسطه‌ای برای انتقال رفتار Conceptها.
- امکان طراحی APIهایی با قابلیت سفارشی‌سازی بیشتر.

برای مثال، یک Library می‌تواند نوع داده و Concept مورد استفاده برای اعتبارسنجی آن را به‌صورت مستقل دریافت کند.

#### **محدودیت‌ها و نکات مهم**

دریافت یک Concept به‌عنوان Template Parameter به این معنا نیست که هر Concept با هر تعداد پارامتر قابل جایگزینی است.

ساختار پارامترهای Template باید با شکل Template Parameter مورد انتظار سازگار باشد.

همچنین این قابلیت به معنی دریافت یک مقدار Boolean معمولی به‌عنوان Concept نیست؛ پارامتری که دریافت می‌شود باید یک Concept باشد.

### **معرفی Variable Template Template Parameters**

تغییر مهم دیگر در P2841R7، امکان دریافت `Variable Template` به‌عنوان Template Parameter است.

برای یادآوری، یک Variable Template به ما اجازه می‌دهد متغیرهایی وابسته به پارامترهای Template تعریف کنیم:

```cpp
template<typename T>
inline constexpr bool IsPointer = false;

template<typename T>
inline constexpr bool IsPointer<T*> = true;
```

در مثال بالا، مقدار `IsPointer<T>` بر اساس نوع `T` تعیین می‌شود.

در استانداردهای قبلی، اگر می‌خواستیم چنین Variable Templateای را به یک Template دیگر منتقل کنیم، معمولاً مجبور بودیم از یک Class Template واسطه استفاده کنیم.

برای مثال:

```cpp
template<typename T>
inline constexpr bool IsPointer = false;

template<typename T>
inline constexpr bool IsPointer<T*> = true;

template<typename T>
struct IsPointerWrapper {
    static constexpr bool value = IsPointer<T>;
};

template<template<typename> typename Trait>
struct TypeInspector {
    template<typename T>
    static constexpr bool check = Trait<T>::value;
};

using PointerInspector = TypeInspector<IsPointerWrapper>;
```

در این روش، `IsPointerWrapper` صرفاً برای تبدیل یک Variable Template به ساختاری قابل دریافت توسط Template دیگر استفاده شده است.

اما ++C26 با معرفی Variable Template Template Parameters این واسطه را غیرضروری می‌کند.

شکل کلی تعریف چنین پارامتری به این صورت است:

```cpp
template<
    template<typename T> auto V
>
struct TypeInspector {
    template<typename T>
    static constexpr bool check = V<T>;
};
```

اکنون می‌توانیم Variable Template را مستقیماً ارسال کنیم:

```cpp
template<typename T>
inline constexpr bool IsPointer = false;

template<typename T>
inline constexpr bool IsPointer<T*> = true;

template<
    template<typename T> auto V
>
struct TypeInspector {
    template<typename T>
    static constexpr bool check = V<T>;
};

using PointerInspector = TypeInspector<IsPointer>;

static_assert(!PointerInspector::check<int>);
static_assert(PointerInspector::check<int*>);
```

در این مثال، `V` مستقیماً به Variable Template موردنظر اشاره می‌کند.

نکته مهم این است که `auto` در این ساختار صرفاً یک نشانه نحوی برای معرفی Variable Template Parameter است؛ نباید آن را با دریافت یک Non-Type Template Parameter معمولی که نوع آن `auto` است اشتباه گرفت.

#### **مقایسه با روش‌های قبلی**

| ویژگی                    | روش قدیمی               | روش ++C26 |
| ------------------------ | ----------------------- | --------- |
| دریافت Concept           | نیازمند طراحی جایگزین   | مستقیم    |
| دریافت Variable Template | معمولاً نیازمند Wrapper | مستقیم    |
| پیچیدگی طراحی API        | بیشتر                   | کمتر      |
| قابلیت استفاده مجدد      | محدودتر                 | گسترده‌تر |

### **تفاوت Concept Template Parameter و Type Template Parameter**

این سه ساختار را نباید با یکدیگر اشتباه گرفت:

```cpp
template<typename T>
struct TypeParameter {};

template<template<typename> typename T>
struct TypeTemplateParameter {};

template<template<typename> concept C>
struct ConceptTemplateParameter {};
```

در این مثال‌ها:

- `TypeParameter` یک Type Template Parameter دریافت می‌کند.
- `TypeTemplateParameter` یک Template را دریافت می‌کند که می‌تواند با یک نوع کار کند.
- `ConceptTemplateParameter` یک Concept را دریافت می‌کند که برای محدودسازی نوع‌ها استفاده می‌شود.

این تفاوت از نظر طراحی Generic API اهمیت زیادی دارد؛ زیرا هرکدام نوع متفاوتی از اطلاعات را به Template منتقل می‌کنند.

### **بررسی Template Parameter Initialization**

یکی از موضوعات ظریف در سیستم Template، نحوه مقداردهی و Initialization پارامترهای Template است.

این موضوع به‌خصوص از زمانی اهمیت بیشتری پیدا کرد که ++C20 امکان استفاده از Class Typeها را به‌عنوان Non-Type Template Parameter فراهم کرد.

برای مثال:

```cpp
struct Point {
    int x;
    int y;

    constexpr Point(int x, int y)
        : x(x), y(y) {}
};

template<Point P>
struct Position {};

using Origin = Position<Point{0, 0}>;
```

در این مثال، یک شیء از نوع `Point` به‌عنوان Template Argument استفاده شده است.

اما یک سؤال مهم وجود دارد:

وقتی یک شیء از نوع Class به‌عنوان Template Argument ارسال می‌شود، دقیقاً چه مراحلی برای تبدیل آن به Template Parameter Object انجام می‌شود؟

این موضوع فقط یک مسئله ساده مربوط به Constructor نیست؛ زیرا آدرس Template Parameter Object نیز می‌تواند در بعضی شرایط بررسی شود.

پیشنهاد **P2308R1 – Template parameter initialization** به این مسئله می‌پردازد و قواعد Initialization را دقیق‌تر مشخص می‌کند.

#### **مشکل اصلی چه بود؟**

در طراحی قبلی، توضیحات استاندارد درباره تبدیل Template Argument به نوع Template Parameter برای پوشش تمام جزئیات Initialization کافی نبود.

این مسئله به‌خصوص برای Class Typeها مشکل‌ساز بود؛ زیرا:

- Initialization ممکن است شامل تبدیل به Constructor Parameter باشد.
- Constructor ممکن است `explicit` باشد.
- List Initialization ممکن است در انتخاب مسیر تبدیل تأثیر بگذارد.
- Template Parameter Object یک شیء با هویت مشخص و قابلیت بررسی آدرس است.
- نتیجه Initialization باید با مفهوم Template Argument Equivalence سازگار باشد.

#### **راهکار پیشنهادی**

راهکار P2308R1 این است که برای Template Parameterهای از نوع Class، ابتدا یک Temporary از نوع موردنظر ایجاد شود.

سپس Template Parameter Object با استفاده از آن مقداردهی می‌شود.

به‌صورت مفهومی، روند به این شکل است:

**Template Argument**

مقداری که به Template ارسال می‌شود

**Temporary Object**

ساخت یک شیء موقت از نوع Template Parameter

**Template Parameter Object**

Copy Initialization با حفظ Template Argument Equivalence

هدف این طراحی جلوگیری از رفتارهای متناقض ناشی از بررسی آدرس اشیاء و اطمینان از یکسان بودن نتیجه Initialization در شرایط مختلف است.

برای مثال، اگر یک Constructor غیرساده وجود داشته باشد، نباید نتیجه Template Argument به این وابسته باشد که پیاده‌سازی برای ایجاد Template Parameter Object کدام مسیر Initialization را انتخاب کرده است.

#### **مثال عملی با Constructor**

```cpp
struct Number {
    int value;

    constexpr Number(int v)
        : value(v) {}

    constexpr Number(const Number& other)
        : value(other.value) {}
};

template<Number N>
struct Constant {};

using Five = Constant<Number{5}>;
```

در این مثال، `Number{5}` به‌عنوان Template Argument استفاده می‌شود.

نوع `Number` یک Class Type است و مقدار آن باید در چارچوب قواعد Constant Template Parameter معتبر باشد.

نکته مهم این است که Template Parameter Object را نباید با یک متغیر معمولی محلی اشتباه بگیریم.

این شیء دارای قواعد مشخصی در استاندارد است و Initialization آن باید شرایط Template Argument Equivalence را رعایت کند.

#### **چه زمانی باید به این موضوع توجه کنیم؟**

این موضوع به‌خصوص هنگام طراحی موارد زیر اهمیت دارد:

- Compile-Time Configurationها.
- Class Type Non-Type Template Parameterها.
- Templateهایی که از Objectهای ثابت برای تعیین رفتار استفاده می‌کنند.
- بررسی Template Argument Equivalence.
- استفاده از Constructorهای `constexpr` و `explicit`.

توجه کنید که P2308R1 را نباید به‌عنوان یک Syntax جدید برای تعریف Template Parameter در نظر گرفت. اهمیت اصلی آن در دقیق‌تر کردن قواعد Core Language مربوط به Initialization است.

## **بهبودهای Constraint و Fold Expressions**

### **معرفی Constraint Ordering در Fold Expressions**

یکی از تغییرات مهم ++C26 مربوط به نحوه مقایسه و اولویت‌بندی Constraintهایی است که از Fold Expression استفاده می‌کنند.

برای درک این تغییر، ابتدا باید مفهوم Constraint Ordering را بررسی کنیم.

از ++C20 به بعد، با معرفی Concepts و Requires Clauses، امکان محدود کردن Templateها بر اساس شرایط مشخص فراهم شد.

برای مثال:

```cpp
#include <concepts>

template<typename T>
concept Numeric = std::integral<T> || std::floating_point<T>;

template<typename T>
    requires Numeric<T>
void process(T value) {}
```

در این مثال، تابع فقط برای نوع‌هایی قابل استفاده است که شرط `Numeric` را برآورده کنند.

اما گاهی چند Overload داریم که هرکدام محدودیت متفاوتی دارند.

در چنین شرایطی، Compiler باید تشخیص دهد کدام Overload محدودیت دقیق‌تر یا Specializedتری دارد.

این مسئله با مفهومی به نام Constraint Subsumption ارتباط دارد.

### **مشکل Fold Expressions در استانداردهای قبلی**

فرض کنید دو Concept زیر را تعریف کرده‌ایم:

```cpp
#include <concepts>

template<typename T>
concept Integral = std::integral<T>;

template<typename T>
concept SignedIntegral = Integral<T> && std::signed_integral<T>;
```

از نظر منطقی، هر نوعی که `SignedIntegral` باشد، الزاماً `Integral` نیز هست.

اکنون دو تابع Variadic تعریف می‌کنیم:

```cpp
template<typename... Ts>
    requires (Integral<Ts> && ...)
void process(Ts...);

template<typename... Ts>
    requires (SignedIntegral<Ts> && ...)
void process(Ts...);
```

هدف ما این است که تابع دوم نسبت به تابع اول محدودیت دقیق‌تری داشته باشد.

یعنی اگر تمام آرگومان‌ها Signed Integral باشند، Overload دوم انتخاب شود.

اما در استانداردهای قبلی، Fold Expressionها هنگام بررسی Constraint Ordering به‌صورت یک Atomic Constraint در نظر گرفته می‌شدند.

در نتیجه، Compiler نمی‌توانست به شکل مورد انتظار رابطه میان Constraintهای داخل Fold Expression را برای Subsumption بررسی کند.

این موضوع ممکن بود باعث شود دو Overload که از نظر منطقی رابطه مشخصی دارند، از نظر Constraint Ordering قابل مقایسه نباشند.

### **راهکار P2963R3**

پیشنهاد **P2963R3 – Ordering of constraints involving fold expressions** این رفتار را اصلاح می‌کند.

در ++C26 مفهومی به نام `Fold-Expanded Constraint` معرفی شده است.

به‌جای اینکه Fold Expression صرفاً یک Atomic Constraint تلقی شود، ساختار آن برای Constraint Normalization و Subsumption به شکل مناسب‌تری بررسی می‌شود.

به این ترتیب، Compiler می‌تواند ارتباط میان Constraintهای داخل Fold Expression را تشخیص دهد.

برای مثال:

```cpp
#include <concepts>

template<typename T>
concept Integral = std::integral<T>;

template<typename T>
concept SignedIntegral =
    Integral<T> && std::signed_integral<T>;

template<typename... Ts>
    requires (Integral<Ts> && ...)
void process(Ts...);

template<typename... Ts>
    requires (SignedIntegral<Ts> && ...)
void process(Ts...);
```

اکنون اگر تابع با آرگومان‌هایی فراخوانی شود که همگی Signed Integral باشند، Constraint مربوط به Overload دوم می‌تواند به‌عنوان Constraint دقیق‌تر شناخته شود.

```cpp
int main() {
    process(10, 20, 30);
}
```

در این مثال، Overload دوم انتخاب می‌شود؛ زیرا Constraintهای آن نسبت به Overload اول محدودکننده‌تر هستند.

این تغییر به‌خصوص برای طراحی APIهای Generic و Variadic اهمیت دارد.

### **بررسی Fold-Expanded Constraint**

برای فهم دقیق‌تر تغییر، باید دو نوع Fold Expression را از هم تفکیک کنیم.

**Logical AND Fold**

```cpp
template<typename... Ts>
    requires (std::integral<Ts> && ...)
void process(Ts...);
```

این Constraint زمانی برقرار است که تمام اعضای Pack شرط موردنظر را برآورده کنند.

برای Pack خالی نیز نتیجه Logical AND برابر `true` است.

**Logical OR Fold**

```cpp
template<typename... Ts>
    requires (std::integral<Ts> || ...)
void process(Ts...);
```

این Constraint زمانی برقرار است که حداقل یکی از اعضای Pack شرط موردنظر را برآورده کند.

برای Pack خالی نیز نتیجه Logical OR برابر `false` است.

در ++C26، قواعد Fold-Expanded Constraint برای این دو عملگر به‌صورت مشخص تعریف شده‌اند.

\| نوع Fold | نتیجه برای Pack خالی | شرط برقرار بودن |\
\|---|---|---|\
\| `&&` | `true` | تمام عناصر شرط را برآورده کنند |\
\| `||` | `false` | حداقل یک عنصر شرط را برآورده کند |

البته این جدول صرفاً رفتار منطقی Fold Expression را نشان می‌دهد؛ اعتبار کامل Constraint همچنان به معتبر بودن Substitution و سایر قواعد زبان وابسته است.

### **بررسی قواعد Subsumption در ++C26**

یکی از نکات مهم P2963R3 این است که Subsumption مربوط به Fold-Expanded Constraintها بدون محدودیت انجام نمی‌شود.

برای اینکه یک Fold-Expanded Constraint بتواند Constraint دیگری را Subsume کند، شرایط مشخصی باید برقرار باشند.

از جمله:

- هر دو Fold باید از یک عملگر یکسان استفاده کنند.
- Constraintهای داخل Fold باید از نظر قواعد مربوط به Atomic Constraintها رابطه Subsumption داشته باشند.
- Template Parameterهای متناظر باید شرایط Equivalence موردنیاز را داشته باشند.

برای مثال، نمی‌توان فرض کرد که هر Fold با عملگر `&&` الزاماً از هر Fold دیگری با عملگر `||` قوی‌تر است.

همچنین نباید صرفاً بر اساس شباهت ظاهری دو Concept نتیجه بگیریم که Atomic Constraintهای آن‌ها معادل هستند.

### **اهمیت Constraint Normalization**

برای درک درست Subsumption، آشنایی با Constraint Normalization ضروری است.

در ++C20، Constraintها می‌توانند از طریق موارد زیر ساخته شوند:

- Atomic Constraints
- Concept Expressions
- Logical AND
- Logical OR
- Requires Expressions

Compiler برای بررسی Constraintها باید آن‌ها را به ساختاری قابل تحلیل تبدیل کند.

برای مثال:

```cpp
template<typename T>
concept Small = sizeof(T) <= 4;

template<typename T>
concept IntegralSmall =
    std::integral<T> && Small<T>;
```

در این مثال، `IntegralSmall` از ترکیب دو Constraint ساخته شده است.

Constraint Normalization ساختار این ترکیب را برای بررسی روابط منطقی و Subsumption آماده می‌کند.

تغییرات P2963R3 باعث می‌شوند Fold Expressionهایی که در این ساختار حضور دارند نیز رفتار مشخص‌تری داشته باشند.

### **تأثیر بر Overload Resolution**

یکی از مهم‌ترین نتایج این تغییر، امکان انتخاب صحیح‌تر Overloadها در APIهای مبتنی بر Variadic Constraints است.

به مثال زیر توجه کنید:

```cpp
#include <concepts>

template<typename... Ts>
    requires (std::integral<Ts> && ...)
void execute(Ts...);

template<typename... Ts>
    requires (std::signed_integral<Ts> && ...)
void execute(Ts...);

int main() {
    execute(1, 2, 3);
}
```

در ++C26، Overload دوم به دلیل محدودیت دقیق‌تر انتخاب می‌شود.

اما در استانداردهای قبلی، این دو Constraint لزوماً از طریق Fold Expression قابل مرتب‌سازی نبودند و ممکن بود نتیجه Overload Resolution به Ambiguous Call منجر شود.

نکته مهم این است که P2963R3 فقط یک تغییر ظاهری در Syntax نیست؛ بلکه بر نحوه انتخاب تابع در زمان Compile تأثیر می‌گذارد.

### **تأثیر بر Compiler Diagnostics**

این تغییر در تشخیص خطاها نیز اهمیت دارد.

در کدهای Variadic، ممکن است یک Pack شامل چند نوع مختلف باشد و فقط یکی از آن‌ها Constraint موردنظر را برآورده نکند.

برای مثال:

```cpp
#include <concepts>

template<typename... Ts>
    requires (std::integral<Ts> && ...)
void calculate(Ts...);

int main() {
    calculate(10, 20, 3.14);
}
```

در این مثال، `double` شرط `std::integral` را برآورده نمی‌کند.

بنابراین Constraint برقرار نخواهد بود و تابع قابل انتخاب نیست.

قواعد جدید Fold-Expanded Constraint همچنین امکان تشخیص دقیق‌تر مشکلات مربوط به Pack Expansion را فراهم می‌کنند.

برای مثال، اگر Packهای مختلف در یک Fold Expression تعداد عناصر متفاوتی داشته باشند، Compiler می‌تواند اطلاعات دقیق‌تری درباره علت نامعتبر بودن Expansion ارائه دهد.

این موضوع به‌خصوص در Templateهای پیچیده و Libraryهای عمومی مفید است.

## **سایر تغییرات مرتبط با Template Language**

### **معرفی Oxford Variadic Comma**

یکی از تغییرات کوچک اما جالب ++C26 مربوط به نحوه نوشتن Ellipsis Parameter در توابع Variadic است.

پیشنهاد **P3176R1 – The Oxford variadic comma** با هدف Deprecate کردن Syntax قدیمی‌ای ارائه شده است که در آن قبل از Ellipsis Parameter کاما قرار نمی‌گرفت.

برای درک موضوع، ابتدا باید تفاوت دو نوع Variadic Parameter را بشناسیم.

#### **تفاوت Function Parameter Pack و Ellipsis Parameter**

در ++C دو مکانیزم متفاوت برای دریافت تعداد متغیری از آرگومان‌ها وجود دارد.

**روش اول: Variadic Templates**

```cpp
template<typename... Ts>
void process(Ts... args) {}
```

در این روش، `Ts...` یک Template Parameter Pack است.

Compiler می‌تواند نوع و تعداد آرگومان‌ها را تشخیص دهد و از قابلیت‌های Type System برای پردازش آن‌ها استفاده کند.

**روش دوم: C-style Variadic Functions**

```cpp
void process(int count, ...);
```

در این روش، `...` یک Ellipsis Parameter است که برای دریافت آرگومان‌های متغیر استفاده می‌شود.

این مکانیزم از نظر Type Safety محدودیت‌هایی دارد و معمولاً برای استخراج آرگومان‌ها به امکاناتی مانند `va_list` نیاز دارد.

#### **مشکل Syntax قدیمی**

در استانداردهای قبلی، نوشتن Ellipsis Parameter بدون کامای قبل از آن نیز امکان‌پذیر بود.

برای مثال:

```cpp
void process(int count...);
```

این Syntax از نظر تاریخی در ++C وجود داشته است.

اما مشکل این است که در ++C11 با معرفی Variadic Templates، Syntax مشابهی برای Parameter Pack نیز به وجود آمد.

برای مثال:

```cpp
template<typename... Ts>
void process(Ts... args);
```

اکنون دو مفهوم متفاوت Syntax بسیار مشابهی دارند.

حتی در Generic Lambdaها نیز امکان ایجاد چنین اشتباهی وجود دارد:

```cpp
auto first = [](auto... args) {};

auto second = [](auto args...) {};
```

در این مثال:

- `first` یک Generic Variadic Lambda است.
- `second` یک Generic Lambda با Ellipsis Parameter است.

این دو ساختار از نظر معنایی کاملاً متفاوت هستند.

#### **تغییر در ++C26**

پیشنهاد P3176R1 استفاده از کاما قبل از Ellipsis Parameter را به‌عنوان Syntax استاندارد و توصیه‌شده تثبیت می‌کند و شکل قدیمی بدون کاما را Deprecate می‌کند.

| Syntax                                    | وضعیت      |
| ----------------------------------------- | ---------- |
| `void f(int, ...);`                       | معتبر      |
| `void f(...);`                            | معتبر      |
| `void f(int...);`                         | Deprecated |
| `void f(int x...);`                       | Deprecated |
| `void f(auto... args);`                   | معتبر      |
| `template<typename... Ts> void f(Ts...);` | معتبر      |

توجه کنید که این تغییر یک Deprecation است، نه حذف کامل قابلیت.

بنابراین کدهای قدیمی صرفاً به دلیل استفاده از این Syntax در ++C26 به‌صورت خودکار Ill-formed نمی‌شوند.

#### **پیشنهاد برای کدنویسی**

در کدهای جدید همیشه از Syntax دارای کاما استفاده کنید:

```cpp
#include <cstdarg>

void printValues(int count, ...) {
    va_list args;
    va_start(args, count);

    for (int i = 0; i < count; ++i) {
        int value = va_arg(args, int);
    }

    va_end(args);
}
```

البته در طراحی APIهای جدید ++C، معمولاً Variadic Templates انتخاب مناسب‌تری هستند؛ زیرا اطلاعات نوعی آرگومان‌ها را حفظ می‌کنند.

### **یکپارچه‌سازی std::integer_sequence با Structured Bindings**

یکی دیگر از تغییرات مهم مربوط به Standard Library است.

پیشنهاد **P1789R3 – Library Support for Expansion Statements** امکان استفاده مستقیم از `std::integer_sequence` در Structured Bindings و Expansion Statements را فراهم می‌کند.

برای درک اهمیت این تغییر، ابتدا باید کاربرد `std::integer_sequence` را مرور کنیم.

#### **معرفی std::integer_sequence**

از ++C14 به بعد، کلاس `std::integer_sequence` برای نگهداری یک دنباله از مقادیر ثابت در زمان Compile در دسترس است.

این ساختار معمولاً برای ایجاد Index Packها و انجام عملیات Compile-Time روی Tupleها استفاده می‌شود.

برای مثال:

```cpp
#include <utility>

using Sequence = std::integer_sequence<int, 10, 20, 30, 40>;
```

در این مثال، یک دنباله از چهار مقدار ثابت ایجاد کرده‌ایم.

همچنین Standard Library ساختارهای زیر را برای تولید دنباله‌های عددی فراهم می‌کند:

```cpp
#include <utility>

using Sequence = std::make_integer_sequence<int, 5>;

using Indexes = std::make_index_sequence<5>;
```

نوع `Indexes` معادل زیر است:

```cpp
std::index_sequence<0, 1, 2, 3, 4>
```

این قابلیت پیش از ++C26 نیز برای پیاده‌سازی Templateهای پیچیده بسیار کاربردی بود.

اما یک محدودیت وجود داشت.

#### **مشکل قبلی**

`std::integer_sequence` از قبل یک مجموعه از مقادیر ثابت را در خود نگهداری می‌کرد، اما مستقیماً از Tuple Protocol برای Structured Bindings پشتیبانی نمی‌کرد.

برای مثال، چنین کدی در استانداردهای قبلی قابل استفاده نبود:

```cpp
#include <utility>

int main() {
    auto [a, b, c, d] =
        std::index_sequence<0, 1, 2, 3>{};
}
```

علت این محدودیت آن بود که `std::integer_sequence` فاقد اجزای لازم برای Tuple-like Decomposition بود.

برای پشتیبانی از Structured Bindings باید سه بخش اصلی فراهم شوند:

- تخصص‌دهی `std::tuple_size`
- تخصص‌دهی `std::tuple_element`
- تابع `get<I>` برای استخراج هر عنصر

#### **تغییر در ++C26**

در ++C26 این اجزا برای `std::integer_sequence` به Standard Library اضافه شده‌اند.

به این ترتیب، می‌توانیم دنباله‌های عددی را مستقیماً با Structured Bindings تجزیه کنیم:

```cpp
#include <utility>

int main() {
    auto [a, b, c, d] =
        std::make_index_sequence<4>();

    static_assert(a == 0);
    static_assert(b == 1);
    static_assert(c == 2);
    static_assert(d == 3);
}
```

در این مثال، متغیرهای `a`، `b`، `c` و `d` به‌ترتیب مقادیر دنباله را دریافت می‌کنند.

این تغییر به‌خصوص برای کدهای Compile-Time مفید است؛ زیرا دیگر لازم نیست برای استخراج مقادیر `integer_sequence` از Helper Templateهای پیچیده استفاده کنیم.

#### **معرفی get برای integer_sequence**

در ++C26 تابع `get<I>` نیز برای استخراج عنصر مشخصی از دنباله اضافه شده است.

برای مثال:

```cpp
#include <utility>

using Sequence = std::integer_sequence<int, 10, 20, 30>;

static_assert(std::get<0>(Sequence{}) == 10);
static_assert(std::get<1>(Sequence{}) == 20);
static_assert(std::get<2>(Sequence{}) == 30);
```

این تابع مقدار موردنظر را به‌صورت Compile-Time قابل استفاده می‌کند.

نکته مهم این است که `std::integer_sequence` یک شیء معمولی با چند عضو داده‌ای نیست؛ مقادیر آن در Template Argumentهای نوع قرار دارند.

تابع `get` نیز مقدار انتخاب‌شده را بر اساس Index در زمان Compile مشخص می‌کند.

#### **ارتباط با Expansion Statements**

اهمیت اصلی این تغییر زمانی مشخص می‌شود که آن را در کنار Expansion Statements بررسی کنیم.

Expansion Statements یکی از قابلیت‌های جدید ++C26 هستند که امکان تکرار عملیات در زمان Compile را فراهم می‌کنند.

برای مثال، ساختار کلی آن‌ها به شکل زیر است:

```cpp
template<typename... Ts>
void process(Ts&&... args) {
    template for (constexpr auto index : std::views::iota(0, sizeof...(Ts))) {
        // Compile-time expansion
    }
}
```

این مثال صرفاً برای نمایش ایده Expansion Statements است؛ برای استفاده عملی باید شرایط و محدودیت‌های مربوط به Expansion Statement و نوع Range رعایت شوند.

یکی از کاربردهای مهم `integer_sequence` فراهم کردن یک مجموعه Index برای چنین عملیات‌هایی است.

برای مثال، با ترکیب قابلیت Structured Binding و Expansion Statement می‌توان مقادیر یک Index Sequence را در زمان Compile استخراج و پردازش کرد.

نمونه زیر از Structured Binding Pack معرفی‌شده در P1061R10 و Expansion Statement استفاده می‌کند:

```cpp
#include <utility>
#include <cstddef>

int main() {
    auto [...indices] = std::make_index_sequence<4>{};

    template for (constexpr auto index : indices) {
        static_assert(index < 4);
    }
}
```

در این مثال:

- `std::make_index_sequence<4>` یک دنباله از چهار Index تولید می‌کند.
- Structured Binding Pack مقادیر دنباله را به‌صورت یک Pack در اختیار قرار می‌دهد.
- `template for` عملیات را برای عناصر Pack در زمان Compile گسترش می‌دهد.

این ترکیب برای ساخت ابزارهای Compile-Time، تولید کد و پردازش ساختارهای Tuple-like اهمیت زیادی دارد.

**نکته:** P1789R3 یک تغییر در Standard Library است. قابلیت Expansion Statements و Structured Binding Packs به‌ترتیب با پیشنهادهای زبانی جداگانه استاندارد شده‌اند؛ بنابراین نباید تمام این قابلیت‌ها را به خود P1789R3 نسبت داد.

### **بهبود Class Template Argument Deduction برای Template Template Parameters**

یکی دیگر از تغییرات مهم در مجموعه مباحث Template، پیشنهاد **P3865R3 – Class template argument deduction (CTAD) for type template template parameters** است.

این پیشنهاد در سال ۲۰۲۶ برای اصلاح قواعد Core Language پذیرفته شد.

برای درک مسئله، ابتدا باید دو مفهوم را بشناسیم:

- Class Template Argument Deduction
- Type Template Template Parameter

#### **مرور CTAD**

از ++C17 به بعد، Compiler می‌تواند در بسیاری از شرایط نوع پارامترهای یک Class Template را از روی Constructor Arguments تشخیص دهد.

برای مثال:

```cpp
#include <vector>

std::vector values{10, 20, 30};
```

در این مثال، نیازی نیست نوع Template Argument را به‌صورت دستی مشخص کنیم.

Compiler از روی آرگومان‌های Constructor، نوع `std::vector<int>` را تشخیص می‌دهد.

این قابلیت CTAD نام دارد.

#### **مشکل CTAD در Template Template Parameters**

اکنون فرض کنید یک Template به‌عنوان Template Parameter دریافت می‌کنیم:

```cpp
template<template<typename> class X>
void process() {
    X value(10);
}
```

و Class Template زیر را داریم:

```cpp
template<typename T>
struct Container {
    Container(T) {}
};
```

اکنون می‌خواهیم تابع را با این Template فراخوانی کنیم:

```cpp
process<Container>();
```

سؤال این است که آیا Compiler باید بتواند نوع `value` را به‌صورت `Container<int>` تشخیص دهد؟

در اینجا مشکل اصلی قواعد قبلی CTAD برای Template Template Parameters بود.

از طرف دیگر، Template Template Parameter الزاماً نباید دقیقاً با شکل Template ارسالی یکسان باشد؛ ممکن است Template ارسالی پارامترهای بیشتری داشته باشد.

برای مثال:

```cpp
template<typename... Ts>
struct Container {
    Container(Ts...) {}
};

template<template<typename> class X>
void process() {
    X value(10);
}
```

در این مثال، `X` فقط یک Type Template Parameter دریافت می‌کند، اما `Container` یک Parameter Pack دارد.

بنابراین اگر Compiler بدون توجه به محدودیت‌های Template Template Parameter، مستقیماً از روی `Container` عملیات CTAD انجام دهد، ممکن است نوعی تولید شود که با شکل Template Parameter سازگار نباشد.

#### **راهکار P3865R3**

این پیشنهاد قواعد لازم برای انجام CTAD در چنین شرایطی را مشخص می‌کند.

در این طراحی، Template Template Parameter با یک Alias Template مناسب مدل‌سازی می‌شود تا محدودیت‌ها و Default Template Arguments آن در فرآیند Deduction لحاظ شوند.

برای مثال:

```cpp
template<typename T>
struct Container {
    Container(T) {}
};

template<template<typename> class X>
void process() {
    X value(10);
}

template void process<Container>();
```

با قواعد جدید، Compiler می‌تواند نوع مناسب را در این موقعیت تشخیص دهد.

اما این فرآیند صرفاً جایگزینی ساده نام `X` با `Container` نیست؛ Default Template Arguments، تعداد پارامترهای قابل Deduction و Deducible Check نیز در نتیجه مؤثر هستند.

#### **اهمیت Default Template Arguments**

یکی از جزئیات مهم P3865R3 نحوه برخورد با Default Template Arguments است.

برای مثال:

```cpp
template<typename T = int>
struct Container {
    Container(int) {}
};

template<template<typename = long> class X>
void process() {
    X value{10};
}

template void process<Container>();
```

در این مثال، Template Template Parameter دارای Default Argument برابر `long` است، درحالی‌که خود `Container` مقدار پیش‌فرض `int` دارد.

در فرآیند CTAD، Default Argument تعریف‌شده در Template Template Parameter باید در جایگاه مناسب خودش لحاظ شود.

بنابراین در این مثال، نتیجه مورد انتظار `Container<long>` است.

این موضوع برای طراحی Generic Libraryهایی که Templateهای مختلف را از طریق Template Template Parameters دریافت می‌کنند اهمیت زیادی دارد.

#### **محدودیت‌های مهم**

CTAD در این شرایط به معنی آن نیست که هر Template قابل دریافت می‌تواند بدون محدودیت Deduce شود.

برای مثال، اگر Template ارسالی تعداد آرگومان‌های بیشتری تولید کند که با Template Template Parameter قابل نمایش نباشند، Deduction ممکن است ناموفق باشد.

همچنین Default Template Arguments و Non-Type Template Parameters می‌توانند در فرآیند Deduction تأثیر بگذارند.

هدف P3865R3 این است که رفتار CTAD در این موقعیت‌ها مشخص و قابل پیش‌بینی باشد.

## **مثال‌های کاربردی و الگوهای طراحی**

### **طراحی Constrained Generic API**

یکی از بهترین کاربردهای قابلیت‌های جدید Template در ++C26، طراحی APIهایی است که هم انعطاف‌پذیر هستند و هم محدودیت‌های نوعی مشخصی دارند.

فرض کنید می‌خواهیم یک سیستم برای پردازش مجموعه‌ای از داده‌ها طراحی کنیم.

این سیستم باید بتواند:

- نوع Container را از بیرون دریافت کند.
- Concept مورد استفاده برای اعتبارسنجی عناصر را دریافت کند.
- فقط نوع‌های معتبر را پردازش کند.

نمونه زیر ترکیبی از Concept Template Parameters و Template Template Parameters است:

```cpp
#include <concepts>
#include <vector>
#include <list>

template<typename T>
concept Numeric =
    std::integral<T> ||
    std::floating_point<T>;

template<
    template<typename> class Container,
    template<typename T> concept Constraint
>
struct DataProcessor {
    template<typename T>
        requires Constraint<T>
    void process(const Container<T>& values) {
        for (const auto& value : values) {
            // Process the value
        }
    }
};

int main() {
    DataProcessor<std::vector, Numeric> processor;

    std::vector<int> values{1, 2, 3};

    processor.process(values);
}
```

در این طراحی، `Container` و `Constraint` دو پارامتر مستقل هستند.

به همین دلیل می‌توانیم ساختار Container و سیاست اعتبارسنجی را بدون تغییر در پیاده‌سازی اصلی عوض کنیم.

برای مثال، می‌توانیم از `std::list` به‌جای `std::vector` استفاده کنیم یا Concept دیگری برای اعتبارسنجی تعریف کنیم.

این الگو برای طراحی Frameworkها و Libraryهای Generic بسیار کاربردی است.

### **بررسی Variadic Templates و Pack Expansion**

قابلیت‌های Variadic Templates یکی از پایه‌های اصلی Generic Programming در ++C هستند.

با استفاده از Parameter Pack می‌توانیم تعداد نامشخصی از نوع‌ها یا مقادیر را در زمان Compile مدیریت کنیم.

برای مثال:

```cpp
template<typename... Ts>
struct TypeList {};
```

در اینجا `Ts` یک Type Parameter Pack است.

اکنون می‌توانیم روی تمام اعضای آن عملیات انجام دهیم:

```cpp
#include <type_traits>

template<typename... Ts>
constexpr bool AllIntegral =
    (std::is_integral_v<Ts> && ...);

static_assert(AllIntegral<int, short, long>);
static_assert(!AllIntegral<int, double, long>);
```

در این مثال، Fold Expression برای بررسی تمام اعضای Pack استفاده شده است.

اما با تغییرات مربوط به P2963R3، ارتباط Constraintهای مبتنی بر چنین Fold Expressionهایی در فرآیند Subsumption نیز قابل بررسی دقیق‌تری خواهد بود.

این موضوع هنگام طراحی Overloadهای Variadic اهمیت زیادی دارد.

### **بررسی تغییر رفتار Overload Selection**

یکی از مهم‌ترین نکاتی که هنگام مهاجرت پروژه‌های قدیمی به ++C26 باید در نظر گرفت، تغییر احتمالی نتیجه Overload Resolution است.

به مثال زیر توجه کنید:

```cpp
#include <concepts>

template<typename T>
concept Basic = std::integral<T>;

template<typename T>
concept Advanced = Basic<T> && std::signed_integral<T>;

template<typename... Ts>
    requires (Basic<Ts> && ...)
void execute(Ts...);

template<typename... Ts>
    requires (Advanced<Ts> && ...)
void execute(Ts...);

int main() {
    execute(10, 20, 30);
}
```

در این مثال:

- Overload اول تمام نوع‌های Integral را می‌پذیرد.
- Overload دوم فقط Signed Integralها را می‌پذیرد.

بنابراین Overload دوم محدودیت دقیق‌تری دارد.

در ++C26، قواعد جدید Fold-Expanded Constraint امکان تشخیص رابطه Subsumption بین این دو Constraint را فراهم می‌کنند.

در نتیجه Overload دوم انتخاب می‌شود.

نکته مهم این است که هنگام ارتقای پروژه از ++C23 به ++C26 نباید فرض کنیم تمام Overloadها دقیقاً مانند قبل انتخاب خواهند شد.

به‌خصوص در پروژه‌هایی که از Concepts و Variadic Templates به‌صورت گسترده استفاده می‌کنند، بهتر است موارد زیر بررسی شوند:

- Overloadهایی که Fold Expression دارند.
- Conceptهایی که از Conceptهای دیگر ساخته شده‌اند.
- تابع‌هایی که چند Requires Clause دارند.
- Templateهایی که چند Parameter Pack دریافت می‌کنند.
- مواردی که قبلاً Ambiguous بوده‌اند.

### **نکات مهم در طراحی و استفاده از قابلیت‌های جدید**

تغییرات ++C26 امکانات بیشتری برای طراحی Generic APIها فراهم می‌کنند، اما استفاده از آن‌ها همیشه به معنای طراحی بهتر نیست.

چند نکته مهم:

**۱. از Template Parameterهای پیچیده فقط در صورت نیاز استفاده کنید.**

اگر یک Template صرفاً با دریافت یک Type Parameter معمولی قابل طراحی است، لزومی ندارد حتماً از Concept Template Parameter یا Variable Template Template Parameter استفاده کنید.

**۲. Conceptها را برای بیان محدودیت‌های معنایی به کار ببرید.**

استفاده از Conceptهای قابل استفاده مجدد، خوانایی API را افزایش می‌دهد و باعث می‌شود محدودیت‌های نوعی در یک محل تعریف شوند.

**۳. به Constraint Subsumption بیش از حد متکی به شباهت ظاهری نباشید.**

دو Constraint که از نظر منطقی مشابه به نظر می‌رسند، الزاماً Atomic Constraintهای معادل ندارند.

**۴. Fold Expressionهای پیچیده را تا حد امکان ساده نگه دارید.**

هرچقدر ساختار Constraint پیچیده‌تر باشد، بررسی رفتار Overload Resolution نیز دشوارتر خواهد شد.

**۵. در استفاده از C-style Variadic Functions از Syntax جدیدتر استفاده کنید.**

نوشتن کاما قبل از Ellipsis Parameter از ابهام جلوگیری می‌کند.

**۶. از قابلیت‌های جدید Standard Library در کنار امکانات زبان استفاده کنید.**

پشتیبانی `std::integer_sequence` از Structured Bindings می‌تواند بسیاری از Helperهای قدیمی را ساده‌تر کند.

**۷. به تفاوت Compiler Support و Standard Support توجه کنید.**

استاندارد شدن یک قابلیت به این معنی نیست که تمام Compilerها و Standard Libraryها بلافاصله از آن پشتیبانی می‌کنند.

برای استفاده عملی باید وضعیت پشتیبانی Compiler و Library مورد استفاده را بررسی کنید.

## **محدودیت‌ها و نکات مربوط به Compiler Support**

در زمان استفاده از امکانات ++C26 باید بین سه موضوع تفاوت قائل شویم:

- تصویب یک Proposal توسط WG21.
- انتشار نسخه نهایی استاندارد ISO.
- پیاده‌سازی قابلیت توسط Compiler و Standard Library.

این سه مرحله الزاماً هم‌زمان اتفاق نمی‌افتند.

همچنین برخی قابلیت‌ها در Core Language قرار دارند و برخی دیگر به Standard Library وابسته‌اند.

برای مثال:

| قابلیت                                      | نوع تغییر        |
| ------------------------------------------- | ---------------- |
| Concept Template Parameters                 | Core Language    |
| Variable Template Template Parameters       | Core Language    |
| Template Parameter Initialization           | Core Language    |
| Fold Expression Constraint Ordering         | Core Language    |
| Oxford Variadic Comma                       | Core Language    |
| CTAD برای Type Template Template Parameters | Core Language    |
| Structured Bindings برای integer_sequence   | Standard Library |

برای بررسی وضعیت پیاده‌سازی می‌توانید از منابع زیر استفاده کنید:

- [cppreference – Compiler Support](https://en.cppreference.com/w/cpp/compiler_support?utm_source=chatgpt.com)
- [GCC C++ Status](https://gcc.gnu.org/projects/cxx-status.html?utm_source=chatgpt.com)
- [Clang C++ Status](https://clang.llvm.org/cxx_status.html?utm_source=chatgpt.com)
- [MSVC C++ Conformance](https://learn.microsoft.com/en-us/cpp/overview/visual-cpp-language-conformance?utm_source=chatgpt.com)

## **جمع‌بندی**

تغییرات مربوط به Template و Constraint در ++C26 را می‌توان در چند محور اصلی خلاصه کرد:

| موضوع                                 | دستاورد اصلی                                                       |
| ------------------------------------- | ------------------------------------------------------------------ |
| Concept Template Parameters           | امکان دریافت مستقیم Concept به‌عنوان Template Parameter            |
| Variable Template Template Parameters | امکان دریافت مستقیم Variable Template                              |
| Template Parameter Initialization     | مشخص‌تر شدن قواعد Initialization پارامترهای Class Type             |
| Fold Expression Ordering              | بهبود Constraint Subsumption و Overload Resolution                 |
| Oxford Variadic Comma                 | Deprecate شدن Syntax قدیمی Ellipsis Parameter بدون کاما            |
| integer_sequence                      | پشتیبانی از Structured Bindings و Expansion Statements             |
| CTAD                                  | امکان استفاده صحیح‌تر از CTAD در Type Template Template Parameters |

در مجموع، جهت‌گیری این تغییرات افزایش قدرت Generic Programming، کاهش نیاز به Wrapperهای اضافی، بهبود قابلیت استفاده مجدد از Templateها و قابل پیش‌بینی‌تر شدن Overload Resolution است.

## **منابع و مقالات WG21**

برای مطالعه جزئیات فنی و متن اصلی پیشنهادها، مقالات زیر منابع اصلی این مستند هستند.

| Proposal                                                                                                      | عنوان                                                                          |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| [P2841R7](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2841r7.pdf?utm_source=chatgpt.com)        | Concept and variable-template template-parameters                              |
| [P2308R1](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2308r1.html?utm_source=chatgpt.com)       | Template parameter initialization                                              |
| [P2963R3](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2963r3.pdf?utm_source=chatgpt.com)        | Ordering of constraints involving fold expressions                             |
| [P3176R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3176r1.html?utm_source=chatgpt.com)           | The Oxford variadic comma                                                      |
| [P1789R3](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p1789r3.pdf?utm_source=chatgpt.com)        | Library Support for Expansion Statements                                       |
| [P3865R3](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3865r3.pdf?utm_source=chatgpt.com#page=2) | Class template argument deduction (CTAD) for type template template parameters |

**نکته تاریخی:** P3865R3 در سال ۲۰۲۶ منتشر و در جلسه مارس ۲۰۲۶ برای اعمال در Working Paper استاندارد پذیرفته شد. P1789R3 نیز یک پیشنهاد Library است که برای ++C26 پذیرفته شده است. بنابراین هنگام مطالعه تاریخچه این تغییرات، شماره Revision و تاریخ تصویب هر Proposal را در نظر بگیرید.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.open-std.org\&sz=32)

open-std.org+2


---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>