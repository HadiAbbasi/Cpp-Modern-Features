<div align="center">

[🇺🇸 English](../../en/cpp26/coroutine-task-types.md) | [🇮🇷 فارسی](./coroutine-task-types.md)

</div>

---

# **معرفی Coroutine Task Types در ++C26**

## **مقدمه**

قابلیت `Coroutines` که در ++C20 معرفی شد، امکان نوشتن کدهای Asynchronous را با ساختاری شبیه برنامه‌نویسی معمولی فراهم کرد. این قابلیت به برنامه‌نویس اجازه می‌دهد با استفاده از کلمات کلیدی `co_await`، `co_return` و `co_yield`، اجرای یک تابع را متوقف کند و در زمان مناسب از همان نقطه ادامه دهد.

با وجود این قابلیت، استاندارد ++C20 یک نوع استاندارد و عمومی برای نمایش نتیجه اجرای یک Coroutine ارائه نمی‌کرد. به همین دلیل، کتابخانه‌های مختلف انواع اختصاصی خودشان را توسعه دادند؛ از جمله `cppcoro::task`، نوع `awaitable` در Boost.Asio و `folly::coro::Task`.

این تفاوت‌ها باعث می‌شد استفاده از Coroutineها در کتابخانه‌های مختلف با ملاحظات اختصاصی هر کتابخانه همراه باشد.

از طرف دیگر، استاندارد ++C26 مدل جدیدی برای برنامه‌نویسی Asynchronous تحت عنوان `Senders/Receivers` معرفی کرد. این مدل امکان ترکیب عملیات غیرهم‌زمان، مدیریت Schedulerها، انتقال خطا و کنترل وضعیت توقف عملیات را با یک رابط استاندارد فراهم می‌کند.

در همین راستا، پیشنهاد WG21 با شناسه `P3552R3` نوع استاندارد `std::execution::task` را معرفی کرد تا بتوان از Coroutineها به‌عنوان یک بخش طبیعی از اکوسیستم Senders/Receivers استفاده کرد.

نکته مهم این است که `task` در این طراحی صرفاً یک Wrapper برای نگهداری نتیجه Coroutine نیست؛ بلکه خودش یک `Sender` محسوب می‌شود. بنابراین می‌توان آن را هم با `co_await` در یک Coroutine دیگر استفاده کرد و هم در Pipelineهای مبتنی بر Senders قرار داد.

هدف این مقاله بررسی معماری Taskها، نحوه اجرای آن‌ها، مدیریت Lifetime، Exception و Cancellation و همچنین ترکیب آن‌ها با Schedulerها و Senders است.

## **معماری Task در ++C26**

### **تفاوت Coroutine و Task**

یکی از نکات مهم در طراحی Coroutine این است که خود زبان ++C20 نوع مشخصی به نام `Task` ارائه نمی‌کند.

در واقع، Coroutine یک قابلیت زبانی است و برای استفاده عملی از آن باید نوع بازگشتی مناسبی تعریف شود. این نوع بازگشتی تعیین می‌کند که نتیجه Coroutine چگونه نگهداری شود، چه زمانی اجرا آغاز شود، چه کسی مالک Coroutine Frame باشد و نتیجه یا خطای اجرای آن چگونه به مصرف‌کننده تحویل داده شود.

برای مثال، تابع زیر یک Coroutine است:

```cpp
#include <coroutine>

struct MyTask {
    struct promise_type {
        MyTask get_return_object() {
            return {};
        }

        std::suspend_never initial_suspend() noexcept {
            return {};
        }

        std::suspend_never final_suspend() noexcept {
            return {};
        }

        void return_void() noexcept {}

        void unhandled_exception() {
            std::terminate();
        }
    };
};

MyTask doWork() {
    co_return;
}
```

در این مثال، نوع `MyTask` مسئول فراهم کردن پروتکل موردنیاز Coroutine است. این پروتکل از طریق کلاس داخلی `promise_type` پیاده‌سازی می‌شود.

اما چنین پیاده‌سازی‌ای هنوز یک Task کامل و کاربردی برای برنامه‌نویسی Asynchronous نیست. برای مثال، قابلیت‌هایی مانند انتقال نتیجه به مصرف‌کننده، ترکیب عملیات، Cancellation و مدیریت Scheduler باید به‌صورت جداگانه طراحی شوند.

در طراحی استاندارد ++C26، نوع زیر این مسئولیت را بر عهده می‌گیرد:

```cpp
std::execution::task<T, Environment>
```

این نوع، علاوه بر اینکه Return Type یک Coroutine است، مفهوم `Sender` را نیز پیاده‌سازی می‌کند.

بنابراین دو مدل برنامه‌نویسی متفاوت در یک نوع واحد با یکدیگر ارتباط پیدا می‌کنند:

- مدل Coroutine که از `co_await` و `co_return` استفاده می‌کند.
- مدل Sender/Receiver که از `connect`، `start` و Completion Signalها استفاده می‌کند.

### **معرفی std::execution::task**

نوع استاندارد `std::execution::task` در Header مربوط به `<execution>` قرار دارد.

شکل کلی آن به این صورت است:

```cpp
#include <execution>

namespace ex = std::execution;

ex::task<int> calculate() {
    co_return 42;
}
```

در این مثال، تابع `calculate` یک Coroutine است که نتیجه‌ای از نوع `int` تولید می‌کند.

قالب کلی Task به این صورت تعریف شده است:

```cpp
namespace std::execution {

    template<
        class T = void,
        class Environment = env<>
    >
    class task;

}
```

پارامترهای Template دو مسئولیت متفاوت دارند:

| پارامتر       | مسئولیت                                                                         |
| ------------- | ------------------------------------------------------------------------------- |
| `T`           | نوع مقداری که در پایان اجرای Task تحویل داده می‌شود                             |
| `Environment` | سفارشی‌سازی رفتار Task، از جمله Scheduler، Allocator، Stop Source و Error Types |

پارامتر اول مشخص می‌کند که Coroutine چه نتیجه‌ای تولید می‌کند. اگر `T` برابر `void` باشد، Task نتیجه مقداری ندارد.

پارامتر دوم نیز امکان کنترل بخش‌هایی از رفتار اجرایی Task را فراهم می‌کند. در حالت پیش‌فرض از `env<>` استفاده می‌شود و بسیاری از سیاست‌های اجرایی از طریق این Environment تعیین می‌شوند.

**نکته مهم:** نوع `task` با `std::future` یکسان نیست. `task` یک Sender است و عملیات آن از طریق پروتکل Sender/Receiver اجرا می‌شود؛ درحالی‌که `std::future` یک ابزار استاندارد برای دسترسی به نتیجه یک عملیات و انتظار برای تکمیل آن است.

### **تفاوت Task با Promise Type**

برای درک معماری Task باید دو مفهوم `task` و `promise_type` را از یکدیگر جدا کنیم.

در Coroutineهای ++C، کامپایلر بر اساس Return Type تابع، نوع `promise_type` را پیدا می‌کند و از آن برای مدیریت چرخه اجرای Coroutine استفاده می‌کند.

برای مثال:

```cpp
struct MyTask {
    struct promise_type {
        MyTask get_return_object();

        std::suspend_always initial_suspend() noexcept;

        std::suspend_always final_suspend() noexcept;

        void return_void();

        void unhandled_exception();
    };
};
```

در این ساختار:

- `get_return_object` شیئی را تولید می‌کند که به فراخواننده Coroutine بازگردانده می‌شود.
- `initial_suspend` مشخص می‌کند Coroutine پس از ایجاد چه رفتاری داشته باشد.
- `final_suspend` رفتار Coroutine را پس از پایان اجرای بدنه مشخص می‌کند.
- `return_void` پایان موفق Coroutine بدون مقدار خروجی را مدیریت می‌کند.
- `unhandled_exception` مسئول مدیریت Exceptionهایی است که در بدنه Coroutine مدیریت نشده‌اند.

در `std::execution::task` نیز یک `promise_type` وجود دارد، اما پیاده‌سازی آن بسیار فراتر از یک Return Object ساده است.

این Promise باید بتواند Coroutine را به یک Sender تبدیل کند، وضعیت اجرایی را مدیریت کند، Environment مناسب را در اختیار عملیات فرزند قرار دهد و Completion Signalهای استاندارد را تولید کند.

### **مفهوم Sender بودن Task**

مهم‌ترین ویژگی معماری `std::execution::task` این است که Task خودش یک Sender است.

