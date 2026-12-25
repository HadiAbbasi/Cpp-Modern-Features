<div align="center">

[🇺🇸 English](../../en/cpp26/error-handling-and-safety.md) | [🇮🇷 فارسی](./error-handling-and-safety.md)

</div>

---

# **بهبودهای ایمنی زبان و مدیریت خطا در ++C26**

## **مقدمه**

استاندارد ++C26 مجموعه‌ای از تغییرات مهم را با هدف افزایش ایمنی زبان، تشخیص خطاهای برنامه‌نویسی و کاهش رفتارهای غیرقابل‌پیش‌بینی معرفی می‌کند. بخشی از این تغییرات به مشکلاتی می‌پردازند که در نسخه‌های قبلی زبان وجود داشتند و می‌توانستند باعث بروز Undefined Behavior، دسترسی به حافظه نامعتبر، استفاده از اشیای مقداردهی‌نشده یا ایجاد Referenceهای معلق شوند.

یکی از ویژگی‌های مهم این تغییرات، حرکت به سمت تشخیص زودهنگام خطاهایی است که پیش‌تر ممکن بود صرفاً به‌عنوان رفتار تعریف‌نشده در نظر گرفته شوند. این رویکرد به کامپایلرها امکان می‌دهد اطلاعات دقیق‌تری درباره خطاهای برنامه‌نویسی ارائه کنند و در برخی موارد، کدهای مشکل‌دار را مستقیماً در زمان کامپایل رد کنند.

تغییرات مورد بررسی در این مستند فقط به یک قابلیت مستقل محدود نمی‌شوند؛ بلکه مجموعه‌ای از اصلاحات در Core Language هستند که جنبه‌های مختلف ایمنی برنامه‌نویسی را پوشش می‌دهند:

- معرفی مفهوم Erroneous Behavior برای تفکیک خطاهای برنامه‌نویسی از رفتارهای واقعاً تعریف‌نشده.
- اصلاح قواعد مربوط به خواندن متغیرهای مقداردهی‌نشده و معرفی ویژگی `[[indeterminate]]`.
- جلوگیری از بازگرداندن Referenceهایی که به Temporary Objectها متصل هستند.
- غیرمجاز کردن حذف Pointerهای اشاره‌کننده به Incomplete Class Typeها.
- اصلاح قواعد مربوط به Trivial Infinite Loopها.
- غیرمجاز کردن String Literalهایی که کاراکترهای آن‌ها در Literal Encoding قابل نمایش نیستند.

### **وضعیت استاندارد و محدوده تغییرات**

این قابلیت‌ها در قالب پیشنهادهای مختلف WG21 بررسی و به Working Draft استاندارد ++C26 اضافه شده‌اند. با این حال، باید میان تصویب یک Proposal، نهایی شدن متن استاندارد و پشتیبانی عملی کامپایلرها تفاوت قائل شد.

در این مستند، تمرکز بر معنای زبانی قابلیت‌ها در ++C26 است، نه تضمین وجود آن‌ها در تمام نسخه‌های کامپایلرها.

همچنین، اصطلاحات Undefined Behavior، Erroneous Behavior، Implementation-Defined Behavior و Ill-formed چهار مفهوم متفاوت هستند و نباید به‌جای یکدیگر استفاده شوند.

## **مفهوم Erroneous Behavior**

### **تفاوت Undefined Behavior و Erroneous Behavior**

یکی از مهم‌ترین تغییرات ایمنی در ++C26 معرفی رسمی Erroneous Behavior است که از طریق پیشنهاد **P2795R5 — Erroneous behaviour for uninitialized reads** به زبان اضافه شده است.

برای درک اهمیت این تغییر، ابتدا باید تفاوت میان چند دسته از رفتارهای تعریف‌شده در استاندارد را بشناسیم.

در استاندارد ++C، رفتار برنامه در شرایط مختلف ممکن است در دسته‌های زیر قرار بگیرد:

| مفهوم                           | توضیح                                                                                                                   |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Well-defined Behavior           | رفتاری که استاندارد معنای مشخصی برای آن تعیین کرده است.                                                                 |
| Undefined Behavior              | رفتاری که استاندارد هیچ الزام مشخصی برای آن تعیین نمی‌کند.                                                              |
| Erroneous Behavior              | رفتاری نامطلوب که استاندارد آن را به‌عنوان یک خطای برنامه‌نویسی شناسایی می‌کند و برای آن پیامدهای مشخصی در نظر می‌گیرد. |
| Implementation-Defined Behavior | رفتاری که استاندارد اجازه می‌دهد پیاده‌سازی یکی از چند انتخاب مجاز را انجام دهد و آن انتخاب را مستند کند.               |
| Ill-formed Program              | برنامه‌ای که قواعد زبانی استاندارد را نقض می‌کند و معمولاً باید توسط پیاده‌سازی تشخیص داده شود.                         |

**Undefined Behavior (UB)** یکی از مهم‌ترین مفاهیم طراحی ++C است.

هنگامی که برنامه وارد محدوده Undefined Behavior می‌شود، استاندارد هیچ محدودیتی برای رفتار پیاده‌سازی در آن شرایط تعیین نمی‌کند. در نتیجه، Compiler می‌تواند با فرض اینکه چنین رفتاری در برنامه رخ نمی‌دهد، بهینه‌سازی‌هایی انجام دهد که برای برنامه‌های دارای UB نتایج غیرمنتظره‌ای ایجاد کنند.

برای مثال:

```cpp
int main() {
    int value = 10;
    int* ptr = nullptr;

    *ptr = value;
}
```

در این مثال، Dereference کردن Null Pointer باعث Undefined Behavior می‌شود.

در مقابل، Erroneous Behavior برای موقعیت‌هایی طراحی شده است که برنامه‌نویس مرتکب اشتباهی شده، اما رفتار موردنظر نباید الزاماً تمام محدودیت‌های مربوط به UB را داشته باشد.

به بیان ساده:

- در Undefined Behavior، استاندارد هیچ تضمینی درباره رفتار برنامه ارائه نمی‌کند.
- در Erroneous Behavior، استاندارد وجود یک خطای برنامه‌نویسی را به رسمیت می‌شناسد و پیامدهای آن را محدودتر و مشخص‌تر تعریف می‌کند.

این تفاوت از نظر امنیت و قابلیت تشخیص خطا اهمیت زیادی دارد؛ زیرا بسیاری از اشتباهات برنامه‌نویسی نباید الزاماً همان سطح آزادی بهینه‌سازی را ایجاد کنند که برای Undefined Behavior در نظر گرفته شده است.

### **دلیل معرفی Erroneous Behavior**

پیش از ++C26، خواندن یک متغیر Automatic که مقداردهی نشده بود، در بسیاری از شرایط می‌توانست منجر به Undefined Behavior شود.

مشکل این بود که چنین خطایی معمولاً نشان‌دهنده یک اشتباه معمولی برنامه‌نویسی است؛ برای مثال، فراموش کردن مقداردهی اولیه یک متغیر محلی.

در چنین شرایطی، رفتار برنامه ممکن بود به‌دلیل مدل Undefined Behavior به‌شدت غیرقابل‌پیش‌بینی شود.

پیشنهاد P2795R5 تلاش می‌کند میان دو دسته از خطاها تفاوت ایجاد کند:

- خطاهایی که واقعاً می‌توانند به رفتار کاملاً نامعتبر و خطرناک منجر شوند.
- خطاهایی که ناشی از اشتباه برنامه‌نویسی هستند، اما می‌توان برای آن‌ها معنای محدودتری تعریف کرد.

