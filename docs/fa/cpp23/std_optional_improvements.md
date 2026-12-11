<div align="center">

[🇺🇸 English](../../en/cpp23/std_optional_improvements.md) | [🇮🇷 فارسی](./std_optional_improvements.md)

</div>

---

# **بهبودهای&#x20;**`std::optional`**&#x20;در ++C23**

## **مقدمه**

قابلیت `std::optional` از زمان معرفی در استاندارد ++C17، به یکی از ابزارهای مهم Standard Library برای مدیریت مقادیر اختیاری تبدیل شده است.

این قابلیت به ما اجازه می‌دهد مشخص کنیم که یک متغیر ممکن است دارای مقدار معتبر باشد یا اصلاً مقداری نداشته باشد؛ بدون اینکه مجبور باشیم از Pointer، مقادیر قراردادی مانند `-1` یا `nullptr` برای نشان دادن نبود مقدار استفاده کنیم.

برای مثال، فرض کنید تابعی مسئول پیدا کردن یک کاربر بر اساس شناسه است. ممکن است کاربر موردنظر در سیستم وجود داشته باشد یا پیدا نشود. در چنین شرایطی، استفاده از `std::optional` راهی طبیعی برای نمایش این وضعیت است:

```
#include <iostream>
#include <optional>
#include <string>

std::optional<std::string> findUser(int id) {
    if (id == 10) {
        return "Hadi";
    }

    return std::nullopt;
}

int main() {
    auto user = findUser(10);

    if (user) {
        std::cout << *user << '\n';
    }
}
```

در نسخه‌های اولیه، با وجود کاربردی بودن `std::optional`، هنگام کار با چند مقدار اختیاری یا زنجیره‌ای از عملیات وابسته به آن‌ها، معمولاً به تعداد زیادی شرط `if` نیاز داشتیم.

استاندارد ++C23 با اضافه کردن قابلیت‌های جدیدی تحت عنوان **Monadic Operations** این وضعیت را بهبود داده است.

این قابلیت‌ها اجازه می‌دهند عملیات مختلف را مستقیماً روی مقدار موجود در `std::optional` انجام دهیم و در صورت نبود مقدار، رفتار مناسبی را بدون نوشتن شرط‌های تکراری تعریف کنیم.

مهم‌ترین بهبودهای `std::optional` در ++C23 عبارت‌اند از:

- تابع `and_then`
- تابع `transform`
- تابع `or_else`

در این مستند، علاوه بر بررسی این سه قابلیت، نحوه عملکرد آن‌ها، تفاوت‌هایشان، کاربردهای عملی، محدودیت‌ها و نکات طراحی مرتبط با آن‌ها را بررسی می‌کنیم.

## **آشنایی با Monadic Operations**

### **مفهوم Monadic Operations چیست؟**

برای درک بهتر قابلیت‌های جدید، ابتدا باید مسئله‌ای را ببینیم که این قابلیت‌ها برای حل آن طراحی شده‌اند.

فرض کنید تابعی داریم که یک عدد اختیاری دریافت می‌کند و در صورت معتبر بودن آن، عدد را دو برابر می‌کند.

```
std::optional<int> doubleValue(std::optional<int> value) {
    if (!value) {
        return std::nullopt;
    }

    return *value * 2;
}
```

این کد کاملاً صحیح است؛ اما مشکل زمانی ظاهر می‌شود که بخواهیم چند عملیات مختلف را پشت سر هم انجام دهیم.

برای مثال، فرض کنید عملیات‌های زیر را داریم:

- بررسی معتبر بودن شناسه کاربر
- پیدا کردن کاربر
- دریافت سن کاربر
- تبدیل سن به یک مقدار دیگر

در روش معمول، برای هر مرحله باید وجود مقدار را بررسی کنیم:

```
std::optional<int> result;

if (userId) {
    auto user = findUser(*userId);

    if (user) {
        auto age = getAge(*user);

        if (age) {
            result = calculateSomething(*age);
        }
    }
}
```

با افزایش تعداد مراحل، تعداد شرط‌ها و تو‌در‌تویی آن‌ها نیز افزایش پیدا می‌کند.

مفهوم Monadic Operations به ما اجازه می‌دهد عملیات‌هایی را تعریف کنیم که به‌صورت خودکار وضعیت موجود یا نبودن مقدار را مدیریت کنند.

به بیان ساده، به‌جای اینکه در هر مرحله بپرسیم «آیا مقدار وجود دارد؟»، می‌توانیم عملیات بعدی را مستقیماً به نتیجه مرحله قبلی متصل کنیم.

در `std::optional` سه عملیات اصلی برای این منظور در ++C23 اضافه شده‌اند:

| تابع        | مسئولیت                                             |
| ----------- | --------------------------------------------------- |
| `and_then`  | اجرای عملیات بعدی که خودش یک `optional` برمی‌گرداند |
| `transform` | تبدیل مقدار موجود به یک مقدار جدید                  |
| `or_else`   | فراهم کردن یک `optional` جایگزین در صورت نبود مقدار |

نکته مهم این است که این عملیات‌ها فقط در صورت نیاز، تابع موردنظر را اجرا می‌کنند. بنابراین اگر `optional` خالی باشد، زنجیره عملیات به‌صورت طبیعی متوقف می‌شود.

## **معرفی تابع and_then**

تابع `and_then` زمانی استفاده می‌شود که بخواهیم بر اساس مقدار موجود در یک `optional`، عملیات دیگری انجام دهیم و نتیجه آن عملیات نیز از نوع `std::optional` باشد.

### **بررسی یک مثال ساده**

فرض کنید تابعی داریم که یک عدد دریافت می‌کند و در صورت مثبت بودن آن، یک `optional<int>` برمی‌گرداند:

```
#include <optional>

std::optional<int> divide(int value) {
    if (value == 0) {
        return std::nullopt;
    }

    return 100 / value;
}
```

حالا یک `optional<int>` داریم و می‌خواهیم عملیات تقسیم را روی مقدار آن انجام دهیم.

در روش قدیمی باید ابتدا وجود مقدار را بررسی کنیم:

```
std::optional<int> number = 10;

std::optional<int> result;

if (number) {
    result = divide(*number);
}
```

اما در ++C23 می‌توانیم همین عملیات را با استفاده از `and_then` انجام دهیم:

```
std::optional<int> number = 10;

auto result = number.and_then(divide);
```

در این مثال، اتفاقات زیر رخ می‌دهند:

- اگر `number` دارای مقدار باشد، تابع `divide` اجرا می‌شود.
- مقدار داخل `number` به تابع `divide` ارسال می‌شود.
- نتیجه تابع `divide` مستقیماً به‌عنوان نتیجه `and_then` برگردانده می‌شود.
- اگر `number` خالی باشد، تابع `divide` اصلاً اجرا نمی‌شود و نتیجه نیز یک `optional` خالی خواهد بود.

### **تفاوت مهم and_then با transform**

یکی از مهم‌ترین نکاتی که باید درباره `and_then` بدانیم، نوع خروجی تابعی است که به آن ارسال می‌کنیم.

تابع ارسال‌شده به `and_then` باید خودش یک `std::optional` برگرداند.

برای مثال:

```
std::optional<int> getValue(int value) {
    return value * 2;
}

std::optional<int> number = 10;

auto result = number.and_then(getValue);
```

در این مثال، تابع `getValue` یک `optional<int>` برمی‌گرداند و بنابراین استفاده از `and_then` صحیح است.

اما اگر تابع ما یک `int` معمولی برگرداند، استفاده از `and_then` صحیح نخواهد بود:

```
int doubleValue(int value) {
    return value * 2;
}

std::optional<int> number = 10;

// Compilation error
auto result = number.and_then(doubleValue);
```

دلیل این موضوع آن است که `and_then` برای اتصال عملیات‌هایی طراحی شده است که ممکن است خودشان با نبود مقدار مواجه شوند.

بنابراین اگر تابع بعدی یک `optional` برمی‌گرداند، `and_then` انتخاب مناسبی است.

## **معرفی تابع transform**

تابع `transform` زمانی استفاده می‌شود که بخواهیم مقدار داخل `optional` را به مقدار دیگری تبدیل کنیم، بدون اینکه وضعیت اختیاری بودن آن را از بین ببریم.

### **بررسی یک مثال ساده**

فرض کنید یک `optional<int>` داریم و می‌خواهیم مقدار آن را دو برابر کنیم.

در روش قدیمی:

```
std::optional<int> number = 10;

std::optional<int> result;

if (number) {
    result = *number * 2;
}
```

در ++C23 می‌توانیم همین کار را با `transform` انجام دهیم:

```
std::optional<int> number = 10;

auto result = number.transform([](int value) {
    return value * 2;
});
```

نتیجه همچنان یک `std::optional<int>` خواهد بود.

رفتار این تابع به شکل زیر است:

- اگر `number` دارای مقدار باشد، Lambda اجرا می‌شود و نتیجه آن داخل یک `optional` جدید قرار می‌گیرد.
- اگر `number` خالی باشد، Lambda اجرا نمی‌شود و نتیجه نیز خالی خواهد بود.

### **تبدیل نوع مقدار داخل optional**

یکی از کاربردهای مهم `transform` این است که می‌توانیم نوع مقدار داخل `optional` را تغییر دهیم.

برای مثال، فرض کنید یک عدد داریم و می‌خواهیم آن را به رشته تبدیل کنیم:

```
#include <iostream>
#include <optional>
#include <string>

int main() {
    std::optional<int> number = 123;

    auto result = number.transform([](int value) {
        return std::to_string(value);
    });

    if (result) {
        std::cout << *result << '\n';
    }
}
```

در این مثال:

- نوع اولیه `std::optional<int>` است.
- تابع تبدیل، یک `std::string` برمی‌گرداند.
- نوع خروجی `transform` برابر با `std::optional<std::string>` خواهد بود.

بنابراین `transform` علاوه بر تبدیل مقدار، وضعیت اختیاری بودن آن را نیز حفظ می‌کند.

### **تفاوت transform با and_then**

این دو تابع از نظر نحوه کار شباهت زیادی دارند، اما تفاوت مهمی میان آن‌ها وجود دارد.

فرض کنید تابعی داریم که یک عدد را دو برابر می‌کند:

```
int doubleValue(int value) {
    return value * 2;
}
```

برای این تابع باید از `transform` استفاده کنیم:

```
std::optional<int> number = 10;

auto result = number.transform(doubleValue);
```

اما اگر تابع ما خودش یک `optional` برگرداند:

```
std::optional<int> divide(int value) {
    if (value == 0) {
        return std::nullopt;
    }

    return 100 / value;
}
```

باید از `and_then` استفاده کنیم:

```
std::optional<int> number = 10;

auto result = number.and_then(divide);
```

دلیل این تفاوت را می‌توان به شکل زیر خلاصه کرد:

| ویژگی                        | `transform`         | `and_then`                    |
| ---------------------------- | ------------------- | ----------------------------- |
| ورودی تابع                   | مقدار داخل optional | مقدار داخل optional           |
| خروجی تابع                   | یک مقدار معمولی     | یک optional                   |
| نوع خروجی عملیات             | `optional<U>`       | همان نوع optional برگشتی تابع |
| حفظ وضعیت خالی بودن          | بله                 | بله                           |
| اجرای تابع در صورت خالی بودن | خیر                 | خیر                           |

به خاطر سپردن این قانون ساده کافی است:

- اگر تابع بعدی یک مقدار معمولی تولید می‌کند، از `transform` استفاده کنید.
- اگر تابع بعدی خودش ممکن است با نبود مقدار مواجه شود و یک `optional` برمی‌گرداند، از `and_then` استفاده کنید.

## **معرفی تابع or_else**

دو تابع قبلی برای انجام عملیات روی مقداری استفاده می‌شوند که ممکن است وجود داشته باشد.

اما گاهی اوقات می‌خواهیم در صورت نبود مقدار، یک عملیات جایگزین انجام دهیم.

برای مثال، فرض کنید اطلاعات کاربر را از یک پایگاه داده دریافت می‌کنیم. اگر کاربر وجود نداشته باشد، می‌خواهیم اطلاعات پیش‌فرضی را برگردانیم.

تابع `or_else` دقیقاً برای چنین شرایطی طراحی شده است.

### **بررسی یک مثال ساده**

فرض کنید یک `optional<int>` داریم:

```
std::optional<int> number = std::nullopt;
```

در روش قدیمی، برای تعیین مقدار جایگزین باید شرط بنویسیم:

```
std::optional<int> result = number;

if (!result) {
    result = 100;
}
```

اما در ++C23 می‌توانیم از `or_else` استفاده کنیم:

```
auto result = number.or_else([] {
    return std::optional<int>{100};
});
```

رفتار این تابع به شکل زیر است:

- اگر `number` دارای مقدار باشد، همان مقدار حفظ می‌شود و Lambda اجرا نمی‌شود.
- اگر `number` خالی باشد، Lambda اجرا می‌شود و نتیجه آن برگردانده می‌شود.

### **نکته مهم درباره نوع خروجی**

برخلاف `transform`، تابع ارسال‌شده به `or_else` باید یک `std::optional` با همان نوع مقدار برگرداند.

برای مثال:

```
std::optional<int> number = std::nullopt;

auto result = number.or_else([] {
    return std::optional<int>{100};
});
```

کد زیر صحیح نیست:

```
std::optional<int> number = std::nullopt;

// Compilation error
auto result = number.or_else([] {
    return 100;
});
```

زیرا `or_else` برای دریافت یک مقدار معمولی طراحی نشده است؛ بلکه انتظار دارد یک `optional` جایگزین دریافت کند.

### **تفاوت or_else با value_or**

ممکن است این سؤال مطرح شود که تابع `or_else` چه تفاوتی با تابع قدیمی `value_or` دارد؟

هر دو برای تعیین مقدار جایگزین در صورت نبود مقدار استفاده می‌شوند، اما نحوه کار آن‌ها متفاوت است.

