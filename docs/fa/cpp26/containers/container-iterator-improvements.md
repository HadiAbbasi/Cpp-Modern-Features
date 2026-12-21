<div align="center">

[🇺🇸 English](../../en/cpp26/container-iterator-improvements.md) | [🇮🇷 فارسی](./container-iterator-improvements.md)

</div>

---

# **بهبودهای Container، Iterator و Range در ++C26**

## **مقدمه**

استاندارد ++C26 مجموعه‌ای از بهبودهای مهم را در بخش‌های مختلف Standard Library ارائه می‌کند که هدف اصلی آن‌ها افزایش انعطاف‌پذیری، بهبود Type Safety، کاهش هزینه‌های غیرضروری، اصلاح رفتارهای ناسازگار و فراهم کردن امکان استفاده بهتر از قابلیت‌های Generic Programming است.

بخش قابل توجهی از این تغییرات مستقیماً به Containerها، Iteratorها و Rangeها مربوط می‌شود؛ یعنی همان زیرساخت‌هایی که بسیاری از الگوریتم‌های استاندارد، ساختارهای داده و کتابخانه‌های سطح بالاتر بر پایه آن‌ها ساخته شده‌اند.

اهمیت این تغییرات صرفاً در اضافه شدن چند تابع یا Overload جدید نیست. بعضی از آن‌ها مشکلاتی را برطرف می‌کنند که هنگام ترکیب Templateها، Concepts، Smart Pointerها و Range-based Algorithms در پروژه‌های واقعی ظاهر می‌شوند.

برای مثال:

- امکان استفاده از انواع متفاوت برای جست‌وجو، درج و حذف عناصر در Associative Containerها، بدون ساخت موقت `key_type`.
- امکان استفاده مستقیم از `std::weak_ptr` به‌عنوان کلید در Unordered Containerها.
- اصلاح رفتار تبدیل `std::basic_const_iterator` و سازگاری بهتر Iteratorها با یکدیگر.
- حذف برخی محدودیت‌های غیرضروری در Concepts مرتبط با Indirect Invocation.
- فراهم شدن امکان استفاده از `std::optional` به‌عنوان یک Range با صفر یا یک عنصر.
- اضافه شدن دسترسی کنترل‌شده به عناصر `std::span` با استفاده از `at()`.
- مشخص شدن دقیق نوع `std::ignore` و اصلاح برخی مشکلات Flat Containerها.

در این مقاله، این تغییرات را از دیدگاه طراحی کتابخانه، نحوه استفاده، تأثیر بر Generic Programming و ملاحظات پیاده‌سازی بررسی می‌کنیم.

## **آشنایی با پیشنهادهای استانداردسازی**

تغییرات مورد بحث در این مقاله عمدتاً از طریق Proposalهای مختلف WG21 به کمیته استانداردسازی ++C ارائه شده‌اند.

| Proposal | موضوع اصلی                                                                 |
| -------- | -------------------------------------------------------------------------- |
| P2363R5  | تکمیل Heterogeneous Overloads در Associative Containerها                   |
| P1901R2  | استفاده از `std::weak_ptr` در Unordered Containerها                        |
| P2836R1  | اصلاح قابلیت تبدیل `std::basic_const_iterator`                             |
| P2997R1  | حذف Common Reference Requirement غیرضروری از Indirectly Invocable Concepts |
| P3349R0  | بهبودهای مرتبط با Contiguous Iteratorها                                    |
| P3725R3  | بهبودهای مرتبط با `filter_view`                                            |
| P3168R2  | پشتیبانی `std::optional` از Range                                          |
| P2821R5  | تغییرات مرتبط با `std::span::at()`                                         |
| P2968R2  | مشخص کردن نوع `std::ignore`                                                |
| P3567R2  | اصلاحات مرتبط با Flat Containerها                                          |

نکته مهم این است که شماره و Revision یک Proposal به‌تنهایی وضعیت نهایی استانداردسازی یا میزان پشتیبانی Compilerها را مشخص نمی‌کند. همچنین بعضی از تغییرات کتابخانه‌ای ممکن است به‌عنوان Defect Report به نسخه‌های قبلی استاندارد نیز اعمال شوند.

## **بهبودهای Associative Containerها**

### **مفهوم Heterogeneous Lookup و Heterogeneous Insertion**

یکی از قابلیت‌های مهم Standard Library در نسخه‌های قبلی ++C، امکان جست‌وجوی عناصر Associative Containerها با استفاده از نوعی متفاوت از `key_type` بود.

این قابلیت با عنوان **Heterogeneous Lookup** شناخته می‌شود و هدف آن جلوگیری از ساخت Objectهای موقت و غیرضروری هنگام جست‌وجو است.

برای درک بهتر موضوع، فرض کنید یک `std::map` داریم که کلیدهای آن از نوع `std::string` هستند:

```
#include <iostream>
#include <map>
#include <string>
#include <string_view>

int main() {
    std::map<std::string, int, std::less<>> users{
        {"Alice", 100},
        {"Bob", 200},
        {"Charlie", 300}
    };

    std::string_view name = "Alice";

    auto it = users.find(name);

    if (it != users.end()) {
        std::cout << it->second << '\n';
    }
}
```

در این مثال، کلیدهای `map` از نوع `std::string` هستند، اما جست‌وجو با `std::string_view` انجام می‌شود.

در نسخه‌های قبلی استاندارد، پشتیبانی از این نوع جست‌وجو با استفاده از Transparent Comparator امکان‌پذیر شده بود.

اما یک مشکل باقی مانده بود: تمام عملیات Associative Containerها از Heterogeneous Lookup پشتیبانی نمی‌کردند.

برای مثال، در نسخه‌های قبلی استاندارد، فراخوانی `insert_or_assign` با یک `std::string_view` ممکن بود باعث ساخت یک `std::string` موقت شود؛ حتی اگر کلید از قبل در Container وجود داشته باشد.

این موضوع به‌خصوص برای کلیدهایی که ساخت آن‌ها هزینه‌بر است، می‌تواند عملکرد برنامه را تحت تأثیر قرار دهد.

### **بررسی تغییرات P2363R5**

پیشنهاد P2363R5 با عنوان *Extending associative containers with the remaining heterogeneous overloads* این محدودیت را برطرف می‌کند.

هدف این Proposal تکمیل Overloadهایی است که هنوز از Heterogeneous Operations پشتیبانی نمی‌کردند.

مهم‌ترین عملیات اضافه‌شده عبارت‌اند از:

| Container                        | عملیات جدید        |
| -------------------------------- | ------------------ |
| `std::set`                       | `insert`           |
| `std::unordered_set`             | `insert`           |
| `std::map`                       | `try_emplace`      |
| `std::map`                       | `insert_or_assign` |
| `std::map`                       | `operator[]`       |
| `std::map`                       | `at`               |
| `std::unordered_map`             | `try_emplace`      |
| `std::unordered_map`             | `insert_or_assign` |
| `std::unordered_map`             | `operator[]`       |
| `std::unordered_map`             | `at`               |
| Unordered Associative Containers | `bucket`           |

همچنین Overloadهای مربوط به عملیات Insertion دارای نسخه‌های Hinted هستند.

نکته قابل توجه این است که برای `std::multiset` و `std::multimap` و معادل‌های Unordered آن‌ها، Heterogeneous `insert` جدیدی در این Proposal در نظر گرفته نشده است؛ زیرا در این Containerها درج کلید تکراری نیز مجاز است و ساخت کلید در هر صورت ضرورت دارد.

همچنین `std::map` و `std::unordered_map` برای درج Heterogeneous به Overload جدید `insert` نیاز ندارند، زیرا `try_emplace` این کاربرد را پوشش می‌دهد.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.open-std.org\&sz=32)

Open Standards+1



### **مثال عملی برای Heterogeneous Insertion**

در مثال زیر، یک `std::map` با کلیدهای `std::string` تعریف می‌کنیم، اما عملیات درج و به‌روزرسانی را با `std::string_view` انجام می‌دهیم.

```
#include <iostream>
#include <map>
#include <string>
#include <string_view>

int main() {
    std::map<std::string, int, std::less<>> users;

    std::string_view name = "Alice";

    users.try_emplace(name, 100);

    users.insert_or_assign("Bob", 200);

    users[name] = 150;

    std::cout << users.at(name) << '\n';
}
```

در این مثال، Overloadهای جدید اجازه می‌دهند آرگومان ورودی از نوعی متفاوت از `key_type` باشد.

نکته مهم این است که جلوگیری از ساخت موقت `std::string` به معنای حذف کامل ساخت `std::string` نیست.

اگر کلید وجود نداشته باشد و قرار باشد عنصر جدیدی درج شود، Container همچنان باید یک Object واقعی از نوع `key_type` بسازد.

اما اگر کلید از قبل وجود داشته باشد، عملیات جست‌وجو می‌تواند بدون ساخت Object موقت انجام شود.

### **بررسی Transparent Comparator**

برای استفاده از Heterogeneous Overloads در Ordered Associative Containerها، Comparator باید از قابلیت Transparent Comparison پشتیبانی کند.

یکی از ساده‌ترین روش‌ها استفاده از `std::less<>` است:

```
std::map<std::string, int, std::less<>> users;
```

تفاوت این نوع با `std::less<std::string>` در نحوه تعیین نوع پارامترهای Comparison است.

