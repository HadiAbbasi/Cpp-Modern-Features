<div align="center">

[🇺🇸 English](../../en/cpp26/structured-bindings-improvements.md) | [🇮🇷 فارسی](./structured-bindings-improvements.md)

</div>

---

# **بهبودهای Structured Bindings در ++C26**

## **مقدمه**

قابلیت **Structured Bindings** در ++C17 معرفی شد و امکان تجزیه یک object به اجزای تشکیل‌دهنده آن را فراهم کرد. این قابلیت به‌خصوص هنگام کار با `std::tuple`، `std::pair`، آرایه‌ها و `aggregate types` باعث خواناتر شدن کد می‌شود.

برای مثال، پیش از ++C17 معمولاً برای دسترسی به اجزای یک `std::pair` از `first` و `second` استفاده می‌کردیم:

```cpp
std::pair<int, std::string> getUser();

auto user = getUser();

int id = user.first;
std::string name = user.second;
```

اما از ++C17 می‌توانیم مستقیماً اجزای object را استخراج کنیم:

```cpp
auto [id, name] = getUser();
```

با وجود کاربرد گسترده این قابلیت، محدودیت‌هایی در طراحی اولیه آن وجود داشت. برای مثال:

- امکان استفاده مستقیم از Structured Bindings در شرط `if` وجود نداشت.
- نمی‌توانستیم تعداد نامشخصی از اجزای یک object را با استفاده از یک `pack` استخراج کنیم.
- امکان تعریف attribute برای هر binding به‌صورت مستقل وجود نداشت.
- استفاده از `constexpr` برای Structured Bindings مجاز نبود.

استاندارد ++C26 چندین بهبود مهم برای رفع این محدودیت‌ها معرفی می‌کند.

مهم‌ترین پیشنهادهای مرتبط با این تغییرات عبارت‌اند از:

| Proposal | موضوع                                                               |
| -------- | ------------------------------------------------------------------- |
| P0963R3  | Structured Binding Declaration as a Condition                       |
| P1061R10 | Structured Bindings Can Introduce a Pack                            |
| P0609R3  | Attributes for Structured Bindings                                  |
| P2686R5  | Constexpr Structured Bindings and References to Constexpr Variables |

در ادامه، هرکدام از این قابلیت‌ها را از نظر طراحی زبان، semantics و کاربردهای عملی بررسی می‌کنیم.

## **بهبود اول: استفاده از Structured Bindings در شرط‌ها**

### **محدودیت در نسخه‌های قبلی ++C**

پیش از ++C26، امکان استفاده از Structured Binding Declaration به‌عنوان condition در دستورهای `if`، `while` و `switch` وجود نداشت.

برای مثال، فرض کنید تابعی داریم که یک `std::pair` برمی‌گرداند:

```cpp
std::pair<int, bool> findUser();

auto [id, found] = findUser();

if (found) {
    // User was found
}
```

مشکل این روش آن است که متغیرهای `id` و `found` خارج از محدوده شرط نیز در دسترس هستند؛ درحالی‌که ممکن است فقط در داخل شرط به آن‌ها نیاز داشته باشیم.

راهکار دیگر استفاده از initializer در شرط `if` است که از ++C17 در دسترس قرار گرفت:

```cpp
if (auto result = findUser(); result.second) {
    auto [id, found] = result;

    // Use id and found
}
```

این روش scope متغیر `result` را محدود می‌کند، اما همچنان باید ابتدا object را دریافت کنیم و سپس آن را تجزیه کنیم.

### **قابلیت جدید در ++C26**

پیشنهاد P0963R3 این محدودیت را برطرف می‌کند.

از ++C26 می‌توانیم مستقیماً Structured Binding Declaration را به‌عنوان condition استفاده کنیم:

```cpp
if (auto [id, found] = findUser()) {
    // Use id and found
}
```

در این مثال، دیگر نیازی به تعریف متغیر واسط `result` نداریم.

اما نکته مهم‌تر این است که شرط `if` دیگر الزاماً بر اساس یکی از bindingها تعیین نمی‌شود.

در واقع، شرط بر اساس **object اصلی قبل از decomposition** ارزیابی می‌شود.

### **نحوه تعیین نتیجه شرط**

برای درک بهتر این موضوع، فرض کنید ساختار زیر را داریم:

```cpp
struct SearchResult {
    int id;
    bool found;

    explicit operator bool() const noexcept {
        return found;
    }
};
```

تابع زیر یک object از این نوع برمی‌گرداند:

```cpp
SearchResult searchUser() {
    return {42, true};
}
```

اکنون می‌توانیم بنویسیم:

```cpp
if (auto [id, found] = searchUser()) {
    std::cout << "User ID: " << id << '\n';
}
```

در این مثال چه اتفاقی می‌افتد؟

1. ابتدا تابع `searchUser()` اجرا می‌شود.
2. object حاصل به‌عنوان underlying entity مربوط به Structured Binding نگهداری می‌شود.
3. مقدار boolean آن object با استفاده از contextual conversion to `bool` بررسی می‌شود.
4. اجزای object به bindingهای `id` و `found` متصل می‌شوند.
5. در صورت true بودن condition، بدنه `if` اجرا می‌شود.

بنابراین، شرط بر اساس `operator bool()` تعریف‌شده برای `SearchResult` تعیین می‌شود، نه بر اساس مقدار `found`.

این موضوع اهمیت زیادی دارد؛ زیرا ممکن است تصمیم‌گیری درباره موفقیت یک عملیات به اطلاعاتی وابسته باشد که در اجزای استخراج‌شده وجود ندارند.

برای مثال، یک الگوریتم ممکن است وضعیت موفقیت خود را از قبل محاسبه کرده و در object نهایی ذخیره کرده باشد. در چنین شرایطی، بررسی مجدد اجزا برای تعیین موفقیت عملیات غیرضروری خواهد بود.

### **تفاوت condition با decomposition**

یکی از نکات مهم طراحی P0963R3 این است که decomposition به‌صورت شرطی انجام نمی‌شود.

برای مثال، کد زیر را در نظر بگیرید:

```cpp
std::optional<int> getValue();

if (auto [value] = getValue()) {
    // Use value
}
```

نباید تصور کنیم که اگر `optional` خالی باشد، decomposition انجام نمی‌شود.

