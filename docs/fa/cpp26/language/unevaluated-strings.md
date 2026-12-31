<div align="center">

[🇺🇸 English](../../../en/cpp26/language/unevaluated-strings.md) | [🇮🇷 فارسی](./unevaluated-strings.md)

</div>

# **رشته‌های ارزیابی‌نشده (Unevaluated Strings) در C++26**

قابلیت **Unevaluated Strings** یکی از تغییرات مهم استاندارد C++26 است که از طریق مقاله WG21 زیر مطرح شده است:

**P2361R6 – Unevaluated Strings**

این مقاله نحوه برخورد کامپایلر با String Literalهایی را مشخص می‌کند که در بعضی از بخش‌های زبان C++ به‌عنوان عبارت رشته‌ای معمولی ارزیابی نمی‌شوند.

ایده اصلی این است که بعضی رشته‌ها در C++ برای ارائه اطلاعات به کامپایلر استفاده می‌شوند، نه برای ساخت یک شیء رشته‌ای در زمان اجرا.

##  مفهوم Unevaluated String

### چه چیزی یک رشته را Unevaluated می‌کند؟

Unevaluated String یک String Literal است که در یک موقعیت خاص از زبان قرار می‌گیرد و مانند یک عبارت رشته‌ای معمولی ارزیابی نمی‌شود.

دو مثال زیر را مقایسه کنید.

**رشته معمولی (Evaluated String Literal):**

```cpp
#include <iostream>

int main()
{
    const char* message = "Hello C++26";

    std::cout << message;
}
```

در این مثال، `"Hello C++26"` یک String Literal معمولی است.

این رشته دارای نوع مشخصی است و می‌تواند برای مقداردهی اولیه یک آرایه استفاده شود.

**رشته ارزیابی‌نشده (Unevaluated String):**

```cpp
[[deprecated("Use the new_function instead")]]
void old_function()
{
}
```

در اینجا، رشته به‌عنوان آرگومان یک Attribute استفاده شده است.

این رشته یک پیام تشخیصی برای کامپایلر فراهم می‌کند و یک شیء رشته‌ای در زمان اجرا ایجاد نمی‌کند.

کامپایلر می‌تواند هنگام استفاده از `old_function()` پیام منسوخ بودن آن را نمایش دهد.

نکته مهم

Unevaluated به این معنی نیست که کامپایلر رشته را کاملاً نادیده می‌گیرد. رشته همچنان باید از نظر قواعد نحوی و محدودیت‌های زبان معتبر باشد.

### **1.2 چرا Unevaluated Strings معرفی شدند؟**

قبل از P2361R6، بخش‌های مختلف زبان C++ قواعد متفاوتی برای String Literalها داشتند.

بعضی از بخش‌ها پیشوندهای Encoding یا ترکیب رشته‌ها را می‌پذیرفتند، درحالی‌که بخش‌های دیگر محدودیت‌های متفاوتی داشتند.

این موضوع باعث ایجاد ناهماهنگی میان ویژگی‌های زبان و پیاده‌سازی کامپایلرها می‌شد.

P2361R6 مدل مشخص‌تر و یکپارچه‌تری برای این رشته‌ها معرفی می‌کند.

موضوعات اصلی این مقاله عبارت‌اند از:

- Character Encoding
- Escape Sequences
- String Literal Concatenation
- Preprocessing Behavior
- Universal Character Names (UCNs)
- Grammar and Diagnostic Requirements

##  موقعیت‌هایی که از Unevaluated Strings استفاده می‌کنند

در C++ بعضی از قابلیت‌های زبان از رشته‌ها در موقعیت‌هایی استفاده می‌کنند که رشته به‌صورت یک عبارت معمولی ارزیابی نمی‌شود.

نمونه‌های مهم:

| موقعیت                 | مثال                             |
| ---------------------- | -------------------------------- |
| `static_assert`        | `static_assert(false, "Error");` |
| `[[deprecated]]`       | `[[deprecated("Old API")]]`      |
| `[[nodiscard]]`        | `[[nodiscard("Check result")]]`  |
| `extern` linkage       | `extern "C" { }`                 |
| `_Pragma`              | `_Pragma("GCC diagnostic push")` |
| `#line` directive      | `#line 100 "generated.cpp"`      |
| Assembly statements    | `asm("nop");`                    |
| Literal operator names | `operator "" _km`                |

