<div align="center">

[🇺🇸 English](../../en/cpp23/std_ranges_fold_left.md) | [🇮🇷 فارسی](./std_ranges_fold_left.md)

</div>

---

# **آموزش جامع std::ranges::fold_left در ++C23**

## **مقدمه**

یکی از عملیات بسیار رایج در برنامه‌نویسی، پیمایش مجموعه‌ای از عناصر و ترکیب کردن آن‌ها برای رسیدن به یک نتیجه نهایی است.

برای مثال، فرض کنید یک `vector` شامل اعداد زیر داریم:

```
std::vector<int> numbers{1, 2, 3, 4, 5};
```

ممکن است بخواهیم:

- مجموع تمام عناصر را محاسبه کنیم.
- حاصل‌ضرب عناصر را به دست آوریم.
- بزرگ‌ترین یا کوچک‌ترین مقدار را پیدا کنیم.
- تمام رشته‌ها را به یک رشته واحد تبدیل کنیم.
- تعداد عناصر واجد شرایط یک شرط را محاسبه کنیم.
- یک مجموعه از اشیا را به یک نتیجه پیچیده‌تر تبدیل کنیم.

در تمام این مثال‌ها، یک الگوی مشترک وجود دارد:

ابتدا یک مقدار اولیه داریم. سپس عناصر مجموعه را یکی‌یکی دریافت می‌کنیم و در هر مرحله، مقدار قبلی را همراه با عنصر جدید به یک عملیات می‌دهیم تا مقدار جدیدی تولید شود.

این الگو در برنامه‌نویسی با نام **Fold** یا **Reduction** شناخته می‌شود.

استاندارد ++C23 مجموعه‌ای از الگوریتم‌های Fold را به کتابخانه استاندارد اضافه کرده است که مهم‌ترین آن‌ها `std::ranges::fold_left` است.

این الگوریتم به ما اجازه می‌دهد بدون نوشتن حلقه‌های تکراری، عملیات ترکیب عناصر را به شکلی خوانا، استاندارد و سازگار با `Ranges` پیاده‌سازی کنیم.

## **مفهوم Fold چیست؟**

برای درک بهتر `fold_left` ابتدا باید مفهوم Fold را بشناسیم.

فرض کنید مجموعه‌ای از عناصر داریم:

```
[1, 2, 3, 4, 5]
```

می‌خواهیم مجموع آن‌ها را محاسبه کنیم.

یک روش طبیعی این است که ابتدا مقدار صفر را در نظر بگیریم و سپس عناصر را به ترتیب با مقدار قبلی جمع کنیم:

```
Initial Value = 0

Step 1: 0 + 1 = 1
Step 2: 1 + 2 = 3
Step 3: 3 + 3 = 6
Step 4: 6 + 4 = 10
Step 5: 10 + 5 = 15
```

در پایان مقدار ۱۵ به دست می‌آید.

نکته مهم این است که نتیجه هر مرحله، ورودی مرحله بعدی خواهد بود.

بنابراین ساختار کلی این عملیات به شکل زیر است:

```
Initial Value
      |
      v
   Operation <--- Element 1
      |
      v
   Operation <--- Element 2
      |
      v
   Operation <--- Element 3
      |
      v
   Operation <--- Element 4
      |
      v
   Final Result
```

به بیان ریاضی، اگر عناصر مجموعه را با \\(x_1, x_2, \ldots, x_n\\) و مقدار اولیه را با \\(init\\) نمایش دهیم، عملیات Fold به شکل زیر خواهد بود:

\\[ result = f(f(f(init,x_1),x_2),\ldots,x_n) \\]

در این رابطه:

- `init` مقدار اولیه است.
- `f` یک عملیات دوتایی (Binary Operation) است.
- هر \\(x_i\\) یکی از عناصر مجموعه است.
- خروجی هر مرحله به عنوان ورودی مرحله بعد استفاده می‌شود.

این دقیقاً همان مفهومی است که `fold_left` پیاده‌سازی می‌کند.

## **معرفی std::ranges::fold_left**

الگوریتم `std::ranges::fold_left` در استاندارد ++C23 به کتابخانه استاندارد اضافه شده است.

این الگوریتم در Header زیر تعریف شده است:

```
#include <algorithm>
```

ساختار کلی فراخوانی آن به شکل زیر است:

```
std::ranges::fold_left(range, init, operation);
```

پارامترهای این الگوریتم عبارت‌اند از:

| پارامتر     | توضیحات                                          |
| ----------- | ------------------------------------------------ |
| `range`     | مجموعه‌ای از عناصر که قرار است پیمایش شوند.      |
| `init`      | مقدار اولیه عملیات Fold                          |
| `operation` | عملیات دوتایی برای ترکیب مقدار قبلی با عنصر فعلی |

برای مثال، محاسبه مجموع عناصر یک `vector` به شکل زیر انجام می‌شود:

```
#include <algorithm>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{1, 2, 3, 4, 5};

    auto result = std::ranges::fold_left(
        numbers,
        0,
        [](int accumulator, int value) {
            return accumulator + value;
        }
    );

    std::cout << result << '\n'; // 15
}
```

در این مثال:

- مقدار اولیه `0` است.
- `accumulator` نتیجه جمع عناصر قبلی را نگهداری می‌کند.
- `value` عنصر فعلی مجموعه است.
- Lambda در هر مرحله مقدار جدید accumulator را تولید می‌کند.

بنابراین اجرای عملیات به شکل زیر خواهد بود:

```
accumulator = 0

accumulator = 0  + 1 = 1
accumulator = 1  + 2 = 3
accumulator = 3  + 3 = 6
accumulator = 6  + 4 = 10
accumulator = 10 + 5 = 15
```

در نهایت مقدار `15` بازگردانده می‌شود.

## **نحوه عملکرد Left Fold**

یکی از مهم‌ترین ویژگی‌های `fold_left` ترتیب اجرای عملیات است.

این الگوریتم از اولین عنصر مجموعه شروع می‌کند و به سمت آخرین عنصر حرکت می‌کند.

برای مثال، عبارت زیر را در نظر بگیرید:

```
std::vector<int> numbers{10, 20, 30, 40};
```

فرض کنید عملیات ما تفریق باشد:

```
auto result = std::ranges::fold_left(
    numbers,
    100,
    [](int accumulator, int value) {
        return accumulator - value;
    }
);
```

مراحل محاسبه به شکل زیر هستند:

```
100 - 10 = 90
 90 - 20 = 70
 70 - 30 = 40
 40 - 40 = 0
```