Structured Binding همچنان باید مطابق قواعد decomposition انجام شود و object اصلی نیز پیش از بررسی condition مقداردهی می‌شود.

در نتیجه، این قابلیت به معنی اضافه شدن قابلیت `conditionally destructurable` به انواعی مانند `std::optional` نیست.

به بیان دیگر، اگر نوعی فقط در صورت معتبر بودن بتواند اجزای خود را استخراج کند، Structured Bindings در ++C26 به‌تنهایی این رفتار را ایجاد نمی‌کند.

برای چنین سناریوهایی باید از قابلیت‌ها و الگوهای مناسب دیگری مانند Pattern Matching استفاده کرد.

### **بررسی ترتیب اجرای عملیات**

نکته مهم دیگر ترتیب اجرای condition و decomposition است.

در طراحی نهایی این proposal، ابتدا object اصلی ساخته می‌شود، سپس condition آن ارزیابی می‌شود و پس از آن bindingها مقداردهی می‌شوند.

این تصمیم برای جلوگیری از مشکلاتی مانند استفاده از objectهای move-from شده اهمیت دارد.

برای مثال، فرض کنید تابعی یک object شامل دو iterator برمی‌گرداند و تبدیل آن به `bool` وضعیت معتبر بودن range را مشخص می‌کند.

```cpp
struct RangeResult {
    std::unique_ptr<int> first;
    std::unique_ptr<int> last;

    explicit operator bool() const noexcept {
        return first != nullptr && last != nullptr;
    }
};
```

اگر decomposition قبل از بررسی condition انجام می‌شد، ممکن بود عملیات انتقال روی اجزای object باعث تغییر وضعیت object اصلی شود و بررسی condition دیگر نتیجه مورد انتظار را نداشته باشد.

به همین دلیل، ترتیب عملیات در P0963R3 اهمیت ویژه‌ای دارد.

### **مدیریت scope و lifetime**

از نظر scope، رفتار این قابلیت مشابه سایر declarationهای مورد استفاده در condition است.

متغیرهای استخراج‌شده در محدوده مربوط به selection statement در دسترس هستند.

برای مثال:

```cpp
if (auto [id, found] = findUser()) {
    std::cout << id;
} else {
    std::cout << "Not found";
}

// id and found are no longer accessible here
```

در این مثال، `id` و `found` هم در بخش `if` و هم در بخش `else` در محدوده قابل دسترسی هستند، اما پس از پایان selection statement از scope خارج می‌شوند.

از نظر lifetime نیز underlying entity تا پایان محدوده مربوط به selection statement زنده می‌ماند.

بنابراین، اگر initializer یک temporary ایجاد کند، lifetime آن با قواعد lifetime مربوط به Structured Binding و condition مدیریت می‌شود.

### **استفاده در switch**

این قابلیت فقط محدود به `if` نیست و در `switch` نیز قابل استفاده است.

```cpp
struct Command {
    int type;
    int value;

    explicit operator int() const noexcept {
        return type;
    }
};

Command getCommand();

switch (auto [type, value] = getCommand()) {
    case 1:
        std::cout << value;
        break;

    case 2:
        std::cout << "Another command";
        break;
}
```

در این مثال، مقدار مورد استفاده برای انتخاب `case` از underlying entity به دست می‌آید.

توجه کنید که برای `switch`، تبدیل باید مطابق قواعد integral یا enumeration conversion مربوط به switch معتبر باشد. صرف داشتن `operator bool()` برای استفاده در switch کافی نیست.

### **استفاده در while و for**

Structured Binding Declaration به‌عنوان condition در `while` و `for` نیز قابل استفاده است.

```cpp
while (auto [value, valid] = readNext()) {
    process(value);
}
```

در این مثال، شرط از تبدیل boolean مربوط به object اصلی تعیین می‌شود، نه از متغیر `valid`.

همچنین در `for` می‌توانیم از این قابلیت در condition استفاده کنیم:

```cpp
for (; auto [value, valid] = readNext();) {
    process(value);
}
```

این قابلیت به‌خصوص برای APIهایی که در هر مرحله یک result object برمی‌گردانند مفید است.

### **محدودیت‌ها و نکات مهم**

- decomposition همچنان باید برای نوع موردنظر معتبر باشد.
- condition بر اساس underlying entity بررسی می‌شود، نه bindingهای استخراج‌شده.
- تبدیل به `bool` باید با قواعد contextual conversion معتبر باشد.
- در `switch` باید قواعد تبدیل مخصوص switch رعایت شوند.
- این قابلیت جایگزین Pattern Matching نیست.
- استفاده از این syntax زمانی مناسب است که خود object اصلی بتواند موفقیت یا وضعیت عملیات را مشخص کند.

## **بهبود دوم: معرفی Structured Binding Packs**

### **محدودیت در نسخه‌های قبلی ++C**

یکی از مهم‌ترین محدودیت‌های Structured Bindings پیش از ++C26 این بود که تعداد bindingها باید به‌صورت صریح مشخص می‌شد.

برای مثال:

```cpp
auto tuple = std::tuple{10, 20, 30};

auto [first, second, third] = tuple;
```

اگر تعداد اجزای tuple در زمان نوشتن کد مشخص نباشد، دیگر نمی‌توانیم مستقیماً از Structured Bindings استفاده کنیم.

فرض کنید یک function template داریم که باید مجموع تمام اجزای یک tuple را محاسبه کند.

در نسخه‌های قبلی ++C، معمولاً از `std::apply`، `std::index_sequence` یا ترکیبی از template metaprogramming استفاده می‌کردیم.

برای مثال:

```cpp
#include <tuple>
#include <utility>

template <typename Tuple, std::size_t... Is>
constexpr auto sumImpl(
    const Tuple& tuple,
    std::index_sequence<Is...>)
{
    return (std::get<Is>(tuple) + ...);
}

template <typename Tuple>
constexpr auto sum(const Tuple& tuple) {
    return sumImpl(
        tuple,
        std::make_index_sequence<
            std::tuple_size_v<Tuple>
        >{}
    );
}
```

این روش کاملاً معتبر است، اما برای بسیاری از عملیات ساده، مقدار قابل‌توجهی boilerplate code ایجاد می‌کند.

