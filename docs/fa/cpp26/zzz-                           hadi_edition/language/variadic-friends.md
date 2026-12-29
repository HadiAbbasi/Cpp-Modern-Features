<div align="center">

[🇺🇸 English](../../en/cpp26/variadic-friends.md) | [🇮🇷 فارسی](./variadic-friends.md)

</div>

---

# **معرفی Variadic Friend Declarations در ++C26**

## **مقدمه**

قابلیت **Variadic Friend Declarations** یکی از تغییرات کوچک اما کاربردی ++C26 است که امکان اعطای دسترسی `friend` به مجموعه‌ای از Typeها را از طریق یک `Parameter Pack` فراهم می‌کند.

این قابلیت با پیشنهاد استانداردسازی **P2893R3 – Variadic Friends** معرفی شده است و هدف اصلی آن برطرف کردن محدودیتی در سیستم `Friendship` زبان ++C است: پیش از این، نمی‌توانستیم با استفاده از یک `Parameter Pack` به‌صورت مستقیم به چندین Class مختلف دسترسی `friend` بدهیم.

برای درک اهمیت این قابلیت، ابتدا باید محدودیت روش قبلی را بررسی کنیم.

## **آشنایی با محدودیت Friendship در نسخه‌های قبلی ++C**

در ++C، با استفاده از `friend` می‌توان به یک Class یا Function اجازه داد به اعضای `private` و `protected` یک Class دیگر دسترسی داشته باشد.

برای مثال:

```cpp
class A {
    friend class B;

private:
    int value = 10;
};

class B {
public:
    void modify(A& obj) {
        obj.value = 20;
    }
};
```

در این مثال، Class `B` به دلیل اعلام `friend` در Class `A` می‌تواند به اعضای خصوصی آن دسترسی داشته باشد.

### **مشکل اعطای Friendship به چندین Type**

فرض کنید یک Class Template داریم که باید به چندین Class مختلف دسترسی `friend` بدهد.

در نسخه‌های قبلی ++C، می‌توانستیم چنین کاری را برای یک Type انجام دهیم:

```cpp
template <typename T>
class AccessController {
    friend T;
};
```

اما اگر بخواهیم تعداد Typeها را به‌صورت Variadic دریافت کنیم، با مشکل مواجه می‌شویم:

```cpp
template <typename... Ts>
class AccessController {
    friend Ts...; // Error before C++26
};
```

علت این خطا آن است که پیش از ++C26، دستور `friend` از `Pack Expansion` برای معرفی چندین Friend Type پشتیبانی نمی‌کرد.

در نتیجه، برای اعطای Friendship به چندین Type مجبور بودیم از روش‌های جایگزین، مانند تعریف Friend Declarationهای جداگانه یا طراحی مجدد ساختار Templateها استفاده کنیم.

قابلیت Variadic Friends این محدودیت را برطرف می‌کند.

## **معرفی Variadic Friend Declarations**

در ++C26 می‌توانیم از `Pack Expansion` مستقیماً در `Friend Declaration` استفاده کنیم.

شکل ساده این قابلیت به‌صورت زیر است:

```cpp
template <typename... Ts>
class AccessController {
    friend Ts...;
};
```

در این مثال، هنگام Instantiation شدن Class Template، تمام Typeهای موجود در Parameter Pack به‌عنوان Friend معرفی می‌شوند.

برای مثال:

```cpp
class A;
class B;
class C;

template <typename... Ts>
class AccessController {
    friend Ts...;

private:
    int value = 10;
};

using Controller = AccessController<A, B, C>;
```

در این مثال، نتیجه Friendship برای Specialization موردنظر معادل سه Declaration زیر است:

```cpp
friend A;
friend B;
friend C;
```

بنابراین Classهای `A`، `B` و `C` همگی به اعضای خصوصی Specialization مربوط به `AccessController<A, B, C>` دسترسی خواهند داشت.

نکته مهم این است که Friendship به خود Class Template به‌صورت عمومی اعطا نمی‌شود؛ بلکه به Typeهایی اعطا می‌شود که در Parameter Pack مربوط به هر Specialization قرار گرفته‌اند.

