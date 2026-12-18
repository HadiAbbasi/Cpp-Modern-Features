<div align="center">

[🇺🇸 English](../../en/cpp23/std_ranges_istream_view.md) | [🇮🇷 فارسی](./std_ranges_istream_view.md)

</div>

---

# **آموزش جامع std::ranges::istream_view در ++C23**

## **مقدمه**

یکی از قابلیت‌های مهم کتابخانه استاندارد ++C23، معرفی `std::ranges::istream_view` است که امکان تبدیل یک `std::istream` به یک `Range` را فراهم می‌کند.

در برنامه‌نویسی روزمره، بارها پیش می‌آید که بخواهیم داده‌ها را مستقیماً از یک جریان ورودی مانند `std::cin`، فایل یا `std::istringstream` بخوانیم و بدون ذخیره‌سازی تمام داده‌ها در یک Container، آن‌ها را پردازش کنیم.

برای مثال، فرض کنید فایلی شامل میلیون‌ها عدد است و قصد داریم فقط اعداد مثبت آن را پیدا کنیم، آن‌ها را فیلتر کنیم و در نهایت مجموعشان را محاسبه کنیم.

در روش سنتی معمولاً ابتدا داده‌ها را داخل یک Container مانند `std::vector` ذخیره می‌کنیم و سپس عملیات موردنظر را انجام می‌دهیم. این روش در بسیاری از شرایط مناسب است، اما همیشه به حافظه اضافی و ذخیره‌سازی تمام داده‌ها نیاز نداریم.

قابلیت `std::ranges::istream_view` دقیقاً برای چنین سناریوهایی مفید است: داده‌ها هنگام پیمایش Range و در صورت نیاز از جریان ورودی خوانده می‌شوند.

این قابلیت با اکوسیستم Ranges در ++C20 یکپارچه است و اجازه می‌دهد از امکاناتی مانند `std::views::filter`، `std::views::transform` و سایر Range Adaptors برای پردازش داده‌های ورودی استفاده کنیم.

نکته مهم این است که `std::ranges::istream_view` یک قابلیت معرفی‌شده در استاندارد ++C20 است، نه ++C23. این قابلیت در ++C23 نیز قابل استفاده است و در این آموزش، آن را در کنار امکانات جدیدتر و الگوهای مدرن برنامه‌نویسی بررسی می‌کنیم.

## **معرفی مفهوم std::ranges::istream_view**

نوع `std::ranges::istream_view` یک `View` است که داده‌ها را از یک جریان ورودی استخراج می‌کند.

این View به‌جای اینکه تمام داده‌های ورودی را از ابتدا بخواند و در حافظه ذخیره کند، امکان خواندن تدریجی آن‌ها را هنگام پیمایش فراهم می‌کند.

ساختار کلی استفاده از آن به شکل زیر است:

```
#include <iostream>
#include <ranges>

int main() {
    auto numbers = std::ranges::istream_view<int>(std::cin);

    for (int number : numbers) {
        std::cout << number << '\n';
    }
}
```

در این مثال:

- نوع `int` مشخص می‌کند که هر عنصر ورودی باید به چه نوعی استخراج شود.
- شیء `std::cin` منبع داده‌ها است.
- شیء `numbers` یک View روی جریان ورودی است.
- حلقه `for` عناصر را به‌ترتیب از جریان استخراج می‌کند.

برای مثال، اگر ورودی زیر را وارد کنیم:

```
10 20 30 40 50
```

خروجی برنامه به شکل زیر خواهد بود:

```
10
20
30
40
50
```

نکته مهم این است که عناصر به‌صورت تدریجی استخراج می‌شوند و برای این مثال نیازی به ساخت یک `std::vector<int>` شامل تمام اعداد نیست.

## **بررسی نحوه عملکرد**

برای درک صحیح این قابلیت، باید تفاوت بین خواندن داده‌ها و ذخیره‌سازی آن‌ها را در نظر بگیریم.

### **مفهوم Lazy Evaluation**

یکی از ویژگی‌های اصلی `std::ranges::istream_view` استفاده از الگوی Lazy Evaluation است.

در این الگو، عملیات تا زمانی که واقعاً به نتیجه آن نیاز نباشد اجرا نمی‌شود.

برای مثال:

```
auto numbers = std::ranges::istream_view<int>(std::cin);
```

با اجرای این دستور، تمام اعداد ورودی خوانده نمی‌شوند.

در واقع، View ساخته می‌شود و خواندن عناصر هنگام پیمایش آغاز خواهد شد.

به عبارت دیگر، اگر View را بسازیم اما هیچ‌گاه آن را پیمایش نکنیم، هیچ دنباله‌ای از اعداد از جریان استخراج نخواهد شد.

البته باید توجه داشت که اولین عنصر ممکن است هنگام درخواست `begin()` استخراج شود؛ بنابراین Lazy بودن به معنای آن نیست که تمام عملیات حتی تا قبل از dereference به تعویق می‌افتند.

### **مفهوم Incremental Reading**

مفهوم Incremental Reading به این معناست که داده‌ها به‌تدریج و متناسب با نیاز مصرف‌کننده خوانده می‌شوند.

برای مثال:

```
#include <iostream>
#include <ranges>

int main() {
    auto numbers = std::ranges::istream_view<int>(std::cin);

    auto it = numbers.begin();

    if (it != std::default_sentinel) {
        std::cout << *it << '\n';
    }
}
```

در این مثال، فقط اولین عدد استخراج و نمایش داده می‌شود.

تا زمانی که Iterator افزایش پیدا نکند، عنصر بعدی درخواست نمی‌شود.

این رفتار برای پردازش جریان‌های ورودی بزرگ بسیار مفید است.

### **بررسی رابطه View و Iterator**

نوع `std::ranges::istream_view` یک `Input Range` است و Iterator آن از مفهوم `Input Iterator` پیروی می‌کند.

این موضوع چند پیامد مهم دارد:

- پیمایش آن به‌صورت یک‌طرفه انجام می‌شود.
- امکان حرکت آزادانه به عقب وجود ندارد.
- نمی‌توان انتظار داشت که چند بار از ابتدا پیمایش آن نتیجه یکسانی بدهد.
- Iteratorهای آن برای استفاده هم‌زمان و مستقل مانند Iteratorهای یک Container طراحی نشده‌اند.

در واقع، این View با یک منبع ورودی مصرف‌شونده سروکار دارد و هر بار استخراج عنصر جدید، وضعیت جریان را تغییر می‌دهد.

## **بررسی ساختار و انواع مرتبط**

### **تفاوت basic_istream_view و istream_view**

در کتابخانه استاندارد، نوع اصلی این قابلیت `std::ranges::basic_istream_view` است.

این نوع سه پارامتر Template دارد:

```
template<
    class Val,
    class CharT,
    class Traits
>
class basic_istream_view;
```

پارامترهای آن عبارت‌اند از:

| پارامتر  | توضیح                                            |
| -------- | ------------------------------------------------ |
| `Val`    | نوع داده‌ای که باید از جریان استخراج شود.        |
| `CharT`  | نوع کاراکترهای جریان، مانند `char` یا `wchar_t`. |
| `Traits` | نوع Character Traits جریان.                      |

برای استفاده معمولی با جریان‌های مبتنی بر `char`، یک Alias به نام `std::ranges::istream_view` در اختیار داریم:

```
template<class Val>
using istream_view =
    basic_istream_view<Val, char, std::char_traits<char>>;
```

بنابراین، برای خواندن اعداد صحیح از `std::cin` معمولاً نیازی به استفاده مستقیم از `basic_istream_view` نداریم.

### **معرفی نسخه‌های مختلف جریان ورودی**

برای کار با جریان‌های ورودی مختلف می‌توان از انواع متناظر استفاده کرد.

```
#include <iostream>
#include <ranges>
#include <sstream>

int main() {
    std::istringstream input("10 20 30 40");

    auto numbers = std::ranges::istream_view<int>(input);

    for (int value : numbers) {
        std::cout << value << '\n';
    }
}
```

در این مثال، به‌جای `std::cin` از `std::istringstream` استفاده شده است.

این روش برای آزمایش، پردازش رشته‌های متنی و نوشتن Unit Test بسیار کاربردی است.

برای جریان‌های مبتنی بر کاراکترهای Wide نیز می‌توان از `std::ranges::wistream_view` استفاده کرد:

```
#include <iostream>
#include <ranges>
#include <sstream>

int main() {
    std::wistringstream input(L"10 20 30 40");

    auto numbers = std::ranges::wistream_view<int>(input);

    for (int value : numbers) {
        std::wcout << value << L'\n';
    }
}
```

### **بررسی الزامات نوع داده**

نوع `Val` باید شرایط موردنیاز `basic_istream_view` را برآورده کند.

مهم‌ترین الزامات آن عبارت‌اند از:

- نوع موردنظر باید `movable` باشد.
- نوع موردنظر باید `default_initializable` باشد.
- استخراج مقدار باید از طریق عملگر ورودی `operator>>` امکان‌پذیر باشد.

برای مثال، انواعی مانند `int`، `double` و `std::string` برای این View مناسب هستند.

```
#include <iostream>
#include <ranges>
#include <string>
#include <sstream>

int main() {
    std::istringstream input("C++ Python Rust");

    auto words = std::ranges::istream_view<std::string>(input);

    for (const auto& word : words) {
        std::cout << word << '\n';
    }
}
```

در این مثال، هر بار یک کلمه از جریان استخراج می‌شود.

توجه کنید که `std::string` به‌صورت پیش‌فرض کلمات جداشده با Whitespace را استخراج می‌کند؛ بنابراین این روش برای خواندن یک خط کامل مناسب نیست.

## **بررسی تفاوت با روش سنتی استخراج داده‌ها**

در روش سنتی، معمولاً از حلقه `while` همراه با عملگر `>>` استفاده می‌کنیم:

```
#include <iostream>

int main() {
    int value;

    while (std::cin >> value) {
        std::cout << value << '\n';
    }
}
```

این روش همچنان کاملاً معتبر و کاربردی است.

اما با استفاده از `std::ranges::istream_view` می‌توان استخراج داده‌ها را به اکوسیستم Ranges متصل کرد.

```
#include <iostream>
#include <ranges>

int main() {
    auto numbers = std::ranges::istream_view<int>(std::cin);

    auto positiveNumbers =
        numbers | std::views::filter([](int value) {
            return value > 0;
        });

    for (int value : positiveNumbers) {
        std::cout << value << '\n';
    }
}
```

در این مثال، فقط اعداد مثبت نمایش داده می‌شوند.

مزیت اصلی این روش، امکان ترکیب مستقیم استخراج داده‌ها با عملیات پردازشی مختلف است.

| ویژگی                  | حلقه while سنتی      | istream_view   |
| ---------------------- | -------------------- | -------------- |
| استخراج تدریجی         | بله                  | بله            |
| استفاده از Ranges      | به‌صورت مستقیم خیر   | بله            |
| ترکیب با Filter        | نیازمند کدنویسی دستی | مستقیم         |
| ترکیب با Transform     | نیازمند کدنویسی دستی | مستقیم         |
| کنترل دقیق وضعیت جریان | ساده و مستقیم        | از طریق Stream |
| امکان پیمایش مجدد      | وابسته به جریان      | عموماً خیر     |

نکته مهم این است که `istream_view` الزاماً سریع‌تر از حلقه سنتی نیست. هدف اصلی آن فراهم کردن یک رابط یکپارچه برای پردازش Rangeها است.

## **استفاده از Pipe و Range Adaptors**

یکی از مهم‌ترین مزایای `std::ranges::istream_view` قابلیت ترکیب آن با سایر امکانات Ranges است.