### **قابلیت جدید در ++C26**

پیشنهاد P1061R10 امکان معرفی یک `pack` در فهرست Structured Bindings را فراهم می‌کند.

به این ترتیب، به‌جای مشخص کردن تمام bindingها می‌توانیم از `...` استفاده کنیم.

```cpp
auto tuple = std::tuple{10, 20, 30};

auto [...elements] = tuple;
```

در این مثال، `elements` یک Structured Binding Pack است که سه جزء tuple را در خود جای می‌دهد.

این قابلیت امکان استفاده مستقیم از اجزای tuple در عملیات مبتنی بر parameter pack را فراهم می‌کند.

### **نحوه تعریف Pack**

فرض کنید tuple زیر را داریم:

```cpp
std::tuple<int, double, std::string> data{
    10,
    3.14,
    "Hello"
};
```

اکنون چند حالت مختلف برای decomposition وجود دارد:

```cpp
auto [...elements] = data;
```

در این حالت، تمام اجزا در pack به نام `elements` قرار می‌گیرند.

حالت دیگر:

```cpp
auto [first, ...rest] = data;
```

در این حالت:

- `first` به جزء اول متصل می‌شود.
- `rest` شامل تمام اجزای باقی‌مانده است.

همچنین می‌توانیم pack را در وسط فهرست bindingها قرار دهیم:

```cpp
auto [first, ...middle, last] = data;
```

در این مثال:

- `first` جزء اول است.
- `middle` شامل اجزای بین ابتدا و انتها است.
- `last` جزء آخر است.

نکته مهم این است که برخلاف برخی زبان‌های برنامه‌نویسی، pack الزاماً نباید در انتهای فهرست قرار بگیرد.

### **قوانین تعریف Pack**

قواعد اصلی Structured Binding Packs عبارت‌اند از:

- در هر Structured Binding Declaration حداکثر یک pack مجاز است.
- pack می‌تواند در هر موقعیتی از فهرست bindingها قرار بگیرد.
- تعداد عناصر pack بر اساس تعداد اجزای object و bindingهای مشخص‌شده تعیین می‌شود.
- pack می‌تواند خالی باشد.
- Structured Binding Pack باید در یک templated entity تعریف شود.

نکته آخر بسیار مهم است.

در نسخه نهایی P1061R10، امکان تعریف Structured Binding Pack در یک context غیر-template حذف شده است.

برای مثال، کد زیر به‌صورت مستقل و خارج از یک templated entity معتبر نیست:

```cpp
void process() {
    auto tuple = std::tuple{1, 2, 3};

    auto [...elements] = tuple;
}
```

اما در یک function template می‌توانیم از آن استفاده کنیم:

```cpp
template <typename Tuple>
void process(const Tuple& tuple) {
    auto [...elements] = tuple;

    // Use elements as a pack
}
```

این محدودیت نتیجه تصمیمات نهایی طراحی proposal است و نباید مثال‌های نسخه‌های قدیمی‌تر P1061 را با قواعد نسخه R10 یکسان در نظر گرفت.

### **استفاده از Pack Expansion**

مهم‌ترین کاربرد Structured Binding Packs، امکان استفاده از آن‌ها در Pack Expansion است.

برای مثال، فرض کنید می‌خواهیم مجموع تمام اجزای یک tuple را محاسبه کنیم.

```cpp
#include <tuple>

template <typename Tuple>
constexpr auto sum(const Tuple& tuple) {
    auto [...elements] = tuple;

    return (elements + ...);
}

int main() {
    constexpr auto values = std::tuple{10, 20, 30};

    static_assert(sum(values) == 60);
}
```

در این مثال:

1. ابتدا اجزای tuple استخراج می‌شوند.
2. تمام اجزا در pack به نام `elements` قرار می‌گیرند.
3. از Fold Expression برای جمع کردن تمام عناصر استفاده می‌شود.

عبارت زیر:

```cpp
(elements + ...)
```

یک unary right fold است و معادل مفهومی عبارت زیر خواهد بود:

```cpp
10 + (20 + 30)
```

البته نوع عناصر باید امکان انجام عملگر `+` را داشته باشد.

### **محاسبه Dot Product**

یکی از مثال‌های کاربردی این قابلیت، محاسبه Dot Product دو tuple است.

در ++Cهای قبلی، برای این کار معمولاً به `std::apply` یا `std::index_sequence` نیاز داشتیم.

اما با Structured Binding Packs می‌توانیم پیاده‌سازی ساده‌تری داشته باشیم:

```cpp
#include <tuple>
#include <type_traits>

template <typename P, typename Q>
constexpr auto dotProduct(const P& p, const Q& q) {
    auto [...ps] = p;
    auto [...qs] = q;

    static_assert(
        sizeof...(ps) == sizeof...(qs),
        "Tuples must have the same number of elements"
    );

    return (ps * qs + ...);
}

int main() {
    constexpr auto a = std::tuple{1, 2, 3};
    constexpr auto b = std::tuple{4, 5, 6};

    static_assert(dotProduct(a, b) == 32);
}
```

در این مثال:

\\[ 1 \times 4 + 2 \times 5 + 3 \times 6 = 32 \\]

تابع `sizeof...` تعداد عناصر pack را مشخص می‌کند.

نکته مهم این است که برابر بودن تعداد عناصر دو pack برای معتبر بودن عملیات کافی نیست؛ نوع عناصر نیز باید امکان انجام multiplication و addition را داشته باشد.

### **استفاده از Pack Indexing**

قابلیت Pack Indexing نیز در ++C26 معرفی شده است و امکان دسترسی مستقیم به یک عضو مشخص از pack را فراهم می‌کند.

این قابلیت در proposal مربوط به P2662R3 استانداردسازی شده است.

فرض کنید یک pack با نام `elements` داریم:

```cpp
template <typename Tuple>
constexpr auto getSecond(const Tuple& tuple) {
    auto [...elements] = tuple;

    return elements...[1];
}
```

عبارت زیر:

```cpp
elements...[1]
```

به عنصر دوم pack دسترسی پیدا می‌کند.

دقت کنید که index از صفر شروع می‌شود.

برای مثال:

```cpp
template <typename Tuple>
constexpr auto getFirst(const Tuple& tuple) {
    auto [...elements] = tuple;

    return elements...[0];
}
```