در `std::less<std::string>` نوع ورودی به `std::string` محدود شده است؛ اما `std::less<>` یک Function Object با پارامترهای Generic است و می‌تواند انواع مختلفی را با یکدیگر مقایسه کند.

از نظر پیاده‌سازی، Transparent Comparator دارای عضو زیر است:

```
using is_transparent = void;
```

وجود این Type Alias به Standard Library اعلام می‌کند که Comparator برای مقایسه انواع متفاوت طراحی شده است.

البته صرف وجود `is_transparent` کافی نیست؛ عملیات مقایسه باید واقعاً برای انواع مورد استفاده معتبر و از نظر معنایی سازگار باشد.

برای مثال، می‌توان یک Comparator اختصاصی نوشت:

```
#include <string>
#include <string_view>

struct StringCompare {
    using is_transparent = void;

    bool operator()(std::string_view lhs,
                    std::string_view rhs) const noexcept {
        return lhs < rhs;
    }
};
```

سپس:

```
std::map<std::string, int, StringCompare> users;
```

در این حالت، مقایسه بین `std::string`، `std::string_view` و سایر انواعی که به `std::string_view` تبدیل می‌شوند، امکان‌پذیر است.

**نکته طراحی:** در Ordered Associative Containerها، Comparator باید همچنان الزامات Strict Weak Ordering را رعایت کند. مقایسه انواع مختلف نباید باعث ایجاد ترتیب‌های متناقض شود.

### **الزامات Transparent Hash و Key Equality**

در Unordered Associative Containerها، شرایط کمی متفاوت است.

برای فعال شدن Heterogeneous Operations، هر دو Function Object زیر باید Transparent باشند:

- Hash Function
- Key Equality Predicate

برای مثال:

```
#include <string>
#include <string_view>
#include <unordered_map>

struct StringHash {
    using is_transparent = void;

    std::size_t operator()(std::string_view value) const noexcept {
        return std::hash<std::string_view>{}(value);
    }
};

struct StringEqual {
    using is_transparent = void;

    bool operator()(std::string_view lhs,
                    std::string_view rhs) const noexcept {
        return lhs == rhs;
    }
};

int main() {
    std::unordered_map<
        std::string,
        int,
        StringHash,
        StringEqual
    > users;

    users.try_emplace(std::string_view{"Alice"}, 100);

    auto it = users.find(std::string_view{"Alice"});
}
```

در این مثال، Hash و Equality هر دو از `std::string_view` استفاده می‌کنند.

یکی از مهم‌ترین الزامات طراحی در این قسمت، سازگاری Hash و Equality است.

اگر دو کلید از دیدگاه Equality معادل باشند، Hash آن‌ها نیز باید یکسان باشد:

\\[ KeyEqual(a,b)=true \implies Hash(a)=Hash(b) \\]

این قانون باید برای ترکیب انواع مختلف نیز برقرار باشد.

برای مثال، اگر یک `std::string` و یک `std::string_view` محتوای یکسانی داشته باشند، باید:

- Equality آن‌ها نتیجه `true` بدهد.
- Hash آن‌ها یکسان باشد.

در غیر این صورت، ممکن است Container نتواند کلیدهای معادل را به‌درستی پیدا کند.

**اشتباه رایج:** استفاده از Hash Function متفاوت برای `std::string` و `std::string_view` بدون اطمینان از یکسان بودن خروجی Hash برای مقادیر معادل.

در Unordered Containerها، سازگاری Hash و Equality یکی از الزامات اساسی صحت ساختار داده است.

### **نکته مهم درباره Conversion و Insertion**

یکی از تصمیم‌های مهم P2363R5 این است که Heterogeneous Insertion الزاماً به Implicit Conversion محدود نمی‌شود.

برای مثال:

```
#include <map>
#include <string>
#include <string_view>

int main() {
    std::map<std::string, int, std::less<>> users;

    std::string_view name = "Alice";

    users.try_emplace(name, 100);
}
```

ساخت `std::string` از `std::string_view` به Implicit Conversion وابسته نیست و Constructor مربوطه `explicit` است.

با این حال، Overload جدید اجازه می‌دهد Container هنگام نیاز، کلید مورد نظر را مستقیماً از آرگومان ورودی بسازد.

این تصمیم انعطاف‌پذیری بیشتری برای انواعی فراهم می‌کند که Conversion آن‌ها به `key_type` صریح است.

البته در صورت عدم امکان ساخت `key_type` از آرگومان ورودی، عملیات معتبر نخواهد بود.

در طراحی APIهای Generic باید توجه داشت که اضافه شدن Overloadهای Template ممکن است در بعضی شرایط روی Overload Resolution اثر بگذارد.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.open-std.org\&sz=32)

Open Standards



### **معرفی Heterogeneous Erasure**

پشتیبانی از Heterogeneous Erasure در اصل با پیشنهاد P2077R2 به استاندارد اضافه شده است و نباید آن را قابلیت جدید P2363R5 دانست.

این قابلیت اجازه می‌دهد یک عنصر با استفاده از کلیدی از نوعی متفاوت از `key_type` حذف شود.

برای مثال:

```
#include <map>
#include <string>
#include <string_view>

int main() {
    std::map<std::string, int, std::less<>> users{
        {"Alice", 100},
        {"Bob", 200}
    };

    std::string_view name = "Alice";

    users.erase(name);
}
```

همچنین Heterogeneous `extract` نیز برای Associative Containerهای مربوط پشتیبانی می‌شود.

مزیت اصلی این قابلیت، حذف مستقیم عنصر بدون ساخت کلید موقت است.

در نسخه‌های قبلی، اگر از نوعی مانند `std::string_view` استفاده می‌کردیم، ممکن بود برای حذف یک کلید `std::string` موقت ساخته شود.

بنابراین، ترکیب Heterogeneous Lookup، Erasure و Insertion در ++C26 باعث می‌شود بسیاری از عملیات روی Associative Containerها بدون نیاز به ساخت Objectهای واسط انجام شوند.

## **استفاده از std::weak_ptr به‌عنوان کلید Unordered Container**

### **مشکل استفاده از weak_ptr در Unordered Containerها**

نوع `std::weak_ptr` از ++C11 معرفی شده است و برای نگهداری Reference غیرمالکانه به Objectهایی استفاده می‌شود که تحت مدیریت `std::shared_ptr` قرار دارند.

برخلاف `std::shared_ptr`، یک `std::weak_ptr` مالکیت Object را افزایش نمی‌دهد و مانع Destroy شدن آن نمی‌شود.

یکی از ویژگی‌های مهم `std::weak_ptr` امکان بررسی وضعیت Object و تبدیل آن به `std::shared_ptr` از طریق `lock()` است.

اما پیش از تغییرات جدید، استفاده مستقیم از `std::weak_ptr` به‌عنوان کلید در `std::unordered_map` یا `std::unordered_set` با مشکل مواجه بود.

دلیل اصلی این مسئله نبود Hash و Equality استاندارد مبتنی بر Ownership برای این نوع بود.

برای مثال، استفاده از کد زیر به‌صورت مستقیم امکان‌پذیر نیست:

```
std::unordered_set<std::weak_ptr<int>> objects;
```

زیرا Standard Library برای `std::weak_ptr`، Hash Function و Equality مناسب مورد نیاز این Container را فراهم نکرده بود.

### **بررسی تفاوت Object Identity و Ownership Identity**

برای درک راه‌حل، باید دو مفهوم متفاوت را از یکدیگر تفکیک کنیم:

- Object Identity: اشاره به آدرس یا Object مشخص در حافظه.
- Ownership Identity: اشاره به Control Block مشترکی که مالکیت Object را مدیریت می‌کند.

این دو مفهوم همیشه یکسان نیستند.

برای مثال، با استفاده از Aliasing Constructor در `std::shared_ptr` می‌توان چند Smart Pointer داشت که به بخش‌های متفاوتی از یک Object اشاره می‌کنند، اما Control Block مشترکی دارند.

```
#include <memory>

struct Data {
    int first;
    int second;
};

int main() {
    auto owner = std::make_shared<Data>();

    std::shared_ptr<int> first(owner, &owner->first);
    std::shared_ptr<int> second(owner, &owner->second);
}
```

در این مثال:

- `first` به عضو `first` اشاره می‌کند.
- `second` به عضو `second` اشاره می‌کند.
- هر دو از یک Control Block استفاده می‌کنند.

بنابراین، آدرس Object مورد اشاره متفاوت است، اما Ownership آن‌ها یکسان است.

این تفاوت برای طراحی Hash و Equality اهمیت زیادی دارد.

### **معرفی P1901R2 و Ownership-based Hashing**

پیشنهاد P1901R2 با عنوان *Enabling the Use of weak_ptr as Keys in Unordered Associative Containers* این مشکل را برطرف می‌کند.

این Proposal دو قابلیت اصلی را به Smart Pointerها اضافه می‌کند:

- `owner_hash`
- `owner_equal`

این قابلیت‌ها برای `std::shared_ptr` و `std::weak_ptr` در دسترس هستند.

تابع `owner_hash` یک Hash بر اساس Ownership تولید می‌کند.

تابع `owner_equal` نیز مشخص می‌کند که دو Smart Pointer از نظر Ownership معادل هستند یا خیر.

در ++C26، علاوه بر Member Functionها، دو Function Object استاندارد نیز در اختیار داریم:

- `std::owner_hash`
- `std::owner_equal`