این تغییر به کامپایلر اجازه می‌دهد چنین خطاهایی را تشخیص دهد و Diagnostic مناسبی ارائه کند، بدون اینکه لزوماً همان مدل UB را برای آن‌ها اعمال کند.

### **مفهوم Erroneous Values**

برای پیاده‌سازی Erroneous Behavior، استاندارد مفهوم Erroneous Value را نیز معرفی می‌کند.

مقداری که از یک Erroneous Initialization به وجود آمده باشد، می‌تواند یک Erroneous Value محسوب شود.

این مقدار با یک مقدار معمولی که برنامه‌نویس به‌صورت صریح تعیین کرده است تفاوت دارد؛ حتی اگر نمایش بیتی آن در یک اجرای مشخص با یک مقدار معتبر یکسان باشد.

برای مثال:

```cpp
int main() {
    int value;

    int result = value;
}
```

در ++C26، مقداردهی‌نشدن یک متغیر Automatic مانند `value` به‌طور پیش‌فرض می‌تواند منجر به Erroneous Value شود.

خواندن این مقدار در شرایط مشمول قواعد جدید، Erroneous Behavior ایجاد می‌کند.

نکته مهم این است که Erroneous Value الزاماً یک مقدار تصادفی جدید در هر بار خواندن نیست. مطابق قواعد P2795R5، خواندن مکرر چنین مقداری از همان شیء، مقدار Erroneous یکسانی را مشاهده می‌کند.

بنابراین، نباید رفتار آن را با تولید اعداد تصادفی یا تغییر تصادفی حافظه اشتباه گرفت.

### **رفتار مورد انتظار پیاده‌سازی**

یکی از اهداف اصلی Erroneous Behavior این است که پیاده‌سازی بتواند خطاهای رایج را بهتر تشخیص دهد.

استاندارد به Implementation اجازه می‌دهد در صورت وقوع Erroneous Behavior، یک Diagnostic صادر کند.

اما باید به تفاوت میان Diagnostic و Compilation Error توجه داشت.

در این مدل، تشخیص خطا الزاماً به معنای رد شدن برنامه در زمان کامپایل نیست. یک Implementation می‌تواند Diagnostic تولید کند و در عین حال برنامه را کامپایل کند.

همچنین، استاندارد به Implementation اجازه می‌دهد اجرای برنامه را در یک نقطه دلخواه پس از وقوع Erroneous Behavior خاتمه دهد.

این موضوع در نسخه R1 پیشنهاد P3684 با عنوان **Fix erroneous behaviour termination semantics for C++26** مورد اصلاح قرار گرفته است. هدف این Proposal کاهش محدودیت‌هایی است که خاتمه دلخواه اجرای برنامه در طراحی و گسترش آینده Erroneous Behavior ایجاد می‌کرد.

بنابراین، هنگام بررسی رفتار Erroneous نباید فرض کرد که:

- اجرای برنامه الزاماً ادامه پیدا می‌کند.
- کامپایلر حتماً Diagnostic صادر می‌کند.
- مقدار Erroneous همیشه در تمام شرایط قابل مشاهده یا استفاده است.
- اجرای برنامه پس از اولین Erroneous Behavior حتماً خاتمه می‌یابد.

رفتار دقیق باید مطابق متن استاندارد نهایی و نسخه قابل‌استفاده پیاده‌سازی بررسی شود.

### **تفاوت Erroneous Behavior با Implementation-Defined Behavior**

این دو مفهوم از نظر معنایی کاملاً متفاوت هستند.

در Implementation-Defined Behavior، استاندارد چند رفتار مجاز را در اختیار پیاده‌سازی قرار می‌دهد و Implementation باید انتخاب خود را مستند کند.

اما Erroneous Behavior به یک وضعیت نامطلوب و ناشی از خطای برنامه‌نویسی اشاره دارد.

برای مثال، انتخاب اندازه یک نوع Integer توسط پیاده‌سازی می‌تواند Implementation-Defined باشد؛ اما خواندن یک متغیر Automatic مقداردهی‌نشده می‌تواند Erroneous Behavior ایجاد کند.

## **مدیریت متغیرهای مقداردهی‌نشده**

### **قواعد جدید Uninitialized Reads در ++C26**

یکی از مهم‌ترین اهداف P2795R5 اصلاح رفتار مربوط به Uninitialized Readها است.

درک این تغییر نیازمند شناخت Storage Duration و Initialization در ++C است.

متغیرهای ++C می‌توانند Storage Durationهای مختلفی داشته باشند:

- Automatic Storage Duration
- Static Storage Duration
- Thread Storage Duration
- Dynamic Storage Duration

رفتار مقداردهی اولیه در این دسته‌ها یکسان نیست.

برای مثال، متغیری با Static Storage Duration پیش از انجام Initializationهای دیگر، Zero-initialized می‌شود؛ در حالی که یک متغیر محلی معمولی با Automatic Storage Duration لزوماً چنین رفتاری ندارد.

نمونه زیر را در نظر بگیرید:

```cpp
int globalValue;

int main() {
    int localValue;
}
```

در این مثال:

- متغیر `globalValue` دارای Static Storage Duration است و Zero-initialized می‌شود.
- متغیر `localValue` دارای Automatic Storage Duration است و Default Initialization آن برای نوع `int` هیچ مقداردهی‌ای انجام نمی‌دهد.

در نسخه‌های پیش از ++C26، استفاده از مقدار چنین متغیری در بسیاری از موارد می‌توانست Undefined Behavior ایجاد کند.

در ++C26، برای اشیای Automatic و Temporary Objectها، مدل Erroneous Value به‌عنوان رفتار پیش‌فرض جدید معرفی شده است.

البته این تغییر به معنای ایمن شدن تمام Uninitialized Readها نیست. شرایطی که به Indeterminate Value منجر می‌شوند همچنان می‌توانند Undefined Behavior داشته باشند.

### **تفاوت Indeterminate Value و Erroneous Value**

استاندارد ++C26 دو دسته مقدار ویژه برای داده‌هایی که Initialization مناسبی دریافت نکرده‌اند در نظر می‌گیرد:

- Indeterminate Value
- Erroneous Value

این دو مفهوم از نظر منشأ و پیامدهای خواندن تفاوت دارند.

| ویژگی                           | Indeterminate Value                | Erroneous Value                                     |
| ------------------------------- | ---------------------------------- | --------------------------------------------------- |
| منشأ معمول                      | Storage با مقادیر Indeterminate    | Storage با مقادیر Erroneous                         |
| رفتار معمول در Automatic Object | با `[[indeterminate]]`             | بدون Attribute خاص                                  |
| خواندن در شرایط عادی            | Undefined Behavior                 | Erroneous Behavior                                  |
| هدف اصلی                        | حفظ رفتار سخت‌گیرانه در شرایط حساس | تشخیص اشتباهات معمول Initialization                 |
| امکان Diagnostic                | وابسته به پیاده‌سازی و ابزارها     | امکان صدور Diagnostic در استاندارد پیش‌بینی شده است |

برای درک بهتر، فرض کنید دو متغیر محلی به شکل زیر تعریف شده‌اند:

```cpp
int main() {
    int erroneousValue;

    [[indeterminate]] int indeterminateValue;

    int first = erroneousValue;
    int second = indeterminateValue;
}
```

در این مثال:

- متغیر `erroneousValue` در حالت معمول دارای Erroneous Value خواهد بود.
- متغیر `indeterminateValue` با Attribute مشخص‌شده، دارای Indeterminate Value خواهد بود.
- خواندن متغیر اول در شرایط مشمول قواعد جدید Erroneous Behavior ایجاد می‌کند.
- خواندن متغیر دوم در شرایط عادی می‌تواند Undefined Behavior ایجاد کند.

