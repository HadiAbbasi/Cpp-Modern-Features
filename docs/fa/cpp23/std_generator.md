<div align="center">

[🇺🇸 English](../../en/cpp23/std_generator.md) | [🇮🇷 فارسی](./std_generator.md)

</div>

---

# **معرفی std::generator در ++C23**

## **مقدمه**

یکی از قابلیت‌های مهم اضافه‌شده به Standard Library در استاندارد ++C23، نوع `std::generator` است که امکان پیاده‌سازی **Coroutineهای مولد (Generator Coroutines)** را به شکلی استاندارد، ساده و خوانا فراهم می‌کند.

در برنامه‌نویسی روزمره، معمولاً برای تولید مجموعه‌ای از مقادیر از Containerهایی مانند `std::vector`، `std::list` یا `std::array` استفاده می‌کنیم. در این روش، مقادیر ابتدا تولید و در یک Container ذخیره می‌شوند و سپس مصرف‌کننده آن‌ها را دریافت می‌کند.

اما همیشه لازم نیست تمام مقادیر از ابتدا تولید و در حافظه ذخیره شوند. گاهی بهتر است مقدار بعدی دقیقاً زمانی تولید شود که مصرف‌کننده به آن نیاز دارد.

برای مثال، فرض کنید می‌خواهیم اعداد یک بازه بسیار بزرگ را پردازش کنیم. استفاده از `std::vector` برای ذخیره تمام اعداد می‌تواند حافظه زیادی مصرف کند، درحالی‌که ممکن است مصرف‌کننده فقط به چند مقدار ابتدایی نیاز داشته باشد.

در چنین شرایطی، مفهوم **Lazy Evaluation** اهمیت پیدا می‌کند؛ یعنی مقادیر تنها هنگام درخواست مصرف‌کننده تولید شوند.

قابلیت `std::generator` دقیقاً برای چنین الگوهایی طراحی شده است. این نوع با استفاده از مکانیزم Coroutineهای استاندارد ++C20، امکان تولید مقادیر به‌صورت مرحله‌ای (On-Demand) را فراهم می‌کند.

به کمک `std::generator` می‌توان تابعی نوشت که ظاهری شبیه یک تابع معمولی دارد، اما به‌جای برگرداندن یک مقدار نهایی، در طول اجرای خود چندین مقدار تولید می‌کند. هر بار که مقدار جدیدی تولید می‌شود، اجرای Coroutine متوقف می‌شود و کنترل به مصرف‌کننده بازمی‌گردد.

## **مفهوم Generator چیست؟**

در برنامه‌نویسی، Generator نوعی تابع یا سازوکار تولیدکننده مقادیر است که می‌تواند در طول یک اجرا، چندین مقدار را به‌صورت متوالی تولید کند.

تفاوت اصلی Generator با یک تابع معمولی در نحوه بازگرداندن مقادیر است.

یک تابع معمولی معمولاً با استفاده از `return` یک مقدار را به فراخواننده برمی‌گرداند و اجرای آن به پایان می‌رسد.

اما Generator می‌تواند با استفاده از مکانیزمی مانند `co_yield` یک مقدار را تولید کند، اجرای خود را موقتاً متوقف کند و بعداً دقیقاً از همان نقطه ادامه دهد.

برای درک بهتر، فرض کنید تابعی داریم که اعداد ۱ تا ۵ را تولید می‌کند.

در روش معمولی، ممکن است تمام اعداد را ابتدا در یک `std::vector` قرار دهیم:

```
#include <iostream>
#include <vector>

std::vector<int> generateNumbers() {
    return {1, 2, 3, 4, 5};
}

int main() {
    for (int number : generateNumbers()) {
        std::cout << number << '\n';
    }
}
```

در این روش، تمام اعداد پیش از شروع حلقه تولید و در حافظه ذخیره شده‌اند.

اما در روش Generator، می‌توان هر عدد را تنها زمانی تولید کرد که مصرف‌کننده درخواست مقدار بعدی را داشته باشد.

این تفاوت در مجموعه‌های بزرگ، جریان‌های داده (Data Streams)، پردازش فایل‌های حجیم و الگوریتم‌های تولید دنباله اهمیت زیادی دارد.

## **ارتباط Generator با Coroutine**

