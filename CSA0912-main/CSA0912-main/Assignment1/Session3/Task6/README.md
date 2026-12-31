# Q6: Inheritance Hierarchy

## UML Class Diagram

```mermaid
classDiagram
    class Patient {
        <<abstract>>
        -String patientId
        -String name
        -int age
        ~describe() String
    }
    class WalkInPatient {
        ~describe() String
    }
    class AppointmentPatient {
        -String slot
        ~describe() String
    }
    class EmergencyPatient {
        -String reason
        ~describe() String
    }
    Patient <|-- WalkInPatient
    Patient <|-- AppointmentPatient
    Patient <|-- EmergencyPatient
```

## Constructor Order

Each subclass constructor calls `super(...)` first, so the `Patient` part is initialised before the subclass part. `super.describe()` reuses the parent's behaviour.

## Inheritance or Composition?

Inheritance suits this exercise: all three types share identity fields and differ in behaviour. Its weakness is that an object cannot change class. A walk-in patient whose condition becomes urgent would need a new object. A senior emergency patient also combines two features.

**Composition is better for priority in a long-term design**: `Patient` or `QueueEntry` would hold a replaceable priority policy. Here, the hierarchy is kept to meet the requirement, and each object is treated as the patient's record for one visit.

## `InheritanceDemo.java`

```java
public class InheritanceDemo {
    public static void main(String[] args) {
        Patient[] list = {
            new WalkInPatient("P0001", "Kumar", 35),
            new AppointmentPatient("P0002", "Meena", 67, "09:00"),
            new EmergencyPatient("P0003", "Ravi", 42, "Chest pain")
        };
        for (Patient p : list) System.out.println(p.describe());
    }
}

abstract class Patient {
    private final String patientId;
    private final String name;
    private final int age;

    Patient(String patientId, String name, int age) {
        this.patientId = patientId;
        this.name = name;
        this.age = age;
        System.out.println("Patient constructor: " + patientId);
    }

    String describe() { return patientId + " " + name + ", age " + age; }
}

class WalkInPatient extends Patient {
    WalkInPatient(String id, String name, int age) {
        super(id, name, age);
        System.out.println("WalkInPatient constructor");
    }

    @Override
    String describe() { return super.describe() + " (walk-in)"; }
}

class AppointmentPatient extends Patient {
    private final String slot;

    AppointmentPatient(String id, String name, int age, String slot) {
        super(id, name, age);
        this.slot = slot;
        System.out.println("AppointmentPatient constructor");
    }

    @Override
    String describe() { return super.describe() + " (slot " + slot + ")"; }
}

class EmergencyPatient extends Patient {
    private final String reason;

    EmergencyPatient(String id, String name, int age, String reason) {
        super(id, name, age);
        this.reason = reason;
        System.out.println("EmergencyPatient constructor");
    }

    @Override
    String describe() { return super.describe() + " (EMERGENCY: " + reason + ")"; }
}
```

**Output:**

```text
Patient constructor: P0001
WalkInPatient constructor
Patient constructor: P0002
AppointmentPatient constructor
Patient constructor: P0003
EmergencyPatient constructor
P0001 Kumar, age 35 (walk-in)
P0002 Meena, age 67 (slot 09:00)
P0003 Ravi, age 42 (EMERGENCY: Chest pain)
```
