<div align="center">

[🇺🇸 English](../../en/cpp23/std_invoke_r.md) | [🇮🇷 فارسی](./std_invoke_r.md)

</div>

---

# **معرفی&#x20;**`std::invoke_r`**&#x20;در ++C23**

قابلیت `std::invoke_r` یکی از امکانات اضافه‌شده به Standard Library در استاندارد ++C23 است که امکان فراخوانی یک Callable و تبدیل نتیجه آن به یک نوع بازگشتی مشخص را فراهم می‌کند.

این تابع در واقع توسعه‌ای بر مبنای `std::invoke` است و علاوه بر قابلیت‌های آن، به برنامه‌نویس اجازه می‌دهد نوع خروجی فراخوانی را نیز به‌صورت صریح تعیین کند.

برای درک بهتر این قابلیت، ابتدا باید با مفهوم Callable و نقش `std::invoke` آشنا باشیم؛ زیرا `std::invoke_r` بر پایه همان مکانیزم فراخوانی طراحی شده است.

## **معرفی و امضای تابع**

تابع `std::invoke_r` در Header استاندارد `<functional>` تعریف شده و از استاندارد ++C23 در دسترس است.

امضای استاندارد این تابع به شکل زیر است:

```
template<class R, class F, class... Args>
constexpr R invoke_r(F&& f, Args&&... args)
    noexcept(std::is_nothrow_invocable_r_v<R, F, Args...>);
```

پارامترهای Template و آرگومان‌های تابع عبارت‌اند از:

| پارامتر   | توضیح                                           |
| --------- | ----------------------------------------------- |
| `R`       | نوع بازگشتی مورد انتظار                         |
| `F`       | نوع Callable موردنظر                            |
| `Args...` | انواع آرگومان‌هایی که به Callable ارسال می‌شوند |
| `f`       | شیء Callable که باید فراخوانی شود               |
| `args...` | آرگومان‌های موردنیاز برای فراخوانی Callable     |

نکته مهم این است که `R` به‌عنوان اولین پارامتر Template به‌صورت صریح مشخص می‌شود؛ درحالی‌که نوع `F` و `Args...` توسط Compiler استنتاج می‌شوند.

برای مثال:

```
#include <functional>
#include <iostream>

int calculate(int a, int b) {
    return a + b;
}

int main() {
    double result = std::invoke_r<double>(calculate, 10, 20);

    std::cout << result << '\n';
}
```

در این مثال، تابع `calculate` دو عدد صحیح دریافت می‌کند و نتیجه‌ای از نوع `int` برمی‌گرداند؛ اما با استفاده از `std::invoke_r<double>` نتیجه فراخوانی به‌صورت ضمنی به `double` تبدیل می‌شود.

بنابراین خروجی برنامه برابر با `30` خواهد بود، اما نوع متغیر `result` برابر با `double` است.

## **تفاوت اصلی std::invoke و std::invoke_r**

برای درک بهتر دلیل وجود `std::invoke_r`، ابتدا باید تفاوت این دو تابع را بررسی کنیم.

تابع `std::invoke` که از ++C17 معرفی شده است، یک Callable را با آرگومان‌های مشخص فراخوانی می‌کند و نتیجه را با همان نوع بازگشتی واقعی Callable در اختیار برنامه قرار می‌دهد.

در مقابل، تابع `std::invoke_r` علاوه بر انجام فراخوانی، امکان تعیین نوع بازگشتی مورد انتظار را نیز فراهم می‌کند.

برای مثال:

```
#include <functional>
#include <iostream>

int calculate(int a, int b) {
    return a + b;
}

int main() {
    auto result1 = std::invoke(calculate, 10, 20);

    auto result2 = std::invoke_r<double>(calculate, 10, 20);

    static_assert(std::is_same_v<decltype(result1), int>);
    static_assert(std::is_same_v<decltype(result2), double>);
}
```

در این مثال:

- تابع `std::invoke` نتیجه را با نوع واقعی `int` برمی‌گرداند.
- تابع `std::invoke_r<double>` نتیجه را به‌صورت ضمنی به `double` تبدیل می‌کند.

البته هر دو تابع دقیقاً همان Callable را با همان آرگومان‌ها اجرا می‌کنند و تفاوتی در منطق اجرای تابع اصلی وجود ندارد.

**نکته مهم:** تعیین نوع بازگشتی در `std::invoke_r` به معنای استفاده از `static_cast` برای انجام هر نوع تبدیلی نیست. تبدیل باید مطابق قواعد Implicit Conversion در ++C معتبر باشد.

برای مثال:

```
#include <functional>

int getValue() {
    return 42;
}

int main() {
    auto a = std::invoke_r<double>(getValue);

    // This conversion is not allowed.
    // auto b = std::invoke_r<void*>(getValue);
}
```

تبدیل `int` به `double` معتبر است؛ اما تبدیل ضمنی `int` به `void*` معتبر نیست.

