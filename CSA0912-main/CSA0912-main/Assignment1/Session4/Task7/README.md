# Q7: Overriding and Polymorphism

## Concepts Shown

- **Overloading (compile time):** two `calculateFee` methods with different parameters.
- **Overriding (run time):** `EmergencyPatient` replaces `calculatePriority()`.
- **Parent-type array:** `Patient[]` holds different subclasses.

## Dynamic Dispatch Trace: `queue[2].calculatePriority()`

1. The declared type of `queue[2]` is `Patient`.
2. The compiler checks that `Patient` has `calculatePriority()`.
3. At run time the object is an `EmergencyPatient`.
4. The JVM runs the `EmergencyPatient` version, which returns 1.

## Object Methods and Keywords

- `@Override` makes the compiler report a mistake if nothing is actually overridden.
- `final` prevents `getPatientId()`, `equals()` and `hashCode()` from being overridden.
- `equals()` treats patients with the same ID as the same person.
- `hashCode()` must agree with `equals()` so that `HashSet` rejects duplicates.

## `PolymorphismDemo.java`

```java
import java.math.BigDecimal;
import java.util.HashSet;
import java.util.Objects;
import java.util.Set;

public class PolymorphismDemo {
    static BigDecimal calculateFee(BigDecimal base) { return base; }

    static BigDecimal calculateFee(BigDecimal base, BigDecimal extra) { return base.add(extra); }

    public static void main(String[] args) {
        Patient[] queue = {
            new WalkInPatient("P0001", 35),
            new WalkInPatient("P0002", 67),
            new EmergencyPatient("P0003", 42)
        };
        for (Patient p : queue) {
            System.out.println(p.getPatientId() + " priority " + p.calculatePriority());
        }
        BigDecimal base = new BigDecimal("350.00");
        System.out.println(calculateFee(base));
        System.out.println(calculateFee(base, new BigDecimal("150.00")));

        Set<Patient> registered = new HashSet<>();
        System.out.println(registered.add(queue[0]));
        System.out.println(registered.add(new EmergencyPatient("P0001", 35)));
    }
}

abstract class Patient {
    private final String patientId;
    private final int age;

    Patient(String patientId, int age) {
        this.patientId = Objects.requireNonNull(patientId);
        this.age = age;
    }

    final String getPatientId() { return patientId; }

    int calculatePriority() { return age >= 60 ? 2 : 4; }

    @Override
    public final boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Patient)) return false;
        return patientId.equals(((Patient) o).patientId);
    }

    @Override
    public final int hashCode() { return patientId.hashCode(); }
}

class WalkInPatient extends Patient {
    WalkInPatient(String id, int age) { super(id, age); }
}

class EmergencyPatient extends Patient {
    EmergencyPatient(String id, int age) { super(id, age); }

    @Override
    int calculatePriority() { return 1; }
}
```

**Output:**

```text
P0001 priority 4
P0002 priority 2
P0003 priority 1
350.00
500.00
true
false
```
