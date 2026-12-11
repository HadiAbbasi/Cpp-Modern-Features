<div align="center">

[🇺🇸 English](../../en/cpp23/std_string_view_contains.md) | [🇮🇷 فارسی](./std_string_view_contains.md)

</div>

---

# **معرفی تابع&#x20;**`std::string_view::contains`**&#x20;در ++C23**

## **مقدمه**

یکی از قابلیت‌های کاربردی اضافه‌شده به Standard Library در استاندارد ++C23، تابع `contains()` در کلاس `std::string_view` است.

این تابع برای بررسی وجود یک Character یا Substring در یک `std::string_view` استفاده می‌شود و نتیجه را به‌صورت یک مقدار `bool` برمی‌گرداند.

پیش از ++C23، برای بررسی وجود یک Character یا Substring معمولاً از تابع `find()` استفاده می‌کردیم و نتیجه آن را با `std::string_view::npos` مقایسه می‌کردیم.

برای مثال:

```
#include <iostream>
#include <string_view>

int main() {
    std::string_view text = "Hello, World!";

    const bool found = text.find("World") != std::string_view::npos;

    std::cout << std::boolalpha << found << '\n';
}
```

در ++C23 می‌توانیم همین عملیات را با استفاده از `contains()` ساده‌تر و خواناتر انجام دهیم:

```
#include <iostream>
#include <string_view>

int main() {
    std::string_view text = "Hello, World!";

    const bool found = text.contains("World");

    std::cout << std::boolalpha << found << '\n';
}
```

خروجی:

```
true
```

هدف اصلی این قابلیت، ارائه یک رابط ساده‌تر و بیان مستقیم‌تر مفهوم جست‌وجوی وجود یک مقدار است؛ بدون اینکه برنامه‌نویس مجبور باشد جزئیات مربوط به مقدار بازگشتی `find()` را بررسی کند.

## **معرفی تابع contains**

تابع `contains()` از استاندارد ++C23 به کلاس `std::string_view` اضافه شده است.

تعریف کلی این تابع به شکل زیر است:

```
constexpr bool contains(charT ch) const noexcept;

constexpr bool contains(const charT* s) const;

constexpr bool contains(const basic_string_view& sv) const noexcept;
```

در اینجا `charT` نوع Character مورد استفاده در `string_view` است.

این تابع سه Overload دارد:

| Overload                                | کاربرد                                        |
| --------------------------------------- | --------------------------------------------- |
| `contains(charT ch)`                    | بررسی وجود یک Character                       |
| `contains(const charT* s)`              | بررسی وجود یک رشته با Null-Terminated Pointer |
| `contains(const basic_string_view& sv)` | بررسی وجود یک Substring از نوع `string_view`  |

نکته مهم این است که `contains()` فقط وجود یا عدم وجود مقدار موردنظر را مشخص می‌کند و موقعیت آن را برنمی‌گرداند.

### **بررسی وجود یک Character**

برای بررسی وجود یک Character مشخص در رشته، می‌توانیم مستقیماً آن Character را به تابع ارسال کنیم.

```
#include <iostream>
#include <string_view>

int main() {
    std::string_view text = "Hello, World!";

    std::cout << std::boolalpha;

    std::cout << text.contains('H') << '\n';
    std::cout << text.contains('W') << '\n';
    std::cout << text.contains('X') << '\n';
}
```

خروجی:

```
true
true
false
```

در این مثال، وجود سه Character مختلف بررسی شده است.

### **بررسی وجود یک Substring**

برای بررسی وجود یک Substring نیز می‌توانیم یک رشته یا `string_view` به تابع ارسال کنیم.

```
#include <iostream>
#include <string_view>

int main() {
    std::string_view text = "Hello, World!";

    std::cout << std::boolalpha;

    std::cout << text.contains("Hello") << '\n';
    std::cout << text.contains("World") << '\n';
    std::cout << text.contains("world") << '\n';
}
```

خروجی:

```
true
true
false
```

