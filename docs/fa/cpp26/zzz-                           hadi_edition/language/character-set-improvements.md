<div align="center">

[🇺🇸 English](../../en/cpp26/character-set-improvements.md) | [🇮🇷 فارسی](./character-set-improvements.md)

</div>

---

# **بهبودهای مجموعه نویسه‌ها در ++C26 (Character Set Improvements)**

## **مقدمه**

مدیریت نویسه‌ها، Encoding و نحوه نمایش متن در Source Code از بخش‌های بنیادی طراحی زبان ++C هستند. اگرچه بسیاری از توسعه‌دهندگان هنگام نوشتن کد به Encoding فایل‌های Source یا تفاوت میان Source Character Set و Execution Character Set توجه نمی‌کنند، این مفاهیم می‌توانند بر قابلیت حمل (Portability)، نحوه تفسیر Literalها، پردازش Preprocessor و حتی اعتبار یک برنامه تأثیر بگذارند.

استاندارد ++C26 چند تغییر مهم در حوزه Character Set و پردازش نویسه‌ها معرفی می‌کند. یکی از تغییرات کوچک اما کاربردی، اضافه شدن سه نویسه `@`، `$` و Backtick با نماد `` ` `` به Basic Character Set است.

در کنار این تغییر، پیشنهاد استانداردسازی دیگری با شناسه `P1854R4` نیز رفتار Character Literalها و String Literalهایی را که حاوی نویسه‌های غیرقابل‌کدگذاری (Non-encodable Characters) هستند، اصلاح می‌کند.

این تغییرات در نگاه اول ممکن است صرفاً اصلاحاتی در مجموعه نویسه‌های مجاز به نظر برسند؛ اما در واقع بخشی از تلاش گسترده‌تر برای شفاف‌تر کردن مدل Translation، کاهش رفتارهای وابسته به پیاده‌سازی (Implementation-defined Behavior) و بهبود قابلیت حمل کدهای ++C هستند.

در این مقاله، ابتدا ساختار Character Set در ++C را بررسی می‌کنیم و سپس تغییرات استاندارد ++C26، تأثیر آن‌ها بر کدهای موجود، تعامل با Universal Character Nameها و نکات مهم مربوط به Compiler و Toolchain را با مثال‌های عملی توضیح می‌دهیم.

## **آشنایی با مجموعه نویسه‌ها در ++C**

برای درک صحیح تغییرات ++C26، ابتدا باید میان چند مفهوم مرتبط اما متفاوت تمایز قائل شویم.

### **مفهوم Basic Character Set**

مفهوم Basic Character Set به مجموعه‌ای از نویسه‌ها اشاره دارد که زبان برای نوشتن Source Code به آن‌ها نیاز دارد.

این مجموعه شامل نویسه‌های کنترلی مشخص، فاصله، ارقام، حروف لاتین و نمادهای مورد استفاده در Syntax زبان است.

پیش از تغییرات ++C26، این مجموعه شامل ۹۶ نویسه بود. با پذیرفته شدن پیشنهاد `P2558R2`، سه نویسه جدید به آن اضافه شدند:

| نویسه   | نام استاندارد | Unicode Code Point |
| ------- | ------------- | ------------------ |
| `@`     | COMMERCIAL AT | `U+0040`           |
| `$`     | DOLLAR SIGN   | `U+0024`           |
| `` ` `` | GRAVE ACCENT  | `U+0060`           |

بنابراین، تعداد اعضای Basic Character Set از ۹۶ به ۹۹ افزایش پیدا کرد.

نکته مهم این است که اضافه شدن یک نویسه به Basic Character Set لزوماً به معنای اضافه شدن آن به Grammar زبان یا مجاز شدن آن در Identifierها نیست.

این تغییر در درجه اول مشخص می‌کند که نویسه موردنظر بخشی از مجموعه پایه مورد استفاده برای نمایش Source Code است و باید در مدل استاندارد زبان به رسمیت شناخته شود.

### **مفهوم Translation Character Set**

مفهوم Translation Character Set مجموعه نویسه‌هایی را مشخص می‌کند که در مدل Translation زبان ++C مورد استفاده قرار می‌گیرند.

این مجموعه از Basic Character Set گسترده‌تر است و محدود به حروف لاتین و نمادهای ASCII نیست.

در ++C مدرن، مدل Translation به Unicode و Code Pointهای آن وابسته است. بنابراین، Source Code می‌تواند شامل نویسه‌هایی باشد که خارج از مجموعه پایه قرار دارند؛ برای مثال، حروف فارسی، عربی، ژاپنی یا سایر نویسه‌های Unicode.

وجود یک نویسه در Translation Character Set به این معنا نیست که آن نویسه الزاماً در تمام انواع Literalها یا تمام محیط‌های اجرایی با یک Encoding یکسان قابل نمایش است.

### **مفهوم Source Character Set و Source Encoding**

مفهوم Source Character Set به نویسه‌هایی مربوط است که در متن برنامه به کار می‌روند، در حالی که Source Encoding روش تبدیل بایت‌های فایل Source به نویسه‌ها یا Code Pointهای متناظر است.

برای مثال، یک فایل Source ممکن است با UTF-8 ذخیره شده باشد:

```
#include <iostream>

int main() {
    std::cout << "Hello, World!\n";
}
```

در این مثال، Compiler ابتدا باید محتوای فایل را با توجه به Source Encoding تشخیص دهد و سپس مراحل Translation را انجام دهد.

در استانداردهای جدید ++C، مدل Translation بر اساس مجموعه نویسه‌ها و مراحل پردازش متن تعریف می‌شود؛ بنابراین نباید Source Encoding را با Encoding مورد استفاده برای تولید Literalهای برنامه یکی دانست.

### **مفهوم Execution Character Set**

مفهوم Execution Character Set به مجموعه نویسه‌هایی مربوط است که برای نمایش متن در زمان اجرای برنامه استفاده می‌شوند.

برای مثال، در یک String Literal معمولی مانند نمونه زیر:

```
const char* message = "Hello";
```

نویسه‌های موجود در Literal بر اساس Literal Encoding مربوط به نوع Literal به نمایش اجرایی تبدیل می‌شوند.

