<div align="center">

[🇺🇸 English](../../en/cpp23/std_expected.md) | [🇮🇷 فارسی](./std_expected.md)

</div>

---

# آموزش جامع std::expected در ++C23

## مقدمه

مدیریت خطا یکی از مهم‌ترین جنبه‌های طراحی نرم‌افزارهای قابل‌اعتماد است. در برنامه‌های ++C، روش‌های مختلفی برای مدیریت خطا وجود دارد؛ از جمله استفاده از Exceptionها، مقادیر بازگشتی ویژه، Pointerها، `std::optional` و الگوهای مبتنی بر Error Code.

هرکدام از این روش‌ها مزایا و محدودیت‌های خاص خود را دارند. برای مثال، استفاده از Exception امکان جدا کردن مسیر اجرای عادی از مسیر خطا را فراهم می‌کند، اما همیشه انتخاب مناسبی برای APIهایی نیست که خطا بخشی طبیعی از قرارداد آن‌ها محسوب می‌شود.

از طرف دیگر، استفاده از Error Code در کنار خروجی از طریق پارامترهای مرجع یا Pointer می‌تواند باعث پیچیده شدن رابط توابع و افزایش احتمال اشتباه شود.

برای حل این مشکل، استاندارد ++C23 نوع کتابخانه‌ای `std::expected` را معرفی کرده است.

این نوع امکان نمایش نتیجه یک عملیات را به شکلی فراهم می‌کند که مقدار موفقیت‌آمیز و اطلاعات خطا هر دو بخشی از نوع بازگشتی تابع باشند.

با استفاده از `std::expected` می‌توان:

- نتیجه موفقیت‌آمیز یک عملیات را نمایش داد.
- اطلاعات خطا را به‌صورت Type-Safe نگهداری کرد.
- خطاهای قابل‌پیش‌بینی را بدون استفاده از Exception مدیریت کرد.
- خطاها را در زنجیره‌ای از عملیات منتقل کرد.
- قرارداد توابع را از طریق Type System مشخص کرد.
- از ترکیب عملیات موفقیت‌آمیز و مدیریت خطا با Monadic Operations استفاده کرد.

در این آموزش، ساختار داخلی، نحوه استفاده، عملیات اصلی، قابلیت‌های پیشرفته، محدودیت‌ها و کاربردهای عملی این نوع بررسی می‌شود.

## معرفی std::expected

نوع `std::expected` یک Standard Library Type است که در استاندارد ++C23 و در Header زیر معرفی شده است:

```cpp
#include <expected>
```

تعریف اصلی آن به شکل زیر است:

```cpp
template<class T, class E>
class expected;
```

در این تعریف:

- `T` نوع مقداری است که در صورت موفقیت عملیات بازگردانده می‌شود.
- `E` نوع اطلاعاتی است که در صورت شکست عملیات نگهداری می‌شود.

بنابراین، یک نمونه از `std::expected<T, E>` همیشه یکی از دو وضعیت زیر را دارد:

- **Value State:** شامل یک مقدار معتبر از نوع `T` است.
- **Error State:** شامل یک مقدار خطا از نوع `E` است.

برای مثال:

```cpp
std::expected<int, std::string>
```

این نوع می‌تواند یک عدد صحیح یا یک پیام خطا از نوع `std::string` را نگهداری کند.

نکته مهم این است که `std::expected` همواره در یکی از این دو وضعیت قرار دارد و برخلاف بعضی Unionهای سنتی، وضعیت بدون مقدار یا Valueless State ندارد.

### دلیل طراحی std::expected

فرض کنید تابعی برای تبدیل یک رشته به عدد نوشته‌ایم.

این عملیات ممکن است موفق باشد یا به دلایل مختلفی شکست بخورد:

- ورودی خالی باشد.
- رشته شامل کاراکترهای غیرمجاز باشد.
- مقدار ورودی از محدوده نوع مقصد خارج باشد.

یکی از روش‌های سنتی، استفاده از یک مقدار بازگشتی ویژه است:

```cpp
int parseNumber(const std::string& input) {
    if (input.empty()) {
        return -1;
    }

    return std::stoi(input);
}
```

این روش مشکلاتی دارد:

- مقدار `-1` ممکن است یک نتیجه معتبر باشد.
- نوع بازگشتی اطلاعاتی درباره علت شکست ارائه نمی‌دهد.
- فراخواننده باید از قرارداد غیررسمی تابع اطلاع داشته باشد.
- اضافه کردن انواع مختلف خطا دشوار است.

روش دیگر، استفاده از پارامتر خروجی است:

```cpp
bool parseNumber(
    const std::string& input,
    int& result
);
```

در این روش، فراخواننده باید مقدار بازگشتی Boolean و پارامتر خروجی را هم‌زمان مدیریت کند.

با استفاده از `std::expected` می‌توان قرارداد تابع را به‌صورت دقیق‌تری تعریف کرد:

```cpp
std::expected<int, std::string>
parseNumber(const std::string& input);
```

اکنون نوع بازگشتی به‌وضوح مشخص می‌کند که تابع یا یک عدد صحیح تولید می‌کند یا اطلاعات خطا را برمی‌گرداند.

## تفاوت std::expected با std::optional

هر دو نوع `std::expected` و `std::optional` برای نمایش نتایجی استفاده می‌شوند که ممکن است مقدار موردنظر را در اختیار نداشته باشند؛ اما هدف طراحی آن‌ها متفاوت است.

نوع `std::optional<T>` در استاندارد ++C17 معرفی شده است.

این نوع دو وضعیت دارد:

- دارای مقدار است.
- فاقد مقدار است.

برای مثال:

```cpp
std::optional<int> findUserId();
```

این تابع ممکن است یک شناسه معتبر برگرداند یا نشان دهد که شناسه‌ای پیدا نشده است.

اما `std::optional` به‌تنهایی اطلاعاتی درباره علت نبود مقدار ارائه نمی‌کند.

در مقابل:

```cpp
std::expected<int, UserError> findUserId();
```

می‌تواند هم نتیجه موفقیت‌آمیز و هم علت شکست را مشخص کند.

| ویژگی | std::optional | std::expected |
|---|---|---|
| استاندارد معرفی | ++C17 | ++C23 |
| نگهداری مقدار موفقیت | دارد | دارد |
| نگهداری اطلاعات خطا | ندارد | دارد |
| تعداد وضعیت‌ها | دو | دو |
| استفاده برای خطاهای قابل‌توضیح | محدود | مناسب |
| عملیات Monadic | دارد | دارد |
| نگهداری هم‌زمان Value و Error | خیر | خیر |

### چه زمانی از std::optional استفاده کنیم؟

زمانی که نبود مقدار به‌خودی‌خود یک وضعیت معتبر است و نیازی به توضیح علت آن نداریم، `std::optional` انتخاب مناسبی است.

برای مثال:

```cpp
std::optional<User> findUser(UserId id);
```

اگر کاربر وجود نداشته باشد، بازگرداندن `std::nullopt` کاملاً معنادار است.

### چه زمانی از std::expected استفاده کنیم؟

زمانی که شکست عملیات نیازمند اطلاعات بیشتری است، بهتر است از `std::expected` استفاده کنیم.

برای مثال:

```cpp
enum class DatabaseError {
    connection_failed,
    query_failed,
    permission_denied
};

std::expected<User, DatabaseError>
loadUser(UserId id);
```

در این طراحی، فراخواننده می‌تواند بر اساس نوع خطا تصمیم متفاوتی بگیرد.

## ساختار وضعیت‌های داخلی

نوع `std::expected<T, E>` از یک فضای ذخیره‌سازی داخلی برای نگهداری یکی از دو مقدار استفاده می‌کند.

این رفتار مشابه یک Discriminated Union است؛ یعنی علاوه بر مقدار ذخیره‌شده، وضعیت فعال آن نیز مشخص است.

برای مثال:

```cpp
std::expected<int, std::string> result = 42;
```

در این وضعیت، شیء شامل مقدار `42` از نوع `int` است.

اما در مثال زیر:

```cpp
std::expected<int, std::string> result =
    std::unexpected(std::string{"Invalid input"});
```

وضعیت شیء به Error State تغییر می‌کند و پیام خطا در آن نگهداری می‌شود.

چند نکته مهم درباره این ساختار وجود دارد:

- در هر لحظه فقط یکی از دو مقدار `T` یا `E` فعال است.
- حافظه موردنیاز برای نگهداری مقدارها بخشی از خود شیء است.
- استفاده از `std::expected` به‌صورت ذاتی نیازمند Dynamic Memory Allocation نیست.
- اندازه شیء به پیاده‌سازی، Alignment و اندازه نوع‌های `T` و `E` وابسته است.
- در حالت عادی، ساختار داخلی برای نگهداری Value و Error از Heap استفاده نمی‌کند؛ البته خود نوع‌های `T` و `E` ممکن است درون خودشان حافظه پویا تخصیص دهند.

بنابراین، نباید فرض کرد که استفاده از `std::expected` همیشه بدون Allocation است؛ این موضوع به نوع‌های ذخیره‌شده نیز بستگی دارد.

## تعریف نوع خطا

یکی از مهم‌ترین تصمیم‌ها هنگام طراحی API مبتنی بر `std::expected`، انتخاب نوع مناسب برای `E` است.

این نوع باید اطلاعات کافی برای تشخیص و مدیریت خطا را فراهم کند.

### استفاده از enum class

برای مجموعه‌ای محدود و مشخص از خطاها، استفاده از `enum class` معمولاً انتخاب مناسبی است.

```cpp
enum class ParseError {
    empty_input,
    invalid_character,
    out_of_range
};

std::expected<int, ParseError>
parseInteger(const std::string& input);
```

مزایای این روش عبارت‌اند از:

- هزینه نگهداری پایین.
- مشخص بودن مجموعه خطاها.
- امکان استفاده از `switch`.
- عدم نیاز به تخصیص حافظه پویا برای خود Error Value.
- مناسب بودن برای APIهای دارای خطاهای محدود و شناخته‌شده.

### استفاده از ساختار اختصاصی

زمانی که خطا نیازمند اطلاعات بیشتری است، می‌توان یک Struct تعریف کرد.

```cpp
#include <string>

struct ParseError {
    int errorCode;
    std::size_t position;
    std::string message;
};
```

اکنون خطا علاوه بر نوع آن، اطلاعات تکمیلی نیز دارد.

برای مثال:

```cpp
std::expected<int, ParseError>
parseInteger(const std::string& input);
```

این طراحی برای Parserها، فایل‌خوان‌ها و سیستم‌هایی که نیازمند گزارش دقیق خطا هستند مفید است.

### استفاده از std::string

برای برنامه‌های کوچک یا APIهای داخلی، استفاده از `std::string` به‌عنوان Error Type امکان‌پذیر است.

```cpp
std::expected<int, std::string>
parseInteger(const std::string& input);
```

با این حال، در پروژه‌های حرفه‌ای بهتر است از Error Typeهای مشخص استفاده شود.

علت این موضوع آن است که بررسی Stringها برای تشخیص نوع خطا شکننده است و تغییر متن پیام می‌تواند منطق برنامه را تحت تأثیر قرار دهد.

### طراحی Error Typeهای سلسله‌مراتبی

در سیستم‌های بزرگ ممکن است چند زیرسیستم خطاهای متفاوتی داشته باشند.

برای مثال:

```cpp
enum class FileError {
    not_found,
    permission_denied,
    read_failed
};

enum class ParseError {
    invalid_format,
    unexpected_token
};
```

می‌توان برای هر زیرسیستم Error Type مستقل تعریف کرد و در لایه‌های بالاتر، خطاها را به یک نوع عمومی‌تر تبدیل کرد.

این روش باعث می‌شود وابستگی میان زیرسیستم‌ها کاهش پیدا کند.

## نحوه ایجاد مقدار موفقیت‌آمیز

برای ساخت یک `std::expected` در وضعیت موفقیت، کافی است مقدار موردنظر را به آن بدهیم.

```cpp
#include <expected>

std::expected<int, int> getValue() {
    return 42;
}
```

در این مثال، مقدار `42` در بخش Value ذخیره می‌شود.

همچنین می‌توان نوع بازگشتی را مستقیماً مقداردهی کرد:

```cpp
std::expected<std::string, int> getName() {
    return std::string{"Alice"};
}
```

### استفاده از std::in_place

برای ساخت مستقیم مقدار موفقیت‌آمیز داخل فضای ذخیره‌سازی `expected` می‌توان از `std::in_place` استفاده کرد.

```cpp
#include <expected>
#include <string>

std::expected<std::string, int> result{
    std::in_place,
    5,
    'A'
};
```

در این مثال، شیء `std::string` مستقیماً با پنج کاراکتر `A` ساخته می‌شود.

این روش در مواردی مفید است که ساخت مقدار مقصد از چند پارامتر انجام می‌شود.

همچنین می‌تواند از ساخت یک شیء موقت غیرضروری جلوگیری کند.

البته در بسیاری از موارد، Compiler قادر است با استفاده از Copy Elision هزینه ساخت موقت را حذف کند.

## نحوه ایجاد وضعیت خطا

برای ایجاد وضعیت خطا، از `std::unexpected` استفاده می‌شود.

این نوع یک Wrapper برای Error Value است.

ساختار کلی آن به شکل زیر است:

```cpp
std::unexpected<ErrorType>
```

برای مثال:

```cpp
#include <expected>

enum class MathError {
    division_by_zero
};

std::expected<double, MathError>
divide(double a, double b) {
    if (b == 0.0) {
        return std::unexpected(
            MathError::division_by_zero
        );
    }

    return a / b;
}
```

در این مثال، اگر مخرج صفر باشد، تابع یک مقدار خطا بازمی‌گرداند.

نکته مهم این است که `std::unexpected` خودش جایگزین `std::expected` نیست؛ بلکه برای ساخت و انتقال Error State به آن استفاده می‌شود.

### استفاده از std::unexpect

روش دیگری برای ساخت مستقیم وضعیت خطا، استفاده از Tag اختصاصی `std::unexpect` است.

```cpp
#include <expected>
#include <string>

std::expected<int, std::string> result{
    std::unexpect,
    "Invalid input"
};
```

این روش Error Value را مستقیماً داخل `expected` می‌سازد.

تفاوت کاربردی این دو روش:

- `std::unexpected` یک Wrapper برای Error Value تولید می‌کند.
- `std::unexpect` به Constructor مربوط به Error State اعلام می‌کند که باید خطا را مستقیماً درون شیء بسازد.

زمانی که ساخت مستقیم Error Value اهمیت دارد، `std::unexpect` می‌تواند مفید باشد.

## بررسی وضعیت با has_value

برای تشخیص اینکه یک شیء دارای مقدار موفقیت‌آمیز است یا خطا، از تابع `has_value` استفاده می‌شود.

```cpp
if (result.has_value()) {
    // Success
} else {
    // Failure
}
```

این تابع یک مقدار Boolean برمی‌گرداند.

همچنین می‌توان مستقیماً از خود شیء در شرط استفاده کرد.

```cpp
if (result) {
    // Success
}
```

دلیل امکان این کار وجود Explicit Conversion به `bool` در `std::expected` است.

استفاده از این قابلیت برای بررسی وضعیت بسیار رایج است.

با این حال، بررسی وضعیت به‌تنهایی مقدار را استخراج نمی‌کند.

## دسترسی به مقدار موفقیت‌آمیز

برای دسترسی به Value چند روش وجود دارد.

هرکدام از این روش‌ها رفتار متفاوتی در صورت قرار داشتن شیء در Error State دارند.

### استفاده از value

تابع `value` مقدار موفقیت‌آمیز را بازمی‌گرداند.

```cpp
auto result = getValue();

if (result.has_value()) {
    int value = result.value();
}
```

نکته مهم این است که اگر شیء در Error State باشد، فراخوانی `value` باعث پرتاب Exception از نوع زیر می‌شود:

```cpp
std::bad_expected_access<E>
```

در این Exception، اطلاعات خطا نیز قابل دسترسی است.

```cpp
try {
    int value = result.value();
} catch (const std::bad_expected_access<int>& ex) {
    int error = ex.error();
}
```

بنابراین، استفاده از `value` بدون اطمینان از وضعیت شیء ممکن است مسیر اجرای برنامه را وارد Exception Handling کند.

### استفاده از operator*

عملگر Dereference نیز برای دسترسی به مقدار موفقیت‌آمیز استفاده می‌شود.

```cpp
int value = *result;
```

این روش در صورت وجود مقدار، دسترسی مستقیم و کم‌هزینه‌ای فراهم می‌کند.

اما برخلاف `value`، در صورت قرار داشتن شیء در Error State، رفتار آن دارای Undefined Behavior است.

بنابراین، تنها زمانی از آن استفاده کنید که قبلاً وضعیت شیء را بررسی کرده باشید یا وجود Value از طریق منطق برنامه تضمین شده باشد.

### استفاده از operator->

برای دسترسی به اعضای شیء ذخیره‌شده می‌توان از `operator->` استفاده کرد.

```cpp
std::expected<std::string, int> result = "Hello";

if (result) {
    auto length = result->size();
}
```

این عملگر نیز فقط زمانی معتبر است که شیء در Value State باشد.

### استفاده از value_or

تابع `value_or` امکان تعیین یک مقدار پیش‌فرض را فراهم می‌کند.

```cpp
std::expected<int, std::string> result =
    std::unexpected("Calculation failed");

int value = result.value_or(0);
```

در این مثال، چون نتیجه در وضعیت خطا قرار دارد، مقدار `0` بازگردانده می‌شود.

این تابع در شرایطی مناسب است که داشتن یک مقدار جایگزین منطقی باشد.

اما باید توجه داشت که `value_or` اطلاعات خطا را حذف می‌کند.

همچنین پارامتر پیش‌فرض آن در زمان فراخوانی ارزیابی می‌شود؛ بنابراین حتی اگر `expected` دارای مقدار باشد، عبارت ارسال‌شده به `value_or` از قبل ارزیابی شده است.

برای عملیات پرهزینه، این نکته اهمیت دارد.

## دسترسی به اطلاعات خطا

برای استخراج Error Value از تابع `error` استفاده می‌شود.

```cpp
if (!result) {
    auto error = result.error();
}
```

این تابع اطلاعات خطا را برمی‌گرداند.

نکته مهم این است که فراخوانی `error` زمانی معتبر است که شیء در Error State باشد.

در صورت قرار داشتن شیء در Value State، رفتار آن مطابق قرارداد پیش‌شرط تابع نیست.

بنابراین، قبل از استفاده از آن باید وضعیت شیء بررسی شود.

### تفاوت error و value

دو تابع `value` و `error` برای استخراج دو وضعیت متفاوت طراحی شده‌اند.

| تابع | وضعیت معتبر | نتیجه |
|---|---|---|
| `value()` | Value State | مقدار `T` |
| `error()` | Error State | مقدار `E` |
| `value_or()` | هر دو وضعیت | مقدار `T` یا مقدار پیش‌فرض |

## مدیریت خطا در توابع

یکی از مهم‌ترین کاربردهای `std::expected` طراحی توابعی است که خطاهای قابل‌پیش‌بینی دارند.

برای درک بهتر، یک تابع تبدیل رشته به عدد را پیاده‌سازی می‌کنیم.

