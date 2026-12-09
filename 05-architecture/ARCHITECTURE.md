# ARCHITECTURE.md — معماری لایه‌ای و اینترفیس کامپوننت‌ها

> درس مهندسی نرم‌افزار — تکلیف جلسه ۵: معماری نرم‌افزار و طراحی لایه‌ای (فصل ۱۰ و ۱۱ پرسمن)
> پروژه: **نوبت‌یار** (سیستم رزرو نوبت آنلاین دکتر)
> نویسنده: [تینا درودیان]

این سند بر پایه‌ی ماژول‌های [`MODULES.md`](../04-modules-cohesion-coupling/MODULES.md) و نیازمندی‌های [`REQUIREMENTS.md`](../02-requirements/REQUIREMENTS.md) نوشته شده است.

---

## ۱. انتخاب سبک معماری

**سبک انتخابی: معماری لایه‌ای (Layered Architecture) با استقرار Monolith ماژولار.**

| دلیل | توضیح |
|------|--------|
| **تفکیک دغدغه‌ها** | رابط کاربری، منطق کسب‌وکار و دسترسی به داده از هم جدا هستند (Separation of Concerns). |
| **قابلیت تست** | هر لایه به‌تنهایی با Mock لایه‌ی زیرین تست می‌شود (NFR-13). |
| **سادگی** | برای پروژه‌ی انفرادی و یک‌ترمی، پیچیدگی Microservices توجیه ندارد. |
| **قابلیت نگهداری** | تغییر پایگاه داده یا درگاه پرداخت فقط روی یک لایه اثر می‌گذارد. |
| **تطابق با ماژول‌ها** | هر ماژول M1 تا M7 در لایه‌ی منطق کسب‌وکار یک سرویس دارد. |

**معایب و مصالحه‌ها (Trade-offs):**
- عبور درخواست از چند لایه اندکی سربار کارایی ایجاد می‌کند (با کش و ایندکس جبران می‌شود).
- اگر لایه‌ها رعایت نشوند، معماری به Big Ball of Mud تبدیل می‌شود، پس قوانین زیر الزامی است.

**قوانین وابستگی:**
1. هر لایه فقط به لایه‌ی **مستقیماً زیرین** خود وابسته است (Strict Layering).
2. وابستگی به سیستم‌های خارجی فقط از طریق **اینترفیس و Adapter** است (Dependency Inversion).
3. لایه‌ی ارائه هیچ‌گاه مستقیم به Repository یا دیتابیس دسترسی ندارد.

---

## ۲. نمودار معماری لایه‌ای

```mermaid
flowchart TB
    subgraph L1["لایه ارائه (Presentation Layer)"]
        UI["وب‌اپ واکنش‌گرا (فارسی RTL)"]
        API["REST API Controllers"]
    end

    subgraph L2["لایه منطق کسب‌وکار (Business / Service Layer)"]
        S1["M1: UserService"]
        S2["M2: DoctorService"]
        S3["M3: ScheduleService"]
        S4["M4: AppointmentService"]
        S5["M5: PaymentService"]
        S6["M6: NotificationService"]
        S7["M7: ReportService"]
    end

    subgraph L3["لایه دسترسی به داده (Data Access Layer)"]
        R1["UserRepository"]
        R2["DoctorRepository"]
        R3["SlotRepository"]
        R4["AppointmentRepository"]
        R5["PaymentRepository"]
    end

    subgraph L4["لایه داده (Data Layer)"]
        DB[("پایگاه داده رابطه‌ای")]
    end

    subgraph LI["لایه یکپارچه‌سازی (Integration Adapters)"]
        AD1["BankGatewayAdapter"]
        AD2["SmsGatewayAdapter"]
    end

    EXT1["🏦 درگاه پرداخت"]
    EXT2["📱 سرویس پیامک"]
    CC["مسائل مشترک (Cross-cutting):<br/>احراز هویت و RBAC، Logging،<br/>اعتبارسنجی، تنظیمات"]

    UI --> API
    L1 --> L2
    L2 --> L3
    L3 --> L4
    S5 --> AD1
    S6 --> AD2
    AD1 -.-> EXT1
    AD2 -.-> EXT2
    CC -.-> L1
    CC -.-> L2
```

