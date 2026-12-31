# Q10: Integrated Hospital Management Solution

## Package Overview

Copy the `hms` folder from Q9 into `Q10`, then add the files below.

| Package | Responsibility | Added in Q10 |
|---|---|---|
| `hms.model` | Data and validity rules | `Appointment` |
| `hms.service` | Scheduling, queue, billing, reports | `AppointmentScheduler`, `PriorityPolicy`, `StandardPriority`, `ChildPriority`, `QueueManager`, `ReportService`, `TeleConsultationFee` |
| `hms.app` | Demonstration and tests | `HospitalApp`, `HospitalTests` |

## UML Class Diagram

```mermaid
classDiagram
    Patient <|-- WalkInPatient
    Patient <|-- AppointmentPatient
    Patient <|-- EmergencyPatient
    FeePolicy <|.. StandardFee
    FeePolicy <|.. TeleConsultationFee
    PriorityPolicy <|.. StandardPriority
    PriorityPolicy <|.. ChildPriority
    ChildPriority o-- PriorityPolicy
    QueueManager --> PriorityPolicy
    QueueManager o-- Patient
    BillingService ..> FeePolicy
    BillingService *-- Bill
    Bill --> Patient
    AppointmentScheduler *-- Appointment
    Appointment --> Patient
    Appointment --> Doctor
    RegistrationService o-- Patient
    ReportService ..> Bill
    <<abstract>> Patient
    <<interface>> FeePolicy
    <<interface>> PriorityPolicy
```

## New Source Files

`hms/model/Appointment.java`

```java
package hms.model;

import java.time.LocalDate;
import java.time.LocalTime;

public class Appointment {
    private final Patient patient;
    private final Doctor doctor;
    private final LocalDate date;
    private final LocalTime time;

    public Appointment(Patient patient, Doctor doctor, LocalDate date, LocalTime time) {
        if (patient == null || doctor == null || date == null || time == null)
            throw new IllegalArgumentException("Incomplete appointment");
        this.patient = patient;
        this.doctor = doctor;
        this.date = date;
        this.time = time;
    }

    public boolean clashesWith(Appointment other) {
        return date.equals(other.date) && time.equals(other.time)
                && (doctor.getId().equals(other.doctor.getId())
                    || patient.getId().equals(other.patient.getId()));
    }
}
```

`hms/service/AppointmentScheduler.java`

```java
package hms.service;

import hms.model.Appointment;
import hms.model.Doctor;
import hms.model.Patient;
import java.time.LocalDate;
import java.time.LocalTime;
import java.util.ArrayList;
import java.util.List;

public class AppointmentScheduler {
    private final List<Appointment> appointments = new ArrayList<>();

    public Appointment book(Patient patient, Doctor doctor, LocalDate date, LocalTime time) {
        if (!doctor.hasSlot(time))
            throw new IllegalArgumentException("No such slot: " + time);
        Appointment request = new Appointment(patient, doctor, date, time);
        for (Appointment existing : appointments) {
            if (existing.clashesWith(request))
                throw new IllegalStateException("Slot conflict at " + time);
        }
        appointments.add(request);
        return request;
    }

    public void cancel(Appointment appointment) {
        appointments.remove(appointment);
    }
}
```

`hms/service/PriorityPolicy.java`

```java
package hms.service;

import hms.model.Patient;
import java.time.LocalTime;

public interface PriorityPolicy {
    int rank(Patient patient, LocalTime now); // lower is served first
}
```

`hms/service/StandardPriority.java`

```java
package hms.service;

import hms.model.AppointmentPatient;
import hms.model.EmergencyPatient;
import hms.model.Patient;
import java.time.LocalTime;

public class StandardPriority implements PriorityPolicy {
    @Override
    public int rank(Patient patient, LocalTime now) {
        if (patient instanceof EmergencyPatient) return 1;
        if (patient.getAge() >= 60) return 2;
        if (patient instanceof AppointmentPatient) {
            LocalTime slot = ((AppointmentPatient) patient).getSlot();
            return now.isBefore(slot) ? 5 : 3;
        }
        return 4;
    }
}
```

`hms/service/ChildPriority.java`

```java
package hms.service;

import hms.model.Patient;
import java.time.LocalTime;

public class ChildPriority implements PriorityPolicy {
    private final PriorityPolicy base;

    public ChildPriority(PriorityPolicy base) {
        this.base = base;
    }

    @Override
    public int rank(Patient patient, LocalTime now) {
        int rank = base.rank(patient, now);
        return patient.getAge() <= 5 ? Math.min(rank, 2) : rank;
    }
}
```

