<div align="center">

[🇺🇸 English](../../en/cpp26/reflection.md) | [🇮🇷 فارسی](./reflection.md)

</div>

---

# **بازتاب‌سازی (Reflection) در ++C26**

## **مقدمه**

قابلیت Reflection یکی از مهم‌ترین تغییرات ++C26 است که امکان بررسی ساختار برنامه، استخراج اطلاعات مربوط به Typeها و Declarationها و تولید کد بر اساس اطلاعات به‌دست‌آمده را در زمان کامپایل فراهم می‌کند.

در نسخه‌های قبلی ++C، امکاناتی مانند `type_traits`، `constexpr`، `template metaprogramming` و `concepts` ابزارهای قدرتمندی برای برنامه‌نویسی زمان کامپایل در اختیار توسعه‌دهندگان قرار می‌دادند؛ اما این امکانات محدودیت مهمی داشتند: برنامه نمی‌توانست به شکل عمومی ساختار Declarationهای تعریف‌شده در کد را بررسی کند.

برای مثال، در نسخه‌های قبلی زبان، اگر یک `struct` شامل چندین Data Member بود، امکان استاندارد و عمومی برای استخراج نام، نوع و سایر مشخصات تمام Memberهای آن وجود نداشت. توسعه‌دهنده معمولاً مجبور بود اطلاعات را به‌صورت دستی تعریف کند، از Macroها استفاده کند یا برای هر Type، کدهای تکراری بنویسد.

قابلیت Reflection این محدودیت را تا حد زیادی برطرف می‌کند.

با استفاده از این قابلیت می‌توان:

- اطلاعات مربوط به Typeها، Classها، Functionها و Variableها را در زمان کامپایل استخراج کرد.
- Memberهای یک Class یا Struct را بررسی کرد.
- نام، نوع و مشخصات Declarationها را به دست آورد.
- اطلاعات مربوط به Base Classها و Enum Enumeratorها را استخراج کرد.
- بر اساس Reflectionهای به‌دست‌آمده، Declarationهای جدید تولید کرد.
- Typeهای جدید را در زمان کامپایل ایجاد کرد.
- ابزارهایی مانند Serializer، Validator، Object Mapper و Registration System را بدون نیاز به تعریف دستی Metadata پیاده‌سازی کرد.

نکته مهم این است که Reflection در ++C26 یک قابلیت **Compile-time یا Static Reflection** است؛ بنابراین نباید آن را با Runtime Reflection موجود در برخی زبان‌ها مانند Java یا C# یکسان در نظر گرفت.

## **مفهوم Reflection در ++C**

### **تعریف Reflection**

مفهوم Reflection به توانایی یک برنامه برای بررسی اطلاعات مربوط به ساختار خودش گفته می‌شود.

برای مثال، فرض کنید Type زیر را داریم:

```cpp
struct Person {
    int id;
    std::string name;
    int age;
};
```

با استفاده از Reflection می‌توان اطلاعاتی مانند موارد زیر را استخراج کرد:

| ویژگی               | مقدار         |
| ------------------- | ------------- |
| نام Type            | `Person`      |
| تعداد Data Memberها | 3             |
| نام Member اول      | `id`          |
| نوع Member اول      | `int`         |
| نام Member دوم      | `name`        |
| نوع Member دوم      | `std::string` |
| نام Member سوم      | `age`         |
| نوع Member سوم      | `int`         |

در نسخه‌های قبلی ++C، استخراج عمومی این اطلاعات به شکل استاندارد امکان‌پذیر نبود.

اما در ++C26 می‌توان از Reflection برای انجام این عملیات استفاده کرد.

### **تفاوت Static Reflection و Runtime Reflection**

Reflection در زبان‌های برنامه‌نویسی مختلف می‌تواند در زمان کامپایل یا زمان اجرا انجام شود.

**Static Reflection**

در Static Reflection، اطلاعات ساختاری برنامه در زمان کامپایل استخراج می‌شوند.

ویژگی‌های مهم آن عبارت‌اند از:

- اطلاعات Reflection در Compile Time در دسترس هستند.
- امکان استفاده از اطلاعات استخراج‌شده در `consteval` و `constexpr` وجود دارد.
- می‌توان Declarationهای جدید را بر اساس اطلاعات موجود تولید کرد.
- معمولاً نیازی به نگهداری Metadata در Runtime نیست.
- بسیاری از بررسی‌ها پیش از اجرای برنامه انجام می‌شوند.

**Runtime Reflection**

در Runtime Reflection، برنامه در زمان اجرا اطلاعات مربوط به Typeها و Objectها را بررسی می‌کند.

برای مثال، برخی زبان‌ها اجازه می‌دهند نام Propertyهای یک Object در Runtime استخراج شوند یا متدی بر اساس نام آن فراخوانی شود.

Reflection استاندارد ++C26 چنین سیستم عمومی و آزادی را ارائه نمی‌کند.

| ویژگی                                 | Static Reflection در ++C26 | Runtime Reflection     |
| ------------------------------------- | -------------------------- | ---------------------- |
| زمان اجرا                             | Compile Time               | Runtime                |
| بررسی ساختار Type                     | بله                        | بله                    |
| تولید Declaration                     | بله، با محدودیت‌های زبان   | وابسته به زبان و سیستم |
| هزینه Metadata در Runtime             | معمولاً ندارد              | ممکن است داشته باشد    |
| بررسی Objectهای ناشناخته در Runtime   | خیر                        | معمولاً بله            |
| بررسی اطلاعات Typeهای موجود در برنامه | بله                        | بله                    |

### **چرا Reflection به ++C اضافه شد؟**

یکی از اهداف اصلی طراحی Reflection کاهش نیاز به تکرار اطلاعات و تولید دستی کد است.

برای مثال، فرض کنید یک سیستم Serialization داریم که باید تمام Data Memberهای یک Struct را به JSON تبدیل کند.

بدون Reflection، معمولاً باید چیزی مشابه زیر بنویسیم:

```cpp
struct Person {
    int id;
    std::string name;
    int age;
};

void serialize(const Person& person, Json& json) {
    json["id"] = person.id;
    json["name"] = person.name;
    json["age"] = person.age;
}
```

در این روش، ساختار Type و منطق Serialization به‌صورت دستی با یکدیگر هماهنگ شده‌اند.

اگر یک Member جدید به `Person` اضافه شود، باید تابع Serialization نیز تغییر کند.

Reflection این امکان را فراهم می‌کند که Memberها به‌صورت خودکار شناسایی شوند و عملیات موردنیاز بر اساس اطلاعات آن‌ها انجام شود.

این موضوع در پروژه‌های بزرگ اهمیت زیادی دارد؛ زیرا تعداد Typeها و ساختارهای داده ممکن است بسیار زیاد باشد.

## **مدل Reflection در ++C26**

### **معرفی Reflection Value**

مهم‌ترین مفهوم در مدل Reflection، شیئی است که اطلاعات مربوط به یک Entity در برنامه را نمایش می‌دهد.

این شیء با نام Reflection Value شناخته می‌شود.

Reflection Value نماینده اطلاعات مربوط به یک Entity مانند موارد زیر است:

- Type
- Variable
- Function
- Namespace
- Class Member
- Base Class
- Enumerator
- Function Parameter

Reflection Value خودش آن Entity نیست؛ بلکه اطلاعاتی درباره آن Entity را در اختیار برنامه قرار می‌دهد.

برای مثال، اگر یک Class را Reflect کنیم، نتیجه یک Reflection Value خواهد بود که به کمک آن می‌توان اطلاعات مربوط به Class را استخراج کرد.

### **معرفی std::meta::info**

نوع اصلی Reflection Value در ++C26 عبارت است از:

```cpp
std::meta::info
```

این Type در Namespace زیر قرار دارد:

```cpp
std::meta
```

و از طریق Header زیر در دسترس قرار می‌گیرد:

```cpp
#include <meta>
```

یکی از تصمیم‌های مهم طراحی Reflection این بوده است که برای نمایش انواع مختلف Entityها از یک Type مشترک استفاده شود.

به‌جای تعریف Typeهای جداگانه برای Class Reflection، Function Reflection و Variable Reflection، همه آن‌ها با `std::meta::info` نمایش داده می‌شوند.

برای مثال:

```cpp
constexpr std::meta::info type_info = ^^Person;
```

در این مثال، `type_info` یک Reflection Value است که Type مربوط به `Person` را نمایش می‌دهد.

نکته مهم این است که `std::meta::info` یک Representation داخلی و Opaque دارد.

یعنی توسعه‌دهنده نباید به نحوه ذخیره‌سازی داخلی آن وابسته باشد.

همچنین نباید آن را با `std::type_info` یا `std::type_index` اشتباه گرفت.

| ویژگی               | `std::meta::info`                     | `std::type_info`         |
| ------------------- | ------------------------------------- | ------------------------ |
| استاندارد           | ++C26                                 | ++C++98                  |
| کاربرد اصلی         | Static Reflection                     | Runtime Type Information |
| بررسی Declarationها | بله                                   | خیر                      |
| استخراج Memberها    | بله                                   | خیر                      |
| تولید Declaration   | با Splicing و سایر امکانات Reflection | خیر                      |
| ماهیت               | Compile-time Reflection Value         | Runtime Type Information |

