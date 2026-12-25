<div align="center">

[🇺🇸 English](../../en/cpp26/expansion-statements.md) | [🇮🇷 فارسی](./expansion-statements.md)

</div>

---

# **معرفی Expansion Statements در ++C26**

## **مقدمه**

یکی از قابلیت‌های مهم ++C26 برای توسعه‌دهندگان حرفه‌ای، مکانیزمی به نام **Expansion Statements** است که امکان تکرار Compile-time دستورات و تولید ساختارهای کد را بدون نیاز به پیاده‌سازی الگوهای پیچیده Template Metaprogramming فراهم می‌کند.

این قابلیت با استفاده از ساختار جدید `template for` معرفی شده است و به برنامه‌نویس اجازه می‌دهد روی مجموعه‌ای از عناصر در زمان کامپایل پیمایش کند و برای هر عنصر، یک نسخه مستقل از مجموعه دستورات مشخص‌شده ایجاد کند.

برای درک اهمیت این قابلیت، باید به یکی از مشکلات رایج در نسخه‌های قبلی ++C توجه کنیم.

فرض کنید یک `std::tuple` شامل چند عنصر با Typeهای متفاوت داریم و می‌خواهیم عملیاتی را روی تمام عناصر آن انجام دهیم. از آنجا که عناصر Tuple ممکن است Typeهای متفاوتی داشته باشند، نمی‌توان از یک حلقه معمولی `for` برای پیمایش آن‌ها استفاده کرد؛ زیرا Type متغیر حلقه باید در تمام Iterationها یکسان باشد.

در نسخه‌های قبلی ++C، معمولاً از روش‌های زیر استفاده می‌شد:

- استفاده از Recursive Templates
- استفاده از Fold Expressions
- استفاده از `std::index_sequence` همراه با Lambdaهای دارای Template Parameters
- استفاده از کتابخانه‌هایی مانند Boost.Hana
- استفاده از Helper Functions و Variadic Templates

این روش‌ها همچنان کاربردی هستند، اما در بسیاری از موارد باعث افزایش پیچیدگی کد، دشوارتر شدن Debugging و افزایش هزینه Compile-time می‌شوند.

قابلیت Expansion Statements این مسئله را در سطح خود زبان حل می‌کند.

به کمک این قابلیت، می‌توان مستقیماً نوشت:

```cpp
#include <iostream>
#include <tuple>

int main() {
    auto values = std::tuple{42, 3.14, 'A'};

    template for (auto value : values) {
        std::cout << value << '\n';
    }
}
```

در این مثال، کامپایلر برای هر عنصر Tuple یک نسخه مستقل از بدنه `template for` ایجاد می‌کند.

در نتیجه، Type متغیر `value` در هر Expansion می‌تواند متفاوت باشد:

- در Expansion اول، Type برابر `int` است.
- در Expansion دوم، Type برابر `double` است.
- در Expansion سوم، Type برابر `char` است.

بنابراین، برخلاف حلقه‌های Runtime، نیازی نیست تمام عناصر دارای Type یکسان باشند.

از دیدگاه طراحی زبان، این قابلیت نوعی Compile-time Code Generation است که مستقیماً در Syntax زبان قرار گرفته است.

## **جایگاه Expansion Statements در استاندارد ++C**

قابلیت Expansion Statements با Proposal شماره P1306 معرفی شد و نسخه نهایی آن در سند **P1306R5 – Expansion Statements** ارائه شده است.

این Proposal در سال ۲۰۲۵ برای استاندارد ++C26 پذیرفته شد.

همچنین Proposal دیگری با شماره **P1789R3 – Library Support for Expansion Statements** امکانات کتابخانه استاندارد را برای استفاده بهتر از این قابلیت توسعه داد.

این دو Proposal مسئولیت‌های متفاوتی دارند:

| Proposal | مسئولیت                                                                 |
| -------- | ----------------------------------------------------------------------- |
| P1306R5  | معرفی Syntax و Semantics مربوط به `template for`                        |
| P1789R3  | اضافه کردن پشتیبانی از Structured Bindings برای `std::integer_sequence` |

نکته مهم این است که Expansion Statements یک قابلیت زبانی هستند، درحالی‌که تغییرات P1789R3 مربوط به Standard Library هستند.

بنابراین، برای استفاده از قابلیت اصلی به Compiler دارای پشتیبانی از Expansion Statements و برای استفاده از قابلیت جدید `std::integer_sequence` به پیاده‌سازی کتابخانه استاندارد سازگار نیز نیاز داریم.

## **مفهوم اصلی Expansion Statements**

### **تفاوت Compile-time Iteration و Runtime Iteration**

در یک حلقه معمولی، مانند `for`، دستورات بدنه حلقه در زمان اجرای برنامه تکرار می‌شوند.

برای مثال:

```cpp
#include <iostream>

int main() {
    int values[] = {10, 20, 30};

    for (int value : values) {
        std::cout << value << '\n';
    }
}
```

در این مثال، یک حلقه Runtime داریم که در زمان اجرا سه بار اجرا می‌شود.

اما در Expansion Statement، کامپایلر به‌جای تولید یک حلقه Runtime، بدنه دستورات را به تعداد عناصر ورودی Expand می‌کند.

برای مثال:

```cpp
#include <iostream>
#include <array>

int main() {
    constexpr std::array values{10, 20, 30};

    template for (constexpr int value : values) {
        static_assert(value > 0);
        std::cout << value << '\n';
    }
}
```

در این مثال، سه نسخه مستقل از دستورات بدنه تولید می‌شود.

مفهوم مهم این است که `static_assert` برای هر مقدار به‌صورت جداگانه بررسی می‌شود.

به‌عبارت دیگر، Expansion Statements اجازه می‌دهند اطلاعاتی که در زمان کامپایل در دسترس هستند، در ساختار دستورات برنامه مورد استفاده قرار بگیرند.

### **تفاوت با حلقه‌های constexpr**

ممکن است این سؤال مطرح شود که چرا باید از `template for` استفاده کنیم، درحالی‌که از ++C20 می‌توان حلقه‌های `constexpr` داشت؟

حلقه‌های `constexpr` امکان اجرای یک حلقه در Constant Evaluation را فراهم می‌کنند، اما به‌خودی‌خود باعث ایجاد یک نسخه مستقل از دستورات برای هر عنصر نمی‌شوند.

برای مثال:

```cpp
#include <array>

constexpr int calculate() {
    constexpr std::array values{1, 2, 3};

    int result = 0;

    for (int value : values) {
        result += value;
    }

    return result;
}

static_assert(calculate() == 6);
```

در این مثال، حلقه در زمان کامپایل ارزیابی می‌شود، اما همچنان یک حلقه با یک Type مشخص برای متغیر `value` است.

در مقابل، Expansion Statement برای هر عنصر یک Instantiation مستقل از بدنه ایجاد می‌کند.

این تفاوت زمانی اهمیت پیدا می‌کند که بخواهیم:

- از Type متفاوت هر عنصر استفاده کنیم.
- برای هر عنصر یک Template Instantiation متفاوت ایجاد کنیم.
- از `static_assert` وابسته به هر عنصر استفاده کنیم.
- Declarationهای متفاوتی تولید کنیم.
- عملیات Reflection را روی اعضای یک Type انجام دهیم.

بنابراین، Expansion Statements جایگزین حلقه‌های `constexpr` نیستند؛ بلکه مسئله متفاوتی را حل می‌کنند.

## **ساختار و Syntax دستور template for**

### **ساختار عمومی**

ساختار اصلی Expansion Statement به شکل زیر است:

```cpp
template for (
    init-statement
    for-range-declaration : expansion-initializer
) {
    // Repeated statement body
}
```

ساختار ساده‌تر آن به شکل زیر نوشته می‌شود:

```cpp
template for (auto element : collection) {
    // Repeated code
}
```

اجزای Syntax عبارت‌اند از:

| بخش                     | توضیح                                   |
| ----------------------- | --------------------------------------- |
| `template for`          | معرفی Expansion Statement               |
| `init-statement`        | بخش اختیاری برای مقداردهی اولیه         |
| `for-range-declaration` | Declaration متغیر یا Structured Binding |
| `expansion-initializer` | منبع عناصر Expansion                    |
| `compound-statement`    | مجموعه دستورات تکرارشونده               |

برخلاف حلقه معمولی `for`، بخش `init-statement` در این ساختار اختیاری است و می‌تواند شامل یک Declaration یا Expression باشد.

برای مثال:

```cpp
#include <array>
#include <iostream>

int main() {
    constexpr std::array values{10, 20, 30};

    template for (
        int offset = 5;
        constexpr int value : values
    ) {
        static_assert(value > 0);
        std::cout << value + offset << '\n';
    }
}
```

