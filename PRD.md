# Product Requirements Document

## Clinic Visit Guide: Full-Stack Upgrade

**Status:** Draft  
**Version:** 1.0  
**Date:** 2026-12-08  
**Product type:** Responsive clinic information website with an appointment-request workflow and a protected admin dashboard

## 1. Executive summary

Upgrade the existing static Clinic Visit Guide into a small full-stack web application. Preserve the current public website's simple, welcoming design while adding:

- A public form for submitting appointment requests.
- A protected dashboard for reviewing and updating requests.
- Admin tools for managing the services displayed on the public page.
- A Node.js backend and a MySQL database run in Docker for local development.

An appointment submission is a request, not a confirmed booking. Clinic staff must contact the visitor to confirm availability. The application is an administrative and informational tool; it does not provide medical advice or collect clinical history.

## 2. Background and current product

The current site is a static HTML/CSS demonstration:

- [index.html](./index.html) contains the public page, including a welcome section, three service cards, preparation checklist, fictional contact details, and an educational disclaimer.
- [assets/css/style.css](./assets/css/style.css) provides the visual design, responsive layout, and interaction states.
- [assets/images/](./assets/images/) contains the page imagery.

The website has no server, database, authentication, or form-processing capability. The upgrade should retain the existing visual identity and content structure wherever practical.

## 3. Product goals

1. Let visitors submit an appointment request using a straightforward, mobile-friendly form.
2. Let authorized clinic staff review requests and update their status.
3. Let authorized staff maintain the public service list without editing HTML.
4. Keep the public site simple and consistent with its current appearance.
5. Provide a locally reproducible development setup using Dockerized MySQL.
6. Minimize collected personal information and clearly communicate that requests are not confirmed bookings.

### Success measures

- A visitor can submit a valid request and receive a clear confirmation.
- A staff member can log in, find that request, and update its status.
- Staff can create, edit, reorder, activate, and deactivate services; public pages reflect active services.
- Core public and admin workflows work at desktop and mobile widths.
- Invalid or failed submissions show understandable errors and do not create partial records.

## 4. Non-goals

The initial release will not include:

- Online appointment availability, calendar synchronization, or automatic booking confirmation.
- Medical records, symptoms, diagnoses, prescriptions, or clinical notes.
- Payments, insurance processing, telemedicine, or medical advice.
- Public visitor accounts, self-service request tracking, or password reset.
- Multiple clinic locations, staff scheduling, or role-based permissions.
- Image uploads; service images will reference existing local assets.
- A frontend framework or a single-page application.
- Production hosting or a public deployment pipeline (to be specified separately).

## 5. Users and primary needs

### Public visitor

Needs to understand the clinic's example services and submit a request without confusion about whether an appointment is confirmed.

### Clinic administrator

Needs to sign in, review requests, change request status, and keep the public service information current.

### Developer or student

Needs a clear local setup with Node.js, Docker Compose, MySQL, and documented configuration, without disrupting the existing static-site learning materials.

## 6. User journeys

### Submit an appointment request

1. Visitor opens the public home page and reviews the active services.
2. Visitor selects a service and provides their name, one contact method, and a preferred date.
3. Server validates and stores the request as **Pending**.
4. Visitor sees a confirmation that the request was received and that clinic staff will confirm it separately.

### Process a request

1. Administrator opens the dashboard and signs in.
2. Administrator views requests, with pending requests easy to identify.
3. Administrator opens a request and changes its status to **Confirmed** or **Cancelled**.
4. The status and update time are saved and displayed in the dashboard.

### Manage services

1. Administrator opens the services screen.
2. Administrator adds a service or edits its title, description, image reference, or display order.
3. Administrator can deactivate a service to remove it from public selection and display without deleting historical request data.

## 7. Functional requirements

Priority definitions: **P0** is required for the initial release; **P1** is desirable after the initial release.

### Public website

- **PUB-1 (P0):** Preserve the existing public page's core content, visual style, and responsive behavior.
- **PUB-2 (P0):** Show active services from the database, including title, description, and an optional existing image.
- **PUB-3 (P0):** Provide an appointment-request form linked from the public page.
- **PUB-4 (P0):** Require a name, a preferred date, a service, and at least one contact method (email or phone).
- **PUB-5 (P0):** Do not ask for symptoms, diagnoses, health history, or other medical details.
- **PUB-6 (P0):** Validate all submitted values on the server. Preserve safe form values after validation errors where practical.
- **PUB-7 (P0):** After successful submission, show a confirmation and explicitly state that the request is not a confirmed appointment.
- **PUB-8 (P0):** Keep clinic identity/contact details clearly marked as fictional or configurable until real deployment details are approved.