در مدل Sender/Receiver، یک Sender توصیف‌کننده یک عملیات Asynchronous است. Sender معمولاً تا زمانی که به Receiver متصل نشده و Operation State آن Start نشده است، عملیات اجرایی خود را آغاز نمی‌کند.

چرخه معمول اجرای Sender به شکل زیر است:

**Sender**

توصیف عملیات

connect(sender, receiver)

**Operation State**

وضعیت و منابع موردنیاز برای اجرای عملیات

start(operation_state)

**اجرای عملیات**

اجرای Asynchronous

**set_value**

موفقیت

**set_error**

خطا

**set_stopped**

توقف

در این معماری، Task نیز همین چرخه را دنبال می‌کند.

برای مثال:

```cpp
#include <execution>
#include <iostream>

namespace ex = std::execution;

ex::task<int> calculate() {
    std::cout << "Task is running\n";
    co_return 42;
}

int main() {
    auto result = ex::sync_wait(calculate());

    if (result) {
        std::cout << std::get<0>(*result) << '\n';
    }
}
```

در این مثال، فراخوانی `calculate()` به‌تنهایی باعث اجرای بدنه Coroutine نمی‌شود.

ابتدا یک Task ساخته می‌شود. سپس `sync_wait` آن را به یک Receiver متصل کرده و عملیات را آغاز می‌کند. پس از تکمیل Task، مقدار خروجی در اختیار `sync_wait` قرار می‌گیرد.

خروجی برنامه:

```plaintext
Task is running
42
```

توجه کنید که `sync_wait` برای ساده‌سازی مثال استفاده شده است. این تابع یک نقطه انتظار همگام ایجاد می‌کند و برای استفاده عمومی در مسیرهای حساس به Latency یا در Event Loopهای Asynchronous نباید بدون بررسی استفاده شود.

## **مفهوم Lazy و Eager Execution**

### **اجرای Lazy در Coroutine Task**

یکی از تصمیمات مهم در طراحی Task این است که اجرای Coroutine چه زمانی آغاز شود.

دو مدل اصلی وجود دارد:

- `Lazy Execution`
- `Eager Execution`

در مدل Lazy، هنگام فراخوانی تابع Coroutine، بدنه آن بلافاصله اجرا نمی‌شود. ابتدا Coroutine Frame ساخته شده و Return Object تحویل داده می‌شود. اجرای بدنه تا زمانی که یک مصرف‌کننده عملیات را آغاز کند به تعویق می‌افتد.

نوع `std::execution::task` از همین مدل استفاده می‌کند.

برای مثال:

```cpp
ex::task<void> printMessage() {
    std::cout << "Coroutine started\n";
    co_return;
}

int main() {
    auto task = printMessage();

    std::cout << "Task created\n";

    ex::sync_wait(std::move(task));

    std::cout << "Task completed\n";
}
```

خروجی:

```plaintext
Task created
Coroutine started
Task completed
```

دلیل این رفتار آن است که فراخوانی `printMessage()` فقط Task را ایجاد می‌کند و اجرای واقعی بعداً از طریق اتصال به Receiver و فراخوانی `start` آغاز می‌شود.

این طراحی چند مزیت مهم دارد:

- امکان ساخت Pipelineهای Asynchronous بدون اجرای فوری عملیات فراهم می‌شود.
- مصرف‌کننده می‌تواند عملیات را با عملیات دیگر ترکیب کند.
- Scheduler و Environment قبل از آغاز عملیات مشخص می‌شوند.
- امکان کنترل زمان شروع عملیات وجود دارد.

### **مفهوم Eager Execution**

در مدل Eager، Coroutine هنگام فراخوانی تابع، اجرای خود را آغاز می‌کند و ممکن است تا اولین نقطه Suspend یا حتی پایان Coroutine پیش برود.

در سطح زبان، این رفتار معمولاً با استفاده از `std::suspend_never` در `initial_suspend` پیاده‌سازی می‌شود.

برای مثال:

```cpp
struct EagerTask {
    struct promise_type {
        EagerTask get_return_object() {
            return {};
        }

        std::suspend_never initial_suspend() noexcept {
            return {};
        }

        std::suspend_never final_suspend() noexcept {
            return {};
        }

        void return_void() noexcept {}

        void unhandled_exception() {
            std::terminate();
        }
    };
};

EagerTask execute() {
    std::cout << "Started immediately\n";
    co_return;
}
```

در این مثال، اجرای بدنه Coroutine بلافاصله پس از فراخوانی `execute()` آغاز می‌شود.

البته Eager بودن به معنی اجرای کامل و بدون Suspend نیست. Coroutine همچنان می‌تواند در نقاط `co_await` متوقف شود.

### **مقایسه Lazy و Eager**

| ویژگی              | Lazy                                        | Eager                    |
| ------------------ | ------------------------------------------- | ------------------------ |
| زمان شروع          | هنگام Start شدن عملیات                      | هنگام فراخوانی Coroutine |
| کنترل زمان اجرا    | بیشتر                                       | کمتر                     |
| ترکیب با Senderها  | طبیعی‌تر                                    | نیازمند ملاحظات بیشتر    |
| تخصیص منابع        | می‌تواند به تعویق بیفتد یا از قبل انجام شود | معمولاً هنگام فراخوانی   |
| خطر اجرای ناخواسته | کمتر                                        | بیشتر                    |
| کاربرد             | عملیات قابل ترکیب و زمان‌بندی‌شده           | APIهایی با شروع فوری     |

انتخاب بین این دو مدل باید بر اساس قرارداد API انجام شود.

برای مثال، اگر یک تابع قرار است صرفاً توصیف‌کننده یک عملیات شبکه‌ای را بازگرداند تا بعداً با عملیات دیگر ترکیب شود، Lazy Execution انتخاب مناسبی است.

اما اگر قرارداد API تضمین می‌کند که عملیات بلافاصله پس از فراخوانی شروع شود، مدل Eager ممکن است مناسب‌تر باشد.

## **بررسی Awaitable و Awaiter**

### **مفهوم Awaitable**

در ++C20، زبان Coroutine یک پروتکل عمومی برای انتظار روی اشیای مختلف ارائه کرده است.

این پروتکل به این معنی نیست که هر شیئی به‌صورت خودکار قابل استفاده در `co_await` است. شیء باید الزامات Awaitable را برآورده کند.

به‌طور کلی، یک Awaitable باید امکان دستیابی به سه عملیات زیر را فراهم کند:

- `await_ready`
- `await_suspend`
- `await_resume`

این سه عملیات مشخص می‌کنند که آیا باید منتظر بمانیم، هنگام Suspend چه اتفاقی رخ دهد و پس از Resume چه مقداری دریافت کنیم.

### **ساختار Awaiter**

برای درک بهتر، یک Awaiter ساده را بررسی می‌کنیم:

```cpp
#include <coroutine>
#include <iostream>

struct SimpleAwaiter {
    bool await_ready() const noexcept {
        return false;
    }

    void await_suspend(
        std::coroutine_handle<> handle
    ) const noexcept {
        std::cout << "Coroutine suspended\n";

        handle.resume();
    }

    int await_resume() const noexcept {
        return 42;
    }
};
```

در این مثال:

- تابع `await_ready` با بازگرداندن `false` اعلام می‌کند که Coroutine باید Suspend شود.
- تابع `await_suspend` در زمان Suspend فراخوانی می‌شود.
- تابع `await_resume` هنگام ادامه اجرای Coroutine فراخوانی شده و مقدار `42` را تحویل می‌دهد.

یک نکته مهم در این مثال وجود دارد: فراخوانی مستقیم `handle.resume()` از داخل `await_suspend` صرفاً برای نمایش پروتکل است و یک الگوی مناسب برای پیاده‌سازی Asynchronous واقعی نیست. در پیاده‌سازی واقعی، معمولاً یک Event، Scheduler یا عملیات خارجی مسئول Resume کردن Coroutine خواهد بود.

### **تفاوت Awaitable و Awaiter**

این دو مفهوم به یکدیگر نزدیک هستند، اما یکسان نیستند.

`Awaitable` شیئی است که می‌توان آن را در عبارت `co_await` استفاده کرد.

`Awaiter` شیئی است که پروتکل واقعی انتظار را پیاده‌سازی می‌کند.

کامپایلر برای به‌دست آوردن Awaiter می‌تواند از مسیرهای زیر استفاده کند:

- فراخوانی `operator co_await` در صورت وجود.
- استفاده از `await_transform` در Promise Type، در صورتی که این مکانیزم برای عبارت موردنظر اعمال شود.
- استفاده مستقیم از خود شیء، اگر پروتکل Awaiter را پیاده‌سازی کرده باشد.

بنابراین هر Awaiter معمولاً یک Awaitable نیز محسوب می‌شود، اما هر Awaitable الزاماً یک Awaiter مستقیم نیست.

### **نقش await_transform در Task**

یکی از جزئیات مهم در معماری `std::execution::task`، نقش `await_transform` است.

در طراحی Task، این مکانیزم به Promise اجازه می‌دهد رفتار اشیایی را که با `co_await` استفاده می‌شوند کنترل کند.

به‌ویژه، Task باید بتواند Senderها را به شکلی به Awaitable تبدیل کند که اجرای آن‌ها با Environment و Scheduler مربوط به Task هماهنگ باشد.

به این ترتیب، برنامه‌نویس می‌تواند از Senderها در بدنه Coroutine استفاده کند، بدون اینکه در هر مرحله به‌صورت دستی مراحل `connect` و `start` را بنویسد.

برای مثال:

```cpp
ex::task<int> calculate() {
    int value = co_await ex::just(41);

    co_return value + 1;
}
```

در این مثال، `ex::just(41)` یک Sender است.

عبارت `co_await` باعث می‌شود عملیات Sender به‌عنوان بخشی از جریان اجرای Coroutine مورد استفاده قرار گیرد.

پس از تکمیل Sender، مقدار آن به‌عنوان نتیجه عبارت `co_await` در اختیار Coroutine قرار می‌گیرد.

این ویژگی یکی از مهم‌ترین دلایل طراحی Task به‌عنوان پلی بین دو مدل Coroutine و Sender/Receiver است.

### **تفاوت Await کردن Task و Await کردن Sender**

در مدل استاندارد جدید، یک Task می‌تواند Task دیگری را Await کند:

```cpp
ex::task<int> getValue() {
    co_return 100;
}

ex::task<int> calculate() {
    int value = co_await getValue();

    co_return value * 2;
}
```

همچنین می‌توان یک Sender معمولی را Await کرد:

```cpp
ex::task<int> calculate() {
    int value = co_await ex::just(100);

    co_return value * 2;
}
```

در هر دو مثال، کد به شکل Sequential نوشته شده است؛ اما عملیات زیرین می‌توانند Asynchronous باشند.

این قابلیت باعث می‌شود بتوان از ساختار ساده Coroutine برای نوشتن منطق برنامه استفاده کرد، درحالی‌که عملیات اجرایی همچنان از مدل استاندارد Sender/Receiver پیروی می‌کنند.

## **مدیریت Lifetime و Cancellation**

### **مفهوم Coroutine Frame**

یکی از مهم‌ترین بخش‌های پیاده‌سازی Coroutine، مفهومی به نام `Coroutine Frame` است.

هنگامی که یک Coroutine ایجاد می‌شود، کامپایلر فضایی برای نگهداری وضعیت آن در نظر می‌گیرد. این فضا معمولاً شامل موارد زیر است:

- پارامترهای Coroutine که باید در طول عمر آن در دسترس باشند.
- متغیرهای محلی که در نقاط Suspend زنده می‌مانند.
- وضعیت اجرای Coroutine.
- اطلاعات مربوط به Promise Type.
- اطلاعات موردنیاز برای ادامه اجرای Coroutine.

این ساختار معمولاً در حافظه Dynamic Allocation می‌شود، اما استاندارد تضمین نمی‌کند که همیشه تخصیص حافظه در Heap انجام شود. کامپایلر در شرایط مشخص می‌تواند تخصیص را حذف یا بهینه‌سازی کند.

### **ارتباط Task و Coroutine Frame**

در طراحی `std::execution::task`، Task مالک Handle مربوط به Coroutine است و Coroutine Frame تا زمانی که چرخه عمر آن به پایان نرسیده باشد باید معتبر باقی بماند.

نمای ساده این ارتباط به شکل زیر است:

**std::execution::task**

Return Object

Owns coroutine handle

**Coroutine Frame**

Promise Type

Local Variables

Coroutine State

Suspension Information

نکته مهم این است که Handle به‌تنهایی مالک حافظه نیست. `std::coroutine_handle` یک ابزار برای دسترسی و کنترل Coroutine است و مدیریت مالکیت حافظه به نوع بازگشتی و طراحی Promise وابسته است.

در نتیجه، نباید فرض کرد که نگهداری یک Handle در هر نقطه‌ای از برنامه، عمر Coroutine Frame را تضمین می‌کند.

### **چرخه عمر Coroutine Frame**

چرخه عمر کلی یک Coroutine را می‌توان به شکل زیر در نظر گرفت:

1. **ایجاد Coroutine**

   با فراخوانی تابع Coroutine، حافظه موردنیاز برای Frame در صورت نیاز تخصیص داده می‌شود و Promise ساخته می‌شود.
2. **ایجاد Return Object**

   شیء Task از طریق `get_return_object` ایجاد می‌شود و ارتباط آن با Coroutine Frame برقرار می‌شود.
3. **تعلیق اولیه**

   Coroutine در حالت Lazy در نقطه Initial Suspend متوقف می‌شود.
4. **شروع اجرا**

   عملیات Sender از طریق Receiver متصل و Start می‌شود و اجرای Coroutine آغاز می‌شود.
5. **اجرای بدنه**

   Coroutine می‌تواند اجرا شود، Suspend شود و دوباره Resume شود.
6. **تکمیل Coroutine**

   عملیات موفق، خطا یا توقف به مسیر Completion مربوط منتقل می‌شود.
7. **آزادسازی منابع**

   پس از پایان مالکیت و اتمام چرخه عمر Operation State، منابع و Coroutine Frame آزاد می‌شوند.

این چرخه به این معنی نیست که هر Suspend شدن باعث آزادسازی Frame می‌شود. Frame باید در طول تمام Suspendهای معتبر باقی بماند.

### **نکات مهم درباره Operation State**

در مدل Sender/Receiver، عملیات پس از فراخوانی `connect` به یک Operation State تبدیل می‌شود.

Operation State مسئول نگهداری اطلاعات لازم برای اجرای عملیات است و باید تا زمان تکمیل عملیات زنده بماند.

به همین دلیل، این کد از نظر طراحی صحیح نیست:

```cpp
auto makeOperation() {
    auto sender = ex::just(42);

    auto operation = ex::connect(
        std::move(sender),
        MyReceiver{}
    );

    return operation;
}
```

اگر نوع Receiver و Operation State را در نظر بگیریم، بازگرداندن Operation State به‌صورت Move می‌تواند در بعضی طراحی‌ها معتبر باشد؛ اما نکته اصلی این است که Operation State نباید قبل از تکمیل عملیات از بین برود.

در APIهای Sender/Receiver، Operation State معمولاً یک شیء غیرقابل‌کپی و دارای Lifetime مشخص است و نباید آن را مانند یک Future معمولی تصور کرد.

### **مدیریت Exception**

در Coroutineهای استاندارد، Exceptionهایی که در بدنه Coroutine مدیریت نمی‌شوند از طریق `unhandled_exception` به Promise منتقل می‌شوند.

در `std::execution::task`، مسیر پیش‌فرض مدیریت Exception با مدل Completion Signalها هماهنگ شده است.

به‌صورت پیش‌فرض، خطاهای Exception از طریق این Completion Signal منتقل می‌شوند:

```cpp
std::exception_ptr
```

در نتیجه، اگر Coroutine با Exception مدیریت‌نشده‌ای مواجه شود، Task آن را به مسیر `set_error` منتقل می‌کند.

برای مثال:

```cpp
#include <execution>
#include <stdexcept>

namespace ex = std::execution;

ex::task<int> calculate() {
    throw std::runtime_error("Calculation failed");

    co_return 42;
}
```

در این مثال، Coroutine با Exception تکمیل می‌شود و نتیجه عادی `42` تحویل داده نمی‌شود.

مصرف‌کننده Sender می‌تواند خطا را از طریق Receiver دریافت کند. همچنین اگر Task دیگری آن را با `co_await` مصرف کند، خطای دریافتی می‌تواند به شکل Exception در جریان اجرای Coroutine ظاهر شود.

