<div align="center">

[🇺🇸 English](../../en/cpp23/std_views_cartesian_product.md) | [🇮🇷 فارسی](./std_views_cartesian_product.md)

</div>

---

# آموزش جامع `std::views::cartesian_product` در ++C23

قابلیت `std::views::cartesian_product` یکی از ابزارهای کتابخانه استاندارد Ranges در ++C23 است که حاصل‌ضرب دکارتی (Cartesian Product) چندین `Range` را به شکل یک `View` تولید می‌کند.

این قابلیت برای زمانی طراحی شده است که بخواهیم تمام ترکیب‌های ممکن از عناصر چند مجموعه را بررسی کنیم. به کمک آن می‌توان بسیاری از حلقه‌های تو‌در‌توی `for` را با یک عبارت واحد جایگزین کرد و در عین حال، نتیجه را با سایر ابزارهای `Views` مانند `filter` و `transform` ترکیب کرد.

نکته مهم این است که خروجی این قابلیت به‌صورت Lazy تولید می‌شود؛ یعنی برای ساختن `View`، تمام ترکیب‌ها در یک Container ذخیره نمی‌شوند. هر ترکیب هنگام پیمایش و در صورت نیاز در اختیار برنامه قرار می‌گیرد.

## مفهوم حاصل‌ضرب دکارتی چیست؟

فرض کنید دو مجموعه زیر را در اختیار داریم:

```cpp
std::vector<int> numbers{1, 2};
std::vector<char> letters{'A', 'B', 'C'};
```

حاصل‌ضرب دکارتی این دو مجموعه، تمام زوج‌های ممکنی است که عضو اول آن‌ها از مجموعه `numbers` و عضو دوم از مجموعه `letters` انتخاب شده باشد:

```text
(1, A)
(1, B)
(1, C)
(2, A)
(2, B)
(2, C)
```

بنابراین اگر اندازه مجموعه اول برابر ۲ و اندازه مجموعه دوم برابر ۳ باشد، تعداد ترکیب‌ها برابر است با:

\[
2 \times 3 = 6
\]

به‌صورت عمومی، اگر `n` مجموعه با اندازه‌های زیر داشته باشیم:

\[
|R_1|,\ |R_2|,\ \ldots,\ |R_n|
\]

تعداد عناصر حاصل‌ضرب دکارتی برابر خواهد بود با:

\[
|R_1| \times |R_2| \times \cdots \times |R_n|
\]

هر عنصر خروجی، یک ترکیب از عناصر تمام ورودی‌هاست؛ بنابراین برای سه ورودی، هر عنصر خروجی سه مؤلفه دارد.

## معرفی قابلیت std::views::cartesian_product

این قابلیت در Header استاندارد `<ranges>` تعریف شده است و از ++C23 در دسترس قرار دارد.

```cpp
#include <ranges>
```

شکل عمومی استفاده از آن به‌صورت زیر است:

```cpp
auto product = std::views::cartesian_product(range1, range2, range3);
```

تعداد ورودی‌ها محدود به دو یا سه مجموعه نیست و می‌توان هر تعداد `Range` معتبر را به آن ارسال کرد.

هر عنصر خروجی شامل یک `tuple` از ارجاع‌ها به عناصر ورودی است. البته برای حالتی که دقیقاً دو Range به تابع داده شود، نوع زوج خروجی `std::pair` است؛ در حالت‌های دیگر از `std::tuple` استفاده می‌شود.

برای نمونه، خروجی دو Range از نظر مفهومی شبیه `std::pair<T1&, T2&>` و خروجی سه Range شبیه `std::tuple<T1&, T2&, T3&>` خواهد بود. نوع دقیق ارجاع‌ها به نوع عناصر و ویژگی‌های `const` ورودی‌ها بستگی دارد.

## مقایسه با حلقه‌های تو‌در‌تو

پیش از ++C23 برای پیمایش تمام ترکیب‌های چند مجموعه، معمولاً از حلقه‌های تو‌در‌تو استفاده می‌کردیم:

```cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{1, 2};
    std::vector<char> letters{'A', 'B', 'C'};

    for (int number : numbers) {
        for (char letter : letters) {
            std::cout << number << ", " << letter << '\n';
        }
    }
}
```

همین منطق را می‌توان با `std::views::cartesian_product` به شکل زیر نوشت:

```cpp
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> numbers{1, 2};
    std::vector<char> letters{'A', 'B', 'C'};

    for (auto [number, letter] :
         std::views::cartesian_product(numbers, letters)) {
        std::cout << number << ", " << letter << '\n';
    }
}
```

خروجی هر دو برنامه یکسان است:

```text
1, A
1, B
1, C
2, A
2, B
2, C
```

مزیت اصلی فقط کوتاه‌تر شدن کد نیست. نسخه مبتنی بر Ranges را می‌توان به‌راحتی با سایر `View`ها ترکیب کرد، بدون آنکه مجبور باشیم منطق پیمایش تو‌در‌تو را خودمان مدیریت کنیم.

## ترتیب تولید ترکیب‌ها

ترتیب تولید عناصر اهمیت زیادی دارد؛ زیرا این ترتیب مشخص می‌کند کدام ورودی سریع‌تر تغییر می‌کند.

در `cartesian_product`، آخرین Range سریع‌ترین تغییر را دارد. به بیان ساده، ابتدا تمام عناصر آخرین Range برای اولین عنصر Range قبلی پیمایش می‌شوند؛ سپس عنصر Range قبلی تغییر می‌کند.

برای مثال:

```cpp
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> first{1, 2};
    std::vector<int> second{10, 20};
    std::vector<int> third{100, 200};

    for (auto [a, b, c] :
         std::views::cartesian_product(first, second, third)) {
        std::cout << a << ", " << b << ", " << c << '\n';
    }
}
```

ترتیب خروجی به این شکل است:

```text
1, 10, 100
1, 10, 200
1, 20, 100
1, 20, 200
2, 10, 100
2, 10, 200
2, 20, 100
2, 20, 200
```

در این مثال، مقدار `third` در هر مرحله تغییر می‌کند. پس از تمام شدن عناصر آن، مقدار `second` تغییر می‌کند و پیمایش `third` از ابتدا آغاز می‌شود. در نهایت نیز همین اتفاق برای `first` رخ می‌دهد.

این رفتار دقیقاً مشابه ترتیب اجرای حلقه‌های تو‌در‌توی معمولی است؛ به‌طوری که Range اول حلقه بیرونی و آخرین Range حلقه داخلی را تشکیل می‌دهد.

## استفاده از تعداد دلخواه Range

یکی از مزیت‌های مهم این قابلیت، پشتیبانی از تعداد دلخواه ورودی‌هاست.

```cpp
#include <iostream>
#include <ranges>
#include <string>
#include <vector>

int main() {
    std::vector<int> ids{1, 2};
    std::vector<std::string> colors{"Red", "Blue"};
    std::vector<char> sizes{'S', 'M', 'L'};

    for (auto [id, color, size] :
         std::views::cartesian_product(ids, colors, sizes)) {
        std::cout << id << " - " << color << " - " << size << '\n';
    }
}
```

در این مثال تعداد ترکیب‌ها برابر با حاصل‌ضرب اندازه سه مجموعه است:

\[
2 \times 2 \times 3 = 12
\]

هر عنصر خروجی شامل سه مقدار است که به‌ترتیب از سه Range ورودی انتخاب شده‌اند.

## دسترسی به عناصر خروجی

از آنجا که عناصر خروجی در قالب `pair` یا `tuple` ارائه می‌شوند، می‌توان از Structured Bindings برای استخراج مؤلفه‌ها استفاده کرد.

```cpp
for (auto [number, letter] :
     std::views::cartesian_product(numbers, letters)) {
    // Use number and letter
}
```

در صورتی که به جای نام‌گذاری جداگانه مؤلفه‌ها به خود شیء ترکیبی نیاز داشته باشیم، می‌توانیم از متغیر واحد استفاده کنیم:

```cpp
for (auto combination :
     std::views::cartesian_product(numbers, letters)) {
    std::cout << combination.first << ", "
              << combination.second << '\n';
}
```