بنابراین نتیجه نهایی برابر با صفر خواهد بود.

از نظر ساختار عبارت، این عملیات معادل عبارت زیر است:

\\[ (((100-10)-20)-30)-40 \\]

نکته مهم این است که `fold_left` عبارت را به شکل زیر محاسبه نمی‌کند:

\\[ 100-(10-(20-(30-40))) \\]

این دو عبارت از نظر ریاضی لزوماً نتیجه یکسانی ندارند.

بنابراین ترتیب اجرای عملیات در Fold اهمیت بسیار زیادی دارد.

## **تفاوت Left Fold و Right Fold**

در دنیای Functional Programming دو مفهوم مهم به نام‌های `Left Fold` و `Right Fold` وجود دارند.

تفاوت اصلی آن‌ها جهت ترکیب عناصر است.

فرض کنید مجموعه زیر را داریم:

```
[1, 2, 3, 4]
```

### **بررسی Left Fold**

در Left Fold ابتدا مقدار اولیه با اولین عنصر ترکیب می‌شود و سپس نتیجه با عناصر بعدی ترکیب خواهد شد.

```
(((init + 1) + 2) + 3) + 4
```

به عبارت دیگر، عملیات از سمت چپ به راست پیش می‌رود.

### **بررسی Right Fold**

در Right Fold ترکیب عناصر از سمت راست انجام می‌شود.

```
init + (1 + (2 + (3 + 4)))
```

در این حالت ساختار عملیات از سمت راست به چپ است.

### **مقایسه با یک مثال واقعی**

برای مشاهده تفاوت این دو روش، از عملیات تفریق استفاده می‌کنیم.

فرض کنید مقدار اولیه ۱۰۰ باشد:

**Left Fold**

\\[ (((100-10)-20)-30)=40 \\]

**Right Fold**

\\[ 100-(10-(20-30))=80 \\]

همان‌طور که مشاهده می‌کنید، جهت ترکیب عناصر می‌تواند نتیجه نهایی را تغییر دهد.

در ++C23 الگوریتم‌های زیر برای این دو نوع عملیات وجود دارند:

| الگوریتم                  | جهت عملیات    |
| ------------------------- | ------------- |
| `std::ranges::fold_left`  | از چپ به راست |
| `std::ranges::fold_right` | از راست به چپ |

نکته مهم این است که Left Fold و Right Fold صرفاً دو روش متفاوت برای پیمایش نیستند؛ بلکه ساختار تودرتوی عملیات ترکیب عناصر نیز در آن‌ها متفاوت است.

## **بررسی تفاوت Fold و Reduce**

یکی از نکات مهم در طراحی الگوریتم‌های ترکیبی، تفاوت بین `Fold` و `Reduce` است.

این دو مفهوم در نگاه اول بسیار شبیه به یکدیگر هستند، اما تفاوت مهمی در ترتیب اجرای عملیات دارند.

### **مفهوم Fold**

در Fold ترتیب ترکیب عناصر مشخص است.

برای مثال، `fold_left` عناصر را دقیقاً از چپ به راست ترکیب می‌کند:

```
(((init + a) + b) + c)
```

بنابراین اگر عملیات ما نسبت به جابه‌جایی یا گروه‌بندی عناصر حساس باشد، ترتیب اجرای عملیات قابل پیش‌بینی خواهد بود.

### **مفهوم Reduce**

الگوریتم `std::reduce` از ++C17 در کتابخانه استاندارد وجود دارد.

برخلاف Fold، این الگوریتم اجازه می‌دهد عملیات ترکیب عناصر با ترتیب و گروه‌بندی متفاوتی انجام شوند.

برای مثال، مجموع چهار عنصر ممکن است به شکل زیر محاسبه شود:

```
(a + b) + (c + d)
```

یا:

```
((a + b) + c) + d
```

این ویژگی امکان استفاده از اجرای موازی و بهینه‌سازی‌های مختلف را فراهم می‌کند.

به همین دلیل عملیات مورد استفاده در `reduce` باید نسبت به ترتیب و گروه‌بندی مجدد سازگار باشد؛ معمولاً عملیات‌هایی مانند جمع و ضرب روی دامنه‌ای که خواص لازم را دارند.

### **مقایسه کاربردی**

| ویژگی                           | `fold_left`       | `reduce`                                                           |
| ------------------------------- | ----------------- | ------------------------------------------------------------------ |
| استاندارد                       | ++C23             | ++C17                                                              |
| ترتیب ترکیب                     | مشخص و چپ به راست | قابل تغییر                                                         |
| مقدار اولیه                     | الزامی            | در Overload دارای مقدار اولیه اختیاری نیست؛ Overloadهای مختلف دارد |
| پشتیبانی از Parallel Execution  | خیر               | بله، با Execution Policy مناسب                                     |
| مناسب برای عملیات حساس به ترتیب | بله               | خیر                                                                |
| سازگار با Ranges                | بله               | خیر، نسخه استاندارد آن الگوریتم Range-based نیست                   |

برای مثال، اگر بخواهیم یک رشته را با جداکننده مشخصی بسازیم، ترتیب ترکیب عناصر اهمیت دارد و `fold_left` انتخاب مناسبی است.

اما اگر بخواهیم مجموع تعداد بسیار زیادی از اعداد را با امکان اجرای موازی محاسبه کنیم، `reduce` می‌تواند انتخاب مناسب‌تری باشد.

## **مقایسه با std::accumulate**

قبل از معرفی الگوریتم‌های Fold در ++C23، یکی از روش‌های رایج برای انجام این عملیات استفاده از `std::accumulate` بود.

این الگوریتم از ++C98 در کتابخانه استاندارد وجود دارد.

برای استفاده از آن باید Header زیر را اضافه کنیم:

```
#include <numeric>
```

مثال محاسبه مجموع عناصر:

```
#include <iostream>
#include <numeric>
#include <vector>

int main() {
    std::vector<int> numbers{1, 2, 3, 4, 5};

    auto result = std::accumulate(
        numbers.begin(),
        numbers.end(),
        0
    );

    std::cout << result << '\n'; // 15
}
```

از نظر مفهوم، `std::accumulate` و `std::ranges::fold_left` بسیار به یکدیگر نزدیک هستند.

هر دو عناصر را به ترتیب از ابتدا تا انتهای مجموعه پردازش می‌کنند و نتیجه هر مرحله را به مرحله بعد انتقال می‌دهند.

با این حال چند تفاوت مهم دارند.

### **تفاوت در نحوه دریافت مجموعه**

