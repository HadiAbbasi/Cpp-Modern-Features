<div align="center">

[🇺🇸 English](../../en/cpp23/static_operator[].md) | [🇮🇷 فارسی](./static_operator[].md)

</div>

---

# معرفی عملگر استاتیک `[]operator` در ++C23

در استاندارد ++C23 قابلیتی معرفی شده است که به توسعه‌دهندگان اجازه می‌دهد عملگر اندیس‌گذاری یا همان `[]operator` را به‌صورت عضو ایستا (`static`) در کلاس‌ها و ساختارها تعریف کنند. این ویژگی که از طریق پروپوزال P2589R1 به استاندارد ++C23 اضافه شد، محدودیت تاریخی زبان ++C را برطرف می‌کند که تا پیش از این، تعریف عملگر `[]operator` را صرفاً به توابع عضو غیر ایستا (non-static member functions) محدود می‌کرد.

در نسخه‌های پیشین استاندارد ++C، عملگرهای خاصی مانند `()operator`، `[]operator`، `->operator` و `=operator` همیشه نیازمند یک نمونه از کلاس (`this` pointer) برای فراخوانی بودند. با معرفی `()static operator` در همین استاندارد (پروپوزال P1169R4) و هم‌زمان با اضافه شدن قابلیت پشتیبانی از چندین آرگومان در عملگر `[]operator` (پروپوزال P2128R6)، کمیته استانداردسازی تصمیم گرفت تقارن زبانی و بهینه‌سازی‌های کارایی را برای `[]operator` نیز فراهم کند.

## انگیزه و مشکل حل‌شده توسط این ویژگی

در طراحی‌های مدرن ++C، به‌ویژه در برنامه‌نویسی جنریک (Generic Programming)، متاپروگرمینگ و طراحی ساختارهای داده بدون وضعیت (Stateless Types)، کلاس‌هایی وجود دارند که هیچ عضو داده‌ای ندارند و صرفاً برای نگاشت یا محاسبه بر اساس ورودی‌ها استفاده می‌شوند.

پیش از استاندارد ++C23، اگر یک کلاس بدون وضعیت قصد داشت عملگر `[]operator` را پیاده‌سازی کند، مجبور بود آن را به‌صورت یک تابع عضو غیر ایستا (معمولاً همراه با `const`) تعریف کند. این موضوع چندین مشکل اساسی ایجاد می‌کرد:

* سربار پنهان اشاره‌گر `this`: در سطح ABI و تولید کد ماشین، فراخوانی یک تابع عضو غیر ایستا مستلزم ارسال اشاره‌گر `this` به‌عنوان اولین آرگومان پنهان است. حتی اگر بدنه تابع هیچ استفاده‌ای از `this` نکند، کامپایلر مجبور است آن را در رجیستر قرار دهد یا در پشته (Stack) ذخیره کند، مگر اینکه تابع به‌طور کامل Inline شود.
* نیازمندی به ساخت نمونه (Instantiation): برای فراخوانی `[]operator` روی یک نوع بدون وضعیت، برنامه‌نویس مجبور بود یک شیء موقت از آن نوع ایجاد کند تا بتواند عملگر را روی آن فراخوانی کند، در حالی که منطق عملیات کاملاً مستقل از وضعیت هر نمونه است.
* عدم تقارن با سایر توابع کمکی: توابع ایستا را می‌توان بدون نیاز به نمونه یا با استفاده از نام نوع فراخوانی کرد، اما تا پیش از ++C23 این الگو برای دسترسی اندیسی ممکن نبود.

## نحوه عملکرد و قواعد نحوی (Syntax)

در استاندارد ++C23، کلیدواژه `static` می‌تواند در تعریف عملگر `[]operator` در سطح کلاس استفاده شود. همچنین، از آنجا که ++C23 اجازه می‌دهد `[]operator` صفر، یک یا چند پارامتر بپذیرد، عملگر استاتیک `[]operator` نیز دقیقاً از همین انعطاف‌پذیری برخوردار است.

