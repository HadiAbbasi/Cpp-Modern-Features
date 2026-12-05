<div align="center">

[🇺🇸 English](../../en/cpp23/std_views_stride.md) | [🇮🇷 فارسی](./std_views_stride.md)

</div>

---

# **آموزش جامع std::views::stride در ++C23**

قابلیت `std::views::stride` یکی از Range Adaptorهای استاندارد ++C23 است که امکان پیمایش یک Range با فاصله مشخص بین عناصر را فراهم می‌کند.

این قابلیت زمانی مفید است که بخواهیم به‌جای پیمایش تمام عناصر یک مجموعه، فقط عناصر واقع در موقعیت‌های مشخصی را پردازش کنیم؛ بدون اینکه مجبور باشیم یک Container جدید بسازیم یا از حلقه‌های دستی مبتنی بر افزایش Iterator استفاده کنیم.

برای مثال، فرض کنید مجموعه‌ای از اعداد زیر را داریم:

```
std::vector<int> numbers = {
    10, 20, 30, 40, 50, 60, 70, 80, 90
};
```

اگر بخواهیم فقط یک عنصر از هر دو عنصر را انتخاب کنیم، خروجی موردنظر چنین خواهد بود:

```
10 30 50 70 90
```

در روش‌های قدیمی‌تر معمولاً باید از حلقه‌ای با افزایش دوواحدی استفاده می‌کردیم:

```
for (std::size_t i = 0; i < numbers.size(); i += 2) {
    std::cout << numbers[i] << ' ';
}
```

اما در ++C23 می‌توانیم همین رفتار را با استفاده از `std::views::stride` به‌شکل declarative و سازگار با Ranges پیاده‌سازی کنیم:

```
for (int value : numbers | std::views::stride(2)) {
    std::cout << value << ' ';
}
```

خروجی:

```
10 30 50 70 90
```

نکته مهم این است که `stride` صرفاً یک روش کوتاه‌تر برای نوشتن حلقه نیست؛ بلکه یک View استاندارد است که با معماری Ranges در ++C20 و قابلیت‌های تکمیلی ++C23 یکپارچه شده است.

در ادامه، ابتدا رفتار این View را به‌صورت دقیق بررسی می‌کنیم و سپس به نحوه پیاده‌سازی، ویژگی‌های Iterator، ترکیب با سایر Viewها، محدودیت‌ها و کاربردهای حرفه‌ای آن می‌پردازیم.

## **معرفی ساختار و نحوه دسترسی**

قابلیت `stride` بخشی از کتابخانه استاندارد Ranges است و در Header زیر تعریف شده است:

```
#include <ranges>
```

فضای نام اصلی آن به شکل زیر است:

```
std::views::stride
```

همچنین نوع پیاده‌سازی‌کننده این View در فضای نام `std::ranges` قرار دارد:

```
std::ranges::stride_view
```

در واقع `std::views::stride` یک Range Adaptor Object است که با دریافت یک Range و یک مقدار عددی، یک `stride_view` تولید می‌کند.

دو شکل اصلی استفاده از آن عبارت‌اند از:

**استفاده مستقیم از Range:**

```
auto result = std::views::stride(numbers, 2);
```

**استفاده به شکل Pipeline:**

```
auto result = numbers | std::views::stride(2);
```

هر دو روش از نظر معنایی معادل هستند.

### **مفهوم Stride چیست؟**

اصطلاح Stride به فاصله‌ای اشاره دارد که هنگام حرکت در یک مجموعه طی می‌کنیم.

فرض کنید مجموعه‌ای شامل اعداد ۱ تا ۱۲ داریم و مقدار Stride برابر ۳ است:

```
Index:  0  1  2  3  4  5  6  7  8  9  10  11
Value:  1  2  3  4  5  6  7  8  9  10  11  12
        ↑        ↑        ↑        ↑
```

در این حالت، عناصر واقع در Indexهای زیر انتخاب می‌شوند:

```
0, 3, 6, 9
```

بنابراین خروجی برابر خواهد بود با:

```
1 4 7 10
```

نکته مهم این است که مقدار Stride نشان‌دهنده فاصله حرکتی است، نه تعداد عناصری که می‌خواهیم انتخاب کنیم.

برای مثال:

| مقدار Stride | رفتار                          |
| ------------ | ------------------------------ |
| `1`          | انتخاب تمام عناصر              |
| `2`          | انتخاب یک عنصر در میان         |
| `3`          | انتخاب یک عنصر از هر سه عنصر   |
| `4`          | انتخاب یک عنصر از هر چهار عنصر |
| `5`          | انتخاب یک عنصر از هر پنج عنصر  |

در نتیجه، اگر مقدار Stride برابر ۳ باشد، عنصر بعدی با سه موقعیت فاصله از عنصر فعلی انتخاب می‌شود.

## **مثال‌های اولیه**

برای درک بهتر رفتار `stride`، چند مثال کاربردی را بررسی می‌کنیم.

### **انتخاب عناصر با فاصله مشخص**

در مثال زیر، یک مجموعه شامل اعداد ۱ تا ۱۰ ایجاد می‌کنیم و با استفاده از `stride(2)` عناصر زوج از نظر موقعیت را انتخاب می‌کنیم:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> numbers{
        1, 2, 3, 4, 5, 6, 7, 8, 9, 10
    };

    for (int value : numbers | std::views::stride(2)) {
        std::cout << value << ' ';
    }
}
```

خروجی:

```
1 3 5 7 9
```

توجه کنید که منظور از انتخاب عناصر زوج در این مثال، انتخاب موقعیت‌های زوج از نظر Index است، نه انتخاب اعداد زوج.

### **انتخاب عناصر با فاصله سه‌تایی**

در این مثال مقدار Stride را برابر ۳ قرار می‌دهیم:

```
std::vector<int> numbers{
    10, 20, 30, 40, 50, 60, 70, 80, 90
};