این قابلیت در مواردی که به دسترسی تصادفی به یک عنصر از pack نیاز داریم، مفید است.

البته index باید یک constant expression معتبر از نوع `std::size_t` باشد و در محدوده تعداد عناصر pack قرار داشته باشد.

برای مثال، دسترسی به index خارج از محدوده باعث خطای کامپایل می‌شود.

```cpp
template <typename Tuple>
constexpr auto getElement(const Tuple& tuple) {
    auto [...elements] = tuple;

    return elements...[10];
}
```

اگر tuple کمتر از ۱۱ عنصر داشته باشد، این کد معتبر نخواهد بود.

### **استفاده از Expansion Statements**

یکی دیگر از قابلیت‌های مهم ++C26، معرفی Expansion Statements با syntax جدید `template for` است.

این قابلیت در proposal شماره P1306R5 مطرح شده است.

Expansion Statements امکان اجرای یک مجموعه statement را برای تمام اجزای یک ساختار با تعداد اجزای مشخص در زمان کامپایل فراهم می‌کنند.

برای مثال:

```cpp
#include <iostream>
#include <tuple>

int main() {
    auto values = std::tuple{
        10,
        20,
        30,
        40
    };

    template for (auto value : values) {
        std::cout << value << '\n';
    }
}
```

در این مثال، بدنه `template for` برای هر یک از اجزای tuple به‌صورت جداگانه گسترش پیدا می‌کند.

نکته مهم این است که `template for` یک runtime loop معمولی نیست؛ بلکه یک expansion statement است که ساختار برنامه را در زمان کامپایل گسترش می‌دهد.

همچنین این قابلیت فقط محدود به tuple نیست و برای انواعی که قابلیت decomposition دارند نیز کاربرد دارد.

برای مثال:

```cpp
struct Point {
    int x;
    int y;
    int z;
};

int main() {
    Point point{10, 20, 30};

    template for (const auto& value : point) {
        std::cout << value << '\n';
    }
}
```

در این مثال، اعضای `Point` به‌ترتیب پردازش می‌شوند.

توجه کنید که `template for` به‌صورت مستقل از Structured Binding Packs نیز قابل استفاده است.

بااین‌حال، ترکیب این دو قابلیت امکانات قدرتمندی برای generic programming فراهم می‌کند.

### **پیاده‌سازی ساده‌تر std::apply**

یکی از کاربردهای جالب Structured Binding Packs، ساده‌تر کردن پیاده‌سازی `std::apply` است.

در نسخه‌های قبلی ++C، برای استخراج عناصر tuple و ارسال آن‌ها به یک callable معمولاً از `std::index_sequence` و `std::get` استفاده می‌شد.

اما با قابلیت جدید می‌توانیم ساختار ساده‌تری داشته باشیم:

```cpp
#include <functional>
#include <tuple>
#include <utility>

template <typename F, typename Tuple>
constexpr decltype(auto) apply(F&& function, Tuple&& tuple) {
    auto&& [...elements] = tuple;

    return std::invoke(
        std::forward<F>(function),
        std::forward_like<Tuple>(elements)...
    );
}
```

در این پیاده‌سازی:

- تمام عناصر tuple به‌صورت یک pack استخراج می‌شوند.
- از Pack Expansion برای ارسال تمام عناصر استفاده می‌شود.
- `std::forward_like` برای حفظ مناسب reference qualification و value category عناصر استفاده می‌شود.

این مثال نشان می‌دهد که Structured Binding Packs می‌توانند در پیاده‌سازی برخی utilityهای عمومی کتابخانه استاندارد نیز مفید باشند.

البته این کد یک نمونه آموزشی از ایده پیاده‌سازی است و نباید آن را جایگزین مستقیم و کامل `std::apply` در کتابخانه استاندارد در نظر گرفت.

### **محدودیت‌های Structured Binding Packs**

چند نکته مهم در استفاده از این قابلیت وجود دارد:

- هر declaration فقط می‌تواند یک Structured Binding Pack داشته باشد.
- pack باید داخل یک templated entity تعریف شود.
- تعداد عناصر pack به structured binding size نوع اصلی وابسته است.
- در صورت استفاده از Fold Expression، محدودیت‌های مربوط به عملگرها و empty pack باید در نظر گرفته شوند.
- Pack Indexing به index ثابت در زمان کامپایل نیاز دارد.
- این قابلیت به‌تنهایی جایگزین تمام امکانات `std::tuple`، `std::apply` یا `std::index_sequence` نیست.

## **بهبود سوم: پشتیبانی از Attributes برای Structured Bindings**

### **محدودیت در نسخه‌های قبلی ++C**

در ++C17 امکان استفاده از attribute در declaration مربوط به Structured Binding وجود داشت.

برای مثال:

```cpp
[[maybe_unused]]
auto [id, name] = getUser();
```

اما در این حالت attribute به underlying entity مربوط می‌شد، نه به هر binding به‌صورت مستقل.

در نتیجه، امکان مشخص کردن attribute برای یک عضو خاص وجود نداشت.

پیشنهاد P0609R3 این محدودیت را برطرف می‌کند.

### **قابلیت جدید در ++C26**

از ++C26 می‌توانیم attribute را مستقیماً پس از نام هر binding قرار دهیم.

برای مثال:

```cpp
auto [id, name [[maybe_unused]]] = getUser();
```

در این مثال، attribute فقط به binding مربوط به `name` اختصاص دارد.

بنابراین، اگر `name` استفاده نشود، compiler می‌تواند بر اساس semantics مربوط به `maybe_unused` از ارائه warning مربوط به استفاده نشدن آن صرف‌نظر کند.

### **استفاده از Attributes مختلف**

این قابلیت فقط محدود به `[[maybe_unused]]` نیست.

در واقع، P0609R3 امکان استفاده از attributeهای استاندارد و implementation-specific را برای هر binding فراهم می‌کند؛ البته هر attribute باید با context و قواعد مربوط به آن سازگار باشد.

برای مثال، یک compiler ممکن است attributeهای اختصاصی برای static analysis یا thread-safety ارائه کند.

```cpp
auto [data, lock [[vendor::guarded_by(mutex)]]] = getData();
```