نکته مهم این است که Exception تنها مسیر خطای ممکن نیست. مدل Sender/Receiver اجازه می‌دهد Error Types دیگری نیز از طریق Environment تعریف شوند.

### **مدیریت Cancellation**

در برنامه‌های Asynchronous، تکمیل عملیات همیشه به معنی موفقیت نیست. گاهی مصرف‌کننده دیگر به نتیجه احتیاج ندارد یا عملیات باید به دلایل مختلف متوقف شود.

برای مثال:

- کاربر درخواست HTTP را لغو کرده است.
- اتصال شبکه قطع شده است.
- زمان مجاز عملیات به پایان رسیده است.
- یک عملیات بالادستی لغو شده است.
- برنامه در حال Shutdown است.

در مدل Sender/Receiver، مسیر توقف با Completion Signal زیر مشخص می‌شود:

```cpp
set_stopped()
```

در طراحی `std::execution::task`، Cancellation با استفاده از Stop Token و Stop Source مدیریت می‌شود.

به‌طور کلی، Task یک Stop Source دارد که Stop Token مربوط به آن می‌تواند به عملیات داخلی منتقل شود. Stop Token داخلی نیز به درخواست توقف دریافتی از Environment مربوط به Receiver متصل می‌شود.

این ساختار امکان انتقال درخواست Cancellation از سطح بالاتر به Coroutine و عملیات فرزند آن را فراهم می‌کند.

اما یک نکته بسیار مهم وجود دارد:

**Cancellation الزاماً به معنی خاتمه فوری Coroutine نیست.**

درخواست Stop یک مکانیزم Cooperative است. یعنی عملیات باید قابلیت پاسخ‌گویی به Stop Request را داشته باشد.

اگر یک تابع طولانی بدون نقطه بررسی Cancellation اجرا شود، صرفاً ارسال Stop Request لزوماً باعث توقف فوری آن نخواهد شد.

### **تفاوت Cancellation و Destruction**

این دو مفهوم نباید با یکدیگر اشتباه گرفته شوند.

| مفهوم        | توضیح                                              |
| ------------ | -------------------------------------------------- |
| Cancellation | درخواست توقف عملیات                                |
| Completion   | رسیدن عملیات به یکی از مسیرهای تکمیل               |
| Destruction  | آزادسازی منابع و از بین رفتن اشیای مربوط به عملیات |

درخواست Cancellation می‌تواند به تکمیل عملیات از مسیر `set_stopped` منجر شود، اما این دو مفهوم یکی نیستند.

همچنین نباید هنگام فعال بودن یک Coroutine فرض کرد که با Destroy کردن Return Object می‌توان بدون توجه به وضعیت عملیات، Frame را آزاد کرد.

اگر Coroutine هنوز توسط یک عملیات خارجی یا Scheduler قابل Resume شدن باشد، آزادسازی زودهنگام Frame می‌تواند باعث Undefined Behavior و دسترسی به حافظه آزادشده شود.

بنابراین طراحی Cancellation باید با هماهنگی کامل بین Coroutine، Operation State، Receiver و Scheduler انجام شود.

### **نکات مهم درباره منابع و Referenceها**

از آنجا که Coroutine ممکن است در نقاط مختلف Suspend شود، نگهداری Reference به اشیایی با Lifetime کوتاه می‌تواند خطرناک باشد.

برای مثال:

```cpp
ex::task<void> process() {
    std::string value = "Hello";

    co_await ex::just();

    std::cout << value << '\n';
}
```

در این مثال، متغیر `value` در Coroutine Frame نگهداری می‌شود و در زمان Resume شدن همچنان معتبر است.

اما اگر Coroutine به یک متغیر محلی متعلق به تابع فراخواننده Reference داشته باشد و آن تابع قبل از تکمیل Coroutine به پایان برسد، امکان Dangling Reference وجود دارد.

برای طراحی APIهای Asynchronous باید مالکیت داده‌ها و طول عمر منابع به‌صورت صریح مشخص شود.

## **ترکیب Task با Senders و Receivers**

### **چرا ترکیب Task و Sender اهمیت دارد؟**

یکی از مشکلات رایج در برنامه‌نویسی Asynchronous، تفاوت بین دو سبک نوشتن کد است.

در سبک Coroutine، منطق برنامه به شکل Sequential نوشته می‌شود:

```cpp
auto user = co_await getUser();
auto orders = co_await getOrders(user.id);
auto result = co_await calculateTotal(orders);
```

اما در سبک Sender، عملیات‌ها با استفاده از الگوریتم‌های Composition به یکدیگر متصل می‌شوند:

```cpp
auto operation =
    getUser()
    | ex::let_value([](auto user) {
        return getOrders(user.id);
    });
```

هر دو روش می‌توانند برای طراحی سیستم‌های Asynchronous مناسب باشند.

مزیت `std::execution::task` این است که این دو سبک را به یکدیگر متصل می‌کند.

### **استفاده از Sender داخل Task**

برای مثال، فرض کنید یک Sender مقدار مشخصی را تولید می‌کند:

```cpp
ex::task<int> calculate() {
    int first = co_await ex::just(10);
    int second = co_await ex::just(20);

    co_return first + second;
}
```

در این مثال، دو Sender مستقل در داخل یک Coroutine استفاده شده‌اند.

این روش برای عملیات Sequential مناسب است؛ یعنی زمانی که نتیجه عملیات دوم به نتیجه عملیات اول وابسته باشد.

### **ترکیب عملیات مستقل با when_all**

اگر دو عملیات به یکدیگر وابسته نباشند، بهتر است امکان اجرای هم‌زمان آن‌ها را در نظر بگیریم.

برای این کار می‌توان از الگوریتم `when_all` استفاده کرد.

```cpp
ex::task<int> fetchFirst() {
    co_return 10;
}

ex::task<int> fetchSecond() {
    co_return 20;
}

ex::task<int> calculate() {
    auto [first, second] =
        co_await ex::when_all(
            fetchFirst(),
            fetchSecond()
        );

    co_return first + second;
}
```

در این مثال، دو Task مستقل با `when_all` ترکیب می‌شوند.

الگوریتم `when_all` عملیات فرزند را به‌صورت هم‌زمان در مدل Sender/Receiver اجرا می‌کند و پس از تکمیل آن‌ها، نتایج را در اختیار Coroutine قرار می‌دهد.

البته هم‌زمانی واقعی به Scheduler و ماهیت عملیات وابسته است. صرف استفاده از `when_all` تضمین نمی‌کند که دو عملیات حتماً روی دو Thread متفاوت اجرا شوند.

### **مدیریت وابستگی بین عملیات‌ها**

فرض کنید یک سیستم سفارش‌گیری داریم که ابتدا اطلاعات کاربر را دریافت می‌کند، سپس سفارش‌های او را می‌خواند و در نهایت مجموع هزینه را محاسبه می‌کند.

در چنین شرایطی، عملیات‌ها وابستگی ترتیبی دارند.

```cpp
ex::task<int> calculateOrderTotal() {
    auto user = co_await getUser();

    auto orders = co_await getOrders(user.id);

    int total = co_await calculateTotal(orders);

    co_return total;
}
```

این روش خوانایی بالایی دارد، زیرا ساختار کد به ترتیب منطقی عملیات نزدیک است.

در مقابل، اگر بخواهیم همین منطق را با الگوریتم‌های Sender پیاده‌سازی کنیم، معمولاً از ترکیبی از `let_value` و `then` استفاده می‌کنیم.

بنابراین انتخاب بین Coroutine و Sender Pipeline بیشتر به ساختار منطق برنامه و نیازهای معماری بستگی دارد تا یک تفاوت بنیادی در قابلیت اجرای Asynchronous.

### **استفاده از Task در Pipeline**

یکی از مزایای Sender بودن Task این است که می‌توان آن را مستقیماً وارد Pipeline کرد.

برای مثال:

```cpp
ex::task<int> calculate() {
    co_return 21;
}

int main() {
    auto operation =
        calculate()
        | ex::then([](int value) {
            return value * 2;
        });

    auto result = ex::sync_wait(std::move(operation));

    if (result) {
        std::cout << std::get<0>(*result) << '\n';
    }
}
```

در این مثال:

- تابع `calculate` یک Task تولید می‌کند.
- الگوریتم `then` یک مرحله پردازش به عملیات اضافه می‌کند.
- `sync_wait` کل عملیات را اجرا کرده و منتظر تکمیل آن می‌ماند.