auto result = numbers | std::views::stride(3);

for (int value : result) {
    std::cout << value << ' ';
}
```

خروجی:

```
10 40 70
```

### **استفاده از std::views::iota**

یکی از کاربردهای جالب `stride` ترکیب آن با `std::views::iota` است.

در این مثال به‌جای ایجاد یک Container، مستقیماً یک دنباله عددی تولید می‌کنیم:

```
#include <iostream>
#include <ranges>

int main() {
    auto numbers = std::views::iota(0, 20);

    auto result = numbers | std::views::stride(4);

    for (int value : result) {
        std::cout << value << ' ';
    }
}
```

خروجی:

```
0 4 8 12 16
```

این روش به‌خصوص هنگام تولید دنباله‌های عددی، شبیه‌سازی‌ها و پردازش داده‌هایی که نیازی به ذخیره‌سازی اولیه ندارند، مفید است.

## **رفتار در انتهای Range**

یکی از نکات مهم در استفاده از `stride`، رفتار آن هنگام رسیدن به انتهای Range است.

فرض کنید مجموعه‌ای شامل ۱۰ عنصر داریم و مقدار Stride برابر ۴ است:

```
std::vector<int> numbers{
    1, 2, 3, 4, 5, 6, 7, 8, 9, 10
};

auto result = numbers | std::views::stride(4);
```

موقعیت‌های انتخاب‌شده عبارت‌اند از:

```
Index:  0  1  2  3  4  5  6  7  8  9
Value:  1  2  3  4  5  6  7  8  9  10
        ↑           ↑           ↑
```

خروجی:

```
1 5 9
```

ممکن است این سؤال پیش بیاید که چرا عنصر دهم انتخاب نشده است؟

زیرا `stride` از ابتدای Range حرکت می‌کند و در هر مرحله به‌اندازه مقدار Stride جلو می‌رود. بنابراین موقعیت‌های انتخاب‌شده باید با فاصله ثابت از موقعیت ابتدایی باشند.

به عبارت دیگر، `stride` آخرین عنصر را به‌صورت ویژه انتخاب نمی‌کند.

اگر آخرین موقعیت انتخاب‌شده به انتهای Range نرسد، عناصر باقی‌مانده نادیده گرفته می‌شوند.

### **رفتار در Rangeهای کوچک‌تر از Stride**

اگر تعداد عناصر Range از مقدار Stride کمتر باشد، فقط اولین عنصر انتخاب می‌شود.

```
std::vector<int> numbers{10, 20, 30};

auto result = numbers | std::views::stride(5);
```

خروجی:

```
10
```

### **رفتار در Range خالی**

اگر Range خالی باشد، خروجی نیز خالی خواهد بود:

```
std::vector<int> numbers;

auto result = numbers | std::views::stride(3);

for (int value : result) {
    std::cout << value << ' ';
}
```

در این حالت حلقه هیچ بار اجرا نمی‌شود.

## **محدودیت مقدار Stride**

یکی از مهم‌ترین محدودیت‌های این View، مثبت بودن مقدار Stride است.

مقدار Stride باید بزرگ‌تر از صفر باشد:

```
auto valid1 = numbers | std::views::stride(1);
auto valid2 = numbers | std::views::stride(3);
```

اما مقادیر زیر معتبر نیستند:

```
auto invalid1 = numbers | std::views::stride(0);
auto invalid2 = numbers | std::views::stride(-1);
```

طبق قرارداد استاندارد، سازنده `stride_view` دارای پیش‌شرط `stride > 0` است. نقض این پیش‌شرط موجب Undefined Behavior می‌شود.

بنابراین نباید انتظار داشته باشیم که مقدار صفر به معنای انتخاب نکردن هیچ عنصری یا مقدار منفی به معنای حرکت معکوس باشد.

### **آیا می‌توان از Stride منفی استفاده کرد؟**

خیر. `std::views::stride` برای حرکت رو به جلو با فاصله مثبت طراحی شده است.

اگر بخواهیم عناصر را از انتهای یک Range به سمت ابتدا پیمایش کنیم، می‌توانیم از ترکیب `std::views::reverse` و `std::views::stride` استفاده کنیم:

```
std::vector<int> numbers{
    1, 2, 3, 4, 5, 6, 7, 8, 9, 10
};

auto result = numbers
    | std::views::reverse
    | std::views::stride(2);
```

خروجی:

```
10 8 6 4 2
```

در این روش ابتدا ترتیب عناصر معکوس می‌شود و سپس `stride` روی ترتیب جدید اعمال می‌شود.

توجه کنید که `reverse` به Rangeای نیاز دارد که قابلیت Bidirectional داشته باشد.

## **نحوه ترکیب با سایر Range Adaptorها**

یکی از مهم‌ترین مزیت‌های `stride`، امکان ترکیب آن با سایر Range Adaptorها است.

از آنجا که خروجی `stride` یک View است، می‌توانیم آن را در یک Pipeline قرار دهیم و چندین مرحله پردازش را به یکدیگر متصل کنیم.

در این بخش چند ترکیب کاربردی را بررسی می‌کنیم.

### **ترکیب با std::views::filter**

فرض کنید می‌خواهیم ابتدا عناصر زوج را فیلتر کنیم و سپس از میان عناصر باقی‌مانده، یک عنصر از هر دو عنصر انتخاب کنیم.

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> numbers{
        1, 2, 3, 4, 5, 6, 7, 8, 9, 10,
        11, 12, 13, 14, 15, 16
    };

    auto result = numbers
        | std::views::filter([](int value) {
            return value % 2 == 0;
        })
        | std::views::stride(2);

    for (int value : result) {
        std::cout << value << ' ';
    }
}
```

