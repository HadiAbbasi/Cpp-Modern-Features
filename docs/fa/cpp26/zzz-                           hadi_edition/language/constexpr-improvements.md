<div align="center">

[🇺🇸 English](../../en/cpp26/constexpr-improvements.md) | [🇮🇷 فارسی](./constexpr-improvements.md)

</div>

---

# **بهبودهای constexpr در ++C26**

## **مقدمه**

قابلیت `constexpr` یکی از مهم‌ترین امکانات زبان ++C برای انتقال بخشی از محاسبات از Runtime به Compile Time است. این قابلیت از زمان معرفی در ++C11 به‌تدریج توسعه پیدا کرده و در نسخه‌های بعدی استاندارد، محدودیت‌های متعددی از آن حذف شده‌اند.

در ++C11، استفاده از `constexpr` عمدتاً به عبارت‌ها و توابع ساده محدود بود. با معرفی قابلیت‌هایی مانند `constexpr` loops، متغیرهای قابل‌تغییر در توابع `constexpr`، `constexpr` lambdas و Dynamic Allocation در Constant Evaluation، امکان نوشتن برنامه‌های پیچیده‌تری در زمان کامپایل فراهم شد.

با این حال، پیش از ++C26 هنوز برخی از قابلیت‌های بنیادی زبان، از جمله موارد زیر، در Constant Evaluation محدودیت داشتند:

- تبدیل برخی انواع Pointer، به‌خصوص تبدیل از `void*` به Pointer نوع‌دار.
- ایجاد Object در Storage از پیش تخصیص‌یافته با Placement `new`.
- پرتاب و مدیریت Exception در زمان کامپایل.
- استفاده از طیف گسترده‌ای از توابع ریاضی و قابلیت‌های Standard Library در Constant Evaluation.
- اجرای برخی الگوریتم‌های مدیریت حافظه و عملیات مرتبط با Object Lifetime در زمان کامپایل.

استاندارد ++C26 مجموعه‌ای از این محدودیت‌ها را برطرف می‌کند و امکان استفاده از الگوهای برنامه‌نویسی نزدیک‌تری به Runtime C++ را در Constant Evaluation فراهم می‌سازد.

نکته مهم این است که `constexpr` به معنای اجرای اجباری یک تابع در زمان کامپایل نیست. این کلمه مشخص می‌کند که یک تابع یا متغیر می‌تواند در شرایط مشخصی در Constant Evaluation استفاده شود؛ اما محل ارزیابی همچنان به Context و الزامات استاندارد بستگی دارد.

در این مستند، تغییرات مهم مرتبط با `constexpr` در ++C26، نحوه تعامل آن‌ها با Object Lifetime، Polymorphism و Standard Library و همچنین محدودیت‌های باقی‌مانده بررسی می‌شوند.

## **مبانی Constant Evaluation**

### **مفهوم Constant Expression**

در ++C، یک Expression زمانی Constant Expression محسوب می‌شود که ارزیابی آن مطابق محدودیت‌های استاندارد انجام شود و نتیجه آن برای Context موردنظر قابل استفاده در زمان کامپایل باشد.

برای مثال:

```cpp
constexpr int square(int value) {
    return value * value;
}

static_assert(square(5) == 25);
```

در این مثال، عبارت `square(5)` در زمان کامپایل ارزیابی می‌شود؛ زیرا تابع قابلیت Constant Evaluation دارد و عملیات داخل آن نیز مجاز هستند.

اما وجود کلمه `constexpr` به‌تنهایی تضمین نمی‌کند که هر فراخوانی تابع در زمان کامپایل انجام شود:

```cpp
constexpr int square(int value) {
    return value * value;
}

int main() {
    int value = 10;
    int result = square(value);
}
```

در این مثال، فراخوانی تابع می‌تواند در Runtime انجام شود؛ زیرا مقدار ورودی از یک متغیر Runtime دریافت شده است.

### **تفاوت Constant Evaluation و Constant Initialization**

این دو مفهوم ارتباط نزدیکی دارند، اما یکسان نیستند.

- **Constant Evaluation:** فرایند ارزیابی یک Expression در زمان کامپایل است.
- **Constant Initialization:** فرایند مقداردهی اولیه یک متغیر به‌صورت Constant Initialization مطابق قواعد استاندارد است.

برای مثال:

```cpp
constexpr int value = 42;

constinit int global_value = 100;
```

متغیر `value` هم باید Constant Expression داشته باشد و هم Immutable است.

در مقابل، `constinit` که از ++C20 معرفی شده، تضمین می‌کند متغیر دارای Static یا Thread Storage Duration به‌صورت Static Initialization مقداردهی شود؛ اما الزاماً آن را `const` یا قابل استفاده در Constant Expression نمی‌کند.

### **سیر تکامل constexpr در استانداردهای مختلف**

| استاندارد | تغییرات مهم                                                                                                                   |
| --------- | ----------------------------------------------------------------------------------------------------------------------------- |
| ++C11     | معرفی `constexpr` برای متغیرها و توابع با محدودیت‌های قابل‌توجه                                                               |
| ++C14     | پشتیبانی از Local Variables، حلقه‌ها و دستورات شرطی در `constexpr` functions                                                  |
| ++C17     | پشتیبانی از `constexpr` lambdas و گسترش امکانات مرتبط                                                                         |
| ++C20     | Dynamic Allocation، `constexpr` containers، `constexpr` destructors و گسترش قابلیت‌های Constant Evaluation                    |
| ++C23     | توسعه توابع ریاضی `constexpr` از طریق P0533R9 و گسترش امکانات کتابخانه                                                        |
| ++C26     | پشتیبانی از Placement `new`، تبدیل محدود از `void*`، Exception Handling در Constant Evaluation و توسعه بیشتر Standard Library |

نکته مهم این است که بسیاری از تغییرات ++C26 ادامه طبیعی زیرساخت‌هایی هستند که در ++C20 ایجاد شدند. به همین دلیل، درک Object Lifetime و Dynamic Allocation در ++C20 برای استفاده صحیح از قابلیت‌های جدید ضروری است.

## **توسعه قابلیت‌های زبان در ++C26**

### **تبدیل constexpr از void\***

یکی از محدودیت‌های مهم Constant Evaluation در نسخه‌های قبلی ++C، تبدیل Pointer از `void*` به Pointer نوع‌دار بود.

در برنامه‌نویسی Runtime، تبدیل `void*` به نوع موردنظر با استفاده از `static_cast` امکان‌پذیر است:

```cpp
int value = 42;

void* raw = &value;

int* ptr = static_cast<int*>(raw);
```

اما پیش از ++C26، چنین تبدیلی در Constant Evaluation مجاز نبود. این محدودیت به‌خصوص برای پیاده‌سازی Type Erasure و ساختارهای Generic که اطلاعات نوع را به‌صورت غیرمستقیم نگهداری می‌کنند، مشکل ایجاد می‌کرد.

#### **معرفی P2738R1**