در `std::accumulate` باید Iterator ابتدا و انتهای مجموعه را ارسال کنیم:

```
std::accumulate(
    numbers.begin(),
    numbers.end(),
    0
);
```

اما در `std::ranges::fold_left` می‌توانیم مستقیماً خود Range را ارسال کنیم:

```
std::ranges::fold_left(
    numbers,
    0,
    std::plus{}
);
```

این موضوع باعث می‌شود استفاده از الگوریتم جدید با معماری `Ranges` در ++C20 سازگاری بیشتری داشته باشد.

### **تفاوت در نوع خروجی**

یکی از تفاوت‌های مهم این دو الگوریتم به Type Deduction مربوط می‌شود.

در `std::accumulate` نوع نتیجه اساساً از نوع مقدار اولیه تعیین می‌شود.

برای مثال:

```
std::vector<double> values{1.5, 2.5, 3.5};

auto result = std::accumulate(
    values.begin(),
    values.end(),
    0
);
```

در این مثال مقدار اولیه از نوع `int` است؛ بنابراین عملیات انباشت با نوع `int` انجام می‌شود و بخش اعشاری مقادیر در مراحل محاسبه از دست می‌رود.

نتیجه برابر با `6` خواهد بود، نه `7.5`.

اما `fold_left` نوع خروجی را بر اساس نوع نتیجه عملیات Binary تعیین می‌کند.

```
std::vector<double> values{1.5, 2.5, 3.5};

auto result = std::ranges::fold_left(
    values,
    0,
    [](auto accumulator, double value) {
        return accumulator + value;
    }
);
```

در این مثال نوع نتیجه عملیات `double` است و نتیجه نهایی `7.5` خواهد بود.

البته توجه داشته باشید که نوع مقدار اولیه همچنان در تعیین نوع و سازگاری عملیات اهمیت دارد.

### **تفاوت در محدودیت‌های الگوریتم**

الگوریتم `std::accumulate` به Iterator و Sentinel به شکل یک جفت Iterator سازگار نیاز دارد؛ در حالی که `fold_left` از `std::input_iterator` و `std::sentinel_for` استفاده می‌کند.

همچنین `fold_left` با انواع Range سازگار است و می‌تواند با یک `Sentinel` متفاوت از نوع Iterator کار کند.

### **مقایسه نهایی**

| ویژگی                      | `std::accumulate`   | `std::ranges::fold_left` |
| -------------------------- | ------------------- | ------------------------ |
| استاندارد                  | ++C98               | ++C23                    |
| Header                     | `<numeric>`         | `<algorithm>`            |
| دریافت Range مستقیم        | خیر                 | بله                      |
| دریافت Iterator و Sentinel | Iterator و Iterator | Iterator و Sentinel      |
| جهت عملیات                 | چپ به راست          | چپ به راست               |
| نوع نتیجه                  | بر اساس نوع `T`     | بر اساس نوع نتیجه عملیات |
| قابلیت `constexpr`         | بله                 | بله                      |
| پشتیبانی از Input Iterator | بله                 | بله                      |

در پروژه‌های جدید ++C23، اگر به یک عملیات Fold چپ‌گرا نیاز داشته باشیم، `std::ranges::fold_left` انتخاب بسیار مناسبی است.

با این حال `std::accumulate` همچنان در پروژه‌هایی که با نسخه‌های قدیمی‌تر استاندارد کار می‌کنند یا به API قدیمی نیاز دارند، کاربرد دارد.

## **بررسی نوع خروجی در fold_left**

یکی از مهم‌ترین ویژگی‌های `fold_left` نحوه تعیین نوع خروجی آن است.

در این الگوریتم، نوع خروجی الزاماً با نوع مقدار اولیه یکسان نیست.

برای درک بهتر، مثال زیر را بررسی می‌کنیم:

```
#include <algorithm>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{1, 2, 3, 4, 5};

    auto result = std::ranges::fold_left(
        numbers,
        0,
        [](double accumulator, int value) {
            return accumulator + value + 0.5;
        }
    );

    std::cout << result << '\n';
}
```

در این مثال:

- نوع مقدار اولیه `int` است.
- نوع پارامتر `accumulator` برابر با `double` است.
- نوع خروجی Lambda برابر با `double` است.

بنابراین نوع نهایی نتیجه نیز `double` خواهد بود.

به طور کلی، اگر نوع خروجی عملیات Binary را با \\(U\\) نمایش دهیم، نوع نتیجه Fold برابر با نوع Decay شده خروجی عملیات است:

\\[ U = std::decay_t\<decltype(f(init, element))> \\]

البته این رابطه صرفاً برای درک مفهوم است؛ محدودیت‌های واقعی الگوریتم از طریق Concept داخلی `indirectly-binary-left-foldable` اعمال می‌شوند.

### **نکته مهم درباره تبدیل نوع**

در هر مرحله، نتیجه عملیات باید با نوعی که برای مرحله بعدی لازم است سازگار باشد.

بنابراین نمی‌توانیم انتظار داشته باشیم که صرفاً با تغییر نوع پارامتر Lambda، هر نوع تبدیلی به صورت خودکار انجام شود.

برای مثال، اگر مقدار اولیه از نوعی باشد که به نوع ورودی عملیات تبدیل نمی‌شود، ممکن است الگوریتم اصلاً قابل استفاده نباشد.

همچنین اگر نوع خروجی عملیات به شکلی باشد که نتوان آن را در مراحل بعدی به عنوان Accumulator استفاده کرد، محدودیت‌های Type Compatibility مانع کامپایل خواهند شد.

## **کاربردهای عملی fold_left**

تا اینجا با مفهوم اصلی الگوریتم آشنا شدیم. در ادامه چند کاربرد واقعی را بررسی می‌کنیم.

### **محاسبه مجموع عناصر**

یکی از ساده‌ترین کاربردهای Fold محاسبه مجموع عناصر یک مجموعه است.

```
#include <algorithm>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{10, 20, 30, 40, 50};

    auto sum = std::ranges::fold_left(
        numbers,
        0,
        [](int accumulator, int value) {
            return accumulator + value;
        }
    );

    std::cout << sum << '\n'; // 150
}
```

در این مثال هر عنصر به مقدار قبلی اضافه می‌شود.

البته برای چنین کاربرد ساده‌ای می‌توان از `std::accumulate` نیز استفاده کرد.

### **محاسبه حاصل‌ضرب عناصر**

با تغییر عملیات Binary می‌توان حاصل‌ضرب عناصر را محاسبه کرد.