در ادامه چند کاربرد عملی را بررسی می‌کنیم.

### **فیلتر کردن داده‌ها با filter**

فرض کنید ورودی شامل تعدادی عدد است و فقط اعداد زوج موردنیاز هستند.

```
#include <iostream>
#include <ranges>

int main() {
    auto numbers = std::ranges::istream_view<int>(std::cin);

    auto evenNumbers =
        numbers | std::views::filter([](int value) {
            return value % 2 == 0;
        });

    for (int value : evenNumbers) {
        std::cout << value << ' ';
    }
}
```

در این مثال، داده‌ها ابتدا از جریان استخراج می‌شوند و سپس شرط `filter` روی هر عنصر اعمال می‌شود.

نکته مهم این است که Filter باعث ذخیره‌سازی تمام عناصر نمی‌شود.

### **تبدیل داده‌ها با transform**

فرض کنید می‌خواهیم تمام اعداد ورودی را به توان دو برسانیم.

```
#include <iostream>
#include <ranges>

int main() {
    auto numbers = std::ranges::istream_view<int>(std::cin);

    auto squaredNumbers =
        numbers | std::views::transform([](int value) {
            return value * value;
        });

    for (int value : squaredNumbers) {
        std::cout << value << ' ';
    }
}
```

در این مثال، هر عدد هنگام درخواست مصرف‌کننده تبدیل می‌شود.

بنابراین، نتایج تبدیل‌شده نیز در یک Container ذخیره نمی‌شوند.

### **ترکیب چند عملیات پردازشی**

قدرت اصلی Ranges زمانی مشخص می‌شود که چند عملیات را با یکدیگر ترکیب کنیم.

فرض کنید می‌خواهیم:

- اعداد مثبت را انتخاب کنیم.
- هر عدد را دو برابر کنیم.
- فقط نتایج کوچک‌تر از 100 را نمایش دهیم.

```
#include <iostream>
#include <ranges>

int main() {
    auto numbers = std::ranges::istream_view<int>(std::cin);

    auto result =
        numbers
        | std::views::filter([](int value) {
            return value > 0;
        })
        | std::views::transform([](int value) {
            return value * 2;
        })
        | std::views::filter([](int value) {
            return value < 100;
        });

    for (int value : result) {
        std::cout << value << ' ';
    }
}
```

این ساختار به ما اجازه می‌دهد مراحل پردازش را به شکل یک Pipeline خوانا تعریف کنیم.

با این حال، ترتیب عملیات اهمیت دارد؛ زیرا هر مرحله روی خروجی مرحله قبل کار می‌کند.

## **کاربرد الگوریتم‌های Ranges**

علاوه بر Range Adaptors، می‌توان از الگوریتم‌های `std::ranges` نیز برای پردازش داده‌های استخراج‌شده استفاده کرد.

برای مثال، الگوریتم `std::ranges::for_each` می‌تواند عناصر ورودی را پردازش کند:

```
#include <algorithm>
#include <iostream>
#include <ranges>

int main() {
    auto numbers = std::ranges::istream_view<int>(std::cin);

    std::ranges::for_each(numbers, [](int value) {
        std::cout << value * 2 << '\n';
    });
}
```

این روش زمانی مناسب است که صرفاً به اجرای یک عملیات روی هر عنصر نیاز داشته باشیم.

### **محدودیت الگوریتم‌های نیازمند Forward Range**

باید توجه داشت که `istream_view` یک `Input Range` است، نه `Forward Range`.

بنابراین، نمی‌توان هر الگوریتمی از `std::ranges` را مستقیماً روی آن اجرا کرد.

برای مثال، الگوریتم‌هایی مانند `std::ranges::sort` به یک Range با قابلیت دسترسی تصادفی و امکان مرتب‌سازی عناصر نیاز دارند.

در نتیجه، کد زیر معتبر نیست:

```
#include <algorithm>
#include <iostream>
#include <ranges>

int main() {
    auto numbers = std::ranges::istream_view<int>(std::cin);

    std::ranges::sort(numbers);
}
```

علت این است که داده‌های ورودی از نوع `Input Range` هستند و قابلیت‌های لازم برای مرتب‌سازی مستقیم را ندارند.

اگر به مرتب‌سازی نیاز داریم، ابتدا باید داده‌ها را در یک Container ذخیره کنیم:

```
#include <algorithm>
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    auto numbers = std::ranges::istream_view<int>(std::cin);

    std::vector<int> values(
        numbers.begin(),
        numbers.end()
    );

    std::ranges::sort(values);

    for (int value : values) {
        std::cout << value << ' ';
    }
}
```

در این حالت، با استفاده از `std::vector` داده‌ها ذخیره می‌شوند و سپس امکان مرتب‌سازی آن‌ها وجود دارد.

## **بررسی امکانات تکمیلی و کاربردی**

### **محدود کردن تعداد عناصر با take**

گاهی اوقات نمی‌خواهیم تمام داده‌های جریان ورودی را مصرف کنیم.

برای مثال، ممکن است فقط پنج عدد اول موردنیاز باشند.

در چنین شرایطی می‌توان از `std::views::take` استفاده کرد:

```
#include <iostream>
#include <ranges>

int main() {
    auto numbers = std::ranges::istream_view<int>(std::cin);

    auto firstFive = numbers | std::views::take(5);

    for (int value : firstFive) {
        std::cout << value << ' ';
    }
}
```

در این مثال، حداکثر پنج عنصر از جریان ورودی مصرف می‌شود.

نکته مهم این است که محدود کردن Range به پنج عنصر به معنای خواندن پنج عنصر از پیش نیست؛ بلکه عناصر هنگام پیمایش استخراج می‌شوند.

### **حذف عناصر با drop**

برای نادیده گرفتن تعدادی از عناصر ابتدایی می‌توان از `std::views::drop` استفاده کرد:

```
#include <iostream>
#include <ranges>

int main() {
    auto numbers = std::ranges::istream_view<int>(std::cin);

    auto remaining =
        numbers | std::views::drop(3);

    for (int value : remaining) {
        std::cout << value << ' ';
    }
}
```

در این مثال، سه عدد ابتدایی مصرف می‌شوند و سپس عناصر باقی‌مانده پردازش خواهند شد.

توجه کنید که `drop` در اینجا به معنای حذف فیزیکی داده‌ها نیست؛ بلکه عناصر ابتدایی هنگام رسیدن به بخش باقی‌مانده Range از جریان استخراج و نادیده گرفته می‌شوند.

### **استفاده از take_while**

اگر بخواهیم پردازش داده‌ها را پس از برقرار نبودن یک شرط متوقف کنیم، می‌توانیم از `std::views::take_while` استفاده کنیم.

```
#include <iostream>
#include <ranges>

int main() {
    auto numbers = std::ranges::istream_view<int>(std::cin);

    auto result =
        numbers | std::views::take_while([](int value) {
            return value >= 0;
        });

    for (int value : result) {
        std::cout << value << ' ';
    }
}
```

فرض کنید ورودی به شکل زیر باشد:

```
10 20 30 -5 40 50
```

خروجی:

```
10 20 30
```

نکته ظریف این است که برای تشخیص پایان Range، عنصر `-5` نیز از جریان استخراج می‌شود؛ اما به خروجی حلقه راه پیدا نمی‌کند.

بنابراین، عناصر بعد از `-5` همچنان در جریان باقی می‌مانند و مصرف نمی‌شوند.

این رفتار با `filter` تفاوت دارد:

- `filter` عناصر نامنطبق را نادیده می‌گیرد و برای یافتن عناصر بعدی به خواندن ادامه می‌دهد.
- `take_while` با اولین عنصر نامنطبق، پیمایش را متوقف می‌کند.

## **معرفی std::views::istream**

در کنار `std::ranges::istream_view`، یک رابط دیگر به نام `std::views::istream` نیز وجود دارد.

این رابط یک Range Adaptor Object است که برای ساخت `istream_view` استفاده می‌شود.

به عبارت دیگر، می‌توانیم به‌جای نوشتن مستقیم Constructor نوع `istream_view`، از رابط استاندارد Views استفاده کنیم.

```
#include <iostream>
#include <ranges>

int main() {
    auto numbers = std::views::istream<int>(std::cin);

    for (int value : numbers) {
        std::cout << value << '\n';
    }
}
```

این دو روش از نظر هدف یکسان هستند:

```
auto first = std::ranges::istream_view<int>(std::cin);

auto second = std::views::istream<int>(std::cin);
```

استفاده از `std::views::istream` در Pipelineهای مبتنی بر Ranges می‌تواند خوانایی بیشتری داشته باشد.

نکته مهم این است که `std::views::istream` یک View مستقل با رفتار متفاوت نیست؛ بلکه رابط ساخت View مربوط به جریان ورودی است.

## **پردازش فایل‌های بزرگ بدون بارگذاری کامل در حافظه**

یکی از کاربردهای مهم این قابلیت، پردازش فایل‌هایی است که حجم زیادی از داده‌های عددی دارند.

فرض کنید فایلی شامل میلیون‌ها عدد صحیح است و می‌خواهیم مجموع اعداد مثبت آن را محاسبه کنیم.

روش مبتنی بر `istream_view` می‌تواند بدون ذخیره تمام اعداد در یک Container این کار را انجام دهد.

```
#include <fstream>
#include <iostream>
#include <ranges>

int main() {
    std::ifstream file("numbers.txt");

    if (!file) {
        std::cerr << "Unable to open file\n";
        return 1;
    }

    auto numbers = std::views::istream<int>(file);

    long long sum = 0;

    auto positiveNumbers =
        numbers | std::views::filter([](int value) {
            return value > 0;
        });

    for (int value : positiveNumbers) {
        sum += value;
    }

    std::cout << "Sum: " << sum << '\n';
}
```

در این مثال:

- فایل به‌صورت یک جریان ورودی باز می‌شود.
- اعداد به‌تدریج استخراج می‌شوند.
- فقط اعداد مثبت وارد محاسبه مجموع می‌شوند.
- هیچ Container بزرگی برای ذخیره تمام اعداد ساخته نمی‌شود.

البته باید توجه داشت که این روش حافظه موردنیاز برای Buffer داخلی جریان ورودی، خود View و عملیات پردازشی را حذف نمی‌کند؛ بلکه از ذخیره‌سازی جداگانه تمام عناصر جلوگیری می‌کند.

همچنین اگر محاسبه مجموع از محدوده `long long` خارج شود، Overflow رخ خواهد داد. بنابراین انتخاب نوع داده متناسب با محدوده مقادیر ورودی اهمیت دارد.

## **استفاده از انواع سفارشی**

یکی دیگر از قابلیت‌های جالب `istream_view`، امکان خواندن انواع User-Defined است.

برای این کار کافی است نوع موردنظر از استخراج ورودی با عملگر `operator>>` پشتیبانی کند و الزامات Template را برآورده سازد.

برای مثال، فرض کنید می‌خواهیم اطلاعات مربوط به یک نقطه دوبعدی را از جریان ورودی استخراج کنیم.

```
#include <iostream>
#include <ranges>
#include <sstream>

struct Point {
    int x{};
    int y{};
};

std::istream& operator>>(std::istream& input, Point& point) {
    return input >> point.x >> point.y;
}

int main() {
    std::istringstream input(
        "10 20 30 40 50 60"
    );

    auto points = std::views::istream<Point>(input);

    for (const Point& point : points) {
        std::cout << '('
                  << point.x << ", "
                  << point.y << ")\n";
    }
}
```

خروجی:

```
(10, 20)
(30, 40)
(50, 60)
```

در این مثال، هر بار یک شیء `Point` از جریان استخراج می‌شود.

