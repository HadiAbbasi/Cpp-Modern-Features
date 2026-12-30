<div align="center">

[🇺🇸 English](../../../en/cpp26/language/character-set-improvements.md) | [🇮🇷 فارسی](./character-set-improvements.md)

</div>

# Character Set Improvements in C++26

بله، درست است! هر دو مقاله **P2558R2** و **P1854R4** مربوط به تغییرات استاندارد **C++26** هستند، نه C++23. در پاسخ قبلی این موضوع را اشتباه نسبت دادم.

بیایید این مبحث را از دید استاندارد C++26 و با مثال‌های دقیق بررسی کنیم.


در C++26 این سه کاراکتر به Basic Source Character Set اضافه می‌شوند.

**نکته مهم:** این تغییر به معنی مجاز شدن `$` و `@` در نام متغیرها نیست.

مثلاً:

```cpp
int value = 10;     // OK

int $value = 10;    // Not standard C++
int @value = 10;    // Invalid
```

اما استفاده از این کاراکترها در String Literal مجاز است:

```cpp
const char* text = "Price: $100";
const char* email = "user@example.com";
const char* code = "Use `backticks`";
```

### **کاربرد مهم‌تر: Raw String Literal**

یکی از تأثیرات مهم این تغییر، امکان استفاده از این کاراکترها در Delimiter مربوط به Raw String Literal است.

```cpp
#include <iostream>

int main()
{
    auto text = R"@$`(Hello C++26)@$`";

    std::cout << text;
}
```

این کد در C++26 معتبر است.

در استانداردهای قبلی، این سه کاراکتر جزو مجموعه مجاز کاراکترهای Delimiter نبودند.

### **ارتباط با Universal Character Names**

یک نکته ظریف دیگر:

```cpp
int \u0024value = 10;
```

این کد معتبر نیست؛ زیرا `\u0024` نمایانگر `$` است و `$` جزو کاراکترهای پایه محسوب می‌شود، نه یک کاراکتر Unicode اضافی که بتوان از UCN برای وارد کردن آن در Identifier استفاده کرد.

##  P1854R4 – Making Non-encodable String Literals Ill-formed

این مقاله یکی از مهم‌ترین اصلاحات مربوط به Character Encoding در C++26 است.

مسئله چیست؟

فرض کنید کامپایلر از یک Execution Encoding استفاده می‌کند که نمی‌تواند کاراکتر مشخصی را نمایش دهد.

مثال:

```cpp
const char* text = "Hello Ω";
```

اگر `Ω` در Literal Encoding مربوط به این String Literal قابل نمایش نباشد، برنامه ill-formed است.

یعنی کامپایلر باید خطا بدهد.

### **قبل و بعد از C++26**

| وضعیت                                            | C++23                   | C++26      |
| ------------------------------------------------ | ----------------------- | ---------- |
| کاراکتر قابل کدگذاری                             | معتبر                   | معتبر      |
| کاراکتر غیرقابل کدگذاری در String Literal معمولی | Conditionally-supported | Ill-formed |
| کاراکتر غیرقابل کدگذاری در Wide String Literal   | Conditionally-supported | Ill-formed |

این تغییر باعث می‌شود رفتار کامپایلرها قابل پیش‌بینی‌تر باشد.

##  مثال عملی: تفاوت Encodingها

به این کد توجه کنید:

```cpp
#include <iostream>

int main()
{
    const char* a = "Hello";
    const char8_t* b = u8"Hello";
    const char16_t* c = u"Hello";
    const char32_t* d = U"Hello";

    std::cout << a << '\n';
}
```

چهار نوع Literal متفاوت داریم:

| نوع Literal | نوع داده           |
| ----------- | ------------------ |
| `"Hello"`   | `const char[]`     |
| `u8"Hello"` | `const char8_t[]`  |
| `u"Hello"`  | `const char16_t[]` |
| `U"Hello"`  | `const char32_t[]` |

نکته: پیشوندهای `u8`، `u` و `U` encoding مربوط به Literal را مشخص می‌کنند. بنابراین نباید فرض کنیم تمام String Literalها از یک encoding استفاده می‌کنند.

### **استفاده از Unicode**

```cpp
#include <iostream>

int main()
{
    const char8_t* text = u8"Hello Ω";

    return 0;
}
```

در این مثال، `Ω` در UTF-8 قابل نمایش است.

اما دقت کنید که `char8_t*` مستقیماً با `std::cout` که برای `char` طراحی شده قابل استفاده نیست.

##  تأثیر بر Character Literal و Multicharacter Literal

P1854R4 فقط به String Literal محدود نمی‌شود؛ Character Literalها و Multicharacter Literalها نیز تحت تأثیر قرار می‌گیرند.

مثلاً:

```cpp
char c = 'A';       // OK
char d = 'é';       // وابسته به Literal Encoding
```

در حالت دوم، اگر کاراکتر در Literal Encoding به یک Code Unit قابل نمایش تبدیل نشود، Literal نامعتبر خواهد بود.

مثال دیگر:

```cpp
wchar_t a = L'🤦';
wchar_t b = L'ab';
```

در C++26، محدودیت‌های مربوط به Wide Character و Multicharacter Literal نیز باید در نظر گرفته شوند. یک Multicharacter Literal نباید با یک کاراکتر ظاهری که از چند Code Point تشکیل شده اشتباه گرفته شود.

##  تفاوت سه مفهوم مهم

برای تسلط بر این مبحث باید این سه مفهوم را از هم جدا کنید:

**Source Encoding**

نحوه رمزگذاری کاراکترها در فایل سورس کد.

**Literal Encoding**

نحوه تبدیل کاراکترهای String و Character Literal به Code Unitهای مربوط به نوع Literal.

**Execution Encoding**

Encoding مورد استفاده برای نمایش و پردازش کاراکترهای معمولی در محیط اجرای برنامه.

این سه مفهوم الزاماً یکسان نیستند.

##  وضعیت پشتیبانی کامپایلرها

بر اساس جدول پشتیبانی C++26 در cppreference:

| Compiler | P2558R2              | P1854R4              |
| -------- | -------------------- | -------------------- |
| GCC      | 15                   | 14                   |
| Clang    | پشتیبانی شده         | 14                   |
| MSVC     | وضعیت وابسته به نسخه | وضعیت وابسته به نسخه |


<div align="center">

| GitHub | LinkedIn | Email | Site | Telegram |
|--------|----------|-------|------|----------|
| [mbr](https://github.com/mbr1376) | [mbr](https://www.linkedin.com/in/mbr1376/) | [mbr](m.roodsarabi76@gmail.com) | | [mbr](https://t.me/ad1mi2n) |

</div>