<div align="center">

[🇺🇸 English](../../en/cpp23/std_forward_like.md) | [🇮🇷 فارسی](./std_forward_like.md)

</div>

---

# **معرفی std::forward_like در ++C23**

قابلیت `std::forward_like` یکی از امکانات جدید Standard Library در استاندارد ++C23 است که برای کنترل هوشمندانه‌ی **Value Category** و **CV-Qualifiers** یک شیء بر اساس ویژگی‌های Type دیگری طراحی شده است.

این قابلیت به‌خصوص در طراحی Generic Components، پیاده‌سازی Lambdaهای پیشرفته، مدیریت Memberها، طراحی Wrapperها و استفاده از قابلیت Explicit Object Parameter در ++C23 کاربرد دارد.

برای درک اهمیت این قابلیت، ابتدا باید به مشکلی توجه کنیم که در طراحی کلاس‌های مدرن ++C وجود دارد: گاهی لازم است یک Member را به شکلی برگردانیم یا به تابع دیگری ارسال کنیم که رفتار آن از نظر `const` بودن و Lvalue یا Rvalue بودن، با Object مالک آن Member هماهنگ باشد.

در ++C20 و نسخه‌های قدیمی‌تر، پیاده‌سازی این رفتار همیشه ساده و خوانا نبود. تابع `std::forward_like` در ++C23 این امکان را فراهم می‌کند تا بتوانیم ویژگی‌های موردنظر را از یک Type به Object دیگری منتقل کنیم.

## **معرفی قابلیت std::forward_like**

تابع `std::forward_like` در Header استاندارد `<utility>` تعریف شده و از ++C23 در دسترس است.

تعریف کلی آن به شکل زیر است:

```
template<class T, class U>
constexpr auto&& forward_like(U&& x) noexcept;
```

این تابع یک Reference به `x` برمی‌گرداند که ویژگی‌های مشخصی از Type مربوط به `T&&` را به ارث برده است.

به بیان دقیق‌تر، دو ویژگی از Type مربوط به `T` برای ساخت Type خروجی استفاده می‌شوند:

- **CV-Qualification:** اگر `T` از نوع `const` باشد، خروجی نیز `const` خواهد بود.
- **Value Category:** اگر `T` یک Lvalue Reference باشد، خروجی Lvalue Reference خواهد بود؛ در غیر این صورت، خروجی Rvalue Reference خواهد بود.

نکته مهم این است که `std::forward_like` خود Object جدیدی ایجاد نمی‌کند، بلکه Referenceای با ویژگی‌های موردنظر به همان Object ورودی برمی‌گرداند.

## **مفهوم Value Category و CV-Qualifiers**

برای درک عملکرد این قابلیت، ابتدا باید دو مفهوم اصلی آن را مرور کنیم.

### **مفهوم Lvalue و Rvalue**

در ++C هر Expression از نظر Value Category در یکی از دسته‌های اصلی زیر قرار می‌گیرد:

- **Lvalue:** عبارتی که هویت مشخصی دارد و معمولاً می‌توان با گرفتن Address به Object مربوط به آن دسترسی پیدا کرد.
- **Xvalue:** عبارتی که به یک Object دارای هویت اشاره می‌کند، اما امکان انتقال منابع آن وجود دارد.
- **Prvalue:** عبارتی که یک مقدار محاسبه‌شده تولید می‌کند و معمولاً برای ساخت یا مقداردهی Object استفاده می‌شود.

از نظر دسته‌بندی کلی:

- Lvalue یک Glvalue است.
- Xvalue یک Glvalue است.
- Xvalue و Prvalue هر دو Rvalue محسوب می‌شوند.

در بحث `std::forward_like` تمرکز اصلی بر تفاوت Lvalue و Rvalue است؛ زیرا این تفاوت تعیین می‌کند Reference خروجی از چه نوعی باشد.

### **مفهوم CV-Qualifiers**

در ++C دو Qualifier اصلی برای کنترل دسترسی به Object وجود دارند:

- `const`: جلوگیری از تغییر Object از طریق Reference یا Pointer مربوطه.
- `volatile`: مشخص کردن دسترسی‌هایی که نباید مانند دسترسی‌های معمولی توسط Compiler بهینه‌سازی شوند.

در `std::forward_like`، Qualifier مربوط به `const` از Type الگو بررسی می‌شود.