برای مثال:

```
std::optional<int> number = std::nullopt;

int first = number.value_or(100);

auto second = number.or_else([] {
    return std::optional<int>{100};
});
```

تفاوت‌های مهم این دو عبارت‌اند از:

| ویژگی               | `value_or`                                      | `or_else`                                    |
| ------------------- | ----------------------------------------------- | -------------------------------------------- |
| نوع خروجی           | مقدار معمولی `T`                                | `optional<T>`                                |
| نوع مقدار جایگزین   | `T` یا مقدار قابل تبدیل به آن                   | `optional<T>`                                |
| اجرای مقدار جایگزین | آرگومان تابع پیش از ورود به تابع ارزیابی می‌شود | تابع جایگزین فقط هنگام خالی بودن اجرا می‌شود |
| حفظ optional بودن   | خیر                                             | بله                                          |

نکته مهم درباره `value_or` این است که آرگومان آن به‌صورت معمول پیش از فراخوانی تابع ارزیابی می‌شود.

بنابراین اگر ساخت مقدار جایگزین هزینه‌بر باشد، استفاده از `or_else` می‌تواند از اجرای غیرضروری آن جلوگیری کند.

برای مثال:

```
std::optional<int> number = 10;

auto result = number.or_else([] {
    std::cout << "Creating fallback value\n";
    return std::optional<int>{100};
});
```

در این مثال، چون `number` دارای مقدار است، پیام موردنظر چاپ نمی‌شود.

اما با `value_or` نمی‌توان چنین رفتار Lazy را با یک آرگومان معمولی ایجاد کرد.

## **ترکیب Monadic Operations**

یکی از مهم‌ترین مزایای اضافه شدن این توابع، امکان ترکیب آن‌ها برای ساخت زنجیره‌ای از عملیات است.

در واقع، ارزش اصلی این قابلیت‌ها زمانی مشخص می‌شود که چند عملیات وابسته به یکدیگر داشته باشیم.

### **بررسی یک مثال کاربردی**

فرض کنید می‌خواهیم اطلاعات یک کاربر را دریافت کنیم و سپس نام او را استخراج کنیم.

برای این کار سه تابع داریم:

```
#include <optional>
#include <string>

struct User {
    int id;
    std::string name;
};

std::optional<User> findUser(int id) {
    if (id == 10) {
        return User{10, "Hadi"};
    }

    return std::nullopt;
}

std::optional<std::string> getUserName(const User& user) {
    if (user.name.empty()) {
        return std::nullopt;
    }

    return user.name;
}

std::string toUpperCase(std::string name) {
    for (char& ch : name) {
        if (ch >= 'a' && ch <= 'z') {
            ch -= ('a' - 'A');
        }
    }

    return name;
}
```

حالا می‌خواهیم:

- کاربر را پیدا کنیم.
- نام کاربر را دریافت کنیم.
- نام را به حروف بزرگ تبدیل کنیم.

در روش قدیمی باید هر مرحله را جداگانه بررسی کنیم:

```
std::optional<std::string> result;

auto user = findUser(10);

if (user) {
    auto name = getUserName(*user);

    if (name) {
        result = toUpperCase(*name);
    }
}
```

اما با استفاده از قابلیت‌های ++C23 می‌توانیم همین عملیات را به شکل زیر بنویسیم:

```
auto result = findUser(10)
    .and_then(getUserName)
    .transform(toUpperCase);
```

در این زنجیره:

- تابع `findUser` یک `optional<User>` برمی‌گرداند.
- تابع `and_then` مقدار `User` را به `getUserName` ارسال می‌کند.
- خروجی `getUserName` یک `optional<string>` است.
- تابع `transform` نام کاربر را به حروف بزرگ تبدیل می‌کند.
- نتیجه نهایی یک `optional<string>` خواهد بود.

نکته بسیار مهم این است که اگر در هر مرحله یک `optional` خالی تولید شود، مراحل بعدی اجرا نمی‌شوند.

برای مثال، اگر کاربر پیدا نشود، نه تابع `getUserName` اجرا می‌شود و نه تابع `toUpperCase`.

این رفتار باعث می‌شود زنجیره عملیات بدون نیاز به شرط‌های تو‌در‌تو، وضعیت نبود مقدار را به‌درستی مدیریت کند.

### **ترکیب چند عملیات مختلف**

می‌توانیم هر سه تابع را در یک زنجیره استفاده کنیم.

برای مثال، فرض کنید می‌خواهیم ابتدا یک مقدار اختیاری را تبدیل کنیم و در صورت نبود مقدار، یک مقدار جایگزین تولید کنیم:

```
#include <iostream>
#include <optional>
#include <string>

int main() {
    std::optional<int> number = 10;

    auto result = number
        .transform([](int value) {
            return std::to_string(value * 2);
        })
        .or_else([] {
            return std::optional<std::string>{"Unknown"};
        });

    if (result) {
        std::cout << *result << '\n';
    }
}
```

در این مثال:

- اگر `number` دارای مقدار باشد، مقدار آن دو برابر و سپس به رشته تبدیل می‌شود.
- اگر `number` خالی باشد، مقدار `"Unknown"` تولید می‌شود.
- نتیجه نهایی در هر دو حالت یک `optional<string>` است.

این مثال نشان می‌دهد که چگونه می‌توانیم عملیات تبدیل و مدیریت مقدار جایگزین را بدون نوشتن شرط‌های اضافی ترکیب کنیم.

## **بررسی رفتار Lazy Evaluation**

یکی از ویژگی‌های مهم Monadic Operations این است که توابع ارسال‌شده فقط در صورت نیاز اجرا می‌شوند.

به این رفتار Lazy Evaluation گفته می‌شود.

برای مثال:

```
#include <iostream>
#include <optional>

int main() {
    std::optional<int> number = std::nullopt;

    auto result = number.transform([](int value) {
        std::cout << "Transform executed\n";
        return value * 2;
    });

    std::cout << "Finished\n";
}
```

خروجی:

```
Finished
```

همان‌طور که مشاهده می‌کنید، پیام داخل Lambda چاپ نشده است؛ زیرا `number` خالی بوده و تابع `transform` نیازی به اجرای Lambda نداشته است.

همین رفتار درباره `and_then` و `or_else` نیز وجود دارد:

| تابع        | شرایط اجرای Callable   |
| ----------- | ---------------------- |
| `and_then`  | فقط در صورت وجود مقدار |
| `transform` | فقط در صورت وجود مقدار |
| `or_else`   | فقط در صورت نبود مقدار |

این ویژگی به‌خصوص زمانی اهمیت پیدا می‌کند که عملیات موردنظر هزینه‌بر باشد یا دارای Side Effect باشد.

برای مثال، می‌توانیم عملیات خواندن فایل، دسترسی به Database یا تولید مقدار جایگزین را فقط در زمان موردنیاز اجرا کنیم.

البته Lazy بودن این توابع به معنی Lazy بودن تمام عبارت‌های ارسال‌شده به آن‌ها نیست. آرگومان‌های یک فراخوانی معمولی در ++C پیش از ورود به تابع ارزیابی می‌شوند.

بنابراین اگر عملیاتی باید حتماً به‌صورت Lazy اجرا شود، باید آن را داخل Callable قرار دهیم.

## **بررسی Value Category و Move Semantics**

یکی از نکات مهم در استفاده حرفه‌ای از Monadic Operations، نحوه انتقال مقدار داخل `optional` است.

توابع جدید `std::optional` دارای چهار Overload برای مدیریت انواع مختلف Value Category هستند:

- `&`
- `const &`
- `&&`
- `const &&`

این Overloadها تعیین می‌کنند که مقدار داخلی با چه نوع Referenceای در اختیار تابع قرار بگیرد.

### **استفاده از Lvalue**

فرض کنید یک `optional` معمولی داریم:

```
std::optional<std::string> name = "Hadi";

auto result = name.transform([](std::string& value) {
    return value.size();
});
```

از آنجا که `name` یک Lvalue است، مقدار داخلی آن به‌صورت Lvalue Reference در اختیار Lambda قرار می‌گیرد.

بنابراین می‌توانیم در صورت نیاز مقدار اصلی را تغییر دهیم:

```
std::optional<std::string> name = "Hadi";

name.transform([](std::string& value) {
    value += " Abbasi";
    return value.size();
});
```

در این مثال، مقدار داخل `name` تغییر می‌کند.

### **استفاده از Rvalue و Move Semantics**

اگر بخواهیم مقدار داخلی را به‌صورت Rvalue به تابع ارسال کنیم، می‌توانیم از `std::move` استفاده کنیم:

```
std::optional<std::string> name = "Hadi";

auto result = std::move(name).transform([](std::string&& value) {
    return value.size();
});
```

در این حالت، Overload مربوط به `&&` انتخاب می‌شود و مقدار داخلی به‌صورت Rvalue Reference در اختیار Lambda قرار می‌گیرد.

توجه داشته باشید که `std::move` خودش هیچ انتقالی انجام نمی‌دهد؛ بلکه فقط امکان انتخاب Overloadهای مناسب برای Move Semantics را فراهم می‌کند.

اگر Lambda مقدار را واقعاً Move کند، مقدار اولیه ممکن است در وضعیت Moved-from قرار بگیرد.

همچنین پس از Move کردن یک `optional`، نباید فرض کنیم که حتماً خالی شده است. وضعیت اختیاری بودن آن لزوماً تغییر نمی‌کند.

