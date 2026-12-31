# Q8: Abstraction and Interfaces

| Abstraction | Kind | Why it is appropriate |
|---|---|---|
| `Patient` | abstract class | Shares identity fields; a plain "patient" with no visit type should not be created |
| `QueueEligible` | interface | Anything that can be queued must give a priority |
| `Notifiable` | interface | Notification is optional and unrelated to the class hierarchy |
| `Payable` | interface | Billing code needs only the amount due |

`AppointmentPatient` extends one class and, through inheritance and its own declaration, implements two interfaces: `QueueEligible` and `Notifiable`.

The **default method** `outranks()` is justified because the comparison is the same for every queue member and depends only on `calculatePriority()`. An appointment patient here is assumed to be due.

## `AbstractionDemo.java`

```java
import java.math.BigDecimal;

public class AbstractionDemo {
    public static void main(String[] args) {
        AppointmentPatient meena = new AppointmentPatient("P0002", "Meena", 67);
        EmergencyPatient ravi = new EmergencyPatient("P0003", "Ravi", 42);
        System.out.println("Ravi before Meena: " + ravi.outranks(meena));
        meena.notifyUser("Appointment confirmed for 09:00");
        Payable bill = new Bill(new BigDecimal("350.00"));
        System.out.println("Amount due: " + bill.amountDue());
    }
}

interface QueueEligible {
    int calculatePriority();

    default boolean outranks(QueueEligible other) {
        return calculatePriority() < other.calculatePriority();
    }
}

interface Notifiable {
    void notifyUser(String message);
}

interface Payable {
    BigDecimal amountDue();
}

abstract class Patient implements QueueEligible {
    private final String patientId;
    private final String name;
    private final int age;

    Patient(String patientId, String name, int age) {
        this.patientId = patientId;
        this.name = name;
        this.age = age;
    }

    String getName() { return name; }
    boolean isSenior() { return age >= 60; }
}

class AppointmentPatient extends Patient implements Notifiable {
    AppointmentPatient(String id, String name, int age) { super(id, name, age); }

    @Override
    public int calculatePriority() { return isSenior() ? 2 : 3; }

    @Override
    public void notifyUser(String message) {
        System.out.println("To " + getName() + ": " + message);
    }
}

class EmergencyPatient extends Patient {
    EmergencyPatient(String id, String name, int age) { super(id, name, age); }

    @Override
    public int calculatePriority() { return 1; }
}

class Bill implements Payable {
    private final BigDecimal amount;

    Bill(BigDecimal amount) {
        if (amount == null || amount.signum() < 0)
            throw new IllegalArgumentException("Invalid amount");
        this.amount = amount;
    }

    @Override
    public BigDecimal amountDue() { return amount; }
}
```

**Output:**

```text
Ravi before Meena: true
To Meena: Appointment confirmed for 09:00
Amount due: 350.00
```
