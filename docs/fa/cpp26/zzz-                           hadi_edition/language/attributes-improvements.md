<div align="center">

[🇺🇸 English](../../en/cpp26/attributes-improvements.md) | [🇮🇷 فارسی](./attributes-improvements.md)

</div>

---

# بهبودهای Attributeها در ++C26

## مقدمه

قابلیت‌های `Attributes` از ++C11 به زبان ++C اضافه شدند تا امکان ارائه اطلاعات تکمیلی درباره declarationها، statementها و سایر constructهای زبان را بدون نیاز به معرفی keywordهای جدید فراهم کنند.

این اطلاعات می‌توانند برای تولید diagnostic، کنترل warningها، انجام optimization یا بیان محدودیت‌ها و فرض‌های برنامه‌نویس استفاده شوند.

برای مثال، Attributeهای استاندارد زیر از نسخه‌های قبلی زبان در دسترس بوده‌اند:

```cpp
[[nodiscard]]
[[maybe_unused]]
[[deprecated]]
[[fallthrough]]
[[likely]]
[[unlikely]]
[[no_unique_address]]
[[noreturn]]
```

با وجود سادگی ظاهری این syntax، نحوه تفسیر، اعتبارسنجی و پشتیبانی از Attributeها در compilerهای مختلف همیشه کاملاً یکسان نبوده است.

در ++C26، دو موضوع مهم در این حوزه مورد توجه قرار گرفته‌اند:

- امکان اعمال Attribute مستقل روی هر عنصر یک `Structured Binding`.
- شفاف‌تر شدن قواعد مربوط به Attributeهای استاندارد، به‌خصوص تفاوت میان نادیده‌گرفتن syntax و نادیده‌گرفتن semantics آن‌ها.

این مباحث با دو پیشنهاد مهم WG21 یعنی `P0609R3` و `P2552R3` ارتباط دارند.

این دو پیشنهاد از نظر دامنه و وضعیت استانداردسازی یکسان نیستند. پیشنهاد `P0609R3` تغییر مستقیمی در syntax مربوط به Structured Binding ارائه می‌کند. در مقابل، `P2552R3` اصول طراحی و تفسیر Attributeهای استاندارد را بررسی می‌کند؛ همچنین توضیح می‌دهد که بخشی از ابهامات مورد بحث آن از طریق Core Issueهای مربوط به ++C23 برطرف شده‌اند.

## آشنایی با ساختار Attributeها

### مفهوم Attribute در ++C

در ++C، یک Attribute اطلاعات تکمیلی درباره یک language construct ارائه می‌کند.

ساختار عمومی آن به شکل زیر است:

```cpp
[[attribute_name]]
```

همچنین می‌توان از Attributeهایی با argument استفاده کرد:

```cpp
[[deprecated("Use another function instead")]]
void oldFunction();
```

برای جلوگیری از تداخل نام‌ها نیز امکان استفاده از namespace در Attributeها وجود دارد:

```cpp
[[vendor::attribute_name]]
```

در این ساختار، `vendor` یک attribute namespace و `attribute_name` نام Attribute است.

Attributeها را نباید با keywordها یا featureهای مستقل زبان اشتباه گرفت. برای مثال، `alignas` با وجود شباهت ظاهری در syntax، یک alignment-specifier است و Attribute محسوب نمی‌شود.

### محل اعمال Attributeها

هر Attribute فقط در contextهایی معتبر است که استاندارد برای آن مشخص کرده است.

به این ویژگی اصطلاحاً `Appertainment` گفته می‌شود.

برای مثال، Attribute زیر روی یک function اعمال می‌شود:

```cpp
[[nodiscard]]
int calculateResult();
```

در مقابل، Attribute زیر برای یک variable استفاده شده است:

```cpp
[[maybe_unused]]
int unusedValue = 42;
```

همچنین بعضی Attributeها روی statementها اعمال می‌شوند:

```cpp
void process(int value)
{
    switch (value)
    {
        case 1:
            prepare();
            [[fallthrough]];

        case 2:
            execute();
            break;
    }
}
```

در این مثال، `[[fallthrough]]` روی یک null statement قرار گرفته است و به compiler اعلام می‌کند که عبور از یک `case` به `case` بعدی عمدی است.

بنابراین، معتبر بودن یک Attribute صرفاً به شناخته‌شدن نام آن محدود نمی‌شود. محل استفاده، argumentهای مجاز و سایر محدودیت‌های تعریف‌شده برای آن نیز اهمیت دارند.

### تفاوت Attributeهای استاندارد و Vendor-specific

از نظر منبع تعریف، دو گروه مهم از Attributeها وجود دارند.

**Attributeهای استاندارد**

این گروه در استاندارد زبان تعریف شده‌اند و نام، syntax و قواعد کاربرد آن‌ها توسط WG21 مشخص می‌شود.

