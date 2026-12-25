<div align="center">

[🇺🇸 English](../../en/cpp26/compile-time-programming.md) | [🇮🇷 فارسی](./compile-time-programming.md)

</div>

---

# برنامه‌نویسی زمان‌کامپایل در ++C26

## مقدمه

برنامه‌نویسی زمان‌کامپایل (Compile-Time Programming) در ++C به مجموعه‌ای از تکنیک‌ها گفته می‌شود که بخشی از محاسبات، بررسی‌ها، تولید مقادیر یا حتی شکل‌دهی به کد را پیش از اجرای برنامه انجام می‌دهند. هدف صرفاً سریع‌تر کردن برنامه نیست؛ این روش می‌تواند خطاها را زودتر آشکار کند، invariantهای طراحی را تضمین کند، اطلاعات نوعی را به کد اجرایی تبدیل کند و نیاز به تکرار دستی کد را کاهش دهد.

مدل مدرن این قابلیت در چند مرحله تکامل یافته است:

- در ++C11، عبارت‌ها و توابع `constexpr` معرفی شدند.
- در ++C14، بدنه توابع `constexpr` انعطاف بیشتری پیدا کرد و کنترل جریان معمولی امکان‌پذیر شد.
- در ++C17، قابلیت‌هایی مانند `if constexpr` و گسترش کاربردهای `constexpr` اضافه شدند.
- در ++C20، تخصیص حافظه پویا در ارزیابی ثابت، `consteval`، `constinit`، lambdaهای `constexpr` و بخش مهمی از الگوریتم‌ها و containerها پشتیبانی شدند.
- در ++C23، دامنه توابع کتابخانه‌ای `constexpr` گسترش یافت.
- در ++C26، امکاناتی مانند Pack Indexing، Expansion Statements، Reflection، پیام‌های پویای `static_assert` و محدودیت‌های کمتر برای ارزیابی ثابت، برنامه‌نویسی زمان‌کامپایل را به سطح تازه‌ای می‌رسانند.

این قابلیت‌ها جایگزین کامل زمان اجرا نیستند. تصمیم درست معمولاً ترکیبی از محاسبه و اعتبارسنجی زودهنگام، به‌همراه اجرای عملیات وابسته به ورودی واقعی در runtime است.

## مبانی ارزیابی ثابت

### مفهوم Constant Expression و Constant Evaluation

یک عبارت ثابت (Constant Expression) عبارتی است که طبق قواعد زبان، ارزیابی آن می‌تواند در زمینه‌ای انجام شود که مقدار ثابت در زمان ترجمه لازم است. نمونه‌های رایج چنین زمینه‌هایی عبارت‌اند از:

- مقداردهی یک متغیر `constexpr`
- آرگومان Non-Type Template Parameter یا NTTP
- شرط `static_assert`
- اندازه آرایه‌ای که به مقدار ثابت نیاز دارد
- بعضی از مقادیر موردنیاز در تعریف نوع یا ساختار برنامه

اصطلاح ارزیابی ثابت (Constant Evaluation) به فرایند اجرای یک عبارت در محیط ارزیابی ثابت اشاره می‌کند. این فرایند الزاماً به معنی اجرای کد توسط یک «کامپایلر بهینه‌ساز» نیست؛ پیاده‌سازی باید قواعد معنایی استاندارد را رعایت کند و ممکن است از interpreter داخلی یا روش‌های دیگر استفاده کند.

```cpp
constexpr int square(int x) {
    return x * x;
}

constexpr int compile_time_value = square(12);

int runtime_input();

int main() {
    int runtime_value = square(runtime_input());
}
```

در مثال بالا، مقدار `compile_time_value` باید در ارزیابی ثابت محاسبه شود. اما فراخوانی دوم فقط به این دلیل که تابع `constexpr` است، الزاماً در زمان کامپایل اجرا نمی‌شود؛ آرگومان آن در زمان اجرا به دست می‌آید.

نکته مهم این است که `constexpr` امکان ارزیابی ثابت را فراهم می‌کند، نه اینکه همه فراخوانی‌ها را به ارزیابی ثابت مجبور کند.

### تفاوت Constant-Expression Context و ارزیابی اختیاری

در یک زمینه‌ای که مقدار ثابت الزامی است، اگر عبارت نتواند قواعد constant expression را برآورده کند، برنامه ill-formed خواهد بود. برای نمونه:

```cpp
constexpr int value = square(5);
static_assert(value == 25);
```

در مقابل، یک فراخوانی عادی تابع `constexpr` می‌تواند در runtime انجام شود. همچنین تابعی که در بعضی مسیرهای اجرایی عملیات مجاز runtime انجام می‌دهد، ممکن است همچنان در مسیر دیگری برای ورودی‌های مناسب قابل ارزیابی ثابت باشد.

استاندارد میان «مجاز بودن ارزیابی ثابت» و «الزام به ارزیابی ثابت» تفاوت می‌گذارد. برای طراحی API باید این تفاوت روشن باشد؛ صرف افزودن `constexpr` تضمین نمی‌کند که هزینه محاسبه از runtime حذف شود.

### نقش constexpr

کلیدواژه `constexpr` از ++C11 برای اعلام متغیر یا تابعی استفاده می‌شود که می‌تواند در constant expression مشارکت کند. در مورد متغیر، مقداردهی باید ثابت باشد و نوع و مقدار آن باید الزامات مربوط را برآورده کنند.

```cpp
constexpr int max_buffer_size = 4096;

constexpr int clamp_to_range(int value, int low, int high) {
    if (value < low) {
        return low;
    }

    if (value > high) {
        return high;
    }

    return value;
}
```

در نسخه‌های قدیمی‌تر، بدنه تابع `constexpr` محدودیت‌های زیادی داشت. از ++C14 به بعد، استفاده از متغیر محلی، حلقه، شرط و چندین دستور بازگشت امکان‌پذیر شد. در ++C20 نیز بسیاری از عملیات مربوط به حافظه پویا و containerهای استاندارد به این مدل نزدیک شدند.

برای تابع `constexpr` همچنان تمام مسیرهای اجرایی لازم نیست در هر فراخوانی constant-evaluable باشند؛ اما مسیر انتخاب‌شده در ارزیابی ثابت باید از عملیات مجاز تشکیل شده باشد.

### نقش consteval و Immediate Function

کلیدواژه `consteval` از ++C20 برای تعریف تابع immediate معرفی شد. فراخوانی یک immediate function باید در immediate invocation context به ارزیابی ثابت منجر شود. این ویژگی زمانی مفید است که API باید صریحاً تضمین کند محاسبه در زمان ترجمه انجام می‌شود.

