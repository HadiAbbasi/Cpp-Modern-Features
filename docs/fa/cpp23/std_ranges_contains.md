<div align="center">

[🇺🇸 English](../../en/cpp23/std_ranges_contains.md) | [🇮🇷 فارسی](./std_ranges_contains.md)

</div>

---

# بررسی `std::ranges::contains` در ++C23

## مقدمه

گاهی لازم است فقط بدانیم آیا یک مقدار مشخص در یک Range وجود دارد یا خیر. برای مثال، ممکن است بخواهیم بررسی کنیم شناسه‌ای در فهرست کاربران وجود دارد، یک مقدار در `std::vector` ذخیره شده است یا یک عنصر در خروجی یک `View` دیده می‌شود.

در نسخه‌های پیش از ++C23، برای چنین بررسی‌ای معمولاً از `std::find` یا `std::ranges::find` استفاده می‌کردیم و نتیجه را با انتهای Range مقایسه می‌کردیم:

```cpp
auto it = std::ranges::find(values, target);
bool found = it != std::ranges::end(values);
```

این روش کاملاً معتبر است، اما وقتی تنها هدف بررسی وجود یا عدم وجود یک مقدار باشد، دریافت Iterator ضرورتی ندارد. الگوریتم `std::ranges::contains` در ++C23 دقیقاً برای بیان مستقیم همین قصد اضافه شده است:

```cpp
bool found = std::ranges::contains(values, target);
```

این الگوریتم یک نتیجه از نوع `bool` برمی‌گرداند و در صورت پیدا کردن مقدار موردنظر، جست‌وجو را متوقف می‌کند.

## معرفی و هدف طراحی

