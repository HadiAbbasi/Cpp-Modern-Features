<div align="center">

[🇺🇸 English](../../en/cpp26/trivial-unions.md) | [🇮🇷 فارسی](./trivial-unions.md)

</div>

---

# **مفهوم Trivial Unions در ++C26**

## **مقدمه**

یکی از تغییرات مهم ++C26 در مدل حافظه و مدیریت Lifetime، اصلاح قوانین مربوط به `union` است. این تغییرات با هدف ساده‌تر کردن استفاده از `union` برای ایجاد Uninitialized Storage و پیاده‌سازی ساختارهای داده‌ای با حافظه ثابت (مانند `std::inplace_vector`) ارائه شده‌اند.

در استانداردهای قبلی ++C، استفاده از `union` برای نگهداری اعضایی که Constructor یا Destructor غیرساده (Non-trivial) داشتند، با محدودیت‌هایی همراه بود. در بسیاری از موارد، حتی اگر قصد ما صرفاً رزرو حافظه برای یک شیء بود و نمی‌خواستیم آن را در همان لحظه Construct کنیم، Compiler اجازه ایجاد `union` را نمی‌داد.

برای حل این مشکلات، پیشنهاد استانداردسازی [P3074R7 – Trivial Unions](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3074r7.html?utm_source=chatgpt.com) ارائه شد که در فوریه ۲۰۲۵ به Working Draft استاندارد ++C26 اضافه شد.