برای مثال:

```cpp
[[nodiscard]]
[[maybe_unused]]
[[deprecated]]
```

**Attributeهای اختصاصی compiler**

این گروه توسط compiler vendorها معرفی می‌شوند و معمولاً برای قابلیت‌های خاص همان implementation کاربرد دارند.

برای مثال:

```cpp
[[gnu::unused]]
[[clang::annotate("thread_safe")]]
[[msvc::no_unique_address]]
```

این Attributeها بخشی از مجموعه Attributeهای استاندارد زبان نیستند و رفتار آن‌ها ممکن است بین compilerهای مختلف متفاوت باشد.

استفاده از namespace در Attributeهای اختصاصی به کاهش احتمال برخورد نام‌ها با Attributeهای استاندارد کمک می‌کند.

## بررسی مفهوم Ignorability در Attributeها

### مفهوم Ignorability چیست؟

یکی از ویژگی‌های مهم طراحی Attributeها این است که اثر آن‌ها تا حد زیادی optional باشد.

به این معنا که compiler بتواند اثر مشخص‌شده توسط یک Attribute را اعمال نکند، بدون اینکه الزاماً برنامه از نظر استاندارد نامعتبر شود.

با این حال، عبارت `Ignorable Attribute` می‌تواند معانی متفاوتی داشته باشد.

پیشنهاد `P2552R3` این موضوع را از سه جنبه بررسی می‌کند:

- `Syntactic Ignorability`
- `Semantic Ignorability`
- رفتار `__has_cpp_attribute`

این تفکیک اهمیت زیادی دارد؛ زیرا نادیده‌گرفتن syntax یک Attribute با نادیده‌گرفتن اثر آن تفاوت اساسی دارد.

### مفهوم Syntactic Ignorability

منظور از `Syntactic Ignorability` این است که آیا compiler می‌تواند یک Attribute را بدون بررسی syntax آن نادیده بگیرد یا خیر.

فرض کنید compiler یک Attribute استاندارد را از نظر معنایی پشتیبانی نمی‌کند.

آیا می‌تواند argumentهای آن را اصلاً parse نکند و صرفاً از روی آن عبور کند؟

پاسخ مورد تأکید در `P2552R3` منفی است.

یک compiler باید syntax مربوط به Attributeهای استاندارد را بررسی کند؛ حتی اگر تصمیم بگیرد اثر معنایی آن‌ها را پیاده‌سازی نکند.

برای مثال، کد زیر معتبر نیست:

```cpp
[[nodiscard("Invalid argument", 42)]]
int calculate();
```

دلیل نامعتبر بودن آن این است که syntax مجاز برای argument مربوط به `nodiscard` با این شکل سازگار نیست.

همچنین محل اعمال Attribute نیز باید بررسی شود:

```cpp
void process()
{
    [[fallthrough]] int value = 10;
}
```

در این مثال، `fallthrough` در محل مناسبی استفاده نشده است.

بنابراین، حتی اگر compiler نتواند یا نخواهد اثر یک Attribute استاندارد را اجرا کند، نباید syntax نامعتبر آن را به‌عنوان یک Attribute قابل قبول تلقی کند.

این موضوع در Attributeهایی که argument آن‌ها شامل expression است اهمیت بیشتری دارد.

برای مثال، Attribute استاندارد `assume` در ++C23 به این شکل استفاده می‌شود:

```cpp
void calculate(int value)
{
    [[assume(value > 0)]];
}
```

اگر expression داخل این Attribute از نظر syntax نامعتبر باشد، compiler باید آن را تشخیص دهد.

در نتیجه، نادیده‌گرفتن اثر optimization مربوط به `assume` به معنای مجاز بودن نادیده‌گرفتن syntax expression آن نیست.

### مفهوم Semantic Ignorability

منظور از `Semantic Ignorability` این است که compiler تا چه اندازه می‌تواند اثر معنایی یک Attribute استاندارد را اعمال نکند.

نکته مهم این است که حذف یک Attribute همیشه به معنای یکسان ماندن رفتار observable برنامه نیست.

برای مثال، Attribute زیر را در نظر بگیرید:

```cpp
struct Empty
{
};

struct Data
{
    [[no_unique_address]] Empty object;
    int value;
};
```

استفاده از `[[no_unique_address]]` به compiler اجازه می‌دهد subobject مربوط به `object` را به‌صورت potentially-overlapping در نظر بگیرد.

در نتیجه، اندازه `Data` می‌تواند تحت تأثیر پیاده‌سازی این Attribute قرار بگیرد.

اگر compiler این Attribute را از نظر معنایی نادیده بگیرد، ممکن است اندازه ساختار متفاوت باشد.

بنابراین، نمی‌توان گفت حذف هر Attribute استاندارد الزاماً هیچ تغییری در رفتار observable برنامه ایجاد نمی‌کند.