در حالت دو ورودی، نوع ترکیب `std::pair` است و اعضای آن با `first` و `second` قابل دسترسی هستند. برای سه ورودی یا بیشتر، خروجی `std::tuple` است و می‌توان از `std::get` یا Structured Bindings استفاده کرد.

```cpp
for (auto combination :
     std::views::cartesian_product(numbers, letters, sizes)) {
    std::cout << std::get<0>(combination) << ", "
              << std::get<1>(combination) << ", "
              << std::get<2>(combination) << '\n';
}
```

## رفتار ارجاعی عناصر خروجی

یکی از نکات مهم در طراحی `cartesian_product` این است که عناصر خروجی معمولاً کپی مستقل از عناصر ورودی نیستند؛ بلکه به عناصر Rangeهای اصلی ارجاع می‌دهند.

به همین دلیل، اگر عناصر ورودی قابل تغییر باشند، می‌توان از طریق ترکیب خروجی نیز آن‌ها را تغییر داد:

```cpp
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> numbers{1, 2};
    std::vector<char> letters{'A', 'B'};

    for (auto&& [number, letter] :
         std::views::cartesian_product(numbers, letters)) {
        number *= 10;
        letter = 'X';
    }

    for (int number : numbers) {
        std::cout << number << ' ';
    }

    std::cout << '\n';

    for (char letter : letters) {
        std::cout << letter << ' ';
    }
}
```

خروجی:

```text
10 20
X X
```

توجه کنید که هر عنصر از Range اول در چند ترکیب مختلف ظاهر می‌شود. بنابراین تغییر یک عنصر ممکن است در ترکیب‌های بعدی نیز مشاهده شود؛ زیرا همه این ترکیب‌ها به همان عنصر اصلی ارجاع دارند.

برای مثال، مقدار `numbers[0]` در ترکیب‌های `(1, A)` و `(1, B)` استفاده می‌شود. تغییر آن در ترکیب اول، مقدار قابل مشاهده در ترکیب دوم را نیز تغییر می‌دهد.

اگر قصد تغییر عناصر اصلی را نداریم، می‌توانیم از `const` برای Rangeها یا از یک حلقه با ارجاع ثابت استفاده کنیم:

```cpp
for (const auto& [number, letter] :
     std::views::cartesian_product(numbers, letters)) {
    // Read-only access
}
```

## ترکیب با سایر Views

قدرت اصلی Ranges زمانی مشخص می‌شود که بتوانیم چند View را با یکدیگر ترکیب کنیم.

قابلیت `cartesian_product` نیز مانند سایر Range Adaptorها امکان استفاده در Pipeline را دارد.

### فیلتر کردن ترکیب‌ها با filter

فرض کنید می‌خواهیم تمام زوج‌هایی را پیدا کنیم که مجموع عناصر آن‌ها برابر ۱۰ باشد.

```cpp
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> first{1, 2, 3, 4, 5};
    std::vector<int> second{5, 6, 7, 8, 9};

    auto combinations =
        std::views::cartesian_product(first, second)
        | std::views::filter([](const auto& pair) {
              return pair.first + pair.second == 10;
          });

    for (auto [a, b] : combinations) {
        std::cout << a << " + " << b << '\n';
    }
}
```

خروجی:

```text
1 + 9
2 + 8
3 + 7
4 + 6
5 + 5
```

در این مثال ابتدا حاصل‌ضرب دکارتی تعریف می‌شود و سپس `filter` فقط ترکیب‌هایی را عبور می‌دهد که شرط موردنظر را داشته باشند.

### تبدیل ترکیب‌ها با transform

گاهی به جای دسترسی به ترکیب‌ها، می‌خواهیم نتیجه محاسبه‌ای روی آن‌ها را دریافت کنیم.

```cpp
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> first{1, 2, 3};
    std::vector<int> second{10, 20};

    auto sums =
        std::views::cartesian_product(first, second)
        | std::views::transform([](const auto& pair) {
              return pair.first + pair.second;
          });

    for (int sum : sums) {
        std::cout << sum << ' ';
    }
}
```