این مثال صرفاً برای نمایش syntax مربوط به attributeهای اختصاصی compiler است و نام و semantics آن به compiler یا ابزار مورد استفاده بستگی دارد.

### **تفاوت Attribute مربوط به Declaration و Binding**

در این نسخه، باید بین دو محل مختلف قرارگیری attribute تفاوت قائل شویم.

```cpp
[[maybe_unused]]
auto [id, name] = getUser();
```

در این حالت attribute به declaration مربوط می‌شود.

اما:

```cpp
auto [id, name [[maybe_unused]]] = getUser();
```

در این حالت attribute به binding مربوط به `name` اختصاص دارد.

این تفاوت برای ابزارهای static analysis، diagnostic و annotationهای اختصاصی compiler اهمیت زیادی دارد.

### **نکات مهم**

- Attributeهای مربوط به هر binding باید بعد از نام همان binding قرار بگیرند.
- attributeهای declaration همچنان امکان استفاده دارند.
- هر attribute باید با context مربوط به آن سازگار باشد.
- این قابلیت ساختار اصلی decomposition را تغییر نمی‌دهد.
- هدف اصلی آن افزایش کنترل روی diagnostic و annotationهای هر binding است.

## **بهبود چهارم: پشتیبانی از constexpr Structured Bindings**

### **محدودیت در نسخه‌های قبلی ++C**

در نسخه‌های قبلی ++C، امکان تعریف Structured Binding با `constexpr` وجود نداشت.

برای مثال، کد زیر در ++C23 معتبر نیست:

```cpp
constexpr auto [x, y] = std::pair{10, 20};
```

این محدودیت در بعضی سناریوهای compile-time programming آزاردهنده بود.

برای مثال، فرض کنید یک function یا algorithm در زمان کامپایل باید اجزای یک tuple را استخراج کرده و بر اساس آن‌ها محاسباتی انجام دهد.

در چنین شرایطی، امکان استفاده مستقیم از Structured Bindings می‌توانست کد را ساده‌تر کند.

### **قابلیت جدید در ++C26**

پیشنهاد P2686R5 امکان استفاده از `constexpr` در Structured Bindings را فراهم می‌کند.

بنابراین، کد زیر در ++C26 معتبر خواهد بود:

```cpp
#include <utility>

constexpr auto [x, y] = std::pair{10, 20};

static_assert(x == 10);
static_assert(y == 20);
```

اکنون bindingهای `x` و `y` می‌توانند در constant expression مورد استفاده قرار بگیرند.

این موضوع به‌خصوص در template metaprogramming و compile-time computation اهمیت دارد.

### **استفاده با Aggregate Types**

این قابلیت برای aggregateها نیز کاربرد دارد.

```cpp
struct Point {
    int x;
    int y;
};

constexpr Point point{10, 20};

constexpr auto [x, y] = point;

static_assert(x == 10);
static_assert(y == 20);
```

در این مثال، هر دو binding در زمان کامپایل قابل استفاده هستند.

### **استفاده در constexpr Function**

یکی از کاربردهای مهم این قابلیت، استفاده از Structured Bindings در توابع constexpr است.

```cpp
struct Point {
    int x;
    int y;
};

constexpr int calculateDistanceSquared(Point point) {
    constexpr auto [x, y] = point;

    return x * x + y * y;
}

static_assert(
    calculateDistanceSquared({3, 4}) == 25
);
```

در این مثال، اجزای Point استخراج شده و محاسبه در زمان کامپایل انجام می‌شود.

البته باید به این نکته توجه کنیم که امکان استفاده از `constexpr` در declaration به معنی تضمین constant evaluation برای هر ورودی یا هر expression نیست؛ تمام محدودیت‌های عمومی constant expression همچنان باید رعایت شوند.

### **ارتباط با Referenceهای constexpr**

یکی از موضوعات مهم P2686R5 این است که تغییرات فقط محدود به Structured Bindings نیستند.

این proposal همچنین قواعد مربوط به `constexpr` references و pointers را تغییر می‌دهد.

در نسخه‌های قبلی ++C، یک `constexpr reference` نمی‌توانست به‌صورت عمومی به objectهایی با automatic storage duration اشاره کند.

برای مثال:

```cpp
void test() {
    int value = 10;

    constexpr int& ref = value;
}
```

این کد در استانداردهای قبلی معتبر نبود.

اما P2686R5 با معرفی رویکردی مبتنی بر **Symbolic Addressing** این محدودیت را کاهش می‌دهد.

در این رویکرد، هنگام constant evaluation، reference به object مشخصی اشاره می‌کند و لازم نیست صرفاً به‌عنوان یک آدرس ثابت در نظر گرفته شود.

به این ترتیب، نمونه بالا در ++C26 معتبر خواهد بود.

### **مفهوم Symbolic Addressing**

برای درک بهتر این موضوع، باید تفاوت بین آدرس یک object و هویت خود object را در نظر بگیریم.

فرض کنید تابعی داریم:

```cpp
void test() {
    int value = 10;

    constexpr int* ptr = &value;
}
```

از دیدگاه آدرس حافظه، مقدار `&value` ممکن است در اجرای مختلف تابع متفاوت باشد؛ زیرا object دارای automatic storage duration است.

اما در constant evaluation می‌توان object مشخصی را که reference یا pointer به آن اشاره می‌کند، دنبال کرد.

رویکرد Symbolic Addressing امکان حفظ این اطلاعات را فراهم می‌کند.

به این ترتیب، constant evaluation می‌تواند هویت object را مستقل از آدرس فیزیکی آن در نظر بگیرد.

این تغییر فقط برای Structured Bindings نیست و رفتار constexpr pointers و references را نیز تحت تأثیر قرار می‌دهد.

### **محدودیت‌های constexpr References**

با وجود انعطاف بیشتر، همچنان محدودیت‌هایی وجود دارند.

برای مثال:

- یک constexpr reference با automatic storage duration نمی‌تواند خارج از lifetime مربوط به object اصلی استفاده شود.
- نمی‌توان reference وابسته به یک local object را به‌عنوان initializer یک static variable استفاده کرد.
- محدودیت‌های مربوط به `thread_local` همچنان باید رعایت شوند.
- استفاده از automatic variables در lambdaها همچنان تابع قواعد capture و constant evaluation است.
- تغییرات P2686R5 به معنی مجاز شدن referenceهای dangling نیست.

