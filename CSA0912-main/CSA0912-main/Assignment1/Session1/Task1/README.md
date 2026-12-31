# Q1: Problem Analysis and Object Identification

## 1. Inputs and Outputs

| Inputs | Outputs |
|---|---|
| Patient details (name, age, contact) | Patient ID |
| Visit type (walk-in, appointment, emergency) | Token number and queue position |
| Doctor details (specialisation, fee, time slots) | Doctor schedule |
| Requested doctor, date and time slot | Appointment confirmation or rejection |
| Payment details | Itemised bill and payment status |
| Date for the report | Daily summary (patients seen, emergencies, revenue) |

## 2. Entities, Attributes and Operations

| Entity | Attributes | Operations |
|---|---|---|
| Patient | patientId, name, age, contact | update contact, check senior status |
| Doctor | doctorId, name, specialisation, consultationFee, slots | check availability |
| Appointment | appointmentId, patient, doctor, date, time, status | book, cancel, complete |
| QueueEntry | token, patient, doctor, priority, arrivalTime | compare priority |
| Bill | billId, patient, doctor, amount, paymentStatus | calculate total, mark paid |

Age, fee and token number are **attributes**, not classes, because they only describe an entity. Booking, calling the next patient and billing are **operations**.

## 3. Candidate Classes, Responsibilities and Justification

| Class | Responsibility | Why it is required |
|---|---|---|
| `Patient` | Holds permanent patient information | A patient exists across many visits |
| `Doctor` | Holds specialisation, fee and slots | Scheduling and billing depend on the doctor |
| `Appointment` | Links a patient, doctor and time slot | A booking has its own data and status |
| `QueueEntry` | Represents one visit waiting for a doctor | Tokens belong to a visit, not to a person; walk-ins have no appointment |
| `Bill` | Stores charges and payment status | Keeps a financial record separate from the visit |
| `RegistrationService` | Registers patients and prevents duplicate IDs | Keeps registration rules in one place |
| `AppointmentScheduler` | Allocates slots and detects conflicts | Needs to see all bookings, not one object |
| `QueueManager` | Issues tokens and selects the next patient | Separates priority rules from patient data |
| `BillingService` | Applies the fee policy and creates bills | Keeps calculation separate from the bill record |
| `FeePolicy` (interface) | Defines how a fee is calculated | New fee policies can be added without changing tested code |
| `ReportService` | Produces the daily summary | Reporting reads data but should not modify it |

New patient categories will be added as subtypes of `Patient`, so existing classes need little or no change.

## 4. Business Rules

1. Every patient has a unique, non-blank patient ID.
2. Age must be from 0 to 120. Patients aged 60 or above are senior citizens.
3. A doctor cannot have two active appointments in the same date and slot.
4. A patient cannot hold two active appointments at the same date and time.
5. Queue priority is: emergency, senior citizen, appointment patient whose slot is due, then walk-in.
6. Patients with equal priority are served in token order.
7. Fees cannot be negative.
8. A cancelled appointment frees its slot.

## 5. Assumptions

**Token uniqueness**
- Tokens start at 1 each day and increase by one.
- A token is unique for a given branch and date, and is never reused, even after cancellation.
- The patient ID is permanent; the token is temporary.

**Appointment conflicts**
- Slots have fixed start times and do not overlap.
- A conflicting request is rejected and the next free slot is suggested.
- The first confirmed booking keeps the slot.

**Emergency handling**
- Reception staff, following medical advice, mark a case as an emergency.
- Emergency patients need no appointment and go to the front of the queue.
- A consultation already in progress is not interrupted.
- Multiple emergencies are served in token order.
- If the required specialist is unavailable, the patient goes to the first available doctor for assessment or referral.
- Treatment is not delayed for payment.