توجه کنید که جست‌وجو به‌صورت Case-Sensitive انجام می‌شود؛ بنابراین `World` و `world` دو مقدار متفاوت هستند.

### **استفاده از std::string_view به‌عنوان آرگومان**

یکی از Overloadهای تابع `contains()` آرگومان `std::string_view` دریافت می‌کند.

این ویژگی به ما اجازه می‌دهد بدون نیاز به تبدیل صریح انواع رشته‌ای سازگار، از آن برای جست‌وجو استفاده کنیم.

```
#include <iostream>
#include <string_view>

int main() {
    std::string_view text = "Modern C++ Programming";
    std::string_view keyword = "C++";

    std::cout << std::boolalpha
              << text.contains(keyword) << '\n';
}
```

خروجی:

```
true
```

## **بررسی رفتار تابع contains در شرایط خاص**

برای استفاده صحیح از این قابلیت، آشنایی با رفتار آن در برخی شرایط خاص اهمیت دارد.

### **بررسی رشته خالی**

اگر Substring مورد جست‌وجو خالی باشد، نتیجه همیشه `true` خواهد بود.

```
#include <iostream>
#include <string_view>

int main() {
    std::string_view text = "Hello";

    std::cout << std::boolalpha;

    std::cout << text.contains("") << '\n';
    std::cout << text.contains(std::string_view{}) << '\n';
}
```

خروجی:

```
true
true
```

این رفتار با قرارداد تابع `find()` سازگار است.

از نظر منطقی نیز رشته خالی در هر موقعیتی از یک رشته وجود دارد؛ حتی در رشته‌ای که خودش خالی است.

```
#include <iostream>
#include <string_view>

int main() {
    std::string_view empty;

    std::cout << std::boolalpha
              << empty.contains("") << '\n';
}
```

خروجی:

```
true
```

### **بررسی رشته‌ای که از رشته اصلی طولانی‌تر است**

اگر طول Substring مورد جست‌وجو از طول رشته اصلی بیشتر باشد، نتیجه `false` خواهد بود.

```
#include <iostream>
#include <string_view>

int main() {
    std::string_view text = "Hi";

    std::cout << std::boolalpha
              << text.contains("Hello") << '\n';
}
```

خروجی:

```
false
```

### **حساسیت به حروف بزرگ و کوچک**

تابع `contains()` به‌صورت پیش‌فرض Case-Sensitive است.

```
#include <iostream>
#include <string_view>

int main() {
    std::string_view text = "Hello World";

    std::cout << std::boolalpha;

    std::cout << text.contains("Hello") << '\n';
    std::cout << text.contains("hello") << '\n';
    std::cout << text.contains("WORLD") << '\n';
}
```

خروجی:

```
true
false
false
```

اگر به جست‌وجوی Case-Insensitive نیاز داشته باشیم، باید قبل از جست‌وجو از یک روش مناسب برای Normalization یا Case Folding استفاده کنیم. این موضوع به‌خصوص برای متن‌های Unicode اهمیت دارد.

## **مقایسه contains و find**

یکی از مهم‌ترین نکات در استفاده از `contains()`، شناخت تفاوت آن با `find()` است.

هر دو تابع برای جست‌وجو در رشته استفاده می‌شوند، اما هدف آن‌ها یکسان نیست.

### **تفاوت در مقدار بازگشتی**

تابع `find()` موقعیت اولین تطبیق را برمی‌گرداند.

اگر مقدار موردنظر پیدا نشود، مقدار `std::string_view::npos` برگردانده می‌شود.

در مقابل، تابع `contains()` فقط مشخص می‌کند که مقدار موردنظر وجود دارد یا خیر.

```
#include <iostream>
#include <string_view>

int main() {
    std::string_view text = "Hello, World!";

    const auto position = text.find("World");
    const bool found = text.contains("World");

    std::cout << position << '\n';
    std::cout << std::boolalpha << found << '\n';
}
```

خروجی:

```
7
true
```

### **چه زمانی از contains استفاده کنیم؟**

