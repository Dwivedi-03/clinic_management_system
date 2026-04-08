# 🏥 Clinic Management System - Database Design (ERD)

## Overview

This project represents a **production-ready database design** for a modern clinic system that manages:

* Patients
* Doctors & Specializations
* Departments
* Appointments
* Consultations (Visits)
* Diagnostic Tests
* Test Prescriptions
* Diagnostic Reports
* Payments

The system is designed with **real-world clinic workflows** in mind, ensuring scalability, flexibility, and clean data relationships.

---

## Problem Understanding

Clinics need a structured way to manage:

* Appointment scheduling
* Patient visit tracking
* Diagnostic workflows
* Report generation delays
* Payment handling

This system solves these issues by modeling the **complete lifecycle**:

```text
Appointment → Consultation → Test Prescription → Report → Payment
```

---

## Core Entities

* **PATIENT**
* **DOCTOR**
* **SPECIALIZATION**
* **DEPARTMENT**
* **APPOINTMENT**
* **CONSULTATION**
* **DIAGNOSTIC_TEST**
* **TEST_PRESCRIPTION**
* **DIAGNOSTIC_REPORT**
* **LAB_STAFF**
* **PAYMENT**

---

## System Workflow

### 1. Appointment Booking

* Patient books appointment with a doctor
* Appointment has status: scheduled, completed, cancelled, no_show

---

### 2. Consultation (Visit)

* Appointment may result in a consultation
* Doctor records:

  * diagnosis
  * treatment plan
  * prescription

---

### 3. Diagnostic Tests

* Doctor prescribes tests during consultation
* Stored in `TEST_PRESCRIPTION`

---

### 4. Reports Generation

* Tests are conducted later
* Reports are generated and linked to:

  * prescription
  * patient
  * lab staff

---

### 5. Payments

* Payments can be made for:

  * consultation
  * tests
  * full bill

---

## Relationships

| Relationship                      | Type                  |
| --------------------------------- | --------------------- |
| Department → Doctors              | One-to-Many           |
| Specialization → Doctors          | One-to-Many           |
| Patient → Appointments            | One-to-Many           |
| Doctor → Appointments             | One-to-Many           |
| Appointment → Consultation        | One-to-One (Optional) |
| Consultation → Test Prescriptions | One-to-Many           |
| Test → Prescriptions              | One-to-Many           |
| Prescription → Report             | One-to-One            |
| Consultation → Payment            | One-to-One / Many     |

---

## Design Decisions

### Appointment vs Consultation

* Appointment = booking
* Consultation = actual visit

Not every appointment results in a consultation (handles no-shows & cancellations).

---

### Normalized Specialization

* Specialization stored in a separate table
* Avoids duplication and improves filtering

---

### Test Workflow Separation

```text
CONSULTATION → TEST_PRESCRIPTION → DIAGNOSTIC_REPORT
```

* Ensures real-world accuracy
* Supports multiple tests per consultation

---

### Lab Staff Integration

* Reports linked to `LAB_STAFF`
* Tracks who conducted the test

---

### Enum-Based Design

Strong typing is enforced using enums:

* `appointment_status`
* `consultation_status`
* `payment_status`
* `payment_type`
* `report_status`
* `test_prescription_status`

✔ Prevents invalid values
✔ Improves backend validation

---

### Flexible Payment System

* Linked to appointment & consultation
* Supports:

  * consultation fees
  * test payments
  * full billing

---

## ER Diagram

![ER Diagram](./erd.png)

---

## Learning Outcomes

* Real-world ER modeling
* Handling complex workflows
* Proper normalization
* Enum-based schema design
* Scalable database architecture

---

## Author

Jyoti Dwivedii

Built as part of learning **real-world system design & backend architecture**.

---

## Support

If you like this project:

* Star the repository
* Fork and improve
* Share with others

---