این Function Objectها برای استفاده مستقیم در Containerها طراحی شده‌اند.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.open-std.org\&sz=32)

Open Standards+1



### **مثال استفاده از weak_ptr در unordered_set**

```
#include <iostream>
#include <memory>
#include <unordered_set>

int main() {
    std::unordered_set<
        std::weak_ptr<int>,
        std::owner_hash,
        std::owner_equal
    > objects;

    auto shared = std::make_shared<int>(42);

    std::weak_ptr<int> weak = shared;

    objects.insert(weak);

    std::cout << objects.size() << '\n';
}
```

در این مثال:

- کلیدهای Container از نوع `std::weak_ptr<int>` هستند.
- Hash Function بر اساس Ownership محاسبه می‌شود.
- Equality نیز بر اساس Ownership انجام می‌شود.

در نتیجه، دیگر نیازی به ساخت Hash Function و Equality Predicate اختصاصی نداریم.

### **امکان جست‌وجو با shared_ptr**

یکی از مزایای مهم طراحی P1901R2 این است که می‌توان از Smart Pointerهای متفاوت برای جست‌وجو استفاده کرد.

برای مثال، ممکن است Container کلیدهای `std::weak_ptr` را نگهداری کند، اما هنگام جست‌وجو یک `std::shared_ptr` در اختیار داشته باشیم.

```
#include <memory>
#include <unordered_set>

int main() {
    std::unordered_set<
        std::weak_ptr<int>,
        std::owner_hash,
        std::owner_equal
    > objects;

    auto shared = std::make_shared<int>(42);

    objects.insert(shared);

    auto it = objects.find(shared);
}
```

در این مثال، `std::owner_hash` و `std::owner_equal` برای هر دو نوع `std::shared_ptr` و `std::weak_ptr` قابل استفاده هستند.

بنابراین، جست‌وجو بر اساس Ownership انجام می‌شود و نیازی به تبدیل `shared_ptr` به `weak_ptr` برای جست‌وجو نیست.

### **نکات مهم درباره Ownership-based Equality**

استفاده از Ownership-based Equality چند پیامد مهم دارد:

**نخست:** دو Pointer که به Objectهای متفاوت اشاره می‌کنند، ممکن است از نظر Ownership معادل باشند.

**دوم:** دو Pointer که به یک آدرس اشاره می‌کنند، لزوماً از نظر Ownership معادل نیستند.

**سوم:** Expired شدن یک `weak_ptr` باعث نمی‌شود هویت Ownership آن به‌طور خودکار با سایر Pointerهای Expired یکسان شود.

**چهارم:** اگر دو Pointer از نظر Ownership معادل باشند، Hash آن‌ها نیز باید برابر باشد.

**پنجم:** استفاده از این قابلیت به معنای نگهداری Object در حافظه نیست. `weak_ptr` همچنان Reference غیرمالکانه باقی می‌ماند.

بنابراین، این قابلیت برای Cacheها، Object Registryها، Graphهای دارای ارتباطات غیرمالکانه و ساختارهایی که باید Objectها را بر اساس Control Block شناسایی کنند، بسیار مفید است.

**نکته طراحی:** اگر هدف شما شناسایی مقدار یا محتوای Object است، Ownership-based Equality انتخاب مناسبی نیست. این قابلیت هویت مالکیت را بررسی می‌کند، نه برابری محتوای Object را.

## **اصلاحات Iterator و Range Concepts**

### **اصلاح قابلیت تبدیل std::basic_const_iterator**

قابلیت `std::basic_const_iterator` در ++C23 معرفی شد.

هدف آن ایجاد یک Iterator Adapter است که دسترسی به عناصر Range را به‌صورت Read-only فراهم می‌کند.

به بیان ساده، این Adapter اجازه می‌دهد Iterator اصلی را به شکلی استفاده کنیم که امکان تغییر عناصر از طریق Dereference وجود نداشته باشد.

برای مثال:

```
#include <iterator>
#include <vector>

int main() {
    std::vector<int> values{10, 20, 30};

    std::basic_const_iterator it{values.begin()};

    // Read access
    int value = *it;
}
```

در این مثال، با وجود اینکه Iterator اصلی قابلیت تغییر عناصر `vector` را دارد، Iterator جدید دسترسی Constant فراهم می‌کند.

اما در نسخه اولیه طراحی، یک مشکل در Convertibility وجود داشت.

بسیاری از Iteratorهای استاندارد امکان تبدیل از Iterator معمولی به `const_iterator` متناظر را دارند.

برای مثال:

```
std::vector<int>::iterator
std::vector<int>::const_iterator
```

تبدیل از نوع اول به نوع دوم امکان‌پذیر است.

اما `std::basic_const_iterator` به‌اندازه کافی از Convertibility نوع زیرین خود پیروی نمی‌کرد.

### **بررسی P2836R1**

پیشنهاد P2836R1 با عنوان *std::basic_const_iterator should follow its underlying type's convertibility* این مشکل را اصلاح می‌کند.

هدف این تغییر آن است که `std::basic_const_iterator` بتواند به Iteratorهای Constant دیگری تبدیل شود، مشروط بر اینکه Iterator زیرین نیز قابلیت تبدیل مناسب را داشته باشد.

به‌صورت مفهومی، شرط تبدیل چنین است:

```
std::convertible_to<Iterator, CI>
```

علاوه بر آن، مقصد تبدیل باید یک Constant Iterator باشد.

این محدودیت اهمیت زیادی دارد؛ زیرا نباید اجازه دهیم تبدیل جدید باعث از بین رفتن Constness شود.

برای مثال، تبدیل از `basic_const_iterator` به یک Iterator قابل‌تغییر نباید به‌صورت ضمنی مجاز باشد.

همچنین برای جلوگیری از Ambiguity در Overload Resolution، خود `basic_const_iterator` از مقصدهای این Conversion مستثنا شده است.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://wg21.org\&sz=32)

WG21+1



### **اهمیت این تغییر در Generic Programming**

فرض کنید یک Generic Function دارید که می‌تواند با انواع مختلف Iterator کار کند.

```
#include <iterator>

template <typename Iterator>
void process(Iterator first, Iterator last) {
    // Generic processing
}
```

در چنین طراحی‌هایی، قابلیت تبدیل Iteratorها به انواع Constant متناظر اهمیت زیادی دارد.

بدون Convertibility مناسب، ممکن است یک Generic Algorithm با Iteratorهای استاندارد کار کند، اما هنگام استفاده از `basic_const_iterator` دچار محدودیت شود.

اصلاح P2836R1 باعث سازگاری بهتر Iterator Adapterها با مدل تبدیل Iteratorهای استاندارد می‌شود.

**نکته مهم:** این تغییر به معنای امکان تبدیل هر Iterator به هر `const_iterator` نیست. تبدیل همچنان به قابلیت Convertibility نوع زیرین و الزامات Constant Iterator وابسته است.

### **حذف Common Reference Requirement در Indirectly Invocable Concepts**

یکی از تغییرات مهم در Concepts کتابخانه استاندارد، اصلاح الزامات مربوط به Indirect Invocation است.

برای درک این تغییر، ابتدا باید مفهوم `indirectly_readable` و تفاوت آن با فراخوانی مستقیم یک Function Object را بشناسیم.

در Generic Algorithms، ممکن است Iterator هنگام Dereference یک Reference معمولی، یک Rvalue Reference یا حتی نوعی متفاوت از `value_type` تولید کند.

برای مثال:

```
struct Item {
    void process();
};

struct Iterator {
    using value_type = Item;
    using difference_type = std::ptrdiff_t;
    using iterator_category = std::input_iterator_tag;

    Item&& operator*() const;

    Iterator& operator++();
    void operator++(int);

    bool operator==(const Iterator&) const;
};
```

در این مثال، Dereference یک `Item&&` تولید می‌کند.

بنابراین:

- `value_type` برابر `Item` است.
- `reference` برابر `Item&&` است.

این نوع Iterator می‌تواند در بعضی سناریوها مانند Rangeهایی که Objectها را به‌صورت Move-oriented ارائه می‌کنند، کاربرد داشته باشد.

### **مشکل Common Reference Requirement**

در برخی Indirectly Invocable Concepts، علاوه بر بررسی قابلیت فراخوانی Function Object با انواع مختلف Iterator، وجود یک Common Reference نیز الزامی بود.

این شرط در همه موارد ضروری نبود.

برای مثال، ممکن بود Function Object بتواند مستقیماً با Reference واقعی Iterator کار کند، اما به دلیل عدم وجود Common Reference مناسب، Concept مربوطه برقرار نباشد.

نتیجه این بود که کدی مانند استفاده از `std::ranges::for_each` ممکن بود رد شود، در حالی که حلقه معمولی `for` همان عملیات را با موفقیت انجام می‌داد.

### **بررسی P2997R1**

پیشنهاد P2997R1 با عنوان *Removing the common reference requirement from the indirectly invocable concepts* این محدودیت را حذف می‌کند.

در این تغییر، الزام `iter_common_reference_t` برای Invocation از Concepts مربوط حذف می‌شود.

از جمله Concepts تحت تأثیر:

- `std::indirectly_unary_invocable`
- `std::indirectly_regular_unary_invocable`
- `std::indirect_binary_predicate`
- `std::indirect_equivalence_relation`
- `std::indirect_strict_weak_order`