### **عملگر Reflection با نماد ^^**

مهم‌ترین ابزار زبانی برای تولید Reflection Value، عملگر `^^` است.

این عملگر Reflection Operator نام دارد.

با استفاده از آن می‌توان یک Entity یا Construct را به Reflection Value تبدیل کرد.

مثال:

```cpp
struct Employee {
    int id;
    std::string name;
};

constexpr std::meta::info employee_info = ^^Employee;
constexpr std::meta::info id_info = ^^Employee::id;
constexpr std::meta::info name_info = ^^Employee::name;
```

در این مثال:

- `^^Employee` اطلاعات مربوط به Type را منعکس می‌کند.
- `^^Employee::id` اطلاعات مربوط به Data Member اول را منعکس می‌کند.
- `^^Employee::name` اطلاعات مربوط به Data Member دوم را منعکس می‌کند.

عملگر `^^` یک Operator مخصوص زبان است و نباید آن را یک تابع معمولی یا Template در نظر گرفت.

همچنین Reflection Value تولیدشده به‌تنهایی اطلاعات متنی یا نام Entity را در اختیار ما قرار نمی‌دهد. برای استخراج این اطلاعات باید از عملیات موجود در `std::meta` استفاده کنیم.

### **تفاوت Entity و Reflection Value**

درک تفاوت Entity اصلی و Reflection Value برای استفاده صحیح از Reflection ضروری است.

فرض کنید Declaration زیر را داریم:

```cpp
struct Product {
    int id;
};
```

در این مثال:

- `Product` یک Type و Entity در برنامه است.
- `Product::id` یک Data Member است.
- `^^Product` یک Reflection Value است.
- `^^Product::id` یک Reflection Value دیگر است.

Reflection Value به ما اجازه می‌دهد اطلاعات مربوط به Entity اصلی را بررسی کنیم.

اما خودش یک Object از Type اصلی نیست.

برای مثال، مقدار زیر:

```cpp
constexpr std::meta::info info = ^^Product;
```

یک Object از Type `Product` ایجاد نمی‌کند.

بلکه اطلاعات Reflection مربوط به آن را نگهداری می‌کند.

## **مفهوم Splicing و Reflection Expression**

### **معرفی Splicing**

Reflection به‌تنهایی فقط اطلاعات مربوط به Entityها را در اختیار برنامه قرار نمی‌دهد؛ بلکه امکان استفاده مجدد از این اطلاعات در ساختار کد را نیز فراهم می‌کند.

این قابلیت با نام Splicing شناخته می‌شود.

Splicing امکان تبدیل یک Reflection Value به یک Construct معتبر در زبان ++C را فراهم می‌کند.

عملگر Splicing از Syntax زیر استفاده می‌کند:

```cpp
[: reflection_expression :]
```

برای مثال:

```cpp
struct User {
    int id;
};

constexpr std::meta::info user_info = ^^User;

using UserType = [:user_info:];
```

در این مثال، Reflection Value مربوط به `User` به یک Type قابل استفاده در Declaration تبدیل شده است.

بنابراین `UserType` معادل Type اصلی خواهد بود.

این مکانیزم یکی از مهم‌ترین بخش‌های Reflective Metaprogramming است.

### **تفاوت Reflection و Splicing**

این دو مفهوم مکمل یکدیگر هستند، اما وظایف متفاوتی دارند.

| قابلیت          | وظیفه                                                |
| --------------- | ---------------------------------------------------- |
| Reflection      | استخراج اطلاعات Entityها                             |
| Splicing        | استفاده از Reflection برای تشکیل Constructهای زبان   |
| Metafunction    | پردازش و تبدیل Reflection Valueها                    |
| Code Generation | تولید Declaration یا Type بر اساس اطلاعات Reflection |

برای مثال، ابتدا می‌توان یک Class را Reflect کرد، سپس Memberهای آن را استخراج کرد و در نهایت با استفاده از Splicing از Typeهای استخراج‌شده در یک Declaration جدید استفاده کرد.

### **استفاده از Splicing در Expression**

Splicing فقط برای تولید Typeها نیست.

در Contextهای مجاز می‌توان از آن برای استفاده از Functionها، Variableها و سایر Constructهای زبان نیز استفاده کرد.

مثال:

```cpp
constexpr std::meta::info function_info = ^^some_function;

auto result = [:function_info:](42);
```

در این مثال، Reflection مربوط به Function در یک Expression استفاده شده است.

البته امکان استفاده از هر Reflection در هر Context وجود ندارد. اعتبار Splicing به نوع Entity، محل استفاده و قواعد Grammar زبان بستگی دارد.

### **استفاده از Splicing برای Declarationها**

یکی از کاربردهای مهم Splicing استفاده از Reflection در Declarationهای جدید است.

برای مثال:

```cpp
struct Original {
    int value;
};

constexpr std::meta::info original_type = ^^Original;

using Alias = [:original_type:];
```

در اینجا یک Type جدید با استفاده از Reflection مربوط به Type قبلی تعریف شده است.

این روش برای Generic Code Generation بسیار مفید است.

### **محدودیت‌های Splicing**

Splicing یک سیستم عمومی برای درج متن دلخواه در Source Code نیست.

این قابلیت فقط می‌تواند Constructهای معتبر و مجاز زبان را بر اساس Reflection Valueها ایجاد کند.

برای مثال:

- نمی‌توان با آن هر قطعه Source Code دلخواه را تولید کرد.
- هر Reflection Value در هر Grammar Context قابل استفاده نیست.
- برخی Constructها مانند Constructor Reflection محدودیت‌های خاص خود را دارند.
- قواعد Scope، Name Lookup و Declaration همچنان اعمال می‌شوند.

## **کتابخانه Meta در ++C26**

### **معرفی Header مربوط به Meta**

کتابخانه استاندارد Reflection از Header زیر استفاده می‌کند:

```cpp
#include <meta>
```

این Header امکانات Reflection را در Namespace زیر ارائه می‌دهد:

```cpp
std::meta
```

بخش مهمی از عملیات Reflection به‌صورت `consteval` طراحی شده‌اند.

بنابراین اجرای آن‌ها باید در Compile Time انجام شود.

### **ساختار کلی کتابخانه**

کتابخانه `std::meta` شامل چند دسته قابلیت مهم است:

| دسته                      | کاربرد                            |
| ------------------------- | --------------------------------- |
| Reflection Creation       | تولید Reflection Value            |
| Type Queries              | بررسی مشخصات Typeها               |
| Declaration Queries       | بررسی Declarationها               |
| Member Queries            | استخراج Memberها                  |
| Name Queries              | استخراج نام Entityها              |
| Source Queries            | بررسی اطلاعات Source Code         |
| Type Transformation       | تبدیل و ساخت Typeها               |
| Reflection Extraction     | استخراج مقدار واقعی از Reflection |
| Code Generation           | تعریف Type و Declaration جدید     |
| Reflection Error Handling | مدیریت خطاهای Reflection          |

### **استخراج نام با identifier_of**

یکی از عملیات مهم Reflection استخراج نام Entity است.

برای این منظور از `std::meta::identifier_of` استفاده می‌شود.

مثال:

```cpp
#include <meta>
#include <string_view>

struct Person {
    int age;
};

consteval std::string_view get_type_name() {
    return std::meta::identifier_of(^^Person);
}

static_assert(get_type_name() == "Person");
```

تابع `identifier_of` نام Identifier مربوط به Entity را برمی‌گرداند.

برای مثال:

- نام یک Class
- نام یک Variable
- نام یک Function
- نام یک Member

نکته مهم این است که `identifier_of` با نمایش متنی کامل Declaration تفاوت دارد.

برای مواردی که به یک نمایش متنی مناسب‌تر نیاز داریم، می‌توان از `display_string_of` استفاده کرد.

### **استخراج نوع با type_of**

برای به‌دست‌آوردن Type مربوط به یک Reflection Value از `type_of` استفاده می‌شود.

مثال:

```cpp
#include <meta>

struct User {
    int id;
    double score;
};

constexpr std::meta::info id_type =
    std::meta::type_of(^^User::id);
```

در این مثال، Reflection Value مربوط به Type عضو `id` استخراج می‌شود.

از آنجا که `id` از نوع `int` است، Reflection Value به Type مربوط به `int` اشاره می‌کند.

این قابلیت برای ساخت Generic Typeها و پیاده‌سازی Serializerها بسیار مفید است.

### **استخراج Declarationهای یک Type با members_of**

یکی از مهم‌ترین Queryهای Reflection تابع `members_of` است.

این تابع Declarationهای Member یک Scope را استخراج می‌کند.

مثال:

```cpp
#include <meta>
#include <vector>

struct Person {
    int id;
    double salary;

    void print() const;
};

consteval auto get_members() {
    return std::meta::members_of(
        ^^Person,
        std::meta::access_context::current()
    );
}
```

خروجی این عملیات مجموعه‌ای از Reflection Valueها است.

این مجموعه می‌تواند شامل Declarationهای مختلفی باشد که در Scope موردنظر قرار دارند.

نکته مهم این است که `members_of` لزوماً فقط Data Memberها را برنمی‌گرداند.

برای استخراج Data Memberها باید از Queryهای تخصصی‌تر استفاده کرد.