برای مثال، کد زیر همچنان مشکل دارد:

```cpp
int& getReference(int value) {
    return value;
}

void test() {
    constexpr int& ref = getReference(10);
}
```

علت این است که reference حاصل به یک object با lifetime نامعتبر اشاره می‌کند.

### **تفاوت constexpr Structured Bindings در Array و Tuple**

یکی از جزئیات مهم P2686R5 به تفاوت مدل decomposition در انواع مختلف مربوط می‌شود.

در Structured Bindings مربوط به array و class، bindingها به شکل خاصی به subobjectهای underlying entity متصل می‌شوند.

اما در tuple-like types، پروتکل decomposition از `std::tuple_size`، `std::tuple_element` و `get` استفاده می‌کند.

این تفاوت در constant evaluation اهمیت پیدا می‌کند.

برای مثال، در یک tuple با automatic storage duration، bindingها ممکن است به referenceهایی به اجزای object اصلی وابسته باشند.

به همین دلیل، صرف مجاز کردن کلمه `constexpr` کافی نبود و تغییرات عمیق‌تری در قواعد constant evaluation و referenceها لازم بود.

P2686R5 این مسئله را با رویکرد Symbolic Addressing حل می‌کند.

## **بررسی قواعد اصلی Structured Bindings**

برای استفاده حرفه‌ای از قابلیت‌های جدید، بهتر است قواعد پایه Structured Bindings را نیز مرور کنیم.

این قواعد از ++C17 وجود داشته‌اند و تغییرات ++C26 عمدتاً آن‌ها را گسترش می‌دهند.

### **تجزیه Array**

در صورتی که initializer یک array باشد، تعداد bindingها باید با تعداد عناصر array مطابقت داشته باشد.

```cpp
int values[] = {10, 20, 30};

auto [a, b, c] = values;
```

در این حالت، underlying entity یک array جدید است که از initializer مقداردهی می‌شود.

اگر از reference استفاده کنیم:

```cpp
int values[] = {10, 20, 30};

auto& [a, b, c] = values;

a = 100;
```

تغییر `a` باعث تغییر اولین عنصر array اصلی می‌شود.

### **تجزیه Tuple-like Types**

برای انواع tuple-like، قواعد decomposition بر اساس موارد زیر تعیین می‌شوند:

- `std::tuple_size`
- `std::tuple_element`
- تابع `get`

برای مثال:

```cpp
#include <tuple>

std::tuple<int, double, std::string> data{
    10,
    3.14,
    "Hello"
};

auto [id, value, name] = data;
```

در این حالت، اجزا از طریق پروتکل tuple-like استخراج می‌شوند.

این پروتکل فقط به `std::tuple` و `std::pair` محدود نیست و انواع user-defined نیز می‌توانند از آن پشتیبانی کنند.

### **تجزیه Class Types**

برای انواع class، اگر شرایط مربوط به decomposition کلاس برقرار باشد، bindingها به اعضای non-static data member متصل می‌شوند.

```cpp
struct User {
    int id;
    std::string name;
};

User user{10, "Hadi"};

auto [id, name] = user;
```

نکته مهم این است که برای decomposition مستقیم class، اعضای موردنظر باید شرایط دسترسی و ساختار لازم را داشته باشند.

به‌طور مشخص، اعضای non-static data member باید همگی از یک class و با دسترسی یکسان باشند و آن class نباید از مسیر inheritance دارای base class باشد.

### **تفاوت Copy و Reference**

یکی از نکات مهم در Structured Bindings این است که bindingها لزوماً reference type نیستند، اما مانند alias به اجزای underlying entity رفتار می‌کنند.

برای مثال:

```cpp
struct Point {
    int x;
    int y;
};

Point point{10, 20};

auto [x, y] = point;
```

در این مثال، underlying entity یک object مستقل است که از `point` مقداردهی شده است.

بنابراین، تغییر `x` باعث تغییر `point.x` نمی‌شود.

اما در حالت زیر:

```cpp
auto& [x, y] = point;

x = 100;
```

bindingها به اجزای object اصلی متصل هستند و تغییر آن‌ها در object اصلی نیز منعکس می‌شود.

همچنین با استفاده از `auto&&` می‌توان رفتار مناسب‌تری برای generic code طراحی کرد:

```cpp
template <typename T>
void process(T&& value) {
    auto&& [first, second] = value;
}
```

در این مثال، باید به value category و reference collapsing توجه داشت.

### **رفتار const**

همانند سایر declarationها، qualifierهای مربوط به underlying entity روی رفتار bindingها تأثیر می‌گذارند.

```cpp
const std::pair<int, int> values{10, 20};

auto [first, second] = values;
```

در این مثال، چون `auto` بدون reference استفاده شده است، underlying entity یک object مستقل است که از object ثابت اولیه مقداردهی می‌شود.

اما:

```cpp
const auto& [first, second] = values;
```

در این حالت bindingها به اجزای object اصلی متصل هستند و امکان تغییر آن‌ها وجود ندارد.

## **کاربردهای عملی قابلیت‌های جدید**

### **کاربرد در Map Lookup**

یکی از کاربردهای رایج Structured Bindings، کار با `std::map` و `std::unordered_map` است.

برای مثال:

```cpp
#include <iostream>
#include <unordered_map>

int main() {
    std::unordered_map<int, std::string> users;

    if (auto [iter, inserted] = users.try_emplace(10, "Hadi")) {
        std::cout << "Inserted: " << iter->second;
    } else {
        std::cout << "Already exists";
    }
}
```

در این مثال، `try_emplace` یک `std::pair` شامل iterator و وضعیت insertion برمی‌گرداند.

نکته مهم این است که خود `std::pair` به‌صورت ضمنی به `bool` تبدیل نمی‌شود.

بنابراین، کد بالا به شکل نوشته‌شده معتبر نیست.

برای استفاده صحیح از این API باید از initializer condition و بررسی عضو دوم استفاده کنیم:

```cpp
if (auto [iter, inserted] = users.try_emplace(10, "Hadi");
    inserted) {
    std::cout << "Inserted: " << iter->second;
}
```