خروجی:

```text
11 21 12 22 13 23
```

توجه داشته باشید که `transform` نیز مانند سایر Views به‌صورت Lazy عمل می‌کند و نتیجه محاسبه را هنگام پیمایش تولید می‌کند.

### ترکیب filter و transform

می‌توان چند View را پشت سر هم قرار داد تا ابتدا ترکیب‌ها فیلتر شوند و سپس نتیجه موردنظر محاسبه شود.

```cpp
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> first{1, 2, 3, 4};
    std::vector<int> second{1, 2, 3, 4};

    auto results =
        std::views::cartesian_product(first, second)
        | std::views::filter([](const auto& pair) {
              return pair.first < pair.second;
          })
        | std::views::transform([](const auto& pair) {
              return pair.first * pair.second;
          });

    for (int result : results) {
        std::cout << result << ' ';
    }
}
```

خروجی:

```text
2 3 4 6 8 12
```

در این مثال فقط زوج‌هایی انتخاب می‌شوند که عضو اول آن‌ها از عضو دوم کوچک‌تر باشد و سپس حاصل‌ضرب دو عضو محاسبه می‌شود.

## استفاده با std::views::iota

یکی از کاربردهای مفید `cartesian_product` ترکیب آن با `std::views::iota` است.

این View می‌تواند یک بازه عددی تولید کند و نیازی به ساخت یک Container برای نگهداری اعداد ندارد.

```cpp
#include <iostream>
#include <ranges>

int main() {
    auto digits = std::views::iota(0, 10);

    auto pairs = std::views::cartesian_product(digits, digits);

    for (auto [first, second] : pairs) {
        std::cout << first << second << '\n';
    }
}
```

این برنامه تمام زوج‌های مرتب دو رقمی از `00` تا `99` را تولید می‌کند.

از آنجا که `iota_view` در این مثال یک بازه عددی محدود است، تعداد ترکیب‌ها برابر با ۱۰۰ خواهد بود.

## بررسی فضای جست‌وجو و کاربردهای عملی

این قابلیت در مسائلی مفید است که باید تمام ترکیب‌های ممکن از چند دسته داده را بررسی کنیم.

### تولید تمام حالت‌های ممکن

فرض کنید یک سیستم تنظیمات داریم که سه ویژگی مستقل دارد:

- نوع پردازنده
- اندازه حافظه
- نوع ذخیره‌سازی

با استفاده از `cartesian_product` می‌توان تمام پیکربندی‌های ممکن را تولید کرد:

```cpp
#include <iostream>
#include <ranges>
#include <string>
#include <vector>

int main() {
    std::vector<std::string> processors{"CPU-A", "CPU-B"};
    std::vector<int> memorySizes{8, 16, 32};
    std::vector<std::string> storageTypes{"SSD", "HDD"};

    for (auto [cpu, memory, storage] :
         std::views::cartesian_product(
             processors, memorySizes, storageTypes)) {
        std::cout << cpu << ", "
                  << memory << " GB, "
                  << storage << '\n';
    }
}
```

تعداد پیکربندی‌ها برابر با ۱۲ خواهد بود.

### آزمایش تمام ترکیب‌های ورودی

در تست نرم‌افزار ممکن است لازم باشد چند ورودی مستقل را با یکدیگر ترکیب کنیم تا تمام حالت‌های آزمایشی بررسی شوند.

برای مثال، می‌توان مجموعه‌ای از نقش‌های کاربری، وضعیت‌های حساب و سطح دسترسی را با یکدیگر ترکیب کرد و سناریوهای مختلف را تولید نمود.

### حل مسائل ترکیبیاتی

در مسائل Combinatorics، تولید فضای جست‌وجو و بررسی تمام ترکیب‌های ممکن، این View می‌تواند جایگزین مناسبی برای حلقه‌های تو‌در‌تو یا کدهای بازگشتی پیچیده باشد؛ البته به شرط آنکه تکرار عناصر و ترتیب انتخاب‌ها با تعریف مسئله سازگار باشد.

### جست‌وجوی پارامترها

