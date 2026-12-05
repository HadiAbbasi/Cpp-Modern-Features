<div align="center">

[🇺🇸 English](../../en/cpp23/explicit_object_parameter.md) | [🇮🇷 فارسی](./explicit_object_parameter.md)

</div>

---

# **قابلیت Explicit Object Parameter در ++C23**

## **مقدمه**

یکی از تغییرات جالب و کاربردی استاندارد ++C23، معرفی قابلیتی به نام **Explicit Object Parameter** است که معمولاً با عنوان **Deducing&#x20;**`this` نیز شناخته می‌شود.

این قابلیت به ما اجازه می‌دهد پارامتری را که نماینده شیء فراخواننده یک Member Function است، به‌صورت صریح در فهرست پارامترهای تابع تعریف کنیم.

برای درک بهتر موضوع، ابتدا باید به نحوه عملکرد Member Functionها در استانداردهای قبلی ++C توجه کنیم.

در حالت معمول، وقتی یک تابع عضو را روی یک شیء فراخوانی می‌کنیم، کامپایلر به‌صورت ضمنی شیء فراخواننده را به تابع منتقل می‌کند.

برای مثال:

```
#include <iostream>

class Widget {
public:
    void print() const {
        std::cout << "Hello from Widget\n";
    }
};

int main() {
    Widget widget;
    widget.print();
}
```

در این مثال، هنگام فراخوانی تابع `print`، شیء `widget` به‌صورت ضمنی در اختیار تابع قرار می‌گیرد.

در واقع، کامپایلر باید بداند تابع عضو روی کدام شیء فراخوانی شده است تا بتواند به اعضای همان شیء دسترسی پیدا کند.

برای دسترسی به این شیء در داخل Member Function، از کلمه کلیدی `this` استفاده می‌کنیم.

```
class Widget {
private:
    int value = 42;

public:
    void print() const {
        std::cout << this->value << '\n';
    }
};
```

در این حالت، `this` یک Pointer به شیء جاری است.

اما یک محدودیت در این طراحی وجود دارد: نوع شیء فراخواننده به شکل ضمنی مدیریت می‌شود و نمی‌توانیم آن را مانند سایر پارامترهای تابع مستقیماً در اختیار داشته باشیم.

قابلیت Explicit Object Parameter این محدودیت را برطرف می‌کند.

## **معرفی Explicit Object Parameter**

در استاندارد ++C23 می‌توانیم شیء فراخواننده را به‌عنوان اولین پارامتر تابع عضو تعریف کنیم.

برای این کار، از کلمه کلیدی `this` قبل از نوع پارامتر استفاده می‌کنیم.

```
class Widget {
public:
    void print(this Widget& self) {
        std::cout << "Hello from Widget\n";
    }
};
```

در این مثال:

- عبارت `this Widget&` مشخص می‌کند که اولین پارامتر تابع، نماینده شیء فراخواننده است.
- عبارت `self` نامی است که برای دسترسی به آن شیء انتخاب کرده‌ایم.
- برخلاف حالت معمول، شیء فراخواننده اکنون یک پارامتر نام‌گذاری‌شده و قابل استفاده در بدنه تابع است.

نکته مهم این است که با وجود صریح شدن پارامتر، نحوه فراخوانی تابع تغییری نمی‌کند.

```
int main() {
    Widget widget;

    widget.print();
}
```

همچنین می‌توانیم تابع را با Syntax معمول یک تابع عضو فراخوانی کنیم:

```
widget.print();
```

یا با استفاده از نام کلاس، شیء را به‌عنوان آرگومان اول ارسال کنیم:

```
Widget::print(widget);
```

هر دو روش معتبر هستند.

### **تفاوت با Member Function معمولی**

برای مقایسه بهتر، دو پیاده‌سازی زیر را در نظر بگیرید:

```
class Traditional {
public:
    void print() const {
        std::cout << "Traditional\n";
    }
};

class Explicit {
public:
    void print(this const Explicit& self) {
        std::cout << "Explicit\n";
    }
};
```

در کلاس اول، شیء فراخواننده به‌صورت ضمنی در اختیار تابع قرار می‌گیرد.

در کلاس دوم، شیء فراخواننده به‌صورت یک پارامتر صریح به نام `self` در اختیار تابع است.

هر دو تابع از نظر نحوه استفاده معمولی به شکل زیر فراخوانی می‌شوند:

```
Traditional traditional;
Explicit explicitObject;

traditional.print();
explicitObject.print();
```

این قابلیت صرفاً یک تغییر ظاهری در Syntax نیست؛ بلکه امکانات جدیدی را در اختیار ما قرار می‌دهد که در ادامه بررسی می‌کنیم.

## **مفهوم Deducing this**

اصطلاح Deducing `this` بیشتر به حالتی اشاره دارد که نوع پارامتر Explicit Object به کمک Template Argument Deduction توسط کامپایلر استنتاج می‌شود.

برای مثال:

```
class Widget {
public:
    template <typename Self>
    void print(this Self&& self) {
        std::cout << "Hello from Widget\n";
    }
};
```

در این مثال، نوع `Self` توسط کامپایلر استنتاج می‌شود.

نکته مهم این است که `Self` می‌تواند اطلاعات مربوط به موارد زیر را در خود داشته باشد:

- نوع واقعی شیء
- ویژگی `const`
- ویژگی `volatile`
- دسته‌بندی Value Category، یعنی Lvalue یا Rvalue بودن شیء

این موضوع یکی از مهم‌ترین مزایای Explicit Object Parameter است.

### **بررسی استنتاج نوع Self**

فرض کنید کلاس زیر را داریم:

```
class Widget {
public:
    template <typename Self>
    void inspect(this Self&& self) {
        // Inspect the object
    }
};
```

اکنون شیء را در حالت‌های مختلف به تابع ارسال می‌کنیم:

```
Widget widget;
const Widget constWidget;

widget.inspect();
constWidget.inspect();
std::move(widget).inspect();
```

