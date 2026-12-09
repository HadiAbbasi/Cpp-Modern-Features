<div align="center">

[🇺🇸 English](../../en/cpp23/std_move_only_function.md) | [🇮🇷 فارسی](./std_move_only_function.md)

</div>

---

# **آشنایی با std::move_only_function در ++C23**

## **مقدمه**

یکی از قابلیت‌های مهم کتابخانه استاندارد ++C، امکان نگهداری و فراخوانی اشیای Callable از طریق یک Interface مشترک است. برای مثال، کلاس `std::function` که از ++C11 معرفی شده است، به ما اجازه می‌دهد انواع مختلفی از Callableها مانند Function Pointer، Lambda Expression و Function Object را در یک متغیر با Type مشخص نگهداری کنیم.

اما `std::function` یک محدودیت مهم دارد: **Callableای که درون آن ذخیره می‌شود باید قابلیت Copy شدن داشته باشد.**

این محدودیت در بسیاری از سناریوهای مدرن ++C مشکل‌ساز می‌شود؛ به‌خصوص زمانی که Lambda یا Function Object ما مالک منابعی باشد که قابلیت Copy ندارند.

برای مثال، فرض کنید یک Lambda از طریق Move Capture مالک یک `std::unique_ptr` شده است:

```
#include <functional>
#include <memory>

int main() {
    auto task = [ptr = std::make_unique<int>(42)]() {
        return *ptr;
    };

    // Error: The lambda is not copy-constructible.
    // std::function<int()> function = std::move(task);
}
```

در این مثال، Lambda به دلیل داشتن یک `std::unique_ptr`، قابلیت Copy شدن ندارد. بنابراین نمی‌توان آن را درون `std::function` ذخیره کرد.

برای حل این مشکل، از ++C23 کلاس `std::move_only_function` به کتابخانه استاندارد اضافه شد.

این کلاس یک Type-Erased Callable Wrapper است که برخلاف `std::function`، برای نگهداری Callableها نیازی به Copy-Constructible بودن آن‌ها ندارد.

به عبارت ساده‌تر، این کلاس به ما اجازه می‌دهد Callableهایی را نگهداری کنیم که فقط قابلیت Move شدن دارند.

```
#include <functional>
#include <memory>
#include <iostream>

int main() {
    auto task = [ptr = std::make_unique<int>(42)]() {
        return *ptr;
    };

    std::move_only_function<int()> function = std::move(task);

    std::cout << function() << '\n';
}
```

**خروجی:**

```
42
```

در این مثال، Lambda بدون نیاز به Copy شدن درون `std::move_only_function` ذخیره شده است.

این قابلیت به‌خصوص در طراحی Task Systemها، Callbackها، Event Systemها، Asynchronous Programming و سیستم‌هایی که از Ownership استفاده می‌کنند بسیار کاربردی است.

## **مفهوم Type Erasure در std::move_only_function**

برای درک بهتر این کلاس، ابتدا باید با مفهوم Type Erasure آشنا باشیم.

فرض کنید چندین Callable متفاوت داریم:

```
auto first = []() {
    return 10;
};

auto second = [](int value) {
    return value * 2;
};

struct Calculator {
    int operator()() const {
        return 100;
    }
};
```

هرکدام از این Callableها Type متفاوتی دارند.

حتی دو Lambda که دقیقاً یکسان نوشته شده باشند، Type یکسانی ندارند؛ زیرا هر Lambda یک Closure Type اختصاصی دارد.

در شرایط عادی، اگر بخواهیم این Callableها را در یک متغیر با Type ثابت نگهداری کنیم، با مشکل مواجه می‌شویم.

اینجاست که Type Erasure وارد عمل می‌شود.

مفهوم Type Erasure به ما اجازه می‌دهد جزئیات Type واقعی یک Object را پشت یک Interface مشترک پنهان کنیم.

برای مثال:

```
std::move_only_function<int()> task;
```

این متغیر می‌تواند Callableهای مختلفی را نگهداری کند، به شرط آنکه با Signature تعریف‌شده سازگار باشند.

در اینجا Type واقعی Callable اهمیتی ندارد. چیزی که اهمیت دارد، قابلیت ساختن آن در Wrapper و امکان فراخوانی آن با Signature مورد انتظار است.

### **نحوه عملکرد کلی**

از دید مفهومی، می‌توان ساختار داخلی چنین Wrapperای را به سه بخش تقسیم کرد:

- **Storage:** فضایی برای نگهداری Callable واقعی.
- **Invocation:** مکانیزمی برای فراخوانی Callable بدون نیاز به دانستن Type واقعی آن.
- **Management:** مکانیزمی برای مدیریت Lifetime، تخریب و انتقال Callable.

این یک مدل مفهومی از طراحی است و استاندارد ++C الزام نمی‌کند که پیاده‌سازی دقیقاً از همین ساختار استفاده کند.

در واقع، پیاده‌سازی‌های مختلف می‌توانند از تکنیک‌های متفاوتی مانند Virtual Dispatch، Function Pointer یا Type Erasure مبتنی بر جدول عملیات استفاده کنند.

نکته مهم این است که تمام این جزئیات از دید استفاده‌کننده پنهان هستند.

## **تفاوت std::move_only_function با std::function**

هر دو کلاس برای نگهداری Callableهای مختلف با یک Interface مشترک طراحی شده‌اند، اما تفاوت‌های مهمی دارند.

| ویژگی                               | `std::function`                | `std::move_only_function` |
| ----------------------------------- | ------------------------------ | ------------------------- |
| معرفی                               | ++C11                          | ++C23                     |
| Type Erasure                        | دارد                           | دارد                      |
| Copy Construction                   | دارد                           | ندارد                     |
| Move Construction                   | دارد                           | دارد                      |
| Copy Assignment                     | دارد                           | ندارد                     |
| Move Assignment                     | دارد                           | دارد                      |
| پشتیبانی از Move-Only Callable      | ندارد                          | دارد                      |
| پشتیبانی از `const` در Signature    | ندارد                          | دارد                      |
| پشتیبانی از Ref Qualifier           | ندارد                          | دارد                      |
| پشتیبانی از `noexcept` در Signature | ندارد                          | دارد                      |
| بررسی خالی بودن                     | دارد                           | دارد                      |
| فراخوانی Wrapper خالی               | پرتاب `std::bad_function_call` | Undefined Behavior        |

### **تفاوت در قابلیت Copy**

مهم‌ترین تفاوت این دو کلاس در Copyability آن‌هاست.

کلاس `std::function` باید بتواند Callable ذخیره‌شده را Copy کند؛ به همین دلیل Callable موردنظر باید Copy-Constructible باشد.

