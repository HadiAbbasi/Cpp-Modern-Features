<div align="center">

[🇺🇸 English](../../en/cpp26/constexpr-virtual-inheritance.md) | [🇮🇷 فارسی](./constexpr-virtual-inheritance.md)

</div>

---

# **قابلیت constexpr برای Virtual Inheritance در ++C26**

## **مقدمه**

یکی از محدودیت‌های قدیمی زبان ++C این بود که کلاس‌هایی که از `virtual inheritance` استفاده می‌کردند، نمی‌توانستند به‌طور کامل در `constant expression` ارزیابی شوند. این محدودیت حتی زمانی وجود داشت که تمام اعضای کلاس، سازنده‌ها و عملیات مورد استفاده برای محاسبه در زمان کامپایل، شرایط لازم برای `constexpr` را داشتند.

این مسئله به‌ویژه در طراحی کلاس‌هایی که از چندوراثتی استفاده می‌کنند اهمیت داشت؛ زیرا `virtual inheritance` یکی از مکانیزم‌های اصلی زبان برای مدیریت اشتراک‌گذاری Base Subobjectها در ساختارهای وراثتی پیچیده، به‌خصوص الگوی `Diamond Inheritance` است.

پیشنهاد استانداردسازی **P3533R2 – constexpr virtual inheritance** این محدودیت را برطرف می‌کند و امکان استفاده از کلاس‌های دارای `virtual base class` را در محاسبات زمان کامپایل فراهم می‌سازد.

این قابلیت بخشی از ++C26 است و با حذف یک محدودیت نحوی در قوانین `constexpr`، امکان گسترش استفاده از `constexpr` در کلاس‌های پیچیده‌تر را فراهم می‌کند.

مهم‌ترین دستاوردهای این تغییر عبارت‌اند از:

- امکان تعریف و استفاده از سازنده‌ها و Destructorهای `constexpr` برای کلاس‌های دارای Virtual Base.
- امکان ساخت اشیای دارای Virtual Inheritance در زمان کامپایل.
- امکان تخریب صحیح چنین اشیایی در جریان Constant Evaluation.
- امکان دسترسی به اعضای Virtual Baseها در محاسبات زمان کامپایل.
- امکان استفاده از ساختارهای وراثتی Diamond در اشیای `constexpr`.
- فراهم‌شدن زمینه برای گسترش قابلیت‌های `constexpr` در بخش‌هایی از Standard Library، به‌ویژه Streamها.

نکته مهم این است که این تغییر به معنای حذف تمام محدودیت‌های Constant Evaluation نیست. عملیات همچنان باید با قواعد `core constant expression` سازگار باشند؛ بنابراین وجود Virtual Inheritance به‌تنهایی تضمین نمی‌کند که هر تابع یا هر عملیات روی آن در زمان کامپایل قابل ارزیابی باشد.

## **مفهوم Virtual Inheritance و مسئله Constant Evaluation**

### **ساختار وراثت مجازی**

در ++C، وراثت مجازی برای جلوگیری از ایجاد چند نسخه مستقل از یک Base Class مشترک در ساختارهای چندوراثتی استفاده می‌شود.

برای درک مسئله، ابتدا یک ساختار Diamond ساده را بررسی کنیم:

```cpp
struct Base {
    int value = 42;
};

struct Left : Base {
};

struct Right : Base {
};

struct Derived : Left, Right {
};
```

در این ساختار، کلاس `Derived` از دو مسیر متفاوت به `Base` می‌رسد. بنابراین دو Base Subobject مستقل از `Base` درون شیء `Derived` وجود دارند.

<img src="assets/cpp26-constexpr-virtual-inheritance-01.jpg" alt="Image" />

این مسئله ممکن است باعث ابهام در دسترسی به اعضای Base Class شود:

```cpp
Derived object;

// Error: ambiguous member access
// object.value = 10;
```

برای حل این مشکل می‌توان از Virtual Inheritance استفاده کرد:

```cpp
struct Base {
    int value = 42;
};

struct Left : virtual Base {
};

struct Right : virtual Base {
};

struct Derived : Left, Right {
};
```

در این حالت، کلاس `Derived` تنها یک Virtual Base Subobject از نوع `Base` دارد که از طریق هر دو مسیر وراثت قابل دسترسی است.

<img src="assets/cpp26-constexpr-virtual-inheritance-02.jpg" alt="Image" />

بنابراین عبارت زیر بدون ابهام است:

```cpp
constexpr Derived object{};

static_assert(object.value == 42);
```

البته این مثال در ++C26 قابل ارزیابی است؛ در استانداردهای پیشین، خود وجود Virtual Base مانع استفاده از این ساختار در Constant Evaluation می‌شد.

### **محدودیت قبلی در constexpr**

پیش از ++C26، قوانین بخش `constexpr` در استاندارد، محدودیت مشخصی برای کلاس‌های دارای Virtual Base داشتند.

طبق این محدودیت، Constructor و Destructor کلاسی که دارای Virtual Base بود، نمی‌توانست `constexpr`-suitable باشد.

این محدودیت صرفاً به پیچیدگی پیاده‌سازی یک تابع یا مقداردهی اعضای آن مربوط نبود؛ بلکه یک محدودیت در قواعد زبان محسوب می‌شد.

برای مثال، کد زیر در ++C23 معتبر نبود:

```cpp
struct Base {
    int value = 10;
};

struct Derived : virtual Base {
    constexpr Derived() = default;
};

constexpr Derived object{};
```

حتی اگر Constructor هیچ عملیات پیچیده‌ای انجام نمی‌داد و تمام اعضا قابلیت مقداردهی در زمان کامپایل را داشتند، وجود Virtual Base باعث می‌شد کلاس نتواند شرایط لازم برای این نوع Constant Evaluation را برآورده کند.

نکته مهم این بود که محدودیت فقط به پیچیدگی عملیات Virtual Inheritance در زمان اجرا وابسته نبود؛ بلکه خود ساختار کلاس مانع استفاده از قابلیت `constexpr` می‌شد.