نوع `Self` در هر حالت به شکل زیر است:

| عبارت فراخوانی                | نوع استنتاج‌شده Self | نوع نهایی self  |
| ----------------------------- | -------------------- | --------------- |
| `widget.inspect()`            | `Widget&`            | `Widget&`       |
| `constWidget.inspect()`       | `const Widget&`      | `const Widget&` |
| `std::move(widget).inspect()` | `Widget`             | `Widget&&`      |

دلیل این رفتار، ترکیب دو مفهوم Template Argument Deduction و Reference Collapsing است.

برای درک بهتر، باید بدانیم وقتی پارامتر تابع به شکل `Self&&` تعریف می‌شود، در صورتی که آرگومان ورودی یک Lvalue باشد، `Self` به شکل Reference استنتاج خواهد شد.

در نتیجه، Reference Collapsing اتفاق می‌افتد:

| Self             | Self&&           |
| ---------------- | ---------------- |
| `Widget&`        | `Widget&`        |
| `Widget&&`       | `Widget&&`       |
| `const Widget&`  | `const Widget&`  |
| `const Widget&&` | `const Widget&&` |

بنابراین، ترکیب `Self&&` باعث می‌شود تابع بتواند دسته‌بندی Value Category و Qualifierهای شیء فراخواننده را حفظ کند.

## **تفاوت Explicit Object Parameter با this معمولی**

در حالت سنتی، عبارت `this` یک Pointer به شیء جاری است.

اما در Explicit Object Parameter، متغیری مانند `self` یک پارامتر معمولی تابع است که می‌تواند Reference یا حتی یک Object از نوع کلاس باشد.

برای مثال:

```
class Widget {
public:
    void traditional() {
        this->doSomething();
    }

    void explicitObject(this Widget& self) {
        self.doSomething();
    }

private:
    void doSomething() {
        std::cout << "Working...\n";
    }
};
```

در تابع اول، از Pointer ضمنی `this` استفاده می‌کنیم.

در تابع دوم، از پارامتر `self` استفاده می‌کنیم.

یک تفاوت مهم دیگر نیز وجود دارد:

در داخل تابعی که Explicit Object Parameter دارد، نمی‌توان از `this` معمولی استفاده کرد.

برای مثال، کد زیر معتبر نیست:

```
class Widget {
public:
    void print(this Widget& self) {
        // Error: this is not available here
        std::cout << this->value;
    }

private:
    int value = 10;
};
```

باید به جای آن از پارامتر صریح استفاده کنیم:

```
class Widget {
public:
    void print(this Widget& self) {
        std::cout << self.value;
    }

private:
    int value = 10;
};
```

توجه کنید که Explicit Object Parameter همچنان یک Member Function است؛ بنابراین دسترسی آن به اعضای خصوصی کلاس مانند سایر Member Functionها برقرار است.

## **انواع Explicit Object Parameter**

یکی از ویژگی‌های مهم این قابلیت، امکان انتخاب نوع پارامتر صریح است.

این پارامتر الزاماً نباید Template باشد و می‌توانیم نوع آن را مستقیماً مشخص کنیم.

### **استفاده از Lvalue Reference**

```
class Widget {
public:
    void print(this Widget& self) {
        std::cout << self.value;
    }

private:
    int value = 42;
};
```

در این حالت، تابع فقط با اشیای غیر `const` که به‌صورت Lvalue هستند قابل استفاده است.

```
Widget widget;
widget.print();

const Widget constWidget;
// constWidget.print(); // Error

// Widget{}.print(); // Error
```

### **استفاده از Const Lvalue Reference**

```
class Widget {
public:
    void print(this const Widget& self) {
        std::cout << self.value;
    }

private:
    int value = 42;
};
```

این حالت به تابع اجازه می‌دهد با اشیای `const` و غیر `const` که Lvalue هستند کار کند.

```
Widget widget;
const Widget constWidget;

widget.print();
constWidget.print();
```

### **استفاده از Rvalue Reference**

```
class Widget {
public:
    void process(this Widget&& self) {
        std::cout << "Processing rvalue\n";
    }
};
```

در این حالت، تابع فقط می‌تواند روی Rvalueهای غیر `const` فراخوانی شود.

```
Widget widget;

// widget.process(); // Error

std::move(widget).process();
Widget{}.process();
```

### **استفاده از Pass by Value**

یکی از قابلیت‌های جالب Explicit Object Parameter این است که می‌توانیم خود شیء را به‌صورت Value دریافت کنیم.

```
class Widget {
public:
    void process(this Widget self) {
        std::cout << "Processing a copy\n";
    }
};
```

در این حالت، هنگام فراخوانی تابع، پارامتر `self` یک Object مستقل خواهد بود.

بنابراین، تغییرات اعمال‌شده روی `self` مستقیماً روی شیء اصلی تأثیری نخواهند داشت.

```
Widget widget;

widget.process();
```

البته باید توجه داشته باشیم که Pass by Value ممکن است هزینه Copy یا Move داشته باشد و در کلاس‌های بزرگ یا دارای منابع مدیریت‌شده، انتخاب مناسبی نباشد.

همچنین امکان استفاده از Move Semantics برای انتقال شیء به پارامتر وجود دارد.

## **حذف تکرار کد در Const و Non-Const Member Functionها**

یکی از کاربردهای مهم Explicit Object Parameter، جلوگیری از تکرار کد در توابعی است که تنها تفاوت آن‌ها در `const` بودن شیء فراخواننده است.

فرض کنید کلاسی داریم که یک تابع برای دسترسی به یکی از اعضای داخلی خود ارائه می‌دهد.

در روش سنتی ممکن است مجبور شویم دو Overload مشابه تعریف کنیم:

```
class Container {
private:
    std::vector<int> data;

public:
    int& at(std::size_t index) {
        return data.at(index);
    }

    const int& at(std::size_t index) const {
        return data.at(index);
    }
};
```