قاعده دقیق‌تری که `P2552R3` مطرح می‌کند به این صورت است:

> اگر یک برنامه well-formed باشد، حذف تمام نمونه‌های یک Attribute استاندارد می‌تواند رفتار observable برنامه را تغییر دهد؛ اما فقط در صورتی که رفتار حاصل از حذف آن Attribute نیز یکی از رفتارهای مجاز برای برنامه اصلی باشد.

این قاعده تلاش می‌کند آزادی implementation را حفظ کند، بدون اینکه رفتارهای غیرمنطبق با استاندارد مجاز شوند.

### تفاوت Ignorability با یکسان بودن رفتار برنامه

برای درک بهتر این موضوع، Attribute زیر را بررسی کنید:

```cpp
[[noreturn]]
int terminate()
{
    return 0;
}
```

وجود `[[noreturn]]` به این معنا است که function نباید به‌صورت عادی بازگردد.

اگر function با وجود این Attribute مقدار بازگرداند، برنامه وارد محدوده `Undefined Behavior` می‌شود.

بنابراین، حذف Attribute می‌تواند وضعیت برنامه را تغییر دهد.

این موضوع با مفهوم Semantic Ignorability تناقض ندارد؛ زیرا رفتار برنامه در حضور Attribute، در این حالت، از قبل با محدودیت‌های مشخص‌شده توسط استاندارد سازگار نیست.

در نتیجه، Ignorability را نباید به‌معنای تضمین یکسان بودن کامل رفتار برنامه با و بدون Attribute تفسیر کرد.

### مفهوم ODR-use در Attributeها

یکی از نکات فنی مهم مطرح‌شده در `P2552R3` ارتباط میان parsing یک Attribute و مفهوم `ODR-use` است.

وقتی argument یک Attribute شامل expression باشد، بررسی آن می‌تواند باعث ODR-use شدن entityهای مورد استفاده در expression شود.

این موضوع ممکن است آثار دیگری مانند template instantiation یا lambda capture داشته باشد.

برای مثال:

```cpp
template <typename T>
struct Validator
{
    static_assert(sizeof(T) > 1);

    bool valid() const
    {
        return true;
    }
};

int main()
{
    [[assume(Validator<char>{}.valid())]];
}
```

در این مثال، بررسی expression داخل `assume` می‌تواند باعث instantiation شدن `Validator<char>` شود.

در نتیجه، `static_assert` ناموفق خواهد بود.

این اتفاق حتی در شرایطی اهمیت دارد که compiler اثر optimization مربوط به Attribute را پیاده‌سازی نکند.

بنابراین، دو موضوع باید از یکدیگر تفکیک شوند:

- بررسی syntax و الزامات زبانی Attribute.
- اعمال اثر معنایی و optimization موردنظر Attribute.

نادیده‌گرفتن مورد دوم الزاماً مجوز نادیده‌گرفتن مورد اول یا آثار ODR-use نیست.

### سه قاعده Ignorability در P2552R3

پیشنهاد `P2552R3` سه قاعده اصلی برای طراحی و تفسیر Attributeهای استاندارد مطرح می‌کند.

| قاعده | مفهوم |
|---|---|
| First Rule | Attribute استاندارد از نظر syntax قابل نادیده‌گرفتن نیست. |
| Second Rule | اثر معنایی Attribute می‌تواند optional باشد، اما رفتار حاصل باید همچنان با استاندارد سازگار باشد. |
| Third Rule | `__has_cpp_attribute` باید پشتیبانی واقعی از semantics را منعکس کند، نه صرفاً شناخت syntax را. |

این سه قاعده به‌ترتیب روی parsing، رفتار برنامه و feature detection تمرکز دارند.

**نکته مربوط به وضعیت استاندارد:** دو قاعده اول از طریق Core Issueهای `CWG2538` و `CWG2695` برای ++C23 پذیرفته شده‌اند. پیشنهاد `P2552R3` همچنین راهکاری برای قاعده سوم ارائه می‌کند؛ اما نباید متن پیشنهادی آن را بدون بررسی wording نهایی استاندارد، به‌عنوان یک الزام مستقل و قطعی ++C26 معرفی کرد.

### رفتار __has_cpp_attribute

پیش‌پردازنده ++C دارای یک feature-test operator به نام `__has_cpp_attribute` است.

این operator برای بررسی پشتیبانی compiler از یک Attribute استفاده می‌شود.

برای مثال:

```cpp
#if __has_cpp_attribute(nodiscard)
#define PROJECT_NODISCARD [[nodiscard]]
#else
#define PROJECT_NODISCARD
#endif
```

در این مثال، اگر compiler از Attribute موردنظر پشتیبانی کند، macro مربوطه به `[[nodiscard]]` تبدیل می‌شود.