اما `std::move_only_function` چنین محدودیتی ندارد.

```
#include <functional>
#include <memory>

int main() {
    auto task = [ptr = std::make_unique<int>(100)]() {
        return *ptr;
    };

    std::move_only_function<int()> first = std::move(task);

    // Move construction
    std::move_only_function<int()> second = std::move(first);

    // Copy construction is not supported.
    // std::move_only_function<int()> third = second;
}
```

در این مثال، مالکیت Callable از `first` به `second` منتقل می‌شود.

توجه داشته باشید که Move کردن Wrapper به معنای Copy کردن Callable نیست.

### **تفاوت در Const Correctness**

یکی از مشکلات طراحی قدیمی `std::function` به نحوه برخورد آن با `const` مربوط می‌شود.

برای مثال:

```
#include <functional>

int main() {
    std::function<int()> function = [value = 0]() mutable {
        return ++value;
    };

    const auto& reference = function;

    int result = reference();
}
```

با وجود اینکه `function` از طریق یک Reference ثابت فراخوانی شده است، امکان تغییر وضعیت داخلی Lambda وجود دارد.

علت این رفتار آن است که `const` بودن خود Wrapper الزاماً به معنای `const` بودن Callable ذخیره‌شده نیست.

در طراحی `std::move_only_function` این مشکل با پشتیبانی از `const` در Function Signature برطرف شده است.

```
#include <functional>

int main() {
    auto task = [value = 10]() mutable {
        return ++value;
    };

    // Error: A mutable lambda cannot be invoked as const.
    // std::move_only_function<int() const> function = std::move(task);

    std::move_only_function<int()> function = std::move(task);
}
```

در اینجا Signature تعیین می‌کند که Callable باید با چه نوع Qualifierهایی قابل فراخوانی باشد.

این موضوع در ادامه با جزئیات بیشتری بررسی می‌شود.

## **معرفی ساختار Template**

کلاس `std::move_only_function` در Header زیر تعریف شده است:

```
#include <functional>
```

ساختار کلی آن به شکل زیر است:

```
template<class... S>
class move_only_function;
```

این Template به‌صورت مستقیم قابل استفاده نیست و مجموعه‌ای از Partial Specializationها برای Signatureهای مختلف دارد.

شکل عمومی Signature به این صورت است:

```
std::move_only_function<R(Args...)>
```

اجزای این Signature عبارت‌اند از:

- `R`: نوع مقداری که Callable برمی‌گرداند.
- `Args...`: انواع پارامترهایی که Callable دریافت می‌کند.

برای مثال:

```
std::move_only_function<void()> task;

std::move_only_function<int(int)> calculator;

std::move_only_function<bool(const std::string&)> validator;

std::move_only_function<std::string(int, double)> formatter;
```

در مثال اول، Callable هیچ پارامتری دریافت نمی‌کند و مقداری برنمی‌گرداند.

در مثال دوم، یک مقدار `int` دریافت می‌کند و یک مقدار `int` برمی‌گرداند.

نکته مهم این است که Signature مشخص‌شده در Wrapper باید با Callable ذخیره‌شده سازگار باشد.

## **نحوه ساخت و مقداردهی**

کلاس `std::move_only_function` چند Constructor مختلف دارد که هرکدام کاربرد مشخصی دارند.

### **ساخت یک Wrapper خالی**

می‌توان یک Wrapper بدون Callable ساخت:

```
#include <functional>

int main() {
    std::move_only_function<void()> task;

    if (!task) {
        // The wrapper is empty.
    }
}
```

همچنین می‌توان از `nullptr` استفاده کرد:

```
std::move_only_function<void()> task = nullptr;
```

در هر دو حالت، Wrapper خالی خواهد بود.

### **مقداردهی با Lambda**

رایج‌ترین روش استفاده از این کلاس، ذخیره یک Lambda است:

```
#include <functional>
#include <iostream>

int main() {
    std::move_only_function<void()> task = []() {
        std::cout << "Task executed\n";
    };

    task();
}
```

**خروجی:**

```
Task executed
```

### **مقداردهی با Function Object**

محدودیتی برای استفاده از Lambda وجود ندارد. هر نوع Callable سازگار را می‌توان ذخیره کرد.

```
#include <functional>
#include <iostream>

class Printer {
public:
    void operator()(int value) const {
        std::cout << value << '\n';
    }
};

int main() {
    std::move_only_function<void(int)> printer = Printer{};

    printer(100);
}
```

**خروجی:**

```
100
```

### **مقداردهی با Function Pointer**

این کلاس از Function Pointerها نیز پشتیبانی می‌کند:

```
#include <functional>
#include <iostream>

void printMessage() {
    std::cout << "Hello\n";
}

int main() {
    std::move_only_function<void()> task = printMessage;

    task();
}
```

### **مقداردهی با Member Function Pointer**

امکان ذخیره Member Function Pointer نیز وجود دارد:

```
#include <functional>
#include <iostream>

class Calculator {
public:
    int add(int a, int b) const {
        return a + b;
    }
};

int main() {
    Calculator calculator;

    std::move_only_function<int(const Calculator&, int, int)> task =
        &Calculator::add;

    std::cout << task(calculator, 10, 20) << '\n';
}
```

**خروجی:**

```
30
```

در این مثال، Wrapper یک Member Function Pointer را نگهداری می‌کند و از طریق مکانیزم `INVOKE` آن را فراخوانی می‌کند.

## **بررسی Move-Only Callable**

یکی از مهم‌ترین کاربردهای `std::move_only_function`، نگهداری Callableهایی است که به دلیل داشتن منابع Move-Only قابلیت Copy شدن ندارند.

### **استفاده از std::unique_ptr**

فرض کنید می‌خواهیم یک Task ایجاد کنیم که مالک یک منبع باشد.

```
#include <functional>
#include <memory>
#include <iostream>

int main() {
    auto task = [resource = std::make_unique<int>(500)]() {
        std::cout << *resource << '\n';
    };

    std::move_only_function<void()> function = std::move(task);

    function();
}
```

در این مثال:

- Lambda مالک یک `std::unique_ptr` است.
- به همین دلیل Lambda قابلیت Copy شدن ندارد.
- با استفاده از `std::move`، مالکیت Lambda به Wrapper منتقل می‌شود.
- Wrapper بدون نیاز به Copy کردن Lambda، آن را نگهداری می‌کند.

این دقیقاً همان مشکلی است که `std::move_only_function` برای حل آن طراحی شده است.

### **استفاده از std::packaged_task**

یکی از مثال‌های کاربردی‌تر، ترکیب این کلاس با `std::packaged_task` است.

کلاس `std::packaged_task` قابلیت Copy شدن ندارد و برای انتقال آن باید از Move استفاده کرد.

