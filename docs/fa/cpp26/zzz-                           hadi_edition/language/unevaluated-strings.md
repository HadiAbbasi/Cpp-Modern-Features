<div align="center">

[🇺🇸 English](../../en/cpp26/unevaluated-strings.md) | [🇮🇷 فارسی](./unevaluated-strings.md)

</div>

---

# **رشته‌های ارزیابی‌نشده در ++C26 (Unevaluated Strings)**

## **مقدمه**

در زبان ++C، تمام String Literalها الزاماً مانند رشته‌های معمولی ارزیابی و پردازش نمی‌شوند. در بعضی از بخش‌های Grammar زبان، یک String Literal صرفاً به‌عنوان یک دنباله از کاراکترها در نظر گرفته می‌شود و قرار نیست مانند یک مقدار رشته‌ای معمولی در برنامه استفاده شود.

به این دسته از رشته‌ها **Unevaluated Strings** گفته می‌شود.

این مفهوم با هدف مشخص‌تر کردن رفتار String Literalها در بعضی Contextهای خاص زبان و جلوگیری از ابهام در نحوه پردازش Escape Sequenceها، Encoding، Concatenation و سایر ویژگی‌های رشته‌ها استاندارد شده است.

مقاله استانداردسازی **P2361R6 – Unevaluated Strings** مبنای اصلی این قابلیت است. این تغییر ابتدا در استاندارد ++C23 پذیرفته شد و بنابراین نباید آن را قابلیتی دانست که برای نخستین بار در ++C26 معرفی شده است.

## **مفهوم رشته ارزیابی‌نشده چیست؟**

### **تفاوت String Literal معمولی با Unevaluated String**

در حالت معمول، یک String Literal در ++C به یک مقدار رشته‌ای تبدیل می‌شود که می‌تواند برای مقداردهی اولیه یک Character Array یا استفاده در یک Expression به کار برود.

برای مثال:

```cpp
const char* message = "Hello World";
```

در این مثال، رشته `"Hello World"` یک String Literal معمولی است. کامپایلر آن را مطابق قواعد مربوط به String Literalها پردازش می‌کند و یک آرایه از کاراکترها با Encoding مناسب ایجاد می‌شود.

اما در مثال زیر وضعیت متفاوت است:

```cpp
static_assert(sizeof(int) >= 4, "int must be at least 4 bytes");
```

در اینجا رشته `"int must be at least 4 bytes"` برای ساخت یک آرایه کاراکتری یا مقداردهی اولیه یک متغیر استفاده نمی‌شود.

این رشته صرفاً یک Diagnostic Message است که در صورت برقرار نبودن شرط `static_assert` باید در پیام خطای کامپایلر مورد استفاده قرار بگیرد.

بنابراین، رشته مذکور یک **Unevaluated String** محسوب می‌شود.

### **چرا چنین مفهومی لازم است؟**

مشکل اصلی از اینجا ناشی می‌شود که String Literalها در Contextهای مختلف زبان، کاربرد یکسانی ندارند.

برای مثال، رشته‌ای که برای مقداردهی اولیه یک `char[]` استفاده می‌شود باید مطابق قواعد Encoding زبان پردازش شود؛ اما رشته‌ای که صرفاً برای نمایش یک پیام خطا به کامپایلر داده می‌شود، الزاماً نباید به همان Encoding تبدیل شود.

این تفاوت در موارد زیر اهمیت پیدا می‌کند:

- **Encoding:** پیام‌های Diagnostic ممکن است شامل کاراکترهایی باشند که در Execution Encoding قابل نمایش نیستند.
- **Portability:** رفتار رشته‌ها نباید به Encoding محیط اجرای برنامه وابسته باشد، وقتی اصلاً قرار نیست در زمان اجرا استفاده شوند.
- **Compiler Diagnostics:** کامپایلر باید بتواند متن اصلی پیام را برای تولید Diagnostic حفظ کند.
- **Consistency:** قواعد مشخصی برای Escape Sequenceها و Encoding در تمام Contextهای مربوط به Unevaluated Strings لازم است.

در واقع، هدف P2361R6 این است که رشته‌هایی که برای پردازش‌های زمان کامپایل استفاده می‌شوند، از رشته‌هایی که واقعاً به‌عنوان داده در برنامه مصرف می‌شوند، از نظر قواعد زبانی تفکیک شوند.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://wg21.org\&sz=32)

Unevaluated strings+2



## **Contextهای استفاده از Unevaluated Strings**

### **معرفی Contextهای استاندارد**

در استاندارد ++C، چندین Context وجود دارد که در آن‌ها یک String Literal انتظار می‌رود، اما رشته به‌عنوان یک Expression معمولی ارزیابی نمی‌شود.

این Contextها عبارت‌اند از:

| Context                        | نسخه استاندارد |
| ------------------------------ | -------------- |
| Language Linkage Specification | ++C11          |
| `static_assert`                | ++C11          |
| Literal Operator Name          | ++C11          |
| Attribute `[[deprecated]]`     | ++C14          |
| Attribute `[[nodiscard]]`      | ++C20          |
| Deleted Function Message       | ++C26          |

در ادامه، کاربرد هرکدام را بررسی می‌کنیم.

### **استفاده در static_assert**

یکی از شناخته‌شده‌ترین کاربردهای Unevaluated Strings، ارائه پیام خطا در `static_assert` است.

```cpp
static_assert(sizeof(void*) >= 4, "Pointer size is too small");
```

در این مثال، رشته فقط برای ارائه پیام Diagnostic در صورت شکست شرط استفاده می‌شود.

از آنجا که این رشته در زمان اجرای برنامه مصرف نمی‌شود، نیازی به تبدیل آن به یک آرایه کاراکتری با Execution Encoding وجود ندارد.

نکته مهم این است که Unevaluated بودن پیام به معنای Constant Expression بودن شرط نیست. شرط `static_assert` باید مستقل از پیام، شرایط لازم برای یک Constant Expression را داشته باشد.

### **استفاده در Attributeهای deprecated و nodiscard**

دو Attribute استاندارد `[[deprecated]]` و `[[nodiscard]]` نیز می‌توانند یک پیام متنی دریافت کنند.

مثال زیر را در نظر بگیرید:

```cpp
[[deprecated("Use newFunction instead")]]
void oldFunction();

[[nodiscard("The returned value should not be ignored")]]
int calculate();
```

در این مثال‌ها، رشته‌ها برای ارائه Diagnostic به برنامه‌نویس استفاده می‌شوند.

- Attribute `[[deprecated]]` برای اعلام منسوخ شدن یک Entity استفاده می‌شود.
- Attribute `[[nodiscard]]` برای اعلام اهمیت استفاده از مقدار بازگشتی یک Function یا نتیجه یک Type به کار می‌رود.

این پیام‌ها بخشی از داده‌های Runtime برنامه نیستند و کامپایلر آن‌ها را برای تولید Diagnostic مصرف می‌کند.

### **استفاده در Language Linkage Specification**

در ++C می‌توان Language Linkage یک Declaration را با استفاده از `extern` مشخص کرد.

```cpp
extern "C" {
    void cFunction();
}
```

در این مثال، رشته `"C"` برای مشخص کردن Language Linkage استفاده می‌شود.

این رشته یک String Literal معمولی برای مقداردهی اولیه یک آرایه نیست؛ بلکه یک مقدار متنی است که کامپایلر برای تفسیر Declaration به آن نیاز دارد.

به همین دلیل، این Context نیز در دسته Unevaluated Strings قرار می‌گیرد.

### **استفاده در Literal Operator Name**

در ++C امکان تعریف User-defined Literal Operator وجود دارد.

```cpp
long double operator""_km(long double value) {
    return value * 1000.0L;
}
```

در این قابلیت، نام Literal Operator بخشی از Syntax زبان است.

از دید قواعد زبانی، نام Literal Operator نیز در گروه Contextهایی قرار می‌گیرد که String Literal در آن‌ها ارزیابی نمی‌شود.

توجه کنید که در این کاربرد، برخلاف بعضی Contextهای دیگر، قواعد مخصوصی برای شکل رشته وجود دارد و Literal Operator Name باید از Ordinary String Literal استفاده کند.

### **استفاده در Deleted Function Message**

یکی از کاربردهای جدید این قابلیت در ++C26، امکان ارائه پیام متنی برای یک Deleted Function است.

```cpp
void process(int) = delete("Use process(double) instead");

void process(double);
```

در این مثال، فراخوانی `process(int)` مجاز نیست و پیام مشخصی برای توضیح دلیل حذف این Overload در اختیار کامپایلر قرار می‌گیرد.

این قابلیت با P2573R2 با عنوان *Delete Should Know Why* استاندارد شده است و پیام آن نیز در گروه Unevaluated Strings قرار می‌گیرد.

این ویژگی برای طراحی APIها، کتابخانه‌ها و Interfaceهای عمومی مفید است؛ زیرا به‌جای یک Diagnostic عمومی، می‌توان دلیل حذف یک Function را مشخص کرد.

## **قواعد نحوی و محدودیت‌های Unevaluated Strings**

### **محدودیت Encoding Prefix**

یکی از مهم‌ترین تغییراتی که P2361R6 مشخص می‌کند، ممنوعیت استفاده از Encoding Prefix در Unevaluated Strings است.

در String Literalهای معمولی می‌توان از Prefixهای مختلف استفاده کرد:

```cpp
const char* narrow = "Hello";
const wchar_t* wide = L"Hello";
const char8_t* utf8 = u8"Hello";
const char16_t* utf16 = u"Hello";
const char32_t* utf32 = U"Hello";
```

