<div align="center">

[🇺🇸 English](../../en/cpp26/pack-indexing.md) | [🇮🇷 فارسی](./pack-indexing.md)

</div>

---

# نمایه‌گذاری Pack در ++C26

## مقدمه

در برنامه‌نویسی قالبی، `parameter pack` دنباله‌ای از پارامترهای نوعی، مقادیر یا پارامترهای تابعی است که تعداد عناصر آن هنگام کامپایل مشخص می‌شود. از ++C11 به بعد، `pack expansion` امکان تولید ساختارهایی متناظر با همهٔ عناصر یک pack را فراهم کرده است؛ اما انتخاب مستقیم یک عنصر مشخص از این دنباله، پیش از ++C26، معمولاً به بازگشت قالبی، `std::tuple_element`، `std::get` یا ابزارهای کتابخانه‌ای متکی بود.

قابلیت **Pack Indexing** که بر اساس پیشنهاد `P2662R3` وارد ++C26 شد، این خلأ را با یک نحو زبانی مستقیم برطرف می‌کند. با این قابلیت می‌توان عنصر شمارهٔ مشخصی از یک pack را انتخاب کرد؛ نتیجه بسته به نوع pack، یک expression یا یک type است.

این ویژگی برای کدهای generic و metaprogramming اهمیت دارد: پیاده‌سازی کوتاه‌تر می‌شود، نیاز به لایه‌های بازگشتی کاهش می‌یابد و رابطهٔ بین pack و عنصر انتخاب‌شده برای کامپایلر روشن‌تر است. Pack Indexing یک قابلیت زبان است و نباید آن را با APIای از Standard Library اشتباه گرفت.

## مسئله‌ای که Pack Indexing حل می‌کند

پیش از ++C26، استخراج نوع Nام از یک type pack اغلب به یک قالب بازگشتی نیاز داشت:

```cpp
template <std::size_t I, class... Ts>
struct nth_type;

template <class T, class... Ts>
struct nth_type<0, T, Ts...> {
    using type = T;
};

template <std::size_t I, class T, class... Ts>
struct nth_type<I, T, Ts...> : nth_type<I - 1, Ts...> {};

template <std::size_t I, class... Ts>
using nth_type_t = typename nth_type<I, Ts...>::type;
```

این روش کار می‌کند، اما برای انتخاب یک عضو ساده، کد زیادی می‌خواهد. راهکارهای کتابخانه‌ای مشابه نیز معمولاً به instantiationهای میانی وابسته‌اند و در بعضی طراحی‌ها عمق بازگشت با index افزایش پیدا می‌کند.

برای packهای expression نیز معمولاً باید با بازگشت روی آرگومان‌ها، overloadها یا ساختارهایی مانند `std::tuple` کار کرد. در نتیجه، یک عملیات مفهومی ساده ــ انتخاب عضو مشخص از یک دنبالهٔ زمان‌کامپایل ــ به سازوکارهای جانبی تبدیل می‌شود.

نحو جدید این عملیات را مستقیماً بیان می‌کند:

```cpp
template <class... Ts>
using first_type_t = Ts...[0];

template <auto... Values>
inline constexpr auto first_value = Values...[0];
```

در مثال نخست، نتیجه یک type است؛ در مثال دوم، نتیجه یک expression است. هر دو انتخاب در زمان کامپایل انجام می‌شوند.

## نحو و معناشناسی

### ساختار کلی نحو

Pack Indexing دو صورت اصلی دارد:

```cpp
pack_name...[index]
```

- در **Pack Indexing Expression**، نام قبل از `...` یک `id-expression` است که یک expression pack را معرفی می‌کند.
- در **Pack Indexing Specifier**، نام قبل از `...` یک `typedef-name` است که یک type pack را معرفی می‌کند.

در هر دو صورت، `index` باید یک `converted constant expression` از نوع `std::size_t` باشد. مقدار آن باید در محدودهٔ معتبر pack قرار بگیرد.

برای نمونه:

```cpp
template <std::size_t I, class... Ts>
using type_at_t = Ts...[I];

template <std::size_t I, auto... Values>
inline constexpr auto value_at_v = Values...[I];

template <std::size_t I, class... Args>
constexpr decltype(auto) argument_at(Args&&... args) {
    return args...[I];
}
```

