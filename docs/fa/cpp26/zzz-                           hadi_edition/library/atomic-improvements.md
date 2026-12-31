<div align="center">

[🇺🇸 English](../../en/cpp26/atomic-improvements.md) | [🇮🇷 فارسی](./atomic-improvements.md)

</div>

---

# **بهبودهای کتابخانه Atomic و Concurrency در ++C26**

## **مقدمه**

کتابخانه `Atomic` یکی از مهم‌ترین بخش‌های استاندارد ++C برای پیاده‌سازی برنامه‌های چندریسمانی (Multithreaded Applications) است. این کتابخانه امکاناتی فراهم می‌کند که چندین Thread بتوانند بدون ایجاد Data Race و با رعایت Memory Ordering به داده‌های مشترک دسترسی داشته باشند.

استاندارد ++C20 با معرفی قابلیت‌هایی مانند `std::atomic_ref` و `atomic::wait/notify` امکانات مهمی به این حوزه اضافه کرد. با این حال، همچنان برخی محدودیت‌ها در عملیات Atomic، بهینه‌سازی‌های سخت‌افزاری، محاسبات Floating-Point و استفاده از Atomic در الگوریتم‌های Parallel وجود داشت.

استاندارد ++C26 مجموعه‌ای از بهبودها را در این زمینه ارائه می‌کند که هدف آن‌ها را می‌توان در چند محور خلاصه کرد:

- اضافه شدن عملیات Atomic برای محاسبه Minimum و Maximum.
- پشتیبانی بهتر از عملیات Atomic روی Floating-Point.
- معرفی Atomic Reduction Operations برای محاسبات موازی با کارایی بالاتر.
- توسعه قابلیت‌های `std::atomic_ref`.
- اضافه شدن پشتیبانی گسترده‌تر از `constexpr` در Atomic.
- اصلاح محدودیت‌های مربوط به cv-qualified types.
- Deprecate شدن `std::memory_order::consume`.
- امکان استفاده مؤثرتر از عملیات Atomic در الگوریتم‌های دارای Execution Policy.

در این مقاله، این تغییرات را از دیدگاه طراحی، Memory Model، پیاده‌سازی و Performance بررسی می‌کنیم.

## **مروری بر تغییرات Atomic در استانداردهای قبلی**

برای درک بهتر قابلیت‌های جدید، ابتدا باید بدانیم کتابخانه Atomic پیش از ++C26 چه امکاناتی داشت.

### **معرفی std::atomic**

کلاس `std::atomic` از ++C11 در دسترس است و امکان انجام عملیات Atomic روی یک متغیر را فراهم می‌کند.

عملیات Atomic به این معناست که یک عملیات از دید سایر Threadها به‌صورت غیرقابل تقسیم (Indivisible) انجام می‌شود.

برای مثال، فرض کنید چند Thread بخواهند یک Counter مشترک را افزایش دهند.

روش معمولی زیر Thread-Safe نیست:

```cpp
int counter = 0;

void increment() {
    ++counter;
}
```

اگر چند Thread به‌صورت هم‌زمان این تابع را اجرا کنند، احتمال Data Race وجود دارد.

راه‌حل استفاده از Atomic است:

```cpp
#include <atomic>

std::atomic<int> counter{0};

void increment() {
    counter.fetch_add(1, std::memory_order_relaxed);
}
```

در این مثال، عملیات افزایش Counter به‌صورت Atomic انجام می‌شود.

### **معرفی عملیات Read-Modify-Write**

یکی از مهم‌ترین قابلیت‌های `std::atomic` عملیات Read-Modify-Write یا RMW است.

این عملیات ابتدا مقدار فعلی متغیر Atomic را در نظر می‌گیرد، سپس تغییر موردنظر را به‌صورت Atomic اعمال می‌کند.

برخی از عملیات موجود پیش از ++C26 عبارت‌اند از:

| عملیات                    | کاربرد                            |
| ------------------------- | --------------------------------- |
| `fetch_add`               | افزایش مقدار                      |
| `fetch_sub`               | کاهش مقدار                        |
| `fetch_and`               | عملیات Bitwise AND                |
| `fetch_or`                | عملیات Bitwise OR                 |
| `fetch_xor`               | عملیات Bitwise XOR                |
| `exchange`                | جایگزینی مقدار                    |
| `compare_exchange_weak`   | مقایسه و جایگزینی                 |
| `compare_exchange_strong` | مقایسه و جایگزینی با رفتار Strong |

نکته مهم این است که توابع `fetch_*` مقدار قبلی متغیر را برمی‌گردانند.

برای مثال:

```cpp
#include <atomic>
#include <iostream>

int main() {
    std::atomic<int> value{10};

    int oldValue = value.fetch_add(5);

    std::cout << oldValue << '\n'; // 10
    std::cout << value.load() << '\n'; // 15
}
```

در این مثال، مقدار قبلی یعنی `10` برگردانده می‌شود و مقدار جدید متغیر برابر `15` خواهد بود.

این رفتار در بسیاری از الگوریتم‌ها ضروری است؛ اما در بعضی الگوریتم‌های موازی، برنامه‌نویس اصلاً به مقدار قبلی نیازی ندارد. یکی از اهداف مهم ++C26 بهینه‌سازی همین سناریو است.

## **عملیات Atomic جدید برای Minimum و Maximum**

یکی از قابلیت‌های مهم ++C26 اضافه شدن عملیات `fetch_min` و `fetch_max` است.

این قابلیت از پیشنهاد استانداردسازی [P0493R5](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/p0493r5.pdf?utm_source=chatgpt.com) سرچشمه می‌گیرد.

### **مشکل روش‌های قبلی**

فرض کنید چند Thread به‌صورت هم‌زمان در حال محاسبه بیشترین مقدار یک مجموعه داده هستند و نتیجه باید در یک متغیر مشترک ذخیره شود.

پیش از ++C26 برای انجام این کار معمولاً باید از `compare_exchange_weak` در یک حلقه استفاده می‌کردیم.

برای مثال:

```cpp
#include <atomic>
#include <algorithm>

void updateMaximum(std::atomic<int>& maximum, int value) {
    int current = maximum.load(std::memory_order_relaxed);

    while (current < value &&
           !maximum.compare_exchange_weak(
               current,
               value,
               std::memory_order_relaxed,
               std::memory_order_relaxed)) {
    }
}
```

این تابع در صورت بزرگ‌تر بودن مقدار جدید، مقدار Maximum را به‌روزرسانی می‌کند.

مشکل این روش آن است که برنامه‌نویس باید منطق Compare-And-Swap را خودش پیاده‌سازی کند.

همچنین در شرایطی که چند Thread به‌صورت هم‌زمان متغیر را تغییر می‌دهند، ممکن است حلقه چندین بار تکرار شود.

### **معرفی fetch_min و fetch_max**

در ++C26 دو عملیات جدید برای این منظور اضافه شده‌اند:

- `fetch_min`
- `fetch_max`

این عملیات به‌ترتیب مقدار کوچک‌تر و بزرگ‌تر را به‌صورت Atomic در متغیر ذخیره می‌کنند.

مثال:

```cpp
#include <atomic>
#include <iostream>

int main() {
    std::atomic<int> minimum{100};
    std::atomic<int> maximum{0};

    minimum.fetch_min(25);
    maximum.fetch_max(75);

    std::cout << minimum.load() << '\n'; // 25
    std::cout << maximum.load() << '\n'; // 75
}
```

در این مثال:

- مقدار `minimum` فقط زمانی تغییر می‌کند که مقدار جدید کوچک‌تر باشد.
- مقدار `maximum` فقط زمانی تغییر می‌کند که مقدار جدید بزرگ‌تر باشد.

نکته مهم این است که هر دو عملیات مقدار قبلی متغیر Atomic را برمی‌گردانند.

### **کاربردهای عملی**