این تغییر باعث می‌شود Generic Algorithms بتوانند با Iteratorهایی که Referenceهای غیرمعمول تولید می‌کنند، سازگاری بیشتری داشته باشند.

نکته مهم این است که Common Reference در تمام بخش‌های Ranges حذف نشده است.

هر الگوریتم یا View که واقعاً به یک Common Reference نیاز داشته باشد، باید همچنان آن شرط را به‌صورت مستقل برقرار کند. برای مثال، بعضی از عملیات مرتبط با `join_with`، `concat` و `as_const` به چنین الزامی نیاز دارند.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www9.open-std.org\&sz=32)

www9.open-std.org



### **مثال کاربردی با Ranges**

فرض کنید یک Range از نوعی داریم که هنگام Dereference، Rvalue Reference تولید می‌کند.

```
#include <algorithm>
#include <ranges>

struct Item {
    void process() {
        // Process the item
    }
};

struct Iterator {
    using value_type = Item;
    using difference_type = std::ptrdiff_t;
    using iterator_category = std::input_iterator_tag;

    Item&& operator*() const;

    Iterator& operator++();
    void operator++(int);

    bool operator==(const Iterator&) const;
};

struct Range {
    Iterator begin();
    Iterator end();
};

void process(Range& range) {
    std::ranges::for_each(range, [](auto&& item) {
        item.process();
    });
}
```

این مثال از نظر مفهومی نشان می‌دهد که چرا حذف یک Common Reference Requirement غیرضروری اهمیت دارد.

در نسخه‌های قبلی، چنین کدی ممکن بود به دلیل محدودیت Concept رد شود، با اینکه Function Object با Reference واقعی تولیدشده توسط Iterator قابل فراخوانی بود.

البته این تغییر به معنای حذف تمام الزامات `indirectly_readable` یا الزامات Invocation نیست؛ فقط محدودیت اضافی Common Reference را حذف می‌کند.

### **تبدیل Contiguous Iterator به Pointer**

یکی از ویژگی‌های مهم Iteratorها از ++C20، مفهوم `std::contiguous_iterator` است.

این Concept تضمین می‌کند که عناصر Range در حافظه به‌صورت پیوسته قرار گرفته‌اند.

به بیان ساده، اگر `it` یک Contiguous Iterator باشد، دسترسی به عنصر بعدی از طریق Arithmetic روی Pointer با دسترسی از طریق Iterator سازگار است.

رابطه مفهومی آن را می‌توان به شکل زیر نشان داد:

\\[ \*(it+n) = \*(std::to\\\_address(it)+n) \\]

برای تبدیل Contiguous Iterator به Pointer نیز از `std::to_address` استفاده می‌شود.

برای مثال:

```
#include <iterator>
#include <vector>

int main() {
    std::vector<int> values{10, 20, 30, 40};

    auto it = values.begin();

    int* ptr = std::to_address(it);

    int value = ptr[2];
}
```

در این مثال، `std::to_address` آدرس عنصر مورد اشاره Iterator را برمی‌گرداند.

اما یک مسئله در مشخصات Standard Library وجود داشت: با وجود تضمین Contiguous بودن Range، استاندارد به‌اندازه کافی اجازه استفاده از این تضمین برای جایگزینی عملیات Iterator با عملیات Pointer را به پیاده‌سازی کتابخانه نمی‌داد.

### **بررسی P3349R0**

پیشنهاد P3349R0 با عنوان *Converting contiguous iterators to pointers* این موضوع را بررسی می‌کند.

هدف آن فراهم کردن امکان استفاده بهینه‌تر از Contiguous Iteratorها در پیاده‌سازی Standard Library است.

برای مثال، یک الگوریتم مانند `std::copy` در شرایط مناسب می‌تواند به‌جای Increment کردن Iteratorها به‌صورت متوالی، از آدرس ابتدا و انتهای حافظه استفاده کند.

در چنین شرایطی، امکان استفاده از عملیات سطح پایین‌تر مانند `std::memmove` یا `std::memcpy` نیز فراهم می‌شود؛ البته فقط زمانی که الزامات مربوط به نوع داده، هم‌پوشانی حافظه و Semantics الگوریتم اجازه دهند.

مفهوم اصلی این Proposal آن است که پیاده‌سازی کتابخانه بتواند یک Non-empty Contiguous Range را به محدوده‌ای مبتنی بر Pointer تبدیل کند:

```
auto* first = std::to_address(std::ranges::begin(range));

auto* last = first + std::ranges::size(range);
```

این کد صرفاً نمایش مفهومی تبدیل است؛ پیاده‌سازی استاندارد باید شرایط لازم برای انجام این جایگزینی را رعایت کند.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.open-std.org\&sz=32)

Open Standards



### **پیامدهای مهم برای نویسندگان Iterator سفارشی**

این تغییر یک نکته طراحی مهم دارد.

اگر Iterator سفارشی شما `std::contiguous_iterator` را مدل می‌کند، نباید برای هر بار Increment یا Dereference به Side Effectهای جانبی وابسته باشد.

برای مثال، نباید فرض کنید که یک الگوریتم استاندارد حتماً تمام Iteratorها را به ترتیب Increment می‌کند.

همچنین نباید منطق حیاتی برنامه را داخل `operator++` یا `operator*` یک Contiguous Iterator قرار دهید.

زیرا پیاده‌سازی مجاز است در شرایط مشخص از Pointer Arithmetic استفاده کند و دیگر تمام آن عملیات Iterator را اجرا نکند.

**نکته طراحی:** Contiguous Iterator باید واقعاً رفتار یک Iterator با Storage پیوسته را داشته باشد، نه اینکه صرفاً از نظر ظاهری شبیه Random Access Iterator باشد.

### **بهبودهای filter_view برای استفاده ایمن‌تر**

قابلیت `std::views::filter` در ++C20 معرفی شد و برای انتخاب عناصر یک Range بر اساس Predicate استفاده می‌شود.

برای مثال:

```
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{1, 2, 3, 4, 5, 6};

    auto even = values | std::views::filter([](int value) {
        return value % 2 == 0;
    });

    for (int value : even) {
        // Process even values
    }
}
```

این View فقط عناصری را ارائه می‌کند که Predicate برای آن‌ها `true` باشد.

با وجود سادگی ظاهری، `filter_view` محدودیت‌ها و رفتارهایی دارد که ممکن است در کدهای پیچیده باعث Undefined Behavior یا خطاهای غیرمنتظره شوند.

### **مشکل تغییر عناصری که Predicate را نقض می‌کنند**

فرض کنید یک Collection از Objectها داریم و با استفاده از Filter، فقط Objectهایی را انتخاب می‌کنیم که یک شرط خاص را دارند.

```
auto dead = [](const auto& monster) {
    return monster.isDead();
};

for (auto& monster : monsters | std::views::filter(dead)) {
    monster.bringBackToLive();
}
```

در این مثال، پس از اجرای `bringBackToLive` ممکن است Predicate دیگر برای Object مورد نظر برقرار نباشد.

این موضوع با نحوه پیاده‌سازی و Cache شدن موقعیت Iterator در `filter_view` ارتباط دارد.

در نسخه‌های قبلی، تغییر Object به شکلی که Predicate را نقض کند، می‌توانست باعث Undefined Behavior شود.

همچنین ترکیب `filter_view` با Viewهای دیگری مانند `reverse` و `as_rvalue` می‌توانست رفتارهای خطرناک‌تری ایجاد کند.

### **مشکل Const Iteration**

یکی دیگر از محدودیت‌های `filter_view` این بود که در برخی شرایط، امکان پیمایش یک Filter View از طریق یک Reference ثابت وجود نداشت.

برای مثال:

```
#include <ranges>
#include <string>
#include <vector>

void process(const auto& range) {
    for (const auto& value : range) {
        // Process value
    }
}

int main() {
    std::vector<std::string> names{
        "Alice",
        "Bob",
        "Charlie"
    };

    auto large = [](const auto& name) {
        return name.size() > 3;
    };

    auto filtered = names | std::views::filter(large);

    process(filtered);
}
```

در نسخه‌های قبلی، چنین کدی ممکن بود به دلیل نبود `begin() const` مناسب برای `filter_view` معتبر نباشد.

### **بررسی P3725R3**

پیشنهاد P3725R3 با عنوان *Filter View Extensions for Safer Use* با هدف کاهش این مشکلات ارائه شده است.

در نسخه نهایی بررسی‌شده این Proposal، دو تغییر اصلی مطرح شده‌اند:

**اضافه شدن Const begin و end**

برای Filter Viewهایی که شرایط لازم را دارند، نسخه‌های `const begin()` و `const end()` فراهم می‌شوند.

این تغییر اجازه می‌دهد در شرایط مناسب، Filter View از طریق Reference ثابت نیز پیمایش شود.

**اصلاح شرایط Undefined Behavior هنگام تغییر عناصر**

قواعد مربوط به تغییر عناصر از طریق Iteratorهای Filter View دقیق‌تر می‌شوند.

در Revision جدید، تغییر عنصری که باعث نقض Predicate می‌شود، صرفاً به دلیل این تغییر، در شرایطی که دیگر آن عنصر مجدداً ارزیابی نمی‌شود، Undefined Behavior محسوب نخواهد شد.

با این حال، این تغییر به معنای مجاز شدن هرگونه Mutation در Filter View نیست. اعتبار Iteratorها، ترتیب ارزیابی Predicate و الزامات مربوط به View همچنان اهمیت دارند.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.open-std.org\&sz=32)