نکته مهم مطرح‌شده در `P2552R3` این است که صرفاً parse کردن یک Attribute نباید با پشتیبانی واقعی از semantics آن یکسان تلقی شود.

برای مثال، ممکن است compiler نام یک Attribute استاندارد را بشناسد و syntax آن را بررسی کند، اما هیچ اثر مفیدی از آن را پیاده‌سازی نکند.

در چنین شرایطی، مقدار مثبت `__has_cpp_attribute` می‌تواند برنامه‌نویس را به اشتباه بیندازد؛ زیرا ممکن است تصور کند compiler واقعاً رفتار مورد انتظار را ارائه می‌دهد.

قاعده سوم پیشنهادی `P2552R3` بر این تمایز تأکید می‌کند: feature detection باید بیانگر پیاده‌سازی semantics اختیاری Attribute باشد، نه صرفاً توانایی شناخت و parse کردن آن.

با این حال، جزئیات مقدار بازگشتی این operator باید با wording نسخه نهایی استاندارد و مستندات compiler مورد استفاده بررسی شود. برای قابلیت‌های حیاتی، تنها به وجود `__has_cpp_attribute` اکتفا نکنید و رفتار واقعی compiler را نیز آزمایش کنید.

## بهبود Attributeها در Structured Binding

### معرفی Structured Binding

قابلیت `Structured Binding` در ++C17 معرفی شد و امکان استخراج چند مقدار از یک object را با syntax ساده فراهم کرد.

برای مثال:

```cpp
#include <tuple>

std::tuple<int, double, char> getData()
{
    return {42, 3.14, 'A'};
}

int main()
{
    auto [id, score, grade] = getData();
}
```

در این مثال، سه نام `id`، `score` و `grade` به عناصر متناظر object حاصل از `getData` متصل می‌شوند.

Structured Binding برای انواع مختلفی قابل استفاده است، از جمله:

- Arrayها
- انواع tuple-like مانند `std::tuple` و `std::pair`
- انواع class که شرایط لازم برای member-based structured binding را دارند

### محدودیت Attributeها پیش از ++C26

پیش از تغییر موردنظر، می‌توانستیم Attribute را در سطح declaration مربوط به Structured Binding قرار دهیم:

```cpp
[[maybe_unused]]
auto [id, score, grade] = getData();
```

اما Attribute در این محل به variable پنهانی مربوط به Structured Binding اعمال می‌شود، نه به‌صورت مستقل به هر یک از bindingها.

برای درک بهتر این موضوع باید با ساختار داخلی Structured Binding آشنا باشیم.

استاندارد برای یک Structured Binding، یک variable با نام یکتا و پنهان معرفی می‌کند که مقدار initializer را نگهداری می‌کند.

سپس شناسه‌های معرفی‌شده در declaration به اجزای متناظر آن متصل می‌شوند.

بنابراین، Attribute قرارگرفته در ابتدای declaration روی entity پنهان اعمال می‌شود.

این رفتار برای بعضی کاربردها مفید است؛ اما امکان اعمال Attribute مستقل روی هر binding را فراهم نمی‌کند.

### معرفی پیشنهاد P0609R3

پیشنهاد `P0609R3` با عنوان `Attributes for Structured Bindings` توسط Aaron Ballman ارائه شد.

هدف اصلی آن فراهم کردن امکان قرار دادن Attribute بعد از شناسه هر structured binding است.

انگیزه مهم این تغییر، پشتیبانی از Attributeهای اختصاصی compiler برای بهبود diagnostic و static analysis است.

برای مثال، بعضی compilerها Attributeهایی برای مشخص کردن وضعیت thread safety یا ویژگی‌های خاص یک variable ارائه می‌کنند.

پیش از این تغییر، اعمال چنین Attributeهایی روی یک binding مشخص در Structured Binding امکان‌پذیر نبود.

### Syntax جدید برای هر binding

با تغییر پیشنهادی، هر شناسه در فهرست Structured Binding می‌تواند یک `attribute-specifier-seq` مستقل داشته باشد.

ساختار کلی به این صورت است:

```cpp
auto [first, second [[vendor::attribute]], third] = getData();
```

در این مثال، Attribute فقط به binding با نام `second` مربوط است.

این تغییر به معنای اعمال Attribute روی کل Structured Binding نیست؛ بلکه محل اعمال آن را به سطح هر binding گسترش می‌دهد.

### تفاوت Attribute در سطح declaration و سطح binding

در ++C26 باید میان دو محل اعمال Attribute تمایز قائل شویم.

**Attribute در سطح declaration**

```cpp
[[maybe_unused]]
auto [id, score, grade] = getData();
```

این Attribute به variable پنهان مربوط به Structured Binding اعمال می‌شود.

**Attribute در سطح binding**

```cpp
auto [id, score [[maybe_unused]], grade] = getData();
```