### Admin authentication and dashboard

- **ADM-1 (P0):** Provide a sign-in page for authorized administrators.
- **ADM-2 (P0):** Do not provide public account registration.
- **ADM-3 (P0):** Restrict every dashboard and administrative action to an authenticated administrator.
- **ADM-4 (P0):** Provide a dashboard summary with pending-request count and recent requests.
- **ADM-5 (P0):** Provide a request list with status and submitted date; allow filtering by status.
- **ADM-6 (P0):** Show request details needed for staff follow-up and allow status changes among Pending, Confirmed, and Cancelled.
- **ADM-7 (P0):** Provide sign-out and invalidate the administrator session.
- **ADM-8 (P0):** Provide clear success and failure messages for administrative actions.

### Service management

- **SRV-1 (P0):** Allow administrators to create and edit a service's title, description, optional image path, and display order.
- **SRV-2 (P0):** Allow administrators to activate or deactivate services.
- **SRV-3 (P0):** Display active services on the public page in configured order.
- **SRV-4 (P0):** Prevent deletion or deactivation from breaking existing appointment records. Deactivation is preferred to hard deletion.
- **SRV-5 (P0):** Validate required fields and restrict image references to approved local asset paths; no image upload in this release.

### Error handling

- **ERR-1 (P0):** If the database is unavailable, show a useful error page or message; do not pretend a request or update succeeded.
- **ERR-2 (P0):** Do not expose stack traces, SQL details, credentials, or internal server errors to visitors.
- **ERR-3 (P0):** Log server-side failures without logging passwords or unnecessary personal data.

## 8. Information architecture and pages

### Public pages

- `/` — current clinic information page, with active services and a clear appointment-request call to action.
- `/appointments/request` — request form (may also be a section on `/` if the resulting page remains usable).
- `/appointments/received` — successful submission confirmation; should not expose request data in the URL.

### Admin pages

- `/admin/login` — administrator sign-in.
- `/admin` — dashboard overview.
- `/admin/appointments` — searchable or filterable request list.
- `/admin/appointments/:id` — request details and status update.
- `/admin/services` — service list and activation/order controls.
- `/admin/services/new` — create service.
- `/admin/services/:id/edit` — edit service.

All pages should use semantic HTML, labels for form controls, visible keyboard focus, and the existing design language. Dashboard styling should remain lightweight and use basic HTML and CSS rather than a frontend framework.

## 9. Data requirements

The following is the proposed initial relational model. Exact field lengths and retention rules should be confirmed before production use.

### `admins`

- `id` — primary key.
- `username` — unique login identifier.
- `password_hash` — password hash; never store a plaintext password.
- `created_at`, `updated_at`.

Initial admin creation must use a documented setup/seed process or secure environment-provided credentials. No default production password should be committed to source control.

### `services`

- `id` — primary key.
- `title` — required.
- `description` — required.
- `image_path` — optional path to an approved local image.
- `display_order` — integer used to order public cards.
- `is_active` — boolean.
- `created_at`, `updated_at`.

### `appointment_requests`

- `id` — primary key.
- `service_id` — reference to the selected service, retained when a service is deactivated.
- `service_title_snapshot` — title at request time, so historical requests remain understandable if the service changes.
- `visitor_name` — required.
- `email` — optional if phone is provided.
- `phone` — optional if email is provided.
- `preferred_date` — required date; it is a preference, not an available slot.
- `status` — Pending, Confirmed, or Cancelled; defaults to Pending.
- `created_at`, `updated_at`.

Do not store clinical information or an open-ended message field in the initial version.

## 10. Technical approach

- **Runtime:** supported Node.js LTS release.
- **Server:** Express.
- **Database:** MySQL, run locally through Docker Compose with a persistent named volume.
- **Database access:** a maintained MySQL driver and parameterized queries; keep database credentials in environment variables.
- **Rendering:** server-rendered HTML templates with basic CSS. This supports regular form submissions without requiring a JavaScript-heavy frontend.
- **Sessions:** server-side authenticated sessions with secure cookie settings; use a session store appropriate to the deployment rather than Express's in-memory store in production.
- **Structure:** separate routing, request validation, database access, and view/template concerns.
- **Schema changes:** versioned migrations and a repeatable seed process for initial services and local development data.
- **Static files:** serve the existing CSS and images from a public assets directory; preserve relative asset paths where possible.