```cpp
#include <charconv>
#include <expected>
#include <string_view>
#include <system_error>

enum class ParseError {
    empty_input,
    invalid_input,
    out_of_range
};

std::expected<int, ParseError>
parseInteger(std::string_view input) {
    if (input.empty()) {
        return std::unexpected(
            ParseError::empty_input
        );
    }

    int value{};

    const char* begin = input.data();
    const char* end = begin + input.size();

    auto [ptr, ec] = std::from_chars(
        begin,
        end,
        value
    );

    if (ec == std::errc::result_out_of_range) {
        return std::unexpected(
            ParseError::out_of_range
        );
    }

    if (ec != std::errc{} || ptr != end) {
        return std::unexpected(
            ParseError::invalid_input
        );
    }

    return value;
}
```

در این پیاده‌سازی از `std::from_chars` استفاده شده است.

این تابع برای تبدیل رشته به عدد طراحی شده و برخلاف برخی روش‌های قدیمی‌تر، Exception پرتاب نمی‌کند.

همچنین می‌توان نتیجه آن را با `std::expected` ترکیب کرد تا قرارداد تابع سطح بالاتر نیز به‌صورت Type-Safe مشخص شود.

نکته مهم این است که `std::from_chars` ورودی را الزاماً به‌صورت کامل مصرف نمی‌کند؛ به همین دلیل در مثال بالا مقدار `ptr` نیز بررسی شده است.

برای مثال، ورودی `123abc` نباید به‌عنوان عدد `123` پذیرفته شود.

## استفاده از std::expected<void, E>

در بسیاری از توابع، عملیات موفقیت‌آمیز نیازی به بازگرداندن مقدار ندارد.

برای مثال:

- ذخیره اطلاعات در فایل.
- حذف یک رکورد از Database.
- ارسال یک پیام.
- اعتبارسنجی یک شیء.
- اجرای یک عملیات شبکه.

در چنین شرایطی می‌توان از Specialization زیر استفاده کرد:

```cpp
std::expected<void, E>
```

این نوع تنها دو وضعیت دارد:

- عملیات موفق بوده است.
- عملیات با خطا مواجه شده است.

برای مثال:

```cpp
#include <expected>
#include <string>

std::expected<void, std::string>
saveFile() {
    bool success = true;

    if (!success) {
        return std::unexpected(
            "Unable to save file"
        );
    }

    return {};
}
```

در این مثال، `return {};` یک `std::expected<void, std::string>` موفق ایجاد می‌کند.

برای بررسی نتیجه نیز همان روش معمول استفاده می‌شود:

```cpp
auto result = saveFile();

if (!result) {
    // Handle failure
}
```

در Specialization مربوط به `void`، تابع `value` همچنان وجود دارد، اما مقدار قابل‌توجهی برنمی‌گرداند.

همچنین `operator*` و `operator->` برای این Specialization وجود ندارند.

## مدیریت زنجیره‌ای عملیات با Monadic Operations

یکی از قابلیت‌های مهم `std::expected` در ++C23، مجموعه Monadic Operations است.

این عملیات امکان ترکیب چند تابع را بدون نوشتن مکرر شرط‌های بررسی خطا فراهم می‌کنند.

چهار تابع اصلی عبارت‌اند از:

- `and_then`
- `transform`
- `or_else`
- `transform_error`

این قابلیت‌ها بر اساس Proposal شماره P2505R5 به استاندارد ++C23 اضافه شده‌اند.

### مفهوم and_then

تابع `and_then` زمانی Callback را اجرا می‌کند که شیء دارای Value باشد.

اگر شیء در Error State باشد، Callback اجرا نمی‌شود و خطا منتقل می‌شود.

فرض کنید دو تابع داریم:

```cpp
std::expected<int, ParseError>
parseInteger(std::string_view input);

std::expected<double, MathError>
calculateSomething(int value);
```

برای ترکیب این دو تابع باید نوع Error آن‌ها نیز سازگار باشد.

در ساده‌ترین حالت، اگر هر دو تابع از Error Type یکسان استفاده کنند، می‌توان زنجیره را به شکل زیر ساخت:

```cpp
auto result = parseInteger("42")
    .and_then(calculateSomething);
```

در این مثال:

- اگر تبدیل رشته موفق باشد، تابع دوم اجرا می‌شود.
- اگر تبدیل رشته شکست بخورد، تابع دوم اجرا نمی‌شود.
- خطا بدون نیاز به شرط اضافی منتقل می‌شود.

نوع بازگشتی Callback در `and_then` باید یک `std::expected` سازگار باشد.

به بیان دقیق‌تر، این عملیات برای ترکیب توابعی مناسب است که خودشان امکان شکست دارند.

### مثال عملی and_then

```cpp
#include <expected>
#include <string>

enum class Error {
    invalid_input,
    invalid_operation
};

std::expected<int, Error>
parseValue(const std::string& input) {
    if (input.empty()) {
        return std::unexpected(
            Error::invalid_input
        );
    }

    return 10;
}

std::expected<int, Error>
multiplyByTwo(int value) {
    if (value < 0) {
        return std::unexpected(
            Error::invalid_operation
        );
    }

    return value * 2;
}

int main() {
    auto result = parseValue("123")
        .and_then(multiplyByTwo);

    if (result) {
        int value = *result;
    }
}
```

این روش باعث می‌شود مسیر موفقیت به‌صورت زنجیره‌ای نوشته شود و انتقال خطا به‌صورت خودکار انجام شود.

### مفهوم transform

تابع `transform` زمانی استفاده می‌شود که بخواهیم مقدار موفقیت‌آمیز را تغییر دهیم، اما عملیات جدید امکان شکست مستقل ندارد.

برای مثال:

```cpp
std::expected<int, Error> result = 10;

auto transformed = result.transform(
    [](int value) {
        return value * 2;
    }
);
```

نتیجه یک `std::expected<int, Error>` جدید است.

اگر مقدار اولیه موفق باشد، Callback اجرا می‌شود و مقدار جدید داخل `expected` قرار می‌گیرد.

اما اگر مقدار اولیه خطا باشد، خطا بدون تغییر منتقل می‌شود.

تفاوت اصلی `transform` و `and_then` در نوع خروجی Callback است:

- در `transform`، Callback یک مقدار عادی برمی‌گرداند.
- در `and_then`، Callback یک `std::expected` برمی‌گرداند.

این تفاوت در طراحی زنجیره عملیات اهمیت زیادی دارد.

### مثال کاربردی transform

```cpp
#include <expected>
#include <string>

enum class Error {
    invalid_input
};

std::expected<int, Error>
parseValue(const std::string& input) {
    if (input.empty()) {
        return std::unexpected(Error::invalid_input);
    }

    return 21;
}

int main() {
    auto result = parseValue("21")
        .transform([](int value) {
            return value * 2;
        });

    if (result) {
        int value = *result;
    }
}
```

در این مثال، عملیات تبدیل رشته ممکن است شکست بخورد، اما ضرب عدد در دو یک عملیات موفقیت‌آمیز عادی است.

بنابراین `transform` انتخاب مناسبی است.

### مفهوم or_else

تابع `or_else` زمانی اجرا می‌شود که شیء در Error State باشد.

این تابع برای بازیابی از خطا، اجرای عملیات جایگزین یا تبدیل مسیر شکست به یک نتیجه دیگر استفاده می‌شود.

برای مثال:

```cpp
auto result = getConfiguration()
    .or_else([](const ConfigError& error) {
        return loadDefaultConfiguration();
    });
```

اگر دریافت تنظیمات موفق باشد، Callback اجرا نمی‌شود.

در صورت شکست، تابع جایگزین اجرا خواهد شد.

نکته مهم این است که خروجی Callback در `or_else` باید یک `std::expected` سازگار باشد و نوع Value آن با نوع Value نتیجه اولیه سازگار بماند.

همچنین نوع Error خروجی باید با الزامات نوع بازگشتی حاصل از عملیات سازگار باشد.

### مفهوم transform_error

تابع `transform_error` برای تغییر Error Value استفاده می‌شود، بدون اینکه Value موفقیت‌آمیز تغییر کند.

برای مثال:

```cpp
enum class InternalError {
    invalid_input,
    timeout
};

enum class PublicError {
    bad_request,
    service_unavailable
};

std::expected<int, InternalError> internalOperation();

std::expected<int, PublicError>
publicOperation() {
    return internalOperation()
        .transform_error(
            [](InternalError error) {
                switch (error) {
                    case InternalError::invalid_input:
                        return PublicError::bad_request;

                    case InternalError::timeout:
                        return PublicError::service_unavailable;
                }

                return PublicError::bad_request;
            }
        );
}
```

در این مثال، خطاهای داخلی به Error Type مناسب برای API عمومی تبدیل می‌شوند.

این روش برای طراحی معماری چندلایه بسیار کاربردی است.

### مقایسه عملیات Monadic

| عملیات | زمان اجرای Callback | خروجی Callback | کاربرد |
|---|---|---|---|
| `and_then` | در صورت موفقیت | `expected` | زنجیره عملیات خطاپذیر |
| `transform` | در صورت موفقیت | مقدار عادی | تبدیل Value |
| `or_else` | در صورت شکست | `expected` | بازیابی یا جایگزینی |
| `transform_error` | در صورت شکست | Error Value | تبدیل نوع خطا |

## مدیریت چندین مرحله خطاپذیر

در پروژه‌های واقعی، معمولاً یک عملیات از چند مرحله تشکیل می‌شود.

برای مثال، پردازش یک درخواست ممکن است شامل مراحل زیر باشد:

- دریافت اطلاعات.
- اعتبارسنجی.
- تبدیل داده‌ها.
- اجرای عملیات اصلی.
- ذخیره نتیجه.

اگر هر مرحله بتواند شکست بخورد، استفاده از `std::expected` همراه با Monadic Operations می‌تواند ساختار برنامه را ساده‌تر کند.

برای نمونه:

```cpp
#include <expected>
#include <string>

enum class Error {
    invalid_input,
    invalid_format,
    processing_failed
};

std::expected<std::string, Error>
readInput();

std::expected<int, Error>
parseInput(const std::string& input);

std::expected<int, Error>
processValue(int value);

std::expected<std::string, Error>
formatResult(int value);

std::expected<std::string, Error>
execute() {
    return readInput()
        .and_then(parseInput)
        .and_then(processValue)
        .and_then(formatResult);
}
```

در این ساختار، هر مرحله فقط مسئول عملیات خودش است.

اگر یکی از مراحل شکست بخورد، مراحل بعدی اجرا نمی‌شوند و Error Value به انتهای زنجیره منتقل می‌شود.

این طراحی باعث کاهش Nesting و حذف بخش زیادی از کدهای تکراری مربوط به بررسی خطا می‌شود.

## مدیریت زنجیره با انواع مختلف خطا

یکی از نکات مهم در طراحی زنجیره عملیات، یکسان بودن نوع خطا یا امکان تبدیل آن است.

فرض کنید تابع اول چنین نوعی دارد:

```cpp
std::expected<int, ParseError>
```

و تابع دوم:

```cpp
std::expected<double, DatabaseError>
```

نمی‌توان این دو تابع را مستقیماً با `and_then` به یک زنجیره تبدیل کرد؛ زیرا Error Typeها با یکدیگر سازگار نیستند.

برای حل این مشکل چند روش وجود دارد.

### روش اول: استفاده از Error Type مشترک

می‌توان یک نوع خطای عمومی برای چند زیرسیستم تعریف کرد.

```cpp
enum class ApplicationError {
    parse_failed,
    database_failed,
    network_failed
};
```

سپس هر تابع خطای اختصاصی خود را به این نوع تبدیل کند.

این روش برای سیستم‌هایی که مجموعه خطاهای محدودی دارند مناسب است.

### روش دوم: استفاده از std::variant

در صورتی که بخواهیم نوع اصلی خطاهای مختلف را حفظ کنیم، می‌توان از `std::variant` استفاده کرد.

```cpp
#include <expected>
#include <variant>

using ApplicationError = std::variant<
    ParseError,
    DatabaseError,
    NetworkError
>;
```

اکنون تمام توابع می‌توانند یک Error Type مشترک داشته باشند، در حالی که اطلاعات نوع اصلی خطا حفظ می‌شود.

### روش سوم: تبدیل خطا در مرز زیرسیستم‌ها

می‌توان Error Typeهای داخلی را تا حد امکان مستقل نگه داشت و فقط هنگام عبور از مرز یک لایه، آن‌ها را به خطای عمومی‌تر تبدیل کرد.

برای این کار `transform_error` ابزار مناسبی است.

این روش معمولاً در معماری‌های بزرگ، استقلال زیرسیستم‌ها را بهتر حفظ می‌کند.

## بررسی Constructorها و Assignment

نوع `std::expected` Constructorهای مختلفی برای ساخت Value State و Error State ارائه می‌کند.

شناخت آن‌ها برای استفاده حرفه‌ای اهمیت دارد.

### Default Constructor

در صورتی که `T` قابل Default Construction باشد، می‌توان یک `expected` بدون مقدار اولیه صریح ساخت.

```cpp
std::expected<int, std::string> result;
```

در این حالت، Value پیش‌فرض نوع `int` ساخته می‌شود.

بنابراین نتیجه برابر با یک `expected` موفق شامل صفر خواهد بود.

این Constructor برای `std::expected<void, E>` نیز وجود دارد و یک وضعیت موفق ایجاد می‌کند.

### Copy Constructor

اگر نوع‌های ذخیره‌شده الزامات Copy Construction را داشته باشند، می‌توان یک `expected` را کپی کرد.

```cpp
auto first = std::expected<int, std::string>{42};

auto second = first;
```

در این مثال، مقدار موفقیت‌آمیز کپی می‌شود.

اگر شیء اولیه در Error State باشد، Error Value کپی خواهد شد.

### Move Constructor

برای انتقال مالکیت منابع از یک شیء به شیء دیگر می‌توان از Move Construction استفاده کرد.

```cpp
auto first =
    std::expected<std::string, std::string>{
        "Hello"
    };

auto second = std::move(first);
```

این عملیات در صورت پشتیبانی نوع‌های داخلی از Move Construction، امکان انتقال منابع را فراهم می‌کند.

توجه داشته باشید که شیء مبدأ همچنان یک `expected` معتبر است و وضعیت Value یا Error آن به‌صورت خودکار به Empty تبدیل نمی‌شود.

وضعیت دقیق مقدار ذخیره‌شده پس از Move به رفتار Move Constructor نوع مربوطه بستگی دارد.

### استفاده از std::in_place

همان‌طور که قبلاً اشاره شد، این Tag برای ساخت مستقیم Value استفاده می‌شود.

```cpp
std::expected<std::string, int> result{
    std::in_place,
    5,
    'X'
};
```

### استفاده از std::unexpect

برای ساخت مستقیم Error Value می‌توان از این Constructor استفاده کرد.

```cpp
std::expected<std::string, int> result{
    std::unexpect,
    404
};
```

### عملگر Assignment

نوع `std::expected` از Assignment نیز پشتیبانی می‌کند.

```cpp
std::expected<int, std::string> result = 10;

result = 20;

result = std::unexpected(
    std::string{"Failed"}
);
```

در این مثال، شیء ابتدا دارای مقدار موفقیت‌آمیز است، سپس مقدار آن تغییر می‌کند و در نهایت وارد Error State می‌شود.

امکان استفاده از Assignment به قابلیت‌های موردنیاز نوع‌های `T` و `E` وابسته است.

## تغییر مقدار با emplace

تابع `emplace` برای جایگزین کردن Value موجود با یک Value جدید استفاده می‌شود.

```cpp
std::expected<std::string, int> result = "Hello";

result.emplace(5, 'A');
```

اکنون مقدار ذخیره‌شده برابر با رشته `AAAAA` است.

این تابع برای ساخت مستقیم Value جدید در فضای ذخیره‌سازی داخلی مفید است.

اگر شیء در Error State باشد، مقدار خطا جایگزین می‌شود و Value جدید ساخته خواهد شد.

نکته مهم این است که اگر ساخت Value جدید با Exception مواجه شود، شیء `expected` همچنان باید در یکی از دو وضعیت معتبر Value یا Error قرار داشته باشد.

در این شرایط، تضمین Exception Safety تابع و رفتار آن باید با توجه به مشخصات استاندارد و قابلیت‌های نوع‌های مورد استفاده بررسی شود.

## جابه‌جایی وضعیت‌ها با swap

تابع `swap` امکان جابه‌جایی محتویات دو شیء `expected` را فراهم می‌کند.

```cpp
std::expected<int, std::string> first = 10;

std::expected<int, std::string> second =
    std::unexpected("Error");

first.swap(second);
```

پس از این عملیات:

- `first` شامل Error Value خواهد بود.
- `second` شامل مقدار `10` خواهد بود.

این تابع برای جابه‌جایی وضعیت‌ها طراحی شده است و شرایط قابل‌استفاده بودن آن به قابلیت‌های Swap نوع‌های `T` و `E` وابسته است.

## استفاده از Reference و Pointer

یکی از محدودیت‌های مهم `std::expected` این است که نمی‌توان نوع‌های Reference را مستقیماً به‌عنوان `T` یا `E` استفاده کرد.

برای مثال، تعریف زیر معتبر نیست:

```cpp
std::expected<int&, Error> result;
```

زیرا `std::expected` برای نگهداری مستقیم Reference طراحی نشده است.

اگر لازم باشد یک Reference را به‌عنوان Value نگهداری کنیم، می‌توان از `std::reference_wrapper` استفاده کرد.

```cpp
#include <expected>
#include <functional>

int value = 42;

std::expected<std::reference_wrapper<int>, int>
getReference() {
    return std::ref(value);
}
```

در این مثال، Value از نوع `std::reference_wrapper<int>` است.

باید توجه داشت که `std::reference_wrapper` مالک شیء اصلی نیست و طول عمر شیء مرجع‌شده همچنان باید توسط برنامه مدیریت شود.

### استفاده از Pointer

استفاده از Pointer به‌عنوان Value مجاز است.

```cpp
std::expected<int*, Error> result;
```

اما باید میان دو وضعیت تفاوت قائل شد:

- `expected` در وضعیت خطا قرار دارد.
- `expected` موفق است، اما Pointer ذخیره‌شده برابر `nullptr` است.

این دو وضعیت از نظر Type System متفاوت هستند.

با این حال، اگر `nullptr` خودش معنای شکست یا نبود مقدار را دارد، ترکیب Pointer با `expected` ممکن است باعث ایجاد وضعیت‌های اضافی و مبهم شود.

در چنین شرایطی بهتر است قرارداد API دوباره بررسی شود.

## ترکیب std::expected و std::optional

این دو نوع می‌توانند در کنار یکدیگر استفاده شوند.

برای مثال، فرض کنید تابعی ممکن است به دلیل خطا شکست بخورد، اما در صورت موفقیت نیز ممکن است داده‌ای پیدا نکند.

در چنین شرایطی می‌توان از ترکیب زیر استفاده کرد:

```cpp
std::expected<std::optional<User>, DatabaseError>
findUser(UserId id);
```

این نوع سه وضعیت منطقی ایجاد می‌کند:

- خطای Database.
- اجرای موفق بدون پیدا شدن User.
- اجرای موفق همراه با User.

این طراحی در مواردی مفید است که نبود مقدار با شکست عملیات تفاوت معنایی دارد.

البته در طراحی API باید بررسی شود که آیا واقعاً به هر سه وضعیت نیاز داریم یا می‌توان قرارداد ساده‌تری تعریف کرد.

## مقایسه std::expected با Exception