```
#include <functional>
#include <future>
#include <iostream>
#include <utility>

int main() {
    std::packaged_task<int()> packagedTask([] {
        return 42;
    });

    std::future<int> result = packagedTask.get_future();

    auto task = [task = std::move(packagedTask)]() mutable {
        task();
    };

    std::move_only_function<void()> function = std::move(task);

    function();

    std::cout << result.get() << '\n';
}
```

**خروجی:**

```
42
```

در این مثال، `std::move_only_function` نقش یک Wrapper عمومی برای نگهداری Task را بر عهده دارد.

این قابلیت در طراحی سیستم‌های Asynchronous و Task Scheduling بسیار مفید است.

## **بررسی Qualifierهای موجود در Signature**

یکی از مزیت‌های مهم `std::move_only_function` نسبت به `std::function`، پشتیبانی از Qualifierهای مختلف در Signature است.

این Qualifierها مشخص می‌کنند که Callable ذخیره‌شده تحت چه شرایطی قابل فراخوانی باشد.

سه گروه اصلی از Qualifierها عبارت‌اند از:

- `const`
- `&` و `&&`
- `noexcept`

ترکیب این Qualifierها به ما اجازه می‌دهد قرارداد دقیق‌تری برای Callable تعریف کنیم.

### **مفهوم const در Signature**

فرض کنید می‌خواهیم Wrapper فقط Callableهایی را بپذیرد که بتوان آن‌ها را از طریق یک Object ثابت فراخوانی کرد.

برای این کار از `const` استفاده می‌کنیم:

```
std::move_only_function<int() const> task;
```

اکنون Callable ذخیره‌شده باید از طریق یک Object ثابت قابل فراخوانی باشد.

برای مثال:

```
#include <functional>
#include <iostream>

int main() {
    std::move_only_function<int() const> task =
        [value = 100]() {
            return value;
        };

    const auto& reference = task;

    std::cout << reference() << '\n';
}
```

**خروجی:**

```
100
```

اما اگر Lambda از نوع Mutable باشد، دیگر نمی‌توان آن را در چنین Wrapperای ذخیره کرد:

```
auto task = [value = 0]() mutable {
    return ++value;
};

// Error: The callable cannot be invoked through a const object.
// std::move_only_function<int() const> function = std::move(task);
```

دلیل این موضوع آن است که `mutable` باعث می‌شود `operator()` در Lambda به‌صورت غیر `const` تعریف شود.

بنابراین Callable با Signature مورد انتظار سازگار نیست.

### **مفهوم Ref Qualifier**

در ++C می‌توان برای Member Functionها از Ref Qualifier استفاده کرد.

این Qualifier مشخص می‌کند که تابع فقط از طریق Lvalue یا Rvalue قابل فراخوانی باشد.

برای مثال:

```
struct Task {
    void operator()() & {
    }

    void operator()() && {
    }
};
```

در این مثال:

- Overload اول فقط از طریق Lvalue قابل فراخوانی است.
- Overload دوم فقط از طریق Rvalue قابل فراخوانی است.

کلاس `std::move_only_function` نیز از همین مفهوم برای کنترل نحوه فراخوانی Callable استفاده می‌کند.

#### **استفاده از &**

```
std::move_only_function<void() &> task;
```

این Signature مشخص می‌کند که Callable باید از طریق Lvalue قابل فراخوانی باشد.

```
#include <functional>
#include <iostream>

int main() {
    std::move_only_function<void() &> task = [] {
        std::cout << "Lvalue invocation\n";
    };

    task();

    // Error: An rvalue-qualified invocation is not available.
    // std::move(task)();
}
```

#### **استفاده از &&**

```
std::move_only_function<void() &&> task;
```

این Signature مشخص می‌کند که Callable باید از طریق Rvalue قابل فراخوانی باشد.

```
#include <functional>
#include <iostream>

int main() {
    std::move_only_function<void() &&> task = [] {
        std::cout << "Rvalue invocation\n";
    };

    std::move(task)();
}
```

**خروجی:**

```
Rvalue invocation
```

نکته مهم این است که `&&` در این Signature به معنای انتقال مالکیت Wrapper نیست.

این Qualifier صرفاً Value Category مورد استفاده برای فراخوانی Callable را مشخص می‌کند.

همچنین فراخوانی یک Wrapper با `&&` لزوماً به معنای مصرف شدن Callable نیست. این موضوع به پیاده‌سازی خود Callable بستگی دارد.

### **تفاوت Signature بدون Ref Qualifier**

اگر هیچ Ref Qualifierای در Signature مشخص نکنیم، رفتار کمی متفاوت است.

برای مثال:

```
std::move_only_function<void()> task;
```

در این حالت، Callable باید هم از طریق Lvalue و هم از طریق Rvalue قابل فراخوانی باشد.

در واقع، پیاده‌سازی استاندارد برای Signature بدون Ref Qualifier، Callable را به‌صورت Lvalue فراخوانی می‌کند.

بنابراین Callableای که فقط یک `operator() &&` داشته باشد، نمی‌تواند در Wrapper بدون Ref Qualifier ذخیره شود.

این تفاوت در طراحی Function Objectهای Stateful اهمیت زیادی دارد.

### **مفهوم noexcept در Signature**

کلمه کلیدی `noexcept` مشخص می‌کند که فراخوانی Callable نباید Exception پرتاب کند.

برای مثال:

```
std::move_only_function<void() noexcept> task;
```

این Wrapper فقط Callableهایی را می‌پذیرد که فراخوانی آن‌ها با Signature مشخص‌شده تضمین‌شده باشد که Exception پرتاب نکند.

```
#include <functional>
#include <iostream>

int main() {
    std::move_only_function<void() noexcept> task = []() noexcept {
        std::cout << "No exception\n";
    };

    task();
}
```

اما کد زیر معتبر نیست:

```
auto task = []() {
    throw 10;
};

// Error: The callable is not nothrow-invocable.
// std::move_only_function<void() noexcept> function = task;
```

حتی اگر Callable موردنظر در عمل هیچ‌وقت Exception پرتاب نکند، نبودن `noexcept` در امضای تابع به معنای نبود تضمین استانداردی برای عدم پرتاب Exception است.

بنابراین چنین Callableای برای Signature دارای `noexcept` مناسب نیست.

**نکته مهم:** وجود `noexcept` در Signature یک قرارداد واقعی است، نه صرفاً یک بهینه‌سازی.

اگر تابعی که با قرارداد `noexcept` اجرا می‌شود از یک مسیر Exception پرتاب کند، برنامه با `std::terminate` خاتمه پیدا می‌کند.

### **ترکیب Qualifierها**

