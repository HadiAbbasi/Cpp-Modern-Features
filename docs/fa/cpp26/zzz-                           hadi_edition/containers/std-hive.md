<div align="center">

[🇺🇸 English](../../en/cpp26/std-hive.md) | [🇮🇷 فارسی](./std-hive.md)

</div>

---

# **معرفی&#x20;**`std::hive`**&#x20;در ++C26**

## **مقدمه**

کانتینر `std::hive` یکی از قابلیت‌های جدید Standard Library در استاندارد ++C26 است که با هدف مدیریت کارآمد مجموعه‌هایی از اشیا، به‌خصوص در شرایطی که تعداد زیادی از عناصر به‌صورت مکرر ایجاد و حذف می‌شوند، طراحی شده است.

این کانتینر در هدر `<hive>` تعریف شده و از نظر دسته‌بندی، یک **Sequence Container** محسوب می‌شود؛ اما برخلاف کانتینرهایی مانند `std::vector`، عناصر آن الزاماً در یک فضای حافظه پیوسته قرار نمی‌گیرند و برخلاف `std::list` نیز برای هر عنصر یک Node مستقل با ساختار Linked List اختصاص نمی‌دهد.

ایده اصلی `std::hive` ترکیب چند ویژگی مهم است:

- حفظ آدرس حافظه عناصر تا زمانی که خود آن عناصر حذف نشده‌اند.
- امکان درج و حذف عناصر بدون جابه‌جایی عناصر موجود.
- استفاده مجدد از محل حافظه عناصری که قبلاً حذف شده‌اند.
- مدیریت حافظه در قالب مجموعه‌ای از Blockها یا Bucketها.
- فراهم کردن Iteration کارآمد، بدون نیاز به عبور از تمام خانه‌های خالی حافظه.

این ویژگی‌ها `std::hive` را به گزینه‌ای جذاب برای سیستم‌هایی تبدیل می‌کنند که در آن‌ها پایداری آدرس اشیا اهمیت دارد و عملیات Insertion و Erasure به‌صورت مکرر انجام می‌شود.

برای مثال، در یک Game Engine ممکن است هزاران Entity یا Component در طول اجرای برنامه ساخته و حذف شوند. اگر آدرس حافظه هر Component در بخش‌های مختلف سیستم ذخیره شده باشد، جابه‌جایی آن Component می‌تواند باعث نامعتبر شدن Pointerهای موجود شود. `std::hive` برای حل چنین مسئله‌ای طراحی شده است.

## **تاریخچه و جایگاه استانداردسازی**