این قابلیت در الگوریتم‌هایی که چند Thread باید یک مقدار حداقل یا حداکثر مشترک را به‌روزرسانی کنند بسیار مفید است.

برخی از کاربردهای مهم عبارت‌اند از:

- محاسبه Minimum و Maximum در مجموعه داده‌های بزرگ.
- نگهداری کمترین زمان پاسخ یک سرویس.
- محاسبه بیشترین امتیاز در یک سیستم امتیازدهی.
- نگهداری بالاترین اولویت یک Job.
- محاسبه Bounds در موتورهای گرافیکی.
- الگوریتم‌های Parallel Search.
- محاسبات High Performance Computing.

### **محدودیت انواع داده**

پیشنهاد P0493R5 عملیات `fetch_min` و `fetch_max` را برای Atomicهای Integral و Pointer مطرح می‌کند.

برای انواع Integral، مقدار جدید با مقدار فعلی مقایسه می‌شود.

برای Pointerها، مقایسه باید با رعایت قواعد مربوط به ترتیب‌دهی Pointerها انجام شود. نباید فرض کرد که مقایسه هر دو Pointer دلخواه، یک Strict Weak Ordering معتبر ایجاد می‌کند.

همچنین نباید این عملیات را با `std::min` و `std::max` به‌عنوان توابع عمومی برای هر نوع داده اشتباه گرفت.

برای انواع سفارشی، همچنان ممکن است به پیاده‌سازی اختصاصی مبتنی بر Compare-And-Swap نیاز داشته باشیم.

## **عملیات Atomic برای Floating-Point**

یکی از موضوعات مهم در توسعه Atomic، پشتیبانی از عملیات Minimum و Maximum برای انواع Floating-Point است.

این موضوع در پیشنهاد [P3008R6](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3008r6?utm_source=chatgpt.com) بررسی شده است.

در نگاه اول ممکن است تصور کنیم که اضافه کردن `fetch_min` و `fetch_max` برای `float` و `double` کار ساده‌ای است.

اما Floating-Point دو ویژگی مهم دارد که طراحی این عملیات را پیچیده می‌کند:

- وجود NaN
- وجود Signed Zero

### **مشکل NaN در مقایسه‌های Floating-Point**

در محاسبات Floating-Point، مقدار NaN به معنای Not a Number است.

یکی از ویژگی‌های مهم NaN این است که مقایسه آن با مقادیر عددی رفتار معمولی ندارد.

برای مثال:

```cpp
#include <cmath>
#include <iostream>

int main() {
    float value = NAN;

    std::cout << (value < 10.0f) << '\n';  // 0
    std::cout << (value > 10.0f) << '\n';  // 0
    std::cout << (value == 10.0f) << '\n'; // 0
}
```

بنابراین نمی‌توان بدون تعیین Semantic دقیق، عملیات Minimum و Maximum را برای Floating-Point تعریف کرد.

### **تفاوت Signed Zero**

در استاندارد IEEE 754 دو مقدار صفر وجود دارد:

- `+0.0`
- `-0.0`

از نظر مقایسه معمولی، این دو مقدار برابر هستند:

```cpp
+0.0 == -0.0
```

اما از نظر نمایش داخلی و برخی عملیات ریاضی یکسان نیستند.

برای مثال:

```cpp
#include <cmath>
#include <iostream>

int main() {
    double positiveZero = +0.0;
    double negativeZero = -0.0;

    std::cout << std::signbit(positiveZero) << '\n'; // 0
    std::cout << std::signbit(negativeZero) << '\n'; // 1
}
```

بنابراین یک عملیات Minimum یا Maximum باید مشخص کند که در برخورد با این دو مقدار چه رفتاری داشته باشد.

### **معرفی عملیات Floating-Point Min/Max در ++C26**

پیشنهاد P3008R6 عملیات زیر را برای Atomicهای Floating-Point معرفی می‌کند:

- `fetch_min`
- `fetch_max`
- `fetch_fminimum`
- `fetch_fmaximum`
- `fetch_fminimum_num`
- `fetch_fmaximum_num`

این عملیات در `std::atomic` و `std::atomic_ref` قابل استفاده هستند.

تفاوت آن‌ها در نحوه برخورد با NaN و Signed Zero است.

### **بررسی fetch_min و fetch_max**

عملیات معمولی `fetch_min` و `fetch_max` برای Floating-Point رفتار مستقلی دارند که نباید آن را معادل `std::min` و `std::max` فرض کرد.

در صورت وجود NaN در ورودی، مشخص نیست که کدام مقدار در Atomic ذخیره خواهد شد؛ مقدار ذخیره‌شده می‌تواند NaN یا مقدار عددی دیگر باشد.

همچنین استاندارد توصیه می‌کند که پیاده‌سازی‌ها `-0` را کوچک‌تر از `+0` در نظر بگیرند.

این رفتار برای الگوریتم‌هایی که به انتخاب دقیق NaN یا Signed Zero وابسته هستند کافی نیست.

### **بررسی fetch_fminimum و fetch_fmaximum**

این دو عملیات با Semantic تعریف‌شده در استاندارد IEEE 754 و توابع متناظر C23 مطابقت دارند.

در این مدل:

- اگر یکی از ورودی‌ها NaN باشد، نتیجه NaN خواهد بود.
- مقدار `-0` در Minimum کوچک‌تر از `+0` در نظر گرفته می‌شود.
- مقدار `+0` در Maximum بزرگ‌تر از `-0` در نظر گرفته می‌شود.

### **بررسی fetch_fminimum_num و fetch_fmaximum_num**

این دو عملیات برای سناریوهایی طراحی شده‌اند که NaN باید مانند Missing Data در نظر گرفته شود.

به این معنا که اگر یک ورودی NaN و ورودی دیگر یک عدد معتبر باشد، مقدار عددی انتخاب می‌شود.

برای مثال:

| ورودی اول | ورودی دوم | fminimum | fminimum_num |
| --------- | --------- | -------- | ------------ |
| 10        | 20        | 10       | 10           |
| NaN       | 20        | NaN      | 20           |
| 20        | NaN       | NaN      | 20           |
| NaN       | NaN       | NaN      | NaN          |

### **مقایسه عملیات Floating-Point**

| عملیات               | رفتار در برابر NaN                    | رفتار Signed Zero  |
| -------------------- | ------------------------------------- | ------------------ |
| `fetch_min`          | نتیجه ذخیره‌شده در حضور NaN مشخص نیست | توصیه به `-0 < +0` |
| `fetch_max`          | نتیجه ذخیره‌شده در حضور NaN مشخص نیست | توصیه به `+0 > -0` |
| `fetch_fminimum`     | انتشار NaN                            | `-0 < +0`          |
| `fetch_fmaximum`     | انتشار NaN                            | `+0 > -0`          |
| `fetch_fminimum_num` | انتخاب عدد معتبر                      | `-0 < +0`          |
| `fetch_fmaximum_num` | انتخاب عدد معتبر                      | `+0 > -0`          |

نکته مهم این است که رفتار Signaling NaN و NaN Payload نیز محدودیت‌های خاص خود را دارند و نباید از این جدول نتیجه گرفت که تمام جزئیات IEEE 754 در تمام پیاده‌سازی‌ها یکسان خواهند بود.

### **مثال استفاده از Atomic Floating-Point**

```cpp
#include <atomic>
#include <iostream>
#include <limits>

int main() {
    std::atomic<double> minimum{100.0};
    std::atomic<double> maximum{0.0};

    minimum.fetch_fminimum(25.5);
    maximum.fetch_fmaximum(75.5);

    std::cout << minimum.load() << '\n';
    std::cout << maximum.load() << '\n';
}
```

در این مثال از `fetch_fminimum` و `fetch_fmaximum` استفاده شده است تا Semantic مربوط به IEEE 754 به‌صورت صریح مشخص باشد.

