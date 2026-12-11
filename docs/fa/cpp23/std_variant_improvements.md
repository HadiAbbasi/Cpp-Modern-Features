<div align="center">

[🇺🇸 English](../../en/cpp23/std_variant_improvements.md) | [🇮🇷 فارسی](./std_variant_improvements.md)

</div>

---

# **بهبودهای std::variant در ++C23**

## **مقدمه**

قابلیت `std::variant` در ++C17 به Standard Library اضافه شد و راهکاری Type-Safe برای نگهداری چند نوع داده متفاوت در یک متغیر فراهم کرد.

این قابلیت را می‌توان جایگزینی مدرن برای برخی کاربردهای `union` دانست؛ با این تفاوت که `std::variant` مدیریت طول عمر اشیا، ساخت و تخریب اعضا، و تشخیص نوع فعال را به‌صورت ایمن انجام می‌دهد.

برای مثال، فرض کنید می‌خواهیم متغیری داشته باشیم که بتواند یکی از سه نوع `int`، `double` یا `std::string` را نگهداری کند:

```
#include <iostream>
#include <string>
#include <variant>

int main() {
    std::variant<int, double, std::string> value;

    value = 42;

    std::cout << std::get<int>(value) << '\n';

    value = 3.14;

    std::cout << std::get<double>(value) << '\n';

    value = "Hello";

    std::cout << std::get<std::string>(value) << '\n';
}
```

در این مثال، متغیر `value` در هر لحظه فقط یکی از انواع مشخص‌شده را نگهداری می‌کند.

استاندارد ++C23 تغییرات بنیادی زیادی در طراحی `std::variant` ایجاد نکرده است؛ اما یک بهبود مهم و کاربردی در نحوه استفاده از `std::visit` ارائه کرده که محدودیت قبلی این قابلیت را برطرف می‌کند.

مهم‌ترین تغییر استاندارد ++C23 در این حوزه عبارت است از:

\- پشتیبانی از کلاس‌هایی که به‌صورت عمومی و بدون ابهام از `std::variant` ارث‌بری کرده‌اند، در تابع `std::visit`.

در ادامه ابتدا سازوکار قبلی را بررسی می‌کنیم و سپس تغییر جدید، دلایل طراحی آن، کاربردهای عملی و محدودیت‌هایش را توضیح می‌دهیم.

## **معرفی تغییرات استاندارد ++C23**

برای جلوگیری از اشتباه گرفتن قابلیت‌های جدید با قابلیت‌های قدیمی، بهتر است تغییرات مرتبط با `std::variant` را در دو گروه بررسی کنیم.

| قابلیت                                                       | استاندارد                     | Proposal |
| ------------------------------------------------------------ | ----------------------------- | -------- |
| پشتیبانی `std::visit` از کلاس‌های مشتق‌شده از `std::variant` | ++C23                         | P2162R2  |
| تکمیل پشتیبانی `constexpr` در `std::variant`                 | ++C23 (به‌صورت DR برای ++C20) | P2231R1  |
| اضافه شدن تابع عضو `visit`                                   | ++C26                         | P2637R3  |

نکته مهم این است که قابلیت سوم متعلق به ++C26 است، نه ++C23. بنابراین نباید آن را به‌عنوان قابلیت جدید ++C23 در نظر گرفت.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://en.cppreference.com\&sz=32)

cppreference.com+1



## **قابلیت اول: ارث‌بری از std::variant و استفاده از std::visit**

### **مشکل موجود در نسخه‌های قبلی**

در ++C17، تابع `std::visit` برای دریافت اشیایی طراحی شده بود که مستقیماً از نوع `std::variant` باشند.

برای مثال:

```
#include <iostream>
#include <string>
#include <variant>

using Value = std::variant<int, double, std::string>;

int main() {
    Value value = 42;

    std::visit([](const auto& item) {
        std::cout << item << '\n';
    }, value);
}
```

این کد کاملاً معتبر است.

اما فرض کنید بخواهیم نوع اختصاصی خودمان را از `std::variant` مشتق کنیم تا بتوانیم رفتار یا قابلیت‌های دیگری به آن اضافه کنیم.