### **استخراج Data Memberها**

برای استخراج Memberهای غیر Static از تابع زیر استفاده می‌شود:

```cpp
std::meta::nonstatic_data_members_of
```

همچنین برای استخراج Static Data Memberها از تابع زیر استفاده می‌شود:

```cpp
std::meta::static_data_members_of
```

مثال:

```cpp
#include <meta>

struct Configuration {
    int width;
    int height;

    static int default_width;

    void reset();
};

consteval auto get_data_members() {
    return std::meta::nonstatic_data_members_of(
        ^^Configuration,
        std::meta::access_context::current()
    );
}
```

در این مثال فقط Data Memberهای غیر Static استخراج می‌شوند.

این تفکیک اهمیت زیادی دارد؛ زیرا Static Data Memberها بخشی از هر Object به‌عنوان Subobject نیستند.

### **استخراج Base Classها**

برای بررسی Inheritance از تابع `bases_of` استفاده می‌شود.

مثال:

```cpp
#include <meta>

struct Entity {
    int id;
};

struct Person : Entity {
    std::string name;
};

consteval auto get_bases() {
    return std::meta::bases_of(
        ^^Person,
        std::meta::access_context::current()
    );
}
```

این تابع اطلاعات مربوط به Base Classهای Type را در اختیار قرار می‌دهد.

با استفاده از Reflection مربوط به Base Classها می‌توان ساختار Inheritance را بررسی کرد.

این قابلیت برای ساخت ابزارهای Serialization، Object Mapping و Type Analysis کاربرد دارد.

### **استخراج Enumeratorها**

برای بررسی اعضای یک Enum از تابع `enumerators_of` استفاده می‌شود.

مثال:

```cpp
#include <meta>

enum class Status {
    Pending,
    Running,
    Completed,
    Failed
};

consteval auto get_enumerators() {
    return std::meta::enumerators_of(^^Status);
}
```

این تابع Reflection Value مربوط به Enumeratorهای Enum را برمی‌گرداند.

با استفاده از این اطلاعات می‌توان:

- نام Enumeratorها را استخراج کرد.
- مقدار هر Enumerator را بررسی کرد.
- تبدیل Enum به String را پیاده‌سازی کرد.
- سیستم Validation ایجاد کرد.
- Metadata مربوط به Enum را تولید کرد.

### **بررسی Functionها و Parameterها**

Reflection در ++C26 امکان بررسی Declarationهای مربوط به Functionها را فراهم می‌کند.

این قابلیت برای ابزارهایی مانند:

- Dependency Injection
- RPC Framework
- Binding Generator
- Command Registration
- Logging Framework

اهمیت دارد.

برای مثال، با استفاده از Reflection می‌توان اطلاعات مربوط به Function Parameterها را بررسی کرد.

این بخش به‌صورت تخصصی در پیشنهاد P3096R12 توسعه داده شده است.

مثال ساده‌ای از Reflect کردن Function:

```cpp
#include <meta>

int calculate(int x, double y);

constexpr std::meta::info function_info =
    ^^calculate;
```

در این مثال، `function_info` اطلاعات مربوط به Function را نمایش می‌دهد.

برای بررسی Parameterهای Function باید از Queryهای مربوط به Function Parameter Reflection استفاده کرد.

این قابلیت در کنار اطلاعات نام، Type و سایر ویژگی‌های Parameterها امکان تولید خودکار Binding و API را فراهم می‌کند.

### **بررسی مشخصات Declaration**

Reflection فقط به استخراج نام و Type محدود نیست.

امکانات مختلفی برای بررسی ویژگی‌های Declarationها وجود دارد.

برای مثال می‌توان موارد زیر را بررسی کرد:

- آیا یک Entity یک Type است؟
- آیا یک Entity یک Function است؟
- آیا یک Entity یک Data Member است؟
- آیا یک Member دارای ویژگی Static است؟
- آیا یک Member دارای ویژگی Mutable است؟
- آیا یک Function دارای ویژگی Virtual است؟
- آیا یک Member دارای Access Level مشخصی است؟
- آیا یک Declaration در Namespace یا Scope مشخصی قرار دارد؟

برای بسیاری از این بررسی‌ها Predicateهای اختصاصی در `std::meta` وجود دارند.

نمونه:

```cpp
#include <meta>

struct Example {
    int value;
    static int count;

    virtual void execute();
};

static_assert(std::meta::is_type(^^Example));

static_assert(
    std::meta::is_nonstatic_data_member(^^Example::value)
);

static_assert(
    std::meta::is_static_data_member(^^Example::count)
);

static_assert(
    std::meta::is_function(^^Example::execute)
);
```

این Predicateها برای نوشتن Generic Metaprogramming بسیار کاربردی هستند.

### **بررسی اطلاعات Source Code**

Reflection می‌تواند اطلاعات مربوط به محل تعریف Declarationها را نیز در اختیار قرار دهد.

برای این منظور از عملیات زیر استفاده می‌شود:

```cpp
std::meta::source_location_of
```

همچنین برای بررسی Scope و ارتباط Declarationها می‌توان از عملیات زیر استفاده کرد:

```cpp
std::meta::parent_of
```

این قابلیت‌ها در ساخت ابزارهای زیر مفید هستند:

- Code Analysis
- Diagnostic Generator
- Debugging Tool
- Metadata Extraction
- Static Validation

باید توجه داشت که اطلاعات Source Code با اطلاعات Runtime یکسان نیستند و قرار نیست Reflection یک Debugger کامل یا سیستم Symbol Resolution زمان اجرا ایجاد کند.

## **Reflection Range و پیمایش Declarationها**

### **مفهوم Reflection Range**

بسیاری از عملیات Reflection به‌جای برگرداندن یک Reflection Value، مجموعه‌ای از Reflection Valueها را برمی‌گردانند.

برای مثال:

```cpp
std::meta::members_of(...)
```

یا:

```cpp
std::meta::enumerators_of(...)
```

نتیجه این عملیات‌ها معمولاً به‌شکل Range قابل پیمایش است.

در نتیجه می‌توان از Range-based for برای پیمایش آن‌ها استفاده کرد.

مثال:

```cpp
#include <meta>
#include <iostream>

struct Point {
    int x;
    int y;
    int z;
};

consteval void inspect_point() {
    auto members = std::meta::nonstatic_data_members_of(
        ^^Point,
        std::meta::access_context::current()
    );

    for (std::meta::info member : members) {
        auto name = std::meta::identifier_of(member);
        auto type = std::meta::type_of(member);

        // Perform compile-time analysis
    }
}
```

این مثال نحوه پیمایش Reflection Range را نشان می‌دهد.

از آنجا که عملیات مورد استفاده در Compile Time انجام می‌شوند، نمی‌توان انتظار داشت که این Range به‌صورت یک Container معمولی در Runtime در دسترس باشد.

### **فیلتر کردن Reflectionها**

در بسیاری از کاربردها لازم نیست تمام Declarationهای یک Type بررسی شوند.

برای مثال، ممکن است فقط به Data Memberهای غیر Static نیاز داشته باشیم.

یا بخواهیم فقط Memberهایی را انتخاب کنیم که Type آن‌ها `int` است.

این عملیات با ترکیب Reflection Queryها و Range Algorithms قابل انجام است.

مثال:

```cpp
#include <meta>
#include <ranges>

struct Record {
    int id;
    double value;
    int count;

    void reset();
};

consteval auto get_integer_members() {
    auto members = std::meta::nonstatic_data_members_of(
        ^^Record,
        std::meta::access_context::current()
    );

    return members
        | std::views::filter([](std::meta::info member) {
            return std::meta::type_of(member) == ^^int;
        });
}
```

در این مثال، فقط Memberهایی انتخاب می‌شوند که Type آن‌ها `int` است.

نکته مهم این است که عملیات Reflection باید با محدودیت‌های Constant Evaluation سازگار باشند.

همچنین Lifetime و نوع Range بازگشتی باید با نحوه استفاده از آن هماهنگ باشد.

### **مقایسه Reflection Valueها**

برای مقایسه Reflection Valueها می‌توان از عملگرهای مقایسه استفاده کرد.

مثال:

```cpp
#include <meta>

struct User {
    int id;
};

static_assert(^^User == ^^User);

static_assert(^^User::id == ^^User::id);

static_assert(^^User != ^^int);
```

مقایسه Reflection Valueها بر اساس هویت Reflection تعریف‌شده توسط استاندارد انجام می‌شود.

نباید تصور کرد که این مقایسه معادل مقایسه رشته نام Typeها است.

دو Entity متفاوت ممکن است نام یکسان داشته باشند، اما Reflectionهای آن‌ها لزوماً برابر نیستند.

همچنین `std::meta::info` یک Type عمومی برای نگهداری و مقایسه Reflection Valueها است و نباید از Representation داخلی آن برای تصمیم‌گیری استفاده کرد.

## **قابلیت‌های پیشرفته کتابخانه Meta**

### **بررسی Access Control**

یکی از موضوعات مهم در Reflection بررسی Access Control است.

در ++C معمولی، دسترسی به Memberها با استفاده از سه سطح اصلی کنترل می‌شود:

- `public`
- `protected`
- `private`