### **تفاوت const و غیر const**

اگر یک `optional` از نوع `const` باشد، حتی در صورت استفاده از `std::move`، مقدار داخلی آن به‌صورت `const T&&` در اختیار تابع قرار می‌گیرد.

از آنجا که بسیاری از Move Constructorها به `T&&` نیاز دارند، انتقال واقعی در این وضعیت معمولاً امکان‌پذیر نیست و ممکن است عملیات به Copy تبدیل شود.

بنابراین هنگام طراحی عملیات‌هایی که با اشیای سنگین سروکار دارند، توجه به Value Category و `const` بودن ورودی اهمیت زیادی دارد.

## **محدودیت‌ها و نکات فنی**

### **محدودیت‌های تابع and_then**

تابع `and_then` باید Callableای دریافت کند که نتیجه آن یک تخصص از `std::optional` باشد.

برای مثال:

```
std::optional<int> validOperation(int value) {
    return value;
}
```

استفاده از این تابع صحیح است:

```
std::optional<int> number = 10;

auto result = number.and_then(validOperation);
```

اما تابعی که `int`، `std::string` یا `void` برمی‌گرداند، نمی‌تواند مستقیماً به `and_then` ارسال شود.

نکته دیگر این است که نوع `optional` برگشتی الزاماً نباید با نوع `optional` اولیه یکسان باشد.

برای مثال:

```
std::optional<int> number = 10;

auto result = number.and_then([](int value) {
    return std::optional<std::string>{
        std::to_string(value)
    };
});
```

در اینجا نوع ورودی `optional<int>` و نوع خروجی `optional<string>` است.

### **محدودیت‌های تابع transform**

تابع `transform` باید یک مقدار معتبر برای قرار گرفتن داخل `std::optional` تولید کند.

بنابراین خروجی Callable نباید از نوع `void`، Reference، Array، `std::nullopt_t` یا `std::in_place_t` باشد.

برای مثال، کد زیر معتبر نیست:

```
std::optional<int> number = 10;

// Invalid: transform cannot store void in optional.
auto result = number.transform([](int value) {
    std::cout << value;
});
```

زیرا Lambda هیچ مقداری برنمی‌گرداند و نوع خروجی آن `void` است.

اگر هدف ما فقط اجرای یک عملیات جانبی باشد، می‌توانیم از `and_then` استفاده کنیم و در انتها یک `optional` مناسب برگردانیم؛ البته اگر چنین طراحی‌ای واقعاً با منطق برنامه سازگار باشد.

همچنین توجه کنید که `transform` برای تولید Reference طراحی نشده است. اگر تابع تبدیل یک Reference برگرداند، نمی‌توانیم انتظار داشته باشیم که نتیجه یک `optional` از نوع Reference باشد.

### **محدودیت‌های تابع or_else**

تابع `or_else` باید یک `optional` با همان نوع مقدار داخلی برگرداند.

برای مثال، اگر نوع اولیه `optional<int>` باشد، نتیجه تابع جایگزین نیز باید `optional<int>` باشد.

همچنین این تابع دارای محدودیت‌هایی مرتبط با Copy و Move Construction است:

- در Overload مربوط به `const &`، نوع داخلی باید Copy Constructible باشد.
- در Overload مربوط به `&&`، نوع داخلی باید Move Constructible باشد.

این محدودیت‌ها به این دلیل وجود دارند که در صورت وجود مقدار، تابع باید بتواند همان `optional` را به‌عنوان نتیجه برگرداند.

### **مدیریت Exception**

توابع `and_then`، `transform` و `or_else` تضمین نمی‌کنند که Callable ارسال‌شده بدون Exception اجرا شود.

اگر Callable یک Exception پرتاب کند، Exception به فراخواننده منتقل می‌شود.

برای مثال:

```
std::optional<int> number = 10;

auto result = number.transform([](int value) {
    if (value < 0) {
        throw std::runtime_error("Invalid value");
    }

    return value * 2;
});
```

اگر Lambda اجرا شود و Exception پرتاب کند، نتیجه یک `optional` خالی نخواهد بود؛ بلکه Exception به بیرون منتقل می‌شود.

بنابراین باید تفاوت میان دو مفهوم را در نظر داشته باشیم:

- نبود مقدار در `optional`
- وقوع Exception هنگام اجرای عملیات

این دو وضعیت از نظر معنایی کاملاً متفاوت هستند.

## **تفاوت std::optional با std::expected**

در ++C23 نوع دیگری به نام `std::expected` نیز به Standard Library اضافه شده است که برای مدیریت عملیات دارای احتمال شکست طراحی شده است.