```
#include <iostream>
#include <string>
#include <variant>

using BaseVariant = std::variant<int, double, std::string>;

class MyVariant : public BaseVariant {
public:
    using BaseVariant::BaseVariant;

    void printType() const {
        std::cout << "MyVariant\n";
    }
};

int main() {
    MyVariant value = 42;

    value.printType();

    std::visit([](const auto& item) {
        std::cout << item << '\n';
    }, value);
}
```

در نسخه اولیه استاندارد ++C17، چنین استفاده‌ای از `std::visit` تضمین‌شده نبود؛ زیرا تابع `std::visit` برای خود `std::variant` تعریف شده بود و پشتیبانی استانداردی از کلاس‌های مشتق‌شده نداشت.

این مسئله زمانی اهمیت پیدا می‌کرد که توسعه‌دهنده می‌خواست از قابلیت‌های `std::variant` استفاده کند، اما در عین حال یک Abstraction اختصاصی روی آن بسازد.

### **راه‌حل استاندارد ++C23**

پیشنهاد P2162R2 با عنوان زیر ارائه شد:

`Inheriting from std::variant`

این Proposal امکان استفاده از کلاس‌های مشتق‌شده از `std::variant` را در `std::visit` استاندارد کرد.

از ++C23 به بعد، اگر یک کلاس به‌صورت `public` و بدون ابهام از `std::variant` مشتق شده باشد، می‌توان مستقیماً شیء آن را به `std::visit` ارسال کرد.

همان مثال قبلی اکنون به‌صورت استاندارد قابل استفاده است:

```
#include <iostream>
#include <string>
#include <variant>

using BaseVariant = std::variant<int, double, std::string>;

class MyVariant : public BaseVariant {
public:
    using BaseVariant::BaseVariant;

    void printType() const {
        std::cout << "MyVariant\n";
    }
};

int main() {
    MyVariant value = 42;

    value.printType();

    std::visit([](const auto& item) {
        std::cout << item << '\n';
    }, value);
}
```

در اینجا لازم نیست شیء `MyVariant` را به نوع پایه تبدیل کنیم یا از یک `static_cast` استفاده کنیم.

تابع `std::visit` خودش نوع پایه مناسب را تشخیص می‌دهد و عملیات Visitation را روی آن انجام می‌دهد.

### **مفهوم ارث‌بری عمومی و بدون ابهام**

این قابلیت به معنای پشتیبانی از هر نوع ارث‌بری از `std::variant` نیست.

برای استفاده از این ویژگی، باید شرایط زیر برقرار باشند:

- ارث‌بری باید `public` باشد.
- مسیر دسترسی به کلاس پایه `std::variant` باید بدون ابهام باشد.
- شیء موردنظر باید واقعاً از یک specialization معتبر `std::variant` مشتق شده باشد.

برای مثال، ارث‌بری خصوصی چنین امکانی را فراهم نمی‌کند:

```
using BaseVariant = std::variant<int, double>;

class PrivateVariant : private BaseVariant {
public:
    using BaseVariant::BaseVariant;
};
```

همچنین اگر یک کلاس از چند مسیر مختلف به `std::variant` دسترسی داشته باشد و این مسیرها مبهم باشند، مشمول این قابلیت نخواهد شد.

### **کاربرد عملی ارث‌بری از std::variant**

یکی از کاربردهای این قابلیت، ساخت یک Wrapper اختصاصی برای مجموعه‌ای از انواع داده است.

فرض کنید در یک سیستم پردازش دستورات، چند نوع Command داریم:

```
#include <iostream>
#include <string>
#include <variant>

struct StartCommand {
    int id;
};

struct StopCommand {
    int id;
};

struct RenameCommand {
    std::string name;
};

using CommandVariant =
    std::variant<StartCommand, StopCommand, RenameCommand>;

class Command : public CommandVariant {
public:
    using CommandVariant::CommandVariant;

    void execute() const {
        std::visit([](const auto& command) {
            using T = std::decay_t<decltype(command)>;

            if constexpr (std::is_same_v<T, StartCommand>) {
                std::cout << "Starting: " << command.id << '\n';
            }
            else if constexpr (std::is_same_v<T, StopCommand>) {
                std::cout << "Stopping: " << command.id << '\n';
            }
            else if constexpr (std::is_same_v<T, RenameCommand>) {
                std::cout << "Renaming: " << command.name << '\n';
            }
        }, *this);
    }
};

int main() {
    Command command = StartCommand{10};

    command.execute();
}
```