نکته مهم این است که `volatile` از Type الگو به Object مقصد منتقل نمی‌شود؛ اما اگر Object مقصد از ابتدا `volatile` باشد، این ویژگی حفظ خواهد شد.

## **نحوه عملکرد std::forward_like**

برای درک دقیق رفتار تابع، دو پارامتر Template آن را بررسی می‌کنیم:

```
template<class T, class U>
constexpr auto&& forward_like(U&& x) noexcept;
```

پارامتر `T` مشخص می‌کند که Reference خروجی چه ویژگی‌هایی داشته باشد.

پارامتر `U` نیز Type مربوط به Object ورودی را مشخص می‌کند و به کمک Reference Collapsing و Type Deduction، ویژگی‌های اصلی آن حفظ می‌شوند.

### **قانون اول: انتقال const**

اگر Type مربوط به `T` دارای `const` باشد، Reference خروجی نیز باید به Object از نوع `const` اشاره کند.

در غیر این صورت، وضعیت `const` از Object مقصد حفظ می‌شود، اما `const` جدیدی از `T` اضافه نخواهد شد.

برای مثال:

```
#include <iostream>
#include <type_traits>
#include <utility>

int main()
{
    int value = 100;

    auto& a = std::forward_like<int&>(value);
    auto& b = std::forward_like<const int&>(value);

    static_assert(std::is_same_v<decltype(a), int&>);
    static_assert(std::is_same_v<decltype(b), const int&>);
}
```

در مثال بالا:

- در حالت اول، خروجی از نوع `int&` است.
- در حالت دوم، خروجی از نوع `const int&` است.

توجه کنید که خود متغیر `value` همچنان از نوع `int` است و تغییری در Type اصلی آن ایجاد نمی‌شود.

### **قانون دوم: انتقال Value Category**

قانون دوم مشخص می‌کند که خروجی Lvalue Reference باشد یا Rvalue Reference.

اگر `T` یک Lvalue Reference باشد، خروجی نیز Lvalue Reference خواهد بود.

در غیر این صورت، خروجی Rvalue Reference خواهد بود.

```
#include <type_traits>
#include <utility>

int main()
{
    int value = 100;

    auto& a = std::forward_like<int&>(value);

    auto&& b = std::forward_like<int>(value);

    static_assert(std::is_same_v<decltype(a), int&>);
    static_assert(std::is_same_v<decltype(b), int&&>);
}
```

در مثال بالا:

- خروجی اول از نوع `int&` است.
- خروجی دوم از نوع `int&&` است.

دقت کنید که حتی اگر آرگومان ورودی یک Lvalue باشد، تابع می‌تواند آن را به شکل Rvalue Reference برگرداند.

این رفتار مشابه کاری است که `std::move` انجام می‌دهد، اما تفاوت مهمی وجود دارد که در ادامه بررسی خواهیم کرد.

## **بررسی جدول رفتار std::forward_like**

برای درک بهتر قوانین، جدول زیر ترکیب‌های مختلف Type الگو و Type مقصد را نشان می‌دهد.

| Type الگو `T` | Type مقصد `U` | Type خروجی    |
| ------------- | ------------- | ------------- |
| `int&`        | `int`         | `int&`        |
| `int`         | `int`         | `int&&`       |
| `const int&`  | `int`         | `const int&`  |
| `const int`   | `int`         | `const int&&` |
| `int&`        | `const int`   | `const int&`  |
| `int`         | `const int`   | `const int&&` |
| `const int&`  | `const int`   | `const int&`  |
| `const int`   | `const int`   | `const int&&` |

در این جدول یک نکته مهم وجود دارد:

`std::forward_like` ویژگی `const` را با Object مقصد ترکیب می‌کند، اما Value Category را بر اساس Type الگو تعیین می‌کند.

به همین دلیل، حتی اگر Type مقصد `const` باشد، تابع نمی‌تواند آن را به یک Reference غیر `const` تبدیل کند.

### **نکته مهم درباره Reference Collapsing**

یکی از مکانیزم‌های مهم زبان ++C که در این قابلیت نقش دارد، Reference Collapsing است.

قوانین آن به شکل زیر هستند:

| ترکیب Referenceها | نتیجه |
| ----------------- | ----- |
| `T& &`            | `T&`  |
| `T& &&`           | `T&`  |
| `T&& &`           | `T&`  |
| `T&& &&`          | `T&&` |