خروجی:

```
2 6 10 14
```

در این Pipeline ابتدا عناصر زوج انتخاب می‌شوند:

```
2 4 6 8 10 12 14 16
```

سپس `stride(2)` روی Range حاصل اعمال می‌شود:

```
2 6 10 14
```

نکته مهم این است که ترتیب Range Adaptorها اهمیت دارد. در این مثال، `stride` روی خروجی `filter` اعمال شده است، نه روی Range اولیه.

### **ترکیب با std::views::transform**

فرض کنید می‌خواهیم ابتدا یک عنصر از هر سه عنصر انتخاب کنیم و سپس مقدار آن‌ها را به توان دو برسانیم.

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> numbers{
        1, 2, 3, 4, 5, 6, 7, 8, 9, 10
    };

    auto result = numbers
        | std::views::stride(3)
        | std::views::transform([](int value) {
            return value * value;
        });

    for (int value : result) {
        std::cout << value << ' ';
    }
}
```

خروجی:

```
1 16 49 100
```

در اینجا ابتدا عناصر زیر انتخاب می‌شوند:

```
1 4 7 10
```

سپس تبدیل موردنظر روی آن‌ها انجام می‌شود:

```
1 16 49 100
```

### **تفاوت ترتیب ترکیب Adaptorها**

یکی از نکات طراحی مهم در Ranges این است که جابه‌جایی ترتیب Adaptorها لزوماً نتیجه یکسانی تولید نمی‌کند.

برای مثال، دو Pipeline زیر را در نظر بگیرید:

```
auto first = numbers
    | std::views::filter(predicate)
    | std::views::stride(2);
```

```
auto second = numbers
    | std::views::stride(2)
    | std::views::filter(predicate);
```

در Pipeline اول ابتدا عناصر فیلتر می‌شوند و سپس یک عنصر از هر دو عنصر باقی‌مانده انتخاب می‌شود.

در Pipeline دوم ابتدا یک عنصر از هر دو عنصر Range اصلی انتخاب می‌شود و سپس شرط روی عناصر انتخاب‌شده اعمال می‌شود.

بنابراین این دو Pipeline می‌توانند خروجی کاملاً متفاوتی داشته باشند.

این موضوع هنگام طراحی Pipelineهای پیچیده اهمیت زیادی دارد.

## **بررسی ساختار داخلی stride_view**

برای استفاده حرفه‌ای از `stride` بهتر است بدانیم این View در داخل چگونه رفتار می‌کند و چه قابلیت‌هایی از Range اصلی خود به ارث می‌برد.

نوع اصلی پیاده‌سازی‌کننده این قابلیت عبارت است از:

```
std::ranges::stride_view<V>
```

این کلاس از `std::ranges::view_interface` ارث‌بری می‌کند و یک View روی Range دیگری ایجاد می‌کند.

### **نوع Range موردنیاز**

یکی از نکات جالب در طراحی `stride_view` این است که برخلاف بعضی Viewهای دیگر، به `forward_range` محدود نشده است.

شرط اصلی تعریف آن به شکل زیر است:

```
template<std::ranges::input_range V>
    requires std::ranges::view<V>
class stride_view;
```

یعنی Range داخلی باید حداقل مفهوم `input_range` را داشته باشد.

این موضوع باعث می‌شود `stride` بتواند روی Rangeهایی که فقط قابلیت پیمایش یک‌طرفه دارند نیز کار کند.

برای مثال:

- `input_range`
- `forward_range`
- `bidirectional_range`
- `random_access_range`

همگی می‌توانند مبنای ساخت یک `stride_view` باشند.

البته قابلیت‌های Iterator خروجی به قابلیت‌های Range اصلی وابسته هستند که در ادامه بررسی می‌کنیم.

### **ساختار مفهومی داخلی**

برای درک بهتر، می‌توانیم اعضای اصلی این View را به‌صورت ساده‌شده نمایش دهیم:

```
template<std::ranges::input_range V>
    requires std::ranges::view<V>
class stride_view
    : public std::ranges::view_interface<stride_view<V>>
{
private:
    V base_;
    std::ranges::range_difference_t<V> stride_;
};
```

این کد صرفاً نمایش مفهومی اعضای اصلی کلاس است و پیاده‌سازی کامل استاندارد نیست.

دو عضو مهم آن عبارت‌اند از:

**عضو&#x20;**`base_`**:**

این عضو View اصلی را نگهداری می‌کند؛ یعنی همان Rangeای که قرار است روی آن عملیات Stride انجام شود.

**عضو&#x20;**`stride_`**:**

این عضو فاصله پیمایش را نگهداری می‌کند.

بنابراین `stride_view` نیازی ندارد تمام عناصر انتخاب‌شده را در یک Container جدید ذخیره کند. بلکه با نگهداری View اصلی و مقدار Stride، نحوه پیمایش آن را تغییر می‌دهد.

### **بررسی تابع stride()**

کلاس `stride_view` تابع عضوی به نام `stride` دارد که مقدار Stride تنظیم‌شده را برمی‌گرداند.

```
std::vector<int> numbers{
    10, 20, 30, 40, 50, 60
};

auto result = numbers | std::views::stride(3);

std::cout << result.stride();
```

خروجی:

```
3
```

این تابع مقدار فاصله پیمایش را برمی‌گرداند، نه تعداد عناصری که View تولید می‌کند.

### **بررسی تابع base()**

تابع `base` امکان دسترسی به View اصلی نگهداری‌شده در `stride_view` را فراهم می‌کند.

```
std::vector<int> numbers{
    10, 20, 30, 40, 50, 60
};

auto result = numbers | std::views::stride(2);

