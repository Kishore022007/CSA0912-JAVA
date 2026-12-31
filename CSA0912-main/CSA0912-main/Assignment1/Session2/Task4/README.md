# Q4: Classes, Objects and Constructors

## Class Design

| Class | Fields | Methods |
|---|---|---|
| `Person` | name | `getName()` |
| `Patient` | patientId, age, contact | `getPatientId()`, `isSenior()` |
| `Doctor` | doctorId, specialisation, fee | `getFee()` |
| `Appointment` | patient, doctor, time | `getDoctor()`, `getTime()` |
| `Bill` | appointment, amount, paid | `getAmount()`, `isPaid()`, `markPaid()` |

## Relationships

- `Patient` and `Doctor` **are** `Person`s (inheritance).
- An `Appointment` refers to one `Patient` and one `Doctor` (association).
- A `Bill` is created for one `Appointment`.
- A patient or doctor can appear in many appointments.

## Constructor Usage and Valid State

- **Overloading:** `Patient` can be created with or without a contact.
- **`this(...)`:** the shorter constructor reuses the longer one.
- **`super(...)`:** passes the name to `Person`.
- **`this.field`:** distinguishes a field from a parameter.

Constructors throw an exception for blank text, invalid age, negative fee or missing references, so an invalid object is never returned. Fields are private, most are `final`, and `markPaid()` prevents double payment. Slot conflicts involve many appointments, so the scheduler must check them.

## `ClassDesignDemo.java`

```java
import java.math.BigDecimal;
import java.time.LocalDateTime;

public class ClassDesignDemo {
    public static void main(String[] args) {
        Patient p = new Patient("P0001", "Meena", 67);
        Doctor d = new Doctor("D01", "Dr. Arun", "General", new BigDecimal("350.00"));
        Appointment a = new Appointment(p, d, LocalDateTime.of(2027, 1, 11, 9, 0));
        Bill b = new Bill(a);
        System.out.println(p.getName() + " -> " + d.getName() + " at " + a.getTime());
        System.out.println("Bill: " + b.getAmount() + ", paid=" + b.isPaid());
        try {
            new Patient("P0002", "Ravi", -4);
        } catch (IllegalArgumentException e) {
            System.out.println("Rejected: " + e.getMessage());
        }
    }
}

class Check {
    static String text(String value, String field) {
        if (value == null || value.trim().isEmpty())
            throw new IllegalArgumentException(field + " is blank");
        return value.trim();
    }
}

class Person {
    private final String name;
    Person(String name) { this.name = Check.text(name, "Name"); }
    String getName() { return name; }
}

class Patient extends Person {
    private final String patientId;
    private final int age;
    private final String contact;

    Patient(String patientId, String name, int age) {
        this(patientId, name, age, "Not provided");
    }

    Patient(String patientId, String name, int age, String contact) {
        super(name);
        if (age < 0 || age > 120) throw new IllegalArgumentException("Invalid age: " + age);
        this.patientId = Check.text(patientId, "Patient ID");
        this.age = age;
        this.contact = Check.text(contact, "Contact");
    }

    String getPatientId() { return patientId; }
    boolean isSenior() { return age >= 60; }
}

class Doctor extends Person {
    private final String doctorId;
    private final String specialisation;
    private final BigDecimal fee;

    Doctor(String doctorId, String name, String specialisation, BigDecimal fee) {
        super(name);
        if (fee == null || fee.signum() < 0) throw new IllegalArgumentException("Invalid fee");
        this.doctorId = Check.text(doctorId, "Doctor ID");
        this.specialisation = Check.text(specialisation, "Specialisation");
        this.fee = fee;
    }

    BigDecimal getFee() { return fee; }
}

class Appointment {
    private final Patient patient;
    private final Doctor doctor;
    private final LocalDateTime time;

    Appointment(Patient patient, Doctor doctor, LocalDateTime time) {
        if (patient == null || doctor == null || time == null)
            throw new IllegalArgumentException("Incomplete appointment");
        this.patient = patient;
        this.doctor = doctor;
        this.time = time;
    }

    Doctor getDoctor() { return doctor; }
    LocalDateTime getTime() { return time; }
}

class Bill {
    private final Appointment appointment;
    private final BigDecimal amount;
    private boolean paid;

    Bill(Appointment appointment) {
        if (appointment == null) throw new IllegalArgumentException("No appointment");
        this.appointment = appointment;
        this.amount = appointment.getDoctor().getFee();
    }

    BigDecimal getAmount() { return amount; }
    boolean isPaid() { return paid; }

    void markPaid() {
        if (paid) throw new IllegalStateException("Already paid");
        paid = true;
    }
}
```

**Output:**

```text
Meena -> Dr. Arun at 2027-01-11T09:00
Bill: 350.00, paid=false
Rejected: Invalid age: -4
```