به کمک این قوانین، می‌توان فهمید که چرا تابع `std::forward_like` با وجود استفاده از `auto&&` می‌تواند هم Lvalue Reference و هم Rvalue Reference برگرداند.

## **تفاوت std::forward_like با std::forward**

هر دو تابع برای کنترل نحوه انتقال Referenceها استفاده می‌شوند، اما هدف طراحی آن‌ها متفاوت است.

### **معرفی std::forward**

تابع `std::forward` از ++C11 در دسترس است و برای Perfect Forwarding طراحی شده است.

تعریف ساده‌شده آن به شکل زیر است:

```
template<class T>
constexpr T&& forward(std::remove_reference_t<T>& t) noexcept;

template<class T>
constexpr T&& forward(std::remove_reference_t<T>&& t) noexcept;
```

در این تابع، Type الگو معمولاً از طریق Template Argument Deduction در یک Forwarding Reference به دست می‌آید.

مثال:

```
#include <iostream>
#include <utility>

void process(int&)
{
    std::cout << "Lvalue\n";
}

void process(int&&)
{
    std::cout << "Rvalue\n";
}

template<class T>
void wrapper(T&& value)
{
    process(std::forward<T>(value));
}

int main()
{
    int x = 10;

    wrapper(x);
    wrapper(20);
}
```

خروجی:

```
Lvalue
Rvalue
```

در این مثال، `std::forward` Value Category اصلی آرگومان را حفظ می‌کند.

### **تفاوت اصلی در هدف طراحی**

در `std::forward`، هدف حفظ Value Category آرگومان اصلی یک تابع Template است.

اما در `std::forward_like`، هدف این است که ویژگی‌های مشخصی از یک Type دیگر را به Object مقصد منتقل کنیم.

به عبارت دیگر، `std::forward` بر اساس Type استنتاج‌شده از آرگومان خودش تصمیم می‌گیرد، ولی `std::forward_like` از Type الگوی مستقلی که به‌صورت Explicit مشخص می‌کنیم استفاده می‌کند.

مثال:

```
#include <iostream>
#include <utility>

void process(int&)
{
    std::cout << "Lvalue\n";
}

void process(int&&)
{
    std::cout << "Rvalue\n";
}

int main()
{
    int value = 100;

    process(std::forward<int&>(value));

    process(std::forward_like<int>(value));
}
```

خروجی:

```
Lvalue
Rvalue
```

در دستور اول، Type الگو `int&` است و خروجی Lvalue Reference خواهد بود.

در دستور دوم، Type الگو `int` است و خروجی Rvalue Reference خواهد بود.

### **مقایسه کاربردها**

| ویژگی                     | `std::forward`      | `std::forward_like`                     |
| ------------------------- | ------------------- | --------------------------------------- |
| استاندارد                 | ++C11               | ++C23                                   |
| هدف اصلی                  | Perfect Forwarding  | انتقال ویژگی‌های Reference از Type الگو |
| Type الگو                 | معمولاً استنتاج‌شده | به‌صورت Explicit                        |
| انتقال Value Category     | بله                 | بله                                     |
| افزودن const از Type الگو | خیر                 | بله                                     |
| کاربرد رایج               | Wrapperها           | Memberها و Objectهای وابسته به Owner    |

## **تفاوت std::forward_like با std::move**

یکی دیگر از تفاوت‌های مهم، مقایسه این قابلیت با `std::move` است.

تابع `std::move` از ++C11 وجود دارد و Object را به شکل Rvalue تبدیل می‌کند.

در واقع، این تابع تقریباً معادل یک `static_cast` به Rvalue Reference است:

```
static_cast<std::remove_reference_t<T>&&>(value);
```

مثال:

```
#include <iostream>
#include <utility>

void process(int&)
{
    std::cout << "Lvalue\n";
}

void process(int&&)
{
    std::cout << "Rvalue\n";
}

int main()
{
    int value = 100;

    process(std::move(value));

    process(std::forward_like<int&>(value));
}
```

خروجی:

```
Rvalue
Lvalue
```

در مثال بالا:

- `std::move` همیشه Object را به شکل Rvalue ارائه می‌کند.
- `std::forward_like<int&>` آن را به شکل Lvalue Reference ارائه می‌کند.

