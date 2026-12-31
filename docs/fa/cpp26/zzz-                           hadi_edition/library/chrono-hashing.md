<div align="center">

[🇺🇸 English](../../en/cpp26/chrono-hashing.md) | [🇮🇷 فارسی](./chrono-hashing.md)

</div>

---

# **پشتیبانی از Hashing برای کلاس‌های مقداری Chrono در ++C26**

## **مقدمه**

کتابخانه استاندارد ++C از طریق ماژول `<chrono>` مجموعه‌ای از انواع داده برای مدیریت زمان، بازه‌های زمانی، تاریخ‌های تقویمی و ساعت‌ها (Clocks) ارائه می‌دهد.

این کتابخانه از ++C11 معرفی شد و در استانداردهای بعدی، به‌خصوص ++C20، قابلیت‌های گسترده‌تری برای کار با Calendar و Time Zone به دست آورد.

با وجود این قابلیت‌ها، یکی از محدودیت‌های مهم نسخه‌های قبلی این بود که بسیاری از انواع مقداری موجود در `std::chrono` به‌صورت مستقیم از `std::hash` پشتیبانی نمی‌کردند.

این محدودیت باعث می‌شد نتوانیم به‌سادگی از انواعی مانند `std::chrono::system_clock::time_point` یا `std::chrono::year_month_day` به‌عنوان کلید در Containerهای مبتنی بر Hash، مانند `std::unordered_map` و `std::unordered_set` استفاده کنیم.

پیشنهاد استانداردسازی **P2592R3: Hashing support for std::chrono value classes** این مشکل را برطرف کرد و پشتیبانی از `std::hash` را برای مجموعه‌ای از انواع مقداری `std::chrono` به استاندارد ++C26 اضافه کرد.

این قابلیت به ما اجازه می‌دهد مقادیر زمانی و تقویمی را مستقیماً Hash کنیم و بدون نیاز به نوشتن Custom Hasher، از آن‌ها در ساختارهای داده مبتنی بر Hash استفاده کنیم.

نکته مهم این است که این قابلیت یک ویژگی از **Standard Library در ++C26** است، نه یک قابلیت جدید در زبان اصلی ++C.

## **مفهوم Hashing و مشکل موجود در نسخه‌های قبلی**

برای درک اهمیت این تغییر، ابتدا باید بدانیم چرا انواع `std::chrono` به Hashing نیاز دارند.

### **مفهوم Hashing**

در ++C، تابع `std::hash<T>` یک Hash Value برای اشیای نوع `T` تولید می‌کند.

این Hash Value معمولاً برای تعیین محل ذخیره‌سازی داده در ساختارهایی مانند `std::unordered_map` و `std::unordered_set` استفاده می‌شود.

برای مثال، در کد زیر از `std::string` به‌عنوان کلید استفاده می‌کنیم:

```cpp
#include <iostream>
#include <string>
#include <unordered_map>

int main() {
    std::unordered_map<std::string, int> users;

    users["Alice"] = 25;
    users["Bob"] = 30;

    std::cout << users["Alice"] << '\n';
}
```

در این مثال، کتابخانه استاندارد برای محاسبه Hash مربوط به کلیدهای `std::string` از `std::hash<std::string>` استفاده می‌کند.

اما مشکل زمانی ظاهر می‌شود که بخواهیم یک مقدار زمانی را به‌عنوان کلید استفاده کنیم:

```cpp
#include <chrono>
#include <unordered_map>

int main() {
    using namespace std::chrono;

    std::unordered_map<system_clock::time_point, int> events;

    auto now = system_clock::now();

    events[now] = 100;
}
```

کد بالا در پیاده‌سازی‌های استاندارد پیش از پشتیبانی از P2592R3 قابل اتکا نبود، زیرا `std::hash` برای این نوع به‌صورت استاندارد ارائه نشده بود.

در نتیجه، Container نمی‌توانست به‌صورت پیش‌فرض Hash مربوط به کلید را محاسبه کند.

### **چرا مقایسه‌پذیر بودن کافی نیست؟**

یکی از نکات مهم این است که قابلیت مقایسه و قابلیت Hash شدن دو ویژگی مستقل هستند.

برای مثال، یک نوع داده ممکن است از عملگرهای `operator==` و `operator<=>` پشتیبانی کند، اما همچنان فاقد `std::hash` باشد.

در واقع، Hashing به یک قرارداد مشخص بین Equality و Hash Function نیاز دارد.

مهم‌ترین شرط این قرارداد چنین است:

اگر دو شیء با یکدیگر برابر باشند، Hash آن‌ها نیز باید برابر باشد.

به بیان ریاضی:

\\[ a == b \implies hash(a) == hash(b) \\]

اما عکس این رابطه الزامی نیست:

\\[ hash(a) == hash(b) \centernot\implies a == b \\]

یعنی دو مقدار متفاوت می‌توانند Hash یکسانی داشته باشند. چنین اتفاقی Collision نامیده می‌شود.

این موضوع در طراحی تمام Hash Functionهای استاندارد ++C اهمیت دارد و پشتیبانی جدید `std::chrono` نیز از همین قرارداد پیروی می‌کند.

## **انواع پشتیبانی‌شده از Hashing در Chrono**

پیشنهاد P2592R3 پشتیبانی از `std::hash` را برای مجموعه‌ای از Value Classهای موجود در `std::chrono` اضافه می‌کند.

این انواع را می‌توان در چند گروه اصلی دسته‌بندی کرد.

### **پشتیبانی از Duration و Time Point**