عبارت `Ts...[I]` یک type را انتخاب می‌کند، در حالی که `Values...[I]` و `args...[I]` یک expression را انتخاب می‌کنند.

### اندیس‌گذاری از صفر

اندیس‌گذاری از صفر آغاز می‌شود. اگر تعداد عناصر pack برابر `N` باشد، تنها اندیس‌های بازهٔ زیر معتبرند:

\[
0 \le I < N
\]

بنابراین، برای pack دارای سه عضو، اندیس‌های `0`، `1` و `2` معتبرند. اندیس `3` خارج از محدوده است.

```cpp
template <class... Ts>
using second_type_t = Ts...[1];

using A = second_type_t<int, double, char>; // double
```

انتخاب عضو از pack خالی ممکن نیست؛ حتی اندیس صفر نیز برای pack خالی نامعتبر است. در صورت نیاز به پشتیبانی از pack خالی، باید پیش از استفاده از Pack Indexing مسیر جداگانه‌ای در طراحی قالب در نظر گرفته شود.

### ثابت بودن اندیس

اندیس باید در زمان کامپایل قابل ارزیابی باشد. یک متغیر `const` تنها زمانی قابل استفاده است که واقعاً یک constant expression باشد؛ صرفاً `const` بودن یک متغیر محلی کافی نیست.

```cpp
int runtime_index();

template <class... Args>
void inspect(Args... args) {
    constexpr std::size_t i = 1;
    auto selected = args...[i];

    int j = 1;
    // auto invalid = args...[j];              // Error: not a constant expression
    // auto also_invalid = args...[runtime_index()]; // Error
}
```

مقدار اندیس در زمان اجرا محاسبه نمی‌شود و Pack Indexing جایگزین indexگذاری runtime روی container یا tuple نیست.

### تفاوت دو نوع نتیجه

در Pack Indexing Expression، نتیجه همان `id-expression` مربوط به عنصر انتخاب‌شده است. در Pack Indexing Specifier، نتیجه type عنصر انتخاب‌شده است.

```cpp
template <class... Ts>
struct type_list {};

template <class... Ts>
using first_t = Ts...[0];

template <auto... Vs>
inline constexpr auto first_v = Vs...[0];
```

این دو فرم از نظر جایگاه نحوی قابل جایگزینی با یکدیگر نیستند. برای انتخاب type باید از نام type pack و برای انتخاب expression باید از نام expression pack استفاده شود.

## انواع packهای قابل پشتیبانی

### Type Parameter Pack

رایج‌ترین کاربرد Pack Indexing، انتخاب یک type از `type template parameter pack` است:

```cpp
template <class... Ts>
struct type_sequence {
    using first = Ts...[0];
    using last = Ts...[sizeof...(Ts) - 1];
};
```

این مثال برای استفاده از `last` مستلزم آن است که pack خالی نباشد. در یک template عمومی، این شرط باید با طراحی مناسب تضمین شود؛ صرف نوشتن `sizeof...(Ts) - 1` pack خالی را معتبر نمی‌کند.

### Non-type Template Parameter Pack

در ++C17 و نسخه‌های جدیدتر، non-type template parameterها می‌توانند مقادیر متنوعی را نمایش دهند. Pack Indexing امکان انتخاب مستقیم یکی از این مقادیر را می‌دهد:

```cpp
template <auto... Values>
struct value_sequence {
    static constexpr auto first = Values...[0];
};

using V = value_sequence<10, 20, 30>;
static_assert(V::first == 10);
```

نوع نتیجه، نوع همان مقدار انتخاب‌شده است؛ Pack Indexing به‌خودی‌خود تبدیل نوع انجام نمی‌دهد.

### Function Parameter Pack

در یک تابع variadic، نام پارامترهای تابعی pack را می‌توان مستقیماً index کرد:

```cpp
template <std::size_t I, class... Args>
constexpr decltype(auto) select_argument(Args&&... args) {
    return args...[I];
}

static_assert(select_argument<1>(10, 20, 30) == 20);
```