```cpp
consteval int checked_power_of_two(unsigned exponent) {
    if (exponent >= 31) {
        throw "exponent is out of range";
    }

    return 1 << exponent;
}

constexpr int buffer_size = checked_power_of_two(10);
```

در این نمونه، فراخوانی نامعتبر نمی‌تواند به یک محاسبه runtime موکول شود. شکست در ارزیابی ثابت باعث رد شدن برنامه می‌شود. در ++C20، استفاده از `throw` در این الگو برای ایجاد شکست ارزیابی ثابت رایج بود؛ اما امکان پرتاب و مدیریت واقعی exception در constant evaluation موضوع جداگانه‌ای است که در ++C26 توسعه یافته است.

تفاوت اصلی این سه ابزار چنین است:

| ابزار | کاربرد اصلی | الزام به ارزیابی ثابت |
|---|---|---|
| `constexpr` | امکان استفاده از تابع یا مقدار در constant expression | خیر؛ فراخوانی ممکن است runtime باشد |
| `consteval` | تعریف immediate function | بله، برای immediate invocation |
| `constinit` | تضمین static initialization برای متغیر با static یا thread storage duration | به‌خودی‌خود خیر؛ متغیر را constexpr نمی‌کند |

### نقش constinit

کلیدواژه `constinit` از ++C20 برای جلوگیری از dynamic initialization ناخواسته در متغیرهای دارای static یا thread storage duration به کار می‌رود. این کلیدواژه نه `const` است و نه `constexpr`؛ بنابراین متغیر می‌تواند پس از آغاز برنامه تغییر کند.

```cpp
int initialize_counter() {
    return 7;
}

constinit int global_counter = 7;

int main() {
    ++global_counter;
}
```

`constinit` در صورتی مفید است که مقدار اولیه باید با static initialization آماده باشد، اما متغیر در runtime قابل تغییر باقی بماند. اگر مقدار باید در تمام طول عمر شیء ثابت باشد و در constant expression نیز استفاده شود، `constexpr` انتخاب مناسب‌تری است.

استفاده از `constinit` برای متغیر محلی معمولی مجاز نیست؛ کاربرد آن به متغیرهایی با static یا thread storage duration محدود است.

### تشخیص زمان ارزیابی با is_constant_evaluated

تابع `std::is_constant_evaluated` از ++C20 مشخص می‌کند فراخوانی جاری در یک ارزیابی ثابت انجام می‌شود یا خیر. این تابع برای پیاده‌سازی مسیرهای متفاوت، مثلاً مسیر ساده‌تر در compile time و مسیر بهینه‌تر در runtime، کاربرد دارد.

```cpp
#include <cmath>
#include <type_traits>

constexpr double approximate_sqrt(double x) {
    if (std::is_constant_evaluated()) {
        double guess = x > 1.0 ? x : 1.0;

        for (int i = 0; i < 32; ++i) {
            guess = (guess + x / guess) / 2.0;
        }

        return guess;
    }

    return std::sqrt(x);
}
```

این تکنیک باید با احتیاط استفاده شود. دو مسیر باید معنای سازگار داشته باشند و اختلاف دقت، رفتار مرزی یا overflow نباید به تفاوت پنهان میان compile time و runtime منجر شود. همچنین پیاده‌سازی نباید تصور کند که هر فراخوانی تابع `constexpr` در زمان ترجمه اجرا خواهد شد.

## امکانات زبانی ++C26

### قابلیت Pack Indexing

قابلیت Pack Indexing که با مقاله P2662R3 استاندارد شده است، دسترسی مستقیم به عضو مشخصی از یک parameter pack را فراهم می‌کند. پیش از این قابلیت، برای انتخاب یک نوع یا مقدار از pack معمولاً به الگوهایی مانند `std::tuple_element`، بازگشت template یا lambdaهای کمکی نیاز بود.

نمونه انتخاب نوع:

```cpp
#include <concepts>

template <typename... Types>
struct type_list {
    using first_type = Types...[0];
    using second_type = Types...[1];
};

static_assert(std::same_as<
    type_list<int, double, char>::first_type,
    int
>);
```

نمونه انتخاب expression از یک pack:

```cpp
template <auto... Values>
consteval auto first_value() {
    return Values...[0];
}

static_assert(first_value<10, 20, 30>() == 10);
```

اندیس pack باید در محدوده معتبر باشد و به یک مقدار قابل‌قبول در زمینه مورد استفاده منتهی شود. دسترسی به pack خالی یا اندیس خارج از محدوده معتبر نیست. در templateهای عمومی باید پیش از indexing، اندازه pack یا شرط مناسب را بررسی کرد.

```cpp
template <typename... Types>
consteval bool has_first_type() {
    if constexpr (sizeof...(Types) == 0) {
        return false;
    } else {
        return sizeof(Types...[0]) > 0;
    }
}
```

Pack Indexing کدهای type-level را خواناتر می‌کند، اما جایگزین همه عملیات pack نیست. برای تبدیل همه اعضا، fold expression، expansion یا Expansion Statement مناسب‌تر است. همچنین P2662R3 درباره packهای نوع و expression است؛ پشتیبانی از pack نام templateها موضوع تکمیلی جداگانه‌ای دارد و نباید بدون بررسی نسخه استاندارد و کامپایلر فرض شود.

### قابلیت Expansion Statements

مقاله P1306R5 قابلیت Expansion Statements را برای تکرار ساختاریافته روی مجموعه‌ای از مقادیر یا اعضای یک pack معرفی می‌کند. این قابلیت بخشی از زبان است، نه یک الگوریتم کتابخانه‌ای. فرم کلی شناخته‌شده آن با `template for` نوشته می‌شود.

```cpp
#include <array>
#include <cstddef>
#include <ranges>

consteval auto make_indices() {
    std::array<std::size_t, 4> result{};
    std::size_t position = 0;

    template for (constexpr auto index : std::views::iota(0, 4)) {
        result[position++] = static_cast<std::size_t>(index * index);
    }

    return result;
}

constexpr auto indices = make_indices();
static_assert(indices[0] == 0);
static_assert(indices[3] == 9);
```

در این الگو، بدنه برای عناصر توالی template گسترش می‌یابد. Expansion Statement می‌تواند بسیاری از الگوهای تکراری مبتنی بر index sequence، lambdaهای فوری و pack expansion را ساده کند.

کاربردهای مهم شامل این موارد است:

- اجرای یک بررسی مستقل برای هر نوع در pack
- تولید ثبت‌کننده‌ها یا metadataهای compile-time
- ساخت tuple یا آرایه از اطلاعات اعضا
- اعمال یک عملیات روی اعضای reflection
- تولید پیام‌های تشخیصی دقیق برای چندین نوع