در این حالت، Attribute به خود binding با نام `score` اعمال می‌شود.

این دو محل از نظر هدف و entity موردنظر متفاوت هستند.

بنابراین، اگر هدف مشخص کردن ویژگی یک binding خاص باشد، syntax جدید انتخاب مناسب‌تری است.

## کاربرد maybe_unused در Structured Binding

### پشتیبانی از Attribute استاندارد maybe_unused

یکی از نتایج مهم `P0609R3` گسترش محل‌های مجاز استفاده از `[[maybe_unused]]` است.

این Attribute می‌تواند روی هر structured binding به‌صورت مستقل اعمال شود.

برای مثال:

```cpp
#include <tuple>

std::tuple<int, int, int> getValues()
{
    return {10, 20, 30};
}

int main()
{
    auto [first, second [[maybe_unused]], third] = getValues();

    return first + third;
}
```

در این مثال، binding مربوط به `second` استفاده نشده است.

با اعمال `[[maybe_unused]]` روی آن، به compiler اعلام می‌کنیم که استفاده نشدن این binding عمدی است.

این کار می‌تواند از warning مربوط به unused variable جلوگیری کند.

### تفاوت با Attribute در سطح کل declaration

در نسخه‌های پیشین، می‌توانستیم چنین کدی بنویسیم:

```cpp
[[maybe_unused]]
auto [first, second, third] = getValues();
```

اما این Attribute به variable پنهان مربوط به Structured Binding اعمال می‌شد.

در نتیجه، هدف آن علامت‌گذاری مستقل یک عنصر مشخص نبود.

در نسخه جدید، می‌توانیم فقط binding موردنظر را مشخص کنیم:

```cpp
auto [first, second [[maybe_unused]], third] = getValues();
```

این روش از نظر خوانایی و دقت بهتر است؛ زیرا intent برنامه‌نویس را دقیق‌تر بیان می‌کند.

### کاربرد در range-based for

یکی از کاربردهای عملی این قابلیت، استفاده از Structured Binding در `range-based for` است.

برای مثال:

```cpp
#include <map>
#include <string>

int main()
{
    std::map<int, std::string> users{
        {1, "Alice"},
        {2, "Bob"}
    };

    for (const auto& [id, name [[maybe_unused]]] : users)
    {
        // Process only the identifier
        process(id);
    }
}
```

در این مثال، برنامه فقط از `id` استفاده می‌کند و binding مربوط به `name` عمداً بلااستفاده است.

با Attribute جدید می‌توانیم همین binding را مشخص کنیم، بدون اینکه کل declaration را به‌عنوان unused علامت‌گذاری کنیم.

### کاربرد در استخراج بخشی از نتیجه function

فرض کنید یک function چند مقدار مرتبط برمی‌گرداند، اما در یک context فقط بخشی از آن‌ها موردنیاز هستند.

```cpp
#include <tuple>

std::tuple<int, bool, double> inspect()
{
    return {100, true, 4.5};
}

void process()
{
    auto [count, status [[maybe_unused]], ratio] = inspect();

    use(count);
    use(ratio);
}
```

در این مثال، مقدار `status` برای این context موردنیاز نیست.

به‌جای حذف آن از ساختار بازگشتی یا استفاده از روش‌های غیرضروری، می‌توانیم intent خود را با Attribute بیان کنیم.

## بررسی Attributeهای مجاز برای Structured Binding

### محدودیت دامنه کاربرد Attributeها

نکته مهم در `P0609R3` این است که اضافه شدن امکان استفاده از Attribute روی هر binding به این معنا نیست که تمام Attributeهای استاندارد به‌صورت خودکار برای Structured Binding معتبر می‌شوند.

هر Attribute همچنان باید از نظر semantics و قواعد `Appertainment` برای entity موردنظر مناسب باشد.

پیشنهاد `P0609R3` در بررسی Attributeهای استاندارد موجود به این نتیجه رسید که `[[maybe_unused]]` واضح‌ترین کاربرد استاندارد را برای bindingها دارد.

برخی Attributeها مانند موارد زیر برای یک binding معنای مناسبی ندارند:

```cpp
[[noreturn]]
[[nodiscard]]
[[fallthrough]]
[[likely]]
[[unlikely]]
[[no_unique_address]]
[[assume]]
```

برای مثال، `[[noreturn]]` به function مربوط است، نه به یک binding که نقش نام یک جزء از object را دارد.

همچنین `[[no_unique_address]]` برای non-static data member تعریف شده است و نمی‌توان صرفاً به دلیل اضافه شدن syntax جدید، آن را به یک structured binding تعمیم داد.

بنابراین، syntax جدید امکان گسترش Attributeهای vendor-specific و Attributeهای مناسبی مانند `[[maybe_unused]]` را فراهم می‌کند، اما محدودیت‌های کاربرد هر Attribute همچنان برقرار هستند.