`hms/service/QueueManager.java`

```java
package hms.service;

import hms.model.Patient;
import java.time.LocalTime;
import java.util.ArrayList;
import java.util.List;

public class QueueManager {
    private static class Entry {
        private final int token;
        private final Patient patient;

        Entry(int token, Patient patient) {
            this.token = token;
            this.patient = patient;
        }
    }

    private final PriorityPolicy policy;
    private final List<Entry> waiting = new ArrayList<>(); // kept in token order
    private int lastToken;

    public QueueManager(PriorityPolicy policy) {
        this.policy = policy;
    }

    public int add(Patient patient) {
        waiting.add(new Entry(++lastToken, patient));
        return lastToken;
    }

    /** Returns the next patient, or null if the queue is empty. */
    public Patient callNext(LocalTime now) {
        Entry best = null;
        for (Entry e : waiting) {
            if (best == null || policy.rank(e.patient, now) < policy.rank(best.patient, now))
                best = e;
        }
        if (best == null) return null;
        waiting.remove(best);
        return best.patient;
    }
}
```

`hms/service/ReportService.java`

```java
package hms.service;

import hms.model.Bill;
import hms.model.EmergencyPatient;
import java.math.BigDecimal;
import java.util.List;

public class ReportService {
    public String dailySummary(List<Bill> bills) {
        BigDecimal collected = BigDecimal.ZERO;
        BigDecimal pending = BigDecimal.ZERO;
        int emergencies = 0;
        for (Bill bill : bills) {
            if (bill.isPaid()) collected = collected.add(bill.getAmount());
            else pending = pending.add(bill.getAmount());
            if (bill.getPatient() instanceof EmergencyPatient) emergencies++;
        }
        return "Billed visits: " + bills.size() + ", emergencies: " + emergencies
                + ", collected: " + collected + ", pending: " + pending;
    }
}
```

`hms/service/TeleConsultationFee.java`

```java
package hms.service;

import hms.model.Doctor;
import java.math.BigDecimal;
import java.math.RoundingMode;

public class TeleConsultationFee implements FeePolicy {
    @Override
    public BigDecimal calculate(Doctor doctor) {
        return doctor.getFee().multiply(new BigDecimal("0.80"))
                .setScale(2, RoundingMode.HALF_UP);
    }
}
```

`hms/app/HospitalApp.java`

```java
package hms.app;

import hms.model.*;
import hms.service.*;
import java.math.BigDecimal;
import java.time.LocalDate;
import java.time.LocalTime;

public class HospitalApp {
    public static void main(String[] args) {
        LocalDate day = LocalDate.of(2027, 1, 11);
        LocalTime nine = LocalTime.of(9, 0);
        Doctor doctor = new Doctor("D01", "Dr. Arun", new BigDecimal("350.00"),
                nine, LocalTime.of(9, 15));
        Patient[] patients = {
            new WalkInPatient("P0001", "Kumar", 35),
            new AppointmentPatient("P0002", "Anita", 30, nine),
            new WalkInPatient("P0003", "Meena", 67),
            new EmergencyPatient("P0004", "Ravi", 42)
        };

        RegistrationService registration = new RegistrationService();
        AppointmentScheduler scheduler = new AppointmentScheduler();
        QueueManager queue = new QueueManager(new StandardPriority());
        BillingService billing = new BillingService();

        scheduler.book(patients[1], doctor, day, nine);
        for (Patient p : patients) {
            registration.register(p);
            System.out.println("Token " + queue.add(p) + ": " + p.getName());
        }

        Patient next;
        while ((next = queue.callNext(nine)) != null) {
            Bill bill = billing.createBill(next, doctor, new StandardFee());
            if (!(next instanceof EmergencyPatient)) bill.markPaid();
            System.out.println("Served " + next.getName() + ", bill " + bill.getAmount());
        }
        System.out.println(new ReportService().dailySummary(billing.getBills()));
    }
}
```

`hms/app/HospitalTests.java`