The initial local setup should containerize MySQL. Whether the Node.js application itself is also containerized can be decided during implementation; it is not required to use Docker for the database.

## 11. Security, privacy, and accessibility requirements

- Use password hashing designed for passwords, with an appropriate work factor.
- Use secure, HTTP-only, same-site session cookies; enable `Secure` cookies over HTTPS.
- Protect state-changing forms against cross-site request forgery.
- Use parameterized SQL for every value-bearing database query.
- Validate and normalize all user input server-side; encode untrusted text when rendered.
- Apply reasonable login throttling and request-size limits.
- Do not include secrets in source control; provide an example environment file with placeholder values only.
- Collect only the request information needed for follow-up. Do not collect or store health information.
- Define a retention and deletion policy before using real visitor data.
- Keep error output generic to visitors and avoid logging unnecessary personal data.
- Support keyboard navigation, visible focus, associated form labels, sufficient contrast, and narrow-screen layouts.
- Do not treat Docker, local development settings, or fictional contact details as production-ready security or deployment configuration.

## 12. Acceptance criteria

The initial release is acceptable when:

1. The existing public page loads with its core content and styling intact.
2. Active services are database-backed and appear in the configured order.
3. A valid appointment request is stored as Pending and receives a clear, non-confirming success message.
4. Invalid requests are rejected server-side and are not stored.
5. A visitor can submit a request with either email or phone, but not without any contact method.
6. An unauthenticated user cannot access dashboard pages or change data.
7. An administrator can sign in, view requests, filter by status, and change a request's status.
8. An administrator can create, edit, order, activate, and deactivate services.
9. Deactivated services are no longer offered publicly, while existing requests remain readable.
10. The database and application recover from a normal restart without losing persisted local data.
11. Public and admin workflows are usable at desktop and mobile widths and with keyboard navigation.
12. Setup documentation explains prerequisites, environment variables, database startup, migrations/seeding, app startup, and test commands.

## 13. Testing and verification

- Unit tests for input validation and service/request business rules.
- Integration tests for database operations, request submission, status updates, and service management.
- Authentication tests for valid login, invalid login, sign-out, and protected routes.
- Manual browser checks for the existing public page, form feedback, dashboard flows, responsive layout, and keyboard focus.
- Docker verification that MySQL starts, persists data across container restarts, and can be initialized from a clean database.
- Verify database failures and invalid input produce explicit errors without success-shaped responses.

## 14. Delivery plan

1. **Foundation:** establish the Node project, environment configuration, Docker Compose MySQL, health check, migrations, and seed data.
2. **Public read path:** serve the existing site and render active services from MySQL.
3. **Request workflow:** add request form, server validation, persistence, and confirmation/error states.
4. **Admin access:** add login, sessions, protected routes, and dashboard layout.
5. **Admin workflows:** implement request review/status changes and service management.
6. **Hardening and documentation:** complete security, accessibility, tests, local setup documentation, and end-to-end verification.

Each phase should preserve a runnable application and avoid changing the public site's design unnecessarily.

## 15. Risks and mitigations

| Risk | Mitigation |
| --- | --- |
| Visitors mistake a request for a booked appointment | Repeat clear “request received, not confirmed” wording at form and confirmation. |
| Real personal data is used in a classroom/demo environment | Use fictional data by default; minimize fields; define retention and deployment controls before real use. |
| Service edits make old requests ambiguous | Preserve a service title snapshot with each request and deactivate rather than delete services. |
| Database credentials or admin passwords are exposed | Use environment variables, safe examples, and a secure setup process; never commit secrets. |
| Existing relative assets break after introducing server routing | Preserve the asset layout or update paths consistently and verify all images/CSS in a browser. |
| Scope grows into scheduling or clinical workflows | Keep slot availability, medical details, and automatic confirmations explicitly out of the first release. |

## 16. Open decisions

These items need confirmation before a production-oriented implementation:

1. Is this strictly a learning/demo project, or will it handle real clinic requests?
2. What contact details and clinic identity should replace the fictional examples, if any?
3. Should administrators receive email notifications for new requests, or only review them in the dashboard?
4. What is the intended data-retention period and who is authorized to access requests?
5. Which deployment environment and HTTPS/domain setup will be used?
6. Should the request form collect a preferred time as well as a date? The initial proposal intentionally avoids presenting specific times as available slots.