Reflection نباید به‌عنوان راهی برای دور زدن این قوانین در نظر گرفته شود.

برای مدیریت دسترسی‌ها از Type زیر استفاده می‌شود:

```cpp
std::meta::access_context
```

این Type مشخص می‌کند Reflection در چه Context دسترسی بررسی می‌شود.

برای مثال:

```cpp
std::meta::access_context::current()
```

Context فعلی را مشخص می‌کند.

در نتیجه، نتیجه بعضی از Reflection Queryها به Context دسترسی وابسته است.

مثال:

```cpp
#include <meta>

class Account {
private:
    int balance;

public:
    int get_balance() const {
        return balance;
    }
};

consteval auto inspect_account() {
    return std::meta::members_of(
        ^^Account,
        std::meta::access_context::current()
    );
}
```

در این مثال، دسترسی Reflection باید مطابق Context مجاز بررسی شود.

بنابراین نباید فرض کرد که Reflection از هر نقطه‌ای در برنامه می‌تواند به تمام Private Memberها دسترسی پیدا کند.

این موضوع برای طراحی Frameworkهای مبتنی بر Reflection اهمیت زیادی دارد.

### **مدیریت Aliasها**

در ++C می‌توان برای Typeها Alias تعریف کرد.

برای مثال:

```cpp
using Identifier = unsigned long;
```

Reflection مربوط به Alias و Type اصلی می‌تواند اطلاعات متفاوتی درباره Declaration داشته باشد.

برای بررسی Type بدون در نظر گرفتن Alias می‌توان از تابع زیر استفاده کرد:

```cpp
std::meta::dealias
```

مثال:

```cpp
#include <meta>

using Identifier = unsigned long;

constexpr std::meta::info alias_info = ^^Identifier;

constexpr std::meta::info underlying_info =
    std::meta::dealias(alias_info);
```

این عملیات برای تحلیل Typeها و ساخت Generic Type System مفید است.

نکته مهم این است که Alias و Type اصلی از نظر مفهومی یکسان نیستند؛ زیرا Alias خودش یک Declaration مستقل است، هرچند Type جدیدی ایجاد نمی‌کند.

### **استخراج مقدار با extract**

گاهی لازم است از Reflection Value به مقدار واقعی یا Type واقعی برسیم.

برای این منظور از تابع Template زیر استفاده می‌شود:

```cpp
std::meta::extract<T>
```

این تابع مقدار موردنظر را از Reflection Value استخراج می‌کند.

مثال:

```cpp
#include <meta>

constexpr auto value_info = std::meta::reflect_constant(42);

constexpr int value =
    std::meta::extract<int>(value_info);

static_assert(value == 42);
```

در این مثال، مقدار ثابت `42` به Reflection تبدیل شده و سپس با Type مشخص‌شده استخراج شده است.

نکته مهم این است که `extract<T>` برای همه Reflection Valueها و همه Typeهای دلخواه معتبر نیست.

نوع داده و نوع Reflection باید با یکدیگر سازگار باشند.

در صورت استفاده نامعتبر، ممکن است Constant Evaluation با خطا مواجه شود.

### **Reflection مربوط به Constant**

یکی از قابلیت‌های مهم Reflection امکان Reflect کردن Constantها است.

برای این کار از تابع زیر استفاده می‌شود:

```cpp
std::meta::reflect_constant
```

مثال:

```cpp
#include <meta>

constexpr int maximum_size = 100;

constexpr auto info =
    std::meta::reflect_constant(maximum_size);
```

این قابلیت برای انتقال اطلاعات Constantها به سیستم Metaprogramming بسیار مفید است.

علاوه بر آن، عملیات دیگری برای Reflect کردن Objectها و Functionها نیز وجود دارند:

```cpp
std::meta::reflect_object
std::meta::reflect_function
```

این توابع برای مواردی کاربرد دارند که به Reflection مربوط به یک Object یا Function نیاز داریم و صرفاً Reflect کردن یک Identifier کافی نیست.

## **تولید کد با Reflection**

### **مفهوم Reflective Metaprogramming**

یکی از مهم‌ترین مزایای Reflection در ++C26 امکان ترکیب بررسی اطلاعات برنامه با تولید Declarationهای جدید است.

این رویکرد Reflective Metaprogramming نام دارد.

در Metaprogramming سنتی، معمولاً از Templateها برای تولید Typeها و محاسبات زمان کامپایل استفاده می‌شد.

اما Reflection امکانات بیشتری فراهم می‌کند.

برای مثال:

- بررسی Memberهای یک Class
- استخراج نام و Type هر Member
- تولید Declarationهای جدید
- تعریف Aggregateهای جدید
- تولید API بر اساس ساختار Typeهای موجود

این امکانات می‌توانند نیاز به بسیاری از Macroهای پیچیده و Boilerplate Codeها را کاهش دهند.

### **معرفی define_aggregate**

یکی از قابلیت‌های مهم Reflection ایجاد Aggregate جدید است.

برای این کار از عملیات زیر استفاده می‌شود:

```cpp
std::meta::define_aggregate
```

این عملیات به ما اجازه می‌دهد ساختار یک Aggregate را بر اساس مشخصات Memberها تعریف کنیم.

برای مشخص کردن Data Memberها از تابع زیر استفاده می‌شود:

```cpp
std::meta::data_member_spec
```

مثال مفهومی:

```cpp
#include <meta>

struct Generated;

consteval {
    std::meta::define_aggregate(
        ^^Generated,
        {
            std::meta::data_member_spec(
                ^^int,
                {.name = "id"}
            ),
            std::meta::data_member_spec(
                ^^double,
                {.name = "value"}
            )
        }
    );
}
```

در این مثال، ساختار Aggregate با نام `Generated` بر اساس مشخصات Data Memberها تعریف می‌شود.

نتیجه از نظر ساختاری شامل دو Member خواهد بود:

```cpp
struct Generated {
    int id;
    double value;
};
```

البته این نمایش صرفاً برای توضیح نتیجه ساختار است؛ Declaration بالا در مثال Reflection دوباره به‌صورت دستی نوشته نمی‌شود.

استفاده از `define_aggregate` نیازمند رعایت قواعد مربوط به Declaration، Scope، Completeness و محدودیت‌های تولید Type است.

### **تولید String ثابت با define_static_string**

در برخی کاربردها، Reflection اطلاعاتی را در زمان کامپایل به‌صورت String یا Range تولید می‌کند.

اما ممکن است لازم باشد این اطلاعات به یک Object با Static Storage Duration تبدیل شوند.

برای این منظور قابلیت زیر در نظر گرفته شده است:

```cpp
std::define_static_string
```

این تابع در Namespace اصلی `std` قرار دارد، نه `std::meta`.

مثال:

```cpp
#include <meta>
#include <string_view>

consteval auto make_name() {
    return std::define_static_string(
        std::string_view{"GeneratedName"}
    );
}

constexpr auto name = make_name();
```

این قابلیت برای تبدیل Stringهای تولیدشده در Constant Evaluation به داده‌هایی با Storage مناسب مفید است.

برای مثال، می‌توان نام Typeها و Memberها را استخراج کرد و نتیجه را در ساختارهای Metadata استفاده کرد.

### **تولید Array ثابت با define_static_array**

برای تولید Arrayهایی با Static Storage Duration می‌توان از تابع زیر استفاده کرد:

```cpp
std::define_static_array
```

این تابع یک Range را دریافت می‌کند و اطلاعات آن را به یک Array ثابت با Storage مناسب تبدیل می‌کند.

مثال:

```cpp
#include <meta>
#include <array>

consteval auto make_values() {
    constexpr std::array values{
        10,
        20,
        30,
        40
    };

    return std::define_static_array(values);
}
```

این قابلیت زمانی مفید است که یک مجموعه از Reflectionها یا Metadataها در Compile Time تولید شده باشد و لازم باشد به داده‌ای با Lifetime مناسب تبدیل شود.

### **تولید Object ثابت با define_static_object**

قابلیت دیگر، تبدیل یک Object به Object دارای Static Storage مناسب است.

تابع مربوطه عبارت است از:

```cpp
std::define_static_object
```

مثال:

```cpp
#include <meta>

struct Metadata {
    int id;
    bool enabled;
};

consteval auto make_metadata() {
    return std::define_static_object(
        Metadata{
            .id = 42,
            .enabled = true
        }
    );
}
```

این تابع به‌خصوص در ساخت Metadataهای Compile-time کاربرد دارد.

تفاوت سه قابلیت اصلی به این صورت است:

| تابع                   | کاربرد            |
| ---------------------- | ----------------- |
| `define_static_string` | تولید String ثابت |
| `define_static_array`  | تولید Array ثابت  |
| `define_static_object` | تولید Object ثابت |

نکته مهم این است که این توابع در Namespace `std` قرار دارند و نباید آن‌ها را با توابع `std::meta` اشتباه گرفت.

## **کاربردهای عملی Reflection**

### **مثال بررسی ساختار یک Aggregate**

یکی از کاربردهای متداول Reflection بررسی Memberهای یک Aggregate است.

فرض کنید ساختار زیر را داریم:

```cpp
#include <meta>
#include <string>

struct Employee {
    int id;
    std::string name;
    double salary;
};
```