بنابراین، استفاده از `[[indeterminate]]` به معنای امن‌تر کردن متغیر نیست؛ بلکه دقیقاً برای حفظ رفتار سخت‌گیرانه‌تر در مواردی طراحی شده است که Indeterminate Value لازم است.

### **معرفی Attribute با نام [[indeterminate]]**

ویژگی `[[indeterminate]]` یکی از اجزای مهم تغییرات P2795R5 است.

این Attribute به برنامه‌نویس اجازه می‌دهد رفتار مربوط به مقداردهی‌نشدن Storage را برای متغیرهای مشخص‌شده تغییر دهد.

در حالت معمول، متغیر Automatic مقداردهی‌نشده در مدل جدید به Erroneous Value منجر می‌شود.

اما با استفاده از `[[indeterminate]]`، Storage مربوط به متغیر به‌جای Erroneous Value، Indeterminate Value خواهد داشت.

نمونه:

```cpp
#include <cstddef>

int main() {
    [[indeterminate]] int value;

    return 0;
}
```

در این مثال، متغیر `value` دارای Indeterminate Value است، اما تا زمانی که مقدار آن خوانده نشود، صرفاً تعریف متغیر به‌تنهایی به معنای وقوع Undefined Behavior نیست.

نکته مهم این است که `[[indeterminate]]` یک Standard Attribute در ++C26 است و نباید آن را با Compiler Extension اشتباه گرفت.

### **محل استفاده از [[indeterminate]]**

این Attribute برای موقعیت‌هایی طراحی شده است که برنامه‌نویس عمداً می‌خواهد مقداردهی اولیه انجام نشود و همچنان رفتار سخت‌گیرانه مربوط به Indeterminate Value حفظ شود.

برای مثال، برخی کدهای سطح پایین ممکن است حافظه‌ای را دریافت کنند که قرار است بلافاصله از یک منبع معتبر مقداردهی شود.

با این حال، استفاده از این Attribute باید محدود و مستند باشد.

استفاده از آن برای متغیرهای معمولی برنامه، صرفاً به دلیل اینکه مقداردهی اولیه هزینه‌ای دارد، انتخاب مناسبی نیست.

در طراحی کدهای مدرن، بهتر است Initialization صریح و قابل‌ردیابی باشد.

### **استثناهای مربوط به خواندن Indeterminate و Erroneous Value**

قواعد استاندارد برای جلوگیری از ایجاد UB غیرضروری، استثناهایی نیز در نظر می‌گیرند.

برای مثال، عملیات خاصی روی `unsigned char` و `std::byte` می‌توانند بدون تبدیل خواندن یک مقدار Indeterminate یا Erroneous به خواندن یک مقدار معمولی، مجاز باشند.

این موضوع به‌ویژه در برنامه‌نویسی سطح پایین، بررسی Object Representation و استفاده از `std::bit_cast` اهمیت دارد.

با این حال، نباید تصور کرد که تبدیل هر مقدار مقداردهی‌نشده به یک نوع Byte، تمام مشکلات را برطرف می‌کند.

اعتبار Object Representation همچنان اهمیت دارد. برای مثال، ممکن است نمایش بیتی یک مقدار برای نوع مقصد معتبر نباشد.

نوع `bool` نمونه مهمی از این محدودیت است؛ زیرا هر Object Representation دلخواه الزاماً یک مقدار معتبر برای آن ایجاد نمی‌کند.

### **اهمیت Initialization صریح**

با وجود اضافه شدن Erroneous Behavior، بهترین روش همچنان مقداردهی اولیه صریح است.

برای مثال:

```cpp
int main() {
    int count = 0;
    int status{};
    int result = 42;

    return count + status + result;
}
```

در این مثال، تمام متغیرها مقادیر مشخص و معتبر دریافت می‌کنند.

استفاده از Value Initialization با `{}` در بسیاری از موقعیت‌ها خوانایی و ایمنی کد را افزایش می‌دهد.

همچنین، برای انواع Class بهتر است از Constructorهایی استفاده شود که وضعیت اولیه معتبر شیء را تضمین می‌کنند.

### **راهبردهای Initialization در طراحی نرم‌افزار**

انتخاب روش Initialization باید بر اساس نوع داده، هدف متغیر و هزینه مورد انتظار انجام شود.

| روش                  | کاربرد                                 |
| -------------------- | -------------------------------------- |
| `T value{};`         | مقداردهی اولیه با Value Initialization |
| `T value = initial;` | تعیین مقدار اولیه مشخص                 |
| Constructor          | تضمین Invariantهای یک Class            |
| `std::optional<T>`   | نمایش صریح وجود یا نبود مقدار          |
| `std::array<T, N>{}` | مقداردهی اولیه عناصر آرایه             |
| `std::vector<T>`     | مدیریت خودکار حافظه و ساخت عناصر       |

برای مثال، اگر یک مقدار ممکن است هنوز در دسترس نباشد، استفاده از `std::optional` بهتر از استفاده از یک Integer مقداردهی‌نشده است.

```cpp
#include <optional>

int main() {
    std::optional<int> result;

    if (!result) {
        result = 42;
    }

    return *result;
}
```

در این مثال، وضعیت نبود مقدار به‌صورت صریح در مدل داده نمایش داده شده است.

این رویکرد از استفاده ناخواسته از مقادیر نامعتبر جلوگیری می‌کند.

## **جلوگیری از ایجاد Dangling Reference**

### **مشکل Referenceهای معلق**

یکی از خطاهای رایج در ++C، بازگرداندن Reference به یک Temporary Object است.

در چنین شرایطی، Reference بازگشتی پس از پایان عمر شیء موقت به حافظه‌ای اشاره می‌کند که دیگر عمر معتبری ندارد.

برای مثال:

```cpp
const int& getValue() {
    return 42;
}

int main() {
    const int& value = getValue();
    return value;
}
```

در این مثال، مقدار `42` یک Temporary Object ایجاد می‌کند. این شیء در محدوده Full-expression مربوط به دستور `return` از بین می‌رود.

در نتیجه، تابع یک Reference معلق برمی‌گرداند.

در نسخه‌های پیش از ++C26، چنین کدی Ill-formed نبود، هرچند رفتار استفاده از Reference معلق می‌توانست Undefined Behavior باشد.

پیشنهاد **P2748R5 — Disallow Binding a Returned Glvalue to a Temporary** این مشکل را در سطح Core Language برطرف می‌کند.

### **قانون جدید بازگرداندن Reference**

مطابق تغییر P2748R5، در تابعی که Return Type آن Reference است، اگر یک `return statement` باعث اتصال Reference بازگشتی به یک Temporary Expression شود، برنامه Ill-formed خواهد بود.

برای مثال:

```cpp
int&& getValue() {
    return 42;
}
```

این کد در ++C26 نامعتبر است؛ زیرا Reference از نوع Rvalue Reference به یک Temporary Object متصل می‌شود.

نمونه دیگر:

```cpp
const double& getValue() {
    static int value = 42;

    return value;
}
```

این مثال نیز در چارچوب قواعد P2748R5 نامعتبر است.

دلیل این موضوع آن است که تبدیل `int` به `double` برای بازگرداندن Reference از نوع `const double&` یک Temporary Object از نوع `double` ایجاد می‌کند.

بنابراین، حتی اگر شیء اولیه دارای Static Storage Duration باشد، تبدیل نوع می‌تواند باعث ایجاد Temporary Object و در نتیجه Dangling Reference شود.

### **محدوده اعمال قانون**

این قانون به تمام Referenceهایی که از یک تابع بازگردانده می‌شوند به یک شکل اعمال نمی‌شود؛ بلکه موضوع اصلی آن اتصال Reference بازگشتی به Temporary Expression است.