در این مثال، `offset` در Scope بیرونی Expansion Statement تعریف می‌شود و در تمام Expansionها قابل استفاده است.

نکته مهم این است که `init-statement` یک بار اجرا یا مقداردهی می‌شود، نه اینکه برای هر Expansion مجدداً ایجاد شود.

### **استفاده از constexpr در Declaration**

یکی از قابلیت‌های مهم این Syntax امکان استفاده از `constexpr` برای متغیر Expansion است.

برای مثال:

```cpp
#include <array>

int main() {
    constexpr std::array values{2, 4, 6};

    template for (constexpr int value : values) {
        static_assert(value % 2 == 0);
    }
}
```

در این مثال، هر متغیر `value` به‌صورت یک Constant Expression در دسترس است.

این ویژگی برای عملیات زیر اهمیت زیادی دارد:

- استفاده از مقدار عنصر در Template Arguments
- استفاده از مقدار عنصر در `static_assert`
- تولید Declarationهای وابسته به مقادیر Compile-time
- استفاده از Reflection
- انجام عملیات Type-level و Value-level

البته استفاده از `constexpr` به معنی Constant بودن خود Collection در تمام شرایط نیست؛ بلکه باید Initialization و شرایط Constant Evaluation مربوط به Expansion نیز معتبر باشند.

### **تفاوت Expansion Statement با Template Expansion**

در ++C از مدت‌ها قبل قابلیت Pack Expansion وجود داشته است.

برای مثال:

```cpp
template <typename... Types>
struct TypeList {};
```

می‌توان Pack را به شکل زیر Expand کرد:

```cpp
template <typename... Types>
using TupleType = std::tuple<Types...>;
```

این قابلیت برای تولید لیست Typeها، Function Arguments و Template Arguments بسیار کاربردی است.

اما Pack Expansion سنتی محدودیت‌هایی دارد:

- معمولاً باید در Contextهای مشخصی از زبان استفاده شود.
- برای تولید مجموعه‌ای از دستورات مستقل، Syntax مناسبی ندارد.
- برای اجرای عملیات مختلف روی هر عنصر، اغلب به Fold Expression یا Helper Template نیاز است.

در مقابل، `template for` امکان قرار دادن مجموعه‌ای از Statements در بدنه Expansion را فراهم می‌کند.

به همین دلیل، Expansion Statements را نباید صرفاً Syntax جدیدی برای Pack Expansion در نظر گرفت؛ این قابلیت یک مکانیزم مستقل برای تکرار Compile-time دستورات است.

## **انواع Expansion Initializer**

یکی از مهم‌ترین بخش‌های P1306R5، پشتیبانی از سه نوع منبع Expansion است.

این منابع عبارت‌اند از:

- Expression Lists
- Compile-time Ranges
- Destructurable Objects

کامپایلر بر اساس شکل و ویژگی‌های `expansion-initializer` مشخص می‌کند که کدام نوع Expansion باید انجام شود.

### **پیمایش Expression List**

اولین روش، استفاده از یک Brace-enclosed Expression List است.

برای مثال:

```cpp
#include <iostream>

template <typename... Types>
void print_values(Types... values) {
    template for (auto value : {values...}) {
        std::cout << value << '\n';
    }
}

int main() {
    print_values(10, 20, 30);
}
```

در این مثال:

```cpp
{values...}
```

یک Expansion Initializer از نوع Expression List است.

کامپایلر برای هر Expression موجود در لیست، یک Expansion مستقل تولید می‌کند.

مفهوم مهم این است که Expression List لزوماً نباید تنها شامل یک Pack Expansion باشد.

برای مثال:

```cpp
template <typename... Types>
void process(Types... values) {
    template for (auto value : {0, values..., 100}) {
        process_value(value);
    }
}
```

در این مثال، لیست شامل سه بخش است:

- مقدار ثابت `0`
- عناصر Pack
- مقدار ثابت `100`

بنابراین، می‌توان چند Expression مختلف را در یک Expansion Initializer ترکیب کرد.

این قابلیت یکی از دلایل انتخاب Syntax مبتنی بر Brace-enclosed List در طراحی نهایی P1306 است.

### **نکته مهم درباره Typeهای متفاوت**

در مثال‌های قبلی، عناصر دارای Typeهای سازگار بودند.

اما Brace-enclosed Initializer List در ++C محدودیت‌هایی درباره Type عناصر دارد.

برای مثال، کد زیر لزوماً معتبر نیست:

```cpp
template <typename... Types>
void process(Types... values) {
    template for (auto value : {values...}) {
        process_value(value);
    }
}
```

اگر Pack شامل Typeهای متفاوت و غیرقابل تبدیل به یک Type مشترک باشد، Expression List معتبر نخواهد بود.

برای مثال، ترکیب `int`، `std::string` و یک Type سفارشی معمولاً نمی‌تواند به‌عنوان عناصر یک `std::initializer_list` مشترک مورد استفاده قرار بگیرد.

برای پیمایش Heterogeneous Pack بهتر است از یک Tuple یا یک روش مناسب دیگر استفاده شود.

این تفاوت بسیار مهم است: پشتیبانی از Heterogeneous Expansion به این معنی نیست که هر Brace-enclosed List می‌تواند عناصر دارای Typeهای نامرتبط داشته باشد.

### **پیمایش Rangeهای قابل ارزیابی در زمان کامپایل**

نوع دوم Expansion از یک Range به‌عنوان ورودی استفاده می‌کند.

برای مثال:

```cpp
#include <array>
#include <iostream>

int main() {
    constexpr std::array values{10, 20, 30};

    template for (constexpr int value : values) {
        static_assert(value > 0);
        std::cout << value << '\n';
    }
}
```

در این حالت، کامپایلر Range را دریافت می‌کند و تعداد عناصر آن را در زمان کامپایل مشخص می‌کند.

بر اساس P1306R5، یک Expression برای Iterating Expansion باید شرایط مشخصی داشته باشد.

از جمله:

- دارای `begin` و `end` معتبر باشد.
- از الگوی Range مورد استفاده در Range-based For پشتیبانی کند.
- Expression مربوط به Range یک Constant Expression معتبر باشد.
- تعداد عناصر آن در Constant Evaluation قابل محاسبه باشد.

نکته مهم این است که صرفاً `constexpr` بودن متغیر حلقه کافی نیست؛ خود Range نیز باید شرایط لازم برای Expansion را داشته باشد.

همچنین Rangeهای نامحدود یا Rangeهایی که اندازه آن‌ها در زمان کامپایل قابل تعیین نیست، برای این نوع Expansion مناسب نیستند.

### **تفاوت با std::ranges::range**

در اینجا باید میان مفهوم `std::ranges::range` و شرایط Expansion Iterable تفاوت قائل شویم.

مفهوم `std::ranges::range` در ++C20 به یک Type نیاز دارد که عملیات `begin` و `end` را پشتیبانی کند.

اما Expansion Statement علاوه بر نیاز به قابلیت پیمایش، باید بتواند تعداد عناصر Range را در زمان کامپایل مشخص کند.

بنابراین، هر Range معتبر در ++C20 الزاماً برای Expansion Statement مناسب نیست.

برای مثال، یک Range مبتنی بر ورودی Runtime که تعداد عناصر آن از فایل یا Network دریافت می‌شود، معمولاً نمی‌تواند منبع Expansion باشد.

### **پیمایش Tuple-like Objects**

نوع سوم Expansion برای Objectهایی است که قابلیت Structured Binding دارند.

این قابلیت یکی از مهم‌ترین کاربردهای Expansion Statements محسوب می‌شود.

برای مثال:

```cpp
#include <iostream>
#include <tuple>

int main() {
    auto values = std::tuple{42, 3.14, 'A'};

    template for (auto value : values) {
        std::cout << value << '\n';
    }
}
```

در این مثال، Tuple دارای سه عنصر با Typeهای متفاوت است.

کامپایلر بر اساس Structured Binding Protocol، عناصر Tuple را استخراج می‌کند و برای هر عنصر یک Expansion مستقل می‌سازد.

این مکانیزم تنها محدود به `std::tuple` نیست.

انواع زیر نیز می‌توانند در این دسته قرار بگیرند:

- `std::pair`
- `std::array`
- C-style Arrays
- Structهای قابل Structured Binding
- Typeهای سفارشی دارای Tuple Protocol معتبر

برای مثال، یک Struct ساده نیز می‌تواند مورد استفاده قرار بگیرد:

```cpp
#include <iostream>

struct User {
    int id;
    double score;
    bool active;
};

int main() {
    User user{100, 95.5, true};

    template for (auto value : user) {
        std::cout << value << '\n';
    }
}
```

