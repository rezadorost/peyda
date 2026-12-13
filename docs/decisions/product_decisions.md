# Product Decisions and Rules Document

## Multi-Domain Service Booking Marketplace Platform in Iran

**Document status:** Approved\
**Version:** 1.0\
**Date:** 2026-12-10\
**Purpose:** Reference for product decisions used in architecture
design, data modeling, API design, user interface design, testing, and
development.

------------------------------------------------------------------------

## 1. Product Definition

The product is a marketplace platform for discovering, comparing, and
booking services and bookable capacity across multiple domains.
Customers can search for businesses and services, view information and
prices, and make bookings. Businesses manage their information, services
or products, prices, capacity, and bookings through their own dedicated
dashboard.

This product is not merely a booking management application for a single
business. It is a multi-business marketplace that connects customers
with service providers.

### Value Proposition

-   **For customers:** Find, compare, and book services more easily
    through a single platform.
-   **For businesses:** Gain a presence in the marketplace and manage
    online bookings and, if desired, bookings received through other
    channels.
-   **Core technical advantage:** A reliable booking engine, capacity
    management, and prevention of conflicting simultaneous bookings
    (double booking).

The product must not be presented with unverified claims such as being
"without competitors."

------------------------------------------------------------------------

## 2. Version 1 (MVP) Domains

Version 1 covers only the following three domains:

1.  **Medical and healthcare:** Booking appointments with doctors or
    healthcare service providers based on start and end times.
2.  **Beauty and barbershops:** Booking services with defined durations
    and prices; the duration may vary from one service to another.
3.  **Sports facilities:** Booking courts, halls, or sports facilities
    by session or time range.

**Hotels and accommodation are not included in the MVP.** Their design
and implementation are postponed to a later product version. Therefore,
room inventory, Room Type, Room Unit, accommodation pricing, and
overnight date-range booking will not be implemented in Version 1.

Cinema tickets, concerts, events, and similar bookings are also outside
the MVP scope.

### Domain Architecture Rule

The three Version 1 domains will not have three independent backends.
The selected architecture is **Shared Platform + Specialized Booking
Modules**, implemented as a **Modular Monolith**.

-   Shared capabilities are implemented in the platform infrastructure.
-   Each of the three active domains in Version 1 has its own
    specialized module for booking and capacity rules.
-   Domain logic must not be merged into one generic model filled with
    category-specific conditionals.
-   Specialized modules use shared contracts and services while
    preserving their own domain rules.

Examples of Version 1 modules:

-   Medical Booking
-   Beauty Booking
-   Sports Facility Booking

------------------------------------------------------------------------

## 3. System Roles

The primary roles in Version 1 are:

-   **Customer:** Searches for and views services, makes bookings,
    manages their own bookings, and submits a review after a booking is
    completed.
-   **Business Owner:** Manages the business profile, services or
    products, prices, capacity, calendar, and bookings.
-   **Platform Admin:** Reviews and approves businesses, manages their
    status, categories, and the platform's permitted policies.

### Outside the MVP

-   Independent user accounts for employees
-   A Staff role and granular employee permissions
-   Multi-employee management and independent employee calendars

In Version 1, each business has one primary management account and one
management calendar.

------------------------------------------------------------------------

## 4. Business Registration and Approval

Business registration is open. However, a business must not be publicly
visible or bookable until it has been approved by the platform
administrator.

Main workflow:

1.  The business owner creates an account.
2.  The owner submits the required information and documents.
3.  The business is assigned the `pending` status.
4.  The platform administrator reviews the information.
5.  The review result may be approval, rejection, or suspension at a
    later stage.
6.  After approval, the business can complete its service or product
    information and capacity details, and publish its listing on the
    marketplace.

Business statuses:

-   `pending`
-   `approved`
-   `rejected`
-   `suspended`

The verification of the business owner's identity and the approval of
the business information must be conceptually distinguishable. The types
of required documents and the details of identity verification for each
domain still need to be decided.

------------------------------------------------------------------------

## 5. Customer Flow

1.  The customer selects the desired province and city.
2.  The customer selects a category or service type.
3.  The customer views search results and compares businesses.
4.  The customer opens a business's public page.
5.  The customer selects the desired service, product, or
    facility/option.
6.  The customer checks the time, session, or accommodation period and
    available capacity.
7.  If the customer does not have an account, they sign up or log in.
8.  The customer submits the booking.
9.  The customer views the booking result and its details in their
    account.
10. After the booking is completed, the customer can submit a review and
    rating.

**Guest booking is not available in the MVP.** Customers must have an
account to make a booking.

------------------------------------------------------------------------

## 6. Business Dashboard

Each business has its own dedicated dashboard and manages its
information and inventory independently of other businesses.

Required capabilities:

-   Manage the profile and public information
-   Manage services or products
-   Set prices and service durations, where applicable
-   Manage capacity and inventory
-   Define working hours and holidays
-   View the calendar
-   View and manage bookings
-   Cancel bookings according to the selected policy and platform rules
-   View booking history
-   Create bookings received outside the platform, if this feature is
    enabled

### Manual Booking Entry

Manual booking entry is **optional** for each business.

-   A business may accept online bookings only.
-   If needed, it may also enter bookings received by phone, Instagram,
    or in person through its dashboard.
-   Manual and online bookings must use the same central capacity and
    conflict-checking logic.
-   Manual entry must not provide a way to bypass inventory controls or
    create conflicting bookings.

------------------------------------------------------------------------

## 7. Specialized Booking Rules for the Three Version 1 Domains

### 7.1 Medical and Healthcare

-   The primary booking unit is an appointment with a start and end
    time.
-   The service provider's time-slot capacity must be controlled.
-   Rules concerning appointment duration and bookable times belong in
    the medical module.

### 7.2 Barbershops and Beauty Services

-   Each service may have its own duration and price.
-   The bookable time is calculated based on the service duration.
-   Capacity and time conflicts must be checked before final booking
    confirmation.

### 7.3 Sports

-   The booking unit may be a court, hall, or sports facility.
-   Bookings are made by session or time range.
-   Capacity and time conflicts must be checked separately for each
    facility.

------------------------------------------------------------------------

## 8. Booking Engine and Double-Booking Prevention

The booking engine is the critical core of the product.

Confirmed rules:

1.  Showing a customer that capacity is available does not, by itself,
    guarantee that it will still be available when the booking is
    submitted.
2.  Capacity must be checked again when the booking is finally
    submitted.
3.  The check and the booking creation must be performed atomically and
    safely in the database.
4.  Two simultaneous requests must not be able to book the same
    non-shareable capacity in conflicting ways.
5.  Online and manual bookings must follow the same central rules.
6.  Duplicate requests must not create multiple unintended bookings;
    idempotency is required for booking submission operations.

A suitable technical option for some time-range bookings in PostgreSQL
is the use of **Range Types** and **Exclusion Constraints**. Technical
details must be selected and tested according to the capacity model of
each of the three active domains.

------------------------------------------------------------------------

## 9. Payment and Cancellation Policies

### Approved Decision

Payment and cancellation policies do not necessarily have to be
identical for all businesses.

-   The platform administrator defines a set of permitted policies for
    each category.
-   Each business may select an appropriate option from the policies
    permitted for its category.
-   A business cannot define an arbitrary, unlimited policy outside its
    category's permitted framework.
-   The selected policies must be clearly communicated to customers when
    booking conditions are displayed.

The exact permitted options for each category, cancellation timelines,
penalties, and refund rules still need to be defined.

### Online Payments

Online payment will not be implemented in the MVP and is postponed to a
later stage.

In the MVP, bookings are made without online payment. However, the
architecture must conceptually distinguish booking status from payment
status from the beginning, because the two are not necessarily
simultaneous or identical.

In future development, payment must be designed as a shared platform
capability/service, rather than duplicated logic in each booking module.

Future topics include Payment Intent, Idempotency, payment gateway
callback validation, and Refund tracking.

------------------------------------------------------------------------

## 10. Booking Cancellation and Lifecycle

-   Every booking must have a clearly defined status and a traceable
    history of changes.
-   Cancellation must follow the permitted policy selected by the
    business and the platform rules.
-   Capacity release after cancellation must remain consistent with the
    booking status and the database transaction.
-   Booking status is independent of payment status.
-   The complete booking State Machine, status names, and permitted
    transitions must be finalized during technical design.

------------------------------------------------------------------------

## 11. Reviews and Ratings

-   Customers can submit a review and rating after a booking has been
    completed.
-   The ability to submit a review must be linked to a real, completed
    booking.
-   Details concerning moderation, abuse reports, business responses,
    and rating display rules still need to be designed.

------------------------------------------------------------------------

## 12. Geography and Search

-   The geographic scope of Version 1 includes all provinces and cities
    in Iran.
-   The data structure will include provinces and cities.
-   Customers select their desired city before searching.
-   Search must support filtering by city, category, and
    service/business information.

### Language, Interface, and Time

-   Interface language: Persian
-   Interface direction: RTL
-   Design: Responsive
-   Display currency: Iranian toman
-   Date display in the interface: Jalali calendar
-   Reference time zone: `Asia/Tehran`

Time conversion and storage must be designed so that Jalali date display
in the user interface does not interfere with correct time storage and
processing in the backend.

------------------------------------------------------------------------

## 13. Platform Administration Dashboard

The platform administrator must be able to:

-   Review business applications.
-   Approve or reject businesses.
-   Suspend an approved business when necessary.
-   Manage basic user and business information.
-   Manage categories.
-   Define and manage permitted payment and cancellation policies for
    each category.
-   View basic reports and the overall status of the platform.

------------------------------------------------------------------------

## 14. MVP Scope

### Included in the MVP

-   Customer and business-owner registration and login
-   Basic roles and permissions
-   Business registration and review
-   Platform administration dashboard
-   Three specialized booking domains: medical, beauty, and sports
    facilities
-   Provinces and cities of Iran
-   Search and public business pages
-   Management of services, products, prices, and capacity
-   Working hours and holidays
-   Calendar and availability checking
-   Automatic booking
-   Double-booking prevention
-   Optional manual booking entry
-   Selection of cancellation policies from category-permitted options
-   Customer dashboard and booking history
-   Reviews and ratings after booking completion
-   Persian, RTL, and responsive interface
-   Testing, Docker, documentation, and initial deployment

### Outside the MVP

-   Online payments and wallet
-   Native mobile application
-   Multi-employee support and independent employee accounts
-   SMS and advanced notifications
-   Chat
-   Guest booking
-   Manual approval in the main booking flow
-   Loyalty system, discounts, and gift codes
-   Advanced financial analytics

------------------------------------------------------------------------

## 15. Proposed Architecture and Technology

### Architecture

-   Modular Monolith
-   Separation of domain modules
-   Shared infrastructure for common capabilities
-   Specialized booking module for each domain
-   Conceptual separation of Booking and Payment
-   PostgreSQL as the primary database

### Technology Stack

  Area            Proposed Technology
  --------------- ----------------------------
  Backend         Python, FastAPI, Pydantic
  Database        PostgreSQL
  ORM             SQLAlchemy 2.x
  Migrations      Alembic
  Frontend        Next.js, React, TypeScript
  UI              Tailwind CSS, shadcn/ui
  Backend Tests   Pytest
  E2E Tests       Playwright
  Containers      Docker, Docker Compose
  CI              GitHub Actions
  Reverse Proxy   Nginx or Caddy

Redis, background job queues, and advanced monitoring tools are not
mandatory at the beginning. They will be added only if there is a real
need.

------------------------------------------------------------------------

## 16. Quality and Technical Success Criteria

-   Reliable prevention of conflicting bookings
-   Correct capacity and inventory calculations
-   Isolation of each business's data from other businesses
-   Correct access control between customers, business owners, and
    administrators
-   Recording the history of important operations
-   Testing concurrency and booking-conflict scenarios
-   Testing the specialized rules of all three Version 1 domains
-   Setup and API documentation
-   Repeatable deployment using Docker

------------------------------------------------------------------------

## 17. Open Decisions for Later Stages

The following product-level items have not yet been finalized in detail.
They must not be implemented as definitive rules without an explicit
decision:

1.  The exact list of documents and verification steps for
    business-owner identity verification and business-information
    approval in each category.
2.  The list of permitted payment and cancellation policies for each
    category.
3.  The exact booking statuses and booking State Machine.
4.  Detailed refund and cancellation-penalty rules for the version that
    includes online payments.
5.  Pricing, taxes, commissions, and settlement with businesses.
6.  Hotel design for a future version, including inventory models, room
    types, physical units, and rates.
7.  Detailed working hours, holidays, buffer times, and booking limits
    for each category.
8.  Complete rules for creating, editing, reporting, and moderating
    reviews.
9.  Notification and customer communication requirements.
10. Exact search criteria, ranking, and result-display order.

------------------------------------------------------------------------

## 18. Governing Principle for Further Development

This document is the reference for the product decisions of Version 1.

-   Approved decisions must not be changed during development without a
    reason and a recorded new decision.
-   Open details must be clarified before implementing the relevant
    part.
-   Requirements from one domain must not be applied to other domains
    without review.
-   Technical priorities are domain correctness, data security, and the
    reliability of the booking engine.
-   The MVP goal is to build a usable and extensible product, not to
    prematurely implement every capability of a mature platform.

------------------------------------------------------------------------

## 19. Recorded Decision: Moving Hotels to a Later Version

In the product decision dated 2026-12-10, the MVP scope was reduced from
four domains to three.

-   Active MVP domains: medical and healthcare, beauty and barbershops,
    and sports facilities.
-   Hotels and accommodation have been moved to a later version.
-   No hotel tables, APIs, dashboard pages, or booking logic are
    required for the MVP.
-   During planning for the later version, hotel requirements and the
    inventory/rate model will be analyzed first. Decisions about Room
    Type, Room Unit, and unit-count management will then be made.
-   Moving hotels to a later version must not lead to premature
    abstractions or added complexity in the three Version 1 modules.

**End of document**