برای درک `std::generator` ابتدا باید با مفهوم Coroutine آشنا باشیم.

مفهوم Coroutine در ++C20 به زبان اضافه شد و امکان نوشتن توابعی را فراهم کرد که می‌توانند اجرای خود را متوقف کرده و بعداً از همان نقطه ادامه دهند.

برخلاف Functionهای معمولی، Coroutine الزاماً با رسیدن به یک نقطه توقف، اجرای خود را به پایان نمی‌رساند.

در ++C سه عبارت کلیدی برای کار با Coroutineها وجود دارد:

- `co_await`: برای متوقف کردن Coroutine تا زمان آماده شدن یک عملیات یا نتیجه.
- `co_yield`: برای تولید و ارائه یک مقدار و تعلیق موقت اجرای Coroutine.
- `co_return`: برای پایان دادن به اجرای Coroutine.

نوع `std::generator` از مکانیزم `co_yield` استفاده می‌کند تا مقادیر را به‌صورت متوالی در اختیار مصرف‌کننده قرار دهد.

نکته مهم این است که `std::generator` خودش یک قابلیت مستقل در زبان نیست؛ بلکه یک نوع استاندارد در کتابخانه استاندارد ++C23 است که بر پایه قابلیت Coroutine معرفی‌شده در ++C20 ساخته شده است.

## **نحوه تعریف و استفاده از std::generator**

برای استفاده از `std::generator` باید Header زیر را اضافه کنیم:

```
#include <generator>
```

ساختار کلی تعریف یک Generator به شکل زیر است:

```
std::generator<int> generateNumbers() {
    co_yield 1;
    co_yield 2;
    co_yield 3;
}
```

در این مثال، تابع `generateNumbers` سه مقدار را به‌ترتیب تولید می‌کند.

توجه کنید که این تابع برخلاف یک تابع معمولی، از `co_yield` استفاده می‌کند. هر بار که یکی از دستورات `co_yield` اجرا شود، مقدار مربوطه در اختیار مصرف‌کننده قرار می‌گیرد و اجرای Coroutine متوقف می‌شود.

برای مصرف مقادیر تولیدشده می‌توانیم از Range-based for استفاده کنیم:

```
#include <generator>
#include <iostream>

std::generator<int> generateNumbers() {
    co_yield 1;
    co_yield 2;
    co_yield 3;
}

int main() {
    for (int number : generateNumbers()) {
        std::cout << number << '\n';
    }
}
```

خروجی:

```
1
2
3
```

در این مثال، تمام مقادیر هنگام فراخوانی تابع تولید نمی‌شوند. در واقع، فراخوانی تابع یک Generator ایجاد می‌کند و اجرای بدنه Coroutine در ابتدا متوقف باقی می‌ماند.

زمانی که حلقه شروع به پیمایش Generator می‌کند، اجرای Coroutine آغاز می‌شود و با هر درخواست مقدار بعدی، اجرای آن از نقطه توقف قبلی ادامه پیدا می‌کند.

## **نحوه عملکرد Lazy Evaluation**

یکی از مهم‌ترین ویژگی‌های `std::generator`، رفتار Lazy آن است.

برای درک این موضوع، مثال زیر را بررسی کنید:

```
#include <generator>
#include <iostream>

std::generator<int> generateNumbers() {
    std::cout << "Start\n";

    co_yield 10;

    std::cout << "Generate next value\n";

    co_yield 20;

    std::cout << "Finish\n";
}

int main() {
    auto numbers = generateNumbers();

    std::cout << "Generator created\n";

    auto it = numbers.begin();

    std::cout << "First value: " << *it << '\n';

    ++it;

    std::cout << "Second value: " << *it << '\n';

    ++it;

    std::cout << "Generator finished\n";
}
```

خروجی:

```
Generator created
Start
First value: 10
Generate next value
Second value: 20
Finish
Generator finished
```

این خروجی چند نکته مهم را نشان می‌دهد:

- هنگام فراخوانی `generateNumbers`، بدنه Coroutine اجرا نمی‌شود.
- با فراخوانی `begin`، اجرای Coroutine آغاز می‌شود و تا رسیدن به اولین `co_yield` ادامه پیدا می‌کند.
- با dereference کردن Iterator، مقدار فعلی دریافت می‌شود.
- با افزایش Iterator، Coroutine از نقطه توقف قبلی ادامه پیدا می‌کند.
- پس از رسیدن به پایان Coroutine، Iterator به وضعیت پایان Range می‌رسد.