می‌توان Qualifierهای مختلف را با یکدیگر ترکیب کرد.

برای مثال:

```
std::move_only_function<void() const & noexcept> task;
```

این Signature به این معناست که:

- Callable باید از طریق یک Object ثابت قابل فراخوانی باشد.
- فراخوانی باید از طریق Lvalue انجام شود.
- فراخوانی نباید Exception پرتاب کند.

چند نمونه دیگر:

```
std::move_only_function<int() const> first;

std::move_only_function<void() &> second;

std::move_only_function<void() && noexcept> third;

std::move_only_function<bool(int) const & noexcept> fourth;
```

در مجموع، `std::move_only_function` از تمام ترکیب‌های زیر پشتیبانی می‌کند:

| Qualifier      | کاربرد                              |
| -------------- | ----------------------------------- |
| بدون Qualifier | فراخوانی از طریق Lvalue             |
| `const`        | فراخوانی از طریق Const Lvalue       |
| `&`            | محدود کردن فراخوانی به Lvalue       |
| `const &`      | محدود کردن فراخوانی به Const Lvalue |
| `&&`           | محدود کردن فراخوانی به Rvalue       |
| `const &&`     | محدود کردن فراخوانی به Const Rvalue |
| `noexcept`     | تضمین عدم پرتاب Exception           |
| ترکیب آن‌ها    | کنترل هم‌زمان شرایط فراخوانی        |

توجه داشته باشید که `volatile` در مجموعه Qualifierهای پشتیبانی‌شده این کلاس قرار ندارد.

## **بررسی Constructorهای پیشرفته با std::in_place_type**

علاوه بر Constructor معمولی، این کلاس دو Constructor مبتنی بر `std::in_place_type` نیز دارد.

این Constructorها زمانی کاربرد دارند که بخواهیم Callable را مستقیماً داخل Wrapper بسازیم.

### **استفاده از Constructor معمولی**

در حالت عادی، ابتدا Callable را می‌سازیم و سپس آن را به Wrapper انتقال می‌دهیم:

```
auto task = [value = 100]() {
    return value;
};

std::move_only_function<int()> function = std::move(task);
```

در این حالت، ابتدا Lambda ساخته می‌شود و سپس Wrapper از روی آن مقداردهی می‌شود.

### **استفاده از std::in_place_type**

با استفاده از `std::in_place_type` می‌توان نوع Callable را مشخص کرد و Constructor آن را مستقیماً با آرگومان‌های موردنیاز فراخوانی کرد.

```
#include <functional>
#include <iostream>

class Calculator {
public:
    explicit Calculator(int value)
        : value_(value) {
    }

    int operator()() const {
        return value_ * 2;
    }

private:
    int value_;
};

int main() {
    std::move_only_function<int()> function(
        std::in_place_type<Calculator>,
        50
    );

    std::cout << function() << '\n';
}
```

**خروجی:**

```
100
```

در این مثال، Wrapper مستقیماً یک Object از نوع `Calculator` می‌سازد و آن را به‌عنوان Callable ذخیره می‌کند.

مزیت این روش آن است که دیگر نیازی به ساخت یک Object موقت و سپس انتقال آن به Wrapper نداریم.

البته این موضوع به معنای تضمین عدم تخصیص حافظه Dynamic نیست.

### **کاربرد برای Callableهای غیرقابل Move**

یکی از نکات جالب `std::move_only_function` این است که Callable ذخیره‌شده الزاماً نباید Move-Constructible باشد.

برای درک این موضوع، به کلاس زیر توجه کنید:

```
class ImmovableTask {
public:
    explicit ImmovableTask(int value)
        : value_(value) {
    }

    ImmovableTask(const ImmovableTask&) = delete;
    ImmovableTask(ImmovableTask&&) = delete;

    void operator()() const {
        std::cout << value_ << '\n';
    }

private:
    int value_;
};
```

این کلاس نه قابلیت Copy شدن دارد و نه قابلیت Move شدن.

با این وجود، می‌توان آن را مستقیماً داخل `std::move_only_function` ساخت:

```
#include <functional>
#include <iostream>

int main() {
    std::move_only_function<void()> task(
        std::in_place_type<ImmovableTask>,
        100
    );

    task();
}
```

**خروجی:**

```
100
```

این قابلیت به دلیل تفاوت میان Move شدن خود Wrapper و Move شدن Callable ذخیره‌شده امکان‌پذیر است.

Wrapper هنگام Move شدن باید مالکیت و نحوه دسترسی به Callable را منتقل کند، اما استاندارد الزام نمی‌کند که خود Callable حتماً Move-Constructible باشد.

برای چنین Callableهایی، پیاده‌سازی می‌تواند از Storage مناسبی استفاده کند که انتقال Wrapper بدون Move کردن Object واقعی امکان‌پذیر باشد.

این موضوع به جزئیات پیاده‌سازی مربوط است و استاندارد تضمینی درباره روش دقیق ذخیره‌سازی ارائه نمی‌کند.

**نکته:** استفاده از `std::in_place_type` برای ساخت مستقیم چنین Objectهایی بسیار مهم است؛ زیرا نمی‌توان یک Object غیرقابل Move را ابتدا ساخت و سپس با Constructor معمولی به Wrapper انتقال داد.

## **مدیریت وضعیت خالی Wrapper**

مانند `std::function`، کلاس `std::move_only_function` نیز می‌تواند در حالت Empty قرار داشته باشد.

برای بررسی این وضعیت از `operator bool` استفاده می‌کنیم.

```
#include <functional>
#include <iostream>

int main() {
    std::move_only_function<void()> task;

    if (task) {
        task();
    } else {
        std::cout << "Task is empty\n";
    }
}
```

**خروجی:**

```
Task is empty
```

همچنین می‌توان از مقایسه با `nullptr` استفاده کرد:

```
std::move_only_function<void()> task;

if (task == nullptr) {
    // The wrapper is empty.
}
```

### **خطر فراخوانی Wrapper خالی**

یکی از مهم‌ترین تفاوت‌های رفتاری `std::move_only_function` با `std::function` به فراخوانی Wrapper خالی مربوط می‌شود.

در `std::function`، فراخوانی یک Object خالی باعث پرتاب `std::bad_function_call` می‌شود.

اما در `std::move_only_function`، فراخوانی Wrapper خالی منجر به Undefined Behavior خواهد شد.

برای مثال:

```
std::move_only_function<void()> task;

// Undefined Behavior
task();
```

بنابراین قبل از فراخوانی باید مطمئن شویم که Wrapper دارای Callable است.

```
if (task) {
    task();
}
```

این تفاوت از نظر طراحی API اهمیت زیادی دارد.