در این مثال، نوع `Command` علاوه بر نگهداری یکی از Commandها، رفتار اختصاصی `execute` را نیز ارائه می‌دهد.

برای تکمیل این مثال از امکانات زیر استفاده شده است:

- `std::variant` برای نگهداری یکی از انواع Command.
- Inheritance برای ساخت یک نوع اختصاصی.
- `std::visit` برای اجرای رفتار متناسب با نوع فعال.
- `if constexpr` برای انتخاب عملیات مناسب در زمان Compile Time.

توجه کنید که در این مثال برای استفاده از `std::decay_t` و `std::is_same_v` باید هدر `<type_traits>` را نیز اضافه کنیم.

نسخه کامل هدرهای موردنیاز:

```
#include <iostream>
#include <string>
#include <type_traits>
#include <variant>
```

### **نکته طراحی: آیا ارث‌بری از std::variant همیشه مناسب است؟**

پشتیبانی جدید ++C23 به این معنا نیست که ارث‌بری از `std::variant` همیشه بهترین طراحی است.

در بسیاری از پروژه‌ها، Composition همچنان انتخاب مناسب‌تری است.

برای مثال:

```
using CommandVariant =
    std::variant<StartCommand, StopCommand, RenameCommand>;

class Command {
private:
    CommandVariant value_;

public:
    void execute() const {
        std::visit([](const auto& command) {
            // Execute the appropriate command
        }, value_);
    }
};
```

در این طراحی، `Command` مالک یک `std::variant` است، نه اینکه از آن ارث‌بری کند.

مزیت Composition این است که می‌توانیم کنترل بیشتری روی Interface عمومی کلاس داشته باشیم و اجازه ندهیم تمام عملیات و قابلیت‌های نوع پایه به‌صورت مستقیم در اختیار کاربران قرار بگیرند.

**چه زمانی ارث‌بری مناسب است؟**

- زمانی که واقعاً می‌خواهیم نوع جدیدی از `std::variant` داشته باشیم.
- زمانی که می‌خواهیم Constructorها و Interface نوع پایه را حفظ کنیم.
- زمانی که اضافه کردن چند رفتار اختصاصی به Variant منطقی است.

**چه زمانی Composition مناسب‌تر است؟**

- زمانی که می‌خواهیم Interface عمومی محدودتری ارائه کنیم.
- زمانی که کنترل کامل روی تغییر وضعیت داخلی لازم است.
- زمانی که کلاس ما از نظر مفهومی یک `std::variant` نیست، بلکه فقط از آن برای پیاده‌سازی استفاده می‌کند.

## **قابلیت دوم: تکمیل پشتیبانی constexpr در std::variant**

### **مشکل موجود در نسخه‌های قبلی**

یکی از قابلیت‌های مهم ++C20، گسترش استفاده از `constexpr` بود.

در این استاندارد، بخش قابل‌توجهی از عملیات `std::variant` قابلیت اجرا در Compile Time را پیدا کردند؛ اما پشتیبانی `constexpr` هنوز در تمام عملیات این کلاس کامل نبود.

برای مثال، برخی عملیات مرتبط با مدیریت مقدار داخلی، مانند `emplace` و `swap`، همچنان محدودیت‌هایی در استفاده از Compile Time داشتند.

این موضوع باعث می‌شد نتوانیم تمام قابلیت‌های `std::variant` را در یک محاسبه کاملاً Compile-Time به کار ببریم.

### **راه‌حل Proposal P2231R1**

پیشنهاد P2231R1 با عنوان زیر ارائه شد:

`Add further constexpr support for optional and variant`

هدف این Proposal تکمیل پشتیبانی `constexpr` در دو کلاس `std::optional` و `std::variant` بود.

این تغییر باعث شد عملیات بیشتری از این دو نوع در Contextهای ثابت‌زمان قابل استفاده باشند.