### نگاشت ماژول‌ها به لایه‌ها

| لایه | کامپوننت‌ها | مسئولیت |
|------|--------------|----------|
| **Presentation** | UI، Controllers | نمایش، دریافت ورودی، تبدیل HTTP به فراخوانی سرویس، بدون منطق کسب‌وکار |
| **Business (Service)** | `UserService` تا `ReportService` | قوانین کسب‌وکار (مثلاً جلوگیری از رزرو هم‌زمان و محدودیت لغو) |
| **Data Access** | Repositoryها | ذخیره و بازیابی داده؛ پنهان‌سازی SQL |
| **Data** | پایگاه داده | نگهداری دائمی داده‌ها |
| **Integration** | Adapterها | ترجمه‌ی بین سیستم ما و API خارجی |
| **Cross-cutting** | امنیت، لاگ، اعتبارسنجی | سرویس‌های مشترک بین لایه‌ها |

### پشته‌ی فناوری پیشنهادی

| بخش | فناوری (نمونه) |
|------|------------------|
| Frontend | React + Tailwind (RTL) |
| Backend | Python (FastAPI) یا Node.js (NestJS) |
| پایگاه داده | PostgreSQL |
| ارتباط | REST + JSON روی HTTPS |
| تست | pytest یا Jest |

> فناوری‌ها نمونه هستند؛ معماری به آن‌ها وابسته نیست و می‌توان با گزینه‌های دیگر جایگزین کرد.

---

## ۳. تعریف اینترفیس کامپوننت‌ها (Component Interfaces)

هر سرویس فقط از طریق اینترفیس تعریف‌شده در دسترس است (Information Hiding).

### ۳.۱ اینترفیس‌های لایه‌ی سرویس

#### `IAuthService` (ماژول M1)

| متد | ورودی | خروجی | پیش‌شرط / خطا |
|-----|--------|--------|------------------|
| `register` | `mobile`, `password` | `userId` | شماره نامعتبر یا تکراری: `InvalidMobileError`، `DuplicateUserError` |
| `verifyOtp` | `mobile`, `code` | `bool` | کد منقضی: `OtpExpiredError` |
| `login` | `mobile`, `password` | `token` | اطلاعات اشتباه: `AuthFailedError` |
| `getRole` | `userId` | `Role` | کاربر ناموجود: `UserNotFoundError` |

#### `IDoctorService` (ماژول M2)

| متد | ورودی | خروجی |
|-----|--------|--------|
| `search` | `specialty?`, `name?`, `city?` | `List<DoctorSummary>` |
| `getProfile` | `doctorId` | `DoctorProfile` |

#### `IScheduleService` (ماژول M3)

| متد | ورودی | خروجی | پیش‌شرط / خطا |
|-----|--------|--------|------------------|
| `defineWorkingHours` | `doctorId`, `weekday`, `start`, `end`, `slotMinutes` | `void` | هم‌پوشانی: `OverlapError` |
| `addLeave` | `doctorId`, `date` | `void` | — |
| `getFreeSlots` | `doctorId`, `fromDate`, `toDate` | `List<Slot>` | — |
| `isSlotFree` | `slotId` | `bool` | — |

#### `IAppointmentService` (ماژول M4)

| متد | ورودی | خروجی | پیش‌شرط / خطا |
|-----|--------|--------|------------------|
| `book` | `patientId`, `slotId` | `Appointment` | زمان پر: `SlotNotAvailableError` |
| `cancel` | `appointmentId`, `patientId` | `void` | کمتر از ۲ ساعت: `CancelNotAllowedError` |
| `reschedule` | `appointmentId`, `newSlotId` | `Appointment` | زمان جدید پر: `SlotNotAvailableError` |
| `listDaily` | `doctorId`, `date` | `List<Appointment>` | — |
| `markAttendance` | `appointmentId`, `status` | `void` | — |