عملگر `operator>>` مسئول نحوه تبدیل داده‌های متنی به ساختار موردنظر است.

این الگو برای پردازش داده‌هایی مانند مختصات، رکوردهای ساده و انواع سفارشی بسیار کاربردی است.

البته اگر قالب داده‌ها پیچیده باشد، بهتر است منطق Parsing را به‌صورت یک تابع مستقل و قابل‌آزمایش طراحی کنیم.

## **بررسی رفتار Iterator و مصرف جریان**

برای استفاده حرفه‌ای از `istream_view` باید رفتار خاص Iterator آن را به‌خوبی بشناسیم.

### **استخراج اولین عنصر با begin**

برخلاف بسیاری از Viewهای دیگر، فراخوانی `begin()` در `istream_view` صرفاً یک Iterator بدون عملیات جانبی تولید نمی‌کند.

در واقع، این عملیات تلاش می‌کند اولین عنصر را از جریان استخراج کند.

برای مثال:

```
#include <iostream>
#include <ranges>
#include <sstream>

int main() {
    std::istringstream input("10 20 30");

    auto numbers = std::views::istream<int>(input);

    auto it = numbers.begin();

    std::cout << *it << '\n';
}
```

خروجی:

```
10
```

در این مرحله، مقدار 10 از جریان استخراج شده است.

### **استخراج عناصر بعدی با عملگر افزایش**

عملگر `++` باعث می‌شود عنصر بعدی از جریان استخراج شود.

```
#include <iostream>
#include <ranges>
#include <sstream>

int main() {
    std::istringstream input("10 20 30");

    auto numbers = std::views::istream<int>(input);

    auto it = numbers.begin();

    std::cout << *it << '\n';

    ++it;

    std::cout << *it << '\n';
}
```

خروجی:

```
10
20
```

نکته مهم این است که عملیات افزایش Iterator باعث تغییر وضعیت جریان ورودی می‌شود.

بنابراین، برخلاف Iteratorهای یک Container معمولی، نمی‌توان انتظار داشت که Iterator قبلی همچنان نماینده مقدار قبلی باشد.

### **تفاوت Pre-increment و Post-increment**

در `istream_view`، Iterator از عملیات Increment برای استخراج عنصر بعدی استفاده می‌کند.

با این حال، باید توجه داشت که این Iterator یک `Input Iterator` است و استفاده از Post-increment آن نباید مانند Iteratorهای `Forward` یا `Random Access` تفسیر شود.

برای مثال:

```
++it;
```

روش مناسب برای پیشروی در چنین Iterationهایی است.

استفاده از:

```
it++;
```

نیز از نظر رابط Iterator امکان‌پذیر است، اما نباید روی نگهداری نسخه قبلی Iterator یا دسترسی مستقل به مقدار قبلی حساب کنیم.

### **تفاوت Iterator و Sentinel**

پایان `istream_view` با یک `std::default_sentinel_t` مشخص می‌شود.

به همین دلیل، Iterator آن لزوماً از نوعی نیست که بتوان آن را با یک Iterator معمولی دیگر مقایسه کرد.

در کد زیر:

```
#include <iostream>
#include <ranges>
#include <sstream>

int main() {
    std::istringstream input("10 20");

    auto numbers = std::views::istream<int>(input);

    auto it = numbers.begin();

    while (it != std::default_sentinel) {
        std::cout << *it << '\n';
        ++it;
    }
}
```

از `std::default_sentinel` برای تشخیص پایان جریان استفاده شده است.

این یکی از ویژگی‌های طراحی Ranges در ++C20 است که اجازه می‌دهد نوع Iterator و نوع پایان Range متفاوت باشند.

در حلقه Range-based for، این جزئیات به‌صورت خودکار مدیریت می‌شوند.

## **بررسی محدودیت‌های مهم**

با وجود کاربردهای فراوان، `istream_view` محدودیت‌هایی دارد که در طراحی نرم‌افزار باید در نظر گرفته شوند.

### **محدودیت پیمایش چندباره**

یکی از مهم‌ترین محدودیت‌های `istream_view`، عدم پشتیبانی از پیمایش چندباره مستقل است.

این View از مفهوم `Input Range` پیروی می‌کند و جریان ورودی نیز یک منبع مصرف‌شونده است.

برای مثال، کد زیر نباید به‌عنوان روشی برای خواندن مجدد داده‌ها در نظر گرفته شود:

```
#include <iostream>
#include <ranges>
#include <sstream>

int main() {
    std::istringstream input("10 20 30");

    auto numbers = std::views::istream<int>(input);

    for (int value : numbers) {
        std::cout << value << ' ';
    }

    for (int value : numbers) {
        std::cout << value << ' ';
    }
}
```

پس از پایان حلقه اول، جریان به انتها رسیده است.

بنابراین، حلقه دوم داده‌ای برای استخراج نخواهد داشت.

اگر به پیمایش چندباره نیاز داریم، باید داده‌ها را در یک Container ذخیره کنیم یا در صورت امکان جریان را به وضعیت اولیه بازگردانیم و View جدیدی بسازیم.

### **محدودیت استفاده از چند Iterator مستقل**

در یک Range از نوع `Forward Range`، امکان نگهداری چند Iterator مستقل و پیمایش جداگانه آن‌ها وجود دارد.

اما `istream_view` چنین تضمینی ارائه نمی‌کند.

برای مثال، نباید فرض کنیم که دو Iterator ساخته‌شده از یک `istream_view` می‌توانند بدون تأثیرگذاری بر یکدیگر به‌صورت مستقل حرکت کنند.

چون هر دو به یک منبع ورودی متصل هستند، استخراج داده از طریق یکی از آن‌ها وضعیت مشترک جریان را تغییر می‌دهد.

در نتیجه، استفاده از چند Iterator مستقل برای یک `istream_view` الگوی مناسبی نیست.

### **محدودیت دسترسی تصادفی**

این View از قابلیت‌های زیر پشتیبانی نمی‌کند:

- حرکت به عنصر قبلی
- پرش مستقیم به عنصر دلخواه
- محاسبه فاصله Iteratorها با استفاده از قابلیت‌های Random Access
- مرتب‌سازی مستقیم داده‌ها

برای مثال، عملیاتی مانند زیر برای Iterator این View قابل استفاده نیستند:

```
it += 5;
```

زیرا Iterator آن فقط قابلیت‌های موردنیاز یک Input Iterator را فراهم می‌کند.

### **محدودیت const بودن**

متد `begin()` در `istream_view` یک عملیات غیر `const` است.

دلیل این موضوع آن است که شروع پیمایش می‌تواند باعث استخراج داده از جریان و تغییر وضعیت آن شود.

بنابراین، نباید انتظار داشته باشیم که بتوانیم یک `const istream_view` را مانند یک Range معمولی پیمایش کنیم.

### **محدودیت مالکیت منبع ورودی**

یکی از نکات مهم در استفاده از این View، مدیریت Lifetime جریان ورودی است.

`istream_view` مالک جریان ورودی نیست؛ بلکه با یک جریان موجود کار می‌کند.

بنابراین، جریان باید تا پایان استفاده از View معتبر باقی بماند.

کد زیر نمونه‌ای از یک اشتباه رایج است:

```
#include <ranges>
#include <sstream>

auto createView() {
    std::istringstream input("10 20 30");

    return std::views::istream<int>(input);
}
```

در این مثال، شیء `input` پس از پایان تابع از بین می‌رود.

در نتیجه، View بازگشتی به جریانی اشاره خواهد کرد که Lifetime آن تمام شده است.

استفاده از چنین Viewای باعث رفتار تعریف‌نشده می‌شود.

برای جلوگیری از این مشکل، باید مالکیت جریان را به شکلی مدیریت کنیم که عمر آن از View کوتاه‌تر نباشد.

### **محدودیت خطاهای استخراج**

اگر استخراج یک مقدار با شکست مواجه شود، جریان وارد وضعیت خطا می‌شود و پیمایش به پایان می‌رسد.

برای مثال:

```
10 20 30 ABC 40 50
```

اگر از `std::ranges::istream_view<int>` استفاده کنیم، پس از استخراج سه عدد اول، تلاش برای استخراج `ABC` ناموفق خواهد بود.

در نتیجه، Range به پایان می‌رسد و اعداد بعد از `ABC` پردازش نمی‌شوند.

نکته مهم این است که `istream_view` برای مدیریت و گزارش خطاهای Parsing یک سیستم مستقل ارائه نمی‌کند.

اگر لازم است بین پایان طبیعی فایل و داده نامعتبر تفاوت قائل شویم، باید وضعیت جریان را پس از پایان پیمایش بررسی کنیم.

برای مثال:

```
#include <iostream>
#include <ranges>
#include <sstream>

int main() {
    std::istringstream input("10 20 30 ABC 40");

    auto numbers = std::views::istream<int>(input);

    for (int value : numbers) {
        std::cout << value << ' ';
    }

    if (input.bad()) {
        std::cerr << "\nAn I/O error occurred\n";
    }
    else if (input.fail() && !input.eof()) {
        std::cerr << "\nInvalid input encountered\n";
    }
}
```

در این مثال:

- اگر `badbit` فعال باشد، یک خطای جدی ورودی و خروجی رخ داده است.
- اگر `failbit` فعال باشد و `eofbit` فعال نباشد، احتمالاً استخراج به دلیل داده نامعتبر شکست خورده است.
- اگر به انتهای فایل رسیده باشیم، وضعیت `eofbit` فعال خواهد بود.

البته وضعیت‌های جریان ممکن است هم‌زمان چند Flag را فعال کنند؛ بنابراین برای مدیریت دقیق‌تر خطا باید ترکیب آن‌ها را در نظر گرفت.

## **نکات پیشرفته و ملاحظات طراحی**

### **تفاوت istream_view با getline**

یکی از اشتباهات رایج این است که تصور کنیم `istream_view<std::string>` برای خواندن خطوط کامل فایل طراحی شده است.

در واقع، استخراج `std::string` با `operator>>` فقط تا رسیدن به Whitespace ادامه پیدا می‌کند.

برای مثال:

```
#include <iostream>
#include <ranges>
#include <sstream>
#include <string>

int main() {
    std::istringstream input(
        "Hello World\n"
        "Modern C++\n"
    );

    auto words = std::views::istream<std::string>(input);

    for (const auto& word : words) {
        std::cout << word << '\n';
    }
}
```

خروجی:

```
Hello
World
Modern
C++
```

اما اگر بخواهیم خطوط کامل را استخراج کنیم، استفاده از `std::getline` مناسب‌تر است.

```
#include <iostream>
#include <ranges>
#include <sstream>
#include <string>
#include <vector>

int main() {
    std::istringstream input(
        "Hello World\n"
        "Modern C++\n"
    );

    std::vector<std::string> lines;

    std::string line;

    while (std::getline(input, line)) {
        lines.push_back(line);
    }

    for (const auto& value : lines) {
        std::cout << value << '\n';
    }
}
```

در این مثال، خطوط کامل خوانده می‌شوند و در یک Container ذخیره خواهند شد.

نکته مهم این است که `std::getline` یک تابع استخراج‌کننده خط است و برخلاف `istream_view`، یک Range مستقیم برای پیمایش خطوط ایجاد نمی‌کند.

اگر به پردازش Lazy خطوط نیاز داشته باشیم، می‌توانیم یک View سفارشی طراحی کنیم که در هر مرحله یک خط را با `std::getline` استخراج کند.

### **بررسی رفتار Whitespace و Locale**

استخراج داده‌ها توسط `istream_view` مستقیماً به رفتار `operator>>` نوع موردنظر وابسته است.

برای انواع عددی و رشته‌ای، قواعد مربوط به Whitespace، قالب داده و Locale جریان اهمیت دارند.