auto originalRange = result.base();
```

در این مثال، `originalRange` به View اصلی اشاره دارد که `stride_view` بر اساس آن ساخته شده است.

نکته مهم این است که `base()` الزاماً یک کپی مستقل از داده‌های اصلی تولید نمی‌کند. نوع و رفتار آن به View داخلی بستگی دارد.

برای مثال، اگر View داخلی یک `ref_view` باشد، نسخه بازگردانده‌شده همچنان به همان Container اصلی ارجاع می‌دهد.

### **بررسی تابع size()**

یکی از قابلیت‌های مهم `stride_view` ارائه تابع `size` است؛ البته تنها زمانی که Range اصلی مفهوم `sized_range` را داشته باشد.

تعداد عناصر خروجی با استفاده از فرمول زیر محاسبه می‌شود:

\\[ \text{size} = \left\lceil \frac{N}{S} \right\rceil \\]

که در آن:

- \\(N\\): تعداد عناصر Range اصلی
- \\(S\\): مقدار Stride
- \\(\lceil x \rceil\\): تابع Ceiling یا گرد کردن به بالا

برای مثال، اگر Range اصلی ۱۰ عنصر داشته باشد و Stride برابر ۳ باشد:

\\[ \text{size} = \left\lceil \frac{10}{3} \right\rceil = 4 \\]

بنابراین View حاصل چهار عنصر خواهد داشت.

مثال:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> numbers{
        10, 20, 30, 40, 50,
        60, 70, 80, 90, 100
    };

    auto result = numbers | std::views::stride(3);

    std::cout << result.size();
}
```

خروجی:

```
4
```

توجه کنید که `size()` تعداد عناصر View را برمی‌گرداند، نه تعداد عناصر Range اصلی.

همچنین اگر Range اصلی `sized_range` نباشد، تابع `size()` برای این View در دسترس نخواهد بود.

## **بررسی رفتار Iterator**

یکی از مهم‌ترین بخش‌های `stride_view`، نحوه پیاده‌سازی Iterator آن است.

Iterator خروجی این View با توجه به قابلیت‌های Iterator مربوط به Range اصلی، می‌تواند قابلیت‌های متفاوتی داشته باشد.

این موضوع از نظر طراحی Generic Code اهمیت زیادی دارد.

### **مفهوم Iterator در stride_view**

فرض کنید یک Iterator روی ابتدای Range داریم.

در یک Range معمولی، عملیات Increment به شکل زیر عمل می‌کند:

```
++it;
```

در این حالت Iterator فقط یک موقعیت جلو می‌رود.

اما در Iterator مربوط به `stride_view`، عملیات Increment به‌اندازه مقدار Stride حرکت می‌کند.

برای مثال، اگر Stride برابر ۳ باشد:

```
Position 0
    |
    | ++it
    v
Position 3
    |
    | ++it
    v
Position 6
    |
    | ++it
    v
Position 9
```

بنابراین Iterator خروجی به‌جای حرکت یک‌مرحله‌ای، حرکت چندمرحله‌ای انجام می‌دهد.

### **نحوه برخورد با انتهای Range هنگام Increment**

نکته مهم این است که Iterator نباید هنگام افزایش، از انتهای Range عبور کند.

برای مثال، فرض کنید Range اصلی ۱۰ عنصر دارد و مقدار Stride برابر ۴ است.

موقعیت‌های معتبر عبارت‌اند از:

```
0, 4, 8
```

هنگام اجرای Increment روی Iterator مربوط به موقعیت ۸، دیگر چهار عنصر کامل برای حرکت وجود ندارد.

در این حالت Iterator به انتهای Range می‌رسد.

در واقع استاندارد از مکانیزمی استفاده می‌کند که حرکت Iterator را به انتهای Range محدود می‌کند.

بنابراین لازم نیست خودمان برای جلوگیری از عبور Iterator از انتهای مجموعه، شرط جداگانه‌ای بنویسیم.

### **قابلیت‌های Iterator خروجی**

قابلیت‌های Iterator در `stride_view` به شکل زیر تعیین می‌شوند:

| قابلیت Range اصلی     | قابلیت Iterator خروجی    |
| --------------------- | ------------------------ |
| `input_range`         | `input_iterator`         |
| `forward_range`       | `forward_iterator`       |
| `bidirectional_range` | `bidirectional_iterator` |
| `random_access_range` | `random_access_iterator` |

در نتیجه، اگر Range اصلی قابلیت Random Access داشته باشد، Iterator خروجی نیز می‌تواند قابلیت Random Access داشته باشد.

برای مثال:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> numbers{
        10, 20, 30, 40, 50,
        60, 70, 80, 90, 100
    };

    auto result = numbers | std::views::stride(2);

    auto it = result.begin();

    std::cout << *it << '\n';

    std::cout << *(it + 2) << '\n';

    std::cout << it[3] << '\n';
}
```

خروجی:

```
10
50
70
```

در این مثال:

- `*it` عنصر اول View را برمی‌گرداند.
- `it + 2` دو موقعیت در View جلو می‌رود؛ یعنی چهار موقعیت در Range اصلی.
- `it[3]` عنصر چهارم View را برمی‌گرداند.

نکته مهم این است که حرکت Iterator خروجی بر اساس موقعیت‌های View محاسبه می‌شود، نه موقعیت‌های متوالی Range اصلی.

### **قابلیت Bidirectional**

اگر Range اصلی از نوع `bidirectional_range` باشد، Iterator خروجی می‌تواند به عقب نیز حرکت کند.

برای مثال:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> numbers{
        10, 20, 30, 40, 50, 60,
        70, 80, 90, 100
    };

    auto result = numbers | std::views::stride(3);

    auto it = result.begin();

    ++it;

    std::cout << *it << '\n';

    --it;

    std::cout << *it << '\n';
}
```

