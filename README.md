# MyCarBook

**Every Vehicle. One Garage.**

MyCarBook is a vehicle ownership management platform designed to help vehicle owners manage their cars, bikes, scooters, electric vehicles, and other vehicles in one place.

It brings vehicle information, fuel records, expenses, service history, maintenance schedules, documents, and vehicle analytics together in a single application.

The platform is planned for **Android mobile and Android Automotive OS (AAOS)**, with a shared vehicle ownership experience across supported devices.

---

## Product Vision

To build a simple, reliable, and intelligent vehicle management platform that helps owners understand their vehicle usage, track ownership costs, maintain service schedules, and make better vehicle ownership decisions.

## Key Features

### 1. Garage Management
- Add and manage multiple vehicles.
- Support cars, bikes, scooters, EVs, and other vehicle types.
- Store registration number, make, model, variant, year, and specifications.
- Track ownership information and vehicle details.
- View all registered vehicles in one garage.

### 2. Dashboard
- Overview of registered vehicles.
- Recent activities and transactions.
- Upcoming service reminders.
- Fuel and expense summaries.
- Vehicle maintenance status.

### 3. Fuel Management
- Record fuel fill-ups.
- Track fuel quantity and cost.
- Store odometer readings.
- Calculate fuel efficiency and mileage.
- View fuel consumption history.
- Support petrol, diesel, CNG, and EV charging records.

### 4. Expense Management
- Track vehicle-related expenses.
- Categorize expenses such as fuel, service, insurance, repairs, parking, and accessories.
- View expense history.
- Analyze monthly and yearly ownership costs.

### 5. Service and Maintenance
- Maintain service history.
- Record service centre details and service costs.
- Configure manufacturer-recommended service intervals.
- Calculate next service due by date or odometer reading.
- Track upcoming maintenance tasks.
- Receive service reminders.

### 6. Document Management
- Store vehicle-related documents.
- Registration Certificate (RC).
- Insurance.
- Pollution Under Control (PUC).
- Driving and other relevant documents.
- Track document expiry dates and reminders.

### 7. Reports and Analytics
- Vehicle-wise expense reports.
- Monthly and yearly expense trends.
- Fuel efficiency reports.
- Service and maintenance history.
- Total cost of ownership.
- Compare ownership costs across vehicles.

### 8. Notifications and Reminders
- Upcoming service reminders.
- Insurance and PUC expiry alerts.
- Maintenance reminders.
- Custom vehicle-related reminders.

### 9. Android Automotive OS
A separate driver-focused experience designed for supported Android Automotive OS vehicles.

Planned capabilities:
- Vehicle information and status.
- Supported fuel or battery information.
- Vehicle range, where available.
- Vehicle health information, where supported.
- Maintenance status and reminders.
- Glanceable vehicle information.

Vehicle data access will use supported Android Automotive APIs and vehicle properties. Actual availability depends on the vehicle manufacturer's implementation and permissions.

---

## Platforms

| Platform | Purpose |
|---|---|
| Android Mobile | Primary vehicle management application |
| Android Automotive OS | In-vehicle vehicle information experience |
| Backend | Authentication, cloud data and synchronization |
| Web Dashboard | Potential future administration and analytics platform |

**Note:** Android Automotive OS (AAOS) is a separate Android platform built into supported vehicles. It is not the same as Android Auto.

---

## Technology Stack

### Android Application
- Kotlin
- Jetpack Compose
- Material 3
- Coroutines
- Flow / StateFlow
- ViewModel
- Navigation Compose
- Hilt
- Room Database
- DataStore
- WorkManager

### Architecture
- Clean Architecture
- MVVM
- Repository Pattern
- Offline-first approach
- Feature-based modularization

### Backend
- Supabase
  - Authentication
  - PostgreSQL database
  - File storage
  - Realtime capabilities

The application will keep its domain and repository layers independent of the backend implementation to allow future backend replacement if required.

### Automotive
- Android Automotive OS
- Car App APIs where applicable
- CarService
- CarPropertyManager
- Vehicle HAL (VHAL)
- Simulated vehicle data for initial development and testing

---

## High-Level Architecture

```text
                  MyCarBook Platform
                          |
             +------------+------------+
             |                         |
       Android Mobile              Android Automotive
             |                         |
       Jetpack Compose            AAOS UI
             |                         |
       Presentation Layer        Automotive Data Layer
             |                         |
       Domain Layer              CarPropertyManager
             |                         |
       Data Layer                 CarService
             |                         |
       Repository                       VHAL
             |
       +-----+------+
       |            |
     Room        Supabase
   Database      Backend
       |
   Offline Data
```

---

## Repository Structure

The project will follow a modular, feature-oriented structure.