همان‌طور که مشاهده می‌کنید، بدنه هر دو تابع تقریباً یکسان است.

تنها تفاوت آن‌ها در `const` بودن تابع و نوع Reference بازگشتی است.

این نوع تکرار کد در کلاس‌های بزرگ‌تر می‌تواند مشکلات نگهداری و توسعه ایجاد کند.

با استفاده از Explicit Object Parameter می‌توانیم هر دو تابع را در یک تابع Template ادغام کنیم.

```
#include <iostream>
#include <vector>

class Container {
private:
    std::vector<int> data{10, 20, 30};

public:
    template <typename Self>
    decltype(auto) at(this Self&& self, std::size_t index) {
        return std::forward<Self>(self).data.at(index);
    }
};

int main() {
    Container container;

    container.at(0) = 100;

    const Container constContainer;

    std::cout << container.at(0) << '\n';
    std::cout << constContainer.at(0) << '\n';
}
```

در این مثال، تابع `at` می‌تواند هم برای شیء `const` و هم برای شیء غیر `const` استفاده شود.

نکته مهم در این پیاده‌سازی، استفاده از دو قابلیت است:

- `decltype(auto)` برای استنتاج دقیق نوع بازگشتی
- `std::forward<Self>` برای حفظ Value Category شیء فراخواننده

### **چرا از decltype(auto) استفاده می‌کنیم؟**

فرض کنید تابع ما به شکل زیر تعریف شده باشد:

```
template <typename Self>
auto at(this Self&& self, std::size_t index) {
    return self.data.at(index);
}
```

در این حالت، استفاده از `auto` باعث می‌شود نوع بازگشتی به‌صورت Value استنتاج شود و Reference بودن مقدار بازگشتی حفظ نشود.

اما با استفاده از `decltype(auto)`، نوع بازگشتی دقیقاً مطابق قواعد `decltype` استنتاج می‌شود.

بنابراین:

- برای شیء غیر `const`، نوع بازگشتی `int&` خواهد بود.
- برای شیء `const`، نوع بازگشتی `const int&` خواهد بود.

این تفاوت برای توابعی که نقش Getter یا دسترسی‌دهنده به اعضای داخلی کلاس را دارند بسیار مهم است.

### **چرا از std::forward استفاده می‌کنیم؟**

در این مثال، پارامتر `self` یک Named Variable است.

حتی اگر نوع آن `Widget&&` باشد، خود عبارت `self` در بدنه تابع یک Lvalue محسوب می‌شود.

بنابراین، اگر بخواهیم Value Category اولیه شیء را حفظ کنیم، باید از `std::forward<Self>` استفاده کنیم.

در این مثال، استفاده از `std::forward` به ما اجازه می‌دهد شیء را با همان دسته‌بندی اولیه در Expressionهای بعدی به کار ببریم.

البته برای دسترسی ساده به اعضای داده، همیشه نیازی به Forwarding نیست؛ این کار زمانی اهمیت پیدا می‌کند که بخواهیم رفتار Value Category را در فراخوانی‌های بعدی حفظ کنیم.

## **جایگزینی Ref-Qualified Overloadها**

در استانداردهای قبلی، برای کنترل نحوه فراخوانی Member Function روی Lvalue و Rvalue می‌توانستیم از Ref Qualifier استفاده کنیم.

برای مثال:

```
class Widget {
public:
    void process() & {
        std::cout << "Lvalue\n";
    }

    void process() && {
        std::cout << "Rvalue\n";
    }
};
```

در این پیاده‌سازی، تابع اول فقط روی Lvalue و تابع دوم فقط روی Rvalue قابل فراخوانی است.

با Explicit Object Parameter می‌توانیم چنین رفتاری را با استفاده از Template پیاده‌سازی کنیم.

```
#include <iostream>
#include <type_traits>

class Widget {
public:
    template <typename Self>
    void process(this Self&& self) {
        if constexpr (std::is_lvalue_reference_v<Self>) {
            std::cout << "Lvalue\n";
        }
        else {
            std::cout << "Rvalue\n";
        }
    }
};

int main() {
    Widget widget;

    widget.process();
    std::move(widget).process();
}
```

در این مثال:

- اگر شیء فراخواننده Lvalue باشد، `Self` یک Reference از نوع Lvalue خواهد بود.
- اگر شیء فراخواننده Rvalue باشد، `Self` یک نوع غیر Reference خواهد بود.

بنابراین می‌توانیم با استفاده از `if constexpr` رفتار متفاوتی برای هر حالت پیاده‌سازی کنیم.

نکته مهم این است که Explicit Object Parameter جایگزین کامل تمام قابلیت‌های Ref Qualifier نیست؛ بلکه روش دیگری برای کنترل رفتار تابع بر اساس نوع و Value Category شیء فراخواننده در اختیار ما قرار می‌دهد.

## **کاربرد مهم در CRTP**

یکی از کاربردهای جالب Explicit Object Parameter، ساده‌سازی الگوی طراحی CRTP است.

الگوی CRTP یا Curiously Recurring Template Pattern یکی از تکنیک‌های شناخته‌شده در ++C است که در آن یک کلاس مشتق‌شده، خودش را به‌عنوان پارامتر Template به کلاس پایه ارسال می‌کند.

برای مثال:

```
#include <iostream>

template <typename Derived>
class Base {
public:
    void interface() {
        static_cast<Derived&>(*this).implementation();
    }
};

class Widget : public Base<Widget> {
public:
    void implementation() {
        std::cout << "Widget implementation\n";
    }
};

int main() {
    Widget widget;

    widget.interface();
}
```

در این روش، کلاس پایه برای دسترسی به قابلیت‌های کلاس مشتق‌شده از `static_cast` استفاده می‌کند.

این الگو کاربردهای زیادی دارد، اما یک محدودیت مهم آن این است که کلاس پایه باید Template باشد و نوع کلاس مشتق‌شده را دریافت کند.