برای مثال:

```cpp
int globalValue = 42;

int& getGlobalValue() {
    return globalValue;
}
```

این کد معتبر است؛ زیرا Reference به یک شیء موجود با Lifetime معتبر متصل می‌شود.

همچنین:

```cpp
int& identity(int& value) {
    return value;
}
```

این تابع نیز معتبر است؛ زیرا Reference بازگشتی به همان شیئی متصل می‌شود که از طریق پارامتر دریافت شده است.

در مقابل، باید به یک مورد ظریف توجه داشت:

```cpp
auto&& identity(auto&& value) {
    return static_cast<decltype(value)&&>(value);
}

auto&& getValue() {
    return identity(42);
}
```

این نمونه از نظر قواعد P2748R5 می‌تواند Well-formed باشد؛ زیرا Reference بازگشتی مستقیماً به Temporary Expression متصل نشده است، بلکه از طریق یک تابع واسط به Reference پارامتر متصل شده است.

با این حال، شیء موقت `42` پس از پایان Full-expression مربوط به فراخوانی تابع از بین می‌رود.

بنابراین، نتیجه همچنان یک Dangling Reference است.

این مثال نشان می‌دهد که P2748R5 تمام سناریوهای Dangling Reference را به‌صورت کامل حذف نمی‌کند و همچنان به بررسی Lifetime نیاز داریم.

### **تأثیر بر Return Type Deduction**

قواعد جدید برای توابعی که Return Type آن‌ها به‌صورت صریح یا با استفاده از Deduction مشخص شده است اهمیت دارند.

برای مثال:

```cpp
auto&& getTemporary() {
    return 42;
}
```

در این تابع، Return Type به `int&&` تبدیل می‌شود و اتصال Reference بازگشتی به Temporary Object باعث Ill-formed شدن تابع خواهد شد.

در مقابل:

```cpp
auto getValue() {
    return 42;
}
```

این تابع معتبر است؛ زیرا `auto` در این حالت باعث بازگرداندن مقدار مستقل از نوع `int` می‌شود، نه Reference.

بنابراین، اگر هدف تابع بازگرداندن نتیجه یک محاسبه است، استفاده از Value Return معمولاً انتخاب امن‌تری خواهد بود.

### **ارتباط با Lifetime Extension**

یکی از اشتباهات رایج در درک Referenceها این است که تصور می‌شود Lifetime Extension در تمام شرایطی که یک Reference به Temporary متصل می‌شود اتفاق می‌افتد.

این تصور صحیح نیست.

برای مثال:

```cpp
const int& value = 42;
```

در این حالت، Lifetime مربوط به Temporary Object به طول عمر Reference محلی گسترش پیدا می‌کند.

اما در تابع زیر:

```cpp
const int& getValue() {
    return 42;
}
```

Lifetime Extension برای Temporary Object اتفاق نمی‌افتد.

شیء موقت در پایان Full-expression مربوط به `return` از بین می‌رود.

این تفاوت یکی از دلایل اصلی ایجاد Dangling Reference در کدهای واقعی است.

### **روش‌های جایگزین و ایمن**

برای جلوگیری از این مشکل، چند راهکار وجود دارد.

**بازگرداندن مقدار به‌جای Reference**

در بسیاری از موارد، Value Return بهترین انتخاب است:

```cpp
int getValue() {
    return 42;
}
```

در ++C17 و نسخه‌های جدیدتر، Guaranteed Copy Elision در بسیاری از موقعیت‌های بازگرداندن Prvalue باعث می‌شود بازگرداندن مقدار لزوماً هزینه ساخت یک Object اضافی نداشته باشد.

بنابراین، نباید صرفاً برای جلوگیری از Copy کردن، Reference بازگرداند.

**استفاده از Object دارای Lifetime معتبر**

اگر واقعاً نیاز به بازگرداندن Reference وجود دارد، Object مقصد باید پس از خروج از تابع همچنان معتبر باشد.

```cpp
#include <string>

const std::string& getName() {
    static const std::string name = "C++";

    return name;
}
```

این مثال از نظر Lifetime معتبر است، اما استفاده از Static Object محدودیت‌هایی مانند Shared State و مسائل Thread Safety مربوط به تغییرات بعدی داده دارد.

**استفاده از مالکیت صریح**

در مواقعی که تابع باید Object جدیدی تولید کند، می‌توان از Value Return یا Smart Pointer استفاده کرد.

```cpp
#include <memory>

std::unique_ptr<int> createValue() {
    return std::make_unique<int>(42);
}
```

این روش Ownership را به‌صورت صریح مشخص می‌کند.

### **محدودیت‌ها و نکات طراحی**

قانون P2748R5 جایگزین کامل تحلیل Lifetime نیست.

برای مثال، بازگرداندن Reference به یک پارامتر Reference همچنان می‌تواند مشکل‌ساز باشد:

```cpp
const int& identity(const int& value) {
    return value;
}

int main() {
    const int& result = identity(42);
}
```

این کد از نظر قانون جدید الزاماً Ill-formed نیست، اما Lifetime مربوط به Temporary Object ورودی تنها تا پایان Full-expression فراخوانی معتبر است.

در نتیجه، Reference ذخیره‌شده در `result` معلق خواهد شد.

همچنین، این قانون مستقیماً تمام مشکلات زیر را حل نمی‌کند:

- بازگرداندن Pointer به متغیر محلی.
- ذخیره Reference به Temporary Object در Memberهای یک Class.
- نگهداری Reference به Objectهایی که Owner آن‌ها زودتر از مصرف‌کننده از بین می‌رود.
- مشکلات مربوط به `std::string_view` و `std::span`.
- استفاده از Iteratorهایی که به Container نابودشده اشاره می‌کنند.

بنابراین، P2748R5 یک لایه محافظتی مهم است، اما جایگزین طراحی صحیح Ownership و Lifetime نیست.

## **اصلاحات تکمیلی در ایمنی Core Language**

### **حذف Pointer به Incomplete Type**

پیشنهاد **P3144R2 — Deleting a Pointer to an Incomplete Type Should be Ill-formed** یکی دیگر از تغییرات مهم ++C26 است.

در ++C امکان Forward Declaration یک Class وجود دارد.

برای مثال:

```cpp
class Widget;
```

در این مرحله، کامپایلر فقط می‌داند نوعی با نام `Widget` وجود دارد، اما هنوز اطلاعات کامل آن، از جمله اعضا و Destructor، در دسترس نیست.

این ویژگی برای پیاده‌سازی PImpl، کاهش وابستگی بین Headerها و جلوگیری از Circular Dependency بسیار کاربردی است.

با این حال، در نسخه‌های قبلی زبان، حذف Pointer به یک Incomplete Class Type می‌توانست در شرایط خاص باعث Undefined Behavior شود.

برای مثال:

```cpp
class Widget;

void destroy(Widget* widget) {
    delete widget;
}
```

در این مثال، هنگام کامپایل تابع `destroy`، تعریف کامل `Widget` در دسترس نیست.

در نسخه‌های پیش از ++C26، اگر Class کامل‌شده دارای Non-trivial Destructor یا Deallocation Function خاصی بود، این عملیات می‌توانست Undefined Behavior ایجاد کند.

در ++C26، حذف Pointer به Incomplete Class Type در محل انجام عملیات، Ill-formed است.

این تغییر باعث می‌شود خطا به‌جای باقی ماندن به‌عنوان یک مشکل احتمالی در زمان اجرا، در زمان کامپایل تشخیص داده شود.

### **تأثیر تغییر بر delete و delete[]**

این محدودیت هم برای `delete` و هم برای `delete[]` اعمال می‌شود.