### **دلایل پیچیدگی Virtual Base در زمان کامپایل**

دلیل اصلی این محدودیت، تفاوت نحوه مدیریت Virtual Baseها با Base Classهای معمولی است.

در وراثت معمولی، هر مسیر وراثت یک Base Subobject مستقل ایجاد می‌کند. اما در وراثت مجازی، Virtual Base باید در کل شیء Most-Derived تنها یک بار ساخته شود.

این موضوع مسئولیت‌های ویژه‌ای برای فرآیند Construction و Destruction ایجاد می‌کند.

#### **مدیریت مالکیت Virtual Base**

در یک ساختار وراثتی مانند مثال زیر:

```cpp
struct Base {
    int value = 10;
};

struct Left : virtual Base {
};

struct Right : virtual Base {
};

struct Derived : Left, Right {
};
```

کلاس `Derived` مالک ساخت و تخریب Virtual Base است.

اگر یک شیء مستقیماً از `Left` ساخته شود، خود `Left` مسئول مقداردهی Virtual Base خواهد بود. اما اگر یک شیء از `Derived` ساخته شود، `Derived` مسئول مقداردهی آن است.

بنابراین Constructorهای کلاس‌های میانی نمی‌توانند به‌صورت مستقل درباره مقداردهی Virtual Base تصمیم نهایی بگیرند.

برای نمونه:

```cpp
struct Base {
    int value;

    constexpr Base(int v) : value(v) {}
};

struct Left : virtual Base {
    constexpr Left() : Base(10) {}
};

struct Right : virtual Base {
    constexpr Right() : Base(20) {}
};

struct Derived : Left, Right {
    constexpr Derived() : Base(100) {}
};
```

هنگامی که یک شیء از `Derived` ساخته می‌شود، مقدار Virtual Base توسط Constructor کلاس `Derived` تعیین می‌شود:

```cpp
constexpr Derived object{};

static_assert(object.value == 100);
```

مقداردهی `Base` در Constructorهای `Left` و `Right` در این حالت برای Virtual Base نهایی نادیده گرفته می‌شود.

این رفتار بخشی از قواعد معمول Construction در ++C است و ویژگی جدید ++C26 محسوب نمی‌شود.

#### **ترتیب ساخت Base Subobjectها**

ترتیب Construction در ساختارهای دارای Virtual Inheritance اهمیت ویژه‌ای دارد.

قواعد کلی به این صورت هستند:

- ابتدا Virtual Baseها بر اساس پیمایش Depth-First، از چپ به راست در ترتیب تعریف Base Classها ساخته می‌شوند.
- سپس Direct Base Classها بر اساس ترتیب اعلام‌شده در Base-Specifier List ساخته می‌شوند.
- پس از آن Non-Static Data Memberها بر اساس ترتیب Declaration در کلاس ساخته می‌شوند.
- در نهایت بدنه Constructor اجرا می‌شود.

برای مثال:

```cpp
struct VBase {
    constexpr VBase() = default;
};

struct BaseA : virtual VBase {
    constexpr BaseA() = default;
};

struct BaseB : virtual VBase {
    constexpr BaseB() = default;
};

struct Derived : BaseA, BaseB {
    constexpr Derived() = default;
};
```

در ساخت یک شیء از `Derived`، ابتدا Virtual Base یعنی `VBase` ساخته می‌شود؛ سپس `BaseA` و `BaseB` و در نهایت اعضای خود `Derived` مقداردهی می‌شوند.

در Destruction، ترتیب کلی معکوس Construction است.

این ترتیب باید در Constant Evaluation نیز به‌درستی رعایت شود؛ زیرا سازنده یا مخرب هر Subobject ممکن است عملیات دیگری را اجرا کند که نتیجه محاسبه به وضعیت آن Subobject وابسته است.

#### **تفاوت Layout در وراثت معمولی و مجازی**

در وراثت معمولی، Base Subobjectها به‌صورت مستقل در ساختار شیء حضور دارند.

اما در Virtual Inheritance، Virtual Base Subobject بخشی از ساختار نهایی Most-Derived Object است و محل قرارگیری آن به پیاده‌سازی ABI و Layout کلاس وابسته است.

برای دسترسی به Virtual Base، کامپایلر ممکن است در زمان اجرا از اطلاعاتی مانند Virtual Base Offset استفاده کند.

بنابراین نمی‌توان فرض کرد که Virtual Base همیشه در یک Offset ثابت نسبت به تمام Base Subobjectهای میانی قرار دارد.

در Constant Evaluation نیز کامپایلر باید بتواند هویت و ارتباط Virtual Base با شیء Most-Derived را تشخیص دهد؛ بدون اینکه لازم باشد محاسبات را بر اساس جزئیات فیزیکی ABI انجام دهد.

این تفاوت یکی از دلایل مهم پیچیدگی پشتیبانی از Virtual Inheritance در Constant Evaluator بود.

## **تغییرات استاندارد ++C26**

### **معرفی پیشنهاد P3533R2**

