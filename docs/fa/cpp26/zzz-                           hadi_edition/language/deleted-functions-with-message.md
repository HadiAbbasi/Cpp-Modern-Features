<div align="center">

[🇺🇸 English](../../en/cpp26/deleted-functions-with-message.md) | [🇮🇷 فارسی](./deleted-functions-with-message.md)

</div>

---

# **توابع حذف‌شده همراه با پیام تشخیصی در ++C26**

## **مقدمه**

در زبان ++C، قابلیت `= delete` از ++C11 به برنامه‌نویسان اجازه می‌دهد یک تابع را به‌صورت صریح حذف کنند. با استفاده از این قابلیت می‌توان از فراخوانی ناخواسته یک تابع، استفاده از یک overload نامعتبر یا انجام تبدیل‌های ضمنی نامطلوب جلوگیری کرد.

برای مثال، فرض کنید یک API تابعی دارد که دریافت `bool` برای آن مجاز نیست:

```cpp
void process(int value) {
    // Process the integer value
}

void process(bool) = delete;
```

در این مثال، اگر برنامه‌نویس تابع را با یک مقدار `bool` فراخوانی کند، کامپایلر خطا می‌دهد:

```cpp
process(true);
```

اگرچه این رفتار از نظر جلوگیری از خطا کاملاً مناسب است، اما یک مشکل وجود دارد: **کامپایلر الزاماً نمی‌داند چرا این تابع حذف شده است.**

در نتیجه، پیام خطا ممکن است صرفاً اعلام کند که فراخوانی یک تابع حذف‌شده غیرمجاز است؛ درحالی‌که دلیل واقعی حذف تابع، مثلاً جلوگیری از اشتباه در استفاده از API یا هدایت برنامه‌نویس به یک overload صحیح، مشخص نیست.

استاندارد ++C26 با پذیرش پیشنهاد **P2573R2** این محدودیت را برطرف کرده است.

از این نسخه به بعد می‌توان هنگام حذف یک تابع، یک پیام متنی نیز مشخص کرد:

```cpp
void process(bool) = delete("Use process(int) instead.");
```

اکنون کامپایلر علاوه بر اعلام خطا، می‌تواند دلیل مشخص‌شده توسط توسعه‌دهنده API را نیز در Diagnostic نمایش دهد.

این قابلیت به‌خصوص برای توسعه‌دهندگان Library، Framework و APIهای عمومی اهمیت دارد؛ زیرا امکان ارائه خطاهای قابل‌فهم‌تر و راهنمایی مستقیم‌تر به کاربران را فراهم می‌کند.

## **معرفی قابلیت Deleted Functions**

### **مفهوم توابع حذف‌شده**

قابلیت Deleted Functions در ++C11 معرفی شد و به برنامه‌نویس اجازه می‌دهد اعلام کند که یک تابع وجود دارد، اما استفاده از آن مجاز نیست.

ساختار معمول آن به شکل زیر است:

```cpp
return_type function_name(parameters) = delete;
```

برای مثال:

```cpp
class Database {
public:
    Database() = default;

    Database(const Database&) = delete;
    Database& operator=(const Database&) = delete;
};
```

در این کلاس، Copy Constructor و Copy Assignment Operator حذف شده‌اند؛ بنابراین امکان کپی‌کردن اشیای `Database` وجود ندارد.

نکته مهم این است که تابع حذف‌شده همچنان یک Declaration معتبر محسوب می‌شود و در فرآیند Overload Resolution شرکت می‌کند؛ اما اگر انتخاب شود، برنامه Ill-formed خواهد بود.

به همین دلیل، `= delete` صرفاً به معنای مخفی‌کردن یک تابع نیست. این قابلیت بخشی از قرارداد طراحی API است و به کامپایلر اعلام می‌کند که یک عملیات مشخص نباید قابل استفاده باشد.

### **تفاوت Deleted Function با تابع Private**

پیش از معرفی `= delete`، یکی از روش‌های متداول برای جلوگیری از استفاده از توابع، قرار دادن آن‌ها در بخش `private` و تعریف‌نکردن آن‌ها بود.

برای مثال:

```cpp
class NonCopyable {
private:
    NonCopyable(const NonCopyable&);
    NonCopyable& operator=(const NonCopyable&);
};
```

این روش چند محدودیت داشت:

- پیام خطای حاصل معمولاً ارتباط مستقیمی با دلیل ممنوع‌بودن عملیات نداشت.
- تابع همچنان از نظر زبان وجود داشت و صرفاً دسترسی به آن محدود شده بود.
- برای جلوگیری از کپی، به Declarationهای اضافی نیاز بود.
- این روش برای توابع عمومی که باید در Overload Resolution شرکت کنند، راه‌حل مناسبی نبود.

اما در روش مدرن:

```cpp
class NonCopyable {
public:
    NonCopyable(const NonCopyable&) = delete;
    NonCopyable& operator=(const NonCopyable&) = delete;
};
```

هدف دقیقاً مشخص است: این عملیات وجود دارند، اما استفاده از آن‌ها ممنوع است.