بنابراین، تولید مقادیر مستقیماً با درخواست مصرف‌کننده هماهنگ است.

**نکته مهم:** عبارت `begin()` در این نوع، صرفاً یک Iterator آماده برنمی‌گرداند؛ بلکه Coroutine را برای رسیدن به اولین مقدار Resume می‌کند. به همین دلیل، حتی برای بررسی خالی بودن Generator نیز ممکن است اجرای بخشی از Coroutine لازم باشد.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://cppreference.com\&sz=32)

cppreference.com+1



## **تفاوت co_yield با return و co_return**

برای استفاده صحیح از Generator باید تفاوت این سه عبارت را بشناسیم.

### **عبارت return**

عبارت `return` در یک تابع معمولی، مقدار نهایی را به فراخواننده برمی‌گرداند و اجرای تابع را به پایان می‌رساند.

```
int getNumber() {
    return 10;
}
```

### **عبارت co_return**

عبارت `co_return` برای پایان دادن به اجرای Coroutine استفاده می‌شود.

در `std::generator` معمولاً نیازی به بازگرداندن مقدار با `co_return` نداریم؛ زیرا نوع Generator برای تولید دنباله‌ای از مقادیر طراحی شده است.

```
std::generator<int> generateNumbers() {
    co_yield 10;
    co_yield 20;

    co_return;
}
```

در این مثال، `co_return` فقط اجرای Coroutine را خاتمه می‌دهد.

### **عبارت co_yield**

عبارت `co_yield` یک مقدار را در اختیار مصرف‌کننده قرار می‌دهد و اجرای Coroutine را موقتاً متوقف می‌کند.

```
std::generator<int> generateNumbers() {
    co_yield 10;
    co_yield 20;
    co_yield 30;
}
```

در این مثال، سه مقدار مستقل تولید می‌شوند و Coroutine پس از هر مقدار متوقف می‌شود.

| عبارت       | کاربرد                               |
| ----------- | ------------------------------------ |
| `return`    | بازگرداندن نتیجه و پایان تابع معمولی |
| `co_return` | پایان اجرای Coroutine                |
| `co_yield`  | تولید یک مقدار و تعلیق Coroutine     |

نکته مهم این است که `co_yield` در سطح زبان یک عبارت Coroutine است و رفتار دقیق آن با توجه به `promise_type` نوع بازگشتی Coroutine مشخص می‌شود. در `std::generator` این رفتار برای تولید عناصر یک Range تعریف شده است.

## **تولید مقادیر با حلقه‌ها**

یکی از کاربردهای اصلی Generator، تولید دنباله‌هایی است که تعداد عناصر آن‌ها زیاد است یا از قبل نمی‌خواهیم تمام عناصرشان را محاسبه کنیم.

برای مثال، می‌توانیم اعداد یک بازه را به شکل زیر تولید کنیم:

```
#include <generator>
#include <iostream>

std::generator<int> generateRange(int start, int end) {
    for (int i = start; i <= end; ++i) {
        co_yield i;
    }
}

int main() {
    for (int number : generateRange(1, 5)) {
        std::cout << number << ' ';
    }
}
```

خروجی:

```
1 2 3 4 5
```

در این پیاده‌سازی، برخلاف استفاده از `std::vector`، نیازی به ذخیره تمام اعداد در حافظه نداریم.

مقدار بعدی تنها زمانی محاسبه می‌شود که مصرف‌کننده درخواست ادامه پیمایش را داشته باشد.

## **تولید دنباله‌های بی‌نهایت**

یکی از قابلیت‌های جذاب Generator این است که می‌توانیم دنباله‌های بی‌نهایت تولید کنیم.

برای مثال، تولید اعداد طبیعی را در نظر بگیرید:

```
#include <generator>
#include <iostream>

std::generator<int> naturalNumbers() {
    int number = 1;

    while (true) {
        co_yield number++;
    }
}

int main() {
    int count = 0;

    for (int number : naturalNumbers()) {
        std::cout << number << ' ';

        if (++count == 10) {
            break;
        }
    }
}
```