این قابلیت در ++C23 استاندارد شد و به‌عنوان یک Defect Report برای ++C20 نیز شناخته می‌شود؛ بنابراین برخی Compiler و Standard Libraryها آن را حتی در حالت ++C20 نیز پیاده‌سازی کرده‌اند.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://en.cppreference.com\&sz=32)

cppreference.com+1



### **مفهوم Fully constexpr بودن**

برای درک بهتر این تغییر، به مثال زیر توجه کنید:

```
#include <variant>

constexpr int calculate() {
    std::variant<int, double> value{10};

    value.emplace<double>(3.14);

    value.emplace<int>(20);

    return std::get<int>(value);
}

static_assert(calculate() == 20);

int main() {}
```

در این مثال:

- ابتدا یک `std::variant` در Compile Time ساخته می‌شود.
- سپس با استفاده از `emplace` نوع مقدار داخلی تغییر می‌کند.
- مجدداً مقدار دیگری با نوع متفاوت در آن قرار می‌گیرد.
- در نهایت مقدار داخلی با `std::get` خوانده می‌شود.
- دستور `static_assert` نتیجه محاسبه را در Compile Time بررسی می‌کند.

نکته مهم این است که تمام عملیات لازم برای اجرای این تابع باید در Context موردنظر قابلیت `constexpr` داشته باشند.

### **بررسی constexpr در عملیات مختلف**

در نسخه‌های جدید، می‌توان بسیاری از عملیات اصلی `std::variant` را در محاسبات Compile-Time استفاده کرد.

| عملیات              | توضیح                               |
| ------------------- | ----------------------------------- |
| Constructor         | ساخت Variant در Compile Time        |
| Assignment          | تغییر مقدار Variant در Compile Time |
| `emplace`           | ساخت مقدار جدید در محل ذخیره‌سازی   |
| `swap`              | جابه‌جایی محتوای دو Variant         |
| `index`             | دریافت Index نوع فعال               |
| `get`               | دسترسی به مقدار فعال                |
| `holds_alternative` | بررسی نوع فعال                      |
| `get_if`            | دسترسی شرطی به مقدار داخلی          |

البته `constexpr` بودن یک عملیات به معنای آن نیست که هر نوع داده‌ای را بتوان در هر شرایطی در Compile Time استفاده کرد.

نوع داده داخلی نیز باید الزامات مربوط به Constant Evaluation را رعایت کند. برای مثال، نوع موردنظر باید عملیات ساخت، تخریب و سایر عملیات موردنیاز را به شکلی پشتیبانی کند که در Constant Evaluation معتبر باشند.

### **کاربرد عملی constexpr در std::variant**

یکی از کاربردهای مهم این قابلیت، ساخت State Machineهای کوچک و ثابت در Compile Time است.

برای مثال:

```
#include <variant>

struct Idle {
    constexpr int execute() const {
        return 0;
    }
};

struct Running {
    constexpr int execute() const {
        return 1;
    }
};

struct Stopped {
    constexpr int execute() const {
        return -1;
    }
};

using State = std::variant<Idle, Running, Stopped>;

constexpr int evaluate() {
    State state{Idle{}};

    state.emplace<Running>();

    return std::visit([](const auto& current) {
        return current.execute();
    }, state);
}

static_assert(evaluate() == 1);

int main() {}
```

در این مثال، یک State Machine ساده با سه وضعیت تعریف شده است.

تغییر وضعیت و اجرای عملیات مربوط به وضعیت فعال، همگی در Compile Time انجام می‌شوند.

این روش برای مواردی مانند موارد زیر مفید است:

- محاسبات ثابت و قابل پیش‌محاسبه.
- ساخت Configurationهای ثابت.
- اعتبارسنجی داده‌ها در Compile Time.
- پیاده‌سازی برخی State Machineهای کوچک و محدود.

البته استفاده از `constexpr std::variant` برای هر State Machineای ضروری یا مناسب نیست. اگر وضعیت‌ها به داده‌های Runtime وابسته باشند، استفاده از `std::variant` معمولی کاملاً کافی است.

## **بررسی Feature-Test Macro در ++C23**

برای تشخیص پشتیبانی Standard Library از قابلیت‌های جدید `std::variant` می‌توان از Feature-Test Macro مربوط به آن استفاده کرد.

نام این Macro به شکل زیر است:

`__cpp_lib_variant`