Expansion Statement جایگزین حلقه runtime نیست. هدف آن تکرار در زمان ترجمه بر روی مجموعه‌ای است که ساختار آن در compile time شناخته شده است. در صورت نیاز به پیمایش داده‌های ورودی runtime، حلقه معمولی یا الگوریتم‌های استاندارد انتخاب صحیح هستند.

در نسخه نهایی کد، نوع range، قواعد expansion و پشتیبانی کامپایلر را با draft استاندارد و feature-test macro متناظر بررسی کنید؛ پیاده‌سازی این قابلیت در کامپایلرها ممکن است هم‌زمان و با یک سطح بلوغ عرضه نشود.

### قابلیت Reflection و فضای نام std::meta

قابلیت Reflection در مقاله P2996R13 یکی از بنیادی‌ترین تغییرات ++C26 است. Reflection امکان می‌دهد برنامه در زمان ترجمه درباره موجودیت‌های زبان مانند typeها، اعضا، تابع‌ها، متغیرها و templateها اطلاعات ساختاری به دست آورد.

در مدل این پیشنهاد، یک reflection با نوع `std::meta::info` نمایش داده می‌شود. عملگر `^^` برای بازتاب یک موجودیت و عملگر splice یعنی `[: ... :]` برای وارد کردن موجودیت بازتاب‌شده به متن برنامه استفاده می‌شود. عملیات reflection در محیط‌های مجاز به‌صورت constant-evaluated انجام می‌شوند.

نمونه مفهومی بررسی اعضای یک نوع:

```cpp
#include <meta>
#include <string_view>
#include <vector>

struct User {
    int id;
    bool active;
};

consteval std::vector<std::string_view> member_names() {
    std::vector<std::string_view> result;

    template for (constexpr auto member : std::meta::nonstatic_data_members_of(
                         ^^User, std::meta::access_context::current())) {
        result.push_back(std::meta::identifier_of(member));
    }

    return result;
}
```

این نمونه ساختار کلی تعامل Reflection و Expansion Statement را نشان می‌دهد. APIهای نهایی `std::meta` و overloadهای آن باید با نسخه دقیق کتابخانه استاندارد و کامپایلر مورد استفاده تطبیق داده شوند؛ در دوره گذار، نام‌گذاری یا جزئیات بعضی APIها ممکن است با اصلاحات استاندارد و defect reportها تغییر کند.

#### مفهوم Reflection و Splicing

Reflection به‌تنهایی کد جدیدی تولید نمی‌کند؛ ابتدا اطلاعات یک موجودیت را به شکل meta-information در اختیار برنامه می‌گذارد. سپس با عملیات مناسب می‌توان آن اطلاعات را بررسی کرد، مقایسه کرد یا با splice در یک context زبان وارد کرد.

این دو مفهوم را باید جدا نگه داشت:

- **Reflection:** تبدیل ارجاع به یک موجودیت زبان به یک مقدار meta-level.
- **Splicing:** استفاده از reflection برای تشکیل بخشی از برنامه در یک context مجاز.

این معماری با macroهای پیش‌پردازنده متفاوت است. Preprocessor عمدتاً توکن‌ها را پیش از تحلیل نحوی دست‌کاری می‌کند، اما Reflection با موجودیت‌های شناخته‌شده زبان کار می‌کند و از قواعد نوع‌دهی و دسترسی زبان بهره می‌برد.

#### کاربردهای عملی Reflection

کاربردهای قابل‌توجه عبارت‌اند از:

- ساخت serializer و deserializer بر اساس اعضای یک struct
- تولید metadata برای ORM و لایه دسترسی به داده
- تولید binding برای C API یا زبان‌های دیگر
- ساخت schema برای پیام‌ها و پروتکل‌ها
- بررسی قراردادها و attributeهای نوعی
- تولید توابع مقایسه، چاپ یا بازتاب ساختار
- ثبت خودکار handlerها و commandها
- ساخت ابزارهای تشخیصی با اطلاعات دقیق نوع و عضو

Reflection نباید بهانه‌ای برای نادیده گرفتن طراحی API یا encapsulation باشد. دسترسی به اعضا همچنان تابع قواعد دسترسی زبان و context مربوط است. همچنین تولید کد پیچیده در compile time می‌تواند زمان build و دشواری خطایابی را افزایش دهد.

#### محدودیت‌های Reflection

Reflection به معنی امکان مشاهده همه جزئیات implementation نیست. اطلاعاتی که استاندارد ارائه می‌کند، همان اطلاعاتی است که در مدل زبان تعریف شده است؛ layout داخلی، تصمیم‌های optimizer یا جزئیات ABI الزاماً قابل مشاهده نیستند.

همچنین Reflection به‌خودی‌خود یک سیستم serialization کامل نیست. برای تبدیل داده به فرمت پایدار باید سیاست‌هایی مانند نسخه‌بندی schema، نام فیلدها، سازگاری عقب‌رو، encoding، امنیت ورودی و مدیریت خطا جداگانه طراحی شوند.

### پیام‌های تولیدشده برای static_assert

مقاله P2741R3 محدودیت قدیمی `static_assert` را کاهش می‌دهد. پیش از آن، پیام باید string literal بود. در ++C26 پیام می‌تواند از یک شیء string-like با رابط موردنیاز استاندارد و محتوای قابل ارزیابی ثابت ساخته شود.

```cpp
#include <string>

template <typename T>
consteval std::string type_error_message() {
    return "The selected type does not satisfy the required contract";
}

template <typename T>
struct message_holder {
    constexpr std::size_t size() const {
        return type_error_message<T>().size();
    }

    constexpr const char* data() const {
        return "The selected type does not satisfy the required contract";
    }
};
```

الگوی مفهومی استفاده به این شکل است:

```cpp
template <typename T>
struct serializer {
    static_assert(
        requires { typename T::serialization_tag; },
        message_holder<T>{}
    );
};
```

برای پیام واقعی و وابسته به نام نوع، معمولاً باید از امکانات Reflection یا یک ابزار تولید رشته در compile time استفاده کرد. مثال بالا صرفاً شکل string-like موردنیاز را نشان می‌دهد و پیام آن عمداً ثابت است؛ برای پیاده‌سازی production، الزامات دقیق `size()`، `data()`، نوع کاراکتر و lifetime را از متن استاندارد بررسی کنید.

مزیت اصلی این قابلیت، تشخیص خطای نزدیک‌تر به علت آن است. کتابخانه می‌تواند به جای پیام عمومی، اطلاعاتی درباره پارامتر template، مقدار نامعتبر یا قرارداد نقض‌شده ارائه دهد. با این حال، پیام پیچیده نباید به‌اندازه‌ای طولانی باشد که خروجی کامپایلر را غیرقابل‌استفاده کند.