این Encoding الزاماً با Source Encoding یکسان نیست.

برای مثال، ممکن است فایل Source با UTF-8 ذخیره شده باشد، اما پیاده‌سازی از Encoding دیگری برای Ordinary String Literalها استفاده کند.

در نتیجه، باید میان این مفاهیم تمایز قائل شد:

| مفهوم                     | کاربرد                                                      |
| ------------------------- | ----------------------------------------------------------- |
| Basic Character Set       | مجموعه پایه نویسه‌های مورد نیاز زبان                        |
| Translation Character Set | مجموعه نویسه‌های قابل استفاده در مدل Translation            |
| Source Encoding           | روش نمایش و رمزگذاری محتوای فایل Source                     |
| Literal Encoding          | روش تبدیل نویسه‌های Literal به نمایش مناسب برای نوع Literal |
| Execution Character Set   | مجموعه نویسه‌های مورد استفاده در محیط اجرایی                |

**نکته مهم:** در ++C مدرن، اصطلاح Literal Encoding برای توضیح رفتار Encoding رشته‌ها و Character Literalها اهمیت ویژه‌ای دارد. نباید تمام این مفاهیم را صرفاً با عبارت Execution Encoding یکسان در نظر گرفت.

## **تغییرات استاندارد ++C26 در Basic Character Set**

### **معرفی پیشنهاد P2558R2**

پیشنهاد `P2558R2` با عنوان *Add @, $, and \` to the basic character set* توسط Steve Downey در فوریه ۲۰۲۳ ارائه شد.

هدف اصلی این پیشنهاد، هماهنگ کردن مجموعه نویسه‌های پایه ++C با تغییرات مشابه در استاندارد C23 بود.

نویسه‌های `$`، `@` و Backtick در بسیاری از محیط‌های برنامه‌نویسی و Encodingهای رایج قابل نمایش بودند؛ اما در تعریف رسمی Basic Character Set زبان ++C حضور نداشتند.

این مسئله باعث ایجاد نوعی ناسازگاری میان انتظارات توسعه‌دهندگان و تعریف رسمی استاندارد می‌شد.

برای مثال، بسیاری از ابزارهای برنامه‌نویسی، زبان‌های دیگر و حتی Compilerهای ++C از مدت‌ها قبل این نویسه‌ها را در Source Code می‌پذیرفتند؛ اما پذیرش آن‌ها در برخی کاربردها به Compiler Extension یا ویژگی‌های خاص محیط وابسته بود.

پیشنهاد `P2558R2` این وضعیت را اصلاح کرد، بدون آنکه Grammar مربوط به Identifierها یا Operatorهای زبان را تغییر دهد.

**نکته کلیدی:** این پیشنهاد سه نویسه را به مجموعه پایه اضافه می‌کند، نه اینکه سه قابلیت Syntax جدید به زبان اضافه کند.

### **معرفی نویسه Dollar**

نویسه `$` با Code Point برابر `U+0024` به Basic Character Set اضافه شده است.

این نویسه در زبان‌ها و محیط‌های برنامه‌نویسی مختلف کاربردهای متنوعی دارد؛ برای مثال:

- استفاده در نام متغیرها در برخی زبان‌های برنامه‌نویسی
- استفاده در Macro Systemها
- استفاده در Template و Code Generation
- استفاده در نام‌گذاری Symbolها در برخی Toolchainها
- استفاده در String و Character Literalها

با وجود این، اضافه شدن `$` به Basic Character Set به معنای مجاز شدن آن در Identifierهای استاندارد ++C نیست.

برای مثال، کد زیر همچنان یک Identifier استاندارد معتبر نیست:

```
int $value = 42;
```

برخی Compilerها ممکن است این کد را به‌عنوان Extension بپذیرند؛ اما چنین رفتاری تضمین‌شده توسط استاندارد نیست.

در مقابل، استفاده از `$` در Literalها معتبر است:

```
#include <iostream>

int main() {
    char symbol = '$';
    const char* text = "Price: $100";

    std::cout << symbol << '\n';
    std::cout << text << '\n';
}
```

### **معرفی نویسه Commercial At**

نویسه `@` با Code Point برابر `U+0040` به Basic Character Set اضافه شده است.

این نویسه در محیط‌های مختلف کاربردهای شناخته‌شده‌ای دارد:

- Annotationها در برخی زبان‌های برنامه‌نویسی
- Decoratorها
- Syntax مربوط به برخی Template Engineها
- Macro Processing
- ابزارهای تولید خودکار Source Code

با این حال، اضافه شدن `@` به مجموعه پایه ++C به معنای اضافه شدن Annotation Syntax جدید نیست.

برای مثال، کد زیر صرفاً به دلیل اضافه شدن `@` در ++C26 معتبر نمی‌شود:

```
@deprecated
void oldFunction() {
}
```

برای استفاده از Attributeهای استاندارد ++C همچنان باید از Syntax تعریف‌شده زبان استفاده کرد:

```
[[deprecated("Use newFunction instead")]]
void oldFunction() {
}
```

در مقابل، استفاده از `@` در String Literal و Character Literal معتبر است:

```
#include <iostream>

int main() {
    char symbol = '@';
    const char* email = "developer@example.com";

    std::cout << symbol << '\n';
    std::cout << email << '\n';
}
```

### **معرفی نویسه Grave Accent یا Backtick**

نویسه `` ` `` با Code Point برابر `U+0060` و نام استاندارد GRAVE ACCENT، سومین عضو جدید Basic Character Set است.

این نویسه در محیط‌های مختلف کاربرد دارد؛ از جمله:

- Markdown و Code Fenceها
- Shell و Command Line
- Template Languageها
- Raw String Delimiterها
- ابزارهای Code Generation

یکی از کاربردهای جالب اضافه شدن این نویسه، استفاده از آن در Raw String Literalهای ++C است.

پیش از ++C26، استفاده از Backtick در Raw String Delimiter به دلیل محدودیت مربوط به مجموعه نویسه‌های پایه، قابل اتکا در کد استاندارد و قابل حمل نبود.