در این مثال، سه عضو Struct به‌صورت مستقل Expand می‌شوند.

نکته مهم این است که قواعد Structured Binding در ++C همچنان تعیین می‌کنند یک Type قابلیت Destructuring دارد یا خیر.

### **اولویت Range نسبت به Tuple**

بر اساس طراحی P1306R5، اگر یک Type هم به‌عنوان Range و هم به‌عنوان Tuple قابل تفسیر باشد، تفسیر Range در اولویت قرار می‌گیرد.

این تصمیم برای جلوگیری از ابهام در Typeهایی اتخاذ شده است که هم قابلیت پیمایش دارند و هم قابلیت Structured Binding.

برای مثال، یک `std::ranges::subrange` می‌تواند از دو دیدگاه تفسیر شود:

- به‌عنوان Range شامل عناصر بین دو Iterator
- به‌عنوان یک Object قابل Structured Binding شامل دو Iterator

در چنین شرایطی، Range Interpretation انتخاب می‌شود.

اگر به‌جای Range بخواهیم از Structured Binding استفاده کنیم، می‌توان ابتدا Object را به اجزای موردنظر تبدیل کرد.

برای مثال:

```cpp
template <typename T>
constexpr auto into_tuple(T const& value) {
    auto [...parts] = value;
    return std::tie(parts...);
}
```

در این مثال، Structured Binding Pack معرفی‌شده در ++C26 برای استخراج اجزای Object استفاده شده است.

## **نحوه Expansion و رفتار Declarationها**

### **تولید نسخه‌های مستقل از دستورات**

مهم‌ترین ویژگی Expansion Statements این است که هر Expansion یک Instantiation مستقل از بدنه دستورات ایجاد می‌کند.

برای مثال:

```cpp
#include <tuple>

int main() {
    auto values = std::tuple{10, 3.14, 'A'};

    template for (auto value : values) {
        using ValueType = decltype(value);

        static_assert(sizeof(ValueType) > 0);
    }
}
```

از دید مفهومی، کامپایلر سه نسخه از بدنه تولید می‌کند.

نسخه اول با `int`، نسخه دوم با `double` و نسخه سوم با `char` کار می‌کند.

در نتیجه، هر Expansion می‌تواند عملیات Type-dependent متفاوتی داشته باشد.

این موضوع یکی از تفاوت‌های اساسی آن با Runtime Iteration است.

### **رفتار Scope در Expansion**

هر Expansion دارای Scope مستقل است.

برای مثال:

```cpp
#include <array>

int main() {
    constexpr std::array values{1, 2, 3};

    template for (int value : values) {
        int result = value * 2;
        process(result);
    }
}
```

در این مثال، هر بار متغیر `result` در Scope مستقل خود تعریف می‌شود.

بنابراین، Declarationهای مشابه در Expansionهای مختلف با یکدیگر تداخل نام ندارند.

از نظر مفهومی، ساختار زیر به Expansion Statement نزدیک است:

```cpp
{
    {
        int value = 1;
        int result = value * 2;
        process(result);
    }

    {
        int value = 2;
        int result = value * 2;
        process(result);
    }

    {
        int value = 3;
        int result = value * 2;
        process(result);
    }
}
```

البته این کد صرفاً نمایش مفهومی رفتار Expansion است و جایگزین رسمی تمام قواعد Semantic آن نیست.

### **Scope متغیر Expansion**

متغیری که در `for-range-declaration` تعریف می‌شود، فقط در بدنه Expansion مربوط به خودش قابل استفاده است.

برای مثال:

```cpp
#include <array>

int main() {
    constexpr std::array values{10, 20, 30};

    template for (auto value : values) {
        process(value);
    }

    // value is not accessible here
}
```

در این مثال، پس از پایان Expansion Statement، متغیر `value` در Scope بیرونی وجود ندارد.

### **رفتار init-statement**

بخش `init-statement` خارج از Scope داخلی Expansionها قرار می‌گیرد.

برای مثال:

```cpp
#include <array>

int main() {
    constexpr std::array values{1, 2, 3};

    template for (
        int total = 0;
        int value : values
    ) {
        total += value;
        process(total);
    }
}
```

در این مثال، `total` یک متغیر مشترک میان Expansionها است و برخلاف `value` در Scope هر Expansion مجدداً تعریف نمی‌شود.

البته باید توجه داشت که این Declaration در زمان اجرای برنامه نیز رفتار معمول خود را دارد؛ Expansion Statement به‌خودی‌خود تمام عملیات بدنه را به Compile-time منتقل نمی‌کند.

### **تولید Declarationهای وابسته به Type**

یکی از کاربردهای مهم Expansion Statements، تعریف Typeهای مختلف در هر Expansion است.

برای مثال:

```cpp
#include <tuple>

template <typename... Types>
struct TypeContainer {
    std::tuple<Types...> values;

    void process() {
        template for (auto value : values) {
            using CurrentType = decltype(value);

            process_type<CurrentType>();
        }
    }
};
```

در این مثال، هر بار `CurrentType` با Type متفاوتی تعریف می‌شود.

از آنجا که هر Expansion یک Scope مستقل دارد، استفاده از نام یکسان برای Aliasها مشکلی ایجاد نمی‌کند.

### **محدودیت Declarationها**

با وجود انعطاف بالای Expansion Statements، هر نوع Declaration را نمی‌توان بدون محدودیت در `for-range-declaration` قرار داد.

برای مثال، Declaration باید از قواعد مشخص‌شده در Syntax پیروی کند.

همچنین تعریف Class یا Enumeration مستقیماً در `decl-specifier-seq` مربوط به `for-range-declaration` مجاز نیست.

با این حال، می‌توان Class یا Typeهای موردنیاز را در بدنه Expansion تعریف کرد، مشروط بر اینکه سایر قواعد زبان رعایت شوند.

## **تعامل با Structured Bindings و Parameter Packs**

### **معرفی Structured Binding Packs**

یکی از قابلیت‌های مرتبط با Expansion Statements در ++C26، امکان معرفی Pack از طریق Structured Binding است.

این قابلیت با Proposal شماره P1061 توسعه پیدا کرده است.

برای مثال:

```cpp
#include <tuple>

int main() {
    auto values = std::tuple{10, 20, 30};

    auto [...elements] = values;
}
```

در این مثال، به‌جای تعریف چند متغیر مستقل، یک Pack به نام `elements` ایجاد می‌شود.

این Pack می‌تواند در سایر مکانیزم‌های Template مانند Fold Expressions و Pack Expansion مورد استفاده قرار بگیرد.

برای مثال:

```cpp
#include <tuple>

template <typename... Types>
constexpr auto sum(const Types&... values) {
    return (values + ...);
}

int main() {
    constexpr auto values = std::tuple{10, 20, 30};

    constexpr auto [...elements] = values;

    static_assert(sum(elements...) == 60);
}
```

در این مثال:

- Structured Binding Pack عناصر Tuple را استخراج می‌کند.
- عملگر `...` عناصر Pack را به‌عنوان آرگومان تابع Expand می‌کند.
- Fold Expression مجموع مقادیر را محاسبه می‌کند.

این قابلیت وابستگی به Lambdaهای دارای Template Parameters را در بسیاری از الگوهای قدیمی کاهش می‌دهد.

### **تفاوت Structured Binding Pack و Expansion Statement**

این دو قابلیت به یک مسئله مرتبط هستند، اما کاربرد یکسانی ندارند.

| ویژگی                     | Structured Binding Pack          | Expansion Statement               |
| ------------------------- | -------------------------------- | --------------------------------- |
| هدف                       | ایجاد Parameter Pack             | تکرار Statements                  |
| خروجی اصلی                | Pack                             | مجموعه Instantiationها            |
| کاربرد با Fold Expression | بله                              | به‌صورت مستقیم موضوع اصلی آن نیست |
| تولید Declaration مستقل   | از طریق Pack و Expansionهای دیگر | بله                               |
| نیاز به Loop Body         | خیر                              | بله                               |

در واقع، Structured Binding Pack می‌تواند برای تولید Pack موردنیاز Fold Expressionها استفاده شود، درحالی‌که `template for` برای اجرای یک مجموعه عملیات مستقل روی عناصر مناسب است.

### **استفاده هم‌زمان از Pack و template for**

این دو قابلیت می‌توانند در کنار یکدیگر استفاده شوند.

برای مثال:

```cpp
#include <tuple>

template <typename... Types>
void process_all(const Types&... values) {
    auto tuple = std::tie(values...);

    template for (auto value : tuple) {
        process(value);
    }
}
```

در این مثال، ابتدا یک Tuple از عناصر Pack ساخته می‌شود و سپس Expansion Statement روی عناصر آن اجرا می‌شود.

