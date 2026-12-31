<div align="center">

[🇺🇸 English](../../en/cpp26/async-scopes.md) | [🇮🇷 فارسی](./async-scopes.md)

</div>

---

# **مفهوم Asynchronous Scopes در ++C26**

## **مقدمه**

یکی از چالش‌های مهم در برنامه‌نویسی Asynchronous، مدیریت Lifetime عملیات‌هایی است که به‌صورت هم‌زمان اجرا می‌شوند.

فرض کنید یک تابع چند عملیات Asynchronous را آغاز می‌کند و سپس به پایان می‌رسد. اگر این عملیات‌ها همچنان در حال اجرا باشند، ممکن است به منابعی دسترسی پیدا کنند که Lifetime آن‌ها تمام شده است.

برای مثال:

- یک Thread Pool ایجاد می‌کنیم.
- چند عملیات Asynchronous روی آن اجرا می‌کنیم.
- عملیات‌ها به متغیرهای محلی تابع دسترسی دارند.
- تابع قبل از پایان عملیات‌ها تمام می‌شود.
- متغیرهای محلی و حتی Thread Pool از بین می‌روند.
- عملیات‌های در حال اجرا ممکن است به حافظه آزادشده دسترسی پیدا کنند.

این مشکل می‌تواند به بروز خطاهایی مانند `Use-After-Free`، Race Condition و رفتار تعریف‌نشده (Undefined Behavior) منجر شود.

در ++C26، قابلیت جدیدی با نام **Asynchronous Scopes** معرفی شده است که با هدف مدیریت Lifetime عملیات‌های Asynchronous و فراهم کردن زیرساخت لازم برای Structured Concurrency طراحی شده است.

این قابلیت در قالب امکاناتی از کتابخانه استاندارد و در ارتباط با Sender/Receiver Execution Model ارائه می‌شود.

دو مقاله مهم WG21 در شکل‌گیری این قابلیت عبارت‌اند از:

- [P3149R11 – async_scope: Creating scopes for non-sequential concurrency](https://wg21.link/P3149R11?utm_source=chatgpt.com)
- [P3815R1 – Add scope_association concept to P3149](https://wg21.link/P3815R1?utm_source=chatgpt.com)

مقاله P3149R11 در ژوئن ۲۰۲۵ برای ++C26 تصویب شد. مقاله P3815R1 نیز در نوامبر ۲۰۲۵ با هدف بهبود مدل مدیریت Association به تصویب رسید. بنابراین، نسخه نهایی طراحی باید با در نظر گرفتن تغییرات هر دو مقاله بررسی شود.

## **مفهوم Structured Concurrency**

### **مشکل اصلی در Unstructured Concurrency**

برای درک ضرورت Asynchronous Scopes ابتدا باید تفاوت دو مفهوم Structured Concurrency و Unstructured Concurrency را بشناسیم.

در مدل Unstructured Concurrency، عملیات‌های Asynchronous می‌توانند بدون ارتباط مشخص با Scope عملیات ایجادکننده اجرا شوند.

برای مثال، فرض کنید تابعی داریم که چند عملیات را با استفاده از یک Thread Pool اجرا می‌کند:

```cpp
void processItems() {
    ThreadPool pool{8};

    std::vector<int> items{1, 2, 3, 4, 5};

    for (int item : items) {
        startDetached([&pool, item] {
            process(item);
        });
    }
}
```

در این مثال، عملیات‌ها به‌صورت Detached اجرا می‌شوند.

مشکل اینجاست که تابع `processItems` هیچ اطلاعی از زمان پایان عملیات‌های ایجادشده ندارد.

وقتی تابع تمام شود، متغیر `pool` از بین می‌رود؛ درحالی‌که ممکن است عملیات‌های Asynchronous هنوز در حال اجرا باشند.

حتی اگر عملیات‌ها از طریق Reference به متغیرهای محلی دسترسی داشته باشند، پس از پایان Lifetime آن متغیرها، دسترسی به آن‌ها معتبر نخواهد بود.

البته در مثال بالا، نحوه مدیریت Lifetime خود Thread Pool نیز به پیاده‌سازی آن وابسته است؛ اما مسئله اصلی همچنان پابرجاست: مالک عملیات‌های Asynchronous نمی‌داند چه زمانی می‌تواند منابع مورد استفاده آن‌ها را آزاد کند.

### **راهکار Structured Concurrency**

در مدل Structured Concurrency، عملیات‌های Asynchronous باید به یک Scope مشخص تعلق داشته باشند.

این Scope مسئول دنبال کردن عملیات‌های مرتبط با خود است و می‌تواند تا پایان تمام آن‌ها منتظر بماند.

به بیان ساده، عملیات‌های Asynchronous دیگر نباید بدون نظارت و ارتباط با مالک خود رها شوند.

برای درک بهتر، ساختار زیر را در نظر بگیرید:

```plaintext
Parent Scope
│
├── Task A
│
├── Task B
│
├── Task C
│
└── Task D
```

در این ساختار، چهار عملیات به یک Scope تعلق دارند.

Scope می‌داند چند عملیات هنوز فعال هستند و می‌تواند زمانی که تمام آن‌ها به پایان رسیدند، اعلام کند که منابع مورد استفاده آن‌ها دیگر نیازی به محافظت ندارند.

البته این رابطه الزاماً به معنای یک درخت ثابت از Taskها نیست. در طراحی ++C26، Association میان Senderها و Scopeها امکان مدیریت مجموعه‌ای پویا از عملیات‌ها را فراهم می‌کند.

### **ارتباط Parent و Child Task**

در Structured Concurrency معمولاً یک عملیات اصلی می‌تواند عملیات‌های فرزند ایجاد کند.

برای مثال:

```plaintext
Parent Task
│
├── Child Task A
│   ├── Subtask A1
│   └── Subtask A2
│
├── Child Task B
│
└── Child Task C
```

در این مدل، Parent Task باید بتواند Lifetime عملیات‌های فرزند را مدیریت کند.

اگر Child Task دیگری ایجاد کند، آن عملیات نیز باید در مدیریت Lifetime مربوطه مشارکت داشته باشد.

در نتیجه، پایان Parent Task نباید باعث از بین رفتن منابعی شود که هنوز توسط Child Taskها استفاده می‌شوند.

در ++C26، Asynchronous Scopes ابزارهایی برای ایجاد چنین ارتباطی در مدل Sender/Receiver فراهم می‌کنند.

### **مفهوم Scope Completion**

یکی از مهم‌ترین ویژگی‌های Structured Concurrency، اطمینان از پایان عملیات‌های مرتبط پیش از آزادسازی منابع است.

برای رسیدن به این هدف، باید بتوانیم:

- عملیات جدید را به Scope اضافه کنیم.
- از اضافه شدن عملیات جدید در زمان Shutdown جلوگیری کنیم.
- تعداد عملیات‌های در حال اجرا را دنبال کنیم.
- منتظر پایان تمام عملیات‌ها بمانیم.
- در صورت نیاز، درخواست Cancellation ارسال کنیم.

این مسئولیت‌ها اساس طراحی Asynchronous Scopes هستند.

## **معرفی Asynchronous Scopes در ++C26**

### **امکانات اصلی**

مقاله P3149R11 امکانات اصلی زیر را به فضای نام `std::execution` اضافه می‌کند:

| قابلیت                  | مسئولیت                                          |
| ----------------------- | ------------------------------------------------ |
| `simple_counting_scope` | شمارش و مدیریت Lifetime عملیات‌ها                |
| `counting_scope`        | مدیریت Lifetime همراه با قابلیت Cancellation     |
| `scope_token`           | برقراری ارتباط میان عملیات و Scope               |
| `associate`             | ایجاد Association میان Sender و Scope            |
| `spawn`                 | شروع فوری عملیات در Scope                        |
| `spawn_future`          | شروع فوری عملیات و فراهم کردن دسترسی به نتیجه آن |

مقاله P3815R1 نیز مفهوم `scope_association` را برای مدیریت بهتر Associationها به این طراحی اضافه می‌کند.

تمام این امکانات در فضای نام `std::execution` قرار دارند و از Header زیر استفاده می‌کنند:

```cpp
#include <execution>
```

نکته مهم این است که Asynchronous Scopes یک مکانیزم مستقل برای اجرای Threadها نیستند. وظیفه آن‌ها مدیریت ارتباط و Lifetime عملیات‌هایی است که با استفاده از Sender/Receiver اجرا می‌شوند.

به همین دلیل، برای درک کامل این قابلیت باید با مفاهیم Sender، Receiver، Scheduler، Environment و Operation State آشنا باشید.

## **معرفی simple_counting_scope**

### **مفهوم simple_counting_scope**

نوع `std::execution::simple_counting_scope` ساده‌ترین Scope ارائه‌شده در این طراحی است.

وظیفه آن دنبال کردن تعداد عملیات‌هایی است که به Scope متصل شده‌اند و هنوز به پایان نرسیده‌اند.

برای مثال، فرض کنید پنج عملیات Asynchronous را به یک Scope متصل کرده‌ایم.

```plaintext
simple_counting_scope
│
├── Task A  [Running]
├── Task B  [Running]
├── Task C  [Completed]
├── Task D  [Running]
└── Task E  [Completed]
```

در این وضعیت، تعداد عملیات‌های فعال برابر با سه است.

هر زمان یکی از عملیات‌ها به پایان برسد، Association مربوط به آن آزاد می‌شود و شمارنده Scope کاهش پیدا می‌کند.

زمانی که تعداد عملیات‌های فعال به صفر برسد، Scope می‌تواند عملیات `join` را تکمیل کند.

### **رابط عمومی simple_counting_scope**

رابط اصلی این کلاس به شکل زیر است:

```cpp
namespace std::execution {

    class simple_counting_scope {
    public:
        simple_counting_scope() noexcept;

        ~simple_counting_scope();

        token get_token() noexcept;

        void close() noexcept;

        sender auto join() noexcept;
    };

}
```

این کد صرفاً نمایش خلاصه‌ای از Interface است؛ تعریف کامل `token` و جزئیات استاندارد در Specification قرار دارند.

### **آشنایی با get_token**

متد `get_token` یک Token مربوط به Scope برمی‌گرداند.

این Token برای ایجاد Association میان عملیات Asynchronous و Scope استفاده می‌شود.

برای مثال:

```cpp
std::execution::simple_counting_scope scope;

auto token = scope.get_token();
```

در ادامه می‌توان Token را به عملیات‌های مختلف ارسال کرد تا Lifetime آن‌ها تحت مدیریت Scope قرار بگیرد.

نکته مهم این است که Token مالک Scope نیست؛ بلکه یک Handle برای دسترسی به سازوکار Association مربوط به آن است.

بنابراین، Lifetime خود Scope باید به‌اندازه کافی طولانی باشد تا تمام عملیات‌های وابسته به آن پایان پیدا کنند.

### **آشنایی با close**

متد `close` امکان ایجاد Associationهای جدید را متوقف می‌کند.

```cpp
scope.close();
```

پس از اجرای این متد، تلاش‌های جدید برای اتصال عملیات به Scope موفق نخواهند بود.

به عبارت دیگر، Scope دیگر عملیات جدیدی را نمی‌پذیرد؛ اما عملیات‌هایی که قبلاً به آن متصل شده‌اند همچنان می‌توانند اجرا شوند.

این قابلیت برای پیاده‌سازی Shutdown بسیار مهم است.

### **آشنایی با join**

متد `join` یک Sender برمی‌گرداند که پس از پایان تمام عملیات‌های متصل به Scope تکمیل می‌شود.

```cpp
auto completion = scope.join();
```

نکته مهم این است که فراخوانی `join()` به‌تنهایی باعث انتظار نمی‌شود.

این متد صرفاً یک Sender ایجاد می‌کند.

برای اجرای واقعی عملیات انتظار، باید Sender مربوطه به یک Receiver متصل و شروع شود.

برای مثال:

```cpp
std::this_thread::sync_wait(scope.join());
```

پس از شروع Sender مربوط به `join`، تکمیل آن تا زمانی که تعداد Associationهای فعال به صفر برسد به تعویق می‌افتد.

در صورتی که Scope هنوز باز باشد، امکان ایجاد Associationهای جدید نیز وجود دارد. این رفتار برای پشتیبانی از عملیات‌هایی که در حین اجرای عملیات‌های دیگر ایجاد می‌شوند اهمیت دارد.

به همین دلیل، در فرآیند Shutdown معمولاً ابتدا `close()` و سپس `join()` را اجرا می‌کنیم.

### **مدیریت Lifetime در Destructor**

یکی از نکات مهم در طراحی این کلاس، رفتار Destructor آن است.

اگر `simple_counting_scope` در وضعیتی Destroy شود که هنوز عملیات‌های متصل به آن پایان نیافته‌اند، استاندارد فراخوانی `std::terminate()` را الزامی می‌کند.

بنابراین، نباید تصور کنیم که Destructor به‌صورت خودکار منتظر پایان عملیات‌ها می‌ماند.

این کلاس دارای Destructor همگام است و برای مدیریت پایان Asynchronous باید از `join` استفاده کنیم.

همچنین، این کلاس Copyable و Movable نیست.

این محدودیت به حفظ اعتبار Referenceهایی که Tokenها به Scope دارند کمک می‌کند.

## **بررسی State Machine در simple_counting_scope**

### **وضعیت‌های مختلف Scope**

یک `simple_counting_scope` در طول Lifetime خود می‌تواند در وضعیت‌های مختلفی قرار بگیرد:

| State                | مفهوم                                                                 |
| -------------------- | --------------------------------------------------------------------- |
| `unused`             | Scope هنوز هیچ Association فعالی ندارد و استفاده نشده است.            |
| `open`               | Scope در حال مدیریت عملیات‌هاست.                                      |
| `closed`             | Scope بسته شده و عملیات جدید نمی‌پذیرد.                               |
| `open-and-joining`   | عملیات Join آغاز شده، اما Scope هنوز امکان پذیرش عملیات جدید را دارد. |
| `closed-and-joining` | Scope بسته شده و منتظر پایان عملیات‌های موجود است.                    |
| `unused-and-closed`  | Scope بدون عملیات فعال بسته شده است.                                  |
| `joined`             | تمام عملیات‌های متصل به Scope پایان یافته‌اند.                        |

برای درک بهتر، چرخه عمر معمول را در نظر بگیرید:

**unused**

ساخت اولیه Scope

اولین Association

**open**

پذیرش عملیات‌های جدید

close()

**closed**

بدون عملیات فعال

join() + start

**open-and-joining**

Join در حال انتظار

بسته شدن و رسیدن شمارنده به صفر

Completed

**joined**

تمام عملیات‌ها پایان یافته‌اند.

این نمودار یک نمایش ساده‌شده از چرخه عمر Scope است و تمام انتقال‌های ممکن را نمایش نمی‌دهد.

### **ارتباط State و Counter**

یکی از نکات مهم این طراحی، ترکیب State Machine با شمارش عملیات‌های فعال است.

برای مثال، اگر Scope در وضعیت `open-and-joining` قرار داشته باشد، ممکن است هنوز عملیات جدیدی به آن متصل شود.

این ویژگی برای سناریوهایی ضروری است که یک عملیات در حین اجرا، عملیات‌های فرزند جدیدی ایجاد می‌کند.

اما وقتی Scope بسته شود، هیچ Association جدیدی پذیرفته نمی‌شود.

در نتیجه، پس از پایان آخرین عملیات فعال، Scope به وضعیت `joined` منتقل می‌شود.

## **معرفی counting_scope**

### **تفاوت counting_scope با simple_counting_scope**

نوع `std::execution::counting_scope` امکانات `simple_counting_scope` را به همراه قابلیت Cancellation ارائه می‌کند.

به عبارت دیگر، علاوه بر دنبال کردن تعداد عملیات‌های فعال، امکان ارسال درخواست توقف به تمام عملیات‌های متصل به Scope نیز فراهم شده است.

رابط اصلی این کلاس به شکل زیر است:

```cpp
namespace std::execution {

    class counting_scope {
    public:
        counting_scope() noexcept;

        ~counting_scope();

        token get_token() noexcept;

        void close() noexcept;

        void request_stop() noexcept;

        sender auto join() noexcept;
    };

}
```

تفاوت مهم این دو کلاس را می‌توان به شکل زیر خلاصه کرد:

| قابلیت                       | simple_counting_scope | counting_scope |
| ---------------------------- | --------------------- | -------------- |
| شمارش عملیات‌های فعال        | بله                   | بله            |
| جلوگیری از Association جدید  | بله                   | بله            |
| انتظار برای پایان عملیات‌ها  | بله                   | بله            |
| درخواست Cancellation گروهی   | خیر                   | بله            |
| دریافت Stop Request از Scope | خیر                   | بله            |

### **آشنایی با request_stop**

متد `request_stop` درخواست توقف عملیات‌های متصل به Scope را ارسال می‌کند.

```cpp
scope.request_stop();
```

این متد از یک Stop Source داخلی استفاده می‌کند.

Senderهایی که از Token این Scope استفاده می‌کنند، Stop Token مربوط به Scope را نیز در Environment خود دریافت می‌کنند.

در نتیجه، درخواست توقف می‌تواند به عملیات‌های فعال منتقل شود.

البته باید به یک نکته مهم توجه کنیم:

**ارسال Stop Request به معنای متوقف شدن فوری عملیات نیست.**

Cancellation در مدل Sender/Receiver مبتنی بر همکاری (Cooperative Cancellation) است.

یعنی عملیات باید قابلیت دریافت و پردازش درخواست توقف را داشته باشد.

اگر عملیات به درخواست توقف توجه نکند، ممکن است همچنان به اجرای خود ادامه دهد.

### **تفاوت close و request_stop**

این دو متد وظایف متفاوتی دارند و نباید آن‌ها را جایگزین یکدیگر در نظر گرفت.

| متد              | مسئولیت                                                                                    |
| ---------------- | ------------------------------------------------------------------------------------------ |
| `close()`        | جلوگیری از پذیرش عملیات‌های جدید                                                           |
| `request_stop()` | درخواست توقف عملیات‌های موجود و عملیات‌هایی که از قبل یا در چارچوب Association معتبر هستند |

برای مثال، ممکن است بخواهیم پذیرش عملیات جدید را متوقف کنیم، اما اجازه دهیم عملیات‌های فعلی با موفقیت به پایان برسند.

در این حالت فقط `close()` را اجرا می‌کنیم.

اما اگر قصد داشته باشیم عملیات‌های موجود را نیز متوقف کنیم، باید `request_stop()` را فراخوانی کنیم.

### **ترتیب Shutdown**

برای متوقف کردن یک Scope و انتظار برای پایان عملیات‌های آن، می‌توانیم از ترتیب زیر استفاده کنیم:

```cpp
scope.request_stop();

scope.close();

std::this_thread::sync_wait(scope.join());
```

در این مثال:

- ابتدا درخواست Cancellation ارسال می‌شود.
- سپس Scope بسته می‌شود.
- در نهایت منتظر پایان تمام عملیات‌های متصل می‌مانیم.

این ترتیب برای پیاده‌سازی Shutdown بسیار کاربردی است.

البته اگر قرار است عملیات‌ها بدون Cancellation طبیعی تمام شوند، می‌توانیم `request_stop()` را حذف کنیم.

## **مفهوم Scope Token**

### **چرا به Token نیاز داریم؟**

یکی از اهداف طراحی Asynchronous Scopes این است که عملیات‌های مختلف بتوانند بدون نیاز به دسترسی مستقیم به خود Scope، به آن متصل شوند.

برای همین مفهوم `scope_token` طراحی شده است.

Token یک Handle است که امکان ایجاد Association میان Sender و Scope را فراهم می‌کند.

برای مثال:

```cpp
std::execution::counting_scope scope;

auto token = scope.get_token();
```

اکنون می‌توانیم Token را در اختیار بخش‌های مختلف برنامه قرار دهیم.

```cpp
auto token = scope.get_token();

startOperationA(token);
startOperationB(token);
startOperationC(token);
```

هر بخش می‌تواند عملیات خودش را به Scope متصل کند.

در نتیجه، نیازی نیست تمام بخش‌های برنامه مستقیماً به شیء Scope دسترسی داشته باشند.

### **اجزای اصلی scope_token**

در طراحی P3149R11، مفهوم `scope_token` بر اساس سه عملیات اصلی شکل گرفته است:

- `wrap`
- `try_associate`
- `disassociate`

این عملیات‌ها مسئولیت‌های متفاوتی دارند.

**عملیات wrap**

این عملیات یک Sender دریافت می‌کند و امکان تغییر رفتار آن را فراهم می‌کند.

برای مثال، `counting_scope` از این قابلیت برای اضافه کردن Stop Token مربوط به Scope به Environment عملیات استفاده می‌کند.

**عملیات try_associate**

این عملیات تلاش می‌کند یک Association جدید با Scope ایجاد کند.

در صورت موفقیت، مقدار `true` و در صورت شکست، مقدار `false` برمی‌گرداند.

**عملیات disassociate**

این عملیات Association ایجادشده را آزاد می‌کند و باعث کاهش شمارنده عملیات‌های فعال می‌شود.

هر Association موفق باید دقیقاً یک بار آزاد شود.

عدم رعایت این قرارداد می‌تواند به رفتار تعریف‌نشده منجر شود.

### **مفهوم scope_association در P3815R1**

مقاله P3815R1 یک تغییر مهم در مدل داخلی Association ارائه می‌کند.

در نسخه P3149R11، متد `try_associate` مقدار Boolean برمی‌گرداند و مسئولیت فراخوانی `disassociate` بر عهده کدی است که Association را ایجاد کرده است.

مقاله P3815R1 پیشنهاد می‌کند به‌جای Boolean از یک نوع RAII با نام `scope_association` استفاده شود.

تعریف Concept پیشنهادی به شکل زیر است:

```cpp
template <class Assoc>
concept scope_association =
    movable<Assoc> &&
    default_initializable<Assoc> &&
    requires(Assoc assoc) {
        { static_cast<bool>(assoc) } noexcept;
        { assoc.try_associate() } -> same_as<Assoc>;
    };
```

در این مدل، Association یک Handle مستقل است.

اگر Handle معتبر باشد، نشان‌دهنده یک Association فعال است.

وقتی Handle Destroy شود، Association مربوطه نیز آزاد می‌شود.

در نتیجه، مسئولیت مدیریت جفت عملیات‌های `try_associate` و `disassociate` به یک شیء RAII منتقل می‌شود.

این طراحی چند مزیت دارد:

- کاهش نیاز به نگهداری Booleanهای اضافی در Operation Stateها.
- کاهش تعداد عملیات‌های Copy و Move.
- ساده‌تر شدن مدیریت Exception.
- کاهش احتمال فراموش کردن آزادسازی Association.
- ساده‌تر شدن پیاده‌سازی Sender/Receiverهای سفارشی.

بنابراین، هنگام مطالعه Specification نهایی باید میان نسخه اولیه P3149R11 و اصلاحات P3815R1 تفاوت قائل شویم.

## **معرفی associate**

### **مفهوم associate**

تابع `std::execution::associate` برای ایجاد Association میان یک Sender و یک Scope Token استفاده می‌شود.

شکل کلی استفاده از آن به صورت زیر است:

```cpp
auto associatedSender =
    std::execution::associate(sender, token);
```

این عملیات به‌تنهایی Sender را اجرا نمی‌کند.

وظیفه آن ایجاد یک Sender جدید است که Lifetime آن تحت مدیریت Scope قرار می‌گیرد.

در صورت موفقیت Association، Sender جدید رفتار اصلی Sender ورودی را حفظ می‌کند، اما Lifetime آن نیز با Scope مرتبط خواهد بود.

اگر Association ناموفق باشد، Sender حاصل به‌صورت `set_stopped()` تکمیل می‌شود.

### **تفاوت associate و spawn**

این دو عملیات از نظر مسئولیت متفاوت هستند.

| ویژگی             | associate | spawn |
| ----------------- | --------- | ----- |
| ایجاد Association | بله       | بله   |
| شروع فوری عملیات  | خیر       | بله   |
| خروجی             | Sender    | void  |
| امکان Composition | بله       | خیر   |
| مدیریت Lifetime   | بله       | بله   |

برای مثال، فرض کنید می‌خواهیم یک Sender را به Scope متصل کنیم، اما اجرای آن را به بخش دیگری از برنامه واگذار کنیم.

در این حالت `associate` انتخاب مناسبی است.

اما اگر بخواهیم عملیات بلافاصله شروع شود و Scope مسئول دنبال کردن Lifetime آن باشد، از `spawn` استفاده می‌کنیم.

### **مدیریت Association در Operation State**

یکی از نکات فنی مهم این قابلیت، زمان آزادسازی Association است.

Association نباید پیش از Destroy شدن Operation State آزاد شود.

دلیل این موضوع آن است که ممکن است Operation State در Destructor خود هنوز به منابع محافظت‌شده توسط Scope دسترسی داشته باشد.

بنابراین، آزادسازی Association باید آخرین مرحله Destroy شدن Operation State باشد.

این موضوع از ایجاد Race Condition میان پایان عملیات و آزادسازی منابع جلوگیری می‌کند.

## **معرفی spawn**

### **مفهوم spawn**

یکی از مهم‌ترین امکانات Asynchronous Scopes، عملیات `std::execution::spawn` است.

این عملیات یک Sender دریافت می‌کند و تلاش می‌کند آن را به Scope متصل کند.

در صورت موفقیت، Sender بلافاصله Start می‌شود.

شکل کلی آن به صورت زیر است:

```cpp
std::execution::spawn(sender, token);
```

این عملیات برای اجرای تعداد متغیری از Taskها بسیار مفید است.

برای مثال، فرض کنید تعداد عملیات‌هایی که باید اجرا شوند، از قبل مشخص نیست و در زمان اجرا تعیین می‌شود.

در چنین شرایطی، ساختن یک `when_all` با تعداد ثابت ورودی‌ها همیشه امکان‌پذیر نیست.

با `spawn` می‌توانیم عملیات‌ها را به‌صورت پویا ایجاد کنیم و همه آن‌ها را تحت مدیریت یک Scope قرار دهیم.

### **نحوه استفاده از spawn**

فرض کنید Senderهای مختلفی داریم که باید روی یک Scheduler اجرا شوند.

```cpp
namespace ex = std::execution;

void processItems() {
    ex::static_thread_pool pool{8};

    ex::simple_counting_scope scope;

    auto scheduler = pool.get_scheduler();

    for (int i = 0; i < 100; ++i) {
        auto sender =
            ex::on(scheduler, some_work(i));

        ex::spawn(
            std::move(sender),
            scope.get_token()
        );
    }

    std::this_thread::sync_wait(scope.join());
}
```

این مثال شکل کلی استفاده از `spawn` را نشان می‌دهد.

در اینجا:

- یک Thread Pool ایجاد می‌کنیم.
- یک Scope برای مدیریت عملیات‌ها ایجاد می‌کنیم.
- صد عملیات Asynchronous می‌سازیم.
- هر عملیات را به Scope متصل و شروع می‌کنیم.
- در پایان منتظر پایان تمام عملیات‌ها می‌مانیم.

در یک پیاده‌سازی واقعی، باید مطمئن شویم Senderهای مورد استفاده با قراردادهای `spawn` سازگار هستند.

### **محدودیت مهم spawn در مدیریت Error**

یکی از نکات بسیار مهم در طراحی `spawn`، نحوه مدیریت Error است.

این عملیات Senderهایی را می‌پذیرد که:

- بتوانند با `set_value()` و بدون پارامتر تکمیل شوند.
- در صورت نیاز بتوانند با `set_stopped()` تکمیل شوند.
- امکان تکمیل با `set_error()` را نداشته باشند.

چرا چنین محدودیتی وجود دارد؟

زیرا `spawn` یک عملیات با خروجی `void` است و نتیجه Sender اصلی را به فراخواننده برنمی‌گرداند.

اگر Sender با Error تکمیل شود، مکانیزم مشخصی برای انتقال آن به فراخواننده وجود ندارد.

به همین دلیل، طراحان استاندارد تصمیم گرفته‌اند مدیریت Error را به‌صورت صریح بر عهده برنامه‌نویس قرار دهند.

برای مثال، می‌توانیم پیش از ارسال Sender به `spawn`، خطاهای آن را مدیریت کنیم:

```cpp
auto sender =
    some_work()
    | ex::let_error([](auto error) {
          log_error(error);
          return ex::just();
      });

ex::spawn(
    std::move(sender),
    scope.get_token()
);
```

در این مثال، خطای احتمالی پیش از رسیدن Sender به `spawn` مدیریت می‌شود.

در نتیجه، Sender نهایی می‌تواند بدون Error و با تکمیل موفقیت‌آمیز به پایان برسد.

نکته دیگر اینکه `spawn` برای شروع عملیات نیازمند تخصیص حافظه پویا برای Operation State است.

Allocator مورد استفاده می‌تواند از Environment دریافت شود و در صورت نبود آن، Allocator پیش‌فرض انتخاب می‌شود.

## **معرفی spawn_future**

### **تفاوت spawn_future با spawn**

عملیات `std::execution::spawn_future` نیز مانند `spawn` یک Sender را به Scope متصل و بلافاصله اجرا می‌کند.

اما تفاوت مهم این است که `spawn_future` یک Sender دیگر برمی‌گرداند که امکان دریافت نتیجه عملیات اصلی را فراهم می‌کند.

```cpp
auto future =
    ex::spawn_future(
        sender,
        scope.get_token()
    );
```

این قابلیت برای سناریوهایی مناسب است که می‌خواهیم عملیات فوراً شروع شود، اما نتیجه آن در مرحله دیگری از برنامه مورد نیاز باشد.

تفاوت اصلی را می‌توان این‌گونه بیان کرد:

- `spawn` برای شروع عملیات‌هایی مناسب است که نتیجه آن‌ها مستقیماً مورد نیاز فراخواننده نیست.
- `spawn_future` برای شروع عملیات‌هایی مناسب است که نتیجه آن‌ها باید بعداً دریافت شود.

### **مدیریت نتیجه عملیات**

فرض کنید عملیات اصلی مقداری تولید می‌کند.

در این حالت `spawn_future` یک Sender برمی‌گرداند که پس از آماده شدن نتیجه، آن را در اختیار Receiver قرار می‌دهد.

برای مثال:

```cpp
auto future =
    ex::spawn_future(
        calculate_result(),
        scope.get_token()
    );

auto resultSender =
    std::move(future)
    | ex::then([](int result) {
          return result * 2;
      });
```

در این مثال، عملیات محاسبه بلافاصله شروع می‌شود.

در ادامه می‌توانیم Sender بازگشتی را در یک Pipeline دیگر استفاده کنیم.

### **مدیریت Error در spawn_future**

برخلاف `spawn`، عملیات `spawn_future` محدودیتی برای عدم وجود Error ندارد.

این عملیات می‌تواند Senderهایی را دریافت کند که با `set_value`، `set_error` یا `set_stopped` تکمیل می‌شوند.

بنابراین، خطاهای عملیات اصلی از طریق Sender بازگشتی در دسترس خواهند بود.

این موضوع تفاوت مهمی در طراحی دو عملیات ایجاد می‌کند.

### **Abandonment در spawn_future**

یکی از ویژگی‌های مهم `spawn_future` امکان Abandon کردن عملیات شروع‌شده است.

فرض کنید عملیات شروع شده، اما مصرف‌کننده دیگر به نتیجه آن نیاز ندارد.

اگر Sender بازگشتی Destroy شود، عملیات اصلی به‌صورت Abandoned در نظر گرفته می‌شود.

در این حالت:

- درخواست Stop به عملیات ارسال می‌شود.
- نتیجه تولیدشده در صورت تکمیل، دور انداخته می‌شود.
- پس از پایان عملیات، حافظه و Stateهای مربوطه آزاد می‌شوند.
- Association مربوط به Scope نیز در نهایت آزاد خواهد شد.

نکته مهم این است که Abandonment به معنای توقف فوری عملیات نیست.

عملیات ممکن است به دلیل Cooperative Cancellation همچنان مدتی اجرا شود.

## **بررسی Integration با Sender/Receiver**

### **ارتباط Asynchronous Scopes با Sender/Receiver**

یکی از نکات مهم طراحی Asynchronous Scopes این است که این قابلیت‌ها به‌عنوان بخشی از Sender/Receiver Execution Model طراحی شده‌اند.

در این مدل، Sender توصیف‌کننده یک عملیات Asynchronous است.

Receiver مسئول دریافت نتیجه تکمیل عملیات است.

Scheduler مشخص می‌کند عملیات روی چه Execution Context یا محیط اجرایی اجرا شود.

Operation State نیز State مورد نیاز برای اتصال و اجرای Sender را نگهداری می‌کند.

به‌صورت ساده:

```plaintext
Sender
  │
  │ connect()
  ▼
Operation State
  │
  │ start()
  ▼
Asynchronous Execution
  │
  ├── set_value()
  ├── set_error()
  └── set_stopped()
```

Asynchronous Scopes این مدل را با مکانیزم مدیریت Lifetime ترکیب می‌کنند.

به این ترتیب، عملیات‌ها علاوه بر اجرای Asynchronous، می‌توانند تحت مدیریت یک Scope قرار بگیرند.

### **ارتباط با Scheduler**

خود Scope مسئول انتخاب Thread یا Scheduler نیست.

این موضوع یکی از اشتباهات رایج در درک Asynchronous Scopes است.

برای مثال، در کد زیر:

```cpp
auto sender =
    ex::on(
        scheduler,
        some_work()
    );

ex::spawn(
    std::move(sender),
    scope.get_token()
);
```

Scheduler مسئول تعیین محل اجرای عملیات است.

درحالی‌که Scope مسئول مدیریت Lifetime آن است.

بنابراین، دو مفهوم زیر را نباید با یکدیگر اشتباه بگیریم:

- Execution Scheduling
- Lifetime Management

این دو مسئولیت مستقل هستند، اما می‌توانند در کنار یکدیگر استفاده شوند.

### **انتقال Environment**

در Sender/Receiver، مفهوم Environment برای انتقال اطلاعات اجرایی میان اجزای مختلف عملیات استفاده می‌شود.

این اطلاعات می‌توانند شامل موارد زیر باشند:

- Scheduler
- Stop Token
- Allocator
- سایر Queryهای مرتبط با Execution Context

Asynchronous Scopes نیز از این مکانیزم استفاده می‌کنند.

برای مثال، `counting_scope` از طریق `wrap` امکان اضافه کردن Stop Token داخلی خود به Environment عملیات را فراهم می‌کند.

همچنین، `spawn` و `spawn_future` می‌توانند Allocator را از Environment دریافت کنند.

در نتیجه، منابع مورد نیاز برای اجرای عملیات می‌توانند با محیط اجرایی آن هماهنگ شوند.

### **مدیریت Lifetime منابع**

فرض کنید یک کلاس دارای چند منبع مشترک است:

```cpp
class Service {
private:
    Database database;
    ThreadPool pool;

    std::execution::counting_scope scope;
};
```

این طراحی می‌تواند برای مدیریت عملیات‌های Asynchronous مرتبط با منابع کلاس مفید باشد.

اما باید به ترتیب Construction و Destruction توجه کنیم.

اعضای کلاس به ترتیب تعریف‌شدن Construct و به ترتیب معکوس Destroy می‌شوند.

در مثال بالا، `scope` بعد از `database` و `pool` ساخته شده و قبل از آن‌ها Destroy می‌شود.

این ترتیب می‌تواند برای محافظت از منابع مناسب باشد، مشروط بر اینکه پیش از Destroy شدن Scope، عملیات‌های آن به‌درستی Join شده باشند.

البته Destructor خود Scope جایگزین `join` نیست.

اگر Scope در وضعیت نامعتبر Destroy شود، برنامه Terminate خواهد شد.

## **مثال کاربردی مدیریت درخواست‌های HTTP**

### **سناریوی مسئله**

فرض کنید یک HTTP Server داریم که به‌صورت مداوم درخواست‌های جدید دریافت می‌کند.

هر درخواست می‌تواند یک عملیات Asynchronous جداگانه ایجاد کند.

```plaintext
HTTP Server
│
├── Request 1
│
├── Request 2
│
├── Request 3
│
├── Request 4
│
└── ...
```

تعداد درخواست‌ها از قبل مشخص نیست.

بنابراین، باید بتوانیم عملیات‌های جدید را به‌صورت پویا ایجاد کنیم.

همچنین، هنگام Shutdown سرور باید مطمئن شویم که تمام درخواست‌های در حال پردازش به پایان رسیده‌اند یا درخواست توقف دریافت کرده‌اند.

### **استفاده از counting_scope**

برای چنین سناریویی می‌توانیم از `counting_scope` استفاده کنیم.

```cpp
namespace ex = std::execution;

class HttpServer {
public:
    void start() {
        while (isRunning()) {
            auto request = acceptRequest();

            auto sender =
                handleRequest(std::move(request));

            ex::spawn(
                std::move(sender),
                scope.get_token()
            );
        }
    }

    void shutdown() {
        scope.request_stop();

        scope.close();

        std::this_thread::sync_wait(
            scope.join()
        );
    }

private:
    ex::counting_scope scope;
};
```

این کد یک نمونه معماری ساده‌شده است و فرض می‌کند توابع `acceptRequest`، `handleRequest` و مدیریت اجرای Server در زیرساخت برنامه پیاده‌سازی شده‌اند.

در این طراحی:

- هر درخواست یک Sender ایجاد می‌کند.
- Sender به Scope متصل می‌شود.
- عملیات به‌صورت Eager شروع می‌شود.
- Scope تعداد عملیات‌های فعال را دنبال می‌کند.
- هنگام Shutdown درخواست Cancellation ارسال می‌شود.
- Scope بسته می‌شود.
- پایان تمام عملیات‌های متصل انتظار کشیده می‌شود.

البته در یک HTTP Server واقعی، باید عملیات پذیرش Connection را نیز جداگانه مدیریت کنیم.

همچنین، نباید Scope را از داخل عملیاتی که خودش به همان Scope متصل است Join کنیم؛ زیرا این کار می‌تواند به Deadlock منجر شود.

## **مثال کاربردی اجرای عملیات‌های موازی**

### **اجرای چند عملیات مستقل**

فرض کنید یک عملیات اصلی برای تولید یک گزارش نیازمند دریافت اطلاعات از سه سرویس مستقل است:

- اطلاعات کاربران
- اطلاعات سفارش‌ها
- اطلاعات پرداخت‌ها

می‌توانیم این سه عملیات را به‌صورت موازی اجرا کنیم.

ساختار منطقی برنامه به شکل زیر است:

```plaintext
Generate Report
│
├── Fetch Users
│
├── Fetch Orders
│
└── Fetch Payments
```

اگر از Sender/Receiver استفاده کنیم، می‌توانیم با `when_all` عملیات‌های ثابت را ترکیب کنیم.

اما اگر تعداد عملیات‌ها در زمان اجرا مشخص شود، استفاده از Scope و `spawn` انعطاف بیشتری فراهم می‌کند.

برای مثال:

```cpp
namespace ex = std::execution;

void generateReport(
    ex::counting_scope& scope,
    Scheduler scheduler
) {
    auto users =
        ex::on(scheduler, fetchUsers());

    auto orders =
        ex::on(scheduler, fetchOrders());

    auto payments =
        ex::on(scheduler, fetchPayments());

    ex::spawn(
        std::move(users),
        scope.get_token()
    );

    ex::spawn(
        std::move(orders),
        scope.get_token()
    );

    ex::spawn(
        std::move(payments),
        scope.get_token()
    );
}
```

در این مثال، سه عملیات به‌صورت مستقل شروع می‌شوند.

Scope می‌تواند پایان هر سه عملیات را دنبال کند.

البته چون `spawn` نتیجه عملیات‌ها را به فراخواننده برنمی‌گرداند، این روش برای زمانی مناسب است که صرفاً به مدیریت Lifetime عملیات‌ها نیاز داریم.

اگر لازم باشد نتایج سه عملیات را دریافت و با یکدیگر ترکیب کنیم، بهتر است از Compositionهایی مانند `when_all` یا `spawn_future` استفاده کنیم.

## **مثال کاربردی مدیریت Shutdown**

### **مسئله Shutdown در برنامه‌های Asynchronous**

یکی از دشوارترین قسمت‌های طراحی برنامه‌های Concurrent، مدیریت Shutdown است.

فرض کنید برنامه‌ای داریم که چندین عملیات Asynchronous را اجرا می‌کند.

هنگام بسته شدن برنامه باید:

- از شروع عملیات‌های جدید جلوگیری کنیم.
- به عملیات‌های فعال درخواست توقف بدهیم.
- منتظر پایان عملیات‌ها بمانیم.
- منابع مشترک را آزاد کنیم.

بدون مدیریت صحیح Lifetime، ممکن است برنامه در زمان Shutdown با Crash یا Race Condition مواجه شود.

### **پیاده‌سازی Shutdown با counting_scope**

برای این کار می‌توانیم از ساختار زیر استفاده کنیم:

```cpp
class Application {
public:
    void shutdown() {
        scope.request_stop();

        scope.close();

        std::this_thread::sync_wait(
            scope.join()
        );

        releaseResources();
    }

private:
    std::execution::counting_scope scope;
};
```

در این مثال، ترتیب عملیات اهمیت زیادی دارد.

ابتدا درخواست توقف ارسال می‌شود.

سپس Scope بسته می‌شود تا عملیات جدیدی به آن متصل نشود.

در مرحله بعد، منتظر پایان تمام عملیات‌های موجود می‌مانیم.

در نهایت، منابع آزاد می‌شوند.

این ساختار یکی از کاربردهای اصلی Asynchronous Scopes است.

## **مدیریت Error و Failure Propagation**

### **تفاوت Error و Cancellation**

در مدل Sender/Receiver سه نوع Completion اصلی وجود دارد:

| Completion    | مفهوم                           |
| ------------- | ------------------------------- |
| `set_value`   | عملیات با موفقیت تکمیل شده است. |
| `set_error`   | عملیات با خطا تکمیل شده است.    |
| `set_stopped` | عملیات متوقف شده است.           |

در طراحی Asynchronous Scopes باید میان این سه وضعیت تفاوت قائل شویم.

برای مثال، ارسال Stop Request لزوماً به معنای وقوع Error نیست.

همچنین، تکمیل شدن یک عملیات با `set_stopped` با تکمیل آن از طریق `set_value` متفاوت است.

### **آیا counting_scope خطاها را جمع‌آوری می‌کند؟**

یکی از نکات مهم این است که `counting_scope` یک Error Aggregator نیست.

وظیفه اصلی آن مدیریت Lifetime عملیات‌ها و امکان درخواست Cancellation است.

بنابراین، نباید انتظار داشته باشیم که Scope به‌صورت خودکار تمام Exceptionها یا Errorهای عملیات‌های فرزند را جمع‌آوری کند.

این مسئولیت به ساختار Senderها و روش Composition آن‌ها مربوط است.

### **مدیریت خطا با spawn**

همان‌طور که قبلاً بررسی کردیم، `spawn` اجازه نمی‌دهد Sender ورودی با `set_error` تکمیل شود.

بنابراین، خطا باید پیش از ارسال عملیات به `spawn` مدیریت شود.

برای مثال:

```cpp
auto sender =
    performOperation()
    | ex::let_error([](auto error) {
          reportError(error);
          return ex::just();
      });

ex::spawn(
    std::move(sender),
    scope.get_token()
);
```

در این مثال، Error پیش از ورود به Scope مدیریت می‌شود.

### **مدیریت خطا با spawn_future**

در مقابل، `spawn_future` می‌تواند Error را به Sender بازگشتی منتقل کند.

به همین دلیل، می‌توانیم خطاهای عملیات را در مراحل بعدی Pipeline مدیریت کنیم.

این تفاوت هنگام طراحی سیستم‌های بزرگ اهمیت زیادی دارد.

### **Aggregation خطاها**

اگر بخواهیم خطاهای چند عملیات مستقل را جمع‌آوری کنیم، باید از Composition مناسب استفاده کنیم.

برای مثال، در صورت داشتن تعداد ثابت عملیات‌ها، `when_all` می‌تواند ابزار مناسبی باشد.

اما اگر تعداد عملیات‌ها پویا باشد، باید ساختار مناسبی برای نگهداری و جمع‌آوری نتایج و خطاها طراحی کنیم.

در نتیجه، مسئولیت‌های زیر باید از یکدیگر جدا بمانند:

- Scope مسئول مدیریت Lifetime است.
- Sender Composition مسئول ترکیب عملیات‌ها و Completionها است.
- Error Handling مسئول مدیریت خطاهاست.
- Stop Token مسئول انتقال درخواست Cancellation است.

## **تفاوت counting_scope و let_async_scope**

### **معرفی let_async_scope**

در مقاله P3149R11 به قابلیت دیگری با نام `let_async_scope` نیز اشاره شده است که در مقاله P3296 مطرح شده است.

این دو قابلیت کاربردهای مشابهی دارند، اما هدف طراحی آن‌ها یکسان نیست.

`counting_scope` برای مدیریت عملیات‌هایی مناسب است که در یک Context نسبتاً Unstructured ایجاد می‌شوند.

در مقابل، `let_async_scope` برای ساختارهای Structured مناسب است.

### **مقایسه دو قابلیت**

| ویژگی                   | counting_scope          | let_async_scope          |
| ----------------------- | ----------------------- | ------------------------ |
| مدیریت Scope            | دستی                    | خودکار                   |
| ایجاد عملیات پویا       | بله                     | بله                      |
| مدیریت Join             | بر عهده برنامه‌نویس     | خودکار                   |
| مدیریت Exception Safety | نیازمند توجه صریح       | مدیریت‌شده توسط الگوریتم |
| کاربرد اصلی             | Contextهای Unstructured | Contextهای Structured    |

### **چه زمانی از counting_scope استفاده کنیم؟**

فرض کنید در یک سیستم قدیمی از Callbackها و APIهای مختلف برای اجرای عملیات Asynchronous استفاده می‌کنیم.

در چنین شرایطی ممکن است نتوانیم تمام ساختار برنامه را یک‌باره به Structured Concurrency تبدیل کنیم.

در این حالت، `counting_scope` می‌تواند به‌عنوان یک نقطه ورود برای مدیریت عملیات‌های Asynchronous استفاده شود.

### **چه زمانی از let_async_scope استفاده کنیم؟**

اگر ساختار برنامه از ابتدا بر اساس Sender/Receiver و عملیات‌های Structured طراحی شده باشد، `let_async_scope` می‌تواند گزینه مناسب‌تری باشد.

زیرا Scope مورد نیاز را مدیریت می‌کند و اطمینان می‌دهد پیش از تکمیل Sender حاصل، عملیات‌های مرتبط Join شده باشند.

این موضوع مدیریت Lifetime را ساده‌تر می‌کند.

## **نکات مهم در طراحی و استفاده**

### **جلوگیری از Deadlock**

یکی از مشکلات احتمالی هنگام استفاده از `join`، ایجاد Deadlock است.

فرض کنید یک عملیات به Scope متصل شده است.

اگر همان عملیات تلاش کند Scope را Join کند، Scope منتظر پایان تمام عملیات‌های متصل می‌ماند؛ درحالی‌که عملیات فعلی خودش یکی از آن‌هاست.

در نتیجه، عملیات هرگز نمی‌تواند به پایان برسد.

بنابراین، Join کردن Scope باید از بیرون مجموعه عملیاتی که قرار است Join شوند انجام شود.

### **مدیریت ترتیب Lifetime**

Scope باید قبل از منابعی Destroy شود که عملیات‌های متصل به آن از آن‌ها استفاده می‌کنند.

برای مثال:

```cpp
Resource resource;

std::execution::simple_counting_scope scope;

// All operations using resource must be associated with scope.

// Join before leaving this lifetime.
```

این ترتیب باعث می‌شود Scope قبل از Resource از بین برود.

البته صرفاً رعایت ترتیب تعریف متغیرها کافی نیست؛ باید مطمئن شویم Scope واقعاً به وضعیت `joined` رسیده است یا هیچ Association فعالی ندارد.

### **فراموش کردن join**

یکی از اشتباهات خطرناک این است که تصور کنیم Destructor کلاس Scope به‌صورت خودکار عملیات‌ها را متوقف یا Join می‌کند.

این تصور اشتباه است.

اگر Scope در وضعیت نامعتبر Destroy شود، `std::terminate()` فراخوانی خواهد شد.

بنابراین، مدیریت Join باید بخشی از طراحی Lifecycle کلاس باشد.

### **تصور توقف فوری عملیات‌ها**

درخواست Cancellation تضمین نمی‌کند که عملیات‌ها فوراً متوقف شوند.

عملیات‌ها باید Stop Token را دریافت کنند و به آن پاسخ دهند.

اگر یک عملیات وارد یک محاسبه طولانی شده باشد و هیچ نقطه‌ای برای بررسی Stop Token نداشته باشد، ممکن است مدت زیادی به اجرا ادامه دهد.

### **استفاده از spawn برای عملیات Blocking**

عملیات `spawn` برای شروع Asynchronous طراحی شده است.

بنابراین، نباید Senderهایی را که شروع آن‌ها به‌صورت Blocking انجام می‌شود بدون توجه به Scheduler مورد استفاده قرار دهیم.

در چنین شرایطی باید از Scheduler مناسب برای اجرای عملیات Blocking استفاده کنیم.

برای مثال، انتقال عملیات به Scheduler مناسب با `on` می‌تواند انتخاب درستی باشد.

### **استفاده اشتباه از spawn برای دریافت نتیجه**

از آنجا که `spawn` خروجی Sender اصلی را به فراخواننده منتقل نمی‌کند، برای عملیات‌هایی که نتیجه آن‌ها ضروری است باید از `spawn_future` یا Compositionهای مناسب استفاده کنیم.

### **نادیده گرفتن Exception Safety**

عملیات‌هایی مانند `spawn` ممکن است هنگام آماده‌سازی Operation State یا تخصیص حافظه با Exception مواجه شوند.

اگر از `counting_scope` در کلاس‌های بزرگ استفاده می‌کنیم، باید مطمئن شویم که مسیرهای خروج از تابع، Exceptionها و Shutdown به‌درستی مدیریت می‌شوند.

## **مقایسه با روش‌های قدیمی‌تر**

### **مقایسه با std::async**

قبل از معرفی Asynchronous Scopes، یکی از امکانات شناخته‌شده برای اجرای عملیات Asynchronous، تابع `std::async` بود.

برای مثال:

```cpp
auto future = std::async(
    std::launch::async,
    [] {
        performWork();
    }
);
```

در این روش، یک `std::future` برای دریافت نتیجه عملیات در اختیار داریم.

اما `std::async` یک سیستم عمومی برای مدیریت Scope و عملیات‌های پویا در مدل Sender/Receiver نیست.

در مقابل، Asynchronous Scopes امکاناتی برای مدیریت گروهی عملیات‌ها، Association و Cancellation فراهم می‌کنند.

### **مقایسه با Detached Threads**

در روش Detached Thread، عملیات بدون ارتباط مستقیم با Lifetime تابع ایجادکننده ادامه پیدا می‌کند.

```cpp
std::thread([] {
    performWork();
}).detach();
```

مشکل اصلی این روش، دشواری مدیریت Lifetime منابع مشترک است.

در مقابل، Asynchronous Scopes امکان دنبال کردن عملیات‌های متصل و انتظار برای پایان آن‌ها را فراهم می‌کنند.

### **مقایسه با std::jthread**

نوع `std::jthread` که از ++C20 معرفی شده است، امکان مدیریت Thread با قابلیت Stop Request و Join خودکار را فراهم می‌کند.

اما `std::jthread` یک Thread مستقل را مدیریت می‌کند.

درحالی‌که Asynchronous Scopes برای مدیریت گروهی از عملیات‌های Sender/Receiver طراحی شده‌اند.

بنابراین، این دو ابزار جایگزین مستقیم یکدیگر نیستند.

| ویژگی                          | std::thread | std::jthread | Asynchronous Scopes          |
| ------------------------------ | ----------- | ------------ | ---------------------------- |
| مدیریت Thread                  | بله         | بله          | مستقیماً خیر                 |
| مدیریت Lifetime                | دستی        | با Join      | با Scope و Association       |
| Cancellation                   | دستی        | Stop Token   | Stop Token در counting_scope |
| مدیریت عملیات پویا             | دستی        | دستی         | بله                          |
| Integration با Sender/Receiver | خیر         | خیر          | بله                          |

## **محدودیت‌ها و ملاحظات پیاده‌سازی**

### **وابستگی به Sender/Receiver**

Asynchronous Scopes به مدل Sender/Receiver وابسته هستند.

بنابراین، برای استفاده مؤثر از آن‌ها باید با مفاهیمی مانند Sender، Receiver، Scheduler، Environment و Operation State آشنا باشید.

### **نبود پشتیبانی خودکار از Coroutineهای معمولی**

نباید تصور کنیم که هر Coroutine نوشته‌شده با `co_await` به‌صورت خودکار تحت مدیریت Asynchronous Scope قرار می‌گیرد.

این قابلیت‌ها بر اساس Sender/Receiver طراحی شده‌اند.

برای استفاده از آن‌ها در معماری‌های مبتنی بر Coroutine، باید سازگاری و Adapterهای مناسب وجود داشته باشند.

### **عدم تضمین Cancellation فوری**

همان‌طور که بررسی کردیم، Cancellation یک درخواست است.

عملیات باید امکان پاسخ‌گویی به درخواست توقف را داشته باشد.

### **عدم مدیریت خودکار Error Aggregation**

Scope مسئول جمع‌آوری خطاهای عملیات‌های فرزند نیست.

برای مدیریت خطاها باید از قابلیت‌های Composition و Error Handling استفاده کنیم.

### **عدم تضمین Thread Safety منابع برنامه**

اگر چند عملیات به یک Resource مشترک دسترسی داشته باشند، Asynchronous Scope صرفاً Lifetime آن Resource را محافظت می‌کند.

این قابلیت به‌تنهایی از Race Condition میان عملیات‌ها جلوگیری نمی‌کند.

برای محافظت از داده‌های مشترک همچنان به مکانیزم‌هایی مانند Mutex، Atomic و Synchronization نیاز داریم.

### **وضعیت پشتیبانی کامپایلرها**

وجود یک قابلیت در استاندارد به معنای پشتیبانی فوری تمام Compilerها و Standard Libraryها از آن نیست.

در زمان استفاده از امکانات جدید ++C26 باید وضعیت پیاده‌سازی کتابخانه استاندارد و Compiler مورد استفاده را بررسی کنیم.

به‌خصوص برای Asynchronous Scopes باید پشتیبانی از `<execution>` و Sender/Receiver را نیز در نظر گرفت.

## **جمع‌بندی**

قابلیت Asynchronous Scopes یکی از امکانات مهم ++C26 برای توسعه برنامه‌های Concurrent و Asynchronous است.

هدف اصلی آن فراهم کردن مکانیزمی برای مدیریت Lifetime عملیات‌هایی است که به‌صورت پویا ایجاد می‌شوند.

پیش از این، یکی از مشکلات مهم برنامه‌نویسی Asynchronous در ++C، مدیریت عملیات‌هایی بود که پس از پایان تابع ایجادکننده همچنان اجرا می‌شدند.

این مشکل به‌خصوص در برنامه‌های بزرگ، Serverها و سیستم‌هایی که تعداد زیادی عملیات هم‌زمان دارند، اهمیت زیادی پیدا می‌کند.

با استفاده از Asynchronous Scopes می‌توانیم:

- عملیات‌های Asynchronous را به Scopeهای مشخص متصل کنیم.
- تعداد عملیات‌های فعال را دنبال کنیم.
- از ایجاد عملیات جدید پس از Shutdown جلوگیری کنیم.
- منتظر پایان تمام عملیات‌های متصل بمانیم.
- درخواست Cancellation را به عملیات‌های فعال منتقل کنیم.
- عملیات‌های پویا را در معماری Sender/Receiver مدیریت کنیم.
- از آزادسازی زودهنگام منابع مشترک جلوگیری کنیم.

در این طراحی، دو کلاس `simple_counting_scope` و `counting_scope` مهم‌ترین ابزارهای مدیریت Scope هستند.

کلاس اول برای مدیریت Lifetime و انتظار برای پایان عملیات‌ها استفاده می‌شود.

کلاس دوم علاوه بر این قابلیت‌ها، امکان ارسال Stop Request را نیز فراهم می‌کند.

همچنین، عملیات‌های `associate`، `spawn` و `spawn_future` روش‌های مختلفی برای اتصال Senderها به Scope فراهم می‌کنند.

در نهایت، باید توجه داشته باشیم که Asynchronous Scopes به‌تنهایی یک سیستم کامل برای مدیریت تمام جنبه‌های Concurrency نیستند؛ بلکه زیرساختی برای مدیریت صحیح Lifetime عملیات‌ها در کنار Sender/Receiver، Scheduler، Stop Token و سایر امکانات کتابخانه استاندارد محسوب می‌شوند.

## **منابع و مقالات استاندارد**

برای مطالعه دقیق‌تر طراحی و جزئیات Specification، منابع زیر پیشنهاد می‌شوند:

- **P3149R11 – async_scope: Creating scopes for non-sequential concurrency**

  مقاله اصلی معرفی Asynchronous Scopes برای ++C26.

  [مطالعه مقاله](https://wg21.link/P3149R11?utm_source=chatgpt.com)
- **P3815R1 – Add scope_association concept to P3149**

  مقاله مربوط به بهبود مدل Association و معرفی `scope_association`.

  [مطالعه مقاله](https://wg21.link/P3815R1?utm_source=chatgpt.com)
- **P2300 – std::execution**

  مقاله پایه مربوط به Sender/Receiver Execution Model که Asynchronous Scopes بر اساس آن طراحی شده‌اند.

  [مطالعه مقالات P2300](https://wg21.link/P2300?utm_source=chatgpt.com)
- **P3296 – let_async_scope**

  مقاله مرتبط با مدیریت Scope در ساختارهای Structured.

  [مطالعه مقاله](https://wg21.link/P3296?utm_source=chatgpt.com)
- **C++ Working Draft**

  برای بررسی Specification و آخرین جزئیات کتابخانه استاندارد.

  [مشاهده Working Draft](https://eel.is/c++draft/?utm_source=chatgpt.com)

مبنای فنی این مستند: P3149R11 و اصلاحات پذیرفته‌شده P3815R1. مثال‌ها برای آموزش معماری و نحوه استفاده از APIها نوشته شده‌اند؛ برای کامپایل عملی باید پشتیبانی کتابخانه استاندارد مورد استفاده از این قابلیت‌ها بررسی شود.

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>