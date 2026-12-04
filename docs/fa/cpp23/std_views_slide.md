<div align="center">

[🇺🇸 English](../../en/cpp23/std_views_slide.md) | [🇮🇷 فارسی](./std_views_slide.md)

</div>

---

# معرفی جامع `std::views::slide` در ++23C

قابلیت `std::views::slide` یکی از آداپتورهای جدید کتابخانه استاندارد `ranges` در استاندارد ++23C است که برای پیمایش و پردازش پنجره‌های لغزان (Sliding Windows) با طول ثابت روی یک بازه از داده‌ها طراحی شده است. این ابزار به برنامه‌نویسان اجازه می‌دهد بدون نیاز به تخصیص حافظه اضافی یا نوشتن حلقه‌های پیچیده و مستعد خطا با اندیس‌گذاری دستی، زیربازه‌های هم‌پوشان (Overlapping Subranges) را به صورت تنبل (Lazy) تولید و مصرف کنند.

## چرا `std::views::slide` به وجود آمد و چه مشکلی را حل می‌کند؟

پیش از معرفی ++23C و کتابخانه `std::ranges` در ++20C، پیاده‌سازی الگوریتم‌های مبتنی بر پنجره لغزان—مانند محاسبه میانگین متحرک (Moving Average)، تشخیص الگوهای متوالی در داده‌های سری زمانی، محاسبه مشتق‌های عددی یا پردازش سیگنال—مستلزم مدیریت دستی تکرارگرها (Iterators) یا اندیس‌های آرایه بود.

رویکردهای سنتی با چالش‌های متعددی روبه‌رو بودند:

* **خطاهای مرزی (Off-by-one Errors):** محاسبه شرط پایان حلقه در هنگام بررسی $N$ عنصر متوالی اغلب منجر به دسترسی خارج از محدوده (Out-of-bounds Access) یا از دست رفتن آخرین پنجره می‌شد.
* **عدم پشتیبانی یکنواخت از انواع کانتینرها:** نوشتن یک الگوریتم جنریک که هم روی `std::vector` (دارای Random Access Iterator) و هم روی `std::list` یا جریان‌های ورودی (Forward Iterators) بدون سربار اضافه کار کند، نیازمند پیاده‌سازی‌های مجزا یا پیچیدگی زیاد بود.
* **نبود ترکیب‌پذیری (Composability):** ترکیب کردن عملیات پنجره لغزان با سایر فیلترها و تبدیل‌ها (مانند فیلتر کردن داده‌ها قبل از پنجره‌بندی یا تبدیل خروجی هر پنجره) بدون ایجاد کانتینرهای میانی و تخصیص حافظه در هیپ (Heap Allocation) دشوار بود.

آداپتور `std::views::slide` این مشکلات را با ارائه یک نمای تنبل، ایمن و قابل ترکیب در خط لوله‌های `std::ranges` حل می‌کند.

## نحو و ساختار استاندارد `std::views::slide`

در کتابخانه استاندارد ++23C، این قابلیت در هدر `<ranges>` و فضای نام `std::ranges::views` (با نام مستعار `std::views`) تعریف شده است. همچنین کلاس نمای متناظر آن `std::ranges::slide_view` نام دارد.

### امضای تابع و قالب کلاس

ساختار کلی `std::views::slide` به صورت یک شیء آداپتور بازه (Range Adaptor Object) است که یک پارامتر صحیح به عنوان اندازه پنجره دریافت می‌کند:

```cpp
#include <ranges>

namespace std::ranges {
    template<forward_range V>
        requires view<V>
    class slide_view : public view_interface<slide_view<V>> {
        // ...
    };

    namespace views {
        inline constexpr /* unspecified */ slide = /* unspecified */;
    }
}

```

### نحوه فراخوانی

روش‌های فراخوانی `std::views::slide` در کدهای ++23C به دو شکل مستقیم و استفاده از عملگر لوله (`|`) انجام می‌شود:

```cpp
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> numbers = {10, 20, 30, 40, 50};

    // Method 1: Using pipe operator (idiomatic ranges style)
    auto windows_pipe = numbers | std::views::slide(3);

    // Method 2: Direct call as a function object
    auto windows_direct = std::views::slide(numbers, 3);

    for (auto window : windows_pipe) {
        for (int val : window) {
            std::cout << val << ' ';
        }
        std::cout << '\n';
    }
}

```

خروجی برنامه بالا پنجره‌های سه‌تایی متوالی و هم‌پوشان را نمایش می‌دهد:

```text
10 20 30 
20 30 40 
30 40 50 

```

### ماکروی بررسی ویژگی (Feature-Test Macro)

برای بررسی پشتیبانی کامپایلر و کتابخانه استاندارد از این قابلیت در زمان کامپایل، استاندارد ++23C ماکروی `__cpp_lib_ranges_slide` را تعریف کرده است:

```cpp
#include <version>

#if defined(__cpp_lib_ranges_slide) && __cpp_lib_ranges_slide >= 202202L
    // std::views::slide is supported
#endif

```

## نحوه عملکرد داخلی و ویژگی‌های کانسپت‌ها (Concepts)

درک معماری داخلی `std::ranges::slide_view` برای نوشتن کدهای بهینه و جلوگیری از خطاهای کامپایل ضروری است.

### الزامات بازه ورودی

برخلاف برخی نماها که روی `std::ranges::input_range` کار می‌کنند، `slide_view` نیازمند این است که بازه ورودی حداقل مدل `std::ranges::forward_range` باشد. دلیل این محدودیت روشن است: برای تولید پنجره‌های هم‌پوشان، تکرارگرها باید بتوانند بدون از دست دادن وضعیت قبلی بازه، چندین بار از روی عناصر مشترک عبور کنند؛ قابلیتی که در `input_range` (مانند `std::istream_view`) وجود ندارد.

### ویژگی‌های بازه خروجی

نوع `slide_view<V>` بسته به ویژگی‌های بازه اصلی `V`، کانسپت‌های مختلفی را مدل می‌کند:

* **سطح پیمایش (Iterator Category):** اگر `V` از نوع `random_access_range` باشد، `slide_view<V>` نیز یک `random_access_range` خواهد بود. اگر `V` از نوع `bidirectional_range` باشد، نمای حاصل نیز دوسویه خواهد بود؛ در غیر این صورت، به صورت `forward_range` عمل می‌کند.
* **قابلیت اندازه‌گیری (`sized_range`):** اگر بازه ورودی `sized_range` باشد، `slide_view` نیز `sized_range` است و تابع `()size` آن در زمان ثابت $O(1)$ تعداد پنجره‌ها را محاسبه می‌کند. فرمول تعداد پنجره‌ها برای بازه‌ای با اندازه $S$ و پنجره‌ای به طول $N$ برابر است با:

$$\text{Count} = \begin{cases} S - N + 1 & \text{if } S \ge N \\ 0 & \text{if } S < N \end{cases}$$


* **بازه مشترک (`common_range`):** در صورتی که `V` یک `common_range` باشد (یا ترکیبی از `bidirectional_range` و `sized_range` باشد)، `slide_view<V>` نیز `common_range` خواهد بود و می‌توان از آن مستقیماً در الگوریتم‌های کلاسیک کتابخانه استاندارد که به جفت تکرارگر هم‌نوع نیاز دارند استفاده کرد.
* **دسترسی ثابت (`const-iterable`):** اگر بازه پایه `V` به صورت `const` قابل پیمایش باشد و ویژگی‌های لازم (مانند `forward_range` و در صورت نیاز `sized_range`) را حفظ کند، `const slide_view<V>` نیز قابل پیمایش است.

### نوع عناصر هر پنجره

هر عنصر که با ارجاع‌دهی (Dereferencing) به تکرارگر `slide_view` به دست می‌آید، یک کانتینر جدید نیست، بلکه خود یک بازه سبک‌وزن (معمولاً `std::ranges::subrange` یا یک نمای داخلی بسته به پیاده‌سازی) است که به عناصر اصلی اشاره می‌کند. بنابراین:

* هیچ کپی‌برداری از داده‌ها هنگام ساخت پنجره انجام نمی‌شود.
* تغییر دادن عناصر از طریق پنجره (در صورتی که بازه پایه غیرثابت باشد) مستقیماً عناصر کانتینر اصلی را تغییر می‌دهد.

### بهینه‌سازی حافظه تکرارگرها (Caching)

در پیاده‌سازی استاندارد، برای جلوگیری از پیمایش مجدد عناصر در هر بار افزایش تکرارگر (به‌ویژه زمانی که بازه پایه فقط `forward_range` است و امکان پرش $O(1)$ وجود ندارد)، `slide_view` از تکنیک کش کردن (Caching) داخلی استفاده می‌کند.