این ترکیب نشان می‌دهد که Task فقط یک نوع بازگشتی مخصوص Coroutine نیست، بلکه می‌تواند در کنار سایر اجزای استاندارد Execution استفاده شود.

### **مدیریت خطا در ترکیب Taskها**

در مدل Sender/Receiver، خطا یک Completion Channel مستقل است.

این ویژگی اجازه می‌دهد خطاها در سطح Pipeline مدیریت شوند.

برای مثال:

```cpp
auto operation =
    calculate()
    | ex::upon_error([](std::exception_ptr error) {
        try {
            std::rethrow_exception(error);
        }
        catch (const std::exception& e) {
            std::cerr << e.what() << '\n';
        }

        return -1;
    });
```

در این مثال، اگر عملیات `calculate` با Exception تکمیل شود، الگوریتم `upon_error` می‌تواند آن را دریافت کرده و یک مقدار جایگزین تولید کند.

توجه کنید که این مثال فرض می‌کند Completion Signatureهای عملیات با نوع Exception مورد استفاده در Handler سازگار هستند.

در طراحی APIهای حرفه‌ای باید به نوع دقیق Error Completionها توجه کرد؛ زیرا Senderها الزاماً فقط `std::exception_ptr` تولید نمی‌کنند.

### **تفاوت Error و Stopped**

در مدل Sender/Receiver سه مسیر اصلی تکمیل وجود دارد:

| مسیر          | مفهوم                                |
| ------------- | ------------------------------------ |
| `set_value`   | عملیات با موفقیت تکمیل شده است       |
| `set_error`   | عملیات با خطا تکمیل شده است          |
| `set_stopped` | عملیات بدون تکمیل عادی متوقف شده است |

این تفکیک از نظر طراحی بسیار مهم است.

برای مثال، در یک سیستم شبکه‌ای:

- دریافت موفق پاسخ HTTP می‌تواند `set_value` باشد.
- وقوع خطای ارتباطی می‌تواند `set_error` باشد.
- لغو درخواست توسط کاربر می‌تواند `set_stopped` باشد.

نباید Cancellation را به‌صورت خودکار یک Exception در نظر گرفت؛ زیرا این دو مسیر از نظر معنایی و قراردادی متفاوت هستند.

## **مدیریت Scheduler و Execution Context**

### **نقش Scheduler در Task**

در برنامه‌های Asynchronous، مشخص کردن اینکه یک عملیات چه زمانی اجرا شود کافی نیست؛ باید بدانیم عملیات روی چه Execution Context یا Scheduler اجرا خواهد شد.

برای مثال، یک برنامه ممکن است چند نوع عملیات داشته باشد:

- عملیات I/O روی یک Event Loop.
- پردازش داده روی Thread Pool.
- عملیات CPU-intensive روی Parallel Scheduler.
- عملیات مربوط به UI روی Thread اصلی.

در مدل Sender/Receiver، Scheduler مسئول تعیین محل اجرای عملیات است.

در `std::execution::task` نیز مفهومی به نام `task_scheduler` وجود دارد که برای نگهداری Scheduler جاری Task استفاده می‌شود.

نوع `task_scheduler` یک Type-Erased Scheduler است؛ یعنی می‌تواند Schedulerهای مختلف را پشت یک Interface واحد قرار دهد.

این قابلیت کمک می‌کند Task بتواند بدون وابستگی مستقیم به نوع Concrete Scheduler، عملیات فرزند را مدیریت کند.

### **تفاوت starts_on و continues_on**

دو الگوریتم مهم در مدیریت محل اجرای عملیات عبارت‌اند از:

- `starts_on`
- `continues_on`

الگوریتم `starts_on` مشخص می‌کند که عملیات از ابتدا روی Scheduler مشخص‌شده آغاز شود.

در مقابل، `continues_on` مشخص می‌کند که ادامه اجرای عملیات پس از تکمیل مرحله قبلی روی Scheduler موردنظر انجام شود.

برای مثال:

```cpp
auto operation =
    ex::starts_on(
        threadPoolScheduler,
        ex::just(42)
    );
```

در این مثال، عملیات از طریق Scheduler مشخص‌شده آغاز می‌شود.

نمونه دیگری:

```cpp
auto operation =
    ex::continues_on(
        someOperation,
        threadPoolScheduler
    );
```

در این مثال، ادامه عملیات روی Scheduler موردنظر منتقل می‌شود.

این دو الگوریتم را نباید با یکدیگر اشتباه گرفت. تفاوت آن‌ها در نقطه‌ای است که انتقال Execution Context انجام می‌شود.

### **مفهوم Scheduler Affinity**

یکی از ویژگی‌های مهم Task استاندارد، پشتیبانی از Scheduler Affinity است.

منظور از Scheduler Affinity این است که عملیات داخل Coroutine تا حد امکان روی Scheduler مرتبط با اجرای Task ادامه پیدا کند.

این رفتار باعث می‌شود برنامه‌نویس مجبور نباشد برای هر عملیات داخلی به‌صورت دستی Scheduler را مشخص کند.

برای مثال:

```cpp
ex::task<void> processRequest() {
    auto request = co_await readRequest();

    auto result = co_await processData(request);

    co_await writeResponse(result);
}
```

در این مثال، Task می‌تواند Execution Context مناسب را در طول اجرای Coroutine حفظ کند.

البته اگر یک Sender روی Scheduler دیگری تکمیل شود، ممکن است انتقال Execution Context لازم باشد.

این موضوع به‌ویژه برای برنامه‌هایی که از چند Scheduler استفاده می‌کنند اهمیت دارد.

### **معرفی الگوریتم affine**

در طراحی جدید Execution، الگوریتم `affine` برای مدیریت Scheduler Affinity در نظر گرفته شده است.

این الگوریتم تلاش می‌کند عملیات را روی Scheduler مربوط به شروع عملیات تکمیل کند.

تفاوت مهم آن با `continues_on` این است که اگر عملیات از قبل روی Scheduler مناسب تکمیل شود، امکان حذف انتقال غیرضروری وجود دارد.

برای مثال:

```cpp
auto operation =
    someOperation()
    | ex::affine;
```

در اینجا `affine` اطلاعات Scheduler موردنیاز را از Environment مربوط به Receiver دریافت می‌کند.

در نتیجه، نیازی نیست Scheduler به‌صورت جداگانه به الگوریتم داده شود.

این ویژگی برای Task اهمیت زیادی دارد، زیرا می‌تواند هماهنگی بین عملیات Await شده و Scheduler جاری Coroutine را ساده‌تر کند.

### **نقش P3941R4 و P4151R1**

دو پیشنهاد WG21 در تکامل Scheduler Affinity اهمیت دارند.

**پیشنهاد P3941R4 با عنوان Scheduler Affinity**

این پیشنهاد رفتار Scheduler Affinity را اصلاح کرد و جزئیات مربوط به انتقال Execution Context و Cancellation را بهبود داد.

یکی از نکات مهم آن این است که درخواست Stop نباید به شکلی به عملیات زمان‌بندی منتقل شود که Cleanup مربوط به Cancellation روی Execution Context نامناسب انجام شود.

**پیشنهاد P4151R1 با عنوان Rename affine_on**

این پیشنهاد نام الگوریتم `affine_on` را به `affine` تغییر داد.

دلیل تغییر نام این بود که Interface جدید الگوریتم دیگر Scheduler را به‌عنوان پارامتر دریافت نمی‌کند و Scheduler از Environment مربوط به Receiver استخراج می‌شود.

بنابراین استفاده از واژه `on` که معمولاً رابطه بین دو شیء را نشان می‌دهد، دیگر مناسب نبود.

این تغییر صرفاً یک تغییر ظاهری نیست؛ بلکه بازتاب تغییر در طراحی Interface الگوریتم است.

### **پشتیبانی task_scheduler از Parallel Bulk Execution**

یکی دیگر از موضوعات مرتبط با Scheduler استاندارد، اجرای Parallel عملیات Bulk است.

الگوریتم `bulk` برای اجرای یک عملیات روی مجموعه‌ای از Indexها یا عناصر استفاده می‌شود.

برای مثال، فرض کنید بخواهیم یک تابع را روی ۱۰۰۰ عنصر اجرا کنیم.

در حالت Parallel، Scheduler می‌تواند این عملیات را بین چند واحد اجرایی تقسیم کند.

اما `task_scheduler` در طراحی اولیه خود نمی‌توانست همیشه قابلیت Parallel Bulk Scheduler اصلی را به‌درستی حفظ کند.

