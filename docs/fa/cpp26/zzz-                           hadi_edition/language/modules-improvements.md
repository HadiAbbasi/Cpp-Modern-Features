<div align="center">

[🇺🇸 English](../../en/cpp26/modules-improvements.md) | [🇮🇷 فارسی](./modules-improvements.md)

</div>

---

# **بهبودهای Modules و Translation Unit در ++C26**

## **مقدمه**

سیستم `Modules` یکی از مهم‌ترین تغییرات معماری زبان ++C است که در استاندارد ++C20 معرفی شد. هدف اصلی این قابلیت، جایگزینی تدریجی مدل سنتی `Header Files` و `#include` با سازوکاری ساخت‌یافته‌تر برای انتشار و استفاده مجدد از declarations است.

با وجود مزایای مهم Modules، نسخه اولیه این قابلیت محدودیت‌هایی داشت که استفاده عملی از آن را در پروژه‌های بزرگ، ابزارهای Build و زیرساخت‌های توسعه دشوار می‌کرد. بخشی از این مشکلات به نحوه تشخیص وابستگی‌های Module، محدودیت‌های Preprocessor و ارتباط میان Module و Global Module مربوط بودند.

استاندارد ++C26 مجموعه‌ای از اصلاحات را برای بهبود این وضعیت در نظر گرفته است. سه پیشنهاد مهم در این زمینه عبارت‌اند از:

- **P3034R1 – Module Declarations Shouldn’t be Macros:** جلوگیری از استفاده از Macro برای تولید نام Module و Partition.
- **P3868R1 – Allow&#x20;**`#line`**&#x20;before module declarations:** مجاز کردن `#line` پیش از Module Declaration برای سازگاری بهتر با ابزارهای Preprocessing و Build.
- **P3618R0 – Allow attaching main to the global module:** فراهم کردن امکان اتصال صریح تابع `main` به Global Module حتی زمانی که در یک Module Unit تعریف شده است.

این تغییرات صرفاً اصلاحات نحوی نیستند؛ بلکه بر نحوه طراحی Build System، ساختار فایل‌های پروژه، مدیریت وابستگی‌ها، ابزارهای تست و سازگاری با کدهای قدیمی تأثیر می‌گذارند.

نکته مهم این است که این پیشنهادها قابلیت‌های جدیدی برای جایگزینی کامل سیستم Header ایجاد نمی‌کنند. تمرکز آن‌ها بر اصلاح رفتار موجود Modules و ساده‌تر کردن پیاده‌سازی و استفاده از آن است.

## **جایگاه Modules در معماری زبان ++C**

### **مفهوم Translation Unit**

در ++C، کامپایلر معمولاً کد منبع را پس از انجام مراحل Preprocessing به یک واحد ترجمه یا `Translation Unit` تبدیل می‌کند.

در مدل سنتی، فایل‌های Header با استفاده از دستور `#include` در فایل‌های دیگر وارد می‌شوند. بنابراین محتوای فایل Header در هر Translation Unit که آن را Include می‌کند، دوباره پردازش می‌شود.

برای مثال:

```cpp
// math.hpp

#pragma once

int add(int a, int b);
```

```cpp
// main.cpp

#include "math.hpp"

int main() {
    return add(10, 20);
}
```

این مدل با وجود سادگی، مشکلاتی دارد:

- پردازش مکرر Headerها در Translation Unitهای مختلف.
- وابستگی زیاد به Include Order.
- انتشار ناخواسته Macroها.
- افزایش زمان Preprocessing.
- دشواری مدیریت وابستگی‌های غیرمستقیم.
- نبود مرز مشخص میان Interface عمومی و جزئیات پیاده‌سازی.

### **معرفی Module Unit**

قابلیت Modules در ++C20 امکان تعریف یک Module با نام مشخص را فراهم می‌کند.

برای مثال:

```cpp
// math.cppm

export module math;

export int add(int a, int b) {
    return a + b;
}
```

و استفاده از آن:

```cpp
// main.cpp

import math;

int main() {
    return add(10, 20);
}
```

در این مدل، به‌جای Include کردن مستقیم محتوای فایل، مصرف‌کننده Module را Import می‌کند.

کامپایلر اطلاعات لازم برای استفاده از Module را در قالبی به نام `Compiled Module Interface` یا سازوکار معادل پیاده‌سازی خود مدیریت می‌کند.

این فایل‌های واسط، برخلاف Source Fileهای معمولی، معمولاً مستقیماً توسط توسعه‌دهنده نوشته نمی‌شوند و فرمت آن‌ها میان Compilerهای مختلف قابل‌حمل نیست.

### **انواع Module Unit**

در مدل Modules، چند نوع Translation Unit وجود دارد که شناخت تفاوت آن‌ها برای درک اصلاحات ++C26 ضروری است.

| نوع                           | کاربرد                                                         |
| ----------------------------- | -------------------------------------------------------------- |
| Primary Module Interface Unit | تعریف Interface اصلی Module                                    |
| Module Interface Partition    | تعریف بخشی از Interface که می‌تواند Export شود                 |
| Module Implementation Unit    | پیاده‌سازی جزئیات داخلی Module                                 |
| Module Partition              | بخشی از یک Named Module که با Partition Identifier مشخص می‌شود |

برای مثال، یک Module می‌تواند به شکل زیر سازمان‌دهی شود:

```cpp
// math.cppm

export module math;

export int add(int a, int b);
```

```cpp
// math-impl.cpp

module math;

int add(int a, int b) {
    return a + b;
}
```

در مثال بالا، فایل اول Interface اصلی و فایل دوم Implementation Unit همان Module است.

توجه کنید که عبارت `module math;` به معنی تعریف یک Module جدید مستقل نیست؛ بلکه فایل را به Module موجود `math` متصل می‌کند.

### **مفهوم Global Module و Named Module**

در ++C20، تفاوت میان Global Module و Named Module اهمیت زیادی دارد.

**Global Module** محل قرارگیری declarations معمولی است که به هیچ Named Module متصل نشده‌اند.

در مقابل، **Named Module** یک واحد نام‌گذاری‌شده است که declarations متعلق به آن از طریق Module System مدیریت می‌شوند.

برای مثال:

```cpp
module;

#include <string>
#include <vector>

export module data;

export class Data {
public:
    std::string name;
    std::vector<int> values;
};
```

در این ساختار:

- بخش `module;` آغازکننده Global Module Fragment است.
- Headerها در Global Module Fragment پردازش می‌شوند.
- دستور `export module data;` آغاز Named Module را مشخص می‌کند.
- کلاس `Data` به Named Module متصل است و به دلیل `export` در Interface عمومی آن قرار می‌گیرد.

این تفکیک در اصلاحات مورد بررسی، به‌خصوص هنگام استفاده از Header Unit و `extern "C++"`، اهمیت پیدا می‌کند.

## **بررسی اصلاحات Module Declaration**

### **معرفی پیشنهاد P3034R1 و حذف Macro از نام Module**

Module Declarations Shouldn’t be Macros · مارس ۲۰۲۴