زمانی که فقط به پاسخ یک سؤال منطقی نیاز داریم، `contains()` انتخاب مناسب‌تری است.

برای مثال:

```
if (text.contains("error")) {
    // Handle the error
}
```

در این شرایط، استفاده از `find()` و مقایسه نتیجه با `npos` ضرورتی ندارد.

### **چه زمانی از find استفاده کنیم؟**

اگر به موقعیت اولین تطبیق نیاز داشته باشیم، باید از `find()` استفاده کنیم.

```
#include <iostream>
#include <string_view>

int main() {
    std::string_view text = "C++ is powerful. C++ is efficient.";

    const auto position = text.find("C++");

    if (position != std::string_view::npos) {
        std::cout << "Found at position: " << position << '\n';
    }
}
```

خروجی:

```
Found at position: 0
```

همچنین برای جست‌وجوی تمام موقعیت‌های تطبیق، استفاده از `find()` مناسب‌تر است.

بنابراین انتخاب بین این دو تابع به نیاز برنامه بستگی دارد، نه به اینکه یکی جایگزین کامل دیگری باشد.

## **بررسی عملکرد و پیچیدگی زمانی**

تابع `contains()` از نظر مفهومی یک عملیات جست‌وجو است و برای بررسی وجود مقدار موردنظر از سازوکار جست‌وجوی `find()` استفاده می‌کند.

پیچیدگی زمانی جست‌وجوی یک Substring در بدترین حالت به‌صورت زیر است:

\\[ O(N \times M) \\]

که در آن:

- \\(N\\): طول رشته اصلی
- \\(M\\): طول Substring مورد جست‌وجو

برای جست‌وجوی یک Character نیز پیچیدگی زمانی در بدترین حالت برابر با زیر است:

\\[ O(N) \\]

البته توجه داشته باشید که استاندارد ++C الزام نمی‌کند تمام پیاده‌سازی‌های Standard Library دقیقاً از یک الگوریتم جست‌وجو استفاده کنند. بنابراین جزئیات عملکرد داخلی می‌تواند به Implementation وابسته باشد.

### **آیا contains از find سریع‌تر است؟**

خیر، نباید انتظار داشته باشیم که `contains()` ذاتاً سریع‌تر از `find()` باشد.

در واقع، هر دو برای انجام جست‌وجوی مشابه طراحی شده‌اند و `contains()` یک رابط سطح بالاتر برای زمانی است که فقط نتیجه منطقی جست‌وجو اهمیت دارد.

برای مثال، این دو عبارت از نظر هدف جست‌وجو معادل هستند:

```
const bool a = text.contains("C++");

const bool b = text.find("C++") != std::string_view::npos;
```

انتخاب `contains()` بیشتر به دلیل خوانایی و بیان مستقیم‌تر Intent برنامه است.

## **کاربردهای عملی contains**

### **بررسی وجود یک کلمه در متن**

یکی از کاربردهای ساده این تابع، بررسی وجود یک کلمه یا عبارت در یک متن است.

```
#include <iostream>
#include <string_view>

bool containsKeyword(std::string_view text,
                     std::string_view keyword) {
    return text.contains(keyword);
}

int main() {
    constexpr std::string_view message =
        "The server encountered an error.";

    if (containsKeyword(message, "error")) {
        std::cout << "An error was detected.\n";
    }
}
```

### **بررسی وجود یک Extension در نام فایل**

در برخی شرایط ممکن است بخواهیم وجود یک Extension مشخص را در نام فایل بررسی کنیم.

```
#include <iostream>
#include <string_view>

bool isImageFile(std::string_view filename) {
    return filename.ends_with(".png") ||
           filename.ends_with(".jpg") ||
           filename.ends_with(".jpeg");
}

int main() {
    std::string_view filename = "photo.png";

    std::cout << std::boolalpha
              << isImageFile(filename) << '\n';
}
```

در این مثال از `ends_with()` استفاده شده است؛ زیرا هدف بررسی انتهای رشته است، نه وجود یک Substring در هر موقعیت.

