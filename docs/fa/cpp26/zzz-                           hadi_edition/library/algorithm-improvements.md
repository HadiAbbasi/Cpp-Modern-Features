<div align="center">

[🇺🇸 English](../../en/cpp26/algorithm-improvements.md) | [🇮🇷 فارسی](./algorithm-improvements.md)

</div>

---

# **بهبودهای الگوریتم‌ها و پردازش موازی در ++C26**

## **مقدمه**

استاندارد ++C26 علاوه بر قابلیت‌های جدید زبان، تغییرات مهمی را در کتابخانه استاندارد (Standard Library) معرفی می‌کند که هدف آن‌ها بهبود تجربه برنامه‌نویسی، افزایش انعطاف‌پذیری الگوریتم‌ها و گسترش قابلیت‌های پردازش موازی است.

بخش مهمی از این تغییرات به سه حوزه مربوط می‌شود:

- **بهبود نحوه فراخوانی الگوریتم‌ها:** امکان استفاده مستقیم از List-initialization در آرگومان‌های الگوریتم‌ها، بدون نیاز به مشخص کردن صریح نوع پارامترهای Template در بسیاری از موارد.
- **گسترش Parallel Algorithms:** اضافه شدن پشتیبانی از Execution Policy به الگوریتم‌های مبتنی بر Ranges و امکان اجرای موازی پردازش‌هایی که پیش‌تر فقط به شکل ترتیبی در دسترس بودند.
- **اصلاح رفتار Function Objectها:** هماهنگ‌تر شدن رفتار برخی الگوریتم‌ها و اشیای Callable در کتابخانه استاندارد.

این تغییرات به‌خصوص برای برنامه‌نویسانی اهمیت دارند که با حجم زیادی از داده‌ها، پردازش‌های محاسباتی، Pipelineهای مبتنی بر Ranges و معماری‌های چند‌هسته‌ای کار می‌کنند.

نکته مهم این است که تغییرات مورد بحث عمدتاً به **Standard Library** مربوط هستند، نه اینکه همگی قابلیت‌های جدیدی در Core Language باشند.

## **تغییرات مربوط به فراخوانی الگوریتم‌ها و List-initialization**

### **مشکل Deduction در آرگومان‌های Braced Initializer**

یکی از محدودیت‌های قدیمی Template Argument Deduction در ++C این است که کامپایلر در شرایط معمول نمی‌تواند نوع یک آرگومان را صرفاً از روی یک Braced Initializer تشخیص دهد.

برای مثال، فرض کنید ساختار زیر را داریم:

```cpp
struct Point {
    int x;
    int y;
};

void print(Point p);

int main() {
    print({10, 20}); // OK
}
```

در این مثال، چون نوع پارامتر تابع از قبل مشخص است، کامپایلر می‌تواند `{10, 20}` را به یک شیء از نوع `Point` تبدیل کند.

اما وضعیت در Function Template متفاوت است:

```cpp
template<typename T>
void print(T value);

int main() {
    print({10, 20}); // Error
}
```

در اینجا کامپایلر نمی‌تواند نوع `T` را از روی `{10, 20}` استنتاج کند.

دلیل این رفتار به قواعد Template Argument Deduction مربوط می‌شود. یک Braced Initializer عمومی مانند `{10, 20}` به‌تنهایی نوع مشخصی ندارد که بتوان آن را برای استنتاج `T` به کار برد.

البته این محدودیت همیشه وجود ندارد. اگر پارامتر Template دارای Default Type باشد، امکان استفاده از Braced Initializer فراهم می‌شود:

```cpp
template<typename T = Point>
void print(T value);

int main() {
    print({10, 20}); // OK
}
```

در این حالت، چون کامپایلر نمی‌تواند `T` را استنتاج کند، از Default Type یعنی `Point` استفاده می‌کند.

### **راهکار استاندارد P2248R8**

پیشنهاد [P2248R8 – Enabling list-initialization for algorithms](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2248r8.html?utm_source=chatgpt.com) با هدف رفع همین محدودیت در تعدادی از توابع کتابخانه استاندارد ارائه شد.

ایده اصلی این است که برای پارامترهای Template مربوط به مقدار (Value-like Parameters)، در صورت امکان یک Default Type مناسب تعریف شود.

به این ترتیب، نوع پارامتر موردنظر می‌تواند از نوع Iterator، Range یا سایر پارامترهای Template به دست آید.

برای مثال، قبل از این تغییر، استفاده از `std::find` به شکل زیر امکان‌پذیر نبود:

```cpp
#include <algorithm>
#include <complex>
#include <vector>

int main() {
    std::vector<std::complex<double>> numbers{
        {1.0, 2.0},
        {3.0, 4.0}
    };

    auto it = std::find(
        numbers.begin(),
        numbers.end(),
        {1.0, 2.0}
    );
}
```

دلیل خطا این بود که نوع `T` در امضای قبلی الگوریتم `std::find` باید از آرگومان سوم استنتاج می‌شد، اما Braced Initializer امکان این استنتاج را فراهم نمی‌کرد.

با تغییرات P2248R8، نوع `T` به‌صورت پیش‌فرض از نوع `value_type` مربوط به Iterator گرفته می‌شود:

```cpp
template<class InputIterator,
         class T = typename std::iterator_traits<InputIterator>::value_type>
constexpr InputIterator find(
    InputIterator first,
    InputIterator last,
    const T& value
);
```

اکنون کامپایلر می‌تواند نوع `T` را از Iterator تشخیص دهد و `{1.0, 2.0}` را به یک `std::complex<double>` تبدیل کند.

بنابراین، کد قبلی بدون نیاز به نوشتن صریح نوع `std::complex<double>` قابل استفاده خواهد بود.

### **تأثیر تغییرات بر الگوریتم‌های Ranges**

این تغییر فقط به الگوریتم‌های کلاسیک محدود نمی‌شود و نسخه‌های Ranges نیز تحت تأثیر قرار گرفته‌اند.

در الگوریتم‌های Ranges، مسئله کمی پیچیده‌تر است؛ زیرا پارامترهایی مانند `Proj` و Constraintهای مرتبط با Iterator نیز در امضای Template حضور دارند.

برای مثال، امضای مفهومی الگوریتم `std::ranges::find` پس از این تغییر به شکل زیر است:

```cpp
template<
    std::input_iterator I,
    std::sentinel_for<I> S,
    class Proj = std::identity,
    class T = std::projected_value_t<I, Proj>
>
requires std::indirect_binary_predicate<
    std::ranges::equal_to,
    std::projected<I, Proj>,
    const T*
>
constexpr I find(
    I first,
    S last,
    const T& value,
    Proj proj = {}
);
```

در اینجا دو نکته مهم وجود دارد:

- نوع `T` از نوع مقدار حاصل از اعمال Projection روی عناصر ورودی به دست می‌آید.
- ترتیب پارامترهای Template تغییر کرده است تا امکان تعریف Default Type برای `T` فراهم شود.