```text
MyCarBook/
│
├── app/
│   └── Main Android application
│
├── core/
│   ├── common/
│   ├── designsystem/
│   ├── database/
│   ├── datastore/
│   ├── network/
│   └── testing/
│
├── domain/
│   ├── model/
│   ├── repository/
│   └── usecase/
│
├── feature/
│   ├── authentication/
│   ├── dashboard/
│   ├── vehicles/
│   ├── fuel/
│   ├── expenses/
│   ├── service/
│   ├── documents/
│   ├── analytics/
│   ├── reminders/
│   └── profile/
│
├── automotive/
│   ├── app/
│   ├── vehicle-data/
│   └── automotive-demo/
│
├── docs/
│   ├── architecture/
│   ├── requirements/
│   ├── database/
│   └── ui-design/
│
└── README.md
```

Modules will be introduced incrementally as the implementation grows. The initial development should avoid unnecessary module complexity.

---

## Development Roadmap

### Phase 1 — Foundation
- [ ] Create Android Studio project.
- [ ] Configure Kotlin and Jetpack Compose.
- [ ] Configure Gradle and project conventions.
- [ ] Set up Clean Architecture and MVVM.
- [ ] Configure dependency injection.
- [ ] Configure navigation and design system.
- [ ] Set up Room database.
- [ ] Set up Supabase integration.

### Phase 2 — Core Vehicle Management
- [ ] Splash screen.
- [ ] Authentication.
- [ ] Onboarding.
- [ ] Dashboard.
- [ ] Add vehicle.
- [ ] Vehicle list.
- [ ] Vehicle details.
- [ ] Edit and delete vehicle.

### Phase 3 — Vehicle Records
- [ ] Fuel management.
- [ ] Expense management.
- [ ] Service history.
- [ ] Maintenance schedules.
- [ ] Document management.
- [ ] Reminders and notifications.

### Phase 4 — Reports and Analytics
- [ ] Mileage calculation.
- [ ] Fuel efficiency reports.
- [ ] Expense analytics.
- [ ] Service cost reports.
- [ ] Vehicle comparison.
- [ ] Total ownership cost.

### Phase 5 — Cloud and Offline Support
- [ ] Local-first data operations.
- [ ] Cloud synchronization.
- [ ] Conflict resolution.
- [ ] File uploads.
- [ ] Multi-device support.

### Phase 6 — Android Automotive OS
- [ ] AAOS application setup.
- [ ] Automotive UI.
- [ ] Vehicle property integration.
- [ ] Simulated vehicle data.
- [ ] Supported vehicle status information.
- [ ] Automotive testing.

### Phase 7 — Release
- [ ] Unit tests.
- [ ] UI tests.
- [ ] Integration tests.
- [ ] Performance testing.
- [ ] Accessibility review.
- [ ] Security review.
- [ ] Play Store release preparation.

---

## Engineering Principles

1. **Offline First:** Core vehicle records should remain accessible without an internet connection.
2. **Modular Architecture:** Features should be independently maintainable and testable.
3. **Single Source of Truth:** UI state should be driven by repositories and observable data streams.
4. **Testability:** Business logic should be independent of Android framework dependencies wherever practical.
5. **Scalability:** Architecture should support multiple vehicle types and future platforms.
6. **Security:** Personal information and vehicle documents must be protected.
7. **Maintainability:** Prefer readable, predictable implementations over unnecessary abstraction.
8. **Data Accuracy:** Mileage, expenses, and maintenance calculations should be deterministic and traceable to recorded data.

---

## Initial MVP Scope

The first release will focus on the Android mobile application.

Priority features:

1. User authentication.
2. Add and manage multiple vehicles.
3. Vehicle dashboard.
4. Fuel records and mileage calculation.
5. Expense tracking.
6. Service history.
7. Next service calculation.
8. Document expiry reminders.

Advanced analytics, AI assistance, external vehicle integrations, and AAOS capabilities will be introduced incrementally.

---

## Getting Started

### Prerequisites

- Android Studio
- Compatible JDK
- Android SDK
- Kotlin
- Gradle

### Build

Clone the repository:

```bash
git clone <repository-url>
cd MyCarBook
```

Open the project in Android Studio and allow Gradle synchronization to complete.

Build the application:

```bash
./gradlew assembleDebug
```

Run unit tests:

```bash
./gradlew test
```

---

## Project Status

<mark>Under Development</mark>

MyCarBook is currently in the initial planning and foundation stage. Features and architecture will evolve as implementation and testing progress.

---

## Future Possibilities

- Intelligent vehicle maintenance assistant.
- Predictive maintenance insights.
- OBD-II integration.
- Manufacturer and connected-vehicle integrations.
- Advanced vehicle cost analytics.
- Multi-user vehicle sharing.
- Web-based vehicle management.
- Additional automotive platform integrations.

---

**MyCarBook — Every Vehicle. One Garage.**