پیشنهاد استانداردسازی [P3533R2 – constexpr virtual inheritance](https://open-std.org/JTC1/SC22/WG21/docs/papers/2025/p3533r2.html?utm_source=chatgpt.com) توسط Hana Dusíková در تاریخ ۱۷ فوریه ۲۰۲۵ منتشر شد.

هدف اصلی این پیشنهاد، حذف محدودیت مربوط به Virtual Baseها از قواعد `constexpr` بود.

این پیشنهاد در نشست WG21 در ژوئن ۲۰۲۵ پذیرفته شد و تغییرات آن به Working Draft استاندارد ++C26 اضافه شد.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://wg21.org\&sz=32)

WG21+1



مهم‌ترین تغییر این است که وجود Virtual Base دیگر به‌خودی‌خود مانع `constexpr` بودن Constructor و Destructor کلاس نیست.

در نتیجه، کلاسی که دارای Virtual Inheritance است می‌تواند:

- Constructorهای `constexpr` داشته باشد.
- Destructorهای `constexpr` داشته باشد.
- در Constant Evaluation ساخته شود.
- در Constant Evaluation تخریب شود.
- از Virtual Baseهای خود در محاسبات زمان کامپایل استفاده کند.

### **تغییر مفهوم constexpr-suitable**

یکی از تغییرات مهم P3533R2، حذف محدودیت مرتبط با مفهوم `constexpr-suitable` است.

پیش از این تغییر، یک تابع برای اینکه از نظر ساختاری `constexpr-suitable` باشد، باید شرایط مشخصی را رعایت می‌کرد.

یکی از این شرایط آن بود که اگر تابع Constructor یا Destructor بود، کلاس مربوطه نباید Virtual Base داشته باشد.

در نسخه جدید، این شرط حذف شده است.

بنابراین Virtual Inheritance دیگر به‌عنوان یک مانع ساختاری برای Constructor و Destructorهای `constexpr` در نظر گرفته نمی‌شود.

این تغییر از نظر طراحی زبان اهمیت بیشتری از صرفاً اجازه‌دادن به یک نوع Constructor دارد؛ زیرا رویکرد استاندارد را به سمت تفکیک دو مفهوم زیر سوق می‌دهد:

- **قابلیت اعلام constexpr:** تابع می‌تواند با `constexpr` مشخص شود.
- **قابلیت Constant Evaluation:** اجرای مشخص تابع در یک Context معین باید تمام محدودیت‌های Constant Expression را رعایت کند.

به عبارت دیگر، `constexpr` بودن یک تابع به این معنا نیست که تمام فراخوانی‌های آن الزاماً در زمان کامپایل قابل ارزیابی هستند.

برای مثال، یک تابع می‌تواند به‌درستی `constexpr` اعلام شود، اما فراخوانی آن با آرگومان‌هایی که باعث اجرای یک عملیات غیرمجاز در Constant Evaluation می‌شوند، نتواند یک Constant Expression معتبر تولید کند.

### **مجاز شدن Construction در Constant Evaluation**

یکی از مهم‌ترین قابلیت‌های جدید، امکان ساخت اشیای دارای Virtual Base در زمان کامپایل است.

مثال زیر را در نظر بگیرید:

```cpp
struct Base {
    int value;

    constexpr Base(int v) : value(v) {}
};

struct Left : virtual Base {
    constexpr Left() : Base(10) {}
};

struct Right : virtual Base {
    constexpr Right() : Base(20) {}
};

struct Derived : Left, Right {
    constexpr Derived() : Base(100) {}
};

constexpr Derived object{};

static_assert(object.value == 100);
```

در ++C23، این ساختار به دلیل محدودیت مربوط به Virtual Inheritance برای Constant Evaluation معتبر نبود.

اما در ++C26، ساخت شیء `object` در زمان کامپایل مجاز است.

نکته مهم این است که مقدار Virtual Base همچنان مطابق قواعد معمول زبان تعیین می‌شود. از آنجا که `Derived` کلاس Most-Derived است، مقدار `100` در Virtual Base قرار می‌گیرد.

### **مجاز شدن Destruction در Constant Evaluation**

ساخت یک شیء در Constant Evaluation تنها بخشی از فرآیند است.

برای اینکه یک شیء بتواند در یک Constant Expression معتبر باشد، تخریب آن نیز باید با قواعد Constant Evaluation سازگار باشد.

در ساختارهای دارای Virtual Inheritance، تخریب Virtual Base باید دقیقاً یک بار و در زمان مناسب انجام شود.

مثال زیر نشان می‌دهد که چگونه می‌توان از Destructorهای `constexpr` در چنین ساختاری استفاده کرد:

```cpp
struct Base {
    int value;

    constexpr Base(int v) : value(v) {}

    constexpr ~Base() = default;
};

struct Left : virtual Base {
    constexpr Left() : Base(10) {}
    constexpr ~Left() = default;
};

struct Right : virtual Base {
    constexpr Right() : Base(20) {}
    constexpr ~Right() = default;
};

struct Derived : Left, Right {
    constexpr Derived() : Base(100) {}
    constexpr ~Derived() = default;
};

constexpr int calculate() {
    Derived object{};
    return object.value;
}

static_assert(calculate() == 100);
```

در این مثال، شیء `object` ساخته می‌شود، مقدار Virtual Base خوانده می‌شود و سپس در پایان Scope تخریب می‌شود.

Constant Evaluator باید علاوه بر اجرای Constructorها، ترتیب صحیح Destruction را نیز مدیریت کند.

نکته مهم این است که `constexpr` بودن Destructor به معنی اجرای آن در زمان کامپایل در تمام شرایط نیست؛ بلکه اجرای آن باید در Context موردنظر امکان‌پذیر باشد.

### **مدیریت Most-Derived Object**

مفهوم Most-Derived Object برای درک نحوه کار این قابلیت ضروری است.

در ساختار Virtual Inheritance، کلاس Most-Derived مسئول ایجاد و مقداردهی Virtual Baseها است.

برای مثال:

```cpp
struct Common {
    int id;

    constexpr Common(int value) : id(value) {}
};

struct A : virtual Common {
    constexpr A() : Common(1) {}
};

struct B : virtual Common {
    constexpr B() : Common(2) {}
};

struct C : A, B {
    constexpr C() : Common(3) {}
};

struct D : C {
    constexpr D() : Common(4) {}
};

constexpr D object{};

static_assert(object.id == 4);
```

در این مثال، کلاس `D` کلاس Most-Derived است.

در نتیجه، Constructor کلاس `D` مسئول مقداردهی Virtual Base مشترک `Common` است و مقدار نهایی آن برابر `4` خواهد بود.

این موضوع در Constant Evaluation نیز دقیقاً مانند اجرای عادی برنامه عمل می‌کند.

### **دسترسی به Virtual Base و تبدیل نوع**

یکی از جنبه‌های مهم این تغییر، امکان انجام عملیات مرتبط با Virtual Base در جریان Constant Evaluation است.

برای مثال، می‌توان از طریق کلاس‌های میانی به یک Virtual Base مشترک دسترسی پیدا کرد و هویت Subobject مشترک را بررسی کرد.

نمونه زیر مستقیماً از ایده اصلی مطرح‌شده در P3533R2 استفاده می‌کند:

```cpp
struct Common {
    unsigned counter = 0;
};

struct Left : virtual Common {
    constexpr const unsigned& get_counter() const {
        return Common::counter;
    }
};

struct Right : virtual Common {
    constexpr const unsigned& get_counter() const {
        return Common::counter;
    }
};

struct Child : Left, Right {
    unsigned x = 0;
    unsigned y = 0;
};

constexpr Child child{};

static_assert(
    &child.Left::get_counter() ==
    &child.Right::get_counter()
);
```

در این مثال، هر دو تابع به یک Virtual Base مشترک دسترسی دارند.

بنابراین آدرس Reference برگشتی از هر دو تابع یکسان است.

این مثال اهمیت تغییر جدید را به‌خوبی نشان می‌دهد؛ زیرا Constant Evaluator باید بتواند تشخیص دهد که دو مسیر متفاوت وراثت به یک Subobject واحد اشاره می‌کنند.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://open-std.org\&sz=32)

open-std.org



نکته دیگر این است که مجاز شدن Virtual Inheritance در Constant Evaluation به معنای مجاز شدن تمام Castها نیست.

هر تبدیل نوع همچنان باید قواعد معمول ++C و محدودیت‌های Constant Expression را رعایت کند.

برای مثال، `static_cast` از یک Virtual Base به کلاس مشتق‌شده در شرایطی که تبدیل مربوطه از نظر قواعد زبان مجاز نیست، صرفاً به دلیل استفاده از `constexpr` معتبر نخواهد شد.

همچنین نباید پشتیبانی از Virtual Inheritance را با حذف محدودیت‌های مستقل مربوط به `reinterpret_cast` یا سایر عملیات غیرمجاز در Constant Expression اشتباه گرفت.

## **بررسی مثال‌های پیشرفته**

### **ارزیابی Diamond Inheritance در زمان کامپایل**

یکی از کاربردهای مستقیم این قابلیت، استفاده از ساختار Diamond در کلاس‌هایی است که باید در زمان کامپایل ساخته و بررسی شوند.

مثال زیر یک ساختار نسبتاً کامل‌تر را نشان می‌دهد:

```cpp
struct Entity {
    int id;

    constexpr explicit Entity(int value)
        : id(value) {}

    constexpr ~Entity() = default;
};

struct Printable : virtual Entity {
    constexpr Printable()
        : Entity(10) {}

    constexpr int get_id() const {
        return Entity::id;
    }

    constexpr ~Printable() = default;
};

struct Serializable : virtual Entity {
    constexpr Serializable()
        : Entity(20) {}

    constexpr int get_id() const {
        return Entity::id;
    }

    constexpr ~Serializable() = default;
};

struct Document : Printable, Serializable {
    int version;

    constexpr Document()
        : Entity(100),
          Printable(),
          Serializable(),
          version(1) {}

    constexpr int get_version() const {
        return version;
    }

    constexpr ~Document() = default;
};

constexpr Document doc{};

static_assert(doc.id == 100);
static_assert(doc.version == 1);
static_assert(doc.Printable::get_id() == 100);
static_assert(doc.Serializable::get_id() == 100);
```

در این ساختار:

- کلاس `Entity` به‌صورت Virtual Base استفاده شده است.
- کلاس‌های `Printable` و `Serializable` هر دو به یک `Entity` مشترک دسترسی دارند.
- کلاس `Document` مسئول مقداردهی `Entity` است.
- تمام ساختار می‌تواند در Constant Evaluation استفاده شود.

این الگو برای مدل‌سازی اشیایی که چند قابلیت مستقل دارند اما باید وضعیت مشترکی را نگهداری کنند، مفید است.

### **بررسی چند سطح Virtual Inheritance**

پشتیبانی جدید تنها به یک سطح وراثت محدود نیست.

می‌توان چندین لایه از کلاس‌های دارای Virtual Base ایجاد کرد و همچنان اشیای نهایی را در زمان کامپایل ساخت.

```cpp
struct Root {
    int value;

    constexpr explicit Root(int v)
        : value(v) {}

    constexpr ~Root() = default;
};

struct LayerA : virtual Root {
    constexpr LayerA() : Root(1) {}
    constexpr ~LayerA() = default;
};

struct LayerB : virtual Root {
    constexpr LayerB() : Root(2) {}
    constexpr ~LayerB() = default;
};

struct LayerC : LayerA {
    constexpr LayerC() = default;
    constexpr ~LayerC() = default;
};

struct LayerD : LayerB {
    constexpr LayerD() = default;
    constexpr ~LayerD() = default;
};

struct Final : LayerC, LayerD {
    constexpr Final() : Root(99) {}
    constexpr ~Final() = default;
};

constexpr Final object{};

static_assert(object.value == 99);
```

در این مثال، Virtual Base مشترک از طریق چندین لایه به کلاس نهایی می‌رسد.

با وجود پیچیدگی مسیرهای وراثت، تنها یک Subobject از `Root` در شیء نهایی وجود دارد.

این مثال همچنین نشان می‌دهد که Constructor کلاس‌های میانی لزوماً مالک مقداردهی Virtual Base نیستند؛ این مسئولیت به Most-Derived Class تعلق دارد.

### **استفاده از توابع عضو constexpr در ساختارهای مجازی**

یکی دیگر از جنبه‌های مهم P3533R2 این است که محدودیت مربوط به Virtual Base نباید مانع استفاده از توابع عضو `constexpr` شود.

برای مثال:

```cpp
struct Base {
    int value = 10;
};

struct Left : virtual Base {
    constexpr int get_value() const {
        return value;
    }
};

struct Right : virtual Base {
    constexpr int double_value() const {
        return value * 2;
    }
};

struct Derived : Left, Right {
};

constexpr Derived object{};

static_assert(object.get_value() == 10);
static_assert(object.double_value() == 20);
```

در این ساختار، توابع عضو کلاس‌های میانی به Virtual Base مشترک دسترسی دارند.

این قابلیت برای طراحی کلاس‌هایی که رفتارهای مختلف را از طریق چند Base Class دریافت می‌کنند، کاربردی است.

## **تعامل با سایر قابلیت‌های constexpr**

### **ارتباط با constexpr Constructor**

پیش از ++C26، وجود Virtual Base مانع `constexpr-suitable` بودن Constructor و Destructor کلاس می‌شد.

با تغییر جدید، این مانع حذف شده است.

در نتیجه، می‌توان Constructorهای زیر را در کلاس‌های دارای Virtual Base تعریف کرد:

- Default Constructor
- Parameterized Constructor
- Copy Constructor
- Move Constructor

البته هر Constructor همچنان باید قواعد معمول `constexpr` را رعایت کند.

برای مثال، اگر Constructor به عملیاتی وابسته باشد که در Constant Evaluation مجاز نیست، صرفاً اضافه‌کردن `constexpr` آن را به یک Constant Expression معتبر تبدیل نمی‌کند.

### **ارتباط با constexpr Destructor**

Destructorها نیز از این تغییر بهره می‌برند.

در ساختارهای Virtual Inheritance، تخریب Virtual Base باید توسط Most-Derived Object مدیریت شود.

این موضوع برای Constant Evaluator اهمیت دارد؛ زیرا باید بتواند ترتیب تخریب Subobjectها را دنبال کند و از تخریب چندباره Virtual Base مشترک جلوگیری کند.

همچنین اگر یک Destructor از عملیات غیرمجاز در Constant Evaluation استفاده کند، فراخوانی آن همچنان می‌تواند باعث نامعتبر شدن Constant Expression شود.

### **ارتباط با constexpr Virtual Functions**

باید میان دو مفهوم زیر تفاوت قائل شد:

- `virtual inheritance`: مکانیزمی برای اشتراک‌گذاری Base Subobjectها.
- `virtual functions`: مکانیزمی برای Dynamic Dispatch.

P3533R2 مستقیماً درباره Virtual Inheritance است، نه معرفی قابلیت جدیدی برای Virtual Functions.

قابلیت تعریف Virtual Functionهای `constexpr` از ++C20 وجود داشته است.

مثال زیر این دو مفهوم را در کنار هم نشان می‌دهد:

```cpp
struct Base {
    constexpr virtual int get_value() const {
        return 10;
    }

    constexpr virtual ~Base() = default;
};

struct Left : virtual Base {
    constexpr int get_value() const override {
        return 20;
    }
};

struct Right : virtual Base {
};

struct Derived : Left, Right {
};

constexpr Derived object{};

static_assert(object.get_value() == 20);
```

در این مثال، کلاس `Base` یک Virtual Base است و تابع `get_value` نیز یک Virtual Function محسوب می‌شود.

با این حال، این دو ویژگی مستقل از یکدیگر هستند.

نکته مهم این است که Dynamic Dispatch در Constant Evaluation نیز باید از محدودیت‌های مربوط به Dynamic Type و قواعد `core constant expression` پیروی کند.

### **ارتباط با std::is_constant_evaluated**

تابع `std::is_constant_evaluated` که از ++C20 در دسترس است، می‌تواند برای تشخیص مسیر اجرای Constant Evaluation استفاده شود.

این قابلیت به‌خودی‌خود با P3533R2 تغییر نمی‌کند، اما در طراحی کلاس‌های پیچیده‌ای که از Virtual Inheritance استفاده می‌کنند، همچنان کاربرد دارد.

برای مثال:

```cpp
#include <type_traits>

struct Base {
    int value;

    constexpr Base()
        : value(std::is_constant_evaluated() ? 100 : 10) {}
};

struct Left : virtual Base {
    constexpr Left() = default;
};

struct Right : virtual Base {
    constexpr Right() = default;
};

struct Derived : Left, Right {
    constexpr Derived() = default;
};

constexpr Derived object{};

static_assert(object.value == 100);
```

در این مثال، Constructor مربوط به `Base` در زمان Constant Evaluation اجرا می‌شود و مقدار `100` را انتخاب می‌کند.

در اجرای معمول برنامه، همان Constructor می‌تواند مقدار دیگری تولید کند.

بنابراین `constexpr` بودن یک ساختار لزوماً به معنای یکسان بودن نتیجه تمام مسیرهای اجرای آن نیست.

## **کاربردهای عملی و طراحی**

### **استفاده در کلاس‌های دارای چند قابلیت مستقل**

در طراحی سیستم‌های شیءگرا، گاهی چند Interface یا Base Class مختلف به یک وضعیت مشترک نیاز دارند.

برای مثال، یک کلاس ممکن است هم‌زمان قابلیت‌های زیر را داشته باشد:

- Serialization
- Validation
- Formatting
- Identification

اگر همه این قابلیت‌ها به یک Base مشترک وابسته باشند، Virtual Inheritance می‌تواند از ایجاد چند نسخه مستقل از وضعیت مشترک جلوگیری کند.

قابلیت جدید ++C26 اجازه می‌دهد چنین ساختارهایی در زمان کامپایل نیز ساخته و بررسی شوند.

### **استفاده در Compile-Time Configuration**

یکی دیگر از کاربردهای این ویژگی، طراحی ساختارهایی است که تنظیمات آن‌ها در زمان کامپایل تعیین می‌شود.

برای مثال، می‌توان یک ساختار وراثتی ایجاد کرد که اطلاعات مشترک را در یک Virtual Base نگهداری کند و قابلیت‌های مختلف را از طریق کلاس‌های میانی ارائه دهد.

```cpp
struct Configuration {
    int timeout;

    constexpr explicit Configuration(int t)
        : timeout(t) {}
};

struct NetworkConfig : virtual Configuration {
    constexpr NetworkConfig()
        : Configuration(30) {}
};

struct StorageConfig : virtual Configuration {
    constexpr StorageConfig()
        : Configuration(60) {}
};

struct ApplicationConfig : NetworkConfig, StorageConfig {
    constexpr ApplicationConfig()
        : Configuration(120) {}
};

constexpr ApplicationConfig config{};

static_assert(config.timeout == 120);
```

در این مثال، تنظیمات مشترک تنها یک بار در شیء نهایی نگهداری می‌شوند.

البته اگر هدف صرفاً ترکیب چند مقدار ساده در زمان کامپایل باشد، استفاده از Composition یا یک `struct` معمولی ممکن است طراحی ساده‌تر و قابل‌نگهداری‌تری ایجاد کند.

### **تأثیر بر Standard Library**

یکی از انگیزه‌های مهم P3533R2، فراهم‌کردن امکان گسترش `constexpr` در Standard Library است.

برخی از کلاس‌های کتابخانه استاندارد، مانند `std::ios_base` و ساختارهای مرتبط با Streamها، از Virtual Inheritance استفاده می‌کنند.

وجود محدودیت قبلی باعث می‌شد توسعه قابلیت‌های `constexpr` برای این ساختارها با مانع زبانی روبه‌رو شود.

با حذف این محدودیت، امکان حرکت به سمت موارد زیر فراهم می‌شود:

- گسترش عملیات `constexpr` در Streamها.
- امکان توسعه قابلیت‌های Constant Evaluation در `std::stringstream`.
- فراهم‌شدن زمینه برای استفاده گسترده‌تر از Stream Formatting در زمان کامپایل.
- امکان طراحی انواع Exception مرتبط با `<chrono>` با قابلیت‌های `constexpr` بیشتر.
- استفاده از `basic_istream_view` در سناریوهای Compile-Time Parsing.

باید توجه داشت که P3533R2 مستقیماً تمام این قابلیت‌های کتابخانه استاندارد را `constexpr` نمی‌کند.

این پیشنهاد تنها مانع زبانی مربوط به Virtual Inheritance را حذف می‌کند. برای `constexpr` شدن هر API در Standard Library، تغییرات مستقل کتابخانه‌ای و رعایت محدودیت‌های Constant Evaluation همچنان لازم هستند.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://open-std.org\&sz=32)

open-std.org



## **محدودیت‌ها و نکات مهم**

### **باقی ماندن محدودیت‌های Constant Expression**

مهم‌ترین نکته این است که P3533R2 تمام محدودیت‌های Constant Evaluation را حذف نمی‌کند.

برای مثال، موارد زیر همچنان باید بررسی شوند:

- استفاده از اشیای دارای Lifetime معتبر.
- جلوگیری از خواندن مقادیر مقداردهی‌نشده.
- رعایت قواعد مربوط به Dynamic Allocation.
- رعایت محدودیت‌های مربوط به Pointer و Reference.
- اجتناب از عملیات غیرمجاز مانند `reinterpret_cast` در Constant Expression.
- معتبر بودن تمام فراخوانی‌های تابع در Context موردنظر.

بنابراین ممکن است یک کلاس دارای Virtual Inheritance به‌درستی `constexpr` تعریف شده باشد، اما یک عملیات خاص روی آن همچنان در Constant Evaluation نامعتبر باشد.

### **تفاوت constexpr با consteval**

قابلیت جدید نباید با `consteval` اشتباه گرفته شود.

کلمه کلیدی `constexpr` اجازه می‌دهد یک تابع در صورت فراهم بودن شرایط، در زمان کامپایل ارزیابی شود.

اما `consteval` برای Immediate Function استفاده می‌شود و فراخوانی آن باید در Immediate Context معتبر باشد.

P3533R2 محدودیت Virtual Base را از قواعد مربوط به `constexpr`-suitable بودن حذف می‌کند؛ اما به معنای تغییر ماهیت `consteval` نیست.

همچنین Destructor همچنان نمی‌تواند با `consteval` اعلام شود.

### **Virtual Inheritance و Dynamic Allocation**

پشتیبانی از Virtual Inheritance به معنای آزادشدن تمام محدودیت‌های مدیریت حافظه نیست.

برای مثال، اگر یک کلاس دارای Virtual Base از Dynamic Allocation استفاده کند، عملیات تخصیص و آزادسازی حافظه باید با قواعد Constant Evaluation در استاندارد مربوطه سازگار باشند.

قابلیت Dynamic Allocation در Constant Evaluation از ++C20 وجود داشته است، اما همچنان محدودیت‌های مشخصی دارد.

بنابراین باید Virtual Inheritance را مستقل از Dynamic Allocation بررسی کرد.

### **تفاوت پشتیبانی زبانی و پشتیبانی کامپایلر**

پذیرفته‌شدن یک قابلیت در استاندارد به این معنا نیست که تمام نسخه‌های Compilerها بلافاصله از آن پشتیبانی می‌کنند.

برای استفاده عملی از این ویژگی باید موارد زیر بررسی شوند:

- نسخه Compiler.
- فعال بودن حالت استاندارد ++C26.
- میزان تکمیل پیاده‌سازی P3533R2.
- پشتیبانی از تمام الگوهای مورد استفاده در کد.

در نتیجه، صرف استفاده از گزینه‌ای مانند `-std=c++26` تضمین نمی‌کند که تمام قابلیت‌های مرتبط با Virtual Inheritance در Constant Evaluation به‌طور کامل پیاده‌سازی شده باشند.

### **بررسی Feature-Test Macro**

برای تشخیص پشتیبانی کامپایلر از این ویژگی، پیشنهاد P3533R2 یک Feature-Test Macro با نام زیر معرفی می‌کند:

```cpp
__cpp_constexpr_virtual_inheritance
```

در متن اولیه P3533R2 مقدار این Macro به‌صورت Placeholder یعنی `2025??L` درج شده بود.

در جریان پیاده‌سازی GCC، مقدار `202506L` برای این Macro پیشنهاد و استفاده شده است. این مقدار را نباید بدون بررسی نسخه نهایی استاندارد و مستندات Compiler، به‌عنوان مقدار تضمین‌شده در تمام پیاده‌سازی‌ها در نظر گرفت.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://open-std.org\&sz=32)

open-std.org+1



نمونه استفاده از Feature-Test Macro:

```cpp
#if defined(__cpp_constexpr_virtual_inheritance) && \
    __cpp_constexpr_virtual_inheritance >= 202506L

#define HAS_CONSTEXPR_VIRTUAL_INHERITANCE 1

#else

#define HAS_CONSTEXPR_VIRTUAL_INHERITANCE 0

#endif
```

این روش برای مدیریت سازگاری کد با Compilerهای مختلف مفید است.

با این حال، مقدار Macro باید مطابق مقدار رسمی منتشرشده توسط پیاده‌سازی موردنظر بررسی شود.

### **خطاهای رایج در استفاده از این قابلیت**

چند اشتباه رایج ممکن است هنگام استفاده از این ویژگی رخ دهد:

- تصور اینکه تمام توابع کلاس دارای Virtual Base خودبه‌خود قابل ارزیابی در زمان کامپایل هستند.
- تصور اینکه `constexpr` بودن Constructor به معنای مجاز بودن تمام عملیات داخل آن است.
- فراموش کردن اینکه Most-Derived Class مسئول مقداردهی Virtual Base است.
- فرض اینکه Constructor کلاس‌های میانی می‌توانند Virtual Base را در ساخت شیء نهایی مقداردهی کنند.
- اشتباه گرفتن Virtual Inheritance با Virtual Functionها.
- فرض اینکه تمام Castهای مرتبط با Virtual Base در Constant Expression مجاز هستند.
- تصور اینکه تمام قابلیت‌های `constexpr` مربوط به Streamها با پذیرش P3533R2 بلافاصله در Standard Library فعال شده‌اند.

### **توصیه‌های طراحی**

با وجود پشتیبانی جدید، استفاده از Virtual Inheritance باید بر اساس نیاز واقعی طراحی انجام شود.

این مکانیزم برای اشتراک‌گذاری یک Base Subobject در چند مسیر وراثت مفید است؛ اما پیچیدگی‌هایی در Constructorها، Destruction، Object Layout و ساختار کلی کلاس ایجاد می‌کند.

برای طراحی کلاس‌های مناسب Constant Evaluation بهتر است:

- تا حد امکان از Constructorهای ساده و قابل پیش‌بینی استفاده شود.
- مسئولیت مقداردهی Virtual Base در Most-Derived Class به‌درستی مدیریت شود.
- Destructorها از عملیات غیرمجاز در Constant Evaluation استفاده نکنند.
- در صورت امکان، Composition به‌عنوان جایگزینی ساده‌تر برای وراثت بررسی شود.
- رفتار کلاس با `static_assert` و تست‌های Compile-Time بررسی شود.
- وابستگی به جزئیات ABI و Object Layout در منطق قابل ارزیابی زمان کامپایل به حداقل برسد.

## **مقایسه رفتار در نسخه‌های مختلف ++C**

جدول زیر تفاوت وضعیت Virtual Inheritance در Constant Evaluation را نشان می‌دهد:

| قابلیت                                                      | ++C23 و قبل     | ++C26                                   |
| ----------------------------------------------------------- | --------------- | --------------------------------------- |
| تعریف Virtual Inheritance                                   | مجاز            | مجاز                                    |
| تعریف Constructor با `constexpr` در کلاس دارای Virtual Base | غیرمجاز         | مجاز                                    |
| تعریف Destructor با `constexpr` در کلاس دارای Virtual Base  | غیرمجاز         | مجاز                                    |
| ساخت شیء دارای Virtual Base در Constant Evaluation          | غیرمجاز         | مجاز                                    |
| تخریب چنین شیئی در Constant Evaluation                      | غیرمجاز         | مجاز                                    |
| دسترسی Compile-Time به Virtual Base                         | محدودیت ساختاری | مجاز با رعایت قواعد Constant Expression |
| استفاده از Diamond Inheritance در Constant Evaluation       | غیرمجاز         | مجاز                                    |
| حذف سایر محدودیت‌های Constant Expression                    | خیر             | خیر                                     |

نکته مهم این است که تفاوت اصلی ++C26 با نسخه‌های قبلی، حذف محدودیت ساختاری مربوط به Virtual Base است؛ نه تغییر قواعد اساسی Construction، Destruction یا وراثت مجازی.

## **جزئیات پیاده‌سازی در کامپایلرها**

### **تغییرات موردنیاز در Constant Evaluator**

پیاده‌سازی این ویژگی صرفاً با حذف یک خطای کامپایل امکان‌پذیر نیست.

کامپایلر باید بتواند ساختار کامل شیء دارای Virtual Base را در مدل داخلی Constant Evaluation نمایش دهد.

برای نمونه، در توضیحات پیاده‌سازی Clang که در P3533R2 ارائه شده است، اشیا به کمک ساختاری به نام `APValue` نمایش داده می‌شوند.

برای پشتیبانی از Virtual Inheritance، تغییرات زیر موردنیاز بوده‌اند:

- اجازه دادن به تعریف توابع `constexpr` در کلاس‌های دارای Virtual Base.
- پشتیبانی از Default Constructorهای کلاس‌های دارای Virtual Base.
- محاسبه Dynamic Type اشیا در Constant Evaluation.
- گسترش ساختار داخلی `APValue` برای نگهداری اطلاعات Virtual Baseها.
- ایجاد Subobjectهای مربوط به Virtual Base هنگام Construction شیء Most-Derived.
- مدیریت صحیح Destruction مربوط به Virtual Baseها.
- مدیریت Zero Initialization شیء نهایی.

این تغییرات نشان می‌دهند که Constant Evaluator باید بتواند ارتباط میان شیء نهایی و Virtual Baseهای آن را به‌درستی مدیریت کند.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://open-std.org\&sz=32)

open-std.org



### **وضعیت پیاده‌سازی در Compilerها**

پشتیبانی از ویژگی‌های جدید استاندارد ممکن است میان نسخه‌های مختلف Compilerها متفاوت باشد.

برای بررسی وضعیت پیاده‌سازی می‌توان منابع زیر را دنبال کرد:

- [Clang C++ Status](https://clang.llvm.org/cxx_status.html?utm_source=chatgpt.com) برای وضعیت پشتیبانی استاندارد در Clang.
- [GCC C++ Status](https://gcc.gnu.org/projects/cxx-status.html?utm_source=chatgpt.com) برای وضعیت پشتیبانی استاندارد در GCC.
- [متن رسمی P3533R2](https://wg21.link/P3533R2?utm_source=chatgpt.com) برای جزئیات پیشنهاد استانداردسازی.

همچنین [گزارش پیاده‌سازی P3533R2 در GCC](https://marc.info/?l=gcc-patches\&m=175076428529164\&w=2\&utm_source=chatgpt.com) جزئیات فنی تلاش برای اضافه‌کردن این قابلیت به GCC را ارائه می‌دهد.

برای استفاده در پروژه‌های واقعی، بهتر است یک نمونه کوچک شامل Construction، دسترسی به Virtual Base و Destruction را با نسخه دقیق Compiler و تنظیمات استاندارد موردنظر آزمایش کنید.

## **جمع‌بندی**

قابلیت `constexpr Virtual Inheritance` در ++C26 یکی از تغییرات مهم در توسعه قابلیت‌های Compile-Time زبان محسوب می‌شود.

پیش از این استاندارد، وجود Virtual Base باعث می‌شد Constructor و Destructor کلاس مربوطه نتوانند شرایط `constexpr-suitable` را رعایت کنند. این محدودیت حتی برای کلاس‌هایی با ساختار ساده و اعضای کاملاً قابل ارزیابی در زمان کامپایل نیز وجود داشت.

پیشنهاد P3533R2 این محدودیت را حذف کرد و امکان استفاده از Virtual Inheritance را در Constant Evaluation فراهم ساخت.

مهم‌ترین نتایج این تغییر عبارت‌اند از:

- امکان Construction و Destruction کلاس‌های دارای Virtual Base در زمان کامپایل.
- پشتیبانی از ساختارهای Diamond Inheritance در Constant Evaluation.
- امکان مدیریت Virtual Base مشترک در کلاس Most-Derived.
- امکان دسترسی به Virtual Baseها از مسیرهای مختلف وراثت.
- حذف محدودیت ساختاری Virtual Base از قواعد `constexpr-suitable`.
- فراهم‌شدن زمینه برای گسترش قابلیت‌های `constexpr` در Standard Library.

از دیدگاه طراحی زبان، اهمیت این تغییر تنها در پشتیبانی از یک نوع وراثت نیست؛ بلکه نشان‌دهنده حرکت ++C به سمت کاهش محدودیت‌های نحوی `constexpr` و تمرکز بیشتر بر معتبر بودن عملیات واقعی در Constant Evaluation است.

در نتیجه، توسعه‌دهندگان می‌توانند ساختارهای شیءگرای پیچیده‌تری را بدون نیاز به بازطراحی اجباری آن‌ها برای محدودیت‌های قدیمی `constexpr`، در زمان کامپایل استفاده کنند.

با این حال، انتخاب Virtual Inheritance همچنان باید بر اساس نیاز معماری نرم‌افزار انجام شود و نباید صرفاً به دلیل اضافه‌شدن پشتیبانی `constexpr` از آن استفاده کرد.

## **منابع و مراجع**

\- **پیشنهاد اصلی استانداردسازی:**

- [P3533R2 – constexpr virtual inheritance](https://open-std.org/JTC1/SC22/WG21/docs/papers/2025/p3533r2.html?utm_source=chatgpt.com)
- [P3533R1 – constexpr virtual inheritance](https://open-std.org/JTC1/SC22/WG21/docs/papers/2025/p3533r1.html?utm_source=chatgpt.com)

\- **اسناد استانداردسازی و وضعیت پذیرش:**

- [WG21 Mailing – P3533R2](https://wg21.org/mailing/?utm_source=chatgpt.com)
- [N5016 – WG21 Sofia 2025 Meeting Minutes](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/n5016.pdf?utm_source=chatgpt.com)

\- **مستندات زبان ++C:**

- [C++ Draft – constexpr](https://eel.is/c++draft/dcl.constexpr?utm_source=chatgpt.com)
- [C++ Draft – Constant Expressions](https://eel.is/c++draft/expr.const?utm_source=chatgpt.com)
- [C++ Draft – Virtual Bases](https://eel.is/c++draft/class.mi?utm_source=chatgpt.com)
- [C++ Draft – Initialization](https://eel.is/c++draft/class.base.init?utm_source=chatgpt.com)
- [C++ Draft – Destructors](https://eel.is/c++draft/class.dtor?utm_source=chatgpt.com)

\- **مستندات پیاده‌سازی:**

- [Clang C++ Status](https://clang.llvm.org/cxx_status.html?utm_source=chatgpt.com)
- [GCC C++ Status](https://gcc.gnu.org/projects/cxx-status.html?utm_source=chatgpt.com)
- [GCC P3533R2 Implementation Discussion](https://marc.info/?l=gcc-patches\&m=175076428529164\&w=2\&utm_source=chatgpt.com)

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>