### **چه زمانی باید از هرکدام استفاده کنیم؟**

- اگر با مقادیر عددی معمولی کار می‌کنید و رفتار خاصی برای NaN ندارید، عملیات معمولی `fetch_min` و `fetch_max` می‌توانند مناسب باشند.
- اگر وجود NaN باید نتیجه محاسبات را به NaN تبدیل کند، از `fetch_fminimum` و `fetch_fmaximum` استفاده کنید.
- اگر NaN به معنای داده نامعتبر یا داده گمشده است، از `fetch_fminimum_num` و `fetch_fmaximum_num` استفاده کنید.

## **عملیات Atomic Reduction در ++C26**

یکی از مهم‌ترین بهبودهای Concurrency در ++C26 معرفی Atomic Reduction Operations است.

این قابلیت در پیشنهاد [P3111R8](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3111r8.html?utm_source=chatgpt.com) ارائه شده است.

برای درک اهمیت این تغییر باید ابتدا یک مشکل رایج در برنامه‌های Parallel را بررسی کنیم.

### **مشکل عملیات fetch در الگوریتم‌های موازی**

فرض کنید چندین Thread در حال ساخت یک Histogram هستند.

هر Thread تعدادی داده دریافت می‌کند و باید تعداد عناصر مربوط به هر Bucket را افزایش دهد.

برای این کار می‌توان از `fetch_add` استفاده کرد:

```cpp
#include <atomic>
#include <vector>

int main() {
    constexpr int BucketCount = 100;

    std::vector<std::atomic<int>> buckets(BucketCount);

    for (auto& bucket : buckets) {
        bucket.store(0);
    }

    buckets[10].fetch_add(1, std::memory_order_relaxed);
    buckets[20].fetch_add(1, std::memory_order_relaxed);
    buckets[10].fetch_add(1, std::memory_order_relaxed);
}
```

در این مثال، مقدار قبلی هر Bucket برگردانده می‌شود؛ در حالی که برنامه اصلاً به آن احتیاجی ندارد.

در الگوریتم‌های بزرگ، این موضوع می‌تواند مانع استفاده از قابلیت‌های بهینه‌سازی سخت‌افزار شود.

### **مشکل اصلی از دیدگاه سخت‌افزار**

بسیاری از پردازنده‌ها و معماری‌های GPU قابلیت اجرای Atomic Operationهایی را دارند که صرفاً مقدار حافظه را تغییر می‌دهند و نیازی به بازگرداندن مقدار قبلی ندارند.

این عملیات معمولاً با نام‌هایی مانند Atomic Reduction یا Atomic Operation Without Return شناخته می‌شوند.

برای مثال، در معماری NVIDIA PTX دستوراتی برای Atomic Reduction وجود دارند.

همچنین معماری‌های ARM و x86-64 قابلیت‌هایی برای برخی از این عملیات ارائه می‌کنند.

اما عملیات `fetch_add` از دیدگاه Memory Model یک Read-Modify-Write است که بخش Read آن نیز در مدل حافظه قابل مشاهده است.

این موضوع ممکن است از نظر Synchronization و Performance محدودیت‌هایی ایجاد کند.

### **معرفی عملیات store_add**

در ++C26 عملیات جدیدی با نام `store_add` معرفی شده است.

این عملیات مقدار جدید را به‌صورت Atomic به مقدار قبلی اضافه می‌کند، اما مقدار قبلی را به برنامه‌نویس برنمی‌گرداند.

مثال:

```cpp
#include <atomic>

int main() {
    std::atomic<int> counter{0};

    counter.store_add(5);
    counter.store_add(10);

    return counter.load();
}
```

در پایان مقدار Counter برابر 15 خواهد بود.

تفاوت مهم این است که `store_add` برخلاف `fetch_add` یک Atomic Modify-Write است و Read محسوب نمی‌شود.

بنابراین نمی‌توان آن را صرفاً یک نسخه سریع‌تر از `fetch_add` دانست؛ زیرا Semantic مربوط به Memory Model نیز متفاوت است.

### **معرفی سایر عملیات Reduction**

استاندارد ++C26 مجموعه‌ای از عملیات جدید را معرفی می‌کند:

| عملیات      | کاربرد              |
| ----------- | ------------------- |
| `store_add` | افزودن مقدار        |
| `store_sub` | کم کردن مقدار       |
| `store_and` | عملیات Bitwise AND  |
| `store_or`  | عملیات Bitwise OR   |
| `store_xor` | عملیات Bitwise XOR  |
| `store_min` | ذخیره مقدار Minimum |
| `store_max` | ذخیره مقدار Maximum |

این عملیات برای `std::atomic` و `std::atomic_ref` در نظر گرفته شده‌اند.

همچنین برای استفاده از Memory Ordering می‌توان از overloadهای مربوطه استفاده کرد.

### **تفاوت fetch_add و store_add**

این تفاوت از مهم‌ترین نکات طراحی Atomic در ++C26 است.

| ویژگی                                  | fetch_add                     | store_add              |
| -------------------------------------- | ----------------------------- | ---------------------- |
| تغییر Atomic مقدار                     | بله                           | بله                    |
| بازگرداندن مقدار قبلی                  | بله                           | خیر                    |
| Read در Memory Model                   | بله                           | خیر                    |
| شرکت در Acquire Sequence               | بله، در صورت داشتن شرایط لازم | خیر                    |
| شرکت در Release Sequence               | بله                           | بله                    |
| مناسب برای Atomic Reduction سخت‌افزاری | وابسته به بهینه‌سازی          | طراحی‌شده برای این هدف |

نکته بسیار مهم این است که `store_add` یک Read-Modify-Write معمولی با نتیجه دورریخته‌شده نیست.

این عملیات از نظر استاندارد، Atomic Modify-Write محسوب می‌شود و نباید Semantic آن را با یک `fetch_add` که نتیجه‌اش استفاده نمی‌شود یکسان فرض کرد.

### **تفاوت در Memory Ordering**

عملیات Reduction در ++C26 از Memory Orderingهای زیر پشتیبانی می‌کنند:

- `memory_order_relaxed`
- `memory_order_release`
- `memory_order_seq_cst`

اما `memory_order_acquire` و `memory_order_acq_rel` برای این عملیات قابل استفاده نیستند.

دلیل آن این است که عملیات Reduction از دیدگاه Memory Model یک Read محسوب نمی‌شود.

از آنجا که Acquire برای عملیات Read معنا پیدا می‌کند، نمی‌توان آن را مستقیماً برای یک عملیات Modify-Write بدون Read به کار برد.

مثال:

```cpp
#include <atomic>

int main() {
    std::atomic<int> counter{0};

    counter.store_add(1, std::memory_order_relaxed);

    counter.store_add(1, std::memory_order_release);

    counter.store_add(1, std::memory_order_seq_cst);
}
```

### **مزیت مهم Atomic Reduction در Floating-Point**

یکی از نکات جالب P3111R8 پشتیبانی از Floating-Point Reduction است.

در محاسبات Floating-Point، خاصیت Associativity همیشه برقرار نیست.

برای مثال:

\\[ (a+b)+c \neq a+(b+c) \\]

به دلیل محدودیت دقت نمایش Floating-Point، ترتیب انجام محاسبات می‌تواند روی نتیجه نهایی تأثیر بگذارد.

در عملیات `fetch_add`، عملیات باید با توجه به مقدار فعلی Atomic انجام شود و نمی‌توان آزادانه ترتیب آن‌ها را تغییر داد.

اما Atomic Reduction اجازه می‌دهد پیاده‌سازی در شرایط مشخص از Tree Reduction استفاده کند.

برای مثال:

```cpp
#include <atomic>

int main() {
    std::atomic<float> result{10.0f};

    result.store_add(2.0f, std::memory_order_relaxed);
    result.store_add(3.0f, std::memory_order_relaxed);

    return 0;
}
```