### امکان استفاده از exception در constant evaluation

مقاله P3068R6 امکان پرتاب exception در constant evaluation را گسترش می‌دهد. پیش از این، `throw` در ارزیابی ثابت می‌توانست باعث شکست constant expression شود، اما امکان ساخت و گرفتن exception به شکل معمول در constexpr code وجود نداشت.

در ++C26 می‌توان از try/catch در کد constexpr استفاده کرد، مشروط بر اینکه مسیر اجرا و اشیای درگیر با محدودیت‌های ارزیابی ثابت سازگار باشند.

```cpp
struct ParseError {
    constexpr ParseError() = default;
};

constexpr int parse_small_value(int value) {
    try {
        if (value < 0) {
            throw ParseError{};
        }

        return value;
    } catch (const ParseError&) {
        return -1;
    }
}

static_assert(parse_small_value(5) == 5);
static_assert(parse_small_value(-2) == -1);
```

این قابلیت امکان می‌دهد کد مشترک compile-time و runtime از مدل خطایابی طبیعی‌تری استفاده کند. با این حال، catch کردن exception در constant evaluation نباید با تبدیل هر خطا به مقدار پیش‌فرض اشتباه گرفته شود. در APIهای حساس، شکست باید به‌روشنی قابل مشاهده باشد و مسیرهای نامعتبر نباید بی‌صدا به مقدار معتبر تبدیل شوند.

همچنین این قابلیت به معنی مجاز شدن همه انواع exception، تمام عملیات runtime یا هر نوع اثر جانبی در constant evaluation نیست. قواعد object lifetime، تخصیص حافظه و سایر محدودیت‌های core constant expression همچنان برقرارند.

### امکان constexpr placement new

مقاله P2747R2 استفاده از placement new را در constant evaluation مجاز می‌کند. این قابلیت برای پیاده‌سازی containerها و الگوریتم‌هایی مهم است که باید شیء را در storage از پیش تخصیص‌یافته بسازند.

```cpp
#include <cstddef>
#include <memory>
#include <new>

struct Record {
    int value;

    constexpr explicit Record(int v) : value(v) {}
};

constexpr int construct_in_storage() {
    alignas(Record) std::byte storage[sizeof(Record)];

    void* address = storage;
    Record* record = ::new (address) Record(42);

    int result = record->value;
    std::destroy_at(record);

    return result;
}

static_assert(construct_in_storage() == 42);
```

Placement new با تخصیص حافظه جدید یکی نیست؛ این عبارت در storage ارائه‌شده توسط فراخواننده شیء می‌سازد. این تفاوت برای containerهای کم‌سطح و حافظه‌محور اهمیت دارد.

در کد واقعی باید alignment، اندازه storage، آغاز lifetime، تعداد اشیای ساخته‌شده و تخریب دقیقاً مدیریت شوند. استفاده نادرست از pointer arithmetic یا دسترسی به storage پیش از آغاز lifetime همچنان می‌تواند رفتار نامعتبر ایجاد کند. `std::construct_at` نیز برای بسیاری از کاربردها رابط سطح‌بالاتر و مناسب‌تری است؛ placement new زمانی ارزش دارد که کنترل دقیق‌تری بر ساخت اشیا لازم باشد.

### پشتیبانی از virtual inheritance در constexpr

مقاله P3533R2 محدودیت استفاده از virtual inheritance را در توابع و سازنده‌های `constexpr` برطرف می‌کند. این تغییر برای سلسله‌مراتب کلاس‌هایی که virtual base دارند اهمیت دارد و امکان constexpr شدن برخی ساختارهای پیچیده‌تر کتابخانه‌ای را فراهم می‌کند.

```cpp
struct Base {
    int value;

    constexpr explicit Base(int v) : value(v) {}
};

struct Left : virtual Base {
    constexpr Left() : Base(10) {}
};

struct Right : virtual Base {
    constexpr Right() : Base(10) {}
};

struct Final : Left, Right {
    constexpr Final() : Base(42), Left(), Right() {}
};

constexpr Final object{};
static_assert(object.value == 42);
```

در این مثال، `Final` مسئول مقداردهی virtual base است. این قاعده در runtime نیز برقرار است و constexpr بودن آن را تغییر نمی‌دهد.

این قابلیت به معنی مجاز شدن هر نوع polymorphism در constant expression نیست. فراخوانی virtual، dynamic type، pointerها و object lifetime همچنان باید قواعد constant evaluation را رعایت کنند. همچنین استفاده از virtual inheritance صرفاً برای بهره‌گیری از constexpr توجیه مناسبی نیست؛ پیچیدگی layout و طراحی سلسله‌مراتب باید مستقل از زمان ارزیابی سنجیده شود.

### پشتیبانی constexpr از Structured Bindings

مقاله P2686R5 امکان استفاده از `constexpr` در structured binding را توسعه می‌دهد و مشکلات مربوط به referenceهای حاصل از binding را هدف قرار می‌دهد.

```cpp
#include <array>

constexpr auto values = std::array{10, 20, 30};

constexpr auto [first, second, third] = values;

static_assert(first == 10);
static_assert(second == 20);
static_assert(third == 30);
```

این قابلیت به‌ویژه در کدهایی که tuple-like objectها، آرایه‌ها یا aggregateها را در زمان ترجمه تجزیه می‌کنند مفید است. تفاوت میان binding به آرایه، کلاس و tuple-like type همچنان مهم است؛ در حالت tuple-like ممکن است bindingها به referenceهایی به زیرشیءهای شیء backing متصل شوند. قواعد lifetime و محدودیت‌های reference در constant expression را نباید نادیده گرفت.

## پشتیبانی کتابخانه استاندارد

### الگوریتم‌های constexpr و مرتب‌سازی پایدار

از ++C20 بسیاری از الگوریتم‌های `<algorithm>` و `<ranges>` قابلیت `constexpr` دریافت کردند. مقاله P2562R1 این دامنه را برای خانواده‌ای از الگوریتم‌های مرتب‌سازی پایدار گسترش می‌دهد:

- `std::stable_sort`
- `std::stable_partition`
- `std::inplace_merge`
- همتایان ranges این الگوریتم‌ها

نمونه مرتب‌سازی در زمان ترجمه:

```cpp
#include <algorithm>
#include <array>

constexpr auto sorted_values() {
    std::array values{7, 2, 5, 2, 9};

    std::stable_sort(values.begin(), values.end());

    return values;
}

constexpr auto result = sorted_values();

static_assert(result[0] == 2);
static_assert(result[1] == 2);
static_assert(result[2] == 5);
```