از طرف دیگر، قرار دادن تابع حذف‌شده در بخش `public` باعث می‌شود کامپایلر بتواند آن را در فرآیند انتخاب overload بررسی کند و در صورت انتخاب، خطای مربوط به Deleted Function را گزارش دهد.

### **تفاوت مهم میان حذف تابع و عدم تعریف آن**

باید توجه داشت که حذف یک تابع با صرفاً Declaration کردن آن بدون ارائه Definition یکسان نیست.

```cpp
void operation();
```

در این حالت، تابع اعلام شده است، اما اگر استفاده شود و Definition موردنیاز در برنامه وجود نداشته باشد، ممکن است در مرحله Link با خطای Undefined Reference مواجه شویم.

در مقابل:

```cpp
void operation() = delete;
```

استفاده از تابع از همان مرحله Compilation غیرمجاز است.

این تفاوت در طراحی API اهمیت زیادی دارد؛ زیرا `= delete` یک محدودیت صریح در سطح زبان ایجاد می‌کند، نه صرفاً یک مشکل در پیوند برنامه.

## **قابلیت جدید در ++C26**

### **معرفی P2573R2**

پیشنهاد استانداردسازی [P2573R2 – = delete("should have a reason")](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2573r2.html?utm_source=chatgpt.com) توسط Yihe Li ارائه شد و هدف آن افزودن امکان ارائه پیام سفارشی به Declarationهای حذف‌شده بود.

این پیشنهاد در مارس ۲۰۲۴ به مرحله پذیرش در Working Paper استاندارد ++C26 رسید.

ایده اصلی بسیار ساده است:

- رفتار قبلی `= delete;` بدون تغییر باقی می‌ماند.
- امکان اضافه‌کردن یک String Literal به Declaration تابع حذف‌شده فراهم می‌شود.
- کامپایلر باید در Diagnostic حاصل، متن پیام را در نظر بگیرد.
- متن پیام می‌تواند دلیل حذف تابع یا جایگزین مناسب برای آن را توضیح دهد.

نکته مهم این است که این پیشنهاد یک Language Feature است، نه یک قابلیت جدید در Standard Library.

### **تفاوت Syntax قدیمی و جدید**

در ++C11 و نسخه‌های بعدی تا پیش از ++C26، ساختار حذف تابع به این شکل بود:

```cpp
void oldFunction() = delete;
```

در ++C26 می‌توان پیام تشخیصی را نیز اضافه کرد:

```cpp
void oldFunction() = delete("This function is no longer supported.");
```

همچنین استفاده از Syntax قدیمی همچنان کاملاً معتبر است:

```cpp
void functionA() = delete;

void functionB() = delete("Use functionA instead.");
```

در واقع، Syntax جدید جایگزین Syntax قبلی نشده است؛ بلکه یک قابلیت اختیاری به آن اضافه شده است.

### **قواعد نوشتاری و محدودیت‌های Message**

طبق P2573R2، آرگومان `delete` باید دقیقاً یک `unevaluated-string` باشد.

برای استفاده معمول، یک String Literal ساده بهترین انتخاب است:

```cpp
void connect(const char*) = delete(
    "Use connect(std::string_view) instead."
);
```

موارد زیر مجاز نیستند:

```cpp
void functionA() = delete();

void functionB() = delete("Reason", "Another reason");

constexpr const char* reason = "Not supported";

// Invalid: The argument must be an unevaluated-string.
void functionC() = delete(reason);

// Invalid: An expression is not accepted.
void functionD() = delete("Reason " "for deletion" + 0);
```

نکات مهم درباره پیام:

- پیام باید یک `unevaluated-string` باشد؛ بنابراین عبارت‌هایی که در زمان اجرا یا Compile Time محاسبه می‌شوند، جایگزین آن نیستند.
- استفاده از یک String Literal شامل چند بخش مجاور که توسط زبان به یک Literal تبدیل می‌شوند، با محدودیت‌های `unevaluated-string` سازگار است.
- استفاده از Prefixهای مختلف String Literal تابع قواعد استاندارد مربوط به `unevaluated-string` است و نباید فرض کرد هر نوع Encoding برای این کاربرد قابل استفاده است.
- پیام برای محاسبه یا اجرای تابع استفاده نمی‌شود.
- این متن بخشی از رفتار اجرایی برنامه نیست و هیچ Runtime Overhead ایجاد نمی‌کند.

برای مثال، پیام زیر از نظر ساختار یک String Literal معمولی است:

```cpp
void send(int) = delete(
    "Integer values are not supported. "
    "Use send(std::string_view) instead."
);
```

اما این قابلیت به معنای پشتیبانی از یک پیام پویا و وابسته به نوع Template نیست.

### **مفهوم unevaluated-string**

در متن استاندارد، آرگومان پیام با عنوان `unevaluated-string` شناخته می‌شود.

این مفهوم به این معناست که متن موردنظر به‌عنوان یک عبارت اجرایی ارزیابی نمی‌شود؛ بلکه به‌عنوان محتوای متنی برای Diagnostic در نظر گرفته می‌شود.

بنابراین، برخلاف یک تابع معمولی، امکان استفاده از Function Call برای تولید پیام وجود ندارد.

برای مثال:

```cpp
consteval auto makeMessage() {
    return "This operation is unavailable.";
}

// Invalid: A function call is not an unevaluated-string.
void operation() = delete(makeMessage());
```

این محدودیت با طراحی فعلی P2573R2 هماهنگ است.

در واقع، اگرچه ++C26 در حوزه‌هایی مانند `static_assert` با پذیرش P2741R3 امکان استفاده از Compile-Time Generated Message را گسترش داده است، این قابلیت به‌صورت خودکار به `= delete` تعمیم داده نشده است.

### **نحوه نمایش Diagnostic در کامپایلر**

یکی از اهداف اصلی P2573R2 این است که پیام ارائه‌شده توسط توسعه‌دهنده در Diagnostic مربوط به فراخوانی تابع حذف‌شده نمایش داده شود.

برای مثال:

```cpp
void save(int) = delete(
    "Saving integer values is forbidden. "
    "Use save(std::string_view) instead."
);

int main() {
    save(42);
}
```

یک Diagnostic فرضی می‌تواند به شکل زیر باشد:

```plaintext
error: call to deleted function 'save':
       Saving integer values is forbidden.
       Use save(std::string_view) instead.

note: function has been explicitly deleted here
```

البته این خروجی صرفاً نمونه‌ای برای نمایش مفهوم است و قالب دقیق پیام به کامپایلر وابسته خواهد بود.

در متن پیشنهادی استاندارد، یک Recommended Practice وجود دارد که توصیه می‌کند Diagnostic حاصل، متن `unevaluated-string` را نیز شامل شود.

این تفاوت بسیار مهم است:

- غیرمجازبودن فراخوانی تابع، الزام استاندارد زبان است.
- توصیه به نمایش متن پیام در Diagnostic، Recommended Practice است.
- قالب دقیق نمایش، محل قرارگیری متن و نحوه شکستن خطوط، به Implementation کامپایلر وابسته است.

بنابراین نباید فرض کرد تمام کامپایلرها دقیقاً یک خروجی یکسان تولید می‌کنند.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://open-std.org\&sz=32)

open-std.org+1



## **کاربرد در طراحی API**

### **توضیح دلیل حذف Overloadها**

یکی از مهم‌ترین کاربردهای این قابلیت، توضیح دلیل حذف یک Overload خاص است.

فرض کنید یک کلاس برای دریافت داده، چند Overload دارد:

```cpp
#include <string_view>

class DataProcessor {
public:
    void process(int value) {
        // Process integer data
    }

    void process(std::string_view value) {
        // Process textual data
    }

    void process(bool) = delete(
        "Boolean input is not supported. "
        "Use an integer or a string_view explicitly."
    );
};
```

در این طراحی، استفاده از `bool` به‌صورت مستقیم ممنوع شده است:

```cpp
int main() {
    DataProcessor processor;

    processor.process(100);
    processor.process("Hello");

    processor.process(true); // Compilation error
}
```

دلیل استفاده از Deleted Overload در اینجا جلوگیری از انتخاب ناخواسته Overload مربوط به `int` است.

در ++C، نوع `bool` می‌تواند به‌صورت Implicit به `int` تبدیل شود. در نتیجه، بدون Deleted Overload ممکن است فراخوانی `process(true)` به تابعی هدایت شود که برای دریافت مقادیر Boolean طراحی نشده است.

با اضافه‌کردن Overload حذف‌شده، کامپایلر می‌تواند انتخاب نامناسب را تشخیص دهد و دلیل ممنوعیت آن را گزارش کند.

### **جلوگیری از تبدیل‌های ضمنی نامطلوب**

یکی از کاربردهای کلاسیک `= delete` جلوگیری از Implicit Conversionهای نامناسب است.

برای مثال:

```cpp
class File {
public:
    File(const char* path) {
        // Open file
    }

    File(bool) = delete(
        "Boolean values cannot be used as file paths."
    );
};
```

اکنون کد زیر غیرمجاز خواهد بود:

```cpp
File file(true);
```

این روش زمانی مفید است که یک نوع داده بتواند از طریق Implicit Conversion وارد یک API شود، اما از نظر معنایی برای آن API معتبر نباشد.

توجه داشته باشید که حذف یک Overload فقط زمانی مؤثر است که همان Overload در فرآیند Overload Resolution انتخاب شود.

### **حذف Constructorهای نامعتبر**

در طراحی کلاس‌ها، ممکن است بخواهیم برخی روش‌های ساخت Object را به‌صورت صریح ممنوع کنیم.

برای مثال:

```cpp
#include <string_view>

class User {
public:
    explicit User(std::string_view username) {
        // Initialize user
    }

    User(const char*) = delete(
        "Use std::string_view explicitly."
    );

    User(bool) = delete(
        "A Boolean value cannot represent a username."
    );
};
```

در این مثال، Constructorهای حذف‌شده از ایجاد Object با ورودی‌های نامعتبر جلوگیری می‌کنند.

```cpp
int main() {
    User user1(std::string_view{"Hadi"});

    User user2("Hadi"); // Compilation error
    User user3(true);   // Compilation error
}
```