پیشنهاد [P3034R1](https://wg21.link/P3034R1?utm_source=chatgpt.com) یکی از اصلاحات مهم در زمینه Module Dependency Discovery است.

#### **مشکل استفاده از Macro در Module Declaration**

در نسخه اولیه Modules، امکان استفاده از Macro برای تولید نام Module وجود داشت.

برای مثال:

```cpp
// version.h

#define VERSION libv5
```

```cpp
// library.cppm

module;

#include "version.h"

export module VERSION;

export void process();
```

در این مثال، نام Module با استفاده از Macro به نام `VERSION` تعیین می‌شود.

این رفتار از دید Preprocessor معتبر بود، اما برای Build System یک مشکل اساسی ایجاد می‌کرد.

#### **چرا Macro در نام Module مشکل‌ساز است؟**

فرض کنید یک پروژه شامل صدها Translation Unit باشد و هر Translation Unit تعدادی Module را Import کند.

Build System برای کامپایل صحیح باید بداند:

- هر Module در کدام فایل تعریف شده است.
- کدام فایل‌ها به یکدیگر وابسته هستند.
- کدام Module باید قبل از Module دیگر کامپایل شود.
- کدام خروجی‌های کامپایل با تغییر یک فایل باید دوباره تولید شوند.

برای مثال، با مشاهده دستور زیر:

```cpp
import creature;
```

سیستم Build باید فایل حاوی تعریف زیر را پیدا کند:

```cpp
export module creature;
```

اگر نام Module بتواند از طریق Macro تغییر کند، Build System نمی‌تواند صرفاً با بررسی متن Source File نام واقعی Module را تشخیص دهد.

برای پیدا کردن نام واقعی، ممکن است مجبور شود:

1. دستورهای Preprocessor را پردازش کند.
2. Headerهای Include شده را بررسی کند.
3. شرط‌های `#if` و `#ifdef` را ارزیابی کند.
4. Macroهای تعریف‌شده در Command Line را در نظر بگیرد.
5. تنظیمات Compiler را برای بازسازی نتیجه Preprocessing دریافت کند.

این فرآیند باید پیش از حل کامل Dependency Graph انجام شود.

در نتیجه، حتی زمانی که Compiler می‌تواند کامپایل را به‌صورت موازی انجام دهد، مرحله کشف Moduleها ممکن است به یک گلوگاه تبدیل شود.

#### **تغییر اصلی در P3034R1**

این پیشنهاد استفاده از Macroهای `object-like` را در ساختار Module Declaration محدود می‌کند.

به‌طور مشخص، هیچ Identifier در Module Name یا Module Partition نباید در زمان مربوطه به‌عنوان `object-like macro` تعریف شده باشد.

بنابراین نمونه قبلی دیگر معتبر نیست:

```cpp
#define VERSION libv5

export module VERSION;
```

اما نوشتن نام Module به‌صورت مستقیم معتبر است:

```cpp
export module libv5;
```

همچنین نام Partition باید به‌صورت مستقیم نوشته شود:

```cpp
export module graphics;
```

```cpp
module graphics:renderer;
```

```cpp
export module graphics:core;
```

در این مثال‌ها، نام Module و Partition بدون Macro مشخص شده‌اند.

#### **محدوده دقیق محدودیت Macro**

نکته مهم این است که P3034R1 استفاده از Macro را به‌صورت عمومی در Module System ممنوع نمی‌کند.

محدودیت موردنظر مشخصاً به ساختار Module Declaration مربوط است.

موارد زیر را در نظر بگیرید:

```cpp
#define MODULE_NAME graphics
#define HEADER_NAME "config.hpp"

module;

#include HEADER_NAME

export module graphics;

#define DEFAULT_WIDTH 1280

export int default_width() {
    return DEFAULT_WIDTH;
}
```

این ساختار از نظر محدودیت نام Module مشکلی ندارد؛ زیرا:

- نام Module مستقیماً نوشته شده است.
- Macro مربوط به نام Header در `#include` استفاده شده است.
- Macro مربوط به مقدار ثابت در بخش دیگری از کد استفاده شده است.

در مقابل، Macro زیر همچنان برای تولید نام Module مجاز نیست:

```cpp
#define MODULE_NAME graphics

export module MODULE_NAME;
```

همچنین P3034R1 این موارد را از محدودیت نام Module مستثنا می‌کند:

- Macro در `import declaration`.
- Macro در Attribute بعد از Module Declaration.

برای مثال:

```cpp
#define MODULE_TO_IMPORT graphics
#define MODULE_ATTRIBUTE [[deprecated]]

export module graphics MODULE_ATTRIBUTE;

import MODULE_TO_IMPORT;
```

در این مثال، Macro مربوط به Import و Attribute با محدودیت P3034R1 تعارض ندارند.

البته این استثناها به معنای حذف سایر محدودیت‌های نحوی و معنایی مربوط به Import و Attribute نیستند.

#### **نکته مهم درباره Object-like و Function-like Macro**

محدودیت P3034R1 مشخصاً از `object-like macro` نام می‌برد.

بنابراین نباید این تغییر را به‌صورت ساده به ممنوعیت تمام Macroها در کل Module Declaration تعمیم داد.

برای مثال:

```cpp
#define MODULE_NAME graphics
#define MAKE_MODULE(x) x

export module MODULE_NAME;
```

تعریف `MODULE_NAME` باعث نامعتبر شدن Module Declaration می‌شود؛ حتی اگر Macro دیگری به نام `MAKE_MODULE` تعریف شده باشد.

از طرف دیگر، معیار استاندارد صرفاً این نیست که آیا متن نهایی پس از Macro Expansion یک نام معتبر تولید می‌کند یا خیر؛ وضعیت تعریف بودن Identifierهای تشکیل‌دهنده نام Module اهمیت دارد.

#### **مزایای P3034R1 برای Build System**

مهم‌ترین دستاورد این پیشنهاد، ساده‌تر شدن `Module Discovery` است.

**مدل قدیمی: کشف نام Module**

Source File

Preprocessing و بررسی Headerها

Macro Expansion و تشخیص نام Module

ساخت Dependency Graph

**مدل ساده‌تر با P3034R1**

Source File

بررسی ساختار Module Declaration

ساخت Dependency Graph

این تغییر به Build System اجازه می‌دهد نام Module و Partition را با یک Parser نسبتاً ساده‌تر شناسایی کند، بدون اینکه برای این مرحله مجبور به اجرای کامل Preprocessor باشد.

البته این به معنای حذف کامل Preprocessing از فرآیند Build نیست؛ وابستگی‌های ناشی از Headerها، Macroها و تنظیمات کامپایل همچنان باید در مراحل مناسب مدیریت شوند.

#### **تأثیر بر Incremental Build و Build Cache**

در سیستم‌های Incremental Build، هدف این است که فقط بخش‌هایی از پروژه که تحت تأثیر تغییرات قرار گرفته‌اند دوباره کامپایل شوند.

در سیستم‌های مبتنی بر Cache نیز لازم است ورودی‌های مؤثر بر خروجی کامپایل به‌درستی شناسایی شوند.

اگر کشف Module به Preprocessing گسترده نیاز داشته باشد، زمان لازم برای تشخیص Dependencyها افزایش پیدا می‌کند.

این مسئله حتی زمانی که خروجی کامپایل در Cache موجود باشد نیز اهمیت دارد؛ زیرا سیستم باید ابتدا بتواند وابستگی‌ها و کلید Cache را به‌درستی محاسبه کند.

با P3034R1، مرحله شناسایی نام Module می‌تواند مستقل‌تر و سریع‌تر انجام شود.

#### **تأثیر بر طراحی Source Code**

برای پروژه‌های جدید، بهتر است نام Moduleها به‌صورت مستقیم و ثابت در Source Code نوشته شوند.

برای مدیریت تفاوت‌های نسخه‌ای یا Configurationهای مختلف، به‌جای تغییر نام Module با Macro، بهتر است از روش‌های زیر استفاده شود:

- انتخاب Source File مناسب در Build Configuration.
- استفاده از Moduleهای جداگانه برای نسخه‌های متفاوت Interface.
- استفاده از Conditional Compilation برای بخش‌های داخلی که محدودیت Module Declaration را نقض نمی‌کنند.
- مدیریت تفاوت‌های Platform در Implementation Unit.

برای مثال، به‌جای تولید نام Module از Macro:

```cpp
export module library_v1;
```

یا:

```cpp
export module library_v2;
```

می‌توان فایل مناسب را در Build System انتخاب کرد.

#### **محدودیت‌ها و نکات مهاجرت**

این پیشنهاد یک تغییر ناسازگار با برخی کدهای ++C20 و ++C23 محسوب می‌شود.

اگر پروژه‌ای از Macro برای تولید نام Module یا Partition استفاده کرده باشد، باید Source Code آن اصلاح شود.

پیشنهاد عملی این است که:

- نام Moduleها را ثابت نگه دارید.
- Macroهای مربوط به Module Name را حذف کنید.
- وابستگی به Macroهای تعریف‌شده در Headerها را از Module Declaration جدا کنید.
- کشف Module را به ابزارهای استاندارد Build System بسپارید.

### **بررسی پیشنهاد P3868R1 و مجاز شدن&#x20;**`#line`**&#x20;پیش از Module Declaration**

Allow #line before module declarations · اکتبر ۲۰۲۵

پیشنهاد [P3868R1](https://wg21.link/P3868R1?utm_source=chatgpt.com) برای حل یک مشکل عملی در تعامل Modules با ابزارهای Preprocessing ارائه شده است.

این تغییر در نگاه اول کوچک به نظر می‌رسد، اما برای ابزارهای Build، Compiler Cache و Distributed Compilation اهمیت زیادی دارد.

#### **نقش دستور #line**

دستور `#line` یکی از قابلیت‌های قدیمی Preprocessor در ++C است.

این دستور شماره خط و نام فایل منطقی مورد استفاده در Diagnosticهای کامپایلر را تغییر می‌دهد.

برای مثال:

```cpp
#line 100 "generated.cpp"

int calculate() {
    return unknown_function();
}
```

در این مثال، کامپایلر هنگام گزارش خطا می‌تواند از نام `generated.cpp` و شماره خطوط متناظر با تنظیمات `#line` استفاده کند.

این قابلیت در ابزارهای زیر کاربرد زیادی دارد:

- Code Generatorها.
- ابزارهای تولید Source Code.
- Preprocessorهای مستقل.
- سیستم‌های Distributed Compilation.
- ابزارهای Cache و بازتولید ورودی کامپایل.

#### **محدودیت اولیه Modules**

در طراحی اولیه Modules، برای جلوگیری از ابهام در تشخیص Module Declaration، محدودیت‌هایی درباره دستورهای Preprocessor قبل از Module Declaration در نظر گرفته شد.

این محدودیت‌ها با پیشنهاد P1857R3 و موضوع `Modules Dependency Discovery` ارتباط دارند.

یکی از نتایج این محدودیت‌ها آن بود که دستور `#line` نیز نمی‌توانست در برخی موقعیت‌های ابتدایی فایل قرار بگیرد.

برای مثال:

```cpp
#line 1 "A.cppm"

export module a;
```

این ساختار با محدودیت قبلی ناسازگار بود.

#### **مشکل در ابزارهای Build**

برخی ابزارهای Build و Compilation، Source File را ابتدا Preprocess می‌کنند و سپس خروجی Preprocessed را دوباره به Compiler می‌دهند.

در چنین شرایطی، خروجی Preprocessing معمولاً شامل دستورهای `#line` یا Line Markerهای اختصاصی Compiler است.

برای مثال، یک ابزار می‌تواند خروجی‌ای مشابه ساختار زیر تولید کند:

```cpp
#line 1 "library.cppm"

export module library;
```

اگر استاندارد اجازه قرارگیری `#line` پیش از Module Declaration را ندهد، Compiler نمی‌تواند این خروجی را به‌عنوان یک ورودی معتبر Module پردازش کند.

این موضوع در ابزارهایی مانند موارد زیر اهمیت دارد:

- [build2](https://build2.org/?utm_source=chatgpt.com) برای مدیریت Build.
- [ccache](https://ccache.dev/?utm_source=chatgpt.com) برای Cache کردن نتایج کامپایل.
- [distcc](https://www.distcc.org/?utm_source=chatgpt.com) برای Distributed Compilation.

#### **راهکار ارائه‌شده در P3868R1**

پیشنهاد P3868R1 مشخص می‌کند که دستورهای `#line` باید بتوانند در هر خطی از Module File ظاهر شوند.

در نتیجه، نمونه زیر مجاز خواهد بود:

```cpp
#line 1 "library.cppm"

export module library;

export int get_value() {
    return 42;
}
```

همچنین این قابلیت صرفاً به ابتدای فایل محدود نیست و ساختار جدید Preprocessing اجازه استفاده از Line Directiveها در بخش‌های مختلف Module File را می‌دهد.

#### **تغییرات در Preprocessing Grammar**

این پیشنهاد در Grammar مربوط به `module-file` تغییر ایجاد می‌کند.

در ساختار موردنظر، Line Directiveها پیش از Global Module Fragment اختیاری قرار می‌گیرند:

```plaintext
module-file:
    line-directives? pp-global-module-fragment?
    pp-module group? pp-private-module-fragment?
```

همچنین `line-directive` به‌عنوان یک ساختار مشخص در Grammar مربوط به Preprocessor معرفی می‌شود.

هدف این تغییر آن است که `#line` از محدودیت عمومی مربوط به سایر Control Lineها مستثنا شود.

نکته مهم این است که P3868R1 مجوزی عمومی برای قرار دادن هر دستور Preprocessor قبل از Module Declaration ایجاد نمی‌کند. دامنه تغییر، Line Directiveها است.

#### **مثال کاربردی در Code Generation**

فرض کنید یک ابزار تولید کد، یک Module Interface تولید می‌کند.

```cpp
// Generated source

#line 1 "generated/network.cppm"

export module network;

export namespace network {

    int connect();
}
```

در این ساختار، ابزار تولید کد می‌تواند اطلاعات مربوط به فایل و شماره خط را حفظ کند.

این ویژگی به‌خصوص زمانی مفید است که:

- Source Code از فایل‌های Template تولید شده باشد.
- کد نهایی با ابزارهای دیگر Transform شود.
- خطاهای Compiler باید به فایل منطقی اصلی ارجاع داده شوند.
- خروجی Preprocessor مستقیماً وارد مرحله کامپایل شود.

#### **تفاوت P3868R1 با P3034R1**

این دو پیشنهاد از جنبه‌های متفاوتی به Dependency Discovery مربوط هستند.

| ویژگی                | P3034R1                                 | P3868R1                          |
| -------------------- | --------------------------------------- | -------------------------------- |
| موضوع                | محدودیت Macro در نام Module             | مجاز کردن `#line`                |
| هدف                  | ساده‌سازی Module Discovery              | سازگاری Preprocessing            |
| تأثیر بر Build       | کاهش نیاز به Preprocessing برای کشف نام | جلوگیری از رد خروجی Preprocessed |
| تأثیر بر Source Code | ممکن است کد قدیمی را نامعتبر کند        | کد بیشتری را معتبر می‌کند        |
| کاربرد اصلی          | Build Graph و Cache                     | Code Generation و Build Pipeline |

در واقع، P3034R1 به ابزارها کمک می‌کند Module را راحت‌تر شناسایی کنند و P3868R1 مانع از آن می‌شود که خروجی معمول ابزارهای Preprocessing به دلیل وجود Line Marker نامعتبر شود.

### **بررسی پیشنهاد P3618R0 و اتصال main به Global Module**

Allow attaching main to the global module · فوریه ۲۰۲۵

پیشنهاد [P3618R0](https://wg21.link/P3618R0?utm_source=chatgpt.com) یکی از اصلاحات مهم در ارتباط میان Named Module و Global Module است.

این پیشنهاد به یک نیاز عملی در تست‌نویسی و دسترسی به جزئیات داخلی Module می‌پردازد.

#### **محدودیت تابع main در نسخه‌های قبلی**

در ++C، تابع `main` نقطه ورود اجرای برنامه است.

در مدل Modules، تابع `main` باید به Global Module تعلق داشته باشد و قرار گرفتن آن در Named Module با محدودیت‌های استاندارد مواجه است.

برای مثال، کد زیر در مدل قبلی معتبر نبود:

```cpp
export module math;

int main() {
    return 0;
}
```

دلیل اهمیت این محدودیت زمانی مشخص می‌شود که بخواهیم برای تست کردن Implementation داخلی یک Module از همان Translation Unit استفاده کنیم.

#### **مشکل Unit Testing در Named Module**

فرض کنید یک Module شامل توابعی باشد که Export نشده‌اند:

```cpp
// math.cppm

export module math;

export int add(int a, int b);

int internal_calculation(int value) {
    return value * 2;
}

int add(int a, int b) {
    return internal_calculation(a) +
           internal_calculation(b);
}
```

تابع `internal_calculation` بخشی از Interface عمومی نیست.

بنابراین یک Translation Unit معمولی که Module را Import می‌کند، نمی‌تواند مستقیماً به آن دسترسی داشته باشد.

برای تست کردن این تابع، تست باید در Context همان Named Module قرار بگیرد.

اما در مدل قبلی، تعریف `main` در چنین Translation Unitی مجاز نبود.

این مسئله باعث می‌شد توسعه‌دهندگان برای تست جزئیات داخلی Module مجبور به استفاده از روش‌های جایگزین شوند.

برای مثال:

- انتقال تست‌ها به فایل‌های جداگانه و Export کردن موقت APIهای داخلی.
- ایجاد Test Hookهای اضافی.
- استفاده از Frameworkهایی که برای تست داخلی به طراحی خاص نیاز دارند.
- ایجاد ساختارهای تستی پیچیده‌تر.

#### **راهکار P3618R0**

پیشنهاد P3618R0 امکان استفاده از `extern "C++"` برای اتصال تابع `main` به Global Module را فراهم می‌کند.

برای مثال:

```cpp
// math-test.cpp

module math;

extern "C++" int main() {
    return internal_calculation(21) == 42 ? 0 : 1;
}
```

در این مثال:

- فایل یک Module Implementation Unit متعلق به `math` است.
- تابع `internal_calculation` به Named Module متصل است.
- تابع `main` با استفاده از `extern "C++"` به Global Module متصل می‌شود.
- تابع `main` می‌تواند به declarations داخلی Module در Context همان Module دسترسی داشته باشد.

این ویژگی امکان نوشتن Test Entry Point در همان Module را فراهم می‌کند، بدون اینکه لازم باشد جزئیات داخلی Module به Interface عمومی Export شوند.

#### **نقش extern "C++" در Module System**

برای درک این تغییر باید تفاوت میان Language Linkage و Module Attachment را بشناسیم.

در ++C23، سازوکار `extern "C++"` در Module System می‌تواند برای متصل کردن یک Declaration به Global Module استفاده شود.

برای مثال:

```cpp
export module library;

void internal_function();

extern "C++" void global_function();
```

در این ساختار:

- `internal_function` به Named Module متصل است.
- `global_function` به Global Module متصل است.

نکته مهم این است که `extern "C++"` در این کاربرد فقط برای تعیین ABI یا نام‌گذاری Symbol نیست؛ بلکه بر Module Attachment نیز تأثیر دارد.

P3618R0 همین سازوکار را برای `main` قابل استفاده می‌کند.

#### **چرا P3618R0 به‌جای اتصال ضمنی main به Global Module؟**

پیش از این پیشنهاد، طرح دیگری با عنوان P3422R1 مطرح شده بود.

ایده آن پیشنهاد این بود که تابع `main` در صورت تعریف در Named Module، به‌صورت ضمنی به Global Module متصل شود.

اما P3618R0 رویکرد متفاوتی دارد:

- اتصال به Global Module باید صریح باشد.
- از یک سازوکار موجود در زبان استفاده شود.
- رفتار ویژه و ضمنی جدیدی برای `main` ایجاد نشود.
- امکان توسعه آینده برای ایده Modular Main حفظ شود.

بنابراین این پیشنهاد به معنی معرفی Modular Main نیست.

**Modular Main** مفهومی متفاوت است که در آن ممکن است هر Module نقطه ورود اختصاصی خود را داشته باشد. P3618R0 چنین قابلیتی را معرفی نمی‌کند.

#### **محدودیت‌های تابع main همچنان برقرار هستند**

این پیشنهاد فقط امکان استفاده از Language Linkage برابر با `C++` برای `main` را فراهم می‌کند.

محدودیت‌های اصلی تابع `main` همچنان پابرجا هستند.

برای مثال، موارد زیر همچنان معتبر نیستند:

```cpp
export module application;

extern "C++" inline int main() {
    return 0;
}
```

زیرا `main` نباید `inline` باشد.

همچنین مواردی مانند تعریف `main` به‌صورت `static`، `constexpr` یا `consteval` همچنان ممنوع هستند.

از طرف دیگر، `main` نباید با Language Linkage غیر از `C++` تعریف شود.

#### **استفاده عملی در تست داخلی Module**

ساختار زیر نمونه‌ای از یک کاربرد مناسب است:

```cpp
// database.cppm

export module database;

namespace database::detail {

    int normalize_id(int id) {
        return id < 0 ? -id : id;
    }

}

export int process_id(int id) {
    return database::detail::normalize_id(id);
}
```

```cpp
// database-test.cpp

module database;

extern "C++" int main() {
    using database::detail::normalize_id;

    if (normalize_id(-10) != 10) {
        return 1;
    }

    if (normalize_id(20) != 20) {
        return 2;
    }

    return 0;
}
```

در این طراحی:

- Interface عمومی فقط `process_id` را Export می‌کند.
- جزئیات داخلی در Named Module باقی می‌مانند.
- فایل تست به همان Named Module متصل است.
- نقطه ورود برنامه به Global Module متصل می‌شود.

این روش برای تست‌های کوچک، تست‌های سطح پایین و برخی Test Harnessهای اختصاصی مفید است.

البته برای پروژه‌های بزرگ، همچنان استفاده از Frameworkهای تست و جدا کردن Test Runner از Implementation معمولاً انتخاب بهتری است.

## **بررسی مرزهای Preprocessor در Module Declaration**

### **محدودیت دستورهای Preprocessor پیش از Module Declaration**

یکی از مهم‌ترین تفاوت‌های Modules با مدل سنتی Headerها، محدودیت‌هایی است که برای ساختار ابتدایی Module File در نظر گرفته شده‌اند.

در یک Translation Unit معمولی، می‌توان دستورهای Preprocessor را تقریباً در هر بخش از فایل قرار داد.

اما در Module Unit، محل قرارگیری Module Declaration اهمیت ویژه‌ای دارد.

برای مثال:

```cpp
#define BUILD_VERSION 2

export module application;

export int version() {
    return BUILD_VERSION;
}
```

در این ساختار، Macro در بخش بعد از Module Declaration تعریف شده است و مشکلی ندارد.

اما برای استفاده از Headerهایی که باید بخشی از Global Module باشند، معمولاً باید از Global Module Fragment استفاده کرد:

```cpp
module;

#include <string>
#include <vector>

export module application;

export class Application {
public:
    std::string name;
    std::vector<int> values;
};
```

در این مثال، دستور `module;` آغاز Global Module Fragment است.

دستورهای `#include` در این قسمت پردازش می‌شوند و declarations حاصل به Global Module تعلق دارند.

### **مفهوم Global Module Fragment**

Global Module Fragment یک بخش اختیاری در ابتدای Module Unit است که امکان استفاده از Headerهای سنتی را فراهم می‌کند.

ساختار کلی آن به شکل زیر است:

```cpp
module;

#include <header_one>
#include <header_two>

export module my_module;

// Module purview starts here
```

این بخش برای زمانی طراحی شده است که یک Module باید از Headerهای موجود استفاده کند، بدون اینکه declarations آن Headerها به Named Module متصل شوند.

توجه کنید که Global Module Fragment خودش یک Named Module نیست.

همچنین وجود آن به معنی Export شدن declarations مربوط به Headerها نیست.

### **مفهوم Module Purview**

پس از Module Declaration، فایل وارد بخشی به نام `Module Purview` می‌شود.

برای مثال:

```cpp
module;

#include <vector>

export module storage;

export class Storage {
public:
    std::vector<int> values;
};
```

در این مثال، کد پس از `export module storage;` در Module Purview قرار دارد.

این بخش شامل declarations و دستورهای مجاز مربوط به Module است.

تفاوت اصلی Global Module Fragment و Module Purview در Module Attachment و نحوه مدیریت declarations است.

| ویژگی                 | Global Module Fragment          | Module Purview                   |
| --------------------- | ------------------------------- | -------------------------------- |
| محل قرارگیری          | قبل از Module Declaration       | بعد از Module Declaration        |
| هدف                   | سازگاری با Headerهای قدیمی      | تعریف Interface و Implementation |
| Module Attachment     | Global Module                   | Named Module                     |
| استفاده از `#include` | مجاز                            | با محدودیت‌های Module System     |
| Export                | مستقیماً بخشی از Interface نیست | امکان Export وجود دارد           |

### **مرز Preprocessing و اهمیت آن**

یکی از اهداف طراحی Modules این است که Compiler و Build System بتوانند ساختار Moduleها را بدون نیاز به پردازش کامل تمام Headerها شناسایی کنند.

این موضوع به‌خصوص در پروژه‌هایی اهمیت دارد که تعداد زیادی Module دارند.

در مدل سنتی، `#include` می‌تواند محتوای زیادی را وارد Translation Unit کند و Macroهای متعددی تعریف کند.

اگر Module Declaration تحت تأثیر این Macroها باشد، تشخیص ساختار Module به Preprocessing وابسته می‌شود.

P3034R1 این وابستگی را برای Module Name و Partition Name حذف می‌کند.

از طرف دیگر، P3868R1 اجازه می‌دهد ابزارهای Preprocessing، Line Markerهای لازم را در خروجی خود حفظ کنند.

بنابراین این دو تغییر در کنار یکدیگر، مرز مشخص‌تری میان کشف ساختار Module و اجرای کامل Preprocessor ایجاد می‌کنند.

### **تفاوت Macro در Module Declaration و Macro در Import**

باید میان دو مفهوم زیر تفاوت قائل شد:

```cpp
#define MODULE_NAME graphics

export module MODULE_NAME;
```

```cpp
#define MODULE_NAME graphics

import MODULE_NAME;
```

نمونه اول با محدودیت P3034R1 تعارض دارد؛ زیرا نام Module با یک Object-like Macro تولید شده است.

اما نمونه دوم در محدوده مجاز باقی می‌ماند؛ زیرا P3034R1 Macroها را در Import Declaration ممنوع نمی‌کند.

این تفاوت برای توسعه‌دهندگانی که از Macroهای Configuration در پروژه‌های بزرگ استفاده می‌کنند اهمیت زیادی دارد.

با این حال، استفاده گسترده از Macro برای مدیریت Importها نیز می‌تواند خوانایی و قابلیت تحلیل Source Code را کاهش دهد.

## **تأثیر اصلاحات بر Build System و ساختار پروژه**

### **تغییر در Module Dependency Discovery**

در پروژه‌های مبتنی بر Modules، Build System باید پیش از کامپایل برخی Translation Unitها، وابستگی‌های میان آن‌ها را مشخص کند.

برای مثال:

```cpp
// math.cppm

export module math;

export int add(int a, int b);
```

```cpp
// graphics.cppm

export module graphics;

import math;

export int calculate();
```

```cpp
// main.cpp

import graphics;

int main() {
    return 0;
}
```

در این ساختار، رابطه وابستگی به شکل زیر است:

**math.cppm**

Module: math

Dependency

**graphics.cppm**

Module: graphics

Dependency

**main.cpp**

Executable Translation Unit

Build System باید ابتدا `math` را آماده کند، سپس `graphics` را کامپایل کند و در نهایت Translation Unit مصرف‌کننده را بسازد.

این موضوع برخلاف مدل Headerهای سنتی است که معمولاً می‌توان وابستگی‌ها را هنگام کامپایل هر Translation Unit از طریق Includeها دنبال کرد.

### **نقش P3034R1 در ساخت Dependency Graph**

با حذف Macro از نام Module، Build System می‌تواند Module Declarationها را ساده‌تر شناسایی کند.

برای مثال:

```cpp
export module graphics;
```

نام Module بدون نیاز به Macro Expansion مشخص است.

این موضوع به ابزارهای Build اجازه می‌دهد مرحله‌ای مستقل برای Module Discovery داشته باشند.

چنین مرحله‌ای می‌تواند پیش از شروع کامپایل موازی، فهرست Moduleها و وابستگی‌های مستقیم آن‌ها را استخراج کند.

### **نقش P3868R1 در Pipeline کامپایل**

در یک Pipeline واقعی ممکن است Source Code از چند مرحله عبور کند:

**Source Generator**

**Preprocessor**

**Generated Source + Line Directives**

**Compiler**

**Module Artifacts**

در چنین Pipelineی، وجود `#line` در ابتدای فایل یک اتفاق طبیعی است.

P3868R1 باعث می‌شود این خروجی‌ها با محدودیت محل Module Declaration تعارض نداشته باشند.

### **پیشنهاد ساختار فایل‌ها در پروژه‌های مبتنی بر Modules**

برای پروژه‌های بزرگ، بهتر است Interface و Implementation به‌صورت منطقی از یکدیگر جدا شوند.

برای مثال:

```plaintext
project/
├── modules/
│   ├── math.cppm
│   ├── math-impl.cpp
│   ├── graphics.cppm
│   └── graphics-impl.cpp
├── tests/
│   ├── math-test.cpp
│   └── graphics-test.cpp
└── src/
    └── main.cpp
```

در این ساختار:

- فایل‌های `.cppm` معمولاً برای Module Interface استفاده می‌شوند.
- فایل‌های `.cpp` می‌توانند Implementation Unit باشند.
- فایل‌های تست می‌توانند در صورت نیاز به Internal Entityها به Module مربوط متصل شوند.
- فایل اجرایی اصلی می‌تواند مستقل از جزئیات Implementation باقی بماند.

توجه کنید که پسوندهایی مانند `.cppm` و `.ixx` بخشی از قراردادهای رایج Compilerها و Build Systemها هستند و استاندارد زبان، پسوند خاصی را برای Module File اجباری نمی‌کند.

### **نکات طراحی Build Configuration**

در پروژه‌های واقعی، صرفاً داشتن Source Fileهای Module برای Build موفق کافی نیست.

موارد زیر باید مدیریت شوند:

- ترتیب کامپایل Module Interfaceها.
- تولید و پیدا کردن Compiled Module Interfaceها.
- انتقال مسیر Module Artifactها میان Targetها.
- مدیریت Dependencyهای غیرمستقیم.
- جلوگیری از استفاده هم‌زمان از Artifactهای ناسازگار.
- پاک‌سازی Artifactهای قدیمی پس از تغییر Compiler یا Configuration.

همچنین باید توجه داشت که فرمت فایل‌های Compiled Module Interface معمولاً Compiler-specific است.

بنابراین نباید یک Artifact تولیدشده توسط یک Compiler را بدون تضمین سازگاری به Compiler دیگری منتقل کرد.

## **سازگاری با Moduleهای موجود و Header Unitها**

### **سازگاری با Module Interface Unitهای قدیمی**

پیشنهادهای مورد بررسی، ساختار اصلی Module Interface Unit را تغییر نمی‌دهند.

برای مثال:

```cpp
export module networking;

export class Connection {
public:
    void connect();
};
```

این ساختار همچنان الگوی اصلی تعریف Interface یک Named Module است.

اگر نام Module به‌صورت مستقیم نوشته شده باشد، P3034R1 تأثیر ناسازگاری بر آن ندارد.

اما اگر نام Module با Object-like Macro تولید شده باشد، باید اصلاح شود.

### **سازگاری با Module Implementation Unit**

Implementation Unit نیز همچنان با ساختار متداول خود قابل استفاده است:

```cpp
// networking.cpp

module networking;

void Connection::connect() {
    // Implementation
}
```

در این ساختار، Module Declaration نام Module را مستقیماً مشخص می‌کند.

بنابراین نیازی به تغییر معماری فایل وجود ندارد.

### **سازگاری با Module Partition**

Module Partition برای تقسیم یک Named Module به بخش‌های کوچک‌تر استفاده می‌شود.

برای مثال:

```cpp
// database-core.cppm

export module database:core;

export class DatabaseCore {
public:
    void initialize();
};
```

```cpp
// database.cppm

export module database;

export import :core;
```

در این ساختار، `database:core` یک Partition از Module اصلی `database` است.

محدودیت P3034R1 برای نام Partition نیز اعمال می‌شود.

بنابراین نام `core` نباید از طریق Object-like Macro تولید شود.

نکته مهم این است که Partition به‌صورت مستقل از Named Module اصلی قابل Import نیست.

### **تعامل با Global Module Fragment**

یکی از مهم‌ترین کاربردهای Global Module Fragment، استفاده از Headerهای قدیمی در Moduleهای جدید است.

برای مثال:

```cpp
module;

#include <string>
#include <memory>

export module user;

export class User {
public:
    std::string name;
    std::unique_ptr<int> data;
};
```

در این مثال، Headerها در Global Module Fragment وارد می‌شوند.

بنابراین declarations مربوط به آن‌ها به Global Module متصل هستند، نه به Named Module `user`.

این ویژگی برای مهاجرت تدریجی پروژه‌های قدیمی اهمیت زیادی دارد.

### **تعامل با Header Unit**

Header Unit یکی از سازوکارهای Modules در ++C20 است که امکان Import کردن Headerهای سنتی را فراهم می‌کند.

برای مثال:

```cpp
import <vector>;

int main() {
    std::vector<int> values{1, 2, 3};
}
```

Header Unit با Named Module تفاوت دارد.

در Named Module، توسعه‌دهنده Interface و مرزهای Export را مشخص می‌کند.

اما Header Unit از Header موجود برای تولید یک واحد قابل Import استفاده می‌کند.

برای درک تفاوت این دو روش:

| ویژگی        | Named Module                                      | Header Unit                                           |
| ------------ | ------------------------------------------------- | ----------------------------------------------------- |
| منبع         | Module Interface                                  | Header File                                           |
| تعریف Export | صریح و مبتنی بر Module                            | وابسته به ساختار Header                               |
| Macroها      | در Interface معمولی به‌صورت خودکار منتشر نمی‌شوند | Macroهای Header Unit می‌توانند به Importer منتقل شوند |
| ساختار       | دارای Module Name                                 | مبتنی بر Header                                       |
| کاربرد       | طراحی معماری جدید                                 | استفاده مجدد از Headerهای موجود                       |

### **تفاوت Header Unit و Global Module Fragment**

این دو سازوکار نباید با یکدیگر اشتباه گرفته شوند.

در Global Module Fragment:

```cpp
module;

#include <vector>

export module collections;
```

Header به روش سنتی Preprocessing وارد می‌شود و declarations آن به Global Module متصل می‌شوند.

اما در Header Unit:

```cpp
import <vector>;
```

Header به‌صورت یک واحد قابل Import استفاده می‌شود.

این تفاوت بر Macro Visibility و Module Attachment تأثیر دارد.

### **نکته مهم درباره Macroها**

در Global Module Fragment، Macroهای تعریف‌شده در Headerها می‌توانند برای بخش‌های بعدی همان Translation Unit قابل استفاده باشند.

اما Header Unit رفتار متفاوتی دارد و Macroهای آن می‌توانند در محیط Preprocessor مربوط به Importer نیز در دسترس قرار بگیرند.

بنابراین نباید فرض کرد که Import کردن یک Header Unit از نظر Macroها دقیقاً مشابه Import کردن یک Named Module است.

### **استفاده از extern "C++" در تعامل با Headerها**

در برخی شرایط لازم است declarations یک کتابخانه قدیمی در Global Module باقی بمانند، حتی اگر در یک Module Unit قرار گرفته باشند.

برای مثال:

```cpp
export module compatibility;

extern "C++" {
    void legacy_function();
}
```

این روش می‌تواند برای حفظ Module Attachment و سازگاری با کدهای قدیمی مفید باشد.

با این حال، `extern "C++"` جایگزین عمومی Global Module Fragment یا Header Unit نیست.

هرکدام از این سازوکارها هدف متفاوتی دارند.

## **مهاجرت پروژه‌های قدیمی به اصلاحات ++C26**

### **شناسایی کدهای ناسازگار**

اولین مرحله مهاجرت، بررسی Module Declarationهای موجود است.

برای مثال، الگوهای زیر باید بررسی شوند:

```cpp
#define MODULE_NAME core

export module MODULE_NAME;
```

```cpp
#define PARTITION_NAME implementation

module library:PARTITION_NAME;
```

این ساختارها با محدودیت P3034R1 سازگار نیستند.

در مقابل، ساختارهای زیر از نظر این محدودیت مشکلی ندارند:

```cpp
export module core;
```

```cpp
module library:implementation;
```

### **اصلاح Macroهای مربوط به Module Name**

بهترین روش این است که نام Moduleها به‌صورت مستقیم در Source Fileها تعریف شود.

اگر پروژه برای Platformهای مختلف از نام‌های متفاوت Module استفاده می‌کند، بهتر است انتخاب فایل مناسب به Build Configuration منتقل شود.

برای مثال:

```plaintext
modules/
├── platform_windows.cppm
├── platform_linux.cppm
└── platform_generic.cppm
```

در این مدل، هر فایل می‌تواند نام Module مشخص و ثابتی داشته باشد و Build System فایل مناسب را انتخاب کند.

### **بررسی خروجی Preprocessor**

اگر پروژه از ابزارهای Preprocessing مستقل استفاده می‌کند، باید خروجی آن‌ها با Module System سازگار باشد.

به‌خصوص وجود `#line` در ابتدای فایل نباید به‌عنوان یک خطای ساختاری در نظر گرفته شود، مشروط به اینکه Compiler مورد استفاده از اصلاح مربوط پشتیبانی کند.

### **اصلاح Test Harnessها**

اگر تست‌های داخلی پروژه در Named Module قرار دارند، می‌توان از قابلیت P3618R0 برای تعریف `main` استفاده کرد.

برای مثال:

```cpp
module core;

extern "C++" int main() {
    return internal_test() ? 0 : 1;
}
```

این روش نیازی به Export کردن توابع داخلی ندارد.

با این حال، باید مطمئن شد که فایل تست فقط در Target مربوط به تست استفاده می‌شود و به‌اشتباه وارد Build کتابخانه اصلی نمی‌شود.

### **مدیریت نسخه‌های Compiler**

در مهاجرت به ++C26، نباید صرفاً به فعال کردن گزینه استاندارد جدید Compiler اکتفا کرد.

پشتیبانی از Modules و اصلاحات مرتبط با آن ممکن است میان نسخه‌های مختلف Compiler متفاوت باشد.

همچنین ممکن است یک Compiler از P3034R1 پشتیبانی کند، اما هنوز P3868R1 یا P3618R0 را به‌طور کامل پیاده‌سازی نکرده باشد.

بنابراین باید هر قابلیت را جداگانه بررسی و آزمایش کرد.

## **وضعیت پشتیبانی Compilerها**

### **بررسی وضعیت پیاده‌سازی**

پشتیبانی از Modules در Compilerهای مختلف به‌صورت تدریجی توسعه یافته است.

نکته مهم این است که پشتیبانی از استاندارد ++C20 Modules الزاماً به معنی پشتیبانی از تمام اصلاحات بعدی آن نیست.

در زمان بررسی این موضوع، باید سه سطح پشتیبانی را از یکدیگر تفکیک کرد:

- پشتیبانی از اصل Modules در ++C20.
- پشتیبانی از اصلاحات مرتبط با Module Dependency Discovery.
- پشتیبانی از اصلاحات اختصاصی ++C26.

### **وضعیت Compilerهای اصلی**

| Compiler    | نکات قابل توجه                                                             |
| ----------- | -------------------------------------------------------------------------- |
| GCC         | پشتیبانی از بخش‌هایی از Modules و توسعه تدریجی قابلیت‌های ++C26            |
| Clang       | پیاده‌سازی تدریجی اصلاحات Modules و قابلیت‌های ++C26                       |
| MSVC        | پشتیبانی از Modules با استفاده از ابزارهای اختصاصی و توسعه قابلیت‌های جدید |
| Apple Clang | وضعیت پشتیبانی وابسته به نسخه و تغییرات متناظر با LLVM                     |

برای بررسی دقیق وضعیت، منابع زیر مفید هستند:

- [Clang C++ Status](https://clang.llvm.org/cxx_status.html?utm_source=chatgpt.com) برای بررسی قابلیت‌های استاندارد.
- [GCC C++ Status](https://gcc.gnu.org/projects/cxx-status.html?utm_source=chatgpt.com) برای بررسی پشتیبانی GCC.
- [MSVC Language Conformance](https://learn.microsoft.com/en-us/cpp/overview/visual-cpp-language-conformance?utm_source=chatgpt.com) برای بررسی وضعیت MSVC.
- [Compiler Support در cppreference](https://cppreference.com/w/cpp/compiler_support?utm_source=chatgpt.com) برای مقایسه کلی Compilerها.

### **نکته مهم درباره آزمایش قابلیت‌ها**

برای بررسی واقعی پشتیبانی، بهتر است هر قابلیت را با یک نمونه مستقل آزمایش کنید.

برای مثال، آزمایش P3034R1:

```cpp
#define MODULE_NAME test_module

export module MODULE_NAME;
```

انتظار می‌رود این ساختار با اجرای محدودیت مربوط به P3034R1 نامعتبر شناخته شود.

آزمایش P3868R1:

```cpp
#line 1 "test.cppm"

export module test_module;
```

انتظار می‌رود این ساختار با پشتیبانی از P3868R1 معتبر باشد.

آزمایش P3618R0:

```cpp
export module test_module;

int internal_function() {
    return 42;
}

extern "C++" int main() {
    return internal_function() == 42 ? 0 : 1;
}
```

این مثال باید در محیطی که P3618R0 را پیاده‌سازی کرده است، امکان تعریف `main` در Module Unit را فراهم کند.

نکته مهم این است که برای ارزیابی کامل، باید علاوه بر پذیرش Syntax، رفتار Module Attachment و اجرای واقعی برنامه نیز بررسی شود.

### **انتخاب Compiler برای پروژه‌های ++C26**

برای پروژه‌های حرفه‌ای بهتر است قابلیت‌های مورد نیاز در Build Configuration به‌صورت صریح مشخص شوند.

برای مثال، صرفاً تنظیم استاندارد زبان به `C++26` یا گزینه‌هایی مانند `-std=c++2c` تضمین نمی‌کند که تمام قابلیت‌های جدید Modules در نسخه مورد استفاده پیاده‌سازی شده باشند.

همچنین باید به موارد زیر توجه شود:

- نسخه دقیق Compiler.
- وضعیت پیاده‌سازی هر WG21 Paper.
- سازگاری Compiler با Build System.
- پشتیبانی از Module Mapper.
- مدیریت Compiled Module Interfaceها.
- رفتار Compiler در Preprocessed Input.
- سازگاری ابزارهای Cache و Distributed Compilation.

## **اشتباهات رایج و نکات طراحی**

### **اشتباه در استفاده از Macro برای Module Name**

یکی از اشتباهات رایج، تصور این است که چون Preprocessor می‌تواند Macro را به نام معتبر تبدیل کند، استفاده از آن در Module Declaration نیز همیشه معتبر خواهد بود.

در اصلاح P3034R1، معتبر بودن نتیجه Macro Expansion کافی نیست.

نام Module و Partition باید با محدودیت‌های جدید مطابقت داشته باشند.

### **اشتباه در تفسیر P3868R1**

مجاز شدن `#line` پیش از Module Declaration به معنی مجاز شدن تمام دستورات Preprocessor در آن قسمت نیست.

این پیشنهاد فقط Line Directiveها را هدف قرار می‌دهد.

بنابراین نباید از آن نتیجه گرفت که می‌توان `#include`، `#define` یا سایر Control Lineها را بدون رعایت قواعد Global Module Fragment در ابتدای فایل قرار داد.

### **اشتباه در استفاده از extern "C++"**

باید توجه داشت که `extern "C++"` برای `main` به معنی تغییر ABI یا ایجاد یک Modular Entry Point جدید نیست.

هدف P3618R0 اتصال صریح `main` به Global Module است.

همچنین این قابلیت به معنای دسترسی آزاد تمام Translation Unitهای پروژه به Internal Entityهای Module نیست.

دسترسی به جزئیات داخلی همچنان به قواعد Module Attachment و محدوده دسترسی declarations وابسته است.

### **اشتباه در مقایسه Named Module و Header Unit**

Named Module و Header Unit دو روش متفاوت برای استفاده مجدد از کد هستند.

نباید تصور کرد که Header Unit تمام مزایای معماری یک Named Module را ارائه می‌دهد.

به‌خصوص در پروژه‌هایی که Macroها نقش مهمی دارند، تفاوت رفتار این دو سازوکار باید به‌دقت بررسی شود.

### **اشتباه در فرض سازگاری کامل Artifactها**

فایل‌های Compiled Module Interface معمولاً به Compiler و Configuration خاصی وابسته هستند.

بنابراین انتقال مستقیم Artifactهای Modules میان نسخه‌های مختلف Compiler یا محیط‌های ناسازگار می‌تواند باعث خطا شود.

بهتر است Module Artifactها در Build Directory مجزا و وابسته به Compiler، نسخه استاندارد و Configuration تولید شوند.

## **مقایسه نهایی سه پیشنهاد**

سه پیشنهاد اصلی مورد بررسی، مشکلات متفاوتی را در معماری Modules حل می‌کنند.

| ویژگی                 | P3034R1                                             | P3868R1                           | P3618R0                            |
| --------------------- | --------------------------------------------------- | --------------------------------- | ---------------------------------- |
| موضوع اصلی            | Module Declaration                                  | Preprocessor                      | Module Attachment                  |
| تغییر کلیدی           | ممنوعیت Object-like Macro در نام Module و Partition | مجاز شدن `#line` در Module File   | اتصال صریح `main` به Global Module |
| هدف اصلی              | ساده‌سازی Module Discovery                          | سازگاری با ابزارهای Preprocessing | تسهیل تست داخلی Module             |
| تأثیر بر Build System | بهبود کشف وابستگی‌ها                                | بهبود سازگاری Pipeline            | ساده‌تر شدن Test Targetها          |
| تغییر ناسازگار        | بله، برای کدهای Macro-based                         | عمدتاً توسعه‌دهنده سازگاری        | تبدیل کد قبلاً نامعتبر به کد معتبر |

## **بهترین روش‌های عملی برای توسعه‌دهندگان**

برای استفاده مؤثر از اصلاحات جدید، رعایت چند اصل معماری توصیه می‌شود.

### **طراحی Module Nameهای ثابت**

نام Moduleها را مستقیماً در Source Code بنویسید و انتخاب نسخه‌های مختلف را به Build Configuration بسپارید.

### **جداسازی Interface و Implementation**

Interface عمومی را تا حد امکان کوچک نگه دارید و جزئیات داخلی را در Implementation Unit قرار دهید.

### **استفاده هدفمند از Global Module Fragment**

برای سازگاری با Headerهای قدیمی از Global Module Fragment استفاده کنید، اما وابستگی به Headerها را به Interfaceهای عمومی جدید منتقل نکنید، مگر اینکه واقعاً لازم باشد.

### **استفاده مناسب از Header Unit**

برای مهاجرت تدریجی کتابخانه‌های قدیمی، Header Unit می‌تواند گزینه مناسبی باشد.

اما برای APIهای جدید و معماری بلندمدت، Named Module معمولاً کنترل بیشتری بر Interface عمومی فراهم می‌کند.

### **حفظ اطلاعات Source Location**

اگر ابزارهای Code Generation یا Preprocessing اختصاصی دارید، از `#line` برای حفظ اطلاعات فایل و شماره خط استفاده کنید و سازگاری خروجی را با Compilerهای هدف آزمایش کنید.

### **تست کردن Implementation داخلی**

در صورت نیاز به تست مستقیم Internal Entityها، قابلیت P3618R0 می‌تواند بدون Export کردن APIهای آزمایشی به طراحی Test Harness کمک کند.

## **جمع‌بندی**

اصلاحات Modules در ++C26 نشان‌دهنده حرکت استاندارد به سمت یک معماری قابل‌تحلیل‌تر، سازگارتر با ابزارهای Build و کاربردی‌تر برای پروژه‌های بزرگ است.

سه پیشنهاد بررسی‌شده هرکدام بخشی از این مسیر را تکمیل می‌کنند:

- **P3034R1** با محدود کردن Macroها در Module Declaration، کشف نام Module و ساخت Dependency Graph را ساده‌تر می‌کند.
- **P3868R1** با مجاز کردن `#line` پیش از Module Declaration، تعامل Modules با Preprocessorها، Code Generatorها و ابزارهای Build را بهبود می‌دهد.
- **P3618R0** با فراهم کردن امکان اتصال صریح `main` به Global Module، نوشتن تست برای Internal Entityهای Named Module را ساده‌تر می‌کند.

نکته اساسی این است که این اصلاحات جایگزین معماری اصلی Modules در ++C20 نیستند؛ بلکه محدودیت‌هایی را برطرف می‌کنند که در استفاده واقعی از این قابلیت و یکپارچه‌سازی آن با ابزارهای توسعه آشکار شده‌اند.

برای توسعه‌دهندگان حرفه‌ای، مهم‌ترین نتیجه این تغییرات آن است که طراحی Moduleها باید بیش از گذشته با نیازهای Build System، مدیریت Dependencyها، تست‌پذیری و سازگاری با ابزارهای توسعه هماهنگ باشد.

## **منابع و مراجع استاندارد**

برای مطالعه دقیق متن پیشنهادها و جزئیات تغییرات استاندارد، منابع اصلی WG21 در دسترس هستند.

### **مقالات اصلی WG21**

- [**P3034R1 – Module Declarations Shouldn’t be Macros**](https://wg21.link/P3034R1?utm_source=chatgpt.com)

  مقاله‌ای درباره محدودیت Macro در نام Module و Partition و تأثیر آن بر Module Dependency Discovery.
- [**P3868R1 – Allow #line before module declarations**](https://wg21.link/P3868R1?utm_source=chatgpt.com)

  مقاله‌ای درباره اصلاح Preprocessing Grammar و سازگاری `#line` با Module Declaration.
- [**P3618R0 – Allow attaching main to the global module**](https://wg21.link/P3618R0?utm_source=chatgpt.com)

  مقاله‌ای درباره استفاده از `extern "C++"` برای اتصال تابع `main` به Global Module.

### **مقالات مرتبط**

- [P1857R3 – Modules Dependency Discovery](https://wg21.link/P1857R3?utm_source=chatgpt.com): مبانی محدودیت‌های Preprocessing و کشف وابستگی‌های Modules.
- [P3422R1 – Allow main function in named modules](https://wg21.link/P3422R1?utm_source=chatgpt.com): رویکرد جایگزین برای قرار دادن `main` در Module Unit.
- [P1203R0 – Modular main()](https://wg21.link/P1203R0?utm_source=chatgpt.com): بررسی ایده Modular Main و نقطه ورود مستقل برای Moduleها.

### **منابع تکمیلی**

- [cppreference – C++ Modules](https://en.cppreference.com/w/cpp/language/modules?utm_source=chatgpt.com): مرجع ساختار Modules، Module Unitها، Partitionها و Import.
- [WG21 – C++ Standards Committee](https://www.open-std.org/jtc1/sc22/wg21/?utm_source=chatgpt.com): اسناد و پیشنهادهای رسمی کمیته استانداردسازی ++C.
- [Clang C++ Status](https://clang.llvm.org/cxx_status.html?utm_source=chatgpt.com): وضعیت پیاده‌سازی قابلیت‌های استاندارد در Clang.
- [GCC C++ Status](https://gcc.gnu.org/projects/cxx-status.html?utm_source=chatgpt.com): وضعیت پشتیبانی GCC از استانداردهای مختلف ++C.

مبنای فنی این مستند: پیشنهادهای WG21 با شناسه‌های P3034R1، P3868R1 و P3618R0 و اسناد مرتبط با Modules در ++C20 و ++C23.

---

## 🤝 مشارکت ها

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>