در ++C26، این نویسه می‌تواند در Delimiter مربوط به Raw String Literal استفاده شود:

```
#include <iostream>

int main() {
    const char* text = R`tag(This is a raw string.)tag`;

    std::cout << text << '\n';
}
```

در این مثال، `tag` یک Delimiter سفارشی است و Backtick به‌عنوان بخشی از Syntax مربوط به Raw String Literal استفاده می‌شود.

البته استفاده از Backtick در Delimiter الزامی نیست و Delimiterهای معمولی همچنان معتبر هستند:

```
const char* text = R"tag(This is a raw string.)tag";
```

### **بررسی تغییرات و مواردی که تغییر نکرده‌اند**

برای جلوگیری از برداشت اشتباه، باید تأثیر واقعی `P2558R2` را از تغییرات احتمالی Syntax زبان جدا کنیم.

| قابلیت                                       | وضعیت در ++C26 |
| -------------------------------------------- | -------------- |
| حضور `$` در Basic Character Set              | مجاز           |
| حضور `@` در Basic Character Set              | مجاز           |
| حضور Backtick در Basic Character Set         | مجاز           |
| استفاده از این نویسه‌ها در String Literal    | مجاز           |
| استفاده از این نویسه‌ها در Character Literal | مجاز           |
| استفاده از Backtick در Raw String Delimiter  | مجاز           |
| استفاده از `$` در Identifier استاندارد       | همچنان غیرمجاز |
| استفاده از `@` در Identifier استاندارد       | همچنان غیرمجاز |
| استفاده از Backtick در Identifier استاندارد  | همچنان غیرمجاز |
| اضافه شدن Operator جدید                      | خیر            |
| اضافه شدن Attribute Syntax جدید              | خیر            |
| اضافه شدن Macro Syntax جدید                  | خیر            |

## **تأثیر تغییرات بر Translation و Source Representation**

### **بررسی Universal Character Name**

مفهوم Universal Character Name یا UCN روشی استاندارد برای نمایش نویسه‌ها با استفاده از Unicode Code Point آن‌ها در Source Code است.

در ++C، دو شکل اصلی برای نوشتن UCN وجود دارد:

- قالب `\uXXXX` برای نمایش Code Pointهایی که در محدوده چهار رقم Hexadecimal قرار دارند.
- قالب `\UXXXXXXXX` برای نمایش Code Pointها با هشت رقم Hexadecimal.

برای مثال:

```
#include <iostream>

int main() {
    const char* first = "\u0041";
    const char* second = "\U00000042";

    std::cout << first << '\n';
    std::cout << second << '\n';
}
```

خروجی برنامه به‌ترتیب شامل `A` و `B` خواهد بود.

در استاندارد ++C، استفاده از UCN برای نمایش نویسه‌های عضو Basic Character Set در خارج از Character Literal و String Literal مجاز نیست.

این موضوع در ++C26 اهمیت بیشتری پیدا می‌کند؛ زیرا سه نویسه جدید نیز مشمول همین قاعده می‌شوند.

برای مثال، پیش از ++C26، نویسه Backtick عضو Basic Character Set نبود و استفاده از UCN مربوط به آن در برخی Contextهای غیر Literal می‌توانست رفتار متفاوتی میان Compilerها داشته باشد.

پس از اضافه شدن این نویسه به مجموعه پایه، استفاده از UCN آن در Contextهای غیر Literal مجاز نیست.

نمونه زیر را در نظر بگیرید:

```
#include <cstdio>

#define STRINGIFY(x) #x

int main() {
    std::printf("%s\n", STRINGIFY(\u0060));
}
```

این مثال از UCN مربوط به Backtick در ورودی Macro استفاده می‌کند.

در ++C26، چنین استفاده‌ای در Context غیر Literal مجاز نیست و نباید به‌عنوان روش قابل حمل برای تولید Token موردنظر در نظر گرفته شود.

در مقابل، استفاده از UCN داخل String Literal همچنان مجاز است:

```
#include <iostream>

int main() {
    const char* first = "\u0040";
    const char* second = "\u0024";
    const char* third = "\u0060";

    std::cout << first << '\n';
    std::cout << second << '\n';
    std::cout << third << '\n';
}
```

**نکته مهم:** اضافه شدن یک نویسه به Basic Character Set، امکان استفاده از UCN آن را در تمام Contextها فراهم نمی‌کند؛ بلکه برعکس، محدودیت استفاده از UCN در خارج از Literalها را نیز به آن نویسه گسترش می‌دهد.

### **بررسی تأثیر بر Source Encoding**

یکی از اهداف `P2558R2` این است که نویسه‌هایی که در Encodingهای رایج وجود دارند، به‌صورت رسمی بخشی از مجموعه پایه زبان باشند.

این پیشنهاد بیان می‌کند که سه نویسه جدید باید در Literal Encoding به‌صورت یک Code Unit قابل نمایش باشند و هنگام استفاده در نوع `char` دارای مقدار مثبت باشند.

در Encodingهای رایج POSIX، این نویسه‌ها بخشی از Portable Character Set هستند.

از طرف دیگر، استاندارد ++C برای همه محیط‌ها یک Source Encoding واحد تعیین نمی‌کند.

بنابراین، نباید فرض کرد که تمام Compilerها الزاماً Source File را با یک Encoding یکسان پردازش می‌کنند.

با این وجود، سه نویسه جدید به دلیل حضور در Encodingهای متداول، مشکل خاصی برای Source Fileهای استاندارد و قابل حمل ایجاد نمی‌کنند.

برای پروژه‌های جدید، استفاده از UTF-8 برای ذخیره Source Fileها انتخاب مناسبی است؛ زیرا ابزارهای مدرن توسعه نرم‌افزار به‌طور گسترده از آن پشتیبانی می‌کنند.

### **بررسی تأثیر بر Identifierها**

قواعد Identifier در ++C مستقل از تعریف Basic Character Set هستند.

به همین دلیل، اضافه شدن `$`، `@` و Backtick به Basic Character Set باعث تغییر مستقیم قواعد نام‌گذاری متغیرها، توابع، کلاس‌ها و سایر Identifierها نمی‌شود.