Open Standards+1



### **نکته مهم درباره as_input**

در Revisionهای اولیه، راهکارهایی برای استفاده از یک View با رفتار Input-only نیز مطرح شده بود.

در Revisionهای بعدی، نام `to_input` به `as_input` تغییر کرد و مسیر استانداردسازی آن جداگانه دنبال شد.

بنابراین، نباید `std::views::as_input` را با یک قابلیت اضافه‌شده توسط P3725R3 اشتباه گرفت.

این دو موضوع ارتباط مفهومی دارند، اما Proposalهای یکسانی نیستند.

### **نکات طراحی هنگام استفاده از filter_view**

برای استفاده مطمئن‌تر از Filter Viewها:

- Predicate را تا حد امکان Pure و بدون Side Effect طراحی کنید.
- از تغییر عناصری که Predicate را تحت تأثیر قرار می‌دهند، بدون درک دقیق Semantics خودداری کنید.
- در Pipelineهای پیچیده، به ترتیب Viewها توجه کنید.
- در ترکیب `filter` با `reverse`، `as_rvalue` و سایر Adaptors، رفتار Iteratorها را بررسی کنید.
- از فرض ثابت ماندن موقعیت Iteratorها در صورت تغییر داده‌های زیرین خودداری کنید.

**نکته مهم:** اضافه شدن Const Iteration به معنای Immutable شدن داده‌های زیرین نیست. `const` بودن View و `const` بودن عناصر Range دو مفهوم متفاوت هستند.

## **بهبودهای Container و Range Utilities**

### **پشتیبانی std::optional از Range**

یکی از تغییرات کاربردی ++C26، اضافه شدن Range Support به `std::optional` است.

قابلیت `std::optional` در ++C17 معرفی شد و برای نمایش مقداری استفاده می‌شود که ممکن است وجود داشته باشد یا نداشته باشد.

برای مثال:

```
std::optional<int> value = 42;
```

در حالت معمول، برای دسترسی به مقدار Optional باید وضعیت آن را بررسی کنیم:

```
if (value.has_value()) {
    process(*value);
}
```

این روش کاملاً معتبر است، اما هنگام استفاده از Ranges و View Pipelines، نیاز به یک مکانیزم یکپارچه‌تر احساس می‌شد.

برای مثال، فرض کنید یک تابع به‌صورت Optional مقدار مورد نظر را برمی‌گرداند:

```
std::optional<std::string> getName();
```

حالا اگر بخواهیم مجموعه‌ای از Objectها را پردازش کنیم و فقط مقادیر موجود را استخراج کنیم، به یک روش مناسب برای تبدیل Optional به Range نیاز داریم.

### **بررسی P3168R2**

پیشنهاد P3168R2 با عنوان *Give std::optional Range Support* این قابلیت را به خود `std::optional` اضافه می‌کند.

بر اساس این تغییر، `std::optional<T>` مانند یک Range با صفر یا یک عنصر رفتار می‌کند.

بنابراین:

- اگر Optional دارای مقدار باشد، Range شامل یک عنصر است.
- اگر Optional خالی باشد، Range هیچ عنصری ندارد.

برای این منظور، توابع زیر اضافه می‌شوند:

```
constexpr iterator begin() noexcept;

constexpr const_iterator begin() const noexcept;

constexpr iterator end() noexcept;

constexpr const_iterator end() const noexcept;
```

نوع Iteratorها در مشخصات استاندارد Implementation-defined است، اما باید Concept مربوط به `std::contiguous_iterator` را مدل کنند.

همچنین Reference آن‌ها به‌ترتیب `T&` و `const T&` است.

نکته مهم دیگر این است که هر عملیاتی که مقدار داخلی Optional را Initialize یا Destroy کند، تمام Iteratorهای مربوط به آن Optional را Invalid می‌کند.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.open-std.org\&sz=32)

HackMD+1



### **مثال استفاده از optional به‌عنوان Range**

```
#include <iostream>
#include <optional>
#include <ranges>
#include <string>
#include <vector>

struct Person {
    std::optional<std::string> eyeColor;
};

int main() {
    std::vector<Person> people{
        {"Blue"},
        {std::nullopt},
        {"Brown"},
        {"Green"}
    };

    auto colors = people
        | std::views::transform([](const Person& person) {
            return person.eyeColor;
        })
        | std::views::join;

    for (const auto& color : colors) {
        std::cout << color << '\n';
    }
}
```

در این مثال، `transform` برای هر Person یک Optional تولید می‌کند.

سپس `join` محتویات Rangeهای داخلی را به یک Range یکپارچه تبدیل می‌کند.

از آنجا که هر Optional می‌تواند صفر یا یک عنصر داشته باشد، نتیجه نهایی فقط شامل رنگ‌هایی خواهد بود که واقعاً وجود دارند.

بدون Range Support، برای رسیدن به همین نتیجه معمولاً به یک View اضافی یا منطق شرطی نیاز داشتیم.

### **مثال استفاده در Pipelineهای پیچیده‌تر**

فرض کنید یک تابع برای استخراج اطلاعات کاربران، مقدار Optional برمی‌گرداند:

```
#include <optional>
#include <ranges>
#include <string>
#include <vector>

struct User {
    std::optional<std::string> email;
};

int main() {
    std::vector<User> users;

    auto emails = users
        | std::views::transform([](const User& user) {
            return user.email;
        })
        | std::views::join
        | std::views::filter([](const std::string& email) {
            return email.ends_with(".com");
        });

    for (const auto& email : emails) {
        // Process email
    }
}
```

در این Pipeline:

- `transform` اطلاعات Optional را استخراج می‌کند.
- `join` Optionalها را به یک Range پیوسته از مقادیر موجود تبدیل می‌کند.
- `filter` فقط مقادیر مورد نظر را انتخاب می‌کند.

این رویکرد به‌خصوص در Data Processing و Functional-style Programming بسیار کاربردی است.

### **محدودیت‌ها و نکات مهم optional Range**

پشتیبانی از Range به معنای تبدیل `std::optional` به یک Container معمولی نیست.

این نوع همچنان یک Object با حداکثر یک مقدار داخلی است.

همچنین باید به نکات زیر توجه کرد:

- Iteratorهای Optional فقط تا زمانی معتبر هستند که عملیات تغییر یا نابودی مقدار داخلی انجام نشده باشد.
- این قابلیت برای Optionalهای خالی نیز معتبر است؛ در این حالت Range خالی خواهد بود.
- Range بودن Optional به معنای داشتن `size()` یا سایر عملیات Containerهای استاندارد نیست.
- Iteratorها و Const Iteratorها همچنان رفتار متناسب با Constness خود را حفظ می‌کنند.

**نکته طراحی:** زمانی که یک تابع Optional برمی‌گرداند و قصد دارید خروجی آن را مستقیماً در یک Range Pipeline مصرف کنید، این قابلیت می‌تواند کد را به شکل محسوسی ساده‌تر کند.

### **اضافه شدن std::span::at()**

نوع `std::span` در ++C20 معرفی شد.

این نوع یک Non-owning View روی یک محدوده پیوسته از حافظه است.

به بیان ساده، `std::span` مالک حافظه نیست و فقط اطلاعات لازم برای دسترسی به عناصر یک محدوده را نگهداری می‌کند.

یکی از ویژگی‌های مهم آن، امکان دسترسی سریع به عناصر با استفاده از `operator[]` است.

اما در نسخه‌های قبلی، دسترسی از طریق `operator[]` فاقد Bounds Checking بود.

برای مثال:

```
#include <span>
#include <vector>

int main() {
    std::vector<int> values{10, 20, 30};

    std::span<int> view{values};

    int value = view[10];
}
```

در این مثال، دسترسی به اندیس نامعتبر می‌تواند باعث Undefined Behavior شود.

در بسیاری از مواقع، برنامه‌نویس ترجیح می‌دهد هنگام دسترسی به یک اندیس نامعتبر، به‌جای Undefined Behavior، یک Exception دریافت کند.

### **بررسی P2821R5**

پیشنهاد P2821R5 با عنوان *span.at()* یک Member Function جدید به `std::span` اضافه می‌کند:

```
constexpr reference at(size_type idx) const;
```

این تابع مانند `operator[]` یک Reference به عنصر مورد نظر برمی‌گرداند، اما قبل از دسترسی، معتبر بودن Index را بررسی می‌کند.

اگر Index خارج از محدوده باشد، Exception از نوع `std::out_of_range` پرتاب می‌شود.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.open-std.org\&sz=32)

HackMD



### **مثال عملی استفاده از span.at()**

```
#include <iostream>
#include <span>
#include <vector>

int main() {
    std::vector<int> values{10, 20, 30};

    std::span<int> view{values};

    try {
        std::cout << view.at(1) << '\n';
        std::cout << view.at(10) << '\n';
    }
    catch (const std::out_of_range& error) {
        std::cout << error.what() << '\n';
    }
}
```

در این مثال:

- دسترسی به اندیس `1` معتبر است.
- دسترسی به اندیس `10` باعث پرتاب `std::out_of_range` می‌شود.

### **مقایسه operator[] و at()**