می‌توان با استفاده از Reflection اطلاعات Memberها را استخراج کرد:

```cpp
#include <meta>
#include <iostream>
#include <string>

struct Employee {
    int id;
    std::string name;
    double salary;
};

consteval void inspect_employee() {
    auto members = std::meta::nonstatic_data_members_of(
        ^^Employee,
        std::meta::access_context::current()
    );

    for (auto member : members) {
        auto name = std::meta::identifier_of(member);
        auto type = std::meta::type_of(member);

        // Inspect member metadata
    }
}
```

در این مثال، اطلاعات مربوط به سه Member استخراج می‌شود.

این روش می‌تواند پایه‌ای برای پیاده‌سازی سیستم‌های زیر باشد:

- Object Inspector
- Serializer
- Validator
- ORM
- Automatic Mapper

### **مثال تبدیل Enum به String**

تبدیل Enum به String یکی از کاربردهای بسیار مناسب Reflection است.

در نسخه‌های قبلی ++C معمولاً باید Mapping بین Enum Valueها و Stringها را به‌صورت دستی تعریف می‌کردیم.

مثال سنتی:

```cpp
enum class Status {
    Pending,
    Running,
    Completed
};

constexpr std::string_view to_string(Status status) {
    switch (status) {
        case Status::Pending:
            return "Pending";

        case Status::Running:
            return "Running";

        case Status::Completed:
            return "Completed";
    }

    return "Unknown";
}
```

با Reflection می‌توان این فرآیند را عمومی‌تر کرد.

```cpp
#include <meta>
#include <string_view>

enum class Status {
    Pending,
    Running,
    Completed
};

consteval auto get_status_names() {
    auto enumerators =
        std::meta::enumerators_of(^^Status);

    std::array<std::string_view, 3> names{};

    std::size_t index = 0;

    for (auto enumerator : enumerators) {
        names[index++] =
            std::meta::identifier_of(enumerator);
    }

    return names;
}
```

این مثال نام Enumeratorها را استخراج می‌کند.

برای تبدیل مقدار Runtime از Enum به String می‌توان یک Lookup Table تولید کرد.

نکته مهم این است که تعداد عناصر Array باید با تعداد Enumeratorها سازگار باشد. در یک پیاده‌سازی عمومی باید تعداد عناصر از خود Reflection Range استخراج شود و نیازی به عدد ثابت `3` نباشد.

همچنین برای Enumهایی با مقدارهای عددی غیرمتوالی، بهتر است Lookup بر اساس مقدار واقعی Enumerator انجام شود، نه صرفاً Index آن.

### **مثال طراحی Serializer عمومی**

یکی از مهم‌ترین کاربردهای Reflection پیاده‌سازی Serializer عمومی است.

فرض کنید Type زیر را داریم:

```cpp
struct User {
    int id;
    std::string name;
    int age;
};
```

هدف این است که بتوانیم بدون نوشتن Serialization جداگانه برای هر Type، اطلاعات آن را استخراج کنیم.

طراحی کلی Serializer مبتنی بر Reflection به این شکل است:

1. دریافت Reflection مربوط به Type.
2. استخراج Data Memberها.
3. پیمایش Memberها.
4. استخراج نام و Type هر Member.
5. خواندن مقدار Member از Object.
6. تبدیل مقدار به فرمت خروجی.

در مرحله خواندن مقدار Member، می‌توان از Reflection مربوط به Data Member و Expression Splicing استفاده کرد.

برای مثال، ساختار کلی یک Serializer می‌تواند به شکل زیر باشد:

```cpp
#include <meta>
#include <string>
#include <string_view>

struct User {
    int id;
    std::string name;
    int age;
};

template <typename T>
void serialize(const T& object) {
    constexpr auto type_info = ^^T;

    constexpr auto members =
        std::meta::nonstatic_data_members_of(
            type_info,
            std::meta::access_context::current()
        );

    for (auto member : members) {
        auto name = std::meta::identifier_of(member);

        auto value = object.[:member:];

        // Serialize name and value
    }
}
```

در این مثال از Expression Splicing برای دسترسی به Data Member استفاده شده است.

نکته مهم این است که چنین Serializer عمومی باید Typeهای مختلف را به شکل مناسب مدیریت کند.

برای مثال:

- Arithmetic Typeها
- Stringها
- Enumها
- Containerها
- Nested Structها
- Optional Valueها
- Pointerها

همچنین باید برای مواردی مانند Circular Reference، Ownership و Private Memberها سیاست مشخصی داشته باشد.

Reflection فقط اطلاعات ساختاری را فراهم می‌کند و مسئولیت طراحی فرمت Serialization همچنان بر عهده توسعه‌دهنده است.

### **مثال طراحی Validation Framework**

Reflection می‌تواند در پیاده‌سازی Validation Framework نیز استفاده شود.

فرض کنید Type زیر را داریم:

```cpp
struct Customer {
    int id;
    int age;
    double credit;
};
```

هدف این است که بتوانیم مشخصات Memberها را بررسی کنیم و قوانین اعتبارسنجی مناسب را اجرا کنیم.

برای مثال:

- `id` باید بزرگ‌تر از صفر باشد.
- `age` باید در بازه مشخصی قرار بگیرد.
- `credit` نباید مقدار منفی داشته باشد.

با استفاده از Reflection می‌توان نام و Type Memberها را استخراج کرد و یک Validation Framework عمومی طراحی کرد.

اما Reflection به‌تنهایی قوانین تجاری یا Business Rules را مشخص نمی‌کند.

برای تعریف این قوانین می‌توان از Annotations استفاده کرد.

### **معرفی Annotations**

یکی از امکانات مرتبط با Reflection، Annotations است که در پیشنهاد P3394R4 مطرح شده است.

Annotations امکان اضافه کردن Metadata به Declarationها را فراهم می‌کنند.

این Metadata می‌تواند توسط Reflection استخراج شود.

برای مثال:

```cpp
#include <meta>

struct User {
    [[=std::meta::annotate("primary_key")]]
    int id;

    [[=std::meta::annotate("required")]]
    std::string name;
};
```

در این مثال، Annotationهایی به Data Memberها متصل شده‌اند.

این Metadata می‌تواند برای موارد زیر استفاده شود:

- Validation
- Serialization
- Database Mapping
- API Generation
- Dependency Injection

برای استخراج Annotationها از عملیات زیر استفاده می‌شود:

```cpp
std::meta::annotations_of
```

همچنین برای بررسی Annotationهای دارای Type مشخص، عملیات زیر وجود دارد:

```cpp
std::meta::annotations_of_with_type
```

و برای تشخیص Annotation می‌توان از:

```cpp
std::meta::is_annotation
```

استفاده کرد.

نکته مهم این است که Annotation با Attribute معمولی یکسان نیست.

Annotation بخشی از مدل Metadata قابل بررسی با Reflection است.

همچنین Metadata مربوط به Annotationها به‌صورت خودکار رفتار Runtime ایجاد نمی‌کند. Framework باید مشخص کند این اطلاعات چگونه مصرف شوند.

### **مثال تولید Registration خودکار**

یکی دیگر از کاربردهای مهم Reflection ساخت سیستم Registration خودکار است.

برای مثال، فرض کنید چندین Command در برنامه تعریف شده‌اند:

```cpp
void create_user();
void delete_user();
void update_user();
```

در روش سنتی ممکن است مجبور باشیم Registration را به شکل زیر بنویسیم:

```cpp
registry.add("create_user", create_user);
registry.add("delete_user", delete_user);
registry.add("update_user", update_user);
```

این روش در پروژه‌های بزرگ باعث تکرار اطلاعات می‌شود.

با Reflection می‌توان اطلاعات مربوط به Functionها را استخراج کرد و Registration را به‌صورت Compile-time تولید کرد.

به این ترتیب، Framework می‌تواند بر اساس Metadata مربوط به Functionها، ساختار Registry را ایجاد کند.

برای مثال، می‌توان Functionهایی را که دارای Annotation مشخص هستند انتخاب کرد و فقط آن‌ها را در Registry قرار داد.

این روش برای موارد زیر مناسب است:

- Command Dispatcher
- Event Handler Registry
- Plugin Metadata
- RPC Endpoint Registration
- Test Registration

نکته مهم این است که Static Reflection به‌تنهایی سیستم Dynamic Plugin Loading ایجاد نمی‌کند.

برای بارگذاری Plugin در Runtime همچنان به امکانات سیستم‌عامل، Dynamic Library و ABI مناسب نیاز داریم.

## **بررسی Function Parameter Reflection**

### **معرفی P3096R12**

یکی از توسعه‌های مهم Reflection در ++C26، امکان بررسی Function Parameterها است.

این قابلیت در پیشنهاد زیر مطرح شده است:

**P3096R12 — Function Parameter Reflection in Reflection for C++26**

در نسخه‌های قبلی Reflection، بررسی Declaration مربوط به Function به‌تنهایی کافی نبود؛ زیرا بسیاری از Frameworkها به اطلاعات مربوط به Parameterهای Function نیاز دارند.

برای مثال، در یک RPC Framework اطلاعات زیر اهمیت زیادی دارند:

- نام Parameter
- Type Parameter
- ترتیب Parameterها
- تعداد Parameterها
- اطلاعات Annotation مربوط به Parameter