این روش برای بسیاری از عملیات Heterogeneous مناسب است.

## **تعامل با std::integer_sequence**

### **معرفی std::integer_sequence**

یکی از مهم‌ترین کاربردهای `std::integer_sequence` در ++C11، تولید Sequenceهای عددی در زمان کامپایل بوده است.

این Type معمولاً برای تولید Indexهای موردنیاز Template Metaprogramming استفاده می‌شود.

برای مثال:

```cpp
#include <utility>

template <std::size_t... Indices>
void process_indices(std::index_sequence<Indices...>) {
    ((process_index<Indices>()), ...);
}

int main() {
    process_indices(std::make_index_sequence<5>{});
}
```

در این مثال، `std::make_index_sequence` یک Sequence شامل اعداد صفر تا چهار تولید می‌کند.

این الگو کاربرد زیادی دارد، اما نیازمند تعریف یک Function Template یا Lambda برای دریافت Pack است.

Proposal شماره P1789R3 این محدودیت را تا حد زیادی برطرف می‌کند.

### **تغییرات P1789R3**

هدف اصلی P1789R3 این است که `std::integer_sequence` از Structured Binding Protocol پشتیبانی کند.

برای رسیدن به این هدف، اجزای زیر به کتابخانه استاندارد اضافه می‌شوند:

- پشتیبانی از `std::tuple_size`
- پشتیبانی از `std::tuple_element`
- Overloadهای مناسب برای `get<Index>()`

در نتیجه، یک `std::integer_sequence` می‌تواند مانند یک Tuple از اعداد در Structured Binding استفاده شود.

این Proposal در نشست Kona سال ۲۰۲۵ برای ++C26 پذیرفته شد.

### **استفاده از std::index_sequence با template for**

یکی از کاربردهای مهم این تغییر، پیمایش مستقیم Indexها است.

برای مثال:

```cpp
#include <utility>
#include <iostream>

int main() {
    template for (
        constexpr std::size_t index :
        std::make_index_sequence<5>{}
    ) {
        std::cout << index << '\n';
    }
}
```

در این مثال، مقادیر زیر به‌صورت مستقل Expand می‌شوند:

```plaintext
0
1
2
3
4
```

نکته مهم این است که نیازی به تعریف یک Lambda با Template Parameter Pack نداریم.

### **استفاده از Structured Binding Pack با integer_sequence**

روش دیگر، استخراج مستقیم مقادیر Sequence به شکل Pack است:

```cpp
#include <utility>

int main() {
    constexpr auto [...indices] =
        std::make_index_sequence<5>();

    static_assert(sizeof...(indices) == 5);

    auto values = {indices...};
}
```

در این مثال، `indices` یک Pack از مقادیر Compile-time است.

بنابراین، می‌توان از آن در Fold Expressionها، Pack Expansionها و Template Arguments استفاده کرد.

### **پیمایش هم‌زمان چند Sequence**

یکی از محدودیت‌های مهم `template for` این است که به‌صورت مستقیم Index متناظر با هر عنصر را برای پیمایش موازی چند Sequence در اختیار برنامه‌نویس قرار نمی‌دهد.

فرض کنید دو Tuple داریم و می‌خواهیم عناصر متناظر آن‌ها را با یکدیگر مقایسه کنیم.

در چنین شرایطی، `std::index_sequence` راه‌حل مناسبی است.

با پشتیبانی P1789R3 می‌توان نوشت:

```cpp
#include <tuple>
#include <utility>

template <typename... LeftTypes, typename... RightTypes>
constexpr bool equal(
    const std::tuple<LeftTypes...>& left,
    const std::tuple<RightTypes...>& right
) {
    static_assert(sizeof...(LeftTypes) == sizeof...(RightTypes));

    template for (
        constexpr std::size_t index :
        std::make_index_sequence<sizeof...(LeftTypes)>{}
    ) {
        if (std::get<index>(left) != std::get<index>(right)) {
            return false;
        }
    }

    return true;
}
```

در این مثال، هر Index به‌صورت Compile-time در دسترس است و امکان دسترسی به عناصر متناظر دو Tuple را فراهم می‌کند.

این روش برای مقایسه، Copy، Move و عملیات مشابه روی Tupleها کاربرد دارد.

### **جایگزینی الگوی Lambda Template**

پیش از ++C26، یکی از روش‌های متداول تولید Pack از Indexها، استفاده از Lambdaهای دارای Template Parameters بود.

برای مثال:

```cpp
#include <utility>

template <std::size_t Count>
void process() {
    []<std::size_t... Indices>(
        std::index_sequence<Indices...>
    ) {
        ((process_index<Indices>()), ...);
    }(std::make_index_sequence<Count>{});
}
```

در ++C26 می‌توان در بسیاری از موارد از Structured Binding Pack استفاده کرد:

```cpp
#include <utility>

template <std::size_t Count>
void process() {
    constexpr auto [...indices] =
        std::make_index_sequence<Count>();

    (process_index<indices>(), ...);
}
```

مزیت این روش آن است که دیگر نیازی به تعریف Lambda اضافی و ایجاد Function Scope جدید نداریم.

البته این دو روش از نظر کامل بودن قابلیت‌ها یکسان نیستند و انتخاب میان آن‌ها به نوع عملیاتی که قرار است انجام شود بستگی دارد.

## **تعامل با Static Reflection**

### **معرفی Static Reflection در ++C26**

یکی از مهم‌ترین دلایل اهمیت Expansion Statements، تعامل مستقیم آن‌ها با Static Reflection است.

قابلیت Static Reflection به برنامه‌نویس اجازه می‌دهد اطلاعات مربوط به Typeها، اعضای Classها، Functionها و سایر موجودیت‌های زبان را در زمان کامپایل بررسی کند.

Proposal اصلی این قابلیت P2996 است.

در این مکانیزم، Reflection Information با استفاده از `std::meta::info` نمایش داده می‌شود.

برای مثال:

```cpp
#include <meta>

struct User {
    int id;
    double score;
    bool active;
};

constexpr auto user_info = ^^User;
```

در این مثال، عملگر `^^` یک Reflection از Type موردنظر ایجاد می‌کند.

با استفاده از APIهای Reflection می‌توان اطلاعات اعضای یک Type را دریافت کرد.

یکی از کاربردهای مهم این قابلیت، تولید عملیات تکراری برای اعضای یک Class است.

### **پیمایش اعضای یک Struct**

فرض کنید یک Struct شامل چند عضو مختلف داریم و می‌خواهیم نام و مقدار هر عضو را چاپ کنیم.

در روش‌های قدیمی، معمولاً باید این عملیات را برای هر عضو به‌صورت دستی پیاده‌سازی می‌کردیم.

اما با Reflection و Expansion Statements می‌توان از الگوی زیر استفاده کرد:

```cpp
#include <meta>
#include <iostream>

struct User {
    int id;
    double score;
    bool active;
};

template <typename T>
void print_members(const T& object) {
    template for (
        constexpr auto member :
        define_static_array(
            nonstatic_data_members_of(
                ^^T,
                std::meta::access_context::unchecked()
            )
        )
    ) {
        std::cout
            << identifier_of(member)
            << '\n';
    }
}

int main() {
    User user{100, 95.5, true};

    print_members(user);
}
```

در این مثال، مراحل کار به شکل زیر هستند:

- عملگر `^^T` اطلاعات Reflection مربوط به Type را تولید می‌کند.
- تابع `nonstatic_data_members_of` اعضای Non-static کلاس را استخراج می‌کند.
- تابع `define_static_array` نتیجه را به یک آرایه Static مناسب برای استفاده در Expansion تبدیل می‌کند.
- دستور `template for` روی Reflectionهای موجود پیمایش می‌کند.
- تابع `identifier_of` نام هر عضو را استخراج می‌کند.

توجه کنید که نام و APIهای Reflection باید مطابق نسخه نهایی استاندارد و پیاده‌سازی کتابخانه مورد استفاده باشند.

همچنین `std::meta::access_context` و APIهای Reflection بخشی از قابلیت‌های جدید Reflection هستند و نباید آن‌ها را با APIهای استاندارد قدیمی اشتباه گرفت.

### **چرا define_static_array اهمیت دارد؟**

یکی از نکات فنی مهم P1306R5، محدودیت Non-transient constexpr allocation است.

برخی از APIهای Reflection، مانند عملیات استخراج اعضا، نتیجه‌ای مانند یک Container پویا تولید می‌کنند.

اگر این نتیجه مستقیماً در Expansion استفاده شود، ممکن است شرایط Constant Expression موردنیاز Expansion برقرار نباشد.