Explicit Object Parameter می‌تواند بسیاری از این سناریوها را ساده‌تر کند.

### **پیاده‌سازی بدون CRTP**

```
#include <iostream>

class Base {
public:
    template <typename Self>
    void interface(this Self& self) {
        self.implementation();
    }
};

class Widget : public Base {
public:
    void implementation() {
        std::cout << "Widget implementation\n";
    }
};

class Button : public Base {
public:
    void implementation() {
        std::cout << "Button implementation\n";
    }
};

int main() {
    Widget widget;
    Button button;

    widget.interface();
    button.interface();
}
```

در این مثال، کلاس `Base` دیگر نیازی به Template بودن ندارد.

نوع واقعی شیء فراخواننده به‌صورت خودکار در پارامتر `Self` استنتاج می‌شود.

برای مثال، هنگام فراخوانی تابع روی شیء `Widget`، نوع `Self` برابر `Widget&` خواهد بود.

هنگام فراخوانی روی شیء `Button` نیز نوع `Self` برابر `Button&` است.

در نتیجه، کلاس پایه می‌تواند بدون اطلاع قبلی از نوع کلاس مشتق‌شده، به اعضای آن دسترسی داشته باشد.

### **مزایای این روش**

- حذف نیاز به Template بودن کلاس پایه
- کاهش پیچیدگی ساختار CRTP
- کاهش وابستگی کلاس پایه به کلاس مشتق‌شده
- امکان استفاده مجدد از یک کلاس پایه برای انواع مختلف
- حفظ امکان استفاده از Static Polymorphism

### **محدودیت مهم**

باید توجه داشته باشیم که Explicit Object Parameter به‌تنهایی جایگزین Virtual Functionها و Runtime Polymorphism نیست.

در این روش، فراخوانی تابع بر اساس نوعی که در زمان کامپایل استنتاج شده است انجام می‌شود.

همچنین در مثال بالا، نوع مشتق‌شده باید تابع `implementation` را در دسترس کلاس پایه قرار دهد. اگر این تابع در دسترس نباشد، هنگام Instantiate شدن تابع Template با خطای کامپایل مواجه خواهیم شد.

برای کنترل این موضوع می‌توان از Concepts استفاده کرد.

```
#include <concepts>
#include <iostream>

template <typename T>
concept HasImplementation = requires(T& object) {
    object.implementation();
};

class Base {
public:
    template <typename Self>
        requires HasImplementation<Self>
    void interface(this Self& self) {
        self.implementation();
    }
};

class Widget : public Base {
public:
    void implementation() {
        std::cout << "Widget implementation\n";
    }
};
```

در این مثال، تابع `interface` تنها زمانی قابل استفاده است که نوع استنتاج‌شده، شرط `HasImplementation` را برآورده کند.

## **کاربرد در Recursive Lambda**

یکی از قابلیت‌های بسیار جذاب Explicit Object Parameter، امکان نوشتن Recursive Lambda بدون نیاز به `std::function` است.

در استانداردهای قبلی، Lambda به‌صورت مستقیم نمی‌توانست خودش را با استفاده از نام متغیری که به آن اختصاص داده شده است فراخوانی کند.

برای مثال:

```
auto factorial = [](int n) {
    // How can this lambda call itself?
};
```

در زمان تعریف Lambda، متغیر `factorial` هنوز در محدوده قابل دسترسی بدنه Lambda قرار ندارد.

برای حل این مشکل، روش‌های مختلفی وجود داشت.

یکی از روش‌های متداول استفاده از `std::function` بود.

```
#include <functional>
#include <iostream>

int main() {
    std::function<int(int)> factorial;

    factorial = [&factorial](int n) -> int {
        if (n <= 1) {
            return 1;
        }

        return n * factorial(n - 1);
    };

    std::cout << factorial(5) << '\n';
}
```

این روش کار می‌کند، اما ممکن است هزینه‌های اضافی مربوط به Type Erasure و Indirect Call را به همراه داشته باشد.

همچنین در این روش، Lambda به متغیری که آن را نگهداری می‌کند وابسته است.

با Explicit Object Parameter می‌توانیم این مشکل را به شکل ساده‌تری حل کنیم.

### **پیاده‌سازی Recursive Lambda با Explicit Object Parameter**

```
#include <iostream>

int main() {
    auto factorial = [](this auto&& self, int n) -> int {
        if (n <= 1) {
            return 1;
        }

        return n * self(n - 1);
    };

    std::cout << factorial(5) << '\n';
}
```

خروجی

```
120
```

در این مثال، عبارت `this auto&& self` باعث می‌شود شیء Lambda به‌عنوان پارامتر صریح در اختیار بدنه Lambda قرار بگیرد.

نکته جالب این است که `self` در واقع همان شیء Closure مربوط به Lambda است.

بنابراین، وقتی می‌نویسیم:

```
self(n - 1)
```

در واقع همان Lambda را مجدداً فراخوانی می‌کنیم.

توجه کنید که نیازی نیست خود Lambda را به‌عنوان آرگومان به خودش ارسال کنیم.

فراخوانی بیرونی همچنان به شکل کاملاً معمولی انجام می‌شود:

```
factorial(5);
```

### **پیاده‌سازی Fibonacci با Recursive Lambda**

```
#include <iostream>

int main() {
    auto fibonacci = [](this auto&& self, int n) -> int {
        if (n <= 1) {
            return n;
        }

        return self(n - 1) + self(n - 2);
    };

    for (int i = 0; i < 10; ++i) {
        std::cout << fibonacci(i) << ' ';
    }
}
```

خروجی

```
0 1 1 2 3 5 8 13 21 34
```

این پیاده‌سازی از نظر الگوریتمی همچنان دارای پیچیدگی زمانی نمایی است و Explicit Object Parameter به‌تنهایی باعث بهبود پیچیدگی الگوریتم نمی‌شود.