دو قالب اصلی برای نمایش زمان و بازه‌های زمانی در کتابخانه `std::chrono` عبارت‌اند از:

- `std::chrono::duration`: برای نمایش یک بازه زمانی، مانند ثانیه، میلی‌ثانیه و ساعت.
- `std::chrono::time_point`: برای نمایش یک نقطه زمانی نسبت به مبدأ یک Clock مشخص.

در ++C26 هر دو نوع از `std::hash` پشتیبانی می‌کنند.

نمونه‌ای از این انواع:

```cpp
#include <chrono>
#include <unordered_map>
#include <iostream>

int main() {
    using namespace std::chrono;

    std::unordered_map<milliseconds, std::string> tasks;

    tasks[milliseconds{1000}] = "Task A";
    tasks[milliseconds{2000}] = "Task B";

    auto now = system_clock::now();

    std::unordered_map<system_clock::time_point, int> events;

    events[now] = 42;

    std::cout << tasks[milliseconds{1000}] << '\n';
}
```

در این مثال، هر دو نوع `milliseconds` و `system_clock::time_point` می‌توانند مستقیماً به‌عنوان کلید در `std::unordered_map` استفاده شوند.

نکته مهم درباره `duration` این است که نوع آن علاوه بر `Rep`، پارامتری به نام `Period` نیز دارد:

```cpp
template<
    class Rep,
    class Period = std::ratio<1>
>
class duration;
```

پارامتر `Rep` نوع داده‌ای است که مقدار شمارشی مدت‌زمان را نگهداری می‌کند و `Period` نسبت زمانی هر واحد را مشخص می‌کند.

برای مثال:

```cpp
using Seconds = std::chrono::duration<int>;
using Milliseconds = std::chrono::duration<int, std::milli>;
using Minutes = std::chrono::duration<int, std::ratio<60>>;
```

در نتیجه، Hashing باید با ساختار Template این کلاس‌ها سازگار باشد.

### **پشتیبانی از انواع Calendar**

یکی دیگر از گروه‌های مهم، انواع مربوط به Calendar هستند که در ++C20 معرفی شدند.

این انواع برای نمایش اجزای تاریخ و ترکیب آن‌ها استفاده می‌شوند.

انواع پشتیبانی‌شده عبارت‌اند از:

| نوع                                    | کاربرد                                             |
| -------------------------------------- | -------------------------------------------------- |
| `std::chrono::day`                     | نمایش روز ماه                                      |
| `std::chrono::month`                   | نمایش ماه                                          |
| `std::chrono::year`                    | نمایش سال                                          |
| `std::chrono::weekday`                 | نمایش روز هفته                                     |
| `std::chrono::weekday_indexed`         | نمایش یک روز مشخص از هفته با اندیس وقوع آن در ماه  |
| `std::chrono::weekday_last`            | نمایش آخرین روز مشخص از هفته در یک ماه             |
| `std::chrono::month_day`               | ترکیب ماه و روز                                    |
| `std::chrono::month_day_last`          | ترکیب ماه و آخرین روز آن                           |
| `std::chrono::month_weekday`           | ترکیب ماه و روز هفته با اندیس وقوع                 |
| `std::chrono::month_weekday_last`      | ترکیب ماه و آخرین روز هفته                         |
| `std::chrono::year_month`              | ترکیب سال و ماه                                    |
| `std::chrono::year_month_day`          | نمایش تاریخ کامل شامل سال، ماه و روز               |
| `std::chrono::year_month_day_last`     | نمایش سال، ماه و آخرین روز ماه                     |
| `std::chrono::year_month_weekday`      | نمایش تاریخ با استفاده از روز هفته و اندیس وقوع آن |
| `std::chrono::year_month_weekday_last` | نمایش تاریخ با استفاده از آخرین روز مشخص هفته      |

این انواع به ما اجازه می‌دهند اطلاعات تقویمی را به شکل ساختاریافته نگهداری کنیم.

برای مثال، به‌جای تبدیل تاریخ به یک `std::string` و استفاده از رشته به‌عنوان کلید، می‌توانیم مستقیماً از `std::chrono::year_month_day` استفاده کنیم.

```cpp
#include <chrono>
#include <iostream>
#include <string>
#include <unordered_map>

int main() {
    using namespace std::chrono;

    std::unordered_map<year_month_day, std::string> holidays;

    auto newYear = 2027y / January / 1d;
    auto christmas = 2027y / December / 25d;

    holidays[newYear] = "New Year";
    holidays[christmas] = "Christmas";

    std::cout << holidays[newYear] << '\n';
}
```

در این مثال، تاریخ‌ها مستقیماً به‌عنوان کلید استفاده شده‌اند و دیگر نیازی به تبدیل آن‌ها به رشته یا نوشتن Custom Hasher نیست.

### **پشتیبانی از Zoned Time و Leap Second**

علاوه بر انواع قبلی، پیشنهاد P2592R3 دو نوع دیگر را نیز پوشش می‌دهد:

- `std::chrono::zoned_time`: برای نمایش یک زمان همراه با Time Zone مشخص.
- `std::chrono::leap_second`: برای نمایش اطلاعات مربوط به Leap Second.

نوع `zoned_time` یک Template است و دو پارامتر اصلی دارد:

```cpp
template<
    class Duration,
    class TimeZonePtr = const time_zone*
>
class zoned_time;
```

برای Hash شدن این نوع، Hash مربوط به `Duration` و `TimeZonePtr` باید هر دو در دسترس باشند.

در مورد `leap_second` نیز یک Specialization مستقل از `std::hash` در نظر گرفته شده است.

### **انواعی که شامل این تغییر نمی‌شوند**