بنابراین `std::invoke_r` انعطاف‌پذیری بیشتری در تعیین نوع نتیجه ایجاد می‌کند، بدون اینکه قواعد تبدیل نوع در زبان ++C را نادیده بگیرد.

## **آشنایی با مفهوم Callable**

یکی از مفاهیم بنیادی در درک `std::invoke_r`، شناخت Callable است.

در ++C، هر موجودیتی که بتوان آن را مطابق قواعد استاندارد `INVOKE` فراخوانی کرد، می‌تواند در این دسته قرار بگیرد.

برخلاف تصور رایج، Callable صرفاً به Function محدود نمی‌شود.

مهم‌ترین نمونه‌های Callable عبارت‌اند از:

- Function Pointer
- Function Object یا Functor
- Lambda Expression
- Member Function Pointer
- Pointer to Data Member
- اشیای `std::reference_wrapper`

برای مثال:

```
#include <functional>
#include <iostream>

struct Calculator {
    int value = 100;

    int add(int x) const {
        return value + x;
    }
};

int regularFunction(int x) {
    return x * 2;
}

int main() {
    Calculator calculator;

    // Function Pointer
    auto a = std::invoke_r<double>(regularFunction, 10);

    // Lambda Expression
    auto lambda = [](int x) {
        return x * 3;
    };

    auto b = std::invoke_r<long>(lambda, 10);

    // Member Function Pointer
    auto memberFunction = &Calculator::add;

    auto c = std::invoke_r<double>(
        memberFunction,
        calculator,
        50
    );

    // Pointer to Data Member
    auto memberData = &Calculator::value;

    auto d = std::invoke_r<double>(
        memberData,
        calculator
    );

    std::cout << a << '\n';
    std::cout << b << '\n';
    std::cout << c << '\n';
    std::cout << d << '\n';
}
```

در این مثال، یک نکته بسیار مهم وجود دارد: حتی Pointer به یک Data Member نیز می‌تواند به‌عنوان Callable مورد استفاده قرار بگیرد.

البته در این حالت فراخوانی به معنای اجرای یک Function نیست؛ بلکه مقدار عضو موردنظر از شیء استخراج می‌شود و سپس نتیجه مطابق قواعد `INVOKE<R>` به نوع `R` تبدیل خواهد شد.

این قابلیت یکی از مزایای مهم `std::invoke` و `std::invoke_r` است؛ زیرا برنامه‌نویس برای انواع مختلف Callable به مکانیزم‌های فراخوانی متفاوتی نیاز ندارد.

## **بررسی نحوه عملکرد INVOKE**

در پشت پرده `std::invoke_r` از مکانیزم استانداردی به نام `INVOKE<R>` استفاده می‌کند.

این مکانیزم تعیین می‌کند که بسته به نوع Callable، فراخوانی چگونه انجام شود.

برای مثال:

- اگر Callable یک Function یا Lambda باشد، مانند یک تابع معمولی فراخوانی می‌شود.
- اگر Callable یک Member Function Pointer باشد، تابع عضو روی شیء مناسب فراخوانی می‌شود.
- اگر Callable یک Data Member Pointer باشد، عضو موردنظر از شیء استخراج می‌شود.

پس از انجام عملیات فراخوانی، نتیجه مطابق نوع بازگشتی `R` مدیریت می‌شود.

دو حالت اصلی وجود دارد:

**حالت اول: نوع بازگشتی غیر از void باشد.**

در این حالت نتیجه Callable باید به‌صورت ضمنی به `R` تبدیل شود.

```
#include <functional>
#include <iostream>

int calculate() {
    return 100;
}

int main() {
    double result = std::invoke_r<double>(calculate);

    std::cout << result << '\n';
}
```

**حالت دوم: نوع بازگشتی void باشد.**

در این حالت نتیجه Callable دور ریخته می‌شود و فقط عملیات فراخوانی انجام می‌گیرد.

```
#include <functional>
#include <iostream>

int calculate() {
    std::cout << "Function executed\n";
    return 100;
}

int main() {
    std::invoke_r<void>(calculate);
}
```

در این مثال، تابع `calculate` اجرا می‌شود و پیام موردنظر را چاپ می‌کند؛ اما مقدار بازگشتی آن مورد استفاده قرار نمی‌گیرد.

این ویژگی زمانی کاربرد دارد که بخواهیم Callableهایی با انواع خروجی متفاوت را در یک Interface مشترک فراخوانی کنیم، بدون اینکه به مقدار بازگشتی آن‌ها وابسته باشیم.

## **بررسی Forwarding و Reference Semantics**

یکی از ویژگی‌های مهم `std::invoke_r` استفاده از Forwarding Reference برای دریافت Callable و آرگومان‌های آن است.

در امضای تابع از عبارت‌های زیر استفاده شده است:

```
F&& f
Args&&... args
```

همچنین در پیاده‌سازی استاندارد، آرگومان‌ها با استفاده از `std::forward` به Callable منتقل می‌شوند.

این موضوع باعث می‌شود که Value Category آرگومان‌ها حفظ شود.