نکته بسیار مهم در مورد نحوه فراخوانی این عملگر در ++C23 این است که زبان ++C همچنان اجازه فراخوانی عملگر با استفاده از نام کلاس به‌تنهایی (مانند `MyClass[0]`) را **نمی‌دهد**؛ زیرا `MyClass[0]` در گرامر ++C به معنای آرایه‌ای از نوع `MyClass` در اعلان‌ها تفسیر می‌شود و ابهام نحوی ایجاد می‌کند. در نتیجه، برای فراخوانی `[]static operator` همچنان به یک عبارت شیء (Object Expression) از آن نوع نیاز دارید، اما کامپایلر در زمان کامپایل بدون ارزیابی یا ارسال اشاره‌گر `this`، مستقیماً نسخه ایستا را فراخوانی می‌کند.

```cpp
#include <iostream>
#include <cstddef>

struct BitMaskGenerator {
    // Static subscript operator with a single parameter (C++23)
    static constexpr std::size_t operator[](std::size_t bit_index) noexcept {
        return std::size_t{1} << bit_index;
    }

    // Static multidimensional subscript operator (C++23)
    static constexpr std::size_t operator[](std::size_t low, std::size_t high) noexcept {
        return ((std::size_t{1} << (high - low + 1)) - 1) << low;
    }
};

int main() {
    BitMaskGenerator mask_gen;

    // Invoked through an instance, but no 'this' pointer is passed
    constexpr auto single_bit = mask_gen[4];
    constexpr auto bit_range = mask_gen[2, 5];

    // Can also be invoked on a temporary prvalue
    constexpr auto temp_call = BitMaskGenerator{}[3];

    std::cout << "Single bit: " << single_bit << '\n';
    std::cout << "Bit range: " << bit_range << '\n';
    std::cout << "Temp call: " << temp_call << '\n';
}
```

همان‌طور که در کد بالا مشاهده می‌شود، عبارت `mask_gen[4]` از نظر ظاهری شبیه به فراخوانی یک عضو معمولی است، اما کامپایلر آن را معادل `BitMaskGenerator::operator[](4)` ترجمه می‌کند.

## بررسی قوانین و محدودیت‌های زبانی

برای استفاده صحیح از `[]static operator` در ++C23، باید به قوانین استاندارد زبان توجه دقیق داشت:

* ممنوعیت استفاده از Qualifiers: از آنجا که تابع `static` فاقد اشاره‌گر `this` است، نمی‌توان از توصیف‌گرهای `const`، `volatile`، `&` (lvalue ref-qualifier) یا `&&` (rvalue ref-qualifier) در انتهای اعلان آن استفاده کرد.
* ممنوعیت `virtual`: عملگر `[]static operator` نمی‌تواند مجازی (`virtual`) باشد، زیرا فراخوانی مجازی نیازمند جدول توابع مجازی (vtable) و اشاره‌گر `this` شیء است.
* قوانین Overload Resolution: یک کلاس می‌تواند هم‌زمان نسخه‌های ایستا و غیر ایستای `[]operator` را تعریف کند، مشروط بر اینکه لیست پارامترهای آن‌ها متفاوت باشد تا در زمان Overload Resolution ابهامی ایجاد نشود. اگر دو نسخه با امضای پارامتر یکسان (یکی `static` و دیگری غیر `static`) تعریف شوند، برنامه دچار خطای کامپایل (Ill-formed) خواهد شد.
* عدم ارزیابی عبارت شیء: طبق قوانین استاندارد ++C، اگر عبارت سمت چپ `[]` یک عبارت با عوارض جانبی (Side Effects) باشد، حتی اگر عملگر `[]operator` به‌صورت `static` تعریف شده باشد، عبارت سمت چپ همچنان طبق قوانین معمول زبان ارزیابی می‌شود تا رفتار برنامه سازگار و قابل پیش‌بینی باقی بماند.

```cpp
#include <iostream>

struct Tracer {
    static int operator[](int x) {
        return x * 2;
    }
};

Tracer getTracer() {
    std::cout << "getTracer() called\n";
    return Tracer{};
}

int main() {
    // getTracer() is still evaluated even though operator[] is static
    int val = getTracer()[10];
    std::cout << "Result: " << val << '\n';
}
```

## تحلیل کارایی و بهینه‌سازی در سطح اسمبلی (ABI)