در الگوریتم‌های بهینه‌سازی ساده یا آزمایش پارامترها، می‌توان چند بازه از مقادیر را با یکدیگر ترکیب کرد و هر ترکیب را به تابع ارزیابی ارسال نمود.

## محدودیت‌های Rangeهای ورودی

تمام Rangeها شرایط یکسانی برای استفاده در `cartesian_product` ندارند.

نوع Range اول با سایر ورودی‌ها تفاوت دارد:

- Range اول باید حداقل یک `input_range` باشد.
- تمام Rangeهای بعدی باید حداقل `forward_range` باشند.

علت این تفاوت، نحوه پیمایش الگوریتم است. عناصر Range اول فقط یک بار در چرخه کلی پیمایش مصرف می‌شوند؛ اما Rangeهای بعدی باید برای هر عنصر Range قبلی دوباره از ابتدا پیمایش شوند.

یک `input_range` الزاماً امکان پیمایش مجدد را فراهم نمی‌کند؛ به همین دلیل فقط برای Range اول قابل قبول است.

در مقابل، `forward_range` امکان پیمایش چندباره را فراهم می‌کند و برای ورودی‌های بعدی لازم است.

برای مثال، یک Range مبتنی بر `std::istream_view` معمولاً فقط یک‌بار قابل پیمایش است و نمی‌توان آن را به‌عنوان ورودی دوم یا بعدی استفاده کرد.

```cpp
#include <iostream>
#include <ranges>
#include <sstream>
#include <vector>

int main() {
    std::istringstream stream{"1 2 3"};
    auto input = std::ranges::istream_view<int>(stream);

    std::vector<char> letters{'A', 'B'};

    auto product =
        std::views::cartesian_product(input, letters);

    for (auto [number, letter] : product) {
        std::cout << number << ", " << letter << '\n';
    }
}
```

در این مثال، `input` در جایگاه اول قرار گرفته است و Range دوم قابلیت پیمایش چندباره دارد.

## رفتار در صورت خالی بودن یکی از Rangeها

اگر حتی یکی از Rangeهای ورودی خالی باشد، حاصل‌ضرب دکارتی نیز خالی خواهد بود.

برای مثال:

```cpp
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> first{1, 2, 3};
    std::vector<int> second{};

    auto product =
        std::views::cartesian_product(first, second);

    std::cout << std::ranges::distance(product);
}
```

خروجی:

```text
0
```

دلیل این رفتار ساده است: اگر یکی از مجموعه‌ها هیچ عضوی نداشته باشد، هیچ ترکیبی نمی‌تواند از تمام مجموعه‌ها انتخاب شود.

## رفتار فراخوانی بدون آرگومان

یک حالت خاص و جالب در این API وجود دارد: فراخوانی `std::views::cartesian_product` بدون هیچ Range ورودی.

```cpp
auto product = std::views::cartesian_product();
```

این عبارت یک View شامل دقیقاً یک `std::tuple<>` خالی تولید می‌کند، نه یک View خالی.

این رفتار از نظر ریاضی با تعریف حاصل‌ضرب دکارتی سازگار است. حاصل‌ضرب دکارتی صفر مجموعه، یک ترکیب خالی دارد؛ این ترکیب نقش عنصر همانی را در عملیات حاصل‌ضرب دکارتی ایفا می‌کند.

بنابراین باید بین دو وضعیت تفاوت قائل شویم:

- حاصل‌ضرب دکارتی با صفر ورودی: یک ترکیب خالی.
- حاصل‌ضرب دکارتی با حداقل یک ورودی خالی: هیچ ترکیبی.

## ویژگی‌های Iterator و دسته‌بندی Range

دسته‌بندی Range خروجی به قابلیت‌های Rangeهای ورودی وابسته است. این موضوع تعیین می‌کند که چه عملیاتی روی Iterator خروجی قابل استفاده باشند.

### قابلیت Input Range

خروجی حداقل قابلیت پیمایش به جلو را در سطح `input_range` دارد؛ البته ویژگی‌های دقیق آن با توجه به ورودی‌ها تعیین می‌شوند.