## **بررسی Syntax و قواعد زبان**

### **نحوه استفاده از Pack Expansion**

در قابلیت Variadic Friends، الگوی `Pack Expansion` یک `friend-type-specifier` است.

بنابراین می‌توانیم از Typeهای ساده، Typeهای وابسته به Template و حتی Typeهای Nested استفاده کنیم.

برای مثال:

```cpp
template <typename... Ts>
class AccessController {
    friend Ts...;
};
```

همچنین می‌توانیم چندین Friend Type را در یک Declaration معرفی کنیم:

```cpp
class A;
class B;
class C;

class Controller {
    friend A, B, C;
};
```

این Syntax نیز در ++C26 معتبر است.

در واقع، یکی از تصمیم‌های مهم در پیشنهاد P2893R3 این بود که امکان معرفی چندین Friend Type در یک Declaration فراهم شود؛ بنابراین قابلیت جدید صرفاً به افزودن Ellipsis محدود نمی‌شود.

### **معرفی Friend Typeهای وابسته به Template**

یکی از کاربردهای مهم این قابلیت، معرفی Friend Typeهایی است که از طریق یک Template Parameter به دست می‌آیند.

برای مثال:

```cpp
template <typename T>
class AccessController {
    friend typename T::Access;
};
```

در این مثال، Type تو‌در‌توی `Access` از Type ارسال‌شده به Template استخراج می‌شود.

با قابلیت Variadic Friends می‌توانیم این الگو را برای چندین Type گسترش دهیم:

```cpp
template <typename... Ts>
class AccessController {
    friend typename Ts::Access...;
};
```

در این حالت، برای هر Type موجود در Parameter Pack، Type تو‌در‌توی `Access` به‌عنوان Friend معرفی می‌شود.

البته هر Type ارسالی باید دارای چنین Nested Typeای باشد؛ در غیر این صورت، Instantiation مربوط به Template با خطا مواجه خواهد شد.

### **ترکیب چند Pack Expansion در یک Declaration**

یکی از قابلیت‌های جالب P2893R3 امکان استفاده از چندین Pack Expansion در یک Friend Declaration است.

برای مثال:

```cpp
template <typename... Ts, typename... Us>
class AccessController {
    friend Ts..., Us...;
};
```

در این مثال، تمام Typeهای موجود در هر دو Parameter Pack به‌عنوان Friend معرفی می‌شوند.

همچنین می‌توانیم از Typeهای Nested در کنار Typeهای معمولی استفاده کنیم:

```cpp
template <typename... Ts, typename... Us>
class AccessController {
    friend typename Ts::Access..., Us...;
};
```

در این مثال، اعضای Nested به‌دست‌آمده از Pack اول و Typeهای مستقیم Pack دوم همگی Friend خواهند بود.

## **تفاوت Friend Class و Friend Template**

برای استفاده صحیح از Variadic Friends باید بین دو مفهوم متفاوت تمایز قائل شویم:

- اعطای Friendship به یک Class یا مجموعه‌ای از Classها
- اعطای Friendship به یک Function Template یا Class Template

این دو مفهوم از نظر Syntax و Semantics یکسان نیستند.

### **اعطای Friendship به Class Template**

در ++C می‌توانیم یک Class Template را به‌عنوان Friend معرفی کنیم.

برای مثال:

```cpp
template <typename T>
class External;

class Internal {
    template <typename T>
    friend class External;
};
```

در این مثال، تمام Specializationهای Class Template به نام `External` به اعضای خصوصی `Internal` دسترسی دارند.

اما باید توجه کنیم که Variadic Friends برای گسترش Friend Typeها از طریق Pack Expansion طراحی شده است.

برای مثال:

```cpp
template <typename... Ts>
class Internal {
    friend Ts...;
};
```

در اینجا برخلاف مثال قبلی، `Ts`ها الزاماً Class Template نیستند؛ بلکه Typeهایی هستند که به‌عنوان Template Argument ارسال شده‌اند.

### **اعطای Friendship به Function Template**