این مثال همچنان از syntax قدیمی ++C17 استفاده می‌کند و نشان می‌دهد که Structured Binding در condition جدید ++C26 تنها زمانی مفید است که underlying object خودش قابلیت تبدیل به boolean داشته باشد.

برای نمایش کاربرد مستقیم قابلیت جدید، می‌توانیم یک wrapper طراحی کنیم:

```cpp
#include <unordered_map>
#include <string>

struct InsertResult {
    std::unordered_map<int, std::string>::iterator iter;
    bool inserted;

    explicit operator bool() const noexcept {
        return inserted;
    }
};

InsertResult insertUser(
    std::unordered_map<int, std::string>& users,
    int id,
    std::string name)
{
    auto [iter, inserted] = users.try_emplace(id, std::move(name));

    return {iter, inserted};
}
```

اکنون می‌توانیم بنویسیم:

```cpp
if (auto [iter, inserted] = insertUser(users, 10, "Hadi")) {
    // Insertion succeeded
    std::cout << iter->second;
}
```

در این مثال، شرط بر اساس `operator bool()` مربوط به `InsertResult` ارزیابی می‌شود.

### **کاربرد در Optional-like Results**

قابلیت جدید condition می‌تواند برای APIهایی که result object برمی‌گردانند مفید باشد.

برای مثال، می‌توانیم نوعی شبیه `std::expected` طراحی کنیم که وضعیت موفقیت عملیات را از طریق `operator bool()` مشخص کند.

```cpp
struct ParseResult {
    int value;
    bool success;

    explicit operator bool() const noexcept {
        return success;
    }
};

ParseResult parseInteger();

if (auto [value, success] = parseInteger()) {
    // Use the parsed value
} else {
    // Handle parsing failure
}
```

در این مثال، بررسی condition بر اساس `success` داخلی object انجام می‌شود، اما نکته مهم این است که bindingها بدون نیاز به تعریف متغیر واسط در دسترس قرار می‌گیرند.

البته این نوع API باید طوری طراحی شود که decomposition در تمام وضعیت‌های معتبر آن قابل انجام باشد.

### **کاربرد در Generic Programming**

Structured Binding Packs می‌توانند بخش قابل‌توجهی از پیچیدگی generic programming را کاهش دهند.

برای مثال، فرض کنید یک template function باید مجموع اجزای یک tuple را محاسبه کند:

```cpp
template <typename Tuple>
constexpr auto sumTuple(const Tuple& tuple) {
    auto [...elements] = tuple;

    return (elements + ...);
}
```

در این مثال دیگر نیازی به `std::index_sequence` و helper function جداگانه نداریم.

همچنین می‌توانیم الگوریتم‌هایی طراحی کنیم که روی tuple، pair، array و aggregateهای قابل تجزیه کار کنند.

البته باید توجه داشت که نوع موردنظر باید از قواعد Structured Binding پشتیبانی کند.

## **مقایسه قابلیت‌های جدید با نسخه‌های قبلی**

جدول زیر مهم‌ترین تغییرات را خلاصه می‌کند.

| قابلیت                                    | قبل از ++C26 | ++C26 |
| ----------------------------------------- | ------------ | ----- |
| استفاده در شرط if                         | غیرمجاز      | مجاز  |
| استفاده در شرط switch                     | غیرمجاز      | مجاز  |
| استفاده در شرط while                      | غیرمجاز      | مجاز  |
| استفاده در شرط for                        | غیرمجاز      | مجاز  |
| معرفی Structured Binding Pack             | غیرمجاز      | مجاز  |
| Pack Expansion روی bindingها              | غیرمجاز      | مجاز  |
| Pack Indexing روی Structured Binding Pack | غیرمجاز      | مجاز  |
| Attribute مستقل برای هر binding           | غیرمجاز      | مجاز  |
| constexpr Structured Bindings             | غیرمجاز      | مجاز  |

## **بررسی Feature-test Macros**

برای بررسی پشتیبانی compiler از قابلیت‌های جدید، می‌توانیم از Feature-test Macros استفاده کنیم.

برای Structured Bindings، macro اصلی زیر است:

```cpp
__cpp_structured_bindings
```

مقادیر مرتبط با تغییرات ++C26 عبارت‌اند از:

| مقدار     | قابلیت                                        |
| --------- | --------------------------------------------- |
| `201606L` | Structured Bindings در ++C17                  |
| `202403L` | Attributes for Structured Bindings            |
| `202406L` | Structured Binding Declaration as a Condition |
| `202411L` | Structured Binding Packs                      |

برای مثال، می‌توانیم پشتیبانی از Attributes را بررسی کنیم:

```cpp
#if defined(__cpp_structured_bindings) && \
    __cpp_structured_bindings >= 202403L

    // Structured binding attributes are supported

#endif
```

برای بررسی Structured Binding Packs:

```cpp
#if defined(__cpp_structured_bindings) && \
    __cpp_structured_bindings >= 202411L

    // Structured binding packs are supported

#endif
```

نکته مهم این است که یک macro ممکن است نسخه جدیدتری داشته باشد که قابلیت‌های قبلی را نیز شامل شود.

بنابراین، استفاده از مقایسه `>=` به‌جای بررسی برابری دقیق مقدار، روش مناسب‌تری است.

### **بررسی constexpr Structured Bindings**

پیشنهاد P2686R5 برای پشتیبانی از constexpr Structured Bindings، علاوه بر تغییرات مربوط به `__cpp_structured_bindings`، به تغییرات macro مربوط به constexpr نیز وابسته است.

در نتیجه، برای بررسی پشتیبانی کامل این قابلیت نباید صرفاً به مقادیر مربوط به Attributes یا Structured Binding Packs اکتفا کرد.

بهتر است مستندات compiler مورد استفاده و Feature-test Macros مربوط به نسخه آن بررسی شوند.

## **وضعیت پشتیبانی Compilerها**

با توجه به اینکه قابلیت‌های ++C26 به‌تدریج در compilerها پیاده‌سازی می‌شوند، پشتیبانی از تمام این ویژگی‌ها یکسان نیست.

بر اساس اطلاعات منتشرشده در جدول Compiler Support مربوط به cppreference، وضعیت نسخه‌های اصلی به‌صورت زیر گزارش شده است:

| قابلیت                            | GCC          | Clang        | EDG         |
| --------------------------------- | ------------ | ------------ | ----------- |
| Structured Bindings as Conditions | 15           | 21           | 6 (partial) |
| Structured Binding Packs          | 16           | 21           | 6.9         |
| constexpr Structured Bindings     | 16 (partial) | 22 (partial) | 6.7         |

برای Attributes نیز باید وضعیت پیاده‌سازی P0609R3 را جداگانه در جدول compiler support بررسی کرد.

نکته مهم این است که پشتیبانی جزئی به معنی پیاده‌سازی کامل تمام semantics استاندارد نیست.

همچنین نسخه compiler به‌تنهایی معیار کافی نیست؛ زیرا ممکن است یک قابلیت فقط در حالت زبان آزمایشی فعال باشد.

برای استفاده از قابلیت‌های جدید معمولاً باید mode مربوط به ++C26 را فعال کنیم.

برای مثال، در GCC:

```bash
g++ -std=c++26 main.cpp -o main
```

و در Clang:

```bash
clang++ -std=c++2c main.cpp -o main
```

نام mode مربوط به ++C26 در نسخه‌های مختلف compiler ممکن است تغییر کند.

برای اطلاع از آخرین وضعیت پیاده‌سازی می‌توانید منابع زیر را بررسی کنید:

- [GCC C++ Standards Support](https://gcc.gnu.org/projects/cxx-status.html?utm_source=chatgpt.com)
- [Clang C++ Standards Status](https://clang.llvm.org/cxx_status.html?utm_source=chatgpt.com)
- [cppreference Compiler Support for C++26](https://en.cppreference.com/w/cpp/compiler_support/26?utm_source=chatgpt.com)

## **نکات طراحی و Best Practices**

قابلیت‌های جدید Structured Bindings امکانات بیشتری در اختیار برنامه‌نویس قرار می‌دهند، اما استفاده از آن‌ها باید با توجه به طراحی API و خوانایی کد انجام شود.

### **انتخاب مناسب برای Condition**

استفاده از Structured Binding در condition زمانی مناسب است که خود underlying object بتواند وضعیت موفقیت یا اعتبار عملیات را مشخص کند.

اگر condition صرفاً بر اساس یکی از bindingها تعیین می‌شود، استفاده از initializer condition در ++C17 همچنان می‌تواند انتخاب مناسب‌تری باشد.

برای مثال:

```cpp
if (auto [value, success] = getResult(); success) {
    process(value);
}
```

در این حالت، condition مستقیماً از binding مربوط به `success` تعیین می‌شود.

### **پرهیز از Packهای غیرضروری**

Structured Binding Packs برای generic programming و الگوریتم‌هایی با تعداد متغیر عناصر بسیار مفید هستند.

اما برای tupleهایی که تعداد عناصر آن‌ها از قبل مشخص است، استفاده از نام‌های مشخص معمولاً خواناتر است.

برای مثال:

```cpp
auto [x, y, z] = getPoint();
```

در این حالت از:

```cpp
auto [...elements] = getPoint();
```

خواناتر خواهد بود؛ زیرا نقش هر عنصر مشخص است.

### **توجه به Value Category**

در استفاده از `auto`، `auto&` و `auto&&` باید به رفتار underlying entity توجه کرد.

برای مثال، استفاده از `auto` ممکن است باعث ایجاد یک object مستقل شود؛ درحالی‌که استفاده از `auto&` به object اصلی متصل می‌شود.

این موضوع در generic code، به‌خصوص هنگام استفاده از move-only types، اهمیت زیادی دارد.

### **توجه به Template Context**

از آنجا که Structured Binding Packs باید در templated entity تعریف شوند، هنگام طراحی generic API باید محل declaration آن‌ها را به‌درستی انتخاب کنیم.

نباید فرض کنیم که امکان معرفی pack در هر scope و هر function عادی وجود دارد.

## **جمع‌بندی**

تغییرات Structured Bindings در ++C26 صرفاً اضافه شدن چند syntax جدید نیستند؛ بلکه امکانات مهمی برای بهبود طراحی API، generic programming و compile-time computation فراهم می‌کنند.

مهم‌ترین دستاوردهای این تغییرات عبارت‌اند از:

- **P0963R3:** امکان استفاده از Structured Binding Declaration در condition دستورهای `if`، `switch`، `while` و `for`.
- **P1061R10:** امکان معرفی Structured Binding Packs و استفاده از آن‌ها در Pack Expansion.
- **P0609R3:** امکان اختصاص attribute به هر binding به‌صورت مستقل.
- **P2686R5:** امکان استفاده از `constexpr` در Structured Bindings و تغییر قواعد constexpr references با استفاده از Symbolic Addressing.

در کنار این قابلیت‌ها، ترکیب Structured Binding Packs با Pack Indexing و Expansion Statements نیز امکانات جدیدی برای طراحی الگوریتم‌های generic و compile-time فراهم می‌کند.

به‌خصوص در پروژه‌هایی که به‌شدت از `std::tuple`، `std::pair`، aggregateها و template metaprogramming استفاده می‌کنند، این تغییرات می‌توانند میزان boilerplate code را کاهش دهند و خوانایی پیاده‌سازی را بهبود ببخشند.

## **منابع و پیشنهادهای استانداردسازی**

برای مطالعه دقیق semantics و wording استاندارد، منابع اصلی زیر پیشنهاد می‌شوند:

- [P0963R3 – Structured Binding Declaration as a Condition](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p0963r3.html?utm_source=chatgpt.com)
- [P1061R10 – Structured Bindings Can Introduce a Pack](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p1061r10.html?utm_source=chatgpt.com)
- [P0609R3 – Attributes for Structured Bindings](https://isocpp.org/files/papers/P0609R3.pdf?utm_source=chatgpt.com)
- [P2686R5 – Constexpr Structured Bindings and References to Constexpr Variables](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2686r5.pdf?utm_source=chatgpt.com)
- [P2662R3 – Pack Indexing](https://wg21.link/P2662R3?utm_source=chatgpt.com)
- [P1306R5 – Expansion Statements](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p1306r5.html?utm_source=chatgpt.com)
- [cppreference – Structured Binding Declaration](https://en.cppreference.com/w/cpp/language/structured_binding?utm_source=chatgpt.com)

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>