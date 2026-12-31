<div align="center">

[🇺🇸 English](../../en/cpp26/constexpr-stable-sorting.md) | [🇮🇷 فارسی](./constexpr-stable-sorting.md)

</div>

---

# **مرتب‌سازی پایدار در زمان کامپایل با Constexpr در ++C26**

## **مقدمه**

یکی از قابلیت‌های مهمی که در ++C26 به Standard Library اضافه شده، امکان اجرای تعدادی از الگوریتم‌های مرتبط با مرتب‌سازی پایدار در زمان کامپایل (Compile Time) است.

این قابلیت بر اساس پیشنهاد استانداردسازی **P2562R1 – constexpr Stable Sorting** ارائه شده است.

پیش از ++C26، بسیاری از الگوریتم‌های کتابخانه استاندارد مانند `std::sort` قابلیت استفاده در Constant Evaluation را داشتند؛ اما تعدادی از الگوریتم‌های مهم، از جمله `std::stable_sort`، از این قابلیت محروم بودند.

این محدودیت باعث می‌شد برنامه‌نویس برای مرتب‌سازی پایدار داده‌ها در زمان کامپایل مجبور شود الگوریتم اختصاصی خود را پیاده‌سازی کند یا از روش‌های جایگزین استفاده کند.

با پذیرش P2562R1، این محدودیت برطرف شده و امکان استفاده از الگوریتم‌های زیر در Constant Evaluation فراهم شده است:

- `std::stable_sort`
- `std::stable_partition`
- `std::inplace_merge`
- معادل‌های این الگوریتم‌ها در `std::ranges`

نکته مهم این است که این تغییر یک قابلیت مربوط به **Standard Library** است، نه یک قابلیت مستقل در Core Language. همچنین، این قابلیت فقط به Overloadهایی تعلق دارد که Execution Policy دریافت نمی‌کنند.

