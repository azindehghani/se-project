<div dir="rtl">

# جلسهٔ ۳ | مدل‌سازی گردش کتاب

![موارد کاربرد کتابدار و عضو در سامانهٔ امانت](assets/use-case.svg)

## سناریوی اصلی

کتابدار کارت عضو و بعد بارکد ۱۲۱ رو می‌خونه. عضو دو امانت باز و بدون تأخیر داره. با تأیید کتابدار، ۱۲۱ به‌عنوان سومین امانت ثبت می‌شه. تاریخ برگشت روی رسید میاد. عضو بعدی با جست‌وجوی سووشون یک جلد آزاد می‌بینه، چون ۱۲۲ هنوز روی قفسه است.

## نمودار فعالیت ثبت امانت

</div>

```mermaid
flowchart TD
    s((شروع)) --> a[اسکن کارت و بارکد]
    a --> b[تأیید کتابدار و شروع تراکنش]
    b --> c{عضو فعال و مجاز است؟}
    c -->|خیر| d[اعلام مشکل عضویت، تأخیر یا سقف امانت]
    c -->|بله| e{نسخه موجود و آزاد است؟}
    e -->|خیر| f[اعلام مشکل بارکد یا آزاد نبودن نسخه]
    e -->|بله| g[ثبت امانت با مهلت ۱۴ روز]
    g --> h[نهایی کردن تراکنش و نمایش رسید]
    d --> i[لغو تراکنش]
    f --> i
    h --> z((پایان))
    i --> z
```

<div dir="rtl">

## نمودار کلاس‌ها

</div>

```mermaid
classDiagram
    class Book {
        +int id
        +String title
        +String author
    }
    class Copy {
        +String barcode
        +int bookId
    }
    class Member {
        +int id
        +bool active
        +canBorrow(openCount, overdue)
    }
    class Loan {
        +int id
        +Date issuedOn
        +Date dueOn
        +Date returnedOn
        +int renewals
        +renew(today)
        +close(today)
    }
    class LoanService {
        +borrow(memberId, barcode)
        +checkIn(barcode)
        +renew(memberId, loanId)
    }
    Book "1" o-- "0..*" Copy : groups
    Member "1" -- "0..*" Loan : borrows
    Copy "1" -- "0..*" Loan : history
    LoanService ..> Member : checks
    LoanService ..> Copy : locates
    LoanService ..> Loan : manages
```

<div dir="rtl">

رابطهٔ عنوان و نسخه از نوع تجمیعه. هر نسخه زیر یک عنوان قرار می‌گیره. عضو و نسخه هر دو با امانت ارتباط ساده دارن. چند امانت برای یک جلد مربوط به تاریخچه‌اشه. در هر لحظه حداکثر یک مورد می‌تونه تاریخ برگشت خالی داشته باشه. فلش‌های خط‌چین وابستگی کلاس کنترل به کلاس‌های دامنه رو نشون می‌دن.

## کارت CRC کلاس کنترل

| کلاس | مسئولیت | همکار |
| --- | ---: | --- |
| LoanService | گرفتن وضعیت عضو و بررسی مجوز امانت | Member |
| LoanService | پیدا کردن نسخه از روی بارکد | Copy |
| LoanService | هماهنگی ایجاد، تمدید و بستن امانت در تراکنش | Loan و مخزن داده |

## نمودار توالی تحویل

</div>

```mermaid
sequenceDiagram
    actor L as کتابدار
    participant UI as پیشخوان
    participant S as LoanService
    participant DB as پایگاه داده
    L->>UI: تأیید کارت و بارکد ۱۲۱
    UI->>S: borrow(memberId, 121)
    S->>DB: شروع تراکنش و قفل عضو، سپس نسخه
    DB-->>S: وضعیت عضو و امانت‌های باز
    alt عضو مجاز و نسخه آزاد
        S->>DB: ثبت امانت و نهایی کردن تراکنش
        DB-->>S: شناسه و تاریخ سررسید
        S-->>UI: رسید
        UI-->>L: تحویل کتاب
    else محدودیت عضو یا نسخه
        S->>DB: لغو تراکنش
        S-->>UI: علت رد
        UI-->>L: نمایش پیام
    end
```

<div dir="rtl">

[نیازمندی‌ها](REQUIREMENTS.md) · [فهرست](README.md) · [طراحی](DESIGN_CONCEPTS.md)

</div>