هرکدام از این Prefixها نوع و Encoding مربوط به String Literal را مشخص می‌کنند.

اما در Unevaluated Strings، چنین Encodingای موضوعیت ندارد؛ زیرا قرار نیست رشته به‌عنوان یک آرایه کاراکتری با Encoding مشخص مورد استفاده قرار بگیرد.

بنابراین، در ++C26 فقط Ordinary String Literal مجاز است.

نمونه‌های زیر را بررسی کنید:

```cpp
static_assert(true, "Valid message");

[[deprecated("Use the new API")]]
void oldFunction();

// Invalid: Encoding prefixes are not allowed.
static_assert(true, L"Wide string");

// Invalid: Encoding prefixes are not allowed.
static_assert(true, u8"UTF-8 string");

// Invalid: Encoding prefixes are not allowed.
static_assert(true, u"UTF-16 string");

// Invalid: Encoding prefixes are not allowed.
static_assert(true, U"UTF-32 string");
```

نکته مهم این است که Ordinary String Literal لزوماً به معنای ASCII بودن محتوای رشته نیست. این رشته می‌تواند شامل کاراکترهای Unicode نیز باشد؛ فقط نباید Encoding Prefix داشته باشد.

### **رفتار Escape Sequenceها**

در Unevaluated Strings، تمام Escape Sequenceها مجاز نیستند.

استاندارد ++C26 بین سه گروه مهم از Escape Sequenceها تمایز قائل می‌شود:

- Simple Escape Sequence
- Numeric Escape Sequence
- Conditional Escape Sequence

قواعد پردازش این سه گروه متفاوت است.

#### **پردازش Simple Escape Sequence**

در Unevaluated Strings، هر Simple Escape Sequence با عضو متناظر خود در Translation Character Set جایگزین می‌شود.

برای مثال:

```cpp
static_assert(true, "Line 1\nLine 2");

[[deprecated("Use \"newFunction\" instead")]]
void oldFunction();
```

در مثال اول، `\n` به کاراکتر Newline متناظر تبدیل می‌شود.

در مثال دوم، `\"` نشان‌دهنده یک Double Quote است.

چند نمونه از Simple Escape Sequenceهای مجاز:

| Escape Sequence | مفهوم           |
| --------------- | --------------- |
| `\n`            | Newline         |
| `\t`            | Horizontal Tab  |
| `\r`            | Carriage Return |
| `\\`            | Backslash       |
| `\"`            | Double Quote    |
| `\'`            | Single Quote    |
| `\a`            | Alert           |
| `\b`            | Backspace       |
| `\f`            | Form Feed       |
| `\v`            | Vertical Tab    |
| `\?`            | Question Mark   |

توجه کنید که این جایگزینی به معنای تبدیل رشته به یک Runtime Character Array نیست؛ بلکه قواعد زبانی مربوط به تفسیر محتوای Unevaluated String را مشخص می‌کند.

#### **محدودیت Numeric Escape Sequence**

استفاده از Numeric Escape Sequence در Unevaluated Strings مجاز نیست.

Numeric Escape Sequenceها معمولاً برای مشخص کردن مقدار یک کاراکتر با استفاده از مقدار عددی آن استفاده می‌شوند.

برای مثال:

```cpp
// Invalid: Octal escape sequence.
static_assert(true, "Message \101");

// Invalid: Hexadecimal escape sequence.
static_assert(true, "Message \x41");

// Invalid: Null character escape.
static_assert(true, "Message \0");
```

دلیل این محدودیت به ماهیت Unevaluated Strings برمی‌گردد.

در یک String Literal معمولی، Numeric Escape Sequence می‌تواند یک Code Unit با مقدار عددی مشخص تولید کند. اما در Unevaluated Strings قرار نیست یک دنباله از Code Unitهای مربوط به یک Encoding خاص ساخته شود.

به همین دلیل، استاندارد استفاده از این Escape Sequenceها را ممنوع کرده است.

نکته قابل توجه این است که `\0` نیز در این دسته قرار می‌گیرد و نباید آن را با Simple Escape Sequenceها اشتباه گرفت.

#### **محدودیت Conditional Escape Sequence**

گروه دیگری از Escape Sequenceها با عنوان Conditional Escape Sequence شناخته می‌شوند.

این Escape Sequenceها رفتار مشخص و یکسانی در تمام Implementationها ندارند و پشتیبانی از آن‌ها می‌تواند وابسته به Compiler باشد.

استفاده از Conditional Escape Sequence در Unevaluated Strings نیز باعث Ill-formed شدن برنامه می‌شود.

```cpp
// Invalid: Conditional escape sequence.
static_assert(true, "Message \q");
```