مزیت اصلی آن، حذف نیاز به `std::function` و ساده‌تر شدن ساختار Recursive Lambda است.

### **مقایسه با روش ارسال Lambda به خودش**

در استانداردهای قبلی می‌توانستیم با استفاده از Generic Lambda نیز Recursion ایجاد کنیم.

```
#include <iostream>

int main() {
    auto factorial = [](auto&& self, int n) -> int {
        if (n <= 1) {
            return 1;
        }

        return n * self(self, n - 1);
    };

    std::cout << factorial(factorial, 5) << '\n';
}
```

این روش به‌درستی کار می‌کند، اما یک مشکل در نحوه فراخوانی دارد.

باید خود Lambda را به‌عنوان آرگومان اول به خودش ارسال کنیم:

```
factorial(factorial, 5);
```

با استفاده از Explicit Object Parameter، این نیاز حذف می‌شود:

```
auto factorial = [](this auto&& self, int n) -> int {
    return n <= 1 ? 1 : n * self(n - 1);
};
```

در نتیجه، Syntax فراخوانی طبیعی‌تر و ساده‌تر خواهد بود.

## **کاربرد در Operator Overloading**

Explicit Object Parameter می‌تواند در تعریف Operatorها نیز کاربرد داشته باشد.

یکی از سناریوهای مفید، پیاده‌سازی Operatorهایی است که باید با توجه به نوع و ویژگی‌های شیء فراخواننده رفتار متفاوتی داشته باشند.

برای مثال، فرض کنید می‌خواهیم یک کلاس داشته باشیم که Operator مربوط به Subscript را به شکلی پیاده‌سازی کند که هم روی اشیای `const` و هم غیر `const` کار کند.

```
#include <iostream>
#include <vector>

class Container {
private:
    std::vector<int> data{10, 20, 30};

public:
    template <typename Self>
    decltype(auto) operator[](this Self&& self, std::size_t index) {
        return std::forward<Self>(self).data[index];
    }
};

int main() {
    Container container;

    container[0] = 100;

    const Container constContainer;

    std::cout << container[0] << '\n';
    std::cout << constContainer[0] << '\n';
}
```

در این مثال، یک پیاده‌سازی واحد برای دسترسی به اعضای داخلی کلاس داریم.

نوع بازگشتی تابع نیز با توجه به `const` بودن شیء فراخواننده تعیین می‌شود.

البته برای استفاده از این روش باید به جزئیات Operator مورد نظر و قواعد Overload Resolution توجه داشته باشیم.

## **کاربرد در مقایسه اشیاء**

یکی دیگر از کاربردهای Explicit Object Parameter، پیاده‌سازی عملیات مقایسه با در نظر گرفتن نوع شیء فراخواننده است.

برای مثال:

```
#include <iostream>
#include <type_traits>

class Value {
private:
    int value;

public:
    explicit Value(int v) : value(v) {}

    template <typename Self>
    bool isPositive(this Self&& self) {
        return self.value > 0;
    }
};

int main() {
    Value value(10);

    std::cout << std::boolalpha;
    std::cout << value.isPositive() << '\n';
}
```

در این مثال، تابع `isPositive` می‌تواند با توجه به نوع شیء فراخواننده، رفتارهای متفاوتی داشته باشد.

البته در چنین مثال ساده‌ای نیازی به Template نیست و می‌توان تابع را به شکل معمولی نیز تعریف کرد.

مزیت این قابلیت زمانی مشخص می‌شود که بخواهیم عملیات مقایسه یا پردازش مشترکی را برای چندین نوع مشتق‌شده پیاده‌سازی کنیم.

## **استفاده از Concepts برای محدود کردن Self**

از آنجا که Explicit Object Parameter می‌تواند یک Template Parameter باشد، امکان استفاده از Concepts برای محدود کردن نوع شیء فراخواننده وجود دارد.

برای مثال، فرض کنید می‌خواهیم تابعی داشته باشیم که تنها برای کلاس‌هایی قابل استفاده باشد که عضو مشخصی به نام `value` دارند.

```
#include <concepts>
#include <iostream>

template <typename T>
concept HasValue = requires(T& object) {
    object.value;
};

class Widget {
public:
    int value = 42;

    template <typename Self>
        requires HasValue<Self>
    void print(this Self&& self) {
        std::cout << self.value << '\n';
    }
};

int main() {
    Widget widget;

    widget.print();
}
```

در این مثال، Concept مربوط به `HasValue` مشخص می‌کند که نوع استنتاج‌شده باید عضو `value` داشته باشد.

این قابلیت در طراحی کتابخانه‌های Generic و پیاده‌سازی Interfaceهای مبتنی بر Compile-Time Polymorphism بسیار مفید است.

## **استفاده در کلاس‌های مشتق‌شده**

یکی از ویژگی‌های مهم Explicit Object Parameter این است که نوع استنتاج‌شده لزوماً برابر با نوع کلاسی نیست که تابع در آن تعریف شده است.

در واقع، اگر تابع در کلاس پایه تعریف شده باشد و روی یک شیء از کلاس مشتق‌شده فراخوانی شود، کامپایلر می‌تواند نوع کلاس مشتق‌شده را استنتاج کند.

```
#include <iostream>
#include <type_traits>

class Base {
public:
    template <typename Self>
    void print(this Self&& self) {
        if constexpr (std::is_same_v<
                          std::remove_cvref_t<Self>,
                          Base>) {
            std::cout << "Base\n";
        }
        else {
            std::cout << "Derived\n";
        }
    }
};

class Derived : public Base {
};

int main() {
    Base base;
    Derived derived;

    base.print();
    derived.print();
}
```

خروجی

```
Base
Derived
```

در این مثال، تابع `print` تنها یک بار در کلاس `Base` تعریف شده است.

اما وقتی آن را روی شیء `Derived` فراخوانی می‌کنیم، نوع `Self` به‌صورت `Derived&` استنتاج می‌شود.