خروجی:

```
40
10
```

در این مثال، Iterator ابتدا از عنصر اول به عنصر چهارم می‌رود و سپس به عنصر اول بازمی‌گردد.

### **قابلیت Random Access**

اگر Range اصلی از نوع `random_access_range` باشد، Iterator خروجی قابلیت‌هایی مانند موارد زیر را خواهد داشت:

```
it + n
it - n
it += n
it -= n
it[n]
```

این قابلیت‌ها امکان دسترسی مستقیم به عناصر View را فراهم می‌کنند.

البته باید توجه داشت که داشتن قابلیت Random Access به معنای Contiguous بودن نیست.

### **آیا Iterator مربوط به stride_view یک Contiguous Iterator است؟**

خیر.

حتی اگر Range اصلی از نوع `contiguous_range` باشد، Iterator خروجی `stride_view` مفهوم `contiguous_iterator` را مدل نمی‌کند.

دلیل این موضوع کاملاً روشن است.

فرض کنید عناصر اصلی در حافظه به‌صورت متوالی قرار گرفته‌اند:

```
10 20 30 40 50 60
```

اما View حاصل از `stride(2)` عناصر زیر را ارائه می‌کند:

```
10 30 50
```

فاصله حافظه‌ای میان عناصر انتخاب‌شده برابر فاصله حافظه‌ای عناصر متوالی نیست.

بنابراین نمی‌توان Iterator خروجی را به‌عنوان یک Iterator پیوسته در نظر گرفت.

این موضوع هنگام استفاده از APIهایی که به حافظه Contiguous نیاز دارند اهمیت زیادی دارد.

### **بررسی قابلیت Sized Range**

اگر Range اصلی `sized_range` باشد، `stride_view` نیز می‌تواند `sized_range` باشد.

برای مثال:

```
#include <ranges>
#include <vector>

int main() {
    std::vector<int> numbers{
        1, 2, 3, 4, 5, 6, 7, 8
    };

    auto result = numbers | std::views::stride(3);

    static_assert(std::ranges::sized_range<decltype(result)>);
}
```

اما اگر Range اصلی نتواند تعداد عناصر خود را در زمان ثابت و از طریق `ranges::size` ارائه کند، این قابلیت تضمین نمی‌شود.

توجه کنید که `sized_range` و `random_access_range` دو مفهوم مستقل هستند. داشتن یکی الزاماً به معنای داشتن دیگری نیست.

### **تفاوت Common Range و Sentinel**

در Ranges، انتهای یک Range الزاماً از همان نوع Iterator ابتدایی نیست.

گاهی `end()` یک Sentinel برمی‌گرداند.

`stride_view` نیز بسته به ویژگی‌های Range اصلی می‌تواند در انتها Iterator یا Sentinel ارائه کند.

برای مثال، در بعضی شرایط که Range اصلی `common_range` باشد، انتهای `stride_view` نیز با یک Iterator نمایش داده می‌شود.

در شرایط دیگر، ممکن است از `std::default_sentinel` استفاده شود.

این جزئیات برای استفاده معمولی از Range اهمیت زیادی ندارند، اما هنگام نوشتن Generic Code و طراحی APIهای مبتنی بر Iterator باید مورد توجه قرار بگیرند.

## **مفهوم Lazy Evaluation در stride**

یکی از مهم‌ترین ویژگی‌های Viewها در Ranges، رفتار Lazy آن‌ها است.

`std::views::stride` هنگام ساخت View، یک Container جدید ایجاد نمی‌کند و عناصر انتخاب‌شده را از قبل کپی نمی‌کند.

برای مثال:

```
std::vector<int> numbers{
    10, 20, 30, 40, 50, 60
};

auto result = numbers | std::views::stride(2);
```

در این لحظه فقط View موردنظر ساخته شده است.

عناصر هنگام پیمایش Range و در صورت نیاز از Container اصلی خوانده می‌شوند.

برای مثال:

```
for (int value : result) {
    std::cout << value << ' ';
}
```

در این مرحله است که Iterator حرکت می‌کند و عناصر موردنظر را ارائه می‌دهد.

### **تغییر عناصر Range اصلی**

از آنجا که `stride_view` معمولاً به عناصر اصلی ارجاع می‌دهد، تغییر عناصر Container اصلی می‌تواند در خروجی View نیز مشاهده شود.

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> numbers{
        10, 20, 30, 40, 50, 60
    };

    auto result = numbers | std::views::stride(2);

    numbers[2] = 300;

    for (int value : result) {
        std::cout << value << ' ';
    }
}
```

خروجی:

```
10 300 50
```

این رفتار یکی از مزایای Viewها است؛ زیرا برای مشاهده تغییرات داده‌های اصلی نیازی به ساخت مجدد Container خروجی نداریم.

البته اگر تغییرات Container باعث Invalid شدن Iteratorها یا Referenceهای آن شود، نباید انتظار داشته باشیم View همچنان معتبر باقی بماند.

### **آیا stride_view از داده‌های اصلی کپی می‌گیرد؟**

خیر، به‌طور معمول چنین اتفاقی نمی‌افتد.

البته باید میان خود View و داده‌های اصلی تفاوت قائل شویم.

`stride_view` شیء View داخلی را نگهداری می‌کند. این View داخلی ممکن است:

- یک `ref_view` باشد که به Container موجود ارجاع می‌دهد.
- یک View مستقل مانند `iota_view` باشد.
- یک View دیگر باشد که از ترکیب چند Range Adaptor ساخته شده است.

بنابراین رفتار مالکیت داده‌ها به نوع Range اصلی و نحوه ساخت View بستگی دارد.

## **کاربردهای عملی std::views::stride**

اکنون که با رفتار داخلی و قابلیت‌های Iterator آشنا شدیم، بهتر است چند کاربرد واقعی این قابلیت را بررسی کنیم.

### **پردازش پیکسل‌های تصویر**

فرض کنید داده‌های یک تصویر RGB به‌صورت یک آرایه خطی ذخیره شده‌اند:

```
R G B R G B R G B R G B
```

هر سه عنصر نماینده یک Pixel هستند.

اگر بخواهیم فقط مؤلفه قرمز پیکسل‌ها را انتخاب کنیم، می‌توانیم از `stride(3)` استفاده کنیم:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<unsigned char> pixels{
        255, 0, 0,
        0, 255, 0,
        0, 0, 255,
        255, 255, 0
    };

    auto redChannels = pixels | std::views::stride(3);

    for (unsigned char value : redChannels) {
        std::cout << static_cast<int>(value) << ' ';
    }
}
```