ممکن است این سؤال مطرح شود که چه زمانی باید از `std::optional` و چه زمانی باید از `std::expected` استفاده کنیم؟

پاسخ به نوع اطلاعاتی بستگی دارد که می‌خواهیم هنگام شکست عملیات در اختیار داشته باشیم.

### **استفاده از std::optional**

اگر فقط برایمان مهم است که آیا یک مقدار وجود دارد یا خیر، `std::optional` انتخاب مناسبی است.

برای مثال:

```
std::optional<User> findUser(int id);
```

در اینجا ممکن است کاربر پیدا شود یا پیدا نشود.

اگر کاربر وجود نداشته باشد، الزاماً نیازی نیست علت دیگری را گزارش کنیم.

### **استفاده از std::expected**

اما اگر بخواهیم علاوه بر نتیجه عملیات، علت شکست را نیز در اختیار داشته باشیم، `std::expected` انتخاب مناسب‌تری است.

```
#include <expected>
#include <string>

std::expected<User, std::string> findUser(int id) {
    if (id <= 0) {
        return std::unexpected("Invalid user ID");
    }

    if (id != 10) {
        return std::unexpected("User not found");
    }

    return User{10, "Hadi"};
}
```

در این مثال، دو دلیل متفاوت برای شکست عملیات داریم و می‌توانیم هرکدام را به‌صورت جداگانه گزارش کنیم.

نوع `std::expected` نیز در ++C23 عملیات Monadic مشابهی مانند `and_then`، `transform` و `or_else` دارد؛ البته معنای `or_else` در آن با `optional` متفاوت است و برای مدیریت مسیر خطا استفاده می‌شود.

| ویژگی                    | `std::optional`                 | `std::expected`                         |
| ------------------------ | ------------------------------- | --------------------------------------- |
| نمایش مقدار موفق         | بله                             | بله                                     |
| نمایش نبود مقدار یا شکست | بله                             | بله                                     |
| نگهداری علت خطا          | خیر                             | بله                                     |
| عملیات Monadic           | بله، از ++C23                   | بله، از ++C23                           |
| کاربرد اصلی              | مقدار ممکن است وجود نداشته باشد | عملیات ممکن است با خطای مشخص شکست بخورد |

به‌طور کلی، اگر نبود مقدار یک وضعیت طبیعی در منطق برنامه باشد، `std::optional` مناسب است. اگر شکست عملیات نیازمند گزارش علت باشد، `std::expected` انتخاب بهتری خواهد بود.

## **بررسی سازگاری با استاندارد ++C23**

قابلیت‌های جدید `std::optional` بخشی از Standard Library در ++C23 هستند و برای استفاده از آن‌ها باید کامپایلر و کتابخانه استاندارد مورد استفاده، این قابلیت‌ها را پیاده‌سازی کرده باشند.

### **بررسی Feature Test Macro**

برای تشخیص پشتیبانی کتابخانه استاندارد از Monadic Operations می‌توانیم از Macro زیر استفاده کنیم:

```
#include <optional>

#if defined(__cpp_lib_optional) && __cpp_lib_optional >= 202110L

// Monadic operations are available.

#else

// Monadic operations are not available.

#endif
```

مقدار Feature Test Macro مربوط به این قابلیت برابر است با:

```
__cpp_lib_optional == 202110L
```

این Macro در هدر `<version>` نیز قابل بررسی است.

توجه کنید که صرفاً انتخاب گزینه `-std=c++23` در کامپایلر، تضمین نمی‌کند که تمام قابلیت‌های کتابخانه استاندارد ++C23 در نسخه مورد استفاده پیاده‌سازی شده باشند.

بنابراین بهتر است علاوه بر بررسی نسخه زبان، پشتیبانی Standard Library را نیز بررسی کنیم.

### **قابلیت‌هایی که نباید با C++23 اشتباه گرفته شوند**

استاندارد ++C23 تمام قابلیت‌هایی را که امروزه برای `std::optional` مشاهده می‌کنیم اضافه نکرده است.

برای مثال، قابلیت‌های زیر مربوط به استاندارد ++C26 هستند:

- پشتیبانی از Range و قابلیت استفاده از `std::optional` به‌عنوان یک Range با صفر یا یک عنصر.
- اضافه شدن تخصص `std::optional<T&>` برای نگهداری Reference.

بنابراین نباید این قابلیت‌ها را جزو بهبودهای ++C23 در نظر بگیریم.

در ++C23 تمرکز اصلی بهبود `std::optional` بر اضافه شدن Monadic Operations بوده است.

## **نکات مهم در طراحی و استفاده حرفه‌ای**

### **از transform برای عملیات تبدیلی استفاده کنید**

اگر هدف شما صرفاً تبدیل مقدار داخلی به مقدار دیگری است، بهتر است از `transform` استفاده کنید.