مثال:

```cpp
int calculate(
    int width,
    int height,
    double scale
);
```

یک Framework می‌تواند با Reflection اطلاعات Parameterهای این Function را استخراج کند.

این موضوع برای تولید خودکار API و Binding بسیار مهم است.

### **کاربرد در Dependency Injection**

در Dependency Injection Frameworkها معمولاً لازم است Constructor یا Function بررسی شود تا مشخص شود چه Dependencyهایی باید به آن تزریق شوند.

برای مثال:

```cpp
class UserService {
public:
    UserService(Database& database, Logger& logger);
};
```

با Reflection مربوط به Parameterها، Framework می‌تواند اطلاعات زیر را استخراج کند:

- `Database&`
- `Logger&`

سپس براساس Typeها، Dependencyهای موردنیاز را از Container دریافت کند.

البته Reflection مسئول ساخت یا مدیریت Container نیست؛ بلکه اطلاعات لازم را برای پیاده‌سازی این قابلیت فراهم می‌کند.

### **کاربرد در Binding Generation**

در Binding Generatorها باید اطلاعات مربوط به Function Parameterها به زبان مقصد تبدیل شوند.

برای مثال، فرض کنید می‌خواهیم یک Function از ++C را برای استفاده در یک زبان دیگر آماده کنیم.

با Reflection می‌توان:

- نام Function را استخراج کرد.
- Type بازگشتی را بررسی کرد.
- Parameterها را شناسایی کرد.
- Type هر Parameter را استخراج کرد.
- اطلاعات Metadata را تولید کرد.

در نتیجه می‌توان بخش بزرگی از Binding Code را به‌صورت خودکار تولید کرد.

## **بررسی پیشنهادهای استاندارد WG21**

قابلیت Reflection در ++C26 حاصل چند پیشنهاد مستقل اما مرتبط در WG21 است.

شناخت این پیشنهادها برای درک معماری Reflection و تفاوت امکانات اصلی با توسعه‌های جانبی اهمیت دارد.

### **پیشنهاد P2996R13**

**P2996R13 — Reflection for C++26**

این پیشنهاد پایه اصلی مدل Reflection در ++C26 است.

مهم‌ترین امکانات آن عبارت‌اند از:

- معرفی Reflection Operator با نماد `^^`
- معرفی Splicer با Syntax `[: ... :]`
- معرفی `std::meta::info`
- تعریف عملیات مختلف Reflection
- استخراج اطلاعات Typeها و Declarationها
- بررسی Memberها و Base Classها
- بررسی Enum Enumeratorها
- استخراج نام و اطلاعات Source Code
- امکانات مرتبط با Type Transformation
- امکان تعریف Aggregateهای جدید

این پیشنهاد پایه معماری Static Reflection در ++C26 محسوب می‌شود.

وضعیت این پیشنهاد در جلسه Sofia در ژوئن ۲۰۲۵ تأیید و وارد Working Draft استاندارد شد.