```java
package hms.app;

import hms.model.*;
import hms.service.*;
import java.math.BigDecimal;
import java.time.LocalDate;
import java.time.LocalTime;

public class HospitalTests {
    private static final LocalDate DAY = LocalDate.of(2027, 1, 11);
    private static final LocalTime NINE = LocalTime.of(9, 0);
    private static final Doctor DOCTOR =
            new Doctor("D01", "Dr. Arun", new BigDecimal("350.00"), NINE);

    public static void main(String[] args) {
        Patient a = new WalkInPatient("P0001", "Kumar", 35);
        Patient b = new EmergencyPatient("P0002", "Ravi", 42);

        QueueManager queue = new QueueManager(new StandardPriority());
        queue.add(a);
        queue.add(b);
        check("T1 emergency served first", queue.callNext(NINE) == b);

        RegistrationService registration = new RegistrationService();
        registration.register(a);
        check("T2 duplicate ID rejected", fails(() -> registration.register(a)));

        AppointmentScheduler scheduler = new AppointmentScheduler();
        Appointment first = scheduler.book(a, DOCTOR, DAY, NINE);
        check("T3 slot conflict rejected", fails(() -> scheduler.book(b, DOCTOR, DAY, NINE)));

        scheduler.cancel(first);
        check("T4 cancelled slot reusable", !fails(() -> scheduler.book(b, DOCTOR, DAY, NINE)));

        check("T5 invalid age rejected", fails(() -> new WalkInPatient("P0009", "X", 121)));

        Bill bill = new BillingService().createBill(a, DOCTOR, new StandardFee());
        bill.markPaid();
        check("T6 double payment rejected", fails(bill::markPaid));

        BigDecimal tele = new TeleConsultationFee().calculate(DOCTOR);
        check("T7 tele fee is 280.00", tele.compareTo(new BigDecimal("280.00")) == 0);

        Patient child = new WalkInPatient("P0003", "Divya", 4);
        QueueManager children = new QueueManager(new ChildPriority(new StandardPriority()));
        children.add(a);
        children.add(child);
        check("T8 child rule applied", children.callNext(NINE) == child);

        check("T9 empty queue returns null",
                new QueueManager(new StandardPriority()).callNext(NINE) == null);
    }

    private static boolean fails(Runnable action) {
        try {
            action.run();
            return false;
        } catch (IllegalArgumentException | IllegalStateException e) {
            return true;
        }
    }

    private static void check(String name, boolean passed) {
        System.out.println(name + ": " + (passed ? "PASS" : "FAIL"));
    }
}
```

## Compile and Run (from the `Q10` folder)

```text
javac -d out hms/model/*.java hms/service/*.java hms/app/*.java
java -cp out hms.app.HospitalApp
java -cp out hms.app.HospitalTests
```

## Sample Input

| Token | Patient | Age | Type |
|---|---|---|---|
| 1 | Kumar | 35 | Walk-in |
| 2 | Anita | 30 | Appointment, 09:00 |
| 3 | Meena | 67 | Walk-in |
| 4 | Ravi | 42 | Emergency |

## Sample Output

```text
Token 1: Kumar
Token 2: Anita
Token 3: Meena
Token 4: Ravi
Served Ravi, bill 350.00
Served Meena, bill 350.00
Served Anita, bill 350.00
Served Kumar, bill 350.00
Billed visits: 4, emergencies: 1, collected: 1050.00, pending: 350.00
```

## Test Cases

| Test | Scenario | Expected result | Actual |
|---|---|---|---|
| T1 | Emergency arrives after a walk-in | Emergency served first | PASS |
| T2 | Same patient ID registered twice | Rejected | PASS |
| T3 | Two bookings for one doctor slot | Rejected | PASS |
| T4 | Booking a cancelled slot | Accepted | PASS |
| T5 | Age 121 | Rejected | PASS |
| T6 | Bill paid twice | Rejected | PASS |
| T7 | Tele-consultation fee on 350.00 | 280.00 | PASS |
| T8 | Child arrives after an adult | Child served first | PASS |
| T9 | Calling from an empty queue | `null` | PASS |

## Design Improvements

1. **Replaceable priority rules:** `QueueManager` accepts any `PriorityPolicy`.
2. **Replaceable fee rules:** `BillingService` accepts any `FeePolicy`.
3. **Separated responsibilities:** data, rules and output are in different packages.
4. **Safer state:** private fields and validation prevent invalid objects and double payment.

## Supporting New Requirements

- **Tele-consultation:** pass `new TeleConsultationFee()` to `createBill()`. The 80% rate is an assumption. Online patients should not join the physical queue.
- **New priority rule:** `ChildPriority` wraps the existing policy without changing `StandardPriority` or `QueueManager`. Giving children aged 5 or below senior-level priority is an assumption.

## Limitations

- Data is held in memory and lost when the program ends.
- There is no database, user interface or login.
- The classes are not thread-safe.
- One `QueueManager` serves one doctor's queue for one day.
- The daily summary covers whatever bills are supplied; it does not filter by date.
- Booking and queue arrival are not automatically linked.
- Tele-consultation covers only the fee, not online scheduling.
- The tests are simple checks, not a testing framework such as JUnit.