### استفاده از Vendor-specific Attributeها

یکی از انگیزه‌های اصلی `P0609R3` پشتیبانی از Attributeهای اختصاصی compiler است.

برای مثال، فرض کنید یک compiler از Attribute فرضی زیر برای static analysis استفاده می‌کند:

```cpp
auto [data, metadata [[vendor::nonstring]]] = getData();
```

در این مثال، Attribute به binding مربوط به `metadata` اعمال می‌شود.

این قابلیت می‌تواند در ابزارهای تحلیل ایستا، thread-safety analysis و بررسی قراردادهای دسترسی به داده مفید باشد.

با این حال، `vendor::nonstring` در این مثال صرفاً یک نمونه نمایشی از Attribute اختصاصی است و نباید آن را یک Attribute استاندارد یا قابل پشتیبانی توسط تمام compilerها در نظر گرفت.

## جزئیات نحوی و قواعد زبان

### ساختار attributed-identifier

پیشنهاد `P0609R3` برای بیان دقیق‌تر grammar، مفهوم `attributed-identifier` را معرفی می‌کند.

ساختار آن به‌صورت مفهومی چنین است:

```cpp
identifier attribute-specifier-seqopt
```

همچنین فهرست شناسه‌ها می‌تواند از چند `attributed-identifier` تشکیل شود.

در نتیجه، هر شناسه می‌تواند Attributeهای اختیاری خودش را داشته باشد.

نمونه زیر این ساختار را نشان می‌دهد:

```cpp
auto [
    first [[maybe_unused]],
    second,
    third [[vendor::annotation]]
] = getData();
```

در این مثال، `first` و `third` هر کدام Attribute مستقل دارند و `second` بدون Attribute تعریف شده است.

### حفظ Attribute در سطح declaration

تغییر جدید syntax قبلی را حذف نمی‌کند.

هنوز می‌توان Attribute را در ابتدای Structured Binding قرار داد:

```cpp
[[maybe_unused]]
auto [first, second] = getData();
```

همچنین امکان ترکیب Attribute سطح declaration و Attribute سطح binding وجود دارد:

```cpp
[[maybe_unused]]
auto [
    first,
    second [[maybe_unused]]
] = getData();
```

در این مثال، دو Attribute از نظر محل اعمال یکسان نیستند؛ اولی به variable پنهان و دومی به binding مربوط به `second` اعمال می‌شود.

البته استفاده هم‌زمان از آن‌ها باید بر اساس نیاز واقعی انجام شود و معمولاً برای علامت‌گذاری یک binding خاص، Attribute محلی کافی است.

### استفاده در Structured Binding declaration

قابلیت جدید به Structured Binding declaration مربوط است و هدف آن تغییر semantics اصلی Structured Binding نیست.

قواعد تعیین تعداد عناصر و نحوه استخراج آن‌ها از arrayها، tuple-like typeها و classها همچنان بر اساس قواعد قبلی زبان انجام می‌شوند.

به بیان دیگر، این تغییر فقط امکان مشخص کردن Attribute برای نام‌های معرفی‌شده را توسعه می‌دهد و الگوریتم decomposition را تغییر نمی‌دهد.

## تشخیص پشتیبانی و سازگاری با compilerها

### بررسی پشتیبانی از ویژگی

برای استفاده از قابلیت‌های جدید زبان، باید از فعال بودن استاندارد مناسب و پشتیبانی compiler اطمینان حاصل کرد.

پیشنهاد `P0609R3` به‌روزرسانی feature-test macro مربوط به Structured Binding را نیز در نظر می‌گیرد.

نام این macro به شکل زیر است:

```cpp
__cpp_structured_bindings
```

نسخه‌های مختلف این macro می‌توانند برای تشخیص سطح پشتیبانی از قابلیت‌های Structured Binding استفاده شوند.

مقدار دقیق feature-test macro باید از نسخه نهایی استاندارد و مستندات compiler استخراج شود؛ زیرا مقدار درج‌شده در متن یک revision از proposal لزوماً همان مقدار نهایی منتشرشده نیست.

### بررسی قابلیت با feature-test macro

یک الگوی عمومی برای بررسی نسخه قابلیت به این صورت است:

```cpp
#if defined(__cpp_structured_bindings) && \
    __cpp_structured_bindings >= 202411L

// Use the updated structured binding syntax

#endif
```

مقدار نمونه بالا را باید با مقدار اعلام‌شده توسط نسخه نهایی استاندارد و compiler مورد استفاده تطبیق داد؛ از آن به‌عنوان تضمین مستقل پشتیبانی در تمام compilerها استفاده نکنید.

همچنین توجه کنید که تشخیص feature-test macro جایگزین بررسی واقعی پشتیبانی compiler در build system نیست.

### استفاده از Attributeهای اختصاصی به‌صورت قابل حمل