پس از آن، پیشنهاد [P3726R2 – Adjustments to Union Lifetime Rules](https://www.open-std.org/Jtc1/sc22/wg21/docs/papers/2026/p3726r2.html?utm_source=chatgpt.com) برخی از قوانین مربوط به Lifetime را اصلاح کرد تا مشکلاتی در Constant Evaluation، Template Argument و ABI ایجاد نشود.

نکته مهم این است که برای شناخت رفتار نهایی ++C26 باید این دو پیشنهاد را در کنار یکدیگر بررسی کنیم؛ زیرا P3726R2 بخشی از رفتار اولیه P3074R7 را تغییر داده است.

در این آموزش، ابتدا محدودیت‌های قبلی `union` را بررسی می‌کنیم و سپس تغییرات جدید، نحوه مدیریت Lifetime، کاربردهای عملی و تفاوت آن با `std::variant` را توضیح می‌دهیم.

## **مفهوم Union و مدل حافظه آن**

برای درک تغییرات ++C26، ابتدا باید مدل حافظه `union` را مرور کنیم.

در ++C، یک `union` نوعی User-defined type است که چندین Member را در یک فضای حافظه مشترک قرار می‌دهد.

برای مثال:

```cpp
union Data {
    int number;
    float decimal;
    char character;
};
```

در این ساختار، سه Member تعریف شده‌اند:

- `number`
- `decimal`
- `character`

اما برخلاف `struct`، حافظه این سه Member به‌صورت مستقل تخصیص داده نمی‌شود. تمام آن‌ها از یک فضای حافظه مشترک استفاده می‌کنند.

بنابراین، اندازه یک `union` معمولاً برابر با اندازه بزرگ‌ترین Member آن، با در نظر گرفتن Alignment موردنیاز، خواهد بود.

```cpp
#include <iostream>

union Data {
    int number;
    double decimal;
    char character;
};

int main() {
    std::cout << sizeof(Data) << '\n';
}
```

### **مفهوم Active Member**

یکی از مهم‌ترین مفاهیم در استفاده از `union`، مفهوم Active Member است.

در هر لحظه، یک یا چند Member نمی‌توانند به‌صورت مستقل و هم‌زمان در نقش Active Member یک `union` معمولی قرار بگیرند. در واقع، در مدل استاندارد، حداکثر یک Member از هر Union می‌تواند Active باشد.

برای مثال:

```cpp
union Data {
    int number;
    double decimal;
};

int main() {
    Data data;

    data.number = 42;

    data.decimal = 3.14;
}
```

در این مثال:

- ابتدا با نوشتن در `number`، Lifetime این Member آغاز می‌شود و به Active Member تبدیل می‌شود.
- سپس با نوشتن در `decimal`، Lifetime مربوط به `decimal` آغاز شده و Active Member تغییر می‌کند.

نکته مهم این است که تغییر Active Member صرفاً به معنای تغییر مقدار یک متغیر نیست؛ بلکه ممکن است باعث پایان Lifetime یک Object و شروع Lifetime مربوط به Object دیگری شود.

این موضوع در مدیریت منابع، Constructorها و Destructorها اهمیت بسیار زیادی دارد.

## **محدودیت‌های Union پیش از ++C26**

### **قوانین Constructor پیش از ++C26**

در استانداردهای پیش از ++C26، Default Constructor مربوط به یک `union` معمولاً در صورتی Trivial بود که تمام Variant Memberهای آن Trivial Default Constructor داشتند.

اگر حتی یکی از Memberها دارای Non-trivial Default Constructor بود، Default Constructor پیش‌فرض `union` به‌صورت Deleted تعریف می‌شد.

برای مثال:

```cpp
#include <string>

union Data {
    int number;
    std::string text;
};

int main() {
    Data data; // Error before C++26
}
```

دلیل این محدودیت، وجود `std::string` است.

نوع `std::string` دارای Non-trivial Default Constructor است. بنابراین، طبق قوانین قبلی، Compiler نمی‌توانست Default Constructor پیش‌فرض `Data` را به‌صورت Trivial تولید کند.

البته این محدودیت به این معنا نبود که استفاده از `std::string` در `union` به‌طور کلی غیرممکن است. می‌توانستیم Constructor سفارشی تعریف کنیم:

```cpp
#include <string>

union Data {
    int number;
    std::string text;

    Data() {}
    ~Data() {}
};
```

اکنون ایجاد Object امکان‌پذیر است.

اما یک مشکل دیگر وجود دارد: Destructor تعریف‌شده در این مثال هیچ کاری انجام نمی‌دهد و به‌صورت Non-trivial محسوب می‌شود.

در نتیجه، حتی اگر هدف ما صرفاً رزرو حافظه باشد، مجبور می‌شویم Constructor و Destructor سفارشی تعریف کنیم.

این موضوع فقط یک مسئله ظاهری نیست؛ زیرا Trivial بودن Special Member Functionها می‌تواند بر Code Generation، ABI و هزینه عملیات حافظه تأثیر بگذارد.

### **قوانین Destructor پیش از ++C26**

محدودیت مشابهی برای Destructor وجود داشت.

اگر یکی از Variant Memberهای `union` دارای Non-trivial Destructor بود، Destructor پیش‌فرض `union` معمولاً به‌صورت Deleted تعریف می‌شد.

برای مثال:

```cpp
#include <string>

union Data {
    int number;
    std::string text;
};
```

نوع `std::string` باید در زمان پایان Lifetime تخریب شود.

اما Compiler نمی‌تواند بدون دانستن Active Member، به‌صورت خودکار Destructor تمام اعضای `union` را فراخوانی کند.

زیرا فقط Active Member باید تخریب شود و تخریب Memberهای غیرفعال اشتباه است.

به همین دلیل، قوانین قدیمی در چنین شرایطی اجازه تولید Destructor پیش‌فرض را نمی‌دادند.

### **مشکل استفاده از Union برای Uninitialized Storage**

فرض کنید می‌خواهیم یک فضای حافظه برای یک Object از نوع `std::string` رزرو کنیم، اما فعلاً قصد نداریم Constructor آن را اجرا کنیم.

به عبارت دیگر، می‌خواهیم حافظه آماده باشد تا در زمان دلخواه Object را در آن ایجاد کنیم.

یک پیاده‌سازی ساده با `union` به شکل زیر خواهد بود:

```cpp
#include <string>

template <typename T>
union Storage {
    T value;
};
```

اما اگر `T` برابر `std::string` باشد، در استانداردهای قبلی Constructor و Destructor پیش‌فرض این `union` به‌صورت Deleted خواهند بود.

در نتیجه، نمی‌توانیم به‌سادگی یک Object از نوع `Storage<std::string>` ایجاد کنیم.

یک راه‌حل قدیمی، تعریف Constructor و Destructor خالی بود:

```cpp
#include <string>

template <typename T>
union Storage {
    T value;

    Storage() {}
    ~Storage() {}
};
```

این راه‌حل امکان ایجاد Storage را فراهم می‌کند، اما دو مشکل دارد:

- Constructor و Destructor دیگر Trivial نیستند.
- مدیریت صحیح Lifetime مربوط به `T` همچنان بر عهده برنامه‌نویس است.

پیشنهاد P3074R7 دقیقاً برای حل چنین مشکلاتی طراحی شد.

## **تغییرات اصلی P3074R7 در ++C26**

مهم‌ترین تغییر P3074R7 این است که قوانین Trivial بودن Default Constructor و Destructor در `union` ساده‌تر شده‌اند.

### **Trivial Default Constructor**

در ++C26، Default Constructor پیش‌فرض یک `union` در صورت نداشتن Default Member Initializer، می‌تواند Trivial باشد؛ حتی اگر بعضی از Memberهای آن دارای Non-trivial Default Constructor باشند.

برای مثال:

```cpp
#include <string>

union Data {
    int number;
    std::string text;
};

int main() {
    Data data;
}
```

این کد در ++C26 معتبر است.

در این مثال:

- `Data` دارای Trivial Default Constructor است.
- Constructor مربوط به `std::string` فراخوانی نمی‌شود.
- Lifetime مربوط به `std::string` به‌صورت خودکار آغاز نمی‌شود.
- فضای حافظه موردنیاز برای Memberهای `union` فراهم می‌شود.

بنابراین، می‌توانیم یک `union` ایجاد کنیم که Memberهای آن Constructorهای پیچیده‌ای دارند، بدون اینکه مجبور باشیم همان لحظه آن Constructorها را اجرا کنیم.

این دقیقاً همان چیزی است که برای Uninitialized Storage نیاز داریم.

### **Trivial Destructor**

تغییر مهم دیگر مربوط به Destructor است.

در ++C26، Destructor پیش‌فرض `union` نیز در شرایط مشخص‌شده توسط استاندارد می‌تواند Trivial باشد؛ حتی اگر بعضی از Memberهای آن دارای Non-trivial Destructor باشند.

برای مثال:

```cpp
#include <string>

union Data {
    int number;
    std::string text;
};

int main() {
    Data data;
}
```

در این مثال، Destructor پیش‌فرض `Data` می‌تواند Trivial باشد.

اما یک نکته بسیار مهم وجود دارد:

**Trivial بودن Destructor به معنای اجرای خودکار Destructor مربوط به Active Member نیست.**

در واقع، Destructor پیش‌فرض Trivial هیچ Destructorای را برای Memberهای `union` فراخوانی نمی‌کند.

بنابراین، اگر Active Member از نوع `std::string` باشد، باید خودمان مسئولیت تخریب آن را بر عهده بگیریم.

این موضوع یکی از مهم‌ترین تفاوت‌های استفاده از `union` و `std::variant` است.

### **استثناهای مربوط به Default Member Initializer**

قوانین جدید به این معنا نیستند که هر نوع Constructor و Destructor برای هر `union` همیشه Trivial خواهد بود.

برای مثال:

```cpp
#include <string>

union Data {
    std::string text = "Hello";
};
```

در این مثال، وجود Default Member Initializer باعث می‌شود Default Constructor به‌صورت Non-trivial باشد.

همچنین، اگر Variant Member دارای Default Member Initializer باشد و Destructor آن Non-trivial باشد، Destructor پیش‌فرض `union` می‌تواند Deleted شود.

برای نمونه:

```cpp
#include <string>

union Data {
    std::string text = "Hello";
};
```

در این حالت، `text` باید هنگام Default Construction مقداردهی اولیه شود و بنابراین Lifetime آن آغاز می‌شود.

از آنجا که Destructor مربوط به `std::string` نیز باید مدیریت شود، قوانین استاندارد اجازه نمی‌دهند بدون توجه به این وضعیت، Destructor پیش‌فرض `union` به‌صورت Trivial در نظر گرفته شود.

همچنین، اگر Default Constructor مربوط به `union` به‌صورت User-provided تعریف شده باشد، Destructor پیش‌فرض آن نیز تحت قوانین جدید ممکن است Deleted شود.

این محدودیت‌ها برای هماهنگ ماندن رفتار Construction و Destruction در نظر گرفته شده‌اند.

## **تفاوت مهم P3074R7 و P3726R2 در آغاز Lifetime**

یکی از نکات بسیار مهم این مبحث، تغییر رفتاری است که P3726R2 نسبت به نسخه اولیه P3074R7 ایجاد کرده است.

در نسخه اولیه P3074R7، پیشنهاد شده بود که اگر Default Constructor یک Union-like class از نوع Trivial باشد، Lifetime اولین Variant Member آن نیز در صورت داشتن Implicit-lifetime type به‌صورت خودکار آغاز شود.

اما این تصمیم مشکلاتی ایجاد کرد.

### **رفتار پیشنهادی اولیه P3074R7**

فرض کنید:

```cpp
union Data {
    int number;
    double decimal;
};
```

در طراحی اولیه، ایجاد یک Object از نوع `Data` می‌توانست باعث آغاز Lifetime مربوط به اولین Member یعنی `number` شود.

این رفتار در نگاه اول منطقی به نظر می‌رسد.

اما مشکل این بود که در برخی شرایط، برنامه‌نویس انتظار داشت یک `union` بدون Active Member داشته باشد.

برای مثال:

```cpp
union Data {
    int number;
    int other;
};

template <Data value>
struct Holder {};

constexpr Data makeData() {
    Data data;
    return data;
}

void test(Holder<makeData()>);
```

در مدل قبلی، چنین Objectای می‌توانست بدون Active Member باشد.

اما با آغاز خودکار Lifetime اولین Member، وضعیت Object تغییر می‌کرد و این تغییر می‌توانست بر Template Argument Equivalence و حتی ABI تأثیر بگذارد.

### **تصمیم نهایی در P3726R2**

پیشنهاد [P3726R2](https://www.open-std.org/Jtc1/sc22/wg21/docs/papers/2026/p3726r2.html?utm_source=chatgpt.com) این رفتار را اصلاح کرد.

در طراحی اصلاح‌شده، Default Construction یک `union` صرفاً به دلیل Trivial بودن Constructor، دیگر Lifetime اولین Variant Member را به‌صورت خودکار آغاز نمی‌کند.

بنابراین:

```cpp
union Data {
    int number;
    double decimal;
};

int main() {
    Data data;
}
```

در این مثال، ایجاد `data` به‌تنهایی به این معنا نیست که `number` به‌صورت خودکار Active Member شده است.

اگر بخواهیم Lifetime یک Member مشخص را آغاز کنیم، باید از مکانیزم مناسب استفاده کنیم.

این تفاوت برای طراحی Storageهای سطح پایین بسیار مهم است.

**نتیجه:** در ++C26، Trivial بودن Default Constructor را نباید با آغاز خودکار Lifetime اولین Member اشتباه بگیریم.

## **مفهوم Lifetime و نحوه آغاز آن**

برای استفاده صحیح از Union، باید تفاوت میان سه مفهوم را بشناسیم:

- Storage: فضای حافظه‌ای که برای نگهداری Object در نظر گرفته شده است.
- Object Lifetime: بازه زمانی‌ای که Object طبق قوانین زبان ++C وجود دارد.
- Active Member: عضوی از `union` که Lifetime آن آغاز شده و هنوز پایان نیافته است.

وجود فضای حافظه به معنای وجود یک Object زنده در آن حافظه نیست.

برای مثال:

```cpp
#include <string>

union Data {
    int number;
    std::string text;
};

int main() {
    Data data;
}
```

در این مثال:

- حافظه موردنیاز برای `Data` فراهم شده است.
- Object مربوط به `Data` ایجاد شده است.
- اما Lifetime مربوط به `text` آغاز نشده است.
- همچنین صرف ایجاد `data` باعث Active شدن `number` نمی‌شود.

بنابراین، نمی‌توانیم بدون آغاز Lifetime مربوط به یک Member، به‌صورت دلخواه از آن استفاده کنیم.

### **مفهوم Explicit Lifetime Management**

در بسیاری از ساختارهای داده‌ای، لازم است Lifetime مربوط به یک Object را به‌صورت دستی مدیریت کنیم.

برای مثال:

```cpp
#include <memory>
#include <string>

union Data {
    int number;
    std::string text;
};

int main() {
    Data data;

    std::construct_at(&data.text, "Hello");

    std::destroy_at(&data.text);
}
```

در این مثال:

- ابتدا Storage مربوط به `data` ایجاد می‌شود.
- سپس با استفاده از `std::construct_at`، Object مربوط به `std::string` در حافظه Member موردنظر Construct می‌شود.
- با آغاز Lifetime مربوط به `text`، این Member به Active Member تبدیل می‌شود.
- در پایان، با استفاده از `std::destroy_at`، Lifetime آن خاتمه پیدا می‌کند.

نکته مهم این است که Destructor پیش‌فرض `Data` مسئول تخریب `text` نیست.

بنابراین، اگر `std::destroy_at` را فراموش کنیم، مدیریت منابع مربوط به `std::string` ناقص خواهد بود.

## **مدیریت Memberهای دارای Non-trivial Constructor و Destructor**

یکی از مهم‌ترین کاربردهای تغییرات ++C26، امکان استفاده ساده‌تر از Typeهایی است که Constructor یا Destructor غیرساده دارند.

### **مثال استفاده از std::string**

در مثال زیر، یک `union` شامل `int` و `std::string` داریم.

```cpp
#include <iostream>
#include <memory>
#include <string>

union Data {
    int number;
    std::string text;
};

int main() {
    Data data;

    std::construct_at(&data.text, "Hello C++26");

    std::cout << data.text << '\n';

    std::destroy_at(&data.text);
}
```

در این مثال، `Data` می‌تواند بدون تعریف Constructor و Destructor سفارشی ایجاد شود.

همچنین، Constructor و Destructor مربوط به `std::string` فقط زمانی اجرا می‌شوند که صریحاً آن‌ها را فراخوانی کنیم.

این موضوع برای ساختارهایی که تعداد زیادی Object از نوع‌های مختلف را در حافظه مشترک نگهداری می‌کنند، بسیار کاربردی است.

### **مثال مدیریت دستی Active Member**

در یک پیاده‌سازی واقعی، معمولاً باید بدانیم کدام Member در حال حاضر Active است.

یکی از روش‌های ساده، استفاده از یک Discriminator است.

```cpp
#include <iostream>
#include <memory>
#include <string>

class Data {
private:
    union Storage {
        int number;
        std::string text;
    } storage;

    enum class Type {
        None,
        Number,
        Text
    };

    Type active = Type::None;

public:
    Data() = default;

    ~Data() {
        reset();
    }

    void setNumber(int value) {
        reset();

        storage.number = value;
        active = Type::Number;
    }

    void setText(const std::string& value) {
        reset();

        std::construct_at(&storage.text, value);
        active = Type::Text;
    }

    void reset() {
        switch (active) {
        case Type::Text:
            std::destroy_at(&storage.text);
            break;

        case Type::Number:
        case Type::None:
            break;
        }

        active = Type::None;
    }

    void print() const {
        switch (active) {
        case Type::Number:
            std::cout << storage.number << '\n';
            break;

        case Type::Text:
            std::cout << storage.text << '\n';
            break;

        case Type::None:
            std::cout << "Empty\n";
            break;
        }
    }
};

int main() {
    Data data;

    data.setNumber(42);
    data.print();

    data.setText("Hello");
    data.print();

    data.reset();
}
```

در این مثال، `Data` خودش مسئول مدیریت Lifetime اعضای داخلی است.

نکات مهم پیاده‌سازی:

- متغیر `active` مشخص می‌کند کدام Member در حال حاضر Active است.
- قبل از فعال کردن Member جدید، Member قبلی تخریب می‌شود.
- برای `int` نیازی به فراخوانی Destructor نیست.
- برای `std::string` باید Destructor صریحاً فراخوانی شود.
- هنگام تخریب `Data`، تابع `reset` فراخوانی می‌شود.

این ساختار نمونه‌ای از یک Tagged Union است.

البته این پیاده‌سازی صرفاً برای آموزش مدیریت Lifetime است و هنوز باید عملیات Copy و Move را نیز به‌درستی مدیریت کند.

برای یک پیاده‌سازی حرفه‌ای، باید موارد زیر نیز در نظر گرفته شوند:

- Copy Constructor
- Copy Assignment Operator
- Move Constructor
- Move Assignment Operator
- Exception Safety
- وضعیت Object در صورت شکست Construction

## **تفاوت Implicit-lifetime Type و Non-trivial Type**

یکی از مفاهیم مهم در قوانین جدید `union`، مفهوم Implicit-lifetime Type است.

این مفهوم نباید با Trivial Type اشتباه گرفته شود.

یک Type ممکن است Implicit-lifetime باشد، اما تمام عملیات آن Trivial نباشند.

به‌طور کلی، Implicit-lifetime Typeها گروهی از Typeها هستند که Lifetime آن‌ها تحت شرایط مشخصی می‌تواند بدون فراخوانی Constructor آغاز شود.

برای مثال:

```cpp
struct Simple {
    int value;
};

struct Complex {
    std::string text;
};
```

نوع `Simple` یک Implicit-lifetime Type است.

اما نوع `Complex` با توجه به داشتن Non-trivial Destructor و ماهیت Class آن، Implicit-lifetime Type محسوب نمی‌شود.

این تفاوت اهمیت زیادی دارد؛ زیرا برخی مکانیزم‌های آغاز Lifetime فقط برای Implicit-lifetime Typeها معتبر هستند.

### **آغاز Lifetime به معنای Initialization نیست**

یکی از اشتباهات رایج این است که تصور کنیم با آغاز Lifetime یک Object، Constructor آن نیز اجرا می‌شود.

این تصور صحیح نیست.

آغاز Lifetime و Initialization دو مفهوم متفاوت هستند.

برای مثال:

```cpp
struct Data {
    int first;
    int second;
};
```

اگر Lifetime یک Object از نوع `Data` را بدون Initialization آغاز کنیم، نباید فرض کنیم که مقادیر `first` و `second` مقداردهی شده‌اند.

در واقع، ممکن است Subobjectهای آن هنوز Lifetime خود را آغاز نکرده باشند یا مقدار قابل استفاده‌ای نداشته باشند.

بنابراین:

- Lifetime یک Object می‌تواند آغاز شود.
- اما Subobjectهای آن الزاماً Lifetime خود را آغاز نمی‌کنند.
- Constructorهای آن نیز الزاماً اجرا نمی‌شوند.
- مقداردهی اولیه نیز الزاماً اتفاق نمی‌افتد.

این تمایز در استفاده از APIهای مدیریت Lifetime اهمیت اساسی دارد.

## **قابلیت جدید std::start_lifetime در ++C26**

یکی از تغییرات مهم مرتبط با P3726R2، معرفی تابع `std::start_lifetime` است.

این تابع برای آغاز Lifetime یک Aggregate از نوع Implicit-lifetime طراحی شده است.

امضای پیشنهادی آن به شکل زیر است:

```cpp
namespace std {

    template<class T>
    constexpr void start_lifetime(T& r) noexcept;

}
```

این تابع با APIهای قبلی مدیریت Lifetime تفاوت مهمی دارد.

### **نحوه عملکرد std::start_lifetime**

تابع `std::start_lifetime` ویژگی‌های زیر را دارد:

- فقط Lifetime مربوط به Object موردنظر را آغاز می‌کند.
- Constructorهای Object را فراخوانی نمی‌کند.
- Initialization انجام نمی‌دهد.
- Lifetime مربوط به Subobjectها را به‌صورت بازگشتی آغاز نمی‌کند.
- اگر Object از قبل در Lifetime خود باشد، هیچ کاری انجام نمی‌دهد.
- اگر Object یک Member از `union` باشد، آن Member به Active Member تبدیل می‌شود.

همچنین، نوع `T` باید یک Complete Type و از نوع Implicit-lifetime Aggregate باشد.

### **مثال استفاده**

```cpp
#include <memory>

struct Data {
    int first;
    int second;
};

union Storage {
    Data data;
    int value;
};

int main() {
    Storage storage;

    std::start_lifetime(storage.data);

    ::new (&storage.data.first) int(10);

    storage.data.second = 20;
}
```

در این مثال:

- ابتدا `Storage` ایجاد می‌شود.
- سپس Lifetime مربوط به `storage.data` آغاز می‌شود.
- عضو `data` به Active Member تبدیل می‌شود.
- تابع `std::start_lifetime` هیچ Constructorای را اجرا نمی‌کند.
- سپس Lifetime مربوط به `first` با استفاده از Placement New آغاز می‌شود.
- در نهایت، مقدار `second` تنظیم می‌شود.

توجه کنید که `std::start_lifetime` به‌تنهایی Lifetime مربوط به `first` و `second` را آغاز نمی‌کند.

همین ویژگی باعث می‌شود بتوانیم در ساختارهای داده‌ای، Lifetime اعضای مختلف را به‌صورت مستقل مدیریت کنیم.

### **تفاوت std::start_lifetime و std::start_lifetime_as**

این دو تابع با وجود شباهت اسمی، کاربرد یکسانی ندارند.

| ویژگی                     | `std::start_lifetime`                  | `std::start_lifetime_as`                           |
| ------------------------- | -------------------------------------- | -------------------------------------------------- |
| هدف                       | آغاز Lifetime یک Object موجود          | آغاز Lifetime Object در Storage مشخص               |
| پارامتر                   | `T&`                                   | `void*`                                            |
| نیاز به Implicit-lifetime | بله                                    | بله                                                |
| نیاز به Aggregate بودن    | بله                                    | خیر                                                |
| آغاز Lifetime زیرObjectها | خیر                                    | به‌صورت بازگشتی برای Implicit-lifetime Subobjectها |
| اجرای Constructor         | خیر                                    | خیر                                                |
| کاربرد مهم                | مدیریت Lifetime در Constant Evaluation | ایجاد Object در Storage خام                        |

نکته مهم این است که `std::start_lifetime_as` پیش از ++C26 معرفی شده بود و در ++C23 در کتابخانه استاندارد وجود دارد.

اما `std::start_lifetime` یک قابلیت جدید مرتبط با تغییرات P3726R2 است.

## **مدیریت آرایه‌ها در Union**

یکی از کاربردهای مهم تغییرات جدید، پیاده‌سازی Containerهایی است که از حافظه ثابت استفاده می‌کنند.

برای مثال، فرض کنید می‌خواهیم ساختاری مشابه `std::inplace_vector` طراحی کنیم.

این ساختار باید بتواند حافظه موردنیاز برای چند Object را از قبل رزرو کند، اما فقط به تعداد Objectهایی که واقعاً Construct شده‌اند دسترسی داشته باشد.

### **مشکل پیاده‌سازی FixedVector**

فرض کنید:

```cpp
template <typename T, std::size_t N>
struct FixedVector {
    union {
        T storage[N];
    };

    std::size_t size = 0;
};
```

در این ساختار، آرایه‌ای برای نگهداری Objectها در حافظه مشترک قرار گرفته است.

فرض کنید `N` برابر ۱۰ باشد، اما در حال حاضر فقط سه Object در آرایه Construct شده باشند.

در این وضعیت:

- فضای حافظه برای ۱۰ Object رزرو شده است.
- فقط سه Element دارای Lifetime فعال هستند.
- هفت Element باقی‌مانده هنوز Construct نشده‌اند.

این دقیقاً همان رفتاری است که از یک Container با ظرفیت ثابت انتظار داریم.

### **نقش std::start_lifetime در FixedVector**

در طراحی اصلاح‌شده P3726R2، می‌توانیم Lifetime مربوط به خود آرایه را به‌صورت صریح آغاز کنیم، بدون اینکه Lifetime تمام Elementهای آن آغاز شود.

برای مثال:

```cpp
#include <cstddef>
#include <memory>
#include <string>

template <typename T, std::size_t N>
struct FixedVector {
    union {
        T storage[N];
    };

    std::size_t size = 0;

    constexpr FixedVector() {
        std::start_lifetime(storage);
    }

    constexpr ~FixedVector() {
        std::destroy(storage, storage + size);
    }

    constexpr void push_back(const T& value) {
        ::new (storage + size) T(value);
        ++size;
    }
};
```

در این مثال:

- ابتدا Lifetime آرایه آغاز می‌شود.
- اما Lifetime مربوط به هیچ‌کدام از Elementهای آرایه به‌صورت خودکار آغاز نمی‌شود.
- هنگام فراخوانی `push_back`، Element جدید Construct می‌شود.
- مقدار `size` تعداد Elementهای ساخته‌شده را نگهداری می‌کند.
- هنگام تخریب Container، فقط Elementهای Construct شده تخریب می‌شوند.

این الگو برای پیاده‌سازی Containerهای Static و In-place بسیار مفید است.

نکته مهم: کد بالا یک الگوی آموزشی برای توضیح تغییرات Lifetime است. برای پیاده‌سازی کامل یک Container حرفه‌ای، باید مدیریت Exception، Copy/Move، Overflow ظرفیت و عملیات Insert/Erase نیز به‌درستی طراحی شوند.

### **اصلاح مهم در Constant Evaluation**

یکی از اهداف P3726R2 این است که Containerهایی مانند `std::inplace_vector` بتوانند در Constant Evaluation نیز بهتر پشتیبانی شوند.

برای مثال:

```cpp
constexpr std::inplace_vector<int, 4> values = {1, 2};
```

در پیاده‌سازی‌هایی که از Union برای Storage استفاده می‌کنند، ممکن است فقط دو Element از آرایه دارای Lifetime باشند.

قوانین جدید Constant Expression مشخص می‌کنند که Elementهای آرایه Union که هنوز Lifetime آن‌ها آغاز نشده است، نباید مانند Elementهای فعال و دارای مقدار در نظر گرفته شوند.

این موضوع به جلوگیری از نامعتبر شدن Constant Expressionها به دلیل Elementهای Construct نشده کمک می‌کند.

## **کاربردهای عملی Trivial Unions**

تغییرات جدید فقط برای ساده‌تر شدن نوشتن `union` نیستند؛ بلکه در طراحی ساختارهای داده‌ای و سیستم‌های سطح پایین کاربردهای مهمی دارند.

### **پیاده‌سازی In-place Containerها**

Containerهایی مانند `std::inplace_vector` نیاز دارند حافظه موردنیاز خود را از قبل رزرو کنند.

اما نمی‌خواهند Constructor تمام Elementها در زمان ساخت Container اجرا شود.

`union` با قوانین جدید می‌تواند چنین Storageای را بدون نیاز به Constructor و Destructor سفارشی فراهم کند.

### **پیاده‌سازی Memory Pool**

در Memory Poolها، معمولاً یک فضای حافظه بزرگ برای نگهداری Objectهای مختلف در نظر گرفته می‌شود.

برای مثال:

```cpp
#include <string>

union ObjectStorage {
    int integer;
    double decimal;
    std::string text;
};
```

چنین ساختاری می‌تواند برای نگهداری انواع مختلف Object در یک فضای حافظه مشترک استفاده شود.

البته آغاز و پایان Lifetime هر Object باید به‌صورت صحیح مدیریت شود.

### **پیاده‌سازی Variantهای سفارشی**

در برخی سیستم‌ها، نیاز داریم چند نوع مختلف داده را در یک Storage مشترک نگهداری کنیم.

برای مثال:

- Integer
- Floating-point
- String
- Custom Object

در چنین شرایطی، `union` می‌تواند فضای حافظه مشترکی برای تمام این Typeها فراهم کند.

در کنار آن، یک Discriminator مشخص می‌کند که در هر لحظه کدام Type فعال است.

### **کاربرد در سیستم‌های Embedded**

در برنامه‌های Embedded، مدیریت دقیق حافظه و کاهش Allocationهای پویا اهمیت زیادی دارد.

استفاده از `union` می‌تواند برای ایجاد Storage مشترک و کنترل دقیق Lifetime Objectها مفید باشد.

برای مثال، در یک سیستم با محدودیت حافظه ممکن است بخواهیم یک Buffer را در زمان‌های مختلف برای نگهداری Objectهای متفاوت استفاده کنیم.

البته این کار نیازمند مدیریت دقیق Alignment، Lifetime و Active Member است.

### **کاربرد در ABI و Low-level Programming**

یکی از انگیزه‌های مهم P3074R7، جلوگیری از هزینه‌های غیرضروری مربوط به Constructor و Destructorهای غیرساده بود.

برای مثال، یک Destructor خالی از نظر ظاهری هیچ کاری انجام نمی‌دهد؛ اما Non-trivial بودن آن می‌تواند روی Code Generation تأثیر بگذارد.

در برخی ABIها، ممکن است برای مدیریت Destructorهای Non-trivial آرایه‌ها، اطلاعات اضافی مانند Array Cookie لازم باشد.

بنابراین، Trivial بودن Destructor صرفاً یک ویژگی ظاهری نیست و می‌تواند بر عملکرد و Layout سیستم تأثیر بگذارد.

با این حال، نباید تصور کنیم که تغییرات جدید تضمین می‌کنند Layout تمام Unionها یا ABI تمام برنامه‌ها یکسان باقی بماند.

## **مقایسه Union و std::variant**

یکی از پرسش‌های مهم این است که با وجود `std::variant`، چرا همچنان به `union` نیاز داریم؟

هر دو امکان نگهداری چند نوع مختلف داده در یک فضای حافظه مشترک را فراهم می‌کنند؛ اما فلسفه طراحی آن‌ها متفاوت است.

### **معرفی std::variant**

نوع `std::variant` از ++C17 به کتابخانه استاندارد اضافه شده است.

این Type یک Type-safe Discriminated Union محسوب می‌شود.

برای مثال:

```cpp
#include <iostream>
#include <string>
#include <variant>

int main() {
    std::variant<int, double, std::string> value;

    value = 42;

    std::cout << std::get<int>(value) << '\n';

    value = std::string("Hello");

    std::cout << std::get<std::string>(value) << '\n';
}
```

در این مثال، `std::variant` خودش موارد زیر را مدیریت می‌کند:

- تشخیص Active Alternative
- اجرای Constructor مربوط به Alternative جدید
- تخریب Alternative قبلی
- مدیریت Exception در عملیات تغییر Alternative
- بررسی Type هنگام دسترسی به داده

بنابراین، نیازی نیست تمام این موارد را به‌صورت دستی مدیریت کنیم.

### **تفاوت‌های اساسی**

| ویژگی                          | `union`                    | `std::variant`               |
| ------------------------------ | -------------------------- | ---------------------------- |
| نوع                            | Language Feature           | Standard Library Type        |
| مدیریت Active Member           | دستی یا با طراحی سفارشی    | خودکار                       |
| Type Safety                    | نیازمند مدیریت برنامه‌نویس | دارای Type Safety            |
| مدیریت Lifetime                | عمدتاً دستی                | خودکار                       |
| پشتیبانی از Non-trivial Typeها | با مدیریت صحیح Lifetime    | به‌صورت داخلی                |
| Discriminator                  | معمولاً دستی               | داخلی                        |
| Exception Safety               | بر عهده برنامه‌نویس        | توسط کتابخانه مدیریت می‌شود  |
| کنترل Storage                  | مستقیم و سطح پایین         | انتزاع‌شده                   |
| مناسب برای                     | Low-level Storage          | Variantهای عمومی و Type-safe |

### **چه زمانی Union انتخاب بهتری است؟**

استفاده از `union` زمانی منطقی است که:

- به کنترل مستقیم Lifetime نیاز داشته باشیم.
- بخواهیم یک Storage سفارشی طراحی کنیم.
- در حال پیاده‌سازی Container یا Memory Pool باشیم.
- به کنترل دقیق Layout و ABI نیاز داشته باشیم.
- بخواهیم از امکانات سطح پایین زبان استفاده کنیم.

### **چه زمانی std::variant انتخاب بهتری است؟**

در بیشتر کاربردهای معمول برنامه‌نویسی، `std::variant` انتخاب مناسب‌تری است.

برای مثال، اگر بخواهیم یک متغیر داشته باشیم که بتواند یکی از چند نوع داده را نگهداری کند، معمولاً بهتر است از `std::variant` استفاده کنیم.

زیرا مدیریت Lifetime و Active Alternative را به کتابخانه استاندارد می‌سپاریم.

**نکته:** استفاده از `union` لزوماً سریع‌تر از `std::variant` نیست. انتخاب بین این دو باید بر اساس نیاز واقعی به کنترل حافظه، Lifetime، Type Safety و ABI انجام شود.

## **اشتباهات رایج در استفاده از Unionهای جدید**

### **فرض کردن Active بودن اولین Member**

در ++C26 نباید فرض کنیم که اولین Member یک `union` پس از Default Construction به‌صورت خودکار Active شده است.

این رفتار در نسخه اولیه P3074R7 مطرح شده بود، اما P3726R2 آن را اصلاح کرد.

بنابراین، برای استفاده از Member موردنظر باید Lifetime آن را مطابق قوانین زبان آغاز کنیم.

### **فرض کردن اجرای خودکار Destructor**

Trivial بودن Destructor مربوط به `union` به معنای تخریب خودکار Memberهای آن نیست.

برای مثال:

```cpp
#include <memory>
#include <string>

union Data {
    std::string text;
};

int main() {
    Data data;

    std::construct_at(&data.text, "Hello");

    std::destroy_at(&data.text);
}
```

در این مثال، اگر تخریب `text` را فراموش کنیم، منابع مربوط به `std::string` به‌درستی آزاد نمی‌شوند.

### **دسترسی به Member غیرفعال**

یکی از خطرناک‌ترین اشتباهات، دسترسی به Memberی است که Lifetime آن آغاز نشده است یا قبلاً پایان یافته است.

برای مثال، فرض کنید `text` عضو فعال باشد:

```cpp
#include <memory>
#include <string>

union Data {
    int number;
    std::string text;
};

int main() {
    Data data;

    std::construct_at(&data.text, "Hello");

    int value = data.number;
}
```

در این مثال، نمی‌توانیم صرفاً به دلیل اینکه `number` در همان فضای حافظه قرار دارد، آن را به‌عنوان یک `int` معتبر بخوانیم.

چنین عملیاتی ممکن است به Undefined Behavior منجر شود.

### **فراموش کردن مدیریت Exception**

فرض کنید قصد داریم Active Member را از یک Type به Type دیگر تغییر دهیم.

اگر Constructor مربوط به Member جدید Exception ایجاد کند، باید وضعیت Discriminator و Lifetime مربوط به Member قبلی را به‌درستی مدیریت کنیم.

برای مثال، نباید قبل از موفقیت Construction عضو جدید، Discriminator را به نوع جدید تغییر دهیم.

در غیر این صورت، ممکن است برنامه تصور کند Object جدید ساخته شده است، درحالی‌که Lifetime آن آغاز نشده است.

### **اشتباه گرفتن Uninitialized و Zero-initialized**

وقتی Lifetime یک Object را بدون Initialization آغاز می‌کنیم، نباید فرض کنیم مقادیر آن صفر هستند.

برای مثال:

```cpp
union Data {
    int number;
};
```

آغاز Lifetime مربوط به `number` به‌تنهایی تضمین نمی‌کند که مقدار آن صفر باشد.

در نتیجه، قبل از خواندن مقدار باید از Initialization یا یک عملیات معتبر دیگر برای تعیین مقدار استفاده کنیم.

### **اشتباه گرفتن Undefined Behavior و Erroneous Behavior**

در استانداردهای جدید ++C، تفاوت میان Undefined Behavior و Erroneous Behavior اهمیت دارد.

این دو مفهوم یکسان نیستند.

- **Undefined Behavior:** استاندارد هیچ الزام مشخصی درباره رفتار برنامه تعیین نمی‌کند.
- **Erroneous Behavior:** برنامه عملی انجام داده است که استاندارد آن را Erroneous تعریف کرده و پیاده‌سازی می‌تواند درباره آن تشخیص و گزارش ارائه کند.

همچنین، باید میان این موارد تفاوت قائل شویم:

- Objectی که هنوز Lifetime آن آغاز نشده است.
- Objectی که Lifetime آن آغاز شده اما مقدار معتبر و مشخصی ندارد.
- Objectی که Lifetime آن پایان یافته است.
- Objectی که Member آن در یک Union غیرفعال است.

این وضعیت‌ها از نظر مدل حافظه و قوانین دسترسی به Object یکسان نیستند.

بنابراین، هر بار که به یک Member دسترسی پیدا می‌کنیم، باید مطمئن باشیم که Lifetime آن آغاز شده و عملیات موردنظر طبق قوانین استاندارد معتبر است.

## **نکات مهم در طراحی Unionهای حرفه‌ای**

برای استفاده از Union در پروژه‌های واقعی، رعایت چند اصل ضروری است.

**مدیریت Active Member:** همیشه باید مشخص باشد کدام Member فعال است. استفاده از یک Discriminator برای Tagged Unionها روش مناسبی است.

**مدیریت Lifetime:** Constructor و Destructor مربوط به Memberهای Non-trivial باید به‌صورت صحیح مدیریت شوند.

**مدیریت Exception:** در هنگام تغییر Active Member باید وضعیت Object در صورت شکست Construction مشخص باشد.

**مدیریت Copy و Move:** کپی کردن حافظه یک `union` لزوماً به معنای کپی صحیح منابع Member فعال نیست. در صورت داشتن Non-trivial Typeها باید عملیات Copy و Move مناسب طراحی شوند.

**رعایت Alignment:** Storage باید Alignment موردنیاز Object را تأمین کند. استفاده از `union` به‌صورت طبیعی می‌تواند Alignment موردنیاز بزرگ‌ترین Member را تأمین کند، اما در طراحی Storageهای سفارشی باید این موضوع بررسی شود.

**عدم استفاده از Type Punning غیرمجاز:** قرار گرفتن دو Member در یک فضای حافظه مشترک به معنای مجاز بودن خواندن هر Member در هر لحظه نیست. باید قوانین Active Member، Common Initial Sequence و سایر استثناهای استاندارد رعایت شوند.

**عدم فرض درباره ABI:** Trivial بودن Constructor و Destructor به معنای تضمین Layout یا ABI یکسان در تمام Compilerها نیست.

## **بررسی Feature-test Macro**

برای تشخیص پشتیبانی Compiler از قابلیت Trivial Unions می‌توان از Feature-test Macro استفاده کرد.

نام این Macro به شکل زیر است:

```cpp
__cpp_trivial_union
```

در P3074R7 مقدار پیشنهادی آن برابر `202502L` بود.

اما P3726R2 مقدار این Macro را برای نسخه اصلاح‌شده تغییر داد و مقدار پیشنهادی جدید را به شکل `2026XXL` مشخص کرد.

برای بررسی پشتیبانی Compiler می‌توان از ساختار زیر استفاده کرد:

```cpp
#include <version>

#ifdef __cpp_trivial_union
    #if __cpp_trivial_union >= 2026'000L
        // Updated trivial union support
    #elif __cpp_trivial_union >= 202502L
        // Original P3074R7 support
    #endif
#endif
```

توجه کنید که مقدار `2026XXL` در متن پیشنهاد، Placeholder است و نباید آن را به‌عنوان مقدار نهایی Feature-test Macro در نظر گرفت.

همچنین، پشتیبانی از یک Feature در Compiler الزاماً به معنای پشتیبانی کامل از تمام اصلاحات مرتبط با آن نیست.

برای استفاده از `std::start_lifetime` نیز باید Feature-test Macro کتابخانه استاندارد مربوط به آن بررسی شود:

```cpp
__cpp_lib_start_lifetime
```

این Macro در P3726R2 برای قابلیت جدید کتابخانه پیشنهاد شده است.

## **جمع‌بندی**

تغییرات مربوط به Trivial Unions در ++C26، استفاده از `union` را برای طراحی Storageهای سطح پایین ساده‌تر و کاربردی‌تر کرده‌اند.

مهم‌ترین دستاوردهای این تغییرات عبارت‌اند از:

- امکان Trivial بودن Default Constructor در شرایط جدید، حتی با وجود Memberهای دارای Non-trivial Constructor.
- امکان Trivial بودن Destructor پیش‌فرض در شرایط جدید، حتی با وجود Memberهای دارای Non-trivial Destructor.
- کاهش نیاز به Constructor و Destructorهای سفارشی و خالی.
- ساده‌تر شدن پیاده‌سازی Uninitialized Storage.
- فراهم شدن امکانات بهتر برای پیاده‌سازی Containerهای In-place.
- بهبود پشتیبانی از Constant Evaluation در ساختارهای داده‌ای مبتنی بر Union.
- معرفی مکانیزم `std::start_lifetime` برای آغاز صریح Lifetime یک Aggregate.

اما مهم‌ترین نکته‌ای که باید به خاطر بسپاریم این است:

**Trivial Union به معنای مدیریت خودکار Lifetime اعضای داخلی نیست.**

این تغییرات صرفاً محدودیت‌های مربوط به Special Member Functionها را کاهش داده‌اند و مسئولیت مدیریت صحیح Lifetime مربوط به Memberهای Non-trivial همچنان بر عهده برنامه‌نویس است.

به همین دلیل، اگر به یک Variant عمومی و Type-safe نیاز داریم، `std::variant` همچنان انتخاب مناسبی است؛ اما اگر در حال طراحی Memory Pool، Fixed-capacity Container یا یک Storage سطح پایین هستیم، قابلیت‌های جدید `union` در ++C26 امکانات بسیار ارزشمندی در اختیارمان قرار می‌دهند.

## **منابع و مراجع استانداردسازی**

برای مطالعه دقیق‌تر تغییرات و بررسی متن اصلی پیشنهادها:

- [**P3074R7 – Trivial Unions (was std::uninitialized\<T>)**](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3074r7.html?utm_source=chatgpt.com): پیشنهاد اصلی برای اصلاح قوانین Default Constructor و Destructor مربوط به `union`.
- [**P3726R2 – Adjustments to Union Lifetime Rules**](https://www.open-std.org/Jtc1/sc22/wg21/docs/papers/2026/p3726r2.html?utm_source=chatgpt.com): اصلاحات مربوط به آغاز Lifetime، Constant Evaluation و معرفی `std::start_lifetime`.
- [**WG21 N5007 – Hagenberg Meeting Minutes**](https://www.open-std.org/jtc1/sc22/WG21/docs/papers/2025/n5007.pdf?utm_source=chatgpt.com#page=18): مستندات جلسه‌ای که P3074R7 در آن به Working Draft استاندارد ++C26 اضافه شد.

این دو Paper را باید در کنار یکدیگر مطالعه کرد؛ زیرا P3726R2 بخشی از قواعد اولیه P3074R7 را اصلاح کرده است.

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>