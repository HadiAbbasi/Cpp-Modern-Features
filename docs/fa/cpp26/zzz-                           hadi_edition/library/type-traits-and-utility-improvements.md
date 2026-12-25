<div align="center">

[🇺🇸 English](../../en/cpp26/type-traits-and-utility-improvements.md) | [🇮🇷 فارسی](./type-traits-and-utility-improvements.md)

</div>

---

# بهبود Type Traits و ابزارهای کاربردی در ++C26

استاندارد ++C26 مجموعه‌ای از قابلیت‌های جدید را در حوزهٔ `Type Traits`، ارزیابی زمان کامپایل (`Constant Evaluation`)، تشخیص ویژگی‌های ساختاری انواع و ابزارهای عمومی کتابخانهٔ استاندارد معرفی می‌کند. این تغییرات نوشتن کدهای Generic دقیق‌تر، محدودسازی بهتر Templateها و بررسی برخی پیش‌شرط‌های سطح پایین را آسان‌تر می‌کنند.

این فصل میان سه دسته تمایز می‌گذارد: قابلیت‌های زبان، قابلیت‌های کتابخانهٔ استاندارد و امکاناتی که برای استفاده از آن‌ها به پشتیبانی نسخهٔ جدید کتابخانه و کامپایلر نیاز است. وجود یک قابلیت در استاندارد به معنی در دسترس بودن فوری آن در تمام نسخه‌های کامپایلرها نیست.

## نمای کلی تغییرات

قابلیت‌های این مجموعه را می‌توان به چند گروه تقسیم کرد:

- تشخیص روابط ارث‌بری و وضعیت حافظه: `std::is_virtual_base_of`، `std::is_sufficiently_aligned` و `std::is_within_lifetime`.
- بررسی ساختاری بودن نوع و مرتب‌سازی پایدار انواع در زمان کامپایل: `std::is_structural` و قابلیت‌های مرتبط با `constexpr` type ordering.
- ثابت‌های نوع‌دار زمان کامپایل: `std::constant_wrapper`.
- بهبود تشخیص‌پذیری فراخوانی `std::apply`: `std::apply_result`، `std::is_applicable` و `std::is_nothrow_applicable`.
- جابه‌جایی `std::monostate` به `<utility>` و شفاف‌تر شدن قیود مقایسه در انواع مرکب.

## تشخیص ارث‌بری مجازی با std::is_virtual_base_of

### مسئله‌ای که این Trait حل می‌کند

در ++C، ارث‌بری مجازی (`virtual inheritance`) روی چیدمان شیء و نحوهٔ تبدیل اشاره‌گرها به Base Class اثر می‌گذارد. پیش از ++C26، کتابخانهٔ استاندارد Trait مستقیمی برای پرسیدن این سؤال نداشت که آیا یک کلاس، Base Class مجازی کلاس دیگری است یا خیر.

قابلیت `std::is_virtual_base_of` این خلأ را پر می‌کند. این Trait در `<type_traits>` قرار دارد و یک مقدار Boolean در زمان کامپایل تولید می‌کند.

### شکل استفاده

```cpp
#include <type_traits>

struct Base {};

struct OrdinaryDerived : Base {};

struct VirtualDerived : virtual Base {};

static_assert(!std::is_virtual_base_of_v<Base, OrdinaryDerived>);
static_assert( std::is_virtual_base_of_v<Base, VirtualDerived>);
```

پارامتر نخست، نوع Base و پارامتر دوم، نوع Derived است. بنابراین ترتیب پارامترها را با Traitهایی مانند `std::is_base_of` اشتباه نگیرید.

### تفاوت با std::is_base_of

`std::is_base_of` فقط رابطهٔ Base/Derived را بررسی می‌کند و مجازی بودن مسیر ارث‌بری را مشخص نمی‌کند. در مقابل، `std::is_virtual_base_of` برای تشخیص رابطهٔ ارث‌بری مجازی طراحی شده است.

```cpp
#include <type_traits>

struct A {};
struct B : A {};
struct C : virtual A {};

static_assert(std::is_base_of_v<A, B>);
static_assert(std::is_base_of_v<A, C>);

static_assert(!std::is_virtual_base_of_v<A, B>);
static_assert( std::is_virtual_base_of_v<A, C>);
```

### کاربردهای عملی

- ساخت ابزارهای Reflection-like و تحلیل سلسله‌مراتب کلاس‌ها.
- نوشتن کتابخانه‌هایی که رفتارشان به هزینه یا ساختار ارث‌بری مجازی وابسته است.
- ایجاد محدودیت‌های Template برای APIهایی که به virtual base مشخصی نیاز دارند.
- تست‌های زمان کامپایل برای قراردادهای طراحی کلاس‌ها.