اگر پروژه باید با چند compiler مختلف build شود، نباید بدون بررسی از Attributeهای vendor-specific استفاده کرد.

یک راهکار متداول، تعریف macroهای سازگار با compiler است:

```cpp
#if defined(__clang__)
#define PROJECT_ANNOTATION [[clang::annotate("special")]]
#elif defined(__GNUC__)
#define PROJECT_ANNOTATION [[gnu::unused]]
#else
#define PROJECT_ANNOTATION
#endif
```

این مثال صرفاً الگوی ساختاری را نشان می‌دهد و معادل بودن semantics این دو Attribute را تضمین نمی‌کند.

در پروژه واقعی، هر branch باید بر اساس رفتار موردنیاز و مستندات همان compiler طراحی شود.

برای Attributeهایی که اثر آن‌ها روی correctness، memory layout یا thread safety اهمیت دارد، حذف ساده Attribute در compilerهای دیگر ممکن است راهکار مناسبی نباشد.

## نکات مهم در استفاده عملی

### انتخاب محل مناسب برای Attribute

هنگام استفاده از Structured Binding جدید، ابتدا باید مشخص کنید Attribute قرار است روی کدام entity اعمال شود.

اگر هدف variable پنهان مربوط به کل declaration است، از syntax سطح declaration استفاده کنید:

```cpp
[[maybe_unused]]
auto [x, y] = getValues();
```

اما اگر فقط یکی از bindingها باید مشخص شود، از syntax جدید استفاده کنید:

```cpp
auto [x, y [[maybe_unused]]] = getValues();
```

این تفکیک باعث می‌شود intent کد واضح‌تر باشد.

### پرهیز از Attributeهای غیرضروری

Attributeها نباید صرفاً برای خاموش کردن warningها به‌صورت گسترده استفاده شوند.

برای مثال، اگر binding واقعاً باید در محاسبات استفاده شود، بهتر است علت unused بودن آن بررسی شود.

استفاده از `[[maybe_unused]]` زمانی مناسب است که عدم استفاده عمدی باشد؛ مانند زمانی که یک function یا الگوریتم بسته به configuration فقط بخشی از داده‌های استخراج‌شده را مصرف می‌کند.

### توجه به تفاوت semantics بین compilerها

Attributeهای استاندارد نیز ممکن است از نظر اثر اختیاری در compilerهای مختلف یکسان پیاده‌سازی نشوند.

این موضوع برای Attributeهایی که روی optimization یا layout اثر دارند اهمیت ویژه‌ای دارد.

برای مثال، در مورد `[[no_unique_address]]` نباید فرض کرد که اندازه یک class در تمام compilerها و تمام ABIها یکسان خواهد بود.

بنابراین، اگر پروژه به layout مشخصی وابسته است، باید آن را با ابزارهای مناسب و روی تمام targetهای پشتیبانی‌شده آزمایش کرد.

### پرهیز از اشتباه گرفتن syntax با پشتیبانی واقعی

شناختن نام یک Attribute توسط compiler الزاماً به معنای پیاده‌سازی semantics آن نیست.

این موضوع یکی از محورهای اصلی `P2552R3` است.

برای مثال، اگر compiler یک Attribute را parse کند اما اثر مورد انتظار آن را اعمال نکند، صرفاً موفقیت compilation برای اثبات پشتیبانی کافی نیست.

در پروژه‌های قابل حمل، باید مستندات compiler، feature-test macroها و تست‌های رفتاری را در کنار یکدیگر در نظر گرفت.

## مقایسه تغییرات قبل و بعد

| موضوع | پیش از تغییر | وضعیت پس از تغییر |
|---|---|---|
| Attribute در سطح Structured Binding | قابل اعمال روی declaration و variable پنهان | همچنان پشتیبانی می‌شود |
| Attribute مستقل برای هر binding | در syntax استاندارد پیش‌بینی نشده بود | با syntax جدید امکان‌پذیر است |
| `[[maybe_unused]]` روی یک binding مشخص | امکان مستقیم نداشت | امکان‌پذیر است |
| Vendor-specific Attribute روی binding | محدودیت نحوی داشت | امکان اعمال در محل هر شناسه فراهم شده است |
| اعتبارسنجی Attribute استاندارد | ابهام‌هایی در wording وجود داشت | قواعد مربوط به syntax و semantics روشن‌تر شده‌اند |

## اشتباهات رایج و محدودیت‌ها

### تصور اینکه همه Attributeها برای binding معتبر هستند

اضافه شدن `attributed-identifier` به grammar به این معنا نیست که هر Attribute استاندارد می‌تواند روی هر binding اعمال شود.

هر Attribute همچنان محدودیت‌های مربوط به محل کاربرد و semantics خودش را دارد.

### تصور اینکه Attribute سطح declaration روی تمام bindingها اعمال می‌شود