این ویژگی یکی از دلایل مهم استفاده از Explicit Object Parameter در طراحی‌های مبتنی بر Generic Programming است.

البته این رفتار به معنای آن نیست که هر نوع وراثتی بدون محدودیت قابل استفاده خواهد بود. قواعد معمول دسترسی، ابهام در Base Classها و Overload Resolution همچنان برقرار هستند.

## **تفاوت با Virtual Function**

یکی از نکات مهم در استفاده از Explicit Object Parameter این است که Member Function دارای Explicit Object Parameter نمی‌تواند Virtual باشد.

برای مثال، کد زیر معتبر نیست:

```
class Base {
public:
    virtual void print(this Base& self);
};
```

بنابراین، اگر به Runtime Polymorphism نیاز داشته باشیم، همچنان باید از Virtual Functionهای معمولی استفاده کنیم.

برای مثال:

```
#include <iostream>

class Base {
public:
    virtual void print() const {
        std::cout << "Base\n";
    }

    virtual ~Base() = default;
};

class Derived : public Base {
public:
    void print() const override {
        std::cout << "Derived\n";
    }
};
```

در این مثال، انتخاب تابع مناسب بر اساس نوع واقعی شیء در زمان اجرا انجام می‌شود.

اما Explicit Object Parameter برای سناریوهایی طراحی شده است که می‌خواهیم اطلاعات شیء فراخواننده را در زمان کامپایل در اختیار داشته باشیم.

بنابراین، این دو قابلیت اهداف متفاوتی دارند و نباید آن‌ها را جایگزین یکدیگر در نظر بگیریم.

## **تفاوت با Static Member Function**

ممکن است در نگاه اول تصور کنیم Explicit Object Parameter همان Static Member Function است؛ زیرا در هر دو حالت می‌توانیم شیء را به شکل یک پارامتر دریافت کنیم.

اما این دو قابلیت از نظر زبان ++C تفاوت مهمی دارند.

یک Static Member Function به‌صورت مستقیم به شیء فراخواننده وابسته نیست.

در مقابل، تابع دارای Explicit Object Parameter همچنان یک Member Function است.

برای مثال:

```
class Widget {
public:
    static void staticFunction(Widget& object) {
        // Static member function
    }

    void explicitFunction(this Widget& self) {
        // Explicit object member function
    }
};
```

در تابع اول، شیء صرفاً یک پارامتر معمولی است.

در تابع دوم، پارامتر `self` نقش Object Parameter را دارد و کامپایلر آن را به شیء فراخواننده متصل می‌کند.

به همین دلیل، تابع دوم را می‌توان به شکل معمول Member Function فراخوانی کرد:

```
Widget widget;

widget.explicitFunction();
```

اما تابع Static باید به شکل زیر فراخوانی شود:

```
Widget::staticFunction(widget);
```

## **تفاوت در Function Pointer**

یکی از تفاوت‌های مهم Explicit Object Member Function با Member Function معمولی، نوع Pointer حاصل از گرفتن آدرس تابع است.

در حالت معمول، آدرس یک Member Function از نوع Pointer to Member Function خواهد بود.

برای مثال:

```
class Widget {
public:
    void traditional() {
    }

    void explicitFunction(this Widget& self) {
    }
};

int main() {
    auto traditionalPointer = &Widget::traditional;
    auto explicitPointer = &Widget::explicitFunction;
}
```

نوع این دو Pointer یکسان نیست.

برای تابع معمولی، نوع Pointer از جنس Pointer to Member Function است.

اما برای تابع دارای Explicit Object Parameter، نوع Pointer یک Function Pointer معمولی است که پارامتر اول آن نماینده شیء خواهد بود.

به همین دلیل، نحوه فراخوانی آن‌ها نیز متفاوت است.

```
#include <iostream>

class Widget {
public:
    void traditional() {
        std::cout << "Traditional\n";
    }

    void explicitFunction(this Widget& self) {
        std::cout << "Explicit\n";
    }
};

int main() {
    Widget widget;

    auto traditionalPointer = &Widget::traditional;
    auto explicitPointer = &Widget::explicitFunction;

    (widget.*traditionalPointer)();

    explicitPointer(widget);
}
```

در مثال بالا، برای تابع معمولی از عملگر `.*` استفاده می‌کنیم.

اما برای Explicit Object Member Function، می‌توانیم Pointer را مانند یک Function Pointer معمولی فراخوانی کنیم.

این تفاوت در طراحی Callbackها، Generic Code و کتابخانه‌هایی که با Function Pointer کار می‌کنند اهمیت دارد.

## **استفاده در Lambda با Capture**

Explicit Object Parameter در Lambdaهایی که Capture دارند نیز قابل استفاده است.

برای مثال:

```
#include <iostream>

int main() {
    int value = 10;

    auto lambda = [value](this auto&& self) {
        std::cout << value << '\n';
    };

    lambda();
}
```

در این مثال، Lambda همچنان می‌تواند متغیرهای مورد نیاز خود را Capture کند.

پارامتر `self` نیز به شیء Closure مربوط به Lambda اشاره دارد.

این موضوع به ما اجازه می‌دهد در Lambdaهای پیچیده‌تر، علاوه بر دسترسی به متغیرهای Capture شده، خود Closure را نیز در اختیار داشته باشیم.

### **پیاده‌سازی Recursive Lambda با Capture**

```
#include <iostream>

int main() {
    int multiplier = 3;

    auto calculate = [multiplier](this auto&& self, int n) -> int {
        if (n <= 0) {
            return 0;
        }

        return multiplier + self(n - 1);
    };

    std::cout << calculate(4) << '\n';
}
```

خروجی

```
12
```

در این مثال، Lambda هم از متغیر `multiplier` استفاده می‌کند و هم به کمک Explicit Object Parameter خودش را به‌صورت بازگشتی فراخوانی می‌کند.

## **نکات مهم در طراحی و استفاده**