اگر یک Wrapper ممکن است در شرایط مختلف خالی باشد، باید این وضعیت را به‌صورت صریح مدیریت کنیم.

## **مدیریت مالکیت با Move Semantics**

از آنجایی که `std::move_only_function` یک Type Move-Only است، مدیریت مالکیت آن با Move Semantics انجام می‌شود.

### **انتقال Wrapper به Wrapper دیگر**

```
#include <functional>
#include <iostream>

int main() {
    std::move_only_function<void()> first = [] {
        std::cout << "Hello\n";
    };

    std::move_only_function<void()> second = std::move(first);

    if (!first) {
        std::cout << "First is empty\n";
    }

    if (second) {
        second();
    }
}
```

**خروجی:**

```
First is empty
Hello
```

پس از Move Construction، Wrapper مقصد مالک Callable خواهد بود.

Wrapper مبدأ نیز در یک وضعیت معتبر اما نامشخص قرار می‌گیرد. در این مثال، نتیجه عملی آن خالی بودن Wrapper مبدأ است.

### **انتقال با Move Assignment**

علاوه بر Move Construction، می‌توان از Move Assignment نیز استفاده کرد:

```
std::move_only_function<void()> first = [] {
    std::cout << "First\n";
};

std::move_only_function<void()> second;

second = std::move(first);
```

در این حالت، Callable قبلی `second` در صورت وجود تخریب می‌شود و مالکیت Callable موجود در `first` به آن منتقل خواهد شد.

### **پاک کردن Callable**

برای حذف Callable ذخیره‌شده می‌توان از `nullptr` استفاده کرد:

```
std::move_only_function<void()> task = [] {
    std::cout << "Hello\n";
};

task = nullptr;
```

همچنین می‌توان یک Callable جدید را مستقیماً جایگزین Callable قبلی کرد:

```
task = [] {
    std::cout << "New task\n";
};
```

در این حالت، Callable قبلی تخریب می‌شود و Callable جدید جایگزین آن خواهد شد.

## **بررسی Swap**

کلاس `std::move_only_function` از Member Function مربوط به `swap` پشتیبانی می‌کند.

این تابع محتوای دو Wrapper را با یکدیگر جابه‌جا می‌کند.

```
#include <functional>
#include <iostream>

int main() {
    std::move_only_function<void()> first = [] {
        std::cout << "First\n";
    };

    std::move_only_function<void()> second = [] {
        std::cout << "Second\n";
    };

    first.swap(second);

    first();
    second();
}
```

**خروجی:**

```
Second
First
```

همچنین می‌توان از Overload استاندارد `std::swap` استفاده کرد:

```
std::swap(first, second);
```

عملیات Swap بدون پرتاب Exception انجام می‌شود.

این قابلیت در الگوریتم‌های مدیریت منابع و Containerهایی که نیازمند جابه‌جایی عناصر هستند کاربرد دارد.

## **بررسی Storage و Small Object Optimization**

یکی از موضوعات مهم در طراحی Function Wrapperها، نحوه ذخیره Callable است.

در حالت کلی، پیاده‌سازی یک Wrapper می‌تواند Callable را به دو روش نگهداری کند:

- ذخیره مستقیم داخل حافظه خود Wrapper
- ذخیره در حافظه Dynamic و نگهداری Pointer به آن

روش اول معمولاً با نام Small Object Optimization یا به اختصار SOO شناخته می‌شود.

### **مفهوم Small Object Optimization**

فرض کنید یک Lambda بسیار کوچک داریم:

```
auto task = [] {
    return 42;
};
```

از آنجایی که این Lambda هیچ Captureای ندارد، اندازه Object آن معمولاً بسیار کوچک است.

یک پیاده‌سازی می‌تواند چنین Callableهایی را مستقیماً داخل فضای داخلی Wrapper ذخیره کند و از Dynamic Allocation جلوگیری کند.

اما اگر Callable بزرگ‌تر باشد، ممکن است پیاده‌سازی مجبور شود آن را در حافظه Dynamic ذخیره کند.

برای مثال:

```
auto task = [data = std::array<int, 1000>{}] {
    return data[0];
};
```

این Lambda به دلیل داشتن یک Array بزرگ، فضای بیشتری نیاز دارد.

### **آیا Small Object Optimization تضمین شده است؟**

استاندارد اجازه می‌دهد پیاده‌سازی‌ها از Small Object Optimization استفاده کنند، اما اندازه Buffer داخلی یا آستانه دقیق آن را مشخص نمی‌کند.

با این حال، یک نکته مهم در استاندارد وجود دارد:

پیاده‌سازی باید برای Function Pointerها و Specializationهای `std::reference_wrapper` از Small Object Optimization پشتیبانی کند.

همچنین برای Typeهای دیگری که قرار است با این روش ذخیره شوند، شرط `std::is_nothrow_move_constructible_v<T>` باید برقرار باشد.

بنابراین نمی‌توان صرفاً با کوچک بودن اندازه یک Callable نتیجه گرفت که هیچ Dynamic Allocationای انجام نخواهد شد.

**نکته مهم:** اگر Performance برای سیستم شما اهمیت زیادی دارد، نباید فرض کنید که تمام Callableهای کوچک بدون Dynamic Allocation ذخیره می‌شوند. رفتار دقیق Storage به Implementation کتابخانه استاندارد بستگی دارد.

## **تفاوت Ownership و Reference در Callable**

یکی از نکات مهم هنگام استفاده از `std::move_only_function` این است که باید تفاوت میان نگهداری یک Callable به‌صورت Owned و نگهداری آن از طریق Reference را درک کنیم.

در حالت عادی، Wrapper یک Object مستقل از Callable می‌سازد و مالک آن می‌شود.

اما می‌توان از `std::ref` نیز استفاده کرد تا Wrapper به یک Callable موجود Reference داشته باشد.

```
#include <functional>
#include <iostream>

int main() {
    auto task = [] {
        std::cout << "Executed\n";
    };

    std::move_only_function<void()> function = std::ref(task);

    function();
}
```

در این مثال، Wrapper مالک Lambda نیست؛ بلکه یک `std::reference_wrapper` را نگهداری می‌کند که به Lambda اصلی اشاره می‌کند.

این موضوع چند پیامد مهم دارد:

- Lifetime خود Lambda باید از Wrapper بیشتر باشد.
- تخریب Wrapper باعث تخریب Lambda اصلی نمی‌شود.
- تغییر وضعیت Lambda اصلی از طریق Reference قابل مشاهده است.
- اگر Lambda قبل از Wrapper تخریب شود، استفاده از Wrapper می‌تواند به Undefined Behavior منجر شود.

بنابراین در طراحی سیستم‌هایی که Ownership اهمیت زیادی دارد، باید با دقت میان این دو روش انتخاب کنیم.