Attribute ابتدایی Structured Binding به variable پنهان مربوط است.

این موضوع با اعمال مستقل Attribute روی هر binding متفاوت است.

بنابراین، برای مشخص کردن یک binding خاص، باید Attribute را پس از همان شناسه قرار داد.

### تصور اینکه Attribute ناشناخته همیشه بدون diagnostic پذیرفته می‌شود

رفتار Attribute ناشناخته به نوع Attribute و قواعد استاندارد یا implementation وابسته است.

برای Attributeهای غیراستاندارد، استاندارد به implementation آزادی بیشتری می‌دهد و Attribute ناشناخته می‌تواند نادیده گرفته شود.

اما این قاعده را نباید به Attributeهای استاندارد تعمیم داد.

### اتکا به Attribute اختصاصی بدون fallback

استفاده از Attribute اختصاصی ممکن است باعث شود کد روی compiler دیگری warning دریافت کند، اثر مورد انتظار را نداشته باشد یا نیازمند تنظیمات متفاوتی باشد.

برای همین، بهتر است Attributeهای اختصاصی در macroها یا لایه‌های سازگاری قرار بگیرند و رفتار مورد انتظار آن‌ها مستند شود.

### استفاده از maybe_unused برای پنهان کردن مشکل طراحی

اگر یک binding نباید unused باشد، علامت‌گذاری آن با `[[maybe_unused]]` مشکل اصلی را حل نمی‌کند.

این Attribute برای بیان intent است، نه جایگزین اصلاح منطق برنامه.

## راهنمای پیشنهادی برای پروژه‌های حرفه‌ای

برای استفاده قابل نگهداری از Attributeها در پروژه‌های ++C، رعایت نکات زیر مفید است:

- Attributeهای استاندارد را تا حد امکان به Attributeهای اختصاصی compiler ترجیح دهید.
- از `[[maybe_unused]]` فقط برای مواردی استفاده کنید که unused بودن واقعاً عمدی است.
- برای Structured Binding، Attribute را در نزدیک‌ترین محل به entity موردنظر قرار دهید.
- برای قابلیت‌های جدید، نسخه استاندارد و feature-test macro مناسب را بررسی کنید.
- رفتار Attributeهای vendor-specific را در مستندات پروژه ثبت کنید.
- برای Attributeهای مؤثر بر layout یا correctness، تست‌های اختصاصی در CI داشته باشید.
- فرض نکنید که parse شدن یک Attribute به معنای اجرای semantics آن است.
- warningهای compiler را به‌صورت هدفمند مدیریت کنید و آن‌ها را بدون بررسی خاموش نکنید.

## جمع‌بندی

بهبودهای مرتبط با Attributeها در ++C26 را می‌توان از دو منظر بررسی کرد.

نخست، پیشنهاد `P0609R3` امکان اعمال Attribute مستقل روی هر عنصر Structured Binding را فراهم می‌کند. این قابلیت به‌خصوص برای `[[maybe_unused]]` و Attributeهای اختصاصی مورد استفاده در static analysis و diagnostic کاربرد دارد.

دوم، پیشنهاد `P2552R3` تفاوت میان نادیده‌گرفتن syntax و نادیده‌گرفتن semantics یک Attribute استاندارد را روشن می‌کند. این تفکیک برای طراحی صحیح Attributeها، تشخیص قابلیت‌های compiler و توسعه کد قابل حمل اهمیت دارد.

مهم‌ترین نکته برای توسعه‌دهندگان این است که Attribute را صرفاً یک annotation تزئینی در نظر نگیرند. محل اعمال، syntax، semantics اختیاری و میزان پشتیبانی compiler همگی در رفتار نهایی برنامه نقش دارند.

استفاده آگاهانه از این قابلیت‌ها می‌تواند کد را خواناتر کند، کیفیت diagnosticها را بهبود دهد و امکان تعامل بهتر با ابزارهای تحلیل ایستا و compilerهای مختلف را فراهم سازد.

## منابع و پیشنهادهای WG21

برای مطالعه دقیق wording و جزئیات تصمیم‌های استانداردسازی، منابع زیر پیشنهاد می‌شوند:

- [P0609R3 — Attributes for Structured Bindings](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/p0609r3.pdf): پیشنهاد گسترش syntax مربوط به Attributeها در Structured Binding.
- [P2552R3 — On the ignorability of standard attributes](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2552r3.pdf): بررسی سه جنبه Ignorability و رفتار `__has_cpp_attribute`.
- [CWG Issue 2538](https://cplusplus.github.io/CWG/issues/2538.html): بررسی ابهام مربوط به امکان نادیده‌گرفتن syntax Attributeهای استاندارد.
- [WG21 Papers](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/): مخزن اسناد و پیشنهادهای استانداردسازی زبان ++C.


---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>