```
#include <algorithm>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{2, 3, 4, 5};

    auto product = std::ranges::fold_left(
        numbers,
        1,
        [](int accumulator, int value) {
            return accumulator * value;
        }
    );

    std::cout << product << '\n'; // 120
}
```

در این مثال مقدار اولیه باید `1` باشد؛ زیرا ضرب هر عدد در یک، مقدار آن را تغییر نمی‌دهد.

### **محاسبه مجموع با شرط خاص**

یکی دیگر از کاربردهای مفید Fold، محاسبه مجموع عناصر واجد شرایط است.

فرض کنید می‌خواهیم فقط اعداد زوج را جمع کنیم:

```
#include <algorithm>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{1, 2, 3, 4, 5, 6, 7, 8};

    auto sum = std::ranges::fold_left(
        numbers,
        0,
        [](int accumulator, int value) {
            return accumulator + (value % 2 == 0 ? value : 0);
        }
    );

    std::cout << sum << '\n'; // 20
}
```

در این مثال Lambda بررسی می‌کند که آیا مقدار فعلی زوج است یا خیر.

اگر مقدار زوج باشد، به Accumulator اضافه می‌شود؛ در غیر این صورت مقدار صفر به آن اضافه خواهد شد.

### **شمارش عناصر با یک شرط**

برای شمارش تعداد اعداد مثبت می‌توان از Fold استفاده کرد:

```
#include <algorithm>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{-2, 5, 0, 8, -4, 3, 7};

    auto count = std::ranges::fold_left(
        numbers,
        0,
        [](int accumulator, int value) {
            return accumulator + (value > 0 ? 1 : 0);
        }
    );

    std::cout << count << '\n'; // 4
}
```

در این مثال Accumulator تعداد عناصر مثبت را نگهداری می‌کند.

### **ترکیب رشته‌ها**

یکی از کاربردهای جالب Fold ترکیب چند رشته با یکدیگر است.

```
#include <algorithm>
#include <iostream>
#include <string>
#include <vector>

int main() {
    std::vector<std::string> words{
        "Modern",
        "C++",
        "Programming"
    };

    auto result = std::ranges::fold_left(
        words,
        std::string{},
        [](std::string accumulator, const std::string& word) {
            if (!accumulator.empty()) {
                accumulator += ' ';
            }

            accumulator += word;
            return accumulator;
        }
    );

    std::cout << result << '\n';
    // Modern C++ Programming
}
```

در این مثال رشته‌ها به ترتیب با یک فاصله به یکدیگر متصل می‌شوند.

نکته مهم این است که ترتیب عناصر حفظ می‌شود؛ بنابراین نتیجه دقیقاً مطابق ترتیب اولیه Range خواهد بود.

### **ساخت یک ساختار داده جدید**

Fold محدود به عملیات ریاضی نیست.

می‌توانیم از آن برای ساخت یک شیء جدید با استفاده از عناصر یک مجموعه نیز استفاده کنیم.

برای مثال، فرض کنید می‌خواهیم اطلاعات چند کاربر را در یک `unordered_map` جمع‌آوری کنیم.

```
#include <algorithm>
#include <iostream>
#include <string>
#include <unordered_map>
#include <vector>

struct User {
    int id;
    std::string name;
};

int main() {
    std::vector<User> users{
        {1, "Ali"},
        {2, "Sara"},
        {3, "Reza"}
    };

    auto result = std::ranges::fold_left(
        users,
        std::unordered_map<int, std::string>{},
        [](auto accumulator, const User& user) {
            accumulator.emplace(user.id, user.name);
            return accumulator;
        }
    );

    for (const auto& [id, name] : result) {
        std::cout << id << ": " << name << '\n';
    }
}
```

در این مثال Accumulator یک `unordered_map` است.

در هر مرحله اطلاعات کاربر فعلی به Map اضافه می‌شود و Map به عنوان نتیجه مرحله جاری بازگردانده می‌شود.

البته برای مجموعه‌های بزرگ باید به هزینه انتقال و کپی Accumulator توجه داشته باشیم؛ این موضوع در بخش نکات Performance بررسی خواهد شد.

## **بررسی مقدار اولیه و Range خالی**

یکی از نکات مهم در استفاده از `fold_left` رفتار آن در برابر Range خالی است.

فرض کنید مجموعه‌ای هیچ عنصری نداشته باشد:

```
std::vector<int> numbers;
```

در این حالت الگوریتم هیچ عملیاتی اجرا نمی‌کند و مستقیماً مقدار اولیه را بازمی‌گرداند.

```
auto result = std::ranges::fold_left(
    numbers,
    100,
    std::plus{}
);
```

نتیجه:

```
100
```

این رفتار کاملاً منطقی است؛ زیرا هیچ عنصری برای ترکیب با مقدار اولیه وجود ندارد.

### **انتخاب مقدار اولیه مناسب**

انتخاب مقدار اولیه اهمیت زیادی دارد.

در عملیات جمع، مقدار اولیه مناسب صفر است:

```
std::ranges::fold_left(numbers, 0, std::plus{});
```

در عملیات ضرب، مقدار اولیه مناسب یک است:

```
std::ranges::fold_left(numbers, 1, std::multiplies{});
```

به این مقادیر در مباحث ریاضی و جبر، Identity Element گفته می‌شود.

به طور کلی Identity Element مقداری است که ترکیب آن با یک مقدار دیگر، آن مقدار را تغییر نمی‌دهد.

برای مثال:

\\[ a + 0 = a \\]

\\[ a \times 1 = a \\]

البته `fold_left` الزاماً به یک Identity Element نیاز ندارد؛ هر مقدار اولیه‌ای که از نظر منطقی برای مسئله مناسب باشد، قابل استفاده است.

برای مثال، محاسبه مجموع اعداد همراه با یک مقدار پایه یا محاسبه یک نتیجه وابسته به وضعیت اولیه، نیازی به Identity Element ندارد.

## **بررسی مفهوم Accumulator**

در مثال‌های قبلی بارها از متغیری به نام `accumulator` استفاده کردیم.

Accumulator در واقع مقداری است که نتیجه محاسبات قبلی را نگهداری می‌کند.

برای مثال، در محاسبه مجموع:

```
numbers = [2, 4, 6, 8]

init = 0

Step 1: accumulator = 0 + 2 = 2
Step 2: accumulator = 2 + 4 = 6
Step 3: accumulator = 6 + 6 = 12
Step 4: accumulator = 12 + 8 = 20
```