اعطای Friendship به Function Template از قبل در ++C امکان‌پذیر بوده است.

برای مثال:

```cpp
class Data {
    template <typename T>
    friend void process(T);
};
```

در این مثال، Function Template به اعضای خصوصی Class `Data` دسترسی دارد.

اما قابلیت P2893R3 را نباید با Variadic Friend Functionها اشتباه گرفت.

این پیشنهاد، امکان Pack Expansion در Friend Type Declarationها را اضافه می‌کند؛ نه اینکه تمام محدودیت‌های مربوط به Friend Function Declarationها را تغییر دهد.

بنابراین Syntax زیر را نباید به‌عنوان قابلیتی که P2893R3 معرفی کرده است در نظر بگیریم:

```cpp
template <typename... Ts>
class Data {
    friend void process(Ts...); // Not Variadic Friend Type syntax
};
```

این Declaration یک Function Declaration با Parameter Pack است و قواعد خودش را دارد.

به بیان دقیق‌تر، موضوع اصلی P2893R3 اعطای Friendship به چندین Class Type است، نه تولید چندین Friend Function از طریق یک Function Template Pack.

## **بررسی رفتار Instantiation و Access Control**

### **زمان اعمال Friendship**

Friendship در زمان Instantiation شدن Class Template و بر اساس Typeهای موجود در Parameter Pack تعیین می‌شود.

برای مثال:

```cpp
class A;
class B;

template <typename... Ts>
class Container {
    friend Ts...;

private:
    int value = 100;
};

using MyContainer = Container<A, B>;
```

در این مثال، Specialization مربوط به `Container<A, B>` به هر دو Class یعنی `A` و `B` دسترسی خصوصی می‌دهد.

البته صرف معرفی Friendship به معنای ایجاد یک Object یا Instantiation از Typeهای Friend نیست.

این Declaration فقط قواعد Access Control را تغییر می‌دهد.

### **رفتار Pack خالی**

یکی از نکات مهم درباره Pack Expansion این است که ممکن است یک Parameter Pack خالی باشد.

برای مثال:

```cpp
template <typename... Ts>
class Container {
    friend Ts...;
};

using EmptyContainer = Container<>;
```

در این حالت، Pack Expansion هیچ Friend Declarationای تولید نمی‌کند.

بنابراین `Container<>` کاملاً معتبر است و هیچ Typeای به‌عنوان Friend معرفی نمی‌شود.

### **رفتار با Typeهای غیر Class**

نکته مهم دیگر این است که هر Type موجود در Parameter Pack الزاماً نباید یک Class باشد.

طبق قواعد Friendship، اگر یک `friend-type-specifier` به Typeای غیر از Class Type اشاره کند، نادیده گرفته می‌شود.

برای مثال:

```cpp
template <typename... Ts>
class Container {
    friend Ts...;
};

using MyContainer = Container<int, double>;
```

این مثال معتبر است؛ زیرا Declarationهای معادل زیر:

```cpp
friend int;
friend double;
```

نادیده گرفته می‌شوند.

اما اگر یک Type ناشناخته یا نامعتبر در Declaration وجود داشته باشد، ممکن است خطای Name Lookup یا Template Instantiation رخ دهد.

برای مثال:

```cpp
template <typename... Ts>
class Container {
    friend Ts...;
};

// Container<UnknownType> object; 
// Error: UnknownType has not been declared
```

در این مثال مشکل مربوط به Friendship نیست؛ بلکه Type ارسالی اصلاً قابل شناسایی نیست.

## **کاربردهای عملی Variadic Friends**

### **استفاده در Passkey Idiom**

یکی از کاربردهای مهم این قابلیت، گسترش الگوی طراحی Passkey است.

الگوی Passkey به ما اجازه می‌دهد دسترسی به یک عملیات خاص را فقط برای مجموعه مشخصی از Classها فراهم کنیم.

برای مثال، فرض کنید Classای داریم که یک عملیات حساس را ارائه می‌کند و فقط چند Class مشخص باید قادر به فراخوانی آن باشند.