در این نمونه، `args` یک function parameter pack است. انتخاب عضو با `I` در زمان کامپایل انجام می‌شود، اما مقدار انتخاب‌شده همچنان یک expression عادی است و می‌تواند در محاسبه، بازگشت تابع یا فراخوانی تابع دیگری استفاده شود.

نکتهٔ مهم این است که نام یک پارامتر تابع، حتی اگر نوع پارامتر از جنس rvalue reference باشد، در بدنهٔ تابع یک lvalue expression است. بنابراین مثال بالا به‌تنهایی value category آرگومان اصلی را حفظ نمی‌کند. برای perfect forwarding باید از `std::forward` با نوع متناظر همان عضو استفاده کرد:

```cpp
#include <utility>
#include <cstddef>

template <std::size_t I, class... Args>
constexpr decltype(auto) select_and_forward(Args&&... args) {
    return std::forward<Args...[I]>(args...[I]);
}
```

### Lambda Init-Capture Pack

در ++C20، قابلیت‌های مربوط به lambda و pack expansion امکان ساخت capture pack را فراهم کرده‌اند. عنصر یک lambda init-capture pack نیز از جمله موارد قابل انتخاب است:

```cpp
template <std::size_t I, class... Args>
auto make_selector(Args... args) {
    return [...captured = args](auto extra) {
        return captured...[I] + extra;
    };
}

int main() {
    auto add_first = make_selector<0>(10, 20, 30);
    return add_first(5); // 15
}
```

در این مثال، `captured` نام pack ایجادشده در init-capture است. انتخاب عضو با اندیس ثابت انجام می‌شود.

### Structured Binding Pack

++C26 امکان استفاده از structured binding pack را نیز فراهم می‌کند. در چنین declaratonی، نام pack حاصل را می‌توان با Pack Indexing Expression index کرد:

```cpp
struct Point {
    int x;
    int y;
    int z;
};

template <std::size_t I, class T>
constexpr auto component_at(T object) {
    auto [...components] = object;
    return components...[I];
}

static_assert(component_at<0>(Point{1, 2, 3}) == 1);
static_assert(component_at<2>(Point{1, 2, 3}) == 3);
```

این مثال علاوه بر Pack Indexing به پشتیبانی کامپایلر از structured binding pack در ++C26 نیاز دارد. این قابلیت، خود Pack Indexing نیست؛ بلکه یکی از منابعی است که می‌تواند pack قابل index کردن ایجاد کند.

### محدودیت Template Template Parameter Pack

در نسخهٔ مبتنی بر `P2662R3`، packهای شامل template template parameterها قابل index کردن نیستند. این محدودیت را نباید با indexگذاری type pack یا value pack اشتباه گرفت.

```cpp
template <template <class> class... Templates>
struct template_sequence {
    // Templates...[0] is not supported by C++26 Pack Indexing.
};
```

پیشنهاد جداگانهٔ `P3670` برای افزودن Pack Indexing به template-name packها مطرح شده و در مسیر استانداردسازی پس از ++C26 قرار دارد. نحو آن با type و expression indexing مرتبط است، اما نباید پشتیبانی آن را به ++C26 نسبت داد. برای کد قابل حمل ++C26، فرض کنید template template parameter pack مستقیماً قابل index کردن نیست.

## نوع، cv/ref و value category

### رفتار نوع انتخاب‌شده

در Pack Indexing Specifier، نوع دقیق عضو انتخاب‌شده به دست می‌آید؛ qualifierهای نوع مانند `const` و `volatile` و همچنین reference بودن type در صورت وجود در خود نوع pack حفظ می‌شوند.

```cpp
#include <type_traits>

template <class... Ts>
using type_at_t = Ts...[0];

static_assert(std::is_same_v<type_at_t<const int, double>, const int>);
static_assert(std::is_same_v<type_at_t<int&, double>, int&>);
static_assert(std::is_same_v<type_at_t<int&&, double>, int&&>);
```

بنابراین، Pack Indexing Specifier معادل `std::remove_cvref_t` یا یک تبدیل ساده‌ساز نوع نیست. اگر نوع بدون qualifier یا reference لازم باشد، باید تبدیل موردنظر را صریحاً اعمال کرد.