بنابراین Accumulator در هر مرحله به‌روزرسانی می‌شود.

نکته مهم این است که Accumulator لزوماً نباید از همان نوع عناصر Range باشد.

برای مثال:

```
std::vector<int> numbers{1, 2, 3, 4, 5};

auto result = std::ranges::fold_left(
    numbers,
    std::string{},
    [](std::string accumulator, int value) {
        accumulator += std::to_string(value);
        return accumulator;
    }
);
```

در این مثال:

- عناصر Range از نوع `int` هستند.
- Accumulator از نوع `std::string` است.
- نتیجه نهایی نیز از نوع `std::string` خواهد بود.

خروجی:

```
12345
```

این قابلیت یکی از ویژگی‌های بسیار مهم Fold است؛ زیرا به ما اجازه می‌دهد اطلاعات یک مجموعه را به ساختاری کاملاً متفاوت تبدیل کنیم.

## **بررسی Overloadهای fold_left**

الگوریتم `std::ranges::fold_left` دو شکل اصلی فراخوانی دارد.

### **استفاده از Range**

در این حالت خود Range را به الگوریتم ارسال می‌کنیم:

```
auto result = std::ranges::fold_left(
    numbers,
    0,
    std::plus{}
);
```

در این Overload، الگوریتم به صورت داخلی از `ranges::begin` و `ranges::end` برای دریافت محدوده استفاده می‌کند.

### **استفاده از Iterator و Sentinel**

در این حالت می‌توانیم محدوده مورد نظر را با Iterator ابتدا و Sentinel انتها مشخص کنیم:

```
auto result = std::ranges::fold_left(
    numbers.begin(),
    numbers.end(),
    0,
    std::plus{}
);
```

مزیت این روش این است که می‌توانیم فقط بخشی از یک مجموعه را پردازش کنیم.

برای مثال:

```
auto result = std::ranges::fold_left(
    numbers.begin() + 1,
    numbers.begin() + 4,
    0,
    std::plus{}
);
```

در این مثال فقط عناصر واقع در محدوده زیر پردازش می‌شوند:

```
[1, 2, 3]
```

البته این مثال فرض می‌کند که `numbers` دارای Iterator تصادفی و حداقل چهار عنصر است.

نکته مهم این است که در Overload دوم، نوع Sentinel الزاماً نباید با نوع Iterator یکسان باشد.

این ویژگی با طراحی `Ranges` در ++C20 سازگار است و امکان کار با انواع مختلف Range را فراهم می‌کند.

## **بررسی محدودیت‌های Iterator**

الگوریتم `fold_left` به یک `input_range` یا یک جفت `input_iterator` و `sentinel_for` نیاز دارد.

این موضوع اهمیت زیادی دارد؛ زیرا برخلاف برخی الگوریتم‌های قدیمی، نیازی نیست Range حتماً از نوع `Forward Range` یا `Random Access Range` باشد.

برای مثال، می‌توان از آن روی یک Input Range استفاده کرد که عناصر را به صورت تدریجی تولید می‌کند.

```
#include <algorithm>
#include <iostream>
#include <ranges>

int main() {
    auto numbers = std::views::iota(1, 6);

    auto result = std::ranges::fold_left(
        numbers,
        0,
        std::plus{}
    );

    std::cout << result << '\n'; // 15
}
```

در این مثال `std::views::iota` یک Range شامل اعداد ۱ تا ۵ تولید می‌کند.

نکته جالب این است که برای استفاده از `fold_left` نیازی به ساخت یک `vector` یا ذخیره کردن تمام عناصر در حافظه نداریم.

الگوریتم می‌تواند عناصر را به صورت تدریجی دریافت و پردازش کند.

این ویژگی برای کار با داده‌های تولیدشده به صورت Lazy بسیار مفید است.

البته Range باید محدود و قابل پیمایش تا پایان باشد؛ استفاده از یک Range بی‌نهایت بدون سازوکار توقف، عملیات Fold را به پایان نمی‌رساند.

## **بررسی محدودیت‌های Binary Operation**

عملیات ارسال‌شده به `fold_left` باید شرایط مشخصی داشته باشد.

این عملیات باید بتواند دو مقدار را دریافت کند:

- مقدار Accumulator
- عنصر فعلی Range

و یک نتیجه معتبر برای مرحله بعد تولید کند.

در استاندارد ++C23 این شرایط از طریق Concept داخلی زیر تعریف شده است:

```
indirectly-binary-left-foldable
```

این Concept یک Concept قابل استفاده مستقیم در API عمومی نیست و صرفاً برای مشخص کردن محدودیت‌های الگوریتم در متن استاندارد تعریف شده است.

از نظر مفهومی، چند شرط مهم وجود دارد:

- عملیات باید قابل فراخوانی با نوع Accumulator و مقدار قابل خواندن از Iterator باشد.
- نتیجه عملیات باید قابل استفاده در مرحله بعدی Fold باشد.
- نوع نتیجه باید با الزامات Move و Conversion مورد نیاز الگوریتم سازگار باشد.
- عملیات باید شرایط لازم برای فراخوانی با مقادیر مورد انتظار را داشته باشد.

به همین دلیل ممکن است یک Lambda در ظاهر معتبر به نظر برسد، اما به دلیل ناسازگاری نوع خروجی با مراحل بعدی، نتوان از آن در `fold_left` استفاده کرد.

## **بررسی Performance و مدیریت حافظه**

یکی از نکات مهم در استفاده حرفه‌ای از Fold، توجه به هزینه‌های مربوط به Accumulator است.

در مثال‌های ساده، Accumulator معمولاً یک عدد صحیح یا اعشاری است و انتقال آن هزینه قابل توجهی ندارد.

اما در مثال‌هایی که Accumulator یک شیء بزرگ مانند `std::string`، `std::vector` یا `std::unordered_map` است، شرایط متفاوت خواهد بود.

### **هزینه انتقال Accumulator**

فرض کنید چنین عملیاتی داریم:

```
auto result = std::ranges::fold_left(
    numbers,
    std::string{},
    [](std::string accumulator, int value) {
        accumulator += std::to_string(value);
        return accumulator;
    }
);
```

در این مثال Accumulator به صورت Value دریافت می‌شود.

در نتیجه، هزینه‌های Move و گاهی Allocation می‌توانند در اجرای الگوریتم نقش داشته باشند.

این موضوع لزوماً به معنای کپی شدن کامل رشته در هر مرحله نیست؛ کامپایلر و Move Semantics می‌توانند هزینه‌ها را کاهش دهند.