نکته طراحی این است که حذف Constructor باید با دقت انجام شود؛ زیرا Constructorهای مختلف می‌توانند در Overload Resolution با یکدیگر رقابت کنند.

برای مثال، اگر Constructor مربوط به `const char*` حذف نمی‌شد، امکان تبدیل String Literal به `std::string_view` می‌توانست مسیر دیگری برای ساخت Object فراهم کند.

### **مدیریت Conversion Operatorها**

این قابلیت برای Conversion Operatorها نیز کاربرد دارد.

فرض کنید یک کلاس امکان تبدیل به چند نوع مختلف را دارد، اما تبدیل به `bool` باید ممنوع باشد:

```cpp
class Resource {
public:
    operator int() const {
        return 42;
    }

    operator bool() const = delete(
        "Implicit conversion to bool is not supported."
    );
};
```

در چنین شرایطی، اگر یک Context به تبدیل `Resource` به `bool` نیاز داشته باشد و این Conversion Operator انتخاب شود، برنامه با خطای Compilation مواجه خواهد شد.

برای مثال:

```cpp
int main() {
    Resource resource;

    bool state = resource; // Compilation error
}
```

با این حال، در طراحی APIهای مدرن معمولاً باید ابتدا بررسی کرد که آیا اصلاً وجود چنین Conversion Operatorهایی ضروری است یا خیر.

گاهی حذف Conversionهای ضمنی و استفاده از `explicit operator bool()` یا طراحی یک تابع دسترسی مستقل، انتخاب مناسب‌تری است.

### **استفاده در Template Overloadها**

یکی از کاربردهای پیشرفته این قابلیت، ارائه پیام تشخیصی برای Template Overloadهای حذف‌شده است.

فرض کنید یک Factory Function برای ساخت Object داریم و نمی‌خواهیم از یک Rvalue Reference استفاده شود؛ زیرا Object ساخته‌شده ممکن است به یک Temporary Object ارجاع دهد.

```cpp
#include <type_traits>
#include <utility>

template<typename T>
class ReferenceWrapper {
public:
    explicit ReferenceWrapper(T& value)
        : value_(value) {}

private:
    T& value_;
};

template<typename T>
ReferenceWrapper<T> makeReference(T& value) {
    return ReferenceWrapper<T>(value);
}

template<typename T>
ReferenceWrapper<T> makeReference(T&&) = delete(
    "Cannot create a reference wrapper from an rvalue. "
    "The referenced object may be destroyed immediately."
);
```

در این مثال، Overload اول برای Lvalueها و Overload دوم برای Rvalueها در نظر گرفته شده است.

```cpp
int main() {
    int value = 100;

    auto ref1 = makeReference(value);

    auto ref2 = makeReference(200); // Compilation error
}
```

در این طراحی، به‌جای اینکه کاربر در نهایت با یک Reference Dangling مواجه شود، خطا در زمان Compilation تشخیص داده می‌شود.

البته در پیاده‌سازی‌های واقعی باید درباره Type Deduction، Reference Collapsing و محدودیت‌های Template نیز دقت کافی داشت.

### **تفاوت Deleted Overload و Constraints**

در ++C20، قابلیت Concepts و Requires امکان محدودکردن مجموعه Overloadهای قابل انتخاب را فراهم کرده است.

برای مثال:

```cpp
#include <concepts>

template<typename T>
concept SupportedType = std::integral<T> &&
                        !std::same_as<T, bool>;

template<SupportedType T>
void process(T value) {
    // Process supported integral types
}
```

در این طراحی، `bool` اساساً شرایط انتخاب Overload را ندارد.

اما تفاوت مهمی بین Constraints و Deleted Functions وجود دارد:

| ویژگی                               | Deleted Overload | Constraints                               |
| ----------------------------------- | ---------------- | ----------------------------------------- |
| شرکت در Overload Resolution         | بله              | فقط در صورت Satisfied بودن Constraints    |
| امکان انتخاب و سپس ایجاد خطا        | بله              | خیر، اگر Constraint برقرار نباشد          |
| نمایش پیام سفارشی برای حذف          | با ++C26         | مستقیماً از طریق Constraint فراهم نمی‌شود |
| مناسب برای ممنوعیت صریح یک ورودی    | بله              | بله                                       |
| امکان ارائه دلیل مشخص در Diagnostic | بله              | به‌صورت مستقیم و استاندارد تضمین نشده است |

برای درک بهتر، این دو طراحی را مقایسه کنید:

**روش اول: استفاده از Deleted Overload**

```cpp
void process(int) {
    // Process integer
}

void process(bool) = delete(
    "Boolean values are not supported."
);
```

**روش دوم: استفاده از Concepts**

```cpp
#include <concepts>

template<typename T>
requires std::integral<T> && !std::same_as<T, bool>
void process(T value) {
    // Process supported integer types
}
```

در روش اول، Overload مربوط به `bool` وجود دارد و در فرآیند انتخاب شرکت می‌کند؛ اما انتخاب آن باعث خطا می‌شود.

در روش دوم، تابع برای `bool` واجد شرایط نیست و از مجموعه Overloadهای قابل انتخاب کنار گذاشته می‌شود.

بنابراین:

- زمانی که می‌خواهید یک ورودی مشخص را صریحاً ممنوع کنید و دلیل آن را به کاربر نشان دهید، Deleted Overload انتخاب مناسبی است.
- زمانی که می‌خواهید مجموعه ورودی‌های معتبر را با قواعد عمومی و قابل ترکیب تعریف کنید، Concepts معمولاً انتخاب بهتری است.
- در برخی APIها می‌توان از ترکیب این دو روش استفاده کرد؛ البته باید مراقب بود Deleted Overload با Constraints باعث رفتار غیرمنتظره در Overload Resolution نشود.

## **مقایسه Deprecation و Deletion**

### **تفاوت Deprecated Function و Deleted Function**

یکی از نکات مهم در طراحی API این است که `[[deprecated]]` و `= delete` دو هدف متفاوت دارند.

ویژگی `[[deprecated]]` از ++C14 در دسترس است و به برنامه‌نویس اجازه می‌دهد اعلام کند که استفاده از یک API دیگر توصیه نمی‌شود؛ اما همچنان امکان استفاده از آن وجود دارد.

در مقابل، `= delete` استفاده از تابع را غیرمجاز می‌کند.

برای مثال:

```cpp
class Network {
public:
    [[deprecated("Use connect() instead.")]]
    void oldConnect() {
        // Legacy implementation
    }

    void connect() {
        // Modern implementation
    }
};
```

در این حالت، استفاده از `oldConnect` معمولاً Warning تولید می‌کند، اما Compilation همچنان امکان‌پذیر است.

اکنون فرض کنید پس از چند نسخه، تصمیم بگیریم این API را به‌طور کامل حذف کنیم:

```cpp
class Network {
public:
    void oldConnect() = delete(
        "This API has been removed. "
        "Use connect() instead."
    );

    void connect() {
        // Modern implementation
    }
};
```

از این مرحله به بعد، استفاده از `oldConnect` باعث خطای Compilation خواهد شد.

### **استراتژی تدریجی حذف APIهای قدیمی**

یکی از کاربردهای مهم P2573R2، مدیریت چرخه عمر APIها است.

برای مثال، می‌توان یک API را در چند مرحله از چرخه توسعه خارج کرد:

1. **مرحله اول: معرفی API جدید**

   API جدید در کنار API قدیمی ارائه می‌شود.
   ```cpp
   void connect();
   void oldConnect();
   ```
2. **مرحله دوم: اعلام Deprecation**

   استفاده از API قدیمی با Warning همراه می‌شود.
   ```cpp
   [[deprecated("Use connect() instead.")]]
   void oldConnect();
   ```
3. **مرحله سوم: حذف API قدیمی**

   در نسخه بعدی، استفاده از API قدیمی غیرمجاز می‌شود.
   ```cpp
   void oldConnect() = delete(
       "This API was removed. Use connect() instead."
   );
   ```

این استراتژی برای Libraryهای عمومی اهمیت زیادی دارد؛ زیرا به کاربران فرصت مهاجرت می‌دهد و در نهایت دلیل حذف API را نیز به‌صورت مستقیم در Diagnostic نمایش می‌دهد.

نکته مهم این است که `[[deprecated]]` و `= delete` جایگزین یکدیگر نیستند. اولی یک هشدار درباره استفاده از API است و دومی یک محدودیت قطعی در سطح زبان.

## **نکات پیشرفته در رفتار Deleted Functions**

### **تأثیر بر Overload Resolution**

یکی از مهم‌ترین ویژگی‌های Deleted Function این است که برخلاف یک تابع ناموجود یا تابعی که Constraints آن برقرار نیست، همچنان در Overload Resolution شرکت می‌کند.

برای مثال:

```cpp
void print(int) {
    // Print integer
}

void print(double) {
    // Print floating-point value
}

void print(bool) = delete(
    "Use an integer or floating-point value."
);
```

در فراخوانی زیر:

```cpp
print(true);
```

تابع حذف‌شده `print(bool)` بهترین Candidate است؛ بنابراین انتخاب می‌شود و برنامه Ill-formed خواهد بود.

نکته مهم این است که کامپایلر صرفاً به دلیل وجود یک تابع حذف‌شده، آن را از Overload Set کنار نمی‌گذارد.

این رفتار در طراحی API بسیار مفید است؛ زیرا می‌توان از انتخاب یک Overload نامطلوب جلوگیری کرد، حتی اگر تبدیل ضمنی دیگری نیز در دسترس باشد.

### **رفتار در Ambiguous Overloadها**

اضافه‌کردن Deleted Overload همیشه تضمین نمی‌کند که پیام سفارشی آن نمایش داده شود.

برای مثال:

```cpp
void process(long) = delete(
    "Use process(int) instead."
);

void process(unsigned long) = delete(
    "Use process(int) instead."
);
```

در چنین شرایطی، بسته به نوع آرگومان، ممکن است چند Candidate در Overload Resolution وضعیت یکسانی داشته باشند.

اگر نتیجه Ambiguous Overload باشد، Diagnostic مربوط به Ambiguity گزارش می‌شود، نه الزاماً پیام اختصاصی یکی از توابع حذف‌شده.