## **کاربردهای عملی std::move_only_function**

اکنون که با قابلیت‌های اصلی این کلاس آشنا شدیم، بهتر است چند کاربرد واقعی آن را بررسی کنیم.

### **طراحی Task Queue**

یکی از کاربردهای مهم این کلاس، نگهداری Taskهای مختلف در یک Queue است.

فرض کنید یک Task Queue داریم که باید انواع مختلف Task را نگهداری کند.

بعضی Taskها ممکن است Lambdaهای ساده باشند و بعضی دیگر مالک منابع Move-Only باشند.

استفاده از `std::function` در چنین شرایطی محدودیت ایجاد می‌کند.

اما با `std::move_only_function` می‌توان تمام این Taskها را در یک Container مشترک نگهداری کرد.

```
#include <functional>
#include <memory>
#include <queue>
#include <iostream>

int main() {
    std::queue<std::move_only_function<void()>> tasks;

    tasks.push([] {
        std::cout << "Simple task\n";
    });

    tasks.push([resource = std::make_unique<int>(100)] {
        std::cout << *resource << '\n';
    });

    tasks.push([] {
        std::cout << "Another task\n";
    });

    while (!tasks.empty()) {
        auto task = std::move(tasks.front());

        tasks.pop();

        task();
    }
}
```

**خروجی:**

```
Simple task
100
Another task
```

در این مثال، Queue می‌تواند Taskهایی با Typeهای مختلف را نگهداری کند.

همچنین یکی از Taskها دارای `std::unique_ptr` است و قابلیت Copy شدن ندارد.

با استفاده از `std::move_only_function` دیگر نیازی به Copyable بودن Taskها نداریم.

### **طراحی Event System**

در طراحی Event Systemها معمولاً نیاز داریم Callbackهای مختلفی را در یک Container نگهداری کنیم.

برای مثال:

```
#include <functional>
#include <vector>
#include <memory>
#include <iostream>

class EventSystem {
public:
    void subscribe(std::move_only_function<void()> callback) {
        callbacks_.push_back(std::move(callback));
    }

    void publish() {
        for (auto& callback : callbacks_) {
            callback();
        }
    }

private:
    std::vector<std::move_only_function<void()>> callbacks_;
};

int main() {
    EventSystem events;

    events.subscribe([] {
        std::cout << "First callback\n";
    });

    events.subscribe([resource = std::make_unique<int>(200)] {
        std::cout << *resource << '\n';
    });

    events.publish();
}
```

**خروجی:**

```
First callback
200
```

در این طراحی، Event System مالک Callbackهای ثبت‌شده است.

به همین دلیل، هنگام ثبت Callback مالکیت آن به سیستم منتقل می‌شود.

این الگو در طراحی Callback Registryها و سیستم‌های Event-Driven بسیار مفید است.

البته در یک Event System واقعی، باید موضوعاتی مانند Unsubscribe، مدیریت Lifetime، Thread Safety و جلوگیری از فراخوانی Callbackهای تخریب‌شده نیز به‌صورت مستقل طراحی شوند.

### **طراحی State Machine**

یکی دیگر از کاربردهای این کلاس، نگهداری رفتارهای مختلف در یک State Machine است.

فرض کنید هر State رفتار مخصوص به خودش را دارد و می‌خواهیم رفتار State فعلی را به‌صورت یک Callable نگهداری کنیم.

```
#include <functional>
#include <iostream>
#include <memory>

int main() {
    std::move_only_function<void()> currentState;

    currentState = [resource = std::make_unique<int>(10)] {
        std::cout << "State A: " << *resource << '\n';
    };

    currentState();

    currentState = [] {
        std::cout << "State B\n";
    };

    currentState();
}
```

**خروجی:**

```
State A: 10
State B
```

در این مثال، می‌توانیم رفتار State فعلی را بدون نیاز به ساخت یک Hierarchy از کلاس‌ها مدیریت کنیم.

البته برای State Machineهای پیچیده‌تر، استفاده از `std::variant`، کلاس‌های Polymorphic یا سایر Design Patternها نیز ممکن است انتخاب مناسب‌تری باشد.

## **مقایسه با سایر Callable Wrapperها**

در ++C چندین ابزار برای نگهداری و انتقال Callable وجود دارد.

انتخاب صحیح میان آن‌ها به نیازهای طراحی بستگی دارد.

### **مقایسه با std::function**

کلاس `std::function` زمانی مناسب است که به یک Callable Wrapper با قابلیت Copy نیاز داشته باشیم.

در مقابل، `std::move_only_function` برای سناریوهایی طراحی شده است که Callable ممکن است Move-Only باشد یا بخواهیم Wrapper نیز مالکیت انحصاری داشته باشد.

برای مثال:

```
std::function<void()> copyableTask;

std::move_only_function<void()> moveOnlyTask;
```

اگر نیازی به Copy کردن Wrapper یا Callable نداریم، معمولاً `std::move_only_function` انتخاب مناسب‌تری است.

اما اگر نیاز داریم Callback را بین چند بخش مستقل از برنامه Copy کنیم، `std::function` می‌تواند انتخاب مناسبی باشد.

### **مقایسه با std::function_ref در ++C26**

در ++C26 کلاس `std::function_ref` به کتابخانه استاندارد اضافه شده است.

تفاوت اصلی آن با دو کلاس قبلی در Ownership است.

کلاس `std::function_ref` یک Non-Owning Callable Wrapper است.

یعنی Callable را مالک نمی‌شود و صرفاً امکان فراخوانی یک Callable موجود را از طریق یک Interface مشترک فراهم می‌کند.

برای مثال:

```
#include <functional>

void execute(std::function_ref<void()> callback) {
    callback();
}

int main() {
    auto task = [] {
    };

    execute(task);
}
```

در این مثال، تابع `execute` مالک Lambda نیست.

بنابراین Lifetime Callable باید در تمام مدت استفاده معتبر باقی بماند.

مقایسه کلی:

| ویژگی                              | `std::function` | `std::move_only_function` | `std::function_ref` |
| ---------------------------------- | --------------- | ------------------------- | ------------------- |
| معرفی                              | ++C11           | ++C23                     | ++C26               |
| Type Erasure                       | دارد            | دارد                      | دارد                |
| Ownership                          | دارد            | دارد                      | ندارد               |
| Copyable Wrapper                   | بله             | خیر                       | بله                 |
| Moveable Wrapper                   | بله             | بله                       | بله                 |
| نگهداری Move-Only Callable         | خیر             | بله                       | بله                 |
| نیاز به مدیریت Lifetime خارجی      | معمولاً خیر     | معمولاً خیر               | بله                 |
| پشتیبانی از Qualifierهای Signature | محدود           | کامل در محدوده استاندارد  | محدودتر             |