| ویژگی               | `operator[]`          | `at()`                      |
| ------------------- | --------------------- | --------------------------- |
| دسترسی به عنصر      | بله                   | بله                         |
| بررسی Bounds        | خیر                   | بله                         |
| رفتار Index نامعتبر | Undefined Behavior    | پرتاب Exception             |
| هزینه بررسی محدوده  | تضمین نشده            | بررسی محدوده الزامی است     |
| کاربرد اصلی         | دسترسی با Index معتبر | دسترسی نیازمند بررسی محدوده |

نکته مهم این است که Bounds Checking به معنای ایمن شدن کامل `std::span` نیست.

از آنجا که `span` مالک حافظه نیست، اگر حافظه زیرین آزاد شده باشد یا Lifetime آن پایان یافته باشد، حتی دسترسی با Index معتبر نیز می‌تواند نامعتبر باشد.

همچنین در نسخه ارائه‌شده توسط P2821R5، این قابلیت به محیط Hosted وابسته است؛ زیرا پرتاب Exception در Freestanding Environment الزاماً در دسترس نیست.

**نکته طراحی:** در APIهایی که Index از ورودی خارجی، فایل، شبکه یا کاربر دریافت می‌شود، استفاده از `at()` می‌تواند انتخاب مناسب‌تری باشد. در مسیرهای Performance-critical که اعتبار Index از قبل تضمین شده است، `operator[]` همچنان کاربرد دارد.

### **مشخص شدن نوع std::ignore**

متغیر `std::ignore` از ++C11 در کتابخانه استاندارد وجود داشته است.

کاربرد اصلی آن نادیده گرفتن یک عضو هنگام Unpack کردن Tuple با استفاده از `std::tie` است.

برای مثال:

```
#include <iostream>
#include <tuple>
#include <string>

int main() {
    int age;
    std::string name;

    std::tie(age, std::ignore, name) =
        std::make_tuple(30, 175.5, "Alice");

    std::cout << age << '\n';
    std::cout << name << '\n';
}
```

در این مثال، مقدار دوم Tuple نادیده گرفته می‌شود.

اما در نسخه‌های قبلی، نوع دقیق `std::ignore` به‌صورت Unspecified تعریف شده بود.

از طرف دیگر، استفاده از آن به‌عنوان سمت چپ Assignment خارج از سناریوی `std::tie` به‌اندازه کافی در استاندارد مشخص نشده بود.

### **بررسی P2968R2**

پیشنهاد P2968R2 با عنوان *Make std::ignore a first-class object* این ابهام را برطرف می‌کند.

در این تغییر، نوع `std::ignore` به یک Exposition-only Type با رفتار مشخص تبدیل می‌شود.

شکل مفهومی این Type به‌صورت زیر است:

```
struct ignore_type {
    constexpr const ignore_type&
    operator=(const auto&) const noexcept {
        return *this;
    }
};

inline constexpr ignore_type ignore;
```

این تعریف، نمایش مفهومی مشخصات استاندارد است و قرار نیست برنامه‌نویس آن را مجدداً در کد خود تعریف کند.

مهم‌ترین ویژگی‌های این تغییر عبارت‌اند از:

- نوع `std::ignore` دارای رفتار مشخص می‌شود.
- Assignment از هر نوع مقدار به آن بدون اثر انجام می‌شود.
- عملگر Assignment به‌صورت `constexpr` تعریف شده است.
- عملیات Assignment دارای `noexcept` است.
- استفاده از `std::ignore` به `std::tie` محدود نمی‌شود.
- دسترسی به آن از طریق Header مربوط به `<utility>` نیز تضمین می‌شود.

این Proposal همچنین مسئله LWG2933 را حل می‌کند و رفتار `std::ignore` را به‌عنوان سمت چپ Assignment به‌صورت رسمی مشخص می‌کند.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.open-std.org\&sz=32)

Open Standards



### **مثال استفاده خارج از std::tie**

```
#include <iostream>
#include <tuple>

int calculateValue() {
    return 42;
}

int main() {
    std::ignore = calculateValue();

    std::cout << "Execution completed\n";
}
```

در این مثال، نتیجه تابع دریافت می‌شود اما هیچ مقداری ذخیره نمی‌شود.

البته اگر هدف صرفاً نادیده گرفتن یک Expression باشد، استفاده از Cast به `void` نیز همچنان یک روش مناسب است:

```
(void)calculateValue();
```

همچنین برای متغیری که تعریف شده اما استفاده نمی‌شود، Attribute مربوط به `[[maybe_unused]]` می‌تواند انتخاب مناسب‌تری باشد.

**نکته مهم:** تغییر P2968R2 یک Defect Report است و رفتار آن به‌صورت Retroactive برای استانداردهای قبلی نیز در نظر گرفته شده است. بنابراین نباید آن را صرفاً یک قابلیت مختص ++C26 تلقی کرد.

## **اصلاحات Flat Containerها**

### **آشنایی با Flat Associative Containerها**

Flat Containerها در ++C23 به کتابخانه استاندارد اضافه شدند.

این خانواده شامل چهار نوع اصلی است:

- `std::flat_map`
- `std::flat_multimap`
- `std::flat_set`
- `std::flat_multiset`

هدف این Containerها ارائه ساختارهای Associative با استفاده از Storage پیوسته است.

برای مثال، برخلاف `std::map` که معمولاً بر پایه ساختارهای درختی مانند Red-Black Tree پیاده‌سازی می‌شود، `std::flat_map` از Containerهای زیرین برای نگهداری کلیدها و مقادیر استفاده می‌کند.

در نتیجه، Flat Containerها می‌توانند از مزایای زیر بهره‌مند شوند:

- Cache Locality بهتر
- کاهش هزینه‌های مربوط به Pointer Indirection
- کاهش هزینه تخصیص حافظه در بعضی سناریوها
- عملکرد مناسب برای مجموعه داده‌های نسبتاً کوچک یا عملیات Lookup پرتکرار

البته هزینه درج و حذف عناصر می‌تواند بیشتر باشد؛ زیرا ممکن است نیاز به جابه‌جایی عناصر در Storage پیوسته وجود داشته باشد.

### **بررسی P3567R2**

پیشنهاد P3567R2 با عنوان *flat_meow Fixes* مجموعه‌ای از اصلاحات و تکمیل‌های مرتبط با Flat Containerها را ارائه می‌کند.

این Proposal بر اساس تجربه پیاده‌سازی `flat_map` در libc++ شکل گرفته است و بخشی از اصلاحات پیشنهادی P2767R2 را دنبال می‌کند.

هدف اصلی آن رفع مشکلات مشخص‌شده در طراحی و مشخصات Flat Containerها، بدون وارد کردن تغییرات طراحی بحث‌برانگیز است.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.open-std.org\&sz=32)

Open Standards



### **اصلاح flat_map::insert_range**

یکی از مشکلات بررسی‌شده مربوط به `flat_map::insert_range` است.

این تابع برای درج مجموعه‌ای از عناصر از یک Range استفاده می‌شود.

در مشخصات قبلی، نحوه پردازش عناصر به شکلی بود که مشکلاتی در تبدیل عناصر ورودی و انتقال مقادیر ایجاد می‌کرد.

اصلاح ارائه‌شده در P3567R2 استفاده از `value_type` و `ranges::for_each` را برای پردازش ورودی مشخص می‌کند.

به‌صورت مفهومی، عملیات درج به شکل زیر خواهد بود:

```
ranges::for_each(rg, [&](value_type element) {
    keys.insert(keys.end(), std::move(element.first));
    values.insert(values.end(), std::move(element.second));
});
```

سپس عناصر جدید مرتب می‌شوند، با عناصر موجود ادغام می‌شوند و Duplicate Keyها مطابق الزامات Container حذف می‌شوند.

این اصلاح به‌خصوص برای حفظ هماهنگی بین Container کلیدها و Container مقادیر اهمیت دارد.

### **اصلاح شرط noexcept در swap**

یکی دیگر از اصلاحات مهم، تغییر رفتار `swap` است.

در مشخصات قبلی، برخی عملیات `swap` در Flat Containerها به‌صورت Unconditionally `noexcept` تعریف شده بودند.

این موضوع می‌توانست مشکل‌ساز باشد؛ زیرا Containerهای زیرین یا Comparator ممکن بود در عملیات Swap، Exception پرتاب کنند.

در چنین شرایطی، پیاده‌سازی مجبور بود Exception را سرکوب کند یا برنامه را با `std::terminate` خاتمه دهد.

P3567R2 این رفتار را اصلاح می‌کند و `noexcept` را به شرایط واقعی اجزای داخلی وابسته می‌سازد.

برای مثال، در `flat_map` شرط مفهومی به این صورت است:

```
noexcept(
    std::is_nothrow_swappable_v<key_container_type> &&
    std::is_nothrow_swappable_v<mapped_container_type> &&
    std::is_nothrow_swappable_v<key_compare>
)
```

در نتیجه، اگر اجزای داخلی قابلیت Swap بدون Exception نداشته باشند، خود `swap` نیز لزوماً `noexcept` نخواهد بود.

این تغییر باعث می‌شود Exception Safety رفتار منطقی‌تری داشته باشد.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.open-std.org\&sz=32)

Open Standards



### **تکمیل Overloadهای insert_range با sorted_unique**

یکی دیگر از اصلاحات، اضافه شدن Overloadهای مربوط به `insert_range` با Tag مربوط به `sorted_unique` است.

این قابلیت برای زمانی کاربرد دارد که Range ورودی از قبل بر اساس Comparator مورد استفاده Container مرتب شده باشد و کلیدهای تکراری نیز نداشته باشد.