استفاده از `projected_value_t` نیز کمک می‌کند که نوع مقدار مورد انتظار با در نظر گرفتن Projection تعیین شود، نه اینکه همیشه مستقیماً از `value_type` مربوط به Iterator استفاده کنیم.

برای مثال:

```cpp
#include <algorithm>
#include <vector>

struct Point {
    int x;
    int y;
};

int main() {
    std::vector<Point> points{
        {10, 20},
        {30, 40},
        {50, 60}
    };

    auto it = std::ranges::find(
        points,
        {30, 40}
    );
}
```

در این مثال، نوع مقدار مورد انتظار از Range ورودی مشخص می‌شود و دیگر نیازی به نوشتن `Point{30, 40}` نیست.

### **الگوریتم‌ها و توابع تحت تأثیر P2248R8**

تغییرات این پیشنهاد فقط به `find` محدود نیستند. تعدادی از الگوریتم‌ها و توابع مرتبط با Containerها نیز از این قابلیت بهره می‌برند.

مهم‌ترین گروه‌ها عبارت‌اند از:

| گروه                  | نمونه توابع                                     |
| --------------------- | ----------------------------------------------- |
| جست‌وجو               | `find`، `find_if`، `lower_bound`، `upper_bound` |
| شمارش                 | `count`، `count_if`                             |
| جست‌وجوی الگو         | `search`، `search_n`                            |
| جایگزینی              | `replace`، `replace_if`                         |
| کپی همراه با جایگزینی | `replace_copy`، `replace_copy_if`               |
| مقداردهی              | `fill`، `fill_n`                                |
| حذف                   | `remove`، `remove_if`                           |
| مقایسه                | `equal`، `mismatch`                             |
| Folding               | `fold_left`، `fold_right`                       |
| Container Erasure     | `std::erase`، `std::erase_if`                   |

توجه داشته باشید که این فهرست گروه‌های مهم تغییرات را نشان می‌دهد و تمام امضاهای اصلاح‌شده را به‌صورت جداگانه فهرست نمی‌کند.

### **تکمیل تغییرات با P3217R0 و P3787R2**

پس از تصویب P2248R8 مشخص شد که دو گروه از توابع مرتبط از تغییرات اولیه جا مانده‌اند.

**پیشنهاد P3217R0**

پیشنهاد [P3217R0 – Adjoints to Enabling list-initialization for algorithms: find_last](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3217r0.html?utm_source=chatgpt.com) این مشکل را برای خانواده `std::ranges::find_last` برطرف می‌کند.

برای مثال، الگوریتم زیر نیز باید بتواند نوع مقدار مورد جست‌وجو را از Range ورودی دریافت کند:

```cpp
#include <algorithm>
#include <vector>

int main() {
    std::vector<int> values{1, 2, 3, 2, 4};

    auto it = std::ranges::find_last(
        values,
        {2}
    );
}
```

در این مثال، نوع مقدار مورد جست‌وجو از نوع عناصر Range مشخص می‌شود.

**پیشنهاد P3787R2**