نکته مهم این است که تمام انواع موجود در `std::chrono` الزاماً Hashable نشده‌اند.

برای مثال، انواع زیر در پیشنهاد P2592R3 دارای Specialization جدید نیستند:

- `std::chrono::time_zone`
- `std::chrono::time_zone_link`

دلیل این تصمیم آن است که `time_zone` یک Regular Type نیست و Copyable بودن آن را نمی‌توان مانند Value Classهای مورد بحث در نظر گرفت. در کاربردهای معمول نیز معمولاً از Pointer به این اشیا استفاده می‌شود.

بنابراین، نباید تصور کنیم که با اضافه شدن این قابلیت، تمام انواع موجود در `std::chrono` به‌صورت خودکار از `std::hash` پشتیبانی می‌کنند.

## **نحوه کارکرد Hash Specializationها**

پیشنهاد P2592R3 برای هر گروه از انواع، شرایط مشخصی برای فعال بودن `std::hash` تعریف می‌کند.

این موضوع اهمیت دارد، زیرا صرف وجود یک Specialization به معنی Hashable بودن تمام Instanceهای یک Template نیست.

### **شرایط Hash شدن Duration**

برای `std::chrono::duration`، فعال بودن Specialization مربوط به `std::hash` به فعال بودن `std::hash<Rep>` وابسته است.

به بیان دقیق:

\\[ Hashable(duration\<Rep,Period>) \iff Hashable(Rep) \\]

بنابراین، اگر نوع `Rep` از Hash پشتیبانی نکند، نوع `duration` ساخته‌شده با آن نیز از Hash پشتیبانی نخواهد کرد.

برای مثال:

```cpp
std::chrono::milliseconds
```

از نوع `long long` یا `int` به‌عنوان Representation استفاده می‌کند و این انواع از Hash پشتیبانی می‌کنند.

اما اگر یک نوع سفارشی به‌عنوان `Rep` استفاده کنیم، باید Hash مربوط به آن نوع نیز فعال باشد.

### **شرایط Hash شدن Time Point**

برای `std::chrono::time_point` نیز شرایط مشابهی وجود دارد.

فعال بودن `std::hash<time_point>` به فعال بودن `std::hash<Duration>` وابسته است.

\\[ Hashable(time\\\_point\<Clock,Duration>) \iff Hashable(Duration) \\]

نکته جالب این است که در این شرط، Hash شدن خود `Clock` الزامی نیست.

برای مثال، نوع زیر از Hash پشتیبانی می‌کند:

```cpp
std::chrono::time_point<
    std::chrono::system_clock,
    std::chrono::system_clock::duration
>
```

زیرا `Duration` آن Hashable است.

### **شرایط Hash شدن Zoned Time**

برای `std::chrono::zoned_time` باید هر دو پارامتر Template از Hash پشتیبانی کنند:

\\[ \begin{aligned} &Hashable(zoned\\\_time\<Duration,TimeZonePtr>)\\\ &\iff Hashable(Duration) \land Hashable(TimeZonePtr) \end{aligned} \\]

این شرط منطقی است، زیرا یک مقدار `zoned_time` از اطلاعات مربوط به زمان و Time Zone تشکیل شده است.

### **وضعیت noexcept**

یکی از نکات استاندارد در این تغییر، تضمین یا عدم تضمین `noexcept` بودن Hash Functionها است.

برای Specializationهای زیر، استاندارد تضمین نمی‌کند که عملیات Hash حتماً `noexcept` باشد:

- `std::hash<std::chrono::duration>`
- `std::hash<std::chrono::time_point>`
- `std::hash<std::chrono::zoned_time>`

اما Specializationهای مربوط به انواع Calendar و `leap_second` دارای `operator()` با تضمین `noexcept` هستند.

این تفاوت در طراحی Generic Code و بررسی Exception Guaranteeها اهمیت دارد.

## **نکات مهم درباره Equality و Hash Consistency**

یکی از مهم‌ترین بخش‌های طراحی Hashing، رعایت رابطه بین Equality و Hash Value است.

### **برابری دو مقدار و Hash یکسان**

فرض کنید دو مقدار از یک نوع `std::chrono::duration` داشته باشیم:

```cpp
using namespace std::chrono;

seconds a{10};
seconds b{10};
```

از آنجا که این دو مقدار برابر هستند:

```cpp
assert(a == b);
```

Hash آن‌ها نیز باید یکسان باشد:

```cpp
auto h1 = std::hash<seconds>{}(a);
auto h2 = std::hash<seconds>{}(b);

assert(h1 == h2);
```

این رفتار یکی از الزامات اصلی `Cpp17Hash` است که Hash Functionهای استاندارد باید رعایت کنند.

### **تفاوت Durationهای دارای واحد متفاوت**

یکی از نکات ظریف در `std::chrono` این است که دو Duration با واحدهای متفاوت می‌توانند از نظر زمانی برابر باشند.

برای مثال:

```cpp
using namespace std::chrono;

milliseconds a{1000};
seconds b{1};

assert(a == b);
```

هر دو مقدار نشان‌دهنده یک ثانیه هستند.

اما نباید فرض کنیم که Hash مربوط به این دو مقدار، حتی در یک پیاده‌سازی مشخص، حتماً یکسان خواهد بود.

علت این است که دو مقدار از دو نوع متفاوت هستند:

```cpp
std::hash<std::chrono::milliseconds>
std::hash<std::chrono::seconds>
```

این دو Specialization مستقل هستند و استاندارد الزام نکرده است که Hash آن‌ها برای مقادیر معادل زمانی یکسان باشد.