برای مثال، شکل کلی استفاده به این صورت است:

```
#include <flat_map>
#include <vector>
#include <utility>

int main() {
    std::vector<std::pair<int, int>> values{
        {1, 100},
        {2, 200},
        {3, 300}
    };

    std::flat_map<int, int> data;

    data.insert_range(std::sorted_unique, values);
}
```

در این مثال، ورودی از قبل مرتب است و کلید تکراری ندارد.

استفاده از این Overload به Container اجازه می‌دهد از اطلاعات مربوط به ترتیب ورودی بهره ببرد.

البته Tag مربوط به `sorted_unique` یک تضمین معنایی از طرف برنامه‌نویس است، نه عملیاتی برای مرتب‌سازی خودکار داده‌ها.

اگر Range ورودی واقعاً شرایط مورد نیاز را نداشته باشد، نباید انتظار داشت Container آن را به‌صورت خودکار اصلاح کند.

### **اصلاح flat_set::insert_range**

P3567R2 همچنین اصلاحاتی برای `flat_set::insert_range` در نظر می‌گیرد.

هدف این اصلاح، هماهنگی بهتر رفتار `flat_set` با سایر Flat Containerها و رفع مشکلات مشخصات قبلی است.

### **اصلاح Special Member Functions**

بخش دیگری از Proposal به Special Member Functionهای Flat Containerها مربوط است.

برخی از این توابع در مشخصات اولیه به‌اندازه کافی دقیق تعریف نشده بودند.

این موضوع می‌توانست در پیاده‌سازی‌های مختلف باعث اختلاف رفتار یا ابهام در جزئیات عملیات Copy، Move و Assignment شود.

اصلاحات این بخش تلاش می‌کنند رفتار Special Member Functionها را با توجه به اجزای داخلی هر Container دقیق‌تر مشخص کنند.

### **ملاحظات عملکردی Flat Containerها**

با وجود اصلاحات جدید، انتخاب Flat Container همچنان باید بر اساس Workload واقعی انجام شود.

| ویژگی             | `std::map`                             | `std::flat_map`    |
| ----------------- | -------------------------------------- | ------------------ |
| ساختار معمول      | درخت متوازن                            | Storage پیوسته     |
| Cache Locality    | معمولاً پایین‌تر                       | معمولاً بهتر       |
| Lookup            | \\(O(\log n)\\)                        | \\(O(\log n)\\)    |
| درج عنصر          | \\(O(\log n)\\)                        | معمولاً \\(O(n)\\) |
| حذف عنصر          | \\(O(\log n)\\)                        | معمولاً \\(O(n)\\) |
| جابه‌جایی عناصر   | معمولاً نیاز نیست                      | ممکن است لازم باشد |
| Pointer Stability | متناسب با الزامات Node-based Container | محدودتر            |

پیچیدگی‌های درج و حذف در جدول بالا حالت معمول و کلی را نشان می‌دهند و به نوع عملیات، Containerهای زیرین و شرایط خاص بستگی دارند.

**نکته طراحی:** اگر مجموعه داده بیشتر خوانده می‌شود تا تغییر کند، Flat Container می‌تواند انتخاب مناسبی باشد. اما اگر درج و حذف مداوم عناصر در اولویت است، باید هزینه جابه‌جایی عناصر را نیز در نظر گرفت.

## **پیامدهای عملی تغییرات در پروژه‌های ++C**

### **سازگاری بهتر Generic Algorithms**

یکی از مهم‌ترین نتایج تغییرات جدید، افزایش سازگاری Generic Algorithms با انواع مختلف Iterator و Range است.

در طراحی Generic Library، معمولاً فرض می‌کنیم الگوریتم‌ها بدون وابستگی به نوع Container بتوانند روی Rangeهای مختلف اجرا شوند.

اما در عمل، تفاوت‌هایی مانند موارد زیر می‌توانند باعث محدودیت شوند:

- تفاوت میان `iterator` و `const_iterator`
- تفاوت میان `value_type` و `reference`
- تولید Rvalue Reference توسط Iterator
- تفاوت در قابلیت تبدیل Iteratorها
- وجود یا نبود Common Reference
- رفتار خاص Viewهای Lazy مانند `filter_view`

تغییرات P2836R1 و P2997R1 به کاهش این محدودیت‌ها کمک می‌کنند.

برای مثال، اگر یک کتابخانه Generic از Iteratorهای مختلف پشتیبانی می‌کند، دیگر نباید بدون دلیل فرض کند تمام Iteratorها Referenceهایی از یک نوع Common Reference تولید می‌کنند.

در عوض، باید فقط الزاماتی را بررسی کند که واقعاً برای الگوریتم مورد نظر ضروری هستند.

### **اهمیت Iterator Invalidation**

یکی از موضوعات مهم در استفاده از Containerها و Rangeها، Iterator Invalidation است.

Iterator Invalidation زمانی اتفاق می‌افتد که یک Iterator، Reference یا Pointer دیگر به عنصر معتبر و مورد انتظار قبلی اشاره نکند.

این مسئله در Containerهای مختلف رفتار متفاوتی دارد.

| Container            | عملیات                | پیامد احتمالی                                                         |
| -------------------- | --------------------- | --------------------------------------------------------------------- |
| `std::vector`        | Reallocation          | Invalid شدن تمام Iteratorها و Referenceهای قبلی                       |
| `std::vector`        | درج بدون Reallocation | Invalid شدن Iteratorها و Referenceهای بعد از محل درج                  |
| `std::map`           | درج عنصر              | Iteratorهای موجود معتبر می‌مانند                                      |
| `std::map`           | حذف عنصر              | Iterator مربوط به عنصر حذف‌شده Invalid می‌شود                         |
| `std::unordered_map` | Rehash                | Invalid شدن Iteratorها                                                |
| `std::unordered_map` | حذف عنصر              | Iterator مربوط به عنصر حذف‌شده Invalid می‌شود                         |
| `std::flat_map`      | درج یا حذف            | احتمال Invalid شدن Iteratorها و Referenceها به دلیل جابه‌جایی Storage |

این موضوع هنگام استفاده از Viewها نیز اهمیت دارد.

برای مثال، اگر یک `filter_view` روی یک `vector` ساخته شده باشد و سپس عملیاتی باعث Reallocation آن شود، نباید از Iteratorهای قبلی View استفاده کرد.

همچنین در `std::optional`، هر عملیاتی که مقدار داخلی را Initialize یا Destroy کند، Iteratorهای مربوط به آن Optional را Invalid می‌کند.

### **بررسی Const-Correctness**

تغییرات Iteratorها و Filter Viewها نشان می‌دهند که Const-Correctness در Generic Programming فقط به ثابت بودن مقدار عناصر محدود نیست.

باید میان مفاهیم زیر تفاوت قائل شویم:

- Const بودن Container
- Const بودن View
- Const بودن Iterator
- Const بودن Reference تولیدشده توسط Dereference
- Immutable بودن داده‌های زیرین

برای مثال، یک `const filter_view` لزوماً به معنای Constant بودن عناصر زیرین نیست.

همچنین `std::basic_const_iterator` اجازه می‌دهد دسترسی به عناصر از طریق Iterator محدود شود، بدون اینکه الزاماً خود Container یا داده‌های زیرین تغییرناپذیر شوند.

در طراحی APIهای عمومی، باید این تفاوت‌ها به‌درستی مدیریت شوند.

### **بهبود Performance و کاهش Temporary Objectها**

بخشی از تغییرات ++C26 مستقیماً بر Performance تأثیر می‌گذارند.

مهم‌ترین نمونه‌ها عبارت‌اند از:

**Heterogeneous Operations**

با استفاده از P2363R5 می‌توان بسیاری از عملیات Associative Containerها را بدون ساخت کلید موقت انجام داد.

این موضوع برای کلیدهایی مانند `std::string` و انواعی مانند `std::string_view` اهمیت دارد.

**Contiguous Iterator Optimization**

با استفاده از تضمین Contiguous بودن Iteratorها، پیاده‌سازی Standard Library می‌تواند در شرایط مناسب از Pointer Arithmetic و عملیات بهینه حافظه استفاده کند.

**Flat Container Improvements**

اصلاحات Flat Containerها باعث دقیق‌تر شدن مشخصات و بهبود قابلیت پیاده‌سازی و استفاده از این ساختارها می‌شوند.

**Optional Range Support**

پشتیبانی از Range در `std::optional` نیاز به Adapterهای اضافی و منطق شرطی را کاهش می‌دهد.

البته باید توجه داشت که تمام این تغییرات الزاماً باعث افزایش سرعت اجرای تمام برنامه‌ها نمی‌شوند. تأثیر واقعی آن‌ها به نوع داده، الگوریتم، Compiler و Workload بستگی دارد.

## **مهاجرت به ++C26 و سازگاری Compilerها**

### **بررسی Feature-Test Macros**

یکی از بهترین روش‌ها برای مدیریت قابلیت‌های جدید Standard Library، استفاده از Feature-Test Macroها است.

این Macroها کمک می‌کنند قبل از استفاده از یک قابلیت، وجود آن را در Standard Library مورد استفاده بررسی کنیم.

برای مثال، قابلیت Range Support در `std::optional` دارای Macro زیر است:

```
__cpp_lib_optional_range_support
```