این رشته‌ها برای ارائه اطلاعات زمان کامپایل، دستورالعمل‌های کامپایلر یا اهداف خاص پیاده‌سازی استفاده می‌شوند.

###  مثال static_assert

```cpp
static_assert(sizeof(int) >= 4,
              "int must be at least 4 bytes");
```

اگر شرط برقرار نباشد، کامپایلر یک پیام تشخیصی با استفاده از رشته مشخص‌شده ارائه می‌کند.

این پیام یک Unevaluated String است.

###  مثال deprecated Attribute

```cpp
[[deprecated("Use new_function instead")]]
void old_function()
{
}

int main()
{
    old_function();
}
```

هنگام استفاده از `old_function()`، کامپایلر می‌تواند پیام منسوخ بودن تابع را نمایش دهد.

###  مثال nodiscard Attribute

```cpp
[[nodiscard("The return value must be checked")]]
int calculate()
{
    return 42;
}

int main()
{
    calculate();
}
```

اگر مقدار بازگشتی تابع نادیده گرفته شود، کامپایلر می‌تواند هشدار صادر کند.

###  مثال extern Linkage Specification

```cpp
extern "C"
{
    void my_function();
}
```

در اینجا رشته `"C"` نوع Language Linkage را مشخص می‌کند.

این نیز یکی از موقعیت‌های مورد بررسی در این مقاله است.

### مثال Preprocessor Directive

```cpp
#line 100 "generated.cpp"
```

رشته `"generated.cpp"` توسط Preprocessor برای تعیین اطلاعات مربوط به موقعیت سورس کد استفاده می‌شود.

این رشته برای مقداردهی اولیه یک آرایه معمولی از کاراکترها نیست.

##  قواعد نحوی و محدودیت‌ها (Allowed Syntax)

P2361R6 برای Unevaluated Strings قواعد مشخصی تعریف می‌کند.

قواعد مهم عبارت‌اند از:

1. رشته ارزیابی‌نشده نباید دارای Encoding Prefix باشد.
2. استفاده از Universal Character Names مجاز است.
3. استفاده از Simple Escape Sequences مجاز است.
4. Numeric Escape Sequences نامعتبر هستند.
5. Conditional Escape Sequences نامعتبر هستند.
6. رشته مانند یک String Literal معمولی به Execution Encoding تبدیل نمی‌شود.
7. تفسیر رشته به Context مورد استفاده بستگی دارد.

###  محدودیت Encoding Prefix

String Literalهای معمولی می‌توانند از پیشوندهای Encoding استفاده کنند:

```cpp
const char* a = "Hello";
const char8_t* b = u8"Hello";
const char16_t* c = u"Hello";
const char32_t* d = U"Hello";
const wchar_t* e = L"Hello";
```

اما این پیشوندها برای Unevaluated Strings مجاز نیستند.

مثال:

```cpp
static_assert(false, "Error message");   // Valid syntax

static_assert(false, L"Error message");  // Ill-formed
static_assert(false, u"Error message");  // Ill-formed
static_assert(false, U"Error message");  // Ill-formed
static_assert(false, u8"Error message"); // Ill-formed
```

دلیل این محدودیت آن است که Unevaluated Strings مانند رشته‌های معمولی با Encoding مربوط به این پیشوندها پردازش نمی‌شوند.

###  Escape Sequences

در Unevaluated Strings استفاده از Universal Character Names و Simple Escape Sequences مجاز است.

**مثال‌های معتبر:**

```cpp
[[deprecated("Use \n instead")]]
void old_function();

[[deprecated("Unicode: \u03A9")]]
void another_function();
```

در این مثال:

- `\n` یک Simple Escape Sequence است.
- `\u03A9` یک Universal Character Name است که کاراکتر یونانی Omega یعنی `Ω` را نمایش می‌دهد.

هر دو مجاز هستند.

**مثال‌های نامعتبر:**

```cpp
[[deprecated("Value: \x41")]]
void function1();

[[deprecated("Value: \101")]]
void function2();

[[deprecated("Value: \q")]]
void function3();
```

| Escape Sequence | نوع                      | وضعیت   |
| --------------- | ------------------------ | ------- |
| `\n`            | Simple Escape            | معتبر   |
| `\t`            | Simple Escape            | معتبر   |
| `\\`            | Simple Escape            | معتبر   |
| `\u03A9`        | Universal Character Name | معتبر   |
| `\x41`          | Numeric Escape           | نامعتبر |
| `\101`          | Numeric Escape           | نامعتبر |
| `\q`            | Conditional Escape       | نامعتبر |