بنابراین برای طراحی پیام‌های تشخیصی قابل‌اعتماد، باید مجموعه Overloadها به‌گونه‌ای طراحی شود که تابع حذف‌شده موردنظر واقعاً بهترین Candidate باشد.

### **تشکیل Pointer به تابع حذف‌شده**

یکی از نکات کمتر شناخته‌شده در استاندارد این است که ممنوعیت استفاده از Deleted Function فقط به فراخوانی مستقیم محدود نمی‌شود.

برای مثال:

```cpp
void operation() = delete(
    "This operation is not available."
);

int main() {
    auto* ptr = &operation;
}
```

این کد نیز Ill-formed است؛ زیرا تشکیل Pointer به یک تابع حذف‌شده، ارجاع به آن تابع محسوب می‌شود.

همچنین این محدودیت در Referenceهای موجود در Expressionهای Unevaluated نیز می‌تواند اعمال شود.

برای مثال:

```cpp
#include <type_traits>

void operation() = delete(
    "This operation is not available."
);

// This declaration is ill-formed.
using Result = decltype(operation());
```

البته یک استثنای مهم نیز وجود دارد: صرفاً Implicit ODR-use یک Virtual Function به‌خودی‌خود به معنای Reference ممنوع به آن تابع نیست.

این جزئیات در بند Deleted Definitions استاندارد توضیح داده شده‌اند.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://open-std.org\&sz=32)

open-std.org



### **رفتار در Virtual Functions و Override**

قواعد معمول Deleted Functions برای Virtual Functions نیز برقرار هستند.

برای مثال:

```cpp
struct Base {
    virtual void execute() = delete(
        "Execution is not supported by Base."
    );
};

struct Derived : Base {
    void execute() override = delete(
        "Execution is not supported by Derived."
    );
};
```

در این مثال، تابع Virtual در کلاس پایه حذف شده و کلاس مشتق نیز Override حذف‌شده‌ای ارائه کرده است.

طبق طراحی P2573R2، امکان ارائه پیام متفاوت در Override وجود دارد.

همچنین تفاوت یا نبود پیام در Declarationهای Override نباید باعث تغییر معنای اصلی تابع حذف‌شده شود.

نکته مهم این است که Deleted Function نمی‌تواند با یک Override معمولی و غیرحذف‌شده جایگزین شود؛ قواعد مربوط به Deleted Virtual Functions همچنان باید رعایت شوند.

## **محدودیت‌ها و اشتباهات رایج**

### **تصور اشتباه درباره اجرای پیام در زمان Compilation**

پیام ارائه‌شده به `= delete` یک عبارت اجرایی نیست.

```cpp
void operation() = delete(
    "This operation is unavailable."
);
```

در اینجا هیچ تابعی برای تولید پیام فراخوانی نمی‌شود و هیچ Runtime Cost وجود ندارد.

پیام صرفاً اطلاعاتی است که کامپایلر می‌تواند در Diagnostic استفاده کند.

### **تصور اشتباه درباره تضمین قالب Diagnostic**

استاندارد، قالب دقیق Diagnostic را مشخص نمی‌کند.

برای مثال، ممکن است یک کامپایلر پیام را در همان خط خطا نمایش دهد و کامپایلر دیگری آن را در خط جداگانه‌ای قرار دهد.

همچنین ممکن است یک IDE یا Build System نحوه نمایش پیام را تغییر دهد.

بنابراین نباید در ابزارهای خود به متن دقیق خروجی یک کامپایلر وابسته شوید.

### **استفاده از پیام‌های طولانی و مبهم**

یکی از اشتباهات رایج، نوشتن پیام‌های طولانی است که دلیل حذف تابع را به‌روشنی بیان نمی‌کنند.

برای مثال:

```cpp
void process(bool) = delete(
    "This function should not be called because "
    "there are several reasons related to the internal "
    "implementation and design of this library."
);
```

بهتر است پیام کوتاه، دقیق و راه‌حل‌محور باشد:

```cpp
void process(bool) = delete(
    "Boolean input is not supported. Use process(int)."
);
```

یک پیام مناسب معمولاً سه ویژگی دارد:

- مشخص می‌کند چه عملی غیرمجاز است.
- دلیل مهم محدودیت را بیان می‌کند.
- در صورت امکان، جایگزین صحیح را معرفی می‌کند.

### **استفاده از Deleted Function به‌جای Validation**

`= delete` برای محدودیت‌هایی مناسب است که در سطح Type System و Overload Resolution قابل تشخیص هستند.

اما برای اعتبارسنجی داده‌هایی که مقدار آن‌ها فقط در Runtime مشخص می‌شود، مناسب نیست.

برای مثال، اگر یک تابع فقط مقادیر مثبت را قبول می‌کند، حذف یک Overload نمی‌تواند به‌تنهایی این محدودیت را برای تمام ورودی‌ها اعمال کند.

```cpp
void setValue(int value) {
    if (value <= 0) {
        throw std::invalid_argument(
            "Value must be positive."
        );
    }
}
```

در چنین شرایطی، Runtime Validation همچنان ضروری است.

### **محدودیت پیام‌های پویا**