خروجی:

```
255 0 0 255
```

این روش برای دسترسی به کانال‌های داده در ساختارهای ساده و خطی مفید است.

البته در پردازش واقعی تصاویر باید به Pixel Format، Padding و نحوه ذخیره‌سازی کانال‌ها نیز توجه کرد.

### **نمونه‌برداری از داده‌ها**

فرض کنید مجموعه‌ای شامل مقادیر اندازه‌گیری‌شده در فواصل زمانی کوتاه داریم، اما برای تحلیل اولیه فقط به یک نمونه از هر پنج نمونه نیاز داریم.

```
std::vector<double> measurements{
    10.2, 10.4, 10.5, 10.8, 11.0,
    11.2, 11.5, 11.7, 12.0, 12.2,
    12.5, 12.8, 13.0, 13.2, 13.5
};

auto samples = measurements | std::views::stride(5);
```

خروجی:

```
10.2 11.2 12.5
```

این روش برای Downsampling ساده داده‌ها مفید است.

البته `stride` هیچ عملیات آماری یا Interpolation انجام نمی‌دهد و صرفاً نمونه‌های موجود را با فاصله مشخص انتخاب می‌کند.

### **پردازش ماتریس‌ها**

یکی دیگر از کاربردهای جالب `stride` کار با ماتریس‌هایی است که به‌صورت یک آرایه خطی ذخیره شده‌اند.

فرض کنید یک ماتریس ۴ در ۴ داریم:

```
1  2  3  4
5  6  7  8
9  10 11 12
13 14 15 16
```

اگر عناصر ماتریس به‌صورت Row-Major در یک `std::vector` ذخیره شده باشند، می‌توانیم عناصر ستون اول را با Stride برابر ۴ انتخاب کنیم:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> matrix{
        1,  2,  3,  4,
        5,  6,  7,  8,
        9,  10, 11, 12,
        13, 14, 15, 16
    };

    auto firstColumn = matrix | std::views::stride(4);

    for (int value : firstColumn) {
        std::cout << value << ' ';
    }
}
```

خروجی:

```
1 5 9 13
```

این روش برای پردازش داده‌های خطی که ساختار ماتریسی دارند بسیار مفید است.

توجه کنید که این مثال فقط ستون اول را استخراج می‌کند. برای استخراج ستون‌های دیگر می‌توانیم از `drop` نیز استفاده کنیم.

```
auto secondColumn = matrix
    | std::views::drop(1)
    | std::views::stride(4);
```

خروجی:

```
2 6 10 14
```

### **پردازش عناصر زوج و فرد بر اساس موقعیت**

فرض کنید بخواهیم عناصر واقع در موقعیت‌های زوج و فرد را جداگانه پردازش کنیم.

```
std::vector<int> numbers{
    10, 20, 30, 40, 50, 60, 70, 80
};

auto evenPositions = numbers | std::views::stride(2);

auto oddPositions = numbers
    | std::views::drop(1)
    | std::views::stride(2);
```

خروجی View اول:

```
10 30 50 70
```

خروجی View دوم:

```
20 40 60 80
```

در این مثال، با ترکیب `drop` و `stride` می‌توانیم دو مجموعه از عناصر با موقعیت‌های متفاوت ایجاد کنیم؛ بدون اینکه داده‌ها را در Containerهای جداگانه کپی کنیم.

## **مقایسه std::views::stride با روش‌های دیگر**

برای انتخاب ابزار مناسب، بهتر است `stride` را با چند قابلیت مرتبط مقایسه کنیم.

### **مقایسه با حلقه‌های معمولی**

در روش سنتی معمولاً از یک حلقه با افزایش چندواحدی استفاده می‌کنیم:

```
for (std::size_t i = 0; i < numbers.size(); i += 3) {
    process(numbers[i]);
}
```

در روش مبتنی بر Ranges می‌توانیم بنویسیم:

```
for (int value : numbers | std::views::stride(3)) {
    process(value);
}
```

هر دو روش می‌توانند رفتار یکسانی داشته باشند.

تفاوت اصلی در قابلیت ترکیب‌پذیری و Abstraction است.

| ویژگی                       | حلقه معمولی          | `views::stride` |
| --------------------------- | -------------------- | --------------- |
| پیمایش با فاصله مشخص        | بله                  | بله             |
| نیاز به Index               | معمولاً              | خیر             |
| ترکیب با Ranges             | محدودتر              | بسیار مناسب     |
| Lazy Evaluation             | وابسته به پیاده‌سازی | بله             |
| نیاز به ساخت Container جدید | خیر                  | خیر             |
| پشتیبانی از Input Range     | وابسته به روش حلقه   | بله             |

حلقه‌های معمولی همچنان برای الگوریتم‌های پیچیده، مدیریت وضعیت و پردازش‌هایی که کنترل مستقیم روی Index لازم دارند، انتخاب مناسبی هستند.

### **مقایسه با std::views::chunk**

این دو قابلیت ممکن است در نگاه اول شبیه به هم به نظر برسند، اما هدف متفاوتی دارند.

قابلیت `std::views::stride` یک عنصر را با فاصله مشخص انتخاب می‌کند.

در مقابل، `std::views::chunk` عناصر را به گروه‌هایی با اندازه مشخص تقسیم می‌کند.

فرض کنید داده‌های زیر را داریم:

```
1 2 3 4 5 6 7 8 9
```

با استفاده از `stride(3)`:

```
1 4 7
```

اما با استفاده از `chunk(3)`:

```
[1 2 3]
[4 5 6]
[7 8 9]
```

مثال:

```
auto strided = numbers | std::views::stride(3);