این Macro در هدر `<version>` و همچنین `<variant>` قابل دسترسی است.

مقادیر مهم آن عبارت‌اند از:

| مقدار Macro | قابلیت                                     | استاندارد |
| ----------- | ------------------------------------------ | --------- |
| `201606L`   | معرفی اولیه `std::variant`                 | ++C17     |
| `202102L`   | پشتیبانی `std::visit` از کلاس‌های مشتق‌شده | ++C23     |
| `202106L`   | تکمیل پشتیبانی `constexpr`                 | ++C23     |

مقدار Macro به‌صورت تجمعی افزایش پیدا می‌کند؛ بنابراین اگر مقدار آن حداقل `202106L` باشد، دو قابلیت موردبحث را پوشش می‌دهد.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://en.cppreference.com\&sz=32)

cppreference.com+1



### **بررسی پشتیبانی در زمان کامپایل**

برای بررسی پشتیبانی از قابلیت‌های ++C23 می‌توانیم از کد زیر استفاده کنیم:

```
#include <variant>

#if defined(__cpp_lib_variant)

    #if __cpp_lib_variant >= 202106L
        #define HAS_FULLY_CONSTEXPR_VARIANT 1
    #else
        #define HAS_FULLY_CONSTEXPR_VARIANT 0
    #endif

    #if __cpp_lib_variant >= 202102L
        #define HAS_DERIVED_VARIANT_VISIT 1
    #else
        #define HAS_DERIVED_VARIANT_VISIT 0
    #endif

#else

    #define HAS_FULLY_CONSTEXPR_VARIANT 0
    #define HAS_DERIVED_VARIANT_VISIT 0

#endif

int main() {}
```

در این مثال دو قابلیت به‌صورت مستقل بررسی می‌شوند.

توجه کنید که برای استفاده از این قابلیت‌ها، صرفاً فعال کردن `-std=c++23` کافی نیست؛ نسخه Compiler و به‌خصوص نسخه Standard Library نیز باید از آن‌ها پشتیبانی کنند.

## **تفاوت‌های مهم ++C23 و ++C26 در std::variant**

یکی از اشتباهات رایج در بررسی تغییرات استانداردها، نسبت دادن قابلیت‌های نسخه‌های بعدی به نسخه فعلی است.

برای `std::variant` یک تفاوت مهم وجود دارد که باید به آن توجه کنیم.

### **معرفی std::variant::visit در ++C26**

در ++C17، برای اجرای Visitor روی یک Variant از تابع آزاد زیر استفاده می‌کردیم:

```
std::visit(visitor, value);
```

این روش در ++C23 نیز همچنان روش استاندارد استفاده از Visitation است.

اما در ++C26، قابلیت جدیدی با Proposal شماره P2637R3 اضافه شده است که امکان فراخوانی مستقیم `visit` از طریق خود شیء Variant را فراهم می‌کند.

برای مثال:

```
#include <iostream>
#include <variant>

int main() {
    std::variant<int, double> value = 42;

    value.visit([](const auto& item) {
        std::cout << item << '\n';
    });
}
```

این قابلیت متعلق به ++C26 است و نباید آن را با پشتیبانی از کلاس‌های مشتق‌شده در ++C23 اشتباه گرفت.

همچنین Feature-Test Macro این قابلیت مقدار `202306L` است.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://en.cppreference.com\&sz=32)

cppreference.com+1



## **نکات مهم و محدودیت‌های طراحی**

### **تفاوت ارث‌بری از std::variant با تبدیل نوع**

یکی از نکاتی که باید به آن توجه کنیم این است که قابلیت جدید ++C23 به معنای تغییر رفتار تبدیل نوع Derived به Base نیست.

در واقع، امکان تبدیل یک کلاس مشتق‌شده به کلاس پایه از قبل در زبان ++C وجود داشته است.

تغییر جدید مربوط به قرارداد خود تابع `std::visit` است؛ یعنی Standard Library اکنون به‌صورت استاندارد کلاس‌های مشتق‌شده واجد شرایط را نیز می‌پذیرد.

بنابراین نباید این دو مفهوم را با یکدیگر اشتباه بگیریم:

- **Language Feature:** تبدیل یک شیء Derived به Base.
- **Library Feature:** پذیرفته شدن کلاس مشتق‌شده از `std::variant` توسط `std::visit`.

### **نکته مربوط به Visitor**

پشتیبانی از کلاس‌های مشتق‌شده هیچ تغییری در الزامات Visitor ایجاد نمی‌کند.

برای مثال، اگر Variant شامل سه نوع زیر باشد:

```
using Value = std::variant<int, double, std::string>;
```

Visitor همچنان باید بتواند تمام Alternativeهای ممکن را مدیریت کند.

برای مثال:

```
std::visit([](const auto& value) {
    // Handle the active alternative
}, value);
```

همچنین اگر چند Variant را هم‌زمان به `std::visit` ارسال کنیم، Visitor باید تمام ترکیب‌های ممکن انواع آن‌ها را پشتیبانی کند.

تعداد این ترکیب‌ها برابر حاصل‌ضرب تعداد Alternativeهای Variantها است.

### **نکته مربوط به valueless_by_exception**

قابلیت‌های جدید ++C23 وضعیت `valueless_by_exception` را حذف نکرده‌اند.

همچنان ممکن است در شرایط خاص، به‌دلیل شکست یک عملیات مربوط به تغییر Alternative، یک Variant هیچ مقدار فعالی نداشته باشد.

بنابراین اگر طراحی برنامه به مدیریت این وضعیت وابسته است، همچنان باید از قابلیت `valueless_by_exception` استفاده کنیم.

```
if (value.valueless_by_exception()) {
    // Handle the invalid state
}
```

این موضوع ارتباط مستقیمی با قابلیت ارث‌بری جدید ندارد و یکی از ویژگی‌های قدیمی `std::variant` است.

### **نکته مربوط به سازگاری Compilerها**

پشتیبانی از یک استاندارد زبان الزاماً به معنای پیاده‌سازی تمام قابلیت‌های کتابخانه استاندارد آن نیست.

برای مثال، ممکن است یک Compiler از Syntax استاندارد ++C23 پشتیبانی کند، اما نسخه Standard Library همراه آن هنوز برخی تغییرات `std::variant` را پیاده‌سازی نکرده باشد.

بنابراین برای پروژه‌هایی که باید روی چند Toolchain مختلف Build شوند، بررسی Feature-Test Macro روش مناسبی برای تشخیص قابلیت‌های موجود است.

## **جمع‌بندی**

تغییرات مرتبط با `std::variant` در ++C23 بیشتر بر بهبود قابلیت استفاده و تکمیل امکانات موجود متمرکز هستند تا معرفی یک ساختار کاملاً جدید.

مهم‌ترین دستاوردهای این نسخه عبارت‌اند از:

- **P2162R2:** امکان استفاده از `std::visit` برای کلاس‌هایی که به‌صورت `public` و بدون ابهام از `std::variant` مشتق شده‌اند.
- **P2231R1:** تکمیل پشتیبانی `constexpr` در `std::variant` و `std::optional` و امکان استفاده گسترده‌تر از آن‌ها در Constant Evaluation.

همچنین باید به خاطر داشته باشیم که قابلیت `std::variant::visit` متعلق به ++C26 است، نه ++C23.

از دیدگاه طراحی نرم‌افزار، مهم‌ترین نکته این است که ++C23 استفاده از `std::variant` را در طراحی Abstractionهای اختصاصی انعطاف‌پذیرتر کرده است؛ اما این موضوع به معنای برتری Inheritance بر Composition نیست. انتخاب بین این دو همچنان باید براساس مسئولیت کلاس و Interface موردنیاز آن انجام شود.

## **منابع و مراجع**

- [P2162R2 — Inheriting from std::variant](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2021/p2162r2.html?utm_source=chatgpt.com)
- [P2231R1 — Add further constexpr support for optional and variant](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2021/p2231r1.html?utm_source=chatgpt.com)
- [P2637R3 — Member visit](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2637r3.html?utm_source=chatgpt.com)
- [cppreference — std::variant](https://en.cppreference.com/w/cpp/utility/variant?utm_source=chatgpt.com)
- [cppreference — std::visit](https://en.cppreference.com/w/cpp/utility/variant/visit2?utm_source=chatgpt.com)

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>