پیشنهاد [P3787R2 – uninitialized_fill](https://open-std.org/JTC1/SC22/WG21/docs/papers/2026/p3787r2.html?utm_source=chatgpt.com) همین رویکرد را به خانواده الگوریتم‌های `uninitialized_fill` و `uninitialized_fill_n` گسترش می‌دهد.

برای نمونه، امضای مفهومی یکی از این توابع به شکل زیر است:

```cpp
template<
    std::nothrow_forward_iterator I,
    class T = std::iter_value_t<I>
>
requires std::constructible_from<
    std::iter_value_t<I>,
    const T&
>
constexpr I uninitialized_fill(
    I first,
    std::nothrow_sentinel_for<I> auto last,
    const T& value
);
```

در اینجا نوع `T` به‌صورت پیش‌فرض از نوع مقدار Iterator گرفته می‌شود.

این تغییر از نظر طراحی اهمیت دارد؛ زیرا الگوریتم‌های مدیریت حافظه خام (Uninitialized Memory Algorithms) نیز از همان الگوی یکسان برای دریافت مقدار استفاده می‌کنند.

نکته دیگر اینکه P3787R2 علاوه بر اصلاح امضاها، مقدار Feature-test Macro مربوط به این قابلیت را نیز به‌روزرسانی می‌کند.

### **محدودیت‌ها و نکات مهم**

قابلیت جدید به این معنا نیست که کامپایلر می‌تواند نوع هر Braced Initializer را در هر Templateای تشخیص دهد.

برای مثال، در کد زیر همچنان مشکل وجود دارد:

```cpp
template<typename T>
void process(T value);

int main() {
    process({10, 20}); // Error
}
```

زیرا این تابع هیچ Default Typeای برای `T` ندارد.

همچنین باید توجه داشت که استفاده از Braced Initializer همچنان تابع قواعد List-initialization است؛ بنابراین محدودیت‌هایی مانند Narrowing Conversion همچنان برقرار هستند.

برای مثال:

```cpp
struct Data {
    int value;
};

Data d{3.14}; // Error: narrowing conversion
```

**جمع‌بندی این بخش:** تغییرات P2248R8 و اصلاحات تکمیلی آن، قابلیت جدیدی به Core Language اضافه نمی‌کنند؛ بلکه با اصلاح امضای توابع کتابخانه استاندارد، استفاده از List-initialization را در تعداد زیادی از الگوریتم‌ها ساده‌تر می‌کنند.

## **گسترش Parallel Algorithms به دنیای Ranges**

### **مشکل نبود Execution Policy در Ranges**

کتابخانه Parallel Algorithms از زمان ++C17 در Standard Library وجود داشته است.

این الگوریتم‌ها امکان استفاده از Execution Policy را فراهم می‌کنند تا پیاده‌سازی بتواند نحوه اجرای عملیات را از حالت کاملاً ترتیبی به حالت موازی یا Unsequenced تغییر دهد.

برای مثال:

```cpp
#include <algorithm>
#include <execution>
#include <vector>

int main() {
    std::vector<int> values(1'000'000, 10);

    std::for_each(
        std::execution::par,
        values.begin(),
        values.end(),
        [](int& value) {
            value *= 2;
        }
    );
}
```

در این مثال، استفاده از `std::execution::par` به پیاده‌سازی اجازه می‌دهد عملیات را به‌صورت موازی اجرا کند.

اما با معرفی Ranges در ++C20، الگوریتم‌های جدید شکل متفاوتی پیدا کردند:

```cpp
std::ranges::for_each(
    values,
    [](int& value) {
        value *= 2;
    }
);
```

مزیت این طراحی آن است که دیگر نیازی نیست Iterator ابتدا و انتها را جداگانه ارسال کنیم.

همچنین می‌توان از Views برای ایجاد Pipelineهای پردازشی استفاده کرد.

مشکل اینجا بود که الگوریتم‌های استاندارد Ranges فاقد Overloadهای مبتنی بر Execution Policy بودند.

به عبارت دیگر، امکان استفاده از ترکیب مستقیم دو قابلیت زیر وجود نداشت:

- Ranges برای پردازش مبتنی بر Range و Views
- Execution Policies برای کنترل نحوه اجرای موازی

پیشنهاد [P3179R9 – C++ parallel range algorithms](https://www.rap.no/JTC1/SC22/WG21/docs/papers/2025/p3179r9.html?utm_source=chatgpt.com) برای حل همین مشکل ارائه شد و به مجموعه قابلیت‌های ++C26 راه پیدا کرد.

### **معرفی Parallel Range Algorithms**

با این تغییر، الگوریتم‌های Ranges می‌توانند Execution Policy را به‌عنوان اولین آرگومان دریافت کنند.

برای مثال:

```cpp
#include <algorithm>
#include <execution>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values(1'000'000, 10);

    std::ranges::for_each(
        std::execution::par,
        values,
        [](int& value) {
            value *= 2;
        }
    );
}
```

در این مثال، برخلاف نسخه معمولی `std::ranges::for_each`، آرگومان اول یک Execution Policy است.

به این ترتیب، می‌توان از مزایای Ranges و Parallel Execution به‌صورت هم‌زمان استفاده کرد.

### **تفاوت API جدید با Parallel Algorithms قدیمی**

تغییرات P3179R9 صرفاً اضافه کردن یک آرگومان جدید به الگوریتم‌های Ranges نیستند.

این پیشنهاد چند تصمیم طراحی مهم دارد:

| ویژگی                   | Parallel Algorithms قدیمی                         | Parallel Range Algorithms جدید         |
| ----------------------- | ------------------------------------------------- | -------------------------------------- |
| معرفی                   | ++C17                                             | ++C26                                  |
| دریافت Execution Policy | بله                                               | بله                                    |
| دریافت Range            | خیر، مبتنی بر Iterator                            | بله                                    |
| پشتیبانی از Sentinel    | از طریق Iterator/Sentinel در API قدیمی وجود ندارد | بله                                    |
| محدودیت Iterator        | حداقل Forward Iterator                            | Random Access Iterator                 |
| محدودیت Range           | محدودیت اندازه به شکل جدید Ranges مطرح نیست       | Sized و Bounded                        |
| خروجی الگوریتم          | متناسب با الگوریتم                                | متناسب با نسخه Ranges، با اصلاحات مشخص |

نکته مهم این است که الگوریتم‌های Parallel Ranges برای دستیابی به قابلیت تقسیم کار مناسب، محدودیت‌های بیشتری نسبت به الگوریتم‌های ترتیبی Ranges دارند.

### **Execution Policyهای پشتیبانی‌شده**

الگوریتم‌های جدید از همان چهار Execution Policy استاندارد موجود در ++C17 پشتیبانی می‌کنند:

| Execution Policy            | رفتار                           |
| --------------------------- | ------------------------------- |
| `std::execution::seq`       | اجرای ترتیبی و Sequenced        |
| `std::execution::par`       | امکان اجرای موازی               |
| `std::execution::unseq`     | امکان اجرای Unsequenced         |
| `std::execution::par_unseq` | امکان اجرای موازی و Unsequenced |

این Policyها رفتار اجرایی الگوریتم را مشخص می‌کنند، اما تضمین نمی‌کنند که تمام پیاده‌سازی‌ها الزاماً از چند Thread یا SIMD استفاده کنند.

برای مثال، `std::execution::par` به پیاده‌سازی اجازه اجرای موازی می‌دهد؛ اما این موضوع به معنای تضمین استفاده از تمام هسته‌های CPU نیست.

همچنین پیاده‌سازی‌ها می‌توانند Execution Policyهای اختصاصی خود را ارائه کنند.

## **الزامات Iterator و Range در اجرای موازی**

### **چرا Random Access Iterator لازم است؟**

یکی از تفاوت‌های مهم Parallel Range Algorithms با الگوریتم‌های ترتیبی Ranges، الزام به پشتیبانی از Random Access است.

در الگوریتم‌های ترتیبی، بسیاری از عملیات را می‌توان با Input Iterator یا Forward Iterator انجام داد.

اما در اجرای موازی، تقسیم داده‌ها به بخش‌های مستقل اهمیت زیادی دارد.

فرض کنید یک Range شامل یک میلیون عنصر داریم.

برای اجرای موازی، می‌توانیم آن را به چند بخش تقسیم کنیم:

**تقسیم یک Range به چهار بخش پردازشی**

**بخش 1**

250,000 عنصر

**بخش 2**

250,000 عنصر

**بخش 3**

250,000 عنصر

**بخش 4**

250,000 عنصر

Worker 1

Worker 2

Worker 3

Worker 4

نمایش مفهومی تقسیم کار است؛ تعداد Workerها و اندازه بخش‌ها را پیاده‌سازی تعیین می‌کند.

برای انجام چنین کاری، دانستن موقعیت عناصر و امکان دسترسی مستقیم به بخش‌های مختلف Range بسیار مفید است.

به همین دلیل، P3179R9 برای الگوریتم‌های موازی از Random Access Iterator و Random Access Range استفاده می‌کند.

برای نمونه:

- `std::vector` مناسب است.
- `std::array` مناسب است.
- `std::span` مناسب است.
- `std::list` مناسب نیست.
- `std::forward_list` مناسب نیست.

دقت کنید که این محدودیت مربوط به Parallel Range Algorithms جدید است و نباید آن را به تمام الگوریتم‌های Ranges تعمیم داد.

### **الزام به Sized و Bounded Range**

در الگوریتم‌های ترتیبی Ranges می‌توان از Rangeهای نامحدود نیز استفاده کرد.

برای مثال:

```cpp
#include <ranges>

auto numbers = std::views::iota(0);
```

این View یک دنباله نامحدود از اعداد صحیح تولید می‌کند.

چنین Rangeای برای بعضی الگوریتم‌های ترتیبی کاربرد دارد؛ اما در اجرای موازی، مشخص نبودن تعداد عناصر مشکلاتی ایجاد می‌کند.

برای تقسیم کار بین چند Worker، بهتر است اندازه فضای پردازش از قبل مشخص باشد.

به همین دلیل، Parallel Range Algorithms به Rangeهایی نیاز دارند که:

- دارای Random Access باشند.
- Sized باشند.
- مرز پردازش مشخصی داشته باشند.

این موضوع برای Output Rangeها نیز اهمیت دارد.

برای مثال، فرض کنید می‌خواهیم یک میلیون عنصر را پردازش کنیم، اما فضای خروجی فقط ظرفیت 500 هزار عنصر را دارد.

الگوریتم باید بتواند این محدودیت را تشخیص دهد و از نوشتن خارج از محدوده جلوگیری کند.

### **استفاده از Output Range به‌جای Output Iterator**

یکی از تصمیم‌های مهم P3179R9 این است که در Overloadهای Range-based، خروجی به شکل Range دریافت می‌شود، نه صرفاً یک Output Iterator.

برای مثال، در API ترتیبی می‌توانیم بنویسیم:

```cpp
std::ranges::transform(
    input,
    output.begin(),
    [](int value) {
        return value * 2;
    }
);
```

اما در API موازی جدید، شکل کلی فراخوانی به این صورت است:

```cpp
std::ranges::transform(
    std::execution::par,
    input,
    output,
    [](int value) {
        return value * 2;
    }
);
```

در اینجا `output` یک Range دارای اندازه مشخص است.

این طراحی به الگوریتم کمک می‌کند تا محدوده خروجی را از ابتدا بشناسد.

نکته مهم این است که اگر ظرفیت خروجی کمتر از تعداد عناصر ورودی باشد، الگوریتم می‌تواند تنها بخشی از ورودی را پردازش کند و Iteratorهای مربوط به موقعیت توقف را برگرداند.

## **بررسی Return Type در Parallel Range Algorithms**

### **تفاوت رفتار for_each**

در نسخه ترتیبی Ranges، الگوریتم `std::ranges::for_each` یک Result Object برمی‌گرداند که شامل Iterator نهایی و Function Object است.

اما در نسخه موازی پیشنهادی، رفتار بازگشتی ساده‌تر شده است.

برای مثال:

```cpp
auto result = std::ranges::for_each(
    std::execution::par,
    values,
    [](int& value) {
        value *= 2;
    }
);
```

در نسخه موازی، مقدار بازگشتی Iterator است و Function Object به‌عنوان بخشی از Result برگردانده نمی‌شود.

این تصمیم با توجه به ماهیت اجرای موازی منطقی است؛ زیرا ممکن است چندین نسخه یا کپی از Callable در بخش‌های مختلف عملیات مورد استفاده قرار بگیرند و مفهوم یک Function Object نهایی مانند حالت ترتیبی کاربرد یکسانی نداشته باشد.

### **مدیریت خروجی ناقص**

در الگوریتم‌هایی مانند `transform`، اندازه Output Range ممکن است از Input Range کوچک‌تر باشد.

برای مثال:

```cpp
#include <algorithm>
#include <execution>
#include <vector>

int main() {
    std::vector<int> input{1, 2, 3, 4, 5, 6};
    std::vector<int> output(3);

    auto result = std::ranges::transform(
        std::execution::par,
        input,
        output,
        [](int value) {
            return value * 10;
        }
    );
}
```

در این مثال، Output Range تنها ظرفیت سه عنصر را دارد.

بنابراین الگوریتم نمی‌تواند تمام شش عنصر را در خروجی قرار دهد.

در چنین شرایطی، Result می‌تواند اطلاعات مربوط به محل توقف پردازش در ورودی و خروجی را در اختیار برنامه‌نویس قرار دهد.

این موضوع به‌خصوص در الگوریتم‌هایی اهمیت دارد که با دو یا چند Input Range و یک Output Range کار می‌کنند.

### **اصلاح Return Type در reverse_copy و rotate_copy**

پیشنهاد [P3709R2 – Reconsider parallel ranges::rotate_copy and ranges::reverse_copy](https://rap.no/JTC1/SC22/WG21/docs/papers/2025/p3709r2.html?utm_source=chatgpt.com) یکی از اصلاحات مهم مربوط به Return Type الگوریتم‌های موازی Ranges را مطرح می‌کند.

برای درک مسئله، باید رفتار دو الگوریتم را بررسی کنیم.

**الگوریتم reverse_copy**

این الگوریتم عناصر ورودی را با ترتیب معکوس در خروجی قرار می‌دهد.

فرض کنید ورودی چنین باشد:

```plaintext
Input:
1 2 3 4 5 6

Output:
6 5 4 3 2 1
```

اگر فضای خروجی فقط برای سه عنصر کافی باشد، الگوریتم از انتهای ورودی شروع به پردازش می‌کند.

در نتیجه، موقعیت توقف در ورودی لزوماً برابر با `last` نخواهد بود.

**الگوریتم rotate_copy**

این الگوریتم عناصر را با توجه به موقعیت `middle` به ترتیب جدیدی کپی می‌کند.

برای مثال:

```plaintext
Input:
1 2 3 4 5 6

middle:
4

Output:
4 5 6 1 2 3
```

اگر Output Range ظرفیت کافی نداشته باشد، ممکن است الگوریتم بخشی از محدوده اول و بخشی از محدوده دوم را پردازش کند.

در نتیجه، یک Iterator به‌تنهایی برای نمایش تمام اطلاعات مربوط به موقعیت توقف کافی نیست.

به همین دلیل، P3709R2 برای این دو الگوریتم طراحی Return Type را اصلاح می‌کند تا موقعیت توقف در بخش‌های مختلف ورودی به شکل دقیق‌تری گزارش شود.

در `reverse_copy` اطلاعات مربوط به ورودی و خروجی حفظ می‌شوند و در `rotate_copy` دو موقعیت توقف برای دو بخش ورودی در نظر گرفته می‌شوند.

این اصلاح باعث می‌شود رفتار الگوریتم در شرایطی که خروجی ظرفیت کافی ندارد، قابل پیش‌بینی‌تر باشد.

## **مدیریت Exception و محدودیت‌های اجرای موازی**

### **رفتار Exception در Parallel Algorithms**

یکی از مهم‌ترین نکاتی که هنگام استفاده از Parallel Algorithms باید در نظر بگیریم، نحوه مدیریت Exception است.

در اجرای ترتیبی، اگر یک Function Object یک Exception پرتاب کند و آن Exception در تابع فراخواننده مدیریت نشده باشد، Exception می‌تواند به فراخواننده منتقل شود.

اما در اجرای موازی، شرایط متفاوت است.

رفتار کلی استاندارد برای Execution Policyها به این شکل است:

| Execution Policy | رفتار Exception مدیریت‌نشده                                                |
| ---------------- | -------------------------------------------------------------------------- |
| `seq`            | Exception به فراخواننده منتقل می‌شود.                                      |
| `par`            | در صورت خروج Exception از یک Invocation، `std::terminate` فراخوانی می‌شود. |
| `unseq`          | `std::terminate` فراخوانی می‌شود.                                          |
| `par_unseq`      | `std::terminate` فراخوانی می‌شود.                                          |

یک استثنای مهم وجود دارد: اگر Exception از نوع `std::bad_alloc` باشد، استاندارد برای آن رفتار ویژه‌ای در نظر گرفته است و می‌تواند به فراخواننده منتقل شود.

بنابراین نباید تصور کنیم که با استفاده از `try/catch` در Thread اصلی، می‌توان تمام Exceptionهای تولیدشده در اجرای موازی را مدیریت کرد.

برای مثال، کد زیر الگوی مناسبی برای مدیریت خطا در یک الگوریتم موازی نیست:

```cpp
#include <algorithm>
#include <execution>
#include <stdexcept>
#include <vector>

int main() {
    std::vector<int> values(1000);

    try {
        std::for_each(
            std::execution::par,
            values.begin(),
            values.end(),
            [](int& value) {
                if (value == 0) {
                    throw std::runtime_error("Invalid value");
                }
            }
        );
    }
    catch (const std::exception& e) {
        // This does not catch an exception escaping
        // from a parallel algorithm invocation.
    }
}
```

در این مثال، اگر Exception از Invocation مربوط به الگوریتم موازی خارج شود، رفتار معمول `par` فراخوانی `std::terminate` است.

به همین دلیل، بهتر است خطاهای قابل پیش‌بینی را در داخل عملیات پردازشی شناسایی و به شکلی غیرپرتاب‌کننده ثبت کنیم.

### **مفهوم Cancellation در Parallel Algorithms**

یکی از موضوعاتی که باید در مورد Parallel Algorithms به آن توجه کنیم، تفاوت بین توقف زودهنگام و Cancellation است.

در بسیاری از الگوریتم‌های ترتیبی، امکان توقف پردازش به محض پیدا کردن نتیجه وجود دارد.

برای مثال، الگوریتم `find` پس از پیدا کردن عنصر موردنظر می‌تواند جست‌وجو را متوقف کند.

اما در اجرای موازی، ممکن است چند Worker هم‌زمان در حال پردازش بخش‌های مختلف داده باشند.

در نتیجه، وقتی یک Worker نتیجه موردنظر را پیدا می‌کند، ممکن است Workerهای دیگر نیز مشغول اجرای عملیات باشند.

استاندارد Parallel Range Algorithms یک API عمومی برای Cancellation دستی، مانند یک Cancellation Token قابل ارسال به الگوریتم، معرفی نمی‌کند.

بنابراین نباید فرض کنیم که پیدا شدن نتیجه توسط یک Worker الزاماً باعث توقف فوری تمام عملیات موازی می‌شود.

همچنین باید میان دو مفهوم تفاوت قائل شویم:

- **Early Termination:** توقف الگوریتم در شرایطی که معنای خود الگوریتم اجازه می‌دهد.
- **Cancellation:** درخواست صریح برای لغو عملیات در حال اجرا.

این دو مفهوم یکسان نیستند.

برای طراحی عملیات موازی که نیازمند Cancellation واقعی هستند، باید از سازوکارهای مناسب دیگری مانند مدل‌های مبتنی بر `std::jthread`، `std::stop_token` یا قابلیت‌های مرتبط با Senders و Receivers استفاده کرد.

### **Forward Progress و Unsequenced Execution**

یکی دیگر از موضوعات مهم، Forward Progress است.

در الگوریتم‌های موازی، برنامه‌نویس باید بداند که اجرای عملیات توسط چند Worker لزوماً با ترتیب مشخصی انجام نمی‌شود.

برای مثال:

```cpp
std::ranges::for_each(
    std::execution::par,
    values,
    [](int& value) {
        process(value);
    }
);
```

نباید فرض کنیم که عناصر حتماً از ابتدا تا انتها و به ترتیب پردازش می‌شوند.

همچنین نباید فرض کنیم که هر عنصر الزاماً روی یک Thread مشخص پردازش خواهد شد.

در مورد `unseq` و `par_unseq` محدودیت‌های بیشتری وجود دارد.

به‌خصوص در `par_unseq`، عملیات ممکن است به شکل Unsequenced و در برخی پیاده‌سازی‌ها به کمک Vectorization انجام شوند.

به همین دلیل، عملیات زیر می‌توانند مشکل‌ساز باشند:

- استفاده از Mutex و Blocking Synchronization در عملیات Unsequenced
- انتظار برای پایان کار Thread دیگر
- وابستگی به ترتیب اجرای عناصر
- استفاده از متغیرهای مشترک بدون Synchronization مناسب
- اجرای عملیات غیرقابل‌تکرار یا وابسته به وضعیت مشترک

برای مثال، کد زیر برای اجرای موازی طراحی مناسبی ندارد:

```cpp
#include <algorithm>
#include <execution>
#include <vector>

int main() {
    std::vector<int> values(1000);

    int counter = 0;

    std::for_each(
        std::execution::par,
        values.begin(),
        values.end(),
        [&](int&) {
            ++counter;
        }
    );
}
```

در این مثال، چند Worker ممکن است هم‌زمان مقدار `counter` را تغییر دهند.

این موضوع باعث Data Race و Undefined Behavior می‌شود.

یک راهکار ساده استفاده از Atomic است:

```cpp
#include <algorithm>
#include <atomic>
#include <execution>
#include <vector>

int main() {
    std::vector<int> values(1000);

    std::atomic<int> counter = 0;

    std::for_each(
        std::execution::par,
        values.begin(),
        values.end(),
        [&](int&) {
            counter.fetch_add(1, std::memory_order_relaxed);
        }
    );
}
```

با این حال، Atomic بودن عملیات به معنای بهینه بودن آن نیست.

اگر تعداد زیادی Worker دائماً یک Atomic مشترک را تغییر دهند، ممکن است Contention ایجاد شود و عملکرد برنامه کاهش پیدا کند.

در بسیاری از موارد، بهتر است هر Worker نتیجه محلی خودش را محاسبه کند و در پایان نتایج با هم ترکیب شوند.

## **اصلاحات Algorithm Function Objects در ++C26**

### **مفهوم Niebloids در Ranges**

در ++C20، الگوریتم‌های موجود در Namespace مربوط به `std::ranges` ویژگی خاصی در Name Lookup دارند.

برای مثال:

```cpp
using namespace std::ranges;

std::vector<int> values{1, 2, 3};

find(
    values.begin(),
    values.end(),
    2
);
```

در این مثال، فراخوانی `find` به `std::ranges::find` منتهی می‌شود، نه `std::find`.

این رفتار به دلیل محدودیت خاصی در Argument-Dependent Lookup یا ADL تعریف شده است.

در واقع، موجودیت‌های مربوط به الگوریتم‌های Ranges:

- توسط ADL پیدا نمی‌شوند.
- در صورت پیدا شدن از طریق Unqualified Name Lookup، مانع انجام ADL برای همان فراخوانی می‌شوند.

به این موجودیت‌ها در ادبیات ++C اصطلاحاً **Niebloids** گفته می‌شد.

نکته جالب این است که Niebloids از نظر پیاده‌سازی در کامپایلرهای مطرح، معمولاً Function Object هستند؛ اما متن استاندارد قبلی آن‌ها را به شکل خاصی از Function Template توصیف می‌کرد.

این تفاوت باعث ایجاد ابهام‌هایی در مشخصات استاندارد شده بود.

### **پیشنهاد P3136R1 و معرفی Algorithm Function Objects**

پیشنهاد [P3136R1 – Retiring niebloids](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3136r1.html?utm_source=chatgpt.com) با هدف اصلاح همین وضعیت ارائه شد.

این پیشنهاد به‌جای ادامه استفاده از اصطلاح Niebloid، رفتار این موجودیت‌ها را به‌صورت رسمی تحت عنوان **Algorithm Function Objects** تعریف می‌کند.

در این طراحی، Algorithm Function Object نوعی Customization Point Object یا CPO است که به‌وسیله یک یا چند Function Template مشخص می‌شود.

به عبارت دیگر، نامی که برنامه‌نویس برای فراخوانی الگوریتم استفاده می‌کند، در واقع نام یک Function Object است.

برای مثال:

```cpp
auto operation = std::ranges::find;

std::vector<int> values{10, 20, 30};

auto result = operation(
    values,
    20
);
```

در این مثال، نام `std::ranges::find` به یک Function Object اشاره می‌کند که می‌توان آن را به یک متغیر نسبت داد و سپس فراخوانی کرد.

این موضوع با تصور سنتی از Function Template که مستقیماً به‌عنوان یک تابع Template استفاده می‌شود، تفاوت دارد.

### **مزایای Function Object بودن الگوریتم‌ها**

یکی از مشکلات طراحی قبلی این بود که بعضی از الگوریتم‌های Ranges از نظر استاندارد به‌اندازه کافی شبیه Function Objectهای معمولی توصیف نشده بودند.

برای مثال، استفاده مستقیم از آن‌ها در بعضی Contextها ممکن بود با محدودیت‌های پیاده‌سازی مواجه شود.

به کد زیر توجه کنید:

```cpp
#include <functional>
#include <ranges>
#include <vector>

int main() {
    auto transform1 =
        std::views::transform(std::ranges::size);

    auto transform2 =
        std::views::transform(std::ranges::distance);

    auto transform3 =
        std::views::transform(
            std::ref(std::ranges::distance)
        );
}
```

ایده این است که بتوانیم الگوریتم‌ها و عملیات Ranges را مانند سایر Callable Objectها در Pipelineهای مبتنی بر Views استفاده کنیم.

با رسمی شدن Function Object بودن این الگوریتم‌ها، رفتار Copyability و استفاده از آن‌ها در Contextهای مختلف نیز با طراحی واقعی پیاده‌سازی‌های رایج هماهنگ‌تر می‌شود.

### **ارتباط با Customization Point Object**

در طراحی Standard Library باید بین Function Object و Customization Point Object تفاوت قائل شویم.

هر Function Object الزاماً یک Customization Point Object نیست.

اما طبق P3136R1، Algorithm Function Object به‌عنوان یک CPO تعریف می‌شود.

این موضوع به معنای آن نیست که الگوریتم‌های Ranges به‌صورت خودکار از طریق ADL قابل سفارشی‌سازی می‌شوند.

در حقیقت، رفتار عدم مشارکت در ADL همچنان حفظ می‌شود.

بنابراین نباید تصور کنیم که با این تغییر، امکان تعریف یک نسخه اختصاصی از `std::ranges::find` در Namespace مربوط به Typeهای کاربر فراهم شده است.

همچنین P3136R1 را نباید با تغییرات مربوط به Execution Policyها اشتباه گرفت.

این پیشنهاد بیشتر به Formal Specification و نحوه توصیف موجودیت‌های الگوریتمی مربوط است، نه معرفی یک سیستم جدید برای Parallel Execution.

## **مثال‌های کاربردی و ترکیب قابلیت‌های جدید**

### **پردازش موازی با Ranges و Views**

یکی از مهم‌ترین مزایای ترکیب Ranges و Parallel Algorithms، امکان پردازش مستقیم Viewها بدون نیاز به تبدیل آن‌ها به Containerهای جدید است.

برای مثال، فرض کنید یک مجموعه بزرگ از اعداد داریم و فقط می‌خواهیم اعداد زوج را پردازش کنیم.

در روش معمول، ممکن است ابتدا عناصر موردنظر را در یک Container جدید ذخیره کنیم و سپس الگوریتم موازی را روی آن اجرا کنیم.

اما با استفاده از Views می‌توانیم یک Pipeline ایجاد کنیم:

```cpp
#include <algorithm>
#include <execution>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values(1'000'000);

    auto evenNumbers =
        values
        | std::views::filter([](int value) {
              return value % 2 == 0;
          });

    std::ranges::for_each(
        std::execution::par,
        evenNumbers,
        [](int& value) {
            value *= 2;
        }
    );
}
```

در این مثال، `evenNumbers` یک Filter View است.

اما نکته مهمی وجود دارد:

**این مثال به شکل فعلی با محدودیت‌های Parallel Range Algorithms استاندارد سازگار نیست.**

دلیل آن است که `filter_view` لزوماً یک Random Access Range نیست.

این مثال برای نشان دادن ترکیب مفهومی Views و Parallel Algorithms مفید است، اما برای اجرای واقعی باید View مورد استفاده الزامات Random Access و Sized بودن را برآورده کند.

برای مثال، می‌توانیم از `std::views::iota` با مرز مشخص استفاده کنیم:

```cpp
#include <algorithm>
#include <execution>
#include <ranges>
#include <span>
#include <vector>

int main() {
    std::vector<int> values(1'000'000, 10);

    std::span<int> data = values;

    auto indices =
        std::views::iota(
            std::size_t{0},
            data.size()
        );

    std::ranges::for_each(
        std::execution::par,
        indices,
        [&data](std::size_t index) {
            data[index] *= 2;
        }
    );
}
```

در این مثال:

- `std::views::iota` یک Range با مرز مشخص ایجاد می‌کند.
- Range حاصل دارای Random Access و Sized است.
- هر عملیات روی یک Index مستقل انجام می‌شود.
- هر Worker می‌تواند بخش متفاوتی از آرایه را پردازش کند.

این الگو برای پردازش موازی داده‌های موجود در `std::vector` و `std::span` کاربرد زیادی دارد.

### **پردازش موازی Matrix Transpose**

یکی از مثال‌های جالب مطرح‌شده در P3179R9، استفاده از Parallel Range Algorithms برای Transpose کردن ماتریس است.

فرض کنید ماتریسی با ابعاد \\(N \times M\\) داریم.

هدف ما تولید ماتریسی با ابعاد \\(M \times N\\) است.

رابطه اصلی به شکل زیر خواهد بود:

\\[ B[j][i] = A[i][j] \\]

برای این کار می‌توانیم از `std::mdspan` و `std::views::cartesian_product` استفاده کنیم.

```cpp
#include <algorithm>
#include <execution>
#include <mdspan>
#include <ranges>
#include <tuple>

template<typename T>
void transpose(
    std::mdspan<T, std::dextents<std::size_t, 2>> input,
    std::mdspan<T, std::dextents<std::size_t, 2>> output
) {
    auto indices = std::views::cartesian_product(
        std::views::iota(
            std::size_t{0},
            input.extent(0)
        ),
        std::views::iota(
            std::size_t{0},
            input.extent(1)
        )
    );

    std::ranges::for_each(
        std::execution::par,
        indices,
        [&](auto index) {
            auto [i, j] = index;

            output[j, i] = input[i, j];
        }
    );
}
```

در این مثال:

- `std::mdspan` برای نمایش ماتریس استفاده شده است.
- `std::views::iota` محدوده Indexها را تولید می‌کند.
- `std::views::cartesian_product` ترکیب تمام زوج‌های ممکن از Indexها را ایجاد می‌کند.
- `std::ranges::for_each` با Execution Policy موازی، عملیات Transpose را انجام می‌دهد.

نکته مهم این است که برای جلوگیری از Data Race، هر زوج `(i, j)` باید به یک موقعیت خروجی مستقل نگاشت شود.

در این مثال، هر عنصر خروجی فقط توسط یک عملیات نوشته می‌شود؛ بنابراین در صورت معتبر بودن Layout و عدم وجود Aliasing مشکل‌ساز، عملیات نوشتن مستقل خواهند بود.

همچنین در یک پیاده‌سازی واقعی باید به Cache Locality توجه کرد. موازی کردن عملیات Transpose الزاماً به معنای دستیابی به حداکثر Performance نیست؛ زیرا الگوی دسترسی به حافظه می‌تواند باعث Cache Miss شود.

### **ترکیب Transform و Reduce**

یکی از کاربردهای مهم Parallel Algorithms، انجام عملیات Map و سپس Reduce روی داده‌هاست.

فرض کنید می‌خواهیم مجموع مربع عناصر یک آرایه را محاسبه کنیم:

\\[ Result = \sum\_{i=0}^{n-1} x_i^2 \\]

یک روش این است که ابتدا با `transform` تمام عناصر را مربع کنیم و سپس با `reduce` مجموع آن‌ها را به دست آوریم.

در ++C26 می‌توانیم از Parallel Range Algorithms برای مرحله Transform و از Parallel Numeric Algorithms موجود در ++C17 برای مرحله Reduce استفاده کنیم.

```cpp
#include <algorithm>
#include <execution>
#include <numeric>
#include <vector>

int main() {
    std::vector<int> input(1'000'000, 5);
    std::vector<int> transformed(input.size());

    std::ranges::transform(
        std::execution::par,
        input,
        transformed,
        [](int value) {
            return value * value;
        }
    );

    int result = std::reduce(
        std::execution::par,
        transformed.begin(),
        transformed.end(),
        0
    );
}
```

در این مثال، دو مرحله پردازش موازی داریم:

- مرحله اول: تبدیل هر عنصر به مربع خودش.
- مرحله دوم: جمع کردن عناصر تبدیل‌شده.

البته این مثال برای نمایش ترکیب APIهاست و برای داده‌های بزرگ، ایجاد یک Container واسط ممکن است هزینه حافظه و Cache اضافی داشته باشد.

همچنین باید توجه کرد که P3179R9 به‌خودی‌خود الگوریتم `std::ranges::reduce` را معرفی نمی‌کند. الگوریتم `std::reduce` موجود از ++C17 است و در این مثال همچنان از API کلاسیک آن استفاده شده است.

در صورت نیاز به Performance بیشتر، می‌توان از `std::transform_reduce` با Execution Policy استفاده کرد تا Transform و Reduce در یک عملیات ترکیب شوند.

```cpp
#include <execution>
#include <numeric>
#include <vector>

int main() {
    std::vector<int> values(1'000'000, 5);

    int result = std::transform_reduce(
        std::execution::par,
        values.begin(),
        values.end(),
        0,
        std::plus<>{},
        [](int value) {
            return value * value;
        }
    );
}
```

این روش می‌تواند از ایجاد Container واسط جلوگیری کند و فرصت بهینه‌سازی بیشتری در اختیار پیاده‌سازی قرار دهد.

نکته مهم اینکه در عملیات Reduce موازی، ترتیب ترکیب نتایج ممکن است متفاوت باشد؛ بنابراین برای محاسبات Floating-point نباید انتظار داشت نتیجه همیشه دقیقاً برابر با جمع ترتیبی باشد.

## **بررسی Performance و Benchmarking**

### **آیا Parallel Algorithms همیشه سریع‌تر هستند؟**

خیر.

استفاده از Parallel Execution به‌تنهایی تضمین‌کننده افزایش سرعت نیست.

برای مثال، اگر یک آرایه فقط شامل 100 عنصر باشد، هزینه تقسیم کار، هماهنگی Workerها و ترکیب نتایج ممکن است بیشتر از هزینه اجرای ترتیبی الگوریتم باشد.

به همین دلیل، Parallel Algorithms بیشتر برای پردازش‌های بزرگ و عملیات دارای هزینه محاسباتی قابل‌توجه مناسب هستند.

عوامل مهم مؤثر بر Performance عبارت‌اند از:

- تعداد عناصر ورودی
- پیچیدگی محاسباتی عملیات روی هر عنصر
- تعداد هسته‌های پردازنده
- هزینه ایجاد و مدیریت Taskها
- Cache Locality
- Memory Bandwidth
- میزان Contention
- قابلیت Vectorization
- هزینه تقسیم و ترکیب نتایج

### **مقایسه اجرای ترتیبی و موازی**

برای Benchmark می‌توانیم یک عملیات مشخص را در دو حالت اجرا کنیم.

```cpp
#include <algorithm>
#include <chrono>
#include <execution>
#include <iostream>
#include <numeric>
#include <vector>

int main() {
    std::vector<double> values(10'000'000);

    std::iota(
        values.begin(),
        values.end(),
        1.0
    );

    auto operation = [](double value) {
        return value * value + value / 3.0;
    };

    auto start = std::chrono::steady_clock::now();

    double serialResult = std::transform_reduce(
        std::execution::seq,
        values.begin(),
        values.end(),
        0.0,
        std::plus<>{},
        operation
    );

    auto serialEnd = std::chrono::steady_clock::now();

    double parallelResult = std::transform_reduce(
        std::execution::par,
        values.begin(),
        values.end(),
        0.0,
        std::plus<>{},
        operation
    );

    auto parallelEnd = std::chrono::steady_clock::now();

    auto serialTime =
        std::chrono::duration<double, std::milli>(
            serialEnd - start
        ).count();

    auto parallelTime =
        std::chrono::duration<double, std::milli>(
            parallelEnd - serialEnd
        ).count();

    std::cout << "Serial: " << serialTime << " ms\n";
    std::cout << "Parallel: " << parallelTime << " ms\n";

    std::cout << "Serial result: " << serialResult << '\n';
    std::cout << "Parallel result: " << parallelResult << '\n';
}
```

این مثال صرفاً یک Benchmark اولیه است و برای مقایسه علمی Performance کافی نیست.

برای Benchmark معتبرتر باید موارد زیر رعایت شوند:

- اجرای چندباره هر آزمایش
- گرم کردن Cache و Runtime
- جلوگیری از تأثیر بهینه‌سازی‌های غیرمرتبط کامپایلر
- استفاده از داده‌های یکسان
- مقایسه نتایج محاسباتی
- بررسی مصرف حافظه
- ثبت تعداد Threadهای استفاده‌شده در صورت امکان
- بررسی Performance در اندازه‌های مختلف داده

همچنین باید توجه کرد که `std::execution::par` ممکن است در یک پیاده‌سازی به‌صورت ترتیبی اجرا شود یا از Backendهای متفاوتی برای Parallel Execution استفاده کند.

بنابراین نتیجه Benchmark در یک Compiler یا Standard Library را نباید به سایر پیاده‌سازی‌ها تعمیم داد.

### **جلوگیری از Data Race و False Sharing**

یکی از اشتباهات رایج در طراحی عملیات موازی این است که برنامه‌نویس تنها به مستقل بودن عملیات منطقی توجه می‌کند و رفتار حافظه را نادیده می‌گیرد.

برای مثال، اگر دو Worker در حال تغییر دو متغیر مستقل باشند، ممکن است از نظر Data Race مشکلی وجود نداشته باشد؛ اما اگر این متغیرها در یک Cache Line قرار گرفته باشند، False Sharing می‌تواند باعث افت Performance شود.

همچنین باید به Containerهایی مانند `std::vector<bool>` توجه ویژه‌ای داشت.

این Container به دلیل استفاده از Packed Bits، رفتار متفاوتی نسبت به سایر `std::vector`ها دارد.

در نتیجه، نوشتن هم‌زمان در دو عنصر منطقی متفاوت آن الزاماً به معنای دسترسی به حافظه مستقل نیست و می‌تواند موجب Data Race شود.

برای پردازش موازی بهتر است از ساختارهایی استفاده کنیم که هر Worker بتواند روی بخش مستقلی از حافظه کار کند.

## **محدودیت‌ها و اشتباهات رایج**

### **تصور اجرای تضمین‌شده موازی**

استفاده از `std::execution::par` تضمین نمی‌کند که الگوریتم حتماً روی تمام هسته‌های CPU اجرا شود.

این Policy تنها امکان Parallel Execution را در اختیار پیاده‌سازی قرار می‌دهد.

### **استفاده از Range نامناسب**

هر Viewای برای Parallel Range Algorithms مناسب نیست.

برای مثال، `std::views::filter` لزوماً Random Access نیست.

بنابراین قبل از استفاده از Execution Policy باید Constraintهای الگوریتم را بررسی کنیم.

### **فرض ترتیب اجرای عناصر**

در اجرای موازی نباید به ترتیب فراخوانی Callableها وابسته باشیم.

اگر الگوریتم برای درست کار کردن به ترتیب مشخصی نیاز دارد، باید طراحی آن را بازنگری کنیم یا از اجرای ترتیبی استفاده کنیم.

### **استفاده از Shared Mutable State**

تغییر هم‌زمان یک متغیر مشترک بدون Synchronization مناسب، می‌تواند Data Race ایجاد کند.

حتی استفاده از Atomic نیز همیشه بهترین راهکار Performance نیست.

### **استفاده از Parallel Execution برای داده‌های کوچک**

در بسیاری از موارد، هزینه مدیریت اجرای موازی بیشتر از سود حاصل از آن است.

به همین دلیل بهتر است بر اساس Benchmark تصمیم بگیریم.

### **فرض وجود Cancellation API**

Parallel Range Algorithms یک API عمومی برای لغو فوری عملیات در حال اجرا معرفی نمی‌کنند.

اگر معماری برنامه نیازمند Cancellation و مدیریت چرخه عمر عملیات است، باید از سازوکارهای مناسب دیگری استفاده کنیم.

## **جمع‌بندی تغییرات و پیشنهادهای WG21**

تغییرات مورد بررسی در این مقاله از چند پیشنهاد مستقل WG21 شکل گرفته‌اند که هرکدام بخشی از تجربه استفاده از الگوریتم‌های استاندارد را بهبود می‌دهند.

| پیشنهاد | موضوع اصلی                                     | هدف                                                        |
| ------- | ---------------------------------------------- | ---------------------------------------------------------- |
| P2248R8 | List-initialization                            | امکان استفاده از Braced Initializer در آرگومان الگوریتم‌ها |
| P3217R0 | `ranges::find_last`                            | تکمیل تغییرات List-initialization                          |
| P3179R9 | Parallel Range Algorithms                      | اضافه کردن Execution Policy به الگوریتم‌های Ranges         |
| P3709R2 | `ranges::rotate_copy` و `ranges::reverse_copy` | اصلاح Return Type الگوریتم‌های موازی                       |
| P3136R1 | Algorithm Function Objects                     | رسمی کردن رفتار Function Objectهای الگوریتمی               |
| P3787R2 | `uninitialized_fill`                           | تکمیل پشتیبانی از List-initialization                      |

### **مهم‌ترین دستاوردهای این تغییرات**

- استفاده از Braced Initializer در الگوریتم‌های بیشتری از Standard Library امکان‌پذیر می‌شود.
- نیاز به نوشتن صریح نوع در بسیاری از فراخوانی‌های الگوریتم‌ها کاهش پیدا می‌کند.
- الگوریتم‌های Ranges می‌توانند از Execution Policyهای استاندارد استفاده کنند.
- ترکیب Ranges، Views و Parallel Execution ساده‌تر می‌شود.
- محدودیت‌های Random Access و Sized Range برای اجرای موازی مشخص می‌شوند.
- مدیریت خروجی‌های دارای ظرفیت محدود در الگوریتم‌های موازی ساختار مشخص‌تری پیدا می‌کند.
- رفتار Function Objectهای الگوریتمی در متن استاندارد شفاف‌تر می‌شود.

در مجموع، این تغییرات را می‌توان گامی در جهت یکپارچه‌تر شدن طراحی Standard Library دانست؛ به‌خصوص برای برنامه‌هایی که با حجم زیادی از داده‌ها و پردازش‌های موازی سروکار دارند.

## **منابع و مستندات WG21**

برای مطالعه جزئیات فنی و متن رسمی پیشنهادها، منابع زیر قابل استفاده هستند:

- [P2248R8 – Enabling list-initialization for algorithms](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2248r8.html?utm_source=chatgpt.com)
- [P3217R0 – Adjoints to Enabling list-initialization for algorithms: find_last](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3217r0.html?utm_source=chatgpt.com)
- [P3179R9 – C++ parallel range algorithms](https://www.open-std.org/JTC1/SC22/WG21/docs/papers/2025/p3179r9.html?utm_source=chatgpt.com)
- [P3709R2 – Reconsider parallel ranges::rotate_copy and ranges::reverse_copy](https://www.open-std.org/JTC1/SC22/WG21/docs/papers/2025/p3709r2.html?utm_source=chatgpt.com)
- [P3136R1 – Retiring niebloids](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3136r1.html?utm_source=chatgpt.com)
- [P3787R2 – Adjoints to Enabling list-initialization for algorithms: uninitialized_fill](https://open-std.org/JTC1/SC22/WG21/docs/papers/2026/p3787r2.html?utm_source=chatgpt.com)

برای بررسی وضعیت پشتیبانی کامپایلرها و کتابخانه‌های استاندارد نیز می‌توانید از منابع زیر استفاده کنید:

- [C++ Draft](https://eel.is/c++draft/?utm_source=chatgpt.com)
- [C++ Reference – Algorithms](https://en.cppreference.com/w/cpp/algorithm.html?utm_source=chatgpt.com)
- [C++ Reference – Execution Policies](https://en.cppreference.com/w/cpp/algorithm/execution_policy_tag.html?utm_source=chatgpt.com)

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>