یکی از مهم‌ترین دلایل وجود `[]static operator`، حذف سربار ABI در توابع غیر Inline و کتابخانه‌های پویا یا باینری‌های از پیش کامپایل‌شده است. در قراردادهای فراخوانی (Calling Conventions) استاندارد مانند System V AMD64 ABI یا Microsoft x64 Calling Convention، توابع عضو غیر ایستا موظف‌اند آدرس شیء (`this`) را در اولین رجیستر (معمولاً `RDI` در لینوکس یا `RCX` در ویندوز) دریافت کنند.

مقایسه کد زیر تفاوت این دو رویکرد را در سطح تولید کد ماشین نشان می‌دهد:

```cpp
#include <cstddef>

struct LegacyLookup {
    // Non-static: requires 'this' pointer in the first ABI register
    int operator[](std::size_t index) const noexcept;
};

struct ModernLookup {
    // Static: no 'this' pointer needed, first argument goes directly into the first register
    static int operator[](std::size_t index) noexcept;
};

int callLegacy(const LegacyLookup& obj, std::size_t idx) {
    return obj[idx];
}

int callModern(const ModernLookup& obj, std::size_t idx) {
    return obj[idx];
}
```

در تابع `()callLegacy`، کامپایلر مجبور است مقدار `idx` را از رجیستر دوم به رجیستر اول منتقل کند و رجیستر اول را با آدرس `obj` پر کند. اما در تابع `()callModern`، از آنجا که `[]operator` به‌صورت `static` تعریف شده است، آدرس `obj` اصلاً نیازی به انتقال ندارد و کامپایلر می‌تواند یک دستور پرش مستقیم (`jmp`) به `ModernLookup::operator[](unsigned long)` صادر کند (Tail Call Optimization بدون جابه‌جایی رجیسترها).

## کاربردهای عملی در ++C مدرن

استفاده از `[]static operator` در سناریوهای متعددی باعث تمیزی کد، کاهش سربار و افزایش بیانگری طراحی می‌شود.

### جدول‌های جست‌وجو و محاسبات زمان کامپایل

در سیستم‌های نهفته (Embedded Systems) یا موتورهای پردازشی که نیاز به نگاشت سریع مقادیر یا جداول از پیش محاسبه‌شده در حافظه `constexpr` یا ROM دارند، استفاده از یک ساختار بدون وضعیت با `[]static operator` بسیار ایده‌آل است.

```cpp
#include <array>
#include <cstdint>
#include <iostream>

class Crc8Table {
private:
    static constexpr std::array<std::uint8_t, 256> generateTable() noexcept {
        std::array<std::uint8_t, 256> table{};
        for (std::size_t i = 0; i < 256; ++i) {
            std::uint8_t crc = static_cast<std::uint8_t>(i);
            for (int j = 0; j < 8; ++j) {
                if (crc & 0x80) {
                    crc = static_cast<std::uint8_t>((crc << 1) ^ 0x07);
                } else {
                    crc <<= 1;
                }
            }
            table[i] = crc;
        }
        return table;
    }

    static constexpr auto kTable = generateTable();

public:
    // Stateless access to compile-time generated lookup table
    static constexpr std::uint8_t operator[](std::uint8_t index) noexcept {
        return kTable[index];
    }
};

int main() {
    constexpr Crc8Table crc_lookup;
    constexpr std::uint8_t check = crc_lookup[0x42];
    std::cout << "CRC8 value: " << static_cast<int>(check) << '\n';
}
```

### نگاشت‌های چندبعدی در `std::mdspan`

در کتابخانه استاندارد ++C23، نوع `std::mdspan` برای نمایش آرایه‌های چندبعدی بدون مالکیت (Non-owning Multidimensional Array View) معرفی شد. در معماری `std::mdspan`، نحوه نگاشت اندیس‌های چندبعدی به یک آفست خطی در حافظه توسط کلاس‌هایی به نام Layout Mapping انجام می‌شود.

برای طرح‌بندی‌های استاندارد و بدون وضعیت یا سیاست‌های دسترسی سفارشی (Custom Accessor Policies)، می‌توان از `[]static operator` استفاده کرد تا محاسبه اندیس چندبعدی بدون سربار اشاره‌گر `this` انجام شود.