این مثال نشان می‌دهد که برای هر نوع جست‌وجو باید تابع متناسب با Intent را انتخاب کنیم.

### **بررسی وجود یک Character مجاز**

فرض کنید می‌خواهیم بررسی کنیم که یک Character در مجموعه‌ای از Characterهای مجاز وجود دارد یا خیر.

```
#include <iostream>
#include <string_view>

bool isAllowedCharacter(char ch) {
    constexpr std::string_view allowed = "abcdefghijklmnopqrstuvwxyz";

    return allowed.contains(ch);
}

int main() {
    std::cout << std::boolalpha;

    std::cout << isAllowedCharacter('a') << '\n';
    std::cout << isAllowedCharacter('Z') << '\n';
    std::cout << isAllowedCharacter('m') << '\n';
}
```

خروجی:

```
true
false
true
```

این روش برای مجموعه‌های کوچک و ثابت Characterها ساده و خواناست.

البته اگر مجموعه Characterها بزرگ باشد یا عملیات Membership بسیار پرتکرار باشد، باید ساختار داده مناسب‌تری را نیز بررسی کنیم.

## **تفاوت contains در string_view و سایر انواع رشته‌ای**

تابع `contains()` فقط مختص `std::string_view` نیست.

در استاندارد ++C23، این تابع به کلاس `std::basic_string` نیز اضافه شده است.

بنابراین می‌توانیم از آن در `std::string` نیز استفاده کنیم.

```
#include <iostream>
#include <string>

int main() {
    std::string text = "Hello, World!";

    std::cout << std::boolalpha
              << text.contains("World") << '\n';
}
```

خروجی:

```
true
```

همچنین `contains()` در کلاس `std::set` و `std::unordered_set` نیز وجود دارد، اما این توابع از نظر کاربرد و پیاده‌سازی با `std::string_view::contains` متفاوت هستند.

برای مثال، در یک Container مانند `std::set`، تابع `contains()` وجود یک Element را بررسی می‌کند؛ در حالی که در `std::string_view`، وجود یک Character یا Substring را بررسی می‌کند.

بنابراین یکسان بودن نام تابع به معنای یکسان بودن مکانیزم جست‌وجو نیست.

## **نکات مهم درباره طول عمر داده‌ها**

یکی از مهم‌ترین ویژگی‌های `std::string_view` این است که مالک حافظه‌ای که به آن اشاره می‌کند نیست.

در واقع، این کلاس صرفاً یک View روی حافظه موجود است.

تابع `contains()` نیز این ویژگی را تغییر نمی‌دهد و برای جست‌وجو، نیازی به ایجاد یک کپی از رشته اصلی ندارد.

برای مثال:

```
#include <iostream>
#include <string>
#include <string_view>

int main() {
    std::string original = "Modern C++";

    std::string_view view = original;

    std::cout << std::boolalpha
              << view.contains("C++") << '\n';
}
```

خروجی:

```
true
```

در این مثال، `view` فقط به داده‌های موجود در `original` اشاره می‌کند.

بنابراین تا زمانی که داده‌های اصلی معتبر و قابل دسترسی باشند، استفاده از `view` معتبر است.

### **خطر استفاده از داده‌های نامعتبر**

باید مراقب باشیم که `string_view` به حافظه‌ای اشاره نکند که طول عمر آن به پایان رسیده است.

برای مثال، کد زیر اشتباه است:

```
#include <string>
#include <string_view>

std::string_view getText() {
    std::string text = "Hello World";

    return text;
}

int main() {
    auto view = getText();

    const bool found = view.contains("World");
}
```

در این مثال، پس از خروج از تابع `getText()`، متغیر محلی `text` از بین می‌رود.

در نتیجه، `view` به حافظه‌ای اشاره می‌کند که دیگر معتبر نیست.

استفاده از چنین Viewای باعث Undefined Behavior می‌شود.