بنابراین، `std::forward_like` برخلاف `std::move` می‌تواند هم Lvalue و هم Rvalue تولید کند.

همچنین این تابع می‌تواند `const` را به Reference مقصد اضافه کند.

نکته مهم این است که هیچ‌کدام از این توابع به‌تنهایی عملیات Move انجام نمی‌دهند. آن‌ها صرفاً Value Category مربوط به Expression را تغییر می‌دهند تا در صورت وجود Overload مناسب، عملیات موردنظر انجام شود.

## **بررسی یک مشکل واقعی در طراحی کلاس‌ها**

یکی از مهم‌ترین کاربردهای `std::forward_like` زمانی مشخص می‌شود که بخواهیم Member یک کلاس را بر اساس وضعیت Object مالک آن در اختیار کدهای دیگر قرار دهیم.

فرض کنید کلاس زیر را داریم:

```
#include <string>
#include <utility>

class Message
{
private:
    std::string content;

public:
    Message(std::string value)
        : content(std::move(value))
    {
    }

    std::string& get() &
    {
        return content;
    }

    const std::string& get() const &
    {
        return content;
    }

    std::string&& get() &&
    {
        return std::move(content);
    }

    const std::string&& get() const &&
    {
        return std::move(content);
    }
};
```

در این کلاس چهار Overload مختلف برای تابع `get` تعریف کرده‌ایم.

علت این کار آن است که می‌خواهیم رفتار تابع متناسب با وضعیت Object مالک تغییر کند.

برای مثال:

```
Message message("Hello");

std::string& a = message.get();

std::string&& b = std::move(message).get();
```

در حالت اول، چون Object یک Lvalue است، خروجی نیز Lvalue Reference خواهد بود.

در حالت دوم، چون Object یک Rvalue است، خروجی Rvalue Reference خواهد بود.

این طراحی کاملاً معتبر است، اما در کلاس‌هایی با تعداد زیادی Member یا Wrapperهای پیچیده، نوشتن و نگهداری چندین Overload می‌تواند تکراری و دشوار باشد.

در چنین شرایطی، `std::forward_like` می‌تواند راهکار ساده‌تری ارائه دهد.

## **کاربرد std::forward_like در انتقال ویژگی‌های Owner به Member**

فرض کنید به‌جای آنکه Member مستقیماً با Owner ارتباط داشته باشد، بخواهیم یک Member مستقل را بر اساس وضعیت Object دیگری Forward کنیم.

برای مثال:

```
#include <iostream>
#include <string>
#include <utility>

int main()
{
    std::string content = "Hello";

    auto& a = std::forward_like<std::string&>(content);

    auto&& b = std::forward_like<std::string>(content);

    static_assert(
        std::is_same_v<decltype(a), std::string&>
    );

    static_assert(
        std::is_same_v<decltype(b), std::string&&>
    );
}
```

در این مثال، `content` یک Object مستقل است.

اما ما می‌توانیم با انتخاب Type الگو، مشخص کنیم که Reference خروجی چه رفتاری داشته باشد.

این دقیقاً همان ایده‌ای است که در طراحی کلاس‌های پیشرفته، Lambdaها و Wrapperها کاربرد پیدا می‌کند.

## **کاربرد در Explicit Object Parameter**

یکی از مهم‌ترین قابلیت‌های مرتبط با `std::forward_like`، ویژگی Explicit Object Parameter است که در ++C23 معرفی شده است.

این قابلیت به ما اجازه می‌دهد Object مربوط به `this` را به‌صورت یک پارامتر صریح در Declaration تابع دریافت کنیم.

برای مثال:

```
#include <iostream>

class Widget
{
public:
    void print(this auto&& self)
    {
        if constexpr (
            std::is_lvalue_reference_v<decltype(self)>
        )
        {
            std::cout << "Lvalue Object\n";
        }
        else
        {
            std::cout << "Rvalue Object\n";
        }
    }
};

int main()
{
    Widget widget;

    widget.print();

    std::move(widget).print();
}
```

خروجی:

```
Lvalue Object
Rvalue Object
```

در این مثال، برخلاف روش سنتی، `this` به شکل یک پارامتر صریح به تابع وارد شده است.