برای مثال، کد زیر در ++C26 همچنان معتبر نیست:

```
int $price = 100;
int user@name = 10;
int `value = 20;
```

در مقابل، نام‌گذاری استاندارد همچنان باید مطابق Grammar مربوط به Identifier انجام شود:

```
int price = 100;
int user_name = 10;
int value = 20;
```

اگر Compiler خاصی استفاده از `$` در Identifier را پشتیبانی کند، این قابلیت باید به‌عنوان Compiler Extension شناخته شود.

در نتیجه، برای کتابخانه‌ها و پروژه‌هایی که هدف آن‌ها سازگاری میان GCC، Clang، MSVC و سایر Compilerها است، نباید به این Extensionها وابسته شد.

### **بررسی تأثیر بر Preprocessor**

Preprocessor در ++C قبل از تحلیل نهایی Syntax برنامه، مجموعه‌ای از عملیات مانند Macro Expansion، Conditional Compilation و File Inclusion را انجام می‌دهد.

در مدل Lexical زبان، نویسه‌های غیرWhitespace که با هیچ دسته Preprocessing Token دیگری تطبیق ندارند، می‌توانند به‌عنوان Preprocessing Token مستقل در نظر گرفته شوند.

بنابراین، اضافه شدن سه نویسه جدید به Basic Character Set به این معنا نیست که این نویسه‌ها به‌صورت خودکار Operator یا Directive جدیدی در Preprocessor ایجاد می‌کنند.

با این حال، می‌توان از آن‌ها در Macro Replacement List یا در عملیات Stringification استفاده کرد.

برای مثال:

```
#include <iostream>

#define STRINGIFY_IMPL(x) #x
#define STRINGIFY(x) STRINGIFY_IMPL(x)