پایداری به این معناست که ترتیب نسبی عناصر هم‌ارزش بر اساس comparator حفظ می‌شود. این ویژگی در مرتب‌سازی رکوردها بر اساس یک کلید، زمانی که ترتیب اولیه معیار ثانویه است، اهمیت دارد.

در constant evaluation ممکن است پیاده‌سازی از مسیر الگوریتمی متفاوتی نسبت به runtime استفاده کند؛ برای نمونه، مسیر بدون تخصیص حافظه اضافی. بنابراین نباید پیچیدگی یا مصرف حافظه runtime را مستقیماً از مسیر compile-time نتیجه گرفت.

### containerهای constexpr و مدیریت حافظه

پشتیبانی گسترده از تخصیص حافظه پویا در constant evaluation از ++C20 آغاز شد. این تغییر امکان استفاده از containerهایی مانند `std::vector` و `std::string` را در محاسبات compile-time فراهم کرد، مشروط بر اینکه حافظه تخصیص‌یافته در پایان ارزیابی ثابت به‌درستی آزاد شود و نتیجه نهایی شرایط لازم را داشته باشد.

```cpp
#include <algorithm>
#include <vector>

constexpr int sum_sorted_values() {
    std::vector values{8, 3, 5, 1};

    std::sort(values.begin(), values.end());

    int sum = 0;
    for (int value : values) {
        sum += value;
    }

    return sum;
}

static_assert(sum_sorted_values() == 17);
```

در ++C26 مقاله P3372R3 دامنه constexpr containerها و adapterها را بیشتر گسترش می‌دهد. پشتیبانی دقیق هر container و هر overload باید از feature-test macro و مستندات کتابخانه بررسی شود؛ «constexpr شدن containerها» به معنای constexpr شدن تمام APIهای همه containerها نیست.

#### قواعد حافظه در ارزیابی ثابت

در constant evaluation تخصیص پویا مجاز است، اما pointer به storage تخصیص‌یافته نمی‌تواند به شکل دلخواه از مرز ارزیابی ثابت عبور کند. حافظه‌ای که در جریان ارزیابی تخصیص یافته است باید مطابق قواعد استاندارد آزاد شود، مگر اینکه مدل مالکیت و storage آن از موارد مجاز دیگر باشد.

در نتیجه، تابعی که یک `std::vector` محلی می‌سازد، از آن استفاده می‌کند و در پایان فقط یک عدد یا `std::array` برمی‌گرداند، الگوی مناسبی است. اما بازگرداندن pointer یا reference به حافظه موقت تخصیص‌یافته در جریان constant evaluation معمولاً مجاز نیست.

### الگوریتم‌های حافظه و lifetime اشیا

توابعی مانند `std::construct_at`، `std::destroy_at` و خانواده الگوریتم‌های uninitialized در توسعه قابلیت‌های constexpr اهمیت دارند. این توابع به ساخت و تخریب اشیا در storage خام کمک می‌کنند و پایه containerهایی هستند که خودشان باید در compile time قابل استفاده باشند.

```cpp
#include <memory>
#include <new>

struct Item {
    int value;

    constexpr explicit Item(int v) : value(v) {}
};

constexpr int use_raw_storage() {
    alignas(Item) std::byte storage[sizeof(Item)];

    Item* item = std::construct_at(
        reinterpret_cast<Item*>(storage),
        73
    );

    int result = item->value;
    std::destroy_at(item);

    return result;
}
```

نمونه‌های low-level مانند این مورد به جزئیات object lifetime و قواعد تبدیل pointer وابسته‌اند. در کد production، باید اطمینان حاصل شود که تمام عملیات مورد استفاده در constant evaluation برای نسخه استاندارد و پیاده‌سازی هدف مجازند. اگر ساخت شیء در storage خام ضرورتی ندارد، containerهای استاندارد معمولاً انتخاب امن‌تر و ساده‌تری هستند.

### محاسبات ریاضی constexpr

بخشی از توابع ریاضی کتابخانه استاندارد از ++C23 قابلیت constexpr دریافت کردند. مقاله P0533R9 و سپس P1383R2 دامنه این پشتیبانی را برای توابع `<cmath>` و `<complex>` گسترش دادند.

این امکانات برای محاسبه ضرایب، تبدیل‌های هندسی، بررسی محدوده‌ها، محاسبات عددی ثابت و تولید جدول‌های lookup مفید هستند.

```cpp
#include <cmath>

constexpr double diagonal(double width, double height) {
    return std::hypot(width, height);
}

static_assert(diagonal(3.0, 4.0) == 5.0);
```

در محاسبات ممیز شناور باید به دقت، rounding، دامنه ورودی و تفاوت احتمالی نتیجه میان پیاده‌سازی‌ها توجه کرد. برای assertionهای دقیق، مقایسه مستقیم floating-point همیشه انتخاب مناسبی نیست؛ در موارد لازم باید tolerance متناسب با الگوریتم تعریف شود.

### قالب‌بندی constexpr و مقاله P3391R2

مقاله P3391R2 با عنوان `constexpr std::format` برای قابل استفاده شدن قالب‌بندی در constant evaluation طراحی شده است. این قابلیت از نظر معماری با پیام‌های پویای `static_assert` و Reflection هم‌افزایی دارد؛ زیرا تولید متن تشخیصی و metadata در زمان ترجمه را ساده‌تر می‌کند.

با این حال، نباید از روی عنوان مقاله فرض کرد که همه overloadها، همه formatterهای کاربر، localeها یا تمام مسیرهای قالب‌بندی در هر پیاده‌سازی و در هر زمینه‌ای constexpr هستند. محدودیت‌های مربوط به locale، نوع formatter و پشتیبانی کتابخانه باید بررسی شوند.

نمونه هدفمند برای نسخه‌ای از کتابخانه که `constexpr std::format` را پیاده‌سازی کرده است:

```cpp
#include <format>
#include <string>

constexpr auto make_message() {
    return std::format("value = {}", 42);
}

constexpr auto message = make_message();
static_assert(message == "value = 42");
```

این نمونه به پشتیبانی واقعی کتابخانه از P3391R2 نیاز دارد. وجود `-std=c++26` به‌تنهایی تضمین نمی‌کند که پیاده‌سازی استاندارد کتابخانه این قابلیت را ارائه کرده باشد.

### مفهوم std::constant_wrapper

