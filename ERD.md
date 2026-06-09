# Schedula Entity-Relationship Diagram (ERD)

This document contains the Entity-Relationship Diagram (ERD) and detailed database schema description for the Schedula backend.

## Visual ER Diagram (Mermaid)

The diagram below outlines the entities and their relationships. On GitHub, this block renders as an interactive visual diagram. You can also copy and paste the code below into tools like [Draw.io](https://app.diagrams.net/), [Eraser.io](https://www.eraser.io/), or [Mermaid Live Editor](https://mermaid.live/) using their "Import Mermaid" features.

```mermaid
erDiagram
    USER {
        int id PK
        string name
        string mobile "unique"
        string email "unique"
        string password
        string role "PATIENT | DOCTOR | ADMIN"
        datetime created_at
    }
    DOCTOR {
        int id PK
        int user_id FK "unique"
        string specialization
        int experience
        string qualification
        string clinic_name
        decimal consultation_fee
        string bio
    }
    PATIENT {
        int id PK
        int user_id FK "unique"
        string gender
        date dob
        float weight
    }
    FAMILY_MEMBER {
        int id PK
        int patient_id FK
        string name
        int age
        string gender
        string relationship
    }
    SLOT {
        int id PK
        int doctor_id FK
        date date
        time start_time
        time end_time
        string status "AVAILABLE | BOOKED"
    }
    APPOINTMENT {
        int id PK
        int doctor_id FK
        int patient_id FK
        int slot_id FK "unique"
        string consultation_type "VIDEO | CLINIC"
        int token_number
        string status "BOOKED | WAITING | CONSULTED | CANCELLED | RESCHEDULED"
        datetime booked_at
    }
    PATIENT_RECORD {
        int id PK
        int appointment_id FK "unique"
        string complaint
        string notes
    }
    PAYMENT {
        int id PK
        int appointment_id FK "unique"
        decimal amount
        string payment_status "PENDING | SUCCESS | FAILED | REFUNDED"
        string payment_method "CARD | UPI | NETBANKING"
        string transaction_id "unique"
    }
    NOTIFICATION {
        int id PK
        int user_id FK
        string title
        string message
        boolean is_read "default: false"
        datetime created_at
    }
    FEEDBACK {
        int id PK
        int appointment_id FK "unique"
        int doctor_rating "1-5"
        int clinic_rating "1-5"
        int waiting_rating "1-5"
        string comments
    }
    SUPPORT_TICKET {
        int id PK
        int patient_id FK
        string subject
        string description
        string status "OPEN | IN_PROGRESS | RESOLVED | CLOSED"
        datetime created_at
    }
    CHAT_MESSAGE {
        int id PK
        int appointment_id FK
        int sender_id FK "References USER.id"
        string message
        datetime created_at
    }

    %% Relationships
    USER ||--|o DOCTOR : "has profile (1:0..1)"
    USER ||--|o PATIENT : "has profile (1:0..1)"
    PATIENT ||--o{ FAMILY_MEMBER : "has (1:N)"
    DOCTOR ||--o{ SLOT : "manages (1:N)"
    DOCTOR ||--o{ APPOINTMENT : "receives (1:N)"
    PATIENT ||--o{ APPOINTMENT : "books (1:N)"
    SLOT ||--|o APPOINTMENT : "used in (1:0..1)"
    APPOINTMENT ||--|o PAYMENT : "has (1:0..1)"
    APPOINTMENT ||--|o PATIENT_RECORD : "records (1:0..1)"
    APPOINTMENT ||--o{ CHAT_MESSAGE : "contains (1:N)"
    APPOINTMENT ||--|o FEEDBACK : "gets (1:0..1)"
    USER ||--o{ NOTIFICATION : "receives (1:N)"
    PATIENT ||--o{ SUPPORT_TICKET : "submits (1:N)"
```

---

## Entity Schema Definitions

### 1. `User`
Stores core authentication and authorization information for all actors (Patients, Doctors, and Administrators).
- **id** (int, PK): Unique identifier.
- **name** (string): Full name of the user.
- **mobile** (string, Unique): Contact phone number.
- **email** (string, Unique): Email address.
- **password** (string): Hashed password.
- **role** (enum): User role constraint (`PATIENT`, `DOCTOR`, `ADMIN`).
- **created_at** (datetime): Timestamp of record creation.

### 2. `Doctor`
Extends `User` containing professional details specific to medical practitioners.
- **id** (int, PK): Unique identifier.
- **user_id** (int, FK -> `User.id`, Unique): One-to-one link to corresponding User account.
- **specialization** (string): Doctor's field of medical expertise.
- **experience** (int): Number of years of practice.
- **qualification** (string): Degree credentials (e.g., MBBS, MD).
- **clinic_name** (string): Name of the operating clinic.
- **consultation_fee** (decimal): Price per appointment booking.
- **bio** (string): Professional bio summary.

### 3. `Patient`
Extends `User` containing clinical demographic details for patients.
- **id** (int, PK): Unique identifier.
- **user_id** (int, FK -> `User.id`, Unique): One-to-one link to corresponding User account.
- **gender** (string): Gender identification.
- **dob** (date): Date of birth.
- **weight** (float): Weight of the patient in kg (optional).

### 4. `FamilyMember`
Stores details of family members linked to a Patient's account for group appointment booking.
- **id** (int, PK): Unique identifier.
- **patient_id** (int, FK -> `Patient.id`): One-to-many mapping from Patient owner.
- **name** (string): Name of family member.
- **age** (int): Age of family member.
- **gender** (string): Gender of family member.
- **relationship** (string): Relationship to the patient (e.g., Spouse, Child, Parent).

### 5. `Slot`
Defines intervals of availability created by a Doctor.
- **id** (int, PK): Unique identifier.
- **doctor_id** (int, FK -> `Doctor.id`): Doctor who owns this slot.
- **date** (date): The scheduled date.
- **start_time** (time): Start time of availability.
- **end_time** (time): End time of availability.
- **status** (string): Availability status (`AVAILABLE`, `BOOKED`).

### 6. `Appointment`
Binds Patient and Doctor together with a selected availability Slot.
- **id** (int, PK): Unique identifier.
- **doctor_id** (int, FK -> `Doctor.id`): Doctor attending the appointment.
- **patient_id** (int, FK -> `Patient.id`): Patient who booked the appointment.
- **slot_id** (int, FK -> `Slot.id`, Unique): The booked slot.
- **consultation_type** (string): Consultation format (`VIDEO`, `CLINIC`).
- **token_number** (int): Queue/token sequence number.
- **status** (enum): Booking status (`BOOKED`, `WAITING`, `CONSULTED`, `CANCELLED`, `RESCHEDULED`).
- **booked_at** (datetime): Timestamp when booking occurred.

### 7. `PatientRecord`
Contains consultation notes and diagnostic details created post-consultation.
- **id** (int, PK): Unique identifier.
- **appointment_id** (int, FK -> `Appointment.id`, Unique): One-to-one link to the consultation appointment.
- **complaint** (string): Symptoms/complaints presented.
- **notes** (string): Diagnostic details, advice, or prescription notes.

### 8. `Payment`
Tracks the financial transaction associated with an appointment booking.
- **id** (int, PK): Unique identifier.
- **appointment_id** (int, FK -> `Appointment.id`, Unique): One-to-one link to the booking.
- **amount** (decimal): Total payment amount.
- **payment_status** (enum): Transaction status (`PENDING`, `SUCCESS`, `FAILED`, `REFUNDED`).
- **payment_method** (string): Payment gateway method (e.g., `CARD`, `UPI`).
- **transaction_id** (string, Unique): Bank or aggregator transaction reference.

### 9. `Notification`
Dispatches transaction updates, appointment updates, or re-engagement reminders to users.
- **id** (int, PK): Unique identifier.
- **user_id** (int, FK -> `User.id`): Recipient user.
- **title** (string): Title of notification.
- **message** (string): Body text.
- **is_read** (boolean): Flag indicating read status (default false).
- **created_at** (datetime): Time generated.

### 10. `Feedback`
Handles Patient feedback ratings for a completed appointment.
- **id** (int, PK): Unique identifier.
- **appointment_id** (int, FK -> `Appointment.id`, Unique): The completed appointment feedback belongs to.
- **doctor_rating** (int): Rating for doctor (1-5).
- **clinic_rating** (int): Rating for clinic (1-5).
- **waiting_rating** (int): Rating for queue/waiting experience (1-5).
- **comments** (string): Written review notes.

### 11. `SupportTicket`
Tracks patient complaints or inquiry tickets.
- **id** (int, PK): Unique identifier.
- **patient_id** (int, FK -> `Patient.id`): The patient raising the ticket.
- **subject** (string): Ticket summary topic.
- **description** (string): Detailed issue report.
- **status** (enum): Ticket lifecycle state (`OPEN`, `IN_PROGRESS`, `RESOLVED`, `CLOSED`).
- **created_at** (datetime): Creation timestamp.

### 12. `ChatMessage`
Supports in-app messaging context between patients and doctors regarding a specific appointment.
- **id** (int, PK): Unique identifier.
- **appointment_id** (int, FK -> `Appointment.id`): Chat channel context.
- **sender_id** (int, FK -> `User.id`): Sender (Doctor or Patient user).
- **message** (string): Message content.
- **created_at** (datetime): Delivery timestamp.

---

## How to Import to Draw.io / Eraser.io
1. Copy the code block under the **Visual ER Diagram (Mermaid)** section.
2. Open **Draw.io**.
3. Go to **Arrange > Insert > Advanced > Mermaid...**.
4. Paste the copied Mermaid code and click **Insert**.
5. Save or export your diagram as needed!