int main() {
    std::cout << STRINGIFY(@) << '\n';
    std::cout << STRINGIFY($) << '\n';
    std::cout << STRINGIFY(`) << '\n';
}
```

در این مثال، Macroها Tokenهای ورودی را به String تبدیل می‌کنند.

این نمونه کاربردی نشان می‌دهد که اضافه شدن این نویسه‌ها چگونه می‌تواند در ابزارهای تولید کد و پردازش متن مفید باشد.

البته نام Macroها همچنان باید از Identifierهای معتبر ++C تشکیل شده باشد.

### **بررسی تأثیر بر Header Nameها**

در ++C، نام Headerها در دستورهایی مانند `#include` قواعد Lexical مخصوص خود را دارند.

برای مثال:

```
#include <iostream>
#include "config.hpp"
```

پیشنهاد `P2558R2` به این موضوع نیز اشاره می‌کند که Grammar مربوط به Header Name از Translation Character Set استفاده می‌کند.

در نتیجه، اضافه شدن نویسه‌های جدید به Basic Character Set با قواعد موجود Header Nameها تعامل دارد.

اگر یک پروژه از UCN برای نمایش این نویسه‌ها در Header Name استفاده می‌کرده باشد، نباید فرض کند که رفتار قبلی در تمام Compilerها بدون تغییر باقی می‌ماند.

تفسیر برخی توالی‌های شبیه Escape در Header Nameها می‌تواند به پیاده‌سازی وابسته باشد.

به همین دلیل، استفاده مستقیم از نویسه‌های قابل نمایش در نام Headerها، در صورت پشتیبانی سیستم‌عامل و Toolchain، انتخاب روشن‌تری است.

## **بررسی پیشنهاد P1854R4 و Non-encodable Characters**

### **معرفی پیشنهاد P1854R4**

پیشنهاد `P1854R4` با عنوان *Making non-encodable string literals ill-formed* توسط Corentin Jabot ارائه شد.

هدف این پیشنهاد، اصلاح رفتار String Literalها و Character Literalهایی بود که شامل نویسه‌هایی هستند که در Literal Encoding مربوط به آن‌ها قابل نمایش نیستند.

پیش از این تغییر، برخی از این موارد می‌توانستند به‌صورت Implementation-defined یا Conditionally-supported پردازش شوند.

این وضعیت خطرناک بود؛ زیرا Compiler می‌توانست نویسه‌ای را که قادر به نمایش آن نبود، با نویسه دیگری جایگزین کند.

برای مثال، فرض کنید برنامه‌نویس یک متن ژاپنی را در یک String Literal معمولی قرار داده باشد، اما Compiler از Code Pageای استفاده کند که نویسه‌های ژاپنی را پشتیبانی نمی‌کند.

در چنین شرایطی، بعضی پیاده‌سازی‌ها ممکن بود نویسه‌های غیرقابل‌نمایش را با `?` جایگزین کنند.

این رفتار می‌توانست بدون حفظ معنای اصلی متن، برنامه‌ای ظاهراً قابل کامپایل تولید کند.

پیشنهاد `P1854R4` این وضعیت را اصلاح می‌کند.

اصل طراحی این پیشنهاد را می‌توان به این صورت خلاصه کرد:

**اگر یک نویسه در Literal Encoding مربوط به Literal قابل نمایش نباشد، برنامه نباید به‌صورت خاموش معنای آن نویسه را تغییر دهد.**

### **مفهوم Non-encodable Character**

یک Non-encodable Character نویسه‌ای است که در Encoding مربوط به Literal موردنظر قابل نمایش نیست.

برای درک بهتر، فرض کنید Source File با UTF-8 ذخیره شده است و شامل متن زیر باشد:

```
#include <iostream>

int main() {
    const char* message = "こんにちは";

    std::cout << message << '\n';
}
```

متن ژاپنی در Source File با UTF-8 قابل نمایش است.

اما اگر Literal Encoding مربوط به String معمولی Compiler نتواند این نویسه‌ها را نمایش دهد، تبدیل متن به Code Unitهای موردنیاز با مشکل مواجه خواهد شد.

تفاوت مهم میان Source Encoding و Literal Encoding دقیقاً در همین نقطه مشخص می‌شود.

UTF-8 بودن Source File به‌تنهایی تضمین نمی‌کند که Ordinary String Literal نیز با UTF-8 تولید شود.

### **تغییر رفتار String Literalها**

در نسخه‌های پیشین استاندارد، رفتار برخی String Literalهای معمولی و Wide که حاوی نویسه‌های غیرقابل‌کدگذاری بودند، به‌صورت Conditionally-supported تعریف شده بود.

با پذیرفته شدن `P1854R4`، این موارد Ill-formed محسوب می‌شوند.

به عبارت دیگر، اگر نویسه‌ای در Literal Encoding مربوط به String Literal قابل نمایش نباشد، برنامه معتبر نیست.

برای مثال، کد زیر ممکن است در محیطی که Execution یا Literal Encoding آن از متن ژاپنی پشتیبانی نمی‌کند، با خطای Compilation مواجه شود:

```
const char* message = "こんにちは";
```

رفتار دقیق این مثال به Literal Encoding محیط بستگی دارد؛ بنابراین نمی‌توان صرفاً از روی Encoding فایل Source درباره معتبر بودن آن نتیجه‌گیری کرد.

برای نمایش قابل حمل متن Unicode، بهتر است از UTF-8 String Literal استفاده شود:

```
#include <iostream>

int main() {
    const char8_t* message = u8"こんにちは";

    std::cout << "UTF-8 text is available.\n";
}
```

در این مثال، Prefix مربوط به `u8` باعث می‌شود Literal با UTF-8 Encoding شود.

نوع عناصر این Literal در ++C20 و نسخه‌های جدیدتر `char8_t` است.

توجه کنید که `std::cout` به‌صورت مستقیم یک رابط عمومی برای چاپ `char8_t` String نیست. برای ارسال متن UTF-8 به یک خروجی بایتی، باید داده‌ها را با یک API مناسب و با در نظر گرفتن Encoding محیط مقصد مدیریت کرد.

### **تغییر رفتار Character Literalها**

پیشنهاد `P1854R4` علاوه بر String Literalها، رفتار Non-encodable Character Literalها را نیز اصلاح می‌کند.

برای مثال:

```
char value = 'é';
```

در صورتی که `é` در Ordinary Literal Encoding به یک Code Unit قابل نمایش تبدیل نشود، این Character Literal معتبر نخواهد بود.

این موضوع به‌ویژه در محیط‌هایی اهمیت دارد که Encoding آن‌ها با UTF-8 متفاوت است.

برای نمایش دقیق نویسه‌های Unicode، باید نوع Literal را متناسب با Encoding موردنیاز انتخاب کرد.

برای مثال:

```
char8_t utf8Character = u8'é';
char16_t utf16Character = u'é';
char32_t utf32Character = U'é';
```

این مثال‌ها از Prefixهای مختلف برای مشخص کردن Encoding استفاده می‌کنند.

البته انتخاب نوع Character به نیاز واقعی برنامه بستگی دارد و نباید تصور کرد که یک Character Literal الزاماً معادل یک Grapheme یا یک نویسه قابل مشاهده برای کاربر است.

### **بررسی Multi-character Literalها**

یکی دیگر از موضوعات مهم در `P1854R4`، محدودیت‌های مربوط به Multi-character Literalها است.

در ++C، امکان نوشتن Literalهایی مانند نمونه زیر وجود داشته است:

```
int value = 'abcd';
```

این نوع Literalها Multi-character Literal نامیده می‌شوند.

مقدار چنین Literalهایی Implementation-defined است و نباید برای نمایش یک رشته یا نگهداری متن به آن‌ها وابسته شد.

یکی از مشکلات مهم، ابهام بصری میان یک Character Literal و یک Multi-character Literal است.

برای مثال، ممکن است یک Grapheme از چند Code Point تشکیل شده باشد؛ در نتیجه، آنچه از نظر بصری یک نویسه واحد به نظر می‌رسد، در سطح Encoding به چند Code Unit تبدیل شود.

پیشنهاد `P1854R4` مقرر می‌کند که هر نویسه موجود در یک Multi-character Literal باید در Ordinary Literal Encoding به یک Code Unit قابل نمایش باشد.

بنابراین، Multi-character Literalهایی که یکی از اجزای آن‌ها به چند Code Unit نیاز دارد، Ill-formed هستند.

برای مثال:

```
int first = 'ab';

// This may be ill-formed when é requires multiple code units.
int second = 'é';
```

در مثال بالا، اعتبار Literal دوم به Encoding مربوط به محیط بستگی دارد.

اگر `é` به چند Code Unit نیاز داشته باشد، برنامه Ill-formed خواهد بود.

در مقابل، Literal اول همچنان از نظر این محدودیت می‌تواند معتبر باشد؛ اما مقدار آن Implementation-defined است و استفاده از آن برای نمایش متن توصیه نمی‌شود.

**نکته مهم:** `P1854R4` تمام Multi-character Literalها را حذف نمی‌کند؛ بلکه محدودیت مشخصی برای قابل‌کدگذاری بودن هر جزء آن‌ها تعریف می‌کند.

### **تفاوت P1854R4 با P2558R2**

این دو پیشنهاد در حوزه Character Set قرار می‌گیرند، اما اهداف متفاوتی دارند.

| ویژگی                        | P2558R2                          | P1854R4                                   |
| ---------------------------- | -------------------------------- | ----------------------------------------- |
| هدف اصلی                     | گسترش Basic Character Set        | اصلاح رفتار نویسه‌های غیرقابل‌کدگذاری     |
| تغییر اصلی                   | اضافه شدن سه نویسه               | Ill-formed شدن Literalهای غیرقابل‌کدگذاری |
| تأثیر بر Identifierها        | بدون تغییر مستقیم                | بدون تغییر مستقیم                         |
| تأثیر بر String Literalها    | امکان استفاده از سه نویسه جدید   | محدودیت Encoding                          |
| تأثیر بر Character Literalها | امکان استفاده از سه نویسه جدید   | محدودیت Encoding                          |
| تأثیر بر Preprocessor        | به رسمیت شناختن نویسه‌های جدید   | اصلاح مسائل مربوط به Literalها            |
| هدف مهم                      | سازگاری بیشتر با محیط‌های متداول | جلوگیری از تغییر خاموش معنای متن          |

این دو پیشنهاد در کنار یکدیگر به بهبود مدل پردازش متن در ++C کمک می‌کنند.

## **مثال‌های کاربردی در ++C26**

### **مثال استفاده از نویسه‌های جدید در Literalها**

ساده‌ترین کاربرد تغییرات `P2558R2`، استفاده مستقیم از سه نویسه جدید در String Literalها و Character Literalها است.

```
#include <iostream>

int main() {
    char dollar = '$';
    char at = '@';
    char backtick = '`';

    const char* message = "Price: $100, email: user@example.com";

    std::cout << dollar << '\n';
    std::cout << at << '\n';
    std::cout << backtick << '\n';
    std::cout << message << '\n';
}
```

در این مثال، هر سه نویسه به‌صورت مستقیم در Source Code استفاده شده‌اند و نیازی به UCN یا Escape Sequence ندارند.

### **مثال استفاده از Backtick در Raw String Literal**

یکی از کاربردهای جالب این تغییر، استفاده از Backtick در Custom Delimiter مربوط به Raw String Literal است.

برای مثال:

```
#include <iostream>

int main() {
    const char* text = R"`tag(This is a raw string.)`tag";

    std::cout << text << '\n';
}
```

در این مثال:

- بخش `R"` آغاز Raw String Literal است.
- عبارت `` `tag `` یک Custom Delimiter است.
- علامت `(` آغاز محتوای String را مشخص می‌کند.
- عبارت `)``tag"` پایان Raw String Literal را مشخص می‌کند.

این قابلیت برای تولید خودکار متن، پردازش Templateها و ساخت متن‌هایی که شامل علامت‌های خاص هستند می‌تواند مفید باشد.

البته Custom Delimiter باید محدودیت‌های استاندارد را رعایت کند؛ برای مثال، حداکثر طول آن ۱۶ نویسه است و نمی‌تواند شامل فاصله، پرانتز یا Backslash باشد.

### **مثال تعریف Macro و Stringification**

در Preprocessor می‌توان از Macroها برای تبدیل Tokenها به String استفاده کرد.

برای مثال:

```
#include <iostream>

#define STRINGIFY_IMPL(x) #x
#define STRINGIFY(x) STRINGIFY_IMPL(x)

int main() {
    std::cout << STRINGIFY(@) << '\n';
    std::cout << STRINGIFY($) << '\n';
    std::cout << STRINGIFY(`) 