در واقع، پیشنهاد P2592R3 عمداً مشخص نکرده است که Hash مربوط به `duration` دقیقاً چگونه محاسبه شود. این تصمیم به پیاده‌سازی‌ها اجازه می‌دهد در الگوریتم Hashing از اطلاعاتی مانند `Rep`، مقدار شمارشی و `Period` استفاده کنند.

بنابراین، اگر به Hash یکسان برای واحدهای زمانی متفاوت نیاز داریم، باید ابتدا همه مقادیر را به یک نوع مشترک تبدیل کنیم.

برای مثال:

```cpp
#include <chrono>
#include <cassert>
#include <unordered_set>

int main() {
    using namespace std::chrono;

    std::unordered_set<milliseconds> durations;

    durations.insert(milliseconds{1000});

    assert(durations.contains(seconds{1}));
}
```

در این مثال، متد `contains` یک مقدار از نوع `seconds` دریافت می‌کند؛ اما چون تبدیل ضمنی از `seconds` به `milliseconds` مجاز است، مقدار ورودی ابتدا به نوع کلید Container تبدیل می‌شود.

در نتیجه، عملیات جست‌وجو روی همان نوع `milliseconds` انجام می‌شود.

### **عدم پشتیبانی مستقیم از Heterogeneous Hashing**

پیشنهاد P2592R3 به‌صورت مستقیم Heterogeneous Hashing را برای Specializationهای جدید فعال نمی‌کند.

برای پشتیبانی از Heterogeneous Lookup، معمولاً Hash Function باید عضو نوعی به نام `is_transparent` داشته باشد.

برای مثال:

```cpp
struct TransparentHash {
    using is_transparent = void;

    // Hashing overloads would be provided here.
};
```

اما Specializationهای معرفی‌شده در P2592R3 چنین عضوی ندارند.

بنابراین، نمی‌توان انتظار داشت که بتوانیم بدون تبدیل نوع، تمام انواع معادل زمانی را مستقیماً برای جست‌وجو در یک Container استفاده کنیم.

این تصمیم از یک مشکل بالقوه جلوگیری می‌کند: ممکن است دو مقدار از انواع متفاوت با یکدیگر برابر باشند، اما Hash آن‌ها یکسان نباشد.

در نتیجه، ترکیب مستقیم آن‌ها در یک Hash Table با یک Hash Function مشترک می‌تواند قراردادهای مورد نیاز Container را نقض کند.

## **مدیریت مقادیر نامعتبر در Calendar Types**

یکی از نکات جالب طراحی P2592R3، نحوه برخورد با مقادیر نامعتبر یا دارای Unspecified State است.

انواع Calendar در `std::chrono` برخلاف بسیاری از انواع تاریخ در کتابخانه‌های دیگر، در تمام شرایط الزاماً یک تاریخ معتبر را نمایش نمی‌دهند.

### **مفهوم Unspecified State**

برای مثال، نوع `std::chrono::day` برای نگهداری روز ماه استفاده می‌شود.

مقادیر معتبر این نوع در محدوده مشخصی قرار دارند؛ اما سازنده آن الزاماً مقدار ورودی را اعتبارسنجی نمی‌کند.

```cpp
#include <chrono>

int main() {
    std::chrono::day validDay{15};
    std::chrono::day invalidDay{1234};

    bool valid = validDay.ok();
    bool invalid = invalidDay.ok();
}
```

در این مثال، مقدار `1234` باعث Undefined Behavior نمی‌شود؛ بلکه شیء ساخته‌شده دارای وضعیت نامشخص است.

به همین ترتیب، ساختن ترکیب‌های Calendar با مقادیر نامعتبر نیز می‌تواند وضعیت نامشخص ایجاد کند.

برای مثال:

```cpp
#include <chrono>

int main() {
    using namespace std::chrono;

    day d{1234};

    month_day md = April / d;

    year_month_day ymd = 2027y / md;

    bool valid = ymd.ok();
}
```

در این زنجیره، نامعتبر بودن `day` می‌تواند به مقادیر ترکیبی بعدی منتقل شود.

### **رفتار Hash برای مقادیر نامعتبر**

پیشنهاد P2592R3 مشخص می‌کند که Hash کردن یک Calendar Value دارای Unspecified State نباید باعث Undefined Behavior شود.

در چنین شرایطی، مقدار Hash نیز می‌تواند Unspecified باشد.

اما یک نکته بسیار مهم همچنان برقرار است:

**حتی برای مقادیر دارای Unspecified State نیز قرارداد Equality و Hash باید رعایت شود.**

یعنی اگر دو مقدار با یکدیگر برابر باشند، Hash آن‌ها باید برابر باشد.

برای مثال:

```cpp
#include <chrono>
#include <cassert>
#include <functional>

int main() {
    std::chrono::day d{1234};

    auto h1 = std::hash<std::chrono::day>{}(d);
    auto h2 = std::hash<std::chrono::day>{}(d);

    assert(h1 == h2);
}
```

با وجود نامعتبر بودن مقدار `day`، Hash کردن همان شیء باید نتیجه سازگار داشته باشد.

نکته مهم این است که Unspecified بودن مقدار Hash به معنی مجاز بودن رفتار تصادفی یا نقض الزامات Hash نیست.

### **تفاوت Unspecified Behavior و Undefined Behavior**

در این بخش باید تفاوت دو مفهوم مهم استاندارد ++C را در نظر بگیریم:

- **Undefined Behavior:** استاندارد هیچ الزام مشخصی درباره رفتار برنامه در آن شرایط ندارد.
- **Unspecified Value:** استاندارد اجازه می‌دهد پیاده‌سازی یکی از چندین نتیجه ممکن را انتخاب کند، بدون اینکه الزام داشته باشد کدام نتیجه را انتخاب کند.

در طراحی Calendar Types، استفاده از Unspecified State به معنی Undefined Behavior نیست.

بنابراین، نباید صرفاً به دلیل نامعتبر بودن یک تاریخ، فرض کنیم که Hash کردن آن نیز عملیاتی با Undefined Behavior است.

با این حال، در برنامه‌های واقعی بهتر است قبل از ذخیره‌سازی تاریخ‌ها در Containerها، اعتبار آن‌ها را بررسی کنیم:

```cpp
#include <chrono>
#include <unordered_map>
#include <string>

int main() {
    using namespace std::chrono;

    std::unordered_map<year_month_day, std::string> events;

    year_month_day date = 2027y / January / 15d;

    if (date.ok()) {
        events[date] = "Meeting";
    }
}
```

این کار باعث می‌شود داده‌های نامعتبر وارد ساختارهای اصلی برنامه نشوند.

## **کاربردهای عملی Hashing در برنامه‌های ++C**

پشتیبانی از Hashing برای انواع `std::chrono` صرفاً یک قابلیت نحوی نیست؛ بلکه در طراحی سیستم‌هایی که با داده‌های زمانی سروکار دارند، کاربردهای مهمی دارد.

### **استفاده از Time Point به‌عنوان کلید**

یکی از کاربردهای متداول، ذخیره رویدادها بر اساس زمان وقوع آن‌ها است.

برای مثال، در یک سیستم ثبت رویداد (Event Logging)، ممکن است بخواهیم اطلاعات مربوط به هر Timestamp را در یک Hash Table نگهداری کنیم.

```cpp
#include <chrono>
#include <unordered_map>
#include <string>
#include <iostream>

int main() {
    using namespace std::chrono;

    using Timestamp = system_clock::time_point;

    std::unordered_map<Timestamp, std::string> logs;

    auto event1 = system_clock::now();

    logs[event1] = "Application started";

    auto event2 = event1 + seconds{10};

    logs[event2] = "User logged in";

    for (const auto& [timestamp, message] : logs) {
        std::cout << message << '\n';
    }
}
```

در این مثال، هر Timestamp به‌عنوان یک کلید مستقل در Hash Table ذخیره می‌شود.

### **استفاده از Calendar Value برای Indexing**

در سیستم‌های مدیریت رزرو، تقویم، برنامه‌ریزی و مدیریت تعطیلات، ممکن است بخواهیم اطلاعات را بر اساس تاریخ دسته‌بندی کنیم.

برای مثال، می‌توانیم از `year_month_day` برای ساخت یک Index استفاده کنیم.

```cpp
#include <chrono>
#include <unordered_map>
#include <vector>
#include <string>

int main() {
    using namespace std::chrono;

    std::unordered_map<
        year_month_day,
        std::vector<std::string>
    > appointments;

    auto date1 = 2027y / January / 10d;
    auto date2 = 2027y / January / 15d;

    appointments[date1].push_back("Meeting A");
    appointments[date1].push_back("Meeting B");

    appointments[date2].push_back("Meeting C");
}
```

در این ساختار، هر تاریخ یک کلید مستقل است و می‌تواند چندین Appointment را نگهداری کند.

### **استفاده در Cache**

یکی از کاربردهای مهم Hash Table، پیاده‌سازی Cache است.

فرض کنید یک سیستم محاسباتی داریم که اطلاعات مربوط به یک بازه زمانی را از یک منبع خارجی دریافت می‌کند.

اگر یک درخواست با همان بازه زمانی قبلاً انجام شده باشد، می‌توانیم نتیجه را از Cache دریافت کنیم و از انجام مجدد عملیات جلوگیری کنیم.

```cpp
#include <chrono>
#include <unordered_map>
#include <string>

int main() {
    using namespace std::chrono;

    using TimeRange = seconds;

    std::unordered_map<TimeRange, std::string> cache;

    cache[TimeRange{3600}] = "Cached hourly statistics";

    auto requestedRange = TimeRange{3600};

    if (auto it = cache.find(requestedRange);
        it != cache.end()) {
        // Use cached data
        auto result = it->second;
    }
}
```

در این مثال، مدت‌زمان به‌عنوان کلید Cache استفاده شده است.

البته در یک سیستم واقعی، کلید Cache ممکن است از چندین پارامتر تشکیل شود؛ برای مثال، نوع گزارش، شناسه کاربر و بازه زمانی.

در چنین شرایطی می‌توان یک Struct سفارشی تعریف کرد و برای آن یک Hash Function مناسب ارائه داد.

### **نکات طراحی برای Cacheهای زمانی**

در طراحی Cacheهای مبتنی بر زمان باید چند موضوع را در نظر گرفت:

- **دقت زمانی:** اگر Cache بر اساس میلی‌ثانیه طراحی شده است، نباید بدون توجه به نیاز سیستم، مقادیر را به ثانیه تبدیل کنیم.
- **نوع Clock:** مقادیر `system_clock` و `steady_clock` از نظر معنایی یکسان نیستند و نباید آن‌ها را به‌جای یکدیگر استفاده کرد.
- **بازه زمانی:** برای ذخیره یک بازه، معمولاً به دو مقدار Start و End نیاز داریم و باید Equality و Hash مربوط به ترکیب آن‌ها را طراحی کنیم.
- **انقضای Cache:** Hash کردن یک مقدار زمانی به‌تنهایی مکانیزم Expiration ایجاد نمی‌کند و مدیریت زمان انقضا باید جداگانه پیاده‌سازی شود.

