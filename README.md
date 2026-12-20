# ParkEase — Smart Parking Management System

<p align="center">
  <strong>A ServiceNow-based parking booking, approval and occupancy management application</strong><br>
  Employee booking · Administrator approval · Receptionist check-in/check-out
</p>

<p align="center">
  <a href="https://dev397828.service-now.com/parkease?id=parkease_employee">Employee Portal</a> ·
  <a href="https://dev397828.service-now.com/parkease?id=parkease_admin">Admin Portal</a> ·
  <a href="https://dev397828.service-now.com/parkease?id=parkease_receptionist">Receptionist Portal</a>
</p>

---

## 1. Project overview

**ParkEase** is a Smart Parking Management System implemented on the ServiceNow platform. It provides a structured process for employees to register vehicles and request parking, administrators to review and approve or reject requests, and receptionists to manage vehicle entry and exit.

The application connects booking records with parking-slot availability and occupancy. Role-specific Service Portal dashboards provide separate working areas for employees, administrators and receptionists.

> **Demo environment:** The portal links point to a ServiceNow Personal Developer Instance (PDI). Access may require authentication, and the instance may be sleeping or unavailable when it is not in use.

## 2. Problem statement

Employees and visitors can spend time locating available parking spaces. Without a common process, parking requests, approvals, entry/exit records and slot availability can be difficult to coordinate.

ParkEase addresses this by bringing the core parking workflow into one ServiceNow application.

## 3. Objectives

- Provide a central place to maintain parking locations and slots.
- Let employees register vehicles and submit parking bookings.
- Route booking requests through an administrator approval process.
- Give receptionists a focused view of approved and currently checked-in bookings.
- Record check-in and check-out timestamps.
- Update parking-slot occupancy as a booking progresses.
- Enforce role-based access and booking ownership rules.
- Provide dashboards for operational visibility.

## 4. End-to-end application workflow

```mermaid
flowchart TD
    A[Employee registers vehicle] --> B[Employee submits parking booking]
    B --> C[Booking: Pending Approval]
    C --> D[Administrator reviews request]
    D -->|Approve| E[Booking: Approved]
    D -->|Reject| F[Booking: Rejected]
    E --> G[Receptionist checks vehicle in]
    G --> H[Booking: Checked In]
    H --> I[Parking slot: Occupied]
    I --> J[Receptionist checks vehicle out]
    J --> K[Booking: Checked Out]
    K --> L[Parking slot: Available]
```

The primary successful lifecycle is **Pending Approval → Approved → Checked In → Checked Out**. Alternative outcomes from Pending Approval are **Rejected** and **Cancelled**. An Approved booking may also be Cancelled before check-in.

## 5. User roles and dashboards

### Employee

The Employee experience supports the employee-side parking journey:

- Open the Employee Dashboard.
- Use a registered vehicle when creating a booking.
- Select a parking location and an available parking slot.
- Enter the booking date, start time and end time.
- Submit a booking for administrator approval.
- Review booking information and status.