#define SPECIAL_SYMBOLS @ $ `

#define STRINGIFY_IMPL(x) #x
#define STRINGIFY(x) STRINGIFY_IMPL(x)

int main() {
    std::cout << STRINGIFY(SPECIAL_SYMBOLS) << '\n';
}
```

در این مثال، ابتدا Macro مربوط به `SPECIAL_SYMBOLS` گسترش پیدا می‌کند و سپس نتیجه به String تبدیل می‌شود.

این نمونه نشان می‌دهد که نویسه‌های جدید می‌توانند در فرآیندهای Preprocessing حضور داشته باشند، حتی اگر خودشان Operator یا Identifier استاندارد نباشند.

### **مثال استفاده از UCN در String Literal**

اگرچه استفاده از نویسه‌های جدید به شکل مستقیم امکان‌پذیر است، استفاده از UCN در داخل Literalها نیز همچنان معتبر است.

```
#include <iostream>

int main() {
    const char* at = "\u0040";
    const char* dollar = "\u0024";
    const char* backtick = "\u0060";

    std::cout << at << '\n';
    std::cout << dollar << '\n';
    std::cout << backtick << '\n';
}
```

این روش در مواقعی مفید است که Source Code باید از نمایش مستقیم برخی نویسه‌ها مستقل باشد یا تولید Source Code به‌صورت خودکار انجام شود.

با این حال، برای سه نویسه موردبحث، استفاده مستقیم معمولاً خواناتر است.

### **مثال استفاده از UTF-8 برای متن Unicode**

برای نگهداری متن Unicode که ممکن است در Encoding معمولی محیط قابل نمایش نباشد، استفاده از UTF-8 String Literal انتخاب مناسبی است.

```
#include <string_view>