## **نحوه استفاده در نسخه‌های قبل از ++C26**

پیش از اضافه شدن P2592R3، برای استفاده از انواع `std::chrono` در Containerهای مبتنی بر Hash باید Custom Hasher تعریف می‌کردیم.

این موضوع همچنان برای پروژه‌هایی که از نسخه‌های قدیمی‌تر Standard Library استفاده می‌کنند اهمیت دارد.

### **پیاده‌سازی Custom Hasher برای Duration**

یک راه ساده، Hash کردن مقدار بازگشتی از `count()` است.

```cpp
#include <chrono>
#include <functional>
#include <unordered_set>

struct DurationHash {
    template<class Rep, class Period>
    std::size_t operator()(
        const std::chrono::duration<Rep, Period>& value
    ) const {
        return std::hash<Rep>{}(value.count());
    }
};

int main() {
    using namespace std::chrono;

    std::unordered_set<
        milliseconds,
        DurationHash
    > durations;

    durations.insert(milliseconds{1000});
    durations.insert(milliseconds{2000});
}
```

در این مثال، ابتدا مقدار شمارشی Duration را با `count()` دریافت می‌کنیم و سپس آن را با `std::hash<Rep>` به Hash Value تبدیل می‌کنیم.

این روش برای یک Container با کلید دارای نوع ثابت، مانند `milliseconds`، می‌تواند مناسب باشد.

اما یک محدودیت مهم دارد:

این Hasher، پارامتر `Period` را در محاسبه Hash در نظر نمی‌گیرد.

در نتیجه، اگر از یک Hasher مشترک برای انواع مختلف Duration استفاده کنیم، باید مراقب سازگاری Hash و Equality باشیم.

برای مثال، `1000ms` و `1s` از نظر زمانی برابر هستند، اما اگر مستقیماً مقدار `count()` آن‌ها را Hash کنیم، نتایج متفاوتی خواهند داشت.

بنابراین، اگر قرار است چند واحد زمانی در یک Hash Table با یک Equality مشترک نگهداری شوند، باید ابتدا یک Representation مشترک و دقیق برای آن‌ها تعریف کنیم.

### **پیاده‌سازی Custom Hasher برای Time Point**

برای `time_point` نیز می‌توانیم از Duration مربوط به آن استفاده کنیم.

```cpp
#include <chrono>
#include <functional>
#include <unordered_map>
#include <string>

struct TimePointHash {
    template<class Clock, class Duration>
    std::size_t operator()(
        const std::chrono::time_point<Clock, Duration>& value
    ) const {
        return std::hash<Duration>{}(value.time_since_epoch());
    }
};

int main() {
    using namespace std::chrono;

    using Timestamp = system_clock::time_point;

    std::unordered_map<
        Timestamp,
        std::string,
        TimePointHash
    > events;

    events[system_clock::now()] = "Application started";
}
```

در این پیاده‌سازی، ابتدا مقدار Duration مربوط به `time_point` را با `time_since_epoch()` دریافت می‌کنیم و سپس آن را Hash می‌کنیم.

از آنجا که نوع کلید Container ثابت است، این روش برای همین نوع مشخص قابل استفاده است.

### **پیاده‌سازی Custom Hasher برای Calendar Types**

برای انواع Calendar نیز می‌توانیم اجزای تشکیل‌دهنده تاریخ را Hash کنیم.

برای مثال، یک Hasher ساده برای `year_month_day`:

```cpp
#include <chrono>
#include <functional>
#include <unordered_map>
#include <string>

struct DateHash {
    std::size_t operator()(
        const std::chrono::year_month_day& date
    ) const noexcept {
        auto h1 = std::hash<int>{}(int(date.year()));
        auto h2 = std::hash<unsigned>{}(unsigned(date.month()));
        auto h3 = std::hash<unsigned>{}(unsigned(date.day()));

        auto seed = h1;

        seed ^= h2 + 0x9e3779b9 + (seed << 6) + (seed >> 2);
        seed ^= h3 + 0x9e3779b9 + (seed << 6) + (seed >> 2);

        return seed;
    }
};

int main() {
    using namespace std::chrono;

    std::unordered_map<
        year_month_day,
        std::string,
        DateHash
    > events;

    auto date = 2027y / January / 15d;

    if (date.ok()) {
        events[date] = "Important event";
    }
}
```

در این مثال، ابتدا اجزای سال، ماه و روز را جداگانه Hash می‌کنیم و سپس Hashهای حاصل را با یک روش ترکیبی به یک مقدار تبدیل می‌کنیم.

نکته مهم این است که الگوریتم ترکیب Hash باید با Equality نوع موردنظر سازگار باشد.

برای مثال، اگر نوعی امکان نمایش یک مقدار منطقی یکسان را با چند Representation مختلف داشته باشد، نباید بدون بررسی قرارداد Equality، Representation خام آن را Hash کنیم.

همچنین، در این پیاده‌سازی فرض شده است که تاریخ‌های نامعتبر پیش از ورود به Container فیلتر می‌شوند.

## **بررسی Feature-Test Macro**

برای تشخیص پشتیبانی از قابلیت‌های جدید کتابخانه استاندارد، می‌توانیم از Feature-Test Macro استفاده کنیم.

در مورد پشتیبانی از Hashing انواع `std::chrono`، ماکروی زیر به کار می‌رود:

```cpp
__cpp_lib_chrono
```

مقدار مرتبط با قابلیت P2592R3 برابر است با:

```cpp
202306L
```

این مقدار نشان‌دهنده اضافه شدن پشتیبانی از Hashing برای Value Classهای `std::chrono` است.

### **بررسی پشتیبانی در زمان کامپایل**

برای بررسی اینکه Standard Library مورد استفاده از این قابلیت پشتیبانی می‌کند یا خیر، می‌توانیم از کد زیر استفاده کنیم:

```cpp
#include <chrono>
#include <version>

#if defined(__cpp_lib_chrono) && __cpp_lib_chrono >= 202306L

    #define HAS_CHRONO_HASH_SUPPORT 1

#else

    #define HAS_CHRONO_HASH_SUPPORT 0

#endif

int main() {
#if HAS_CHRONO_HASH_SUPPORT
    // C++26 chrono hashing is available
#else
    // Use custom hashers
#endif
}
```

در این مثال، اگر مقدار ماکرو حداقل `202306L` باشد، قابلیت موردنظر در Standard Library موجود است.

نکته مهم این است که `__cpp_lib_chrono` از قبل برای قابلیت‌های دیگر کتابخانه Chrono نیز وجود داشته است.

برای مثال، مقدار `201907L` مربوط به قابلیت‌های Calendar و Time Zone در ++C20 است.

بنابراین، صرف تعریف شدن این ماکرو به معنی پشتیبانی از Hashing جدید نیست و باید مقدار آن را نیز بررسی کنیم.

### **تفاوت استاندارد زبان و پشتیبانی کتابخانه**

یکی از اشتباهات رایج، فرض کردن پشتیبانی کامل از یک قابلیت صرفاً به دلیل انتخاب استاندارد ++C26 در Compiler است.

در واقع، دو موضوع مستقل وجود دارد:

- **Language Mode:** مشخص می‌کند Compiler از کدام نسخه استاندارد زبان استفاده کند.
- **Standard Library Implementation:** مشخص می‌کند کتابخانه استاندارد چه قابلیت‌هایی را پیاده‌سازی کرده است.

برای مثال، ممکن است Compiler از استاندارد ++C26 پشتیبانی کند، اما نسخه Standard Library همراه آن هنوز تمام قابلیت‌های کتابخانه‌ای جدید را پیاده‌سازی نکرده باشد.

بنابراین، بررسی Feature-Test Macro روش مطمئن‌تری برای تشخیص وجود قابلیت در زمان کامپایل است.

## **وضعیت پشتیبانی در Compilerها و Standard Libraryها**

پشتیبانی از P2592R3 به نسخه Standard Library وابسته است، نه صرفاً نام Compiler.

بر اساس اطلاعات منتشرشده تا تاریخ نگارش این مستند، وضعیت قابل استناد به شکل زیر است:

| پیاده‌سازی      | نسخه دارای پشتیبانی گزارش‌شده                       |
| --------------- | --------------------------------------------------- |
| GCC / libstdc++ | GCC 16                                              |
| Clang / libc++  | libc++ 22                                           |
| MSVC STL        | هنوز نسخه دارای پشتیبانی در جدول مرجع مشخص نشده است |

نکات مهم درباره این جدول:

- **GCC:** پیاده‌سازی P2592R3 در شاخه GCC 16 با Commit مربوط به نوامبر 2025 اضافه شده است.
- **Clang:** قابلیت موردنظر در وضعیت C++26 کتابخانه libc++ با شماره نسخه 22 به‌عنوان Complete ثبت شده است.
- **MSVC:** نبود نسخه مشخص در جدول پشتیبانی، به‌تنهایی اثبات نمی‌کند که این قابلیت پیاده‌سازی نشده است.

همچنین، برای استفاده واقعی باید نسخه Compiler، نسخه Standard Library و مقدار Feature-Test Macro را با یکدیگر بررسی کنیم.

## **محدودیت‌ها و نکات طراحی**

با وجود اضافه شدن پشتیبانی استاندارد، چند نکته وجود دارد که در طراحی سیستم‌های حرفه‌ای باید در نظر گرفته شوند.

### **Hash Value پایدار نیست**

یکی از مهم‌ترین نکات این است که استاندارد ++C تضمین نمی‌کند Hash Value یک شیء در اجراهای مختلف برنامه یکسان باشد.

برای مثال، نباید Hash مربوط به یک `time_point` را در Database ذخیره کنیم و انتظار داشته باشیم که در اجرای بعدی برنامه نیز همان Hash تولید شود.

Hash Functionهای استاندارد برای استفاده در ساختارهای داده‌ای مانند `std::unordered_map` طراحی شده‌اند، نه برای ایجاد شناسه دائمی یا Serialization.

بنابراین:

- **مناسب:** استفاده از Hash برای جست‌وجو و Indexing در حافظه.
- **نامناسب:** استفاده از Hash به‌عنوان شناسه دائمی در Database.
- **نامناسب:** استفاده از Hash به‌عنوان جایگزین Timestamp واقعی.
- **نامناسب:** مقایسه Hashهای تولیدشده توسط دو پیاده‌سازی متفاوت Standard Library.

اگر به یک شناسه پایدار نیاز داریم، باید یک Representation مشخص و مستقل از پیاده‌سازی تعریف کنیم.

### **تفاوت Clockها**

نوع `time_point` علاوه بر Duration، پارامتری به نام `Clock` نیز دارد.

برای مثال:

```cpp
std::chrono::system_clock::time_point
std::chrono::steady_clock::time_point
```

این دو نوع، حتی اگر از نظر Representation داخلی مشابه باشند، از نظر معنایی متفاوت هستند.