به همین دلیل، در طراحی موردبحث P1306R5 از `define_static_array` استفاده می‌شود.

این تابع امکان تبدیل نتیجه Reflection به یک آرایه Static مناسب را فراهم می‌کند.

بنابراین، الگوی زیر از نظر طراحی اهمیت دارد:

```cpp
template for (
    constexpr auto member :
    define_static_array(reflection_results)
) {
    process_member(member);
}
```

این موضوع یکی از نکات مهمی است که هنگام استفاده از Reflection در ++C26 باید در نظر گرفته شود.

### **تولید عملیات برای Typeهای مختلف**

Reflection امکان بررسی Typeهای مختلف را فراهم می‌کند.

از طرف دیگر، Expansion Statements امکان تولید دستورات وابسته به هر Reflection را فراهم می‌کنند.

برای مثال، می‌توان Reflection مربوط به Typeهای مختلف را به Type واقعی تبدیل کرد.

```cpp
#include <meta>

template <typename... Types>
void process_types() {
    template for (constexpr auto reflection : {^^Types...}) {
        using CurrentType = [:reflection:];

        process_type<CurrentType>();
    }
}
```

در این مثال:

- `^^Types...` Reflection مربوط به هر Type را تولید می‌کند.
- `template for` روی Reflectionها پیمایش می‌کند.
- Splicer با Syntax `[:reflection:]`، Reflection را به موجودیت واقعی زبان تبدیل می‌کند.
- Alias مربوط به `CurrentType` در هر Expansion دارای Type متفاوتی خواهد بود.

این روش جایگزین مناسبی برای برخی از الگوهای پیچیده Template Metaprogramming است.

## **مقایسه با Fold Expressions**

### **تفاوت مفهومی**

Fold Expressions در ++C17 معرفی شدند و یکی از ابزارهای مهم برای انجام عملیات روی Parameter Packs هستند.

برای مثال:

```cpp
template <typename... Values>
constexpr auto sum(Values... values) {
    return (values + ...);
}
```

این تابع تمام مقادیر Pack را با عملگر `+` ترکیب می‌کند.

Fold Expressions برای عملیات‌هایی که ساختار مشخص و تکرارشونده دارند، بسیار مناسب هستند.

اما نمی‌توانند تمام نیازهای Expansion Statements را برطرف کنند.

برای مثال، اگر بخواهیم برای هر عنصر چند Statement مستقل اجرا کنیم، Fold Expression معمولاً به ساختارهای کمکی نیاز دارد.

### **مثال مقایسه‌ای**

فرض کنید می‌خواهیم برای تمام عناصر یک Pack تابع مشخصی را فراخوانی کنیم.

روش Fold Expression:

```cpp
template <typename... Types>
void process_all(Types... values) {
    (process(values), ...);
}
```

روش Expansion Statement:

```cpp
template <typename... Types>
void process_all(Types... values) {
    template for (auto value : {values...}) {
        process(value);
    }
}
```

در این مثال، هر دو روش کاربرد مشابهی دارند.

اما در مثال زیر تفاوت آن‌ها بیشتر مشخص می‌شود:

```cpp
template <typename... Types>
void process_all(Types... values) {
    template for (auto value : {values...}) {
        using CurrentType = decltype(value);

        if constexpr (std::is_integral_v<CurrentType>) {
            process_integer(value);
        } else {
            process_other(value);
        }
    }
}
```

در این مثال، برای هر عنصر عملیات مختلفی انجام می‌شود.

این نوع منطق را می‌توان با Fold Expression نیز پیاده‌سازی کرد، اما معمولاً به Lambda یا ساختارهای کمکی نیاز خواهد داشت.

### **چه زمانی Fold Expression مناسب‌تر است؟**

استفاده از Fold Expression زمانی مناسب‌تر است که:

- هدف اصلی ترکیب مقادیر باشد.
- عملیات روی Pack ساده باشد.
- نیازی به تعریف Declarationهای متعدد وجود نداشته باشد.
- بخواهیم نتیجه‌ای مانند مجموع، AND یا OR محاسبه کنیم.
- بخواهیم Pack را به یک Function Call یا Expression تبدیل کنیم.

برای مثال:

```cpp
template <typename... Values>
constexpr bool all_positive(Values... values) {
    return ((values > 0) && ...);
}
```

این مثال با Fold Expression بسیار خواناتر از Expansion Statement است.

### **چه زمانی Expansion Statement مناسب‌تر است؟**

از `template for` زمانی استفاده کنید که:

- بدنه شامل چند Statement است.
- Type هر عنصر اهمیت دارد.
- نیاز به Declaration مستقل برای هر عنصر وجود دارد.
- عملیات Reflection انجام می‌شود.
- نیاز به `if constexpr` برای هر عنصر دارید.
- می‌خواهید ساختارهای پیچیده را بدون Lambdaهای کمکی بنویسید.

بنابراین، Fold Expressions و Expansion Statements ابزارهای مکمل هستند، نه جایگزین مطلق یکدیگر.

## **مقایسه با if constexpr**

قابلیت `if constexpr` در ++C17 معرفی شد و امکان حذف Compile-time شاخه‌های غیرقابل استفاده را فراهم می‌کند.

برای مثال:

```cpp
#include <type_traits>

template <typename T>
void process(T value) {
    if constexpr (std::is_integral_v<T>) {
        process_integer(value);
    } else {
        process_other(value);
    }
}
```

در این مثال، کامپایلر بر اساس Type مربوط به `T` تنها شاخه معتبر را Instantiation می‌کند.

اما `if constexpr` به‌تنهایی امکان پیمایش یک Parameter Pack یا Tuple را فراهم نمی‌کند.

در مقابل، ترکیب `template for` و `if constexpr` امکان پردازش Typeهای مختلف را به شکل بسیار ساده‌تری فراهم می‌کند.

```cpp
#include <type_traits>
#include <tuple>

template <typename... Types>
void process_all(Types... values) {
    auto tuple = std::tuple{values...};

    template for (auto value : tuple) {
        using CurrentType = decltype(value);

        if constexpr (std::is_integral_v<CurrentType>) {
            process_integer(value);
        } else {
            process_other(value);
        }
    }
}
```

در این ساختار:

- `template for` عناصر را Expand می‌کند.
- `if constexpr` شاخه مناسب هر عنصر را انتخاب می‌کند.
- Type هر عنصر می‌تواند با عناصر دیگر متفاوت باشد.

این ترکیب برای پیاده‌سازی Generic Algorithms بسیار مفید است.

## **مقایسه با Recursive Templates**

### **روش سنتی Recursive Templates**

پیش از معرفی Expansion Statements، یکی از روش‌های رایج برای پیمایش Compile-time عناصر، استفاده از Recursive Templates بود.

برای مثال:

```cpp
#include <tuple>
#include <utility>
#include <iostream>

template <std::size_t Index = 0, typename... Types>
void print_tuple(const std::tuple<Types...>& values) {
    if constexpr (Index < sizeof...(Types)) {
        std::cout << std::get<Index>(values) << '\n';

        print_tuple<Index + 1>(values);
    }
}
```

در این روش، برای هر Index یک Instantiation جدید از تابع ایجاد می‌شود.

این روش کاملاً معتبر و در بسیاری از کتابخانه‌های ++C همچنان کاربردی است.

اما مشکلاتی نیز دارد:

- نیاز به تعریف Recursive Function
- افزایش تعداد Template Instantiationها
- پیچیده‌تر شدن Error Messageها
- دشوارتر شدن نگهداری کد
- افزایش عمق Template Instantiation در برخی الگوها

### **جایگزینی با Expansion Statements**

همان مثال را می‌توان به شکل ساده‌تری نوشت:

```cpp
#include <tuple>
#include <iostream>

template <typename... Types>
void print_tuple(const std::tuple<Types...>& values) {
    template for (auto value : values) {
        std::cout << value << '\n';
    }
}
```

در این روش دیگر نیازی به Recursive Template نیست.

البته نباید نتیجه گرفت که Expansion Statements در تمام شرایط سریع‌تر از Recursive Templates هستند.

هزینه واقعی Compile-time به پیچیدگی بدنه، تعداد عناصر، نوع عملیات و کیفیت پیاده‌سازی Compiler بستگی دارد.

## **کاربردهای عملی Expansion Statements**

### **تولید عملیات تکراری برای اعضای Class**

یکی از کاربردهای مهم این قابلیت، تولید عملیات تکراری برای اعضای یک Class است.

فرض کنید یک Class شامل چند عضو مختلف است و می‌خواهیم تمام آن‌ها را به یک مقدار مشخص Reset کنیم.

در روش سنتی باید تمام اعضا را به‌صورت دستی مقداردهی کنیم.