الگوریتم `std::ranges::contains` بخشی از کتابخانه استاندارد ++C و از الگوریتم‌های خانواده `Ranges` است. این قابلیت با پیشنهاد استانداردسازی [P2302R4](https://wg21.link/P2302R4) به ++C23 اضافه شد و در Header با نام `<algorithm>` قرار دارد.

هدف اصلی آن ساده‌تر و گویا‌تر کردن بررسی عضویت یک مقدار در یک Range است. پیش از ++C23 نیز می‌شد همین کار را با `std::ranges::find` انجام داد؛ بنابراین `contains` قابلیت جست‌وجوی کاملاً جدیدی به الگوریتم‌های استاندارد اضافه نمی‌کند، بلکه یک عملیات رایج را با Interface روشن‌تر و متناسب‌تر بیان می‌کند.

نکته مهم این است که `std::ranges::contains` یک الگوریتم عمومی برای Rangeها است؛ نه یک Member Function برای Containerها و نه یک قابلیت مختص `std::vector`.

## سربرگ و فضای نام

برای استفاده از این الگوریتم باید Header زیر را اضافه کنیم:

```cpp
#include <algorithm>
```

نام کامل الگوریتم در فضای نام `std::ranges` قرار دارد:

```cpp
std::ranges::contains
```

برای نمونه، کد زیر یک استفاده ساده از آن را نشان می‌دهد:

```cpp
#include <algorithm>
#include <iostream>
#include <vector>

int main() {
    const std::vector<int> numbers{10, 20, 30, 40, 50};

    const bool exists = std::ranges::contains(numbers, 30);

    std::cout << std::boolalpha << exists << '\n';
}
```

خروجی برنامه:

```text
true
```

## شکل‌های مختلف فراخوانی

الگوریتم `std::ranges::contains` در ++C23 دو شکل اصلی فراخوانی دارد: یک شکل مبتنی بر Iterator و Sentinel و یک شکل مبتنی بر خود Range.

### شکل مبتنی بر Iterator و Sentinel

در این شکل، ابتدا و انتهای محدوده به الگوریتم داده می‌شوند:

```cpp
std::ranges::contains(first, last, value);
```

پارامترها به این صورت هستند:

- `first`: یک Input Iterator که شروع محدوده را مشخص می‌کند.
- `last`: یک Sentinel سازگار با Iterator شروع.
- `value`: مقداری که باید وجود آن در محدوده بررسی شود.

برای مثال:

```cpp
#include <algorithm>
#include <array>
#include <iostream>

int main() {
    const std::array values{10, 20, 30, 40};

    const bool found = std::ranges::contains(
        values.begin(),
        values.end(),
        30
    );

    std::cout << std::boolalpha << found << '\n';
}
```

مزیت این Overload آن است که لازم نیست نوع Iterator انتهایی دقیقاً با نوع Iterator ابتدایی یکسان باشد؛ کافی است مفهوم `std::sentinel_for` را برآورده کند. این ویژگی با طراحی Ranges سازگار است و برای Rangeهایی که Iterator و Sentinel متفاوت دارند اهمیت دارد.

### شکل مبتنی بر Range

در شکل دوم، خود Range به الگوریتم داده می‌شود:

```cpp
std::ranges::contains(range, value);
```

در این حالت الگوریتم Iterator ابتدا و Sentinel انتهای Range را از طریق `std::ranges::begin` و `std::ranges::end` به دست می‌آورد.

```cpp
#include <algorithm>
#include <iostream>
#include <list>

int main() {
    const std::list<int> values{3, 6, 9, 12};

    const bool found = std::ranges::contains(values, 9);

    std::cout << std::boolalpha << found << '\n';
}
```

این Overload در استفاده‌های روزمره معمولاً خواناتر است؛ زیرا به‌جای جدا کردن ابتدا و انتهای محدوده، مستقیماً خود Range را دریافت می‌کند.

## نحوه مقایسه عناصر

در حالت معمول، الگوریتم هر عنصر را با مقدار موردنظر مقایسه می‌کند. این مقایسه با استفاده از `std::ranges::equal_to` انجام می‌شود.

از نظر مفهومی، رفتار الگوریتم را می‌توان به شکل زیر در نظر گرفت:

```cpp
for (auto it = first; it != last; ++it) {
    if (*it == value) {
        return true;
    }
}

return false;
```

این قطعه صرفاً برای توضیح ایده الگوریتم است و پیاده‌سازی استاندارد آن محسوب نمی‌شود. پیاده‌سازی مفهومی استاندارد از سازوکارهای Ranges و Projection پشتیبانی می‌کند.

یک تفاوت فنی مهم با بعضی از الگوریتم‌های قدیمی وجود دارد: محدودیت‌های نوعی `std::ranges::contains` بر پایه Conceptهای کتابخانه Ranges تعریف شده‌اند. به همین دلیل، مقایسه باید الزامات `std::indirect_binary_predicate` با `std::ranges::equal_to` را برآورده کند. در نتیجه، صرفاً معتبر بودن یک عبارت مقایسه در یک جهت لزوماً برای پذیرفته شدن فراخوانی کافی نیست.

## مفهوم Projection

یکی از قابلیت‌های کاربردی الگوریتم‌های Ranges، پشتیبانی از Projection است. Projection تابع یا شیء فراخوانی‌پذیری است که پیش از مقایسه روی هر عنصر اعمال می‌شود.

به کمک Projection می‌توان یک ویژگی از عناصر را با مقدار موردنظر مقایسه کرد، بدون اینکه لازم باشد ساختار داده را تغییر دهیم یا یک حلقه دستی بنویسیم.

### جست‌وجو در یک Member از Object

فرض کنیم مجموعه‌ای از اشیای `User` داریم و می‌خواهیم بررسی کنیم آیا کاربری با شناسه مشخص در مجموعه وجود دارد یا خیر.

```cpp
#include <algorithm>
#include <iostream>
#include <string>
#include <vector>

struct User {
    int id;
    std::string name;
};

int main() {
    const std::vector<User> users{
        {101, "Alice"},
        {102, "Bob"},
        {103, "Charlie"}
    };

    const bool exists = std::ranges::contains(
        users,
        102,
        &User::id
    );

    std::cout << std::boolalpha << exists << '\n';
}
```

در این مثال، آرگومان سوم یعنی `&User::id` نقش Projection را دارد. بنابراین الگوریتم به‌جای مقایسه کل شیء `User` با عدد `102`، مقدار Member با نام `id` را از هر عنصر استخراج و با مقدار موردنظر مقایسه می‌کند.

این روش برای جست‌وجوی یک Field در مجموعه‌ای از Structها یا Classها بسیار مفید است.

### استفاده از Lambda به‌عنوان Projection

Projection محدود به Pointer to Member نیست. می‌توان از Lambda نیز استفاده کرد:

```cpp
#include <algorithm>
#include <string>
#include <vector>

struct Product {
    std::string name;
    int price;
};

int main() {
    const std::vector<Product> products{
        {"Keyboard", 80},
        {"Mouse", 25},
        {"Monitor", 220}
    };

    const bool exists = std::ranges::contains(
        products,
        220,
        [](const Product& product) {
            return product.price;
        }
    );
}
```

در این نمونه، Lambda مقدار `price` را برمی‌گرداند و الگوریتم همان مقدار را با `220` مقایسه می‌کند.

### جست‌وجو با Projectionهای محاسباتی

Projection می‌تواند محاسبه‌ای انجام دهد و الزاماً به استخراج مستقیم یک Member محدود نیست:

```cpp
#include <algorithm>
#include <vector>

int main() {
    const std::vector<int> values{1, 2, 3, 4, 5};

    const bool exists = std::ranges::contains(
        values,
        9,
        [](int value) {
            return value * value;
        }
    );
}
```

در این مثال، مقادیر تبدیل‌شده با `9` مقایسه می‌شوند؛ بنابراین وجود عدد `3` باعث می‌شود نتیجه `true` باشد.

باید توجه داشت که Projection برای تبدیل هر عنصر پیش از مقایسه است، نه برای تعریف یک شرط دلخواه مستقل. اگر منطق موردنظر به Predicate سفارشی نیاز دارد، باید از الگوریتم مناسب‌تری مانند `std::ranges::find_if` استفاده کنیم.

## تفاوت Projection و Predicate

در زمان استفاده از الگوریتم‌های Ranges، تشخیص تفاوت Projection و Predicate اهمیت زیادی دارد.

- **Projection** مقدار یا ویژگی‌ای را از هر عنصر استخراج یا محاسبه می‌کند تا الگوریتم روی آن کار کند.
- **Predicate** یک شرط را بررسی می‌کند و نتیجه‌ای از نوع منطقی تولید می‌کند.

الگوریتم `std::ranges::contains` پارامتر Predicate سفارشی ندارد. مقایسه نهایی آن بر اساس برابری انجام می‌شود؛ اما می‌توان با Projection تعیین کرد چه چیزی از هر عنصر با مقدار هدف مقایسه شود.

برای مثال، اگر هدف پیدا کردن اولین محصولی باشد که قیمت آن کمتر از مقدار مشخصی است، شرط ما برابری نیست. در چنین شرایطی `std::ranges::find_if` انتخاب مناسب‌تری است:

```cpp
#include <algorithm>
#include <vector>

struct Product {
    int price;
};

int main() {
    const std::vector<Product> products{
        {80},
        {25},
        {220}
    };

    const auto it = std::ranges::find_if(
        products,
        [](const Product& product) {
            return product.price < 50;
        }
    );

    const bool found = it != products.end();
}
```

در این مثال، Predicate مستقیماً شرط موردنظر را تعریف می‌کند و نتیجه جست‌وجو نیز Iterator عنصر پیدا‌شده است.

اگر فقط نتیجه منطقی لازم باشد، می‌توان نتیجه `find_if` را با `std::ranges::end` مقایسه کرد. با این حال، `contains` جایگزین `find_if` نیست؛ زیرا هدف و نوع مقایسه این دو الگوریتم متفاوت است.

## ارتباط با std::ranges::find

الگوریتم `std::ranges::contains` از نظر هدف به `std::ranges::find` بسیار نزدیک است، اما خروجی و قصد برنامه‌نویس در آن‌ها متفاوت است.

| ویژگی | `std::ranges::contains` | `std::ranges::find` |
|---|---|---|
| هدف | بررسی وجود مقدار | پیدا کردن موقعیت مقدار |
| نوع خروجی | `bool` | Iterator |
| توقف زودهنگام | بله، پس از اولین تطبیق | بله، پس از اولین تطبیق |
| Projection | دارد | دارد |
| Predicate سفارشی | ندارد | در خانواده `find_if` وجود دارد |

اگر فقط می‌خواهیم بدانیم یک مقدار وجود دارد یا نه، `contains` بیان مستقیم‌تری از قصد ما است:

```cpp
const bool found = std::ranges::contains(values, target);
```

اما اگر به Iterator عنصر پیدا‌شده نیاز داشته باشیم، باید از `find` استفاده کنیم:

```cpp
const auto it = std::ranges::find(values, target);

if (it != std::ranges::end(values)) {
    // Use the found element
}
```

استفاده از `contains` در شرایطی که بعداً به Iterator نیاز داریم، باعث می‌شود جست‌وجو را دوباره انجام دهیم؛ بنابراین در چنین حالتی `find` انتخاب بهتری است.

## ارتباط با std::find قدیمی

پیش از معرفی Ranges، الگوریتم `std::find` در Header مربوط به `<algorithm>` برای جست‌وجوی مقدار استفاده می‌شد:

```cpp
#include <algorithm>
#include <vector>

int main() {
    const std::vector<int> values{10, 20, 30, 40};

    const auto it = std::find(
        values.begin(),
        values.end(),
        30
    );

    const bool found = it != values.end();
}
```

این الگوریتم همچنان در ++C23 معتبر است و حذف نشده است. تفاوت اصلی این است که `std::ranges::contains` برای حالتی طراحی شده که تنها نتیجه عضویت موردنیاز باشد و علاوه بر Iterator/Sentinel، Overload مبتنی بر Range و Projection را نیز ارائه می‌کند.

در کدهای جدیدی که از Ranges استفاده می‌کنند، معمولاً `std::ranges::contains` برای بررسی وجود یک مقدار انتخاب روشن‌تری است؛ اما در کدهای قدیمی یا شرایطی که به Iterator نیاز داریم، `std::find` همچنان کاربرد دارد.

## پیچیدگی زمانی و رفتار جست‌وجو

پیچیدگی زمانی این الگوریتم خطی است:

\[
O(N)
\]

که در آن `N` تعداد عناصر محدوده است.

طبق مشخصات استاندارد، الگوریتم حداکثر به تعداد عناصر محدوده، Projection و مقایسه را اعمال می‌کند. اگر مقدار در ابتدای محدوده پیدا شود، جست‌وجو زودتر متوقف خواهد شد.

برای مثال، در محدوده زیر:

```text
[10, 20, 30, 40, 50]
```

اگر مقدار `10` را جست‌وجو کنیم، فقط اولین عنصر بررسی می‌شود. اما اگر مقدار `50` وجود داشته باشد، ممکن است تمام پنج عنصر بررسی شوند. اگر مقدار اصلاً وجود نداشته باشد نیز تمام عناصر باید بررسی شوند.

بنابراین:

- در بهترین حالت، زمان جست‌وجو `O(1)` است.
- در بدترین حالت، زمان جست‌وجو `O(N)` است.
- در حالت کلی، پیچیدگی زمانی `O(N)` خواهد بود.

این الگوریتم هیچ تضمینی برای جست‌وجوی لگاریتمی یا ثابت ارائه نمی‌کند؛ حتی اگر Range از نوعی باشد که داده‌های آن مرتب شده‌اند.

## نکته مهم درباره Containerهای Associative

وجود `std::ranges::contains` به این معنا نیست که همیشه باید از آن برای بررسی عضویت در تمام Containerها استفاده کنیم.

بعضی Containerها مانند `std::set`، `std::map`، `std::unordered_set` و `std::unordered_map` تابع Member مخصوصی به نام `contains` دارند که از ++C20 در دسترس است.

این توابع Member از ساختار داخلی Container استفاده می‌کنند و معمولاً برای بررسی عضویت بسیار کارآمدتر از پیمایش خطی هستند.

```cpp
#include <iostream>
#include <set>

int main() {
    const std::set<int> values{10, 20, 30, 40};

    const bool found = values.contains(30);

    std::cout << std::boolalpha << found << '\n';
}
```

برای `std::set` و `std::map`، پیچیدگی `contains` عضو معمولاً `O(log N)` است. در Containerهای Unordered مانند `std::unordered_set` و `std::unordered_map`، پیچیدگی متوسط `O(1)` و بدترین حالت `O(N)` است.

در مقابل، `std::ranges::contains` یک الگوریتم عمومی است و عناصر Range را به‌صورت خطی بررسی می‌کند. حتی اگر Range از یک `std::set` ساخته شده باشد، این الگوریتم از قابلیت جست‌وجوی درختی داخلی آن استفاده نمی‌کند.

بنابراین برای Containerهای Associative معمولاً بهتر است از Member Function خود Container استفاده کنیم:

```cpp
std::set<int> values{10, 20, 30};

bool found = values.contains(20);
```

اما برای Containerهای ترتیبی مانند `std::vector`، `std::list` و `std::array`، الگوریتم `std::ranges::contains` انتخاب مناسبی است.

## کار با Viewها و Rangeهای تولیدشده

یکی از مزیت‌های الگوریتم‌های Ranges این است که می‌توانند با Viewها نیز کار کنند. از آنجا که Viewها ممکن است عناصر را به‌صورت Lazy تولید یا تبدیل کنند، نیازی نیست حتماً یک Container مستقل برای داده‌ها داشته باشیم.

برای مثال:

```cpp
#include <algorithm>
#include <ranges>

int main() {
    auto values = std::views::iota(1, 10)
                | std::views::filter([](int value) {
                      return value % 2 == 0;
                  });

    const bool found = std::ranges::contains(values, 6);
}
```

در این مثال، View فقط اعداد زوج بازه را در اختیار الگوریتم قرار می‌دهد. مقدار `6` در این View وجود دارد؛ بنابراین نتیجه `true` است.

نکته مهم آن است که `contains` برای پاسخ دادن به سؤال، View را پیمایش می‌کند. اگر View محاسباتی پرهزینه داشته باشد، آن محاسبات هنگام پیمایش انجام می‌شوند.

همچنین اگر View از نوعی باشد که عناصر آن را از یک Range تک‌بارمصرف یا Single-pass دریافت می‌کند، نباید فرض کنیم پس از اجرای `contains` امکان پیمایش دوباره آن با همان وضعیت قبلی وجود دارد.

## Rangeهای بی‌نهایت و خطر عدم خاتمه

الگوریتم `std::ranges::contains` به‌طور ذاتی برای Rangeهای محدود طراحی نشده است؛ از نظر Constraint، به `std::ranges::input_range` نیاز دارد و این Concept الزاماً محدود بودن Range را تضمین نمی‌کند.

برای نمونه، `std::views::iota(0)` یک دنباله نامتناهی از اعداد صحیح تولید می‌کند. اگر مقدار موردنظر در این دنباله وجود داشته باشد، الگوریتم پس از رسیدن به آن مقدار خاتمه می‌یابد:

```cpp
#include <algorithm>
#include <ranges>

int main() {
    auto numbers = std::views::iota(0);

    const bool found = std::ranges::contains(numbers, 100);
}
```

اما اگر مقداری را جست‌وجو کنیم که هرگز در Range وجود ندارد، الگوریتم هیچ‌گاه به انتهای محدوده نمی‌رسد و خاتمه پیدا نمی‌کند.

```cpp
#include <algorithm>
#include <ranges>

int main() {
    auto numbers = std::views::iota(0);

    const bool found = std::ranges::contains(numbers, -1);
}
```

در این مثال، جست‌وجو برای `-1` پایان نمی‌یابد؛ زیرا دنباله از صفر شروع می‌شود و به انتها نیز نمی‌رسد.

بنابراین پیش از اجرای الگوریتم روی یک Range نامتناهی، باید مطمئن باشیم که مقدار موردنظر در آن وجود دارد یا محدودیتی برای پیمایش در نظر بگیریم.

## کار با Rangeهای موقت

Overload مبتنی بر Range از Reference به Range استفاده می‌کند و نتیجه آن فقط یک مقدار `bool` است. به همین دلیل، می‌توان یک Range موقت را نیز به آن ارسال کرد:

```cpp
#include <algorithm>
#include <vector>

int main() {
    const bool found = std::ranges::contains(
        std::vector<int>{10, 20, 30},
        20
    );
}
```

در این فراخوانی، عمر `std::vector` موقت تا پایان Full-expression ادامه دارد و الگوریتم پیش از پایان آن، جست‌وجو را انجام می‌دهد.

این موضوع با الگوریتم‌هایی که Iterator برمی‌گردانند تفاوت مهمی دارد: در آن الگوریتم‌ها باید مراقب عمر Range موقت و معتبر ماندن Iterator خروجی باشیم؛ اما `contains` فقط `bool` برمی‌گرداند و Iterator را در اختیار فراخواننده قرار نمی‌دهد.

## کار با آرایه‌های C و std::array

الگوریتم `std::ranges::contains` فقط به Containerهای استاندارد محدود نیست. آرایه‌های معمولی C نیز در صورت فراهم بودن الزامات Range قابل استفاده هستند:

```cpp
#include <algorithm>

int main() {
    const int values[]{10, 20, 30, 40};

    const bool found = std::ranges::contains(values, 30);
}
```

همچنین استفاده از `std::array` نیز به شکل طبیعی امکان‌پذیر است:

```cpp
#include <algorithm>
#include <array>

int main() {
    const std::array<int, 4> values{10, 20, 30, 40};

    const bool found = std::ranges::contains(values, 30);
}
```

در هر دو حالت، الگوریتم به‌صورت خودکار ابتدا و انتهای محدوده را دریافت می‌کند.

## استفاده در constexpr

الگوریتم `std::ranges::contains` از ++C23 به‌صورت `constexpr` تعریف شده است؛ بنابراین در صورت فراهم بودن شرایط Constant Evaluation، می‌توان از آن در زمان کامپایل نیز استفاده کرد.

```cpp
#include <algorithm>
#include <array>

constexpr std::array values{10, 20, 30, 40};

static_assert(std::ranges::contains(values, 30));
static_assert(!std::ranges::contains(values, 99));

int main() {
}
```

در این مثال، هر دو بررسی در زمان کامپایل انجام می‌شوند. اگر مقدار موردنظر در آرایه وجود نداشته باشد، شرط مربوط به `static_assert` شکست می‌خورد و برنامه کامپایل نخواهد شد.

## محدودیت‌ها و اشتباهات رایج

### انتظار دریافت Iterator از contains

خروجی `std::ranges::contains` از نوع `bool` است. این تابع محل پیدا شدن عنصر را مشخص نمی‌کند.

اگر لازم است عنصر پیدا‌شده را بخوانیم، تغییر دهیم یا از Iterator آن در ادامه الگوریتم استفاده کنیم، باید از `std::ranges::find` کمک بگیریم.

### تلاش برای ارسال Predicate سفارشی

الگوریتم `contains` پارامتر Predicate ندارد. پارامتر اختیاری پس از مقدار جست‌وجو، Projection است؛ بنابراین نباید آن را با Predicate اشتباه بگیریم.

اگر هدف بررسی شرطی غیر از برابری باشد، الگوریتم‌هایی مانند `std::ranges::find_if` مناسب‌تر هستند.

### فرض پیچیدگی ثابت یا لگاریتمی

این الگوریتم یک جست‌وجوی خطی انجام می‌دهد. استفاده از آن روی `std::set` یا `std::unordered_set` باعث نمی‌شود از ساختار داخلی این Containerها برای جست‌وجو استفاده شود.

برای چنین Containerهایی باید Member Function مربوط به خودشان را در نظر گرفت.

### اشتباه گرفتن جست‌وجوی مقدار با جست‌وجوی زیررشته

الگوریتم `std::ranges::contains` بررسی می‌کند که آیا یک عنصر مشخص در Range وجود دارد یا خیر. این الگوریتم برای بررسی وجود یک Sequence پیوسته از عناصر درون Sequence دیگر طراحی نشده است.

برای جست‌وجوی یک Subrange در یک Range دیگر، الگوریتم `std::ranges::contains_subrange` در ++C23 وجود دارد. برای جست‌وجوی Substring در `std::string` نیز می‌توان از Member Functionهایی مانند `find` استفاده کرد.

### نادیده گرفتن هزینه Projection

اگر Projection عملیات محاسباتی پرهزینه‌ای انجام دهد، این عملیات ممکن است برای هر عنصر بررسی‌شده اجرا شود. در نتیجه، هزینه واقعی جست‌وجو فقط به مقایسه محدود نیست.

اگر Projection نتیجه‌ای را محاسبه می‌کند که استفاده مجدد از آن اهمیت دارد، باید هزینه محاسبه یا امکان ذخیره‌سازی نتیجه را نیز در طراحی در نظر بگیریم.

### فرض قابل تکرار بودن تمام Rangeها

هر `input_range` الزاماً یک Range چندبارقابل‌پیمایش نیست. بعضی Rangeها از منابع Single-pass استفاده می‌کنند. اجرای الگوریتم می‌تواند آن‌ها را مصرف کند؛ بنابراین نباید بدون بررسی نوع Range فرض کنیم که پس از جست‌وجو می‌توان همان داده‌ها را دوباره از ابتدا خواند.

## بررسی Feature-test Macro

برای بررسی پشتیبانی کتابخانه استاندارد از این قابلیت، می‌توان از Feature-test Macro مربوط به آن استفاده کرد:

```cpp
#include <algorithm>
#include <version>

#if defined(__cpp_lib_ranges_contains) && \
    __cpp_lib_ranges_contains >= 202207L

    // std::ranges::contains is available

#endif
```

مقدار استاندارد این Macro برابر `202207L` است. این Macro در واقع پشتیبانی کتابخانه استاندارد از قابلیت‌های معرفی‌شده در پیشنهاد P2302R4 را مشخص می‌کند؛ بنابراین برای تشخیص پشتیبانی کتابخانه از `std::ranges::contains` کاربرد دارد.

باید توجه داشت که انتخاب گزینه زبان ++C23 در Compiler به‌تنهایی تضمین نمی‌کند تمام قابلیت‌های کتابخانه استاندارد آن نسخه پیاده‌سازی شده باشند. پشتیبانی Compiler و Standard Library را باید جداگانه بررسی کرد.

## جمع‌بندی

الگوریتم `std::ranges::contains` در ++C23 راهی مستقیم و خوانا برای بررسی وجود یک مقدار در یک Range فراهم می‌کند. این الگوریتم از Header مربوط به `<algorithm>` در دسترس است، نتیجه‌ای از نوع `bool` برمی‌گرداند و برای مقایسه عناصر از `std::ranges::equal_to` استفاده می‌کند.

مهم‌ترین نکات کاربردی آن عبارت‌اند از:

- زمانی از `std::ranges::contains` استفاده کنید که فقط وجود یا عدم وجود یک مقدار اهمیت دارد.
- اگر به Iterator عنصر پیدا‌شده نیاز دارید، `std::ranges::find` انتخاب مناسب‌تری است.
- برای جست‌وجو در Memberهای یک Object می‌توانید از Projection استفاده کنید.
- برای شرط‌های سفارشی که مبتنی بر برابری نیستند، از `std::ranges::find_if` استفاده کنید.
- برای Containerهای Associative، معمولاً Member Function خود Container مانند `contains` کارآمدتر است.
- پیچیدگی زمانی الگوریتم خطی است و در صورت پیدا کردن مقدار، جست‌وجو زودتر متوقف می‌شود.
- هنگام استفاده از Viewها و Rangeهای نامتناهی یا Single-pass باید به رفتار پیمایش و امکان خاتمه توجه کنید.

در مجموع، `std::ranges::contains` جایگزینی خواناتر برای الگوی رایج `std::ranges::find(...) != std::ranges::end(...)` است؛ اما انتخاب آن باید بر اساس این باشد که آیا واقعاً فقط یک نتیجه منطقی لازم داریم یا به Iterator و اطلاعات بیشتری از عنصر پیدا‌شده نیاز داریم.

## منابع و مطالعه بیشتر

- [cppreference — std::ranges::contains](https://en.cppreference.com/w/cpp/algorithm/ranges/contains)
- [WG21 — P2302R4: ranges::contains](https://wg21.link/P2302R4)
- [cppreference — Feature-test macros](https://en.cppreference.com/w/cpp/feature_test)


---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>