#### `IPaymentService` (ماژول M5)

| متد | ورودی | خروجی |
|-----|--------|--------|
| `createPayment` | `appointmentId`, `amount` | `PaymentSession` (شامل آدرس هدایت) |
| `verifyPayment` | `paymentId` | `PaymentResult` |
| `refund` | `paymentId` | `RefundResult` |

#### `INotifier` (ماژول M6)

| متد | ورودی | خروجی |
|-----|--------|--------|
| `send` | `userId`, `message` | `void` |
| `sendOtp` | `mobile`, `code` | `void` |

#### `IReportService` (ماژول M7)

| متد | ورودی | خروجی |
|-----|--------|--------|
| `appointmentsReport` | `fromDate`, `toDate` | `Report` |
| `revenueReport` | `fromDate`, `toDate` | `Report` |

### ۳.۲ اینترفیس‌های لایه‌ی دسترسی به داده

| اینترفیس | متدهای اصلی |
|-----------|---------------|
| `IUserRepository` | `findById`, `findByMobile`, `create` |
| `IDoctorRepository` | `findById`, `search(criteria)` |
| `ISlotRepository` | `find`, `findFree(doctorId, range)`, `markBooked(slot)` (با قفل برای جلوگیری از رزرو هم‌زمان)، `release(slot)` |
| `IAppointmentRepository` | `find`, `create`, `save`, `findByDoctorAndDate` |
| `IPaymentRepository` | `find`, `create`, `save` |

### ۳.۳ اینترفیس‌های سیستم‌های خارجی (Adapter)

| اینترفیس | متدها | پیاده‌سازی |
|-----------|--------|--------------|
| `IPaymentGateway` | `startTransaction(amount, callbackUrl)`، `verify(token)`، `refund(txnId)` | `BankGatewayAdapter` |
| `ISmsGateway` | `send(mobile, text)` | `SmsGatewayAdapter` |

### ۳.۴ نمونه کد اینترفیس‌های کلیدی

```python
from abc import ABC, abstractmethod

class IAppointmentService(ABC):
    @abstractmethod
    def book(self, patient_id: int, slot_id: int) -> "Appointment":
        """Raises SlotNotAvailableError if the slot is already booked."""

    @abstractmethod
    def cancel(self, appointment_id: int, patient_id: int) -> None:
        """Raises CancelNotAllowedError if less than 2 hours remain."""


class INotifier(ABC):
    @abstractmethod
    def send(self, user_id: int, message: str) -> None: ...

    @abstractmethod
    def send_otp(self, mobile: str, code: str) -> None: ...


class IPaymentGateway(ABC):
    @abstractmethod
    def start_transaction(self, amount: int, callback_url: str) -> str:
        """Returns a token used to redirect the user to the bank."""

    @abstractmethod
    def verify(self, token: str) -> bool: ...
```

**تزریق وابستگی (Dependency Injection):** `AppointmentService` فقط با اینترفیس‌های `ISlotRepository`، `IAppointmentRepository`، `IPaymentService` و `INotifier` کار می‌کند و نمی‌داند پشت آن‌ها چه فناوری قرار دارد. این همان اصلاحی است که برای بدهی فنی در [`AGILE.md`](../AGILE.md) پیشنهاد شد.

### ۳.۵ اینترفیس لایه‌ی ارائه (REST API)