خروجی:

```
1 2 3 4 5 6 7 8 9 10
```

در این مثال، حلقه داخلی Generator هیچ‌وقت به پایان نمی‌رسد؛ اما این موضوع مشکلی ایجاد نمی‌کند، زیرا اجرای Coroutine پس از هر `co_yield` متوقف می‌شود.

حلقه مصرف‌کننده فقط ده مقدار درخواست می‌کند و سپس با `break` پیمایش را متوقف می‌کند.

در این حالت، با پایان عمر Generator، Coroutine نیز آزاد می‌شود.

**نکته:** دنباله‌های بی‌نهایت باید با مصرف‌کننده‌ای استفاده شوند که امکان توقف پیمایش را داشته باشد. استفاده از چنین Generatorی در الگوریتمی که انتظار پایان Range را دارد، می‌تواند باعث اجرای بی‌نهایت شود.

## **تولید دنباله فیبوناچی**

یکی از مثال‌های مناسب برای نشان دادن قدرت Generator، تولید دنباله Fibonacci است.

در روش معمولی ممکن است تمام مقادیر را در یک Container ذخیره کنیم؛ اما با Generator می‌توانیم فقط مقادیر موردنیاز را تولید کنیم.

```
#include <generator>
#include <iostream>

std::generator<unsigned long long> fibonacci() {
    unsigned long long a = 0;
    unsigned long long b = 1;

    while (true) {
        co_yield a;

        auto next = a + b;
        a = b;
        b = next;
    }
}

int main() {
    int count = 0;

    for (auto number : fibonacci()) {
        std::cout << number << ' ';

        if (++count == 15) {
            break;
        }
    }
}
```

خروجی:

```
0 1 1 2 3 5 8 13 21 34 55 89 144 233 377
```

در این پیاده‌سازی، وضعیت محاسبات در متغیرهای `a` و `b` نگهداری می‌شود.

نکته مهم این است که این متغیرها پس از هر `co_yield` از بین نمی‌روند. وضعیت Coroutine هنگام تعلیق حفظ می‌شود و هنگام Resume شدن، محاسبات از همان نقطه ادامه پیدا می‌کنند.

البته در این مثال، نوع `unsigned long long` محدودیت محدوده عددی دارد و در نهایت محاسبات Fibonacci از محدوده قابل نمایش آن خارج خواهند شد. بنابراین برای تولید دنباله بدون محدودیت عددی باید از نوع عددی بزرگ‌تر یا کتابخانه‌های Arbitrary Precision استفاده کنیم.

## **استفاده از std::generator در کنار Ranges**

یکی از مهم‌ترین مزیت‌های `std::generator` این است که با معماری Ranges در ++C20 سازگار است.

از آنجا که Generator یک Range محسوب می‌شود، می‌توانیم از Range Adaptorهای استاندارد برای فیلتر کردن، تبدیل کردن و محدود کردن مقادیر استفاده کنیم.

برای مثال، فرض کنید می‌خواهیم ده عدد زوج اول را از یک Generator دریافت کنیم:

```
#include <generator>
#include <iostream>
#include <ranges>

std::generator<int> naturalNumbers() {
    int number = 1;

    while (true) {
        co_yield number++;
    }
}

int main() {
    auto numbers = naturalNumbers()
                 | std::views::filter([](int n) {
                       return n % 2 == 0;
                   })
                 | std::views::take(10);

    for (int number : numbers) {
        std::cout << number << ' ';
    }
}
```

خروجی:

```
2 4 6 8 10 12 14 16 18 20
```

در این مثال:

- `std::views::filter` فقط اعداد زوج را عبور می‌دهد.
- `std::views::take` تعداد عناصر خروجی را به ده عدد محدود می‌کند.
- Generator فقط به‌اندازه نیاز مصرف‌کننده Resume می‌شود.

این ترکیب به ما اجازه می‌دهد جریان تولید داده و منطق پردازش داده را از یکدیگر جدا کنیم.

به عبارت دیگر، Generator مسئول تولید مقادیر است و Range Adaptorها مسئول تغییر نحوه مشاهده و پردازش آن مقادیر هستند.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://devblogs.microsoft.com\&sz=32)