برای مثال:

```
#include <iostream>
#include <ranges>
#include <sstream>

int main() {
    std::istringstream input("10    20\n\n30\t40");

    auto numbers = std::views::istream<int>(input);

    for (int value : numbers) {
        std::cout << value << ' ';
    }
}
```

در این مثال، فاصله‌های متعدد، خطوط خالی و Tab به‌عنوان جداکننده نادیده گرفته می‌شوند.

زیرا استخراج عدد با عملگر `operator>>` به‌صورت پیش‌فرض از قواعد مربوط به `skipws` استفاده می‌کند.

البته اگر رفتار استخراج را با تغییر `std::locale` یا Flagهای جریان تغییر دهیم، نتیجه Parsing نیز ممکن است متفاوت شود.

### **بررسی Post-increment و مفهوم Single-pass**

در طراحی Iteratorهای ورودی، یک تفاوت مهم با Iteratorهای چندبارپیمایشی وجود دارد.

در یک `Forward Iterator`، کپی Iterator می‌تواند یک موقعیت مستقل از پیمایش را نگهداری کند.

اما در یک `Input Iterator` چنین تضمینی وجود ندارد.

به همین دلیل، الگوریتم‌هایی که با `Input Iterator` کار می‌کنند باید داده را به‌صورت Single-pass مصرف کنند.

برای `istream_view`، این مسئله اهمیت بیشتری دارد؛ زیرا استخراج عنصر بعدی مستقیماً وضعیت جریان را تغییر می‌دهد.

بنابراین، نباید از Iterator آن به‌عنوان یک Handle مستقل برای نگهداری موقعیت‌های مختلف جریان استفاده کنیم.

### **بررسی رفتار استثناها**

به‌صورت پیش‌فرض، شکست استخراج معمولاً از طریق وضعیت‌های `failbit` و `eofbit` گزارش می‌شود.

اما اگر برای جریان، Exception Mask تعریف شده باشد، عملیات استخراج ممکن است به‌جای صرفاً تنظیم Flagها، Exception پرتاب کند.

برای مثال:

```
#include <iostream>
#include <ranges>
#include <sstream>

int main() {
    std::istringstream input("10 20 ABC 30");

    input.exceptions(std::ios::failbit | std::ios::badbit);

    try {
        auto numbers = std::views::istream<int>(input);

        for (int value : numbers) {
            std::cout << value << '\n';
        }
    }
    catch (const std::ios_base::failure& error) {
        std::cerr << "Input error: " << error.what() << '\n';
    }
}
```

در این مثال، برخورد با داده نامعتبر می‌تواند باعث پرتاب `std::ios_base::failure` شود.

این رفتار در طراحی سیستم‌هایی که از Exception برای مدیریت خطا استفاده می‌کنند اهمیت دارد.

## **بررسی عملکرد و مصرف حافظه**

یکی از دلایل اصلی استفاده از `istream_view`، جلوگیری از ذخیره‌سازی غیرضروری داده‌ها است.

برای درک بهتر، دو روش را مقایسه کنیم.

### **روش مبتنی بر Container**

```
#include <fstream>
#include <numeric>
#include <vector>

int main() {
    std::ifstream file("numbers.txt");

    std::vector<int> numbers;

    int value;

    while (file >> value) {
        numbers.push_back(value);
    }

    long long sum = std::accumulate(
        numbers.begin(),
        numbers.end(),
        0LL
    );
}
```

در این روش، ابتدا تمام اعداد در حافظه ذخیره می‌شوند و سپس عملیات محاسباتی انجام می‌شود.

پیچیدگی حافظه اضافی متناسب با تعداد عناصر است:

\\[ O(n) \\]

### **روش مبتنی بر istream_view**

```
#include <fstream>
#include <ranges>

int main() {
    std::ifstream file("numbers.txt");

    auto numbers = std::views::istream<long long>(file);

    long long sum = 0;

    for (long long value : numbers) {
        sum += value;
    }
}
```

در این روش، هر عدد پس از استخراج پردازش می‌شود و نیازی به نگهداری تمام اعداد نیست.

بنابراین، حافظه اضافی موردنیاز برای ذخیره عناصر از مرتبه زیر است:

\\[ O(1) \\]

این مقدار به معنای مصرف حافظه کل ثابت برای کل برنامه نیست؛ Buffer داخلی جریان، زیرساخت‌های I/O و سایر اجزای برنامه همچنان حافظه مصرف می‌کنند.

همچنین باید توجه داشت که `istream_view` به‌خودی‌خود تضمین نمی‌کند که اجرای برنامه سریع‌تر باشد.

سرعت نهایی به عواملی مانند موارد زیر وابسته است:

- هزینه عملیات I/O
- پیچیدگی Parsing
- نوع داده‌ها
- هزینه عملیات پردازشی
- تعداد مراحل Pipeline
- پیاده‌سازی کتابخانه استاندارد و Compiler

در نتیجه، انتخاب بین `istream_view` و Container باید بر اساس نیاز واقعی برنامه انجام شود.

## **مقایسه با سایر امکانات Ranges**

برای انتخاب صحیح ابزار، بهتر است تفاوت `istream_view` را با چند قابلیت نزدیک به آن بدانیم.

| قابلیت                      | کاربرد اصلی                  | نوع پردازش          |
| --------------------------- | ---------------------------- | ------------------- |
| `std::ranges::istream_view` | استخراج عناصر از جریان ورودی | Lazy و Single-pass  |
| `std::views::filter`        | انتخاب عناصر مطابق شرط       | Lazy                |
| `std::views::transform`     | تبدیل عناصر                  | Lazy                |
| `std::views::iota`          | تولید یک دنباله از مقادیر    | Lazy                |
| `std::ranges::to`           | تبدیل Range به Container     | Eager               |
| `std::vector`               | ذخیره مجموعه‌ای از عناصر     | ذخیره‌سازی در حافظه |