پیاده‌سازی متداول این الگو با یک Passkey به شکل زیر است:

```cpp
class ServiceA;
class ServiceB;

template <typename T>
class Passkey {
    friend T;

    Passkey() = default;
};

class Service {
public:
    void execute(Passkey<ServiceA>) {
        // Perform the operation
    }

    void execute(Passkey<ServiceB>) {
        // Perform the operation
    }
};
```

در این طراحی، Constructor مربوط به Passkey خصوصی است و فقط Friend Class می‌تواند آن را فراخوانی کند.

بنابراین سایر Classها نمی‌توانند به‌راحتی یک Passkey معتبر ایجاد کنند.

اما اگر بخواهیم Passkey را برای تعداد متغیری از Classها طراحی کنیم، قابلیت جدید کار را ساده‌تر می‌کند:

```cpp
template <typename... Ts>
class Passkey {
    friend Ts...;

    Passkey() = default;
};

class ServiceA;
class ServiceB;
class ServiceC;

class Service {
public:
    void execute(Passkey<ServiceA>) {
        // Perform the operation
    }

    void execute(Passkey<ServiceB>) {
        // Perform the operation
    }

    void execute(Passkey<ServiceC>) {
        // Perform the operation
    }
};
```

در این مثال می‌توانیم یک Passkey برای مجموعه‌ای از Classهای مجاز تعریف کنیم.

نکته مهم این است که Passkey فقط یکی از مکانیزم‌های کنترل دسترسی است و نباید آن را یک سیستم امنیتی مستقل در نظر گرفت. صحت این الگو به نحوه طراحی Constructorها، API عمومی و مسیرهای ایجاد Object نیز وابسته است.

### **استفاده در الگوی CRTP**

یکی دیگر از کاربردهای معرفی‌شده در پیشنهاد P2893R3، ترکیب Variadic Friends با الگوی CRTP است.

در الگوی CRTP، یک Derived Class به‌عنوان Template Argument به Base Class ارسال می‌شود.

برای مثال:

```cpp
template <typename Derived>
class Base {
public:
    void update() {
        static_cast<Derived*>(this)->privateValue += 1;
    }
};

class Derived : public Base<Derived> {
    friend class Base<Derived>;

private:
    int privateValue = 0;
};
```

در این مثال، Base Class برای دسترسی به عضو خصوصی Derived Class به Friendship نیاز دارد.

حالا فرض کنید یک Dispatcher داریم که باید از چندین Base Class به‌صورت Variadic ارث‌بری کند.

در نسخه‌های قبلی ++C، می‌توانستیم از Pack Expansion برای ارث‌بری استفاده کنیم، اما نمی‌توانستیم همان Pack را مستقیماً در Friend Declaration به کار ببریم.

در ++C26 این مشکل برطرف شده است:

```cpp
template <typename Crtp, typename MsgT>
class Receiver {
public:
    void receive(MsgT) {
        static_cast<Crtp*>(this)->privateValue += 1;
    }
};

template <typename... MsgTs>
class Dispatcher :
    public Receiver<Dispatcher<MsgTs...>, MsgTs>...
{
    friend Receiver<Dispatcher<MsgTs...>, MsgTs>...;

private:
    int privateValue = 0;
};
```

در این مثال:

- کلاس `Dispatcher` از چندین `Receiver` ارث‌بری می‌کند.
- هر Base Class با Type پیام متفاوتی ساخته می‌شود.
- هر یک از Base Classها به اعضای خصوصی `Dispatcher` دسترسی دارد.

نکته مهم این است که Variadic Friends در این طراحی باعث می‌شود تعداد Friend Declarationها با تعداد Base Classها هماهنگ شود.

همچنین باید توجه داشت که در مثال‌های CRTP، سازگاری Typeهای ارسالی به Base Class و Friend Declaration اهمیت زیادی دارد؛ زیرا Friendship فقط زمانی برقرار است که Type معرفی‌شده دقیقاً با Class موردنظر مطابقت داشته باشد.

### **استفاده در Tuple و Product-like Abstractions**