با این حال برای داده‌های بزرگ باید هزینه واقعی را اندازه‌گیری کنیم.

### **استفاده از Reference برای کاهش هزینه**

یک روش جایگزین این است که Accumulator را به صورت Reference دریافت کنیم و همان شیء را تغییر دهیم.

```
auto result = std::ranges::fold_left(
    numbers,
    std::string{},
    [](std::string& accumulator, int value) -> std::string& {
        accumulator += std::to_string(value);
        return accumulator;
    }
);
```

اما این روش با محدودیت مهمی مواجه است.

الگوریتم `fold_left` نوع نتیجه را به صورت Decayed Type در نظر می‌گیرد و شرایط Concept آن نیز باید برقرار باشند. بنابراین نمی‌توان صرفاً با بازگرداندن Reference به Accumulator انتظار داشت که یک الگوریتم Fold با خروجی Reference داشته باشیم.

در چنین شرایطی بهتر است از یک Reference Wrapper برای نگهداری وضعیت خارجی استفاده کنیم یا اصلاً از یک حلقه معمولی استفاده کنیم.

برای مثال:

```
std::string result;

for (int value : numbers) {
    result += std::to_string(value);
}
```

این روش در مواردی که هدف صرفاً تغییر یک شیء موجود است، ساده‌تر و شفاف‌تر خواهد بود.

### **جلوگیری از کپی‌های غیرضروری**

برای Accumulatorهای بزرگ بهتر است چند نکته را در نظر بگیریم:

- تا حد امکان از ساخت اشیای موقت غیرضروری جلوگیری کنیم.
- در صورت امکان ظرفیت حافظه را از قبل رزرو کنیم.
- هزینه Move و Copy را در طراحی Lambda بررسی کنیم.
- برای عملیات دارای State پیچیده، استفاده از حلقه معمولی را نیز در نظر بگیریم.

همیشه استفاده از Fold به معنای سریع‌تر بودن برنامه نیست.

هدف اصلی این الگوریتم بیان واضح عملیات ترکیب عناصر است.

## **بررسی constexpr بودن fold_left**

یکی از قابلیت‌های مهم الگوریتم `fold_left` این است که به صورت `constexpr` تعریف شده است.

بنابراین در شرایط مناسب می‌توان از آن در محاسبات زمان کامپایل استفاده کرد.

برای مثال:

```
#include <algorithm>
#include <array>

constexpr auto numbers = std::array{1, 2, 3, 4, 5};

constexpr int result = std::ranges::fold_left(
    numbers,
    0,
    [](int accumulator, int value) {
        return accumulator + value;
    }
);

static_assert(result == 15);

int main() {}
```

در این مثال:

- Range به صورت `constexpr` تعریف شده است.
- عملیات Lambda نیز قابلیت اجرا در زمان کامپایل دارد.
- نتیجه Fold در زمان کامپایل محاسبه می‌شود.
- `static_assert` درستی نتیجه را بررسی می‌کند.

البته `constexpr` بودن تابع به این معنا نیست که هر نوع عملیاتی را می‌توان در زمان کامپایل اجرا کرد.

تمام عملیات مورد استفاده و نوع Accumulator باید شرایط لازم برای Constant Evaluation را داشته باشند.

## **بررسی ترتیب اجرای عملیات و Side Effect**

یکی از نکات بسیار مهم در استفاده از `fold_left`، رفتار آن در برابر Side Effect است.

فرض کنید Lambda علاوه بر محاسبه نتیجه، یک عملیات دیگر نیز انجام می‌دهد:

```
auto result = std::ranges::fold_left(
    numbers,
    0,
    [](int accumulator, int value) {
        std::cout << value << '\n';
        return accumulator + value;
    }
);
```

در این مثال هر عنصر هنگام پردازش چاپ می‌شود.

از آنجا که `fold_left` یک Left Fold ترتیبی است، فراخوانی عملیات Binary به ترتیب عناصر Range انجام می‌شود.

بنابراین خروجی عناصر به ترتیب پیمایش خواهد بود.

با این حال بهتر است عملیات Fold تا حد امکان بدون Side Effectهای غیرضروری طراحی شود.

چرا؟

زیرا وقتی Lambda علاوه بر تولید نتیجه، مسئول تغییر State خارجی، نوشتن در فایل، ارسال پیام یا تغییر اشیای دیگر باشد، خوانایی و تست‌پذیری کد کاهش پیدا می‌کند.

در بسیاری از موارد بهتر است عملیات محاسباتی را از Side Effectها جدا نگه داریم.

## **بررسی مجموعه الگوریتم‌های Fold در ++C23**

استاندارد ++C23 تنها `fold_left` را معرفی نکرده است؛ بلکه مجموعه‌ای از الگوریتم‌های مرتبط را به کتابخانه استاندارد اضافه کرده است.

شناخت این الگوریتم‌ها به انتخاب ابزار مناسب کمک می‌کند.

| الگوریتم                    | جهت ترکیب  | مقدار اولیه     | نوع خروجی                       |
| --------------------------- | ---------- | --------------- | ------------------------------- |
| `fold_left`                 | چپ به راست | مقدار ارسال‌شده | نتیجه Fold                      |
| `fold_right`                | راست به چپ | مقدار ارسال‌شده | نتیجه Fold                      |
| `fold_left_first`           | چپ به راست | اولین عنصر      | `std::optional`                 |
| `fold_right_last`           | راست به چپ | آخرین عنصر      | `std::optional`                 |
| `fold_left_with_iter`       | چپ به راست | مقدار ارسال‌شده | نتیجه به همراه Iterator         |
| `fold_left_first_with_iter` | چپ به راست | اولین عنصر      | نتیجه اختیاری به همراه Iterator |

در ادامه تفاوت مهم این الگوریتم‌ها را بررسی می‌کنیم.

### **معرفی fold_left_first**

گاهی اوقات نمی‌خواهیم مقدار اولیه‌ای به الگوریتم ارسال کنیم.

برای مثال، فرض کنید می‌خواهیم مجموع عناصر یک مجموعه را محاسبه کنیم، اما نمی‌خواهیم مقدار صفر را به عنوان مقدار اولیه تعیین کنیم.

در این شرایط می‌توانیم از `fold_left_first` استفاده کنیم.

```
#include <algorithm>
#include <iostream>
#include <optional>
#include <vector>

int main() {
    std::vector<int> numbers{10, 20, 30, 40};

    auto result = std::ranges::fold_left_first(
        numbers,
        std::plus{}
    );

    if (result) {
        std::cout << *result << '\n'; // 100
    }
}
```