### محدودیت‌ها و نکات طراحی

این Trait جایگزین طراحی درست سلسله‌مراتب کلاس‌ها نیست و نباید صرفاً برای انتخاب یک مسیر اجرایی کم‌اهمیت استفاده شود. همچنین تشخیص وجود virtual base با تشخیص نوع واقعی شیء در Runtime تفاوت دارد؛ این Trait دربارهٔ رابطهٔ نوعی است، نه Dynamic Type یک Object.

## بررسی Alignment با std::is_sufficiently_aligned

### مفهوم Alignment

هر نوع در ++C الزاماتی برای هم‌ترازی حافظه (`Alignment`) دارد. برای مثال، آدرس یک شیء از نوعی با `alignof(T) == 16` باید با مرز هم‌ترازی ۱۶ بایتی سازگار باشد. عملگر `alignof` الزام هم‌ترازی یک نوع را می‌دهد، اما برای بررسی یک Pointer مشخص کافی نیست.

تابع `std::is_sufficiently_aligned` که در ++C26 و هدر `<memory>` اضافه شده، بررسی می‌کند Pointer داده‌شده به شیئی اشاره می‌کند که هم‌ترازی آن دست‌کم مقدار درخواستی است یا خیر.

### امضای تابع

```cpp
#include <memory>

template<std::size_t N, class T>
bool is_sufficiently_aligned(T* ptr);
```

مقدار `N` باید توانِ دو باشد. تابع `true` برمی‌گرداند اگر شیء مورد اشاره حداقل هم‌ترازی `N` را داشته باشد؛ در غیر این صورت مقدار `false` برگردانده می‌شود.

### مثال کاربردی

```cpp
#include <cassert>
#include <cstddef>
#include <memory>

struct alignas(64) CacheLine {
    std::byte data[64];
};

int main() {
    CacheLine object{};

    static_assert(alignof(CacheLine) >= 64);

    assert(std::is_sufficiently_aligned<64>(&object));
    assert(std::is_sufficiently_aligned<16>(&object));
}
```

### ارتباط با std::assume_aligned

تابع `std::assume_aligned<N>` از ++C20 به کامپایلر اجازه می‌دهد فرض کند Pointer با مرز `N` بایت هم‌تراز است. این فرض می‌تواند بهینه‌سازی‌هایی مانند دسترسی برداری را ممکن کند؛ اما اگر فرض نادرست باشد، رفتار برنامه تعریف‌نشده خواهد بود.

از `std::is_sufficiently_aligned` می‌توان برای بررسی شرط پیش از استفاده از `std::assume_aligned` کمک گرفت:

```cpp
#include <cassert>
#include <memory>

void process(float* data) {
    assert(std::is_sufficiently_aligned<32>(data));

    float* aligned = std::assume_aligned<32>(data);

    // Use aligned for operations that benefit from the alignment guarantee.
    (void)aligned;
}
```

این مثال فقط زمانی معتبر است که `data` واقعاً به یک شیء یا عنصر معتبر از نوع `float` اشاره کند. بررسی Alignment، اعتبار Pointer، اندازهٔ بافر یا زنده بودن شیء را اثبات نمی‌کند.

### نکات مهم و خطاهای رایج

- مقدار Template یعنی `N` باید توان دو باشد.
- Pointer باید به شیئی از نوع سازگار با `T` اشاره کند؛ پاس دادن Pointer نامعتبر یا Pointer به نوع نامرتبط مجوز بررسی دلخواه آدرس نیست.
- نتیجهٔ `false` به معنی نامعتبر بودن Pointer نیست؛ فقط شرط هم‌ترازی درخواستی برقرار نیست.
- این تابع جایگزین `alignof`، `alignas` یا مدیریت صحیح حافظه نیست.
- پس از بررسی موفق، نباید تضمین را برای Pointer دیگری که ممکن است Offset متفاوتی داشته باشد تعمیم داد.
- `std::assume_aligned` یک ابزار اعلام فرض بهینه‌سازی است، نه عملیاتی برای اصلاح یا هم‌تراز کردن Pointer.

### ارتباط با aligned_accessor

پیشنهاد P2897، نوع `std::aligned_accessor` را برای استفاده در `std::mdspan` معرفی می‌کند. این Accessor به الگوریتم‌ها و پیاده‌سازی‌ها اجازه می‌دهد تضمین هم‌ترازی عناصر را در قرارداد دسترسی به داده بیان کنند. تابع آزاد `std::is_sufficiently_aligned` نیز ابزار عمومی‌تری برای بررسی هم‌ترازی Pointer است. این دو قابلیت مرتبط‌اند، اما یکسان نیستند: اولی Accessor مربوط به `mdspan` است و دومی تابعی برای پرس‌وجوی Alignment.