این ویژگی امکان نوشتن Member Functionهای Generic را فراهم می‌کند که می‌توانند وضعیت Object مالک را تشخیص دهند.

### **ترکیب Explicit Object Parameter با std::forward_like**

حالا فرض کنید یک Lambda داریم که متغیری را به‌صورت Copy Capture دریافت می‌کند.

می‌خواهیم وقتی Lambda به شکل Lvalue فراخوانی می‌شود، متغیر Captureشده نیز به شکل Lvalue ارائه شود؛ اما اگر Lambda به شکل Rvalue فراخوانی شد، همان متغیر به شکل Rvalue در اختیار تابع مقصد قرار بگیرد.

این دقیقاً یکی از کاربردهای اصلی `std::forward_like` است.

```
#include <iostream>
#include <string>
#include <type_traits>
#include <utility>

void process(std::string&)
{
    std::cout << "Lvalue message\n";
}

void process(std::string&&)
{
    std::cout << "Rvalue message\n";
}

int main()
{
    auto callback = [message = std::string("Hello")]
                    (this auto&& self)
    {
        process(
            std::forward_like<decltype(self)>(message)
        );
    };

    callback();

    std::move(callback)();
}
```

خروجی:

```
Lvalue message
Rvalue message
```

بیایید رفتار این مثال را دقیق‌تر بررسی کنیم.

در فراخوانی اول:

```
callback();
```

Lambda یک Lvalue است؛ بنابراین پارامتر `self` از نوع Lvalue Reference خواهد بود.

در نتیجه:

```
std::forward_like<decltype(self)>(message)
```

متغیر `message` را به شکل Lvalue Reference برمی‌گرداند.

اما در فراخوانی دوم:

```
std::move(callback)();
```

Lambda به شکل Rvalue فراخوانی می‌شود.

بنابراین `self` از نوع Rvalue Reference خواهد بود و `std::forward_like` نیز متغیر `message` را به شکل Rvalue Reference ارائه می‌کند.

این رفتار به ما اجازه می‌دهد Lambdaهایی طراحی کنیم که بر اساس Value Category خودشان، منابع داخلی‌شان را به شکل مناسبی در اختیار کدهای دیگر قرار دهند.

این قابلیت در طراحی Callbackها، عملیات Retry، پردازش یک‌باره و مدیریت Resourceها بسیار مفید است.

## **کاربرد در طراحی Wrapperها**

یکی دیگر از موارد استفاده، طراحی Wrapperهایی است که باید وضعیت Object اصلی را به Referenceهای داخلی منتقل کنند.

فرض کنید یک Wrapper داریم که یک Object دیگر را نگهداری می‌کند.

می‌خواهیم هنگام دسترسی به Object داخلی، رفتار Reference خروجی متناسب با وضعیت Wrapper باشد.

```
#include <iostream>
#include <string>
#include <type_traits>
#include <utility>

class StringWrapper
{
private:
    std::string value;

public:
    explicit StringWrapper(std::string text)
        : value(std::move(text))
    {
    }

    template<class Self>
    decltype(auto) get(this Self&& self)
    {
        return std::forward_like<Self>(self.value);
    }
};

int main()
{
    StringWrapper wrapper("Hello");

    static_assert(
        std::is_same_v<
            decltype(wrapper.get()),
            std::string&
        >
    );

    static_assert(
        std::is_same_v<
            decltype(std::move(wrapper).get()),
            std::string&&
        >
    );
}
```

در این مثال، فقط یک تابع `get` تعریف کرده‌ایم.

اما این تابع می‌تواند رفتارهای متفاوتی بر اساس وضعیت Object مالک داشته باشد.

- اگر Wrapper یک Lvalue باشد، Member نیز به شکل Lvalue Reference برگردانده می‌شود.
- اگر Wrapper یک Rvalue باشد، Member نیز به شکل Rvalue Reference برگردانده می‌شود.
- اگر Wrapper یک `const` باشد، Member نیز به شکل `const` ارائه می‌شود.

در نتیجه، نیازی به تعریف چندین Overload مجزا برای حالت‌های مختلف نداریم.

نکته مهم این است که این مثال از `Self` برای استنتاج Type مربوط به Object استفاده می‌کند و سپس با `std::forward_like` همان ویژگی‌ها را به Member منتقل می‌کند.

## **تفاوت Forward کردن Member واقعی با Forward کردن Member مستقل**