int main() {
    constexpr std::u8string_view message = u8"سلام، دنیا!";

    static_assert(!message.empty());
}
```

در این مثال، `std::u8string_view` نمایی از UTF-8 String را نگهداری می‌کند.

این نوع از ++C20 معرفی شده است و با `std::string_view` تفاوت دارد؛ زیرا نوع Character مورد استفاده آن `char8_t` است.

## **بررسی سازگاری و Portability**

### **مشکلات کدهای قدیمی**

پیش از ++C26، سه نویسه `$`، `@` و Backtick در Basic Character Set استاندارد حضور نداشتند.

با وجود این، بسیاری از Compilerها آن‌ها را در Source Code می‌پذیرفتند.

این مسئله به‌خصوص در پروژه‌هایی اهمیت داشت که از چند Compiler یا Toolchain مختلف استفاده می‌کردند.

برای مثال، یک پروژه ممکن بود با یک Compiler بدون مشکل کامپایل شود، اما Compiler دیگری به دلیل محدودیت‌های Lexical یا Source Representation آن را رد کند.

با اضافه شدن این نویسه‌ها به مجموعه پایه، یکی از منابع این ناسازگاری برطرف می‌شود.

با این حال، باید میان دو موضوع تمایز قائل شد:

- پذیرش نویسه به‌عنوان عضو Basic Character Set
- پذیرش یک Syntax خاص که از آن نویسه استفاده می‌کند

برای مثال، حتی اگر Compiler نویسه `$` را به‌عنوان یک نویسه پایه بپذیرد، این موضوع به معنای پشتیبانی از `$` در Identifierها نیست.

### **بررسی سازگاری Compilerها**

پشتیبانی از ++C26 به‌تدریج در Compilerها و Toolchainهای مختلف پیاده‌سازی می‌شود.

در زمان مهاجرت به ++C26، نباید صرفاً به فعال کردن Standard Mode جدید اکتفا کرد.

موارد زیر نیز باید بررسی شوند:

- نسخه Compiler
- میزان پیاده‌سازی ویژگی‌های ++C26
- وضعیت پشتیبانی از `P2558R2`
- وضعیت پشتیبانی از `P1854R4`
- Source Encoding مورد استفاده Build System
- Literal Encoding و تنظیمات Locale
- رفتار Preprocessor
- تنظیمات Warning و Error

برای مثال، تنظیمات متداول کامپایلرها ممکن است شامل موارد زیر باشد:

```
g++ -std=c++2c main.cpp -o app
```

```
clang++ -std=c++2c main.cpp -o app
```

```
cl /std:c++latest main.cpp
```

نکته مهم این است که فعال بودن حالت ++C26 تضمین نمی‌کند که تمام قابلیت‌های این استاندارد در نسخه مورد استفاده Compiler پیاده‌سازی شده باشند.

همچنین، `-std=c++2c` و `/std:c++latest` نام گزینه‌های کامپایلر هستند و بخشی از Syntax استاندارد زبان محسوب نمی‌شوند.

### **بررسی Feature-test Macroها**

برای برخی قابلیت‌های استاندارد ++C، از Feature-test Macroها استفاده می‌شود تا برنامه بتواند پشتیبانی Compiler را در زمان Preprocessing بررسی کند.

با این حال، برای دو پیشنهاد موردبحث نباید انتظار یک Feature-test Macro اختصاصی داشت.

پیشنهاد `P1854R4` صراحتاً Feature-test Macro جدیدی معرفی نمی‌کند؛ زیرا تغییر موردنظر از دید برنامه، یک قابلیت قابل تشخیص در Runtime نیست.

در مورد `P2558R2` نیز نباید یک Macro اختصاصی فرضی را برای تشخیص پشتیبانی تعریف کرد.

راهکار عملی، آزمایش Compilation با یک نمونه کوچک و بررسی پشتیبانی واقعی Compiler است.

### **تعامل با Build Systemها**

پشتیبانی از Character Set تنها به Compiler محدود نمی‌شود.

در پروژه‌های بزرگ، ابزارهایی مانند CMake، Ninja، Make، IDEها و Source Generatorها نیز در پردازش Source Code نقش دارند.

برای مثال، ممکن است Compiler از نویسه Backtick پشتیبانی کند، اما یک Code Generator قدیمی هنگام تولید فایل Source نتواند آن را به‌درستی حفظ کند.

بنابراین، در زمان ارتقای پروژه به ++C26 بهتر است موارد زیر نیز بررسی شوند:

- Encoding فایل‌های تولیدشده
- نحوه ذخیره Source Fileها در Git
- Encoding مورد استفاده توسط IDE
- پردازش Macroها در Static Analysis Toolها
- سازگاری Syntax Highlighterها
- ابزارهای Code Formatting
- ابزارهای Documentation Generation

برای پروژه‌های چندسکویی، استفاده یکپارچه از UTF-8 در Source Fileها و ابزارهای توسعه می‌تواند بسیاری از مشکلات Encoding را کاهش دهد.

## **محدودیت‌ها و اشتباهات رایج**

### **اشتباه گرفتن Basic Character Set با Identifier Character Set**

یکی از رایج‌ترین اشتباهات، تصور اینکه اضافه شدن یک نویسه به Basic Character Set به معنای مجاز شدن آن در Identifierها است.

این برداشت نادرست است.

قواعد Identifier در استاندارد ++C به‌صورت مستقل تعریف می‌شوند.

بنابراین، `$value` یا `user@name` صرفاً به دلیل تغییرات ++C26 به Identifier استاندارد تبدیل نمی‌شوند.

### **اشتباه گرفتن Source Encoding با Literal Encoding**

یکی دیگر از اشتباهات متداول، فرض یکسان بودن Source Encoding و Literal Encoding است.

برای مثال، اگر فایل Source با UTF-8 ذخیره شده باشد، لزوماً به این معنا نیست که تمام Ordinary String Literalها نیز با UTF-8 Encoding می‌شوند.

برای کنترل Encoding یک String Literal باید از Prefix مناسب استفاده کرد.

برای مثال:

| Literal    | Encoding                  |
| ---------- | ------------------------- |
| `"text"`   | Ordinary Literal Encoding |
| `L"text"`  | Wide Literal Encoding     |
| `u8"text"` | UTF-8                     |
| `u"text"`  | UTF-16                    |
| `U"text"`  | UTF-32                    |

از ++C20 به بعد، نوع عناصر `u8` String Literal برابر `char8_t` است.

### **استفاده از Non-encodable Character در Ordinary Literal**

اگر متن برنامه شامل نویسه‌ای باشد که در Ordinary Literal Encoding قابل نمایش نیست، نباید به جایگزینی خودکار آن توسط Compiler اعتماد کرد.

پیشنهاد `P1854R4` چنین Literalهایی را Ill-formed می‌کند.

برای متن‌های Unicode، استفاده از UTF-8 String Literal معمولاً انتخاب مطمئن‌تری است.

### **وابستگی به Compiler Extension**

برخی Compilerها از قابلیت‌هایی فراتر از استاندارد پشتیبانی می‌کنند.

برای مثال، استفاده از `$` در Identifier ممکن است در یک Compiler پذیرفته شود.

اما این موضوع نباید به‌عنوان بخشی از قابلیت استاندارد ++C26 تلقی شود.

اگر هدف تولید Library یا Application قابل حمل است، بهتر است از قابلیت‌های اختصاصی Compiler اجتناب شود؛ مگر اینکه وابستگی به آن‌ها آگاهانه و مستند شده باشد.

### **استفاده نادرست از Multi-character Literal**

Multi-character Literalهایی مانند `'abcd'` برای نگهداری رشته مناسب نیستند.

مقدار آن‌ها Implementation-defined است و رفتار آن‌ها ممکن است میان Compilerها و معماری‌های مختلف تفاوت داشته باشد.

برای نگهداری چند نویسه، از String Literal یا Containerهای استاندارد استفاده کنید.

### **فرض پشتیبانی یکسان تمام ابزارها**

ممکن است Compiler اصلی پروژه از ++C26 پشتیبانی کند، اما ابزارهای جانبی همچنان از Parser قدیمی استفاده کنند.

این موضوع می‌تواند باعث خطا در IDE، Static Analyzer یا Code Formatter شود.

بنابراین، سازگاری Toolchain باید به‌صورت یکپارچه بررسی شود.

## **راهنمای عملی مهاجرت به ++C26**

برای پروژه‌هایی که قصد استفاده از ویژگی‌های جدید را دارند، رعایت نکات زیر پیشنهاد می‌شود:

- ابتدا نسخه Compiler و میزان پشتیبانی واقعی آن از ++C26 را بررسی کنید.
- فایل‌های Source را ترجیحاً با UTF-8 ذخیره کنید.
- استفاده از `$`، `@` و Backtick در Literalها را با نمونه‌های کوچک آزمایش کنید.
- برای متن‌های Unicode از UTF-8 Literal استفاده کنید.
- از استفاده از این نویسه‌ها در Identifierها بدون آگاهی از Extensionهای Compiler خودداری کنید.
- کدهایی را که قبلاً به Non-encodable Literalها وابسته بوده‌اند، بررسی و اصلاح کنید.
- Multi-character Literalهای غیرقابل‌کدگذاری را از کد حذف کنید.
- سازگاری Preprocessor، IDE و ابزارهای جانبی را بررسی کنید.
- برای پروژه‌های چندCompilerی، نمونه‌های Compilation را در CI اجرا کنید.

### **پیشنهاد برای تست سازگاری**

می‌توان یک فایل کوچک ایجاد کرد که رفتار موردنیاز پروژه را بررسی کند:

```
#include <iostream>