## بررسی Lifetime با std::is_within_lifetime

### مسئلهٔ Lifetime در Constant Evaluation

مدل عمر اشیاء (`Object Lifetime`) یکی از بخش‌های حساس مدل حافظهٔ ++C است. در زمان اجرا می‌توان با بررسی وضعیت برنامه از خطاهای مربوط به دسترسی به شیء پیشگیری کرد، اما در `Constant Evaluation` بعضی عملیات به اطلاعاتی نیاز دارند که تشخیص آن‌ها دشوار است؛ از جمله اینکه کدام عضو از یک `union` در حال حاضر فعال است.

قابلیت `std::is_within_lifetime` در ++C26 برای بررسی این موضوع در زمان ارزیابی ثابت ارائه شده است. این تابع در `<type_traits>` تعریف می‌شود و `consteval` است؛ بنابراین فراخوانی آن باید در زمان کامپایل ارزیابی شود.

### شکل استفاده

```cpp
#include <type_traits>

union Value {
    int integer;
    float real;
};

constexpr bool check_active_member() {
    Value value{.integer = 42};

    return std::is_within_lifetime(&value.integer);
}

static_assert(check_active_member());
```

در این مثال، عضو `integer` در زمان ساخت `value` فعال می‌شود و بررسی Lifetime برای اشاره‌گر آن در Constant Evaluation موفق است.

### بررسی عضو غیرفعال

```cpp
#include <type_traits>

union Value {
    int integer;
    float real;
};

constexpr bool check_inactive_member() {
    Value value{.integer = 42};

    return std::is_within_lifetime(&value.real);
}
```

نباید نتیجهٔ این تابع را به‌عنوان راهی برای خواندن عضو غیرفعال `union` تفسیر کرد. هدف تابع بررسی قرار داشتن شیء در بازهٔ Lifetime مربوط است، نه فعال‌سازی عضو یا مجاز کردن Type Punning.

### کاربردها

- پیاده‌سازی عملیات `constexpr` روی Unionها.
- ساخت کتابخانه‌های کم‌سطحی که در Constant Evaluation باید وضعیت Lifetime را تشخیص دهند.
- نوشتن تست‌های زمان کامپایل برای مسیرهای ساخت و تخریب اشیاء.
- پشتیبانی از الگوریتم‌هایی که انتخاب عضو فعال Union در آن‌ها بخشی از منطق کامپایل است.

### محدودیت‌ها

`std::is_within_lifetime` ابزار عمومی تشخیص اعتبار هر Pointer در Runtime نیست. این تابع `consteval` است و برای استفاده در کد Runtime به‌عنوان یک بررسی معمولی طراحی نشده است. همچنین بررسی Lifetime به‌تنهایی مجوز دسترسی به حافظهٔ خارج از محدوده، استفاده از Pointer آویزان یا خواندن عضو غیرفعال Union را صادر نمی‌کند.

## تشخیص Structural Type با std::is_structural

### Structural Type چیست؟

در ++C، برخی قابلیت‌های Template و به‌ویژه `Non-type Template Parameter`ها به انواعی نیاز دارند که ویژگی‌های مشخصی داشته باشند. به این دسته از انواع، `Structural Type` گفته می‌شود.

این مفهوم در ++C20 با گسترش قابلیت‌های Non-type Template Parameter اهمیت بیشتری پیدا کرد. برای نمونه، انواع Scalar و بعضی انواع Literal Class می‌توانند Structural باشند؛ البته کلاس باید محدودیت‌های مشخصی از جمله شرایط مربوط به Base Classها، اعضای داده و دسترسی آن‌ها را رعایت کند.

### چرا Trait مستقلی لازم است؟

پیش از وجود Trait استاندارد، بررسی Structural بودن یک نوع به روش‌های غیرمستقیم، آزمون‌های پیچیده یا ابزارهای اختصاصی کامپایلر وابسته بود. این موضوع به‌خصوص برای کتابخانه‌هایی که API آن‌ها به Structural Type وابسته است، مشکل‌ساز بود.

قابلیت `std::is_structural` این ویژگی را به شکل یک پرس‌وجوی استاندارد در دسترس قرار می‌دهد.

```cpp
#include <type_traits>

struct Point {
    int x;
    int y;
};

struct Encapsulated {
private:
    int value;
};

static_assert(std::is_structural_v<int>);
static_assert(std::is_structural_v<Point>);
static_assert(!std::is_structural_v<Encapsulated>);
```

نکته: جزئیات دقیق Structural بودن تابع قواعد استاندارد است؛ صرفاً `public` بودن اعضا یا Literal بودن کلاس به‌تنهایی برای نتیجه‌گیری کافی نیست. در طراحی واقعی باید تمام الزامات Structural Type بررسی شوند.