در طراحی زبان ++C، یک نکته ظریف وجود دارد که درک آن برای استفاده حرفه‌ای از `std::forward_like` ضروری است.

فرض کنید یک کلاس دارای Member واقعی باشد:

```
#include <string>
#include <utility>

class Data
{
public:
    std::string value;

    template<class Self>
    decltype(auto) get(this Self&& self)
    {
        return std::forward_like<Self>(self.value);
    }
};
```

در این مثال، `value` یک Member واقعی از Object مالک است.

برای چنین Memberهایی، زبان ++C مکانیزم‌های دیگری نیز در اختیار ما قرار می‌دهد.

برای مثال، در روش سنتی می‌توان از عبارت زیر استفاده کرد:

```
std::forward<decltype(object)>(object).value
```

این عبارت Member Access را مستقیماً روی Object Forwardشده انجام می‌دهد.

اما کاربرد اصلی `std::forward_like` زمانی اهمیت بیشتری پیدا می‌کند که Object موردنظر مستقیماً از طریق Member Access قابل دسترسی نباشد.

به چنین Objectهایی در Proposal مربوط به این قابلیت، اصطلاح Far Objects اشاره شده است.

برای مثال:

- متغیرهای Captureشده در Lambdaها
- Objectهایی که از طریق یک Wrapper مستقل نگهداری می‌شوند.
- Resourceهایی که در یک ساختار دیگر قرار دارند.
- داده‌هایی که از یک Object مالک مستقل هستند، اما باید از Value Category آن تبعیت کنند.

در این موارد، `std::forward_like` می‌تواند ویژگی‌های Owner را به Object دیگری منتقل کند.

## **بررسی مدل Merge در std::forward_like**

در طراحی این قابلیت، سه مدل مختلف برای تعیین رفتار Reference Casting مورد بررسی قرار گرفته‌اند:

- Merge Model
- Tuple Model
- Language Model

در نهایت، Merge Model برای `std::forward_like` انتخاب شده است.

علت انتخاب این مدل آن است که در بسیاری از کاربردهای موردنظر، لازم است `const` مربوط به Owner و Member با یکدیگر ترکیب شود و Value Category خروجی نیز بر اساس Owner تعیین شود.

### **مفهوم Merge Model**

در این مدل:

- `const` از Type الگو و Object مقصد با یکدیگر ترکیب می‌شود.
- Value Category خروجی بر اساس Type الگو تعیین می‌شود.
- اگر Owner یک Lvalue باشد، خروجی Lvalue خواهد بود.
- اگر Owner یک Rvalue باشد، خروجی Rvalue خواهد بود.

برای مثال:

| Owner        | Member        | نتیجه         |
| ------------ | ------------- | ------------- |
| `int&`       | `int&&`       | `int&`        |
| `int&&`      | `int&`        | `int&&`       |
| `const int&` | `int&&`       | `const int&`  |
| `int&&`      | `const int&`  | `const int&&` |
| `const int&` | `const int&&` | `const int&`  |

این جدول یکی از تفاوت‌های مهم Merge Model با رفتار معمول Reference Collapsing را نشان می‌دهد.

در واقع، هدف این نیست که Value Category مربوط به Owner و Member با یکدیگر ادغام شوند؛ بلکه Owner تعیین‌کننده Value Category خروجی است و `const` نیز از هر دو سمت در نظر گرفته می‌شود.

## **بررسی یک پیاده‌سازی مفهومی**

برای درک بهتر نحوه عملکرد این تابع، می‌توان یک پیاده‌سازی ساده و مفهومی از آن را بررسی کرد.

البته در پروژه‌های واقعی باید از نسخه استاندارد Library استفاده کنیم.

```
#include <type_traits>
#include <utility>

template<class T, class U>
constexpr auto&& forward_like(U&& x) noexcept
{
    constexpr bool add_const =
        std::is_const_v<std::remove_reference_t<T>>;

    if constexpr (std::is_lvalue_reference_v<T&&>)
    {
        if constexpr (add_const)
        {
            return std::as_const(x);
        }
        else
        {
            return static_cast<U&>(x);
        }
    }
    else
    {
        if constexpr (add_const)
        {
            return std::move(std::as_const(x));
        }
        else
        {
            return std::move(x);
        }
    }
}
```