### رفتار decltype برای expression انتخاب‌شده

در Pack Indexing Expression، نتیجه یک id-expression است. به همین دلیل، قاعدهٔ ویژهٔ `decltype` برای unparenthesized id-expressionها اعمال می‌شود. این رفتار با قرار دادن expression داخل پرانتز تفاوت دارد:

```cpp
#include <type_traits>

void example() {
    [](auto... args) {
        using DeclaredType = decltype(args...[0]);
        using ExpressionType = decltype((args...[0]));

        static_assert(std::is_same_v<DeclaredType, double>);
        static_assert(std::is_same_v<ExpressionType, double&>);
    }(3.14);
}
```

در این مثال، نوع اعلام‌شدهٔ پارامتر انتخاب‌شده `double` است، اما expression نام‌گذاری‌شده در بدنهٔ تابع یک lvalue است؛ بنابراین `decltype((...))` به `double&` می‌رسد.

### حفظ forwarding

برای نوشتن wrapperهای عمومی، معمولاً لازم است value category آرگومان اصلی حفظ شود. الگوی مناسب، index کردن هم‌زمان type pack و function parameter pack است:

```cpp
#include <utility>
#include <cstddef>

template <std::size_t I, class... Args>
constexpr decltype(auto) forward_at(Args&&... args) {
    return std::forward<Args...[I]>(args...[I]);
}
```

عبارت `Args...[I]` نوع متناظر با آرگومان انتخاب‌شده را می‌دهد و `args...[I]` expression متناظر را انتخاب می‌کند. سپس `std::forward` با همان نوع، lvalue یا rvalue بودن آرگومان اصلی را بازسازی می‌کند.

استفاده از `std::forward<Args>(args)...` در اینجا راه‌حل نیست؛ آن عبارت همهٔ عناصر را expand می‌کند، در حالی که هدف انتخاب یک عنصر است.

## ترکیب با قابلیت‌های دیگر زبان

### ترکیب با sizeof...

عملگر `sizeof...` تعداد عناصر pack را در زمان کامپایل به دست می‌دهد. ترکیب آن با Pack Indexing، انتخاب عضو نخست یا آخر را ساده می‌کند:

```cpp
template <class... Ts>
using first_type_t = Ts...[0];

template <class... Ts>
using last_type_t = Ts...[sizeof...(Ts) - 1];
```

این aliasها تنها برای pack غیرخالی معتبرند. برای ساخت abstraction عمومی، بهتر است شرط غیرخالی بودن در نقطهٔ استفاده یا در API سطح بالاتر تضمین شود.

### ترکیب با decltype

با `decltype` می‌توان نوع expression انتخاب‌شده را استخراج کرد. این روش برای ساخت traitهای مبتنی بر آرگومان‌های تابعی یا محاسبهٔ نوع بازگشتی مفید است:

```cpp
#include <type_traits>

template <class... Args>
using first_argument_type_t = decltype(std::declval<Args...>()); // Not an indexed pack expression
```

در کد واقعی، برای انتخاب type از type pack باید از Pack Indexing Specifier استفاده کرد؛ برای انتخاب expression از function parameter pack یا یک expression pack نام‌گذاری‌شده استفاده می‌شود. نمونهٔ زیر نوع expression انتخاب‌شده را در بدنهٔ تابع بررسی می‌کند:

```cpp
#include <type_traits>

template <std::size_t I, class... Args>
constexpr auto is_selected_integral(Args&&... args) {
    return std::is_integral_v<
        std::remove_cvref_t<decltype(args...[I])>
    >;
}
```

توجه کنید که `decltype(args...[I])` به دلیل قاعدهٔ ویژهٔ id-expression، نوع اعلام‌شدهٔ پارامتر را می‌دهد؛ `remove_cvref_t` در اینجا برای نرمال‌سازی نوع استفاده شده است.

### ترکیب با Constraints و Concepts

در ++C20، `requires` و `concept` می‌توانند محدودیت‌های مربوط به index و نوع عضو انتخاب‌شده را بیان کنند. برای نمونه، می‌توان یک تابع را تنها زمانی قابل فراخوانی کرد که index در محدوده باشد:

```cpp
#include <concepts>
#include <cstddef>

template <std::size_t I, class... Ts>
concept valid_pack_index = (I < sizeof...(Ts));

template <std::size_t I, class... Ts>
    requires valid_pack_index<I, Ts...>
using selected_type_t = Ts...[I];
```

در طراحی API، constraint باید پیش از هر استفاده‌ای که به index معتبر نیاز دارد، شرایط لازم را برقرار کند. با این حال، نحوهٔ تشخیص خطا در declarationهای پیچیده و وابسته می‌تواند به محل تشکیل specialization و قواعد substitution وابسته باشد؛ برای رابط‌های عمومی، بهتر است حالت pack خالی و index نامعتبر را با overload یا specializationهای جداگانه مدیریت کنید، نه اینکه انتظار داشته باشید هر استفادهٔ نامعتبر به‌صورت SFINAE حذف شود.

برای محدود کردن نوع انتخاب‌شده نیز می‌توان constraint را مستقیماً بر type indexشده نوشت:

```cpp
#include <concepts>

template <std::size_t I, class... Ts>
    requires (I < sizeof...(Ts))
          && std::integral<Ts...[I]>
constexpr auto read_integral(Ts...[I] value) {
    return value;
}
```

در این مثال، پارامتر تابع از نوع عضو Iام pack است. نوع مورد استفاده در constraint و پارامتر تابع باید از pack و index معتبر به دست آید.

### استفاده در Base Class و Nested Name Specifier

Pack Indexing Specifier صرفاً به alias type محدود نیست. مطابق قواعد زبان، این فرم می‌تواند در جایگاه‌هایی مانند simple-type-specifier، base-class-specifier، nested-name-specifier و نوع explicit destructor call به کار رود.

```cpp
template <class... Bases>
struct composed : Bases...[0] {
    using selected_base = Bases...[0];
};
```

این نمونه فقط زمانی معتبر است که pack دست‌کم یک عضو داشته باشد و نوع انتخاب‌شده برای استفاده به‌عنوان base class مناسب باشد. همچنین، قواعد معمول inheritance همچنان برقرارند؛ Pack Indexing محدودیت‌های مربوط به `final` بودن، دسترسی یا کامل بودن base class را حذف نمی‌کند.

## کاربردهای عملی

### انتخاب آرگومان در تابع‌های Variadic

یکی از کاربردهای مستقیم، پیاده‌سازی تابعی است که از بین آرگومان‌های ورودی، یک آرگومان مشخص را انتخاب می‌کند:

```cpp
#include <cstddef>
#include <utility>

template <std::size_t I, class... Args>
constexpr decltype(auto) nth_argument(Args&&... args) {
    return std::forward<Args...[I]>(args...[I]);
}

int main() {
    int value = 42;
    int& reference = nth_argument<0>(value);
    reference = 100;
    return value; // 100
}
```

این تابع به‌جای تبدیل آرگومان‌ها به tuple و فراخوانی `std::get`، مستقیماً از pack اصلی استفاده می‌کند. توجه کنید که index باید در محدوده باشد و تابع برای pack خالی قابل استفاده نیست.

### ساخت Trait برای نوع Nام

برای نوشتن traitهای ساده، Pack Indexing می‌تواند جایگزین بازگشت قالبی شود:

```cpp
#include <type_traits>

template <std::size_t I, class... Ts>
struct nth_type {
    using type = Ts...[I];
};

template <std::size_t I, class... Ts>
using nth_type_t = typename nth_type<I, Ts...>::type;

static_assert(std::is_same_v<nth_type_t<2, char, int, double>, double>);
```

این پیاده‌سازی به specializationهای بازگشتی نیاز ندارد. البته `std::tuple_element_t<I, std::tuple<Ts...>>` همچنان برای کدی که با tuple کار می‌کند API استاندارد و شناخته‌شده‌ای است؛ انتخاب بین این دو به این بستگی دارد که منبع داده واقعاً یک type pack است یا یک tuple type.

### ساخت Tuple از عناصر انتخاب‌شده

Pack Indexing به‌تنهایی tuple را index نمی‌کند؛ اما می‌تواند در کنار یک pack از indexها برای انتخاب چند عنصر و ساخت tuple جدید استفاده شود. برای نمونه، در تابعی که آرگومان‌های variadic را دریافت می‌کند:

```cpp
#include <tuple>
#include <utility>
#include <cstddef>

template <std::size_t... Indices, class... Args>
constexpr auto select_as_tuple(Args&&... args) {
    return std::tuple<decltype(std::forward<Args...[Indices]>(
        args...[Indices]))...>(
        std::forward<Args...[Indices]>(args...[Indices])...
    );
}

int main() {
    auto result = select_as_tuple<2, 0>(10, 20, 30);
    static_assert(std::is_same_v<
        decltype(result),
        std::tuple<int&&, int&&>
    >);
}
```

در این مثال، pack اندیس‌ها با `...` گسترش می‌یابد و در هر گسترش، عضو متناظر از pack آرگومان‌ها انتخاب می‌شود. این الگو برای انتخاب و reorder کردن چند آرگومان در زمان کامپایل مفید است. در کد production، باید به طول عمر referenceهای داخل tuple توجه کرد؛ tuple ساخته‌شده در این مثال می‌تواند reference نگه دارد.

### استفاده در Type Traits

می‌توان type انتخاب‌شده را به traitهای استاندارد داد تا ویژگی‌های آن بررسی شود:

```cpp
#include <type_traits>
#include <concepts>

template <std::size_t I, class... Ts>
inline constexpr bool selected_is_integral_v =
    std::is_integral_v<std::remove_cvref_t<Ts...[I]>>;

static_assert(selected_is_integral_v<0, const int, double>);
static_assert(!selected_is_integral_v<1, const int, double>);
```

این روش به‌ویژه در کتابخانه‌های generic مفید است؛ جایی که تصمیم‌گیری بر اساس type یک موقعیت خاص لازم است، بدون آنکه یک trait بازگشتی مستقل تعریف شود.

## محدودیت‌ها و خطاهای رایج

### Index خارج از محدوده

مقدار index باید کوچک‌تر از تعداد اعضای pack باشد. استفاده از اندیس نامعتبر، برنامه را ill-formed می‌کند:

```cpp
template <class... Ts>
using third_type_t = Ts...[2];

using Good = third_type_t<int, double, char>;
// using Bad = third_type_t<int, double>; // Error: index is out of range
```

برای جلوگیری از این خطا، تعداد اعضا را با `sizeof...(Ts)` بررسی کنید و مسیر pack خالی را جداگانه مدیریت کنید.

### Pack خالی

عبارت `Ts...[0]` برای pack خالی معتبر نیست. به همین ترتیب، محاسبهٔ `sizeof...(Ts) - 1` برای تعیین عضو آخر، وقتی تعداد عناصر صفر است، اندیس معتبری تولید نمی‌کند.

در طراحی aliasها و class templateها، بهتر است حالت خالی با specialization جداگانه پوشش داده شود. همچنین نباید فرض کرد که قرار دادن یک expression نامعتبر در شاخه‌ای که از دید برنامه‌نویس استفاده نمی‌شود، همیشه از بررسی نحوی یا قواعد instantiation عبور می‌کند.

### اشتباه گرفتن Pack Indexing با Indexing یک آرایه یا Tuple

عبارت `args...[I]` یک عنصر از pack پارامترهای تابع را انتخاب می‌کند؛ این عبارت به معنی دسترسی به عضو Iام یک آرایه، `std::array` یا `std::tuple` نیست.

```cpp
template <std::size_t I, class... Args>
decltype(auto) from_pack(Args&&... args) {
    return args...[I];
}
```

برای دسترسی به tuple object، همچنان باید از `std::get<I>(tuple)` یا ابزار مناسب دیگری استفاده شود. Pack Indexing یک ویژگی زبان برای parameter pack است، نه یک operator عمومی روی objectها.

### Index کردن Expression دلخواه

الگوی سمت چپ Pack Indexing Expression باید `id-expression` نام‌گذاری‌کنندهٔ pack باشد. نمی‌توان یک expression محاسباتی دلخواه را داخل پرانتز گذاشت و سپس آن را به‌عنوان pack index کرد:

```cpp
template <std::size_t I, auto... Values>
inline constexpr auto selected = Values...[I] * 3;

// Invalid form:
// inline constexpr auto invalid = (Values * 3)...[I];
```

راه درست این است که ابتدا عضو pack انتخاب شود و سپس عملیات موردنظر روی آن انجام گیرد. این محدودیت باعث می‌شود کامپایلر بداند کدام pack نام‌گذاری شده و دقیقاً کدام عنصر آن باید انتخاب شود.

### انتظار نادرست از Runtime Index

Pack Indexing برای index متغیر در زمان اجرا طراحی نشده است. اگر index فقط در runtime مشخص می‌شود، باید از ساختار دادهٔ runtime مانند آرایه، `std::array` یا `std::tuple` همراه با dispatch مناسب استفاده شود. Pack Indexing در مرحلهٔ کامپایل انتخاب را انجام می‌دهد.

### اشتباه در حفظ Reference و Value Category

نام پارامتر تابع در بدنهٔ تابع یک lvalue است. در نتیجه، بازگرداندن مستقیم `args...[I]` لزوماً value category آرگومان اولیه را حفظ نمی‌کند. برای wrapperهای عمومی از `std::forward<Args...[I]>(args...[I])` استفاده کنید و در صورت نیاز نوع بازگشتی را با `decltype(auto)` نگه دارید.

### ابهام در زمان تشخیص خطا

اگر index یا طول pack وابسته به template parameter باشد، معتبر بودن انتخاب ممکن است هنگام instantiation مشخص شود. بنابراین ممکن است declaration عمومی در ابتدا قابل parse باشد، اما specialization خاصی که index نامعتبر دارد ill-formed شود. تشخیص خطا به context و قواعد substitution وابسته است؛ نباید هر خطای index را به‌طور خودکار SFINAE فرض کرد.

## مقایسه با راهکارهای پیشین

### مقایسه با Recursive Template

روش بازگشتی پیش از ++C26 برای استخراج type یا value به specializationهای متوالی نیاز داشت. Pack Indexing همان قصد را مستقیم بیان می‌کند و کد کتابخانه‌ای کمتری می‌خواهد.

برای کد جدیدی که به ++C26 وابسته است، Pack Indexing معمولاً خواناتر است. با این حال، اگر کتابخانه باید با استانداردهای قدیمی‌تر کامپایل شود، راهکار بازگشتی یا abstraction سازگار با نسخه‌های قبلی همچنان لازم خواهد بود.

### مقایسه با std::tuple_element و std::get

`std::tuple_element_t<I, Tuple>` نوع عضو Iام یک tuple type را استخراج می‌کند و `std::get<I>(tuple)` به عضو Iام یک tuple object دسترسی می‌دهد. هر دو بخشی از Standard Library هستند.

در مقابل، `Ts...[I]` مستقیماً از type pack استفاده می‌کند و `args...[I]` از function parameter pack یا expression pack. این دو ابزار مکمل یکدیگرند، نه جایگزین کامل هم.

- اگر داده‌ها در قالب `class... Ts` در اختیارند، Pack Indexing معمولاً انتخاب مستقیم‌تری است.
- اگر یک `std::tuple` object دارید، `std::get` ابزار طبیعی دسترسی به object است.
- اگر فقط typeهای یک tuple type لازم‌اند، `std::tuple_element_t` همچنان API استاندارد مناسبی است.
- اگر باید چند عنصر از tuple را در runtime انتخاب کنید، Pack Indexing به‌تنهایی پاسخ‌گو نیست.

### مقایسه از نظر هزینهٔ کامپایل

پیشنهاد `P2662R3` یکی از انگیزه‌های اصلی خود را کاهش پیچیدگی و هزینهٔ template metaprogramming می‌داند. راهکارهای بازگشتی می‌توانند برای indexهای بزرگ instantiationهای متعددی بسازند؛ در حالی که Pack Indexing عملیات مستقیمی در زبان است و پیاده‌سازی آن به سازوکار کتابخانه‌ای بازگشتی وابسته نیست.