C++ Team Blog+1



## **تفاوت std::generator با std::vector**

ممکن است این سؤال مطرح شود که اگر می‌توانیم با `std::vector` مجموعه‌ای از مقادیر را تولید کنیم، چه نیازی به Generator داریم؟

پاسخ به نحوه تولید و مصرف داده‌ها مربوط می‌شود.

در `std::vector` تمام عناصر در حافظه ذخیره می‌شوند و سپس می‌توانیم بارها و به روش‌های مختلف به آن‌ها دسترسی داشته باشیم.

اما در `std::generator` عناصر به‌صورت مرحله‌ای تولید می‌شوند و معمولاً فقط یک بار قابل پیمایش هستند.

| ویژگی                      | `std::vector`         | `std::generator`                              |
| -------------------------- | --------------------- | --------------------------------------------- |
| تولید عناصر                | معمولاً پیش از مصرف   | هنگام درخواست                                 |
| ذخیره تمام عناصر           | بله                   | خیر                                           |
| مصرف حافظه                 | متناسب با تعداد عناصر | متناسب با وضعیت Coroutine و داده‌های موردنیاز |
| پیمایش چندباره             | بله                   | خیر                                           |
| دسترسی تصادفی              | بله                   | خیر                                           |
| Iterator Category          | Random Access         | Input                                         |
| مناسب برای دنباله بی‌نهایت | خیر                   | بله                                           |
| امکان استفاده از Ranges    | بله                   | بله                                           |
| امکان کپی کردن خود Range   | بله                   | خیر                                           |

بنابراین، Generator جایگزین عمومی Containerها نیست.

اگر به دسترسی تصادفی، پیمایش چندباره، اندازه مشخص یا نگهداری طولانی‌مدت مقادیر نیاز داریم، Containerهایی مانند `std::vector` انتخاب مناسب‌تری هستند.

اما اگر هدف تولید مقادیر به‌صورت On-Demand و مصرف مرحله‌ای آن‌ها باشد، Generator می‌تواند انتخاب بسیار مناسبی باشد.

## **ویژگی‌های مهم std::generator به‌عنوان یک Range**

برای استفاده حرفه‌ای از `std::generator` باید بدانیم این نوع دقیقاً چه مفاهیمی از Ranges را پیاده‌سازی می‌کند.

### **مفهوم std::ranges::view**

نوع `std::generator` از `std::ranges::view_interface` مشتق شده است و مفهوم `std::ranges::view` را مدل می‌کند.

در معماری Ranges، یک View نمایش یا نمایی از مجموعه‌ای از عناصر است که الزاماً مالک تمام داده‌های آن نیست.

برای مثال، `std::views::filter` یک View ایجاد می‌کند که تنها عناصر منطبق با شرط را نمایش می‌دهد؛ بدون اینکه لازم باشد مجموعه اصلی را کپی کند.

Generator نیز یک View است، با این تفاوت که عناصر آن از طریق اجرای یک Coroutine تولید می‌شوند.

این موضوع باعث می‌شود بتوانیم Generator را مستقیماً به Range Adaptorها متصل کنیم.

### **مفهوم std::ranges::input_range**

یکی از مهم‌ترین نکات فنی درباره `std::generator` این است که این نوع مفهوم `std::ranges::input_range` را مدل می‌کند.

این موضوع به معنای Single-pass بودن آن است.

یعنی نمی‌توانیم مانند `std::vector` انتظار داشته باشیم که چندین بار از ابتدا تا انتهای Generator را پیمایش کنیم و هر بار همان دنباله مستقل را دریافت کنیم.

برای مثال:

```
auto numbers = generateRange(1, 5);

for (int number : numbers) {
    std::cout << number << ' ';
}

// This is not a second independent traversal.
for (int number : numbers) {
    std::cout << number << ' ';
}
```

نباید به پیمایش دوم به‌عنوان یک پیمایش مستقل و مجدد از ابتدای دنباله تکیه کنیم.

دلیل این محدودیت آن است که وضعیت Coroutine یک وضعیت یکتا و قابل تغییر است. با هر بار Resume شدن، وضعیت داخلی آن تغییر می‌کند.