نمونه نامعتبر:

```cpp
class Widget;

void destroy(Widget* widget) {
    delete widget;
}

void destroyArray(Widget* widgets) {
    delete[] widgets;
}
```

در هر دو تابع، نوع `Widget` در نقطه حذف باید کامل باشد.

### **روش صحیح در طراحی PImpl**

این تغییر به معنای حذف محدودیت استفاده از Incomplete Typeها نیست.

الگوی PImpl همچنان کاملاً معتبر است؛ فقط باید عملیات تخریب در نقطه‌ای انجام شود که تعریف کامل نوع در دسترس باشد.

برای مثال:

```cpp
// Widget.h

#include <memory>

class Widget {
public:
    Widget();
    ~Widget();

    Widget(Widget&&) noexcept;
    Widget& operator=(Widget&&) noexcept;

private:
    class Impl;
    std::unique_ptr<Impl> impl;
};
```

```cpp
// Widget.cpp

#include "Widget.h"

class Widget::Impl {
public:
    int value = 42;
};

Widget::Widget()
    : impl(std::make_unique<Impl>()) {
}

Widget::~Widget() = default;

Widget::Widget(Widget&&) noexcept = default;

Widget& Widget::operator=(Widget&&) noexcept = default;
```

در این پیاده‌سازی، تعریف `Widget::Impl` در فایل پیاده‌سازی قرار دارد.

همچنین، Destructor کلاس `Widget` در همان فایل تعریف شده است؛ بنابراین هنگام تولید کد تخریب `std::unique_ptr<Impl>`، نوع `Impl` کامل است.

این طراحی علاوه بر سازگاری با تغییر جدید، Encapsulation را نیز حفظ می‌کند.

### **نکات مهم درباره Incomplete Typeها**

چند نکته مهم در استفاده از این قابلیت وجود دارد:

- Forward Declaration همچنان برای Pointer و Reference معتبر است.
- ایجاد Pointer به Incomplete Type همچنان مجاز است.
- استفاده از `delete` روی Pointer به Incomplete Class Type مجاز نیست.
- بهتر است Destructor کلاس‌های دارای `std::unique_ptr<Impl>` به‌صورت Out-of-line تعریف شود.
- عملیات Deallocation باید در نقطه‌ای انجام شود که اطلاعات لازم برای تخریب نوع کامل در دسترس باشد.

این تغییر مستقیماً به معنای غیرمجاز شدن تمام عملیات روی Incomplete Typeها نیست؛ محدودیت اصلی مربوط به عملیات حذف Object از طریق نوع ناقص است.

### **مفهوم Trivial Infinite Loop**

پیشنهاد **P2809R3 — Trivial infinite loops are not Undefined Behavior** یکی از اصلاحات مهم در مدل Forward Progress زبان است.

در نسخه‌های قبلی ++C، قواعد Forward Progress می‌توانستند باعث شوند Compiler فرض کند یک Loop بدون Side Effect باید در نهایت خاتمه پیدا کند.

این موضوع برای برخی کاربردهای Low-level مشکل ایجاد می‌کرد.

برای مثال:

```cpp
int main() {
    while (true) {
    }
}
```

در نسخه‌های قدیمی‌تر، این نوع Loop می‌توانست تحت قواعد Forward Progress به‌عنوان Undefined Behavior در نظر گرفته شود.

در نتیجه، Compiler ممکن بود با فرض خاتمه Loop، بخش‌هایی از برنامه را بهینه‌سازی یا حذف کند.

این رفتار برای نرم‌افزارهایی مانند موارد زیر نامطلوب بود:

- Firmware
- سیستم‌عامل‌ها
- Kernelها
- Embedded Systemها
- برنامه‌های کنترل سخت‌افزار
- سیستم‌های دارای انتظار دائمی برای یک رویداد

P2809R3 برای حل این مشکل، مفهوم Trivial Infinite Loop را معرفی می‌کند.

### **تعریف Trivial Infinite Loop**

یک Trivial Infinite Loop باید شرایط مشخصی داشته باشد.

به‌طور خلاصه:

- بدنه Loop باید یک Trivially Empty Iteration Statement باشد.
- عبارت کنترل‌کننده Loop باید پس از تبدیل‌های لازم یک Constant Expression محسوب شود.
- مقدار عبارت کنترل‌کننده باید `true` باشد.

نمونه‌های معتبر:

```cpp
int main() {
    while (true) {
    }
}
```

```cpp
int main() {
    for (;;) {
    }
}
```

```cpp
int main() {
    do {
    } while (true);
}
```

همچنین، عبارت کنترل‌کننده می‌تواند از یک تابع `constexpr` استفاده کند:

```cpp
constexpr bool alwaysTrue() {
    return true;
}

int main() {
    while (alwaysTrue()) {
    }
}
```

در مقابل، Loopهایی که بدنه آن‌ها دارای دستورات واقعی است، لزوماً Trivial Infinite Loop محسوب نمی‌شوند.

برای مثال:

```cpp
int main() {
    for (;;) {
        int value = 42;
    }
}
```

این Loop از دسته Trivial Infinite Loop نیست.

### **رفتار استاندارد برای Trivial Infinite Loop**

مطابق P2809R3، بدنه یک Trivial Infinite Loop با فراخوانی تابع `std::this_thread::yield` جایگزین می‌شود.

این تغییر باعث می‌شود چنین Loopهایی دیگر صرفاً به دلیل عدم خاتمه، Undefined Behavior محسوب نشوند.

البته یک استثنای مهم برای Freestanding Implementationها وجود دارد: مشخص شده است که آیا این جایگزینی در چنین محیط‌هایی انجام می‌شود یا خیر، Implementation-Defined است.

این موضوع برای سیستم‌های Bare-metal اهمیت دارد؛ زیرا فراخوانی `yield` ممکن است معنای عملی متفاوتی در محیط‌های بدون Thread Library داشته باشد.

همچنین، این تغییر تضمین نمی‌کند که Loop در تمام محیط‌ها دقیقاً بدون هیچ اثر جانبی اجرا شود؛ رفتار آن باید با در نظر گرفتن مدل جدید استاندارد و جایگزینی تعریف‌شده بررسی شود.

### **محدودیت‌های Trivial Infinite Loop**

نباید تصور کرد که P2809R3 تمام Loopهای بی‌نهایت را ایمن می‌کند.

برای مثال:

```cpp
int main() {
    while (true) {
        performTask();
    }
}
```

این Loop یک Trivial Infinite Loop نیست؛ زیرا بدنه آن خالی نیست.

همچنین:

```cpp
int main() {
    while (true) {
        continue;
    }
}
```

وجود دستور `continue` باعث می‌شود این Loop در دسته Trivially Empty Iteration Statement قرار نگیرد.

بنابراین، برای پیاده‌سازی Loopهای دائمی باید به ساختار دقیق Loop توجه کرد.

### **اصلاح String Literalهای غیرقابل‌کدگذاری**

پیشنهاد **P1854R4 — Making non-encodable string literals ill-formed** با هدف افزایش قابلیت حمل و جلوگیری از تغییر ناخواسته محتوای String Literalها ارائه شده است.

در نسخه‌های قبلی ++C، تبدیل بعضی کاراکترهای Source Code به Literal Encoding می‌توانست Implementation-Defined باشد.

این موضوع در محیط‌هایی با Character Encoding متفاوت اهمیت زیادی داشت.

برای مثال، فرض کنید برنامه‌ای دارای String Literal زیر باشد:

```cpp
const char* message = "こんにちは";
```