`system_clock` برای نمایش زمان تقویمی و ارتباط با زمان سیستم استفاده می‌شود؛ در حالی که `steady_clock` برای اندازه‌گیری فاصله زمانی و عملیات‌هایی که به یک Clock یکنواخت نیاز دارند مناسب است.

بنابراین، نباید مقادیر این دو Clock را صرفاً بر اساس Hash یا Representation داخلی با یکدیگر مقایسه کنیم.

### **تغییرپذیری کلیدها**

مانند سایر Hash Tableها، تغییر مقدار کلید پس از قرار گرفتن آن در Container می‌تواند ساختار داخلی Hash Table را ناسازگار کند.

انواع مورد بحث در این پیشنهاد Value Type هستند و معمولاً به‌عنوان کلیدهای مستقل و بدون تغییر استفاده می‌شوند.

اما اگر یک Struct سفارشی شامل اطلاعات زمانی تعریف کنیم، باید مطمئن شویم که مقادیر مؤثر در Equality و Hash هنگام حضور شیء در Container تغییر نمی‌کنند.

### **برخورد Hash یا Collision**

هیچ تضمینی وجود ندارد که دو مقدار متفاوت، Hash متفاوتی داشته باشند.

برای مثال:

\\[ a \neq b \\]

الزاماً به این معنی نیست که:

\\[ hash(a) \neq hash(b) \\]

به همین دلیل، `std::unordered_map` علاوه بر Hash Function از Equality برای تشخیص واقعی کلیدها استفاده می‌کند.

بنابراین، نباید از Hash Value به‌تنهایی برای تشخیص برابری دو Timestamp یا تاریخ استفاده کنیم.

## **مقایسه قبل و بعد از ++C26**

تغییر اصلی P2592R3 را می‌توان در جدول زیر خلاصه کرد:

| ویژگی                    | قبل از ++C26                               | ++C26                        |
| ------------------------ | ------------------------------------------ | ---------------------------- |
| Hash کردن `duration`     | نیازمند Custom Hasher                      | پشتیبانی استاندارد           |
| Hash کردن `time_point`   | نیازمند Custom Hasher                      | پشتیبانی استاندارد           |
| Hash کردن Calendar Types | نیازمند Custom Hasher                      | پشتیبانی استاندارد           |
| Hash کردن `zoned_time`   | نیازمند Custom Hasher                      | پشتیبانی استاندارد           |
| Hash کردن `leap_second`  | نیازمند Custom Hasher                      | پشتیبانی استاندارد           |
| Heterogeneous Hashing    | پشتیبانی مستقیم وجود نداشت                 | همچنان پشتیبانی مستقیم ندارد |
| Feature-Test Macro       | مقدار `202306L` برای این قابلیت وجود نداشت | مقدار `202306L`              |

البته منظور از قبل از ++C26، وضعیت استاندارد است؛ ممکن است بعضی پیاده‌سازی‌ها Extension یا قابلیت‌های اختصاصی ارائه کرده باشند.

## **جمع‌بندی**

پیشنهاد **P2592R3** یکی از تغییرات کاربردی کتابخانه استاندارد در ++C26 است که پشتیبانی از `std::hash` را برای Value Classهای مهم `std::chrono` فراهم می‌کند.

مهم‌ترین نتایج این تغییر عبارت‌اند از:

- **استفاده مستقیم از انواع زمانی:** دیگر برای استفاده از `duration` و `time_point` در `std::unordered_map` و `std::unordered_set` نیازی به Custom Hasher نداریم.
- **پشتیبانی از Calendar Types:** انواعی مانند `year_month_day` و `month_day` نیز مستقیماً Hashable شده‌اند.
- **پشتیبانی از Zoned Time:** نوع `zoned_time` نیز تحت شرایط مشخص از Hash پشتیبانی می‌کند.
- **رعایت Equality:** تمام Specializationهای جدید باید قرارداد اصلی Hashing را رعایت کنند.
- **مدیریت Unspecified State:** Hash کردن Calendar Valueهای نامعتبر نباید باعث Undefined Behavior شود.
- **تشخیص قابلیت:** با استفاده از `__cpp_lib_chrono >= 202306L` می‌توان پشتیبانی از این قابلیت را بررسی کرد.

در مجموع، این تغییر باعث می‌شود استفاده از انواع `std::chrono` در ساختارهای داده‌ای مدرن ++C طبیعی‌تر، ساده‌تر و هماهنگ‌تر با سایر Value Typeهای کتابخانه استاندارد باشد.

## **منابع و مراجع**

- **WG21 Proposal:** [P2592R3 – Hashing support for std::chrono value classes](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2592r3.html?utm_source=chatgpt.com)
- **cppreference:** [std::hash for std::chrono](https://www.cppreference.com/Template%3Acpp/chrono/hash?utm_source=chatgpt.com)
- **cppreference:** [C++26 Standard Library Features](https://en.cppreference.com/w/cpp/26?utm_source=chatgpt.com)
- **libc++:** [C++26 Status](https://libcxx.llvm.org/Status/Cxx26.html?utm_source=chatgpt.com)
- **GCC:** [libstdc++ implementation of P2592R3](https://gcc.gnu.org/pipermail/libstdc%2B%2B-cvs/2025q4/044064.html?utm_source=chatgpt.com)

منبع اصلی استانداردسازی این قابلیت، سند P2592R3 است که جزئیات Design Decisions، الزامات Hashing، رفتار مقادیر نامعتبر و تغییرات پیشنهادی در Standard Library را تشریح می‌کند.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.open-std.org\&sz=32)

open-std.org+3


---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>