[متن کامل P2996R13](https://wg21.link/p2996r13?utm_source=chatgpt.com)

### **پیشنهاد P3096R12**

**P3096R12 — Function Parameter Reflection in Reflection for C++26**

این پیشنهاد امکانات Reflection مربوط به Function Parameterها را توسعه می‌دهد.

اهداف اصلی آن عبارت‌اند از:

- استخراج اطلاعات Parameterها
- بررسی Type مربوط به Parameterها
- پشتیبانی از کاربردهای Dependency Injection
- پشتیبانی از Binding Generation
- بهبود قابلیت‌های Debugging و Logging

این پیشنهاد نیز در ژوئن ۲۰۲۵ پذیرفته شد.

[متن کامل P3096R12](https://wg21.link/p3096r12?utm_source=chatgpt.com)

### **پیشنهاد P3293R3**

**P3293R3 — Splicing a base class subobject**

این پیشنهاد به امکان Splicing مربوط به Base Class Subobject می‌پردازد.

این موضوع در طراحی ابزارهایی که با Inheritance و Base Classها کار می‌کنند اهمیت دارد.

برای مثال، در بعضی Generic Frameworkها لازم است Base Classها به‌صورت ساختاری بررسی شوند و امکان استفاده از Reflection مربوط به آن‌ها در Contextهای مجاز وجود داشته باشد.

این پیشنهاد در ژوئن ۲۰۲۵ پذیرفته شد.

[متن کامل P3293R3](https://wg21.link/p3293r3?utm_source=chatgpt.com)

### **پیشنهاد P3394R4**

**P3394R4 — Annotations for Reflection**

این پیشنهاد مکانیزم Annotation را به مدل Reflection اضافه می‌کند.

هدف اصلی آن فراهم کردن امکان اتصال Metadata به Declarationها و استخراج این Metadata با Reflection است.

کاربردهای مهم آن عبارت‌اند از:

- تعریف Serialization Metadata
- مشخص کردن Required Fieldها
- Database Mapping
- Validation Rules
- تولید API
- تولید Binding

این پیشنهاد در ژوئن ۲۰۲۵ پذیرفته شد.

[متن کامل P3394R4](https://wg21.link/p3394r4?utm_source=chatgpt.com)

### **پیشنهاد P3491R3**

**P3491R3 — define_static\_**

این پیشنهاد سه قابلیت مهم را برای تبدیل داده‌های تولیدشده در Compile Time به Objectهای دارای Static Storage Duration معرفی می‌کند:

- `std::define_static_string`
- `std::define_static_array`
- `std::define_static_object`

این امکانات برای تولید Metadata و مدیریت Lifetime داده‌های Compile-time بسیار مهم هستند.

این پیشنهاد در ژوئن ۲۰۲۵ پذیرفته شد.

[متن کامل P3491R3](https://wg21.link/p3491r3?utm_source=chatgpt.com)

### **پیشنهاد P3560R2**

**P3560R2 — Error Handling in Reflection**

این پیشنهاد روش مدیریت خطا در عملیات Reflection را بررسی می‌کند.

یکی از تصمیم‌های مهم آن استفاده از Exception برای گزارش خطاهای Reflection در Constant Evaluation است.

در نتیجه، خطاهای مربوط به Reflection می‌توانند با Type زیر گزارش شوند:

```cpp
std::meta::exception
```

این پیشنهاد در ژوئن ۲۰۲۵ پذیرفته شد.

[متن کامل P3560R2](https://wg21.link/p3560r2?utm_source=chatgpt.com)

### **پیشنهاد P3795R2**

**P3795R2 — Miscellaneous Reflection Cleanup**

این پیشنهاد به هماهنگ‌سازی و اصلاح جزئیات APIهای Reflection می‌پردازد.

هدف آن رفع برخی ناسازگاری‌ها و کمبودهای باقی‌مانده در مجموعه پیشنهادهای پذیرفته‌شده است.

موضوعات مطرح‌شده در آن شامل موارد زیر هستند:

- بهبود Predicateهای Reflection
- دسترسی مستقیم‌تر به اطلاعات Scope
- بهبود API مربوط به `data_member_spec`
- هماهنگ‌سازی Annotationهای Function Parameter
- تکمیل برخی Metafunctionهای موردنیاز
- یکپارچه‌سازی روش مدیریت خطا

نکته مهم این است که P3795R2 یک پیشنهاد اصلاحی متأخر است و نباید تمام تغییرات پیشنهادی آن را بدون بررسی وضعیت استاندارد، بخشی از امکانات قطعی ++C26 فرض کرد.

برای توسعه‌دهندگان، مراجعه به آخرین Revision و وضعیت رسمی WG21 ضروری است.

[متن کامل P3795R2](https://wg21.link/p3795r2?utm_source=chatgpt.com)

## **مدیریت خطا در Reflection**

### **مفهوم Reflection Exception**

عملیات Reflection ممکن است در شرایطی نامعتبر باشند.

برای مثال:

- درخواست Type از Reflection مربوط به یک Function.
- استخراج اطلاعاتی که برای Entity موردنظر تعریف نشده‌اند.
- استفاده از Reflection نامعتبر در یک Metafunction.
- درخواست عملیاتی که با Access Context سازگار نیست.

برای مدیریت این خطاها از Exception مخصوص Reflection استفاده می‌شود:

```cpp
std::meta::exception
```

این Type در Namespace `std::meta` قرار دارد.

### **مدیریت خطا با try و catch**

از آنجا که Reflection در زمان کامپایل انجام می‌شود، Exception مربوط به Reflection نیز در Constant Evaluation مدیریت می‌شود.

مثال:

```cpp
#include <meta>

consteval bool is_valid_type(std::meta::info info) {
    try {
        return std::meta::is_class_type(info);
    }
    catch (const std::meta::exception&) {
        return false;
    }
}
```

در این مثال، اگر عملیات Reflection با خطا مواجه شود، Exception مدیریت شده و مقدار `false` برگردانده می‌شود.

این روش برای ساخت Generic Reflection Utilityها مفید است.

نکته مهم این است که Exceptionهای زمان کامپایل نباید با Exceptionهای Runtime اشتباه گرفته شوند.

همچنین استفاده از Exception در Constant Evaluation به این معنا نیست که تمام Exceptionهای Runtime در هر Context زمان کامپایل مجاز هستند.

### **بررسی اطلاعات خطا**

نوع `std::meta::exception` امکاناتی برای بررسی اطلاعات مربوط به خطا دارد.

از جمله:

```cpp
what()
u8what()
from()
```

این عملیات به‌ترتیب برای دریافت پیام خطا و اطلاعات مربوط به عملیات ایجادکننده خطا کاربرد دارند.

برای مثال:

```cpp
#include <meta>

consteval bool inspect_type(std::meta::info info) {
    try {
        return std::meta::is_class_type(info);
    }
    catch (const std::meta::exception& error) {
        auto message = error.what();

        // Handle the reflection error
        return false;
    }
}
```

در یک پیاده‌سازی حرفه‌ای می‌توان بر اساس اطلاعات خطا، رفتار متفاوتی برای شرایط مختلف در نظر گرفت.

### **تفاوت خطای Reflection و خطای Compilation**

هر خطای Reflection الزاماً به معنی یک Syntax Error نیست.

برخی خطاها هنگام اجرای یک Metafunction در Constant Evaluation اتفاق می‌افتند.

این خطاها ممکن است با `std::meta::exception` مدیریت شوند.

اما اگر ساختار Source Code از نظر قواعد زبان نامعتبر باشد، Exception نمی‌تواند آن خطا را به یک برنامه معتبر تبدیل کند.

بنابراین باید بین این موارد تفاوت قائل شد:

- Syntax Error
- Type Error
- Constant Evaluation Failure
- Reflection Exception
- Linker Error

## **محدودیت‌ها و نکات مهم Reflection**

### **محدودیت Access Control**

Reflection به معنای حذف قوانین Access Control نیست.

اگر یک Member دارای Access Level خصوصی باشد، دسترسی به اطلاعات یا استفاده از آن باید مطابق قواعد `access_context` و Context مربوطه بررسی شود.

بنابراین نمی‌توان فرض کرد Reflection به همه Private Memberها در تمام بخش‌های برنامه دسترسی آزاد می‌دهد.

این مسئله به‌خصوص در طراحی Frameworkهای عمومی اهمیت دارد.

### **محدودیت ODR**

یکی از موضوعات مهم در Reflection رعایت One Definition Rule یا ODR است.

در ++C، Definitionهای مربوط به یک Entity باید با قواعد استاندارد سازگار باشند.

Reflection نیز از این قواعد مستثنا نیست.

برای مثال، اگر در چند Translation Unit از Reflection برای تولید Declarationهای جدید استفاده کنیم، باید مطمئن شویم Declarationهای تولیدشده با قواعد ODR سازگار هستند.

این موضوع در موارد زیر اهمیت بیشتری دارد:

- Header-only Libraryها
- Template Libraryها
- Moduleها
- Generated Typeها
- Inline Functionها

### **ارتباط با Linkage**

Reflection می‌تواند اطلاعات مربوط به Declarationها را استخراج کند؛ اما این موضوع به معنی حذف قواعد Linkage نیست.

برای مثال، Declarationهای دارای External Linkage باید مطابق قواعد استاندارد مدیریت شوند.

همچنین تولید Declaration جدید در Compile Time به‌خودی‌خود تضمین نمی‌کند که تمام نیازهای Linker برطرف شده باشند.

در طراحی Code Generator باید به موارد زیر توجه کرد:

- External Linkage
- Internal Linkage
- Namespace Scope
- ODR
- Name Collision
- Declaration Visibility

### **Reflection و Modules**

Reflection در کنار Modules نیز اهمیت زیادی دارد.

در پروژه‌های مبتنی بر Module باید تفاوت میان Declarationهای قابل دسترسی و Declarationهای صرفاً موجود در Implementation را در نظر گرفت.

Reflection نباید به‌عنوان ابزاری برای مشاهده نامحدود Implementation Details یک Module دیگر در نظر گرفته شود.

همچنین باید توجه داشت که Reachability و Visibility در مدل Moduleهای ++C نقش مهمی در عملیات Reflection دارند.

### **محدودیت Translation Unitها**

Reflection یک مکانیزم برای مشاهده نامحدود تمام Source Codeهای یک پروژه نیست.

اطلاعات قابل دسترسی به قواعد Translation، Declaration Reachability و Context مربوطه وابسته هستند.

بنابراین نمی‌توان فرض کرد که Reflection در یک Translation Unit به‌صورت خودکار تمام Declarationهای موجود در سایر Translation Unitها را مشاهده می‌کند.

برای ساخت ابزارهای بزرگ مبتنی بر Reflection باید معماری پروژه، Moduleها و نحوه اشتراک‌گذاری Declarationها به‌درستی طراحی شوند.

### **هزینه Compile Time**

Reflection معمولاً هزینه Runtime قابل‌توجهی ایجاد نمی‌کند؛ اما این موضوع به معنی رایگان بودن آن نیست.

عملیات Reflection در Compile Time انجام می‌شوند و می‌توانند هزینه Compilation را افزایش دهند.

برای مثال، اگر یک Serializer عمومی برای هزاران Type ساخته شود و هر Type شامل تعداد زیادی Member باشد، پردازش Reflection می‌تواند زمان کامپایل را افزایش دهد.

عوامل مؤثر عبارت‌اند از:

- تعداد Reflection Queryها
- تعداد Typeهای بررسی‌شده
- پیچیدگی Metafunctionها
- تعداد Declarationهای تولیدشده
- عمق Template Instantiation
- حجم داده‌های Compile-time

برای کاهش هزینه‌ها بهتر است:

- Reflectionهای تکراری را بی‌دلیل دوباره محاسبه نکنیم.
- از Metafunctionهای غیرضروری اجتناب کنیم.
- پردازش Reflection را تا حد امکان محدود به Typeهای موردنیاز کنیم.
- از طراحی‌های ساده و قابل‌پیش‌بینی استفاده کنیم.
- تعداد Declarationهای تولیدشده را کنترل کنیم.

### **محدودیت Code Generation**

Reflection یک Preprocessor پیشرفته نیست.

این قابلیت به توسعه‌دهنده اجازه نمی‌دهد هر متن دلخواهی را در Source Code قرار دهد.

Code Generation از طریق Constructهای تعریف‌شده در زبان انجام می‌شود.

برای مثال:

- Splicing برای استفاده از Reflection Valueها
- `define_aggregate` برای تعریف Aggregate
- `data_member_spec` برای تعریف مشخصات Data Memberها

این مکانیزم‌ها با تولید متن خام Source Code تفاوت دارند.

### **تفاوت Reflection با Macro**

Macroها در مرحله Preprocessing عمل می‌کنند.

اما Reflection در مدل Compile-time زبان و با استفاده از اطلاعات ساختاری Declarationها انجام می‌شود.

| ویژگی                   | Macro                            | Reflection                        |
| ----------------------- | -------------------------------- | --------------------------------- |
| زمان اجرا               | Preprocessing                    | Compile Time                      |
| آگاهی از Type           | محدود                            | بله                               |
| استخراج Memberها        | خیر، به‌صورت استاندارد و ساختاری | بله                               |
| استخراج نام Declaration | بر اساس Tokenها                  | بله                               |
| Type Safety             | محدود                            | بیشتر                             |
| تولید کد                | Token Expansion                  | Splicing و Declaration Generation |
| مدیریت ساختار زبان      | سطح Token                        | سطح Language Entity               |

Reflection در بسیاری از موارد جایگزین مناسبی برای Macroهای پیچیده خواهد بود.

اما Macroها همچنان برای بعضی کاربردهای Preprocessing، Conditional Compilation و کنترل Tokenها کاربرد دارند.

### **تفاوت Reflection با Template Metaprogramming**

Template Metaprogramming از زمان ++C98 وجود داشته و در نسخه‌های جدید زبان بسیار قدرتمندتر شده است.

با این حال، Template Metaprogramming به‌تنهایی راه عمومی برای بررسی Declarationهای تعریف‌شده در Source Code نداشت.

Reflection این محدودیت را کاهش می‌دهد.

| ویژگی                              | Template Metaprogramming | Reflection |
| ---------------------------------- | ------------------------ | ---------- |
| پردازش Compile-time                | بله                      | بله        |
| بررسی Type                         | بله                      | بله        |
| بررسی Declarationهای Class         | محدود و غیرعمومی         | بله        |
| استخراج نام Memberها               | خیر، به شکل عمومی        | بله        |
| تولید Type                         | بله                      | بله        |
| تولید Declaration بر اساس Metadata | محدود                    | بله        |

بهترین رویکرد در پروژه‌های مدرن استفاده ترکیبی از این امکانات است.

Reflection برای استخراج اطلاعات ساختاری و Template Metaprogramming برای پردازش Typeها و پیاده‌سازی Generic Logic همچنان مفید است.

### **محدودیت Runtime Reflection**

یکی از اشتباهات رایج این است که تصور شود Reflection در ++C26 تمام قابلیت‌های Reflection در زبان‌هایی مانند Java و C# را ارائه می‌دهد.

چنین چیزی صحیح نیست.

Reflection استاندارد ++C26 به‌صورت عمده برای عملیات زمان کامپایل طراحی شده است.

برای مثال، به‌صورت عمومی نمی‌توان:

- نام تمام Typeهای Load شده در Runtime را دریافت کرد.
- تمام Objectهای موجود در حافظه را پیمایش کرد.
- بر اساس String دلخواه یک Function ناشناخته را فراخوانی کرد.
- ساختار Objectهای خارجی را بدون قرارداد قبلی بررسی کرد.
- Typeهای جدید را مانند سیستم‌های Dynamic Runtime ایجاد کرد.

اگر چنین قابلیت‌هایی موردنیاز باشند، باید از مکانیزم‌های دیگری مانند Registry، Dynamic Loading یا Runtime Metadata استفاده کرد.

## **نکات مربوط به Compiler و پیاده‌سازی**

### **پشتیبانی Compilerها**

از آنجا که Reflection یکی از امکانات جدید ++C26 است، پشتیبانی Compilerها ممکن است با سرعت یکسانی پیشرفت نکند.

همچنین پشتیبانی از بخش‌های مختلف Reflection ممکن است در نسخه‌های مختلف Compiler متفاوت باشد.

بنابراین باید بین این موارد تفاوت قائل شد:

- امکانات پذیرفته‌شده در استاندارد
- امکانات موجود در Working Draft
- امکانات آزمایشی Compiler
- Extensionهای اختصاصی Compiler
- امکانات هنوز پیاده‌سازی‌نشده

وجود یک Feature در پیشنهاد WG21 به‌تنهایی به معنی پشتیبانی کامل همه Compilerها نیست.

### **بررسی Feature Test Macro**

برای بررسی پشتیبانی از قابلیت‌های استاندارد می‌توان از Feature Test Macroها استفاده کرد.

در مورد Reflection باید Macro مربوط به کتابخانه استاندارد بررسی شود:

```cpp
__cpp_lib_reflection
```

مثال:

```cpp
#include <meta>
#include <version>

#if defined(__cpp_lib_reflection)

    // Reflection support is available

#else

    #error Reflection is not supported

#endif
```

مقدار دقیق Feature Test Macro باید بر اساس نسخه استاندارد و پیاده‌سازی مورد استفاده بررسی شود.

### **استفاده از Compiler Explorer**

برای آزمایش کدهای Reflection می‌توان از Compiler Explorer استفاده کرد.

این ابزار امکان اجرای کد با Compilerهای مختلف و بررسی خروجی Compilation را فراهم می‌کند.

برای نمونه، پیاده‌سازی‌های آزمایشی Reflection در پروژه‌های زیر قابل بررسی هستند:

- [Bloomberg Clang Reflection](https://github.com/bloomberg/clang-p2996?utm_source=chatgpt.com)
- [Compiler Explorer](https://godbolt.org/?utm_source=chatgpt.com)

نکته مهم این است که نسخه‌های آزمایشی Compiler ممکن است با آخرین Revision استاندارد تفاوت داشته باشند.

بنابراین کدهایی که در یک Compiler آزمایشی اجرا می‌شوند، لزوماً بدون تغییر در تمام Compilerهای آینده کار نخواهند کرد.

## **توصیه‌های طراحی برای پروژه‌های حرفه‌ای**

### **انتخاب مناسب کاربرد Reflection**

Reflection زمانی بیشترین ارزش را دارد که اطلاعات ساختاری Typeها برای تولید رفتارهای عمومی موردنیاز باشند.

موارد مناسب عبارت‌اند از:

- Serializer عمومی
- Object Mapper
- ORM
- Validation Framework
- RPC Framework
- Binding Generator
- Automatic Registration
- Metadata Extraction

اما اگر یک Type ساده فقط به یک تابع کوچک نیاز داشته باشد، استفاده از Reflection ممکن است پیچیدگی غیرضروری ایجاد کند.

### **جداسازی Metadata از Business Logic**

بهتر است Metadata و Business Logic از یکدیگر جدا باشند.

برای مثال، Annotation می‌تواند مشخص کند یک Member در Serialization استفاده شود؛ اما نحوه اعتبارسنجی یا تبدیل مقدار باید در لایه مناسب Framework پیاده‌سازی شود.

این جداسازی باعث می‌شود کد قابل نگهداری‌تر باشد.

### **طراحی APIهای عمومی**

در طراحی Libraryهای مبتنی بر Reflection باید موارد زیر مشخص باشند:

- Reflection در چه Access Contextی انجام می‌شود؟
- کدام Memberها قابل بررسی هستند؟
- Private Memberها چه رفتاری دارند؟
- آیا Static Memberها بررسی می‌شوند؟
- آیا Base Classها نیز پیمایش می‌شوند؟
- Typeهای Nested چگونه مدیریت می‌شوند؟
- خطاهای Reflection چگونه مدیریت می‌شوند؟
- آیا Metadata باید در Runtime نیز در دسترس باشد؟

### **مدیریت سازگاری نسخه‌ها**

از آنجا که Reflection یک قابلیت جدید است، بهتر است Libraryهای عمومی برای Compilerهای فاقد پشتیبانی کامل نیز راهکار جایگزین داشته باشند.

برای مثال:

- استفاده از Reflection در Compilerهای پشتیبانی‌کننده
- استفاده از Explicit Metadata در نسخه‌های قدیمی‌تر
- استفاده از Code Generation خارجی در صورت نیاز
- فراهم کردن API مشترک برای هر دو مسیر

این رویکرد باعث می‌شود Library به یک Compiler خاص وابسته نشود.

## **جمع‌بندی**

Reflection در ++C26 یکی از مهم‌ترین قابلیت‌های جدید زبان است که مدل Static Metaprogramming را توسعه می‌دهد.

با استفاده از این قابلیت، برنامه می‌تواند اطلاعات ساختاری مربوط به Typeها، Functionها، Memberها، Enumها و Declarationهای مختلف را در زمان کامپایل استخراج کند.

مهم‌ترین اجزای این سیستم عبارت‌اند از:

- `std::meta::info` برای نمایش Reflection Value
- `^^` برای ایجاد Reflection
- `[: ... :]` برای Splicing
- `std::meta` برای Query و پردازش Reflection
- `define_aggregate` برای تعریف Aggregateهای جدید
- `define_static_string` برای تولید Stringهای دارای Static Storage
- `define_static_array` برای تولید Arrayهای دارای Static Storage
- `define_static_object` برای تولید Objectهای دارای Static Storage
- Annotations برای اتصال Metadata به Declarationها
- `std::meta::exception` برای مدیریت خطاهای Reflection

این قابلیت می‌تواند نیاز به بسیاری از Macroها و کدهای تکراری را کاهش دهد و ساخت ابزارهای عمومی و قدرتمندی مانند Serializer، ORM، Validator، RPC Framework و Binding Generator را ساده‌تر کند.

با این حال، Reflection جایگزین کامل Runtime Reflection، Dynamic Loading یا تمام ابزارهای Preprocessing نیست.

همچنین استفاده حرفه‌ای از آن نیازمند توجه به Access Control، ODR، Linkage، Modules، Constant Evaluation و هزینه Compilation است.

در نهایت، مهم‌ترین تغییر Reflection در ++C26 این است که زبان از یک سیستم قدرتمند برای محاسبات و تولید Type در زمان کامپایل، به سمت یک سیستم ساختاریافته‌تر برای **بررسی و تولید Declarationهای واقعی برنامه در زمان کامپایل** حرکت کرده است.

## **منابع و مراجع**

برای مطالعه عمیق‌تر و بررسی جزئیات رسمی استاندارد، منابع زیر پیشنهاد می‌شوند.

### **اسناد رسمی WG21**

- [P2996R13 — Reflection for C++26](https://wg21.link/p2996r13?utm_source=chatgpt.com)
- [P3096R12 — Function Parameter Reflection in Reflection for C++26](https://wg21.link/p3096r12?utm_source=chatgpt.com)
- [P3293R3 — Splicing a base class subobject](https://wg21.link/p3293r3?utm_source=chatgpt.com)
- [P3394R4 — Annotations for Reflection](https://wg21.link/p3394r4?utm_source=chatgpt.com)
- [P3491R3 — define_static\_](https://wg21.link/p3491r3?utm_source=chatgpt.com)
- [P3560R2 — Error Handling in Reflection](https://wg21.link/p3560r2?utm_source=chatgpt.com)
- [P3795R2 — Miscellaneous Reflection Cleanup](https://wg21.link/p3795r2?utm_source=chatgpt.com)

### **منابع تکمیلی**

- [WG21 — C++ Standards Committee](https://www.open-std.org/jtc1/sc22/wg21/?utm_source=chatgpt.com)
- [Bloomberg Clang P2996 Implementation](https://github.com/bloomberg/clang-p2996?utm_source=chatgpt.com)
- [Compiler Explorer](https://godbolt.org/?utm_source=chatgpt.com)
- [cppreference — C++ Reference](https://en.cppreference.com/?utm_source=chatgpt.com)

**توصیه مطالعه:** برای درک معماری Reflection، ابتدا P2996R13 را مطالعه کنید. سپس برای آشنایی با قابلیت‌های تکمیلی به‌ترتیب سراغ P3096R12، P3293R3، P3394R4، P3491R3 و P3560R2 بروید. در نهایت P3795R2 را برای شناخت اصلاحات و هماهنگ‌سازی‌های بعدی API بررسی کنید.

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>