هر دو روش برای انتقال اطلاعات شکست از یک تابع به فراخواننده استفاده می‌شوند، اما فلسفه طراحی متفاوتی دارند.

### مدیریت خطا با Exception

در مدل Exception، تابع در صورت شکست یک Exception پرتاب می‌کند.

```cpp
int divide(int a, int b) {
    if (b == 0) {
        throw std::runtime_error(
            "Division by zero"
        );
    }

    return a / b;
}
```

فراخواننده باید در صورت نیاز از `try` و `catch` استفاده کند.

مزیت این روش، جدا شدن مسیر عادی اجرا از مسیر خطاست.

اما انتقال Exception در مسیر فراخوانی همیشه به‌صورت صریح در امضای تابع مشخص نیست.

### مدیریت خطا با std::expected

در مدل `expected`، خطا بخشی از نوع بازگشتی تابع است.

```cpp
std::expected<int, MathError>
divide(int a, int b);
```

در این حالت، فراخواننده می‌تواند از روی Signature متوجه شود که تابع ممکن است شکست بخورد.

### مقایسه کاربردی

| معیار | std::expected | Exception |
|---|---|---|
| مشخص بودن خطا در Signature | بله | معمولاً خیر |
| مناسب برای خطاهای قابل‌پیش‌بینی | بسیار مناسب | قابل استفاده |
| نیاز به بررسی نتیجه | معمولاً بله | خیر |
| امکان انتقال خطا در زنجیره | بله | از طریق Stack Unwinding |
| نیاز به طراحی Error Type | بله | وابسته به طراحی |
| هزینه در مسیر موفق | معمولاً قابل‌پیش‌بینی | وابسته به پیاده‌سازی |
| مناسب برای خطاهای استثنایی | معمولاً خیر | بله |

### آیا std::expected جایگزین Exception است؟

خیر.

این دو ابزار برای سناریوهای متفاوتی طراحی شده‌اند.

`std::expected` معمولاً برای خطاهایی مناسب است که:

- بخشی از رفتار عادی سیستم هستند.
- قابل پیش‌بینی هستند.
- فراخواننده می‌تواند برای آن‌ها تصمیم مشخصی بگیرد.
- لازم است در قرارداد API نمایش داده شوند.

Exception برای شرایطی مناسب است که:

- عملیات نمی‌تواند طبق قرارداد خود ادامه پیدا کند.
- خطا در لایه فعلی قابل مدیریت نیست.
- شکست واقعاً استثنایی است.
- استفاده از Error Return باعث پیچیدگی غیرضروری می‌شود.

همچنین این دو روش می‌توانند در یک برنامه با یکدیگر استفاده شوند.

برای مثال، یک تابع می‌تواند خطاهای عادی را با `std::expected` گزارش کند، اما همچنان ممکن است عملیات داخلی آن به دلیل خطای غیرمنتظره Exception پرتاب کند.

نکته مهم این است که `std::expected` به‌صورت خودکار Exceptionهای پرتاب‌شده توسط توابع داخلی را به Error State تبدیل نمی‌کند.

## مقایسه std::expected با std::variant

نوع `std::variant` در استاندارد ++C17 معرفی شده است.

این نوع امکان نگهداری یکی از چند نوع مشخص را فراهم می‌کند.

برای مثال:

```cpp
std::variant<int, std::string> result;
```

این نوع می‌تواند یک عدد صحیح یا یک رشته نگهداری کند.

از نظر ساختاری، `std::expected<T, E>` شباهت زیادی به یک Variant دوحالته دارد، اما معنای آن مشخص‌تر است.

در `std::expected`:

- یک نوع برای نتیجه موفقیت‌آمیز در نظر گرفته شده است.
- نوع دیگر مخصوص خطاست.
- APIهای اختصاصی برای مدیریت خطا وجود دارند.
- Monadic Operations متناسب با جریان موفقیت و شکست ارائه شده‌اند.

در مقابل، `std::variant` برای نمایش مجموعه‌ای از حالت‌های جایگزین عمومی‌تر طراحی شده است.

بنابراین، اگر هدف صرفاً نگهداری یکی از چند نوع مستقل باشد، `std::variant` انتخاب مناسب‌تری است.

اما اگر هدف نمایش نتیجه یک عملیات همراه با احتمال شکست باشد، `std::expected` معنای دقیق‌تری دارد.

## طراحی APIهای حرفه‌ای با std::expected

استفاده صحیح از `std::expected` تنها به انتخاب این نوع به‌عنوان Return Type محدود نمی‌شود.

طراحی Error Type، مرزبندی زیرسیستم‌ها و مشخص کردن مسئولیت مدیریت خطا نیز اهمیت زیادی دارد.

### انتخاب Error Type مناسب

نوع خطا باید به‌اندازه کافی اطلاعات داشته باشد، اما نباید بیش از حد پیچیده شود.

برای مثال، استفاده از یک String عمومی ممکن است در پروژه‌های کوچک مناسب باشد، اما در APIهای عمومی معمولاً بهتر است Error Type ساختاریافته باشد.

```cpp
struct NetworkError {
    int statusCode;
    std::string message;
};
```

### جلوگیری از نشت جزئیات داخلی

فرض کنید یک Library از Database خاصی استفاده می‌کند.

اگر Error Type عمومی Library مستقیماً نوع خطای Database را در معرض مصرف‌کنندگان قرار دهد، وابستگی غیرضروری ایجاد می‌شود.

بهتر است خطاهای داخلی در مرز Library به Error Type مستقل تبدیل شوند.

### حفظ اطلاعات خطا

در هنگام تبدیل خطاها نباید اطلاعات مهم از بین برود.

برای مثال، اگر خطای Database شامل کد خطا، Query و پیام اصلی باشد، تبدیل آن به یک مقدار عمومی مانند `operation_failed` ممکن است اطلاعات موردنیاز برای Debugging را حذف کند.

بهتر است Error Type عمومی علاوه بر دسته‌بندی خطا، اطلاعات تشخیصی ضروری را نیز نگهداری کند.

### جداسازی Logging از Error Handling

بازگرداندن Error Value لزوماً به معنای ثبت Log نیست.

در بسیاری از معماری‌ها بهتر است تابع مسئول گزارش نتیجه باشد و لایه بالاتر تصمیم بگیرد که آیا خطا باید Log شود یا خیر.

این موضوع از ثبت چندباره یک خطا در لایه‌های مختلف جلوگیری می‌کند.

### طراحی خطاهای قابل توسعه

در Libraryهای عمومی باید در نظر داشت که اضافه کردن یک عضو جدید به `enum class` ممکن است رفتار مصرف‌کنندگان را تحت تأثیر قرار دهد.

به‌خصوص اگر مصرف‌کننده‌ها از `switch` استفاده کرده باشند.

بنابراین، سیاست توسعه Error Type باید از ابتدا مشخص شود.

## مدیریت خطاهای سیستم با std::error_code

کتابخانه استاندارد ++C از طریق Header زیر امکاناتی برای مدیریت خطاهای سیستم ارائه می‌کند:

```cpp
#include <system_error>
```

دو نوع مهم در این حوزه عبارت‌اند از:

- `std::error_code`
- `std::error_condition`

این نوع‌ها برای نمایش خطاهای استانداردشده و سیستم‌محور طراحی شده‌اند.

می‌توان آن‌ها را با `std::expected` ترکیب کرد.

```cpp
#include <expected>
#include <system_error>

std::expected<int, std::error_code>
readData();
```

این طراحی برای APIهایی مناسب است که از خطاهای سیستم‌عامل یا کتابخانه‌های سطح پایین استفاده می‌کنند.

مزیت `std::error_code` این است که علاوه بر مقدار خطا، Category مربوط به آن را نیز مشخص می‌کند.

بنابراین، برخلاف یک عدد صحیح ساده، امکان تشخیص منشأ و معنای خطا وجود دارد.

## بررسی قابلیت constexpr

یکی از ویژگی‌های مهم `std::expected` پشتیبانی از `constexpr` در بخش بزرگی از API آن است.

این قابلیت اجازه می‌دهد در صورت مناسب بودن نوع‌های `T` و `E`، عملیات مربوط به `expected` در زمان Compile انجام شوند.

برای مثال:

```cpp
#include <expected>

constexpr std::expected<int, int>
calculate(int value) {
    if (value < 0) {
        return std::unexpected(-1);
    }

    return value * 2;
}

constexpr auto result = calculate(10);

static_assert(result.has_value());
static_assert(*result == 20);
```

در این مثال، نتیجه در زمان Compile قابل محاسبه است.

البته استفاده از `constexpr` به محدودیت‌های مربوط به نوع‌های ذخیره‌شده و عملیات مورد استفاده وابسته است.

## نکات مربوط به Move Semantics

نوع `std::expected` از Move Construction و Move Assignment پشتیبانی می‌کند.

این ویژگی برای نگهداری نوع‌های غیرقابل‌کپی یا دارای منابع مهم است.

برای مثال:

```cpp
#include <expected>
#include <memory>

enum class Error {
    allocation_failed
};

std::expected<std::unique_ptr<int>, Error>
createValue() {
    return std::make_unique<int>(42);
}
```

در این مثال، Value از نوع `std::unique_ptr<int>` است که قابل کپی نیست.

با این حال، می‌توان آن را داخل `std::expected` نگهداری و منتقل کرد.

همچنین عملیات Monadic از دسته‌های مختلف Value Category پشتیبانی می‌کنند.

به‌طور کلی، نسخه‌های مختلف این عملیات برای اشیای Lvalue و Rvalue وجود دارند.

این موضوع به آن‌ها اجازه می‌دهد در شرایط مناسب، Value را با Reference یا Rvalue Reference به Callback منتقل کنند.

بنابراین، هنگام استفاده از انواع Move-Only باید به نوع Expression و نحوه انتقال شیء توجه کرد.

## نکات مهم درباره Reference Qualifiers

عملیات دسترسی و Monadic در `std::expected` برای حالت‌های مختلف `const` و Value Category طراحی شده‌اند.

برای مثال، تابع `value` نسخه‌های مختلفی برای حالت‌های زیر دارد:

- Lvalue
- Const Lvalue
- Rvalue
- Const Rvalue

این موضوع امکان استفاده صحیح از Move Semantics را فراهم می‌کند.

برای نمونه:

```cpp
std::expected<std::string, int> result = "Hello";

std::string value = std::move(result).value();
```

در این مثال، Value از شیء `expected` به رشته جدید منتقل می‌شود.

اما باید توجه داشت که `std::move` خودش انتقال انجام نمی‌دهد؛ تنها نوع Expression را به Rvalue تبدیل می‌کند و عملیات انتقال توسط Constructor یا Assignment مناسب انجام می‌شود.

همچنین استفاده از شیء منتقل‌شده باید با توجه به وضعیت پس از Move انجام شود.

## محدودیت‌ها و الزامات نوع‌ها

نوع `std::expected` محدودیت‌هایی درباره نوع‌های `T` و `E` دارد.

شناخت این محدودیت‌ها برای جلوگیری از خطاهای Compile-Time ضروری است.

### عدم پشتیبانی از Reference Type

استفاده مستقیم از Reference به‌عنوان Value یا Error مجاز نیست.

```cpp
std::expected<int&, Error> result;
```

این تعریف نامعتبر است.

برای نگهداری Reference باید از Wrapper مناسب استفاده کرد.

### عدم پشتیبانی از Function Type

Function Type نیز نمی‌تواند مستقیماً به‌عنوان `T` یا `E` استفاده شود.

در صورت نیاز باید از Pointer یا Wrapper مناسب استفاده کرد.

### محدودیت‌های مربوط به Typeهای خاص

نوع `T` نباید از نوع‌های زیر باشد:

- `std::unexpected`
- `std::in_place_t`
- `std::unexpect_t`

همچنین نوع‌های مورد استفاده باید الزامات مربوط به Object Type و Destructibility را رعایت کنند.

### الزامات Constructor و Assignment

تمام عملیات برای همه نوع‌ها قابل استفاده نیستند.

برای مثال:

- Copy Constructor به قابلیت Copy Construction وابسته است.
- Move Constructor به قابلیت Move Construction وابسته است.
- Assignment به قابلیت‌های Assignment نوع‌های داخلی وابسته است.
- `emplace` به قابلیت ساخت Value جدید وابسته است.
- `swap` به الزامات Swap نوع‌های داخلی وابسته است.

به همین دلیل، هنگام استفاده از نوع‌های سفارشی پیچیده باید محدودیت‌های هر عملیات بررسی شود.

## اشتباهات رایج در استفاده از std::expected

### دسترسی بدون بررسی وضعیت

یکی از رایج‌ترین اشتباهات، استفاده از Dereference بدون بررسی وجود Value است.

کد زیر خطرناک است:

```cpp
std::expected<int, Error> result =
    std::unexpected(Error::invalid_input);

int value = *result;
```

در این وضعیت، برنامه دارای Undefined Behavior خواهد بود.

روش صحیح:

```cpp
if (result) {
    int value = *result;
}
```

### استفاده از value برای تمام شرایط

تابع `value` در Error State یک Exception پرتاب می‌کند.

اگر هدف مدیریت خطا بدون Exception است، بهتر است ابتدا وضعیت بررسی شود یا از عملیات Monadic استفاده شود.

### نادیده گرفتن Error Value

گاهی برنامه‌نویس تنها وضعیت موفقیت را بررسی می‌کند و اطلاعات خطا را نادیده می‌گیرد.

برای مثال:

```cpp
if (!result) {
    return;
}
```

این کد ممکن است از نظر منطقی معتبر باشد، اما در بسیاری از برنامه‌ها اطلاعات مهم خطا را از دست می‌دهد.

بهتر است در صورت نیاز، Error Value به لایه مناسب منتقل شود.

### استفاده از Error Type مبهم

استفاده از نوع‌هایی مانند `int` یا `std::string` برای تمام خطاها ممکن است در ابتدا ساده به نظر برسد.

اما با بزرگ‌تر شدن پروژه، تشخیص نوع خطا دشوار می‌شود.

استفاده از Error Type اختصاصی معمولاً انتخاب بهتری است.

### ترکیب نادرست and_then و transform

این دو عملیات رفتار متفاوتی دارند.

اگر Callback یک `std::expected` برگرداند، معمولاً باید از `and_then` استفاده شود.

اگر Callback یک مقدار عادی برگرداند، `transform` مناسب است.

استفاده نادرست از آن‌ها می‌تواند باعث ایجاد ساختارهای تو در تو یا خطاهای Type Compatibility شود.

### استفاده از value_or برای خطاهای مهم

تابع `value_or` خطا را به مقدار پیش‌فرض تبدیل می‌کند.

اگر خطا اهمیت عملیاتی دارد، این کار ممکن است باعث پنهان شدن مشکلات شود.

برای مثال، بازگرداندن صفر در زمان شکست یک محاسبه ممکن است نتیجه‌ای ظاهراً معتبر اما اشتباه ایجاد کند.

### فرض مالکیت منابع خارجی

استفاده از `std::expected` به این معنا نیست که همه منابع مورد استفاده توسط Value یا Error مدیریت می‌شوند.

اگر Value شامل Pointer یا Reference Wrapper باشد، طول عمر منبع خارجی همچنان باید مدیریت شود.

## نکات کارایی و Performance

از نظر کارایی، `std::expected` معمولاً گزینه مناسبی برای مدیریت خطاهای صریح است.

با این حال، نباید فرض کرد که استفاده از آن در تمام شرایط رایگان است.

### هزینه حافظه

هر شیء `expected` باید فضای کافی برای نگهداری یکی از دو نوع `T` و `E` و همچنین اطلاعات وضعیت را داشته باشد.

بنابراین، اندازه آن معمولاً تحت تأثیر بزرگ‌ترین نوع ذخیره‌شده و نیازهای Alignment قرار می‌گیرد.

### هزینه Copy و Move

اگر `T` یا `E` اشیای بزرگی باشند، کپی کردن `expected` ممکن است هزینه‌بر باشد.

در چنین شرایطی بهتر است از Move Semantics استفاده شود.

همچنین می‌توان Error Typeهای کوچک و مناسب طراحی کرد.

### هزینه Error Handling

در مسیر موفقیت، عملیات معمولاً شامل ساخت Value و نگهداری وضعیت مربوط به آن است.

در مسیر شکست نیز Error Value ساخته یا منتقل می‌شود.

این ساختار می‌تواند برای برنامه‌هایی که شکست بخشی از رفتار طبیعی آن‌هاست، نسبت به Exception مناسب‌تر باشد.

اما عملکرد واقعی به Compiler، نوع‌های داخلی، Optimization و الگوی استفاده بستگی دارد.

### عدم تضمین صفر بودن هزینه

استفاده از `std::expected` تضمین نمی‌کند که همیشه سریع‌تر از Exception باشد.

مقایسه Performance باید بر اساس سناریوی واقعی و Benchmark انجام شود.

## سازگاری با نسخه‌های مختلف استاندارد

نوع `std::expected` بخشی از Standard Library استاندارد ++C23 است.

برای استفاده از آن باید Compiler و Standard Library هر دو از این قابلیت پشتیبانی کنند.

فعال کردن استاندارد ++C23 به‌تنهایی تضمین نمی‌کند که تمام قابلیت‌های کتابخانه در محیط مورد استفاده در دسترس باشند.

### بررسی Feature Test Macro

برای بررسی وجود قابلیت می‌توان از Macro زیر استفاده کرد:

```cpp
#include <expected>
#include <version>

#if defined(__cpp_lib_expected)

#if __cpp_lib_expected >= 202202L
#define HAS_EXPECTED 1
#else
#define HAS_EXPECTED 0
#endif

#else
#define HAS_EXPECTED 0
#endif
```

مقدار اصلی Feature Test Macro برای `std::expected` برابر است با:

```cpp
202202L
```

برای Monadic Operations نیز مقدار زیر در نظر گرفته شده است:

```cpp
202211L
```

بنابراین، اگر به Monadic Operations نیاز دارید، باید مقدار Macro را جداگانه بررسی کنید.

```cpp
#include <expected>
#include <version>

#if defined(__cpp_lib_expected) && \
    __cpp_lib_expected >= 202211L

#define HAS_EXPECTED_MONADIC 1

#else

#define HAS_EXPECTED_MONADIC 0

#endif
```

این روش برای Libraryهایی که باید با چند Toolchain مختلف سازگار باشند مفید است.

### فعال کردن استاندارد ++C23

برای GCC و Clang معمولاً می‌توان از گزینه زیر استفاده کرد:

```bash
-std=c++23
```

برای Microsoft Visual C++ نیز می‌توان از گزینه زیر استفاده کرد:

```bash
/std:c++latest
```

البته پشتیبانی دقیق به نسخه Compiler و Standard Library وابسته است.

در برخی نسخه‌ها ممکن است لازم باشد از نسخه جدیدتری از Toolchain استفاده شود.

همچنین برخی پیاده‌سازی‌ها ممکن است بخش‌هایی از Standard Library را زودتر یا دیرتر از سایر بخش‌ها ارائه کنند.

بنابراین، برای بررسی سازگاری واقعی باید مستندات نسخه مورد استفاده بررسی و Feature Test Macro کنترل شود.

## کاربردهای عملی std::expected

### کاربرد در File I/O

در عملیات فایل، خطاهایی مانند نبود فایل، دسترسی غیرمجاز یا شکست خواندن بسیار رایج هستند.

می‌توان نتیجه عملیات را به‌صورت زیر تعریف کرد:

```cpp
#include <expected>
#include <string>

enum class FileError {
    not_found,
    permission_denied,
    read_failed
};

std::expected<std::string, FileError>
readFile(const std::string& path);
```

این طراحی اجازه می‌دهد فراخواننده بر اساس نوع خطا رفتار متفاوتی داشته باشد.

### کاربرد در Database

در لایه Database، عملیات‌هایی مانند دریافت، ثبت و حذف اطلاعات ممکن است شکست بخورند.

```cpp
enum class DatabaseError {
    connection_failed,
    query_failed,
    transaction_failed
};

std::expected<User, DatabaseError>
loadUser(int userId);
```

این روش به‌خصوص زمانی مفید است که خطاها بخشی از رفتار قابل‌پیش‌بینی سیستم هستند.

### کاربرد در Network Programming

در برنامه‌های شبکه‌ای، خطاهایی مانند Timeout، Connection Refused و Protocol Error متداول هستند.

```cpp
enum class NetworkError {
    timeout,
    connection_refused,
    protocol_error
};

std::expected<Response, NetworkError>
sendRequest(const Request& request);
```

با استفاده از این طراحی می‌توان خطاهای مختلف را در لایه‌های بالاتر مدیریت کرد.

### کاربرد در Parserها

Parserها معمولاً با انواع مختلف خطا مواجه می‌شوند.

برای مثال:

- Token نامعتبر.
- ساختار ناقص.
- پایان غیرمنتظره ورودی.
- خطای Syntax.

یک Error Type ساختاریافته می‌تواند موقعیت خطا و نوع آن را مشخص کند.

```cpp
struct ParserError {
    std::size_t line;
    std::size_t column;
    std::string message;
};

std::expected<AstNode, ParserError>
parseSource(std::string_view source);
```

این طراحی برای Compilerها، Interpreterها و ابزارهای پردازش زبان بسیار مناسب است.

### کاربرد در Configuration Management

در هنگام خواندن تنظیمات ممکن است مقادیر نامعتبر، کلیدهای ناشناخته یا فایل‌های ناقص وجود داشته باشند.

```cpp
enum class ConfigError {
    file_not_found,
    invalid_value,
    missing_required_key
};

std::expected<Config, ConfigError>
loadConfiguration();
```

این روش امکان تفکیک خطاهای مختلف را فراهم می‌کند.

### کاربرد در Validation

در اعتبارسنجی داده‌ها، ممکن است چندین شرط بررسی شوند و هرکدام خطای خاص خود را داشته باشند.

```cpp
enum class ValidationError {
    invalid_email,
    weak_password,
    invalid_age
};

std::expected<User, ValidationError>
validateUser(const UserInput& input);
```

با این طراحی، تابع علاوه بر اعلام موفقیت یا شکست، دلیل دقیق شکست را نیز مشخص می‌کند.

## طراحی تابعی با std::expected

عملیات Monadic در `std::expected` امکان نوشتن کدهایی با سبک Functional Programming را فراهم می‌کنند.

در این رویکرد، به‌جای کنترل دستی تمام مراحل، عملیات مختلف از طریق توابعی کوچک و مستقل به یکدیگر متصل می‌شوند.

برای مثال:

```cpp
auto result = parseInput(input)
    .and_then(validateInput)
    .and_then(processInput)
    .transform(formatOutput)
    .transform_error(mapError);
```

در این ساختار:

- هر مرحله مسئول یک عملیات مشخص است.
- شکست هر مرحله به‌صورت خودکار منتقل می‌شود.
- عملیات موفقیت‌آمیز به‌صورت زنجیره‌ای اجرا می‌شوند.
- تبدیل Value و Error از یکدیگر مستقل هستند.

البته استفاده بیش از حد از زنجیره‌های طولانی ممکن است خوانایی برنامه را کاهش دهد.

در چنین شرایطی بهتر است عملیات به چند تابع کوچک‌تر تقسیم شوند.

## نکات مهم درباره Thread Safety

خود نوع `std::expected` به‌صورت خودکار Thread-Safe نیست.

اگر چند Thread به یک شیء مشترک دسترسی داشته باشند و حداقل یکی از آن‌ها مقدار شیء را تغییر دهد، ممکن است Data Race رخ دهد.

برای مثال، استفاده مشترک از یک `expected` قابل‌تغییر باید با مکانیزم‌های Synchronization مناسب محافظت شود.

همچنین اگر Value یا Error شامل منابع مشترک باشند، ایمنی دسترسی به آن منابع به طراحی خود آن نوع‌ها وابسته است.

بنابراین، نباید صرفاً به دلیل استفاده از `std::expected` فرض کرد که مدیریت هم‌زمانی نیز به‌صورت خودکار انجام می‌شود.

## نکات مهم درباره APIهای عمومی

هنگام طراحی Libraryهای عمومی مبتنی بر `std::expected`، چند نکته اهمیت ویژه‌ای دارند.

- نوع Error باید بخشی آگاهانه از قرارداد عمومی API باشد.
- تغییر Error Type ممکن است باعث ناسازگاری منبعی شود.
- اضافه کردن خطاهای جدید باید با در نظر گرفتن مصرف‌کنندگان انجام شود.
- نباید جزئیات پیاده‌سازی داخلی بدون ضرورت به API عمومی نشت کنند.
- مستندات باید شرایط ایجاد هر Error Value را مشخص کنند.
- باید معلوم باشد کدام خطاها قابل بازیابی هستند.
- باید مشخص شود که کدام خطاها به لایه بالاتر منتقل می‌شوند.

در طراحی APIهای پایدار، سازگاری نوع‌های بازگشتی اهمیت زیادی دارد.

## تفاوت std::expected با Result در زبان‌های دیگر

الگوی طراحی `std::expected` منحصر به ++C نیست.

زبان Rust نوعی به نام `Result<T, E>` دارد که از نظر مفهومی شباهت زیادی به `std::expected` دارد.

در زبان‌های Functional نیز مفاهیمی مانند `Either` برای نمایش دو حالت جایگزین استفاده می‌شوند.

وجه مشترک این طراحی‌ها، نمایش صریح نتیجه موفقیت و شکست در Type System است.

با این حال، جزئیات Syntax، قوانین مالکیت حافظه، نحوه انتقال خطا و قابلیت‌های زبان‌ها با یکدیگر متفاوت هستند.

بنابراین، شباهت مفهومی نباید به معنای یکسان بودن رفتار آن‌ها در نظر گرفته شود.

## جمع‌بندی

نوع `std::expected` یکی از قابلیت‌های مهم Standard Library در استاندارد ++C23 است که مدیریت خطا را به شکلی صریح، Type-Safe و قابل ترکیب امکان‌پذیر می‌کند.

این نوع به توسعه‌دهندگان اجازه می‌دهد نتیجه موفقیت‌آمیز و اطلاعات خطا را در یک ساختار مشخص نگهداری کنند.

مهم‌ترین قابلیت‌های آن عبارت‌اند از:

- نگهداری Value و Error در یک نوع واحد.
- تعریف Error Type اختصاصی.
- دسترسی به نتیجه از طریق `value`، `error` و عملگرهای مربوطه.
- پشتیبانی از `std::expected<void, E>`.
- ساخت مستقیم Value و Error با `std::in_place` و `std::unexpect`.
- پشتیبانی از Move Semantics.
- پشتیبانی از `constexpr`.
- امکان ترکیب عملیات با `and_then` و `transform`.
- امکان بازیابی یا تبدیل خطا با `or_else` و `transform_error`.
- امکان استفاده در طراحی APIهای چندلایه و حرفه‌ای.

مهم‌ترین نکته در استفاده صحیح از `std::expected`، انتخاب آگاهانه آن برای خطاهایی است که بخشی از قرارداد و رفتار قابل‌پیش‌بینی عملیات هستند.

این نوع جایگزین مطلق Exception، `std::optional` یا `std::variant` نیست؛ بلکه ابزار تخصصی‌تری برای نمایش نتیجه عملیات همراه با احتمال شکست است.

در پروژه‌های مدرن ++C، استفاده صحیح از `std::expected` می‌تواند باعث شفاف‌تر شدن APIها، کاهش وابستگی به Exception برای خطاهای عادی، بهبود قابلیت تست و ساده‌تر شدن جریان مدیریت خطا شود.

## منابع و مراجع