**Live portal:** [Open Employee Dashboard](https://dev397828.service-now.com/parkease?id=parkease_employee)

### Administrator

The Admin Dashboard supports booking oversight and decisions:

- View booking statistics.
- Review pending approvals.
- Approve or reject pending booking requests.
- View all bookings.
- Monitor and manage parking slots.

**Live portal:** [Open Admin Dashboard](https://dev397828.service-now.com/parkease?id=parkease_admin)

### Receptionist

The Receptionist Dashboard supports the physical parking entry/exit process:

- View approved bookings.
- Check in eligible bookings.
- View currently checked-in vehicles.
- Check out checked-in bookings.
- Review completed check-out information.

**Live portal:** [Open Receptionist Dashboard](https://dev397828.service-now.com/parkease?id=parkease_receptionist)

> These portal pages are hosted in a PDI. They may require an authenticated ServiceNow session and are not guaranteed to be publicly accessible.

## 6. ServiceNow platform components and technologies

| Component | Purpose in ParkEase |
|---|---|
| ServiceNow scoped application | Holds the custom parking application and its configuration. |
| Custom tables | Store parking locations, slots, vehicles and booking records. |
| Service Portal | Hosts the portal pages and user-facing dashboards. |
| Service Portal widgets | Render dashboard sections and interactive interfaces using HTML, CSS, client logic and server logic. |
| Business Rules | Enforce booking validations, status transitions, check-in/check-out processing and slot occupancy updates. |
| Flow Designer | Implements the booking approval workflow. |
| Access Control Rules (ACLs) | Restrict records and operations according to user roles and ownership. |
| JavaScript | Implements client-side and server-side application behavior. |
| GlideRecord | Reads and updates ServiceNow records in server-side scripts. |
| GlideRecordSecure | Performs secure record operations that respect ACL enforcement. |
| GlideSystem (`gs`) | Supports server-side user and message operations. |
| Update Sets | Capture configuration changes for transfer between ServiceNow instances. |
| HTML and CSS | Define Service Portal widget markup and styling. |

## 7. Data model

The application uses four primary custom tables:

| Table | Responsibility |
|---|---|
| Parking Location | Stores parking location information. |
| Parking Slot | Stores individual spaces, their location, slot type and status. |
| Vehicle | Stores vehicles registered for use in bookings. |
| Parking Booking | Stores the booking requester, vehicle, slot, booking period, status and check-in/check-out timestamps. |

### Important booking information

The booking workflow uses fields representing:

- Booking reference/number
- Booked By
- Vehicle
- Parking Slot
- Booking Date
- Start Time and End Time
- Booking Status
- Check-in Time
- Check-out Time

### Important parking-slot information

The slot management process uses information such as:

- Slot Number
- Location
- Slot Type
- Slot Status

The exact internal column names and data types are defined in the ServiceNow instance. Consult the instance dictionary before importing or rebuilding the application.

## 8. Business Rules

Eight active Business Rules were implemented for server-side validation and booking lifecycle processing.

| # | Business Rule | Order | Responsibility |
|---:|---|---:|---|
| 1 | Validate Booking Time | 100 | Validates the booking time period before the record is accepted. |
| 2 | Prevent Overlapping Bookings | 200 | Checks for conflicting bookings so a slot is not double-booked for overlapping periods. |
| 3 | Validate Parking Slot Availability | 300 | Validates that the selected slot is eligible for the requested booking. |
| 4 | Validate Vehicle Ownership | 400 | Verifies that the selected vehicle belongs to the booking user. |
| 5 | Validate Booking Status Transition | 450 | Rejects status changes outside the permitted lifecycle. |
| 6 | Process Parking Check-in | 500 | Processes a check-in event and its associated timestamp logic. |
| 7 | Process Parking Check-out | 600 | Requires a prior check-in and records the check-out timestamp. |
| 8 | Update Parking Slot Occupancy | 700 | Updates the related slot when a booking is checked in or checked out. |

### Permitted booking status transitions

| Current status | Permitted next status |
|---|---|
| Pending Approval | Approved, Rejected, Cancelled |
| Approved | Checked In, Cancelled |
| Checked In | Checked Out |
| Rejected | No further transition |
| Cancelled | No further transition |
| Checked Out | No further transition |

The transition validation is enforced on the server, rather than relying only on portal interface controls.

### Check-out validation

The check-out processing rule prevents check-out when the booking has no check-in timestamp. When a valid check-out occurs, the check-out timestamp is populated.

### Slot occupancy

The occupancy rule marks the associated slot as **Occupied** when a booking becomes **Checked In**, and returns it to **Available** when a booking becomes **Checked Out**.

## 9. Flow Designer — Booking Approval Workflow

**Flow:** `ParkEase - Booking Approval Workflow`

The approval process is implemented using ServiceNow Flow Designer:

1. A parking booking enters the approval process.
2. An approval is requested from the designated administrator.
3. The administrator reviews the request.
4. The approval outcome drives the booking status update:
   - **Approved** → booking status becomes Approved.
   - **Rejected** → booking status becomes Rejected.

The Employee and Receptionist processes continue from the resulting booking status.

## 10. Security and access control

ParkEase uses role-based access and record ownership checks.

| Role | Intended responsibility |
|---|---|
| ParkEase Admin | Application administration, booking oversight, approval and slot management. |
| ParkEase Employee | Create and view permitted employee booking records and use employee functions. |
| ParkEase Receptionist | View operational booking information and perform permitted check-in/check-out actions. |

Security implementation includes:

- Role-specific ACLs for controlled record operations.
- Employee booking ownership checks using the booking's Booked By value and the current user's ID.
- Separate employee, administrator and receptionist dashboards.
- Server-side permission checks for sensitive widget actions.
- Secure record access where required so ACL rules are respected.

The portal's visual controls are not treated as the security boundary; access is enforced through ServiceNow server-side controls and ACLs.

## 11. Service Portal pages and widgets

The portal uses a role-aware landing/router page and three role-specific dashboard pages.

| Page ID | Purpose |
|---|---|
| `parkease_router` | Routes a logged-in user to the appropriate role dashboard. |
| `parkease_employee` | Employee parking dashboard. |
| `parkease_admin` | Administrator operations dashboard. |
| `parkease_receptionist` | Receptionist operations dashboard. |

### Admin dashboard widgets

1. **ParkEase Admin Welcome** — dashboard welcome/intro section.
2. **ParkEase Admin Booking Statistics** — high-level booking counts.
3. **ParkEase Admin Pending Approvals** — pending requests and approval actions.
4. **ParkEase Admin All Bookings** — booking overview.
5. **ParkEase Admin Parking Slot Management** — slot management view.

### Receptionist dashboard widgets

1. **ParkEase Receptionist Welcome** — dashboard introduction.
2. **ParkEase Receptionist Approved Bookings** — approved bookings ready for reception processing.
3. **ParkEase Receptionist Check-In Check-Out** — operational check-in and check-out actions.
4. **ParkEase Receptionist Currently Checked-In Vehicles** — active parking sessions.

The Employee dashboard includes the employee booking experience, including the **Book a Parking Slot** interface.

## 12. Validation and end-to-end testing

The end-to-end demonstration covered the main booking lifecycle:

1. An employee submits a parking booking.
2. The administrator reviews and approves the booking.
3. The receptionist checks the approved booking in.
4. The system reflects the active checked-in vehicle and occupied slot.
5. The receptionist checks the vehicle out.
6. The booking is shown as checked out/completed, and the slot returns to Available.
7. Employee and administrator views reflect the updated booking information.

Additional validation during development covered booking-time checks, overlapping-booking prevention, slot availability, vehicle ownership, valid status transitions and check-out without a prior check-in.

## 13. Repository structure

```text
ParkEase-Smart-Parking-Management/
├── README.md
├── index.html
├── assets/
│   ├── logo/
│   ├── screenshots/
│   └── media/
└── documentation/
    ├── data-model.md
    ├── business-rules.md
    ├── flow-designer.md
    └── security-and-acls.md
```

This repository contains the project overview, documentation and static project landing page. The ServiceNow PDI remains the runtime environment. Unless exported separately, this repository does **not** contain a complete, directly installable ServiceNow application package. Add update-set XML or another supported export only after reviewing it and removing instance-specific secrets or sensitive data.

## 14. Demo links

| Experience | Link |
|---|---|
| Employee | [Open Employee Dashboard](https://dev397828.service-now.com/parkease?id=parkease_employee) |
| Admin | [Open Admin Dashboard](https://dev397828.service-now.com/parkease?id=parkease_admin) |
| Receptionist | [Open Receptionist Dashboard](https://dev397828.service-now.com/parkease?id=parkease_receptionist) |

A recorded end-to-end demonstration can be linked here after it is uploaded to a shareable video host.

- **Demo video:** Add your public or unlisted video URL here.
- **Screenshots:** Add dashboard screenshots under `assets/screenshots/`.

## 15. Future enhancements

- Add reporting and downloadable booking summaries.
- Expand parking utilization analytics.
- Add notifications for booking decisions and upcoming reservations.
- Improve operational handling of exceptional or concurrent booking scenarios.
- Package and document a reusable application export for deployment to another instance.

## 16. Author and project links

**Project:** ParkEase — Smart Parking Management System  
**Platform:** ServiceNow  
**Repository:** [ParkEase-Smart-Parking-Management](https://github.com/saigautam3/ParkEase-Smart-Parking-Management)

---

<p align="center">Built as a ServiceNow project to model a complete parking booking, approval and reception workflow.</p>