### قابلیت Forward Range

برای آنکه خروجی `forward_range` باشد، Range اول نیز باید `forward_range` باشد. از آنجا که سایر ورودی‌ها از ابتدا باید `forward_range` باشند، این شرط برای همه ورودی‌ها برقرار می‌شود.

### قابلیت Bidirectional Range

خروجی می‌تواند `bidirectional_range` باشد، اگر:

- Range اول یک `bidirectional_range` باشد.
- تمام Rangeهای بعدی `bidirectional_range` باشند.
- تمام Rangeهای بعدی `common_range` نیز باشند.

شرط `common_range` برای Rangeهای بعدی اهمیت دارد؛ زیرا Iterator باید بتواند هنگام حرکت معکوس، از انتهای یک Range به انتهای Range قبلی برگردد.

### قابلیت Random Access Range

خروجی می‌تواند `random_access_range` باشد، اگر تمام Rangeهای ورودی قابلیت `random_access_range` داشته باشند و تمام ورودی‌های بعد از Range اول نیز `sized_range` باشند.

نکته قابل توجه این است که Range اول برای این قابلیت الزاماً نباید `sized_range` باشد؛ زیرا اندازه آن برای محاسبه موقعیت سایر Iteratorها به همان شکل لازم نیست.

### قابلیت Common Range

خروجی در صورتی `common_range` خواهد بود که Range اول یا خودش `common_range` باشد، یا هم `random_access_range` و هم `sized_range` باشد.

این شرط نیز به‌دلیل نقش ویژه Range اول با شرایط سایر ورودی‌ها متفاوت است.

## اندازه خروجی و پیچیدگی

اگر تمام Rangeهای ورودی `sized_range` باشند، خروجی نیز `sized_range` خواهد بود و تعداد عناصر آن برابر حاصل‌ضرب اندازه ورودی‌هاست.

برای مثال، اگر سه Range به‌ترتیب ۱۰، ۲۰ و ۳۰ عنصر داشته باشند، اندازه خروجی برابر است با:

\[
10 \times 20 \times 30 = 6000
\]

اما باید توجه داشت که Lazy بودن به معنای کم بودن تعداد ترکیب‌ها نیست.

اگر اندازه ورودی‌ها به‌ترتیب `n`، `m` و `k` باشد، تعداد ترکیب‌ها برابر `n × m × k` است. بنابراین اگر تمام ترکیب‌ها پیمایش شوند، زمان لازم برای پردازش آن‌ها دست‌کم متناسب با تعداد خروجی‌ها خواهد بود.

از نظر حافظه، خود View برای نگهداری تمام ترکیب‌ها حافظه‌ای متناسب با تعداد خروجی‌ها تخصیص نمی‌دهد؛ بلکه View، Rangeهای پایه و وضعیت Iteratorها را نگهداری می‌کند. البته حافظه‌ای که تابع پردازش‌کننده یا Container مقصد مصرف می‌کند، موضوع جداگانه‌ای است.

## جلوگیری از تولید ترکیب‌های غیرضروری

یکی از مزیت‌های Lazy بودن این View آن است که می‌توانیم پیش از پیمایش کامل، پردازش را متوقف کنیم یا با `take` تعداد خروجی‌ها را محدود کنیم.

```cpp
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> first{1, 2, 3, 4, 5};
    std::vector<int> second{10, 20, 30, 40};

    auto limited =
        std::views::cartesian_product(first, second)
        | std::views::take(5);

    for (auto [a, b] : limited) {
        std::cout << a << ", " << b << '\n';
    }
}
```

در این مثال فقط پنج ترکیب اول پیمایش می‌شوند و نیازی به پیمایش تمام ۲۰ ترکیب نیست.

البته توجه کنید که استفاده از `take` تعداد خروجی‌های مشاهده‌شده را محدود می‌کند؛ این کار لزوماً به معنی کاهش هزینه آماده‌سازی تمام ساختارهای داخلی View نیست، اما از پیمایش و پردازش عناصر اضافی جلوگیری می‌کند.

## تفاوت cartesian_product و zip