#define STRINGIFY_IMPL(x) #x
#define STRINGIFY(x) STRINGIFY_IMPL(x)

int main() {
    char dollar = '$';
    char at = '@';
    char backtick = '`';

    const char* raw = R"`tag(Hello from C++26!)`tag";

    std::cout << dollar << '\n';
    std::cout << at << '\n';
    std::cout << backtick << '\n';

    std::cout << STRINGIFY(@) << '\n';
    std::cout << STRINGIFY($) << '\n';
    std::cout << STRINGIFY(`) << '\n';

    std::cout << raw << '\n';
}
```

این نمونه چند قابلیت مهم را در یک برنامه مستقل آزمایش می‌کند:

- استفاده از نویسه‌های جدید در Character Literalها
- استفاده از Backtick در Raw String Delimiter
- استفاده از نویسه‌های جدید در Preprocessor
- تبدیل Tokenها به String با Stringification

توجه داشته باشید که این تست، جایگزین بررسی کامل پشتیبانی `P1854R4` نیست؛ برای آن باید تست‌های جداگانه‌ای با Encodingهای مختلف طراحی شوند.

## **منابع و مستندات استاندارد**

برای بررسی جزئیات فنی، متن رسمی پیشنهادهای WG21 و مستندات مربوط به Character Set و Literal Encoding منابع اصلی این مقاله هستند.

### **پیشنهادهای WG21**

- [**P2558R2 – Add @, $, and \` to the basic character set**](https://www.open-std.org/jtc1/sc22/WG21/docs/papers/2023/p2558r2.html?utm_source=chatgpt.com)

  سند رسمی اضافه شدن سه نویسه `$`، `@` و Backtick به Basic Character Set در ++C26.
- [**P1854R4 – Making non-encodable string literals ill-formed**](https://wg21.link/p1854r4?utm_source=chatgpt.com)

  سند رسمی اصلاح رفتار Non-encodable Character Literalها و String Literalها و محدودیت‌های Multi-character Literalها.

### **منابع تکمیلی**

- [cppreference – Character literals](https://en.cppreference.com/w/cpp/language/character_literal?utm_source=chatgpt.com)
- [cppreference – String literals](https://en.cppreference.com/w/cpp/language/string_literal?utm_source=chatgpt.com)
- [cppreference – Translation phases](https://en.cppreference.com/w/cpp/language/translation_phases?utm_source=chatgpt.com)
- [WG21 – C++ Standardization Papers](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/?utm_source=chatgpt.com)

## **جمع‌بندی**

تغییرات Character Set در ++C26 بخشی از تلاش برای هماهنگ‌تر کردن مدل Lexical زبان و بهبود قابلیت حمل برنامه‌ها هستند.

پیشنهاد `P2558R2` سه نویسه `$`، `@` و Backtick را به Basic Character Set اضافه می‌کند. این تغییر استفاده استاندارد از این نویسه‌ها در Source Code، Literalها و Raw String Delimiterها را امکان‌پذیر می‌کند؛ اما قواعد Identifierها یا Syntax مربوط به Operatorها را تغییر نمی‌دهد.

از طرف دیگر، پیشنهاد `P1854R4` با Ill-formed کردن Literalهای حاوی نویسه‌های غیرقابل‌کدگذاری، از تغییر خاموش معنای متن جلوگیری می‌کند و رفتار قابل پیش‌بینی‌تری برای Compilerها فراهم می‌آورد.

مهم‌ترین نکاتی که توسعه‌دهندگان ++C باید به خاطر داشته باشند عبارت‌اند از:

- Basic Character Set با Identifier Character Set یکسان نیست.
- Source Encoding و Literal Encoding دو مفهوم مستقل هستند.
- استفاده از `$`، `@` و Backtick در Identifierها صرفاً با اضافه شدن آن‌ها به Basic Character Set مجاز نمی‌شود.
- برای نگهداری متن Unicode، UTF-8 String Literal انتخاب مناسبی است.
- Non-encodable Literalها نباید به رفتار وابسته به Compiler متکی باشند.
- پشتیبانی واقعی از ++C26 باید در کل Toolchain بررسی شود.

در مجموع، این تغییرات اگرچه از نظر تعداد خطوط کد و Syntax جدید کوچک هستند، از نظر استانداردسازی، شفافیت Translation و قابلیت حمل Source Code اهمیت قابل توجهی دارند.

\<text color="secondary" size="xs">یادداشت اصلاحی: شکل معتبر Raw String Literal با Backtick در مثال‌های این سند به‌صورت `R"`tag(... )`tag"` نوشته شده است؛ Backtick بخشی از Delimiter است، نه جایگزین علامت نقل‌قول آغازین.

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>