نوع `std::constant_wrapper` که با مقاله P2781 و اصلاحات بعدی آن به استاندارد ++C26 راه یافته، برای حمل یک مقدار ثابت در قالب یک نوع طراحی شده است. این ابزار می‌تواند در APIهای generic مفید باشد؛ به‌خصوص جایی که پارامتر تابع باید به شکلی در اختیار پیاده‌سازی قرار گیرد که مقدار آن همچنان در type-level قابل استفاده باشد.

```cpp
#include <utility>

template <auto Value>
using constant_value = std::constant_wrapper<Value>;

template <typename T, auto Value>
struct fixed_setting {
    static constexpr auto value = Value;
};

template <typename T>
constexpr auto make_setting(std::constant_wrapper<42>) {
    return fixed_setting<T, 42>{};
}
```

این قطعه صرفاً ایده انتقال مقدار ثابت از طریق wrapper را نشان می‌دهد؛ نام دقیق aliasها، سازنده‌ها و جزئیات استفاده باید با شکل نهایی `std::constant_wrapper` در کتابخانه هدف تطبیق داده شود. در طراحی واقعی، معمولاً بهتر است مقدار wrapper مستقیماً در deduction یا overload resolution نقش داشته باشد و از تکرار مقدار به شکل دستی جلوگیری شود.

#### تفاوت constant_wrapper با integral_constant

`std::integral_constant` از ++C11 راهی استاندارد برای نمایش مقدار ثابت در قالب type است و برای مقدارهای عددی و boolean همچنان مفید است. `std::constant_wrapper` دامنه عمومی‌تری دارد و می‌تواند مقادیر قابل استفاده به‌عنوان template argument را با رابطی مناسب‌تر برای generic programming بسته‌بندی کند.

این ابزار به معنی اضافه شدن constexpr function parameter واقعی به زبان نیست. پارامتر تابع عادی همچنان صرفاً به دلیل آنکه مقدار ورودی در محل فراخوانی ثابت بوده، داخل بدنه تابع constant expression محسوب نمی‌شود. Wrapper راهی برای حمل مقدار در نوع و استفاده از semantics مربوط به template است.

### ترتیب‌دهی نوع‌ها در زمان ترجمه

استاندارد ++C سازوکار عمومی و مستقلی با عنوان «مرتب‌سازی معنایی همه typeها» ارائه نمی‌کند. typeها را نمی‌توان صرفاً به دلیل داشتن `std::meta::info` مانند عددها مرتب کرد و از چنین ترتیبی نباید برای تعیین اولویت دامنه‌ای یا ABI استفاده کرد.

در کدهای مبتنی بر Reflection می‌توان مجموعه‌ای از meta-informationها را گردآوری و بر اساس کلیدهای صریح و قابل تعریف توسط برنامه مرتب کرد؛ برای مثال نام شناسه، annotation، مقدار یک trait یا ترتیب تعریف، اگر API و قواعد استاندارد مربوط آن را فراهم کنند. این با وجود یک total ordering استاندارد و ذاتی برای تمام typeها تفاوت دارد.

برای ترتیب‌دهی قابل اتکا، کلید را خودتان تعریف کنید؛ مثلاً هر نوع یک `static constexpr int rank` داشته باشد و الگوریتم روی آن مقدار مرتب‌سازی کند. این روش از وابستگی به جزئیات پیاده‌سازی یا برداشت نادرست از ترتیب reflection جلوگیری می‌کند.

## الگوهای طراحی عملی

### اعتبارسنجی compile-time و تشخیص خطا

یکی از ارزشمندترین کاربردهای compile-time programming، انتقال خطا از runtime به زمان ترجمه است. نمونه‌ها شامل بررسی ابعاد، محدوده ثابت، سازگاری typeها، شناسه‌های تکراری، فرمت رشته‌ها و محدودیت‌های schema هستند.

```cpp
#include <array>
#include <cstddef>

template <std::size_t... Dimensions>
consteval std::size_t element_count() {
    static_assert(sizeof...(Dimensions) > 0);

    std::size_t result = 1;

    ((result *= Dimensions), ...);

    return result;
}

constexpr auto matrix_elements = element_count<4, 8, 16>();

static_assert(matrix_elements == 512);
```

در طراحی validator بهتر است شرط‌ها کوچک و مستقل باشند. پیام خطا باید به قرارداد نقض‌شده اشاره کند، نه صرفاً اینکه «نوع نامعتبر است». در ++C26 پیام پویا و Reflection می‌توانند این تشخیص را دقیق‌تر کنند.

### بررسی type و schema

برای سیستم‌هایی مانند serialization، ORM، RPC و message broker معمولاً یک schema وجود دارد که باید با typeهای ++C سازگار باشد. در روش سنتی، اطلاعات schema با traitها، macroها یا registration دستی نگهداری می‌شود. Reflection می‌تواند بخش زیادی از این تکرار را حذف کند.

یک طراحی قابل اتکا باید سیاست‌های زیر را صریح کند:

- کدام اعضا در schema حضور دارند؟
- آیا اعضای private قابل استفاده‌اند و دسترسی چگونه مدیریت می‌شود؟
- نام wire-format از نام C++ جداست یا یکسان؟
- تغییر نام یا حذف فیلد چگونه نسخه‌بندی می‌شود؟
- فیلد ناشناخته یا مقدار پیش‌فرض چگونه مدیریت می‌شود؟
- آیا ترتیب declaration بخشی از قرارداد است یا فقط نام فیلد اهمیت دارد؟

Reflection ابزار استخراج metadata است؛ تصمیم‌های سازگاری و semantics همچنان مسئولیت طراحی کتابخانه هستند.

### تولید کد و ثبت ایستا

ترکیب Reflection، Pack Indexing و Expansion Statements می‌تواند تولید boilerplate را در زمان ترجمه انجام دهد. برای مثال، می‌توان از اعضای یک نوع فهرست descriptor ساخت یا برای هر handler یک registration entry تولید کرد.

```cpp
#include <array>
#include <string_view>

struct CommandA {};
struct CommandB {};
struct CommandC {};

template <typename... Commands>
struct command_registry {
    static constexpr std::array<std::string_view, sizeof...(Commands)>
        names = { "CommandA", "CommandB", "CommandC" };
};

constexpr auto command_names =
    command_registry<CommandA, CommandB, CommandC>::names;
```

نمونه بالا registration مبتنی بر pack را به شکل ساده نشان می‌دهد. در یک پیاده‌سازی Reflection-based، نام‌ها می‌توانند از metadata واقعی typeها استخراج شوند و نیازی به نگهداری دستی رشته‌ها نباشد.

Registration زمان ترجمه برای فهرست‌هایی که کاملاً از کد برنامه معلوم‌اند مناسب است. اگر pluginها در runtime بارگذاری می‌شوند یا ماژول‌ها در زمان اجرا کشف می‌شوند، registration ایستا جایگزین سازوکار runtime نخواهد بود.