در این پیاده‌سازی:

- ابتدا بررسی می‌کنیم که آیا `T` دارای `const` است یا خیر.
- سپس بررسی می‌کنیم که آیا `T&&` بعد از Reference Collapsing به Lvalue Reference تبدیل می‌شود یا خیر.
- در نهایت، بر اساس این دو ویژگی، Reference مناسب را برمی‌گردانیم.

این پیاده‌سازی برای Typeهای Referenceable و کاربردهای معمول طراحی شده است و جایگزین کامل Declaration و Constraints استاندارد نیست.

نکته مهم این است که نسخه واقعی استاندارد در Header مربوط به `<utility>` قرار دارد و نیازی به پیاده‌سازی مجدد آن نداریم.

## **محدودیت‌ها و نکات مهم**

با وجود کاربردهای متعدد، استفاده از `std::forward_like` نیازمند توجه به چند نکته مهم است.

### **عدم انجام عملیات Move به‌صورت مستقیم**

تابع `std::forward_like` هیچ عملیات Move مستقلی انجام نمی‌دهد.

برای مثال:

```
std::string value = "Hello";

auto&& result = std::forward_like<std::string>(value);
```

در این مثال، `result` از نوع `std::string&&` است.

اما خود `value` هنوز وجود دارد و محتوای آن صرفاً به دلیل فراخوانی این تابع منتقل نشده است.

عملیات Move زمانی اتفاق می‌افتد که از این Reference در عملیاتی استفاده شود که واقعاً منابع Object را منتقل کند.

### **احتمال Copy شدن Objectهای const**

یکی از نکات مهم در Move Semantics این است که Move Constructorهای معمولاً برای Typeهای غیر `const` طراحی می‌شوند.

برای مثال:

```
#include <iostream>
#include <string>
#include <utility>

int main()
{
    const std::string value = "Hello";

    auto&& result =
        std::forward_like<const std::string>(value);

    std::string copy = std::move(result);
}
```

در این مثال، `result` از نوع `const std::string&&` است.

اما `std::string` معمولاً Move Constructorای با امضای زیر دارد:

```
std::string(std::string&&);
```

این Constructor نمی‌تواند یک `const std::string&&` دریافت کند.

در نتیجه، هنگام مقداردهی `copy`، معمولاً Copy Constructor انتخاب می‌شود.

بنابراین، نباید تصور کنیم که تبدیل یک Object به Rvalue Reference همیشه به معنای اجرای Move Constructor است.

### **عدم انتقال volatile از Type الگو**

تابع `std::forward_like`، Qualifier مربوط به `volatile` را از Type الگو به Object مقصد منتقل نمی‌کند.

برای مثال:

```
#include <type_traits>
#include <utility>

int main()
{
    int value = 10;

    auto&& result =
        std::forward_like<volatile int>(value);

    static_assert(
        std::is_same_v<decltype(result), int&&>
    );
}
```

در این مثال، `volatile` در Type الگو وجود دارد، اما به Type خروجی منتقل نمی‌شود.

در مقابل، اگر Object مقصد از ابتدا `volatile` باشد، این ویژگی حفظ خواهد شد.

### **توجه به Lifetime و Dangling Reference**

یکی از خطرات مهم استفاده از Referenceها، ایجاد Dangling Reference است.

تابع `std::forward_like` هیچ مسئولیتی در مدیریت Lifetime مربوط به Object مقصد ندارد.

برای مثال:

```
#include <string>
#include <utility>

std::string&& create()
{
    std::string value = "Hello";

    return std::forward_like<std::string>(value);
}
```

این کد خطرناک است؛ زیرا تابع یک Reference به متغیر محلی برمی‌گرداند که با پایان اجرای تابع از بین می‌رود.

بنابراین، هنگام استفاده از `std::forward_like` باید Lifetime مربوط به Object مقصد را به‌درستی مدیریت کنیم.

### **عدم تبدیل Type اصلی Object**

این تابع Type اصلی Object را تغییر نمی‌دهد.

برای مثال، اگر یک Object از نوع `int` داشته باشیم، با استفاده از `std::forward_like<const int&>` آن Object به `const int` تبدیل نمی‌شود.

فقط Reference خروجی از طریق آن تابع به شکل `const int&` خواهد بود.

## **اشتباهات رایج در استفاده از std::forward_like**