با وجود مزایای متعدد، Explicit Object Parameter قابلیتی نیست که لازم باشد در تمام Member Functionها از آن استفاده کنیم.

استفاده از آن باید بر اساس نیاز واقعی طراحی انجام شود.

### **محدودیت در Static و Virtual**

یک Member Function دارای Explicit Object Parameter نمی‌تواند `static` یا `virtual` باشد.

این دو ویژگی با ماهیت Explicit Object Member Function سازگار نیستند.

### **عدم امکان استفاده از CV و Ref Qualifier در Declarator**

در Member Functionهای معمولی می‌توانیم از Qualifierهایی مانند `const`، `volatile`، `&` و `&&` استفاده کنیم.

اما در Member Functionهایی که Explicit Object Parameter دارند، این Qualifierها در انتهای Declarator مجاز نیستند.

برای مثال:

```
class Widget {
public:
    void valid(this const Widget& self);

    // Invalid declarations:
    // void invalid(this Widget& self) const;
    // void invalid2(this Widget& self) &;
};
```

در این روش باید Qualifierهای مورد نیاز را در نوع خود پارامتر مشخص کنیم.

### **محل قرارگیری پارامتر**

Explicit Object Parameter باید اولین پارامتر تابع باشد.

برای مثال:

```
class Widget {
public:
    void valid(this Widget& self, int value);

    // Invalid:
    // void invalid(int value, this Widget& self);
};
```

### **عدم امکان استفاده در Constructor و Destructor**

این قابلیت برای Constructorها و Destructorها قابل استفاده نیست.

برای مثال:

```
class Widget {
public:
    Widget() = default;
    ~Widget() = default;
};
```

Constructor و Destructor همچنان باید با Syntax معمول خود تعریف شوند.

### **عدم امکان استفاده در Non-Member Function**

Explicit Object Parameter مختص Member Functionها و Lambdaها است.

بنابراین نمی‌توان آن را در یک تابع آزاد معمولی استفاده کرد.

```
class Widget {
};

// Invalid:
// void print(this Widget& self);
```

### **عدم امکان استفاده از Parameter Pack برای خود Object Parameter**

پارامتر صریح شیء نمی‌تواند Function Parameter Pack باشد.

بنابراین نمی‌توانیم خود Object Parameter را به شکل یک Pack از پارامترها تعریف کنیم.

### **اهمیت Forwarding صحیح**

یکی از اشتباهات رایج در استفاده از این قابلیت، فراموش کردن رفتار Lvalue بودن Named Variableها است.

برای مثال:

```
template <typename Self>
void process(this Self&& self) {
    anotherFunction(self);
}
```

در این مثال، عبارت `self` یک Lvalue است؛ حتی اگر نوع آن `Widget&&` باشد.

اگر بخواهیم Value Category اولیه شیء را حفظ کنیم، باید بنویسیم:

```
template <typename Self>
void process(this Self&& self) {
    anotherFunction(std::forward<Self>(self));
}
```

البته Forwarding بی‌دلیل نیز می‌تواند باعث انتقال ناخواسته منابع شود.

بنابراین باید با توجه به هدف تابع تصمیم بگیریم که آیا به Forwarding نیاز داریم یا خیر.

### **توجه به تغییرات نوع Self در وراثت**

در صورتی که یک Member Function دارای Explicit Object Parameter در کلاس پایه تعریف شده باشد، نوع `Self` می‌تواند نوع کلاس مشتق‌شده باشد.

این قابلیت بسیار مفید است، اما ممکن است در طراحی‌های پیچیده باعث شود تابع Template برای انواع مختلفی Instantiate شود.

بنابراین باید در طراحی APIهای عمومی به تعداد Instantiationها و پیچیدگی کامپایل توجه داشته باشیم.

## **مقایسه روش سنتی با Explicit Object Parameter**

در جدول زیر مهم‌ترین تفاوت‌های این دو روش را مشاهده می‌کنید.

| ویژگی                            | Member Function سنتی                 | Explicit Object Parameter    |
| -------------------------------- | ------------------------------------ | ---------------------------- |
| دریافت شیء فراخواننده            | ضمنی                                 | صریح                         |
| نام‌گذاری شیء فراخواننده         | استفاده از `this`                    | استفاده از پارامتر دلخواه    |
| دسترسی به شیء                    | از طریق Pointer                      | از طریق پارامتر              |
| استنتاج نوع مشتق‌شده             | به‌صورت مستقیم در پارامتر وجود ندارد | امکان‌پذیر است               |
| استفاده از Template برای نوع شیء | محدودتر                              | بسیار ساده‌تر                |
| کنترل Lvalue و Rvalue            | با Ref Qualifier                     | با نوع پارامتر               |
| Recursive Lambda                 | نیازمند روش‌های جایگزین              | پشتیبانی مستقیم              |
| Virtual بودن                     | امکان‌پذیر                           | غیرمجاز                      |
| Static بودن                      | امکان‌پذیر                           | غیرمجاز                      |
| حذف تکرار Overloadها             | معمولاً نیازمند چند تابع             | امکان استفاده از یک Template |

## **بررسی تفاوت با std::forward_like**

در استاندارد ++C23 قابلیت دیگری به نام `std::forward_like` نیز معرفی شده است که ارتباط مفهومی نزدیکی با Explicit Object Parameter دارد.

این تابع در Header مربوط به `<utility>` قرار دارد و برای Forward کردن یک شیء با استفاده از CV و Reference Qualifierهای نوع دیگری استفاده می‌شود.

برای مثال:

```
#include <iostream>
#include <utility>

class Widget {
private:
    int value = 42;

public:
    template <typename Self>
    decltype(auto) getValue(this Self&& self) {
        return std::forward_like<Self>(self.value);
    }
};
```

در این مثال، `std::forward_like` تلاش می‌کند Qualifierهای نوع `Self` را روی عضو `value` اعمال کند.