یکی از زمینه‌های مناسب برای استفاده از Variadic Friends، طراحی ساختارهایی شبیه `std::tuple` است.

فرض کنید یک Container عمومی داریم که تعداد متغیری از Typeها را نگهداری می‌کند.

در چنین ساختاری ممکن است چندین Helper Class یا Component داخلی نیاز داشته باشند به اعضای خصوصی Container دسترسی داشته باشند.

برای مثال:

```cpp
template <typename... Ts>
class Tuple;

template <typename TupleType>
class TupleHelper;

template <typename... Ts>
class Tuple {
    friend TupleHelper<Tuple<Ts...>>;

private:
    // Internal tuple storage
};
```

در این مثال، یک Helper مشخص به Tuple دسترسی دارد.

اما اگر طراحی به‌گونه‌ای باشد که چندین Helper Type مختلف باید به Tuple دسترسی داشته باشند، می‌توانیم از Variadic Friends استفاده کنیم:

```cpp
template <typename... Ts>
class Tuple;

template <typename... Helpers>
class TupleAccess {
    friend Helpers...;

private:
    // Internal access-control mechanism
};
```

این الگو زمانی مفید است که یک Abstraction از چندین Component تشکیل شده باشد و بخواهیم مجموعه‌ای از Typeها را به‌عنوان بخش‌های مجاز سیستم معرفی کنیم.

البته باید توجه داشت که خود `std::tuple` در Standard Library الزاماً از این قابلیت استفاده نمی‌کند؛ این مثال صرفاً یک الگوی طراحی برای پیاده‌سازی Tuple-like Abstractions است.

### **استفاده در Serialization Frameworkها**

در Frameworkهای Serialization ممکن است بخواهیم چندین Serializer یا Adapter به اعضای خصوصی یک Class دسترسی داشته باشند.

برای مثال:

```cpp
template <typename... Serializers>
class Serializable {
    friend Serializers...;

private:
    int id = 0;
    double value = 0.0;
};
```

در این طراحی، Serializerهای ارسال‌شده به Template می‌توانند به اعضای خصوصی `Serializable` دسترسی داشته باشند.

این روش در Frameworkهایی مفید است که Serializerهای مختلفی برای فرمت‌های متفاوت مانند JSON، XML یا Binary دارند.

البته Friendship به‌تنهایی Serialization را پیاده‌سازی نمی‌کند؛ بلکه فقط دسترسی لازم را برای Componentهای موردنظر فراهم می‌کند.

### **استفاده در Operatorهای غیرعضو**

در طراحی برخی Classها، Operatorهای غیرعضو برای دسترسی به اعضای خصوصی به Friendship نیاز دارند.

برای مثال:

```cpp
class Number {
    friend Number operator+(const Number&, const Number&);

private:
    int value = 0;
};
```

این الگو در ++C کاملاً متداول است.

اما باید توجه داشت که Variadic Friends مستقیماً برای Pack Expansion در Friend Function Declarationها طراحی نشده است.

بنابراین اگر هدف شما تولید مجموعه‌ای از Friend Operatorها باشد، باید همچنان از روش‌های متداول Template و Function Declaration استفاده کنید.

قابلیت P2893R3 را نباید به‌عنوان جایگزینی عمومی برای Friend Function Templates در نظر گرفت.

## **محدودیت‌ها و نکات مهم**

### **تفاوت Friendship با Inheritance**

یکی از اشتباهات رایج این است که Friendship را مشابه Inheritance در نظر بگیریم.

در حالی که این دو مفهوم کاملاً متفاوت هستند.

در Inheritance، Derived Class از اعضای قابل‌دسترسی Base Class استفاده می‌کند.

اما در Friendship، یک Class مشخص اجازه دسترسی به اعضای خصوصی یا محافظت‌شده Class دیگر را دریافت می‌کند.

همچنین Friendship به‌صورت خودکار به Derived Classهای یک Friend منتقل نمی‌شود.

برای مثال:

```cpp
class A {
    friend class B;

private:
    int value = 10;
};

class B {
};

class C : public B {
public:
    void access(A& obj) {
        // obj.value = 20; // Error
    }
};
```