اگر بازه پایه `V` مدل `bidirectional_range` نباشد، تکرارگر `slide_view` دو تکرارگر داخلی را نگهداری می‌کند: یکی برای ابتدای پنجره و دیگری برای انتهای پنجره. با هر بار پیشروی (`++it`)، هر دو تکرارگر یک گام به جلو می‌روند تا هزینه پیمایش تمام پنجره‌ها به جای $O(S \times N)$ به $O(S)$ کاهش یابد. این طراحی باعث می‌شود اندازه شیء تکرارگر برای `forward_range`های غیر دوسویه دو برابر تکرارگر پایه باشد.

## مقایسه `std::views::slide` با ابزارهای مشابه در ++23C

کتابخانه `std::ranges` در ++23C چندین ابزار مختلف برای گروه‌بندی و تقسیم داده‌ها ارائه می‌دهد که هر یک کاربرد مشخصی دارند. شناخت تفاوت‌های دقیق آن‌ها مانع از انتخاب نادرست ابزار می‌شود.

| ویژگی | `std::views::slide(N)` | `std::views::chunk(N)` | `std::views::adjacent<N>` | `std::views::stride(N)` |
| --- | --- | --- | --- | --- |
| **هم‌پوشانی عناصر** | دارد (گام حرکت ۱ است) | ندارد (گام حرکت $N$ است) | دارد (گام حرکت ۱ است) | ندارد (فقط هر $N$امین عنصر) |
| **تعیین اندازه پنجره** | زمان اجرا (Runtime) | زمان اجرا (Runtime) | زمان کامپایل (Compile-time) | زمان اجرا (Runtime) |
| **نوع خروجی هر گام** | بازه (`subrange`) | بازه (`subrange`) | تاپل (`std::tuple` از ارجاع‌ها) | یک عنصر تکی |
| **حداقل کانسپت ورودی** | `forward_range` | `input_range` | `forward_range` | `input_range` |
| **رفتار در انتهای بازه** | پنجره‌های کوچک‌تر از $N$ تولید نمی‌شود | آخرین قطعه ممکن است کوچک‌تر از $N$ باشد | پنجره‌های کوچک‌تر از $N$ تولید نمی‌شود | آخرین عنصر در صورت تطابق گام برگردانده می‌شود |

### تفاوت کلیدی بین `slide` و `adjacent`

ابزار `std::views::adjacent<N>` (و نام مستعار آن `std::views::pairwise` برای $N=2$) از نظر منطقی همان کار `std::views::slide(N)` را انجام می‌دهد، اما تفاوت بنیادین آن‌ها در زمان مشخص شدن اندازه پنجره و نوع بازگشتی است:

* در `std::views::adjacent<3>`، عدد `3` یک پارامتر قالب (Template Argument) است و هر عنصر خروجی یک `std::tuple<T&, T&, T&>` است که امکان استفاده از Structured Bindings (`auto [a, b, c]`) را فراهم می‌کند.
* در `std::views::slide(n)`، مقدار `n` یک آرگومان تابع است که می‌تواند در زمان اجرا محاسبه شود و خروجی آن یک بازه قابل پیمایش با حلقه `for` یا الگوریتم‌های `std::ranges` است.

```cpp
#include <ranges>
#include <tuple>
#include <vector>

void compare_slide_and_adjacent() {
    std::vector<int> data = {1, 2, 3, 4};

    // Compile-time window size: yields std::tuple<int&, int&>
    for (auto [first, second] : data | std::views::adjacent<2>) {
        // Direct access to elements via structured bindings
    }

    // Runtime window size: yields a subrange of size 2
    int window_size = 2;
    for (auto window : data | std::views::slide(window_size)) {
        // Access elements as a range
    }
}

```

## کاربردهای عملی و سناریوهای واقعی

استفاده از `std::views::slide` در پروژه‌های واقعی باعث افزایش خوانایی کد و کاهش احتمال خطا در پردازش‌های جریانی و آماری می‌شود.

### محاسبه میانگین متحرک ساده (Simple Moving Average)

در تحلیل داده‌های مالی یا پردازش داده‌های حسگرها (Sensors)، محاسبه میانگین روی یک پنجره با طول پویا بسیار رایج است. با ترکیب `slide` و `std::views::transform`، این عملیات بدون تخصیص حافظه انجام می‌شود:

```cpp
#include <iostream>
#include <numeric>
#include <ranges>
#include <vector>

std::vector<double> compute_sma(const std::vector<double>& prices, std::ptrdiff_t window_size) {
    if (window_size <= 0 || prices.size() < static_cast<std::size_t>(window_size)) {
        return {};
    }

    auto sma_view = prices 
        | std::views::slide(window_size)
        | std::views::transform([window_size](auto window) {
            double sum = std::accumulate(window.begin(), window.end(), 0.0);
            return sum / static_cast<double>(window_size);
        });

    // Materialize the lazy view into a std::vector (C++23 ranges::to)
    return sma_view | std::ranges::to<std::vector>();
}

int main() {
    std::vector<double> sensor_readings = {20.0, 22.0, 24.0, 23.0, 25.0, 27.0};
    auto smoothed = compute_sma(sensor_readings, 3);

    for (double val : smoothed) {
        std::cout << val << ' ';
    }
    // Output: 22 23 24 25
}

```

### بررسی مرتب بودن یا یکنواختی داده‌ها (Monotonicity Check)

برای بررسی اینکه آیا یک دنباله از داده‌ها به صورت اکیداً صعودی است یا خیر، می‌توان هر جفت عنصر متوالی را با `slide(2)` بررسی کرد:

```cpp
#include <algorithm>
#include <iostream>
#include <ranges>
#include <vector>

bool is_strictly_increasing(const std::vector<int>& seq) {
    return std::ranges::all_of(seq | std::views::slide(2), [](auto pair_range) {
        auto it = pair_range.begin();
        int first = *it;
        int second = *std::next(it);
        return first < second;
    });
}

int main() {
    std::vector<int> valid = {1, 4, 7, 12, 19};
    std::vector<int> invalid = {1, 4, 4, 12};

    std::cout << std::boolalpha;
    std::cout << "Valid: " << is_strictly_increasing(valid) << '\n';     // true
    std::cout << "Invalid: " << is_strictly_increasing(invalid) << '\n'; // false
}

```

### جستجوی الگو در بافرهای باینری یا متنی

زمانی که می‌خواهید یک توالی خاص از بایت‌ها را در یک جریان داده بدون کپی کردن بافرها جستجو کنید، `std::views::slide` به همراه `std::ranges::equal` راهکاری بسیار تمیز ارائه می‌دهد:

```cpp
#include <algorithm>
#include <cstdint>
#include <iostream>
#include <ranges>
#include <span>
#include <vector>

std::ptrdiff_t find_packet_header(std::span<const std::uint8_t> buffer, 
                                  std::span<const std::uint8_t> signature) {
    if (signature.empty() || buffer.size() < signature.size()) {
        return -1;
    }

    auto windows = buffer | std::views::slide(static_cast<std::ptrdiff_t>(signature.size()));
    
    for (auto [index, window] : std::views::enumerate(windows)) {
        if (std::ranges::equal(window, signature)) {
            return index;
        }
    }
    return -1;
}

```

## حالات مرزی (Edge Cases) و محدودیت‌ها

آشنایی با رفتار `std::views::slide` در شرایط خاص از بروز رفتارهای تعریف‌نشده (Undefined Behavior) یا باگ‌های منطقی جلوگیری می‌کند.

### اندازه پنجره بزرگ‌تر از اندازه بازه

اگر اندازه بازه ورودی کوچک‌تر از اندازه پنجره $N$ باشد (مثلاً بازه‌ای با ۳ عنصر و پنجره‌ای به اندازه ۵)، نمای حاصل به سادگی خالی خواهد بود (`()empty` برابر با `true` و `()size` برابر با `0` است). هیچ خطایی رخ نمی‌دهد و حلقه پیمایش اجرا نمی‌شود.

### بازه ورودی خالی

اگر بازه ورودی خالی باشد و $N > 0$ باشد، خروجی یک نمای خالی است و برنامه بدون مشکل اجرا می‌شود.

### اندازه پنجره صفر یا منفی (رفتار تعریف‌نشده)

مطابق استاندارد ++23C، پارامتر اندازه پنجره `n` از نوع `range_difference_t<V>` است و **پیش‌شرط (Precondition)** استفاده از `std::views::slide(n)` این است که $n > 0$ باشد. ارسال مقدار `0` یا اعداد منفی به این آداپتور منجر به **رفتار تعریف‌نشده (Undefined Behavior)** می‌شود. کتابخانه استاندارد به صورت خودکار این مقدار را اعتبارسنجی نمی‌کند و پرتاب استثنا (Exception) انجام نمی‌دهد؛ بنابراین اعتبارسنجی ورودی بر عهده برنامه‌نویس است.

### عدم پشتیبانی از `input_range`

