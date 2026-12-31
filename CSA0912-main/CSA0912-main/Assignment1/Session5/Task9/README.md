# Q9: Packages, Access Control and Refactoring

## Package Structure

```text
Q9/
└── hms/
    ├── model/    Validator, Patient, WalkInPatient, AppointmentPatient,
    │             EmergencyPatient, Doctor, Bill
    ├── service/  FeePolicy, StandardFee, BillingService, RegistrationService
    └── app/      PackageDemo
```

## Access Modifiers

| Modifier | Example | Reason |
|---|---|---|
| `private` | `Bill.paid` | Changes only through `markPaid()` |
| package-private | `Validator` | A helper used only inside `model` |
| `protected` | `Patient` constructor | Intended for subclasses |
| `public` | `BillingService.createBill()` | Used by other packages |

## Refactoring

**Before:** one class does everything.

```java
class Hospital {
    String[] names = new String[100];
    double[] fees = new double[100];

    void registerAndBill(int i, String name, String type) {
        names[i] = name;
        if (type.equals("TELE")) fees[i] = 280;
        else fees[i] = 350;
        System.out.println(name + " " + fees[i]);
    }
}
```

Problems: public-by-default data, mixed responsibilities, `double` for money, and editing the method for every new service.

**After:** data is in `model`, rules are in `service`, and output is in `app`.

| Principle | Where it appears |
|---|---|
| Single Responsibility | `RegistrationService` registers; `BillingService` bills |
| Open/Closed | A new fee is a new `FeePolicy` class |
| Interface Segregation | `FeePolicy` has only the one method billing needs |
| Dependency Inversion | `BillingService` depends on `FeePolicy`, not `StandardFee` |

## Source Code

`hms/model/Validator.java`

```java
package hms.model;

final class Validator {
    private Validator() { }

    static String text(String value, String field) {
        if (value == null || value.trim().isEmpty())
            throw new IllegalArgumentException(field + " is blank");
        return value.trim();
    }
}
```

`hms/model/Patient.java`

```java
package hms.model;

public abstract class Patient {
    private final String id;
    private final String name;
    private final int age;

    protected Patient(String id, String name, int age) {
        if (age < 0 || age > 120) throw new IllegalArgumentException("Invalid age: " + age);
        this.id = Validator.text(id, "Patient ID");
        this.name = Validator.text(name, "Name");
        this.age = age;
    }

    public String getId() { return id; }
    public String getName() { return name; }
    public int getAge() { return age; }
}
```

`hms/model/WalkInPatient.java`

```java
package hms.model;

public class WalkInPatient extends Patient {
    public WalkInPatient(String id, String name, int age) {
        super(id, name, age);
    }
}
```

`hms/model/AppointmentPatient.java`

```java
package hms.model;

import java.time.LocalTime;

public class AppointmentPatient extends Patient {
    private final LocalTime slot;

    public AppointmentPatient(String id, String name, int age, LocalTime slot) {
        super(id, name, age);
        if (slot == null) throw new IllegalArgumentException("Slot is missing");
        this.slot = slot;
    }

    public LocalTime getSlot() { return slot; }
}
```

`hms/model/EmergencyPatient.java`

```java
package hms.model;

public class EmergencyPatient extends Patient {
    public EmergencyPatient(String id, String name, int age) {
        super(id, name, age);
    }
}
```

`hms/model/Doctor.java`

```java
package hms.model;

import java.math.BigDecimal;
import java.time.LocalTime;
import java.util.Arrays;

public class Doctor {
    private final String id;
    private final String name;
    private final BigDecimal fee;
    private final LocalTime[] slots;

    public Doctor(String id, String name, BigDecimal fee, LocalTime... slots) {
        if (fee == null || fee.signum() < 0) throw new IllegalArgumentException("Invalid fee");
        this.id = Validator.text(id, "Doctor ID");
        this.name = Validator.text(name, "Name");
        this.fee = fee;
        this.slots = slots.clone();
    }

    public String getId() { return id; }
    public String getName() { return name; }
    public BigDecimal getFee() { return fee; }
    public boolean hasSlot(LocalTime time) { return Arrays.asList(slots).contains(time); }
}
```

`hms/model/Bill.java`

```java
package hms.model;

import java.math.BigDecimal;

public class Bill {
    private final Patient patient;
    private final BigDecimal amount;
    private boolean paid;

    public Bill(Patient patient, BigDecimal amount) {
        if (patient == null || amount == null || amount.signum() < 0)
            throw new IllegalArgumentException("Invalid bill");
        this.patient = patient;
        this.amount = amount;
    }

    public Patient getPatient() { return patient; }
    public BigDecimal getAmount() { return amount; }
    public boolean isPaid() { return paid; }

    public void markPaid() {
        if (paid) throw new IllegalStateException("Bill already paid");
        paid = true;
    }
}
```

`hms/service/FeePolicy.java`

```java
package hms.service;

import hms.model.Doctor;
import java.math.BigDecimal;

public interface FeePolicy {
    BigDecimal calculate(Doctor doctor);
}
```

`hms/service/StandardFee.java`

```java
package hms.service;

import hms.model.Doctor;
import java.math.BigDecimal;

public class StandardFee implements FeePolicy {
    @Override
    public BigDecimal calculate(Doctor doctor) {
        return doctor.getFee();
    }
}
```

`hms/service/BillingService.java`

```java
package hms.service;

import hms.model.Bill;
import hms.model.Doctor;
import hms.model.Patient;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class BillingService {
    private final List<Bill> bills = new ArrayList<>();

    public Bill createBill(Patient patient, Doctor doctor, FeePolicy policy) {
        Bill bill = new Bill(patient, policy.calculate(doctor));
        bills.add(bill);
        return bill;
    }

    public List<Bill> getBills() {
        return Collections.unmodifiableList(bills);
    }
}
```

`hms/service/RegistrationService.java`

```java
package hms.service;

import hms.model.Patient;
import java.util.HashMap;
import java.util.Map;

public class RegistrationService {
    private final Map<String, Patient> patients = new HashMap<>();

    public void register(Patient patient) {
        if (patients.putIfAbsent(patient.getId(), patient) != null)
            throw new IllegalArgumentException("Duplicate patient ID: " + patient.getId());
    }

    public int count() { return patients.size(); }
}
```

`hms/app/PackageDemo.java`

```java
package hms.app;

import hms.model.Bill;
import hms.model.Doctor;
import hms.model.Patient;
import hms.model.WalkInPatient;
import hms.service.BillingService;
import hms.service.RegistrationService;
import hms.service.StandardFee;
import java.math.BigDecimal;

public class PackageDemo {
    public static void main(String[] args) {
        Patient patient = new WalkInPatient("P0001", "Kumar", 35);
        Doctor doctor = new Doctor("D01", "Dr. Arun", new BigDecimal("350.00"));
        new RegistrationService().register(patient);
        Bill bill = new BillingService().createBill(patient, doctor, new StandardFee());
        System.out.println(patient.getName() + " billed " + bill.getAmount());
    }
}
```

## Compile and Run (from the `Q9` folder)

```text
javac -d out hms/model/*.java hms/service/*.java hms/app/*.java
java -cp out hms.app.PackageDemo
```

**Output:** `Kumar billed 350.00`