نکته مهم این است که Copyable بودن `std::function_ref` به معنای Copy شدن Callable اصلی نیست. تنها Wrapper غیرمالکانه Copy می‌شود.

همچنین `std::function_ref` برای نگهداری بلندمدت Callbackهایی که Lifetime آن‌ها مستقل از Callable اصلی است، طراحی نشده است.

### **مقایسه با Template Parameter**

گاهی اوقات اصلاً نیازی به Type Erasure نداریم.

برای مثال، می‌توانیم یک تابع را به‌صورت Template طراحی کنیم:

```
template<typename F>
void execute(F&& callback) {
    callback();
}
```

در این حالت، Type واقعی Callable در زمان Compile مشخص است.

مزیت این روش:

- معمولاً امکان Inline شدن فراخوانی وجود دارد.
- Type Erasure انجام نمی‌شود.
- ممکن است هزینه Runtime کمتری داشته باشد.
- نیاز به Dynamic Allocation ناشی از Callable Wrapper وجود ندارد.

اما یک محدودیت مهم دارد: هر Callable Type باعث ایجاد یک Instantiation جداگانه از Template می‌شود.

در مقابل، `std::move_only_function` به ما اجازه می‌دهد انواع مختلف Callable را پشت یک Type مشخص نگهداری کنیم.

بنابراین انتخاب میان این دو روش به معماری سیستم بستگی دارد.

| شرایط استفاده                                            | انتخاب مناسب              |
| -------------------------------------------------------- | ------------------------- |
| Type واقعی Callable در Compile Time مشخص است             | Template                  |
| نیاز به نگهداری Callableهای مختلف با یک Type مشترک داریم | `std::move_only_function` |
| نیاز به Copy کردن Callable داریم                         | `std::function`           |
| فقط به یک Reference غیرمالکانه نیاز داریم                | `std::function_ref`       |

## **محدودیت‌ها و نکات مهم**

با وجود قابلیت‌های مفید `std::move_only_function`، این کلاس محدودیت‌هایی دارد که در طراحی سیستم باید در نظر گرفته شوند.

### **عدم پشتیبانی از Copy**

این کلاس به‌صورت عمدی Copyable نیست.

بنابراین نمی‌توان آن را مستقیماً در شرایطی استفاده کرد که نیازمند Copy کردن عناصر هستیم.

برای مثال:

```
std::move_only_function<void()> first = [] {
};

// Error: Copy construction is deleted.
// auto second = first;
```

اگر واقعاً به چند مالک مستقل از یک Callback نیاز داریم، باید از طراحی دیگری استفاده کنیم.

برای مثال، می‌توانیم از `std::shared_ptr` برای اشتراک مالکیت یک Callable استفاده کنیم:

```
#include <functional>
#include <memory>

int main() {
    auto task = std::make_shared<std::move_only_function<void()>>(
        [] {
        }
    );

    auto first = task;
    auto second = task;
}
```

در این مثال، خود Wrapper همچنان Move-Only باقی می‌ماند، اما مالکیت آن از طریق `std::shared_ptr` بین چند بخش برنامه به اشتراک گذاشته شده است.

البته این روش هزینه و پیچیدگی مدیریت Shared Ownership را نیز به همراه دارد.

### **Undefined Behavior در حالت خالی**

همان‌طور که قبلاً توضیح داده شد، فراخوانی یک Wrapper خالی Undefined Behavior است.

بنابراین نباید بدون بررسی وضعیت آن را فراخوانی کنیم.

### **هزینه Type Erasure**

استفاده از Type Erasure ممکن است هزینه‌هایی مانند موارد زیر داشته باشد:

- Indirect Function Call
- Dynamic Memory Allocation
- پیچیدگی مدیریت Object
- کاهش فرصت‌های Inlining

البته میزان این هزینه‌ها به نوع Callable، اندازه آن و Implementation کتابخانه استاندارد بستگی دارد.

بنابراین نباید تصور کنیم که `std::move_only_function` همیشه سریع‌تر از `std::function` است.

### **عدم دسترسی مستقیم به Type واقعی Callable**

برخلاف برخی ابزارهای Type Erasure سفارشی، این کلاس API استانداردی برای دریافت Type واقعی Callable ذخیره‌شده ارائه نمی‌کند.

برای مثال، Member Functionهایی مانند `target_type()` و `target()` که در `std::function` وجود دارند، در `std::move_only_function` ارائه نشده‌اند.

این تصمیم به ساده‌تر شدن Interface و کاهش وابستگی به RTTI کمک می‌کند.

اگر سیستم شما نیاز دارد Type واقعی Callback را بررسی کند، باید این اطلاعات را در طراحی خودتان مدیریت کنید.

### **مدیریت Lifetime در Reference Wrapper**

اگر Callable را با `std::ref` ذخیره کنیم، Wrapper مالک Object اصلی نیست.

بنابراین باید Lifetime آن Object را به‌صورت مستقل مدیریت کنیم.

### **توجه به Return Typeهای Reference**

اگر Signature مربوط به Wrapper یک Reference برگرداند، Callable نیز باید مقدار مناسبی برای بازگرداندن Reference فراهم کند.

برای مثال، کد زیر معتبر نیست:

```
std::move_only_function<const int&()> task =
    [] {
        return 42;
    };
```

علت این است که Lambda یک مقدار موقت از نوع `int` برمی‌گرداند، اما Wrapper انتظار دریافت یک Reference را دارد.

پس نمی‌توان Reference معتبری به آن مقدار موقت ارائه کرد.

این موضوع در طراحی Callbackهایی که Reference برمی‌گردانند اهمیت زیادی دارد.

## **نکات مربوط به Thread Safety**

کلاس `std::move_only_function` به‌خودی‌خود یک ابزار Thread-Safe برای اجرای Callableها نیست.

برای مثال، اگر چند Thread به‌صورت هم‌زمان یک Wrapper مشترک را فراخوانی کنند، ایمنی عملیات به رفتار Callable ذخیره‌شده بستگی دارد.

همچنین اگر یک Thread در حال تغییر یا تخریب Wrapper باشد و Thread دیگری هم‌زمان آن را فراخوانی کند، بدون Synchronization مناسب ممکن است Data Race ایجاد شود.

برای مثال:

```
#include <functional>
#include <mutex>

class TaskManager {
public:
    void setTask(std::move_only_function<void()> task) {
        std::lock_guard lock(mutex_);

        task_ = std::move(task);
    }

    void execute() {
        std::move_only_function<void()> localTask;

        {
            std::lock_guard lock(mutex_);

            localTask = std::move(task_);
        }

        if (localTask) {
            localTask();
        }
    }

private:
    std::mutex mutex_;
    std::move_only_function<void()> task_;
};
```