اما با Reflection می‌توان این عملیات را به‌صورت خودکار انجام داد.

برای مثال:

```cpp
#include <meta>

struct Settings {
    int timeout = 0;
    double threshold = 0.0;
    bool enabled = false;
};

template <typename T>
void reset_members(T& object) {
    template for (
        constexpr auto member :
        define_static_array(
            nonstatic_data_members_of(
                ^^T,
                std::meta::access_context::unchecked()
            )
        )
    ) {
        object.[:member:] = {};
    }
}
```

در این مثال، برای هر عضو Non-static یک Assignment مستقل ایجاد می‌شود.

این روش در موارد زیر کاربرد دارد:

- Reset کردن State
- Copy کردن اعضا
- مقایسه اعضا
- مقداردهی اولیه
- تولید عملیات Debug
- پیاده‌سازی عملیات Generic روی Structها

البته این مثال یک الگوی عمومی است و برای استفاده در پروژه واقعی باید Access Control، Const Members، Reference Members و قابلیت Assign شدن هر عضو نیز بررسی شود.

### **پیاده‌سازی Serializer**

یکی از کاربردهای جذاب Reflection و Expansion Statements، تولید Serializer است.

فرض کنید یک Struct داریم:

```cpp
struct User {
    int id;
    double score;
    bool active;
};
```

می‌خواهیم تمام اعضای آن را به یک قالب Serialization تبدیل کنیم.

در روش سنتی باید برای هر عضو عملیات Serialization را به‌صورت دستی بنویسیم.

اما با Reflection می‌توان اعضای Class را استخراج کرد و برای هر عضو یک عملیات Serialization ایجاد کرد.

الگوی کلی:

```cpp
#include <meta>
#include <string>

template <typename T>
std::string serialize(const T& object) {
    std::string result = "{";

    bool first = true;

    template for (
        constexpr auto member :
        define_static_array(
            nonstatic_data_members_of(
                ^^T,
                std::meta::access_context::unchecked()
            )
        )
    ) {
        if (!first) {
            result += ",";
        }

        first = false;

        result += "\"";
        result += identifier_of(member);
        result += "\":";

        result += serialize_value(object.[:member:]);
    }

    result += "}";

    return result;
}
```

این مثال یک ساختار مفهومی برای Serializer است و فرض می‌کند تابع `serialize_value` برای Typeهای موردنیاز پیاده‌سازی شده باشد.

در یک Serializer واقعی باید موارد زیر نیز مدیریت شوند:

- String Escaping
- Encoding
- Nested Objects
- Arrays
- Optional Values
- Null Values
- Circular References
- Error Handling
- Custom Serialization Rules

همچنین همیشه نباید نام اعضای داخلی Class را مستقیماً به‌عنوان نام فیلدهای خروجی استفاده کرد؛ زیرا نام‌گذاری Wire Format ممکن است مستقل از نام‌گذاری اعضای داخلی باشد.

### **پیاده‌سازی Formatter**

یکی دیگر از کاربردهای مناسب، تولید Formatter برای Typeهای سفارشی است.

فرض کنید می‌خواهیم اطلاعات اعضای یک Struct را برای Debugging نمایش دهیم.

با استفاده از Reflection و Expansion Statements می‌توان عملیات Format را به‌صورت خودکار تولید کرد.

```cpp
#include <meta>
#include <format>
#include <string>

template <typename T>
std::string debug_format(const T& object) {
    std::string result = "{";

    bool first = true;

    template for (
        constexpr auto member :
        define_static_array(
            nonstatic_data_members_of(
                ^^T,
                std::meta::access_context::unchecked()
            )
        )
    ) {
        if (!first) {
            result += ", ";
        }

        first = false;

        result += std::format(
            "{} = {}",
            identifier_of(member),
            object.[:member:]
        );
    }

    result += "}";

    return result;
}
```

در این مثال، برای هر عضو یک عملیات Format ایجاد می‌شود.

این الگو برای ساخت ابزارهای Debugging، Logging و Diagnostic مناسب است.

### **پیاده‌سازی Validator**

یکی دیگر از کاربردهای مهم این قابلیت، اعتبارسنجی اعضای یک Type است.

فرض کنید یک Struct شامل چند مقدار است و می‌خواهیم تمام اعضای آن را بررسی کنیم.

با استفاده از Expansion Statements می‌توان برای هر عضو عملیات Validation مستقلی ایجاد کرد.

```cpp
#include <meta>

template <typename T>
bool validate(const T& object) {
    bool valid = true;

    template for (
        constexpr auto member :
        define_static_array(
            nonstatic_data_members_of(
                ^^T,
                std::meta::access_context::unchecked()
            )
        )
    ) {
        if (!validate_value(object.[:member:])) {
            valid = false;
        }
    }

    return valid;
}
```

در این مثال، تابع `validate_value` باید برای Typeهای موردنیاز تعریف شده باشد.

این الگو برای موارد زیر مناسب است:

- اعتبارسنجی Configuration
- بررسی ورودی‌های API
- اعتبارسنجی داده‌های ساختاریافته
- بررسی Invariants
- تولید Validation Code

### **تولید عملیات Copy و Compare**

در برخی سیستم‌ها، نیاز است تمام اعضای یک Object با Object دیگری مقایسه یا کپی شوند.

Expansion Statements این کار را ساده‌تر می‌کنند.

برای مثال، با استفاده از Reflection می‌توان الگویی برای مقایسه اعضا طراحی کرد:

```cpp
#include <meta>

template <typename T>
bool equal_members(const T& left, const T& right) {
    bool equal = true;

    template for (
        constexpr auto member :
        define_static_array(
            nonstatic_data_members_of(
                ^^T,
                std::meta::access_context::unchecked()
            )
        )
    ) {
        if (left.[:member:] != right.[:member:]) {
            equal = false;
        }
    }

    return equal;
}
```

البته در طراحی یک Comparison واقعی باید سیاست مقایسه، Base Classes، Member Access و Typeهای غیرقابل مقایسه نیز در نظر گرفته شوند.

## **کنترل جریان در Expansion Statements**

### **استفاده از break**

برخلاف برخی برداشت‌های اولیه، `break` در Expansion Statements به معنی توقف فرآیند Code Generation نیست.

این دستور باعث انتقال Control Flow به بعد از آخرین Expansion می‌شود.

برای مثال:

```cpp
#include <tuple>

void process(const auto& values) {
    template for (auto value : values) {
        if (should_stop(value)) {
            break;
        }

        process_value(value);
    }
}
```

در این مثال، تمام Expansionها از نظر Compile-time ایجاد می‌شوند، اما در زمان اجرای برنامه ممکن است با رسیدن به `break`، ادامه اجرای دستورات متوقف شود.

بنابراین، `break` به معنی حذف Expansionهای بعدی در زمان کامپایل نیست.

### **استفاده از continue**

دستور `continue` نیز در Expansion Statements پشتیبانی می‌شود.

این دستور باعث عبور از ادامه بدنه Expansion جاری و رفتن به Expansion بعدی می‌شود.

```cpp
#include <tuple>

void process(const auto& values) {
    template for (auto value : values) {
        if (!is_valid(value)) {
            continue;
        }

        process_value(value);
    }
}
```

در این مثال، اگر یک عنصر معتبر نباشد، عملیات مربوط به همان عنصر انجام نمی‌شود.

توجه کنید که `continue` نیز یک دستور Runtime است، نه فرمانی برای جلوگیری از تولید کد در زمان کامپایل.

### **تفاوت با if constexpr**

باید میان `continue` و `if constexpr` تفاوت قائل شویم.

- `continue` اجرای Expansion جاری را در Runtime متوقف می‌کند.
- `if constexpr` می‌تواند یک شاخه را در زمان Instantiation حذف کند.

برای مثال:

```cpp
#include <type_traits>

template <typename... Types>
void process(const Types&... values) {
    auto tuple = std::tie(values...);

    template for (auto value : tuple) {
        using CurrentType = decltype(value);

        if constexpr (std::is_integral_v<CurrentType>) {
            process_integer(value);
        } else {
            process_other(value);
        }
    }
}
```

در این مثال، انتخاب شاخه بر اساس Type هر Expansion انجام می‌شود.

بنابراین، اگر هدف حذف Compile-time یک شاخه باشد، `if constexpr` ابزار مناسب‌تری است.

## **محدودیت‌ها و نکات مهم**

### **محدودیت تعداد عناصر Expansion**

یکی از شرایط اصلی Expansion Statements این است که تعداد عناصر ورودی باید در زمان کامپایل قابل تعیین باشد.

در نتیجه، نمی‌توان از یک Container معمولی که اندازه آن فقط در Runtime مشخص می‌شود، به‌عنوان منبع Expansion استفاده کرد.