به بیان ساده، اگر یک آرگومان به شکل Lvalue ارسال شده باشد، همچنان به شکل Lvalue منتقل می‌شود و اگر به شکل Rvalue ارسال شده باشد، ویژگی Rvalue آن حفظ خواهد شد.

برای مثال:

```
#include <functional>
#include <iostream>
#include <string>

void process(std::string& value) {
    std::cout << "Lvalue\n";
}

void process(std::string&& value) {
    std::cout << "Rvalue\n";
}

int main() {
    std::string text = "Hello";

    std::invoke_r<void>(process, text);

    std::invoke_r<void>(process, std::string{"World"});
}
```

خروجی:

```
Lvalue
Rvalue
```

بنابراین `std::invoke_r` برخلاف برخی Wrapperهای ساده، Value Category آرگومان‌ها را از بین نمی‌برد.

همین موضوع درباره خود Callable نیز صدق می‌کند؛ زیرا پارامتر `F&&` همراه با `std::forward<F>` استفاده می‌شود.

این ویژگی برای Callableهایی که دارای Overloadهای مختلف بر اساس `&` و `&&` هستند اهمیت زیادی دارد.

## **بررسی تبدیل نوع بازگشتی و محدودیت‌های آن**

یکی از مهم‌ترین نکات در استفاده از `std::invoke_r`، تفاوت Implicit Conversion با Explicit Conversion است.

تابع `std::invoke_r` نتیجه را به‌صورت ضمنی به نوع `R` تبدیل می‌کند.

در نتیجه، حتی اگر تبدیل موردنظر با `static_cast` امکان‌پذیر باشد، لزوماً استفاده از `std::invoke_r` با آن نوع بازگشتی معتبر نخواهد بود.

برای مثال:

```
#include <functional>

struct Number {
    explicit operator int() const {
        return 42;
    }
};

Number createNumber() {
    return {};
}

int main() {
    auto a = static_cast<int>(createNumber());

    // Invalid: explicit conversion is not an implicit conversion.
    // auto b = std::invoke_r<int>(createNumber);
}
```

در این مثال، تبدیل `Number` به `int` فقط به‌صورت Explicit تعریف شده است.

بنابراین `static_cast<int>` معتبر است، اما `std::invoke_r<int>` نمی‌تواند از این تبدیل Explicit استفاده کند.

این محدودیت کاملاً عمدی است و با قواعد استاندارد `INVOKE<R>` مطابقت دارد.

**نکته طراحی:** اگر طراحی یک Callable به تبدیل Explicit نیاز دارد، بهتر است این تبدیل را داخل خود Callable انجام دهید و سپس نتیجه مناسب را برگردانید.

## **بررسی نوع void و حذف نتیجه بازگشتی**

استفاده از `std::invoke_r<void>` صرفاً یک تبدیل نوع معمولی نیست؛ بلکه به معنای اجرای Callable و کنار گذاشتن نتیجه آن است.

این موضوع در طراحی سیستم‌هایی که با مجموعه‌ای از Callbackها سروکار دارند، کاربرد مهمی دارد.

فرض کنید چند Callable مختلف داریم که خروجی‌های متفاوتی تولید می‌کنند:

```
#include <functional>
#include <iostream>

int calculate(int x) {
    return x * 2;
}

double getTemperature() {
    return 25.5;
}

void printMessage() {
    std::cout << "Hello\n";
}

int main() {
    std::invoke_r<void>(calculate, 10);

    std::invoke_r<void>(getTemperature);

    std::invoke_r<void>(printMessage);
}
```

در این مثال، هر سه Callable بدون توجه به نوع خروجی واقعی آن‌ها با یک Interface یکسان فراخوانی می‌شوند.

این ویژگی می‌تواند در طراحی Callback System، Event Dispatcher و سیستم‌های اجرای عملیات عمومی مفید باشد.

البته توجه داشته باشید که `void` در اینجا فقط نتیجه فراخوانی را حذف می‌کند و هیچ تأثیری بر آرگومان‌های تابع یا عملیات داخلی آن ندارد.

## **بررسی ایمنی بازگرداندن Reference**

یکی از نکات ظریف و مهم در `std::invoke_r`، مدیریت Referenceها و جلوگیری از برخی موارد Dangling Reference است.

فرض کنید یک Callable مقداری موقت تولید کند و ما بخواهیم نتیجه را به‌صورت Reference دریافت کنیم.

```
#include <functional>
#include <string>

std::string createText() {
    return "Hello";
}

int main() {
    // Invalid: the result would be a dangling reference.
    // std::invoke_r<const std::string&>(createText);
}
```

در این مثال، تابع `createText` یک شیء موقت از نوع `std::string` برمی‌گرداند.

اگر نتیجه آن به `const std::string&` تبدیل شود، Reference موردنظر به یک Temporary متصل خواهد شد.

استاندارد ++C23 برای جلوگیری از چنین وضعیتی، در قواعد `INVOKE<R>` محدودیت مشخصی در نظر گرفته است.