### ارتباط با Non-type Template Parameter

```cpp
template<auto Value>
struct ConstantTag {};

struct Coordinate {
    int x;
    int y;
};

template<Coordinate Position>
struct AtPosition {};

using Origin = AtPosition<Coordinate{0, 0}>;
```

نوع `Coordinate` نمونه‌ای از Class Type است که در صورت رعایت الزامات Structural Type می‌تواند به‌عنوان Non-type Template Parameter استفاده شود.

### چه زمانی استفاده کنیم؟

- وقتی API یک Template به Structural بودن نوع وابسته است.
- هنگام تولید Diagnostic واضح‌تر برای انواع نامعتبر.
- در کتابخانه‌های عمومی که باید محدودیت‌های نوعی را به‌صورت استاندارد بیان کنند.
- در ابزارهای Metaprogramming و کدهای مرتبط با Reflection.

### چه زمانی استفاده نکنیم؟

اگر هدف فقط بررسی یک ویژگی خاص مانند `std::is_trivially_copyable` یا `std::is_literal_type` قدیمی است، Traitهای دقیق همان ویژگی مناسب‌ترند. Structural بودن مفهومی مستقل است و نباید با Trivial بودن، Standard Layout بودن یا Literal بودن یکی فرض شود.

## مرتب‌سازی استاندارد انواع در زمان کامپایل

### مسئلهٔ ترتیب نوع‌ها

برخی الگوریتم‌های Metaprogramming نیاز دارند انواع را به شکلی قطعی مرتب یا مقایسه کنند. اگر ترتیب‌دهی فقط به آدرس داخلی اشیاء، ترتیب ثبت انواع در یک Translation Unit یا رفتار خاص کامپایلر متکی باشد، قابلیت حمل (`Portability`) و تکرارپذیری نتیجه کاهش می‌یابد.

پیشنهاد P2830 با عنوان `Standardized Constexpr Type Ordering` به استانداردسازی ترتیب قابل استفاده در Constant Evaluation می‌پردازد. هدف چنین سازوکاری فراهم کردن مبنایی استاندارد برای مقایسه و مرتب‌سازی هویت نوع‌ها در زمان کامپایل است.

### چرا این موضوع مهم است؟

کاربردهای مهم این قابلیت عبارت‌اند از:

- ساخت مجموعه‌ها و Mapهای نوع‌محور در زمان کامپایل.
- مرتب‌سازی Type Listها برای تولید ساختارهای یکسان.
- ایجاد Dispatch قطعی بر اساس نوع.
- کاهش وابستگی به جزئیات پیاده‌سازی کامپایلر.

### ملاحظهٔ مهم دربارهٔ API

باید میان «وجود یک ترتیب استاندارد برای انواع» و «وجود یک عملگر عمومی برای مرتب‌سازی هر نوع» تفاوت گذاشت. ترتیب استاندارد، به‌تنهایی یک Container یا الگوریتم Sort ایجاد نمی‌کند. همچنین نباید از آن برای استنتاج معنای وراثت، سازگاری تبدیل یا ترتیب منطقی انواع استفاده کرد.

در کدهای قابل‌حمل، نام دقیق API و شرایط استفاده را بر اساس نسخهٔ نهایی استاندارد و پشتیبانی کتابخانه بررسی کنید؛ جزئیات نسخه‌های اولیهٔ Proposal ممکن است در فرایند استانداردسازی تغییر کرده باشند.

## ثابت‌های نوع‌دار با std::constant_wrapper

### مسئلهٔ ثابت‌های زمان کامپایل

در ++C، مقادیر ثابت در Templateها اغلب از طریق `std::integral_constant` یا Non-type Template Parameterها نمایش داده می‌شوند. این روش‌ها برای مقادیر عددی و Boolean مناسب‌اند، اما در طراحی APIهای Generic گاهی به Wrapper انعطاف‌پذیرتری برای نمایش یک مقدار ثابت نیاز است.

پیشنهاد P2781 با عنوان `std::constexpr_wrapper` در مسیر استانداردسازی به نوع `std::constant_wrapper` مربوط شده است. این ابزار یک مقدار را در قالب یک نوع قابل استفاده در زمینه‌های Constant Evaluation بسته‌بندی می‌کند.

### ایدهٔ اصلی

یک Wrapper ثابت می‌تواند مقدار را به بخشی از نوع تبدیل کند و در نتیجه در طراحی Templateها، Overload Resolution و APIهای مبتنی بر ثابت‌ها مفید باشد.

```cpp
#include <type_traits>

using Three = std::integral_constant<int, 3>;

static_assert(Three::value == 3);
```