برای مثال:

```cpp
#include <vector>

void process(std::vector<int>& values) {
    // This is not a valid compile-time expansion source
    // because the range size is not a constant expression.
}
```

وجود `std::vector` به‌تنهایی برای Expansion کافی نیست.

حتی اگر عناصر Vector در زمان کامپایل مقدار مشخصی داشته باشند، باید تمام شرایط Constant Expression و Lifetime نیز رعایت شوند.

### **محدودیت Constant Evaluation**

در Expansionهای مبتنی بر Range، کامپایلر باید بتواند تعداد عناصر را در زمان کامپایل محاسبه کند.

بنابراین، موارد زیر می‌توانند باعث Ill-formed شدن Expansion شوند:

- عدم امکان ارزیابی Range به‌صورت Constant Expression
- نامشخص بودن تعداد عناصر
- نامعتبر بودن `begin` یا `end`
- نامعتبر بودن عملیات موردنیاز برای محاسبه اندازه
- وجود عملیات غیرمجاز در Constant Evaluation

این محدودیت در طراحی P1306R5 اهمیت زیادی دارد.

### **محدودیت Heterogeneous Expression Lists**

همان‌طور که پیش‌تر توضیح داده شد، Expression List از نوع Brace-enclosed Initializer List باید قواعد Type Deduction و تبدیل عناصر را رعایت کند.

بنابراین، نباید انتظار داشت بتوان هر مجموعه‌ای از Typeهای نامرتبط را مستقیماً در `{values...}` قرار داد.

برای پیمایش عناصر Heterogeneous، استفاده از Tuple-like Types معمولاً انتخاب مناسب‌تری است.

### **عدم پشتیبانی مستقیم از پیمایش Typeها**

در P1306R5، Syntax مستقیمی برای پیمایش یک Pack از Typeها به شکل زیر تعریف نشده است:

```cpp
template <typename... Types>
void process() {
    // Illustrative only: not valid expansion syntax
    // template for (typename T : {Types...}) {
    //     process_type<T>();
    // }
}
```

دلیل اصلی این است که `template for` برای Expansion روی Expressionها طراحی شده است.

برای پیمایش Typeها می‌توان از Reflection استفاده کرد.

```cpp
#include <meta>

template <typename... Types>
void process() {
    template for (constexpr auto reflection : {^^Types...}) {
        using CurrentType = [:reflection:];

        process_type<CurrentType>();
    }
}
```

در این روش، ابتدا Typeها به Reflection Values تبدیل می‌شوند و سپس هر Reflection به Type واقعی تبدیل می‌شود.

### **محدودیت Expansion روی Reflection Containerها**

یکی از نکات مهم، محدودیت استفاده مستقیم از برخی نتایج Reflection است.

برای مثال، یک تابع Reflection ممکن است Container پویا مانند `std::vector` تولید کند.

اگر نتیجه آن برای Expansion به Constant Expression مناسب تبدیل نشود، کد معتبر نخواهد بود.

در چنین شرایطی، `define_static_array` می‌تواند راه‌حل مناسبی باشد.

بنابراین، هنگام طراحی ابزارهای مبتنی بر Reflection باید به نوع Container و شرایط Constant Evaluation توجه کرد.

### **محدودیت Labelها**

بر اساس P1306R5، تعریف Identifier Label در داخل Expansion Statement محدودیت دارد.

به‌طور مشخص، Identifier Label نباید توسط Expansion Statement احاطه شود.

این محدودیت به دلیل پیچیدگی ایجاد Labelهای تکراری و مسائل مربوط به Control Flow وجود دارد.

بنابراین، نباید از Expansion Statements برای تولید مجموعه‌ای از Labelهای دارای نام یکسان استفاده کرد.

### **مدیریت خطا و Error Messages**

در Expansion Statements، هر Expansion یک Instantiation مستقل از بدنه محسوب می‌شود.

به همین دلیل، اگر یک عملیات برای یکی از عناصر معتبر نباشد، ممکن است خطای کامپایل هنگام Instantiation همان Expansion ایجاد شود.

برای مثال:

```cpp
#include <tuple>

template <typename... Types>
void process(const std::tuple<Types...>& values) {
    template for (auto value : values) {
        process_value(value);
    }
}
```

اگر `process_value` برای یکی از Typeهای Tuple قابل فراخوانی نباشد، Instantiation مربوط به همان Expansion با خطا مواجه می‌شود.

برای مدیریت بهتر این وضعیت می‌توان از موارد زیر استفاده کرد:

- Concepts
- Constraints
- `if constexpr`
- `requires` Expressions
- `static_assert`

برای مثال:

```cpp
#include <concepts>
#include <tuple>

template <typename T>
concept Processable = requires(T value) {
    process_value(value);
};

template <typename... Types>
void process(const std::tuple<Types...>& values) {
    template for (auto value : values) {
        if constexpr (Processable<decltype(value)>) {
            process_value(value);
        }
    }
}
```

در این مثال، فقط Typeهایی که شرایط Concept را دارند وارد شاخه معتبر می‌شوند.

### **هزینه Compile-time**

اگرچه Expansion Statements می‌توانند تعداد Templateهای کمکی را کاهش دهند، اما به معنی حذف هزینه Compile-time نیستند.

در واقع، کامپایلر باید برای هر عنصر یک Instantiation مستقل از بدنه ایجاد کند.

بنابراین، اگر یک Tuple دارای ۱۰۰۰ عنصر باشد، ممکن است ۱۰۰۰ نسخه از مجموعه دستورات تولید شود.

هزینه Compile-time به عوامل زیر بستگی دارد:

- تعداد عناصر Expansion
- پیچیدگی بدنه دستورات
- تعداد Template Instantiationهای تو در تو
- میزان استفاده از Reflection
- پیچیدگی Typeها
- تعداد شاخه‌های Compile-time
- حجم کد تولیدشده

بنابراین، استفاده از Expansion Statements برای Sequenceهای بسیار بزرگ می‌تواند هزینه قابل توجهی داشته باشد.

### **تأثیر بر Code Size**

هر Expansion ممکن است منجر به تولید کد Machine مستقل شود.

اگر بدنه Expansion شامل عملیات پیچیده باشد، حجم Binary می‌تواند افزایش پیدا کند.

البته Compiler ممکن است با استفاده از Optimizationهایی مانند Inlining، Constant Folding و Dead Code Elimination بخشی از کد را ساده یا حذف کند.

اما نباید فرض کرد که تمام Expansionها الزاماً به Machine Code مستقل تبدیل می‌شوند یا کامپایلر همیشه می‌تواند آن‌ها را به یک حلقه Runtime تبدیل کند.

از دیدگاه طراحی، باید میان مزایای Compile-time Specialization و هزینه احتمالی Code Size تعادل برقرار کرد.

## **نکات طراحی و Best Practices**

### **انتخاب ابزار مناسب**

برای انتخاب میان Expansion Statements و سایر قابلیت‌های زبان، بهتر است هدف اصلی عملیات را مشخص کنیم.

| نیاز                        | ابزار پیشنهادی            |
| --------------------------- | ------------------------- |
| محاسبه مجموع عناصر          | Fold Expression           |
| اجرای عملیات ساده روی Pack  | Fold Expression           |
| پیمایش Heterogeneous Tuple  | `template for`            |
| تولید Declarationهای مستقل  | `template for`            |
| بررسی Type در Compile-time  | `if constexpr`            |
| پیمایش Reflection Results   | `template for`            |
| تولید Pack از Indexها       | Structured Binding Pack   |
| عملیات روی Sequenceهای عددی | `std::index_sequence`     |
| پیمایش Runtime Container    | Range-based `for`         |
| محاسبات Constant Evaluation | `constexpr` و `consteval` |

### **اجتناب از Expansionهای غیرضروری**

اگر هدف صرفاً محاسبه یک مقدار است، استفاده از Fold Expression معمولاً خواناتر است.

برای مثال، برای محاسبه مجموع یک Pack بهتر است از روش زیر استفاده شود:

```cpp
template <typename... Values>
constexpr auto sum(Values... values) {
    return (values + ...);
}
```

به‌جای اینکه یک Expansion Statement با متغیرهای کمکی ایجاد کنیم.

### **استفاده از Concepts برای محدود کردن Typeها**

در APIهای Generic بهتر است شرایط موردنیاز Typeها را با Concepts مشخص کنیم.

این کار باعث می‌شود خطاهای مربوط به Instantiation زودتر و با پیام‌های مناسب‌تری گزارش شوند.

### **توجه به Value Category**

هنگام پیمایش Tuple-like Objects باید به Value Category عناصر توجه کرد.