- [cppreference — std::expected](https://en.cppreference.com/w/cpp/utility/expected)
- [cppreference — std::unexpected](https://en.cppreference.com/w/cpp/utility/expected/unexpected)
- [cppreference — std::bad_expected_access](https://en.cppreference.com/w/cpp/utility/expected/bad_expected_access)
- [WG21 P0323R12 — std::expected](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2021/p0323r12.html)
- [WG21 P2505R5 — Monadic Functions for std::expected](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2022/p2505r5.html)
- [WG21 P2549R1 — std::unexpected should have error() as member accessor](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2022/p2549r1.html)
- [C++23 Standard Library Features](https://en.cppreference.com/w/cpp/23)


# **آموزش جامع&#x20;**`std::expected`**&#x20;در ++C23**

نوع `std::expected` یکی از قابلیت‌های مهم Standard Library در استاندارد ++C23 است که برای مدیریت خطاها و نمایش نتیجه عملیات طراحی شده است. این نوع به ما اجازه می‌دهد نتیجه یک عملیات را به همراه اطلاعات خطای احتمالی آن، در قالب یک شیء واحد نگهداری کنیم؛ بدون اینکه مجبور باشیم برای هر خطا از Exception استفاده کنیم.

در طراحی نرم‌افزار، بسیاری از عملیات‌ها ممکن است با شکست مواجه شوند؛ برای مثال:

- باز کردن یک فایل ممکن است به دلیل نبودن فایل یا نداشتن مجوز دسترسی ناموفق باشد.
- تبدیل یک رشته به عدد ممکن است به دلیل نامعتبر بودن ورودی شکست بخورد.
- برقراری ارتباط با یک Server ممکن است به دلیل قطع بودن شبکه ناموفق باشد.
- خواندن اطلاعات از Database ممکن است با خطا مواجه شود.
- یک تابع ممکن است نتواند نتیجه مورد انتظار خود را تولید کند.

در چنین شرایطی، تابع باید بتواند هم نتیجه موفقیت‌آمیز و هم اطلاعات مربوط به شکست عملیات را به فراخواننده منتقل کند.

در ++C23، نوع `std::expected` این مسئله را به شکلی استاندارد، Type-safe و یکپارچه حل می‌کند.

نکته مهم این است که `std::expected` جایگزین کامل Exception Handling نیست. این قابلیت بیشتر برای خطاهایی مناسب است که بخشی از رفتار قابل پیش‌بینی یک تابع محسوب می‌شوند و انتظار داریم فراخواننده بتواند آن‌ها را به‌صورت صریح مدیریت کند.

## **مفهوم اصلی و نحوه عملکرد**

### **مدل ذهنی std::expected**

برای درک بهتر این قابلیت، ابتدا یک تابع ساده را در نظر بگیرید که قرار است سن کاربر را از یک رشته دریافت کند.

فرض کنید تابع زیر را داریم:

```
int parseAge(const std::string& text);
```

این تابع یک رشته دریافت می‌کند و عدد متناظر با آن را برمی‌گرداند.

اما اگر رشته ورودی `"abc"` باشد چه اتفاقی باید بیفتد؟

تابع نمی‌تواند یک عدد معتبر برگرداند. بنابراین باید راهی برای اطلاع دادن این موضوع به فراخواننده داشته باشد.

یکی از روش‌های قدیمی استفاده از مقدارهای قراردادی (Sentinel Values) است:

```
int parseAge(const std::string& text) {
    if (text.empty()) {
        return -1;
    }

    // Parse the input
    return std::stoi(text);
}
```

در این روش، مقدار `-1` به معنای وقوع خطا در نظر گرفته شده است.

این راهکار چند مشکل دارد:

- مقدار `-1` بخشی از نوع `int` است و از نظر Type System تفاوتی با یک نتیجه عادی ندارد.
- اگر `-1` خودش یک نتیجه معتبر باشد، تشخیص خطا دشوار می‌شود.
- اطلاعات مربوط به نوع خطا منتقل نمی‌شوند.
- فراخواننده باید از قرارداد داخلی تابع اطلاع داشته باشد.

راهکار دیگر استفاده از `std::optional` است:

```
std::optional<int> parseAge(const std::string& text);
```

این روش مشخص می‌کند که نتیجه ممکن است وجود داشته باشد یا نداشته باشد.

اما همچنان یک مشکل وجود دارد: اگر نتیجه‌ای وجود نداشته باشد، دلیل آن مشخص نیست.

آیا رشته خالی بوده است؟ آیا فرمت ورودی اشتباه بوده؟ آیا مقدار از محدوده مجاز خارج شده است؟

اینجاست که `std::expected` وارد عمل می‌شود.

```
std::expected<int, std::string> parseAge(const std::string& text);
```

این نوع دو وضعیت ممکن را نمایش می‌دهد:

- **Success:** نتیجه مورد انتظار از نوع `int` درون شیء قرار دارد.
- **Error:** اطلاعات خطا از نوع `std::string` درون شیء قرار دارد.

بنابراین، `std::expected<T, E>` را می‌توان به شکل زیر در ذهن تصور کرد:

**یک شیء با دو وضعیت انحصاری**

**Success**

# **T**

مقدار مورد انتظار

مثلاً عدد 25

**Error**

# **E**

اطلاعات خطا

مثلاً Invalid input

در هر لحظه فقط یکی از این دو مقدار در شیء فعال است.

نکته مهم این است که برخلاف `std::optional`، شیء `std::expected` هیچ وضعیت خالی یا بدون مقدار سومی ندارد. همیشه یا مقدار `T` را در اختیار داریم یا خطای `E` را.

این ویژگی با عنوان Never Valueless شناخته می‌شود. البته تضمین آن به الزامات نوع‌ها و رفتار عملیات‌های ارائه‌شده توسط Standard Library وابسته است.

### **تفاوت std::expected با std::optional**

هر دو نوع برای نمایش نتیجه‌ای استفاده می‌شوند که ممکن است مقدار مورد انتظار را در اختیار نداشته باشد؛ اما هدف طراحی آن‌ها متفاوت است.

| ویژگی               | `std::optional<T>`    | `std::expected<T, E>`    |
| ------------------- | --------------------- | ------------------------ |
| وجود مقدار          | بله                   | بله                      |
| نبود مقدار          | بله                   | خیر                      |
| نگهداری اطلاعات خطا | خیر                   | بله                      |
| نوع وضعیت ناموفق    | `std::nullopt_t`      | `E`                      |
| دسترسی به نتیجه     | `value()`             | `value()`                |
| دسترسی به خطا       | ندارد                 | `error()`                |
| کاربرد اصلی         | اختیاری بودن یک مقدار | موفقیت یا شکست یک عملیات |

برای مثال، اگر یک تابع جست‌وجو ممکن است کاربری را پیدا نکند، معمولاً `std::optional<User>` انتخاب مناسبی است؛ زیرا پیدا نشدن کاربر لزوماً به معنای وقوع خطا نیست.

اما اگر یک تابع قرار است اطلاعات کاربر را از یک فایل دریافت کند و احتمال دارد فایل وجود نداشته باشد، مجوز دسترسی کافی نباشد یا اطلاعات آن خراب شده باشند، `std::expected<User, Error>` انتخاب مناسب‌تری خواهد بود.

**قاعده طراحی:** اگر فقط می‌خواهید مشخص کنید یک مقدار وجود دارد یا خیر، از `std::optional` استفاده کنید. اگر می‌خواهید علاوه بر نتیجه، دلیل شکست عملیات را نیز منتقل کنید، `std::expected` انتخاب مناسب‌تری است.

## **معرفی ساختار و اجزای اصلی**

### **قالب کلی std::expected**

نوع `std::expected` در Header زیر تعریف شده است:

```
#include <expected>
```

ساختار کلی آن به شکل زیر است:

```
template<class T, class E>
class std::expected;
```

در این قالب:

- `T` نوع نتیجه موفقیت‌آمیز عملیات است.
- `E` نوع اطلاعات خطا است.

برای مثال:

```
std::expected<int, std::string>
std::expected<User, Error>
std::expected<std::vector<int>, std::error_code>
std::expected<DatabaseConnection, DatabaseError>
```

در مثال اول، نتیجه موفقیت‌آمیز یک عدد صحیح است و در صورت شکست، اطلاعات خطا به شکل یک رشته نگهداری می‌شود.

در مثال دوم، تابع یا یک شیء `User` یا یک شیء `Error` را در اختیار فراخواننده قرار می‌دهد.

نکته مهم این است که `T` و `E` دو نوع مستقل هستند و حتی می‌توانند یکسان باشند. برای مثال:

```
std::expected<int, int>
```

از نظر ساختاری معتبر است، هرچند در چنین حالتی تشخیص نتیجه و خطا فقط بر اساس نوع امکان‌پذیر نیست و باید از وضعیت داخلی شیء استفاده کرد.

### **مفهوم unexpected و دلیل وجود آن**

یکی از اجزای مهم طراحی `std::expected`، نوع کمکی `std::unexpected` است.

این نوع برای مشخص کردن صریح مقدار خطا استفاده می‌شود.

فرض کنید چنین ساختاری داشته باشیم:

```
std::expected<int, int> result;
```

در اینجا هم نتیجه موفقیت‌آمیز و هم اطلاعات خطا از نوع `int` هستند.

اگر بنویسیم:

```
return 10;
```

کامپایلر باید این مقدار را به عنوان نتیجه موفقیت‌آمیز در نظر بگیرد.

اما چگونه می‌توانیم مقدار `10` را به عنوان خطا برگردانیم؟

برای حل این مسئله، از `std::unexpected` استفاده می‌کنیم:

```
return std::unexpected(10);
```

ساختار کلی این نوع به شکل زیر است:

```
template<class E>
class std::unexpected;
```

نوع `std::unexpected<E>` یک Wrapper برای نگهداری مقدار خطا است و به `std::expected` اعلام می‌کند که مقدار ارائه‌شده باید در وضعیت Error قرار بگیرد.

یک مثال:

```
#include <expected>
#include <iostream>
#include <string>

std::expected<int, std::string> divide(int a, int b) {
    if (b == 0) {
        return std::unexpected("Division by zero");
    }

    return a / b;
}

int main() {
    auto result = divide(10, 0);

    if (result) {
        std::cout << *result << '\n';
    } else {
        std::cout << result.error() << '\n';
    }
}
```

در این مثال، هنگام تقسیم بر صفر، یک شیء `std::unexpected<std::string>` ساخته می‌شود و به صورت ضمنی به `std::expected<int, std::string>` تبدیل می‌شود.

به این ترتیب، `std::expected` متوجه می‌شود که باید در وضعیت Error قرار بگیرد.

### **تفاوت unexpected و error**

این دو مفهوم را نباید با یکدیگر اشتباه گرفت:

- `std::unexpected<E>` یک Wrapper است که برای ساختن یا انتقال وضعیت خطا استفاده می‌شود.
- `error()` یک Member Function از `std::expected` است که مقدار خطای ذخیره‌شده را در اختیار ما قرار می‌دهد.

برای مثال:

```
std::expected<int, std::string> result =
    std::unexpected("Invalid input");

if (!result) {
    std::cout << result.error();
}
```

همچنین نوع `std::unexpected` خودش دارای تابع `error()` است:

```
std::unexpected<std::string> error{
    "Invalid input"
};

std::cout << error.error();
```

توجه کنید که `std::unexpected` به تنهایی یک نتیجه موفقیت‌آمیز یا ناموفق کامل نیست؛ بلکه صرفاً حامل اطلاعات خطا است.

### **مفهوم unexpect و unexpect_t**

علاوه بر `std::unexpected`، کتابخانه استاندارد نوع کمکی دیگری به نام `std::unexpect_t` و یک شیء ثابت به نام `std::unexpect` ارائه می‌دهد.

این Tag برای ساخت مستقیم وضعیت Error استفاده می‌شود.

برای مثال:

```
std::expected<int, std::string> result{
    std::unexpect,
    "Invalid input"
};
```

در این حالت، مقدار رشته مستقیماً برای ساخت شیء خطا استفاده می‌شود.

تفاوت دو روش را در نظر بگیرید:

```
std::expected<int, std::string> first{
    std::unexpected("Invalid input")
};

std::expected<int, std::string> second{
    std::unexpect,
    "Invalid input"
};
```

هر دو شیء در وضعیت Error قرار می‌گیرند.

تفاوت اصلی در نحوه ساخت است:

- `std::unexpected` ابتدا یک Wrapper از نوع `std::unexpected<E>` ایجاد می‌کند.
- `std::unexpect` از Constructor مخصوص `std::expected` برای ساخت مستقیم `E` استفاده می‌کند.

روش اول هنگام بازگرداندن خطا از یک تابع بسیار متداول است؛ روش دوم برای ساخت مستقیم یک شیء `expected` کاربرد دارد.

## **نحوه ساخت اشیاء expected**

### **ساخت در وضعیت Success**

یکی از ساده‌ترین روش‌ها برای ساخت یک شیء `expected`، مقداردهی مستقیم با نتیجه مورد انتظار است:

```
std::expected<int, std::string> result = 42;
```

در این حالت، شیء در وضعیت Success قرار می‌گیرد و مقدار `42` از نوع `int` را نگهداری می‌کند.

همچنین می‌توان از Brace Initialization استفاده کرد:

```
std::expected<int, std::string> result{42};
```

در هر دو حالت، نتیجه موفقیت‌آمیز درون شیء قرار می‌گیرد.

### **ساخت در وضعیت Error**

برای ساخت یک شیء در وضعیت Error می‌توان از `std::unexpected` استفاده کرد:

```
std::expected<int, std::string> result{
    std::unexpected("File not found")
};
```

یا از Tag مربوط به `std::unexpect` استفاده کرد:

```
std::expected<int, std::string> result{
    std::unexpect,
    "File not found"
};
```

در هر دو روش، شیء در وضعیت Error قرار می‌گیرد.

### **ساخت با Constructor پیش‌فرض**

اگر نوع `T` قابلیت Default Construction داشته باشد، می‌توان یک شیء `expected` را بدون ارسال آرگومان ساخت:

```
std::expected<int, std::string> result;
```

در این حالت، شیء در وضعیت Success قرار می‌گیرد و مقدار `T` با Default Initialization ساخته می‌شود.

برای مثال، در مورد `int` مقدار آن صفر خواهد بود:

```
std::expected<int, std::string> result;

std::cout << *result; // 0
```

این رفتار ممکن است در نگاه اول کمی عجیب باشد؛ زیرا شاید تصور کنید Constructor پیش‌فرض باید شیء را در وضعیت خالی قرار دهد.

اما چنین چیزی در طراحی `std::expected` وجود ندارد. این نوع همیشه باید یکی از دو وضعیت Success یا Error را داشته باشد.

اگر بخواهید یک شیء در وضعیت Error بسازید، باید خطای مورد نظر را صریحاً مشخص کنید.

### **ساخت مستقیم مقدار داخلی با in_place**

گاهی اوقات نمی‌خواهیم ابتدا یک شیء از نوع `T` بسازیم و سپس آن را به `expected` منتقل کنیم.

در چنین شرایطی می‌توان از `std::in_place` استفاده کرد:

```
#include <expected>
#include <string>

std::expected<std::string, int> result{
    std::in_place,
    10,
    'A'
};
```

در این مثال، آرگومان‌های `10` و `'A'` مستقیماً به Constructor نوع `std::string` ارسال می‌شوند.

بنابراین، رشته‌ای با طول 10 و شامل کاراکتر `A` ساخته می‌شود.

این روش به‌خصوص برای نوع‌هایی مفید است که:

- Constructor پیچیده‌ای دارند.
- ساخت آن‌ها هزینه‌بر است.
- Move Construction یا Copy Construction آن‌ها در دسترس نیست.
- می‌خواهیم از ساخت اشیای موقت غیرضروری جلوگیری کنیم.

برای مثال، با یک نوع Move-only نیز می‌توان از این روش استفاده کرد:

```
#include <expected>
#include <memory>

std::expected<std::unique_ptr<int>, std::string> result{
    std::in_place,
    std::make_unique<int>(42)
};
```

در این مثال، شیء `std::unique_ptr` مستقیماً درون `expected` ساخته می‌شود.

### **ساخت مستقیم خطا با unexpect**

مشابه `std::in_place`، برای ساخت مستقیم مقدار خطا نیز می‌توان از `std::unexpect` استفاده کرد:

```
std::expected<int, std::string> result{
    std::unexpect,
    "Connection failed"
};
```

در این حالت، آرگومان‌های بعد از `std::unexpect` به Constructor نوع `E` ارسال می‌شوند.

برای مثال:

```
std::expected<int, std::vector<int>> result{
    std::unexpect,
    10,
    20,
    30
};
```

در این مثال، یک `std::vector<int>` با سه مقدار ساخته می‌شود و شیء `expected` در وضعیت Error قرار می‌گیرد.

### **استفاده از Class Template Argument Deduction**

در بعضی شرایط می‌توان اجازه داد کامپایلر نوع Template را به صورت خودکار تشخیص دهد.

برای مثال:

```
std::unexpected error{"File not found"};
```

کامپایلر نوع زیر را استنتاج می‌کند:

```
std::unexpected<std::string>
```

همچنین می‌توان مستقیماً از آن برای ساخت یک شیء `expected` استفاده کرد:

```
std::expected result{
    std::unexpected("Invalid input")
};
```

در این حالت، نوع `T` از روی `std::unexpected` قابل استنتاج نیست؛ بنابراین این نمونه به شکل بالا برای استنتاج کامل نوع `expected` کافی نیست.

به همین دلیل، در کدهای واقعی معمولاً نوع `std::expected<T, E>` را صریحاً مشخص می‌کنیم.

## **بررسی توابع دسترسی به مقادیر**

پس از ساخت یک شیء `expected`، باید بتوانیم مقدار موفقیت‌آمیز یا اطلاعات خطای آن را دریافت کنیم.

برای این منظور چندین Member Function و Operator در اختیار داریم.

### **تابع has_value**

تابع `has_value()` مشخص می‌کند که شیء در وضعیت Success قرار دارد یا خیر.

```
std::expected<int, std::string> result = 42;

if (result.has_value()) {
    std::cout << "Success\n";
} else {
    std::cout << "Error\n";
}
```

مقدار بازگشتی این تابع از نوع `bool` است.

- اگر شیء حاوی مقدار `T` باشد، `true` برمی‌گرداند.
- اگر شیء حاوی خطای `E` باشد، `false` برمی‌گرداند.

این تابع هیچ تغییری در وضعیت شیء ایجاد نمی‌کند.

### **استفاده از عملگر bool**

برای بررسی وضعیت `expected` نیازی نیست همیشه از `has_value()` استفاده کنیم.

این نوع دارای Conversion Operator به `bool` است:

```
std::expected<int, std::string> result = 42;

if (result) {
    std::cout << "Success\n";
}
```

این روش از نظر خوانایی بسیار متداول است.

نکته مهم این است که تبدیل به `bool` به معنای بررسی درست یا نادرست بودن مقدار داخلی `T` نیست؛ بلکه فقط وضعیت Success یا Error را بررسی می‌کند.

برای مثال:

```
std::expected<int, std::string> result = 0;

if (result) {
    std::cout << "Success\n";
}
```

با وجود اینکه مقدار داخلی صفر است، شرط برقرار خواهد بود؛ زیرا شیء در وضعیت Success قرار دارد.

### **استفاده از operator\***

برای دسترسی مستقیم به مقدار موفقیت‌آمیز می‌توان از عملگر `*` استفاده کرد:

```
std::expected<int, std::string> result = 42;

if (result) {
    std::cout << *result << '\n';
}
```

این عملگر مقدار داخلی از نوع `T` را به شکل Reference در اختیار ما قرار می‌دهد.

بسته به نوع `expected` و Value Category شیء، نتیجه می‌تواند یکی از انواع Reference مناسب باشد.

**نکته بسیار مهم:** استفاده از `operator*` در صورتی که شیء در وضعیت Error باشد، رفتار Undefined Behavior دارد.

بنابراین، قبل از استفاده باید از وجود مقدار اطمینان حاصل کنیم.

### **استفاده از operator->**

اگر نوع `T` یک Class یا Struct باشد، می‌توان برای دسترسی به Memberهای آن از `operator->` استفاده کرد:

```
struct User {
    std::string name;
    int age;
};

std::expected<User, std::string> result{
    User{"Ali", 25}
};

if (result) {
    std::cout << result->name << '\n';
    std::cout << result->age << '\n';
}
```

در این مثال، `operator->` امکان دسترسی مستقیم به Memberهای شیء `User` را فراهم می‌کند.

همانند `operator*`، استفاده از این عملگر در وضعیت Error دارای Undefined Behavior است.

### **استفاده از تابع value**

تابع `value()` نیز برای دریافت مقدار موفقیت‌آمیز استفاده می‌شود؛ اما تفاوت مهمی با `operator*` دارد.

اگر شیء در وضعیت Success باشد، مقدار داخلی را برمی‌گرداند.

اما اگر شیء در وضعیت Error باشد، یک Exception از نوع `std::bad_expected_access<E>` پرتاب می‌کند.

```
std::expected<int, std::string> result =
    std::unexpected("Invalid input");

try {
    int value = result.value();
    std::cout << value;
}
catch (const std::bad_expected_access<std::string>& error) {
    std::cout << error.what() << '\n';
    std::cout << error.error() << '\n';
}
```

در این مثال:

- `what()` اطلاعات عمومی مربوط به Exception را برمی‌گرداند.
- `error()` اطلاعات خطای ذخیره‌شده در شیء `expected` را در اختیار ما قرار می‌دهد.

تفاوت اصلی دو روش دسترسی به مقدار را می‌توان این‌گونه خلاصه کرد:

| روش          | وضعیت Success      | وضعیت Error        |
| ------------ | ------------------ | ------------------ |
| `operator*`  | دسترسی به مقدار    | Undefined Behavior |
| `operator->` | دسترسی به Memberها | Undefined Behavior |
| `value()`    | دسترسی به مقدار    | پرتاب Exception    |

بنابراین، اگر از قبل مطمئن هستیم که شیء در وضعیت Success قرار دارد، استفاده از `operator*` انتخاب مناسبی است.

اما اگر می‌خواهیم در صورت نبود مقدار، Exception دریافت کنیم، می‌توانیم از `value()` استفاده کنیم.

### **استفاده از تابع error**

برای دریافت اطلاعات خطا از تابع `error()` استفاده می‌کنیم:

```
std::expected<int, std::string> result =
    std::unexpected("File not found");

if (!result) {
    std::cout << result.error() << '\n';
}
```

تابع `error()` مقدار ذخیره‌شده از نوع `E` را برمی‌گرداند.

این تابع نیز مانند `operator*` باید تنها زمانی فراخوانی شود که شیء در وضعیت Error قرار دارد.

فراخوانی آن در وضعیت Success دارای Undefined Behavior است.

### **استفاده از تابع value_or**

گاهی اوقات نیازی نداریم که دلیل شکست عملیات را بررسی کنیم و فقط می‌خواهیم در صورت نبود نتیجه، یک مقدار پیش‌فرض دریافت کنیم.

برای این کار می‌توانیم از `value_or()` استفاده کنیم:

```
std::expected<int, std::string> result =
    std::unexpected("Invalid input");

int value = result.value_or(100);

std::cout << value; // 100
```

اگر شیء در وضعیت Success باشد، مقدار واقعی آن برگردانده می‌شود؛ در غیر این صورت مقدار پیش‌فرض ارائه‌شده استفاده خواهد شد.

مثال دیگر:

```
std::expected<int, std::string> result = 42;

int value = result.value_or(100);

std::cout << value; // 42
```

نکته مهم این است که `value_or()` اطلاعات خطا را حذف نمی‌کند و وضعیت داخلی `expected` را نیز تغییر نمی‌دهد. فقط یک مقدار جایگزین برای استفاده در همان عبارت برمی‌گرداند.

همچنین مقدار پیش‌فرض باید با نوع `T` سازگار باشد و در Overload مربوط به `const&`، نوع `T` باید قابلیت Copy Construction داشته باشد.

### **استفاده از تابع error_or**

تابع `error_or()` نیز در ++C23 برای دریافت خطا یا یک مقدار خطای پیش‌فرض ارائه شده است.

```
std::expected<int, std::string> result = 42;

std::string error = result.error_or("Unknown error");

std::cout << error; // Unknown error
```

اگر شیء در وضعیت Error باشد، مقدار خطای واقعی برگردانده می‌شود؛ در غیر این صورت مقدار پیش‌فرض استفاده خواهد شد.

مثال دیگر:

```
std::expected<int, std::string> result =
    std::unexpected("Connection failed");

std::string error = result.error_or("Unknown error");

std::cout << error; // Connection failed
```

این تابع نیز وضعیت داخلی شیء را تغییر نمی‌دهد.

توجه کنید که `error_or()` برخلاف `error()` برای زمانی مناسب است که می‌خواهیم بدون بررسی وضعیت شیء، یک مقدار خطا یا مقدار جایگزین دریافت کنیم.

## **مدیریت خطا در توابع**

### **بازگرداندن expected از یک تابع**

یکی از مهم‌ترین کاربردهای `std::expected`، استفاده از آن به عنوان Return Type توابع است.

در این روش، تابع به جای اینکه فقط نتیجه موفقیت‌آمیز را برگرداند، یک شیء `expected` بازمی‌گرداند که می‌تواند حامل نتیجه یا اطلاعات خطا باشد.

برای مثال:

```
#include <expected>
#include <string>

std::expected<int, std::string> parseNumber(
    const std::string& text
) {
    if (text.empty()) {
        return std::unexpected("Input is empty");
    }

    // Parse the input
    return std::stoi(text);
}
```

در این مثال، دو مسیر مختلف وجود دارد:

- در صورت معتبر بودن ورودی، یک عدد از نوع `int` برگردانده می‌شود.
- در صورت خالی بودن ورودی، یک خطا از نوع `std::string` برگردانده می‌شود.

فراخواننده نیز می‌تواند وضعیت نتیجه را بررسی کند:

```
auto result = parseNumber("123");

if (result) {
    std::cout << *result;
} else {
    std::cerr << result.error();
}
```

این الگو به ما کمک می‌کند مسیرهای موفقیت و شکست را در Interface تابع به شکل کاملاً مشخص نمایش دهیم.

البته توجه داشته باشید که `std::stoi` خودش ممکن است Exceptionهایی مانند `std::invalid_argument` و `std::out_of_range` پرتاب کند. بنابراین مثال بالا هنوز تمام خطاهای احتمالی عملیات تبدیل را به `expected` تبدیل نکرده است.

### **تبدیل Exception به expected**

گاهی اوقات می‌خواهیم از یک API قدیمی استفاده کنیم که خطاهای خود را با Exception گزارش می‌کند، اما Interface جدید برنامه ما بر اساس `std::expected` طراحی شده است.

در این شرایط می‌توانیم Exceptionها را درون تابع دریافت کرده و به مقادیر خطا تبدیل کنیم.

برای مثال:

```
#include <expected>
#include <string>
#include <stdexcept>

std::expected<int, std::string> parseNumber(
    const std::string& text
) {
    try {
        return std::stoi(text);
    }
    catch (const std::invalid_argument&) {
        return std::unexpected("Invalid number");
    }
    catch (const std::out_of_range&) {
        return std::unexpected("Number is out of range");
    }
}
```

در این مثال، Exceptionهای مربوط به `std::stoi` به اطلاعات خطای معمولی تبدیل می‌شوند.

در نتیجه، فراخواننده دیگر نیازی ندارد Exceptionهای مربوط به جزئیات پیاده‌سازی تابع را بشناسد.

البته این کار به این معنا نیست که باید تمام Exceptionهای برنامه را دریافت و به `expected` تبدیل کنیم. فقط خطاهایی که بخشی از قرارداد عملیاتی تابع هستند، معمولاً گزینه مناسبی برای این تبدیل محسوب می‌شوند.

### **تعریف نوع خطای اختصاصی**

استفاده از `std::string` برای نگهداری خطا در مثال‌های آموزشی ساده است؛ اما در پروژه‌های حرفه‌ای معمولاً بهتر است نوع خطا ساختار مشخصی داشته باشد.

برای مثال:

```
#include <expected>
#include <string>

enum class ParseErrorCode {
    EmptyInput,
    InvalidFormat,
    OutOfRange
};

struct ParseError {
    ParseErrorCode code;
    std::string message;
};

std::expected<int, ParseError> parseNumber(
    const std::string& text
) {
    if (text.empty()) {
        return std::unexpected(
            ParseError{
                ParseErrorCode::EmptyInput,
                "Input is empty"
            }
        );
    }

    // Parse the input
    return 42;
}
```

در این طراحی، خطا تنها یک متن ساده نیست؛ بلکه دارای کد و توضیحات مشخص است.

فراخواننده می‌تواند بر اساس کد خطا تصمیم بگیرد که چه رفتاری داشته باشد:

```
auto result = parseNumber("");

if (!result) {
    switch (result.error().code) {
        case ParseErrorCode::EmptyInput:
            std::cerr << "Input is empty\n";
            break;

        case ParseErrorCode::InvalidFormat:
            std::cerr << "Invalid format\n";
            break;

        case ParseErrorCode::OutOfRange:
            std::cerr << "Out of range\n";
            break;
    }
}
```

این روش در پروژه‌های بزرگ‌تر مزایای زیادی دارد:

- خطاها دارای ساختار مشخص هستند.
- می‌توان برای هر خطا رفتار جداگانه تعریف کرد.
- نیازی به مقایسه رشته‌ها برای تشخیص نوع خطا نیست.
- تغییر متن خطا، منطق برنامه را تحت تأثیر قرار نمی‌دهد.
- امکان افزودن اطلاعات تکمیلی به خطا وجود دارد.

### **استفاده از std::error_code**

کتابخانه استاندارد ++C از قبل سازوکاری برای نمایش خطاها با استفاده از `std::error_code` فراهم کرده است.

این نوع به‌خصوص در عملیات‌های سیستمی و APIهایی که با Error Code کار می‌کنند کاربرد دارد.

برای مثال:

```
#include <expected>
#include <system_error>
#include <string>

std::expected<int, std::error_code> openResource() {
    return std::unexpected(
        std::make_error_code(std::errc::permission_denied)
    );
}
```

در این مثال، خطا به جای رشته، با یک `std::error_code` نمایش داده می‌شود.

مزیت این روش این است که خطاها دارای ساختار استاندارد هستند و می‌توان از قابلیت‌های موجود در کتابخانه استاندارد برای مقایسه و مدیریت آن‌ها استفاده کرد.

همچنین در پروژه‌های بزرگ می‌توان از Error Categoryهای اختصاصی برای تعریف گروه‌های مختلف خطا استفاده کرد.

## **مدیریت عملیات‌های زنجیره‌ای با Monadic Operations**

یکی از مهم‌ترین قابلیت‌های `std::expected` در ++C23، مجموعه‌ای از توابع با عنوان Monadic Operations است.

این توابع کمک می‌کنند چندین عملیات وابسته به یکدیگر را بدون نوشتن مکرر شرط‌های بررسی خطا به هم متصل کنیم.

برای درک ضرورت این قابلیت، ابتدا یک مثال ساده را بررسی می‌کنیم.

فرض کنید سه تابع داریم:

```
std::expected<int, Error> readNumber();
std::expected<int, Error> multiply(int value);
std::expected<std::string, Error> convertToString(int value);
```

هر تابع ممکن است موفق شود یا یک خطا برگرداند.

اگر بخواهیم نتیجه این سه تابع را به ترتیب به یکدیگر منتقل کنیم، باید در هر مرحله وضعیت نتیجه را بررسی کنیم:

```
auto first = readNumber();

if (!first) {
    return std::unexpected(first.error());
}

auto second = multiply(*first);

if (!second) {
    return std::unexpected(second.error());
}

auto third = convertToString(*second);

if (!third) {
    return std::unexpected(third.error());
}

return *third;
```

این کد صحیح است؛ اما با افزایش تعداد عملیات‌ها، تعداد شرط‌ها و کدهای تکراری نیز افزایش پیدا می‌کند.

Monadic Operations برای ساده‌سازی همین مسئله طراحی شده‌اند.

چهار تابع اصلی این مجموعه عبارت‌اند از:

- `and_then()`
- `transform()`
- `or_else()`
- `transform_error()`

این توابع به ما اجازه می‌دهند عملیات‌های بعدی را بر اساس وضعیت فعلی شیء اجرا کنیم.

### **استفاده از and_then**

تابع `and_then()` زمانی کاربرد دارد که می‌خواهیم در صورت موفقیت یک عملیات، تابع دیگری را اجرا کنیم که خودش نیز یک `std::expected` برمی‌گرداند.

به عبارت ساده‌تر، این تابع نتیجه یک عملیات را به عملیات بعدی متصل می‌کند.

فرض کنید تابع زیر را داریم:

```
std::expected<int, std::string> parseNumber(
    const std::string& text
) {
    if (text.empty()) {
        return std::unexpected("Empty input");
    }

    return 10;
}
```

و تابع دیگری داریم که یک عدد دریافت می‌کند و ممکن است شکست بخورد:

```
std::expected<int, std::string> multiply(
    int value
) {
    if (value > 100) {
        return std::unexpected("Value is too large");
    }

    return value * 2;
}
```

بدون استفاده از `and_then()` باید وضعیت هر دو تابع را بررسی کنیم.

اما با استفاده از آن می‌توانیم بنویسیم:

```
auto result = parseNumber("10")
    .and_then(multiply);
```

در این حالت:

- اگر `parseNumber` موفق شود، مقدار آن به `multiply` ارسال می‌شود.
- اگر `parseNumber` شکست بخورد، تابع `multiply` اصلاً اجرا نمی‌شود.
- اگر `multiply` نیز شکست بخورد، خطای آن به نتیجه نهایی منتقل می‌شود.

نوع نتیجه نهایی همچنان یک `std::expected<int, std::string>` است.

نکته مهم این است که تابعی که به `and_then()` ارسال می‌شود باید خودش یک `std::expected` برگرداند.

همچنین نوع خطای `expected` بازگشتی باید با نوع خطای شیء اولیه سازگار باشد؛ به بیان دقیق‌تر، نوع خطای مقصد باید قابلیت ساخت از نوع خطای مبدأ را داشته باشد.

**چه زمانی از and_then استفاده کنیم؟**

زمانی که یک عملیات موفقیت‌آمیز، پیش‌نیاز اجرای عملیات بعدی است و عملیات بعدی نیز ممکن است با خطا مواجه شود.

### **استفاده از transform**

تابع `transform()` نیز در صورت موفقیت، یک تابع را روی مقدار داخلی اجرا می‌کند؛ اما تفاوت آن با `and_then()` در نوع نتیجه تابع ارسالی است.

در `transform()` تابع ارسالی یک مقدار معمولی برمی‌گرداند، نه یک `std::expected`.

برای مثال:

```
std::expected<int, std::string> result = 10;

auto transformed = result.transform(
    [](int value) {
        return value * 2;
    }
);
```

در این مثال، تابع Lambda مقدار `20` را برمی‌گرداند.

نوع نتیجه جدید به شکل زیر خواهد بود:

```
std::expected<int, std::string>
```

یعنی نوع مقدار موفقیت‌آمیز حفظ می‌شود یا بر اساس نوع بازگشتی تابع جدید تغییر می‌کند؛ اما نوع خطا همچنان `std::string` باقی می‌ماند.

برای مثال:

```
std::expected<int, std::string> result = 10;

auto transformed = result.transform(
    [](int value) {
        return std::to_string(value);
    }
);
```

نوع نتیجه این عملیات برابر است با:

```
std::expected<std::string, std::string>
```

اگر شیء اولیه در وضعیت Error باشد، تابع Lambda اجرا نمی‌شود و خطای قبلی به نتیجه جدید منتقل می‌شود.

نکته جالب دیگر این است که اگر تابع ارسالی `void` برگرداند، نتیجه از نوع `std::expected<void, E>` خواهد بود.

**چه زمانی از transform استفاده کنیم؟**

زمانی که می‌خواهیم مقدار موفقیت‌آمیز را تغییر دهیم یا آن را به نوع دیگری تبدیل کنیم، بدون اینکه خودمان نتیجه را در یک `expected` جدید قرار دهیم.

### **تفاوت and_then و transform**

این دو تابع از نظر ظاهری شباهت زیادی دارند، اما هدف متفاوتی را دنبال می‌کنند.

فرض کنید تابعی داریم که یک عدد را دریافت می‌کند و دو برابر آن را برمی‌گرداند.

اگر تابع فقط یک `int` برگرداند، از `transform()` استفاده می‌کنیم:

```
auto result = expectedValue.transform(
    [](int value) {
        return value * 2;
    }
);
```

اما اگر تابع خودش یک `std::expected` برگرداند، از `and_then()` استفاده می‌کنیم:

```
auto result = expectedValue.and_then(
    [](int value) {
        return std::expected<int, std::string>{
            value * 2
        };
    }
);
```

جدول زیر تفاوت آن‌ها را نشان می‌دهد:

| ویژگی                | `transform`  | `and_then`         |
| -------------------- | ------------ | ------------------ |
| نوع نتیجه تابع ورودی | مقدار معمولی | `std::expected`    |
| حفظ خطای قبلی        | بله          | با سازگاری نوع خطا |
| کاربرد               | تبدیل مقدار  | زنجیره‌سازی عملیات |
| اجرای تابع در Error  | خیر          | خیر                |

یک قانون ساده برای به خاطر سپردن:

- اگر تابع بعدی یک مقدار معمولی تولید می‌کند، از `transform()` استفاده کنید.
- اگر تابع بعدی خودش ممکن است شکست بخورد و `expected` برمی‌گرداند، از `and_then()` استفاده کنید.

### **استفاده از or_else**

تا اینجا بیشتر درباره زنجیره‌سازی عملیات در وضعیت Success صحبت کردیم.

اما گاهی اوقات می‌خواهیم در صورت شکست عملیات، یک تابع برای مدیریت یا بازیابی خطا اجرا کنیم.

برای این منظور از `or_else()` استفاده می‌شود.

این تابع فقط زمانی اجرا می‌شود که شیء در وضعیت Error قرار داشته باشد.

برای مثال:

```
std::expected<int, std::string> result =
    std::unexpected("Network error");

auto recovered = result.or_else(
    [](const std::string& error) {
        return std::expected<int, std::string>{100};
    }
);
```

در این مثال، چون عملیات اولیه ناموفق بوده است، تابع Lambda اجرا می‌شود و مقدار جایگزین `100` را برمی‌گرداند.

اگر شیء اولیه در وضعیت Success قرار داشت، تابع Lambda اجرا نمی‌شد و همان نتیجه موفقیت‌آمیز حفظ می‌شد.

نکته مهم این است که تابع ارسال‌شده به `or_else()` باید خودش یک `std::expected` برگرداند و نوع مقدار موفقیت‌آمیز آن باید با نوع مقدار موفقیت‌آمیز شیء اولیه یکسان باشد.

نوع خطای نتیجه جدید می‌تواند متفاوت باشد، مشروط بر اینکه از نوع خطای قبلی قابل ساخت باشد.

**چه زمانی از or_else استفاده کنیم؟**

زمانی که می‌خواهیم برای یک خطای مشخص، عملیات جایگزین انجام دهیم، خطا را بازیابی کنیم یا مسئولیت مدیریت آن را به بخش دیگری از برنامه منتقل کنیم.

### **استفاده از transform_error**

گاهی اوقات می‌خواهیم اطلاعات خطا را تغییر دهیم، اما مقدار موفقیت‌آمیز را بدون تغییر نگه داریم.

برای این منظور از `transform_error()` استفاده می‌کنیم.

برای مثال، فرض کنید تابعی داریم که خطاهای خود را به شکل یک `std::string` گزارش می‌کند، اما می‌خواهیم آن‌ها را به یک نوع اختصاصی تبدیل کنیم.

```
enum class ErrorCode {
    InvalidInput,
    NetworkFailure
};

std::expected<int, std::string> result =
    std::unexpected("Invalid input");

auto transformed = result.transform_error(
    [](const std::string& error) {
        return ErrorCode::InvalidInput;
    }
);
```

نوع نتیجه جدید به شکل زیر خواهد بود:

```
std::expected<int, ErrorCode>
```

در این مثال:

- نوع مقدار موفقیت‌آمیز همچنان `int` است.
- نوع خطا از `std::string` به `ErrorCode` تبدیل شده است.
- اگر نتیجه اولیه در وضعیت Success باشد، تابع Lambda اجرا نمی‌شود.

**چه زمانی از transform_error استفاده کنیم؟**

زمانی که می‌خواهیم نوع یا ساختار اطلاعات خطا را تغییر دهیم، بدون اینکه نتیجه موفقیت‌آمیز را دست‌کاری کنیم.

### **مقایسه چهار عملیات Monadic**

برای اینکه تفاوت این چهار تابع کاملاً روشن شود، جدول زیر را در نظر بگیرید:

| تابع              | چه زمانی اجرا می‌شود؟ | نوع بازگشتی تابع ارسالی |
| ----------------- | --------------------- | ----------------------- |
| `and_then`        | Success               | `std::expected`         |
| `transform`       | Success               | مقدار معمولی            |
| `or_else`         | Error                 | `std::expected`         |
| `transform_error` | Error                 | مقدار معمولی            |

می‌توان این چهار تابع را در قالب دو گروه اصلی در نظر گرفت:

- `and_then` و `transform` برای پردازش مقدار موفقیت‌آمیز استفاده می‌شوند.
- `or_else` و `transform_error` برای پردازش وضعیت خطا استفاده می‌شوند.

**نمای کلی جریان عملیات**

**Success**

مقدار T

transform

تبدیل مقدار معمولی

and_then

اجرای عملیات بعدی

**Error**

مقدار E

transform_error

تبدیل نوع خطا

or_else

بازیابی یا مدیریت خطا

نکته مهم درباره این عملیات‌ها آن است که وضعیت داخلی شیء اصلی را تغییر نمی‌دهند؛ بلکه یک شیء `expected` جدید تولید می‌کنند.

همچنین این توابع دارای Overloadهای مختلف برای Value Categoryهای متفاوت هستند؛ بنابراین می‌توانند با اشیای Lvalue، Const Lvalue و Rvalue کار کنند.

## **مدیریت عملیات‌هایی که نتیجه‌ای برنمی‌گردانند**

### **معرفی std::expected**

یکی از قابلیت‌های جالب `std::expected` پشتیبانی از نوع `void` به عنوان `T` است.

شاید در نگاه اول استفاده از `void` در این Template کمی عجیب به نظر برسد؛ زیرا `void` نشان‌دهنده نبود مقدار است.

اما در طراحی APIها، بسیاری از عملیات‌ها نتیجه مشخصی برنمی‌گردانند و فقط باید مشخص کنند که موفق بوده‌اند یا شکست خورده‌اند.

برای مثال:

- ذخیره کردن اطلاعات در فایل
- حذف یک رکورد از Database
- ارسال یک پیام به شبکه
- ایجاد یک پوشه
- برقراری اتصال به یک Server

در چنین شرایطی، نیازی نیست یک مقدار مشخص به عنوان نتیجه موفقیت‌آمیز برگردانیم. فقط می‌خواهیم بدانیم عملیات موفق بوده است یا خیر.

برای همین منظور می‌توانیم از ساختار زیر استفاده کنیم:

```
std::expected<void, Error>
```

این نوع به معنای آن است که:

- در صورت موفقیت، عملیات با موفقیت انجام شده است و مقدار خاصی برای بازگرداندن وجود ندارد.
- در صورت شکست، اطلاعات خطا از نوع `Error` در اختیار فراخواننده قرار می‌گیرد.

برای مثال:

```
#include <expected>
#include <string>

std::expected<void, std::string> saveFile() {
    bool success = true;

    if (!success) {
        return std::unexpected("Failed to save file");
    }

    return {};
}
```

در این مثال، اگر عملیات موفق باشد، با `return {}` یک نتیجه موفقیت‌آمیز از نوع `std::expected<void, std::string>` برگردانده می‌شود.

در صورت شکست نیز اطلاعات خطا به فراخواننده منتقل می‌شود.

### **بررسی نتیجه در expected**

بررسی وضعیت موفقیت و شکست در این نوع دقیقاً مانند نسخه معمولی انجام می‌شود:

```
auto result = saveFile();

if (result) {
    std::cout << "File saved successfully\n";
} else {
    std::cerr << result.error() << '\n';
}
```

اما یک تفاوت مهم وجود دارد: چون مقدار موفقیت‌آمیز از نوع `void` است، نمی‌توان از `operator*` برای دریافت یک مقدار استفاده کرد.

در عوض، می‌توان از `value()` برای بررسی موفقیت استفاده کرد:

```
result.value();
```

اگر شیء در وضعیت Success باشد، این فراخوانی بدون Exception بازمی‌گردد.

اگر شیء در وضعیت Error باشد، یک `std::bad_expected_access<void>` پرتاب می‌شود.

### **استفاده از Monadic Operations در expected**

نسخه `void` نیز از Monadic Operations پشتیبانی می‌کند.

برای مثال:

```
std::expected<void, std::string> saveFile();

std::expected<int, std::string> calculateSize();

auto result = saveFile()
    .and_then(calculateSize);
```

در این مثال، اگر ذخیره فایل موفق باشد، تابع `calculateSize` اجرا می‌شود.

اما اگر ذخیره فایل شکست بخورد، تابع بعدی اجرا نمی‌شود و خطا به نتیجه نهایی منتقل خواهد شد.

همچنین می‌توان از `transform()` استفاده کرد:

```
auto result = saveFile().transform(
    [] {
        return 42;
    }
);
```

در صورت موفقیت عملیات ذخیره‌سازی، Lambda اجرا می‌شود و نتیجه آن به عنوان مقدار موفقیت‌آمیز در `expected` جدید قرار می‌گیرد.

نوع نتیجه:

```
std::expected<int, std::string>
```

این قابلیت برای طراحی Pipelineهایی که در ابتدای مسیر چند عملیات بدون خروجی مشخص دارند، بسیار کاربردی است.

## **تغییر وضعیت و اصلاح مقادیر**

### **استفاده از تابع emplace**

تابع `emplace()` برای ساخت یا جایگزین کردن مقدار موفقیت‌آمیز داخل شیء `expected` استفاده می‌شود.

برای مثال:

```
std::expected<std::string, std::string> result =
    std::unexpected("Previous error");

result.emplace(5, 'A');
```

در این مثال، وضعیت شیء از Error به Success تغییر می‌کند و یک رشته شامل پنج کاراکتر `A` ساخته می‌شود.

تابع `emplace()` آرگومان‌های دریافتی را مستقیماً به Constructor نوع `T` ارسال می‌کند.

این روش به‌خصوص زمانی مفید است که بخواهیم مقدار قبلی را کنار بگذاریم و یک مقدار جدید بسازیم.

نکته مهم این است که `emplace()` مقدار قبلی را جایگزین می‌کند و در صورت بروز Exception هنگام ساخت مقدار جدید، شیء در وضعیت Error باقی می‌ماند.

### **استفاده از تابع swap**

تابع `swap()` برای جابه‌جایی وضعیت و مقادیر دو شیء `expected` استفاده می‌شود.

برای مثال:

```
std::expected<int, std::string> first = 10;

std::expected<int, std::string> second =
    std::unexpected("Error");

first.swap(second);
```

پس از اجرای این عملیات:

- شیء `first` در وضعیت Error قرار می‌گیرد.
- شیء `second` در وضعیت Success قرار می‌گیرد.

در واقع، وضعیت داخلی و مقادیر دو شیء با یکدیگر جابه‌جا می‌شوند.

همچنین می‌توان از تابع غیرعضو `std::swap()` استفاده کرد:

```
std::swap(first, second);
```

البته عملیات Swap دارای محدودیت‌های Type Requirement است و برای نوع‌های مختلف `T` و `E` باید شرایط لازم برقرار باشد.

### **مقداردهی مجدد با operator=**

یکی دیگر از قابلیت‌های مهم `std::expected`، پشتیبانی از Assignment است.

برای مثال:

```
std::expected<int, std::string> result = 10;

result = 20;
```

در این حالت، مقدار موفقیت‌آمیز قبلی با مقدار جدید جایگزین می‌شود.

همچنین می‌توان شیء را به وضعیت Error منتقل کرد:

```
result = std::unexpected("Something went wrong");
```

یا دوباره آن را به وضعیت Success بازگرداند:

```
result = 100;
```

در نتیجه، `expected` مانند یک متغیر معمولی می‌تواند در طول عمر خود بین دو وضعیت Success و Error جابه‌جا شود.

البته امکان انجام این Assignmentها به قابلیت‌های Copy یا Move نوع‌های `T` و `E` وابسته است.

## **بررسی الزامات نوع‌های T و E**

### **محدودیت‌های Template Parameters**

اگرچه `std::expected` یک Template عمومی است، اما هر نوعی را نمی‌توان به عنوان `T` یا `E` به آن ارسال کرد.

به طور کلی، این دو نوع باید Object Type کامل و قابل تخریب (Destructible) باشند.

برخی از محدودیت‌های مهم عبارت‌اند از:

- استفاده از Reference Type به عنوان `T` یا `E` مجاز نیست.
- استفاده از Function Type مجاز نیست.
- استفاده از Array Type مجاز نیست.
- استفاده از `std::unexpected` به عنوان نوع داخلی مجاز نیست.
- استفاده از `std::in_place_t` و `std::unexpect_t` به عنوان `T` مجاز نیست.

برای مثال:

```
std::expected<int&, std::string> result; // Invalid
```

این کد معتبر نیست؛ زیرا `T` نمی‌تواند Reference Type باشد.

همچنین:

```
std::expected<void, std::string> result; // Valid
```

مجاز است؛ زیرا برای `void` یک Partial Specialization اختصاصی وجود دارد.

### **چرا expected از Reference پشتیبانی نمی‌کند؟**

در طراحی `std::expected`، مقدار موفقیت‌آمیز باید در فضای ذخیره‌سازی داخلی خود شیء نگهداری شود.

اما Reference یک شیء مستقل با قابلیت نگهداری مقدار نیست.

بنابراین نمی‌توان مستقیماً از Reference به عنوان نوع `T` استفاده کرد.

اگر بخواهیم یک Reference را به عنوان نتیجه موفقیت‌آمیز منتقل کنیم، می‌توانیم از `std::reference_wrapper` استفاده کنیم:

```
#include <expected>
#include <functional>
#include <string>

int value = 42;

std::expected<
    std::reference_wrapper<int>,
    std::string
> result = std::ref(value);
```

در این حالت، مقدار داخلی یک `std::reference_wrapper<int>` است که به متغیر اصلی اشاره می‌کند.

البته باید توجه داشت که این Wrapper مالک متغیر اصلی نیست و مدیریت Lifetime آن همچنان بر عهده برنامه‌نویس است.

### **الزامات Copy و Move**

یکی از ویژگی‌های مهم `std::expected` این است که قابلیت‌های آن تا حد زیادی به قابلیت‌های نوع‌های داخلی وابسته هستند.

برای مثال:

- Copy Constructor زمانی قابل استفاده است که هر دو نوع `T` و `E` قابلیت Copy Construction داشته باشند.
- Move Constructor به قابلیت Move Construction نوع‌های داخلی وابسته است.
- Copy Assignment و Move Assignment نیز محدودیت‌های مربوط به خود را دارند.

بنابراین، استفاده از یک نوع Move-only به عنوان `T` یا `E` امکان‌پذیر است.

برای مثال:

```
#include <expected>
#include <memory>
#include <string>

std::expected<
    std::unique_ptr<int>,
    std::string
> createValue() {
    return std::make_unique<int>(42);
}
```

در این مثال، `std::unique_ptr` قابلیت Copy ندارد؛ اما می‌توان آن را داخل `std::expected` نگهداری کرد.

البته خود شیء `expected` نیز در این شرایط قابلیت Copy نخواهد داشت.

### **رفتار expected هنگام Move**

هنگام Move کردن یک شیء `expected`، وضعیت Success یا Error شیء مبدأ به طور خودکار تغییر نمی‌کند.

برای مثال:

```
std::expected<std::string, std::string> source = "Hello";

auto destination = std::move(source);
```

پس از این عملیات:

- شیء `destination` مقدار منتقل‌شده را در اختیار دارد.
- شیء `source` همچنان در وضعیت Success قرار دارد.
- مقدار داخلی `source` در وضعیت Moved-from قرار می‌گیرد.

نکته مهم این است که Moved-from بودن مقدار داخلی با وضعیت Error متفاوت است.

به عبارت دیگر، انتقال مقدار از یک شیء `expected` به شیء دیگر، به معنای خالی شدن یا نامعتبر شدن وضعیت Success آن نیست.

البته مقدار دقیق یک شیء Moved-from به قرارداد نوع داخلی آن بستگی دارد.

## **مدیریت Exception و تضمین‌های ایمنی**

### **تفاوت Error و Exception**

یکی از مهم‌ترین نکاتی که هنگام استفاده از `std::expected` باید درک کنیم، تفاوت میان Error و Exception است.

این دو مفهوم یکسان نیستند.

در `std::expected`، وضعیت Error بخشی از مدل داده‌ای شیء است.

یعنی خطا به عنوان یک مقدار معمولی از نوع `E` نگهداری می‌شود و برای انتقال آن نیازی به پرتاب Exception نداریم.

برای مثال:

```
std::expected<int, std::string> result =
    std::unexpected("Invalid input");
```

در این مثال هیچ Exceptionای پرتاب نشده است.

اما در برخی عملیات‌های `std::expected` همچنان امکان وقوع Exception وجود دارد.

برای مثال:

- تابع `value()` در وضعیت Error یک Exception پرتاب می‌کند.
- ساخت مقدار داخلی ممکن است Exception پرتاب کند.
- عملیات Copy یا Move ممکن است Exception پرتاب کند؛ البته به رفتار نوع‌های داخلی وابسته است.
- توابع Monadic ممکن است Exceptionهای پرتاب‌شده توسط Callable را منتشر کنند.

بنابراین، استفاده از `std::expected` به معنای حذف کامل Exception از برنامه نیست.

### **رفتار bad_expected_access**

نوع `std::bad_expected_access` برای گزارش تلاش نامعتبر جهت دریافت مقدار موفقیت‌آمیز با استفاده از `value()` طراحی شده است.

ساختار کلی آن به شکل زیر است:

```
template<class E>
class bad_expected_access;

template<>
class bad_expected_access<void>;
```

نسخه عمومی این کلاس از `std::exception` مشتق می‌شود و اطلاعات خطای اصلی را در خود نگهداری می‌کند.

برای مثال:

```
try {
    int value = result.value();
}
catch (const std::bad_expected_access<std::string>& error) {
    std::cerr << error.error();
}
```

اما در نسخه `void`، خطای داخلی ذخیره نمی‌شود و فقط اطلاعات عمومی Exception در دسترس است.

### **تضمین Never Valueless**

یکی از ویژگی‌های طراحی `std::expected` این است که شیء نباید در یک وضعیت میانی بدون مقدار معتبر قرار بگیرد.

یعنی برخلاف بعضی طراحی‌های ساده مبتنی بر Union، قرار نیست در اثر شکست یک عملیات، شیء نه مقدار موفقیت‌آمیز داشته باشد و نه مقدار خطا.

برای حفظ این ویژگی، Standard Library محدودیت‌هایی روی برخی عملیات‌ها و نوع‌های داخلی اعمال می‌کند.

برای مثال، نوع خطا باید شرایط مربوط به Move Construction بدون پرتاب Exception را رعایت کند.

این موضوع در طراحی داخلی `expected` اهمیت زیادی دارد؛ زیرا در زمان جابه‌جایی وضعیت بین Success و Error باید بتوان وضعیت معتبر شیء را حفظ کرد.

البته تضمین Never Valueless به معنای No-Throw بودن تمام عملیات‌های `expected` نیست.

## **مقایسه expected با سایر روش‌های مدیریت خطا**

### **مقایسه با Exception Handling**

یکی از پرسش‌های مهم این است که چرا باید از `std::expected` استفاده کنیم، در حالی که زبان ++C از Exception Handling پشتیبانی می‌کند؟

برای پاسخ باید به تفاوت ماهیت این دو روش توجه کنیم.

در Exception Handling، خطا از طریق مکانیزم پرتاب و دریافت Exception منتقل می‌شود:

```
int divide(int a, int b) {
    if (b == 0) {
        throw std::runtime_error("Division by zero");
    }

    return a / b;
}
```

اما با `std::expected` می‌توانیم خطا را به عنوان بخشی از Return Type تابع تعریف کنیم:

```
std::expected<int, std::string> divide(
    int a,
    int b
) {
    if (b == 0) {
        return std::unexpected("Division by zero");
    }

    return a / b;
}
```

مقایسه این دو روش:

| ویژگی                     | Exception                     | expected              |
| ------------------------- | ----------------------------- | --------------------- |
| نحوه انتقال خطا           | پرتاب Exception               | بازگرداندن مقدار      |
| نمایش خطا در Return Type  | خیر                           | بله                   |
| نیاز به try/catch         | برای دریافت Exception         | خیر                   |
| امکان نادیده گرفتن خطا    | به دلیل کنترل جریان غیرمستقیم | بله                   |
| هزینه اجرا در مسیر موفقیت | وابسته به پیاده‌سازی          | معمولاً قابل پیش‌بینی |
| مناسب برای                | خطاهای استثنایی و غیرعادی     | خطاهای قابل پیش‌بینی  |

نکته مهم این است که `std::expected` تضمین نمی‌کند هیچ هزینه‌ای برای مدیریت خطا وجود نداشته باشد. هزینه واقعی به نوع‌های داخلی، پیاده‌سازی Standard Library و نوع عملیات بستگی دارد.

**چه زمانی expected انتخاب بهتری است؟**

زمانی که شکست عملیات بخشی از رفتار طبیعی و قابل پیش‌بینی تابع باشد.

برای مثال:

- فایل ممکن است وجود نداشته باشد.
- ورودی کاربر ممکن است معتبر نباشد.
- اتصال شبکه ممکن است برقرار نشود.
- یک جست‌وجو ممکن است نتیجه‌ای پیدا نکند و در عین حال دلیل شکست اهمیت داشته باشد.

**چه زمانی Exception مناسب‌تر است؟**

زمانی که با شرایط غیرعادی و استثنایی مواجه هستیم که نمی‌خواهیم در تمام مسیرهای عادی برنامه به صورت صریح مدیریت شوند.

برای مثال، خطاهای غیرمنتظره ناشی از نقض Invariantهای داخلی برنامه ممکن است همچنان با Exception مدیریت شوند.

### **مقایسه با std::optional**

همان‌طور که قبلاً اشاره کردیم، `std::optional` فقط وجود یا نبود یک مقدار را نمایش می‌دهد.

برای مثال:

```
std::optional<int> findUser(int id);
```

این تابع ممکن است یک عدد برگرداند یا هیچ مقداری نداشته باشد.

اما دلیل نبود مقدار مشخص نیست.

در مقابل:

```
std::expected<int, UserError> findUser(int id);
```

می‌تواند علاوه بر نتیجه، دلیل شکست را نیز منتقل کند.

نکته طراحی مهم این است که همیشه نباید از `std::expected` استفاده کنیم.

اگر نبود مقدار یک وضعیت عادی و مورد انتظار در منطق برنامه است و نیازی به توضیح بیشتر نداریم، `std::optional` ساده‌تر و مناسب‌تر است.

### **مقایسه با std::variant**

نوع `std::variant` نیز برای نگهداری یکی از چند نوع مختلف استفاده می‌شود.

برای مثال:

```
std::variant<int, std::string> result;
```

این شیء می‌تواند یک `int` یا یک `std::string` نگهداری کند.

اما `std::variant` به صورت عمومی برای نمایش چند نوع جایگزین طراحی شده است و مفهومی به نام Success یا Error ندارد.

در مقابل، `std::expected` به صورت اختصاصی برای نمایش نتیجه موفقیت‌آمیز یا اطلاعات خطا طراحی شده است.

بنابراین، اگر مسئله ما دقیقاً مدیریت نتیجه یک عملیات و خطای احتمالی آن باشد، `std::expected` انتخاب معنایی مناسب‌تری است.

### **مقایسه با Result در زبان‌های دیگر**

در برخی زبان‌های برنامه‌نویسی، مفهومی مشابه `std::expected` وجود دارد.

برای مثال، در Rust نوع `Result<T, E>` دقیقاً برای نمایش یک نتیجه موفقیت‌آمیز یا خطا استفاده می‌شود.

همچنین در زبان‌های دیگر ممکن است از نام‌هایی مانند `Either` یا `Result` برای این مفهوم استفاده شود.

از نظر مدل ذهنی، این نوع‌ها شباهت زیادی به `std::expected` دارند.

به‌خصوص Monadic Operations مانند `and_then` و `transform` باعث می‌شوند بتوانیم عملیات‌های مختلف را به شکلی زنجیره‌ای به یکدیگر متصل کنیم.

## **کاربردهای عملی در طراحی نرم‌افزار**

### **مدیریت عملیات File System**

یکی از کاربردهای طبیعی `std::expected`، مدیریت عملیات مربوط به فایل‌ها است.

برای مثال، فرض کنید تابعی داریم که محتوای یک فایل را می‌خواند.

این عملیات ممکن است به دلایل مختلف شکست بخورد:

- فایل وجود نداشته باشد.
- مجوز خواندن فایل وجود نداشته باشد.
- فایل خراب باشد.
- عملیات خواندن با خطای سیستمی مواجه شود.

می‌توانیم Interface تابع را به شکل زیر طراحی کنیم:

```
std::expected<std::string, std::error_code>
readFile(const std::filesystem::path& path);
```

در این طراحی:

- نتیجه موفقیت‌آمیز از نوع `std::string` است.
- نتیجه ناموفق با `std::error_code` نمایش داده می‌شود.

به این ترتیب، مسئولیت تصمیم‌گیری درباره نحوه برخورد با خطا به لایه بالاتر منتقل می‌شود.

### **طراحی API برای Database**

در سیستم‌های Database، بسیاری از عملیات‌ها ممکن است با شکست مواجه شوند.

برای مثال:

```
std::expected<User, DatabaseError>
findUser(int id);
```

در این طراحی، تابع می‌تواند یک User برگرداند یا اطلاعات خطایی مانند موارد زیر را گزارش کند:

- Connection Failure
- Query Failure
- Transaction Failure
- Permission Denied

این روش کمک می‌کند Interface لایه Database به شکل واضحی قرارداد موفقیت و شکست را مشخص کند.

### **استفاده در Network Programming**

در برنامه‌های شبکه‌ای، شکست عملیات یک وضعیت طبیعی است.

برای مثال:

```
std::expected<Response, NetworkError>
sendRequest(const Request& request);
```

در اینجا می‌توان خطاهایی مانند Timeout، Connection Refused یا Protocol Error را به شکل ساختاریافته منتقل کرد.

همچنین می‌توان عملیات شبکه را با عملیات‌های پردازش پاسخ به شکل Monadic به یکدیگر متصل کرد.

### **استفاده در Parser و Compiler**

در طراحی Parserها، Compilerها و ابزارهای پردازش زبان، احتمال نامعتبر بودن ورودی بسیار زیاد است.

برای مثال:

```
std::expected<Expression, ParseError>
parseExpression(std::string_view source);
```

در این طراحی، اگر عبارت معتبر باشد، یک `Expression` بازگردانده می‌شود.

اما اگر Syntax اشتباه باشد، اطلاعاتی مانند محل خطا، نوع خطا و توضیحات مربوط به آن منتقل می‌شوند.

این روش برای ساخت APIهای قابل استفاده مجدد بسیار مناسب است.

### **طراحی Pipeline با expected**

یکی از کاربردهای بسیار مهم Monadic Operations، ساخت Pipelineهای پردازشی است.

فرض کنید می‌خواهیم:

- ورودی را دریافت کنیم.
- آن را به عدد تبدیل کنیم.
- مقدار را اعتبارسنجی کنیم.
- محاسباتی روی آن انجام دهیم.
- نتیجه را به رشته تبدیل کنیم.

هر مرحله ممکن است شکست بخورد.

می‌توانیم هر مرحله را به شکل یک تابع مستقل طراحی کنیم:

```
std::expected<int, Error> parseInput(std::string_view input);

std::expected<int, Error> validateValue(int value);

std::expected<int, Error> calculate(int value);

std::expected<std::string, Error> formatResult(int value);
```

سپس عملیات‌ها را به شکل زیر به یکدیگر متصل کنیم:

```
auto result = parseInput("42")
    .and_then(validateValue)
    .and_then(calculate)
    .and_then(formatResult);
```

در این طراحی:

- اگر تمام مراحل موفق باشند، نتیجه نهایی از نوع `std::string` خواهد بود.
- اگر هر مرحله شکست بخورد، مراحل بعدی اجرا نمی‌شوند.
- اولین خطای ایجادشده به عنوان نتیجه نهایی منتقل می‌شود.

این ساختار باعث می‌شود منطق اصلی Pipeline از جزئیات تکراری مدیریت خطا جدا شود.

## **نکات مهم، محدودیت‌ها و اشتباهات رایج**

### **اشتباه در دسترسی به مقدار بدون بررسی وضعیت**

یکی از رایج‌ترین اشتباهات هنگام استفاده از `std::expected`، دسترسی مستقیم به مقدار داخلی بدون بررسی وضعیت شیء است.

برای مثال:

```
std::expected<int, std::string> result =
    std::unexpected("Invalid input");

int value = *result; // Undefined Behavior
```

این کد اشتباه است؛ زیرا شیء در وضعیت Error قرار دارد.

روش صحیح:

```
if (result) {
    int value = *result;
}
```

یا در صورت تمایل به استفاده از Exception:

```
int value = result.value();
```

توجه کنید که `value()` در صورت Error یک Exception پرتاب می‌کند، در حالی که `operator*` چنین رفتاری ندارد.

### **اشتباه گرفتن مقدار صفر با وضعیت Error**

همان‌طور که قبلاً اشاره کردیم، وضعیت `expected` مستقل از مقدار داخلی آن است.

برای مثال:

```
std::expected<int, std::string> result = 0;
```

این شیء در وضعیت Success قرار دارد.

بنابراین:

```
if (result) {
    // This branch executes
}
```

درست است.

نباید از مقدار داخلی برای تشخیص موفقیت یا شکست عملیات استفاده کنیم.

### **استفاده بیش از حد از std::string برای خطاها**

اگرچه استفاده از `std::string` برای نمایش خطا در مثال‌های ساده مناسب است، اما در پروژه‌های بزرگ‌تر ممکن است مشکلاتی ایجاد کند.

برای مثال، اگر چندین لایه مختلف برنامه از یک تابع استفاده کنند، مقایسه متن خطا برای تشخیص نوع مشکل روش مناسبی نیست.

بهتر است از ساختارهای مشخص مانند `enum class`، `std::error_code` یا Error Typeهای اختصاصی استفاده کنیم.

### **استفاده از expected برای هر نوع خطا**

نباید تصور کنیم که تمام توابع برنامه باید `std::expected` برگردانند.

برای مثال، یک تابع ساده ریاضی که تحت قرارداد خود همیشه موفق است، نیازی به `expected` ندارد.

همچنین برای یک تابع جست‌وجو که فقط ممکن است نتیجه‌ای پیدا نکند، شاید `std::optional` انتخاب ساده‌تر و دقیق‌تری باشد.

استفاده بی‌رویه از `expected` می‌تواند باعث پیچیده‌تر شدن Interfaceها و افزایش کدهای غیرضروری شود.

### **فراموش کردن Exceptionهای احتمالی**

یکی دیگر از اشتباهات این است که تصور کنیم با استفاده از `std::expected` دیگر هیچ Exceptionای در برنامه رخ نمی‌دهد.

برای مثال:

```
std::expected<int, std::string> result = 10;

auto transformed = result.transform(
    [](int value) {
        return std::vector<int>(value);
    }
);
```

ساخت `std::vector` ممکن است Exception پرتاب کند.

عملیات `transform()` این Exception را به یک مقدار Error تبدیل نمی‌کند؛ بلکه آن را منتشر می‌کند.

بنابراین باید مشخص کنیم کدام خطاها قرار است با `expected` مدیریت شوند و کدام خطاها همچنان از طریق Exception Handling مدیریت خواهند شد.

### **توجه به نوع بازگشتی Monadic Operations**

یکی از اشتباهات رایج هنگام استفاده از `and_then()` و `transform()`، اشتباه گرفتن نوع بازگشتی تابع ارسالی است.

برای مثال:

```
auto result = expectedValue.and_then(
    [](int value) {
        return value * 2;
    }
);
```

این کد معتبر نیست؛ زیرا `and_then()` انتظار دارد تابع ارسالی یک `std::expected` برگرداند.

در این شرایط باید از `transform()` استفاده کنیم:

```
auto result = expectedValue.transform(
    [](int value) {
        return value * 2;
    }
);
```

برعکس، اگر تابع ما خودش `expected` برمی‌گرداند، استفاده از `transform()` ممکن است باعث ایجاد یک ساختار تو در تو مانند `std::expected<std::expected<T, E>, E>` شود.

برای جلوگیری از این مشکل باید نوع بازگشتی تابع را در انتخاب عملیات در نظر بگیریم.

### **توجه به Lifetime در expected**

نوع `std::expected` مالک مقدار داخلی خود است؛ اما این موضوع به معنای مالکیت تمام منابعی نیست که مقدار داخلی به آن‌ها اشاره می‌کند.

برای مثال:

```
std::expected<std::string_view, std::string>
getText() {
    std::string local = "Hello";

    return local;
}
```

این کد یک مشکل جدی دارد.

شیء `std::string_view` فقط به حافظه رشته اشاره می‌کند و مالک آن نیست. پس از پایان تابع، متغیر `local` از بین می‌رود و View بازگردانده‌شده Dangling خواهد بود.

بنابراین، استفاده از `expected` هیچ تغییری در قواعد معمول Ownership و Lifetime زبان ایجاد نمی‌کند.

### **توجه به Thread Safety**

خود `std::expected` به صورت خودکار یک نوع Thread-safe محسوب نمی‌شود.

اگر چند Thread به یک شیء مشترک دسترسی داشته باشند و حداقل یکی از آن‌ها وضعیت یا مقدار داخلی را تغییر دهد، باید Synchronization مناسب در نظر گرفته شود.

برای مثال، استفاده از Mutex یا سایر مکانیزم‌های Synchronization ممکن است ضروری باشد.

البته اگر هر Thread یک شیء مستقل از `expected` داشته باشد، محدودیت خاصی از طرف خود این Wrapper برای استفاده هم‌زمان وجود ندارد؛ شرایط Thread Safety به نوع‌های داخلی و منابع مشترک نیز وابسته است.

### **محدودیت در استفاده از error_or و value_or**

توابع `value_or()` و `error_or()` برای فراهم کردن مقدار جایگزین طراحی شده‌اند.

اما نباید فراموش کنیم که آرگومان جایگزین این توابع در زمان فراخوانی عبارت، ارزیابی می‌شود.

برای مثال:

```
auto value = result.value_or(expensiveCalculation());
```

تابع `expensiveCalculation()` حتی اگر `result` در وضعیت Success باشد، اجرا خواهد شد.

بنابراین اگر تولید مقدار پیش‌فرض هزینه‌بر است، بهتر است از شرط یا Monadic Operations متناسب با نیاز استفاده کنیم.

همچنین این توابع برای دسترسی به مقدار واقعی یا خطا به شکل Reference طراحی نشده‌اند و مقدار را به صورت Value برمی‌گردانند.

### **محدودیت در نمایش چند نوع خطا**

در `std::expected<T, E>` تنها یک نوع خطا به عنوان `E` تعریف می‌شود.

اگر برنامه چندین نوع خطای متفاوت داشته باشد، باید آن‌ها را در یک Error Type مشترک سازمان‌دهی کنیم.

برای مثال:

```
using Result = std::expected<int, std::variant<
    FileError,
    NetworkError,
    DatabaseError
>>;
```

در این طراحی، هر سه نوع خطا در قالب یک `std::variant` نگهداری می‌شوند.

این روش به ما اجازه می‌دهد چندین نوع خطای مستقل را در یک Interface واحد منتقل کنیم.

البته برای انتخاب این طراحی باید پیچیدگی و نیاز واقعی پروژه را در نظر گرفت.

## **بررسی پیاده‌سازی و کارایی**

### **آیا expected از Dynamic Allocation استفاده می‌کند؟**

یکی از نکات مهم در طراحی `std::expected` این است که مقدار موفقیت‌آمیز یا مقدار خطا در فضای ذخیره‌سازی داخلی خود شیء نگهداری می‌شود.

به عبارت دیگر، `std::expected` مانند یک Smart Pointer نیست که برای نگهداری مقدار داخلی الزاماً حافظه‌ای را از Heap دریافت کند.

مدل مفهومی آن شبیه یک Discriminated Union است:

- یک فضای ذخیره‌سازی برای نگهداری مقدار `T` یا `E`
- یک وضعیت داخلی برای مشخص کردن نوع مقدار فعال

بنابراین خود Wrapper برای نگهداری مقدار داخلی به Dynamic Allocation نیاز ندارد.

البته این موضوع به معنای آن نیست که نوع‌های داخلی آن نمی‌توانند از Heap استفاده کنند.

برای مثال:

```
std::expected<std::string, std::string> result = "Hello";
```

خود `expected` الزاماً حافظه‌ای از Heap دریافت نمی‌کند؛ اما رفتار حافظه‌ای `std::string` مستقل از Wrapper است.

### **آیا expected از Union استفاده می‌کند؟**

از نظر مدل مفهومی، `std::expected` مانند یک Discriminated Union عمل می‌کند.

اما Standard صرفاً رفتار و قرارداد عمومی این نوع را مشخص می‌کند و پیاده‌سازی داخلی آن را به شکل یک Union خاص یا ساختار حافظه‌ای مشخصی محدود نمی‌کند.

بنابراین نباید درباره Layout دقیق حافظه یا اندازه نهایی شیء فرض ثابتی داشته باشیم.

اندازه و Alignment آن به نوع‌های داخلی و پیاده‌سازی Standard Library وابسته است.

### **سربار حافظه expected**

برای نگهداری وضعیت داخلی، پیاده‌سازی باید بتواند مشخص کند که کدام یک از دو مقدار `T` یا `E` فعال است.

بنابراین ممکن است مقداری سربار برای نگهداری Discriminator وجود داشته باشد.

اما مقدار دقیق این سربار در Standard تضمین نشده است.

همچنین اگر نوع‌های `T` و `E` اندازه‌های بسیار متفاوتی داشته باشند، فضای ذخیره‌سازی مورد نیاز معمولاً تحت تأثیر نوع بزرگ‌تر قرار می‌گیرد.

به همین دلیل، برای بررسی دقیق کارایی باید اندازه واقعی نوع را روی Compiler و Standard Library هدف اندازه‌گیری کنیم.

### **هزینه اجرای expected در مقایسه با Exception**

یکی از دلایلی که بسیاری از توسعه‌دهندگان به `std::expected` علاقه دارند، قابل پیش‌بینی بودن مسیر کنترل برنامه است.

در روش Exception، انتقال خطا از طریق مکانیزم Exception Handling انجام می‌شود.

اما در `expected`، وضعیت خطا بخشی از مقدار بازگشتی تابع است و برنامه می‌تواند آن را به صورت مستقیم بررسی کند.

این تفاوت در سیستم‌هایی که شکست عملیات بخشی از جریان عادی برنامه است، اهمیت زیادی دارد.

با این حال، نباید صرفاً بر اساس نوع مدیریت خطا نتیجه بگیریم که `expected` همیشه سریع‌تر از Exception است.

عملکرد واقعی به مواردی مانند موارد زیر وابسته است:

- نوع داده‌های داخلی
- تعداد عملیات‌های Copy و Move
- پیچیدگی Error Type
- تعداد بررسی‌های وضعیت
- نحوه استفاده از Monadic Operations
- بهینه‌سازی‌های Compiler
- پیاده‌سازی Standard Library

بنابراین، انتخاب بین این دو روش باید بر اساس طراحی نرم‌افزار و اندازه‌گیری عملکرد واقعی انجام شود.

## **پشتیبانی کامپایلر و Feature Test Macro**

### **استاندارد مورد نیاز**

نوع `std::expected` در استاندارد ++C23 به کتابخانه استاندارد اضافه شده است.

برای استفاده از آن باید Compiler و Standard Library هر دو از این قابلیت پشتیبانی کنند.

نکته مهم این است که پشتیبانی از یک Standard Version در Compiler الزاماً به معنای پیاده‌سازی کامل تمام قابلیت‌های آن در Standard Library همراه آن نیست.

بنابراین، باید نسخه Compiler و کتابخانه استاندارد مورد استفاده را بررسی کنیم.

### **بررسی Feature Test Macro**

برای بررسی پشتیبانی از `std::expected` می‌توانیم از Feature Test Macro زیر استفاده کنیم:

```
#include <expected>
#include <version>

#if defined(__cpp_lib_expected) && __cpp_lib_expected >= 202202L

    // std::expected is available

#endif
```

مقدار اولیه این Macro برای قابلیت اصلی `std::expected` برابر با `202202L` است.

اما قابلیت‌های Monadic Operations در نسخه نهایی ++C23 با مقدار `202211L` مشخص می‌شوند.

برای بررسی آن‌ها می‌توانیم بنویسیم:

```
#include <expected>
#include <version>

#if defined(__cpp_lib_expected) && __cpp_lib_expected >= 202211L

    // Monadic operations are available

#endif
```

این روش برای کتابخانه‌هایی که ممکن است فقط بخشی از قابلیت‌های مربوط به `expected` را پیاده‌سازی کرده باشند مفید است.

### **کامپایل یک برنامه با C++23**

برای کامپایل برنامه با GCC یا Clang می‌توان از گزینه زیر استفاده کرد:

```
g++ -std=c++23 main.cpp -o main
```

یا:

```
clang++ -std=c++23 main.cpp -o main
```

در Microsoft Visual C++ نیز می‌توان استاندارد زبان را روی `/std:c++latest` یا گزینه استاندارد مناسب نسخه مورد استفاده تنظیم کرد.

البته گزینه کامپایل به تنهایی تضمین‌کننده پشتیبانی کامل از `std::expected` نیست و باید کتابخانه استاندارد نیز قابلیت مورد نظر را پیاده‌سازی کرده باشد.

## **یک مثال کامل و کاربردی**

برای جمع‌بندی مطالب، یک مثال نسبتاً واقعی را بررسی می‌کنیم.

فرض کنید برنامه‌ای داریم که اطلاعات یک کاربر را از ورودی دریافت می‌کند، شناسه او را به عدد تبدیل می‌کند، آن را اعتبارسنجی می‌کند و در نهایت اطلاعات کاربر را دریافت می‌کند.

در این طراحی، هر مرحله می‌تواند شکست بخورد.

ابتدا نوع خطای مشترک را تعریف می‌کنیم:

```
#include <expected>
#include <iostream>
#include <string>
#include <string_view>
#include <charconv>

enum class UserError {
    EmptyInput,
    InvalidNumber,
    InvalidId,
    UserNotFound
};
```

سپس تابع تبدیل رشته به عدد را پیاده‌سازی می‌کنیم:

```
std::expected<int, UserError> parseId(
    std::string_view text
) {
    if (text.empty()) {
        return std::unexpected(UserError::EmptyInput);
    }

    int id{};

    auto [ptr, ec] = std::from_chars(
        text.data(),
        text.data() + text.size(),
        id
    );

    if (ec != std::errc{} || ptr != text.data() + text.size()) {
        return std::unexpected(UserError::InvalidNumber);
    }

    return id;
}
```

در این تابع از `std::from_chars` استفاده شده است تا تبدیل رشته به عدد بدون نیاز به Exception انجام شود.

سپس تابع اعتبارسنجی شناسه را تعریف می‌کنیم:

```
std::expected<int, UserError> validateId(int id) {
    if (id <= 0) {
        return std::unexpected(UserError::InvalidId);
    }

    return id;
}
```

اکنون یک ساختار برای اطلاعات کاربر تعریف می‌کنیم:

```
struct User {
    int id;
    std::string name;
};
```

و تابع دریافت اطلاعات کاربر را پیاده‌سازی می‌کنیم:

```
std::expected<User, UserError> findUser(int id) {
    if (id != 10) {
        return std::unexpected(UserError::UserNotFound);
    }

    return User{
        10,
        "Ali"
    };
}
```

در نهایت می‌توانیم تمام عملیات‌ها را با استفاده از `and_then()` به یکدیگر متصل کنیم:

```
int main() {
    std::string input = "10";

    auto result = parseId(input)
        .and_then(validateId)
        .and_then(findUser);

    if (result) {
        std::cout << "User ID: " << result->id << '\n';
        std::cout << "User Name: " << result->name << '\n';
    } else {
        switch (result.error()) {
            case UserError::EmptyInput:
                std::cerr << "Input is empty\n";
                break;

            case UserError::InvalidNumber:
                std::cerr << "Invalid number\n";
                break;

            case UserError::InvalidId:
                std::cerr << "Invalid user ID\n";
                break;

            case UserError::UserNotFound:
                std::cerr << "User not found\n";
                break;
        }
    }
}
```

این مثال چند ویژگی مهم `std::expected` را به شکل عملی نشان می‌دهد:

- هر تابع مسئولیت مشخص و مستقلی دارد.
- خطاها به شکل Type-safe منتقل می‌شوند.
- هر مرحله می‌تواند عملیات بعدی را متوقف کند.
- نیازی به بررسی مکرر وضعیت نتیجه بعد از هر تابع نیست.
- فراخواننده در نهایت یک نتیجه واحد دریافت می‌کند.
- منطق مدیریت خطا از منطق اصلی عملیات جدا شده است.

نکته مهم در این طراحی آن است که نوع خطا در تمام مراحل یکسان انتخاب شده است. به همین دلیل می‌توانیم از `and_then()` به سادگی استفاده کنیم.

اگر نوع خطا در مراحل مختلف متفاوت باشد، باید تبدیل نوع خطا را به شکل مناسب انجام دهیم.

## **نکات تکمیلی طراحی**

### **مقایسه اشیاء expected**

نوع `std::expected` از عملگر مقایسه `operator==` پشتیبانی می‌کند.

اگر دو شیء در وضعیت Success باشند، مقدارهای موفقیت‌آمیز آن‌ها مقایسه می‌شوند.

اگر هر دو در وضعیت Error باشند، مقدارهای خطای آن‌ها مقایسه می‌شوند.

اما اگر یکی در وضعیت Success و دیگری در وضعیت Error باشد، نتیجه مقایسه `false` خواهد بود.

برای مثال:

```
std::expected<int, std::string> first = 10;
std::expected<int, std::string> second = 10;

std::expected<int, std::string> third =
    std::unexpected("Error");

std::cout << (first == second); // true
std::cout << (first == third);  // false
```

البته برای استفاده از مقایسه، نوع‌های داخلی باید قابلیت مقایسه مورد نیاز را داشته باشند.

### **آیا expected تابع reset دارد؟**

خیر. برخلاف `std::optional`، نوع `std::expected` تابع `reset()` ندارد.

دلیل آن این است که `std::expected` برخلاف `std::optional` وضعیت خالی ندارد.

اگر بخواهیم مقدار موفقیت‌آمیز را باطل کنیم، باید شیء را به یک وضعیت Error منتقل کنیم:

```
std::expected<int, std::string> result = 42;

result = std::unexpected("Value is no longer available");
```

به این ترتیب، شیء همچنان یکی از دو وضعیت معتبر خود را حفظ می‌کند.

### **آیا expected برای مدیریت خطاهای چندمرحله‌ای مناسب است؟**

بله، یکی از مهم‌ترین مزایای این نوع دقیقاً همین موضوع است.

به کمک `and_then()`، `transform()` و سایر Monadic Operations می‌توانیم عملیات‌های مستقل را بدون تکرار شرط‌های بررسی خطا به یکدیگر متصل کنیم.

البته نباید از این قابلیت برای ساخت زنجیره‌های بیش از حد پیچیده استفاده کنیم.

اگر یک Pipeline طولانی شود و خوانایی آن کاهش پیدا کند، شکستن آن به چند تابع مستقل می‌تواند انتخاب بهتری باشد.

## **جمع‌بندی**

نوع `std::expected` یکی از قابلیت‌های ارزشمند کتابخانه استاندارد ++C23 برای طراحی APIهای مدرن و مدیریت صریح خطاها است.

این نوع به ما اجازه می‌دهد نتیجه موفقیت‌آمیز و اطلاعات خطا را در یک ساختار Type-safe نگهداری کنیم.

مهم‌ترین نکاتی که باید از این قابلیت به خاطر داشته باشیم:

- `std::expected<T, E>` همیشه یا مقدار `T` را نگهداری می‌کند یا خطای `E` را.
- `std::unexpected` برای ساخت و انتقال وضعیت Error استفاده می‌شود.
- `std::unexpect` و `std::in_place` امکان ساخت مستقیم مقادیر داخلی را فراهم می‌کنند.
- `has_value()` و `operator bool` وضعیت موفقیت را مشخص می‌کنند.
- `operator*` و `operator->` برای دسترسی به مقدار موفقیت‌آمیز هستند و در وضعیت Error رفتار Undefined Behavior دارند.
- `value()` در صورت نبود مقدار، Exception پرتاب می‌کند.
- `error()` اطلاعات خطای ذخیره‌شده را در اختیار ما قرار می‌دهد.
- `value_or()` و `error_or()` امکان استفاده از مقادیر جایگزین را فراهم می‌کنند.
- `std::expected<void, E>` برای عملیاتی مناسب است که نتیجه مشخصی برنمی‌گردانند.
- Monadic Operations امکان زنجیره‌سازی عملیات و مدیریت خطا را فراهم می‌کنند.
- `std::expected` جایگزین کامل Exception Handling نیست و باید متناسب با ماهیت خطا از آن استفاده کرد.

**پیشنهاد طراحی:** در پروژه‌های مدرن ++C، استفاده از `std::expected` برای خطاهای قابل پیش‌بینی و بخشی از قرارداد توابع، می‌تواند باعث شفاف‌تر شدن Interfaceها، کاهش وابستگی به Exception Handling و جداسازی بهتر منطق عملیات از منطق مدیریت خطا شود.

## **منابع و مراجع**

برای مطالعه عمیق‌تر و بررسی جزئیات استاندارد، منابع زیر پیشنهاد می‌شوند:

- [cppreference – std::expected](https://en.cppreference.com/w/cpp/utility/expected?utm_source=chatgpt.com) — مرجع توابع، Constructorها، محدودیت‌ها و رفتارهای این نوع.
- [P0323R12 – std::expected](https://www.open-std.org/JTC1/SC22/WG21/docs/papers/2022/p0323r12.html?utm_source=chatgpt.com) — پیشنهاد اصلی استانداردسازی `std::expected`.
- [P2505R5 – Monadic Functions for std::expected](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2022/p2505r5.html?utm_source=chatgpt.com) — جزئیات طراحی Monadic Operations.
- [P2549R1 – std::unexpected should have error() as member accessor](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2022/p2549r1.html?utm_source=chatgpt.com) — دلیل استفاده از `error()` در `std::unexpected`.
- [C++23 – New Library Features](https://en.cppreference.com/w/cpp/23?utm_source=chatgpt.com) — مروری بر قابلیت‌های جدید کتابخانه استاندارد در ++C23.

[image](https://www.google.com/s2/favicons?domain=https://www.cppreference.com\&sz=32)

cppreference.com+3

**نتیجه نهایی:** اگر بخواهیم مفهوم `std::expected` را در یک جمله خلاصه کنیم:

`std::expected<T, E>` به ما اجازه می‌دهد به جای اینکه شکست یک عملیات را از طریق یک مکانیزم جانبی مانند Exception یا Sentinel Value گزارش کنیم، موفقیت یا شکست آن را به عنوان بخشی از نوع بازگشتی تابع تعریف کنیم.




---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>