در این مثال، عملیات تغییر و انتقال مالکیت Wrapper تحت محافظت Mutex انجام می‌شود.

نکته مهم این است که اجرای Callback خارج از محدوده Lock انجام می‌شود.

این طراحی معمولاً بهتر از اجرای مستقیم Callback درون Lock است؛ زیرا Callback ممکن است عملیات طولانی انجام دهد یا مجدداً به همان سیستم مراجعه کند.

البته این مثال صرفاً یک الگوی ساده برای مدیریت Synchronization است و Thread Safety خود Callable همچنان باید به‌صورت جداگانه بررسی شود.

## **بررسی Feature-Test Macro**

برای بررسی پشتیبانی کتابخانه استاندارد از `std::move_only_function` می‌توان از Feature-Test Macro استفاده کرد.

نام این Macro به شکل زیر است:

```
__cpp_lib_move_only_function
```

مقدار استاندارد آن:

```
202110L
```

برای بررسی در کد:

```
#include <functional>

#if defined(__cpp_lib_move_only_function) && \
    __cpp_lib_move_only_function >= 202110L

    // std::move_only_function is available.

#endif
```

این Macro از Header مربوط به `<version>` نیز قابل بررسی است:

```
#include <version>

#ifdef __cpp_lib_move_only_function
    // Feature is supported.
#endif
```

توجه داشته باشید که پشتیبانی از یک Standard Version در Compiler الزاماً به معنای پیاده‌سازی کامل تمام قابلیت‌های آن Standard در Standard Library همراه آن نیست.

بنابراین بهتر است علاوه بر نسخه زبان، پشتیبانی کتابخانه استاندارد مورد استفاده نیز بررسی شود.

## **اشتباهات رایج**

در استفاده از `std::move_only_function` چند اشتباه متداول وجود دارد که بهتر است از آن‌ها اجتناب کنیم.

### **تصور اینکه Move-Only بودن Wrapper به معنای مصرف شدن Callable هنگام فراخوانی است**

این تصور اشتباه است.

Move-Only بودن صرفاً به این معناست که خود Wrapper قابل Copy نیست.

برای مثال:

```
std::move_only_function<void()> task = [] {
};

task();
task();
```

در این مثال، Callable دو بار فراخوانی می‌شود.

برای مصرف شدن Callable هنگام فراخوانی باید رفتار موردنظر را در خود Callable طراحی کنیم یا از Ref Qualifier مناسب استفاده کنیم.

### **تصور اینکه && مالکیت Wrapper را منتقل می‌کند**

در Signature زیر:

```
std::move_only_function<void() &&> task;
```

علامت `&&` مربوط به Ref Qualifier است و مشخص می‌کند Callable از طریق Rvalue فراخوانی شود.

این موضوع با Move Construction یا Move Assignment متفاوت است.

### **فراموش کردن بررسی Empty بودن Wrapper**

فراخوانی Wrapper خالی Undefined Behavior است.

بنابراین اگر خالی بودن آن در منطق برنامه امکان‌پذیر است، باید قبل از فراخوانی وضعیت آن بررسی شود.

### **تصور اینکه تمام Callableهای کوچک بدون Allocation ذخیره می‌شوند**

Small Object Optimization به Implementation وابسته است.

اندازه Callable به‌تنهایی برای تضمین عدم Dynamic Allocation کافی نیست.

### **استفاده از std::ref بدون مدیریت Lifetime**

اگر Wrapper فقط Reference یک Callable را نگهداری کند، باید مطمئن شویم Object اصلی قبل از پایان استفاده از Wrapper تخریب نمی‌شود.

### **استفاده از noexcept بدون بررسی Callable**

اگر Signature دارای `noexcept` باشد، Callable باید واقعاً با همان قرارداد سازگار باشد.

نباید صرفاً برای کاهش هزینه Runtime، این Qualifier را بدون توجه به رفتار واقعی Callable اضافه کنیم.

## **جمع‌بندی**

کلاس `std::move_only_function` یکی از قابلیت‌های مهم کتابخانه استاندارد ++C23 برای مدیریت Callableهاست.

این کلاس بسیاری از محدودیت‌های `std::function` را در سناریوهای مبتنی بر Move Semantics برطرف می‌کند.

مهم‌ترین قابلیت‌های آن عبارت‌اند از:

- امکان نگهداری Move-Only Callableها
- پشتیبانی از Lambdaهایی که دارای `std::unique_ptr` یا منابع غیرقابل Copy هستند.
- پشتیبانی از `const` در Function Signature
- پشتیبانی از Ref Qualifierهای `&` و `&&`
- پشتیبانی از `noexcept`
- امکان ساخت مستقیم Callable با `std::in_place_type`
- امکان نگهداری Callableهای غیرقابل Move از طریق ساخت مستقیم
- پشتیبانی از Type Erasure بدون نیاز به Copyability

از نظر طراحی، می‌توان گفت که `std::move_only_function` برای سیستم‌هایی مناسب است که مالکیت انحصاری Callable اهمیت دارد و نیازی به Copy کردن Callbackها وجود ندارد.

برای مثال، در Task Queueها، Event Systemها، Callback Registryها و Asynchronous Programming می‌توان از این کلاس استفاده کرد.

اما اگر به Copy کردن Callable نیاز داریم، `std::function` همچنان انتخاب مناسبی است.

اگر هم فقط به یک Reference غیرمالکانه به Callable نیاز داشته باشیم، `std::function_ref` در ++C26 می‌تواند انتخاب بهتری باشد.

در نهایت، انتخاب میان این ابزارها باید بر اساس Ownership، Lifetime، Performance و معماری کلی سیستم انجام شود.

## **منابع و مطالعه بیشتر**

- [cppreference - std::move_only_function](https://en.cppreference.com/w/cpp/utility/functional/move_only_function?utm_source=chatgpt.com)
- [WG21 - P0288R9: move_only_function](https://www.open-std.org/JTC1/SC22/WG21/docs/papers/2021/p0288r9.html?utm_source=chatgpt.com)
- [cppreference - std::function](https://en.cppreference.com/w/cpp/utility/functional/function?utm_source=chatgpt.com)
- [cppreference - std::function_ref](https://en.cppreference.com/w/cpp/utility/functional/function_ref?utm_source=chatgpt.com)
- [cppreference - std::in_place_type](https://en.cppreference.com/w/cpp/utility/in_place?utm_source=chatgpt.com)
- [cppreference - Compiler Support for C++23](https://en.cppreference.com/w/cpp/compiler_support/23?utm_source=chatgpt.com)

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>