با این حال، نباید از این موضوع نتیجه گرفت که هر برنامه‌ای با Pack Indexing الزاماً سریع‌تر کامپایل می‌شود. هزینهٔ نهایی به ساختار کل برنامه، کامپایلر، تعداد specializationها و نوع استفاده بستگی دارد. مزیت قطعی‌تر این قابلیت، بیان مستقیم‌تر قصد برنامه‌نویس و حذف بخش زیادی از کد کمکی است.

## ملاحظات طراحی و قابلیت حمل

### وابستگی به استاندارد

Pack Indexing از ویژگی‌های ++C26 است. کدی که از `Ts...[I]` یا `args...[I]` استفاده می‌کند، برای کامپایلر و حالت زبانی سازگار با ++C26 نوشته شده است. فعال بودن صرف یک نسخهٔ قدیمی‌تر زبان کافی نیست.

### وضعیت پیاده‌سازی کامپایلر

پشتیبانی عملی ممکن است بین نسخه‌های کامپایلرها متفاوت باشد؛ به‌خصوص در دوره‌ای که قابلیت‌های ++C26 به‌تدریج پیاده‌سازی می‌شوند. برای کتابخانه‌های قابل حمل، نسخهٔ دقیق GCC، Clang و MSVC مورد پشتیبانی پروژه را در CI آزمایش کنید و به صرف پذیرش گزینهٔ `-std=c++2c` یا `/std:c++latest` اکتفا نکنید.

### طراحی API برای Pack خالی

اگر یک API از Pack Indexing استفاده می‌کند، باید قرارداد آن دربارهٔ pack خالی روشن باشد. سه راه معمول عبارت‌اند از:

- محدود کردن API با constraint تا فقط pack غیرخالی پذیرفته شود.
- تعریف specialization جداگانه برای pack خالی.
- طراحی overloadهایی که در حالت خالی اصلاً به عضو pack دسترسی نداشته باشند.

انتخاب روش به معنای API و رفتار مورد انتظار در حالت خالی بستگی دارد. مهم آن است که عبارت indexشده تنها در contextی تشکیل شود که index معتبر است.

### انتخاب بین Pack و Tuple

اگر هدف صرفاً حمل یک مجموعهٔ runtime از مقادیر است، استفاده از `std::tuple` یا container مناسب می‌تواند طراحی روشن‌تری باشد. اگر مسئله در سطح type system و template parameterها قرار دارد، Pack Indexing از تبدیل غیرضروری pack به tuple جلوگیری می‌کند.

## جمع‌بندی

Pack Indexing در ++C26 راهی زبانی و مستقیم برای انتخاب یک عضو از parameter pack است. دو فرم اصلی آن، Pack Indexing Expression برای انتخاب expression و Pack Indexing Specifier برای انتخاب type هستند. اندیس باید constant expression از نوع `std::size_t` و در محدودهٔ `[0, sizeof...(P))` باشد.

این قابلیت در type packها، non-type template parameter packها، function parameter packها، lambda init-capture packها و structured binding packها کاربرد دارد. در عین حال، در نسخهٔ ++C26 نباید آن را برای index کردن template template parameter packها به کار برد.

برای توسعه‌دهندگان کتابخانه‌های generic، مهم‌ترین نکته‌ها عبارت‌اند از حفظ دقیق type و qualifierها، توجه به تفاوت `decltype` با و بدون پرانتز، استفاده از `std::forward` برای حفظ value category، مدیریت صریح pack خالی و پرهیز از اشتباه گرفتن pack indexing با دسترسی به tuple یا container. این ویژگی جایگزین همهٔ ابزارهای tuple یا metaprogramming نیست؛ بلکه ابزار مناسب‌تری برای مسئلهٔ مشخص انتخاب عنصر از pack در زمان کامپایل فراهم می‌کند.

## منابع و پیشنهادهای استانداردسازی

- پیشنهاد اصلی: [P2662R3 — Pack Indexing](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2662r3.pdf)
- پیشینهٔ طراحی و انگیزه‌ها: [P1858R2](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2021/p1858r2.html)
- مرجع زبانی و نمونه‌ها: [cppreference — Pack indexing](https://en.cppreference.com/w/cpp/language/pack_indexing)
- پیشنهاد توسعه برای template-name packها: [P3670R1 — Pack Indexing for Template Names](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3670r1.pdf)


---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>