نکته مهم این است که اضافه شدن `contains()` هیچ تغییری در قوانین Lifetime مربوط به `std::string_view` ایجاد نمی‌کند.

## **نکات مهم درباره Null-Terminated Strings**

یکی از Overloadهای تابع `contains()` یک `const charT*` دریافت می‌کند.

این Overload انتظار دارد Pointer به یک رشته معتبر Null-Terminated اشاره کند.

برای مثال:

```
#include <iostream>
#include <string_view>

int main() {
    std::string_view text = "Hello World";

    const char* keyword = "World";

    std::cout << std::boolalpha
              << text.contains(keyword) << '\n';
}
```

خروجی:

```
true
```

اما باید توجه داشته باشیم که این Overload طول رشته را از روی Null Terminator تشخیص می‌دهد.

بنابراین اگر Pointer به داده‌ای اشاره کند که Null-Terminated نیست، استفاده از این Overload می‌تواند باعث Undefined Behavior شود.

در شرایطی که طول داده از قبل مشخص است و داده Null-Terminated نیست، بهتر است از یک `std::string_view` با طول مشخص استفاده کنیم.

```
#include <iostream>
#include <string_view>

int main() {
    const char buffer[] = {'H', 'e', 'l', 'l', 'o'};

    std::string_view text(buffer, sizeof(buffer));

    std::string_view keyword(buffer + 1, 3);

    std::cout << std::boolalpha
              << text.contains(keyword) << '\n';
}
```

خروجی:

```
true
```

در این مثال، هیچ Null Terminatorای در آرایه وجود ندارد؛ اما چون طول هر View به‌صورت صریح مشخص شده است، جست‌وجو معتبر خواهد بود.

## **نکات مهم درباره Unicode**

تابع `std::string_view::contains()` از دید استاندارد، یک عملیات جست‌وجوی Character یا Substring بر اساس Code Unitها انجام می‌دهد.

این تابع Unicode-Aware نیست.

برای مثال، اگر از `std::string_view` استفاده کنیم، نوع Character معمولاً `char` است و جست‌وجو روی Byteهای ذخیره‌شده در رشته انجام می‌شود.

در UTF-8، یک Unicode Character ممکن است از چند Byte تشکیل شده باشد.

بنابراین باید بین این مفاهیم تفاوت قائل شویم:

- Byte: یک واحد ۸ بیتی.
- Code Unit: واحدی که Encoding برای ذخیره داده استفاده می‌کند.
- Unicode Code Point: یک مقدار در فضای Unicode.
- Grapheme Cluster: یک واحد متنی که کاربر معمولاً آن را به‌عنوان یک Character می‌بیند.

در نتیجه، جست‌وجوی یک Substring در UTF-8 با `std::string_view::contains()` ممکن است از نظر Byteها موفق باشد، اما این تابع تضمین نمی‌کند که تطبیق در مرز یک Unicode Character قرار داشته باشد.

همچنین این تابع عملیات Normalization یا Case Folding انجام نمی‌دهد.

اگر برنامه با متن‌های چندزبانه، جست‌وجوی بدون حساسیت به حروف یا عملیات متنی مبتنی بر Unicode سروکار دارد، باید از کتابخانه‌ها و الگوریتم‌های مناسب Unicode استفاده کنیم.

## **محدودیت‌ها و اشتباهات رایج**

### **تصور اشتباه درباره تغییر رشته**

تابع `contains()` یک تابع فقط‌خواندنی است و هیچ تغییری در رشته اصلی ایجاد نمی‌کند.

```
std::string_view text = "Hello World";

const bool found = text.contains("World");
```

در این مثال، رشته اصلی دست‌نخورده باقی می‌ماند.

### **اشتباه گرفتن contains با starts_with و ends_with**

اگر هدف بررسی ابتدای رشته باشد، `starts_with()` مناسب‌تر است.

اگر هدف بررسی انتهای رشته باشد، `ends_with()` انتخاب بهتری است.