این موضوع در طراحی Wrapperها و کلاس‌هایی که می‌خواهند رفتار Value Category شیء خود را به اعضای داخلی منتقل کنند بسیار کاربردی است.

تفاوت مهم این دو قابلیت:

- Explicit Object Parameter به ما اجازه می‌دهد نوع و Value Category شیء فراخواننده را دریافت کنیم.
- `std::forward_like` به ما اجازه می‌دهد Qualifierهای یک نوع را روی شیء دیگری اعمال کنیم.

این دو قابلیت می‌توانند در کنار یکدیگر برای طراحی APIهای Generic بسیار مفید باشند.

## **پشتیبانی کامپایلرها و تشخیص قابلیت**

Explicit Object Parameter یک قابلیت زبانی است که در استاندارد ++C23 معرفی شده است.

این قابلیت بخشی از Standard Library نیست.

بنابراین برای استفاده از آن، علاوه بر فعال کردن استاندارد ++C23، باید از کامپایلری استفاده کنیم که این ویژگی را پیاده‌سازی کرده باشد.

برای بررسی پشتیبانی کامپایلر می‌توان از Feature-Test Macro زیر استفاده کرد:

```
#if defined(__cpp_explicit_this_parameter)
    #if __cpp_explicit_this_parameter >= 202110L
        // Explicit object parameters are supported.
    #endif
#endif
```

مقدار استاندارد این Macro برابر `202110L` است.

البته صرف وجود Macro تضمین نمی‌کند که تمام قابلیت‌های مرتبط در تمام نسخه‌های کامپایلر بدون محدودیت پیاده‌سازی شده باشند.

برای اطمینان از سازگاری پروژه، باید مستندات نسخه کامپایلر مورد استفاده را نیز بررسی کنیم.

## **چه زمانی از Explicit Object Parameter استفاده کنیم؟**

این قابلیت در برخی سناریوها ارزش بسیار زیادی دارد.

**موارد مناسب برای استفاده:**

- زمانی که می‌خواهیم چند Overload مشابه مربوط به `const` و Non-Const را ادغام کنیم.
- زمانی که لازم است نوع دقیق کلاس مشتق‌شده را در کلاس پایه دریافت کنیم.
- زمانی که می‌خواهیم CRTP را در برخی طراحی‌ها ساده‌تر کنیم.
- زمانی که به Recursive Lambda بدون `std::function` نیاز داریم.
- زمانی که می‌خواهیم رفتار تابع را بر اساس Lvalue یا Rvalue بودن شیء کنترل کنیم.
- زمانی که در حال طراحی Generic Library هستیم و به اطلاعات دقیق شیء فراخواننده نیاز داریم.
- زمانی که می‌خواهیم نوع بازگشتی یک تابع را بر اساس CV و Reference Qualifierهای شیء تعیین کنیم.

**مواردی که بهتر است از آن استفاده نکنیم:**

- زمانی که یک Member Function معمولی بدون نیاز به اطلاعات اضافی شیء فراخواننده کافی است.
- زمانی که استفاده از Template باعث افزایش غیرضروری پیچیدگی کد می‌شود.
- زمانی که به Virtual Function و Runtime Polymorphism نیاز داریم.
- زمانی که یک تابع ساده با `const` یا Ref Qualifier معمولی خواناتر و قابل نگهداری‌تر است.
- زمانی که Pass by Value یا Forwarding می‌تواند هزینه‌های غیرضروری ایجاد کند.

## **جمع‌بندی**

قابلیت Explicit Object Parameter یکی از امکانات مهم استاندارد ++C23 است که نحوه کار با شیء فراخواننده در Member Functionها را انعطاف‌پذیرتر می‌کند.

در روش سنتی، شیء فراخواننده به‌صورت ضمنی در اختیار Member Function قرار می‌گرفت و از طریق Pointer مربوط به `this` به آن دسترسی داشتیم.

اما در روش جدید، می‌توانیم این شیء را به‌صورت یک پارامتر صریح دریافت کنیم و حتی نوع آن را با استفاده از Template Argument Deduction استنتاج کنیم.

مهم‌ترین مزایای این قابلیت عبارت‌اند از:

- کاهش تکرار کد در Overloadهای مشابه
- کنترل بهتر CV و Reference Qualifierهای شیء فراخواننده
- ساده‌سازی برخی پیاده‌سازی‌های CRTP
- امکان پیاده‌سازی Recursive Lambda بدون `std::function`
- دسترسی به نوع واقعی شیء مشتق‌شده در زمان کامپایل
- انعطاف بیشتر در طراحی Generic APIها

با این حال، نباید فراموش کنیم که Explicit Object Parameter جایگزین تمام Member Functionهای سنتی نیست.

در بسیاری از موارد، روش سنتی همچنان ساده‌تر و خواناتر است.

بهترین رویکرد این است که از این قابلیت زمانی استفاده کنیم که واقعاً به کنترل صریح نوع و ویژگی‌های شیء فراخواننده نیاز داریم.

## **منابع و مطالعه بیشتر**

- [P0847R7 – Deducing this](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2021/p0847r7.html?utm_source=chatgpt.com) — پیشنهاد اصلی استانداردسازی این قابلیت.
- [C++23's Deducing this – Microsoft C++ Team Blog](https://devblogs.microsoft.com/cppblog/cpp23-deducing-this/?utm_source=chatgpt.com) — بررسی کاربردها و مثال‌های عملی.
- [cppreference – Function declaration](https://en.cppreference.com/w/cpp/language/function?utm_source=chatgpt.com) — جزئیات قواعد زبانی Explicit Object Parameter.
- [cppreference – Non-static member functions](https://en.cppreference.com/w/cpp/language/member_functions?utm_source=chatgpt.com) — بررسی رفتار Member Functionها و تفاوت Pointerها.
- [cppreference – Lambda expressions](https://en.cppreference.com/w/cpp/language/lambda?utm_source=chatgpt.com) — جزئیات استفاده از Explicit Object Parameter در Lambda.

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>