در این مدل، پیاده‌سازی می‌تواند دو عملیات را به یک عملیات با مقدار `5.0f` تبدیل کند.

یعنی به‌جای:

\\[ (10+2)+3 \\]

می‌تواند از:

\\[ 10+(2+3) \\]

استفاده کند.

این قابلیت برای GPUها و الگوریتم‌های HPC اهمیت زیادی دارد؛ زیرا امکان انجام محاسبات به شکل Tree Reduction را فراهم می‌کند.

البته نتیجه Floating-Point ممکن است به دلیل تغییر ترتیب محاسبات با نتیجه اجرای ترتیبی متفاوت باشد.

اگر ترتیب دقیق عملیات اهمیت دارد، باید از `fetch_add` استفاده شود.

### **کاربردهای عملی Atomic Reduction**

این قابلیت در بسیاری از الگوریتم‌های موازی کاربرد دارد:

- ساخت Histogram.
- پردازش تصاویر.
- محاسبات Matrix و Tensor.
- Finite Element Analysis.
- پردازش داده‌های بزرگ.
- محاسبات GPU.
- Parallel Accumulation.
- جمع‌آوری آمار در سیستم‌های چندریسمانی.

## **تعامل Atomic Reduction با Execution Policy**

یکی از مهم‌ترین کاربردهای P3111R8، بهبود تعامل Atomic Operations با Parallel Algorithms است.

برای درک این موضوع باید Execution Policyهای استاندارد را بشناسیم.

### **معرفی Execution Policy**

کتابخانه Parallel Algorithms از ++C17 امکان اجرای الگوریتم‌ها با Execution Policyهای مختلف را فراهم کرده است.

مهم‌ترین آن‌ها عبارت‌اند از:

| Execution Policy            | توضیح                     |
| --------------------------- | ------------------------- |
| `std::execution::seq`       | اجرای ترتیبی              |
| `std::execution::par`       | اجرای موازی               |
| `std::execution::unseq`     | اجرای Unsequenced         |
| `std::execution::par_unseq` | اجرای موازی و Unsequenced |

تفاوت مهم `par_unseq` با `par` این است که علاوه بر اجرای موازی، امکان Vectorization و اجرای Unsequenced نیز وجود دارد.

### **مشکل استفاده از fetch_add در par_unseq**

فرض کنید قصد داریم با استفاده از `std::for_each` یک مقدار Atomic را افزایش دهیم.

```cpp
#include <algorithm>
#include <atomic>
#include <execution>
#include <vector>

int main() {
    std::vector<int> values(10000, 1);

    std::atomic<int> counter{0};

    std::for_each(
        std::execution::par_unseq,
        values.begin(),
        values.end(),
        [&](int value) {
            counter.fetch_add(
                value,
                std::memory_order_relaxed
            );
        }
    );
}
```

با وجود اینکه `fetch_add` یک عملیات Atomic است، استفاده از آن در این شرایط مجاز نیست.

دلیل آن این است که عملیات Atomic دارای Read می‌تواند در Memory Model باعث ایجاد Synchronization Relationship شود.

در اجرای Unsequenced، چنین Synchronizationهایی ممکن است با محدودیت‌های Forward Progress و Vectorization سازگار نباشند.

بنابراین Atomic بودن یک عملیات به‌تنهایی به معنای مجاز بودن استفاده از آن در `par_unseq` نیست.

### **راه‌حل جدید در ++C26**

در ++C26 عملیات Atomic Modify-Write که Lock-Free باشند، برای استفاده در Element Access Functionهای Parallel Algorithms با Execution Policyهای `unseq` و `par_unseq` مناسب شناخته شده‌اند.

بنابراین می‌توان مثال قبلی را به شکل زیر بازنویسی کرد:

```cpp
#include <algorithm>
#include <atomic>
#include <execution>
#include <vector>

int main() {
    std::vector<int> values(10000, 1);

    std::atomic<int> counter{0};

    std::for_each(
        std::execution::par_unseq,
        values.begin(),
        values.end(),
        [&](int value) {
            counter.store_add(
                value,
                std::memory_order_relaxed
            );
        }
    );
}
```

در این مثال، به جای `fetch_add` از `store_add` استفاده شده است.

این عملیات:

- مقدار Atomic را تغییر می‌دهد.
- مقدار قبلی را برنمی‌گرداند.
- Read در Memory Model انجام نمی‌دهد.
- در صورت Lock-Free بودن، برای این نوع اجرای Unsequenced قابل استفاده است.

### **چرا Lock-Free بودن اهمیت دارد؟**

اگر پیاده‌سازی برای یک Atomic Operation از Lock داخلی استفاده کند، ممکن است اجرای آن در محیط Unsequenced باعث مشکلات Forward Progress یا Deadlock شود.

به همین دلیل، استاندارد برای این کاربرد به Lock-Free بودن عملیات توجه ویژه دارد.

برای بررسی Lock-Free بودن یک Atomic می‌توان از توابع زیر استفاده کرد:

```cpp
#include <atomic>
#include <iostream>

int main() {
    std::atomic<int> counter{0};

    std::cout << counter.is_lock_free() << '\n';
    std::cout << std::atomic<int>::is_always_lock_free << '\n';
}
```

تفاوت این دو:

- `is_lock_free()` وضعیت Lock-Free بودن همان شیء را در زمان اجرا بررسی می‌کند.
- `is_always_lock_free` مشخص می‌کند که آیا Atomic موردنظر در آن پیاده‌سازی همیشه Lock-Free است یا خیر.

نکته مهم این است که Lock-Free بودن را نباید صرفاً از روی نوع داده فرض کرد.

## **توسعه قابلیت‌های std::atomic_ref**

یکی دیگر از تغییرات مهم ++C26 مربوط به `std::atomic_ref` است.

این قابلیت نخستین بار در ++C20 معرفی شد و هدف آن فراهم کردن امکان Atomic Access به یک شیء موجود، بدون نیاز به تعریف اولیه آن به شکل `std::atomic` بود.

### **مشکل اصلی atomic_ref پیش از ++C26**

فرض کنید یک کتابخانه قدیمی از یک متغیر معمولی استفاده می‌کند:

```cpp
int counter = 0;
```

اکنون قصد داریم بدون تغییر نوع متغیر، دسترسی Atomic به آن داشته باشیم.

می‌توانیم از `std::atomic_ref` استفاده کنیم:

```cpp
#include <atomic>

int main() {
    int counter = 0;

    std::atomic_ref<int> atomicCounter{counter};

    atomicCounter.fetch_add(1);
}
```

در این مثال، `atomic_ref` یک Reference به شیء موجود ایجاد می‌کند و عملیات Atomic را روی همان شیء انجام می‌دهد.

اما یک محدودیت مهم وجود داشت.

برخلاف `std::atomic`، نمی‌توانستیم مستقیماً از طریق `atomic_ref` آدرس شیء اصلی را دریافت کنیم.

### **معرفی std::atomic_ref::address()**