در این الگوریتم اولین عنصر مجموعه به عنوان مقدار اولیه استفاده می‌شود.

بنابراین عملیات از عنصر دوم شروع خواهد شد.

ساختار محاسبه به شکل زیر است:

```
10 + 20 = 30
30 + 30 = 60
60 + 40 = 100
```

نکته مهم این است که اگر Range خالی باشد، هیچ مقدار اولیه‌ای وجود ندارد؛ بنابراین نتیجه از نوع `std::optional` خواهد بود و مقدار `std::nullopt` بازگردانده می‌شود.

### **معرفی fold_right**

الگوریتم `fold_right` مشابه `fold_left` است، با این تفاوت که عملیات ترکیب عناصر از راست به چپ انجام می‌شود.

```
#include <algorithm>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{10, 20, 30};

    auto result = std::ranges::fold_right(
        numbers,
        100,
        [](int value, int accumulator) {
            return value - accumulator;
        }
    );

    std::cout << result << '\n';
}
```

در این الگوریتم ترتیب پارامترهای عملیات نیز با `fold_left` متفاوت است.

در `fold_left` عملیات به شکل زیر است:

```
operation(accumulator, value);
```

اما در `fold_right` عملیات به شکل زیر است:

```
operation(value, accumulator);
```

این تفاوت به دلیل ساختار Right Fold است.

### **معرفی fold_right_last**

این الگوریتم مشابه `fold_right` است، اما به مقدار اولیه نیاز ندارد.

در عوض، آخرین عنصر Range به عنوان مقدار اولیه استفاده می‌شود.

اگر Range خالی باشد، نتیجه `std::nullopt` خواهد بود.

```
#include <algorithm>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{10, 20, 30};

    auto result = std::ranges::fold_right_last(
        numbers,
        [](int value, int accumulator) {
            return value - accumulator;
        }
    );

    if (result) {
        std::cout << *result << '\n';
    }
}
```

این الگوریتم برای مواقعی مناسب است که می‌خواهیم عملیات Right Fold داشته باشیم، اما نمی‌خواهیم مقدار اولیه جداگانه‌ای تعیین کنیم.

### **معرفی fold_left_with_iter**

گاهی اوقات علاوه بر نتیجه Fold، به Iterator انتهای Range نیز نیاز داریم.

برای چنین شرایطی الگوریتم `fold_left_with_iter` طراحی شده است.

```
#include <algorithm>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{1, 2, 3, 4, 5};

    auto result = std::ranges::fold_left_with_iter(
        numbers,
        0,
        std::plus{}
    );

    std::cout << result.value << '\n'; // 15

    if (result.in == numbers.end()) {
        std::cout << "Range processed completely\n";
    }
}
```

خروجی این الگوریتم یک شیء از نوع `std::ranges::in_value_result` است که دو عضو مهم دارد:

- `in`: Iterator مربوط به انتهای پردازش
- `value`: نتیجه Fold

در Overload مربوط به Range، نوع Iterator خروجی از طریق `borrowed_iterator_t` تعیین می‌شود.

این موضوع برای مدیریت طول عمر Range اهمیت دارد.

برای مثال، اگر یک Temporary Range به الگوریتم ارسال شود، نمی‌توان انتظار داشت Iterator خروجی به یک شیء موقت از بین رفته اشاره کند.

در چنین شرایطی نوع Iterator خروجی ممکن است `std::ranges::dangling` باشد.

### **معرفی fold_left_first_with_iter**

این الگوریتم ترکیبی از قابلیت‌های `fold_left_first` و `fold_left_with_iter` است.

یعنی علاوه بر انجام Left Fold بدون مقدار اولیه، Iterator انتهای پردازش را نیز بازمی‌گرداند.

```
#include <algorithm>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{1, 2, 3, 4, 5};

    auto result = std::ranges::fold_left_first_with_iter(
        numbers,
        std::plus{}
    );

    if (result.value) {
        std::cout << *result.value << '\n'; // 15
    }

    if (result.in == numbers.end()) {
        std::cout << "Range processed completely\n";
    }
}
```

در این الگوریتم عضو `value` از نوع `std::optional` است؛ زیرا ممکن است Range خالی باشد.

## **بررسی تفاوت fold_left و fold_left_first**

یکی از اشتباهات رایج، تصور یکسان بودن این دو الگوریتم است.

تفاوت اصلی آن‌ها در نحوه شروع عملیات است.

برای مثال، در `fold_left` باید مقدار اولیه را مشخص کنیم:

```
auto result = std::ranges::fold_left(
    numbers,
    0,
    std::plus{}
);
```

اما در `fold_left_first` اولین عنصر مجموعه به عنوان مقدار اولیه در نظر گرفته می‌شود:

```
auto result = std::ranges::fold_left_first(
    numbers,
    std::plus{}
);
```

تفاوت این دو روش زمانی اهمیت بیشتری پیدا می‌کند که:

- نوع داده یک مقدار اولیه طبیعی و مشخص ندارد.
- می‌خواهیم اولین عنصر را بدون ترکیب با یک مقدار مصنوعی حفظ کنیم.
- Range ممکن است خالی باشد.
- می‌خواهیم نتیجه خالی بودن Range را به صورت `std::optional` مدیریت کنیم.

## **نکات مهم و اشتباهات رایج**

### **انتخاب مقدار اولیه با نوع نامناسب**

یکی از رایج‌ترین اشتباهات، انتخاب مقدار اولیه با نوع نامناسب است.

برای مثال، در عملیات مربوط به اعداد اعشاری، انتخاب مقدار اولیه از نوع `int` ممکن است باعث شود نتیجه عملیات به شکل ناخواسته به نوع دیگری تبدیل شود.

بهتر است نوع مقدار اولیه را متناسب با نوع محاسبات انتخاب کنیم.

### **تصور یکسان بودن Fold و Reduce**

این دو الگوریتم از نظر ترتیب اجرای عملیات تفاوت مهمی دارند.

اگر عملیات ما به ترتیب عناصر حساس باشد، استفاده از `std::reduce` ممکن است نتیجه متفاوتی تولید کند.

### **استفاده از Fold برای عملیات پیچیده و دارای Side Effect**

اگر Lambda مسئول تغییر چندین شیء خارجی، مدیریت منابع یا اجرای عملیات پیچیده باشد، ممکن است یک حلقه معمولی خواناتر و قابل نگهداری‌تر باشد.

### **نادیده گرفتن Range خالی**