به همین دلیل، Iteratorهای Generator نیز قابلیت کپی مستقل مانند Iteratorهای `std::vector` را ندارند.

در نتیجه، الگوریتم‌هایی که به `forward_range` یا دسته‌های قوی‌تر نیاز دارند، لزوماً نمی‌توانند مستقیماً روی Generator اجرا شوند.

برای مثال، `std::ranges::max_element` به یک Forward Range نیاز دارد و نمی‌توان آن را مستقیماً روی `std::generator` اجرا کرد.

اگر به چنین عملیاتی نیاز داریم، باید ابتدا مقادیر را در یک Container مناسب ذخیره کنیم.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://devblogs.microsoft.com\&sz=32)

C++ Team Blog+1



### **تفاوت Input Iterator و Forward Iterator**

برای درک بهتر محدودیت بالا، تفاوت این دو Iterator را بررسی کنیم.

**Input Iterator** برای خواندن یک دنباله به‌صورت Single-pass طراحی شده است. مصرف‌کننده می‌تواند مقدار فعلی را بخواند و به مقدار بعدی حرکت کند.

اما **Forward Iterator** امکان پیمایش چندباره و مستقل را فراهم می‌کند. همچنین می‌توان Iterator را کپی کرد و هر کپی را مستقل از دیگری جلو برد.

برای مثال، Iteratorهای `std::vector` از نوع Random Access هستند و تمام قابلیت‌های Forward Iterator را نیز دارند.

اما Iteratorهای `std::generator` از نوع Input Iterator هستند.

این تفاوت صرفاً یک محدودیت ظاهری نیست؛ بلکه مستقیماً از مدل اجرای Coroutine و مدیریت وضعیت آن ناشی می‌شود.

## **مدیریت مقادیر با Reference در std::generator**

یکی از قابلیت‌های مهم `std::generator` امکان تولید مقادیر به‌صورت Reference است.

تا اینجا مثال‌های ما از نوع `std::generator<int>` استفاده می‌کردند. در این حالت، Generator مقادیر را به‌صورت Value در اختیار مصرف‌کننده قرار می‌دهد.

اما گاهی نمی‌خواهیم اشیای بزرگ را برای هر عنصر کپی کنیم. در چنین شرایطی می‌توانیم از Reference استفاده کنیم.

برای مثال:

```
#include <generator>
#include <iostream>
#include <vector>

std::generator<int&> generateReferences(std::vector<int>& values) {
    for (int& value : values) {
        co_yield value;
    }
}

int main() {
    std::vector<int> numbers{10, 20, 30};

    for (int& number : generateReferences(numbers)) {
        number *= 2;
    }

    for (int number : numbers) {
        std::cout << number << ' ';
    }
}
```

خروجی:

```
20 40 60
```

در این مثال، Generator به‌جای تولید کپی عناصر، Reference مربوط به عناصر اصلی `std::vector` را ارائه می‌کند.

بنابراین تغییر مقدار دریافت‌شده توسط مصرف‌کننده، مستقیماً مقدار موجود در Container اصلی را تغییر می‌دهد.

### **استفاده از const Reference**

اگر هدف فقط خواندن عناصر باشد و نخواهیم مصرف‌کننده امکان تغییر آن‌ها را داشته باشد، می‌توانیم از `const T&` استفاده کنیم.

```
#include <generator>
#include <iostream>
#include <string>
#include <vector>

std::generator<const std::string&> generateNames(
    const std::vector<std::string>& names
) {
    for (const auto& name : names) {
        co_yield name;
    }
}

int main() {
    std::vector<std::string> names{
        "Alice",
        "Bob",
        "Charlie"
    };

    for (const auto& name : generateNames(names)) {
        std::cout << name << '\n';
    }
}
```

در این حالت، عناصر بدون کپی شدن در اختیار مصرف‌کننده قرار می‌گیرند و امکان تغییر آن‌ها از طریق Reference تولیدشده وجود ندارد.

**نکته مهم درباره Lifetime:** استفاده از Reference در Generator نیازمند توجه جدی به طول عمر اشیای مرجع است. Generator مالک اشیایی که به آن‌ها Reference می‌دهد نیست. بنابراین، اشیای اصلی باید تا پایان استفاده از Referenceها زنده باقی بمانند.

### **تفاوت std::generator**

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>