### تفکیک کار compile-time و runtime

تقسیم مسئولیت پیشنهادی چنین است:

| وظیفه | زمان مناسب |
|---|---|
| بررسی قراردادهای نوعی و ثابت | compile time |
| تولید جدول ثابت و metadata | compile time |
| اعتبارسنجی schema ثابت | compile time |
| خواندن فایل، شبکه یا ورودی کاربر | runtime یا مرحله build جداگانه |
| پردازش داده‌های بزرگ و متغیر | runtime |
| بارگذاری plugin و کشف قابلیت‌ها | runtime |
| محاسبه تکرارشونده وابسته به ورودی | runtime، مگر اینکه ورودی واقعاً ثابت باشد |

اجرای محاسبه در compile time رایگان نیست. هزینه آن به زمان build منتقل می‌شود و می‌تواند build موازی، incremental compilation و تجربه توسعه‌دهنده را تحت تأثیر قرار دهد.

## محدودیت‌ها و ابزارها

### محدودیت‌های Constant Evaluation

استاندارد برای constant evaluation محدودیت‌های معنایی دارد و کامپایلرها نیز ممکن است محدودیت‌های منابع و پیاده‌سازی داشته باشند. موارد مهم عبارت‌اند از:

- همه عملیات ورودی/خروجی، سیستم‌عامل و شبکه در constant evaluation مجاز نیستند.
- دسترسی به اشیای runtime و وضعیت‌های غیرثابت نمی‌تواند به دلخواه در compile time انجام شود.
- pointer و reference باید به اشیای مجاز و دارای lifetime مناسب اشاره کنند.
- تخصیص پویا باید با قواعد lifetime و آزادسازی حافظه سازگار باشد.
- بعضی عملیات روی union، pointerها، type punning و حافظه خام محدودیت‌های ویژه دارند.
- فراخوانی تابعی که فقط runtime semantics دارد، مسیر constant evaluation را نامعتبر می‌کند.
- محاسبات بسیار بزرگ ممکن است از محدودیت عمق recursion، تعداد گام‌ها، حافظه یا زمان ارزیابی کامپایلر عبور کنند.

محدودیت‌های عددی مانند تعداد گام‌های مجاز یا عمق template recursion عموماً به پیاده‌سازی و گزینه‌های کامپایلر وابسته‌اند و نباید به‌عنوان مقدار ثابت استاندارد معرفی شوند.

### Feature-Test Macroها و تشخیص پشتیبانی

برای تشخیص قابلیت‌ها، از feature-test macroهای زبان و کتابخانه استفاده کنید. ماکروهای زبان معمولاً با پیشوند `__cpp_` و ماکروهای کتابخانه با پیشوند `__cpp_lib_` شناخته می‌شوند. ماکروهای کتابخانه را می‌توان از `<version>` یا header مرتبط دریافت کرد.

نمونه بررسی قابلیت‌ها:

```cpp
#include <version>

#if defined(__cpp_lib_constexpr_algorithms) && \
    __cpp_lib_constexpr_algorithms >= 202306L
#define HAS_CONSTEXPR_STABLE_SORT 1
#else
#define HAS_CONSTEXPR_STABLE_SORT 0
#endif
```

مقادیر ماکروها باید از مستندات جاری WG21 و پیاده‌سازی هدف تأیید شوند. مقدار ماکرو نشان‌دهنده نسخه قابلیت در working draft است، نه تضمین نبودن bug یا کامل بودن همه گوشه‌های پیاده‌سازی.

چند ماکروی مرتبط که ارزش بررسی دارند:

| قابلیت | ماکرو یا مرجع تشخیص |
|---|---|
| Pack Indexing | `__cpp_pack_indexing` |
| Expansion Statements | `__cpp_expansion_statements` |
| Reflection | `__cpp_reflection` و ماکروهای کتابخانه مرتبط |
| constexpr stable algorithms | `__cpp_lib_constexpr_algorithms` |
| constexpr exceptions | `__cpp_lib_constexpr_exceptions` |
| constexpr math | `__cpp_lib_constexpr_cmath` |
| constexpr format | `__cpp_lib_format` یا ماکروی تخصصی نسخه نهایی کتابخانه |
| constexpr containerها | ماکروهای اختصاصی container، مانند `__cpp_lib_constexpr_deque` |

این جدول راهنمای شروع است، نه فهرست قطعی همه macroها. برای هر قابلیت باید مقدار و نام نهایی را با SD-6، `<version>` و مستندات کامپایلر بررسی کنید؛ برخی پیشنهادها ممکن است در طول فرایند استانداردسازی تغییر کنند.

### وضعیت پیاده‌سازی کامپایلرها

پشتیبانی از ++C26 در کامپایلرها و standard libraryها تدریجی است. ممکن است یک کامپایلر syntax یک ویژگی را بشناسد اما کتابخانه همراه آن هنوز APIهای مربوط را ارائه نکند. همچنین ممکن است قابلیت در نسخه آزمایشی یا branch توسعه موجود باشد ولی در release پایدار فعال نباشد.

برای ارزیابی واقعی پروژه:

- نسخه دقیق compiler را ثبت کنید.
- نسخه standard library را جداگانه بررسی کنید.
- از گزینه استاندارد مناسب مانند `-std=c++2c` یا گزینه معادل ابزار استفاده کنید؛ نام گزینه ممکن است با انتشار نسخه نهایی تغییر کند.
- feature-test macro را در همان build configuration بررسی کنید.
- نمونه حداقلی برای هر قابلیت در CI کامپایل کنید.
- تست‌ها را روی تمام toolchainهای پشتیبانی‌شده اجرا کنید.

وجود `-std=c++2c` یا `-std=c++26` به‌تنهایی تضمین نمی‌کند که همه امکانات زبان و کتابخانه پیاده‌سازی شده باشند.

### خطایابی شکست‌های compile-time

خطاهای compile-time programming معمولاً از سه دسته‌اند: نقض قواعد زبان، شکست ارزیابی ثابت و عبور از محدودیت منابع کامپایلر.

روش‌های عملی برای خطایابی:

- ابتدا عبارت پیچیده را به یک تابع `constexpr` کوچک تبدیل کنید.
- مقدارهای میانی را در متغیرهای `constexpr` ذخیره کنید و با `static_assert` بررسی کنید.
- در templateهای چندمرحله‌ای، شرط‌ها را با `if constexpr` جدا کنید تا شاخه نامعتبر instantiate نشود.
- از `requires` و conceptها برای محدود کردن دامنه template استفاده کنید.
- پیام‌های `static_assert` را کوتاه، دقیق و نزدیک به علت خطا نگه دارید.
- برای Reflection، ابتدا فهرست meta-information را بررسی کنید و سپس مرحله splice یا تولید کد را اضافه کنید.
- اگر کامپایلر از محدودیت step یا depth عبور می‌کند، ابتدا الگوریتم را ساده یا iterative کنید؛ افزایش limit باید آخرین راه‌حل باشد.
- برای تشخیص تفاوت compiler و library، نمونه را با بیش از یک toolchain آزمایش کنید.

یک نکته رایج این است که شاخه‌ای از `if` معمولی در زمان ترجمه همچنان باید از نظر نحوی و نوعی معتبر باشد، حتی اگر شرط در زمان اجرا همیشه false باشد. برای حذف instantiate شاخه وابسته به template، `if constexpr` مناسب‌تر است.

### بهینه‌سازی هزینه build

برنامه‌نویسی زمان‌کامپایل می‌تواند زمان build و مصرف حافظه کامپایلر را افزایش دهد. چند راهکار مفید عبارت‌اند از:

- محاسبات ثابت مشترک را در headerهای پرتکرار بی‌دلیل تکرار نکنید.
- از templateهای عمیق و recursion غیرضروری پرهیز کنید.
- برای داده‌های بزرگ، تولید فایل در مرحله build را با محاسبه داخل template مقایسه کنید.
- کد Reflection را در مرزهای مشخص کتابخانه نگه دارید.
- خروجی تولیدشده را تا حد امکان به ساختارهای ساده و قابل‌استفاده در runtime تبدیل کنید.
- زمان build و حافظه مصرفی را مانند benchmark زمان اجرا اندازه‌گیری کنید.

گاهی یک ابزار code-generation مستقل در مرحله build از اجرای الگوریتمی بسیار سنگین داخل compiler بهتر است؛ مخصوصاً وقتی ورودی از فایل خارجی می‌آید یا خروجی تولیدشده باید قابل cache باشد.

## جمع‌بندی

++C26 برنامه‌نویسی زمان‌کامپایل را از مجموعه‌ای از تکنیک‌های مبتنی بر `constexpr` و templateها به مدلی قدرتمندتر برای بررسی، تولید و ترکیب اطلاعات برنامه تبدیل می‌کند. Pack Indexing و Expansion Statements نوشتن کد generic را ساده‌تر می‌کنند؛ Reflection امکان introspection ساختاریافته را فراهم می‌کند؛ پیام‌های پویای `static_assert` کیفیت diagnostics را بالا می‌برند؛ و توسعه constexpr در exceptionها، حافظه و کتابخانه استاندارد دامنه کد قابل اجرا در زمان ترجمه را گسترش می‌دهد.

با وجود این پیشرفت‌ها، اصول طراحی تغییر نمی‌کنند: محاسبه ثابت را برای invariantها، metadata و ورودی‌های واقعاً ثابت به کار ببرید؛ عملیات وابسته به محیط و داده متغیر را در runtime نگه دارید؛ و هزینه build را اندازه‌گیری کنید. کد compile-time خوب باید نه‌تنها سریع‌تر یا ایمن‌تر، بلکه قابل فهم، قابل خطایابی و قابل نگهداری نیز باشد.

## منابع و مقالات WG21

مقالات زیر برای مطالعه طراحی، انگیزه و wording قابلیت‌های مطرح‌شده مفید هستند. شماره revision ذکرشده در درخواست، در کنار لینک مستقیم مقاله آمده است؛ برای جزئیات نهایی باید آخرین revision و متن working draft بررسی شود.

- [P2662R3 — Pack Indexing](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2662r3.pdf)
- [P1306R5 — Expansion Statements](https://wg21.link/P1306R5)
- [P2996R13 — Reflection for C++26](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2996r13.html)
- [P2741R3 — user-generated `static_assert` messages](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2741r3.pdf)
- [P3068R6 — Allowing exception throwing in constant-evaluation](https://www.open-std.org/Jtc1/sc22/wg21/docs/papers/2024/p3068r6.html)
- [P2747R2 — `constexpr` placement new](https://www.open-std.org/Jtc1/sc22/wg21/docs/papers/2024/p2747r2.html)
- [P3533R2 — `constexpr` virtual inheritance](https://www.open-std.org/JTC1/SC22/WG21/docs/papers/2025/p3533r2.html)
- [P2686R5 — `constexpr` structured bindings and references to `constexpr` variables](https://wg21.org/mailing/2024-12/p2686r5/)
- [P2562R1 — `constexpr` Stable Sorting](https://www.open-std.org/JTC1/SC22/WG21/docs/papers/2022/p2562r1.pdf)
- [P3391R2 — `constexpr std::format`](https://www.open-std.org/JTC1/SC22/WG21/docs/papers/2025/p3391r2.html)

### مقالات تکمیلی مرتبط

چند موضوع مرتبط در فهرست بالا به‌طور مستقیم با مقاله‌ای که نام برده شده پوشش داده نمی‌شوند. برای جلوگیری از نسبت دادن نادرست قابلیت‌ها، این منابع تکمیلی نیز پیشنهاد می‌شوند:

- [P2781R9 — `std::constant_wrapper`](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2781r9.html): مقاله مرتبط با `std::constant_wrapper` است؛ این قابلیت موضوع P3391R2 نیست.
- [P3372R3 — constexpr containers and adaptors](https://wg21.link/P3372R3): گسترش constexpr در containerها و adapterها.
- [P0533R9 — constexpr for `<cmath>` and `<cstdlib>`](https://wg21.link/P0533R9): گسترش محاسبات ریاضی constexpr.
- [P1383R2 — More constexpr for `<cmath>` and `<complex>`](https://wg21.link/P1383R2): توابع ریاضی و مختلط بیشتر در constant evaluation.
- [SD-6 — Feature-Test Recommendations](https://isocpp.org/std/standing-documents/sd-6): مرجع ماکروهای تشخیص قابلیت‌های استاندارد.

**نکته درباره دقت ارجاع‌ها:** مقاله P3391R2 درباره constexpr شدن `std::format` است، نه `std::constant_wrapper`. مقاله اصلی `std::constant_wrapper`، P2781 و revisionهای بعدی آن است. همچنین «ترتیب‌دهی عمومی و ذاتی همه typeها در constant evaluation» را نباید یک قابلیت مستقل و تضمین‌شده استاندارد تلقی کرد؛ اگر چنین ترتیبی لازم است، باید کلید مرتب‌سازی صریح و معنای آن در طراحی برنامه تعریف شود.


---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>