این مسئله در پیشنهاد `P3927R2` بررسی شد.

این پیشنهاد باعث شد `task_scheduler` بتواند عملیات Bulk را با استفاده از قابلیت‌های Backend مربوط به Parallel Scheduler مدیریت کند.

در نتیجه، Type Erasure نباید باعث از بین رفتن قابلیت Parallel Execution در عملیات Bulk شود.

این موضوع برای برنامه‌هایی که از Task در کنار الگوریتم‌های Parallel استفاده می‌کنند اهمیت دارد.

## **مدیریت حافظه و Allocator در Task**

### **تخصیص حافظه برای Coroutine Frame**

همان‌طور که گفته شد، Coroutine Frame ممکن است برای نگهداری وضعیت اجرای Coroutine به حافظه Dynamic نیاز داشته باشد.

در طراحی‌های ساده، این حافظه معمولاً از طریق مکانیزم تخصیص حافظه مربوط به Coroutine تأمین می‌شود.

اما در سیستم‌های حرفه‌ای، همیشه استفاده از Global Heap انتخاب مناسبی نیست.

برای مثال:

- سیستم‌های Real-Time ممکن است به تخصیص حافظه قابل پیش‌بینی نیاز داشته باشند.
- سیستم‌های Embedded ممکن است محدودیت حافظه داشته باشند.
- برنامه‌های High-Performance ممکن است از Memory Pool استفاده کنند.
- سیستم‌های دارای تعداد زیادی Coroutine ممکن است به کنترل Allocation Overhead نیاز داشته باشند.

به همین دلیل، پشتیبانی از Allocator در Task اهمیت دارد.

### **معرفی P3980R1**

پیشنهاد WG21 با شناسه `P3980R1` با عنوان Task's Allocator Use، نحوه استفاده Task از Allocator را اصلاح کرد.

در این طراحی باید بین دو نوع تخصیص حافظه تفاوت قائل شویم:

- تخصیص حافظه برای Coroutine Frame.
- تخصیص حافظه برای Environment عملیات فرزند.

این دو تخصیص الزاماً نباید از یک Allocator استفاده کنند.

برای تخصیص Coroutine Frame می‌توان Allocator را هنگام فراخوانی Coroutine مشخص کرد.

برای مثال:

```cpp
#include <execution>
#include <memory>
#include <memory_resource>

namespace ex = std::execution;

ex::task<int> calculate(
    std::allocator_arg_t,
    std::pmr::polymorphic_allocator<std::byte> allocator,
    int value
) {
    co_return value * 2;
}

int main() {
    std::pmr::monotonic_buffer_resource resource;

    auto allocator =
        std::pmr::polymorphic_allocator<std::byte>{
            &resource
        };

    auto task = calculate(
        std::allocator_arg,
        allocator,
        21
    );
}
```

در این مثال، Allocator به‌صورت صریح برای تخصیص Coroutine Frame ارائه شده است.

توجه کنید که این مثال فقط Task را ایجاد می‌کند و هنوز عملیات آن را Start نمی‌کند.

همچنین در نسخه نهایی مورد بحث P3980R1، قرار گرفتن `allocator_arg` در ابتدای پارامترهای Coroutine مورد تأکید قرار گرفته است.

### **تفاوت Frame Allocator و Environment Allocator**

یکی از نکات مهم P3980R1 این است که Allocator مورد استفاده برای Environment عملیات فرزند می‌تواند از Environment مربوط به Receiver دریافت شود.

بنابراین دو مسئولیت از یکدیگر جدا می‌شوند:

| نوع Allocator         | محل دریافت                                       | کاربرد                            |
| --------------------- | ------------------------------------------------ | --------------------------------- |
| Frame Allocator       | هنگام فراخوانی Coroutine                         | تخصیص حافظه Coroutine Frame       |
| Environment Allocator | از Environment مربوط به Receiver هنگام `connect` | تأمین Allocator برای عملیات فرزند |

این جداسازی انعطاف‌پذیری بیشتری ایجاد می‌کند.

برای مثال، ممکن است Coroutine Frame از یک Memory Pool اختصاصی استفاده کند، اما عملیات فرزند Allocator مربوط به یک سیستم اجرایی دیگر را دریافت کنند.

### **نکات مهم درباره Memory Resource**

هنگام استفاده از `std::pmr::polymorphic_allocator` باید Lifetime مربوط به Memory Resource را با Lifetime Coroutine Frame هماهنگ کنیم.

در مثال قبلی، اگر `resource` قبل از آزادسازی Coroutine Frame از بین برود، آزادسازی حافظه از طریق Allocator می‌تواند به Undefined Behavior منجر شود.

بنابراین Memory Resource باید تا پایان عمر تمام تخصیص‌هایی که از آن استفاده می‌کنند معتبر باقی بماند.

این نکته در طراحی سیستم‌هایی که تعداد زیادی Task دارند بسیار مهم است.

## **مثال‌های کاربردی و طراحی API**

### **طراحی تابع Asynchronous**

فرض کنید یک کتابخانه برای دریافت اطلاعات از یک سرویس شبکه‌ای طراحی می‌کنیم.

یکی از اهداف این کتابخانه باید ارائه API ساده‌ای باشد که مصرف‌کننده مجبور نباشد جزئیات داخلی Scheduler و عملیات شبکه را بداند.

برای مثال، Interface می‌تواند به شکل زیر باشد:

```cpp
ex::task<User> getUser(int userId);

ex::task<std::vector<Order>> getOrders(int userId);

ex::task<int> calculateTotal(
    const std::vector<Order>& orders
);
```

در این طراحی، هر تابع یک Task بازمی‌گرداند.

مصرف‌کننده می‌تواند آن‌ها را به‌صورت Sequential ترکیب کند:

```cpp
ex::task<int> getUserTotal(int userId) {
    auto user = co_await getUser(userId);

    auto orders = co_await getOrders(user.id);

    co_return co_await calculateTotal(orders);
}
```

این ساختار باعث می‌شود Interface کتابخانه ساده و قابل فهم باشد.

البته در یک پیاده‌سازی واقعی باید درباره مالکیت داده‌ها، نوع Errorها، Cancellation و نحوه انتقال Scheduler تصمیم‌گیری شود.

### **طراحی Task با مدیریت خطا**

در طراحی APIهای حرفه‌ای، بهتر است مشخص کنیم که چه نوع خطاهایی می‌توانند از یک تابع Asynchronous خارج شوند.

برای مثال، یک عملیات شبکه ممکن است با خطاهای زیر مواجه شود:

- Connection Failure
- Timeout
- Authentication Failure
- Invalid Response

در Task استاندارد، مسیر پیش‌فرض Exception به‌صورت `std::exception_ptr` ارائه می‌شود؛ اما می‌توان Error Types را با استفاده از Environment سفارشی‌سازی کرد.

ساختار کلی Environment سفارشی به این شکل است:

```cpp
struct custom_environment {
    using error_types =
        ex::completion_signatures<
            ex::set_error_t(std::error_code)
        >;
};
```

و Task مربوط به آن می‌تواند به شکل زیر تعریف شود:

```cpp
ex::task<int, custom_environment> performOperation() {
    co_return 42;
}
```

در این طراحی، مجموعه Error Completionهای Task از طریق Environment تعیین می‌شود.

این قابلیت برای کتابخانه‌هایی مفید است که به‌جای Exception، از Error Code یا انواع اختصاصی خطا استفاده می‌کنند.

البته در طراحی واقعی باید اطمینان حاصل شود که مسیرهای خطای تولیدشده توسط Coroutine و Senderهای داخلی با Completion Signatureهای اعلام‌شده سازگار باشند.

### **استفاده از Task در یک API چندمرحله‌ای**

برای مثال، فرض کنید یک سیستم پردازش تصویر داریم که شامل سه مرحله است:

- دریافت تصویر.
- پردازش تصویر.
- ذخیره نتیجه.

می‌توان هر مرحله را به‌صورت یک Task مستقل طراحی کرد:

```cpp
ex::task<Image> loadImage(std::string path);

ex::task<Image> processImage(Image image);

ex::task<void> saveImage(
    const Image& image,
    std::string path
);
```

سپس مراحل را در یک Coroutine ترکیب کرد:

```cpp
ex::task<void> runPipeline() {
    auto image = co_await loadImage("input.png");

    auto processed =
        co_await processImage(std::move(image));

    co_await saveImage(
        processed,
        "output.png"
    );
}
```