همان‌طور که اشاره شد، `std::views::slide` روی بازه‌هایی که فقط تکرارگر ورودی (Single-pass Input Iterators) دارند—مانند `std::ranges::istream_view`—قابل استفاده نیست و کد کامپایل نخواهد شد. برای استفاده از پنجره لغزان روی یک جریان ورودی، ابتدا باید داده‌ها را در یک بافر با قابلیت پیمایش مجدد (مانند `std::vector` یا بافر حلقوی) ذخیره کنید.

## اشتباهات رایج و نکات طراحی (Pitfalls & Best Practices)

در هنگام استفاده حرفه‌ای از `std::views::slide`، رعایت نکات زیر از افت کارایی و بروز خطاهای حافظه جلوگیری می‌کند.

### مراقبت از طول عمر داده‌ها (Dangling References)

مانند تمام نماها در `std::ranges`، شیء `slide_view` مالک داده‌ها نیست و تنها به بازه اصلی ارجاع می‌دهد. اگر یک `slide_view` را از تابعی بازگردانید که روی یک کانتینر محلی ساخته شده است، با اتمام تابع کانتینر نابود شده و نمای بازگشتی به حافظه نامعتبر (Dangling Reference) اشاره خواهد کرد.

```cpp
// DANGEROUS: Returns a view over a destroyed local vector
auto create_bad_view() {
    std::vector<int> local_data = {1, 2, 3, 4};
    return local_data | std::views::slide(2); // Dangling view!
}

```

### مواظب پیچیدگی زمانی در `forward_range`های غیر دوسویه باشید

اگرچه پیمایش خطی یک `slide_view` از ابتدا تا انتها روی یک `std::forward_list` دارای پیچیدگی زمانی $O(S)$ است، اما اگر در داخل بدنه حلقه، عملیات غیرخطی انجام دهید یا به صورت مکرر `()std::ranges::distance` را روی پنجره‌ها فراخوانی کنید (برای بازه‌هایی که `sized_range` نیستند)، هزینه اجرایی به شدت افزایش می‌یابد. هر پنجره در `slide_view` در صورتی که بازه پایه `sized_range` باشد، خود نیز `sized_range` است و `()window.size` در زمان $O(1)$ اجرا می‌شود.

### ترجیح `adjacent` برای اندازه‌های ثابت و کوچک

اگر اندازه پنجره در زمان کامپایل مشخص است و کوچک است (مثلاً ۲، ۳ یا ۴)، استفاده از `std::views::adjacent<N>` معمولاً کد تمیزتری تولید می‌کند؛ زیرا به جای پیمایش یک `subrange` با حلقه داخلی یا `std::next`، به صورت مستقیم از طریق Structured Bindings به تک‌تک عناصر دسترسی خواهید داشت و کامپایلر نیز فرصت‌های بهینه‌سازی بهتری برای باز کردن حلقه‌ها (Loop Unrolling) در اختیار دارد. از `std::views::slide` زمانی استفاده کنید که اندازه پنجره در زمان اجرا تعیین می‌شود یا اندازه پنجره به قدری بزرگ است که پردازش آن به صورت یک بازه منطقی‌تر از یک تاپل است.

### ترکیب بهینه با `std::views::filter`

ترتیب قرارگیری `filter` و `slide` در خط لوله عملیات بسیار مهم است. اگر فیلتر را قبل از `slide` قرار دهید، پنجره‌ها روی عناصر باقی‌مانده تشکیل می‌شوند. اما اگر `filter` را بعد از `slide` قرار دهید، ابتدا تمام پنجره‌های متوالی ساخته می‌شوند و سپس پنجره‌هایی که شرط خاصی را دارند انتخاب می‌گردند. تغییر این ترتیب معنای الگوریتم را کاملاً دگرگون می‌کند و باید با دقت طراحی شود.

## جمع‌بندی

قابلیت `std::views::slide` در استاندارد ++23C ابزاری استاندارد، ایمن و بدون سربار حافظه برای پیاده‌سازی الگوریتم‌های مبتنی بر پنجره لغزان با اندازه پویا است. این آداپتور با پشتیبانی از ترکیب‌پذیری در خط لوله‌های `std::ranges` و حفظ ویژگی‌های پیمایش بازه پایه (مانند دسترسی تصادفی و محاسبه اندازه در زمان ثابت)، نیاز به نوشتن حلقه‌های دستی و مستعد خطا را از بین می‌برد. رعایت پیش‌شرط مثبت بودن اندازه پنجره، توجه به حداقل الزام `forward_range` و انتخاب هوشمندانه بین `slide` و `adjacent`، کلید استفاده مؤثر و حرفه‌ای از این قابلیت در کدهای مدرن ++C است.

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>