قابلیت `std::hive` بر اساس پیشنهاد استانداردسازی [P0447R28 – Introduction of std::hive to the standard library](https://wg21.org/mailing/2024-12/p0447r28/?utm_source=chatgpt.com) به Standard Library اضافه شده است.

این پیشنهاد توسط Matt Bentley ارائه شده و بر اساس تجربه پیاده‌سازی کانتینر `plf::hive` شکل گرفته است.

مهم‌ترین اهداف طراحی این پیشنهاد عبارت‌اند از:

- فراهم کردن یک Container با قابلیت حفظ آدرس عناصر در طول عملیات معمول درج و حذف.
- کاهش هزینه Allocationهای مکرر در مقایسه با ساختارهایی مانند `std::list`.
- استفاده مجدد از حافظه عناصر حذف‌شده.
- ارائه عملکرد مناسب برای Iteration روی مجموعه‌ای از عناصر که ممکن است فضای ذخیره‌سازی آن‌ها دارای حفره‌های متعدد باشد.
- ایجاد یک Container استاندارد برای کاربردهایی که به Stability عناصر نیاز دارند.

از نظر نسخه استاندارد، `std::hive` بخشی از ++C26 است و جزو قابلیت‌های زبان نیست؛ بلکه یک قابلیت متعلق به Standard Library است.

مشخصات اصلی آن در هدر زیر قرار دارد:

```cpp
#include <hive>
```

تعریف اصلی این Template به شکل زیر است:

```cpp
namespace std {

    template<
        class T,
        class Allocator = std::allocator<T>
    >
    class hive;

}
```

همچنین نسخه مبتنی بر Polymorphic Allocator در Namespace مربوط به `std::pmr` ارائه شده است:

```cpp
namespace std::pmr {

    template<class T>
    using hive = std::hive<T, std::pmr::polymorphic_allocator<T>>;

}
```

برای بررسی پشتیبانی کتابخانه استاندارد از این قابلیت می‌توان از Feature-test Macro زیر استفاده کرد:

```cpp
#include <version>

#if defined(__cpp_lib_hive) && __cpp_lib_hive >= 202502L
    // std::hive is available
#endif
```

مقدار Feature-test Macro مربوط به این قابلیت برابر با `202502L` است. البته وجود این Macro باید در کنار پشتیبانی واقعی Compiler و Standard Library مورد استفاده بررسی شود.

## **معماری داخلی و نحوه سازمان‌دهی حافظه**

### **ساختار Bucket-based Storage**

مهم‌ترین تفاوت معماری `std::hive` با کانتینرهای متداول، نحوه سازمان‌دهی حافظه آن است.

در `std::vector`، عناصر در یک فضای حافظه پیوسته ذخیره می‌شوند. در `std::list`، هر عنصر معمولاً داخل یک Node مستقل قرار می‌گیرد و Nodeها از طریق Pointer به یکدیگر متصل می‌شوند.

اما `std::hive` حافظه را به مجموعه‌ای از Blockها تقسیم می‌کند که در طراحی این کانتینر با عنوان **Element Block** شناخته می‌شوند.

هر Element Block شامل چند Slot برای نگهداری عناصر است. تعداد Slotهای هر Block به تنظیمات ظرفیت Block و محدودیت‌های پیاده‌سازی بستگی دارد.

ساختار مفهومی آن را می‌توان به شکل زیر تصور کرد:

```plaintext
std::hive<T>
│
├── Element Block A
│   ├── Slot 0: Element
│   ├── Slot 1: Element
│   ├── Slot 2: Erased
│   ├── Slot 3: Element
│   └── Slot 4: Element
│
├── Element Block B
│   ├── Slot 0: Erased
│   ├── Slot 1: Element
│   ├── Slot 2: Element
│   ├── Slot 3: Erased
│   └── Slot 4: Element
│
└── Element Block C
    ├── Slot 0: Element
    ├── Slot 1: Element
    ├── Slot 2: Element
    ├── Slot 3: Element
    └── Slot 4: Erased
```

این نمودار صرفاً یک نمایش مفهومی است و اندازه واقعی Blockها، ساختار Metadata و نحوه اتصال آن‌ها به پیاده‌سازی Standard Library وابسته است.

### **مفهوم Slot و وضعیت عناصر**

هر Slot در یک Block می‌تواند در یکی از وضعیت‌های زیر قرار داشته باشد:

- **Occupied:** یک شیء زنده از نوع `T` در آن Slot ساخته شده است.
- **Erased:** شیء قبلی حذف شده و Slot برای استفاده مجدد در دسترس است.
- **Uninitialized:** هنوز شیئی در آن Slot ساخته نشده است.

نکته مهم این است که حذف یک عنصر به معنای حذف کل Block یا جابه‌جایی سایر عناصر نیست.

برای مثال، اگر Slot شماره ۲ از Block اول حذف شود، اشیای موجود در Slotهای دیگر همچنان در همان آدرس حافظه باقی می‌مانند.

### **مدیریت Skipfield**

یکی از مفاهیم مهم در طراحی `std::hive`، ساختاری به نام **Skipfield** است.

از آنجا که Blockها ممکن است شامل Slotهای خالی باشند، Iterator نباید هنگام پیمایش، تمام Slotهای حذف‌شده را به‌عنوان عناصر معتبر پردازش کند.

برای حل این مسئله، Skipfield اطلاعاتی درباره بخش‌های خالی حافظه نگهداری می‌کند تا Iterator بتواند از روی آن‌ها عبور کند.

به‌عنوان مثال:

```plaintext
Physical Slots:

[ A ][ B ][ X ][ X ][ X ][ C ][ D ][ X ][ E ]

Skipfield:

[ 0 ][ 0 ][ 3 ][ 0 ][ 0 ][ 0 ][ 0 ][ 1 ][ 0 ]

Logical Iteration:

A → B → C → D → E
```

در این مثال، سه Slot حذف‌شده متوالی به‌صورت یک بخش خالی در نظر گرفته شده‌اند.

مقدارهای نشان‌داده‌شده در Skipfield صرفاً برای توضیح مفهوم هستند و نباید به‌عنوان نمایش دقیق Metadata در تمام پیاده‌سازی‌ها در نظر گرفته شوند.

این ساختار باعث می‌شود Iterator بتواند بخش‌های خالی را بدون بررسی تک‌تک Slotهای آن‌ها رد کند.

در نتیجه، وجود حفره‌های متعدد در حافظه لزوماً به معنای انجام تعداد زیادی عملیات اضافی برای هر عنصر در Iteration نیست.

### **استفاده مجدد از حافظه عناصر حذف‌شده**

یکی از مهم‌ترین قابلیت‌های `std::hive`، Reuse کردن Slotهایی است که قبلاً برای نگهداری عناصر استفاده شده‌اند.

فرض کنید یک Container شامل پنج عنصر باشد:

```cpp
#include <hive>
#include <iostream>

int main() {
    std::hive<int> values;

    for (int i = 1; i <= 5; ++i) {
        values.insert(i);
    }

    auto it = values.begin();
    std::advance(it, 2);

    values.erase(it);

    values.insert(100);

    for (int value : values) {
        std::cout << value << ' ';
    }
}
```

در این مثال، عنصر حذف‌شده از مجموعه خارج می‌شود و محل حافظه آن می‌تواند برای ساخت عنصر جدید مورد استفاده قرار بگیرد.

اما نکته مهم این است که محل درج عنصر جدید در `std::hive` مشخص نیست.

بنابراین نباید فرض کرد که عنصر جدید حتماً در همان Slot حذف‌شده قرار می‌گیرد یا در انتهای Container درج می‌شود.

این رفتار به مدیریت داخلی Blockها و Slotهای آزاد وابسته است.

در واقع، هدف `std::hive` حفظ ترتیب منطقی درج عناصر نیست؛ بلکه حفظ اشیای موجود و امکان استفاده مجدد از حافظه آن‌ها است.

### **مفهوم Active Block و Reserved Block**

در مدیریت حافظه `std::hive` دو مفهوم مهم وجود دارد:

**Active Block:** بلوکی که حداقل یک عنصر زنده در آن قرار دارد.

**Reserved Block:** بلوکی که حافظه آن تخصیص داده شده است، اما در حال حاضر برای نگهداری عناصر فعال استفاده نمی‌شود.

زمانی که تمام عناصر یک Active Block حذف شوند، پیاده‌سازی می‌تواند آن Block را آزاد کند یا آن را به‌عنوان Reserved Block نگه دارد.

در صورت استفاده مجدد، یک Reserved Block می‌تواند دوباره به Active Block تبدیل شود.

این رفتار به کاهش تعداد Allocationهای مکرر کمک می‌کند.

نکته مهم این است که استاندارد، نگهداری همیشگی Blockهای خالی را تضمین نمی‌کند. بنابراین نباید برای رفتار دقیق حافظه پس از Erasure به یک پیاده‌سازی خاص وابسته شد.

## **پایداری آدرس و مدل Iterator**

### **مفهوم Stable Address**

یکی از دلایل اصلی استفاده از `std::hive`، ویژگی **Address Stability** است.

در این Container، عملیات معمول Insertion باعث جابه‌جایی عناصر موجود نمی‌شود.

برای مثال:

```cpp
#include <hive>
#include <cassert>

struct Entity {
    int id;
};

int main() {
    std::hive<Entity> entities;

    auto it = entities.emplace(Entity{10});

    Entity* ptr = std::addressof(*it);

    entities.emplace(Entity{20});
    entities.emplace(Entity{30});

    assert(ptr == std::addressof(*it));
    assert(ptr->id == 10);
}
```

در این مثال، با اضافه شدن عناصر جدید، آدرس حافظه عنصر اول تغییر نمی‌کند.

همچنین عملیات معمول Erasure روی عناصر دیگر، آدرس عنصر اول را تغییر نمی‌دهد.

این ویژگی برای سیستم‌هایی که Pointerهای عناصر در بخش‌های مختلف برنامه نگهداری می‌شوند بسیار ارزشمند است.

البته پایداری آدرس به معنای پایداری همیشگی Pointer نیست. اگر خود عنصر حذف شود، Pointer و Reference مربوط به آن دیگر معتبر نیستند.

### **مدل Iterator**

Iteratorهای `std::hive` از نوع Bidirectional Iterator هستند.

بنابراین عملیات پیمایش رو به جلو و عقب امکان‌پذیر است:

```cpp
#include <hive>
#include <iostream>

int main() {
    std::hive<int> values{10, 20, 30, 40};

    for (auto it = values.begin(); it != values.end(); ++it) {
        std::cout << *it << '\n';
    }

    for (auto it = values.rbegin(); it != values.rend(); ++it) {
        std::cout << *it << '\n';
    }
}
```

از آنجا که حافظه عناصر پیوسته نیست، Iteratorهای این Container از نوع Random Access یا Contiguous Iterator نیستند.

در نتیجه، عملیات زیر برای آن قابل استفاده نیستند:

```cpp
// Invalid: hive iterators are not random-access iterators
// auto it = values.begin() + 3;
```

برای حرکت چند عنصر می‌توان از الگوریتم‌هایی مانند `std::advance` استفاده کرد:

```cpp
auto it = values.begin();

std::advance(it, 3);
```

هزینه این عملیات خطی نسبت به تعداد گام‌های پیمایش است.

### **ترتیب Iteration**

ترتیب پیمایش `std::hive` باید از ترتیب فیزیکی عناصر در حافظه متمایز در نظر گرفته شود.

این Container تضمین نمی‌کند که عنصر جدید در انتهای عناصر موجود قرار بگیرد.

همچنین نباید انتظار داشت که ترتیب عناصر پس از ترکیبی از عملیات Insertion و Erasure مانند `std::vector` قابل پیش‌بینی باشد.

برای مثال، این فرض اشتباه است:

```cpp
std::hive<int> values;

values.insert(10);
values.insert(20);
values.insert(30);

// Do not assume that the last inserted element is at the back.
```

در عین حال، عملیات ساخت یا Assign کردن Container از یک Range، Initializer List یا Container دیگر، ترتیب عناصر ورودی را حفظ می‌کند.

این تفاوت میان Range Construction و عملیات معمول Insertion مهم است.

### **قوانین Invalidation**

یکی از مهم‌ترین موضوعات هنگام استفاده از `std::hive`، شناخت دقیق Iterator Invalidation است.

قواعد اصلی به شکل زیر هستند:

| عملیات           | Iterator عناصر موجود         | Pointer و Reference عناصر موجود | `end()`                         |
| ---------------- | ---------------------------- | ------------------------------- | ------------------------------- |
| `emplace`        | معتبر                        | معتبر                           | نامعتبر                         |
| `insert`         | معتبر                        | معتبر                           | نامعتبر                         |
| `erase` یک عنصر  | معتبر، به‌جز عنصر حذف‌شده    | معتبر، به‌جز عنصر حذف‌شده       | اگر آخرین عنصر حذف شود، نامعتبر |
| `erase` یک Range | معتبر، به‌جز عناصر حذف‌شده   | معتبر، به‌جز عناصر حذف‌شده      | در صورت حذف آخرین عنصر، نامعتبر |
| `clear`          | نامعتبر                      | نامعتبر                         | نامعتبر                         |
| `reserve`        | معتبر                        | معتبر                           | معتبر                           |
| `trim_capacity`  | معتبر                        | معتبر                           | معتبر                           |
| `shrink_to_fit`  | در صورت Reallocation نامعتبر | در صورت Reallocation نامعتبر    | در صورت Reallocation نامعتبر    |
| `reshape`        | در صورت Reallocation نامعتبر | در صورت Reallocation نامعتبر    | در صورت Reallocation نامعتبر    |
| `sort`           | نامعتبر                      | نامعتبر                         | نامعتبر                         |

در جدول بالا، منظور از Iteratorهای معتبر، Iteratorهایی است که پیش از عملیات به عناصر حذف‌شده یا خود `end()` اشاره نمی‌کرده‌اند؛ جزئیات هر عملیات باید با مشخصات همان تابع بررسی شود.

چند نکته مهم:

- در Insertion، Iteratorهای عناصر موجود معتبر می‌مانند، اما Iterator قبلی `end()` معتبر نیست.
- در Erasure، Iterator و Reference مربوط به عناصر حذف‌شده نامعتبر می‌شوند.
- اگر آخرین عنصر حذف شود، `end()` نیز نامعتبر می‌شود.
- عملیات `reserve` باعث جابه‌جایی عناصر موجود نمی‌شود.
- عملیات `shrink_to_fit` و `reshape` ممکن است باعث Reallocation شوند.
- عملیات `sort` عناصر را در Slotهای مختلف جابه‌جا می‌کند و نباید Pointer یا Reference قبلی را به‌عنوان Handle پایدار به همان شیء منطقی در نظر گرفت.

توجه کنید که حتی اگر یک Pointer پس از Erasure همچنان به همان آدرس عددی اشاره کند، آن آدرس دیگر یک شیء زنده از نوع `T` را در خود ندارد. استفاده از آن به‌عنوان Pointer معتبر به عنصر حذف‌شده مجاز نیست.

## **بررسی API و عملیات اصلی**

### **درج عناصر با Insertion**

در `std::hive` عملیات درج عنصر از طریق `insert` و `emplace` انجام می‌شود.

تفاوت اصلی این دو تابع مشابه سایر کانتینرهای استاندارد است:

- `insert` یک شیء موجود را به Container اضافه می‌کند.
- `emplace` شیء جدید را مستقیماً در محل ذخیره‌سازی Container می‌سازد.

نمونه استفاده از `insert`:

```cpp
#include <hive>
#include <iostream>
#include <string>

int main() {
    std::hive<std::string> names;

    names.insert("Alice");
    names.insert("Bob");

    std::string name = "Charlie";
    names.insert(std::move(name));

    for (const auto& value : names) {
        std::cout << value << '\n';
    }
}
```

نمونه استفاده از `emplace`:

```cpp
#include <hive>
#include <string>

struct Player {
    std::string name;
    int health;

    Player(std::string n, int h)
        : name(std::move(n)), health(h) {}
};

int main() {
    std::hive<Player> players;

    players.emplace("Alice", 100);
    players.emplace("Bob", 80);
}
```

در این مثال، Constructor مربوط به `Player` با آرگومان‌های ارسال‌شده فراخوانی می‌شود.

تابع `emplace` یک Iterator به عنصر ساخته‌شده برمی‌گرداند.

از آنجا که محل درج مشخص نیست، استفاده از `emplace_hint` برای تعیین موقعیت درج، مزیت مشابه Containerهایی مانند `std::set` ندارد. پارامتر Hint در این تابع برای سازگاری API ارائه شده و نادیده گرفته می‌شود.

```cpp
auto it = players.emplace_hint(players.begin(), "Charlie", 90);
```

### **درج مجموعه‌ای از عناصر**

علاوه بر درج تک‌عنصری، `std::hive` از Overloadهای مختلف `insert` پشتیبانی می‌کند.

از جمله:

- درج با Initializer List
- درج با Iterator Range
- درج تعداد مشخصی از یک مقدار
- درج از طریق `insert_range` که از C++23 به Standard Library اضافه شده و برای `std::hive` در C++26 در دسترس است.

نمونه:

```cpp
#include <hive>
#include <vector>

int main() {
    std::hive<int> values;

    values.insert({10, 20, 30});

    std::vector<int> source{40, 50, 60};

    values.insert(source.begin(), source.end());

    values.insert(3, 100);

    std::vector<int> more_values{70, 80, 90};

    values.insert_range(more_values);
}
```

توجه داشته باشید که Range Insertion به معنای حفظ موقعیت عناصر در Container مقصد نیست. عملیات درج عادی `std::hive` محل قرارگیری عناصر جدید را مشخص نمی‌کند.

### **حذف عناصر با Erasure**

برای حذف یک عنصر می‌توان از `erase` استفاده کرد.

```cpp
#include <hive>
#include <iostream>

int main() {
    std::hive<int> values{10, 20, 30, 40, 50};

    auto it = values.begin();

    std::advance(it, 2);

    values.erase(it);

    for (int value : values) {
        std::cout << value << ' ';
    }
}
```

تابع `erase` یک Iterator به موقعیت بعد از عنصر حذف‌شده برمی‌گرداند.

این ویژگی امکان نوشتن حلقه‌های ایمن برای حذف عناصر را فراهم می‌کند:

```cpp
#include <hive>
#include <iostream>

int main() {
    std::hive<int> values{1, 2, 3, 4, 5, 6, 7, 8};

    for (auto it = values.begin(); it != values.end();) {
        if (*it % 2 == 0) {
            it = values.erase(it);
        } else {
            ++it;
        }
    }

    for (int value : values) {
        std::cout << value << ' ';
    }
}
```

در این مثال، تنها Iterator مربوط به عنصر حذف‌شده نامعتبر می‌شود و Iterator بازگشتی از `erase` برای ادامه پیمایش استفاده می‌شود.

این الگو از افزایش Iterator نامعتبر جلوگیری می‌کند.

### **حذف با Predicate**

برای حذف تمام عناصری که یک شرط مشخص دارند، می‌توان از `std::erase_if` استفاده کرد.

```cpp
#include <hive>
#include <iostream>

struct Entity {
    int id;
    bool active;
};

int main() {
    std::hive<Entity> entities{
        {1, true},
        {2, false},
        {3, true},
        {4, false}
    };

    std::erase_if(entities, [](const Entity& entity) {
        return !entity.active;
    });

    for (const auto& entity : entities) {
        std::cout << entity.id << '\n';
    }
}
```

تابع `std::erase_if` در C++26 برای `std::hive` ارائه شده است.

در مقایسه با Erase-Remove Idiom مورد استفاده برای `std::vector`، نیازی به جابه‌جایی عناصر باقی‌مانده وجود ندارد.

### **پاک‌سازی کامل با Clear**

برای حذف تمام عناصر می‌توان از `clear` استفاده کرد:

```cpp
std::hive<int> values{10, 20, 30, 40};

values.clear();
```

این عملیات تمام اشیای موجود را از بین می‌برد و Iteratorها، Pointerها و Referenceهای مربوط به عناصر قبلی را نامعتبر می‌کند.

نکته مهم این است که `clear` با نابود کردن اشیا، لزوماً به معنای آزاد کردن تمام حافظه تخصیص‌یافته نیست.

مدیریت Blockهای خالی و ظرفیت باقی‌مانده به سیاست مدیریت حافظه Container وابسته است.

بنابراین، اگر هدف آزاد کردن حافظه رزروشده نیز باشد، باید از عملیات مدیریت ظرفیت استفاده کرد.

## **مدیریت ظرفیت و Allocation**

### **مفهوم Capacity**

در `std::hive` دو مقدار `size()` و `capacity()` اطلاعات متفاوتی ارائه می‌کنند.

- `size()` تعداد عناصر زنده موجود در Container را برمی‌گرداند.
- `capacity()` تعداد عناصری را نشان می‌دهد که Container با حافظه تخصیص‌یافته فعلی می‌تواند نگهداری کند، بدون آنکه به Allocation جدید نیاز داشته باشد.

برای مثال:

```cpp
#include <hive>
#include <iostream>

int main() {
    std::hive<int> values;

    values.insert(100, 42);

    std::cout << "Size: " << values.size() << '\n';
    std::cout << "Capacity: " << values.capacity() << '\n';
}
```

در این مثال، مقدار `capacity()` حداقل به اندازه تعداد عناصر درج‌شده خواهد بود، اما ممکن است به دلیل اندازه Blockها بزرگ‌تر باشد.

توجه کنید که Capacity در `std::hive` به معنای تعداد Slotهای فیزیکی موجود در Blockهای تخصیص‌یافته است، نه تعداد عناصر زنده.

بنابراین، اگر برخی عناصر حذف شوند، ممکن است `size()` کاهش پیدا کند، در حالی که `capacity()` بدون تغییر باقی بماند.

### **رزرو حافظه با Reserve**

تابع `reserve` برای تخصیص حافظه مورد نیاز پیش از Insertionهای آینده استفاده می‌شود.

```cpp
#include <hive>
#include <iostream>

int main() {
    std::hive<int> values;

    values.reserve(10000);

    std::cout << values.capacity() << '\n';

    for (int i = 0; i < 10000; ++i) {
        values.insert(i);
    }
}
```

عملیات `reserve` حافظه مورد نیاز برای نگهداری حداقل تعداد مشخصی از عناصر را فراهم می‌کند.

ویژگی‌های مهم آن عبارت‌اند از:

- مقدار `size()` تغییر نمی‌کند.
- ظرفیت به حداقل مقدار درخواست‌شده می‌رسد.
- Blockهای رزروشده برای Insertionهای بعدی آماده می‌شوند.
- Pointerها، Referenceها و Iteratorهای عناصر موجود معتبر می‌مانند.
- Iterator مربوط به `end()` نیز معتبر می‌ماند.

برخلاف `std::vector`، استفاده از `reserve` در `std::hive` به معنای تخصیص یک آرایه پیوسته نیست.

### **کاهش حافظه با Shrink To Fit**

تابع `shrink_to_fit` برای درخواست کاهش حافظه مصرفی Container استفاده می‌شود.

```cpp
std::hive<int> values;

values.insert(10000, 42);

std::erase_if(values, [](int value) {
    return value == 42;
});

values.shrink_to_fit();
```

این تابع یک Non-binding Request است؛ یعنی پیاده‌سازی ملزم نیست درخواست را به‌طور کامل اجرا کند.

اگر Reallocation انجام شود:

- عناصر ممکن است به Blockهای جدید منتقل شوند.
- ترتیب عناصر ممکن است تغییر کند.
- تمام Pointerها، Referenceها و Iteratorهای قبلی، از جمله `end()`، نامعتبر می‌شوند.

در نتیجه، نباید از `shrink_to_fit` در زمانی استفاده کرد که به حفظ آدرس عناصر وابسته هستیم، مگر آنکه آماده مدیریت مجدد Handleها باشیم.

### **آزادسازی Blockهای رزروشده با Trim Capacity**

تابع `trim_capacity` امکان کنترل دقیق‌تری روی حافظه رزروشده فراهم می‌کند.

```cpp
std::hive<int> values;

values.insert(1000, 10);

std::erase_if(values, [](int value) {
    return value == 10;
});

values.trim_capacity();
```

این تابع تمام Reserved Blockها را آزاد می‌کند و Capacity را کاهش می‌دهد.

همچنین Overload دیگری دارد که یک ظرفیت هدف دریافت می‌کند:

```cpp
values.trim_capacity(500);
```

در این حالت، اگر ظرفیت فعلی بیشتر از مقدار درخواست‌شده باشد، Reserved Blockها تا جایی آزاد می‌شوند که Capacity به مقداری کمتر از مقدار هدف کاهش پیدا نکند.

نکته مهم این است که برخلاف `shrink_to_fit`، عملیات `trim_capacity` باعث جابه‌جایی عناصر فعال نمی‌شود.

بنابراین، Pointerها، Referenceها و Iteratorهای عناصر فعال معتبر باقی می‌مانند.

البته Capacity نهایی الزاماً دقیقاً برابر مقدار درخواست‌شده نیست، زیرا حافظه در واحد Block مدیریت می‌شود.

### **تنظیم اندازه Blockها با Hive Limits**

یکی از قابلیت‌های پیشرفته `std::hive`، امکان کنترل محدوده ظرفیت Element Blockها است.

برای این منظور، ساختار `std::hive_limits` ارائه شده است:

```cpp
#include <hive>

int main() {
    std::hive_limits limits{100, 500};

    std::hive<int> values{limits};
}
```

این ساختار دو مقدار اصلی دارد:

- `min`: حداقل ظرفیت مجاز برای Block
- `max`: حداکثر ظرفیت مجاز برای Block

این مقادیر برای کنترل اندازه Blockها استفاده می‌شوند، نه تعیین حداقل و حداکثر تعداد کل عناصر Container.

همچنین `std::hive` قابلیت‌های زیر را برای مدیریت Block Capacity ارائه می‌کند:

```cpp
auto current = values.block_capacity_limits();

auto defaults = std::hive<int>::block_capacity_default_limits;

auto hard_limits = std::hive<int>::block_capacity_hard_limits;

bool valid = std::hive<int>::is_within_hard_limits(
    std::hive_limits{100, 500}
);
```

در این API:

- `block_capacity_limits()` محدوده فعلی Blockها را گزارش می‌کند.
- `block_capacity_default_limits` محدوده پیش‌فرض پیاده‌سازی را ارائه می‌دهد.
- `block_capacity_hard_limits` محدودیت‌های سخت مجاز را مشخص می‌کند.
- `is_within_hard_limits()` معتبر بودن محدوده پیشنهادی را بررسی می‌کند.

محدودیت‌های سخت به محدودیت‌های Allocator نیز وابسته هستند؛ بنابراین نباید مقادیر ثابتی را برای تمام پیاده‌سازی‌ها فرض کرد.

### **تغییر ساختار Blockها با Reshape**

تابع `reshape` برای تغییر محدوده ظرفیت Blockها در یک Container موجود استفاده می‌شود.

```cpp
std::hive<int> values;

values.insert(5000, 42);

values.reshape(std::hive_limits{200, 800});
```

این تابع در صورت نیاز، عناصر موجود را به Blockهای جدید منتقل می‌کند تا ظرفیت Blockها با محدوده جدید سازگار شود.

ویژگی‌های مهم آن:

- مقدار `size()` تغییر نمی‌کند.
- مقدار `capacity()` ممکن است تغییر کند.
- ترتیب عناصر ممکن است تغییر کند.
- در صورت Reallocation، تمام Pointerها، Referenceها و Iteratorها نامعتبر می‌شوند.
- اگر Reallocation اتفاق نیفتد، Handleهای موجود معتبر باقی می‌مانند.

از نظر هزینه، این عملیات می‌تواند نسبت به تعداد Blockها و تعداد عناصر منتقل‌شده هزینه‌بر باشد.

بنابراین، `reshape` بیشتر برای تنظیم ساختار حافظه در مراحل مشخصی از اجرای برنامه مناسب است، نه برای استفاده مکرر در مسیرهای حساس به Performance.

## **عملیات پیشرفته و قابلیت‌های تکمیلی**

### **انتقال عناصر با Splice**

یکی از قابلیت‌های جالب `std::hive`، تابع `splice` است.

این تابع تمام عناصر یک `std::hive` دیگر را به Container مقصد منتقل می‌کند.

```cpp
#include <hive>
#include <iostream>

int main() {
    std::hive<int> first{10, 20, 30};
    std::hive<int> second{40, 50, 60};

    first.splice(second);

    std::cout << first.size() << '\n';
    std::cout << second.size() << '\n';
}
```

پس از اجرای عملیات:

- تمام عناصر `second` به `first` منتقل می‌شوند.
- Container مبدأ خالی می‌شود.
- اشیا Copy یا Move نمی‌شوند.
- Blockهای فعال به ساختار Container مقصد متصل می‌شوند.
- Iteratorها و Referenceهای عناصر منتقل‌شده معتبر باقی می‌مانند.
- Iterator قبلی `end()` برای هر دو Container نامعتبر می‌شود.

این قابلیت از نظر معماری بسیار ارزشمند است؛ زیرا انتقال مجموعه‌ای از عناصر بدون جابه‌جایی خود اشیا انجام می‌شود.

اما چند محدودیت مهم وجود دارد:

- Allocator دو Container باید برابر باشد؛ در غیر این صورت رفتار Undefined است.
- Blockهای فعال Container مبدأ باید با محدوده ظرفیت Blockهای مقصد سازگار باشند.
- Reserved Blockهای Container مبدأ منتقل نمی‌شوند.
- عملیات ممکن است به دلیل Allocation یا محدودیت‌های ظرفیت با Exception مواجه شود.

بنابراین، پیش از استفاده از `splice` باید سازگاری Allocator و Block Limits بررسی شود.

### **حذف عناصر تکراری با Unique**

تابع `unique` برای حذف عناصر تکراری مجاور استفاده می‌شود.

```cpp
#include <hive>
#include <iostream>

int main() {
    std::hive<int> values{1, 1, 2, 2, 2, 3, 3, 4};

    auto removed = values.unique();

    std::cout << "Removed: " << removed << '\n';

    for (int value : values) {
        std::cout << value << ' ';
    }
}
```

در این مثال، عناصر تکراری مجاور حذف می‌شوند.

نکته مهم این است که `unique` مانند `std::unique` تمام مقادیر تکراری را در کل Container حذف نمی‌کند؛ بلکه فقط عناصر تکراری مجاور را حذف می‌کند.

همچنین می‌توان Predicate سفارشی ارسال کرد:

```cpp
struct Item {
    int category;
    int id;
};

std::hive<Item> items{
    {1, 10},
    {1, 20},
    {2, 30},
    {2, 40}
};

items.unique([](const Item& lhs, const Item& rhs) {
    return lhs.category == rhs.category;
});
```

در این مثال، عناصر مجاور با Category یکسان، از یک گروه در نظر گرفته می‌شوند.

### **مرتب‌سازی عناصر با Sort**

`std::hive` یک تابع Member به نام `sort` نیز ارائه می‌کند.

```cpp
#include <hive>
#include <iostream>

int main() {
    std::hive<int> values{50, 10, 40, 20, 30};

    values.sort();

    for (int value : values) {
        std::cout << value << ' ';
    }
}
```

همچنین می‌توان Comparator سفارشی تعریف کرد:

```cpp
values.sort([](int lhs, int rhs) {
    return lhs > rhs;
});
```

تفاوت مهم این تابع با الگوریتم `std::sort` این است که Iteratorهای `std::hive` از نوع Random Access نیستند و در نتیجه نمی‌توان الگوریتم `std::sort` را مستقیماً روی آن‌ها اجرا کرد.

تابع Member مربوط به `sort` برای کار با ساختار داخلی `std::hive` طراحی شده است.

این عملیات می‌تواند عناصر را بین Slotها جابه‌جا کند؛ بنابراین نباید Pointerها، Referenceها یا Iteratorهای قبلی را پس از Sort معتبر فرض کرد.

اگر آدرس اشیا برای سیستم اهمیت دارد، Sort کردن مستقیم Container انتخاب مناسبی نیست.

### **بازیابی Iterator از Pointer با Get Iterator**

یکی از قابلیت‌های خاص `std::hive`، تابع `get_iterator` است.

این تابع امکان تبدیل Pointer یک عنصر به Iterator مربوط به همان عنصر را فراهم می‌کند.

```cpp
#include <hive>
#include <cassert>

struct Entity {
    int id;
};

int main() {
    std::hive<Entity> entities;

    auto it = entities.emplace(Entity{100});

    Entity* ptr = std::addressof(*it);

    auto recovered = entities.get_iterator(ptr);

    assert(recovered == it);
}
```

این قابلیت برای سیستم‌هایی که Pointerهای عناصر را در بخش‌های مختلف برنامه نگهداری می‌کنند مفید است.

برای مثال، ممکن است یک سیستم فقط Pointer یک Entity را داشته باشد و بعداً نیاز پیدا کند Iterator آن را برای استفاده در عملیات Container بازیابی کند.

پیچیدگی `get_iterator` نسبت به تعداد Active Blockها خطی است؛ بنابراین نباید آن را یک عملیات Constant-time فرض کرد.

نکته مهم این است که اگر Pointer به عنصری متعلق به Container مورد نظر اشاره نکند، رفتار Undefined خواهد بود.

همچنین `get_iterator` نمی‌تواند Pointer مربوط به یک عنصر حذف‌شده را به Iterator معتبر تبدیل کند.

## **مقایسه با کانتینرهای استاندارد دیگر**

انتخاب `std::hive` زمانی منطقی است که نیازهای برنامه با ویژگی‌های خاص آن مطابقت داشته باشند.

برای درک بهتر جایگاه آن، باید رفتار آن را با `std::vector`، `std::list` و `std::deque` مقایسه کنیم.

### **مقایسه با Vector**

کانتینر `std::vector` برای نگهداری مجموعه‌ای از عناصر با حافظه پیوسته طراحی شده است.

این ساختار باعث می‌شود Iteration و دسترسی Random Access بسیار سریع باشند.

اما درج عنصر در Vector ممکن است باعث Reallocation و جابه‌جایی عناصر شود.

حتی اگر Reallocation اتفاق نیفتد، درج یا حذف در موقعیت‌های میانی می‌تواند باعث جابه‌جایی عناصر بعدی شود.

در مقابل، `std::hive` عناصر موجود را هنگام Insertion و Erasure معمول جابه‌جا نمی‌کند.

| ویژگی                         | `std::vector`     | `std::hive`              |
| ----------------------------- | ----------------- | ------------------------ |
| حافظه پیوسته                  | بله               | خیر                      |
| Random Access                 | بله               | خیر                      |
| Contiguous Iterator           | بله               | خیر                      |
| پایداری آدرس هنگام Insertion  | محدود             | بالا                     |
| حذف بدون جابه‌جایی عناصر دیگر | خیر               | بله                      |
| استفاده مجدد از Slot حذف‌شده  | به‌صورت عمومی خیر | بله                      |
| Cache Locality                | بسیار خوب         | وابسته به ساختار Blockها |
| مناسب برای دسترسی با Index    | بله               | خیر                      |

برای مثال، اگر نیاز به پردازش میلیون‌ها عنصر به‌صورت متوالی و استفاده از SIMD داشته باشیم، `std::vector` معمولاً انتخاب بهتری است.

اما اگر تعداد عناصر به‌طور مداوم تغییر کند و Pointerهای آن‌ها باید معتبر بمانند، `std::hive` می‌تواند گزینه مناسب‌تری باشد.

### **مقایسه با List**

کانتینر `std::list` از ساختار Doubly Linked List استفاده می‌کند.

هر عنصر معمولاً در یک Node مستقل قرار می‌گیرد که شامل داده و اطلاعات اتصال به Nodeهای دیگر است.

این ساختار امکان Insertion و Erasure بدون جابه‌جایی عناصر دیگر را فراهم می‌کند.

`std::hive` نیز چنین قابلیتی دارد، اما نحوه مدیریت حافظه آن متفاوت است.

| ویژگی                        | `std::list`          | `std::hive`             |
| ---------------------------- | -------------------- | ----------------------- |
| ساختار حافظه                 | Nodeهای مستقل        | Element Block           |
| پایداری آدرس عناصر           | بله                  | بله                     |
| درج و حذف معمول              | Constant-time        | Constant-time           |
| حافظه Metadata               | معمولاً برای هر Node | مدیریت Block و Slot     |
| Locality                     | معمولاً ضعیف‌تر      | معمولاً بهتر            |
| Random Access                | خیر                  | خیر                     |
| استفاده مجدد از Slot حذف‌شده | وابسته به Allocator  | بخشی از طراحی Container |

یکی از مزیت‌های اصلی `std::hive` کاهش سربار ناشی از Allocation مستقل برای هر عنصر است.

در `std::list`، تخصیص حافظه برای هر Node می‌تواند هزینه Allocation و Fragmentation را افزایش دهد.

در `std::hive`، چند عنصر در یک Block قرار می‌گیرند و Allocation در سطح Block انجام می‌شود.

البته این موضوع به معنای برتری مطلق `std::hive` در تمام سناریوها نیست.

برای مثال، اگر برنامه به Splice در سطح Node یا عملیات خاص Linked List نیاز داشته باشد، `std::list` ممکن است انتخاب طبیعی‌تری باشد.

### **مقایسه با Deque**

کانتینر `std::deque` نیز مانند `std::hive` از یک فضای حافظه واحد و پیوسته استفاده نمی‌کند.

در Deque، عناصر معمولاً در چندین Block ذخیره می‌شوند و یک ساختار مدیریتی برای دسترسی به Blockها وجود دارد.

تفاوت اصلی این است که `std::deque` برای دسترسی Random Access و عملیات در دو انتهای Container طراحی شده است.

در حالی که `std::hive` برای پایداری آدرس و درج و حذف مکرر عناصر طراحی شده است.

| ویژگی                        | `std::deque`                | `std::hive`                 |
| ---------------------------- | --------------------------- | --------------------------- |
| Random Access                | بله                         | خیر                         |
| حافظه پیوسته                 | خیر                         | خیر                         |
| درج و حذف در دو انتها        | کارآمد                      | محل درج نامشخص              |
| پایداری آدرس عناصر           | محدود به قواعد Invalidation | بالا در عملیات معمول        |
| استفاده مجدد از Slot حذف‌شده | تضمین عمومی ندارد           | بله، به‌عنوان بخشی از طراحی |
| Iteration                    | Random Access               | Bidirectional               |

در `std::deque`، درج در ابتدا و انتها معمولاً کارآمد است؛ اما Iteratorها ممکن است نامعتبر شوند.

همچنین نباید پایداری آدرس تمام عناصر را در تمام عملیات Deque فرض کرد.

در مقابل، `std::hive` برای حفظ آدرس عناصر موجود در عملیات معمول Insertion و Erasure طراحی شده است.

### **مقایسه کلی عملکرد و حافظه**

جدول زیر تفاوت‌های معماری این چهار Container را خلاصه می‌کند:

| معیار                              | Vector                 | List                | Deque             | Hive |
| ---------------------------------- | ---------------------- | ------------------- | ----------------- | ---- |
| حافظه پیوسته                       | بله                    | خیر                 | خیر               | خیر  |
| Random Access                      | بله                    | خیر                 | بله               | خیر  |
| Bidirectional Iteration            | بله                    | بله                 | بله               | بله  |
| Stable Address در Insertion معمول  | خیر، در صورت جابه‌جایی | بله                 | محدود             | بله  |
| حذف بدون جابه‌جایی عناصر دیگر      | خیر                    | بله                 | وابسته به موقعیت  | بله  |
| Allocation مستقل برای هر عنصر      | خیر                    | معمولاً بله         | خیر               | خیر  |
| استفاده مجدد از فضای عناصر حذف‌شده | محدود                  | وابسته به Allocator | تضمین عمومی ندارد | بله  |
| مناسب برای Index-based Access      | بله                    | خیر                 | بله               | خیر  |

از نظر حافظه، باید توجه داشت که هیچ‌یک از این ویژگی‌ها به‌تنهایی تضمین‌کننده مصرف حافظه کمتر نیست.

اندازه عناصر، تعداد عناصر حذف‌شده، اندازه Blockها، Metadata مورد نیاز و سیاست Allocator همگی بر مصرف حافظه تأثیر دارند.

## **تحلیل Memory Overhead و Cache Locality**

### **سربار حافظه در Hive**

یکی از اهداف طراحی `std::hive` کاهش سربار حافظه در مقایسه با ساختارهایی مانند Linked List است.

در `std::list`، هر Node علاوه بر داده اصلی، به اطلاعاتی مانند Pointer مربوط به Node قبلی و بعدی نیاز دارد.

در `std::hive`، اطلاعات مدیریتی در سطح Block و Slot سازمان‌دهی می‌شوند.

این ساختار می‌تواند سربار حافظه را کاهش دهد، به‌خصوص زمانی که تعداد عناصر زیاد باشد.

بااین‌حال، `std::hive` نیز به حافظه اضافی برای موارد زیر نیاز دارد:

- Skipfield
- Metadata مربوط به Blockها
- اطلاعات مدیریت Slotهای آزاد
- Pointerها و ساختارهای ارتباطی Blockها
- فضای رزروشده‌ای که هنوز عنصر فعالی در آن قرار ندارد.

بنابراین، مصرف حافظه واقعی به نوع داده، اندازه Blockها و میزان Fragmentation بستگی دارد.

### **بررسی Cache Locality**

یکی از مزیت‌های احتمالی `std::hive` نسبت به `std::list`، Cache Locality بهتر است.

در `std::list`، عناصر ممکن است در نقاط کاملاً متفاوتی از Heap قرار گرفته باشند.

در نتیجه، پیمایش عناصر می‌تواند باعث Cache Missهای متعدد شود.

در `std::hive`، چندین عنصر در یک Block قرار می‌گیرند و احتمال قرارگیری عناصر نزدیک به یکدیگر در حافظه بیشتر است.

این موضوع می‌تواند باعث کاهش Cache Miss در Iteration شود.

اما باید توجه داشت که `std::hive` همچنان یک Contiguous Container نیست.

بنابراین، از نظر Cache Locality معمولاً نمی‌توان آن را معادل `std::vector` دانست.

همچنین اگر Blockها دارای تعداد زیادی Slot حذف‌شده باشند، Iteration ممکن است نیازمند عبور از Skipfield باشد.

در نتیجه، Performance واقعی به الگوی درج، حذف و پیمایش وابسته است.

## **بررسی Fragmentation و Memory Reuse**

### **مفهوم Fragmentation در Hive**

یکی از چالش‌های ساختارهایی که Insertion و Erasure مکرر دارند، Memory Fragmentation است.

در یک سیستم با تعداد زیادی عملیات Allocation و Deallocation، ممکن است حافظه به بخش‌های کوچک و پراکنده تقسیم شود.

در `std::list`، تخصیص و آزادسازی مستقل Nodeها می‌تواند این مسئله را تشدید کند.

اما `std::hive` با تخصیص حافظه در سطح Block و استفاده مجدد از Slotهای حذف‌شده، می‌تواند Allocationهای مکرر را کاهش دهد.

برای مثال، فرض کنید یک سیستم دارای ۱۰ هزار Entity باشد و در هر مرحله ۲۰۰۰ Entity حذف و ۲۰۰۰ Entity جدید ایجاد شوند.

در چنین شرایطی، `std::hive` می‌تواند Slotهای آزادشده را برای اشیای جدید استفاده کند و نیاز به تخصیص Blockهای جدید را کاهش دهد.

### **تفاوت Internal و External Fragmentation**

در تحلیل حافظه `std::hive` باید دو مفهوم را از هم جدا کرد.

**Internal Fragmentation:**

این نوع Fragmentation زمانی رخ می‌دهد که ظرفیت تخصیص‌یافته بیشتر از فضای مورد استفاده باشد.

برای مثال، یک Block دارای ۱۰۰ Slot است، اما فقط ۳۰ Slot آن حاوی عناصر زنده هستند.

**External Fragmentation:**

این وضعیت زمانی مطرح می‌شود که فضای آزاد حافظه در بخش‌های مختلف Heap پراکنده شده باشد و تخصیص یک بخش بزرگ پیوسته دشوار شود.

مدیریت Block-based در `std::hive` می‌تواند احتمال ایجاد Allocationهای کوچک و پراکنده را کاهش دهد، اما تضمینی برای حذف External Fragmentation در سطح Allocator یا Heap سیستم‌عامل ارائه نمی‌کند.

نکته مهم این است که `std::hive` یک Memory Pool عمومی با قابلیت کنترل مستقیم تمام جزئیات Heap نیست.

این Container تنها ساختار ذخیره‌سازی عناصر خودش را مدیریت می‌کند.

## **کاربردهای عملی std::hive**

### **استفاده در Game Engineها**

یکی از کاربردهای مناسب `std::hive`، مدیریت مجموعه‌ای از اشیای بازی است.

در Game Engineها معمولاً اشیایی مانند موارد زیر به‌صورت پویا ایجاد و حذف می‌شوند:

- Entity
- Game Object
- Physics Object
- Particle
- Audio Source
- Scene Object

فرض کنید یک سیستم Physics دارای مجموعه‌ای از Objectها باشد و بخش‌های مختلف Engine به آدرس آن‌ها دسترسی داشته باشند.

اگر این Objectها در `std::vector` ذخیره شوند، Reallocation می‌تواند Pointerهای موجود را نامعتبر کند.

اما با استفاده از `std::hive`، آدرس عناصر در عملیات معمول Insertion و Erasure حفظ می‌شود.

نمونه:

```cpp
#include <hive>
#include <iostream>
#include <memory>

struct GameObject {
    int id;
    float x;
    float y;

    GameObject(int object_id, float px, float py)
        : id(object_id), x(px), y(py) {}
};

int main() {
    std::hive<GameObject> objects;

    auto it = objects.emplace(1, 10.0f, 20.0f);

    GameObject* player = std::addressof(*it);

    objects.emplace(2, 30.0f, 40.0f);
    objects.emplace(3, 50.0f, 60.0f);

    std::cout << player->id << '\n';

    objects.erase(objects.get_iterator(player));
}
```

در این مثال، Pointer مربوط به `player` پس از اضافه شدن Objectهای دیگر معتبر باقی می‌ماند.

البته اگر خود `player` حذف شود، دیگر نباید از Pointer آن استفاده کرد.

### **استفاده در Entity Registry**

یکی دیگر از کاربردهای مهم `std::hive`، ساخت Object Registry است.

در چنین سیستمی، هر Object یک شناسه دارد و سایر بخش‌های برنامه می‌توانند با استفاده از شناسه به آن دسترسی پیدا کنند.

یک طراحی ساده می‌تواند به شکل زیر باشد:

```cpp
#include <hive>
#include <cstdint>
#include <iostream>

struct Entity {
    std::uint32_t id;
    int health;
};

class EntityRegistry {
private:
    std::hive<Entity> entities;

public:
    Entity& create(std::uint32_t id, int health) {
        auto it = entities.emplace(Entity{id, health});
        return *it;
    }

    void remove(std::hive<Entity>::iterator it) {
        entities.erase(it);
    }

    std::size_t size() const {
        return entities.size();
    }

    void update() {
        for (auto& entity : entities) {
            --entity.health;
        }
    }
};

int main() {
    EntityRegistry registry;

    Entity& player = registry.create(1, 100);
    Entity& enemy = registry.create(2, 50);

    registry.update();

    std::cout << player.health << '\n';
    std::cout << enemy.health << '\n';
}
```

در این مثال، Referenceهای عناصر با اضافه شدن Entityهای جدید معتبر باقی می‌مانند.

اما این طراحی هنوز یک Registry کامل محسوب نمی‌شود؛ زیرا برای پیدا کردن Entity بر اساس شناسه، مکانیزم Lookup مستقلی نیاز است.

همچنین اگر Entity حذف و Slot آن برای Entity دیگری استفاده شود، شناسه‌ها و Handleهای قدیمی باید به‌درستی مدیریت شوند.

### **استفاده در سیستم‌های Object Management**

در برنامه‌هایی که اشیا دارای طول عمرهای متفاوت هستند، استفاده از `std::hive` می‌تواند مدیریت حافظه را ساده‌تر کند.

برای مثال:

- Plugin Manager
- Resource Registry
- Connection Manager
- Task Object Storage
- Simulation Object Management
- Dynamic Object Pools

در این سیستم‌ها، تعداد اشیا ممکن است در طول زمان تغییر کند، اما آدرس اشیای فعال باید ثابت باقی بماند.

این دقیقاً یکی از سناریوهای اصلی استفاده از `std::hive` است.

## **طراحی Handleهای پایدار و جلوگیری از مشکلات Lifetime**

### **چرا Pointer به‌تنهایی کافی نیست؟**

اگرچه `std::hive` آدرس عناصر را حفظ می‌کند، اما این ویژگی به معنای مناسب بودن Pointer خام برای تمام سیستم‌ها نیست.

فرض کنید یک Entity حذف شود و Slot آن برای Entity دیگری استفاده شود.

در این حالت، ممکن است آدرس حافظه جدید با آدرس حافظه Entity قبلی یکسان باشد.

اگر سیستم تنها آدرس حافظه را به‌عنوان شناسه Entity در نظر بگیرد، ممکن است دچار مشکلی به نام **ABA Problem** یا Handle Reuse شود.

برای جلوگیری از این مسئله، می‌توان از Generation-based Handle استفاده کرد.

### **پیاده‌سازی Generation-based Handle**

در این روش، هر Entity علاوه بر ID دارای Generation نیز خواهد بود.

```cpp
#include <cstdint>

struct EntityHandle {
    std::uint32_t index;
    std::uint32_t generation;

    friend bool operator==(
        const EntityHandle&,
        const EntityHandle&
    ) = default;
};
```

زمانی که یک Entity حذف می‌شود، Generation مربوط به آن افزایش پیدا می‌کند.

در نتیجه، Handle قدیمی دیگر با Entity جدید معتبر نخواهد بود.

یک Registry کامل می‌تواند اطلاعات زیر را نگهداری کند:

```plaintext
Entity Registry
│
├── Storage
│   └── std::hive<Entity>
│
├── Handle Table
│   ├── Entity Index
│   ├── Generation
│   └── Entity Pointer
│
└── Free Handle List
```

در این طراحی:

- `std::hive` وظیفه نگهداری اشیای فعال را بر عهده دارد.
- Handle Table اطلاعات ارتباط میان شناسه و آدرس Entity را نگهداری می‌کند.
- Generation برای تشخیص Handleهای منقضی‌شده استفاده می‌شود.
- Free Handle List امکان استفاده مجدد از شناسه‌ها را فراهم می‌کند.

این طراحی به‌خصوص برای Engineهای بزرگ و سیستم‌های دارای Referenceهای طولانی‌مدت مفید است.

نکته مهم این است که `std::hive` به‌تنهایی Generation-based Handle ارائه نمی‌کند؛ این مکانیزم باید در سطح Application پیاده‌سازی شود.

## **استفاده از Polymorphic Allocator**

### **مفهوم PMR Hive**

از آنجا که مدیریت Allocation در سیستم‌های Performance-oriented اهمیت زیادی دارد، `std::hive` از Polymorphic Allocator نیز پشتیبانی می‌کند.

برای این منظور می‌توان از Alias زیر استفاده کرد:

```cpp
std::pmr::hive<T>
```

این نوع معادل استفاده از `std::pmr::polymorphic_allocator<T>` است.

برای مثال:

```cpp
#include <hive>
#include <memory_resource>
#include <vector>
#include <iostream>

int main() {
    std::pmr::monotonic_buffer_resource resource;

    std::pmr::hive<int> values{&resource};

    values.insert(100, 42);

    std::cout << values.size() << '\n';
}
```

در این مثال، حافظه مورد نیاز Container از طریق Memory Resource مشخص‌شده مدیریت می‌شود.

استفاده از PMR می‌تواند برای سیستم‌هایی که تعداد زیادی Container دارند یا سیاست تخصیص حافظه خاصی نیاز دارند مفید باشد.

بااین‌حال، انتخاب Memory Resource باید با طول عمر اشیا و رفتار Allocation سازگار باشد.

برای مثال، `std::pmr::monotonic_buffer_resource` حافظه آزادشده را به‌صورت مستقل برای استفاده مجدد در اختیار Resource قرار نمی‌دهد.

بنابراین، استفاده از آن در سناریوهایی با Erasure مکرر لزوماً به معنای کاهش مصرف حافظه نیست.

همچنین Memory Resource باید تا پایان عمر Container و تمام Allocationهای وابسته به آن معتبر باقی بماند.

## **نکات مهم Performance**

### **پیچیدگی عملیات**

یکی از ویژگی‌های مهم `std::hive`، پیچیدگی زمانی عملیات اصلی است.

| عملیات              | پیچیدگی                                                          |
| ------------------- | ---------------------------------------------------------------- |
| `begin()`           | Constant-time                                                    |
| `end()`             | Constant-time                                                    |
| `size()`            | Constant-time                                                    |
| `empty()`           | Constant-time                                                    |
| `emplace()`         | Constant-time                                                    |
| `insert()` تک‌عنصری | Constant-time                                                    |
| `erase()` تک‌عنصری  | Constant-time                                                    |
| `erase()` محدوده    | خطی نسبت به تعداد عناصر حذف‌شده، با هزینه احتمالی مدیریت Blockها |
| `clear()`           | خطی نسبت به تعداد عناصر                                          |
| `reserve()`         | خطی نسبت به تعداد Blockهای تخصیص‌یافته                           |
| `get_iterator()`    | خطی نسبت به تعداد Active Blockها                                 |
| `splice()`          | خطی نسبت به تعداد Blockهای درگیر                                 |
| `unique()`          | خطی نسبت به تعداد عناصر                                          |
| `sort()`            | وابسته به الگوریتم مرتب‌سازی و تعداد عناصر                       |
| `reshape()`         | وابسته به تعداد Blockها و عناصر منتقل‌شده                        |

توجه کنید که Constant-time بودن Insertion و Erasure به این معنا نیست که این عملیات در تمام شرایط بدون Allocation، بدون Exception یا با هزینه CPU یکسان انجام می‌شوند.

برای مثال، اگر Slot آزاد در دسترس نباشد، Insertion ممکن است به تخصیص Block جدید نیاز داشته باشد.

### **عملکرد در سناریوهای مختلف**

برای درک بهتر، می‌توان چند الگوی استفاده را بررسی کرد.

| سناریو                                            | Container پیشنهادی |
| ------------------------------------------------- | ------------------ |
| Iteration سنگین و پردازش داده‌های پیوسته          | `std::vector`      |
| درج و حذف مکرر با نیاز به Stable Address          | `std::hive`        |
| درج و حذف در موقعیت‌های دلخواه با Iterator پایدار | `std::list`        |
| دسترسی Random Access و عملیات دو سر               | `std::deque`       |
| نگهداری اشیای دارای Lifetime پویا                 | `std::hive`        |
| پردازش داده‌های مناسب SIMD                        | `std::vector`      |

این جدول یک راهنمای معماری است، نه نتیجه قطعی Benchmark.

برای انتخاب نهایی باید رفتار واقعی برنامه اندازه‌گیری شود.

### **طراحی Benchmark مناسب**

برای مقایسه `std::hive` با Containerهای دیگر، بهتر است چند سناریوی متفاوت آزمایش شوند:

- درج تعداد زیادی عنصر.
- حذف تصادفی عناصر.
- حذف و ایجاد مجدد عناصر.
- پیمایش تمام عناصر.
- پیمایش پس از ایجاد تعداد زیادی Hole.
- اندازه‌گیری Peak Memory Usage.
- اندازه‌گیری Allocation Count.
- بررسی Cache Miss و Branch Misprediction.

برای مثال، Benchmark مربوط به Insertion و Erasure باید شرایط مشابهی برای تمام Containerها فراهم کند.

همچنین باید از گرم بودن یا سرد بودن Cache، بهینه‌سازی Compiler و نوع Allocator آگاه بود.

نتایج یک Benchmark خاص را نباید به تمام کاربردها تعمیم داد.

## **محدودیت‌ها و اشتباهات رایج**

### **فرض کردن ترتیب درج**

یکی از اشتباهات رایج، تصور اینکه `std::hive` مانند `std::vector` همیشه عناصر جدید را در انتهای Container قرار می‌دهد.

این فرض درست نیست.

موقعیت Insertion در `std::hive` مشخص نشده است و نباید برای دسترسی به آخرین عنصر درج‌شده از چنین فرضی استفاده کرد.

### **استفاده از Index**

`std::hive` از Index-based Access پشتیبانی نمی‌کند.

بنابراین نمی‌توان از عملیاتی مانند زیر استفاده کرد:

```cpp
// Invalid: std::hive does not provide operator[]
// auto& value = values[5];
```

اگر برنامه به دسترسی مکرر با Index نیاز دارد، `std::vector` یا `std::deque` انتخاب مناسب‌تری است.

### **فرض کردن Contiguous Storage**

یکی دیگر از اشتباهات رایج، تصور اینکه عناصر `std::hive` در یک آرایه پیوسته قرار دارند.

این Container Contiguous نیست.

بنابراین نمی‌توان از آدرس اولین عنصر به‌عنوان ابتدای یک آرایه شامل تمام عناصر استفاده کرد.

همچنین تبدیل Iteratorهای آن به Pointerهای قابل پیمایش با Pointer Arithmetic معتبر نیست.

### **استفاده از Iterator قدیمی end**

در عملیات Insertion معمول، Iterator مربوط به `end()` نامعتبر می‌شود.

بنابراین این کد می‌تواند مشکل‌ساز باشد:

```cpp
auto old_end = values.end();

values.insert(100);

// Do not use old_end after insertion.
```

راه درست این است که در صورت نیاز، `end()` را مجدداً دریافت کنیم:

```cpp
values.insert(100);

auto current_end = values.end();
```

### **نگهداری Pointer پس از Erasure**

پایداری آدرس عناصر موجود نباید با معتبر ماندن Pointer عناصر حذف‌شده اشتباه گرفته شود.

پس از حذف یک عنصر، Pointer و Reference مربوط به آن دیگر معتبر نیستند.

حتی اگر همان Slot دوباره برای ساخت عنصر دیگری استفاده شود، Pointer قدیمی نباید به‌عنوان Handle معتبر به شیء جدید استفاده شود.

### **استفاده بی‌ملاحظه از Shrink To Fit**

اگر برنامه به Stable Address وابسته است، اجرای `shrink_to_fit` می‌تواند خطرناک باشد.

زیرا در صورت Reallocation، تمام Pointerها، Referenceها و Iteratorهای عناصر نامعتبر می‌شوند.

در چنین شرایطی، `trim_capacity` گزینه مناسب‌تری برای آزادسازی Reserved Blockها است؛ زیرا عناصر فعال را جابه‌جا نمی‌کند.

### **تصور Thread Safety خودکار**

مانند سایر Containerهای استاندارد، `std::hive` به‌طور خودکار Thread-safe نیست.

اگر چند Thread به‌صورت هم‌زمان Container را تغییر دهند، برنامه باید Synchronization مناسب داشته باشد.

حتی اگر Threadهای مختلف به عناصر متفاوتی دسترسی داشته باشند، عملیات ساختاری روی Container باید با رعایت قواعد Concurrency کتابخانه استاندارد انجام شود.

پایداری آدرس حافظه به معنای تضمین Thread Safety نیست.

### **هزینه نگهداری Slotهای خالی**

استفاده مجدد از حافظه یک مزیت مهم است، اما ممکن است باعث باقی ماندن فضای رزروشده‌ای شود که در حال حاضر استفاده نمی‌شود.

برای مثال، اگر تعداد زیادی عنصر حذف شوند، ممکن است Container همچنان Blockهای قبلی را نگه دارد.

در چنین شرایطی، استفاده مناسب از `trim_capacity` یا `shrink_to_fit` می‌تواند به کاهش مصرف حافظه کمک کند.

### **محدودیت Move و Relocation**

برخی عملیات مدیریتی مانند `reshape` و `shrink_to_fit` ممکن است عناصر را به محل‌های جدید منتقل کنند.

در نتیجه، نوع `T` باید الزامات MoveInsertable مربوط به این عملیات را برآورده کند.

اگر نوعی امکان انتقال مورد نیاز را نداشته باشد، استفاده از این عملیات می‌تواند با محدودیت‌های استاندارد مواجه شود.

بنابراین، در طراحی Typeهایی که قرار است داخل `std::hive` استفاده شوند، باید رفتار Copy و Move آن‌ها نیز بررسی شود.

## **ملاحظات پیشرفته در طراحی سیستم**

### **انتخاب اندازه Block**

اندازه Block می‌تواند بر چند ویژگی مهم تأثیر بگذارد:

- تعداد Allocationها
- میزان Metadata
- Cache Locality
- مقدار حافظه رزروشده
- هزینه مدیریت Slotهای آزاد

Blockهای بزرگ‌تر ممکن است تعداد Allocationها را کاهش دهند، اما در بعضی الگوهای مصرف حافظه، فضای بلااستفاده بیشتری ایجاد کنند.

Blockهای کوچک‌تر ممکن است انعطاف‌پذیری بیشتری در تخصیص حافظه فراهم کنند، اما تعداد Blockها و سربار مدیریتی را افزایش دهند.

بنابراین، محدوده Block Capacity باید با الگوی واقعی استفاده از Container هماهنگ شود.

### **تفکیک Storage از Object Identity**

در طراحی سیستم‌های بزرگ، بهتر است آدرس فیزیکی یک شیء با هویت منطقی آن یکسان فرض نشود.

`std::hive` وظیفه Storage Management را انجام می‌دهد، اما مدیریت Identity، Lifetime و اعتبار Handleها همچنان بر عهده Application است.

این تفکیک به‌خصوص در سیستم‌هایی که دارای Serialization، Network Replication یا Event Queue هستند اهمیت زیادی دارد.

برای مثال، ارسال Pointer یک Entity به Thread دیگر یا ذخیره آن در یک Event طولانی‌مدت، بدون مدیریت Lifetime می‌تواند منجر به استفاده از Pointer نامعتبر شود.

### **استفاده در ECS Architecture**

در معماری Entity Component System، معمولاً سه مفهوم مستقل وجود دارد:

- Entity: شناسه منطقی موجودیت
- Component: داده مربوط به موجودیت
- System: منطق پردازش Componentها

`std::hive` می‌تواند برای نگهداری برخی انواع Component یا Objectهایی که نیاز به Stable Address دارند استفاده شود.

اما برای تمام Storageهای ECS انتخاب مناسبی نیست.

برای Componentهایی که به‌صورت دسته‌ای و متوالی پردازش می‌شوند، ساختارهای Contiguous مانند `std::vector` معمولاً Cache Locality بهتری ارائه می‌کنند.

در نتیجه، یک ECS حرفه‌ای ممکن است از چند نوع Storage مختلف استفاده کند:

```plaintext
ECS Architecture
│
├── Entity Registry
│
├── Component Storage
│   ├── std::vector<Transform>
│   ├── std::vector<Velocity>
│   └── std::hive<PhysicsObject>
│
└── Systems
    ├── Rendering System
    ├── Physics System
    └── Update System
```

در این طراحی، انتخاب Container بر اساس رفتار و نیاز هر Component انجام می‌شود.

این رویکرد معمولاً بهتر از استفاده اجباری از یک Container برای تمام داده‌های ECS است.

## **بررسی نمونه کاربردی کامل**

در مثال زیر یک Registry ساده با استفاده از `std::hive` پیاده‌سازی شده است.

هدف این مثال نشان دادن نحوه مدیریت Objectها، حفظ آدرس عناصر فعال و حذف آن‌ها است.

```cpp
#include <hive>
#include <iostream>
#include <memory>
#include <string>

struct Resource {
    int id;
    std::string name;

    Resource(int resource_id, std::string resource_name)
        : id(resource_id),
          name(std::move(resource_name)) {}
};

class ResourceRegistry {
private:
    std::hive<Resource> resources;

public:
    Resource& create(int id, std::string name) {
        auto it = resources.emplace(id, std::move(name));
        return *it;
    }

    void remove(Resource* resource) {
        resources.erase(resources.get_iterator(resource));
    }

    Resource* find(int id) {
        for (auto& resource : resources) {
            if (resource.id == id) {
                return std::addressof(resource);
            }
        }

        return nullptr;
    }

    void print() const {
        for (const auto& resource : resources) {
            std::cout
                << resource.id
                << " : "
                << resource.name
                << '\n';
        }
    }

    std::size_t size() const {
        return resources.size();
    }
};

int main() {
    ResourceRegistry registry;

    Resource& first = registry.create(1, "Texture");
    Resource& second = registry.create(2, "Audio");

    Resource* first_ptr = std::addressof(first);

    registry.create(3, "Mesh");
    registry.create(4, "Shader");

    std::cout << first_ptr->name << '\n';

    registry.remove(std::addressof(second));

    registry.create(5, "Material");

    registry.print();
}
```

در این مثال:

- اشیا به‌صورت مستقیم داخل `std::hive` ساخته می‌شوند.
- اضافه شدن Resourceهای جدید آدرس Resourceهای فعال قبلی را تغییر نمی‌دهد.
- حذف یک Resource باعث جابه‌جایی Resourceهای دیگر نمی‌شود.
- امکان بازیابی Iterator از طریق Pointer وجود دارد.

البته تابع `find` در این پیاده‌سازی پیچیدگی خطی دارد و برای Registryهای بزرگ می‌توان یک Index جداگانه مانند `std::unordered_map` نیز در نظر گرفت.

همچنین Pointerهای بازگردانده‌شده توسط `find` فقط تا زمانی معتبر هستند که عنصر مربوطه حذف یا با عملیاتی که Reallocation انجام می‌دهد جابه‌جا نشده باشد.

## **وضعیت پشتیبانی Compiler و کتابخانه استاندارد**

از آنجا که `std::hive` یک قابلیت جدید در ++C26 است، پشتیبانی آن به نسخه Compiler و Standard Library وابسته است.

وجود پشتیبانی از گزینه `-std=c++26` به‌تنهایی به معنای پیاده‌سازی کامل تمام قابلیت‌های این Container نیست.

برای بررسی وضعیت پیاده‌سازی می‌توان از منابع زیر استفاده کرد:

- [پیشنهاد رسمی WG21 با شناسه P0447R28](https://wg21.org/mailing/2024-12/p0447r28/?utm_source=chatgpt.com)
- [مستندات std::hive در cppreference](https://www.cppreference.com/cpp/container/hive?utm_source=chatgpt.com)
- [مستندات هدر استاندارد \<hive>](https://en.cppreference.com/cpp/header/hive?utm_source=chatgpt.com)
- [وضعیت پیاده‌سازی در Microsoft STL](https://github.com/microsoft/STL/issues/5301?utm_source=chatgpt.com)
- [بحث پیاده‌سازی در GCC libstdc++](https://gcc.gnu.org/pipermail/gcc-patches/2026-October/733588.html?utm_source=chatgpt.com)

برای بررسی پشتیبانی در زمان Compile نیز می‌توان از Feature-test Macro استفاده کرد:

```cpp
#include <version>

#ifndef __cpp_lib_hive
#error "std::hive is not supported by this standard library"
#endif

#if __cpp_lib_hive < 202502L
#error "The available std::hive implementation is too old"
#endif
```

توجه کنید که وضعیت پشتیبانی Compiler و Standard Library ممکن است با انتشار نسخه‌های جدید تغییر کند.

## **جمع‌بندی**

`std::hive` یکی از Containerهای مهم اضافه‌شده به Standard Library در ++C26 است که برای حل مسئله‌ای مشخص طراحی شده است: **نگهداری مجموعه‌ای از اشیا با قابلیت درج و حذف مکرر، بدون جابه‌جایی عناصر موجود و با امکان استفاده مجدد از حافظه عناصر حذف‌شده.**

معماری Block-based آن باعث می‌شود برخلاف `std::list` نیازی به Allocation مستقل برای هر عنصر نباشد و در عین حال، برخلاف `std::vector` عملیات معمول Insertion و Erasure باعث جابه‌جایی عناصر موجود نشوند.

مهم‌ترین ویژگی‌های این Container عبارت‌اند از:

- حفظ آدرس عناصر موجود در عملیات معمول Insertion و Erasure.
- استفاده مجدد از حافظه عناصر حذف‌شده.
- مدیریت حافظه در قالب Element Blockها.
- استفاده از Skipfield برای عبور کارآمد از Slotهای خالی.
- پشتیبانی از Bidirectional Iterator.
- امکان کنترل Capacity و Block Limits.
- قابلیت انتقال Blockها با `splice` بدون جابه‌جایی اشیا.
- پشتیبانی از Polymorphic Allocator.
- قابلیت استفاده در سیستم‌های Object Management و Entity Storage.

بااین‌حال، `std::hive` جایگزین عمومی `std::vector`، `std::list` یا `std::deque` نیست.

اگر دسترسی Random Access، حافظه پیوسته و Cache Locality حداکثری اهمیت داشته باشد، `std::vector` معمولاً انتخاب بهتری است.

اگر ساختار Linked List و عملیات مربوط به Nodeها مورد نیاز باشد، `std::list` همچنان کاربرد دارد.

اگر دسترسی Random Access همراه با عملیات کارآمد در دو انتهای Container لازم باشد، `std::deque` گزینه مناسبی است.

اما اگر سیستم با تعداد زیادی Object دارای Lifetime پویا سروکار داشته باشد و حفظ آدرس اشیای فعال اهمیت داشته باشد، `std::hive` می‌تواند انتخاب بسیار مناسبی باشد.

در نهایت، مهم‌ترین اصل در استفاده از این Container، درک تفاوت میان **Stable Address، Iterator Validity و Object Lifetime** است. این سه مفهوم با یکدیگر مرتبط هستند، اما یکسان نیستند و طراحی صحیح سیستم باید هر سه را در نظر بگیرد.

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>