حتی اگر `C` از `B` ارث‌بری کند، نمی‌تواند از Friendship مربوط به `B` استفاده کند.

این قاعده در Variadic Friends نیز تغییری نمی‌کند.

### **عدم انتقال خودکار Friendship به Base و Derived Typeها**

فرض کنید یک Type به‌عنوان Friend معرفی شده است.

این موضوع به معنای اعطای Friendship به Base Classها یا Derived Classهای آن Type نیست.

Friendship فقط برای Typeهایی برقرار می‌شود که صریحاً معرفی شده‌اند.

بنابراین اگر به چندین Type مرتبط نیاز به دسترسی دارید، باید آن‌ها را به‌صورت صریح در Parameter Pack قرار دهید.

### **تفاوت Friend Declaration با Template Instantiation**

Friend Declaration به معنای ایجاد یا Instantiation کردن Typeهای معرفی‌شده نیست.

برای مثال:

```cpp
template <typename... Ts>
class Container {
    friend Ts...;
};
```

در اینجا Classهای موجود در `Ts` صرفاً به‌عنوان Friend معرفی می‌شوند.

این Declaration هیچ Object یا Instance جدیدی از آن Classها ایجاد نمی‌کند.

### **اهمیت Type Matching**

در طراحی Templateهای پیچیده باید دقت کنیم که Type معرفی‌شده در Friend Declaration دقیقاً همان Type موردنظر باشد.

برای مثال:

```cpp
template <typename T>
class Helper;

template <typename T>
class Container {
    friend Helper<T>;
};
```

در این مثال، فقط Specialization مربوط به `Helper<T>` Friend است.

این موضوع با معرفی تمام Specializationهای `Helper` متفاوت است.

در نتیجه، نباید Friendship یک Specialization مشخص را با Friendship کل Class Template اشتباه بگیریم.

## **بررسی ODR و Declaration Matching**

قواعد `One Definition Rule (ODR)` همچنان برای Class Templateها و Declarationهای مربوط به Friendship برقرار هستند.

قابلیت Variadic Friends این قواعد را حذف یا جایگزین نمی‌کند.

در طراحی Headerهای Template-based باید مراقب باشیم Declarationهای یک Template در Translation Unitهای مختلف با یکدیگر سازگار باشند.

همچنین در Friend Declarationهایی که به Typeهای وابسته به Template اشاره می‌کنند، باید به Name Lookup و نوع Declaration توجه داشته باشیم.

برای مثال:

```cpp
template <typename T>
class Container {
    friend T;
};
```

این Declaration از Type Parameter استفاده می‌کند و معتبر است.

اما شکل زیر معادل آن نیست:

```cpp
template <typename T>
class Container {
    friend class T; // Error
};
```

علت این تفاوت آن است که `class T` یک `elaborated-type-specifier` است و قواعد آن اجازه استفاده از Template Type Parameter را به این شکل نمی‌دهد.

بنابراین هنگام استفاده از Variadic Friends نیز باید تفاوت میان `friend T` و `friend class T` را در نظر داشته باشیم.

## **بررسی Feature-test Macro**

برای تشخیص پشتیبانی Compiler از Variadic Friends می‌توانیم از Feature-test Macro استاندارد استفاده کنیم.

نام این Macro به‌صورت زیر است:

```cpp
__cpp_variadic_friend
```

مقدار استانداردشده آن:

```cpp
202403L
```

برای مثال:

```cpp
#if defined(__cpp_variadic_friend) && \
    __cpp_variadic_friend >= 202403L

    // Variadic friends are supported

#else

    // Variadic friends are not supported

#endif
```

این روش برای نوشتن Libraryهایی که باید با چندین نسخه از Compiler کار کنند مفید است.

البته تعریف شدن Macro به‌تنهایی تضمین نمی‌کند که تمام Compilerها بدون مشکل از تمام قابلیت‌های مرتبط پشتیبانی کنند؛ برای پروژه‌های حساس بهتر است تست‌های Compile-time نیز داشته باشیم.

## **مقایسه روش قدیمی و روش جدید**