مثال بالا از ابزار قدیمی‌تر `std::integral_constant` استفاده می‌کند تا ایدهٔ ثابت نوع‌دار را نشان دهد؛ این مثال جایگزین امضای API جدید `std::constant_wrapper` نیست.

### کاربردهای بالقوه

- انتقال مقدارهای ثابت به APIهای Generic.
- ساخت Callable یا Tagهای نوع‌محور.
- ساده‌سازی برخی الگوهای Compile-time Dispatch.
- استفاده از مقدار ثابت در جاهایی که نوع حامل مقدار اهمیت دارد.

### نکات طراحی

`std::constant_wrapper` را نباید با `constexpr` روی یک متغیر معمولی یکسان دانست. متغیر `constexpr` یک مقدار ثابت است، اما Wrapper ثابت می‌تواند هویت نوعی آن مقدار را نیز در API حفظ کند. انتخاب میان این روش‌ها به نیاز Template و نحوهٔ استفاده از مقدار بستگی دارد.

## بهبود std::apply با std::apply_result و Traitهای Applicability

### مشکل SFINAE در std::apply

تابع `std::apply` از ++C17 برای فراخوانی یک Callable با عناصر یک Tuple-like Object استفاده می‌شود. در برخی الگوهای Generic، بررسی معتبر بودن فراخوانی `std::apply` در یک `requires` expression یا SFINAE می‌توانست به خطای سخت کامپایل منجر شود؛ علت این بود که نوع بازگشتی تابع با `decltype(auto)` و از طریق بدنهٔ تابع استنتاج می‌شد.

پیشنهاد P1317R2 این مسئله را با فراهم کردن Traitهای عمومی‌تر و استفاده از نوع بازگشتی قابل‌بررسی حل می‌کند.

### نوع نتیجه با std::apply_result

قابلیت `std::apply_result` و Alias آن یعنی `std::apply_result_t` نوع نتیجهٔ اعمال Callable روی عناصر Tuple-like را مشخص می‌کنند.

```cpp
#include <tuple>
#include <type_traits>

struct Add {
    int operator()(int a, int b) const noexcept {
        return a + b;
    }
};

using Args = std::tuple<int, int>;

static_assert(std::is_same_v<
    std::apply_result_t<Add, Args>,
    int
>);
```

این Trait امکان پرس‌وجوی نوع نتیجه را بدون نیاز به اجرای مستقیم `std::apply` فراهم می‌کند.

### بررسی قابلیت فراخوانی با std::is_applicable

Trait مربوط به `std::is_applicable` مشخص می‌کند آیا Callable موردنظر با عناصر نوع Tuple-like داده‌شده قابل فراخوانی است یا خیر.

```cpp
#include <tuple>
#include <type_traits>

struct Add {
    int operator()(int, int) const;
};

struct OneArgument {
    int operator()(int) const;
};

using TwoInts = std::tuple<int, int>;

static_assert(std::is_applicable_v<Add, TwoInts>);
static_assert(!std::is_applicable_v<OneArgument, TwoInts>);
```

این قابلیت برای نوشتن Constraintهای Generic مفید است؛ به‌خصوص زمانی که API می‌خواهد پیش از instantiate کردن مسیر اصلی، معتبر بودن فراخوانی را بررسی کند.

### بررسی noexcept با std::is_nothrow_applicable

در مواردی که Exception Guarantee اهمیت دارد، صرفاً قابل فراخوانی بودن کافی نیست. `std::is_nothrow_applicable` بررسی می‌کند آیا فراخوانی Callable با عناصر Tuple-like بدون امکان پرتاب Exception انجام می‌شود یا خیر.

```cpp
#include <tuple>
#include <type_traits>

struct SafeAdd {
    int operator()(int, int) const noexcept {
        return 0;
    }
};

struct ThrowingAdd {
    int operator()(int, int) const {
        return 0;
    }
};

using Args = std::tuple<int, int>;

static_assert(std::is_nothrow_applicable_v<SafeAdd, Args>);
static_assert(!std::is_nothrow_applicable_v<ThrowingAdd, Args>);
```

### تفاوت با std::is_invocable

`std::is_invocable` از ++C17 قابلیت فراخوانی یک Callable با فهرست مشخصی از Argument Typeها را بررسی می‌کند. اما `std::is_applicable` برای بررسی فراخوانی با عناصر یک Tuple-like Object طراحی شده است.

بنابراین اگر Argumentها از قبل به‌صورت یک Pack از نوع‌ها در اختیار شما هستند، `std::is_invocable` همچنان انتخاب طبیعی است. اگر ورودی به شکل یک Tuple-like Object مدل شده است، Traitهای Applicability مستقیماً با ساختار دادهٔ شما کار می‌کنند.

### نکات سازگاری