در `fold_left` مقدار اولیه در صورت خالی بودن Range بازگردانده می‌شود.

اما در `fold_left_first` و `fold_right_last` نتیجه خالی بودن Range با `std::optional` مشخص می‌شود.

این تفاوت باید در طراحی کد در نظر گرفته شود.

### **تصور امکان اجرای موازی fold_left**

الگوریتم `fold_left` یک عملیات ترتیبی است و Overload دارای Execution Policy برای اجرای موازی ندارد.

اگر هدف اجرای موازی عملیات Reduction باشد، باید الگوریتم‌های مناسب دیگری مانند `std::reduce` را بررسی کنیم.

### **نادیده گرفتن هزینه Accumulatorهای بزرگ**

اگر Accumulator یک شیء بزرگ باشد، نحوه انتقال، کپی و تخصیص حافظه می‌تواند روی Performance تأثیر بگذارد.

در چنین مواردی باید پیاده‌سازی واقعی را بررسی کنیم و صرفاً بر اساس ظاهر کوتاه‌تر کد تصمیم نگیریم.

## **بررسی پیچیدگی زمانی**

پیچیدگی زمانی `fold_left` به تعداد عناصر Range وابسته است.

اگر تعداد عناصر را با \\(n\\) نمایش دهیم، عملیات Binary دقیقاً به تعداد عناصر Range فراخوانی می‌شود.

بنابراین:

\\[ Time\ Complexity = O(n) \\]

البته این پیچیدگی صرفاً تعداد فراخوانی‌های عملیات را در نظر می‌گیرد.

اگر خود عملیات Binary پیچیدگی بیشتری داشته باشد، هزینه واقعی اجرای الگوریتم نیز افزایش خواهد یافت.

برای مثال، اگر در هر مرحله یک رشته بزرگ ایجاد کنیم، هزینه کپی و تخصیص حافظه می‌تواند باعث شود پیچیدگی واقعی بیشتر از \\(O(n)\\) باشد.

از نظر تعداد فراخوانی‌ها:

| تعداد عناصر | تعداد فراخوانی عملیات |
| ----------- | --------------------- |
| ۰           | ۰                     |
| ۱           | ۱                     |
| ۵           | ۵                     |
| ۱۰۰         | ۱۰۰                   |
| \\(n\\)     | \\(n\\)               |

## **بررسی پشتیبانی کامپایلرها**

از آنجا که `std::ranges::fold_left` بخشی از استاندارد ++C23 است، برای استفاده از آن باید کامپایلری داشته باشیم که این قابلیت را در کتابخانه استاندارد خود پیاده‌سازی کرده باشد.

نکته مهم این است که پشتیبانی از زبان ++C23 و پشتیبانی از تمام قابلیت‌های کتابخانه استاندارد ++C23 الزاماً یکسان نیست.

ممکن است کامپایلر از برخی قابلیت‌های زبان پشتیبانی کند، اما نسخه کتابخانه استاندارد همراه آن هنوز الگوریتم‌های Fold را ارائه نکرده باشد.

برای بررسی پشتیبانی این قابلیت می‌توان از Feature-Test Macro زیر استفاده کرد:

```
#include <algorithm>

#if defined(__cpp_lib_ranges_fold) && __cpp_lib_ranges_fold >= 202207L
    // C++23 Ranges Fold algorithms are available
#else
    #error "Ranges Fold algorithms are not supported"
#endif
```

مقدار Feature-Test Macro مربوط به این قابلیت برابر با `202207L` است.

همچنین می‌توان وضعیت پشتیبانی را در مستندات کتابخانه استاندارد مورد استفاده و جدول‌های Compiler Support بررسی کرد.

## **جمع‌بندی**

الگوریتم `std::ranges::fold_left` یکی از قابلیت‌های مفید اضافه‌شده به کتابخانه استاندارد در ++C23 است.

این الگوریتم یک الگوی عمومی برای ترکیب عناصر یک Range به صورت ترتیبی و از چپ به راست ارائه می‌دهد.

مهم‌ترین ویژگی‌های آن عبارت‌اند از:

- دریافت مستقیم Range یا Iterator و Sentinel
- امکان استفاده از انواع مختلف Input Range
- تعیین مقدار اولیه توسط برنامه‌نویس
- امکان متفاوت بودن نوع Accumulator با نوع عناصر Range
- تعیین نوع نتیجه بر اساس خروجی عملیات Binary
- پشتیبانی از `constexpr`
- سازگاری با Lambdaها و Function Objectها
- امکان استفاده برای محاسبات ریاضی و ساخت ساختارهای داده پیچیده
- تضمین ترتیب اجرای عملیات از چپ به راست

در کنار این الگوریتم، آشنایی با `fold_right`، `fold_left_first`، `fold_right_last` و `fold_left_with_iter` نیز اهمیت دارد؛ زیرا هرکدام برای شرایط متفاوتی طراحی شده‌اند.

در نهایت، انتخاب بین `fold_left`، `std::accumulate`، `std::reduce` و یک حلقه معمولی باید بر اساس نیاز واقعی مسئله، ترتیب عملیات، نوع داده‌ها، Performance و خوانایی کد انجام شود.

`fold_left` قرار نیست جایگزین تمام حلقه‌های برنامه‌نویسی شود؛ بلکه ابزاری استاندارد و قدرتمند برای بیان واضح عملیات ترکیب عناصر است.

## **منابع و مراجع**

- [cppreference – std::ranges::fold_left](https://en.cppreference.com/w/cpp/algorithm/ranges/fold_left?utm_source=chatgpt.com)
- [cppreference – std::ranges::fold_right](https://en.cppreference.com/w/cpp/algorithm/ranges/fold_right?utm_source=chatgpt.com)
- [cppreference – std::ranges::fold_left_first](https://en.cppreference.com/w/cpp/algorithm/ranges/fold_left_first?utm_source=chatgpt.com)
- [cppreference – std::ranges::fold_left_with_iter](https://en.cppreference.com/w/cpp/algorithm/ranges/fold_left_with_iter?utm_source=chatgpt.com)
- [cppreference – std::accumulate](https://en.cppreference.com/w/cpp/algorithm/accumulate?utm_source=chatgpt.com)
- [cppreference – std::reduce](https://en.cppreference.com/w/cpp/algorithm/reduce?utm_source=chatgpt.com)
- [C++ Working Draft](https://eel.is/c++draft/algorithms?utm_source=chatgpt.com)
- [C++ Standard – WG21](https://www.open-std.org/jtc1/sc22/wg21/?utm_source=chatgpt.com)

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>