در جدول زیر تفاوت اصلی دو روش را مشاهده می‌کنیم:

| قابلیت                                    | پیش از ++C26         | ++C26                               |
| ----------------------------------------- | -------------------- | ----------------------------------- |
| Friend یک Class مشخص                      | پشتیبانی می‌شود      | پشتیبانی می‌شود                     |
| Friend یک Class Template                  | پشتیبانی می‌شود      | پشتیبانی می‌شود                     |
| Friend چند Class در یک Declaration        | پشتیبانی نمی‌شود     | پشتیبانی می‌شود                     |
| Pack Expansion در Friend Type Declaration | پشتیبانی نمی‌شود     | پشتیبانی می‌شود                     |
| استفاده از چند Pack Expansion             | پشتیبانی نمی‌شود     | پشتیبانی می‌شود                     |
| Friend Typeهای Nested وابسته به Template  | به‌صورت تکی ممکن است | به‌صورت Pack Expansion نیز ممکن است |

## **چه زمانی از Variadic Friends استفاده کنیم؟**

این قابلیت زمانی مفید است که یک Class Template باید به مجموعه‌ای از Typeها دسترسی خصوصی بدهد و تعداد این Typeها در زمان طراحی ثابت نیست.

مهم‌ترین موارد استفاده عبارت‌اند از:

- طراحی Passkeyهای Variadic برای کنترل دسترسی.
- پیاده‌سازی Frameworkهای مبتنی بر CRTP.
- طراحی Tuple و Product-like Abstractions.
- ساخت Serialization Frameworkهای مبتنی بر Template.
- طراحی Containerهایی که چندین Helper Class دارند.
- کاهش تکرار Friend Declarationها در Templateهای پیچیده.

در مقابل، اگر فقط یک یا دو Class مشخص به دسترسی خصوصی نیاز دارند، استفاده از Friend Declarationهای معمولی معمولاً خواناتر است.

همچنین نباید صرفاً برای استفاده از قابلیت جدید، تمام جزئیات داخلی یک Class را در اختیار تعداد زیادی از Typeها قرار دهیم. اعطای Friendship گسترده می‌تواند Encapsulation را تضعیف کند و وابستگی میان Componentها را افزایش دهد.

## **جمع‌بندی**

قابلیت Variadic Friend Declarations در ++C26 یک توسعه منطقی برای سیستم Template و Friendship زبان است.

پیش از این، `Pack Expansion` در بسیاری از ساختارهای زبان مانند Inheritance و `using-declaration` قابل استفاده بود، اما Friend Declarationها از این قابلیت پشتیبانی نمی‌کردند.

پیشنهاد P2893R3 این محدودیت را برطرف کرد و امکان معرفی چندین Friend Type را از طریق یک Parameter Pack فراهم ساخت.

مهم‌ترین مزیت این قابلیت، کاهش Boilerplate Code و ساده‌تر شدن طراحی Class Templateهایی است که با مجموعه‌ای از Typeهای همکار کار می‌کنند.

با این حال، باید به یاد داشته باشیم که Variadic Friends صرفاً یک قابلیت برای اعطای Friendship به چندین Type است و قواعد اصلی Access Control، ODR، Name Lookup و Template Instantiation همچنان برقرار هستند.

## **منابع و مراجع استاندارد**

- **پیشنهاد رسمی WG21:** [P2893R3 – Variadic Friends](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2893r3.html?utm_source=chatgpt.com)
- **مستندات زبان:** [cppreference – Friend declaration](https://cppreference.com/cpp/language/friend?utm_source=chatgpt.com)
- **سوابق بررسی و تصویب پیشنهاد:** [WG21 Mailing – P2893R3](https://wg21.org/mailing/?group=cwg\&group=direction\&group=ewg\&group=sg14\&group=sg15\&group=sg21\&group=sg6\&group=wg21\&mailing_scope=all\&sort=audience\&sort_direction=asc\&utm_source=chatgpt.com)

نسخه استاندارد مورد بحث: C++26 | Feature-test macro: \_\_cpp_variadic_friend = 202403L

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>