پیشنهاد [P2835R7](https://wg21.link/P2835R7?utm_source=chatgpt.com) این محدودیت را برطرف می‌کند.

در ++C26 متد جدید زیر به `std::atomic_ref` اضافه شده است:

```cpp
constexpr T* address() const noexcept;
```

این متد آدرس شیئی را برمی‌گرداند که `atomic_ref` به آن اشاره می‌کند.

مثال:

```cpp
#include <atomic>
#include <cassert>

int main() {
    int counter = 0;

    std::atomic_ref<int> atomicCounter{counter};

    int* originalAddress = atomicCounter.address();

    assert(originalAddress == &counter);
}
```

در این مثال، آدرس متغیر اصلی بدون نیاز به نگهداری جداگانه Pointer در اختیار ما قرار می‌گیرد.

### **چرا این قابلیت مهم است؟**

در برخی معماری‌ها و سیستم‌های High Performance، آدرس دقیق داده اهمیت زیادی دارد.

برای مثال:

- بررسی Cache-Line Contention.
- تحلیل False Sharing.
- ارتباط با APIهای قدیمی مبتنی بر Pointer.
- کار با Shared Memory.
- تعامل با سیستم‌های خارجی.
- مدیریت حافظه در کتابخانه‌های Low-Level.

در چنین شرایطی، دریافت آدرس واقعی شیء اهمیت پیدا می‌کند.

### **نکته مهم درباره address()**

وجود این متد به معنای مجاز بودن دسترسی Non-Atomic به شیء نیست.

تا زمانی که یک یا چند `atomic_ref` زنده به یک شیء اشاره می‌کنند، دسترسی به آن شیء باید از طریق Atomic Referenceهای مربوطه انجام شود.

برای مثال، کد زیر در صورتی که دسترسی‌ها هم‌زمان باشند و حداقل یک `atomic_ref` زنده باشد، مجاز نیست:

```cpp
#include <atomic>

int main() {
    int value = 10;

    std::atomic_ref<int> ref{value};

    int* address = ref.address();

    ref.store(20);

    // Invalid concurrent non-atomic access while ref is alive.
    int result = *address;

    return result;
}
```

دریافت Pointer هیچ مجوزی برای دور زدن Memory Model ایجاد نمی‌کند.

همچنین باید به Alignment موردنیاز `std::atomic_ref` توجه داشت.

هر نوع `atomic_ref` یک مقدار `required_alignment` دارد و شیء موردنظر باید شرایط Alignment آن را رعایت کند.

## **پشتیبانی constexpr در Atomic**

یکی از تغییرات جالب ++C26 اضافه شدن پشتیبانی گسترده‌تر از `constexpr` برای `std::atomic` و `std::atomic_ref` است.

این تغییر در پیشنهاد [P3309R3](https://wg21.link/P3309R3?utm_source=chatgpt.com) مطرح شده است.

### **مشکل قبلی**

پیش از این تغییر، بسیاری از عملیات Atomic در Constant Evaluation قابل استفاده نبودند.

برای مثال، اگر یک تابع `constexpr` به Atomic Counter احتیاج داشت، نمی‌توانست به‌سادگی از همان کد هم در Runtime و هم در Compile-Time استفاده کند.

این محدودیت باعث می‌شد بعضی الگوریتم‌ها به دو پیاده‌سازی متفاوت نیاز داشته باشند.

### **بهبود در ++C26**

پیشنهاد P3309R3 بخش بزرگی از توابع `std::atomic` و `std::atomic_ref` را برای استفاده در Constant Evaluation آماده می‌کند.

برای مثال:

```cpp
#include <atomic>

constexpr int calculate() {
    std::atomic<int> counter{0};

    counter.fetch_add(10);
    counter.fetch_add(20);

    return counter.load();
}

static_assert(calculate() == 30);
```

در این مثال، عملیات Atomic در زمان Compile ارزیابی می‌شوند.

نکته مهم این است که این قابلیت به معنای اجرای واقعی چند Thread در زمان Compile نیست.

در Constant Evaluation، عملیات به شکل ترتیبی ارزیابی می‌شوند.

### **کاربردهای constexpr Atomic**

این قابلیت برای توسعه کتابخانه‌های Generic و ساختارهای داده‌ای مدرن مفید است.

برخی از کاربردهای آن عبارت‌اند از:

- پیاده‌سازی الگوریتم‌های قابل استفاده در Compile-Time و Runtime.
- ساخت Persistent Data Structures.
- توسعه کتابخانه‌های Generic.
- پردازش داده با الگوریتم‌های قابل ارزیابی در زمان Compile.
- استفاده مجدد از کدهای Thread-Safe در شرایط Constant Evaluation.

### **نکته مهم**

پشتیبانی از `constexpr` به معنای آن نیست که تمام قابلیت‌های Atomic در زمان Compile قابل اجرا هستند.

برای مثال، ایجاد Thread واقعی، Synchronization بین Threadهای مستقل و عملیات وابسته به Runtime همچنان محدودیت‌های خود را دارند.

همچنین نباید فرض کنیم که صرف اضافه شدن `constexpr` به یک متد، تمام عملیات مرتبط با آن را در Constant Evaluation مجاز می‌کند.

## **پشتیبانی از cv-qualified types در Atomic**

یکی دیگر از اصلاحات مهم ++C26 مربوط به استفاده از انواع `const` و `volatile` در `std::atomic` و `std::atomic_ref` است.

این موضوع در پیشنهاد [P3323R1](https://wg21.link/P3323R1?utm_source=chatgpt.com) بررسی شده است.

برای درک اهمیت آن باید تفاوت این دو نوع را بدانیم:

```cpp
const int value = 10;
volatile int sharedValue = 20;
```

`const` مشخص می‌کند که مقدار از طریق آن شیء قابل تغییر نیست.

`volatile` نیز برای بیان ویژگی‌های خاص Access به حافظه استفاده می‌شود و به‌تنهایی هیچ تضمینی درباره Thread Safety ایجاد نمی‌کند.

### **محدودیت std::atomic**

در ++C26، نوع `std::atomic<T>` برای `T`های cv-unqualified در نظر گرفته شده است.

بنابراین استفاده از این نوع مناسب نیست:

```cpp
std::atomic<const int> value{10};
std::atomic<volatile int> anotherValue{20};
```

برای حالت Volatile باید از شکل زیر استفاده کرد:

```cpp
volatile std::atomic<int> value{10};
```

در این حالت خود Atomic شیء Volatile است، نه نوع داده داخلی آن.

### **پشتیبانی atomic_ref از volatile**

یکی از اهداف P3323R1 پشتیبانی بهتر از `volatile` در `std::atomic_ref` است.

برای مثال:

```cpp
#include <atomic>

int main() {
    volatile int sharedValue = 10;

    std::atomic_ref<volatile int> ref{sharedValue};

    int current = ref.load();

    return current;
}
```

پشتیبانی از `volatile` در `atomic_ref` محدودیت‌هایی دارد و به Lock-Free بودن عملیات وابسته است.

به‌طور مشخص، استفاده از انواع Volatile در این زمینه با الزامات Lock-Free همراه است.

### **پشتیبانی atomic_ref از const**

یکی دیگر از تغییرات این پیشنهاد، تعیین رفتار `atomic_ref<const T>` است.

از آنجا که داده Const قابل تغییر نیست، عملیات نوشتن و Read-Modify-Write روی آن معنا ندارند.

بنابراین برای چنین نوعی، تنها عملیات خواندن Atomic مجاز است.

مثال:

```cpp
#include <atomic>

int main() {
    const int value = 100;

    std::atomic_ref<const int> ref{value};

    int result = ref.load();

    return result;
}
```

در این مثال، عملیات Read مجاز است؛ اما عملیات `store` یا `fetch_add` برای این نوع قابل استفاده نیستند.

### **نکته مهم درباره cv-qualified types**

تفاوت میان سه حالت زیر را باید به‌خوبی درک کرد:

| نوع                             | وضعیت                             |
| ------------------------------- | --------------------------------- |
| `std::atomic<int>`              | Atomic معمولی                     |
| `volatile std::atomic<int>`     | Atomic شیء Volatile               |
| `std::atomic_ref<volatile int>` | Atomic Reference به داده Volatile |
| `std::atomic_ref<const int>`    | Atomic Reference فقط برای خواندن  |

همچنین P3323R1 یک اصلاح مرتبط با Defect Report است؛ بنابراین بخشی از اصلاحات آن ممکن است به‌صورت Retroactive برای نسخه‌های قبلی استاندارد نیز اعمال شود.

## **اصلاح Memory Ordering و حذف تدریجی consume**

یکی دیگر از تغییرات مهم ++C26 مربوط به `std::memory_order::consume` است.

این تغییر در پیشنهاد [P3475R1](https://isocpp.org/files/papers/P3475R1.pdf?utm_source=chatgpt.com) ارائه شده است.

### **مروری بر Memory Ordering**

در ++C، عملیات Atomic فقط به معنی جلوگیری از Data Race نیستند.

باید مشخص کنیم که عملیات مختلف چگونه نسبت به یکدیگر مرتب می‌شوند و چه زمانی تغییرات یک Thread برای Thread دیگر قابل مشاهده خواهند بود.

برای این منظور، استاندارد Memory Orderingهای مختلفی ارائه می‌کند.

| Memory Ordering | توضیح                                               |
| --------------- | --------------------------------------------------- |
| `relaxed`       | تضمین Atomicity بدون ایجاد Synchronization Ordering |
| `consume`       | وابسته به Data Dependency                           |
| `acquire`       | تضمین ترتیب برای عملیات بعد از Load                 |
| `release`       | تضمین ترتیب برای عملیات قبل از Store                |
| `acq_rel`       | ترکیب Acquire و Release                             |
| `seq_cst`       | Sequential Consistency                              |

### **مشکل memory_order_consume**

هدف اولیه `memory_order_consume` فراهم کردن Ordering ضعیف‌تر از `memory_order_acquire` بود.

در این مدل، فقط عملیات وابسته به مقدار خوانده‌شده باید Ordering مناسب را رعایت کنند.

این موضوع به‌خصوص در معماری‌هایی مانند ARM و Power می‌تواند از نظر Performance اهمیت داشته باشد.

برای مثال، فرض کنید یک Thread یک Pointer را منتشر می‌کند:

```cpp
#include <atomic>

struct Data {
    int value;
};

std::atomic<Data*> published{nullptr};
```

در مدل Consume، Thread دریافت‌کننده می‌تواند Pointer را بخواند و سپس از طریق آن به داده دسترسی پیدا کند.

ایده این است که Data Dependency باعث حفظ ترتیب دسترسی‌ها شود.

### **چرا consume موفق نبود؟**

مشکل اصلی `memory_order_consume` پیچیدگی Semantic آن بود.

تعریف Dependency در استاندارد بسیار پیچیده شد و استفاده صحیح از آن به امکاناتی مانند موارد زیر وابسته بود:

- `std::kill_dependency`
- `[[carries_dependency]]`

این پیچیدگی باعث شد پیاده‌سازی صحیح آن برای Compilerها دشوار باشد.

در عمل، Compilerهای رایج معمولاً `memory_order_consume` را مانند `memory_order_acquire` پیاده‌سازی کردند.

در نتیجه، مزیت Performance مورد انتظار آن در بسیاری از سیستم‌ها از بین رفت.

### **تغییرات ++C26**

پیشنهاد P3475R1 دو تغییر اصلی را دنبال می‌کند:

- Deprecate کردن `memory_order_consume`.
- Defang کردن Semantic آن.

منظور از Defang این است که مدل Memory Ordering مربوط به Consume به شکلی اصلاح شود که عملاً تضمین‌های Acquire را ارائه کند.

بنابراین دیگر نباید روی مزیت Performance مربوط به Data Dependency در `memory_order_consume` حساب کرد.

### **مهاجرت از consume به acquire**

برای کدهای جدید بهتر است مستقیماً از `memory_order_acquire` استفاده شود.

مثال:

```cpp
#include <atomic>

struct Data {
    int value;
};

std::atomic<Data*> published{nullptr};

void producer() {
    static Data data{100};

    published.store(&data, std::memory_order_release);
}

void consumer() {
    Data* ptr = nullptr;

    while (!(ptr = published.load(std::memory_order_acquire))) {
    }

    int result = ptr->value;
}
```

در این مثال:

- Thread تولیدکننده ابتدا داده را آماده می‌کند.
- سپس Pointer را با `memory_order_release` منتشر می‌کند.
- Thread دریافت‌کننده با `memory_order_acquire` آن را دریافت می‌کند.
- در صورت خواندن مقداری که توسط Store مربوطه منتشر شده است، عملیات قبل از Release برای Thread دریافت‌کننده قابل مشاهده خواهند بود.

### **نکته مهم در مهاجرت**

اگر در پروژه‌های قدیمی از `memory_order_consume` استفاده شده است، جایگزینی آن با `memory_order_acquire` معمولاً انتخاب مناسبی است.

اما نباید تصور کنیم که این تغییر همیشه از نظر Performance بدون هزینه است.

در برخی معماری‌ها، Consume می‌توانست محدودیت‌های ضعیف‌تری نسبت به Acquire داشته باشد.

از طرف دیگر، چون پیاده‌سازی‌های رایج قبلاً نیز Consume را به Acquire تبدیل می‌کردند، در بسیاری از پروژه‌ها تغییر عملی محسوسی مشاهده نخواهد شد.

همچنین برای پروژه‌هایی که از `kill_dependency` یا `carries_dependency` استفاده می‌کنند، باید وابستگی‌های مربوطه نیز بررسی شوند.

## **انتقال std::monostate به هدر utility**

یکی از تغییرات کوچک‌تر ++C26 در پیشنهاد [P0472R3](https://wg21.link/P0472R3?utm_source=chatgpt.com) مطرح شده است.

در استانداردهای قبلی، نوع `std::monostate` در هدر `<variant>` قرار داشت.

این نوع برای استفاده در `std::variant` معرفی شده بود و نماینده یک حالت بدون داده است.

### **معرفی std::monostate**

فرض کنید قصد داریم یک Variant داشته باشیم که یکی از حالت‌های آن نشان‌دهنده نبود مقدار باشد.

```cpp
#include <variant>
#include <string>

using Result = std::variant<std::monostate, int, std::string>;
```

در این مثال، `std::monostate` یک حالت خالی برای Variant فراهم می‌کند.

این نوع معمولاً در سناریوهایی استفاده می‌شود که به یک Alternative بدون State نیاز داریم.

### **تغییر در ++C26**

در ++C26، `std::monostate` به هدر `<utility>` منتقل شده است.

بنابراین برای استفاده مستقیم از آن می‌توان از هدر جدید استفاده کرد:

```cpp
#include <utility>
#include <variant>
#include <string>

using Result = std::variant<std::monostate, int, std::string>;
```

هدف این تغییر، قرار دادن این نوع در یک هدر عمومی‌تر است؛ زیرا `std::monostate` لزوماً به مفهوم Variant محدود نیست و می‌تواند به‌عنوان یک Empty Type مستقل نیز کاربرد داشته باشد.

نکته مهم این است که انتقال به `<utility>` به معنای حذف `std::monostate` از کاربردهای مرتبط با `<variant>` نیست.

## **بررسی Lock-Free و Lock-Based Implementations**

یکی از مهم‌ترین موضوعات در طراحی Concurrent Systems تفاوت میان Lock-Free و Lock-Based Implementations است.

وجود `std::atomic` به‌تنهایی تضمین نمی‌کند که تمام عملیات آن بدون استفاده از Lock پیاده‌سازی شوند.

### **مفهوم Lock-Free**

یک عملیات Lock-Free به این معناست که سیستم در سطح کل عملیات تضمین می‌کند حداقل یکی از Threadها می‌تواند پیشرفت کند.

این تضمین لزوماً به معنای پیشرفت تضمین‌شده برای تک‌تک Threadها نیست.

در مقابل، Wait-Free تضمین قوی‌تری ارائه می‌دهد و هر Thread در تعداد محدودی از مراحل می‌تواند عملیات خود را تکمیل کند.

### **تفاوت Lock-Free و Lock-Based**

| ویژگی                       | Lock-Free                            | Lock-Based    |
| --------------------------- | ------------------------------------ | ------------- |
| استفاده از Mutex داخلی      | خیر                                  | معمولاً بله   |
| احتمال Block شدن Thread     | در سطح عملیات Lock-Free محدودیت دارد | وجود دارد     |
| تضمین پیشرفت کل سیستم       | بله                                  | خیر           |
| تضمین پیشرفت تک‌تک Threadها | خیر                                  | خیر           |
| وابستگی به سخت‌افزار        | معمولاً زیاد                         | کمتر          |
| مناسب برای High Contention  | لزوماً خیر                           | بسته به شرایط |

### **چرا Atomic همیشه Lock-Free نیست؟**

برخی انواع Atomic ممکن است روی یک معماری خاص به‌صورت Native پشتیبانی نشوند.

برای مثال، Atomic روی یک نوع داده بزرگ ممکن است نیازمند پیاده‌سازی داخلی با Lock باشد.

در چنین شرایطی، عملیات همچنان از دید برنامه‌نویس Atomic است، اما پیاده‌سازی الزاماً Lock-Free نیست.

### **بررسی Lock-Free بودن**

برای بررسی وضعیت یک Atomic می‌توان از APIهای زیر استفاده کرد:

```cpp
#include <atomic>
#include <iostream>

int main() {
    std::atomic<long long> value{0};

    if (value.is_lock_free()) {
        std::cout << "Lock-free\n";
    } else {
        std::cout << "Not lock-free\n";
    }
}
```

نکته مهم این است که نتیجه این بررسی می‌تواند به معماری، ABI و پیاده‌سازی Standard Library وابسته باشد.

### **ارتباط Lock-Free با Atomic Reduction**

در ++C26، عملیات Atomic Reduction برای استفاده در برخی محیط‌های Unsequenced باید Lock-Free باشند.

این الزام به دلیل جلوگیری از مشکلات Synchronization و Forward Progress اهمیت دارد.

بنابراین هنگام طراحی الگوریتم‌های `par_unseq` نباید تنها به Atomic بودن عملیات توجه کرد.

## **بررسی Contention و تأثیر Cache Line**

یکی از مشکلات مهم در سیستم‌های چندریسمانی، Contention روی داده‌های مشترک است.

حتی اگر تمام عملیات Atomic و Lock-Free باشند، باز هم ممکن است Performance برنامه به‌شدت کاهش پیدا کند.

### **مفهوم Contention**

فرض کنید چندین Thread بخواهند یک Atomic Counter مشترک را افزایش دهند.

```cpp
std::atomic<int> counter{0};
```

هر Thread برای تغییر Counter باید با سایر Threadها بر سر دسترسی به همان Memory Location رقابت کند.

در معماری‌های چندپردازنده‌ای، این موضوع ممکن است باعث انتقال مکرر مالکیت Cache Line بین هسته‌های مختلف شود.

به این مشکل Cache-Line Contention گفته می‌شود.

### **مفهوم False Sharing**

گاهی دو متغیر مستقل در حافظه کنار یکدیگر قرار دارند، اما در یک Cache Line مشترک قرار می‌گیرند.

در این حالت، حتی اگر Threadها روی متغیرهای متفاوتی کار کنند، تغییرات آن‌ها ممکن است باعث انتقال مکرر Cache Line بین هسته‌ها شود.

این پدیده False Sharing نام دارد.

مثال:

```cpp
#include <atomic>

struct Counters {
    std::atomic<int> first{0};
    std::atomic<int> second{0};
};

Counters counters;
```

ممکن است `first` و `second` در یک Cache Line قرار بگیرند.

اگر دو Thread مستقل روی این دو Counter کار کنند، احتمال False Sharing وجود دارد.

### **راه‌حل استفاده از Padding**

یکی از راه‌حل‌ها جدا کردن Cache Lineهای مورد استفاده است.

در ++C17 می‌توان از `std::hardware_destructive_interference_size` استفاده کرد.

```cpp
#include <atomic>
#include <new>

struct alignas(std::hardware_destructive_interference_size) PaddedCounter {
    std::atomic<int> value{0};
};

struct Counters {
    PaddedCounter first;
    PaddedCounter second;
};
```

در این مثال، هر Counter با Alignment مناسب از Cache-Line Interference مخرب فاصله می‌گیرد.

البته این ثابت یک راهنمای Implementation-Defined برای فاصله‌گذاری مناسب است و نباید آن را الزاماً برابر اندازه واقعی Cache Line در تمام سخت‌افزارها فرض کرد.

### **Local Reduction به جای Shared Atomic**

یکی از روش‌های مؤثر برای کاهش Contention این است که هر Thread ابتدا محاسبات خود را به‌صورت محلی انجام دهد و سپس نتیجه را به یک متغیر مشترک منتقل کند.

برای مثال، به‌جای اینکه هر عنصر مستقیماً یک Atomic Increment انجام دهد:

1. هر Thread تعداد عناصر خود را محاسبه می‌کند.
2. نتیجه محلی را نگه می‌دارد.
3. در پایان فقط یک بار نتیجه را به Counter مشترک اضافه می‌کند.

این روش تعداد عملیات Atomic را کاهش می‌دهد.

Atomic Reduction در ++C26 می‌تواند در چنین الگوریتم‌هایی به بهینه‌سازی بیشتر کمک کند.

## **نکات مهم درباره Data Race و Memory Ordering**

استفاده صحیح از Atomic فقط به انتخاب یک تابع مناسب محدود نمی‌شود.

برای طراحی یک Concurrent Algorithm باید بتوانیم رابطه بین عملیات Threadهای مختلف را تحلیل کنیم.

### **تفاوت Atomicity و Synchronization**

Atomicity تضمین می‌کند که یک عملیات روی متغیر Atomic به‌صورت غیرقابل تقسیم انجام شود.

اما این ویژگی به‌تنهایی تضمین نمی‌کند که سایر داده‌های Thread نیز برای Threadهای دیگر قابل مشاهده باشند.

برای مثال:

```cpp
#include <atomic>

int data = 0;
std::atomic<bool> ready{false};

void producer() {
    data = 100;

    ready.store(true, std::memory_order_relaxed);
}

void consumer() {
    while (!ready.load(std::memory_order_relaxed)) {
    }

    int result = data;
}
```

این کد دارای Data Race است.

دلیل آن این است که عملیات Relaxed هیچ Synchronizes-With Relationship لازم برای محافظت از دسترسی به `data` ایجاد نمی‌کند.

### **استفاده صحیح از Release و Acquire**

نسخه صحیح:

```cpp
#include <atomic>

int data = 0;
std::atomic<bool> ready{false};

void producer() {
    data = 100;

    ready.store(true, std::memory_order_release);
}

void consumer() {
    while (!ready.load(std::memory_order_acquire)) {
    }

    int result = data;
}
```

در این مثال:

- Thread تولیدکننده ابتدا داده را می‌نویسد.
- سپس با Release وضعیت Ready را منتشر می‌کند.
- Thread دریافت‌کننده با Acquire وضعیت را مشاهده می‌کند.
- اگر Load مقدار منتشرشده توسط Store مربوطه را بخواند، عملیات قبل از Release برای Thread دریافت‌کننده قابل مشاهده خواهند بود.

بنابراین دسترسی به `data` دیگر Data Race ایجاد نمی‌کند.

### **اهمیت انتخاب Memory Ordering مناسب**

استفاده از `memory_order_seq_cst` ساده‌ترین راه برای شروع طراحی بسیاری از الگوریتم‌های Atomic است.

اما در الگوریتم‌های Performance-Critical ممکن است استفاده از Orderingهای ضعیف‌تر مانند Relaxed یا ترکیب Acquire/Release مناسب‌تر باشد.

نکته مهم این است که انتخاب Memory Ordering باید بر اساس اثبات Correctness الگوریتم انجام شود، نه صرفاً برای افزایش سرعت.

### **اشتباه رایج در استفاده از Relaxed**

بسیاری از برنامه‌نویسان تصور می‌کنند اگر فقط یک Counter مشترک داشته باشند، استفاده از Relaxed همیشه کافی است.

این تصور تنها زمانی درست است که عملیات Atomic صرفاً برای به‌روزرسانی همان Counter استفاده شود و هیچ Synchronization دیگری به آن وابسته نباشد.

اگر مقدار Atomic برای انتشار یا دریافت داده‌های دیگر استفاده شود، ممکن است به Acquire و Release نیاز داشته باشیم.

## **مقایسه قابلیت‌های جدید و قدیمی**

برای جمع‌بندی تغییرات اصلی ++C26 می‌توان آن‌ها را به شکل زیر مقایسه کرد:

| قابلیت                    | قبل از ++C26                    | تغییر در ++C26                            |
| ------------------------- | ------------------------------- | ----------------------------------------- |
| Atomic Minimum            | نیازمند CAS Loop یا روش جایگزین | `fetch_min`                               |
| Atomic Maximum            | نیازمند CAS Loop یا روش جایگزین | `fetch_max`                               |
| Floating-Point Min/Max    | فاقد این مجموعه عملیات Atomic   | عملیات تخصصی Min/Max                      |
| Atomic Reduction          | محدود به RMWهای دارای Read      | عملیات `store_*`                          |
| آدرس شیء در atomic_ref    | API مستقیم نداشت                | `address()`                               |
| constexpr Atomic          | محدودیت‌های جدی                 | پشتیبانی گسترده‌تر                        |
| cv-qualified Atomic Types | محدودیت‌ها و ابهام‌ها           | قواعد دقیق‌تر                             |
| memory_order_consume      | Semantic پیچیده                 | Deprecate و Defang                        |
| std::monostate            | در `<variant>`                  | انتقال به `<utility>`                     |
| Atomic در par_unseq       | محدودیت استفاده از عملیات Read  | امکان استفاده از Lock-Free Modify-Writeها |

## **نکات مهم برای پیاده‌سازی و استفاده در پروژه‌های واقعی**

قابلیت‌های جدید ++C26 امکانات مهمی در اختیار توسعه‌دهندگان سیستم‌های Concurrent قرار می‌دهند، اما استفاده صحیح از آن‌ها نیازمند توجه به چند موضوع است.

### **انتخاب عملیات بر اساس Semantic**

نباید صرفاً بر اساس نام عملیات تصمیم بگیریم.

برای مثال:

- `fetch_add` برای زمانی مناسب است که به مقدار قبلی نیاز داریم.
- `store_add` برای زمانی مناسب است که فقط قصد به‌روزرسانی Atomic را داریم.
- `fetch_fminimum` برای زمانی مناسب است که رفتار IEEE 754 در برابر NaN اهمیت دارد.
- `fetch_fminimum_num` برای زمانی مناسب است که NaN باید مانند Missing Data در نظر گرفته شود.

### **توجه به Memory Ordering**

عملیات Atomic جدید نیز از قوانین Memory Model پیروی می‌کنند.

بنابراین اضافه شدن یک API جدید به معنای حذف نیاز به تحلیل Synchronization نیست.

### **بررسی Performance واقعی**

نباید فرض کنیم که `store_add` در تمام پردازنده‌ها سریع‌تر از `fetch_add` خواهد بود.

مزیت اصلی این قابلیت فراهم کردن امکان استفاده از دستورهای Native Atomic Reduction در سخت‌افزارهایی است که از آن‌ها پشتیبانی می‌کنند.

در سایر معماری‌ها ممکن است پیاده‌سازی به روش‌های متفاوتی انجام شود.

### **بررسی Compiler و Standard Library**

پشتیبانی از یک قابلیت در استاندارد الزاماً به معنای در دسترس بودن آن در تمام Compilerها و نسخه‌های کتابخانه استاندارد نیست.

بنابراین برای استفاده از قابلیت‌های ++C26 باید موارد زیر بررسی شوند:

- نسخه Compiler.
- نسخه Standard Library.
- میزان پیاده‌سازی قابلیت موردنظر.
- Feature-Test Macro مربوطه.
- پشتیبانی سخت‌افزار از عملیات موردنظر.

برای بررسی وضعیت پشتیبانی می‌توان از منابع زیر استفاده کرد:

- [C++26 Compiler Support](https://en.cppreference.com/w/cpp/compiler_support/26?utm_source=chatgpt.com)
- [std::atomic Reference](https://en.cppreference.com/w/cpp/atomic/atomic?utm_source=chatgpt.com)
- [std::atomic_ref Reference](https://en.cppreference.com/w/cpp/atomic/atomic_ref?utm_source=chatgpt.com)

## **منابع و پیشنهادهای استانداردسازی WG21**

تغییرات بررسی‌شده در این مقاله بر اساس پیشنهادهای زیر هستند:

| پیشنهاد                                                     | موضوع                                       |
| ----------------------------------------------------------- | ------------------------------------------- |
| [P0493R5](https://wg21.link/P0493R5?utm_source=chatgpt.com) | Atomic Minimum/Maximum                      |
| [P3008R6](https://wg21.link/P3008R6?utm_source=chatgpt.com) | Atomic Floating-Point Min/Max               |
| [P3111R8](https://wg21.link/P3111R8?utm_source=chatgpt.com) | Atomic Reduction Operations                 |
| [P2835R7](https://wg21.link/P2835R7?utm_source=chatgpt.com) | Expose std::atomic_ref's Object Address     |
| [P3309R3](https://wg21.link/P3309R3?utm_source=chatgpt.com) | Constexpr Atomic and Atomic Ref             |
| [P3323R1](https://wg21.link/P3323R1?utm_source=chatgpt.com) | cv-qualified Types in Atomic and Atomic Ref |
| [P3475R1](https://wg21.link/P3475R1?utm_source=chatgpt.com) | Defang and Deprecate memory_order::consume  |
| [P0472R3](https://wg21.link/P0472R3?utm_source=chatgpt.com) | Put std::monostate in utility               |

برای بررسی جزئیات طراحی و دلایل انتخاب Semantic هر قابلیت، مطالعه متن اصلی این Proposalها توصیه می‌شود.

## **جمع‌بندی**

استاندارد ++C26 مجموعه‌ای از بهبودهای مهم را در کتابخانه Atomic و Concurrency ارائه می‌کند.

مهم‌ترین تغییرات را می‌توان در سه دسته قرار داد:

**بهبود قابلیت‌های Atomic:**

- معرفی `fetch_min` و `fetch_max`.
- اضافه شدن عملیات تخصصی Floating-Point Min/Max.
- معرفی `store_add`، `store_sub`، `store_and`، `store_or`، `store_xor`، `store_min` و `store_max`.

**بهبود زیرساخت و قابلیت‌های کتابخانه:**

- اضافه شدن `std::atomic_ref::address()`.
- توسعه پشتیبانی `constexpr` برای Atomic.
- اصلاح رفتار cv-qualified types.
- انتقال `std::monostate` به `<utility>`.

**بهبود Memory Model و Performance:**

- Deprecate و Defang شدن `memory_order::consume`.
- امکان استفاده از Atomic Modify-Writeهای Lock-Free در `par_unseq` و `unseq`.
- فراهم شدن امکان بهره‌گیری بهتر از Atomic Reduction سخت‌افزاری.
- بهبود شرایط اجرای Tree Reduction برای محاسبات Floating-Point.

در مجموع، هدف اصلی این تغییرات فقط اضافه کردن چند تابع جدید نیست؛ بلکه فراهم کردن یک مدل استاندارد و قابل‌استفاده برای بهره‌گیری بهتر از قابلیت‌های سخت‌افزارهای مدرن، به‌خصوص در سیستم‌های چندپردازنده‌ای، GPUها و الگوریتم‌های High Performance Computing است.

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>