اگر تبدیل نتیجه فراخوانی به نوع بازگشتی `R` باعث شود Reference از یک Temporary ساخته شود، این عملیات Ill-formed خواهد بود.

این بررسی با Trait استاندارد زیر ارتباط دارد:

```
std::reference_converts_from_temporary_v
```

این Trait در ++C23 معرفی شده و مشخص می‌کند آیا تبدیل موردنظر باعث ایجاد Reference از یک Temporary می‌شود یا خیر.

نکته مهم این است که این محدودیت صرفاً یک توصیه برنامه‌نویسی نیست؛ بلکه بخشی از قواعد استاندارد برای معتبر بودن عملیات `INVOKE<R>` است.

بااین‌حال، این قابلیت جایگزین کامل Lifetime Analysis نیست. برای مثال، اگر Callable خودش یک Reference نامعتبر به حافظه‌ای با Lifetime پایان‌یافته برگرداند، `std::invoke_r` نمی‌تواند به‌طور عمومی چنین خطایی را تشخیص دهد.

## **بررسی noexcept و مدیریت Exception**

تابع `std::invoke_r` از Conditional `noexcept` پشتیبانی می‌کند.

عبارت مربوط به آن در امضای تابع به شکل زیر است:

```
noexcept(std::is_nothrow_invocable_r_v<R, F, Args...>)
```

این عبارت به Trait استاندارد `std::is_nothrow_invocable_r` وابسته است.

اگر فراخوانی Callable و تبدیل نتیجه آن به `R` بدون پرتاب Exception امکان‌پذیر باشد، تابع `std::invoke_r` نیز `noexcept` خواهد بود.

در غیر این صورت، `noexcept` نخواهد بود.

برای درک بهتر:

```
#include <functional>
#include <type_traits>

int safeFunction(int x) noexcept {
    return x * 2;
}

int unsafeFunction(int x) {
    return x * 2;
}

int main() {
    constexpr bool a =
        noexcept(std::invoke_r<double>(safeFunction, 10));

    constexpr bool b =
        noexcept(std::invoke_r<double>(unsafeFunction, 10));

    static_assert(a);
    static_assert(!b);
}
```

در این مثال، تابع `safeFunction` با مشخصه `noexcept` تعریف شده است؛ بنابراین فراخوانی آن و تبدیل نتیجه به `double` نیز بدون Exception خواهد بود.

اما `unsafeFunction` چنین تضمینی ارائه نمی‌دهد.

**نکته مهم:** Conditional `noexcept` فقط به وضعیت Callable محدود نیست. تبدیل نتیجه بازگشتی نیز باید در بررسی No-throw لحاظ شود.

برای مثال، ممکن است خود Callable هیچ Exceptionای پرتاب نکند، اما تبدیل نتیجه آن به نوع موردنظر بتواند Exception ایجاد کند.

در چنین شرایطی `std::invoke_r` نیز `noexcept` نخواهد بود.

همچنین `noexcept` بودن این تابع به معنای جلوگیری از Exception نیست؛ بلکه اگر تابع یا عملیات تبدیل در یک فراخوانی غیر `noexcept` استثنا پرتاب کند، آن Exception به فراخواننده منتقل می‌شود.

## **بررسی ارتباط با Type Traits**

یکی از مزایای مهم `std::invoke_r` هماهنگی مستقیم آن با Type Traits استاندارد است.

در ++C17 تعدادی Trait برای بررسی قابلیت فراخوانی Callableها معرفی شدند که در ++C23 همچنان نقش مهمی در استفاده از `std::invoke_r` دارند.

مهم‌ترین آن‌ها عبارت‌اند از:

| Trait                           | کاربرد                                               |
| ------------------------------- | ---------------------------------------------------- |
| `std::is_invocable`             | بررسی معتبر بودن فراخوانی Callable                   |
| `std::is_invocable_v`           | نسخه Variable Template از Trait قبلی                 |
| `std::is_invocable_r`           | بررسی معتبر بودن فراخوانی با نوع بازگشتی مشخص        |
| `std::is_invocable_r_v`         | نسخه Variable Template از Trait قبلی                 |
| `std::is_nothrow_invocable`     | بررسی No-throw بودن فراخوانی                         |
| `std::is_nothrow_invocable_v`   | نسخه Variable Template از Trait قبلی                 |
| `std::is_nothrow_invocable_r`   | بررسی No-throw بودن فراخوانی همراه با نوع خروجی مشخص |
| `std::is_nothrow_invocable_r_v` | نسخه Variable Template از Trait قبلی                 |

در واقع، شرط اصلی مشارکت `std::invoke_r` در Overload Resolution این است که عبارت زیر مقدار `true` داشته باشد:

```
std::is_invocable_r_v<R, F, Args...>
```

برای مثال:

```
#include <functional>
#include <type_traits>

int calculate(int x) {
    return x * 2;
}

struct ExplicitNumber {
    explicit operator int() const {
        return 10;
    }
};

ExplicitNumber getNumber() {
    return {};
}

int main() {
    static_assert(
        std::is_invocable_r_v<double, decltype(calculate)&, int>
    );

    static_assert(
        !std::is_invocable_r_v<void*, decltype(calculate)&, int>
    );

    static_assert(
        !std::is_invocable_r_v<int, decltype(getNumber)&>
    );
}
```

در این مثال، سه وضعیت متفاوت بررسی شده‌اند:

- فراخوانی `calculate` با خروجی `double` معتبر است.
- تبدیل خروجی `calculate` به `void*` معتبر نیست.
- تبدیل خروجی `getNumber` به `int` نیز به دلیل Explicit بودن Conversion Operator معتبر نیست.

این Traitها در طراحی Generic Libraryها بسیار ارزشمند هستند؛ زیرا می‌توان پیش از اجرای واقعی یک Callable، امکان فراخوانی و تبدیل نتیجه آن را بررسی کرد.

## **بررسی کاربرد در Generic Programming**

یکی از کاربردهای مهم `std::invoke_r` در طراحی Generic Functionها و Template Libraryها است.

فرض کنید می‌خواهیم یک تابع عمومی طراحی کنیم که هر نوع Callable را دریافت کند، آرگومان‌های موردنیاز را به آن ارسال کند و نتیجه را با نوع بازگشتی مشخصی ارائه دهد.

بدون استفاده از `std::invoke_r` باید فراخوانی Callable و تبدیل نتیجه را به‌صورت جداگانه مدیریت کنیم.

اما با استفاده از این قابلیت، این عملیات در یک Interface استاندارد ترکیب می‌شوند.

```
#include <functional>
#include <iostream>
#include <string>
#include <utility>

template<typename R, typename F, typename... Args>
R execute(F&& callable, Args&&... args) {
    return std::invoke_r<R>(
        std::forward<F>(callable),
        std::forward<Args>(args)...
    );
}

int main() {
    auto a = execute<double>(
        [](int x, int y) {
            return x + y;
        },
        10,
        20
    );

    auto b = execute<std::string>(
        [] {
            return "Hello C++23";
        }
    );

    execute<void>(
        [] {
            std::cout << "Operation completed\n";
        }
    );

    std::cout << a << '\n';
    std::cout << b << '\n';
}
```

در این مثال، تابع `execute` مستقل از نوع واقعی Callable و نوع خروجی آن طراحی شده است.

این تابع می‌تواند Lambda، Function Pointer یا Functor دریافت کند و نتیجه را مطابق نوع `R` مدیریت کند.

البته باید توجه داشت که استفاده از `std::invoke_r` به‌تنهایی باعث نمی‌شود هر نوع تبدیل ممکنی مجاز شود؛ همچنان تمام محدودیت‌های Implicit Conversion و قواعد `INVOKE<R>` برقرار هستند.

### **کاربرد در طراحی Callback System**

یکی از سناریوهای عملی استفاده از `std::invoke_r`، طراحی Callback Systemهایی است که به یک قرارداد بازگشتی مشخص نیاز دارند.

فرض کنید یک سیستم وظیفه اجرای Callbackهای مختلف را بر عهده دارد، اما برای آن سیستم مهم نیست که Callback چه مقداری برمی‌گرداند.

در این شرایط می‌توان همه Callbackها را با نوع بازگشتی `void` فراخوانی کرد.

```
#include <functional>
#include <iostream>
#include <string>
#include <utility>

template<typename F, typename... Args>
void executeCallback(F&& callback, Args&&... args) {
    std::invoke_r<void>(
        std::forward<F>(callback),
        std::forward<Args>(args)...
    );
}

int main() {
    executeCallback([] {
        std::cout << "First callback\n";
    });

    executeCallback([] {
        return 100;
    });

    executeCallback([](const std::string& message) {
        std::cout << message << '\n';
        return true;
    }, std::string{"Third callback"});
}
```

در این مثال، Callbackها می‌توانند خروجی‌های متفاوتی داشته باشند، اما Interface عمومی سیستم فقط با عملیات `void` کار می‌کند.

چنین رویکردی در Event Dispatcherها، سیستم‌های پردازش Task و مکانیزم‌های اجرای عملیات عمومی کاربرد دارد.

البته اگر بخواهیم Callbackها را در یک Container ذخیره کنیم، موضوعاتی مانند Type Erasure، مالکیت Callable و سازگاری Signature نیز باید جداگانه مدیریت شوند. `std::invoke_r` به‌تنهایی این مسئولیت‌ها را بر عهده نمی‌گیرد.

## **بررسی کاربرد در Member Function Pointer**

همان‌طور که اشاره شد، یکی از قابلیت‌های مهم `std::invoke_r` امکان کار با Member Function Pointer است.

این موضوع به‌ویژه در Generic Programming اهمیت دارد؛ زیرا می‌توان بدون نیاز به نوشتن Overloadهای جداگانه برای Function Pointer و Member Function Pointer، هر دو را با یک مکانیزم مدیریت کرد.