```cpp
#include <cstddef>
#include <iostream>

template <std::size_t Width>
struct FixedRowMajorLayout {
    // Multi-parameter static subscript operator for 2D coordinate mapping
    static constexpr std::size_t operator[](std::size_t row, std::size_t col) noexcept {
        return row * Width + col;
    }
};

int main() {
    FixedRowMajorLayout<10> layout;
    constexpr std::size_t linear_index = layout[3, 7];
    std::cout << "Linear index: " << linear_index << '\n';
}
```

### اشیای پراکسی (Proxy Objects) و سیاست‌های سفارشی (Policy Classes)

در طراحی مبتنی بر سیاست (Policy-based Design)، کلاس‌های اصلی از کلاس‌های سیاست کوچک و بدون وضعیت ارث‌بری می‌کنند یا آن‌ها را به‌عنوان عضو نگه می‌دارند (معمولاً همراه با صفت `[[no_unique_address]]` از ++C20). تعریف `[]static operator` در این کلاس‌های سیاست تضمین می‌کند که عملیات اندیس‌گذاری هیچ وابستگی به آدرس حافظه زیرشیء (Subobject) ندارد و بهینه‌سازی‌های کامپایلر به حداکثر می‌رسد.

```cpp
#include <iostream>
#include <vector>

struct BoundsCheckedPolicy {
    template <typename Container>
    static decltype(auto) operator[](Container& c, std::size_t index) {
        return c.at(index);
    }
};

struct UncheckedPolicy {
    template <typename Container>
    static decltype(auto) operator[](Container& c, std::size_t index) noexcept {
        return c[index];
    }
};

template <typename T, typename AccessPolicy = UncheckedPolicy>
class SafeVector {
private:
    std::vector<T> data_;
    [[no_unique_address]] AccessPolicy policy_{};

public:
    SafeVector(std::initializer_list<T> init) : data_(init) {}

    decltype(auto) operator[](std::size_t index) {
        return policy_[data_, index];
    }
};

int main() {
    SafeVector<int, BoundsCheckedPolicy> vec{10, 20, 30};
    std::cout << "Element: " << vec[1] << '\n';
}
```

## مقایسه `[]static operator` با `()static operator`

هر دو ویژگی `[]static operator` و `()static operator` در استاندارد ++C23 معرفی شدند و هدف مشترکی را دنبال می‌کنند: حذف نیاز به اشاره‌گر `this` در عملگرهای بدون وضعیت. با این حال، تفاوت‌های مهمی در کاربرد و نحوه فراخوانی آن‌ها وجود دارد:

* تفاوت در نحوه فراخوانی: در `()static operator`، می‌توان عملگر را به‌صورت مستقیم روی نام نوع فراخوانی نکرد، اما می‌توان نشانگر به تابع عضو ایستا (Static Member Function Pointer) گرفت که یک اشاره‌گر تابع معمولی است (`(*)(...)`) نه یک Member Function Pointer. این ویژگی در `[]static operator` نیز دقیقاً به همین شکل است؛ یعنی عبارت `&MyType::operator[]` یک اشاره‌گر تابع استاندارد تولید می‌کند.
* ارتباط با Lambda Expressions: در ++C23، عبارات لامبدای بدون Capture که با کلیدواژه `static` تعریف می‌شوند، به‌طور خودکار `()static operator` تولید می‌کنند. اما در ++C، لامبداها عملگر `[]operator` تولید نمی‌کنند، بنابراین `[]static operator` صرفاً در تعریف کلاس‌ها و ساختارها (`class` و `struct`) کاربرد دارد.
* پشتیبانی از چند پارامتر: تا پیش از ++C23، عملگر `()operator` از ابتدا می‌توانست هر تعداد آرگومان بپذیرد، اما `[]operator` دقیقاً محدود به یک آرگومان بود. استاندارد ++C23 هم‌زمان محدودیت تک‌آرگومانی `[]operator` را برداشت و کلیدواژه `static` را برای آن مجاز کرد.

```cpp
#include <iostream>

struct Multiplier {
    static int operator[](int a, int b) noexcept {
        return a * b;
    }
};

int main() {
    // Taking the address of a static operator[] yields a regular function pointer
    int (*fn_ptr)(int, int) = &Multiplier::operator[];

    std::cout << "Via function pointer: " << fn_ptr(6, 7) << '\n';
}
```

## اشتباهات رایج و نکات کلیدی در طراحی