بنابراین، برخلاف String Literalهای معمولی که بعضی Escape Sequenceهای ناشناخته ممکن است تحت قواعد مربوط به Conditional Escape Sequence بررسی شوند، در Unevaluated Strings نمی‌توان به چنین رفتاری تکیه کرد.

### **پردازش Universal Character Name**

علاوه بر Escape Sequenceها، استفاده از Universal Character Name یا UCN نیز در Unevaluated Strings مجاز است.

UCN روشی برای نمایش یک Unicode Code Point با استفاده از Syntax مخصوص زبان ++C است.

دو شکل متداول آن عبارت‌اند از:

- `\uXXXX` برای نمایش یک Unicode Code Point با چهار رقم Hexadecimal
- `\UXXXXXXXX` برای نمایش یک Unicode Code Point با هشت رقم Hexadecimal

برای مثال:

```cpp
static_assert(true, "Copyright \u00A9");

[[deprecated("Use \u03BB instead")]]
void oldFunction();
```

در این مثال‌ها، UCNها به اعضای متناظر خود در Translation Character Set تبدیل می‌شوند.

این ویژگی به برنامه‌نویس اجازه می‌دهد کاراکترهای Unicode را بدون وابستگی به نحوه ذخیره‌سازی مستقیم آن‌ها در فایل Source Code مشخص کند.

توجه کنید که UCN با Numeric Escape Sequence متفاوت است:

```cpp
// Valid: Universal character name.
static_assert(true, "\u0041");

// Invalid: Numeric hexadecimal escape.
static_assert(true, "\x41");
```

با وجود اینکه هر دو مثال در نهایت می‌توانند به یک کاراکتر قابل مشاهده اشاره کنند، از نظر Grammar زبان ++C یکسان نیستند.

### **بررسی Raw String Literal**

Raw String Literalها نیز می‌توانند برای نمایش متن‌هایی که شامل Backslash و کاراکترهای خاص هستند مفید باشند.

برای مثال:

```cpp
static_assert(true, R"(Path: C:\Users\Developer)");
```

در Raw String Literal، Escape Sequenceها مانند String Literal معمولی پردازش نمی‌شوند.

بنابراین، عبارت `\U` در محتوای Raw String به‌عنوان شروع یک Universal Character Name تفسیر نمی‌شود.

این موضوع در نوشتن پیام‌هایی که شامل مسیر فایل، Regular Expression یا متن‌های دارای Backslash هستند اهمیت دارد.

البته Raw String Literal همچنان باید تمام محدودیت‌های مربوط به Unevaluated Strings را رعایت کند؛ از جمله اینکه نباید Encoding Prefix داشته باشد.

### **قوانین Concatenation**

در ++C، چند String Literal مجاور می‌توانند در Translation Phase 6 با یکدیگر Concatenate شوند.

برای مثال:

```cpp
const char* message = "Hello " "World";
```

این دو String Literal در نهایت به یک String Literal تبدیل می‌شوند.

در Contextهای Unevaluated Strings نیز باید به این موضوع توجه داشت که Concatenation یک مرحله از Translation است و پیش از Parsing نهایی Syntax انجام می‌شود.

برای مثال:

```cpp
static_assert(true, "First part "
                    "Second part");
```

این Syntax از Ordinary String Literalهای مجاور استفاده می‌کند.

اما نباید تصور کرد که Unevaluated بودن رشته، محدودیت‌های عمومی Concatenation را از بین می‌برد.

برای نمونه، ترکیب Encoding Prefixهای مختلف در String Literalهای مجاور همچنان تابع قواعد استاندارد مربوط به Concatenation است.

### **تأثیر Preprocessing و Macro Expansion**

Unevaluated Strings در تمام موارد مستقیماً در Source Code نوشته نمی‌شوند. گاهی Preprocessor می‌تواند رشته موردنیاز را تولید کند.

برای مثال:

```cpp
#define MESSAGE "Generated diagnostic message"

static_assert(true, MESSAGE);
```

در این مثال، Macro پیش از Parsing نهایی گسترش پیدا می‌کند و String Literal حاصل در Context مربوط به `static_assert` قرار می‌گیرد.

بنابراین، قواعد Unevaluated Strings باید درباره نتیجه Preprocessing نیز رعایت شوند.

این مسئله هنگام استفاده از Macroهایی که برای تولید پیام‌های Diagnostic، Attributeها یا سایر Contextهای مشابه طراحی شده‌اند اهمیت دارد.

## **ارتباط با Translation Phases**

### **جایگاه Unevaluated Strings در مراحل ترجمه**

برای درک بهتر این قابلیت، باید تفاوت بین Translation Phaseهای مربوط به پردازش رشته‌ها را بشناسیم.

در مدل ترجمه ++C، String Literalها در مراحل مشخصی پردازش می‌شوند.

به‌طور خلاصه:

- **Phase 1:** کاراکترهای Source File مطابق قواعد مربوط به Source Character Set پردازش می‌شوند.
- **Phase 2:** Line Splicing انجام می‌شود.
- **Phase 3:** Tokenization و حذف Comments انجام می‌شود.
- **Phase 4:** Preprocessing Directives و Macro Expansion پردازش می‌شوند.
- **Phase 5:** عملیات مربوط به تبدیل و پردازش Escape Sequenceها و کاراکترهای String Literal انجام می‌شود.
- **Phase 6:** String Literalهای مجاور با یکدیگر Concatenate می‌شوند.
- **Phase 7:** Translation Unit مطابق قواعد Syntax و Semantic زبان تحلیل می‌شود.

نکته مهم در طراحی P2361R6 این است که String Literalهای معمولی و Unevaluated Strings در نهایت کاربرد متفاوتی دارند، هرچند در مراحل اولیه ترجمه با یکدیگر ارتباط دارند.

### **تفاوت Encoding در String Literalهای معمولی و Unevaluated Strings**

در String Literal معمولی، کامپایلر باید محتوای رشته را مطابق Encoding مربوط به Literal و قواعد استاندارد پردازش کند.

اما در Unevaluated Strings، چنین تبدیلی هدف نیست.

به همین دلیل، کاراکترهای رشته در این Contextها باید به‌گونه‌ای حفظ و تفسیر شوند که وابستگی غیرضروری به Execution Encoding ایجاد نشود.

این موضوع به‌خصوص در محیط‌هایی اهمیت دارد که Source Character Set و Execution Character Set یکسان نیستند.

برای مثال، فرض کنید یک پروژه شامل پیام Diagnostic زیر باشد:

```cpp
static_assert(true, "خطای پیکربندی");
```

وجود کاراکترهای فارسی در این رشته نباید به این معنا باشد که کامپایلر مجبور است آن‌ها را به Code Unitهای یک Narrow Execution Encoding تبدیل کند.

این یکی از دلایل اصلی معرفی قواعد مشخص Unevaluated Strings است.

### **تفاوت Translation Character Set و Execution Encoding**

برای درک دقیق‌تر این موضوع، باید دو مفهوم را از یکدیگر جدا کنیم.

**Translation Character Set** مجموعه کاراکترهایی است که در فرایند ترجمه زبان مورد استفاده قرار می‌گیرند.

در مقابل، **Execution Encoding** مشخص می‌کند که کاراکترهای مربوط به String Literalهای معمولی چگونه در محیط اجرای برنامه نمایش داده شوند.

در Unevaluated Strings، هدف این نیست که متن به یک دنباله از Code Unitهای Execution Encoding تبدیل شود.

در عوض، Universal Character Nameها و Simple Escape Sequenceها مطابق قواعد مشخص‌شده به اعضای Translation Character Set نگاشت می‌شوند.

این تفاوت باعث می‌شود کامپایلر بتواند متن Diagnostic را مستقل از Encoding مورد استفاده برای داده‌های Runtime مدیریت کند.

## **سایر امکانات زبانی مرتبط**

### **استفاده در Inline Assembly**

در ++C، امکان استفاده از Inline Assembly از طریق `asm` وجود دارد.

```cpp
asm("nop");
```

در این مثال، رشته `"nop"` به‌عنوان متن موردنیاز برای Assembly مورد استفاده قرار می‌گیرد.

این رشته برای مقداردهی اولیه یک Character Array نیست و کامپایلر آن را برای پردازش مربوط به Assembly مصرف می‌کند.

نکته مهم این است که Inline Assembly در ++C یک قابلیت Conditionally-supported است و Syntax و معنای دقیق آن به Implementation وابسته است.

بنابراین، نباید فرض کرد که Syntax مربوط به `asm` در تمام Compilerها و Platformها یکسان است.

### **استفاده در Preprocessor Directiveها**

برخی از Preprocessing Constructها نیز رشته‌هایی دریافت می‌کنند که برای پردازش در زمان کامپایل استفاده می‌شوند.

دو نمونه مهم عبارت‌اند از `_Pragma` و `#line`.

برای مثال:

```cpp
_Pragma("GCC diagnostic push")

#line 100 "generated_file.cpp"
```

در مثال اول، `_Pragma` یک رشته دریافت می‌کند که محتوای آن به‌عنوان Pragma توسط Compiler پردازش می‌شود.

در مثال دوم، `#line` برای تغییر اطلاعات مربوط به شماره خط و نام فایل مورد استفاده در Diagnosticها استفاده شده است.

این موارد نیز از جمله Contextهایی هستند که در انگیزه و طراحی P2361R6 مورد توجه قرار گرفته‌اند.