auto chunked = numbers | std::views::chunk(3);
```

| ویژگی       | `stride`              | `chunk`         |
| ----------- | --------------------- | --------------- |
| هدف         | انتخاب عناصر با فاصله | گروه‌بندی عناصر |
| خروجی       | عناصر منفرد           | گروه‌های عناصر  |
| استاندارد   | ++C23                 | ++C23           |
| مقدار ورودی | فاصله پیمایش          | اندازه هر گروه  |

اگر هدف انتخاب عناصر پراکنده باشد، `stride` انتخاب مناسبی است.

اگر بخواهیم داده‌ها را به بخش‌های کوچک‌تر تقسیم کنیم، `chunk` ابزار مناسب‌تری خواهد بود.

### **مقایسه با std::views::take**

قابلیت `take` تعداد مشخصی از عناصر ابتدایی Range را انتخاب می‌کند.

برای مثال:

```
auto result = numbers | std::views::take(3);
```

اگر داده‌های اولیه چنین باشند:

```
10 20 30 40 50 60
```

خروجی:

```
10 20 30
```

اما `stride(3)` خروجی زیر را تولید می‌کند:

```
10 40
```

بنابراین این دو قابلیت کاربرد متفاوتی دارند.

البته می‌توانیم آن‌ها را با یکدیگر ترکیب کنیم:

```
auto result = numbers
    | std::views::stride(2)
    | std::views::take(3);
```

در این حالت ابتدا عناصر با فاصله دو انتخاب می‌شوند و سپس فقط سه عنصر ابتدایی View حاصل باقی می‌مانند.

## **نکات مهم و اشتباهات رایج**

در استفاده از `std::views::stride` چند نکته وجود دارد که توجه به آن‌ها می‌تواند از مشکلات طراحی و پیاده‌سازی جلوگیری کند.

### **اشتباه در درک مفهوم Stride**

یکی از اشتباهات رایج این است که تصور کنیم مقدار Stride تعداد عناصری است که انتخاب می‌شوند.

برای مثال:

```
auto result = numbers | std::views::stride(3);
```

این عبارت به معنای انتخاب سه عنصر نیست؛ بلکه به معنای حرکت با فاصله سه موقعیتی است.

### **تصور انتخاب خودکار آخرین عنصر**

`stride` آخرین عنصر Range را به‌صورت ویژه انتخاب نمی‌کند.

برای مثال:

```
1 2 3 4 5 6 7 8 9 10
```

با `stride(4)` خروجی زیر تولید می‌شود:

```
1 5 9
```

عنصر ۱۰ انتخاب نمی‌شود، زیرا در موقعیت موردنظر قرار ندارد.

### **استفاده از Stride صفر**

مقدار صفر معتبر نیست و نقض پیش‌شرط استاندارد محسوب می‌شود.

بنابراین اگر مقدار Stride از ورودی کاربر دریافت می‌شود، بهتر است قبل از ساخت View اعتبار آن را بررسی کنیم:

```
#include <iostream>
#include <ranges>
#include <stdexcept>
#include <vector>

int main() {
    std::vector<int> numbers{1, 2, 3, 4, 5};

    int step = 0;

    if (step <= 0) {
        throw std::invalid_argument("Stride must be positive");
    }

    auto result = numbers | std::views::stride(step);
}
```

### **اشتباه در ترتیب Range Adaptorها**

ترتیب ترکیب `filter` و `stride` می‌تواند نتیجه را تغییر دهد.

همیشه باید مشخص کنیم که فاصله موردنظر مربوط به عناصر اصلی است یا عناصر فیلترشده.

### **نادیده گرفتن Lifetime داده‌ها**

Viewها معمولاً مالک داده‌های اصلی نیستند.

برای مثال:

```
auto result = std::vector<int>{1, 2, 3, 4, 5}
    | std::views::stride(2);