```
#include <iostream>
#include <string_view>

int main() {
    std::string_view filename = "document.pdf";

    std::cout << std::boolalpha;

    std::cout << filename.contains(".") << '\n';
    std::cout << filename.starts_with("document") << '\n';
    std::cout << filename.ends_with(".pdf") << '\n';
}
```

خروجی:

```
true
true
true
```

هر سه تابع از استاندارد ++C20 در دسترس هستند.

### **تصور اشتباه درباره بررسی کل کلمه**

تابع `contains()` فقط وجود یک Substring را بررسی می‌کند و مفهوم Word Boundary را در نظر نمی‌گیرد.

برای مثال:

```
#include <iostream>
#include <string_view>

int main() {
    std::string_view text = "programming";

    std::cout << std::boolalpha
              << text.contains("gram") << '\n';
}
```

خروجی:

```
true
```

اگر هدف پیدا کردن یک کلمه مستقل باشد، باید منطق تشخیص مرز کلمات را جداگانه پیاده‌سازی کنیم.

### **اشتباه گرفتن وجود Substring با تعداد تکرار آن**

تابع `contains()` فقط مشخص می‌کند که حداقل یک تطبیق وجود دارد یا خیر.

این تابع تعداد دفعات تکرار Substring را مشخص نمی‌کند.

برای شمارش تعداد تطبیق‌ها باید از `find()` یا الگوریتم جست‌وجوی مناسب استفاده کنیم.

## **سازگاری با استانداردها و کامپایلرها**

تابع `std::string_view::contains()` از استاندارد ++C23 به Standard Library اضافه شده است.

بنابراین برای استفاده از آن باید کامپایلر و Standard Library مورد استفاده، این قابلیت را پشتیبانی کنند.

برای مثال، در GCC می‌توانیم استاندارد موردنظر را با گزینه زیر مشخص کنیم:

```
g++ -std=c++23 main.cpp -o main
```

در Clang نیز:

```
clang++ -std=c++23 main.cpp -o main
```

توجه کنید که مشخص کردن گزینه `-std=c++23` به‌تنهایی تضمین نمی‌کند که تمام قابلیت‌های ++C23 در نسخه نصب‌شده کامپایلر و کتابخانه استاندارد پیاده‌سازی شده باشند.

پشتیبانی واقعی به نسخه Compiler و Standard Library وابسته است.

برای بررسی دقیق وضعیت پشتیبانی می‌توان به مستندات Compiler و جدول‌های وضعیت پیاده‌سازی C++23 مراجعه کرد.

## **جمع‌بندی**

تابع `std::string_view::contains()` یکی از قابلیت‌های کوچک اما کاربردی اضافه‌شده به Standard Library در استاندارد ++C23 است.

هدف این تابع ساده‌تر کردن بررسی وجود یک Character یا Substring در یک `std::string_view` است.

مهم‌ترین نکات مربوط به این قابلیت عبارت‌اند از:

- تابع `contains()` از استاندارد ++C23 در دسترس است.
- این تابع سه Overload برای Character، Null-Terminated String و `string_view` دارد.
- مقدار بازگشتی آن از نوع `bool` است.
- برای رشته خالی همیشه `true` برمی‌گرداند.
- جست‌وجو به‌صورت Case-Sensitive انجام می‌شود.
- از نظر هدف جست‌وجو مشابه بررسی نتیجه `find()` در برابر `npos` است.
- برخلاف `find()`، موقعیت تطبیق را برنمی‌گرداند.
- این تابع حافظه‌ای برای رشته ایجاد نمی‌کند و رفتار Non-Owning بودن `string_view` را تغییر نمی‌دهد.
- برای جست‌وجوی مبتنی بر Unicode، Word Boundary و Case-Insensitive Search به راهکارهای تخصصی‌تری نیاز داریم.

در نهایت، زمانی که فقط می‌خواهیم بدانیم یک Character یا Substring در متن وجود دارد یا خیر، استفاده از `contains()` باعث می‌شود Intent کد واضح‌تر و خواناتر باشد.

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>