`std::apply` از ++C17 وجود داشته است، اما Traitهای جدید مربوط به P1317 بخشی از بهبودهای ++C26 هستند. همچنین پشتیبانی از انواع Tuple-like و جزئیات مربوط به `get` باید با نسخهٔ نهایی استاندارد و پیاده‌سازی کتابخانه تطبیق داده شود.

## انتقال std::monostate به هدر utility

### نقش std::monostate

نوع `std::monostate` از ++C17 برای استفاده به‌عنوان یک Alternative خالی در `std::variant` معرفی شده است. این نوع امکان ایجاد Variantای را فراهم می‌کند که یک حالت بی‌مقدار یا پیش‌فرض نیز داشته باشد.

```cpp
#include <variant>

using Result = std::variant<std::monostate, int, double>;

int main() {
    Result value;

    if (std::holds_alternative<std::monostate>(value)) {
        // The variant currently holds the empty state.
    }
}
```

### تغییر در ++C26

پیشنهاد P0472R3، تعریف `std::monostate` را به هدر `<utility>` منتقل می‌کند. دلیل این تغییر آن است که این نوع از نظر مفهومی یک Utility عمومی است و نباید استفاده از آن به هدر `<variant>` وابسته باشد.

در کدهایی که فقط به خود نوع `std::monostate` نیاز دارند، می‌توان از `<utility>` استفاده کرد. برای عملیات مربوط به `std::variant` همچنان باید `<variant>` را Include کرد.

```cpp
#include <utility>

struct State {
    std::monostate empty;
};
```

این تغییر به معنی حذف `std::monostate` از قابلیت‌های `variant` نیست؛ صرفاً محل تعریف آن در کتابخانهٔ استاندارد تغییر می‌کند.

## قیود مقایسه در pair و tuple و optional و variant

### اهمیت Comparison Constraints

انواع مرکب استاندارد مانند `std::pair`، `std::tuple`، `std::optional` و `std::variant` عملگرهای مقایسه‌ای را بر اساس مقایسهٔ اعضا یا Alternativeهای خود ارائه می‌کنند.

برای مثال، مقایسهٔ دو `std::pair<T, U>` به قابلیت مقایسهٔ مؤلفه‌های `T` و `U` وابسته است. اگر یکی از این نوع‌ها قابل مقایسه نباشد، عملگر مقایسه نباید به‌صورت نامعتبر در دسترس قرار گیرد.

در استانداردهای جدید، استفاده از `Constraints` و `Concepts` برای بیان دقیق‌تر این شرایط اهمیت بیشتری پیدا کرده است.

### مقایسهٔ pair و tuple

```cpp
#include <concepts>
#include <tuple>
#include <utility>

struct NotComparable {};

struct Comparable {
    int value;

    friend bool operator==(const Comparable&, const Comparable&) = default;
};

static_assert(std::equality_comparable<Comparable>);
static_assert(!std::equality_comparable<NotComparable>);

int main() {
    std::pair<Comparable, int> a{{1}, 2};
    std::pair<Comparable, int> b{{1}, 2};

    bool equal = (a == b);
    (void)equal;
}
```

### مقایسهٔ optional

`std::optional<T>` برای مقایسه به قابلیت‌های مقایسه‌ای نوع `T` نیاز دارد. وضعیت خالی و وضعیت دارای مقدار نیز در قواعد مقایسه نقش دارند.

```cpp
#include <optional>

int main() {
    std::optional<int> first = 10;
    std::optional<int> second = 20;
    std::optional<int> empty;

    bool a = first < second;
    bool b = empty < first;

    (void)a;
    (void)b;
}
```

### مقایسهٔ variant

`std::variant` مقایسه را با توجه به وضعیت و Alternative فعال انجام می‌دهد. بنابراین قابلیت مقایسهٔ Alternativeهای مربوط در دسترس بودن عملیات مقایسه اثر دارد.

```cpp
#include <variant>

int main() {
    std::variant<int, double> first = 10;
    std::variant<int, double> second = 20.0;

    bool equal = (first == second);
    (void)equal;
}
```

### توصیه‌های طراحی

- برای محدودسازی APIهای Generic، از Conceptهای استاندارد مانند `std::equality_comparable` و `std::three_way_comparable` استفاده کنید.
- فرض نکنید هر نوعی که در یک Container مرکب قرار می‌گیرد الزاماً قابلیت مقایسه دارد.
- در طراحی Template، Constraintها را تا حد امکان در Interface بیان کنید تا خطاهای طولانی و مبهم هنگام Instantiate شدن کاهش یابد.
- تفاوت میان مقایسهٔ مقدار، مقایسهٔ وضعیت و ترتیب‌دهی سه‌راهه (`Three-way Comparison`) را در نظر بگیرید.