اگر کاراکترهای موجود در این String نتوانند در Literal Encoding پیاده‌سازی نمایش داده شوند، برخی Compilerها ممکن بود آن‌ها را با کاراکترهای جایگزین مانند `?` جایگزین کنند.

این رفتار می‌توانست باعث تغییر معنای متن شود.

برای مثال، یک برنامه ممکن بود پیام خطا، نام فایل یا داده‌ای را ذخیره کند که محتوای واقعی آن با Source Code متفاوت باشد.

### **قانون جدید Non-encodable Characters**

P1854R4 مقرر می‌کند که کاراکترهایی که در Literal Encoding قابل نمایش نیستند، باعث Ill-formed شدن Character Literal یا String Literal مربوطه شوند.

هدف این است که پیاده‌سازی نتواند به‌صورت بی‌صدا محتوای Literal را تغییر دهد.

به بیان ساده، برنامه باید یا متن موردنظر را مطابق قواعد Encoding حفظ کند یا به‌عنوان برنامه نامعتبر تشخیص داده شود.

### **تأثیر بر Multi-character Literalها**

P1854R4 علاوه بر Non-encodable Characters، محدودیت‌هایی نیز برای Multi-character Literalها در نظر می‌گیرد.

Multi-character Literalها در ++C می‌توانند حاوی چند Character باشند؛ برای مثال:

```cpp
int value = 'AB';
```

مقدار چنین Literalهایی در ++C دارای قواعد Implementation-Defined است و نباید مانند یک String یا آرایه کاراکتر قابل‌حمل در نظر گرفته شود.

پیشنهاد P1854R4 محدودیت‌هایی برای کاراکترهای معتبر در این Literalها ایجاد می‌کند تا ابهام‌های بصری ناشی از Graphemeهایی که از چند Code Point تشکیل شده‌اند کاهش یابد.

این تغییر به‌ویژه در Source Codeهایی که از Characterهای غیرلاتین استفاده می‌کنند اهمیت دارد.

### **راهبرد صحیح مدیریت Encoding**

برای توسعه نرم‌افزارهای چندزبانه، بهتر است Encoding به‌صورت صریح مدیریت شود.

برای مثال:

```cpp
#include <string_view>

constexpr std::string_view message = u8"こんにちは";
```

نکته مهم این است که در ++C20 و نسخه‌های جدیدتر، نوع Literal دارای Prefix `u8` برابر `char8_t` است؛ بنابراین، این مثال از نظر نوع داده با `std::string_view` معمولی سازگار نیست.

نمونه صحیح:

```cpp
#include <string_view>

constexpr std::u8string_view message = u8"こんにちは";
```

استفاده از UTF-8 و `char8_t` می‌تواند به شفافیت بیشتر در مدیریت متن کمک کند.

البته انتخاب Encoding مناسب به Interfaceهای نرم‌افزار، سیستم‌های خارجی و قراردادهای تبادل داده نیز وابسته است.

همچنین، استفاده از `u8` به‌تنهایی تضمین نمی‌کند که تمام مسائل Encoding در ورودی، خروجی یا تبدیل داده‌ها برطرف شوند.

## **مقایسه تغییرات مهم ایمنی در ++C26**

تغییرات مورد بررسی از نظر نوع خطا و زمان تشخیص یکسان نیستند.

جدول زیر تفاوت اصلی آن‌ها را نشان می‌دهد:

| قابلیت              | تغییر اصلی                                      | نتیجه مورد انتظار                      |
| ------------------- | ----------------------------------------------- | -------------------------------------- |
| Erroneous Behavior  | تفکیک خطاهای معمول از UB                        | مدل مشخص‌تر برای خطاهای Initialization |
| `[[indeterminate]]` | حفظ Indeterminate Value برای موارد مشخص         | خواندن نامعتبر همچنان UB               |
| P2748R5             | جلوگیری از اتصال Reference بازگشتی به Temporary | تشخیص خطا در زمان کامپایل              |
| P3144R2             | جلوگیری از حذف Incomplete Class Type            | Ill-formed شدن کد                      |
| P2809R3             | تعریف رفتار Trivial Infinite Loop               | حذف UB ناشی از چنین Loopهایی           |
| P1854R4             | رد کاراکترهای غیرقابل‌کدگذاری                   | افزایش قابلیت حمل String Literalها     |

نکته مهم این است که برخی تغییرات، خطاهای احتمالی زمان اجرا را به خطاهای قابل‌تشخیص در زمان کامپایل تبدیل می‌کنند؛ در حالی که برخی دیگر، معنای رفتار برنامه در زمان اجرا را اصلاح می‌کنند.

## **نکات عملی برای توسعه‌دهندگان**

### **استفاده از Compiler Diagnostics**

با وجود تغییرات جدید زبان، Compiler Diagnostics همچنان یکی از مهم‌ترین ابزارهای شناسایی خطاهای برنامه‌نویسی است.

بهتر است در پروژه‌های ++C از Warningهای مناسب استفاده شود و Warningهای مهم به Error تبدیل شوند.

برای مثال، در GCC می‌توان از گزینه‌های زیر استفاده کرد:

```bash
g++ -std=c++26 -Wall -Wextra -Wpedantic \
    -Wconversion -Wshadow -Werror \
    main.cpp -o app
```

در Clang نیز:

```bash
clang++ -std=c++26 -Wall -Wextra -Wpedantic \
    -Wconversion -Wshadow -Werror \
    main.cpp -o app
```

نکته مهم این است که فعال بودن `-std=c++26` به‌تنهایی تضمین نمی‌کند تمام قابلیت‌های جدید در نسخه مورد استفاده کامپایلر پیاده‌سازی شده باشند.

همچنین، برخی Warningها ممکن است False Positive داشته باشند؛ بنابراین، استفاده از `-Werror` باید با فرآیند بررسی و مدیریت Warningها همراه باشد.

### **استفاده از Sanitizerها**

Sanitizerها ابزارهای مهمی برای شناسایی خطاهای حافظه و رفتارهای نامعتبر هستند.

مهم‌ترین گزینه‌ها عبارت‌اند از:

| ابزار                      | کاربرد                                    |
| -------------------------- | ----------------------------------------- |
| AddressSanitizer           | شناسایی بسیاری از خطاهای دسترسی به حافظه  |
| UndefinedBehaviorSanitizer | شناسایی مجموعه‌ای از Undefined Behaviorها |
| MemorySanitizer            | شناسایی استفاده از مقادیر مقداردهی‌نشده   |
| ThreadSanitizer            | شناسایی Data Raceها                       |

برای مثال، می‌توان AddressSanitizer و UndefinedBehaviorSanitizer را با GCC یا Clang فعال کرد:

```bash
g++ -std=c++26 -O1 -g \
    -fsanitize=address,undefined \
    -fno-omit-frame-pointer \
    main.cpp -o app
```

برای بررسی Uninitialized Readها در محیط‌های پشتیبانی‌شده، MemorySanitizer گزینه مناسب‌تری است:

```bash
clang++ -std=c++26 -O1 -g \
    -fsanitize=memory \
    -fno-omit-frame-pointer \
    main.cpp -o app
```

البته MemorySanitizer به محدودیت‌های محیط اجرا، پشتیبانی Platform و Instrumentation وابسته است.

همچنین، هیچ Sanitizerای تمام خطاهای Lifetime و Undefined Behavior را شناسایی نمی‌کند.

### **رعایت Initialization Discipline**

یکی از مهم‌ترین روش‌های جلوگیری از خطاهای جدید و قدیمی، رعایت Initialization Discipline است.

برای مثال:

```cpp
#include <array>
#include <optional>
#include <string>

struct User {
    std::string name;
    int age = 0;
    std::optional<int> score;
};

int main() {
    User user{};

    std::array<int, 4> values{};

    return user.age + values[0];
}
```