برای مثال:

```
#include <functional>
#include <iostream>

class User {
public:
    int age = 30;

    int getAge() const {
        return age;
    }
};

int main() {
    User user;

    auto memberFunction = &User::getAge;

    auto result1 = std::invoke_r<double>(
        memberFunction,
        user
    );

    auto memberData = &User::age;

    auto result2 = std::invoke_r<double>(
        memberData,
        user
    );

    std::cout << result1 << '\n';
    std::cout << result2 << '\n';
}
```

در این مثال، هر دو نوع Member Pointer با یک Interface فراخوانی می‌شوند.

نکته مهم این است که برای Member Function Pointer، شیء موردنظر باید به‌عنوان آرگومان بعدی ارسال شود.

برای دسترسی به Data Member نیز همین قاعده برقرار است.

### **استفاده از Pointer به شیء**

مکانیزم `INVOKE` فقط به اشیای مستقیم محدود نیست و می‌تواند Pointer به شیء را نیز مدیریت کند.

```
#include <functional>
#include <iostream>

class Calculator {
public:
    int multiply(int x) const {
        return x * 10;
    }
};

int main() {
    Calculator calculator;

    Calculator* ptr = &calculator;

    auto memberFunction = &Calculator::multiply;

    auto result = std::invoke_r<double>(
        memberFunction,
        ptr,
        5
    );

    std::cout << result << '\n';
}
```

در این مثال، به‌جای ارسال خود شیء، Pointer آن به `std::invoke_r` داده شده است.

مکانیزم `INVOKE` به‌درستی تشخیص می‌دهد که باید Member Function روی شیء اشاره‌شده اجرا شود.

### **استفاده از std::reference_wrapper**

یکی دیگر از حالت‌های پشتیبانی‌شده، استفاده از `std::reference_wrapper` است.

```
#include <functional>
#include <iostream>

class Calculator {
public:
    int add(int x) const {
        return x + 100;
    }
};

int main() {
    Calculator calculator;

    auto memberFunction = &Calculator::add;

    auto result = std::invoke_r<double>(
        memberFunction,
        std::ref(calculator),
        50
    );

    std::cout << result << '\n';
}
```

در این مثال، `std::ref` یک `std::reference_wrapper` ایجاد می‌کند و `std::invoke_r` می‌تواند از آن برای دسترسی به شیء اصلی استفاده کند.

این ویژگی در شرایطی که لازم است Reference یک شیء در ساختارهایی مانند Container یا Wrapper نگهداری شود، کاربرد دارد.

## **بررسی تفاوت با static_cast**

ممکن است این سؤال مطرح شود که اگر هدف اصلی `std::invoke_r` تبدیل نوع بازگشتی است، چرا مستقیماً از `static_cast` استفاده نکنیم؟

در واقع، `static_cast` و `std::invoke_r` اهداف متفاوتی دارند.

`static_cast` یک عملیات تبدیل نوع است؛ درحالی‌که `std::invoke_r` مسئولیت فراخوانی Callable را نیز بر عهده دارد.

برای مثال:

```
#include <functional>
#include <iostream>

int calculate(int x) {
    return x * 2;
}

int main() {
    double a = static_cast<double>(calculate(10));

    double b = std::invoke_r<double>(calculate, 10);

    std::cout << a << '\n';
    std::cout << b << '\n';
}
```

در این مثال، هر دو روش نتیجه یکسانی تولید می‌کنند.

اما تفاوت اصلی زمانی مشخص می‌شود که Callable از نوع Member Function Pointer یا سایر انواع Callable باشد.

در چنین شرایطی، `std::invoke_r` علاوه بر مدیریت فراخوانی، تبدیل نتیجه را نیز انجام می‌دهد.

البته استفاده از `static_cast` داخل یک Wrapper عمومی همچنان امکان‌پذیر است، اما معادل کامل قواعد `INVOKE<R>` نیست؛ به‌خصوص از نظر Implicit Conversion، Reference Safety و نحوه فراخوانی Member Pointerها.

## **بررسی تفاوت با std::invoke_result**

یکی دیگر از امکانات مرتبط با این موضوع، `std::invoke_result` است که از ++C17 معرفی شده است.

این Trait نوع نتیجه فراخوانی یک Callable را مشخص می‌کند، بدون اینکه خود Callable را واقعاً اجرا کند.

برای مثال:

```
#include <functional>
#include <type_traits>

int calculate(int x) {
    return x * 2;
}

int main() {
    using Result = std::invoke_result_t<
        decltype(calculate)&,
        int
    >;

    static_assert(std::is_same_v<Result, int>);
}
```

در این مثال، نوع بازگشتی واقعی تابع `calculate` برابر با `int` است.

اما اگر بخواهیم بدانیم آیا نتیجه این تابع قابلیت تبدیل ضمنی به `double` را دارد، باید از `std::is_invocable_r` استفاده کنیم.

بنابراین تفاوت این امکانات به شکل زیر است:

| قابلیت                        | وظیفه                                                |
| ----------------------------- | ---------------------------------------------------- |
| `std::invoke`                 | فراخوانی Callable                                    |
| `std::invoke_r`               | فراخوانی Callable همراه با مدیریت نوع خروجی مشخص     |
| `std::invoke_result`          | استخراج نوع واقعی نتیجه فراخوانی                     |
| `std::is_invocable`           | بررسی معتبر بودن فراخوانی                            |
| `std::is_invocable_r`         | بررسی معتبر بودن فراخوانی همراه با نوع خروجی مشخص    |
| `std::is_nothrow_invocable_r` | بررسی No-throw بودن فراخوانی همراه با نوع خروجی مشخص |

این امکانات در کنار یکدیگر ابزار قدرتمندی برای طراحی Generic Libraryها فراهم می‌کنند.

## **بررسی استفاده در Concepts**

در ++C20 قابلیت Concepts معرفی شد که امکان بیان محدودیت‌های Template را به شکل خواناتر فراهم می‌کند.

با استفاده از Concepts می‌توان بررسی کرد که آیا یک Callable با آرگومان‌های مشخص و نوع بازگشتی مورد انتظار سازگار است یا خیر.

برای مثال:

```
#include <concepts>
#include <functional>
#include <utility>

template<typename F, typename R, typename... Args>
concept InvocableAs =
    std::is_invocable_r_v<R, F, Args...>;

template<typename R, typename F, typename... Args>
requires InvocableAs<F, R, Args...>
R execute(F&& callable, Args&&... args) {
    return std::invoke_r<R>(
        std::forward<F>(callable),
        std::forward<Args>(args)...
    );
}

int main() {
    auto result = execute<double>(
        [](int x) {
            return x * 2;
        },
        10
    );
}
```

در این مثال، Concept به نام `InvocableAs` مشخص می‌کند که Callable باید با آرگومان‌های ارائه‌شده قابل فراخوانی باشد و نتیجه آن قابلیت تبدیل ضمنی به نوع `R` را داشته باشد.

در نتیجه، اگر Callable با قرارداد مورد انتظار سازگار نباشد، محدودیت Template برقرار نخواهد شد.

البته در مثال‌های ساده می‌توان مستقیماً از Trait استاندارد استفاده کرد و نیازی به تعریف Concept جدید نیست.

مزیت تعریف Concept اختصاصی زمانی بیشتر مشخص می‌شود که بخواهیم این محدودیت را در بخش‌های مختلف یک Library با یک نام مشخص و قرارداد مشترک استفاده کنیم.

## **بررسی constexpr و امکان استفاده در زمان کامپایل**

تابع `std::invoke_r` از ابتدا در استاندارد ++C23 با مشخصه `constexpr` معرفی شده است.

بنابراین در صورت فراهم بودن شرایط لازم برای Constant Evaluation، امکان استفاده از آن در زمان کامپایل وجود دارد.

برای مثال:

```
#include <functional>

constexpr int calculate(int x) {
    return x * 2;
}

constexpr double result =
    std::invoke_r<double>(calculate, 10);

static_assert(result == 20.0);
```

در این مثال، فراخوانی تابع و تبدیل نتیجه در زمان کامپایل انجام می‌شود.

البته `constexpr` بودن `std::invoke_r` به این معنا نیست که هر Callable الزاماً در زمان کامپایل قابل اجرا است.

Callable، آرگومان‌ها و تمام عملیات مورد استفاده باید شرایط لازم برای Constant Evaluation را داشته باشند.

## **بررسی Feature-test Macro**

برای تشخیص پشتیبانی Library از `std::invoke_r` می‌توان از Feature-test Macro استاندارد استفاده کرد.

نام این Macro عبارت است از:

```
__cpp_lib_invoke_r
```

مقدار استاندارد آن برابر با `202106L` است.

برای مثال:

```
#include <functional>

#if defined(__cpp_lib_invoke_r) && \
    __cpp_lib_invoke_r >= 202106L

    #define HAS_STD_INVOKE_R 1

#else

    #define HAS_STD_INVOKE_R 0

#endif

int main() {
    return HAS_STD_INVOKE_R ? 0 : 1;
}
```

این روش به‌خصوص زمانی مفید است که یک Library قرار است با پیاده‌سازی‌های مختلف Standard Library کار کند.

نکته مهم این است که پشتیبانی از یک استاندارد زبانی و پشتیبانی از قابلیت‌های Standard Library همیشه دقیقاً یکسان نیست.

بنابراین صرفاً فعال کردن حالت ++C23 در Compiler تضمین نمی‌کند که تمام قابلیت‌های جدید کتابخانه استاندارد در دسترس باشند.

بهتر است برای بررسی وجود `std::invoke_r` از Feature-test Macro مربوط به خود آن استفاده شود.

## **نکات مهم و اشتباهات رایج**

در استفاده از `std::invoke_r` چند نکته وجود دارد که توجه به آن‌ها در طراحی کدهای حرفه‌ای اهمیت دارد.