تغییرات مربوط به قیود مقایسه باید بر اساس متن نهایی هر Proposal و نسخهٔ استاندارد بررسی شوند؛ نباید یک تغییر عمومی در Constraintها را بدون بررسی به همهٔ این انواع نسبت داد.

## مثال‌های ترکیبی برای طراحی Generic

### تشخیص virtual base در Constraint

در ++C20 می‌توان از `requires` برای محدود کردن Template استفاده کرد. در ++C26 می‌توان Trait جدید را در چنین Constraintهایی به کار برد:

```cpp
#include <type_traits>

template<class Base, class Derived>
requires std::is_virtual_base_of_v<Base, Derived>
struct VirtualBaseHandler {
    static constexpr bool handles_virtual_base = true;
};

struct Root {};
struct Node : virtual Root {};

using Handler = VirtualBaseHandler<Root, Node>;

static_assert(Handler::handles_virtual_base);
```

این الگو زمانی مفید است که یک کتابخانه فقط برای سلسله‌مراتب‌هایی با Virtual Base مشخص، رفتار ویژه‌ای ارائه می‌دهد.

### بررسی Alignment پیش از بهینه‌سازی

```cpp
#include <cassert>
#include <memory>

template<class T>
T* get_aligned_pointer(T* ptr) {
    assert(std::is_sufficiently_aligned<32>(ptr));
    return std::assume_aligned<32>(ptr);
}
```

این تابع فرض می‌کند شرط هم‌ترازی در زمان اجرا برقرار است. در کد Production، سیاست برخورد با ورودی نامعتبر باید متناسب با قرارداد API انتخاب شود؛ `assert` در Buildهای دارای `NDEBUG` ممکن است حذف شود.

### Compile-time Dispatch

```cpp
#include <type_traits>

template<class T>
constexpr int classify() {
    if constexpr (std::is_integral_v<T>) {
        return 1;
    } else if constexpr (std::is_floating_point_v<T>) {
        return 2;
    } else {
        return 0;
    }
}

static_assert(classify<int>() == 1);
static_assert(classify<double>() == 2);
static_assert(classify<void*>() == 0);
```

این نمونه از Traitهای قدیمی استفاده می‌کند، اما الگوی آن برای ترکیب با Traitهای جدید ++C26 نیز کاربرد دارد.

## ملاحظات پیاده‌سازی و سازگاری کامپایلر

### نسخهٔ زبان و نسخهٔ کتابخانه

فعال کردن حالت ++C26 در کامپایلر لزوماً به معنی پشتیبانی کامل کتابخانهٔ استاندارد از همهٔ قابلیت‌های جدید نیست. برای مثال، یک کامپایلر ممکن است بخش‌هایی از زبان را پیاده‌سازی کرده باشد، اما نسخهٔ همراه Standard Library هنوز برخی Traitها یا توابع جدید را ارائه نکند.

### Feature-test Macroها

برای تشخیص پشتیبانی کتابخانه، از Feature-test Macroهای تعریف‌شده در استاندارد استفاده کنید. برای نمونه، قابلیت `std::is_sufficiently_aligned` دارای Macro زیر است:

```cpp
#include <version>

#ifdef __cpp_lib_is_sufficiently_aligned
    // The library provides std::is_sufficiently_aligned.
#endif
```

مقدار Macro را در صورت نیاز با مقدار حداقل مشخص‌شده در مستندات همان قابلیت مقایسه کنید. صرف تعریف شدن یک Macro قدیمی‌تر یا وجود یک نام در Header تضمین نمی‌کند که تمام اصلاحات بعدی نیز پیاده‌سازی شده باشند.

### بررسی پشتیبانی در عمل

برای پروژه‌های واقعی پیشنهاد می‌شود:

- نسخهٔ کامپایلر و Standard Library را جداگانه بررسی کنید.
- Feature-test Macro مناسب را در Build Configuration کنترل کنید.
- مثال‌های کوچک Compile-time را در CI اجرا کنید.
- به مستندات پیاده‌سازی‌های مورد استفاده مانند libstdc++، libc++ و MSVC STL مراجعه کنید.
- در صورت نیاز، برای نسخه‌های قدیمی‌تر یک مسیر جایگزین محدود و مستند ارائه دهید.

## اشتباهات رایج