البته باید بین Grammar مربوط به Unevaluated Strings و قواعد اختصاصی Preprocessor تفاوت قائل شد؛ تمام رشته‌هایی که در Preprocessing استفاده می‌شوند الزاماً از یک Grammar مشترک پیروی نمی‌کنند.

### **تفاوت Attributeهای استاندارد و Compiler-specific**

در کنار Attributeهای استاندارد مانند `[[deprecated]]` و `[[nodiscard]]`، Compilerها ممکن است Attributeهای اختصاصی خود را نیز ارائه کنند.

برای مثال:

```cpp
[[gnu::deprecated("Use the replacement API")]]
void oldFunction();
```

این Attribute به GCC و سایر Compilerهای سازگار با GNU Attributes مربوط است.

P2361R6 در توضیحات و پیاده‌سازی خود به Attributeهای Compiler-specific نیز توجه دارد.

با این حال، پشتیبانی از Attributeهای اختصاصی و جزئیات آن‌ها همچنان به Compiler مربوط وابسته است.

بنابراین، استانداردسازی Unevaluated Strings به معنای استاندارد شدن تمام Attributeهای اختصاصی Compilerها نیست.

## **مثال‌های کاربردی و بررسی خطاها**

### **مثال استفاده صحیح از Escape Sequenceها**

```cpp
[[deprecated("Use \"newFunction\" instead.\n"
             "The old API will be removed.")]]
void oldFunction();
```

در این مثال:

- استفاده از Ordinary String Literal مجاز است.
- استفاده از `\"` مجاز است.
- استفاده از `\n` مجاز است.
- Concatenation رشته‌های مجاور نیز طبق قواعد Translation انجام می‌شود.

### **مثال استفاده از Unicode**

```cpp
static_assert(true, "Unicode: \u03BB \u03A9");

[[deprecated("Copyright \u00A9 2026")]]
void oldFunction();
```

در این مثال، از UCN برای نمایش کاراکترهای Unicode استفاده شده است.

این روش برای جلوگیری از وابستگی به Encoding فایل Source Code می‌تواند مفید باشد.

### **مثال‌های نامعتبر**

در جدول زیر چند نمونه از مواردی که در ++C26 مجاز نیستند مشاهده می‌کنید.

| کد                                    | دلیل نامعتبر بودن              |
| ------------------------------------- | ------------------------------ |
| `static_assert(true, L"Message");`    | استفاده از Wide Prefix         |
| `static_assert(true, u8"Message");`   | استفاده از UTF-8 Prefix        |
| `static_assert(true, u"Message");`    | استفاده از UTF-16 Prefix       |
| `static_assert(true, U"Message");`    | استفاده از UTF-32 Prefix       |
| `static_assert(true, "Value: \x41");` | استفاده از Hexadecimal Escape  |
| `static_assert(true, "Value: \101");` | استفاده از Octal Escape        |
| `static_assert(true, "Value: \0");`   | استفاده از Null Numeric Escape |
| `static_assert(true, "Value: \q");`   | استفاده از Conditional Escape  |

توجه کنید که این محدودیت‌ها مربوط به Contextهای Unevaluated Strings هستند و نباید آن‌ها را به String Literalهای معمولی تعمیم داد.

برای مثال، کد زیر کاملاً معتبر است:

```cpp
const char* message = "Value: \x41";
```

زیرا در اینجا رشته برای مقداردهی اولیه یک Character Pointer استفاده شده و یک String Literal معمولی است.

## **مهاجرت از Compiler Extensionها**

### **چرا مهاجرت اهمیت دارد؟**

پیش از مشخص شدن قواعد Unevaluated Strings، بعضی Compilerها رفتارهای متفاوتی برای رشته‌های مورد استفاده در Diagnosticها و Attributeها داشتند.

برای مثال، ممکن بود یک Compiler استفاده از Encoding Prefix را در یک Context خاص قبول کند، در حالی که Compiler دیگری همان کد را رد کند یا رفتاری متفاوت داشته باشد.

P2361R6 با مشخص کردن Grammar و محدودیت‌های این رشته‌ها، تلاش می‌کند چنین اختلاف‌هایی را کاهش دهد.

اگر یک کتابخانه عمومی یا یک Codebase بزرگ دارید، بهتر است Contextهای زیر را بررسی کنید:

- پیام‌های `static_assert`
- پیام‌های `[[deprecated]]`
- پیام‌های `[[nodiscard]]`
- Language Linkage Specificationها
- Literal Operator Nameها
- Inline Assembly
- Preprocessor Constructهای مرتبط

### **پیشنهادهای عملی برای مهاجرت**

**اول: حذف Encoding Prefixهای غیرضروری**

اگر در یک Diagnostic Message از `L`، `u8`، `u` یا `U` استفاده شده است، آن را به Ordinary String Literal تبدیل کنید.

```cpp
// Before
static_assert(true, u8"Invalid configuration");

// After
static_assert(true, "Invalid configuration");
```

