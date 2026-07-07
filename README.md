<h1 align="center">Huma-Volve Medical Platform</h1>

<p align="center">
  <strong>Doctor Appointment & Healthcare Backend</strong>
</p>

<p align="center">
  A Laravel-based platform for patient onboarding, doctor discovery, appointment booking, payments, communication, and role-based operations.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Laravel%2012-FF2D20?style=for-the-badge&logo=laravel&logoColor=white" alt="Laravel 12" />
  <img src="https://img.shields.io/badge/PHP%208.2%2B-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP 8.2+" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/Laravel%20Sanctum-FF2D20?style=for-the-badge&logo=laravel&logoColor=white" alt="Laravel Sanctum" />
  <img src="https://img.shields.io/badge/Stripe%20Test%20Mode-635BFF?style=for-the-badge&logo=stripe&logoColor=white" alt="Stripe Test Mode" />
  <img src="https://img.shields.io/badge/PHPUnit-4F5B93?style=for-the-badge&logo=php&logoColor=white" alt="PHPUnit" />
</p>

<p align="center">
  <a href="#features">Features</a> •
  <a href="#payment-flow">Payment Flow</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#api-highlights">API Highlights</a> •
  <a href="#quick-start">Quick Start</a>
</p>

---

## Overview

Huma-Volve Medical Platform is a team backend project developed during a backend training program. It supports the core healthcare journey from patient registration and doctor discovery to booking, payment, communication, reviews, and administrative operations.

The application exposes REST APIs for patient-facing mobile clients and also provides web dashboards for doctors and administrators. It is designed around Laravel conventions, clear role separation, database-backed business workflows, and testable API endpoints.

> **Payment note:** Stripe is configured in **test mode** for development and demonstration. This repository is not presented as a live production payment deployment.

---

## Features

### Authentication & Accounts

- Phone-based registration, login, OTP verification and resend flows.
- Password reset and account-management APIs.
- Google OAuth login and registration.
- Laravel Sanctum token authentication for protected API routes.
- Patient, doctor, and admin access boundaries.

### Doctor Discovery & Scheduling

- Browse doctors and specialties through authenticated API endpoints.
- Doctor availability lookup before booking.
- Appointment creation, listing, updates, cancellation, and booking status management.
- Profile, favorites, notification settings, and support-content endpoints.

### Booking & Payments

- Booking records preserve appointment date, time, price at booking, payment method, payment state, and transaction reference.
- Stripe Payment Intent flow in test mode.
- Saved-card management: list, add, update, delete, and set a default payment method.
- Booking ownership checks before payment processing.
- Duplicate-payment prevention for bookings already marked as paid.
- Database transaction handling to keep booking and transaction records consistent after a successful payment.
- Failed-payment records and booking payment-status updates for unsuccessful gateway responses.

### Communication, Reviews & Operations

- Patient-doctor conversations, messages, read state, archive, and favorite actions.
- Doctor reviews and reply workflows.
- Admin features for users, bookings, doctor management, support content, contact messages, and system operations.
- Doctor dashboard workflows for availability, appointment management, communication, and review responses.

---

## Payment Flow

The payment module is designed around a clear booking-to-transaction workflow:

```mermaid
sequenceDiagram
    participant Patient
    participant API as Laravel API
    participant DB as MySQL
    participant Stripe as Stripe Test Mode

    Patient->>API: Create booking
    API->>DB: Store booking with payment pending

    Patient->>API: Process payment
    API->>DB: Verify booking exists, belongs to patient, and is unpaid
    API->>DB: Resolve supplied or default saved payment method
    API->>Stripe: Create and confirm Payment Intent

    alt Payment succeeds
        Stripe-->>API: Payment Intent ID and payment data
        API->>DB: Mark booking paid and confirmed
        API->>DB: Create successful transaction record
        API-->>Patient: Payment response
    else Payment fails
        Stripe-->>API: Failure response
        API->>DB: Create failed transaction record
        API->>DB: Update booking payment status
        API-->>Patient: Clear failure response
    end
```

### Payment Controls Included

| Control | Purpose |
| --- | --- |
| Booking ownership check | Prevents one patient from paying for another patient’s booking. |
| Paid-status check | Stops repeated payment attempts for an already-paid booking. |
| Saved-card fallback | Uses the user’s default saved payment method when no method is supplied. |
| Database transaction | Persists booking and successful transaction changes together. |
| Transaction records | Preserves gateway reference, amount, status, currency, payload, and failure reason where applicable. |

---

## Architecture

```mermaid
flowchart LR
    Patient[Patient Mobile Client] --> API[Laravel REST API]
    Doctor[Doctor Dashboard] --> Web[Laravel Web / Livewire]
    Admin[Admin Dashboard] --> Web

    API --> Sanctum[Laravel Sanctum]
    API --> DB[(MySQL / SQLite)]
    API --> Stripe[Stripe Test Mode]
    API --> Pusher[Pusher]
    API --> Google[Google OAuth]

    Web --> DB
    Web --> Pusher
```