- **یکی دانستن Traitها:** `std::is_base_of` و `std::is_virtual_base_of` دو پرس‌وجوی متفاوت‌اند.
- **فرض کردن اعتبار Pointer پس از بررسی Alignment:** هم‌ترازی به معنی معتبر بودن Pointer یا زنده بودن شیء نیست.
- **استفادهٔ Runtime از تابع consteval:** `std::is_within_lifetime` برای Constant Evaluation طراحی شده است.
- **اشتباه گرفتن Structural با Trivial:** Structural بودن، Trivial بودن و Standard Layout بودن مفاهیم جداگانه‌ای هستند.
- **فرض پشتیبانی کامل با فعال کردن C++26:** قابلیت زبان و قابلیت کتابخانه باید جداگانه بررسی شوند.
- **استفاده از فرض‌های غیرمستند دربارهٔ ترتیب نوع‌ها:** ترتیب استاندارد نوع‌ها را نباید معادل رابطهٔ معنایی میان انواع دانست.
- **نادیده گرفتن Constraints در انواع مرکب:** قابلیت مقایسهٔ یک `pair`، `tuple`، `optional` یا `variant` به نوع‌ها و وضعیت‌های درگیر وابسته است.

## جمع‌بندی

تغییرات ++C26 در حوزهٔ Type Traits و Utilityها، امکانات استاندارد بیشتری برای پرس‌وجو دربارهٔ ساختار و رفتار نوع‌ها فراهم می‌کنند. `std::is_virtual_base_of` تشخیص Virtual Inheritance را ساده می‌کند؛ `std::is_sufficiently_aligned` راهی استاندارد برای بررسی هم‌ترازی یک شیء فراهم می‌آورد؛ و `std::is_within_lifetime` بخشی از نیازهای Constant Evaluation مرتبط با Lifetime را پوشش می‌دهد.

در بخش Metaprogramming، تشخیص Structural Type، مرتب‌سازی استاندارد نوع‌ها و Wrapperهای مقدار ثابت به طراحی کتابخانه‌های Generic کمک می‌کنند. همچنین Traitهای جدید مرتبط با `std::apply` امکان بررسی نوع نتیجه، قابلیت فراخوانی و `noexcept` بودن را به شکل دقیق‌تری فراهم می‌آورند.

مهم‌ترین اصل در استفاده از این قابلیت‌ها آن است که هر Trait را دقیقاً برای همان پرس‌وجویی به کار ببریم که استاندارد تعریف کرده است. بررسی Alignment، Lifetime، ساختار نوع و قابلیت فراخوانی هرکدام قرارداد متفاوتی دارند و جایگزین یکدیگر نیستند.

## منابع و پیشنهادهای WG21

مقالات زیر در شکل‌گیری یا توضیح قابلیت‌های این حوزه نقش دارند. شمارهٔ Revision مشخص‌شده در درخواست، نسخهٔ مورد اشاره است؛ برای پیاده‌سازی نهایی باید آخرین متن پذیرفته‌شده و متن استاندارد منتشرشده را مبنا قرار داد.

- [P2985R0 — A type trait for detecting virtual base classes](https://wg21.link/P2985R0)
- [P2897R7 — aligned_accessor: An mdspan accessor expressing pointer over-alignment](https://wg21.link/P2897R7)
- [P2641R4 — Checking if a union alternative is active (`std::is_within_lifetime`)](https://wg21.link/P2641R4)
- [P3856R8 — New reflection metafunction: `is_structural_type`](https://wg21.link/P3856R8)
- [P2830R10 — Standardized Constexpr Type Ordering](https://wg21.link/P2830R10)
- [P2781R9 — `std::constexpr_wrapper`](https://wg21.link/P2781R9)
- [P1317R2 — Remove return type deduction in `std::apply`](https://wg21.link/P1317R2)
- [P0472R3 — Put `std::monostate` in `<utility>`](https://wg21.link/P0472R3)
- [P2944R3](https://wg21.link/P2944R3)

### یادداشت دربارهٔ نام‌ها و Revisionها

عنوان و Revision یک Proposal لزوماً نام نهایی API در متن استاندارد را نشان نمی‌دهد. برای نمونه، P2781 در Revisionهای مختلف با نام `std::constexpr_wrapper` شناخته شده است؛ بنابراین در کد نهایی باید نامی را به کار برد که در متن نهایی استاندارد آمده است. به همین ترتیب، P2897 مستقیماً دربارهٔ `aligned_accessor` است و ارتباط آن با `std::is_sufficiently_aligned` از مسیر تکامل طراحی Alignment در آن پیشنهاد شکل گرفته است.

همچنین فهرست Proposalهای بالا از نظر دامنه یکسان نیست: P1317R2 به بهبود `std::apply` مربوط است و P0472R3 انتقال `std::monostate` را دنبال می‌کند. برای تغییرات مقایسه‌ای `pair`، `tuple`، `optional` و `variant` باید Proposalها و LWG Issueهای مشخصاً مرتبط با همان wording بررسی شوند و نباید بدون تطبیق عنوان و متن، آن‌ها را به یک مقاله نسبت داد.


---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>