برای مثال:

```
std::optional<int> number = 10;

auto result = number.transform([](int value) {
    return value * 2;
});
```

استفاده از `and_then` برای چنین عملیاتی مناسب نیست؛ زیرا تابع تبدیل نیازی ندارد خودش یک `optional` تولید کند.

### **از and_then برای عملیات زنجیره‌ای استفاده کنید**

اگر عملیات بعدی ممکن است با نبود مقدار مواجه شود، بهتر است از `and_then` استفاده کنید.

برای مثال:

```
std::optional<User> user = findUser(10);

auto result = user.and_then(getUserName);
```

این روش باعث می‌شود در صورت خالی بودن نتیجه مرحله قبلی، عملیات بعدی اجرا نشود.

### **از or_else برای تولید مقدار جایگزین استفاده کنید**

اگر می‌خواهید در صورت نبود مقدار، یک عملیات جایگزین انجام دهید، `or_else` انتخاب مناسبی است.

به‌خصوص زمانی که تولید مقدار جایگزین هزینه‌بر است، Lazy بودن این تابع اهمیت پیدا می‌کند.

### **از زنجیره‌های بیش از حد پیچیده اجتناب کنید**

با وجود اینکه Monadic Operations امکان نوشتن زنجیره‌های طولانی را فراهم می‌کنند، نباید خوانایی کد را فدای کوتاه‌تر شدن آن کنیم.

برای مثال، اگر یک زنجیره شامل تعداد زیادی Lambda پیچیده باشد، بهتر است بخشی از عملیات را در توابع مستقل قرار دهیم.

هدف اصلی این قابلیت‌ها ساده‌تر کردن مدیریت جریان داده و نبود مقدار است، نه صرفاً کاهش تعداد خطوط کد.

### **به Side Effectها توجه کنید**

از آنجا که اجرای Callableها وابسته به وضعیت `optional` است، ممکن است بعضی عملیات‌ها اصلاً اجرا نشوند.

بنابراین اگر داخل Lambda عملیات‌هایی مانند نوشتن در فایل، تغییر وضعیت یک Object یا ارسال درخواست شبکه انجام می‌دهید، باید به این رفتار توجه داشته باشید.

بهتر است تا حد امکان، از این توابع برای تبدیل و پردازش داده استفاده کنیم و Side Effectها را به شکل مشخص و قابل پیش‌بینی مدیریت کنیم.

## **جمع‌بندی**

استاندارد ++C23 با اضافه کردن سه تابع `and_then`، `transform` و `or_else`، استفاده از `std::optional` را بسیار انعطاف‌پذیرتر کرده است.

این سه تابع هرکدام مسئولیت مشخصی دارند:

| تابع        | کاربرد اصلی                                     |
| ----------- | ----------------------------------------------- |
| `and_then`  | اجرای عملیات بعدی که خروجی آن یک `optional` است |
| `transform` | تبدیل مقدار داخلی به یک مقدار جدید              |
| `or_else`   | تولید یک `optional` جایگزین در صورت نبود مقدار  |

مهم‌ترین مزیت این قابلیت‌ها، امکان ترکیب عملیات مختلف بدون نیاز به نوشتن شرط‌های تکراری برای بررسی وجود مقدار است.

در نتیجه، کدهایی که با چندین مرحله پردازش داده‌های اختیاری سروکار دارند، می‌توانند خواناتر، ساختاریافته‌تر و ساده‌تر شوند.

البته این قابلیت‌ها جایگزین کامل شرط‌های `if` نیستند. در مواردی که منطق برنامه پیچیده است یا نیاز به مدیریت چند مسیر متفاوت داریم، استفاده از شرط‌های معمولی همچنان انتخاب مناسبی خواهد بود.

در نهایت، بهتر است این سه تابع را به‌عنوان ابزارهایی برای بیان بهتر جریان پردازش داده در طراحی مدرن ++C در نظر بگیریم.

## **منابع و مراجع**

- [cppreference — std::optional](https://en.cppreference.com/w/cpp/utility/optional?utm_source=chatgpt.com)
- [cppreference — std::optional::and_then](https://en.cppreference.com/w/cpp/utility/optional/and_then?utm_source=chatgpt.com)
- [cppreference — std::optional::transform](https://en.cppreference.com/w/cpp/utility/optional/transform?utm_source=chatgpt.com)
- [cppreference — std::optional::or_else](https://en.cppreference.com/w/cpp/utility/optional/or_else?utm_source=chatgpt.com)
- [WG21 — P0798R8: Monadic Operations for std::optional](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2021/p0798r8.html?utm_source=chatgpt.com)
- [C++ Working Draft — Optional Objects](https://eel.is/c++draft/optional?utm_source=chatgpt.com)

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>