**دوم: جایگزینی Numeric Escape Sequenceها**

اگر در پیام‌های Diagnostic از Numeric Escape Sequence استفاده شده است، آن را با یک UCN یا کاراکتر مناسب جایگزین کنید.

```cpp
// Before
static_assert(true, "Character: \x41");

// After
static_assert(true, "Character: \u0041");
```

**سوم: بررسی Macroهای تولیدکننده رشته**

اگر Macroهایی دارید که پیام‌های Diagnostic را تولید می‌کنند، مطمئن شوید خروجی نهایی آن‌ها با محدودیت‌های Unevaluated Strings سازگار است.

**چهارم: بررسی Attributeهای اختصاصی**

اگر پروژه از Attributeهای Compiler-specific استفاده می‌کند، رفتار آن‌ها را در نسخه‌های جدید Compiler بررسی کنید.

این موضوع به‌خصوص برای کتابخانه‌هایی که از GCC، Clang و MSVC پشتیبانی می‌کنند اهمیت دارد.

## **وضعیت پشتیبانی Compilerها**

### **بررسی وضعیت پیاده‌سازی P2361R6**

پشتیبانی از Unevaluated Strings در Compilerهای مختلف به‌تدریج اضافه شده است.

بر اساس جدول Compiler Support در cppreference، وضعیت ثبت‌شده برای این قابلیت به شکل زیر است:

| Compiler | نسخه                                 |
| -------- | ------------------------------------ |
| GCC      | 14                                   |
| Clang    | 17 به‌صورت Partial و 18 به‌صورت کامل |
| EDG eccp | 16.0.0                               |

برای MSVC در جدول مورد بررسی، نسخه مشخصی برای این قابلیت ثبت نشده است.