این طراحی مزیت مهمی دارد: هر مرحله مسئولیت مشخصی دارد و می‌توان آن را به‌صورت مستقل توسعه داد، تست کرد و در سایر بخش‌های برنامه استفاده کرد.

همچنین در صورت نیاز می‌توان هر مرحله را به Sender Pipeline تبدیل کرد و از الگوریتم‌های استاندارد Execution برای Composition استفاده کرد.

### **انتخاب بین Sequential و Parallel Composition**

در طراحی Pipeline باید توجه کنیم که آیا عملیات‌ها به یکدیگر وابسته هستند یا خیر.

برای مثال، مراحل دریافت، پردازش و ذخیره تصویر به ترتیب به یکدیگر وابسته‌اند.

اما اگر بخواهیم دو تصویر مستقل را پردازش کنیم، می‌توانیم از Parallel Composition استفاده کنیم.

```cpp
ex::task<void> processImages() {
    auto [first, second] =
        co_await ex::when_all(
            processImage(loadFirstImage()),
            processImage(loadSecondImage())
        );
}
```

این قطعه صرفاً ساختار مفهومی Composition را نشان می‌دهد؛ برای استفاده عملی باید نوع ورودی و خروجی توابع با یکدیگر سازگار باشد و عملیات‌های بارگذاری نیز به‌درستی Start و مدیریت شوند.

در واقع، انتخاب بین Sequential و Parallel باید بر اساس Dependency Graph عملیات‌ها انجام شود، نه صرفاً برای استفاده از قابلیت Parallelism.

## **مقایسه Task استاندارد با کتابخانه‌های دیگر**

### **تفاوت با std::future**

نوع `std::future` از ++C11 در کتابخانه استاندارد وجود دارد.

این نوع برای دریافت نتیجه عملیات و انتظار برای تکمیل آن استفاده می‌شود.

برای مثال:

```cpp
#include <future>

std::future<int> calculate() {
    return std::async(
        std::launch::async,
        [] {
            return 42;
        }
    );
}
```

در مقابل، Task استاندارد ++C26 با مدل Coroutine و Sender/Receiver یکپارچه شده است.

| ویژگی                 | std::future                                 | std::execution::task                  |
| --------------------- | ------------------------------------------- | ------------------------------------- |
| استاندارد             | ++C11                                       | ++C26                                 |
| Coroutine Return Type | خیر                                         | بله                                   |
| Lazy Execution        | رفتار وابسته به منبع Future و Launch Policy | بله                                   |
| Composition           | محدود و بدون الگوریتم استاندارد عمومی       | پشتیبانی از Sender Algorithms         |
| Scheduler Integration | محدود                                       | یکپارچه با Execution                  |
| Cancellation          | رابط عمومی استاندارد برای Stop ندارد        | مبتنی بر Stop Token و Sender/Receiver |
| Completion Model      | Value یا Exception                          | Value، Error و Stopped                |

نکته مهم این است که `std::future` و `std::execution::task` جایگزین کامل یکدیگر نیستند.

`std::future` همچنان برای سناریوهایی که صرفاً به یک نتیجه قابل انتظار نیاز دارند کاربرد دارد.

اما Task برای ساخت سیستم‌های Asynchronous قابل ترکیب مناسب‌تر است.

### **مقایسه با cppcoro::task**

کتابخانه cppcoro یکی از پروژه‌های شناخته‌شده برای توسعه Coroutine در ++C است.

این کتابخانه پیش از استاندارد شدن Task در ++C26، امکاناتی برای نوشتن کدهای Asynchronous ارائه می‌کرد.

نوع `cppcoro::task<T>` از نظر مفهومی برای بازگرداندن نتیجه یک Coroutine طراحی شده است.

با این حال، نباید آن را دقیقاً معادل `std::execution::task<T>` در نظر گرفت.

تفاوت مهم این دو در مدل Composition و Integration است:

- `cppcoro::task` از طراحی اختصاصی کتابخانه cppcoro استفاده می‌کند.
- `std::execution::task` یک Sender استاندارد است و با اکوسیستم `std::execution` ترکیب می‌شود.

### **مقایسه با Boost.Asio::awaitable**

کتابخانه Boost.Asio از نوع زیر برای Coroutineها استفاده می‌کند:

```cpp
boost::asio::awaitable<T>
```

این نوع برای برنامه‌نویسی Asynchronous در محیط Boost.Asio طراحی شده است.

برای مثال:

```cpp
boost::asio::awaitable<void> process() {
    auto executor =
        co_await boost::asio::this_coro::executor;

    co_return;
}
```

یکی از ویژگی‌های مهم Boost.Asio، ارتباط نزدیک Coroutine با Executor و مدل I/O این کتابخانه است.

در مقابل، `std::execution::task` با مدل استاندارد Sender/Receiver طراحی شده است.

بنابراین اگر یک پروژه به امکانات شبکه‌ای Boost.Asio وابسته باشد، استفاده از `awaitable` همچنان انتخاب طبیعی آن خواهد بود.

### **مقایسه با folly::coro::Task**

کتابخانه Folly نیز نوع اختصاصی `folly::coro::Task<T>` را ارائه می‌کند.

این Task برای استفاده در اکوسیستم Asynchronous کتابخانه Folly طراحی شده است.

Folly امکاناتی مانند مدیریت Cancellation، Scheduler و Integration با سایر ابزارهای داخلی خود را ارائه می‌دهد.

در نتیجه، انتخاب بین `folly::coro::Task` و Task استاندارد باید بر اساس معماری کلی سیستم انجام شود.

### **جدول مقایسه کلی**

| ویژگی                     | std::execution::task | cppcoro::task   | Boost.Asio::awaitable | folly::coro::Task      |
| ------------------------- | -------------------- | --------------- | --------------------- | ---------------------- |
| وابستگی به کتابخانه خارجی | خیر                  | بله             | بله                   | بله                    |
| استاندارد بودن            | ++C26                | خیر             | خیر                   | خیر                    |
| Lazy Execution            | بله                  | بله             | بله                   | بله                    |
| Coroutine Support         | بله                  | بله             | بله                   | بله                    |
| Sender Integration        | بومی                 | نیازمند Adapter | نیازمند Integration   | نیازمند Integration    |
| Scheduler Integration     | std::execution       | اختصاصی         | Asio Executor         | Folly Executor         |
| Cancellation              | Stop Token           | وابسته به API   | Cancellation State    | Cancellation Framework |

**نکته:** این جدول مقایسه مفهومی است. جزئیات Cancellation، Scheduler و Lifetime در نسخه‌های مختلف این کتابخانه‌ها ممکن است متفاوت باشد.

## **بررسی پیشنهادهای WG21 مرتبط**

پنج مقاله WG21 که در این موضوع اهمیت دارند، هرکدام بخشی از طراحی و تکامل Task استاندارد را پوشش می‌دهند.

### **پیشنهاد P3552R3 — Add a Coroutine Task Type**

[مشاهده متن کامل P3552R3](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3552r3?utm_source=chatgpt.com)

این پیشنهاد اصلی‌ترین سند مربوط به `std::execution::task` است.

هدف آن معرفی یک نوع استاندارد برای بازگرداندن نتیجه Coroutine و یکپارچه کردن Coroutineها با مدل Sender/Receiver است.

مهم‌ترین موضوعات آن عبارت‌اند از:

- تعریف `std::execution::task<T, Environment>`.
- معرفی Promise Type اختصاصی.
- پشتیبانی از Lazy Execution.
- تبدیل Task به Sender.
- پشتیبانی از Completion Signatureها.
- مدیریت Exception و Cancellation.
- ارتباط Task با Scheduler و Environment.
- امکان Await کردن Senderها داخل Coroutine.

این پیشنهاد در ژوئن ۲۰۲۵ برای ورود به استاندارد ++C26 پذیرفته شد.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.open-std.org\&sz=32)

open-std.org+1



### **پیشنهاد P3980R1 — Task's Allocator Use**

