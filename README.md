# Mawiedi — Medical Appointment Booking System

## System Overview

Mawiedi is a medical appointment booking system designed to streamline scheduling, user management, and clinic administration. It provides a simple, secure interface for patients to find and book appointments, for doctors to manage their schedules, and for administrative staff to oversee clinic operations.

- **Purpose:** Reduce friction in booking and managing medical appointments while improving clinic workflow and record keeping.
- **Core Functionality:**
  - Medical appointment booking and calendar management
  - User account management (patients, doctors, employees, admins)
  - Doctor scheduling and availability management
  - Administrative operations and reporting tools
- **Problem Solved:** Eliminates manual scheduling conflicts, reduces phone-based booking load, centralizes patient and appointment information, and enables efficient coordination across clinic staff.

## System Actors (User Roles)

### Admin

- **Role:** Full system control and oversight.
- **Responsibilities:**
  - Manage user accounts and roles
  - Configure system settings and clinic policies
  - Oversee system-wide operations, reporting, and access controls

### Employee

- **Role:** Clinic operations and support staff.
- **Responsibilities:**
  - Handle day-to-day clinic tasks
  - Approve or reschedule appointments as needed
  - Manage patient records and basic administrative workflows

### Doctor

- **Role:** Medical provider using the system for clinical scheduling.
- **Responsibilities:**
  - View and manage personal appointment schedule
  - Confirm, cancel, or update appointments
  - Provide medical feedback, notes, and consultation records

### Registered Patient

- **Role:** Authenticated patient with a persistent account.
- **Responsibilities:**
  - Create and maintain a personal profile
  - Search for doctors and available slots
  - Book, modify, and cancel appointments
  - View appointment history and receive notifications

### Guest User

- **Role:** Unauthenticated visitor exploring the system.
- **Responsibilities & Limits:**
  - View available doctors and open appointment slots
  - Cannot confirm or save bookings until they register and authenticate
  - Can be encouraged to register to complete the booking process

## UI Frames Folders Explanation

Each folder in the repository contains the UI screens and related assets tailored for a specific system actor. Organizing the UI by actor keeps the interface code modular and easier to maintain.

- `AdminFrames`: Screens and components used by administrators. Examples: user management dashboard, system settings pages, analytics and reporting views.
- `DoctorFrames`: Interfaces for doctors to manage their schedules and appointments. Examples: daily/weekly calendar, appointment detail view, patient note entry.
- `EmployeeFrames`: UI for clinic employees to handle operations. Examples: appointment approval queue, patient intake forms, administrative task boards.
- `RegisteredPatient`: Patient-facing screens for authenticated users. Examples: profile management, appointment booking flow, appointment history, notifications.
- `GuestFrames`: Public-facing screens for unauthenticated visitors. Examples: list of doctors, available time slots, informational pages encouraging registration.

Each folder should contain UI templates, components, and assets relevant to the actor, enabling focused development and role-specific UX.

### Visual Documentation

In addition to the screens, we have included visual aids in each folder to help understand the flow and structure:

- **User Flow (`*-User-Flow.png`):** Illustrates the navigational paths and interactions for that specific actor.
- **UI Tree (`*-UI-Tree.png`):** Maps out the hierarchy of UI components and screens.

---

If you'd like, I can:

- Add a short CONTRIBUTING section or usage examples
- Create skeleton routes or example screens inside each `*Frames` folder
- Generate JSON schema for user roles and appointment objects

Tell me which follow-up you'd like next.