هنگام استفاده از `[]static operator` در پروژه‌های واقعی، توجه به موارد زیر از بروز خطاهای کامپایل و طراحی نادرست جلوگیری می‌کند:

### تلاش برای فراخوانی مستقیم با نام کلاس

یکی از رایج‌ترین اشتباهات برنامه‌نویسانی که به‌تازگی با این ویژگی آشنا می‌شوند، تلاش برای نوشتن عبارتی مانند `MyClass[0]` است. همان‌طور که پیش‌تر اشاره شد، این نحو در ++C نامعتبر است و باعث خطای سینتکس می‌شود.

```cpp
struct InvalidUsage {
    static int operator[](int i) { return i; }
};

void test() {
    // Compile-time error: expected unqualified-id or array declaration error
    // int x = InvalidUsage[0];

    // Correct usage: requires an instance or temporary object
    int y = InvalidUsage{}[0];
}
```

### استفاده غیرضروری در کلاس‌های دارای وضعیت (Stateful Classes)

اگر عملگر `[]operator` برای انجام کار خود به هر یک از اعضای غیر ایستای کلاس نیاز داشته باشد، امکان تعریف آن به‌صورت `static` وجود ندارد. تلاش برای دسترسی به اعضای غیر ایستا در بدنه `[]static operator` منجر به خطای کامپایل می‌شود. این ویژگی منحصراً برای عملیات‌هایی طراحی شده است که خروجی آن‌ها صرفاً تابعی از پارامترهای ورودی و داده‌های سراسری یا `static` است.

### ابهام در Overload Resolution با عملگرهای تبدیل

اگر کلاسی علاوه بر تعریف `[]static operator`، عملگر تبدیل به اشاره‌گر (Conversion Operator to Pointer) مانند `()operator int*` نیز داشته باشد، ممکن است در زمان فراخوانی `obj[0]` ابهام ایجاد شود. کامپایلر باید بین `[]static operator` تعریف‌شده در کلاس و عملگر اندیس‌گذاری داخلی زبان روی اشاره‌گر تبدیل‌شده یکی را انتخاب کند که در صورت تطابق نوع آرگومان، منجر به خطای Ambiguous Overload می‌شود.

```cpp
struct AmbiguousExample {
    int data[10]{};

    operator int*() noexcept { return data; }

    // Ambiguous when called with std::ptrdiff_t / int on a non-const object
    static int operator[](int index) noexcept { return index; }
};

void checkAmbiguity() {
    AmbiguousExample obj;
    // Compile-time error: ambiguous overload for 'operator[]'
    // int val = obj[0];
}
```

## زمان مناسب برای استفاده و عدم استفاده

تصمیم‌گیری برای استفاده از `[]static operator` باید بر اساس معماری کلاس و نیازمندی‌های پروژه انجام شود:

* زمان مناسب برای استفاده:
  * زمانی که یک کلاس یا ساختار کاملاً بدون وضعیت (Stateless) است و نقش یک نگاشت‌گر (Mapper)، جدول جست‌وجو یا محاسبه‌گر اندیسی را ایفا می‌کند.
  * در طراحی کلاس‌های سیاست (Policy Classes) و ساختارهای کمکی در برنامه‌نویسی قالب (Template Metaprogramming) که هدف به حداقل رساندن سربار ABI و حذف نیاز به اشاره‌گر `this` است.
  * زمانی که می‌خواهید آدرس `[]operator` را به‌عنوان یک اشاره‌گر تابع معمولی (`Function Pointer`) در اختیار رابط‌های C یا کالبک‌ها قرار دهید.

* زمان نامناسب برای استفاده:
  * زمانی که منطق دسترسی نیازمند خواندن یا تغییر داده‌های عضو هر نمونه از کلاس است.
  * زمانی که کد شما باید با استانداردهای قدیمی‌تر از ++C23 (مانند ++C17 یا ++C20) سازگار باشد، زیرا این ویژگی فاقد معادل مستقیم در نسخه‌های قبلی زبان است و استفاده از آن باعث شکستن سازگاری عقب‌رو (Backward Compatibility) می‌شود.
  * در سلسله‌مراتب‌های وراثتی که رفتار عملگر اندیس‌گذاری باید در زمان اجرا بر اساس نوع پویای شیء (Polymorphism) تغییر کند.

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>