[image](https://www.google.com/s2/favicons?domain=https://www.open-std.org\&sz=32)

open-std.org+1

## **مفهوم Stable Sorting چیست؟**

برای درک اهمیت این قابلیت، ابتدا باید تفاوت Stable Sorting و Unstable Sorting را بشناسیم.

فرض کنید اطلاعات تعدادی کارمند را در اختیار داریم:

| نام     | سن | ترتیب اولیه |
| ------- | -- | ----------- |
| Alice   | 30 | 1           |
| Bob     | 25 | 2           |
| Charlie | 30 | 3           |
| David   | 25 | 4           |
| Eve     | 35 | 5           |

هدف ما مرتب‌سازی کارمندان بر اساس سن است.

### **مرتب‌سازی ناپایدار (Unstable Sorting)**

در الگوریتم‌های Unstable Sorting، ترتیب نسبی عناصر دارای کلیدهای معادل تضمین نمی‌شود.

برای مثال، خروجی ممکن است به شکل زیر باشد:

| نام     | سن |
| ------- | -- |
| David   | 25 |
| Bob     | 25 |
| Charlie | 30 |
| Alice   | 30 |
| Eve     | 35 |

در این مثال، ترتیب Alice و Charlie تغییر کرده است. همچنین ترتیب Bob و David نیز نسبت به ترتیب اولیه جابه‌جا شده است.

این رفتار از نظر استاندارد مجاز است؛ زیرا الگوریتم Unstable Sorting هیچ تضمینی درباره حفظ ترتیب عناصر معادل ارائه نمی‌کند.

### **مرتب‌سازی پایدار (Stable Sorting)**

در مقابل، الگوریتم Stable Sorting تضمین می‌کند که ترتیب نسبی عناصر معادل حفظ شود.

بنابراین خروجی مرتب‌سازی پایدار مثال قبلی چنین خواهد بود:

| نام     | سن |
| ------- | -- |
| Bob     | 25 |
| David   | 25 |
| Alice   | 30 |
| Charlie | 30 |
| Eve     | 35 |

همان‌طور که مشاهده می‌کنید:

- Bob قبل از David قرار دارد؛ درست مانند ترتیب اولیه.
- Alice قبل از Charlie قرار دارد؛ درست مانند ترتیب اولیه.
- تنها ترتیب گروه‌های دارای سن متفاوت تغییر کرده است.

**نکته مهم:** معادل بودن دو عنصر به معنی یکسان بودن تمام اطلاعات آن‌ها نیست. دو عنصر زمانی در این الگوریتم معادل محسوب می‌شوند که Comparator نتواند هیچ‌کدام را کوچک‌تر از دیگری تشخیص دهد.

به بیان دقیق‌تر، اگر `comp(a, b)` و `comp(b, a)` هر دو `false` باشند، دو عنصر از دید Comparator معادل هستند.

## **معرفی قابلیت جدید ++C26**

### **معرفی std::stable_sort**

تابع `std::stable_sort` از نسخه‌های اولیه ++C در Standard Library وجود داشته است؛ اما از ++C26 می‌توان از آن در Constant Evaluation نیز استفاده کرد.

این تابع در Header زیر تعریف شده است:

```cpp
#include <algorithm>
```

امضای دو Overload اصلی آن به شکل زیر است:

```cpp
template<class RandomIt>
constexpr void stable_sort(
    RandomIt first,
    RandomIt last
);

template<class RandomIt, class Compare>
constexpr void stable_sort(
    RandomIt first,
    RandomIt last,
    Compare comp
);
```

تغییر اصلی در ++C26 اضافه شدن `constexpr` به این دو Overload است.

### **پارامترهای تابع**

- `first`: Iterator اشاره‌کننده به اولین عنصر محدوده موردنظر.
- `last`: Iterator اشاره‌کننده به موقعیت بعد از آخرین عنصر محدوده.
- `comp`: تابع یا Callable تعیین‌کننده ترتیب عناصر.

همانند سایر الگوریتم‌های Standard Library، محدوده ورودی به شکل نیمه‌باز `[first, last)` تعریف می‌شود.

بنابراین Iterator مربوط به `last` جزو عناصر مرتب‌شونده نیست.

### **مثال ساده در زمان کامپایل**

```cpp
#include <algorithm>
#include <array>

constexpr auto getSortedArray()
{
    std::array numbers{9, 3, 7, 1, 5, 2};

    std::stable_sort(numbers.begin(), numbers.end());

    return numbers;
}

constexpr auto sortedNumbers = getSortedArray();

static_assert(sortedNumbers[0] == 1);
static_assert(sortedNumbers[1] == 2);
static_assert(sortedNumbers[2] == 3);
static_assert(sortedNumbers[3] == 5);
static_assert(sortedNumbers[4] == 7);
static_assert(sortedNumbers[5] == 9);
```

در این مثال، تابع `getSortedArray` با `constexpr` تعریف شده است.

هنگامی که نتیجه آن برای مقداردهی یک متغیر `constexpr` استفاده می‌شود، کامپایلر باید محاسبات موردنیاز را در زمان کامپایل انجام دهد.

در نتیجه، مرتب‌سازی آرایه نیز در زمان کامپایل انجام می‌شود.

استفاده از `static_assert` نیز به ما اجازه می‌دهد صحت نتیجه را در همان مرحله کامپایل بررسی کنیم.

**توجه:** صرفاً اضافه کردن `constexpr` به تعریف یک تابع به معنی اجرای همیشگی آن در زمان کامپایل نیست. این موضوع به نحوه استفاده از تابع و الزامات Constant Expression بستگی دارد.

## **بررسی الگوریتم‌های مرتبط با P2562R1**

اگرچه عنوان پیشنهاد P2562R1 به Stable Sorting اشاره دارد، دامنه آن فقط به `std::stable_sort` محدود نیست.

این پیشنهاد سه خانواده از الگوریتم‌های Standard Library و معادل‌های Ranges آن‌ها را پوشش می‌دهد.

### **معرفی std::stable_partition**

تابع `std::stable_partition` عناصر یک محدوده را بر اساس یک Predicate به دو گروه تقسیم می‌کند.

تمام عناصری که Predicate برای آن‌ها `true` برمی‌گرداند، در ابتدای محدوده قرار می‌گیرند و سایر عناصر بعد از آن‌ها قرار خواهند گرفت.

نکته مهم این است که ترتیب نسبی عناصر داخل هر گروه حفظ می‌شود.

برای مثال:

```cpp
#include <algorithm>
#include <array>

constexpr auto partitionNumbers()
{
    std::array numbers{1, 4, 3, 6, 5, 8, 7, 2};

    std::stable_partition(
        numbers.begin(),
        numbers.end(),
        [](int value) constexpr {
            return value % 2 == 0;
        }
    );

    return numbers;
}

constexpr auto result = partitionNumbers();

static_assert(result[0] == 4);
static_assert(result[1] == 6);
static_assert(result[2] == 8);
static_assert(result[3] == 2);
static_assert(result[4] == 1);
static_assert(result[5] == 3);
static_assert(result[6] == 5);
static_assert(result[7] == 7);
```

در این مثال، اعداد زوج در ابتدای محدوده قرار می‌گیرند و اعداد فرد به انتهای آن منتقل می‌شوند.

ترتیب اولیه اعداد زوج یعنی `4, 6, 8, 2` حفظ شده است. همین اتفاق برای اعداد فرد نیز رخ داده است.

از ++C26 می‌توان از این الگوریتم در Constant Evaluation استفاده کرد.

### **معرفی std::inplace_merge**

تابع `std::inplace_merge` برای ادغام دو محدوده مرتب‌شده و مجاور استفاده می‌شود.

فرض کنید یک محدوده به دو قسمت تقسیم شده باشد:

- قسمت اول از قبل مرتب شده باشد.
- قسمت دوم نیز از قبل مرتب شده باشد.

هدف این است که هر دو قسمت به یک محدوده مرتب‌شده تبدیل شوند.

برای مثال:

```cpp
#include <algorithm>
#include <array>

constexpr auto mergeArrays()
{
    std::array numbers{1, 4, 7, 2, 3, 8};

    std::inplace_merge(
        numbers.begin(),
        numbers.begin() + 3,
        numbers.end()
    );

    return numbers;
}

constexpr auto result = mergeArrays();

static_assert(result[0] == 1);
static_assert(result[1] == 2);
static_assert(result[2] == 3);
static_assert(result[3] == 4);
static_assert(result[4] == 7);
static_assert(result[5] == 8);
```

در این مثال:

- محدوده اول شامل `1, 4, 7` است.
- محدوده دوم شامل `2, 3, 8` است.
- Iterator مربوط به `middle` مرز میان این دو محدوده را مشخص می‌کند.

تابع `std::inplace_merge` این دو قسمت را با حفظ ترتیب پایدار عناصر ادغام می‌کند.

از ++C26 این تابع نیز قابلیت Constant Evaluation دارد.

[image](https://www.google.com/s2/favicons?domain=https://www.open-std.org\&sz=32)

open-std.org+1

## **بررسی معادل‌های Ranges**

یکی از نکات مهم در طراحی ++C20، معرفی Ranges Library بود. این کتابخانه علاوه بر الگوریتم‌های سنتی، نسخه‌های جدیدی از الگوریتم‌ها را با استفاده از Concepts، Projections و Range-based interfaces ارائه می‌کند.

پیشنهاد P2562R1 این نسخه‌ها را نیز پوشش می‌دهد.

### **معرفی std::ranges::stable_sort**

این الگوریتم از ++C20 وجود داشته و از ++C26 قابلیت Constant Evaluation به آن اضافه شده است.

دو Overload اصلی آن عبارت‌اند از:

```cpp
namespace std::ranges {

    template<
        random_access_iterator I,
        sentinel_for<I> S,
        class Comp = ranges::less,
        class Proj = identity
    >
    requires sortable<I, Comp, Proj>
    constexpr I stable_sort(
        I first,
        S last,
        Comp comp = {},
        Proj proj = {}
    );

    template<
        random_access_range R,
        class Comp = ranges::less,
        class Proj = identity
    >
    requires sortable<iterator_t<R>, Comp, Proj>
    constexpr borrowed_iterator_t<R> stable_sort(
        R&& r,
        Comp comp = {},
        Proj proj = {}
    );

}
```

تفاوت مهم این نسخه با `std::stable_sort` سنتی، پشتیبانی از Range و Projection است.

**Projection چیست؟**

فرض کنید مجموعه‌ای از اطلاعات کارمندان داریم و می‌خواهیم آن‌ها را بر اساس سن مرتب کنیم.

در نسخه سنتی باید Comparator بنویسیم:

```cpp
#include <algorithm>
#include <array>

struct Employee
{
    int age;
    int id;
};

constexpr auto sortEmployees()
{
    std::array employees{
        Employee{30, 101},
        Employee{25, 102},
        Employee{30, 103},
        Employee{20, 104}
    };

    std::stable_sort(
        employees.begin(),
        employees.end(),
        [](const Employee& a, const Employee& b) constexpr {
            return a.age < b.age;
        }
    );

    return employees;
}

constexpr auto employees = sortEmployees();

static_assert(employees[0].id == 104);
static_assert(employees[1].id == 101);
static_assert(employees[2].id == 103);
static_assert(employees[3].id == 102);
```

اما در نسخه Ranges می‌توانیم مستقیماً مشخص کنیم که مرتب‌سازی باید بر اساس عضو `age` انجام شود:

```cpp
#include <algorithm>
#include <array>

struct Employee
{
    int age;
    int id;
};

constexpr auto sortEmployees()
{
    std::array employees{
        Employee{30, 101},
        Employee{25, 102},
        Employee{30, 103},
        Employee{20, 104}
    };

    std::ranges::stable_sort(
        employees,
        {},
        &Employee::age
    );

    return employees;
}

constexpr auto employees = sortEmployees();

static_assert(employees[0].id == 104);
static_assert(employees[1].id == 101);
static_assert(employees[2].id == 103);
static_assert(employees[3].id == 102);
```

در این مثال:

- پارامتر دوم `{}` به معنی استفاده از Comparator پیش‌فرض است.
- پارامتر سوم `&Employee::age` یک Projection است.
- الگوریتم به‌جای مقایسه مستقیم اشیای `Employee`، مقادیر `age` را مقایسه می‌کند.

در نتیجه، بدون نوشتن یک Lambda برای Comparator می‌توانیم مرتب‌سازی را بر اساس یکی از اعضای کلاس انجام دهیم.

**نکته:** استفاده از Projection به معنی حذف Comparator نیست. در صورت نیاز می‌توان هر دو را به‌صورت هم‌زمان تعریف کرد.

### **معرفی std::ranges::stable_partition**

نسخه Ranges این الگوریتم نیز از ++C26 در Constant Evaluation قابل استفاده است.

امضای اصلی آن به شکل زیر است:

```cpp
namespace std::ranges {

    template<
        bidirectional_iterator I,
        sentinel_for<I> S,
        class Proj = identity,
        indirect_unary_predicate<projected<I, Proj>> Pred
    >
    requires permutable<I>
    constexpr subrange<I> stable_partition(
        I first,
        S last,
        Pred pred,
        Proj proj = {}
    );

    template<
        bidirectional_range R,
        class Proj = identity,
        indirect_unary_predicate<
            projected<iterator_t<R>, Proj>
        > Pred
    >
    requires permutable<iterator_t<R>>
    constexpr borrowed_subrange_t<R> stable_partition(
        R&& r,
        Pred pred,
        Proj proj = {}
    );

}
```

در این نسخه علاوه بر Predicate می‌توان از Projection نیز استفاده کرد.

برای مثال، فرض کنید بخواهیم کارمندان دارای سن بیشتر یا مساوی ۳۰ سال را در ابتدای مجموعه قرار دهیم:

```cpp
#include <algorithm>
#include <array>

struct Employee
{
    int age;
    int id;
};

constexpr auto partitionEmployees()
{
    std::array employees{
        Employee{25, 101},
        Employee{35, 102},
        Employee{30, 103},
        Employee{20, 104}
    };

    std::ranges::stable_partition(
        employees,
        [](int age) constexpr {
            return age >= 30;
        },
        &Employee::age
    );

    return employees;
}

constexpr auto employees = partitionEmployees();

static_assert(employees[0].id == 102);
static_assert(employees[1].id == 103);
static_assert(employees[2].id == 101);
static_assert(employees[3].id == 104);
```

در این مثال، Predicate مقدار `age` را دریافت می‌کند، نه کل شیء `Employee` را؛ زیرا Projection ابتدا عضو موردنظر را استخراج می‌کند.

### **معرفی std::ranges::inplace_merge**

نسخه Ranges الگوریتم `inplace_merge` نیز از ++C26 قابلیت Constant Evaluation دارد.

این الگوریتم علاوه بر Iteratorها، از Range نیز پشتیبانی می‌کند و امکان استفاده از Comparator و Projection را فراهم می‌سازد.

نمونه‌ای از استفاده آن:

```cpp
#include <algorithm>
#include <array>

constexpr auto mergeArrays()
{
    std::array numbers{1, 4, 7, 2, 3, 8};

    std::ranges::inplace_merge(
        numbers,
        numbers.begin() + 3
    );

    return numbers;
}

constexpr auto result = mergeArrays();

static_assert(std::ranges::is_sorted(result));
```

در اینجا `middle` به‌عنوان مرز میان دو محدوده مرتب‌شده مشخص شده است.

**تفاوت مهم:** نسخه Ranges برخلاف نسخه سنتی، در Overload مربوط به Range فقط به یک Range و Iterator مرزی نیاز دارد.

## **تفاوت Overloadهای معمولی و Parallel**

یکی از نکات مهم P2562R1 این است که تمام Overloadهای الگوریتم‌های موردبحث را به `constexpr` تبدیل نمی‌کند.

این پیشنهاد فقط Overloadهایی را پوشش می‌دهد که Execution Policy دریافت نمی‌کنند.

برای مثال، دو Overload زیر از ++C26 قابلیت Constant Evaluation دارند:

```cpp
std::stable_sort(first, last);

std::stable_sort(first, last, comp);
```

اما Overloadهای زیر همچنان `constexpr` نیستند:

```cpp
std::stable_sort(
    std::execution::par,
    first,
    last
);
```

دلیل این محدودیت آن است که اجرای Parallel Algorithms به سازوکارهای اجرایی و Thread Management وابسته است و با الزامات Constant Evaluation سازگار نیست.

بنابراین نباید تصور کنیم که با ++C26 می‌توان تمام الگوریتم‌های Parallel را در زمان کامپایل اجرا کرد.

این محدودیت برای Overloadهای Execution Policy در خانواده الگوریتم‌های موردبحث نیز برقرار است.

## **الزامات Constant Evaluation**

اضافه شدن `constexpr` به یک تابع به این معنی نیست که هر نوع ورودی و هر نوع Comparator را می‌توان در زمان کامپایل به کار برد.

برای استفاده صحیح از این قابلیت باید چند شرط مهم برقرار باشد.

### **الزامات Iterator**

در الگوریتم `std::stable_sort`، Iterator باید الزامات `LegacyRandomAccessIterator` را برآورده کند.

این موضوع به این معنی است که الگوریتم به دسترسی تصادفی به عناصر نیاز دارد.

برای مثال، Iteratorهای موارد زیر قابل استفاده هستند:

- `std::array`
- `std::vector`
- آرایه‌های معمولی
- سایر Containerهایی که Random Access Iterator ارائه می‌کنند.

اما Iteratorهای `std::list` و `std::forward_list` برای `std::stable_sort` مناسب نیستند.

علت این است که این Iteratorها امکان دسترسی تصادفی و حرکت مستقیم به موقعیت دلخواه را ندارند.

در مقابل، نسخه Ranges از Concept زیر استفاده می‌کند:

`std::random_access_iterator`

و برای Range نیز Concept زیر را نیاز دارد:

`std::random_access_range`

**نکته مهم:** الگوریتم `std::ranges::stable_sort` علاوه بر Iterator، از Sentinel نیز پشتیبانی می‌کند. بنابراین نوع Sentinel الزاماً نباید با نوع Iterator یکسان باشد.

### **الزامات Comparator**

تابع Comparator باید در زمان کامپایل قابل اجرا باشد.

برای مثال:

```cpp
constexpr bool compare(int a, int b)
{
    return a < b;
}
```

این Comparator برای استفاده در Constant Evaluation مناسب است.

اما تابع زیر برای Constant Evaluation مناسب نیست:

```cpp
bool compare(int a, int b)
{
    return a < b;
}
```

چون تابع `compare` فاقد `constexpr` است و نمی‌تواند در یک Constant Expression اجرا شود.

البته این موضوع به این معنی نیست که تمام Comparatorها الزاماً باید با کلمه `constexpr` تعریف شده باشند. شرط اصلی این است که فراخوانی واقعی آن‌ها در مسیر Constant Evaluation مجاز باشد.

برای Lambda نیز می‌توان از Lambdaهای `constexpr` استفاده کرد:

```cpp
auto compare = [](int a, int b) constexpr {
    return a < b;
};
```

همچنین در ++C17، Lambdaهایی که شرایط لازم را دارند به‌صورت ضمنی `constexpr` هستند؛ بنابراین برای یک Lambda ساده مانند مثال زیر نیازی به نوشتن `constexpr` نیست:

```cpp
auto compare = [](int a, int b) {
    return a < b;
};
```

### **الزام Strict Weak Ordering**

Comparator باید رابطه Strict Weak Ordering را رعایت کند.

این الزام مختص Constant Evaluation نیست و در اجرای معمولی الگوریتم‌های Sorting نیز وجود دارد.

برای مثال، Comparator زیر صحیح است:

```cpp
constexpr bool compare(int a, int b)
{
    return a < b;
}
```

اما Comparator زیر اشتباه است:

```cpp
constexpr bool compare(int a, int b)
{
    return a <= b;
}
```

زیرا برای دو مقدار مساوی نیز `true` برمی‌گرداند و الزامات Strict Weak Ordering را نقض می‌کند.

در الگوریتم Stable Sorting، معادل بودن عناصر بر اساس همین رابطه تعیین می‌شود.

### **الزامات نوع داده**

نوع داده عناصر نیز باید عملیات موردنیاز الگوریتم را در Constant Evaluation پشتیبانی کند.

برای نمونه، الگوریتم Sorting ممکن است به عملیات زیر نیاز داشته باشد:

- Move Construction
- Move Assignment
- Swap
- Dereference و عملیات Iterator
- مقایسه عناصر

اگر یکی از این عملیات‌ها در مسیر اجرای زمان کامپایل قابل انجام نباشد، Constant Evaluation با خطا مواجه خواهد شد.

همچنین نباید فراموش کنیم که `constexpr` بودن خود الگوریتم به معنی `constexpr` بودن خودکار تمام عملیات اعضای کلاس‌های کاربر نیست.

## **بررسی حافظه و Allocation**

یکی از چالش‌های اصلی در پیاده‌سازی الگوریتم‌های Stable Sorting، نیاز احتمالی آن‌ها به حافظه موقت (Temporary Memory) است.

برای درک این موضوع باید بدانیم که الگوریتم Stable Sorting معمولاً از Merge Sort یا روش‌های مبتنی بر ادغام استفاده می‌کند.

### **چرا Stable Sort به حافظه موقت نیاز دارد؟**

در بسیاری از پیاده‌سازی‌ها، برای ادغام دو محدوده مرتب‌شده از یک Buffer موقت استفاده می‌شود.

این Buffer کمک می‌کند عناصر با سرعت بیشتری جابه‌جا شوند.

در پیاده‌سازی‌های متداول، در صورت فراهم بودن حافظه کافی، پیچیدگی تعداد مقایسه‌های `std::stable_sort` برابر است با:

\\[ O(N\log N) \\]

اما در صورت عدم دسترسی به حافظه موقت کافی، الگوریتم می‌تواند از روشی با پیچیدگی زیر استفاده کند:

\\[ O(N\log^2 N) \\]

بنابراین، دسترسی به حافظه موقت می‌تواند روی عملکرد الگوریتم تأثیر قابل توجهی داشته باشد.

### **چالش Allocation در Constant Evaluation**

در پیاده‌سازی‌های معمولی، تخصیص حافظه پویا می‌تواند به کمک Allocation Mechanism کتابخانه انجام شود.

اما در Constant Evaluation محدودیت‌هایی وجود دارد.

از ++C20 امکان Dynamic Allocation در Constant Evaluation فراهم شده است؛ البته با شرایط مشخص.

برای مثال، حافظه‌ای که در زمان کامپایل تخصیص داده می‌شود، باید در همان ارزیابی آزاد شود و نباید یک Allocation پویا و آزادنشده به‌عنوان بخشی از نتیجه Constant Expression باقی بماند.

به همین دلیل، استفاده از `std::vector` در یک تابع `constexpr` امکان‌پذیر است، اما نمی‌توان یک Vector دارای حافظه پویای آزادنشده را به‌عنوان نتیجه نهایی Constant Expression برگرداند.

### **راهکارهای پیاده‌سازی P2562R1**

پیشنهاد P2562R1 به پیاده‌سازان Standard Library اجازه می‌دهد از روش‌های مختلفی برای فراهم کردن Constant Evaluation استفاده کنند.

برای مثال، یک پیاده‌سازی می‌تواند با استفاده از `std::is_constant_evaluated()` مسیر اجرای زمان کامپایل را از مسیر اجرای معمولی جدا کند.

در این روش، هنگام Constant Evaluation می‌توان از الگوریتمی استفاده کرد که نیازی به Allocation پویا ندارد.

برای مثال، پیاده‌سازی libstdc++ برای `std::stable_sort` در زمان Constant Evaluation از مسیر Non-Allocating استفاده می‌کند.

این مسیر همان مسیری است که در صورت عدم دسترسی به Buffer موقت نیز قابل استفاده است.

نکته جالب این است که این مسیر می‌تواند از الگوریتم‌هایی مانند Merge Without Buffer و `std::rotate` استفاده کند.

بنابراین، وجود قابلیت `constexpr` الزاماً به معنی اجرای یک الگوریتم کاملاً جدید نیست؛ بلکه پیاده‌سازی می‌تواند بر اساس نوع Evaluation مسیر مناسب را انتخاب کند.

[image](https://www.google.com/s2/favicons?domain=https://www.open-std.org\&sz=32)

open-std.org+1

### **آیا تمام Allocationها در زمان کامپایل مجاز هستند؟**

خیر.

قواعد Constant Evaluation اجازه هر نوع تخصیص حافظه‌ای را نمی‌دهند.

برای مثال، موارد زیر باید مورد توجه قرار گیرند:

- Allocation باید با الزامات Constant Evaluation سازگار باشد.
- حافظه تخصیص‌یافته باید در طول همان Constant Evaluation به‌درستی مدیریت شود.
- نتیجه نهایی نباید شامل Dynamic Allocation آزادنشده باشد.
- پیاده‌سازی کتابخانه باید مسیر اجرایی سازگار با Constant Evaluation را فراهم کند.

بنابراین، نباید صرفاً به این دلیل که یک Container از ++C20 دارای قابلیت `constexpr` شده است، تصور کنیم تمام عملیات آن بدون محدودیت در زمان کامپایل قابل اجرا هستند.

## **بررسی Exceptionها در زمان کامپایل**

یکی دیگر از موضوعات مهم، رفتار Exceptionها در Constant Evaluation است.

در ++C، اجرای یک Constant Expression نمی‌تواند با پرتاب Exception حل‌نشده به پایان برسد.

برای مثال، اگر Comparator هنگام مرتب‌سازی در زمان کامپایل یک Exception پرتاب کند و آن Exception مدیریت نشود، ارزیابی Constant Expression نامعتبر خواهد بود.

مثال:

```cpp
#include <algorithm>
#include <array>
#include <stdexcept>

constexpr auto sortNumbers()
{
    std::array numbers{5, 3, 1};

    std::stable_sort(
        numbers.begin(),
        numbers.end(),
        [](int a, int b) constexpr {
            if (a < 0 || b < 0)
                throw std::runtime_error("Invalid value");

            return a < b;
        }
    );

    return numbers;
}

constexpr auto result = sortNumbers();
```

در این مثال، چون تمام مقادیر مثبت هستند، مسیر پرتاب Exception اجرا نمی‌شود و از نظر Constant Evaluation مشکلی وجود ندارد.

اما اگر داده‌ای منفی باشد و Comparator آن را بررسی کند، پرتاب Exception مدیریت‌نشده باعث نامعتبر شدن Constant Evaluation خواهد شد.

**نکته:** این موضوع به معنی ممنوع بودن کامل `throw` در توابع `constexpr` نیست. در ++C20 می‌توان در یک تابع `constexpr` مسیرهایی داشت که Exception پرتاب می‌کنند، به شرط اینکه آن مسیر در ارزیابی Constant Expression مورد استفاده قرار نگیرد یا Exception به شکل مجاز مدیریت شود.

## **پیچیدگی زمانی و محدودیت‌های کامپایلر**

یکی از موضوعاتی که هنگام استفاده از الگوریتم‌های `constexpr` باید به آن توجه کرد، هزینه محاسبات در زمان کامپایل است.

در اجرای معمولی، هزینه الگوریتم عمدتاً هنگام Runtime پرداخت می‌شود؛ اما در Constant Evaluation، این هزینه به مرحله Compilation منتقل می‌شود.

### **پیچیدگی std::stable_sort**

پیچیدگی تعداد مقایسه‌های `std::stable_sort` به شکل زیر است:

| شرایط اجرا           | پیچیدگی            |
| -------------------- | ------------------ |
| با حافظه موقت کافی   | \\(O(N\log N)\\)   |
| بدون حافظه موقت کافی | \\(O(N\log^2 N)\\) |

این پیچیدگی‌ها در زمان Constant Evaluation نیز اهمیت دارند.

به‌عنوان مثال، اگر تعداد عناصر بسیار زیاد باشد، کامپایلر باید تعداد زیادی عملیات را در زمان کامپایل انجام دهد.

این موضوع ممکن است باعث افزایش زمان Compilation شود.

### **محدودیت Evaluation Steps**

کامپایلرها معمولاً برای جلوگیری از مصرف بیش از حد منابع، محدودیت‌هایی برای Constant Evaluation در نظر می‌گیرند.

این محدودیت‌ها می‌توانند شامل موارد زیر باشند:

- حداکثر تعداد عملیات در Constant Evaluation
- حداکثر عمق Recursive Evaluation
- محدودیت مصرف منابع هنگام Compilation

مقادیر دقیق این محدودیت‌ها به Compiler و نسخه آن بستگی دارند.

برای مثال، کامپایلر ممکن است برای یک آرایه کوچک به‌راحتی مرتب‌سازی را انجام دهد، اما هنگام مرتب‌سازی آرایه‌ای بسیار بزرگ با خطای محدودیت Evaluation مواجه شود.

بنابراین، `constexpr` بودن یک الگوریتم به معنی نامحدود بودن ظرفیت اجرای آن در زمان کامپایل نیست.

### **نکته مهم درباره Recursive Algorithms**

بعضی از الگوریتم‌های Sorting مانند Merge Sort می‌توانند به شکل Recursive پیاده‌سازی شوند.

در چنین شرایطی، علاوه بر تعداد عملیات، عمق Recursion نیز می‌تواند اهمیت داشته باشد.

البته پیاده‌سازی واقعی `std::stable_sort` الزاماً از یک الگوریتم Recursive مشخص استفاده نمی‌کند و جزئیات آن به Implementation وابسته است.

در نتیجه، نباید درباره عمق Recursion یا تعداد دقیق عملیات یک پیاده‌سازی خاص، بدون بررسی Source Code آن اظهار نظر قطعی کرد.

## **کاربردهای عملی Constexpr Stable Sorting**

قابلیت جدید ++C26 می‌تواند در پروژه‌هایی که داده‌های آن‌ها از قبل مشخص هستند یا می‌توان آن‌ها را در زمان کامپایل تولید کرد، بسیار مفید باشد.

### **ساخت Compile-Time Lookup Table**

یکی از کاربردهای مهم این قابلیت، ساخت Lookup Tableهای مرتب‌شده در زمان کامپایل است.

فرض کنید یک سیستم دارای تعدادی Command است و هر Command یک شناسه عددی دارد.

می‌توانیم این اطلاعات را در یک آرایه ذخیره کنیم و قبل از اجرای برنامه، آن‌ها را بر اساس شناسه مرتب کنیم.

```cpp
#include <algorithm>
#include <array>
#include <cstdint>

struct Command
{
    std::uint16_t id;
    const char* name;
};

constexpr auto createCommandTable()
{
    std::array commands{
        Command{40, "Delete"},
        Command{10, "Create"},
        Command{30, "Update"},
        Command{20, "Read"}
    };

    std::stable_sort(
        commands.begin(),
        commands.end(),
        [](const Command& a, const Command& b) constexpr {
            return a.id < b.id;
        }
    );

    return commands;
}

constexpr auto commandTable = createCommandTable();

static_assert(commandTable[0].id == 10);
static_assert(commandTable[1].id == 20);
static_assert(commandTable[2].id == 30);
static_assert(commandTable[3].id == 40);
```

در این مثال، Lookup Table از ابتدا به شکل مرتب‌شده در اختیار برنامه قرار می‌گیرد.

مزیت این روش آن است که دیگر نیازی به اجرای Sorting در Runtime نیست.

البته اگر هدف جست‌وجوی سریع بر اساس شناسه باشد، می‌توان از الگوریتم‌هایی مانند Binary Search نیز استفاده کرد.

### **مرتب‌سازی Metadata**

یکی دیگر از کاربردهای مهم، مرتب‌سازی Metadata است.

فرض کنید یک سیستم Plugin یا Reflection داریم که اطلاعات مربوط به کلاس‌ها، متدها یا Propertyها را در زمان کامپایل تولید می‌کند.

ممکن است بخواهیم این اطلاعات را بر اساس موارد زیر مرتب کنیم:

- نام کلاس
- شناسه Property
- نوع داده
- اولویت
- نام متد
- ترتیب ثبت Declarationها

با استفاده از `std::stable_sort` می‌توان این اطلاعات را در زمان کامپایل مرتب کرد.

نکته مهم این است که P2562R1 خودش Reflection را به ++C اضافه نمی‌کند. این قابلیت صرفاً می‌تواند در کنار Reflection، Metadataهای تولیدشده توسط آن یا سایر روش‌های Compile-Time Metadata Generation مورد استفاده قرار گیرد.

### **آماده‌سازی Deterministic Data**

در بعضی از پروژه‌ها، لازم است داده‌های تولیدشده در زمان کامپایل دارای ترتیب مشخص و قابل پیش‌بینی باشند.

برای مثال:

- تولید جدول Commandها
- تولید جدول Serialization
- آماده‌سازی Registryهای داخلی
- مرتب‌سازی اطلاعات Protocol
- آماده‌سازی داده‌های موردنیاز State Machineها

در چنین شرایطی، Stable Sorting کمک می‌کند ترتیب نسبی عناصر معادل حفظ شود.

این ویژگی می‌تواند برای جلوگیری از تغییرات غیرضروری در ترتیب داده‌ها هنگام تغییر ورودی‌ها مفید باشد.

البته باید توجه کرد که Determinism فقط به Stable Sorting وابسته نیست. Comparator نیز باید رفتار قطعی داشته باشد و داده‌های ورودی و سایر عملیات Compile-Time باید قابل پیش‌بینی باشند.

## **مقایسه Compile-Time و Runtime Sorting**

با اضافه شدن این قابلیت، برنامه‌نویس می‌تواند بر اساس نیاز پروژه تصمیم بگیرد که مرتب‌سازی در چه مرحله‌ای انجام شود.

| ویژگی                          | Compile-Time Sorting | Runtime Sorting    |
| ------------------------------ | -------------------- | ------------------ |
| زمان اجرا                      | هنگام Compilation    | هنگام اجرای برنامه |
| هزینه CPU در Runtime           | ندارد                | دارد               |
| تأثیر بر زمان Compilation      | دارد                 | ندارد              |
| امکان استفاده از ورودی Runtime | ندارد                | دارد               |
| مناسب برای داده‌های ثابت       | بله                  | بله                |
| مناسب برای داده‌های پویا       | خیر                  | بله                |
| محدودیت Evaluation Steps       | دارد                 | ندارد              |
| استفاده از `constexpr`         | در صورت نیاز         | الزامی نیست        |

### **چه زمانی Compile-Time Sorting مناسب است؟**

استفاده از این قابلیت زمانی منطقی است که:

- اطلاعات موردنیاز از قبل مشخص باشند.
- تعداد عناصر نسبتاً محدود باشد.
- مرتب‌سازی فقط یک‌بار انجام شود.
- نتیجه مرتب‌سازی در بخش‌های مختلف برنامه مورد استفاده قرار گیرد.
- کاهش عملیات Runtime اهمیت داشته باشد.

### **چه زمانی Runtime Sorting بهتر است؟**

اگر داده‌ها از فایل، شبکه، Database یا ورودی کاربر دریافت می‌شوند، معمولاً Compile-Time Sorting کاربردی ندارد.

همچنین اگر مجموعه داده بسیار بزرگ باشد، انتقال هزینه مرتب‌سازی به زمان کامپایل ممکن است باعث افزایش قابل توجه زمان Compilation شود.

در چنین شرایطی بهتر است از الگوریتم‌های Runtime استفاده شود.

## **مقایسه std::sort و std::stable_sort**

یکی از اشتباهات رایج این است که تصور کنیم `std::stable_sort` صرفاً نسخه دیگری از `std::sort` است.

این دو الگوریتم از نظر تضمین‌های رفتاری و پیچیدگی تفاوت دارند.

| ویژگی                             | `std::sort`              | `std::stable_sort`             |
| --------------------------------- | ------------------------ | ------------------------------ |
| Stable                            | خیر                      | بله                            |
| Random Access Iterator            | الزامی                   | الزامی                         |
| پشتیبانی از Comparator            | بله                      | بله                            |
| پشتیبانی از Compile-Time در ++C20 | بله                      | خیر                            |
| پشتیبانی از Compile-Time در ++C26 | بله                      | بله                            |
| پیچیدگی مقایسه‌ها                 | \\(O(N\log N)\\)         | \\(O(N\log N)\\) با حافظه کافی |
| نیاز احتمالی به حافظه موقت        | وابسته به Implementation | بله                            |

**نکته مهم:** اگر حفظ ترتیب نسبی عناصر معادل اهمیتی ندارد، معمولاً استفاده از `std::sort` انتخاب مناسب‌تری است.

اما اگر ترتیب عناصر معادل باید حفظ شود، باید از `std::stable_sort` استفاده کنیم.

نباید صرفاً به دلیل وجود قابلیت `constexpr`، الگوریتم Stable را جایگزین الگوریتم معمولی کنیم.

## **بررسی Feature-Test Macro**

برای تشخیص پشتیبانی کتابخانه استاندارد از قابلیت جدید می‌توان از Feature-Test Macro استفاده کرد.

ماکروی مربوط به این قابلیت عبارت است از:

```cpp
__cpp_lib_constexpr_algorithms
```

مقدار این ماکرو برای پشتیبانی از الگوریتم‌های `constexpr` در ++C20 برابر است با:

```cpp
201806L
```

اما در ++C26، با پذیرش P2562R1 مقدار آن به شکل زیر افزایش یافته است:

```cpp
202306L
```

بنابراین می‌توانیم از این ماکرو برای تشخیص پشتیبانی از قابلیت جدید استفاده کنیم:

```cpp
#include <algorithm>
#include <version>

#if defined(__cpp_lib_constexpr_algorithms) && \
    __cpp_lib_constexpr_algorithms >= 202306L

    #define HAS_CONSTEXPR_STABLE_SORT 1

#else

    #define HAS_CONSTEXPR_STABLE_SORT 0

#endif
```

در این مثال، اگر کتابخانه استاندارد از نسخه جدید قابلیت `constexpr` algorithms پشتیبانی کند، مقدار `HAS_CONSTEXPR_STABLE_SORT` برابر یک خواهد بود.

**توجه:** مقدار `201806L` به معنی پشتیبانی از الگوریتم‌های `constexpr` معرفی‌شده در ++C20 است و به‌تنهایی پشتیبانی از Stable Sorting را تضمین نمی‌کند.

همچنین استفاده از `#include <version>` برای دسترسی به Feature-Test Macroها در نسخه‌های جدید Standard Library مناسب است.

## **وضعیت پشتیبانی کامپایلرها**

پشتیبانی از قابلیت‌های جدید استاندارد فقط به نسخه Compiler وابسته نیست؛ بلکه نسخه Standard Library مورد استفاده نیز اهمیت دارد.

برای مثال، ممکن است یک نسخه از Clang با `libstdc++` استفاده شود و نسخه دیگری از همان Compiler از `libc++` بهره ببرد.

بنابراین باید Compiler و Library را جداگانه بررسی کرد.

بر اساس جدول پشتیبانی C++26 در cppreference، وضعیت اعلام‌شده برای P2562R1 به شکل زیر است:

| پیاده‌سازی      | نسخه دارای پشتیبانی                  |
| --------------- | ------------------------------------ |
| GCC / libstdc++ | GCC 15                               |
| Clang / libc++  | libc++ 21                            |
| MSVC STL        | در جدول پشتیبانی، نسخه مشخص نشده است |
| Apple Clang     | در جدول پشتیبانی، نسخه مشخص نشده است |

این اطلاعات مربوط به پشتیبانی کتابخانه استاندارد است و نباید آن را معادل پشتیبانی کامل Compiler از تمام قابلیت‌های ++C26 دانست.

برای بررسی وضعیت به‌روز می‌توانید از منابع زیر استفاده کنید:

- [C++26 Compiler Support – cppreference](https://en.cppreference.com/cpp/compiler_support/26?utm_source=chatgpt.com)
- [پیاده‌سازی P2562R1 در GCC](https://gcc.gnu.org/pipermail/libstdc%2B%2B-cvs/2025q1/042622.html?utm_source=chatgpt.com)
- [پیاده‌سازی P2562R1 در libc++](https://github.com/llvm/llvm-project/issues/119395?utm_source=chatgpt.com)

## **نکات مهم و اشتباهات رایج**

### **اشتباه در تشخیص Stable بودن الگوریتم**

باید توجه داشت که مرتب‌سازی عناصر بر اساس یک عضو خاص، الزاماً به معنی Stable بودن الگوریتم نیست.

برای مثال، اگر دو کارمند سن یکسانی داشته باشند، `std::sort` تضمینی برای حفظ ترتیب اولیه آن‌ها ندارد.

اگر حفظ این ترتیب اهمیت دارد، باید از `std::stable_sort` استفاده شود.

### **تصور اجرای همیشگی constexpr در زمان کامپایل**

وجود `constexpr` به‌تنهایی تضمین نمی‌کند که تابع همیشه در زمان کامپایل اجرا شود.

اگر تابع در یک Context معمولی Runtime فراخوانی شود، ممکن است در Runtime اجرا شود.

برای اجبار به ارزیابی در زمان کامپایل می‌توان از `consteval` یا Contextهایی مانند مقداردهی متغیر `constexpr` استفاده کرد.

### **نادیده گرفتن محدودیت‌های کامپایلر**

مرتب‌سازی مجموعه‌های بزرگ در زمان کامپایل ممکن است به محدودیت Evaluation Steps برخورد کند.

بنابراین باید اندازه داده‌ها، تعداد عملیات و هزینه Compilation را در طراحی سیستم در نظر گرفت.

### **استفاده اشتباه از Comparator**

Comparator باید Strict Weak Ordering را رعایت کند.

استفاده از `<=` به‌جای `<` در یک Comparator معمولی برای مرتب‌سازی صعودی، می‌تواند این قرارداد را نقض کند.

### **تصور پشتیبانی از Parallel Sorting**

قابلیت جدید به معنی `constexpr` شدن Overloadهای Parallel نیست.

در P2562R1 فقط Overloadهای فاقد Execution Policy به این قابلیت مجهز شده‌اند.

### **تصور اضافه شدن Reflection**

این قابلیت مستقیماً امکانات Reflection را به زبان اضافه نمی‌کند.

اما می‌تواند برای مرتب‌سازی Metadataهایی که از روش‌های مختلف Compile-Time تولید شده‌اند، مورد استفاده قرار گیرد.

## **جمع‌بندی**

پیشنهاد P2562R1 یکی از تغییرات کاربردی ++C26 در زمینه توسعه قابلیت‌های Compile-Time Programming است.

پیش از این، الگوریتم‌هایی مانند `std::sort` قابلیت Constant Evaluation داشتند، اما الگوریتم‌های مرتبط با Stable Sorting از این امکان برخوردار نبودند.

با این تغییر، الگوریتم‌های زیر نیز در Constant Evaluation قابل استفاده شده‌اند:

- `std::stable_sort`
- `std::stable_partition`
- `std::inplace_merge`
- معادل‌های Ranges آن‌ها

مهم‌ترین مزایای این تغییر عبارت‌اند از:

- امکان تولید Compile-Time Lookup Tableهای مرتب‌شده.
- امکان مرتب‌سازی Metadata در زمان کامپایل.
- کاهش عملیات غیرضروری Runtime.
- حفظ ترتیب عناصر معادل در داده‌های تولیدشده.
- یکپارچگی بیشتر قابلیت‌های Compile-Time در Standard Library.

با این حال، استفاده از این قابلیت باید با توجه به پیچیدگی الگوریتم، محدودیت‌های Constant Evaluation، نیازهای حافظه و زمان Compilation انجام شود.

در نهایت، P2562R1 یک تغییر مهم در مسیر تکامل Compile-Time Programming در ++C محسوب می‌شود؛ زیرا فاصله میان قابلیت‌های الگوریتم‌های Runtime و Compile-Time را کمتر می‌کند.

## **منابع و مراجع**

- **WG21 Proposal:** [P2562R1 – constexpr Stable Sorting](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2022/p2562r1.pdf?utm_source=chatgpt.com#page=1)
- **cppreference:** [std::stable_sort](https://www.cppreference.com/cpp/algorithm/stable_sort?utm_source=chatgpt.com)
- **cppreference:** [std::ranges::stable_sort](https://en.cppreference.com/cpp/algorithm/ranges/stable_sort?utm_source=chatgpt.com)
- **cppreference:** [std::inplace_merge](https://en.cppreference.com/cpp/algorithm/inplace_merge?utm_source=chatgpt.com)
- **cppreference:** [C++26 Compiler Support](https://en.cppreference.com/cpp/compiler_support/26?utm_source=chatgpt.com)
- **GCC Implementation:** [libstdc++ implementation of constexpr stable_sort](https://gcc.gnu.org/pipermail/libstdc%2B%2B-cvs/2025q1/042622.html?utm_source=chatgpt.com)
- **LLVM Implementation:** [libc++ implementation of P2562R1](https://github.com/llvm/llvm-project/issues/119395?utm_source=chatgpt.com)

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>