در این مثال:

- تمام اعضای `User` دارای وضعیت اولیه معتبر هستند.
- آرایه `values` به‌صورت کامل مقداردهی اولیه شده است.
- نبود مقدار `score` با `std::optional` نمایش داده می‌شود.

این سبک طراحی باعث می‌شود وضعیت اولیه Objectها مشخص و قابل‌بررسی باشد.

### **استفاده از RAII**

مفهوم RAII یکی از مهم‌ترین اصول طراحی ایمن در ++C است.

در این روش، مدیریت Resource به Lifetime یک Object وابسته می‌شود.

برای مثال، به‌جای مدیریت دستی حافظه با `new` و `delete`، بهتر است از Smart Pointerها استفاده شود.

```cpp
#include <memory>

class Resource {
public:
    void use() {
    }
};

int main() {
    auto resource = std::make_unique<Resource>();

    resource->use();
}
```

در این مثال، حافظه به‌صورت خودکار هنگام پایان Lifetime متغیر `resource` آزاد می‌شود.

این رویکرد احتمال Memory Leak و اشتباه در مدیریت Ownership را کاهش می‌دهد.

البته RAII به‌تنهایی از تمام Dangling Referenceها جلوگیری نمی‌کند؛ زیرا ممکن است Reference به Objectی نگهداری شود که Owner آن زودتر از مصرف‌کننده نابود شده است.

### **طراحی APIهای امن‌تر**

در طراحی Library و API بهتر است تا حد امکان وضعیت Ownership و Lifetime مشخص باشد.

برای مثال:

- اگر تابع یک Object جدید تولید می‌کند، Value Return انتخاب مناسبی است.
- اگر انتقال Ownership لازم است، استفاده از `std::unique_ptr` مناسب است.
- اگر مالکیت اشتراکی لازم است، می‌توان از `std::shared_ptr` استفاده کرد.
- اگر وجود یا نبود مقدار بخشی از قرارداد API است، `std::optional` گزینه مناسبی است.
- اگر تابع فقط به‌صورت موقت به داده نیاز دارد، Reference یا `std::span` می‌تواند مناسب باشد؛ مشروط بر اینکه Lifetime داده تضمین شده باشد.

یک API خوب نباید مصرف‌کننده را مجبور کند Lifetime یک Object را از روی جزئیات پیاده‌سازی حدس بزند.

### **مدیریت ورودی‌های خارجی**

در برنامه‌های کاربردی، داده‌های خارجی نباید بدون اعتبارسنجی وارد بخش‌های حساس برنامه شوند.

برای مثال، مقادیر خوانده‌شده از فایل، شبکه یا Device باید پیش از استفاده از نظر دامنه، Encoding و ساختار بررسی شوند.

این موضوع به‌ویژه در سیستم‌هایی که با داده‌های غیرقابل‌اعتماد سروکار دارند اهمیت دارد.

تغییرات ++C26 جایگزین Validation نیستند؛ بلکه بخشی از دفاع چندلایه در طراحی نرم‌افزار محسوب می‌شوند.

## **مهاجرت پروژه‌های قدیمی به ++C26**

### **شناسایی کدهای ناسازگار**

مهاجرت به ++C26 بهتر است به‌صورت مرحله‌ای انجام شود.

پیشنهاد می‌شود پیش از تغییر Standard Version پروژه، بخش‌هایی از کد که احتمالاً تحت تأثیر تغییرات جدید هستند شناسایی شوند.

مهم‌ترین موارد عبارت‌اند از:

- متغیرهای محلی که بدون Initialization استفاده می‌شوند.
- توابعی که Reference به Temporary Object بازمی‌گردانند.
- کلاس‌هایی که در Header به‌صورت Forward Declaration تعریف شده‌اند و عملیات `delete` آن‌ها در همان Header انجام می‌شود.
- استفاده از Multi-character Literalها.
- String Literalهایی که به Character Encoding محیط کامپایل وابسته هستند.
- Loopهای دائمی در برنامه‌های Embedded و Freestanding.

### **اصلاح Uninitialized Variables**

در کدهای قدیمی، ممکن است متغیرهایی وجود داشته باشند که به‌صورت عمدی مقداردهی اولیه نشده‌اند.

برای مثال:

```cpp
int calculate() {
    int result;

    if (condition()) {
        result = 42;
    }

    return result;
}
```

در این مثال، اگر `condition()` مقدار `false` داشته باشد، متغیر `result` بدون Initialization خوانده می‌شود.

راهکار صحیح:

```cpp
int calculate() {
    int result = 0;

    if (condition()) {
        result = 42;
    }

    return result;
}
```

البته مقدار اولیه باید از نظر منطق برنامه نیز صحیح باشد. انتخاب صفر صرفاً برای جلوگیری از Uninitialized Read کافی نیست، اگر صفر معنای معتبری برای آن متغیر نداشته باشد.

### **اصلاح Referenceهای بازگشتی**

در پروژه‌های قدیمی بهتر است تمام توابعی که Reference بازمی‌گردانند بررسی شوند.

برای مثال:

```cpp
const std::string& getName(bool valid) {
    if (valid) {
        static const std::string name = "User";
        return name;
    }

    return std::string{"Unknown"};
}
```

این تابع در ++C26 نامعتبر است؛ زیرا در مسیر دوم، Reference به یک Temporary Object متصل می‌شود.

نسخه امن‌تر:

```cpp
#include <string>

std::string getName(bool valid) {
    if (valid) {
        return "User";
    }

    return "Unknown";
}
```

در این نسخه، مقدار به‌صورت مستقل بازگردانده می‌شود.

### **اصلاح مدیریت Incomplete Type**

در پروژه‌هایی که از PImpl یا Forward Declaration استفاده می‌کنند، محل تعریف Destructor باید بررسی شود.

برای مثال، اگر یک کلاس دارای `std::unique_ptr` به یک Incomplete Type است، بهتر است Destructor آن در فایل پیاده‌سازی و پس از تعریف کامل نوع مربوطه تعریف شود.

این کار علاوه بر سازگاری با ++C26، وابستگی بین Headerها را نیز کاهش می‌دهد.

### **بررسی سازگاری Compilerها**

پشتیبانی از ++C26 به‌صورت تدریجی در Compilerهای مختلف اضافه می‌شود.

بنابراین، باید نسخه کامپایلر، میزان پیاده‌سازی قابلیت‌ها و وضعیت Featureهای موردنیاز پروژه بررسی شوند.

برای بررسی وضعیت استانداردسازی و پیاده‌سازی، منابع زیر مفید هستند:

- [Clang C++ Status](https://clang.llvm.org/cxx_status.html?utm_source=chatgpt.com)
- [GCC C++ Status](https://gcc.gnu.org/projects/cxx-status.html?utm_source=chatgpt.com)
- [MSVC Language Conformance](https://learn.microsoft.com/en-us/cpp/overview/visual-cpp-language-conformance?utm_source=chatgpt.com)
- [Compiler Support در cppreference](https://en.cppreference.com/w/cpp/compiler_support?utm_source=chatgpt.com)

نکته مهم این است که پشتیبانی از یک Proposal در Compiler الزاماً به معنای پشتیبانی کامل از تمام جزئیات متن نهایی استاندارد نیست.

## **محدودیت‌ها و ملاحظات مهم**

تغییرات ایمنی ++C26 پیشرفت قابل‌توجهی محسوب می‌شوند، اما نباید آن‌ها را به‌عنوان یک راه‌حل کامل برای Memory Safety در نظر گرفت.

این تغییرات عمدتاً چند دسته مشخص از خطاهای رایج را هدف قرار می‌دهند.

برای مثال:

- Erroneous Behavior جایگزین تمام Undefined Behaviorها نمی‌شود.
- `[[indeterminate]]` همچنان امکان ایجاد Undefined Behavior را فراهم می‌کند.
- P2748R5 تمام Dangling Referenceها را تشخیص نمی‌دهد.
- P3144R2 تمام مشکلات مربوط به Incomplete Typeها و Ownership را حل نمی‌کند.
- P2809R3 تمام Loopهای بی‌نهایت را از Undefined Behavior خارج نمی‌کند.
- P1854R4 جایگزین مدیریت صحیح Encoding در ورودی و خروجی نیست.

همچنین، باید به تفاوت Storage Durationها توجه داشت.

در مدل P2795R5، موضوع فقط متغیرهای محلی معمولی نیست:

- Storage مربوط به اشیای Automatic Storage Duration و Temporary Objectها در شرایط مشمول قواعد جدید، به‌صورت پیش‌فرض Erroneous Values دریافت می‌کند.
- Storage مربوط به Dynamic Storage Duration همچنان Indeterminate است.
- Attribute مربوط به `[[indeterminate]]` برای Block Variableهای دارای Automatic Storage Duration و Function Parameterها قابل استفاده است.
- در صورت استفاده از این Attribute روی Function Parameter، باید در اولین Declaration تابع ظاهر شود.
- این Attribute برای Temporary Objectها یک راهکار عمومی جهت غیرفعال کردن Erroneous Initialization نیست.

نکته دیگر اینکه Erroneous Initialization به معنای تضمین مقداردهی با صفر نیست. مقدار Erroneous توسط Implementation و مستقل از وضعیت برنامه تعیین می‌شود.

در نتیجه، برنامه‌نویس نباید روی مقدار خاصی برای چنین متغیرهایی حساب کند.

## **پیشنهادهای استاندارد مرتبط**

تغییرات بررسی‌شده در این مستند از چند Proposal رسمی WG21 منشأ گرفته‌اند.

جدول زیر مشخصات و هدف هر Proposal را خلاصه می‌کند:

| Proposal | عنوان                                                         | موضوع اصلی                                                    |
| -------- | ------------------------------------------------------------- | ------------------------------------------------------------- |
| P2795R5  | Erroneous behaviour for uninitialized reads                   | معرفی Erroneous Behavior و `[[indeterminate]]`                |
| P3684R1  | Fix erroneous behaviour termination semantics for C++26       | اصلاح قواعد خاتمه برنامه پس از Erroneous Behavior             |
| P2748R5  | Disallow Binding a Returned Glvalue to a Temporary            | جلوگیری از بازگرداندن Reference متصل به Temporary             |
| P3144R2  | Deleting a Pointer to an Incomplete Type Should be Ill-formed | غیرمجاز کردن حذف Incomplete Class Type                        |
| P2809R3  | Trivial infinite loops are not Undefined Behavior             | اصلاح رفتار Trivial Infinite Loopها                           |
| P1854R4  | Making non-encodable string literals ill-formed               | جلوگیری از استفاده از کاراکترهای غیرقابل‌کدگذاری در Literalها |

### **معرفی منابع رسمی Proposalها**

**پیشنهاد P2795R5**

[P2795R5 — Erroneous behaviour for uninitialized reads](https://www9.open-std.org/JTC1/SC22/WG21/docs/papers/2024/p2795r5.html?utm_source=chatgpt.com)

این سند مبانی Erroneous Behavior، نحوه برخورد با Uninitialized Readها، ویژگی `[[indeterminate]]` و ملاحظات Performance و Security را توضیح می‌دهد.

**پیشنهاد P3684R1**

[P3684R1 — Fix erroneous behaviour termination semantics for C++26](https://wg21.org/mailing/2025-12/p3684r1/?utm_source=chatgpt.com)

این Proposal به اصلاح پیامدهای خاتمه برنامه پس از وقوع Erroneous Behavior می‌پردازد. نسخه R1 در دسامبر ۲۰۲۵ انتخاب شد و هدف آن اصلاح محدودیت‌های موجود در مدل Termination است.

**پیشنهاد P2748R5**

[P2748R5 — Disallow Binding a Returned Glvalue to a Temporary](https://www.open-std.org/Jtc1/sc22/wg21/docs/papers/2024/p2748r5.html?utm_source=chatgpt.com)

این سند دلیل غیرمجاز کردن Referenceهای بازگشتی متصل به Temporary و محدودیت‌های تشخیص Dangling Reference را بررسی می‌کند.

**پیشنهاد P3144R2**

[P3144R2 — Deleting a Pointer to an Incomplete Type Should be Ill-formed](https://wg21.org/mailing/2024-07/p3144r2/?utm_source=chatgpt.com)

این Proposal تغییر قواعد `delete` و `delete[]` برای Incomplete Class Typeها را توضیح می‌دهد.

**پیشنهاد P2809R3**

[P2809R3 — Trivial infinite loops are not Undefined Behavior](https://www.open-std.org/Jtc1/sc22/wg21/docs/papers/2024/p2809r3.html?utm_source=chatgpt.com)

این سند تعریف Trivial Infinite Loop و ارتباط آن با Forward Progress و برنامه‌نویسی Freestanding را بررسی می‌کند.

**پیشنهاد P1854R4**

[P1854R4 — Making non-encodable string literals ill-formed](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/p1854r4.pdf?utm_source=chatgpt.com#page=1)

این Proposal به مشکلات Encoding، تغییر ناخواسته محتوای String Literalها و محدودیت‌های Multi-character Literalها می‌پردازد.

## **جمع‌بندی**

تغییرات ایمنی ++C26 نشان‌دهنده تلاش مهم WG21 برای کاهش خطاهای رایج برنامه‌نویسی و بهبود قابلیت تشخیص مشکلات در Core Language هستند.

مهم‌ترین دستاوردهای این تغییرات عبارت‌اند از:

- **Erroneous Behavior:** ایجاد تمایز میان اشتباهات معمول برنامه‌نویسی و Undefined Behavior و فراهم کردن امکان Diagnostic مناسب‌تر.
- **Uninitialized Reads:** اصلاح رفتار متغیرهای مقداردهی‌نشده و معرفی `[[indeterminate]]` برای مواردی که حفظ رفتار قبلی ضروری است.
- **Dangling References:** تبدیل برخی از اشتباهات مربوط به بازگرداندن Reference به Temporary Object به خطاهای زمان کامپایل.
- **Incomplete Types:** جلوگیری از حذف Pointer به Incomplete Class Type.
- **Infinite Loops:** تعریف رفتار مشخص برای Trivial Infinite Loopها و کاهش مشکلات مربوط به Forward Progress.
- **String Encoding:** جلوگیری از تغییر بی‌صدای کاراکترهای غیرقابل‌کدگذاری در String Literalها.

برای توسعه‌دهندگان حرفه‌ای، مهم‌ترین نکته این است که این تغییرات باید در کنار اصول بنیادی طراحی ایمن استفاده شوند.

مقداردهی اولیه صریح، مدیریت صحیح Ownership، استفاده از RAII، طراحی APIهای مشخص از نظر Lifetime و بهره‌گیری از Compiler Diagnostics و Sanitizerها همچنان بخش جدایی‌ناپذیر توسعه نرم‌افزار قابل‌اعتماد هستند.

در نهایت، ++C26 زبان را به سمت تشخیص بهتر خطاها و محدود کردن برخی رفتارهای خطرناک حرکت می‌دهد؛ اما مسئولیت طراحی صحیح حافظه، مدیریت منابع و رعایت Lifetime همچنان بر عهده توسعه‌دهنده است.

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>