چند اشتباه رایج وجود دارد که بهتر است هنگام استفاده از این قابلیت از آن‌ها اجتناب کنیم.

**اشتباه اول: تصور اینکه std::forward_like همان std::move است.**

این دو تابع رفتار یکسانی ندارند. تابع `std::move` همیشه Rvalue تولید می‌کند، اما `std::forward_like` می‌تواند Lvalue یا Rvalue تولید کند.

**اشتباه دوم: تصور اینکه این تابع عملیات Move انجام می‌دهد.**

این تابع فقط Reference را Cast می‌کند و انتقال منابع به رفتار عملیات بعدی وابسته است.

**اشتباه سوم: تصور اینکه const مربوط به Type الگو همیشه به شکل مستقیم به Object منتقل می‌شود.**

اگر Object مقصد از ابتدا `const` باشد، این ویژگی حفظ می‌شود؛ حتی اگر Type الگو `const` نباشد.

**اشتباه چهارم: نادیده گرفتن Lifetime مربوط به Object مقصد.**

این تابع می‌تواند Referenceهای مختلفی تولید کند، اما هیچ تضمینی برای معتبر ماندن Object مقصد ارائه نمی‌دهد.

**اشتباه پنجم: استفاده غیرضروری در کدهای ساده.**

اگر تنها به یک Lvalue Reference یا Rvalue Reference معمولی نیاز داریم، استفاده از `std::forward` یا `std::move` می‌تواند خواناتر باشد.

## **بررسی Feature-Test Macro**

برای بررسی پشتیبانی کتابخانه استاندارد از این قابلیت، می‌توان از Feature-Test Macro زیر استفاده کرد:

```
#include <iostream>
#include <utility>

int main()
{
#ifdef __cpp_lib_forward_like

    std::cout << "std::forward_like is supported\n";

#else

    std::cout << "std::forward_like is not supported\n";

#endif
}
```

مقدار Feature-Test Macro مربوط به این قابلیت برابر است با:

```
__cpp_lib_forward_like == 202207L
```

توجه داشته باشید که پشتیبانی از یک استاندارد زبان و پشتیبانی از امکانات Standard Library الزاماً هم‌زمان نیستند.

بنابراین، حتی اگر Compiler از ++C23 پشتیبانی کند، باید نسخه Standard Library مورد استفاده را نیز بررسی کنیم.

## **جمع‌بندی**

قابلیت `std::forward_like` یکی از امکانات مفید Standard Library در ++C23 است که امکان انتقال ویژگی‌های مشخصی از یک Type به Reference مربوط به Object دیگری را فراهم می‌کند.

این تابع به‌خصوص در طراحی کلاس‌های Generic، Wrapperها، Lambdaهای پیشرفته و ترکیب با Explicit Object Parameter کاربرد دارد.

مهم‌ترین ویژگی‌های آن عبارت‌اند از:

- انتقال Value Category از Type الگو به Object مقصد.
- اضافه کردن `const` در صورت وجود آن در Type الگو.
- حفظ `const` موجود در Object مقصد.
- امکان استفاده از Lvalue Reference و Rvalue Reference.
- عدم نیاز به تعریف Overloadهای متعدد در برخی طراحی‌های Generic.
- امکان Forward کردن متغیرهایی که مستقیماً Member یک Object نیستند.

در نهایت، باید توجه داشت که `std::forward_like` جایگزین `std::forward` یا `std::move` نیست؛ بلکه ابزار مکملی است که برای حل مسئله متفاوتی طراحی شده است.

در طراحی کتابخانه‌ها و Componentهای پیشرفته ++C، این قابلیت می‌تواند کدهای پیچیده مربوط به Reference Forwarding را خواناتر، کوتاه‌تر و قابل نگهداری‌تر کند.

## **منابع و مراجع**

- [cppreference – std::forward_like](https://en.cppreference.com/w/cpp/utility/forward_like?utm_source=chatgpt.com)
- [WG21 – P2445R1: std::forward_like](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2022/p2445r1.pdf?utm_source=chatgpt.com)
- [cppreference – C++23](https://en.cppreference.com/w/cpp/23?utm_source=chatgpt.com)
- [cppreference – Compiler Support for C++23](https://en.cppreference.com/w/cpp/compiler_support/23?utm_source=chatgpt.com)

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>