[مشاهده متن کامل P3980R1](https://www.open-std.org/Jtc1/sc22/wg21/docs/papers/2026/p3980r1.html?utm_source=chatgpt.com)

این پیشنهاد به اصلاح نحوه استفاده از Allocator در Task می‌پردازد.

مهم‌ترین تغییرات آن عبارت‌اند از:

- مشخص کردن جایگاه `allocator_arg`.
- پشتیبانی از Allocator اختصاصی برای Coroutine Frame.
- جداسازی Allocator مربوط به Frame از Allocator مربوط به Environment.
- دریافت Environment Allocator از Receiver هنگام اتصال Task.

این تغییرات برای سیستم‌هایی که به مدیریت دقیق حافظه نیاز دارند اهمیت زیادی دارند.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.open-std.org\&sz=32)

open-std.org



### **پیشنهاد P3927R2 — task_scheduler Support for Parallel Bulk Execution**

[مشاهده متن کامل P3927R2](https://open-std.org/JTC1/SC22/WG21/docs/papers/2026/p3927r2.html?utm_source=chatgpt.com)

این پیشنهاد روی بهبود `task_scheduler` تمرکز دارد.

مشکل اصلی این بود که Type Erasure مربوط به `task_scheduler` نمی‌توانست در تمام شرایط قابلیت Parallel Bulk Execution مربوط به Scheduler اصلی را حفظ کند.

این پیشنهاد امکان استفاده بهتر از Backend مربوط به Parallel Scheduler را فراهم می‌کند.

در نتیجه، Task می‌تواند در کنار عملیات Bulk از قابلیت Parallel Execution نیز بهره ببرد.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://open-std.org\&sz=32)

open-std.org



### **پیشنهاد P3941R4 — Scheduler Affinity**

[مشاهده متن کامل P3941R4](https://wg21.link/P3941R4?utm_source=chatgpt.com)

این پیشنهاد رفتار Scheduler Affinity را اصلاح می‌کند.

موضوعات مهم آن عبارت‌اند از:

- هماهنگی بهتر Scheduler با Environment.
- جلوگیری از انتقال غیرضروری Execution Context.
- اصلاح رفتار Cancellation در عملیات زمان‌بندی.
- اطمینان از اجرای Cleanup روی Execution Context مناسب.

این پیشنهاد در تکامل الگوریتم `affine` نقش مهمی دارد.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://wg21.org\&sz=32)

wg21.org+1



### **پیشنهاد P4151R1 — Rename affine_on**

[مشاهده متن کامل P4151R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4151r1.pdf?utm_source=chatgpt.com#page=1)

این پیشنهاد نام الگوریتم `affine_on` را به `affine` تغییر می‌دهد.

دلیل اصلی تغییر نام، تغییر Interface الگوریتم است.

در طراحی جدید، Scheduler به‌عنوان پارامتر دریافت نمی‌شود، بلکه از Environment مربوط به Receiver استخراج می‌شود.

این تغییر نام در واقع نشان‌دهنده تکامل طراحی Scheduler Affinity است.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://open-std.org\&sz=32)

open-std.org



## **محدودیت‌ها و نکات مهم طراحی**

### **تفاوت Task استاندارد با یک Task عمومی برای تمام نیازها**

با وجود معرفی Task استاندارد در ++C26، نباید تصور کنیم که این نوع برای تمام سناریوهای Asynchronous مناسب‌ترین انتخاب است.

برای مثال:

- یک کتابخانه شبکه ممکن است به کنترل اختصاصی Executor نیاز داشته باشد.
- یک موتور بازی ممکن است به مدیریت خاص Frame و حافظه نیاز داشته باشد.
- یک سیستم Real-Time ممکن است به سیاست‌های اختصاصی Scheduling نیاز داشته باشد.
- یک سیستم Embedded ممکن است به محدود کردن Allocation نیاز داشته باشد.

در چنین شرایطی، Task اختصاصی می‌تواند انتخاب مناسب‌تری باشد.

استاندارد کردن یک Task به معنی حذف نیاز به سایر Task Typeها نیست.

### **محدودیت‌های مربوط به Coroutine Lifetime**

یکی از خطرناک‌ترین اشتباهات در طراحی Task، نادیده گرفتن Lifetime مربوط به Coroutine Frame است.

به‌خصوص زمانی که Coroutine از منابع زیر استفاده می‌کند:

- Reference به متغیرهای محلی.
- Pointer به اشیای خارجی.
- منابع شبکه.
- فایل‌ها و Handleهای سیستم‌عامل.
- Memory Resource اختصاصی.

باید اطمینان حاصل شود که این منابع تا زمانی که Coroutine به آن‌ها نیاز دارد معتبر باقی می‌مانند.

### **محدودیت‌های Cancellation**

درخواست Cancellation الزاماً به معنی توقف فوری عملیات نیست.

اگر عملیات داخل Coroutine به Cancellation پاسخ ندهد، ممکن است اجرای آن ادامه پیدا کند.

بنابراین برای طراحی سیستم‌های Asynchronous قابل اطمینان، باید Cancellation به‌صورت Cooperative و در هماهنگی با عملیات داخلی طراحی شود.

### **محدودیت‌های Scheduler**

استفاده از Task به معنی آن نیست که هر Task الزاماً روی یک Thread جداگانه اجرا می‌شود.

Scheduler مسئول تعیین نحوه اجرای عملیات است و ممکن است از Thread Pool، Event Loop یا Execution Context دیگری استفاده کند.

همچنین `sync_wait` می‌تواند اجرای برنامه را مسدود کند و نباید بدون توجه به معماری سیستم در مسیرهای Asynchronous استفاده شود.

### **محدودیت‌های پیاده‌سازی و سازگاری Compiler**

استاندارد شدن یک قابلیت به معنی پشتیبانی فوری تمام Compilerها و Standard Libraryها از آن نیست.

برای استفاده عملی باید این موارد بررسی شوند:

- پشتیبانی Compiler از ++C26.
- پیاده‌سازی Header مربوط به `<execution>`.
- پیاده‌سازی `std::execution::task`.
- پشتیبانی از Sender/Receiver و الگوریتم‌های موردنیاز.
- وضعیت پیاده‌سازی پیشنهادهای اصلاحی مرتبط.

برای بررسی وضعیت پیاده‌سازی می‌توان از موارد زیر استفاده کرد:

- [cppreference: std::execution::task](https://en.cppreference.com/w/cpp/execution/task?utm_source=chatgpt.com)
- [پیگیری پیاده‌سازی Task در libc++](https://github.com/llvm/llvm-project/issues/148182?utm_source=chatgpt.com)
- [پروژه stdexec](https://github.com/NVIDIA/stdexec?utm_source=chatgpt.com)

نکته مهم این است که `stdexec` یک پیاده‌سازی مرجع و تجربی مهم برای مدل Sender/Receiver است، اما نباید تمام جزئیات آن را بدون بررسی با API نهایی استاندارد یکسان دانست.

## **جمع‌بندی**

قابلیت `std::execution::task` یکی از اجزای مهم اکوسیستم Asynchronous در ++C26 است.

این قابلیت فاصله میان Coroutineهای معرفی‌شده در ++C20 و مدل Sender/Receiver را کاهش می‌دهد.

مهم‌ترین دستاوردهای این طراحی عبارت‌اند از:

- ارائه یک Task Type استاندارد برای Coroutineها.
- استفاده از Lazy Execution برای کنترل زمان آغاز عملیات.
- امکان استفاده از Senderها در داخل Coroutine با `co_await`.
- امکان استفاده از Task در Pipelineهای Sender.
- پشتیبانی از Value، Error و Stopped Completion.
- مدیریت Cancellation از طریق Stop Token.
- هماهنگی با Scheduler و Execution Environment.
- امکان کنترل تخصیص حافظه Coroutine Frame.
- قابلیت ترکیب عملیات Sequential و Parallel.

از نظر معماری، مهم‌ترین نکته این است که Coroutine و Sender/Receiver دو رقیب برای برنامه‌نویسی Asynchronous نیستند.

Coroutine یک روش برای بیان منطق عملیات است و Sender/Receiver یک مدل عمومی برای توصیف، ترکیب و اجرای عملیات Asynchronous فراهم می‌کند.

`std::execution::task` این دو مدل را به یکدیگر متصل می‌کند و به برنامه‌نویس اجازه می‌دهد از سادگی Coroutineها در کنار قابلیت‌های Composition و Scheduling مدل Sender/Receiver استفاده کند.

به همین دلیل، آشنایی با Task استاندارد برای توسعه‌دهندگانی که روی سیستم‌های چندنخی، موتورهای بازی، زیرساخت‌های شبکه، پردازش موازی و کتابخانه‌های Asynchronous کار می‌کنند اهمیت زیادی دارد.

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>