این تفاوت مهم است؛ زیرا Numeric Escapeها مقادیر Code Unit را مشخص می‌کنند، درحالی‌که Unevaluated Strings تحت پردازش معمول Literal Encoding قرار نمی‌گیرند.

###  چرا Numeric Escape Sequences محدود شده‌اند؟

به مثال زیر توجه کنید:

```cpp
const char* text = "\x41";
```

در یک String Literal معمولی، عبارت `\x41` با استفاده از Numeric Escape یک مقدار کاراکتری را مشخص می‌کند.

اما Unevaluated String به Execution Encoding تبدیل نمی‌شود.

بنابراین Numeric Escapeهایی که مقادیر Code Unit را مشخص می‌کنند، مجاز نیستند.

به‌جای آن می‌توان از Universal Character Name استفاده کرد:

```cpp
[[deprecated("Character: \u0041")]]
void old_function();
```

در اینجا `\u0041` نمایانگر کاراکتر `A` است.

###  String Concatenation

String Literalهای معمولی می‌توانند با یکدیگر ترکیب شوند:

```cpp
const char* text = "Hello "
                   "World";
```

این کد در C++ معتبر است.

اما Unevaluated Strings قواعد نحوی و محدودیت‌های خاص خود را دارند.

نباید فرض کنیم تمام ترکیب‌ها و پیشوندهای Encoding که برای String Literalهای معمولی مجاز هستند، در Unevaluated Strings نیز معتبرند.

برای مثال، استفاده از پیشوند Encoding در یکی از رشته‌ها با ترکیب آن با یک رشته بدون پیشوند، محدودیت ممنوعیت پیشوند را برطرف نمی‌کند.

##  Translation Phases و Unevaluated Strings

برای درک P2361R6، باید با Translation Phases در C++ آشنا باشیم.

در حالت معمول، String Literalها در مراحل ترجمه پردازش می‌شوند و در نهایت می‌توانند در برنامه مورد استفاده قرار بگیرند.

اما Unevaluated Strings مانند یک String Literal معمولی ارزیابی نمی‌شوند.

کامپایلر اطلاعات کاراکترهای مورد نیاز را برای استفاده در Context مربوط نگه می‌دارد.

**Ordinary String Literal**

Source Code

Character and Escape Processing

Literal Encoding and String Formation

Runtime String Object or Array

**Unevaluated String**

Source Code

Unevaluated String Rules

Context-Specific Compile-Time Interpretation

این نمودار یک مقایسه مفهومی است، نه نمایش کامل ترتیب Translation Phases در استاندارد.

### **تفاوت مهم**

یک String Literal معمولی یک Expression در C++ است که می‌تواند برای مقداردهی اولیه یک آرایه استفاده شود.

اما Unevaluated String یک Expression در C++ نیست و Value Category ندارد.

##  الزامات Diagnostic و Grammar

یکی از جنبه‌های مهم این مقاله، الزام کامپایلر به تشخیص Unevaluated Strings بر اساس قواعد نحوی مشخص است.

مفهوم گرامری معرفی‌شده:

```cpp
unevaluated-string:
    string-literal
```

یک Unevaluated String:

- نباید Encoding Prefix داشته باشد.
- نباید Numeric Escape Sequence داشته باشد.
- نباید Conditional Escape Sequence داشته باشد.
- می‌تواند Universal Character Name داشته باشد.
- می‌تواند Simple Escape Sequence داشته باشد.
- هرگز مانند یک String Literal معمولی ارزیابی نمی‌شود.
- مطابق Context مربوط تفسیر می‌شود.

نکته ظریف: استاندارد الزام نمی‌کند که کامپایلر پیام‌های تشخیصی را حتماً به شکل خاصی نمایش دهد.

برای مثال، نحوه نمایش یک کاراکتر Unicode در پیام خطای کامپایلر می‌تواند به امکانات Diagnostic آن کامپایلر بستگی داشته باشد.

##  قابلیت‌های زبانی تحت تأثیر

قابلیت‌های زیر در ارتباط با این مقاله قرار دارند:

| قابلیت زبان       | کاربرد                                  |
| ----------------- | --------------------------------------- |
| `static_assert`   | بررسی شرط در زمان کامپایل               |
| `[[deprecated]]`  | نمایش پیام منسوخ بودن                   |
| `[[nodiscard]]`   | هشدار درباره نادیده گرفتن مقدار بازگشتی |
| `extern`          | تعیین Language Linkage                  |
| `_Pragma`         | مدیریت Pragma در Preprocessor           |
| `#line`           | کنترل اطلاعات موقعیت سورس               |
| `asm`             | دستورات Assembly وابسته به پیاده‌سازی   |
| Literal operators | تعریف Literalهای سفارشی                 |

**نکته درباره&#x20;**`asm`**:** ساختار و پشتیبانی آن به پیاده‌سازی کامپایلر وابسته است. P2361R6 کامپایلرها را ملزم نمی‌کند که یک دستور زبان Assembly مشخص را پشتیبانی کنند.

##  مثال‌های معتبر و نامعتبر

### **مثال اول: static_assert معتبر**

```cpp
static_assert(sizeof(int) >= 4,
              "int must be at least 4 bytes");
```

Valid

پیام تشخیصی یک Unevaluated String است.

### **مثال دوم: Encoding Prefix نامعتبر**

```cpp
static_assert(sizeof(int) >= 4,
              u8"int must be at least 4 bytes");
```

Ill-formed

پیشوند `u8` مجاز نیست.

### **مثال سوم: Unicode Escape معتبر**

```cpp
[[deprecated("Use \u03A9 instead")]]
void old_function();
```

Valid

عبارت `\u03A9` نمایانگر کاراکتر یونانی Omega است.

### **مثال چهارم: Numeric Escape نامعتبر**

```cpp
[[deprecated("Use \x41 instead")]]
void old_function();
```

Ill-formed

عبارت `\x41` یک Numeric Escape Sequence است.

### **مثال پنجم: Simple Escape معتبر**

```cpp
[[deprecated("Use the new function\ninstead")]]
void old_function();
```

Valid

عبارت `\n` یک Simple Escape Sequence مجاز است.

## **8. قابلیت حمل و مهاجرت کدهای قدیمی (Portability and Migration)**

P2361R6 ممکن است باعث ایجاد تغییرات سازگاری در بعضی از پروژه‌های قدیمی شود.

کدهایی که به Extensionهای اختصاصی کامپایلر یا پردازش آزادانه String Literalها وابسته بوده‌اند، ممکن است نیاز به اصلاح داشته باشند.

### **8.1 مثال مهاجرت**

فرض کنید در یک پروژه قدیمی کد زیر وجود دارد:

```cpp
[[deprecated(u8"Old API")]]
void old_api();
```

برای سازگاری با قواعد C++26 باید آن را به شکل زیر تغییر دهید:

```cpp
[[deprecated("Old API")]]
void old_api();
```

مثال دیگر:

**قبل:**

```cpp
static_assert(false, "Error: \x41");
```

**بعد:**

```cpp
static_assert(false, "Error: \u0041");
```

در مثال دوم به‌جای Numeric Escape از Universal Character Name استفاده شده است.


## **9. خلاصه نکات مهم**

| موضوع                        | مفهوم اصلی                                      |
| ---------------------------- | ----------------------------------------------- |
| Unevaluated Strings          | رشته‌های مورد استفاده در Contextهای خاص زبان    |
| P2361R6                      | استانداردسازی قواعد Unevaluated Strings         |
| Encoding Prefixes            | غیرمجاز                                         |
| UCNs                         | مجاز                                            |
| Simple Escape Sequences      | مجاز                                            |
| Numeric Escape Sequences     | نامعتبر                                         |
| Conditional Escape Sequences | نامعتبر                                         |
| Runtime Evaluation           | انجام نمی‌شود                                   |
| Character Encoding           | تبدیل معمول به Execution Encoding انجام نمی‌شود |
| Interpretation               | وابسته به Context زبان                          |

**مهم‌ترین تفاوت:**

یک String Literal معمولی نمایانگر دنباله‌ای از کاراکترهاست که می‌تواند یک آرایه را مقداردهی کند.

اما یک Unevaluated String اطلاعاتی را در اختیار کامپایلر قرار می‌دهد و یک Expression معمولی در C++ نیست.

---
<div align="center">

| GitHub | LinkedIn | Email | Site | Telegram |
|--------|----------|-------|------|----------|
| [mbr](https://github.com/mbr1376) | [mbr](https://www.linkedin.com/in/mbr1376/) | [mbr](m.roodsarabi76@gmail.com) | | [mbr](https://t.me/ad1mi2n) |

</div>