منبع وضعیت پشتیبانی: [cppreference – Compiler Support for C++26](https://cppreference.sh.karlosoft.com/en/cpp/compiler_support/26.html?utm_source=chatgpt.com).

نکته مهم این است که صرفاً استفاده از `-std=c++26` یا `/std:c++latest` تضمین نمی‌کند که تمام جزئیات این قابلیت در Compiler مورد استفاده پیاده‌سازی شده باشند.

همچنین، بعضی Compilerها ممکن است تغییرات مربوط به این Proposal را به‌صورت Defect Report یا حتی در حالت‌های استاندارد قدیمی‌تر نیز اعمال کنند.

برای مثال، مستندات Clang 18.1.6 به پیاده‌سازی P2361R6 و اعمال تغییرات مربوط به Attributeها اشاره می‌کنند.

منبع: [Clang 18.1.6 Release Notes](https://releases.llvm.org/18.1.6/tools/clang/docs/ReleaseNotes.html?utm_source=chatgpt.com).

### **نکته مهم درباره نسخه استاندارد**

در بررسی تاریخچه P2361R6 باید بین تاریخ انتخاب Proposal و نسخه استانداردی که قواعد نهایی در آن اعمال شده‌اند تفاوت قائل شد.

نسخه R6 در فوریه ۲۰۲۳ انتخاب شد؛ اما این تاریخ به‌تنهایی به معنای قرار گرفتن قواعد نهایی آن در ++C23 نیست.

در مستندات فعلی cppreference، محدودیت‌های نهایی مربوط به Unevaluated Strings با عنوان Since C++26 مشخص شده‌اند.

بنابراین، برای بررسی سازگاری کد باید به قواعد استاندارد و وضعیت واقعی پیاده‌سازی Compiler توجه کرد، نه صرفاً تاریخ انتشار Proposal.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://wg21.org\&sz=32)

Unevaluated strings+3



## **ارتباط با سایر Proposalها و Defect Reportها**

### **بررسی P2361R6**

مقاله [P2361R6 – Unevaluated Strings](https://wg21.org/mailing/2023-02/p2361r6/?utm_source=chatgpt.com) توسط Corentin Jabot و Aaron Ballman تهیه شده است.

هدف اصلی این Proposal مشخص کردن نحوه برخورد Compiler با String Literalهایی است که در Contextهای خاص برای Diagnostic، Preprocessing و سایر عملیات زمان کامپایل استفاده می‌شوند.

از مهم‌ترین تغییرات آن می‌توان به موارد زیر اشاره کرد:

- معرفی مفهوم Unevaluated Strings در قواعد زبان.
- ممنوعیت Encoding Prefixها.
- مشخص کردن رفتار Universal Character Nameها.
- مشخص کردن رفتار Simple Escape Sequenceها.
- ممنوعیت Numeric Escape Sequenceها و Conditional Escape Sequenceها.
- تفکیک Encoding مربوط به Runtime String Literalها از رشته‌های مورد استفاده در Diagnosticها.

### **ارتباط با P2573R2**

Proposal دیگری با عنوان [P2573R2 – Delete Should Know Why](https://wg21.link/P2573R2?utm_source=chatgpt.com) امکان ارائه پیام برای Deleted Function را معرفی می‌کند.

برای مثال:

```cpp
void process(int) = delete("Use process(double) instead");
```

این قابلیت از امکانات ++C26 است.

نکته مهم این است که P2573R2 خود Proposal مربوط به Deleted Function Message است و P2361R6 قواعد مربوط به Unevaluated Strings را مشخص می‌کند.

این دو Proposal از نظر کاربرد با یکدیگر ارتباط دارند، اما یک قابلیت استانداردسازی واحد نیستند.

## **اشتباهات رایج و نکات طراحی**

### **اشتباه گرفتن Unevaluated String با Compile-time Expression**

Unevaluated String یک Expression نیست.

برای مثال:

```cpp
static_assert(true, "Everything is fine");
```

رشته `"Everything is fine"` یک Constant Expression یا یک Runtime Value نیست.

این رشته صرفاً در Grammar مربوط به `static_assert` قرار گرفته و برای Diagnostic مورد استفاده قرار می‌گیرد.

بنابراین، نباید آن را با قابلیت‌هایی مانند `constexpr`، `consteval` یا Compile-time String Processing یکسان دانست.

### **تصور اینکه تمام String Literalها ارزیابی می‌شوند**

وجود Double Quote به‌تنهایی به این معنا نیست که رشته حتماً به یک Runtime Character Array تبدیل خواهد شد.

Context استفاده از String Literal در تعیین نحوه تفسیر آن اهمیت اساسی دارد.

به همین دلیل، یک رشته در یک Context ممکن است به‌عنوان داده Runtime استفاده شود و در Context دیگری صرفاً بخشی از Syntax یا اطلاعات موردنیاز Compiler باشد.

### **تصور اینکه Unevaluated Strings هیچ پردازشی ندارند**

عبارت Unevaluated به این معنا نیست که کامپایلر رشته را کاملاً نادیده می‌گیرد.

کامپایلر همچنان باید:

- Syntax رشته را بررسی کند.
- محدودیت Encoding Prefix را اعمال کند.
- Escape Sequenceهای مجاز را پردازش کند.
- Escape Sequenceهای غیرمجاز را تشخیص دهد.
- متن موردنیاز برای Diagnostic یا سایر Contextها را مدیریت کند.

بنابراین، Unevaluated بودن به معنای عدم پردازش نیست؛ بلکه به معنای عدم ارزیابی رشته به‌عنوان یک String Literal معمولی است.

### **استفاده از این قابلیت برای مدیریت Runtime Stringها**

Unevaluated Strings جایگزینی برای `std::string`، `std::string_view` یا String Literalهای معمولی نیستند.

اگر هدف ذخیره، انتقال، پردازش یا نمایش رشته در زمان اجرای برنامه است، باید از مکانیزم‌های معمول String در ++C استفاده کنید.

این قابلیت صرفاً برای Contextهایی است که Grammar زبان آن‌ها را به‌عنوان Unevaluated String تعریف کرده است.

## **جمع‌بندی**

قابلیت Unevaluated Strings یکی از تغییرات مهم در نحوه برخورد ++C با String Literalها در Contextهای خاص است.

پیش از مشخص شدن این قواعد، تفاوت بین رشته‌های مورد استفاده در Diagnosticها و رشته‌های معمولی از نظر Encoding و Escape Sequenceها به‌اندازه کافی روشن نبود.

P2361R6 این تفاوت را به‌صورت صریح در Language Specification تعریف می‌کند.

مهم‌ترین نکاتی که باید به خاطر داشته باشید عبارت‌اند از:

- Unevaluated Strings مقدار Runtime نیستند و به‌عنوان Expression معمولی ارزیابی نمی‌شوند.
- این رشته‌ها در Contextهایی مانند `static_assert`، `[[deprecated]]`، `[[nodiscard]]` و Language Linkage استفاده می‌شوند.
- در ++C26 استفاده از Encoding Prefix در این Contextها مجاز نیست.
- Simple Escape Sequenceها و Universal Character Nameها مطابق Translation Character Set پردازش می‌شوند.
- Numeric Escape Sequenceها و Conditional Escape Sequenceها مجاز نیستند.
- Raw String Literalهای بدون Prefix نیز می‌توانند در این Contextها استفاده شوند.
- این قابلیت برای مدیریت بهتر Diagnosticها و کاهش وابستگی به Execution Encoding طراحی شده است.

در نهایت، مهم‌ترین نکته طراحی این ویژگی آن است که **یک String Literal همیشه به معنای تولید یک Runtime String نیست؛ بلکه Context استفاده از آن تعیین می‌کند که زبان ++C چگونه باید آن را تفسیر کند.**

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>