دو قابلیت `cartesian_product` و `zip` هر دو چند Range را دریافت می‌کنند و خروجی‌هایی شامل چند مؤلفه تولید می‌کنند؛ اما هدف و رفتار آن‌ها کاملاً متفاوت است.

فرض کنید دو مجموعه زیر را داشته باشیم:

```cpp
std::vector<int> numbers{1, 2, 3};
std::vector<char> letters{'A', 'B', 'C'};
```

قابلیت `std::views::zip` عناصر هم‌موقعیت را با یکدیگر ترکیب می‌کند:

```text
(1, A)
(2, B)
(3, C)
```

اما `std::views::cartesian_product` تمام ترکیب‌های ممکن را تولید می‌کند:

```text
(1, A)
(1, B)
(1, C)
(2, A)
(2, B)
(2, C)
(3, A)
(3, B)
(3, C)
```

بنابراین:

| ویژگی | `views::zip` | `views::cartesian_product` |
|---|---|---|
| هدف | ترکیب عناصر هم‌موقعیت | تولید تمام ترکیب‌ها |
| تعداد خروجی | معمولاً برابر طول کوتاه‌ترین Range | حاصل‌ضرب اندازه Rangeها |
| پیمایش | هم‌زمان و موازی | تو‌در‌تو |
| کاربرد | پردازش داده‌های متناظر | فضای جست‌وجو و ترکیب‌ها |

به‌طور خلاصه، اگر می‌خواهیم عنصر شماره یک از هر مجموعه را با یکدیگر ترکیب کنیم، `zip` مناسب است؛ اما اگر تمام انتخاب‌های ممکن را می‌خواهیم، باید از `cartesian_product` استفاده کنیم.

## تبدیل خروجی به Container

گاهی لازم است ترکیب‌های تولیدشده را برای استفاده‌های بعدی در یک Container ذخیره کنیم.

خود `cartesian_product` چنین کاری انجام نمی‌دهد، اما می‌توانیم خروجی آن را با ابزارهای دیگر به Container تبدیل کنیم.

در ++C23 می‌توان از `std::ranges::to` استفاده کرد:

```cpp
#include <ranges>
#include <utility>
#include <vector>

int main() {
    std::vector<int> first{1, 2};
    std::vector<int> second{10, 20};

    auto combinations =
        std::views::cartesian_product(first, second)
        | std::ranges::to<std::vector>();
}
```

در این مثال خروجی در یک `std::vector` ذخیره می‌شود. نوع عناصر Container مقصد از نوع مقادیر خروجی است، نه ارجاع‌های موقت مورد استفاده در پیمایش View.

اگر به ذخیره‌سازی نیاز نداریم، بهتر است View را مستقیماً پیمایش کنیم تا از تخصیص حافظه و کپی غیرضروری داده‌ها جلوگیری شود.

## طول عمر Rangeهای ورودی

یکی از نکات مهم در استفاده از Views، مدیریت طول عمر اشیایی است که View به آن‌ها وابسته است.

هنگامی که یک Container موجود به `cartesian_product` داده می‌شود، View معمولاً آن را از طریق `ref_view` مشاهده می‌کند؛ بنابراین Container اصلی باید تا پایان استفاده از View زنده بماند.

برای مثال:

```cpp
#include <ranges>
#include <vector>

int main() {
    std::vector<int> numbers{1, 2, 3};
    std::vector<char> letters{'A', 'B'};

    auto product =
        std::views::cartesian_product(numbers, letters);

    // The source containers are still alive here.
}
```

اما اگر یک Range موقت به تابع داده شود، سازوکار `views::all` می‌تواند آن را در یک `owning_view` نگهداری کند؛ در این حالت View مالک Range موقت خواهد بود.

با وجود این، نباید تصور کنیم که هر `cartesian_product_view` الزاماً مستقل از اشیای خارجی است. اگر ورودی‌ها با ارجاع مشاهده شوند، طول عمر آن‌ها همچنان باید رعایت شود.

همچنین نباید Iterator یا Reference حاصل از View را پس از نابودی View یا اشیای پایه آن استفاده کنیم.