### **تفاوت Implicit Conversion و Explicit Conversion**

مهم‌ترین اشتباه این است که تصور کنیم `std::invoke_r` هر تبدیلی را که با `static_cast` امکان‌پذیر باشد، انجام می‌دهد.

همان‌طور که بررسی کردیم، تبدیل نتیجه باید مطابق قواعد Implicit Conversion معتبر باشد.

### **فراموش کردن آرگومان شیء در Member Pointerها**

هنگام استفاده از Member Function Pointer یا Data Member Pointer باید شیء موردنظر نیز به‌عنوان آرگومان ارسال شود.

برای مثال:

```
std::invoke_r<double>(&Calculator::add, calculator, 10);
```

در اینجا `calculator` شیئی است که تابع عضو روی آن اجرا می‌شود.

### **تصور اشتباه درباره void**

استفاده از `std::invoke_r<void>` باعث حذف اجرای Callable نمی‌شود؛ بلکه Callable به‌طور کامل اجرا شده و فقط نتیجه آن نادیده گرفته می‌شود.

### **نادیده گرفتن Lifetime مربوط به Referenceها**

اگر نوع بازگشتی `R` یک Reference باشد، باید به Lifetime شیء موردنظر توجه کرد.

استاندارد ++C23 برخی تبدیل‌های خطرناک از Temporary به Reference را رد می‌کند، اما این موضوع جایگزین مدیریت صحیح Lifetime در طراحی برنامه نیست.

### **استفاده غیرضروری از invoke_r**

اگر هدف صرفاً فراخوانی Callable و دریافت نتیجه واقعی آن باشد، استفاده از `std::invoke` انتخاب طبیعی‌تری است.

استفاده از `std::invoke_r` زمانی منطقی‌تر است که نوع بازگشتی مشخصی بخشی از قرارداد طراحی شما باشد.

## **محدودیت‌ها و ملاحظات طراحی**

با وجود قابلیت‌های مفید `std::invoke_r`، این تابع چند مسئولیت را بر عهده نمی‌گیرد:

- وظیفه ذخیره‌سازی یا مالکیت Callable را ندارد.
- برای Callableها Type Erasure انجام نمی‌دهد.
- امکان تبدیل Explicit را به‌صورت خودکار فراهم نمی‌کند.
- مسئول مدیریت Lifetime آرگومان‌ها و اشیای مورد استفاده Callable نیست.
- Exceptionهای Callable را مدیریت یا حذف نمی‌کند.
- تضمینی برای Thread Safety عملیات Callable ارائه نمی‌دهد.
- جایگزین `std::function`، `std::move_only_function` یا سایر Function Wrapperها نیست.

همچنین باید توجه داشت که استفاده از `std::invoke_r` الزاماً به معنای اجرای سریع‌تر برنامه نسبت به `std::invoke` نیست. این دو تابع در اصل دو Interface متفاوت برای یک مکانیزم فراخوانی استاندارد هستند و انتخاب آن‌ها باید بر اساس نیاز طراحی انجام شود.

## **جمع‌بندی**

تابع `std::invoke_r` یکی از امکانات مفید اضافه‌شده به Standard Library در استاندارد ++C23 است که امکان فراخوانی انواع مختلف Callable را همراه با تعیین صریح نوع بازگشتی فراهم می‌کند.

مهم‌ترین مزیت آن، ترکیب قابلیت‌های `std::invoke` با امکان کنترل نوع نتیجه در یک Interface استاندارد است.

این قابلیت به‌خصوص در زمینه‌های زیر ارزشمند است:

- Generic Programming
- Template Library Design
- Callback Systems
- Event Dispatcher
- Function Adaptation
- Member Function Pointer Handling
- طراحی Interfaceهای عمومی با قرارداد بازگشتی مشخص

در نهایت، اگر بخواهیم تفاوت این دو تابع را در یک جمله خلاصه کنیم:

`std::invoke`**&#x20;یک Callable را فراخوانی می‌کند و نتیجه واقعی آن را برمی‌گرداند؛ اما&#x20;**`std::invoke_r`**&#x20;همان عملیات را با یک نوع بازگشتی مشخص و مطابق قواعد Implicit Conversion انجام می‌دهد.**

## **منابع و مراجع**

برای مطالعه جزئیات استاندارد و بررسی نمونه‌های بیشتر، منابع زیر پیشنهاد می‌شوند:

- [cppreference – std::invoke, std::invoke_r](https://en.cppreference.com/w/cpp/utility/functional/invoke?utm_source=chatgpt.com)
- [C++ Standard Draft – Invoke Functions](https://eel.is/c++draft/func.invoke?utm_source=chatgpt.com)
- [C++ Standard Draft – Function Objects and INVOKE](https://eel.is/c++draft/func.require?utm_source=chatgpt.com)
- [cppreference – Callable](https://en.cppreference.com/w/cpp/named_req/Callable?utm_source=chatgpt.com)

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>