در Expansion روی Tuple، قواعد Structured Binding و رفتار Referenceها تعیین می‌کنند هر عنصر چگونه در اختیار بدنه قرار بگیرد.

برای مثال، استفاده از `auto`، `auto&` و `auto&&` می‌تواند رفتار متفاوتی ایجاد کند.

اگر هدف تغییر عناصر Tuple باشد، استفاده از Reference مناسب ضروری است.

```cpp
#include <tuple>

int main() {
    auto values = std::tuple{10, 20, 30};

    template for (auto& value : values) {
        value *= 2;
    }
}
```

در این مثال، تغییرات مستقیماً روی عناصر Tuple اعمال می‌شوند.

اما استفاده از `auto value` یک متغیر مستقل از مقدار عنصر ایجاد می‌کند و تغییر آن الزاماً عنصر اصلی را تغییر نمی‌دهد.

### **توجه به APIهای Reflection**

در ابزارهای مبتنی بر Reflection نباید تمام اعضای Class را بدون بررسی سیاست‌های دسترسی و محدودیت‌های Type مورد پردازش قرار داد.

مواردی مانند موارد زیر باید در طراحی نهایی بررسی شوند:

- اعضای Static
- اعضای Private
- Reference Members
- Const Members
- اعضای دارای Typeهای غیرقابل Serialize
- اعضای دارای Custom Attributes
- Base Classes
- اعضای دارای Custom Validation Rules

بهتر است Reflection و Expansion Statements را در قالب یک لایه Infrastructure طراحی کنیم تا منطق اصلی برنامه به جزئیات Code Generation وابسته نباشد.

## **وضعیت پشتیبانی Compilerها**

از آنجا که Expansion Statements یک قابلیت جدید در ++C26 هستند، پشتیبانی Compilerها و Standard Libraryها باید به‌صورت مستقل بررسی شود.

صرف استفاده از گزینه `-std=c++26` یا `-std=c++2c` به معنی پشتیبانی کامل از تمام قابلیت‌های جدید این استاندارد نیست.

برای بررسی پشتیبانی بهتر است موارد زیر را در نظر بگیریم:

- نسخه Compiler
- میزان پیاده‌سازی P1306R5
- پشتیبانی از Structured Binding Packs
- پشتیبانی از P1789R3 در Standard Library
- پشتیبانی از Reflection
- سازگاری Headerهای استاندارد

### **بررسی Feature Test Macro**

برای تشخیص پشتیبانی Expansion Statements، ماکروی زیر معرفی شده است:

```cpp
__cpp_expansion_statements
```

این ماکرو در Proposal P1306R5 معرفی شده است.

مقدار موردنظر در متن Proposal برابر `2025XXL` است و مقدار نهایی آن باید بر اساس Working Draft و پیاده‌سازی استاندارد مورد استفاده بررسی شود.

برای بررسی پشتیبانی می‌توان از ساختار زیر استفاده کرد:

```cpp
#ifndef __cpp_expansion_statements
#error "Expansion Statements are not supported"
#endif
```

همچنین برای قابلیت‌های کتابخانه‌ای P1789R3 باید Feature Test Macro مربوط به `std::integer_sequence` بررسی شود.

نکته مهم این است که پشتیبانی از Expansion Statements لزوماً به معنی پشتیبانی از Reflection یا تمام تغییرات جدید کتابخانه استاندارد نیست.

برای بررسی وضعیت پیاده‌سازی‌ها می‌توانید از منابع زیر استفاده کنید:

- [جدول پشتیبانی Compilerها از ++C26](https://en.cppreference.com/w/cpp/compiler_support/26?utm_source=chatgpt.com)
- [پشتیبانی استاندارد در GCC](https://gcc.gnu.org/projects/cxx-status.html?utm_source=chatgpt.com)
- [وضعیت پشتیبانی استاندارد در Clang](https://clang.llvm.org/cxx_status.html?utm_source=chatgpt.com)

## **بررسی Proposalهای اصلی**

### **معرفی P1306R5**

سند P1306R5 با عنوان Expansion Statements، طراحی نهایی قابلیت `template for` را ارائه می‌کند.

هدف اصلی آن فراهم کردن یک مکانیزم استاندارد برای تکرار Compile-time دستورات است.

مهم‌ترین ویژگی‌های این Proposal عبارت‌اند از:

- معرفی Syntax جدید `template for`
- پشتیبانی از Expression Lists
- پشتیبانی از Compile-time Ranges
- پشتیبانی از Tuple-like Objects
- ایجاد Scope مستقل برای هر Expansion
- پشتیبانی از `break` و `continue`
- تعریف قواعد Instantiation و Template Semantics
- تعامل با Static Reflection

نسخه R5 در تاریخ ۲۰ ژوئن ۲۰۲۵ منتشر شد و برای بررسی Core Working Group ارائه گردید.

متن Proposal:

[P1306R5 – Expansion Statements](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p1306r5.html?utm_source=chatgpt.com)

### **معرفی P1789R3**

سند P1789R3 با عنوان Library Support for Expansion Statements، تغییرات موردنیاز در کتابخانه استاندارد را برای استفاده بهتر از قابلیت‌های جدید ++C26 مشخص می‌کند.

تمرکز اصلی این Proposal روی `std::integer_sequence` است.

پیش از این Proposal، `std::integer_sequence` یک Type مناسب برای تولید Compile-time Sequenceهای عددی بود، اما از Structured Binding Protocol پشتیبانی نمی‌کرد.

P1789R3 این مشکل را با اضافه کردن پشتیبانی از موارد زیر حل می‌کند:

- `std::tuple_size`
- `std::tuple_element`
- `get<Index>()`

در نتیجه، می‌توان از `std::integer_sequence` به‌عنوان ورودی Structured Binding و Expansion Statements استفاده کرد.

این Proposal در نشست Kona سال ۲۰۲۵ برای ++C26 پذیرفته شد.

متن Proposal:

[P1789R3 – Library Support for Expansion Statements](https://www9.open-std.org/JTC1/SC22/WG21/docs/papers/2025/p1789r3.pdf?utm_source=chatgpt.com)

## **جمع‌بندی**

قابلیت Expansion Statements یکی از تغییرات مهم ++C26 در زمینه Compile-time Programming و Template Metaprogramming محسوب می‌شود.

این قابلیت با معرفی `template for` امکان تولید مجموعه‌ای از Statements مستقل را برای عناصر یک Expression List، Range یا Tuple-like Object فراهم می‌کند.

مهم‌ترین مزیت آن، ساده‌تر کردن الگوهایی است که پیش از این نیازمند Recursive Templates، Lambdaهای دارای Template Parameters و Fold Expressions پیچیده بودند.

از طرف دیگر، ترکیب Expansion Statements با Static Reflection امکان تولید خودکار عملیات مربوط به اعضای Classها را فراهم می‌کند.

این موضوع در توسعه Serializerها، Formatterها، Validatorها، ابزارهای Debugging و کتابخانه‌های Generic اهمیت زیادی دارد.

همچنین P1789R3 با اضافه کردن Structured Binding Support به `std::integer_sequence`، استفاده از Sequenceهای عددی را در کنار قابلیت‌های جدید ++C26 ساده‌تر کرده است.

با این حال، Expansion Statements جایگزین تمام ابزارهای قبلی نیستند.

برای عملیات ساده روی Parameter Packs، Fold Expressions همچنان انتخاب مناسبی هستند. برای محاسبات Constant Evaluation نیز حلقه‌های `constexpr` کاربرد خود را حفظ می‌کنند.

بهترین رویکرد این است که هر قابلیت را بر اساس مسئله‌ای که حل می‌کند انتخاب کنیم:

- **Fold Expressions:** برای ترکیب مقادیر یک Pack
- **if constexpr:** برای انتخاب Compile-time شاخه مناسب
- **constexpr:** برای محاسبات قابل ارزیابی در زمان کامپایل
- **Structured Binding Packs:** برای استخراج Pack از Objectهای قابل Destructuring
- **std::integer_sequence:** برای تولید Sequenceهای عددی
- **Expansion Statements:** برای تولید و Instantiation مجموعه‌ای از دستورات مستقل
- **Static Reflection:** برای بررسی موجودیت‌های برنامه و تولید عملیات وابسته به ساختار Typeها

در مجموع، ترکیب `template for`، Structured Binding Packs و Static Reflection مسیر جدیدی برای توسعه کتابخانه‌های Generic و ابزارهای Compile-time در ++C ایجاد می‌کند؛ مسیری که بسیاری از پیچیدگی‌های Template Metaprogramming سنتی را کاهش می‌دهد و امکان نوشتن کدهای قابل‌فهم‌تر و ساختاریافته‌تر را فراهم می‌سازد.

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>