### Core Components

| Component | Responsibility |
| --- | --- |
| **Laravel 12** | REST APIs, application logic, validation, authentication, authorization, dashboards, and business workflows. |
| **Laravel Sanctum** | API token authentication for protected patient workflows. |
| **MySQL / SQLite** | Data persistence for users, doctor and patient profiles, bookings, cards, transactions, conversations, reviews, and supporting content. |
| **Stripe PHP** | Payment Intent processing and refund capability in test mode. |
| **Pusher** | Real-time communication support for patient-doctor chat. |
| **Livewire / Blade** | Dynamic doctor and admin dashboard experiences. |
| **PHPUnit** | Feature and API testing. |

---

## Tech Stack

| Area | Technologies |
| --- | --- |
| **Backend** | PHP 8.2+, Laravel 12, Eloquent ORM, REST APIs, Form Requests, API Resources, Database Transactions |
| **Authentication** | Laravel Sanctum, Laravel Breeze, Laravel Socialite, OTP verification |
| **Payments** | Stripe PHP, Payment Intents, saved cards, transaction records |
| **Real-Time** | Pusher, Laravel events and notifications |
| **Frontend Dashboards** | Livewire 3, Blade, Tailwind CSS, Alpine.js |
| **Data** | MySQL, SQLite, Laravel migrations and seeders |
| **Quality** | PHPUnit, Laravel Pint, Laravel Telescope |

---

## API Highlights

All protected endpoints use `auth:sanctum` unless noted otherwise.

| Area | Example Endpoints |
| --- | --- |
| **Authentication** | `POST /auth/register`, `POST /auth/login`, `POST /auth/verify-otp`, `POST /auth/google-login` |
| **Doctor Discovery** | `GET /doctors`, `GET /doctors/{doctor}`, `GET /doctors/{doctor}/availability` |
| **Bookings** | `GET /bookings`, `POST /bookings`, `PATCH /bookings/{booking}`, `POST /bookings/{booking}/cancel` |
| **Payments** | `POST /payments/process` |
| **Saved Cards** | `GET /saved-cards`, `POST /saved-cards`, `PUT /saved-cards/{id}/default`, `DELETE /saved-cards/{id}` |
| **Conversations** | `GET /conversations`, `POST /conversations/start`, `POST /conversations/{conversation}/messages` |
| **Reviews** | `POST /reviews`, `GET /reviews/doctor/{doctor}` |

For detailed request and response examples, see [API_DOCUMENTATION.md](API_DOCUMENTATION.md) and the [Postman collection](huma-volve-backend.postman_collection.json).

---

## Repository Structure

```text
.
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Api/          # Patient-facing REST API controllers
│   │   │   ├── Admin/        # Admin dashboard controllers
│   │   │   └── Doctor/       # Doctor dashboard controllers
│   │   ├── Requests/         # Request validation
│   │   └── Resources/        # API response resources
│   ├── Models/               # Eloquent models and relationships
│   └── Services/Payment/     # Payment gateway abstraction and Stripe implementation
├── database/
│   ├── migrations/           # Database schema
│   └── seeders/              # Demo/development data
├── resources/views/          # Admin and doctor dashboard views
├── routes/
│   ├── api.php               # REST API routes
│   └── web.php               # Web dashboard routes
├── tests/Feature/            # Authentication, booking, payment, chat, and API tests
├── API_DOCUMENTATION.md
└── huma-volve-backend.postman_collection.json
```

---

## Quick Start

### Prerequisites

- PHP 8.2+
- Composer
- Node.js and npm
- MySQL or SQLite

### 1. Clone and Install

```bash
git clone https://github.com/YousefAlTohamy/Huma-volve-Medical-Platform.git
cd Huma-volve-Medical-Platform
composer install
npm install
```

### 2. Configure the Environment

```bash
cp .env.example .env
php artisan key:generate
```

Configure a local database and add development/test credentials for Stripe, Pusher, and Google OAuth only when those integrations are needed. Never commit credentials, tokens, or real customer data.

### 3. Prepare the Database and Assets

```bash
php artisan migrate
php artisan db:seed
npm run build
```

### 4. Run Locally

```bash
composer dev
```

Or run services separately:

```bash
php artisan serve
php artisan queue:listen
npm run dev
```

---

## Testing

```bash
# Run the full test suite
php artisan test

# Run a focused feature test
php artisan test --filter=PaymentTest
php artisan test --filter=BookingTest
```

The project includes feature coverage for authentication, booking, payment, saved-card, chat, profile, admin, and support-content flows.

---

## Team Project Note

This repository was developed as a **team project during Huma-Volve backend training**. It is shared publicly as a technical project showcase and learning reference.

---

## License

This project is licensed under the [MIT License](LICENSE).