پیشنهاد [P2738R1 – constexpr cast from void\*: towards constexpr type-erasure](https://wg21.org/mailing/2023-02/p2738r1/?utm_source=chatgpt.com) این محدودیت را با مجاز کردن نوع مشخصی از تبدیل `void*` در Constant Evaluation برطرف می‌کند.

قاعده اصلی این است که Pointer مقصد باید به نوع واقعی Object اشاره کند.

برای مثال:

```cpp
constexpr bool test_void_cast() {
    int value = 42;

    void* raw = &value;

    int* ptr = static_cast<int*>(raw);

    return *ptr == 42;
}

static_assert(test_void_cast());
```

در این مثال، تبدیل از `void*` به `int*` مجاز است؛ زیرا Object واقعی در محل اشاره‌شده از نوع `int` است.

#### **محدودیت تبدیل به Base Class**

این قابلیت به معنای مجاز شدن هر نوع تبدیل از `void*` نیست.

به‌طور مشخص، تبدیل به Base Class یا نوعی متفاوت از نوع واقعی Object از طریق این استثنا مجاز نمی‌شود.

برای مثال:

```cpp
struct Base {
    int value;
};

struct Derived : Base {
    int extra;
};

constexpr bool test_invalid_cast() {
    Derived object{};

    void* raw = &object;

    Base* ptr = static_cast<Base*>(raw);

    return ptr->value == 0;
}
```

این تبدیل در Constant Evaluation به‌واسطه قابلیت P2738R1 مجاز نیست؛ زیرا Pointer اولیه به Object از نوع `Derived` اشاره می‌کند، نه Object مستقلی از نوع `Base`.

البته تبدیل مستقیم از `Derived*` به `Base*` در Constant Evaluation، در شرایط مجاز، امکان‌پذیر است:

```cpp
constexpr bool test_base_cast() {
    Derived object{};

    Base* ptr = &object;

    return ptr->value == 0;
}

static_assert(test_base_cast());
```

دلیل این محدودیت، تفاوت آدرس Object کامل و Subobject مربوط به Base Class است. تبدیل مستقیم از `void*` به Base Class نمی‌تواند در همه شرایط معادل تبدیل از Derived Pointer به Base Pointer باشد.

#### **کاربردهای عملی**

مهم‌ترین کاربردهای این قابلیت عبارت‌اند از:

- پیاده‌سازی Type Erasure در زمان کامپایل.
- ساخت Generic Containers با Storage مشترک.
- پیاده‌سازی Callback و Callable Wrappers.
- مدیریت Objectهایی که نوع آن‌ها از طریق Metadata مشخص می‌شود.
- توسعه قابلیت‌های `std::shared_ptr` و ساختارهای مشابه.

نکته طراحی این است که `void*` همچنان نباید به‌عنوان راهی برای دور زدن Type Safety استفاده شود. قابلیت جدید فقط اطلاعات نوعی را که واقعاً با Object سازگار است، قابل بازیابی می‌کند.

### **ایجاد Object با constexpr Placement new**

یکی از مهم‌ترین تغییرات ++C26، پشتیبانی از Placement `new` در Constant Evaluation است.

برای درک اهمیت این تغییر باید تفاوت میان تخصیص Storage و ایجاد Object را در ++C در نظر گرفت.

در ++C، تخصیص حافظه الزاماً به معنای شروع Lifetime یک Object نیست. ممکن است Storage در اختیار داشته باشیم، اما Object موردنظر هنوز در آن Storage ساخته نشده باشد.

پیش از ++C26، برای ایجاد Object در Storage موجود در Constant Evaluation عمدتاً باید از `std::construct_at` استفاده می‌کردیم.

#### **معرفی P2747R2**

پیشنهاد [P2747R2 – constexpr placement new](https://www.open-std.org/JTC1/SC22/WG21/docs/papers/2024/p2747r2.html?utm_source=chatgpt.com) امکان استفاده از Placement `new` را در Constant Evaluation فراهم می‌کند.

در نسخه‌های قبلی، این کد در Runtime کاملاً معتبر بود:

```cpp
#include <memory>
#include <new>

struct Widget {
    int value;

    constexpr Widget(int v) : value(v) {}
};

void construct_widget(void* storage) {
    ::new (storage) Widget(42);
}
```

اما فراخوانی Placement `new` در Constant Evaluation با محدودیت مواجه بود.

با تغییر جدید می‌توان از این الگو در توابع `constexpr` استفاده کرد:

```cpp
#include <memory>
#include <new>

struct Widget {
    int value;

    constexpr Widget(int v) : value(v) {}
};

constexpr int test_placement_new() {
    alignas(Widget) std::byte storage[sizeof(Widget)];

    Widget* object = ::new (storage) Widget(42);

    int result = object->value;

    std::destroy_at(object);

    return result;
}

static_assert(test_placement_new() == 42);
```

در این مثال:

- ابتدا Storage مناسب برای `Widget` ایجاد می‌شود.
- سپس Placement `new`، Object را در همان Storage می‌سازد.
- مقدار Object خوانده می‌شود.
- در پایان Lifetime آن با `std::destroy_at` خاتمه پیدا می‌کند.

#### **تفاوت Placement new و std::construct_at**

تابع `std::construct_at` که از ++C20 قابلیت `constexpr` دریافت کرده است، برای بسیاری از عملیات Construction مناسب است؛ اما جایگزین کاملی برای Placement `new` نیست.

مهم‌ترین تفاوت‌ها عبارت‌اند از:

| قابلیت                    | `std::construct_at`   | Placement `new`        |
| ------------------------- | --------------------- | ---------------------- |
| Value Initialization      | پشتیبانی              | پشتیبانی               |
| Direct Initialization     | پشتیبانی              | پشتیبانی               |
| Default Initialization    | محدودیت دارد          | پشتیبانی               |
| List Initialization       | محدودیت دارد          | پشتیبانی               |
| Designated Initialization | پشتیبانی مستقیم ندارد | پشتیبانی               |
| Array Construction        | محدودیت‌های خاص       | پشتیبانی با قواعد مشخص |
| Constant Evaluation       | از ++C20              | از ++C26               |

برای مثال، Default Initialization در Placement `new` به شکل زیر انجام می‌شود:

```cpp
struct Data {
    int value;

    constexpr Data() : value(42) {}
};

constexpr int test_default_initialization() {
    alignas(Data) std::byte storage[sizeof(Data)];

    Data* object = ::new (storage) Data;

    int result = object->value;

    std::destroy_at(object);

    return result;
}

static_assert(test_default_initialization() == 42);
```

توجه کنید که عبارت `Data` در انتهای New Expression بدون پرانتز یا آکولاد آمده است؛ بنابراین Default Initialization انجام می‌شود.

#### **پشتیبانی از Array Construction**

یکی از مزیت‌های مهم Placement `new` نسبت به `std::construct_at`، امکان Construction آرایه‌ها است.

```cpp
#include <memory>
#include <new>

constexpr int test_array_construction() {
    int* storage = std::allocator<int>{}.allocate(3);

    int* values = ::new (storage) int[3]{10, 20, 30};

    int result = values[0] + values[1] + values[2];

    std::destroy_n(values, 3);

    std::allocator<int>{}.deallocate(storage, 3);

    return result;
}

static_assert(test_array_construction() == 60);
```

در این مثال، Storage توسط `std::allocator` تخصیص پیدا می‌کند و Placement `new` آرایه را در آن ایجاد می‌کند.

نکته مهم این است که تعداد عناصر آرایه باید با شرایط Storage و قواعد New Expression سازگار باشد. Placement `new` به معنای مجاز شدن ساخت هر اندازه آرایه در هر بخش دلخواه از Storage نیست.

#### **نقش Placement new در پیاده‌سازی Containerها**

بسیاری از Containerهای استاندارد، به‌خصوص Containerهایی که از Node Allocation استفاده می‌کنند، باید بتوانند Storage را تخصیص دهند و Object را در آن بسازند.

برای مثال، پیاده‌سازی یک Node ساده می‌تواند به این شکل باشد:

```cpp
#include <memory>
#include <new>

struct Node {
    int value;
    Node* next;

    constexpr Node(int v, Node* n)
        : value(v), next(n) {}
};

constexpr int test_node() {
    alignas(Node) std::byte storage[sizeof(Node)];

    Node* node = ::new (storage) Node(42, nullptr);

    int result = node->value;

    std::destroy_at(node);

    return result;
}

static_assert(test_node() == 42);
```

این الگو در پیاده‌سازی موارد زیر اهمیت زیادی دارد:

- `std::list`
- `std::forward_list`
- `std::map`
- `std::set`
- Hash Containers
- Memory Pools
- Custom Allocators

البته استفاده از Placement `new` نیازمند رعایت دقیق Alignment، Object Lifetime و قواعد Storage است.

### **مدیریت Exception در Constant Evaluation**

یکی از محدودیت‌های مهم Constant Evaluation پیش از ++C26، عدم امکان استفاده از `throw` و `try/catch` به‌عنوان مکانیزم واقعی Exception Handling در زمان کامپایل بود.

این محدودیت باعث می‌شد توسعه‌دهندگان برای مدیریت خطا در توابع `constexpr` از الگوهای جایگزین استفاده کنند.

برای مثال:

```cpp
constexpr int divide(int a, int b) {
    if (b == 0) {
        return -1;
    }

    return a / b;
}
```

در این روش، مقدار `-1` به‌عنوان نشانه خطا استفاده شده است. این طراحی همیشه مناسب نیست؛ زیرا ممکن است مقدار خطا با یک نتیجه معتبر تداخل داشته باشد.

#### **معرفی P3068R6**

پیشنهاد [P3068R6 – Allowing exception throwing in constant-evaluation](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3068r6.html?utm_source=chatgpt.com) امکان پرتاب و مدیریت Exception را در Constant Evaluation فراهم می‌کند.

نمونه زیر نحوه استفاده از این قابلیت را نشان می‌دهد:

```cpp
#include <stdexcept>

constexpr int divide(int a, int b) {
    if (b == 0) {
        throw std::invalid_argument("division by zero");
    }

    return a / b;
}

constexpr int test_division() {
    try {
        return divide(10, 2);
    } catch (const std::invalid_argument&) {
        return 0;
    }
}

static_assert(test_division() == 5);
```

در این مثال، مسیر موفق بدون پرتاب Exception اجرا می‌شود و نتیجه به‌صورت Constant Expression قابل استفاده است.

اما اگر بخواهیم Exception واقعاً پرتاب شود، باید آن را در همان Constant Evaluation مدیریت کنیم:

```cpp
#include <stdexcept>

constexpr bool test_exception() {
    try {
        throw std::runtime_error("failure");
    } catch (const std::runtime_error&) {
        return true;
    }

    return false;
}

static_assert(test_exception());
```

این مثال نشان می‌دهد که Exception Handling دیگر محدود به Runtime نیست.

#### **محدودیت Lifetime مربوط به Exception**

پشتیبانی از Exception در Constant Evaluation به معنای امکان نگهداری Exception برای استفاده در Runtime نیست.

Object مربوط به Exception و کپی‌های ضمنی آن باید در همان Constant Evaluation از بین بروند.

برای مثال، این الگو مجاز نیست:

```cpp
#include <stdexcept>

constexpr int invalid_example() {
    throw std::runtime_error("failure");
}

// This cannot be used as a constant expression.
constexpr int value = invalid_example();
```

زیرا Exception از Constant Evaluation خارج می‌شود و در همان ارزیابی مدیریت نمی‌شود.

همچنین ذخیره یک `std::exception_ptr` حاصل از Exception زمان کامپایل در یک متغیر `constexpr` مجاز نیست.

#### **تفاوت Exception و Undefined Behavior**

یکی از نکات بسیار مهم P3068R6 این است که Exception Handling، قواعد Undefined Behavior را تغییر نمی‌دهد.

برای مثال:

```cpp
constexpr int read_pointer(const int* ptr) {
    return *ptr;
}

constexpr int test_invalid_operation() {
    try {
        return read_pointer(nullptr);
    } catch (...) {
        return 0;
    }
}
```

این کد را نمی‌توان با استفاده از `catch` به یک Constant Expression معتبر تبدیل کرد.

علت این است که Dereferencing یک Null Pointer، Undefined Behavior است و الزاماً Exception پرتاب نمی‌کند.

بنابراین:

- Exception قابل پرتاب و مدیریت است.
- Undefined Behavior با `try/catch` قابل بازیابی نیست.
- محدودیت‌های Core Constant Expression همچنان برقرار هستند.
- خطاهای ارزیابی ثابت همچنان می‌توانند باعث رد برنامه شوند.

#### **ارتباط با Standard Library**

پشتیبانی از Exception در سطح زبان کافی نیست؛ Standard Library نیز باید APIهای مرتبط را برای Constant Evaluation آماده کند.

در این زمینه، P3068R6 تغییراتی را برای کلاس‌ها و توابع مرتبط با Exception در نظر می‌گیرد؛ از جمله:

- `std::exception`
- `std::bad_exception`
- `std::exception_ptr`
- `std::current_exception`
- `std::rethrow_exception`
- `std::make_exception_ptr`
- `std::nested_exception`

این توسعه امکان استفاده از Error Handling استاندارد را در کدهای قابل ارزیابی در زمان کامپایل فراهم می‌کند.

### **توسعه constexpr در Standard Library**

یکی از اهداف اصلی توسعه `constexpr` این است که کدهای Runtime و Compile Time تا حد ممکن از یک پیاده‌سازی مشترک استفاده کنند.

در نسخه‌های قدیمی‌تر، بسیاری از عملیات کتابخانه استاندارد فقط در Runtime قابل استفاده بودند. این موضوع باعث ایجاد نسخه‌های جداگانه برای الگوریتم‌های Compile Time و Runtime می‌شد.

در ++C26، تعداد زیادی از این محدودیت‌ها کاهش پیدا کرده‌اند.

## **مدیریت Object Construction و Lifetime**

### **تفاوت Storage و Object**

در ++C، Storage و Object دو مفهوم مستقل هستند.

Storage به فضای حافظه‌ای اشاره دارد که امکان قرار گرفتن Object در آن وجود دارد؛ اما Object تنها زمانی وجود دارد که Lifetime آن طبق قواعد زبان آغاز شده باشد.

برای مثال:

```cpp
#include <cstddef>
#include <new>

struct Item {
    int value;

    constexpr Item(int v) : value(v) {}
};

constexpr int test_storage() {
    alignas(Item) std::byte storage[sizeof(Item)];

    Item* object = ::new (storage) Item(100);

    int result = object->value;

    std::destroy_at(object);

    return result;
}

static_assert(test_storage() == 100);
```

در این مثال، آرایه `storage` فضای حافظه موردنیاز را فراهم می‌کند؛ اما Object از نوع `Item` با اجرای Placement `new` ساخته می‌شود.

این تفکیک برای پیاده‌سازی Custom Allocatorها، Memory Poolها و Containerهای استاندارد اهمیت زیادی دارد.

### **قواعد آغاز Object Lifetime**

قواعد Object Lifetime در Constant Evaluation همچنان اهمیت اساسی دارند.

در ++C20، `std::construct_at` امکان Construction برخی Objectها را در Storage موجود فراهم کرد.

در ++C26، Placement `new` این قابلیت را عمومی‌تر می‌کند.

با این حال، همه روش‌های Implicit Object Creation در Constant Evaluation مجاز نیستند.

برای مثال، ایجاد خودکار Objectهای ضمنی با استفاده از عملیات مرتبط با آرایه‌های `unsigned char` و `std::byte` نباید با رفتار Runtime اشتباه گرفته شود.

در Constant Evaluation، قواعد مربوط به Implicit Object Creation محدودتر هستند و برای شروع Lifetime باید از عملیات مجاز و مشخص استفاده کرد.

### **مدیریت Destruction و پایان Lifetime**

شروع Lifetime تنها بخشی از مدیریت Object است.

در بسیاری از سناریوهای Constant Evaluation، Objectهایی که ساخته می‌شوند باید قبل از پایان ارزیابی نابود شوند.

برای مثال:

```cpp
#include <memory>
#include <new>

struct Resource {
    int value;

    constexpr Resource(int v) : value(v) {}

    constexpr ~Resource() = default;
};

constexpr int calculate() {
    alignas(Resource) std::byte storage[sizeof(Resource)];

    Resource* resource = ::new (storage) Resource(50);

    int result = resource->value;

    std::destroy_at(resource);

    return result;
}

static_assert(calculate() == 50);
```

در این مثال، Destructor به‌صورت صریح فراخوانی می‌شود.

در کد واقعی، بهتر است مدیریت Lifetime تا حد ممکن با RAII انجام شود تا در صورت خروج زودهنگام از Scope یا بروز Exception، Cleanup به‌درستی انجام شود.

### **تعامل Union با Constant Evaluation**

Unionها در پیاده‌سازی Storage مشترک و Variant-like Structures نقش مهمی دارند.

در ++C، اعضای Union از Storage مشترک استفاده می‌کنند و در هر لحظه Lifetime عضو فعال اهمیت دارد.

در Constant Evaluation نیز تغییر عضو فعال باید مطابق قواعد Object Lifetime انجام شود.

برای مثال:

```cpp
#include <new>

union Value {
    int integer;
    double floating;

    constexpr Value() : integer(0) {}

    constexpr ~Value() {}
};

constexpr int test_union() {
    Value value;

    value.integer = 42;

    value.floating = 3.5;

    value.integer = 100;

    return value.integer;
}

static_assert(test_union() == 100);
```

این مثال از نوعی Union با اعضای Scalar استفاده می‌کند که مدیریت Lifetime آن‌ها ساده است.

در Unionهای دارای اعضای غیر Trivial، باید به‌طور خاص به Construction و Destruction عضو فعال توجه کرد.

برای مثال، اگر عضو فعال دارای Destructor غیر Trivial باشد، تغییر مستقیم عضو فعال بدون رعایت قواعد Lifetime می‌تواند نامعتبر باشد.

استفاده از Placement `new` و عملیات مناسب Construction و Destruction، امکان پیاده‌سازی چنین ساختارهایی را در Constant Evaluation فراهم می‌کند.

### **تعامل Allocation و Placement Construction**

از ++C20، Dynamic Allocation در Constant Evaluation امکان‌پذیر شده است؛ اما Allocation و Construction دو عملیات جداگانه هستند.

برای مثال:

```cpp
#include <memory>
#include <new>

struct Record {
    int id;

    constexpr Record(int value) : id(value) {}
};

constexpr int test_allocation() {
    std::allocator<Record> allocator;

    Record* storage = allocator.allocate(1);

    Record* object = ::new (storage) Record(42);

    int result = object->id;

    std::destroy_at(object);

    allocator.deallocate(storage, 1);

    return result;
}

static_assert(test_allocation() == 42);
```

در این مثال:

- `allocate`، Storage را فراهم می‌کند.
- Placement `new`، Object را ایجاد می‌کند.
- `std::destroy_at`، Lifetime مربوط به Object را خاتمه می‌دهد.
- `deallocate`، Storage را آزاد می‌کند.

این الگو یکی از پایه‌های اصلی پیاده‌سازی Containerهای Dynamic در Constant Evaluation است.

**نکته مهم:** حافظه‌ای که در Constant Evaluation تخصیص پیدا می‌کند، نمی‌تواند به‌صورت Allocation باقی‌مانده از Compile Time به Runtime منتقل شود. Allocation باید طبق قواعد Constant Evaluation آزاد شود.

## **رفتار Virtual و Polymorphic در Constant Evaluation**

### **پشتیبانی از Virtual Functions**

یکی از تصورات اشتباه درباره `constexpr` این است که Virtual Functionها الزاماً در زمان کامپایل قابل استفاده نیستند.

در ++C20 محدودیت قدیمی مربوط به تعریف `constexpr` برای Virtual Functionها حذف شد.

بنابراین، یک Virtual Function می‌تواند `constexpr` باشد و در Constant Evaluation فراخوانی شود.

برای مثال:

```cpp
struct Base {
    constexpr virtual int get_value() const {
        return 10;
    }

    constexpr virtual ~Base() = default;
};

struct Derived : Base {
    constexpr int get_value() const override {
        return 42;
    }
};

constexpr int test_virtual_dispatch() {
    Derived object;

    const Base& base = object;

    return base.get_value();
}

static_assert(test_virtual_dispatch() == 42);
```

در این مثال، فراخوانی Virtual Function از طریق Reference به Base Class انجام می‌شود؛ اما Dynamic Type واقعی Object از ابتدا مشخص است.

به همین دلیل، Constant Evaluator می‌تواند Dispatch مناسب را انجام دهد.

### **محدودیت Dynamic Dispatch**

پشتیبانی از Virtual Function به این معنا نیست که تمام سناریوهای Runtime Polymorphism در Constant Evaluation مجاز هستند.

یکی از محدودیت‌های مهم، Dynamic Type نامشخص است.

برای مثال، اگر یک Reference یا Pointer به Objectی اشاره کند که Dynamic Type آن در Constant Evaluation قابل تعیین نباشد، برخی عملیات Virtual Dispatch، `dynamic_cast` و `typeid` نمی‌توانند به‌عنوان Constant Expression ارزیابی شوند.

این محدودیت به مفهوم `constexpr-unknown` در استاندارد مربوط است.

بنابراین، برای استفاده از Polymorphism در زمان کامپایل بهتر است:

- Dynamic Type در مسیر ارزیابی مشخص باشد.
- Lifetime تمام Objectهای مرتبط معتبر باشد.
- Virtual Functionهای مورد استفاده قابلیت Constant Evaluation داشته باشند.
- هیچ عملیات ممنوعی در مسیر فراخوانی انجام نشود.

### **بررسی Virtual Inheritance**

Virtual Inheritance و Virtual Function دو قابلیت متفاوت در ++C هستند.

در Virtual Inheritance، یک Base Class مجازی برای جلوگیری از تکرار Subobject مشترک در Diamond Inheritance استفاده می‌شود.

این قابلیت را نباید با Virtual Dispatch یکسان دانست.

برای مثال:

```cpp
struct Base {
    int value;

    constexpr Base(int v) : value(v) {}
};

struct Left : virtual Base {
    constexpr Left() : Base(10) {}
};

struct Right : virtual Base {
    constexpr Right() : Base(10) {}
};

struct Final : Left, Right {
    constexpr Final() : Base(42), Left(), Right() {}
};

constexpr int test_virtual_inheritance() {
    Final object;

    return object.value;
}

static_assert(test_virtual_inheritance() == 42);
```

در این مثال، `Base` به‌صورت Virtual Base استفاده شده است و Construction آن باید توسط Most Derived Class انجام شود.

نکته مهم این است که قابلیت‌های `constexpr` مربوط به Virtual Functions را نباید به‌عنوان یک مجوز کلی برای تمام سناریوهای Virtual Inheritance در Constant Evaluation تفسیر کرد.

هر عملیات باید با توجه به قواعد Constant Expression و محدودیت‌های Object Construction بررسی شود.

### **ارتباط Polymorphism با Type Erasure**

یکی از کاربردهای مهم P2738R1، امکان پیاده‌سازی Type Erasure در Constant Evaluation است.

Type Erasure معمولاً از یک Pointer عمومی مانند `void*` برای نگهداری Objectهای مختلف استفاده می‌کند و اطلاعات نوع را در قالب دیگری حفظ می‌کند.

با فراهم شدن تبدیل محدود از `void*` به Pointer نوع واقعی، پیاده‌سازی برخی Callable Wrapperها و Polymorphic Containers در زمان کامپایل ساده‌تر می‌شود.

این موضوع می‌تواند در طراحی Libraryهایی که از یک API مشترک برای Compile Time و Runtime استفاده می‌کنند، اهمیت زیادی داشته باشد.

## **توسعه قابلیت‌های constexpr در Standard Library**

### **پشتیبانی ریاضی در cmath و complex**

یکی از محدودیت‌های قدیمی Constant Evaluation، عدم امکان استفاده از بسیاری از توابع ریاضی استاندارد در زمان کامپایل بود.

در ++C23، پیشنهاد P0533R9 تعدادی از توابع ریاضی را `constexpr` کرد.

اما این توسعه محدودیت‌هایی داشت و بیشتر بر توابعی تمرکز می‌کرد که از نظر پیچیدگی و قابلیت ارزیابی، به عملیات حسابی پایه نزدیک بودند.

#### **معرفی P1383R2**

پیشنهاد [P1383R2 – More constexpr for cmath and complex](https://wg21.org/mailing/2023-07/p1383r2/?utm_source=chatgpt.com) این محدودیت را کاهش می‌دهد و تعداد بیشتری از توابع ریاضی را برای Constant Evaluation قابل استفاده می‌کند.

این پیشنهاد به‌خصوص برای توابعی که در محاسبات علمی، هندسی و پردازش سیگنال استفاده می‌شوند، اهمیت دارد.

از جمله خانواده‌های مهم توابع عبارت‌اند از:

- توابع مثلثاتی مانند `std::sin` و `std::cos`.
- توابع معکوس مثلثاتی مانند `std::asin` و `std::atan`.
- توابع Hyperbolic مانند `std::sinh` و `std::cosh`.
- توابع Exponential و Logarithmic مانند `std::exp` و `std::log`.
- توابع Power مانند `std::pow`.
- برخی توابع مرتبط با Rounding و Remainder.
- توابع مرتبط با `std::complex`.

برای مثال:

```cpp
#include <cmath>

constexpr double calculate_geometry() {
    constexpr double pi = 3.14159265358979323846;

    double radius = 5.0;

    return pi * std::pow(radius, 2);
}

static_assert(calculate_geometry() > 78.5);
```

در نسخه‌های قبلی، استفاده از برخی توابع ریاضی در Constant Expression مجاز نبود؛ اما با توسعه `constexpr` در ++C26، این دسته از محاسبات گسترده‌تر می‌شوند.

#### **استفاده از std::complex**

کلاس `std::complex` برای محاسبات اعداد مختلط استفاده می‌شود.

پشتیبانی گسترده‌تر `constexpr` از این کلاس، امکان انجام برخی محاسبات مختلط در زمان کامپایل را فراهم می‌کند.

```cpp
#include <complex>

constexpr double calculate_complex() {
    constexpr std::complex<double> a{3.0, 4.0};
    constexpr std::complex<double> b{1.0, 2.0};

    auto result = a * b;

    return result.real();
}

static_assert(calculate_complex() == -5.0);
```

این قابلیت برای موارد زیر مفید است:

- محاسبات مهندسی.
- پردازش سیگنال.
- الگوریتم‌های ریاضی.
- محاسبات مربوط به Fourier Transform.
- تولید ثابت‌های محاسباتی در زمان کامپایل.

نکته مهم این است که `constexpr` شدن یک تابع ریاضی، تضمین‌کننده نتیجه Bitwise یکسان روی تمام Compilerها و معماری‌ها نیست. تفاوت‌های Floating-Point، پیاده‌سازی توابع ریاضی و قواعد استاندارد همچنان باید در نظر گرفته شوند.

### **توسعه constexpr برای Containers و Adaptors**

یکی از بزرگ‌ترین توسعه‌های Standard Library در ++C26، گسترش قابلیت `constexpr` برای Containers و Adaptors است.

در ++C20، `std::vector` و `std::string` قابلیت استفاده در Constant Evaluation را دریافت کردند.

اما بسیاری از Containerهای دیگر هنوز محدودیت داشتند.

#### **معرفی P3372R3**

پیشنهاد [P3372R3 – constexpr containers and adaptors](https://open-std.org/JTC1/SC22/WG21/docs/papers/2025/p3372r3.html?utm_source=chatgpt.com) با هدف گسترش `constexpr` به طیف گسترده‌ای از Containerها و Adaptors ارائه شده است.

این پیشنهاد موارد زیر را در بر می‌گیرد:

| نوع                   | قابلیت                          |
| --------------------- | ------------------------------- |
| `std::deque`          | پشتیبانی از Constant Evaluation |
| `std::list`           | پشتیبانی از Constant Evaluation |
| `std::forward_list`   | پشتیبانی از Constant Evaluation |
| `std::map`            | پشتیبانی از Constant Evaluation |
| `std::multimap`       | پشتیبانی از Constant Evaluation |
| `std::set`            | پشتیبانی از Constant Evaluation |
| `std::multiset`       | پشتیبانی از Constant Evaluation |
| `std::unordered_map`  | پشتیبانی با Hash Function مناسب |
| `std::unordered_set`  | پشتیبانی با Hash Function مناسب |
| `std::queue`          | پشتیبانی از Constant Evaluation |
| `std::stack`          | پشتیبانی از Constant Evaluation |
| `std::priority_queue` | پشتیبانی از Constant Evaluation |
| `std::flat_map`       | پشتیبانی از Constant Evaluation |
| `std::flat_set`       | پشتیبانی از Constant Evaluation |
| `std::flat_multimap`  | پشتیبانی از Constant Evaluation |
| `std::flat_multiset`  | پشتیبانی از Constant Evaluation |

برخی Containerها مانند `std::array`، `std::vector`، `std::span` و `std::string` از قبل قابلیت‌های `constexpr` داشتند و موضوع اصلی این پیشنهاد، گسترش این پشتیبانی به سایر انواع بود.

همچنین `std::hive` در محدوده این پیشنهاد قرار ندارد.

#### **مثال استفاده از std::map**

```cpp
#include <map>

constexpr int calculate_map() {
    std::map<int, int> values;

    values.emplace(1, 10);
    values.emplace(2, 20);
    values.emplace(3, 30);

    int result = 0;

    for (const auto& [key, value] : values) {
        result += key * value;
    }

    return result;
}

static_assert(calculate_map() == 140);
```

در این مثال، عملیات زیر در Constant Evaluation انجام می‌شوند:

- ایجاد `std::map`.
- تخصیص Nodeها.
- درج عناصر.
- پیمایش عناصر.
- محاسبه نتیجه.
- آزادسازی حافظه در پایان Scope.

این قابلیت امکان استفاده از Associative Containerها را در الگوریتم‌های Compile Time فراهم می‌کند.

#### **مثال استفاده از std::deque**

```cpp
#include <deque>

constexpr int calculate_deque() {
    std::deque<int> values;

    values.push_back(10);
    values.push_front(20);
    values.push_back(30);

    return values.front() + values.back();
}

static_assert(calculate_deque() == 50);
```

در نسخه‌های قبلی، چنین الگویی برای برخی Containerها به‌دلیل محدودیت‌های Standard Library قابل استفاده نبود.

### **محدودیت std::hash**

یکی از نکات مهم P3372R3 این است که این پیشنهاد `std::hash` را به‌صورت عمومی `constexpr` نمی‌کند.

دلیل این موضوع به قرارداد Hash Function در استاندارد مربوط است.

نتیجه `std::hash` الزاماً نباید در اجرای مختلف برنامه یا در زمان‌های مختلف یکسان باشد. این آزادی می‌تواند برای استفاده از Hash Salt و مقابله با برخی حملات Hash Collision مفید باشد.

اما Constant Evaluation به نتیجه‌ای نیاز دارد که در همان ارزیابی قابل محاسبه باشد.

به همین دلیل، برای استفاده از برخی Unordered Containers در Constant Evaluation باید Hash Function مناسب و قابل ارزیابی در زمان کامپایل ارائه شود.

برای مثال:

```cpp
#include <cstddef>
#include <unordered_map>

struct IntHash {
    constexpr std::size_t operator()(int value) const noexcept {
        return static_cast<std::size_t>(value);
    }
};

constexpr int calculate_unordered_map() {
    std::unordered_map<int, int, IntHash> values;

    values.emplace(1, 10);
    values.emplace(2, 20);

    return values.at(1) + values.at(2);
}

static_assert(calculate_unordered_map() == 30);
```

این مثال از Hash Function سفارشی استفاده می‌کند که قابلیت Constant Evaluation دارد.

با این حال، پشتیبانی واقعی به پیاده‌سازی استاندارد کتابخانه و Compiler نیز وابسته است.

### **توسعه constexpr در Memory Algorithms**

الگوریتم‌های مدیریت حافظه، یکی از بخش‌های مهم Standard Library هستند که برای ساخت Object در Storage خام استفاده می‌شوند.

این الگوریتم‌ها در پیاده‌سازی Containerها و Custom Allocatorها کاربرد زیادی دارند.

#### **معرفی P3508R0**

پیشنهاد [P3508R0 – Wording for constexpr for specialized memory algorithms](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3508r0.html?utm_source=chatgpt.com) متن استاندارد مرتبط با `constexpr` شدن Specialized Memory Algorithms را به‌روزرسانی می‌کند.

این پیشنهاد در ادامه P2283R2 قرار دارد.

الگوریتم‌های مهم این خانواده شامل موارد زیر هستند:

- `std::uninitialized_copy`
- `std::uninitialized_copy_n`
- `std::uninitialized_move`
- `std::uninitialized_move_n`
- `std::uninitialized_fill`
- `std::uninitialized_fill_n`
- `std::destroy`
- `std::destroy_n`
- `std::destroy_at`

هدف این توسعه، امکان استفاده از الگوریتم‌های استاندارد Construction و Destruction در Constant Evaluation است.

نکته مهم در P3508R0 این است که با پذیرفته شدن Placement `new` در P2747R2، دیگر نیازی به محدود کردن پیاده‌سازی این الگوریتم‌ها به `std::construct_at` وجود ندارد.

این موضوع باعث می‌شود پیاده‌سازی استاندارد بتواند از قابلیت‌های کامل‌تر Placement `new` و مزایای Guaranteed Copy Elision استفاده کند.

#### **نمونه استفاده از uninitialized_copy**

```cpp
#include <algorithm>
#include <memory>
#include <new>

constexpr int test_uninitialized_copy() {
    int source[] = {10, 20, 30};

    std::allocator<int> allocator;

    int* destination = allocator.allocate(3);

    std::uninitialized_copy(
        source,
        source + 3,
        destination
    );

    int result = destination[0]
               + destination[1]
               + destination[2];

    std::destroy_n(destination, 3);

    allocator.deallocate(destination, 3);

    return result;
}

static_assert(test_uninitialized_copy() == 60);
```

در این مثال، Construction عناصر در حافظه تخصیص‌یافته به‌صورت Uninitialized انجام می‌شود.

نکته مهم این است که `std::uninitialized_copy` با `std::copy` تفاوت دارد:

- `std::copy` برای نوشتن در Objectهای موجود استفاده می‌شود.
- `std::uninitialized_copy` برای ایجاد Object در Storage مناسب استفاده می‌شود.

این تفاوت در مدیریت Object Lifetime بسیار مهم است.

### **پشتیبانی constexpr از Smart Pointerها**

Smart Pointerها یکی از مهم‌ترین ابزارهای مدیریت Ownership در ++C هستند.

پشتیبانی از `constexpr` برای Smart Pointerها امکان استفاده از مدل‌های استاندارد مدیریت حافظه را در Constant Evaluation فراهم می‌کند.

در ++C23، `std::unique_ptr` قابلیت‌های مهمی برای استفاده در Constant Evaluation دریافت کرد.

در ++C26، این قابلیت‌ها برای `std::shared_ptr` نیز توسعه پیدا می‌کنند.

#### **معرفی P3037R6**

پیشنهاد [P3037R6 – constexpr std::shared_ptr and friends](https://open-std.org/JTC1/SC22/WG21/docs/papers/2025/p3037r6.pdf?utm_source=chatgpt.com#page=3) امکان استفاده از `std::shared_ptr` و بخش‌های مرتبط از Smart Pointer Library را در Constant Evaluation فراهم می‌کند.

این پیشنهاد موارد زیر را در نظر می‌گیرد:

- Constructorهای `std::shared_ptr`.
- عملیات Copy و Move.
- مدیریت Reference Count.
- Custom Deleterها.
- عملیات مرتبط با `std::unique_ptr`.
- برخی عملیات مربوط به `std::weak_ptr`.
- پشتیبانی از Smart Pointer Adaptors.
- عملیات مقایسه‌ای مرتبط با Pointerها.

یکی از دلایل اهمیت این قابلیت، امکان استفاده از یک پیاده‌سازی مشترک برای مدیریت Ownership در Runtime و Compile Time است.

#### **مثال استفاده از shared_ptr**

```cpp
#include <memory>

constexpr int test_shared_ptr() {
    auto value = std::make_shared<int>(42);

    auto another = value;

    return *another + static_cast<int>(value.use_count());
}

static_assert(test_shared_ptr() == 44);
```

در این مثال، یک `shared_ptr` ساخته می‌شود و یک کپی از آن ایجاد می‌شود.

در نتیجه Reference Count برابر با دو خواهد بود و مقدار نهایی ۴۴ می‌شود.

البته استفاده از `std::shared_ptr` در Constant Evaluation به این معنا نیست که تمام عملیات مربوط به Shared Ownership در زمان کامپایل رفتار Runtime چندنخی را شبیه‌سازی می‌کنند.

Constant Evaluation به‌صورت تک‌نخی انجام می‌شود و عملیات Atomic موردنیاز برای Runtime باید متناسب با این تفاوت پیاده‌سازی شوند.

#### **تفاوت unique_ptr و shared_ptr در Compile Time**

| ویژگی               | `std::unique_ptr` | `std::shared_ptr`         |
| ------------------- | ----------------- | ------------------------- |
| مدل Ownership       | انحصاری           | اشتراکی                   |
| مدیریت Lifetime     | ساده‌تر           | وابسته به Reference Count |
| Dynamic Allocation  | پشتیبانی          | پشتیبانی                  |
| Custom Deleter      | پشتیبانی          | پشتیبانی                  |
| Constant Evaluation | از ++C23          | توسعه در ++C26            |
| هزینه مدیریت        | معمولاً کمتر      | معمولاً بیشتر             |

در طراحی Compile Time بهتر است تا زمانی که Shared Ownership واقعاً ضروری نیست، از `std::unique_ptr` استفاده شود.

این انتخاب هم از نظر سادگی و هم از نظر هزینه‌های مدیریت حافظه مناسب‌تر است.

### **پشتیبانی constexpr از Atomic**

یکی از توسعه‌های مهم دیگر در ++C26، افزایش پشتیبانی از `constexpr` در Atomic Facilities است.

کلاس‌های `std::atomic` و `std::atomic_ref` برای مدیریت عملیات Atomic و Synchronization در برنامه‌های چندنخی استفاده می‌شوند.

پیش از این توسعه، بسیاری از عملیات Atomic در Constant Evaluation قابل استفاده نبودند.

#### **معرفی P3309R3**

پیشنهاد [P3309R3 – constexpr atomic and atomic_ref](https://wg21.org/mailing/2024-12/p3309r3/?utm_source=chatgpt.com) بخش عمده‌ای از Member Functionهای `std::atomic` و `std::atomic_ref` را برای Constant Evaluation قابل استفاده می‌کند.

این تغییر شامل عملیات متداولی مانند موارد زیر است:

- `load`
- `store`
- `exchange`
- `compare_exchange_weak`
- `compare_exchange_strong`
- `fetch_add`
- `fetch_sub`
- `fetch_and`
- `fetch_or`
- `fetch_xor`

البته تمام عملیات Atomic لزوماً برای Constant Evaluation مناسب نیستند و عملیات وابسته به انتظار، Notification و تعامل واقعی بین Threadها محدودیت‌های خاص خود را دارند.

#### **مثال استفاده از Atomic در Constant Evaluation**

```cpp
#include <atomic>

constexpr int calculate_atomic() {
    std::atomic<int> counter{10};

    counter.fetch_add(5);

    return counter.load();
}

static_assert(calculate_atomic() == 15);
```

در این مثال، عملیات Atomic در Constant Evaluation انجام می‌شوند.

اما نکته بسیار مهم این است که این قابلیت به معنای اجرای واقعی Multi-threading در زمان کامپایل نیست.

Constant Evaluation به‌صورت تک‌نخی انجام می‌شود؛ بنابراین Atomic Operations در این Context برای استفاده مجدد از کد و حفظ سازگاری API اهمیت دارند، نه برای ایجاد Parallel Execution واقعی.

#### **کاربرد در طراحی Library**

این قابلیت برای طراحی Libraryهایی مفید است که می‌خواهند یک پیاده‌سازی مشترک برای Runtime و Compile Time داشته باشند.

برای مثال، یک الگوریتم می‌تواند از Atomic Counter برای پردازش عناصر استفاده کند و در Runtime از قابلیت‌های چندنخی بهره ببرد؛ اما در Constant Evaluation همان منطق به‌صورت ترتیبی اجرا شود.

این موضوع از نیاز به نگهداری دو نسخه جداگانه از الگوریتم جلوگیری می‌کند.

نکته دیگر این است که P3309R3 پشتیبانی از `std::atomic<std::shared_ptr<T>>` و `std::atomic<std::weak_ptr<T>>` را در محدوده اولیه خود قرار نمی‌دهد. این موضوع در پیشنهاد P3037R6 نیز به‌صورت جداگانه مورد توجه قرار گرفته است.

## **محدودیت‌ها و مرزهای Constant Evaluation**

با وجود توسعه گسترده `constexpr` در ++C26، Constant Evaluation همچنان محدودیت‌هایی دارد.

این محدودیت‌ها عمدتاً برای حفظ رفتار قابل‌پیش‌بینی برنامه، جلوگیری از وابستگی به محیط Runtime و امکان پیاده‌سازی Constant Evaluator در Compilerها ضروری هستند.

### **عملیات ممنوع در Constant Evaluation**

برخی عملیات همچنان نمی‌توانند در یک Core Constant Expression مورد استفاده قرار بگیرند.

مهم‌ترین موارد عبارت‌اند از:

| عملیات                                                 | وضعیت           |
| ------------------------------------------------------ | --------------- |
| Dereferencing یک Null Pointer                          | ممنوع           |
| اجرای Undefined Behavior                               | ممنوع           |
| دسترسی نامعتبر به حافظه                                | ممنوع           |
| استفاده از Pointer خارج از Lifetime                    | ممنوع           |
| استفاده از برخی متغیرهای Static و Thread-Local غیرمجاز | ممنوع           |
| فراخوانی تابعی که در Context موردنظر قابل ارزیابی نیست | ممنوع           |
| خروج Allocation از محدوده Constant Evaluation          | ممنوع           |
| نگهداری Exception Object برای Runtime                  | ممنوع           |
| استفاده از برخی عملیات وابسته به محیط Runtime          | ممنوع           |
| اجرای واقعی Thread و Synchronization در Compile Time   | امکان‌پذیر نیست |

نکته مهم این است که `constexpr` شدن یک API به معنای حذف تمام محدودیت‌های عملیات داخلی آن نیست.

برای مثال، اگر یک تابع `constexpr` در داخل خود تابعی غیرقابل ارزیابی در زمان کامپایل را فراخوانی کند، استفاده از آن تابع در Constant Evaluation همچنان نامعتبر خواهد بود.

### **محدودیت Dynamic Allocation**

از ++C20، Dynamic Allocation در Constant Evaluation مجاز شده است.

اما این Allocationها باید در همان Constant Evaluation مدیریت شوند.

برای مثال:

```cpp
#include <vector>

constexpr int calculate() {
    std::vector<int> values;

    values.push_back(10);
    values.push_back(20);

    return values[0] + values[1];
}

static_assert(calculate() == 30);
```

این کد معتبر است؛ زیرا حافظه موردنیاز `std::vector` در همان ارزیابی تخصیص داده شده و هنگام خروج از Scope آزاد می‌شود.

اما نمونه زیر معتبر نیست:

```cpp
#include <vector>

constexpr auto values = std::vector<int>{10, 20, 30};
```

دلیل این محدودیت آن است که Allocation مربوط به Container نمی‌تواند به‌صورت حافظه Dynamic تخصیص‌یافته در Constant Evaluation باقی بماند و به Runtime منتقل شود.

این محدودیت درباره Containerهای مختلف، از جمله `std::map` و `std::list` نیز اهمیت دارد.

بنابراین، باید میان این دو موضوع تفاوت قائل شد:

- استفاده از Container در محاسبه Compile Time.
- نگهداری یک Container دارای Dynamic Allocation به‌عنوان Constant Object قابل استفاده در Runtime.

این دو الزاماً یکسان نیستند.

### **محدودیت‌های Pointer و Address**

Pointerها در Constant Evaluation قابل استفاده هستند؛ اما همه عملیات Pointer در این Context مجاز نیستند.

برای مثال:

- مقایسه Pointerهایی که به Objectهای معتبر در یک Allocation اشاره می‌کنند، در شرایط مشخص امکان‌پذیر است.
- Dereferencing باید به Object زنده و معتبر اشاره کند.
- Pointer Arithmetic باید مطابق قواعد Array Object انجام شود.
- Pointerهای مربوط به حافظه تخصیص‌یافته در Constant Evaluation نمی‌توانند به‌عنوان Pointerهای قابل استفاده در Runtime باقی بمانند.

همچنین، نباید انتظار داشت Address یک Object در Compile Time با Address همان Object در Runtime یکسان باشد.

این موضوع یکی از دلایلی است که پیاده‌سازی `std::hash` و Pointer Ordering در Constant Evaluation پیچیدگی دارد.

### **محدودیت‌های Exception Handling**

با معرفی P3068R6، استفاده از Exception در Constant Evaluation امکان‌پذیر می‌شود؛ اما این تغییر به معنای امکان انتقال Exception از Compile Time به Runtime نیست.

برای مثال، `std::exception_ptr` نمی‌تواند به‌عنوان وسیله‌ای برای ذخیره یک Exception زمان کامپایل و استفاده از آن در اجرای Runtime به کار رود.

همچنین، `try/catch` نمی‌تواند خطاهای مربوط به Undefined Behavior یا تمام موارد نقض قواعد Constant Expression را مدیریت کند.

### **محدودیت‌های Atomic**

پشتیبانی از `std::atomic` و `std::atomic_ref` در Constant Evaluation نباید با اجرای واقعی Concurrent Code اشتباه گرفته شود.

در زمان کامپایل، ارزیابی ثابت به‌صورت تک‌نخی انجام می‌شود.

بنابراین، مواردی مانند Thread Synchronization، انتظار برای تغییر وضعیت یک Atomic Object و Notification بین Threadها، معادل رفتار واقعی Runtime نیستند.

## **تفاوت Compile Time و Runtime Performance**

یکی از مهم‌ترین نکات در طراحی سیستم‌های مبتنی بر `constexpr`، درک تفاوت هزینه محاسبات در Compile Time و Runtime است.

استفاده از `constexpr` همیشه باعث سریع‌تر شدن برنامه نمی‌شود.

در واقع، انتقال محاسبات به Compile Time می‌تواند زمان کامپایل را افزایش دهد و مصرف حافظه Compiler را بیشتر کند.

### **مزایای انتقال محاسبات به Compile Time**

مهم‌ترین مزایا عبارت‌اند از:

- حذف محاسبات تکراری از Runtime.
- تولید Constant Data بدون نیاز به Initialization در Runtime.
- تشخیص برخی خطاها پیش از اجرای برنامه.
- امکان استفاده از Algorithmهای پیچیده در تولید Lookup Table.
- افزایش قابلیت استفاده مجدد از کد.
- کاهش نیاز به Code Generation دستی.
- ساده‌تر شدن پیاده‌سازی بعضی Generic Libraryها.

### **هزینه‌های Compile Time**

از طرف دیگر، محاسبات پیچیده در زمان کامپایل می‌توانند مشکلاتی ایجاد کنند:

- افزایش زمان Build.
- افزایش مصرف RAM توسط Compiler.
- افزایش حجم Object File در صورت تولید Constant Data بزرگ.
- افزایش پیچیدگی Debugging.
- وابستگی بیشتر به محدودیت‌های Compiler.
- کاهش سرعت توسعه در پروژه‌های بزرگ.

برای مثال، محاسبه یک Lookup Table کوچک در زمان کامپایل معمولاً انتخاب مناسبی است؛ اما اجرای یک الگوریتم بسیار سنگین برای تولید داده‌ای که فقط یک بار در Runtime مصرف می‌شود، لزوماً انتخاب بهتری نیست.

### **محدودیت منابع Compiler**

استاندارد ++C یک سقف عملی و یکسان برای تمام محاسبات Constant Evaluation در همه Compilerها تعیین نمی‌کند.

Compilerها می‌توانند برای مدیریت منابع از محدودیت‌های پیاده‌سازی استفاده کنند.

این محدودیت‌ها ممکن است شامل موارد زیر باشند:

- Maximum Constant Evaluation Steps.
- Maximum Template Instantiation Depth.
- Maximum Recursion Depth.
- Maximum constexpr Call Depth.
- محدودیت حافظه مورد استفاده در Constant Evaluator.

برای مثال، در GCC می‌توان از گزینه زیر برای تنظیم محدودیت تعداد عملیات Constant Evaluation استفاده کرد:

```bash
g++ -std=c++26 -fconstexpr-ops-limit=100000000 main.cpp
```

در Clang نیز گزینه زیر برای تنظیم محدودیت Stepها وجود دارد:

```bash
clang++ -std=c++26 -fconstexpr-steps=100000000 main.cpp
```

این گزینه‌ها Implementation-Specific هستند و بخشی از استاندارد زبان محسوب نمی‌شوند.

افزایش این محدودیت‌ها نیز همیشه راه‌حل مناسبی نیست؛ زیرا ممکن است زمان کامپایل و مصرف حافظه را به‌شدت افزایش دهد.

### **انتخاب مناسب میان Compile Time و Runtime**

برای تصمیم‌گیری بهتر، می‌توان از معیارهای زیر استفاده کرد:

| نوع محاسبه                                 | انتخاب مناسب               |
| ------------------------------------------ | -------------------------- |
| ثابت‌های ریاضی کوچک                        | `constexpr`                |
| تولید Lookup Table                         | `constexpr` یا `consteval` |
| اعتبارسنجی ورودی‌های ثابت                  | `consteval`                |
| محاسبات وابسته به ورودی Runtime            | Runtime                    |
| پردازش حجم زیادی از داده‌های Runtime       | Runtime                    |
| ساخت Metadata در زمان کامپایل              | `constexpr` یا `consteval` |
| الگوریتم مشترک برای Runtime و Compile Time | `constexpr`                |
| عملیات وابسته به سیستم‌عامل                | Runtime                    |

مهم‌ترین اصل این است که Compile Time را یک منبع نامحدود در نظر نگیریم.

## **مقایسه constexpr، consteval و Runtime Evaluation**

در ++C سه روش مهم برای تعیین زمان اجرای محاسبات وجود دارد که شناخت تفاوت آن‌ها برای استفاده از قابلیت‌های ++C26 ضروری است.

### **معرفی constexpr**

کلمه `constexpr` مشخص می‌کند که یک متغیر یا تابع قابلیت استفاده در Constant Evaluation را دارد.

اما اجرای تابع الزاماً در زمان کامپایل انجام نمی‌شود.

```cpp
constexpr int square(int value) {
    return value * value;
}

constexpr int compile_time_result = square(10);

int main() {
    int value = 20;

    int runtime_result = square(value);
}
```

در این مثال:

- محاسبه `compile_time_result` در زمان کامپایل انجام می‌شود.
- محاسبه `runtime_result` در Runtime انجام می‌شود.

بنابراین، `constexpr` امکان انتخاب هر دو مسیر را فراهم می‌کند.

### **معرفی consteval**

کلمه `consteval` که از ++C20 معرفی شده است، برای Immediate Functionها استفاده می‌شود.

فراخوانی مستقیم یک Immediate Function باید در Immediate Invocation Context به‌صورت Constant Expression ارزیابی شود.

```cpp
consteval int square(int value) {
    return value * value;
}

constexpr int result = square(10);
```

اما فراخوانی تابع با ورودی Runtime مجاز نیست:

```cpp
consteval int square(int value) {
    return value * value;
}

int main() {
    int value = 10;

    // Compilation error
    int result = square(value);
}
```

این تفاوت باعث می‌شود `consteval` برای عملیات‌هایی مناسب باشد که اجرای آن‌ها در زمان کامپایل یک الزام واقعی است.

### **استفاده از if consteval**

از ++C23 می‌توان از `if consteval` برای تشخیص مسیر Constant Evaluation استفاده کرد.

این قابلیت در طراحی تابعی که هم در Compile Time و هم در Runtime استفاده می‌شود، بسیار کاربردی است.

```cpp
#include <cmath>

constexpr double calculate(double value) {
    if consteval {
        return value * value;
    } else {
        return std::pow(value, 2.0);
    }
}
```

در این مثال، مسیر Constant Evaluation و Runtime از یکدیگر جدا شده‌اند.

البته در ++C26، با افزایش پشتیبانی `constexpr` از `<cmath>`، ممکن است در بسیاری از موارد دیگر نیازی به چنین جداسازی‌ای وجود نداشته باشد.

### **استفاده از std::is_constant_evaluated**

تابع `std::is_constant_evaluated` از ++C20 برای تشخیص این موضوع استفاده می‌شود که آیا ارزیابی فعلی در Constant Evaluation انجام می‌شود یا خیر.

```cpp
#include <type_traits>

constexpr int calculate(int value) {
    if (std::is_constant_evaluated()) {
        return value * value;
    }

    return value + value;
}
```

این تابع در برخی طراحی‌های Library برای انتخاب پیاده‌سازی مناسب کاربرد دارد.

با این حال، در صورت امکان بهتر است از `if consteval` استفاده شود؛ زیرا برای جداسازی مسیرهای Compile Time و Runtime طراحی شده و در Context مناسب محدودیت‌های دقیق‌تری دارد.

## **مثال‌های کاربردی در طراحی نرم‌افزار**

### **پیاده‌سازی Lookup Table در زمان کامپایل**

یکی از کاربردهای مهم `constexpr`، تولید جدول‌های جست‌وجو در زمان کامپایل است.

```cpp
#include <array>
#include <cstddef>

constexpr auto generate_square_table() {
    std::array<int, 101> table{};

    for (std::size_t i = 0; i < table.size(); ++i) {
        table[i] = static_cast<int>(i * i);
    }

    return table;
}

constexpr auto square_table = generate_square_table();

static_assert(square_table[10] == 100);
static_assert(square_table[20] == 400);
```

در این مثال، تمام مقادیر جدول در زمان کامپایل محاسبه می‌شوند.

این روش برای موارد زیر مناسب است:

- Lookup Tableهای ریاضی.
- جدول‌های تبدیل.
- Character Classification.
- ثابت‌های الگوریتمی.
- Metadata مربوط به Protocolها.

### **اعتبارسنجی ساختارهای داده**

با توسعه قابلیت‌های `constexpr` در Containerها می‌توان برخی ساختارهای داده را در زمان کامپایل اعتبارسنجی کرد.

```cpp
#include <array>

struct Config {
    int minimum;
    int maximum;
};

constexpr bool validate(const Config& config) {
    return config.minimum >= 0 &&
           config.maximum > config.minimum;
}

constexpr std::array<Config, 3> configurations{{
    {0, 100},
    {10, 200},
    {20, 300}
}};

static_assert(validate(configurations[0]));
static_assert(validate(configurations[1]));
static_assert(validate(configurations[2]));
```

این الگو برای Configurationهای ثابت، تنظیمات Protocol و تعریف Metadata بسیار مفید است.

### **طراحی Parser در زمان کامپایل**

Parserها یکی از حوزه‌هایی هستند که از توسعه Constant Evaluation بیشترین بهره را می‌برند.

برای مثال، می‌توان یک Parser ساده برای بررسی ورودی‌های ثابت طراحی کرد:

```cpp
#include <string_view>

constexpr bool is_valid_identifier(std::string_view text) {
    if (text.empty()) {
        return false;
    }

    for (char c : text) {
        const bool valid =
            (c >= 'a' && c <= 'z') ||
            (c >= 'A' && c <= 'Z') ||
            (c >= '0' && c <= '9') ||
            c == '_';

        if (!valid) {
            return false;
        }
    }

    return true;
}

static_assert(is_valid_identifier("user_name"));
static_assert(!is_valid_identifier("user-name"));
```

در ++C26 می‌توان این نوع Parserها را با استفاده از امکانات گسترده‌تر Standard Library توسعه داد.

موارد استفاده عبارت‌اند از:

- اعتبارسنجی نام متغیرها.
- بررسی Schemaهای ثابت.
- Parsing رشته‌های Configuration.
- تولید Metadata.
- اعتبارسنجی فرمت‌های ثابت.

### **طراحی Generic Container**

با ترکیب `constexpr` Placement `new`، تبدیل `void*` و Dynamic Allocation می‌توان Generic Containerهایی طراحی کرد که در Constant Evaluation نیز قابل استفاده باشند.

این موضوع به‌خصوص برای Library Developerها اهمیت دارد؛ زیرا بسیاری از محدودیت‌های قدیمی در پیاده‌سازی Storage و Type Erasure کاهش پیدا کرده‌اند.

برای مثال، یک Container می‌تواند:

- Storage را تخصیص دهد.
- Objectها را با نوع مشخص ایجاد کند.
- Lifetime آن‌ها را مدیریت کند.
- از Pointerهای Type-Erased برای نگهداری Reference استفاده کند.
- در پایان حافظه را آزاد کند.

البته چنین پیاده‌سازی‌هایی باید با دقت زیادی از نظر Alignment، Ownership، Exception Safety و Object Lifetime بررسی شوند.

## **نکات مهم برای توسعه‌دهندگان Library**

### **استفاده از Feature-Test Macroها**

یکی از مشکلات مهم در استفاده از قابلیت‌های جدید ++C26، تفاوت زمان پشتیبانی Compilerها و Standard Libraryها است.

صرفاً استفاده از گزینه `-std=c++26` تضمین نمی‌کند که تمام قابلیت‌های جدید در نسخه نصب‌شده Compiler پیاده‌سازی شده باشند.

به همین دلیل، استفاده از Feature-Test Macroها توصیه می‌شود.

برخی Macroهای مهم مرتبط با این توسعه‌ها عبارت‌اند از:

| قابلیت                                    | Feature-Test Macro                |
| ----------------------------------------- | --------------------------------- |
| قابلیت‌های جدید Language `constexpr`      | `__cpp_constexpr`                 |
| پشتیبانی `constexpr` از Memory Algorithms | `__cpp_lib_raw_memory_algorithms` |
| پشتیبانی `constexpr` از Smart Pointerها   | `__cpp_lib_constexpr_shared_ptr`  |
| پشتیبانی `constexpr` از Atomic            | `__cpp_lib_constexpr_atomic`      |
| پشتیبانی `constexpr` از cmath             | `__cpp_lib_constexpr_cmath`       |

مقادیر این Macroها باید مطابق نسخه نهایی استاندارد و پیاده‌سازی مورد استفاده بررسی شوند.

برای مثال:

```cpp
#include <version>

#ifndef __cpp_constexpr
#error "Compiler does not provide constexpr language support"
#endif

#ifndef __cpp_lib_constexpr_shared_ptr
#error "constexpr shared_ptr is not available"
#endif
```

توجه کنید که وجود Header یا Macro در یک Compiler الزاماً به معنای پشتیبانی کامل از تمام قابلیت‌های مرتبط نیست.

بهتر است علاوه بر Feature-Test Macroها، تست‌های Compile کوچک برای قابلیت‌های موردنیاز پروژه نیز داشته باشید.

### **مدیریت سازگاری با Compilerها**

در پروژه‌های حرفه‌ای که از چند Compiler استفاده می‌کنند، بهتر است قابلیت‌های ++C26 به‌صورت تدریجی وارد کد شوند.

برای مثال:

- نسخه‌های مختلف GCC ممکن است پشتیبانی متفاوتی داشته باشند.
- نسخه‌های مختلف Clang ممکن است در بخش‌های متفاوتی از Constant Evaluator محدودیت داشته باشند.
- پیاده‌سازی libc++، libstdc++ و MSVC STL ممکن است از نظر زمان پشتیبانی و جزئیات متفاوت باشد.

بنابراین، بهتر است از CI برای آزمایش کدهای `constexpr` روی Compilerهای هدف استفاده شود.

### **طراحی APIهای مشترک Runtime و Compile Time**

یکی از بهترین روش‌های استفاده از `constexpr`، طراحی APIهایی است که بتوانند در هر دو Context استفاده شوند.

برای مثال:

```cpp
constexpr int calculate_hash(int value) {
    return value * 31 + 17;
}
```

چنین تابعی بدون نیاز به پیاده‌سازی جداگانه می‌تواند هم در Compile Time و هم در Runtime استفاده شود.

در مقابل، برای APIهایی که باید حتماً در زمان کامپایل اجرا شوند، `consteval` انتخاب مناسب‌تری است.

همچنین، استفاده از `std::is_constant_evaluated` و `if consteval` باید زمانی انجام شود که واقعاً تفاوتی بین مسیرهای اجرایی وجود داشته باشد.

### **توجه به Exception Safety**

با اضافه شدن Exception Handling به Constant Evaluation، اهمیت Exception Safety در پیاده‌سازی‌های Compile Time نیز بیشتر می‌شود.

در طراحی Containerها و Memory Managerها باید مطمئن شوید که:

- در صورت شکست Construction، Objectهای قبلی به‌درستی Destroy می‌شوند.
- حافظه تخصیص‌یافته آزاد می‌شود.
- Lifetime Objectهای نیمه‌ساخته به‌درستی مدیریت می‌شود.
- هیچ Allocation باقی‌مانده‌ای از Constant Evaluation خارج نمی‌شود.

این اصول همان اصولی هستند که در Runtime C++ نیز برای طراحی RAII و Exception-Safe Code استفاده می‌شوند.

## **جمع‌بندی**

استاندارد ++C26 یکی از مهم‌ترین مراحل تکامل Constant Evaluation در زبان ++C محسوب می‌شود.

در نسخه‌های قبلی، محدودیت‌های متعددی باعث می‌شدند که توسعه‌دهندگان برای برخی عملیات، نسخه‌های جداگانه Compile Time و Runtime ایجاد کنند.

اما قابلیت‌های جدید این فاصله را کاهش می‌دهند.

مهم‌ترین تغییرات عبارت‌اند از:

- **P2738R1:** امکان تبدیل محدود از `void*` به Pointer نوع واقعی در Constant Evaluation.
- **P2747R2:** پشتیبانی از Placement `new` در زمان کامپایل.
- **P3068R6:** امکان استفاده از Exception Handling در Constant Evaluation.
- **P1383R2:** گسترش پشتیبانی `constexpr` در `<cmath>` و `<complex>`.
- **P3372R3:** توسعه پشتیبانی `constexpr` برای Containerها و Adaptors.
- **P3508R0:** توسعه `constexpr` برای Specialized Memory Algorithms.
- **P3309R3:** گسترش `constexpr` در `std::atomic` و `std::atomic_ref`.
- **P3037R6:** توسعه `constexpr` برای `std::shared_ptr` و قابلیت‌های مرتبط.

مهم‌ترین نتیجه این تغییرات، نزدیک‌تر شدن مدل برنامه‌نویسی Compile Time به Runtime C++ است.

با این حال، Constant Evaluation همچنان محدودیت‌های خاص خود را در زمینه Object Lifetime، Dynamic Allocation، Pointer Semantics، Exception Lifetime و منابع Compiler دارد.

بهترین رویکرد برای توسعه‌دهندگان حرفه‌ای این است که از `constexpr` برای محاسباتی استفاده کنند که واقعاً ارزش انتقال به Compile Time را دارند؛ از `consteval` برای الزام اجرای محاسبات در زمان کامپایل بهره ببرند و برای عملیات وابسته به محیط اجرایی، Runtime را انتخاب کنند.

## **منابع و پیشنهادهای استانداردسازی WG21**

مقالات زیر منابع اصلی تغییرات بررسی‌شده در این مستند هستند.

| پیشنهاد                                                                                                 | عنوان                                                   | موضوع اصلی                        |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- | --------------------------------- |
| [P2738R1](https://wg21.org/mailing/2023-02/p2738r1/?utm_source=chatgpt.com)                             | constexpr cast from void\*                              | Type Erasure و Pointer Conversion |
| [P2747R2](https://www.open-std.org/JTC1/SC22/WG21/docs/papers/2024/p2747r2.html?utm_source=chatgpt.com) | constexpr placement new                                 | Object Construction و Lifetime    |
| [P3068R6](https://www.open-std.org/JTC1/SC22/WG21/docs/papers/2024/p3068r6.html?utm_source=chatgpt.com) | Allowing exception throwing in constant-evaluation      | Exception Handling                |
| [P1383R2](https://wg21.org/mailing/2023-07/p1383r2/?utm_source=chatgpt.com)                             | More constexpr for cmath and complex                    | محاسبات ریاضی                     |
| [P3372R3](https://open-std.org/JTC1/SC22/WG21/docs/papers/2025/p3372r3.html?utm_source=chatgpt.com)     | constexpr containers and adaptors                       | Containerها و Adaptors            |
| [P3508R0](https://www.open-std.org/JTC1/SC22/WG21/docs/papers/2024/p3508r0.html?utm_source=chatgpt.com) | Wording for constexpr for specialized memory algorithms | Memory Algorithms                 |
| [P3309R3](https://wg21.org/mailing/2024-12/p3309r3/?utm_source=chatgpt.com)                             | constexpr atomic and atomic_ref                         | Atomic Facilities                 |
| [P3037R6](https://open-std.org/JTC1/SC22/WG21/docs/papers/2025/p3037r6.pdf?utm_source=chatgpt.com)      | constexpr std::shared_ptr and friends                   | Smart Pointerها                   |

**منابع تکمیلی برای مطالعه:**

- [cppreference – Constant expressions](https://en.cppreference.com/w/cpp/language/constant_expression?utm_source=chatgpt.com)
- [cppreference – constexpr specifier](https://en.cppreference.com/w/cpp/language/constexpr?utm_source=chatgpt.com)
- [cppreference – consteval specifier](https://en.cppreference.com/w/cpp/language/consteval?utm_source=chatgpt.com)
- [WG21 – C++ Standardization Papers](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/?utm_source=chatgpt.com)
- [C++ Working Draft](https://eel.is/c++draft/?utm_source=chatgpt.com)

*این مستند بر اساس پیشنهادهای WG21 ذکرشده تهیه شده است. برای استفاده در پروژه‌های Production، وضعیت نهایی هر قابلیت، Feature-Test Macroها و میزان پشتیبانی Compiler و Standard Library مورد استفاده را بررسی کنید.*

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>