قابلیت Ownership-based Hashing و Equality برای Smart Pointerها نیز از Macro زیر استفاده می‌کند:

```
__cpp_lib_smart_ptr_owner_equality
```

همچنین برای تغییرات مرتبط با Filter View، Macro زیر در Proposal مطرح شده است:

```
__cpp_lib_ranges_filter
```

برای استفاده از این Macroها معمولاً باید Header مربوط به `<version>` را Include کنیم.

برای مثال:

```
#include <version>

#ifdef __cpp_lib_optional_range_support

#include <optional>
#include <ranges>

#endif
```

مقدار Feature-Test Macroها باید از مستندات نسخه مورد استفاده Standard Library بررسی شود.

### **بررسی تفاوت Compiler و Standard Library**

یکی از اشتباهات رایج هنگام مهاجرت به ++C26 این است که تصور کنیم با فعال کردن گزینه استاندارد ++C26، تمام قابلیت‌های جدید در دسترس خواهند بود.

اما باید میان سه موضوع تفاوت قائل شویم:

- پشتیبانی Compiler از قابلیت‌های Language
- پشتیبانی Standard Library از قابلیت‌های کتابخانه‌ای
- پیاده‌سازی Defect Reportها و اصلاحات استانداردهای قبلی

برای مثال، ممکن است یک Compiler از Syntaxهای جدید ++C26 پشتیبانی کند، اما نسخه Standard Library همراه آن هنوز بعضی از Overloadهای جدید را پیاده‌سازی نکرده باشد.

همچنین بعضی قابلیت‌ها به‌صورت تدریجی وارد نسخه‌های جدید libstdc++، libc++ و MSVC STL می‌شوند.

بنابراین، صرفاً بررسی نسخه Compiler کافی نیست.

### **روش پیشنهادی برای Migration**

برای مهاجرت پروژه‌های موجود، بهتر است تغییرات را به‌صورت تدریجی اعمال کنید.

**ابتدا:** قابلیت‌های جدید Heterogeneous Operations را در Containerهایی که کلیدهای آن‌ها هزینه ساخت بالایی دارند بررسی کنید.

**سپس:** در ساختارهایی که از `std::weak_ptr` برای نگهداری ارتباطات غیرمالکانه استفاده می‌کنند، امکان استفاده از Ownership-based Hashing را ارزیابی کنید.

**در مرحله بعد:** Generic Algorithms و Iterator Adapterهای اختصاصی پروژه را از نظر سازگاری با تغییرات جدید Concepts بررسی کنید.

**همچنین:** در Pipelineهای مبتنی بر Ranges، استفاده از Optional Range Support را برای حذف Adapterهای اضافی در نظر بگیرید.

**در نهایت:** دسترسی‌های Index-based روی `std::span` را بررسی کنید و در قسمت‌هایی که Index از ورودی غیرقابل‌اعتماد دریافت می‌شود، استفاده از `at()` را ارزیابی کنید.

### **نکات مهم برای نویسندگان Library**

اگر در حال توسعه یک Library عمومی هستید، چند نکته اهمیت ویژه‌ای دارند:

- از `std::less<>` به‌جای Comparatorهای محدود به یک نوع استفاده کنید، زمانی که Heterogeneous Comparison مورد نیاز است.
- برای Unordered Containerها، سازگاری Hash و Equality را برای تمام ترکیب‌های نوعی تضمین کنید.
- در طراحی Iterator سفارشی، الزامات واقعی Iterator Conceptها را رعایت کنید.
- در Contiguous Iteratorها، به Side Effectهای Increment و Dereference وابسته نباشید.
- برای Viewهای Lazy، رفتار Mutation و Iterator Invalidation را دقیقاً بررسی کنید.
- از Feature-Test Macroها برای کنترل قابلیت‌های در دسترس استفاده کنید.
- فرض نکنید تمام Compilerها و Standard Libraryها در یک زمان از تمام قابلیت‌ها پشتیبانی می‌کنند.

## **جمع‌بندی**

تغییرات مرتبط با Containerها، Iteratorها و Rangeها در ++C26 از نظر طراحی و توسعه کتابخانه‌های مدرن اهمیت زیادی دارند.

بخش مهمی از این تغییرات به‌جای معرفی ساختار داده یا الگوریتم کاملاً جدید، محدودیت‌های موجود در Standard Library را برطرف می‌کند.

مهم‌ترین دستاوردهای این تغییرات عبارت‌اند از:

| قابلیت  | دستاورد اصلی                                                                |
| ------- | --------------------------------------------------------------------------- |
| P2363R5 | تکمیل Heterogeneous Operations و کاهش ساخت Temporary Keyها                  |
| P1901R2 | امکان استفاده از `std::weak_ptr` در Unordered Containerها بر اساس Ownership |
| P2836R1 | بهبود Convertibility در `std::basic_const_iterator`                         |
| P2997R1 | حذف Common Reference Requirement غیرضروری از Indirectly Invocable Concepts  |
| P3349R0 | فراهم کردن امکان بهینه‌سازی Contiguous Iteratorها با Pointer Operations     |
| P3725R3 | بهبود Const Iteration و ایمن‌تر شدن استفاده از `filter_view`                |
| P3168R2 | تبدیل `std::optional` به Range با صفر یا یک عنصر                            |
| P2821R5 | اضافه شدن Bounds Checking به `std::span` از طریق `at()`                     |
| P2968R2 | مشخص شدن رفتار و نوع `std::ignore`                                          |
| P3567R2 | رفع مشکلات مشخصات و تکمیل عملیات Flat Containerها                           |

در مجموع، جهت‌گیری این تغییرات را می‌توان در سه هدف اصلی خلاصه کرد:

**اول، Generic Programming قدرتمندتر:** با کاهش محدودیت‌های غیرضروری Concepts و بهبود سازگاری Iteratorها و Rangeها.

**دوم، Performance بهتر:** با کاهش Temporary Objectها و فراهم کردن فرصت‌های بهینه‌سازی بیشتر برای پیاده‌سازی Standard Library.

**سوم، APIهای ایمن‌تر و قابل‌پیش‌بینی‌تر:** با بهبود Bounds Checking، Const-Correctness، Iterator Invalidation و مشخصات Containerها.

برای توسعه‌دهندگان حرفه‌ای ++C، ارزش اصلی این تغییرات در کنار هم قرار گرفتن آن‌هاست؛ زیرا امکان طراحی کتابخانه‌هایی با وابستگی کمتر به جزئیات پیاده‌سازی، سازگاری بیشتر با انواع داده و رفتار قابل‌پیش‌بینی‌تر را فراهم می‌کنند.

## **منابع و مراجع استانداردسازی**

برای مطالعه جزئیات فنی و متن اصلی Proposalها، منابع زیر پیشنهاد می‌شوند:

- [P2363R5 — Extending associative containers with the remaining heterogeneous overloads](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2363r5.html?utm_source=chatgpt.com)
- [P1901R2 — Enabling the Use of weak_ptr as Keys in Unordered Associative Containers](https://www.open-std.org/Jtc1/sc22/wg21/docs/papers/2023/p1901r2.html?utm_source=chatgpt.com)
- [P2836R1 — std::basic_const_iterator should follow its underlying type's convertibility](https://wg21.org/mailing/2023-07/p2836r1/?utm_source=chatgpt.com)
- [P2997R1 — Removing the common reference requirement from the indirectly invocable concepts](https://www9.open-std.org/JTC1/SC22/WG21/docs/papers/2024/p2997r1.html?utm_source=chatgpt.com)
- [P3349R0 — Converting contiguous iterators to pointers](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3349r0.html?utm_source=chatgpt.com)
- [P3725R3 — Filter View Extensions for Safer Use](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3725r3.pdf?utm_source=chatgpt.com)
- [P3168R2 — Give std::optional Range Support](https://www.open-std.org/Jtc1/SC22/WG21/docs/papers/2024/p3168r2.html?utm_source=chatgpt.com)
- [P2821R5 — span.at()](https://www.open-std.org/Jtc1/SC22/WG21/docs/papers/2023/p2821r5.html?utm_source=chatgpt.com)
- [P2968R2 — Make std::ignore a first-class object](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2968r2.html?utm_source=chatgpt.com)
- [P3567R2 — flat_meow Fixes](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3567r2.html?utm_source=chatgpt.com)

برای بررسی وضعیت پیاده‌سازی قابلیت‌ها در Compilerها و Standard Libraryهای مختلف نیز منابع زیر مفید هستند:

- [C++26 Compiler Support — cppreference](https://en.cppreference.com/w/cpp/compiler_support/26?utm_source=chatgpt.com)
- [WG21 — C++ Standards Committee](https://www.open-std.org/jtc1/sc22/wg21/?utm_source=chatgpt.com)
- [GCC — libstdc++](https://gcc.gnu.org/onlinedocs/libstdc++/?utm_source=chatgpt.com)
- [LLVM — libc++](https://libcxx.llvm.org/?utm_source=chatgpt.com)
- [Microsoft STL](https://github.com/microsoft/STL?utm_source=chatgpt.com)

**توجه:** Revision یک Proposal الزاماً به معنای پذیرش نهایی تمام محتوای آن نیست. برای استفاده در پروژه‌های Production، وضعیت نهایی هر تغییر، نسخه استاندارد مربوط و میزان پشتیبانی کتابخانه استاندارد مورد استفاده را جداگانه بررسی کنید.

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>