```

در این مثال، Range اصلی یک Temporary است.

این نوع استفاده از Ranges به‌خودی‌خود نامعتبر نیست؛ زیرا Viewهای مالک مانند `owning_view` می‌توانند مالکیت Range را نگهداری کنند.

اما باید به Lifetime خود View توجه داشته باشیم.

در مقابل، اگر یک View به Container محلی دیگری ارجاع دهد، نباید بعد از پایان عمر آن Container از View استفاده کنیم.

### **تغییر ساختار Container اصلی**

اگر View به یک Container مانند `std::vector` ارجاع داشته باشد، عملیاتی مانند Reallocation می‌توانند Iteratorها و Referenceهای قبلی را نامعتبر کنند.

بنابراین نباید هنگام نگهداری Iteratorهای `stride_view`، بدون توجه به قوانین Invalid شدن Iteratorهای Container اصلی، ساختار آن را تغییر دهیم.

### **تصور Contiguous بودن خروجی**

حتی اگر Range اصلی یک `std::vector` باشد، عناصر خروجی `stride_view` لزوماً در حافظه پشت سر هم قرار ندارند.

بنابراین نباید از Iterator این View مانند یک آرایه Contiguous استفاده کنیم.

## **نکات مربوط به کارایی و Performance**

از نظر Performance، `std::views::stride` یک Abstraction سبک برای پیمایش انتخابی عناصر است.

### **آیا stride حافظه اضافی مصرف می‌کند؟**

در حالت معمول، نیازی به تخصیص حافظه برای ذخیره عناصر خروجی ندارد.

View اطلاعات لازم برای پیمایش را نگهداری می‌کند و عناصر را هنگام Dereference کردن Iterator از Range اصلی دریافت می‌کند.

بنابراین برخلاف روش‌هایی که خروجی را در یک `std::vector` جدید ذخیره می‌کنند، نیازی به کپی کردن تمام عناصر انتخاب‌شده نیست.

### **پیچیدگی زمانی پیمایش**

اگر تعداد عناصر Range اصلی برابر \\(N\\) و مقدار Stride برابر \\(S\\) باشد، تعداد عناصر خروجی تقریباً برابر است با:

\\[ K = \left\lceil \frac{N}{S} \right\rceil \\]

در نتیجه، تعداد عناصر پردازش‌شده توسط یک حلقه روی View برابر \\(K\\) خواهد بود.

اما پیچیدگی واقعی حرکت Iterator به نوع Range اصلی بستگی دارد.

برای مثال:

- در یک `random_access_range`، حرکت Iterator می‌تواند مستقیماً با عملیات Random Access انجام شود.
- در یک `forward_range`، حرکت باید با Incrementهای متوالی Iterator اصلی انجام شود.
- در یک `input_range` نیز امکان حرکت فقط به شکل یک‌طرفه و مطابق محدودیت‌های همان Iterator وجود دارد.

بنابراین نباید فرض کنیم تمام انواع Range با یک هزینه یکسان پیمایش می‌شوند.

### **آیا stride باعث افزایش سرعت پردازش می‌شود؟**

الزاماً خیر.

`stride` تعداد عناصر مورد پردازش را کاهش می‌دهد، اما این موضوع لزوماً به معنای افزایش سرعت کل برنامه نیست.

برای مثال، اگر پردازش هر عنصر بسیار سبک باشد، ممکن است هزینه‌های مربوط به دسترسی پراکنده به حافظه و Cache Missها تأثیر قابل‌توجهی داشته باشند.

همچنین اگر هدف پردازش تمام عناصر باشد، استفاده از Stride بزرگ‌تر باعث حذف بخشی از داده‌ها می‌شود و طبیعتاً نتیجه محاسبات متفاوت خواهد بود.

بنابراین `stride` بیشتر یک ابزار برای کنترل نحوه انتخاب و پیمایش عناصر است، نه یک ابزار عمومی برای بهینه‌سازی سرعت.

## **پشتیبانی کامپایلرها و استاندارد**

قابلیت `std::views::stride` از ویژگی‌های استاندارد ++C23 است.

این قابلیت در Header زیر قرار دارد:

```
#include <ranges>
```

برای استفاده از آن باید کامپایلر و کتابخانه استاندارد مورد استفاده، پیاده‌سازی این قابلیت را ارائه کنند.

صرف فعال کردن گزینه ++C23 در کامپایلر، لزوماً به معنای پشتیبانی کامل کتابخانه استاندارد از تمام قابلیت‌های این استاندارد نیست.

برای بررسی وجود پشتیبانی از `stride` می‌توان از Feature-Test Macro زیر استفاده کرد:

```
#include <version>

#ifdef __cpp_lib_ranges_stride
    // std::views::stride is available
#endif
```

مقدار Feature-Test Macro مربوط به این قابلیت در استانداردسازی اولیه برابر `202207L` است.

```
#include <iostream>
#include <ranges>
#include <version>

int main() {
#ifdef __cpp_lib_ranges_stride
    std::cout << "std::views::stride is supported\n";
#else
    std::cout << "std::views::stride is not supported\n";
#endif
}
```

برای بررسی وضعیت پشتیبانی در نسخه‌های مختلف کامپایلرها و کتابخانه‌های استاندارد، بهتر است مستندات همان پیاده‌سازی بررسی شود.

## **جمع‌بندی**

`std::views::stride` یک Range Adaptor کاربردی در ++C23 است که امکان پیمایش عناصر یک Range با فاصله مشخص را فراهم می‌کند.

مهم‌ترین ویژگی‌های آن عبارت‌اند از:

- امکان انتخاب عناصر با فاصله مشخص، بدون نیاز به ساخت Container جدید.
- پشتیبانی از Lazy Evaluation.
- امکان ترکیب با سایر Range Adaptorها مانند `filter`، `transform`، `drop` و `reverse`.
- پشتیبانی از Rangeهایی که حداقل مفهوم `input_range` را دارند.
- حفظ قابلیت‌های Iterator متناسب با توانایی‌های Range اصلی.
- پشتیبانی از `size()` در صورت Sized بودن Range اصلی.
- عدم نیاز به Contiguous بودن داده‌های اصلی.
- عدم پشتیبانی از Stride صفر یا منفی.

در مجموع، اگر هدف انتخاب و پردازش عناصر پراکنده از یک مجموعه باشد، `std::views::stride` یکی از ابزارهای مناسب و استاندارد در معماری Ranges است.

## **منابع و مراجع**

- [cppreference – std::views::stride](https://en.cppreference.com/w/cpp/ranges/stride_view?utm_source=chatgpt.com)
- [C++ Standard Draft – Stride View](https://eel.is/c++draft/range.stride?utm_source=chatgpt.com)
- [P1899R3 – stride_view Proposal](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2022/p1899r3.html?utm_source=chatgpt.com)
- [C++ Standard Draft – Range Adaptors](https://eel.is/c++draft/range.adaptors?utm_source=chatgpt.com)

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>