در نسخه فعلی این قابلیت، پیام باید `unevaluated-string` باشد.

بنابراین نمی‌توان پیام را براساس نوع Template، مقدار پارامتر یا یک Compile-Time Computation تولید کرد.

برای مثال، چنین ایده‌ای در P2573R2 پشتیبانی نمی‌شود:

```cpp
template<typename T>
void process(T) = delete(
    getTypeName<T>()
);
```

برای تولید پیام‌های پیچیده و وابسته به Template، باید از امکانات دیگری مانند `static_assert` در Context مناسب استفاده کرد؛ البته این روش از نظر محل وقوع خطا و رفتار با Deleted Overload یکسان نیست.

### **تفاوت پیام تشخیصی با SFINAE**

یکی از نکات مهم این است که Deleted Function یک ابزار SFINAE نیست.

اگر یک تابع حذف‌شده در Overload Resolution انتخاب شود، استفاده از آن باعث Ill-formed شدن برنامه خواهد شد.

در مقابل، اگر یک Template با Constraints نامعتبر باشد، ممکن است از مجموعه Candidateهای قابل انتخاب کنار گذاشته شود و Overload دیگری انتخاب شود.

این تفاوت در طراحی Generic APIها اهمیت زیادی دارد.

اگر هدف، حذف یک Candidate از فرآیند انتخاب است، از Constraints و Concepts استفاده کنید.

اگر هدف، انتخاب یک Candidate مشخص و سپس ارائه خطای معنادار درباره ممنوعیت استفاده از آن است، Deleted Function مناسب‌تر خواهد بود.

## **سازگاری کامپایلرها و Portability**

### **معرفی Feature-Test Macro**

یکی از تغییرات مهم P2573R2 معرفی Macro جدیدی برای تشخیص پشتیبانی کامپایلر از Deleted Functions همراه با پیام است.

نام این Macro به شکل زیر است:

```cpp
__cpp_deleted_function
```

مقدار استانداردشده آن:

```cpp
202403L
```

بنابراین برای بررسی پشتیبانی از این قابلیت می‌توان از Preprocessor استفاده کرد:

```cpp
#if defined(__cpp_deleted_function) && \
    __cpp_deleted_function >= 202403L

    #define HAS_DELETED_FUNCTION_MESSAGES 1

#else

    #define HAS_DELETED_FUNCTION_MESSAGES 0

#endif
```

این Macro یک Feature-Test Macro در سطح زبان است و به Standard Library وابستگی ندارد.

همچنین باید توجه داشت که این Macro برای قابلیت Deleted Functions تعریف شده است و صرفاً به یک نوع خاص از تابع یا Constructor محدود نیست.

### **وضعیت پشتیبانی کامپایلرها**

بر اساس اطلاعات منتشرشده در مستندات پشتیبانی استانداردها، وضعیت پیاده‌سازی این قابلیت به شکل زیر گزارش شده است:

| کامپایلر | نسخه                    | وضعیت                 |
| -------- | ----------------------- | --------------------- |
| GCC      | 15                      | پشتیبانی شده          |
| Clang    | 19                      | پشتیبانی شده          |
| MSVC     | نیازمند بررسی نسخه جاری | وضعیت قطعی تأیید نشده |

در مورد GCC، پیاده‌سازی این قابلیت در شاخه GCC 15 انجام شده است.

در مورد Clang نیز پیاده‌سازی P2573R2 در فرآیند توسعه Clang 19 اضافه شده است.

برای بررسی آخرین وضعیت، منابع زیر مفید هستند:

- [GCC C++ Standards Support](https://gcc.gnu.org/projects/cxx-status.html?utm_source=chatgpt.com)
- [C++26 Compiler Support Matrix](https://cppref.cc/docs/cpp/library/compiler_support/26/?utm_source=chatgpt.com)
- [Clang P2573R2 Implementation](https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20240408/565843.html?utm_source=chatgpt.com)

نکته مهم این است که صرفاً انتخاب `-std=c++26` یا `-std=c++2c` تضمین نمی‌کند که تمام قابلیت‌های ++C26 در کامپایلر موردنظر پیاده‌سازی شده باشند.

به همین دلیل، استفاده از Feature-Test Macro روش مناسب‌تری برای بررسی این قابلیت است.

### **نمونه آزمایش پشتیبانی کامپایلر**

برای بررسی عملی می‌توان برنامه زیر را کامپایل کرد:

```cpp
#include <iostream>

#if defined(__cpp_deleted_function) && \
    __cpp_deleted_function >= 202403L

void process(bool) = delete(
    "Boolean values are not supported. Use process(int)."
);

#else

#error "Compiler does not support P2573R2."

#endif

int main() {
    std::cout << "P2573R2 is supported.\n";
}
```

در صورت پشتیبانی کامپایلر، برنامه بدون مشکل کامپایل می‌شود.

اگر کامپایلر از این قابلیت پشتیبانی نکند، پیام مربوط به `#error` نمایش داده خواهد شد.

توجه کنید که برای مشاهده Diagnostic سفارشی، باید تابع حذف‌شده را فراخوانی کنید؛ صرف Declaration کردن آن خطایی ایجاد نمی‌کند.

## **ارتباط با سایر قابلیت‌های Diagnostic در ++C**

### **مقایسه امکانات پیام سفارشی**

قابلیت جدید ++C26 بخشی از روند توسعه امکانات Diagnostic در زبان ++C است.

در نسخه‌های مختلف استاندارد، امکان ارائه پیام سفارشی به مکانیزم‌های مختلف اضافه شده است.

| قابلیت                                | نسخه استاندارد | کاربرد                                     |
| ------------------------------------- | -------------- | ------------------------------------------ |
| `static_assert(condition, "message")` | ++C11          | تولید Compile-Time Error                   |
| `[[deprecated("message")]]`           | ++C14          | ارائه دلیل Deprecation                     |
| `[[nodiscard("message")]]`            | ++C20          | ارائه دلیل Warning برای نادیده‌گرفتن نتیجه |
| `= delete("message")`                 | ++C26          | ارائه دلیل ممنوعیت استفاده از تابع         |

برای مثال، `static_assert` برای بررسی شرط‌های زمان کامپایل مناسب است:

```cpp
static_assert(sizeof(int) >= 4,
              "Integer type must be at least 4 bytes.");
```

ویژگی `[[deprecated]]` برای اعلام قدیمی‌شدن یک API کاربرد دارد:

```cpp
[[deprecated("Use newFunction() instead.")]]
void oldFunction();
```

ویژگی `[[nodiscard]]` نیز برای جلوگیری از نادیده‌گرفتن نتیجه یک تابع استفاده می‌شود:

```cpp
[[nodiscard("The result must be checked.")]]
int calculate();
```

اما قابلیت جدید `= delete("message")` برای توضیح دلیل غیرمجازبودن یک عملیات مشخص طراحی شده است.

بنابراین این امکانات با وجود شباهت در ارائه پیام سفارشی، اهداف متفاوتی دارند و نباید به‌جای یکدیگر استفاده شوند.

## **جمع‌بندی**

قابلیت Deleted Functions with Diagnostic Messages یکی از بهبودهای کاربردی ++C26 است که با پیشنهاد P2573R2 معرفی شده است.

پیش از این، `= delete` امکان جلوگیری از استفاده از یک تابع را فراهم می‌کرد، اما توسعه‌دهنده API ابزار مستقیمی برای توضیح دلیل این محدودیت در Diagnostic کامپایلر نداشت.

با اضافه‌شدن Syntax جدید:

```cpp
void function() = delete("Reason for deletion.");
```

اکنون می‌توان علاوه بر ممنوع‌کردن یک عملیات، دلیل آن را نیز در کنار خطای کامپایل به کاربر منتقل کرد.

مهم‌ترین کاربردهای این قابلیت عبارت‌اند از:

- جلوگیری از Implicit Conversionهای نامطلوب.
- ارائه پیام‌های معنادار برای Deleted Overloadها.
- توضیح دلیل حذف Constructorها و Conversion Operatorها.
- راهنمایی کاربران برای انتخاب API جایگزین.
- مدیریت تدریجی چرخه عمر APIهای قدیمی.
- بهبود تجربه توسعه‌دهندگان Library و Framework.

از دیدگاه طراحی API، نکته اصلی این است که Deleted Function صرفاً ابزاری برای جلوگیری از استفاده نیست؛ بلکه می‌تواند بخشی از مستندات اجرایی و قابل‌مشاهده API در زمان Compilation نیز باشد.

## **منابع و مراجع**

### **مقالات استانداردسازی WG21**

- **P2573R2:** [= delete("should have a reason")](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2573r2.html?utm_source=chatgpt.com) — پیشنهاد اصلی معرفی پیام تشخیصی برای Deleted Functions.
- **P2573R1:** [نسخه قبلی پیشنهاد](https://open-std.org/JTC1/SC22/WG21/docs/papers/2023/p2573r1.html?utm_source=chatgpt.com) — نسخه اولیه‌تر پیشنهاد.
- **P2741R3:** [user-generated static_assert messages](https://wg21.link/P2741R3?utm_source=chatgpt.com) — توسعه پیام‌های Compile-Time در `static_assert`.
- **N2346:** [Deleted Functions](https://wg21.link/N2346?utm_source=chatgpt.com) — مبانی اولیه معرفی Deleted Functions در ++C11.

### **مستندات و پیاده‌سازی کامپایلرها**

- [GCC C++ Standards Support](https://gcc.gnu.org/projects/cxx-status.html?utm_source=chatgpt.com)
- [Clang Implementation of P2573R2](https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20240408/565843.html?utm_source=chatgpt.com)
- [C++ Feature-Test Macros](https://cppreference.net/cpp/experimental/feature_test.html?utm_source=chatgpt.com)

### **نکته استانداردسازی**

پیشنهاد P2573R2 در نشست مارس ۲۰۲۴ مورد موافقت قرار گرفت و تغییرات آن در Working Paper استاندارد ++C26 پذیرفته شد. این قابلیت یک توسعه افزایشی در Language Core است و رفتار اجرایی Deleted Functions قبلی را تغییر نمی‌دهد.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://open-std.org\&sz=32)

open-std.org+1


---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>