## نکات مهم و اشتباهات رایج

- تعداد خروجی‌ها حاصل‌ضرب اندازه تمام Rangeهاست و ممکن است بسیار بزرگ شود.
- آخرین Range سریع‌ترین تغییر را در ترتیب پیمایش دارد.
- فقط Range اول می‌تواند یک `input_range` معمولی باشد؛ سایر ورودی‌ها باید `forward_range` باشند.
- خروجی معمولاً شامل Reference به عناصر اصلی است؛ بنابراین تغییر آن می‌تواند داده‌های اصلی را تغییر دهد.
- اگر یکی از Rangeها خالی باشد، خروجی نیز خالی خواهد بود.
- فراخوانی بدون آرگومان یک ترکیب خالی تولید می‌کند، نه صفر ترکیب.
- برای استفاده از `filter` و `transform` بهتر است به Lazy بودن Pipeline توجه کنیم و از ذخیره‌سازی غیرضروری نتایج خودداری کنیم.
- طول عمر Containerهای اصلی باید حداقل تا پایان استفاده از View حفظ شود.
- استفاده از `cartesian_product` برای تولید تمام ترکیب‌ها به این معنا نیست که الگوریتم از پیچیدگی نمایی یا انفجاری تعداد ترکیب‌ها جلوگیری می‌کند.

## بررسی پشتیبانی کامپایلر

این قابلیت بخشی از استاندارد ++C23 است و برای استفاده از آن باید کامپایلری در اختیار داشته باشیم که پیاده‌سازی کتابخانه استاندارد آن از `cartesian_product` پشتیبانی کند.

برای بررسی پشتیبانی کتابخانه استاندارد می‌توان از Feature-test Macro زیر استفاده کرد:

```cpp
#include <ranges>

#if defined(__cpp_lib_ranges_cartesian_product) && \
    __cpp_lib_ranges_cartesian_product >= 202207L

// cartesian_product is available

#endif
```

مقدار استاندارد این Macro برابر `202207L` است.

توجه داشته باشید که پشتیبانی از زبان ++C23 و پشتیبانی از تمام قابلیت‌های کتابخانه استاندارد ++C23 الزاماً هم‌زمان نیستند. بنابراین صرف فعال کردن گزینه کامپایل ++C23 تضمین نمی‌کند که کتابخانه استاندارد مورد استفاده این قابلیت را پیاده‌سازی کرده باشد.

## جمع‌بندی

قابلیت `std::views::cartesian_product` ابزاری قدرتمند در کتابخانه Ranges از ++C23 است که تولید حاصل‌ضرب دکارتی چند Range را ساده و خوانا می‌کند.

مهم‌ترین ویژگی‌های آن عبارت‌اند از:

- تولید تمام ترکیب‌های ممکن از عناصر چند Range.
- پشتیبانی از تعداد دلخواه ورودی‌ها.
- تولید Lazy و بدون ذخیره‌سازی اجباری تمام ترکیب‌ها.
- امکان ترکیب با `filter`، `transform`، `take` و سایر Views.
- ارائه ترکیب‌ها در قالب `std::pair` یا `std::tuple` از Referenceها.
- پشتیبانی از Rangeهای مختلف با محدودیت‌های مشخص در دسته‌بندی و قابلیت پیمایش.
- امکان استفاده در تولید فضای جست‌وجو، تست ترکیبی، آزمایش پارامترها و مسائل ترکیبیاتی.

در نهایت، `cartesian_product` زمانی انتخاب مناسبی است که هدف ما بررسی تمام ترکیب‌های ممکن از چند مجموعه باشد. اگر فقط به ترکیب عناصر هم‌موقعیت نیاز داریم، `std::views::zip` انتخاب درست‌تری خواهد بود.

## منابع و مراجع

- [cppreference — std::views::cartesian_product](https://en.cppreference.com/w/cpp/ranges/cartesian_product_view)
- [WG21 — P2374R4: views::cartesian_product](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2022/p2374r4.html)
- [cppreference — std::views::zip](https://en.cppreference.com/w/cpp/ranges/zip_view)


---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>