نکته مهم این است که `istream_view` و `filter` جایگزین یکدیگر نیستند.

`istream_view` منبع داده را فراهم می‌کند، درحالی‌که `filter` و `transform` عملیات پردازشی روی داده‌ها انجام می‌دهند.

## **تفاوت استانداردهای ++C20 و ++C23**

قابلیت `std::ranges::istream_view` در استاندارد ++C20 معرفی شده است.

بنابراین، برای استفاده از آن الزاماً به Compiler با پشتیبانی از ++C23 نیاز نداریم.

در ++C23 نیز می‌توانیم از همین قابلیت استفاده کنیم.

نمونه زیر با استاندارد ++C20 و ++C23 قابل استفاده است:

```
#include <iostream>
#include <ranges>

int main() {
    auto values = std::views::istream<int>(std::cin);

    auto result =
        values | std::views::filter([](int value) {
            return value > 10;
        });

    for (int value : result) {
        std::cout << value << '\n';
    }
}
```

برای کامپایل می‌توان از دستور زیر استفاده کرد:

```
g++ -std=c++20 main.cpp -o app
```

یا:

```
g++ -std=c++23 main.cpp -o app
```

البته پشتیبانی واقعی به نسخه Compiler و کتابخانه استاندارد مورد استفاده نیز وابسته است.

## **اشتباهات رایج در استفاده از istream_view**

در پروژه‌های واقعی، چند اشتباه رایج ممکن است باعث رفتار غیرمنتظره شوند.

**اشتباه اول: انتظار پیمایش چندباره**

نباید انتظار داشته باشیم که پس از مصرف جریان، پیمایش مجدد همان View داده‌ها را از ابتدا استخراج کند.

**اشتباه دوم: نگهداری View بدون حفظ عمر جریان**

باید مطمئن شویم که جریان ورودی تا پایان استفاده از View معتبر باقی می‌ماند.

**اشتباه سوم: استفاده از چند Iterator مستقل**

نباید Iteratorهای یک `istream_view` را مانند Iteratorهای یک `std::vector` مستقل در نظر بگیریم.

**اشتباه چهارم: انتظار دسترسی تصادفی**

این View از `Random Access` پشتیبانی نمی‌کند و امکان پرش مستقیم به عناصر دلخواه را ندارد.

**اشتباه پنجم: نادیده گرفتن خطاهای Parsing**

پایان Range همیشه به معنای پایان طبیعی فایل نیست. ممکن است استخراج به دلیل داده نامعتبر نیز متوقف شده باشد.

**اشتباه ششم: تصور ذخیره‌سازی Lazy نتایج**

عملیات `filter` و `transform` نتایج را به‌صورت خودکار در حافظه ذخیره نمی‌کنند. اگر به نتایج برای استفاده مجدد نیاز داریم، باید آن‌ها را در یک Container ذخیره کنیم.

**اشتباه هفتم: استفاده از نوع نامناسب برای داده‌ها**

باید نوع Template با قالب واقعی داده‌های ورودی مطابقت داشته باشد. برای مثال، استخراج `int` از داده‌هایی که شامل اعداد اعشاری هستند لزوماً نتیجه مورد انتظار را تولید نمی‌کند.

## **چه زمانی از istream_view استفاده کنیم؟**

استفاده از `std::ranges::istream_view` در شرایط زیر انتخاب مناسبی است:

- زمانی که می‌خواهیم فایل‌های بزرگ را به‌صورت تدریجی پردازش کنیم.
- زمانی که نیازی به ذخیره تمام داده‌ها در حافظه نداریم.
- زمانی که می‌خواهیم عملیات Parsing را با Range Adaptors ترکیب کنیم.
- زمانی که Pipelineهای پردازشی خوانا و قابل ترکیب طراحی می‌کنیم.
- زمانی که داده‌ها فقط یک بار مصرف می‌شوند.
- زمانی که قصد داریم داده‌ها را مستقیماً از `std::cin` یا `std::istringstream` پردازش کنیم.

در مقابل، استفاده از Container مناسب‌تر است اگر:

- به پیمایش چندباره نیاز داریم.
- باید داده‌ها را مرتب‌سازی کنیم.
- به دسترسی تصادفی نیاز داریم.
- لازم است چند بخش مستقل برنامه به داده‌ها دسترسی داشته باشند.
- باید داده‌ها را برای مدت طولانی نگهداری کنیم.
- پردازش نیازمند الگوریتم‌هایی است که `Forward Range` یا Iteratorهای قوی‌تری می‌خواهند.

## **جمع‌بندی**

قابلیت `std::ranges::istream_view` یکی از ابزارهای کاربردی اکوسیستم Ranges در ++C20 است که در ++C23 نیز قابل استفاده است.

این قابلیت به ما اجازه می‌دهد جریان‌های ورودی را به یک Range تبدیل کنیم و داده‌ها را بدون نیاز به ذخیره‌سازی کامل در حافظه، به‌صورت تدریجی پردازش کنیم.

مهم‌ترین مزیت آن، یکپارچگی با Range Adaptors و الگوریتم‌های سازگار با `Input Range` است.

با استفاده از قابلیت‌هایی مانند `filter`، `transform`، `take` و `take_while` می‌توان Pipelineهای پردازشی خوانا و کم‌حافظه طراحی کرد.

با این حال، باید محدودیت‌های آن را نیز در نظر گرفت؛ به‌خصوص Single-pass بودن، نبود دسترسی تصادفی، عدم مالکیت جریان ورودی و حساسیت به Lifetime منبع داده.

در نهایت، `std::ranges::istream_view` زمانی بیشترین ارزش را دارد که داده‌ها از یک منبع ورودی به‌صورت جریانی دریافت شوند و بتوان آن‌ها را در همان مسیر دریافت، پردازش و مصرف کرد؛ بدون اینکه نیازی به ساخت یک کپی کامل از داده‌ها در حافظه داشته باشیم.

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>