| متد HTTP | مسیر | سرویس مقصد | نقش مجاز |
|-----------|-------|--------------|------------|
| POST | `/auth/register` | `IAuthService.register` | همه |
| POST | `/auth/verify-otp` | `IAuthService.verifyOtp` | همه |
| POST | `/auth/login` | `IAuthService.login` | همه |
| GET | `/doctors?specialty=&city=` | `IDoctorService.search` | بیمار |
| GET | `/doctors/{id}` | `IDoctorService.getProfile` | بیمار |
| GET | `/doctors/{id}/slots` | `IScheduleService.getFreeSlots` | بیمار |
| PUT | `/doctors/{id}/schedule` | `IScheduleService.defineWorkingHours` | پزشک |
| POST | `/appointments` | `IAppointmentService.book` | بیمار |
| DELETE | `/appointments/{id}` | `IAppointmentService.cancel` | بیمار |
| PATCH | `/appointments/{id}` | `IAppointmentService.reschedule` | بیمار |
| GET | `/appointments/daily` | `IAppointmentService.listDaily` | پزشک، منشی |
| PATCH | `/appointments/{id}/attendance` | `IAppointmentService.markAttendance` | منشی |
| POST | `/payments` | `IPaymentService.createPayment` | بیمار |
| GET | `/payments/callback` | `IPaymentService.verifyPayment` | درگاه بانک |
| GET | `/admin/reports/appointments` | `IReportService.appointmentsReport` | مدیر |
| GET | `/admin/reports/revenue` | `IReportService.revenueReport` | مدیر |

---

## ۴. نمودار توالی: رزرو نوبت در معماری لایه‌ای

```mermaid
sequenceDiagram
    participant UI as رابط کاربری
    participant API as Controller
    participant APS as AppointmentService
    participant SR as SlotRepository
    participant PS as PaymentService
    participant BA as BankAdapter
    participant NT as Notifier

    UI->>API: POST /appointments
    API->>APS: book(patientId, slotId)
    APS->>SR: find(slotId)
    SR-->>APS: slot
    alt زمان آزاد است
        APS->>SR: markBooked(slot) رزرو موقت
        APS->>PS: createPayment(appointmentId, amount)
        PS->>BA: startTransaction(amount, callbackUrl)
        BA-->>PS: token
        PS-->>APS: PaymentSession
        APS-->>API: appointment و آدرس پرداخت
        API-->>UI: هدایت به درگاه
        BA-->>PS: نتیجه پرداخت (callback)
        PS->>APS: پرداخت موفق
        APS->>NT: send(userId, پیام تأیید)
    else زمان پر است
        APS-->>API: SlotNotAvailableError
        API-->>UI: پیام خطا
    end
```

---

## ۵. ساختار پیشنهادی پوشه‌ها در کد

```
nobatyar/
├── presentation/      # Controllers و UI
├── services/          # M1 تا M7 (منطق کسب‌وکار)
├── repositories/      # دسترسی به داده
├── integrations/      # Adapterهای بانک و پیامک
├── domain/            # موجودیت‌ها: User، Doctor، Slot، Appointment، Payment
├── common/            # امنیت، لاگ، اعتبارسنجی، تنظیمات
└── tests/
```

---

## ۶. ردیابی به نیازمندی‌های غیرعملکردی

| نیازمندی | تصمیم معماری |
|-----------|----------------|
| NFR-01، NFR-02 (کارایی) | ایندکس روی جدول زمان‌ها و کش نتایج جست‌وجو |
| NFR-03 (ظرفیت) | API بدون حالت (Stateless)؛ قابلیت اجرای چند نمونه پشت Load Balancer |
| NFR-04 تا NFR-07 (امنیت) | احراز هویت و RBAC به‌صورت Cross-cutting، HTTPS، هش رمز عبور در `UserService` |
| NFR-08، NFR-09 (دسترسی و اطمینان) | پشتیبان‌گیری از دیتابیس، تراکنش اتمی هنگام رزرو |
| NFR-13 (نگهداری) | لایه‌بندی و اینترفیس‌ها برای Mock و تست واحد |
| NFR-14 (استقرار) | بسته‌بندی با Docker |

**نکته‌ی مهم:** جلوگیری از رزرو هم‌زمان (FR-10) در `ISlotRepository.markBooked` با **قفل پایگاه داده** (مثلاً `SELECT ... FOR UPDATE`) یا تراکنش اتمی پیاده‌سازی می‌شود، نه فقط در منطق برنامه.