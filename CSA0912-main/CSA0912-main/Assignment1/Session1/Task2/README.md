# Q2: Data Types and Data Representation

## 1. Data Type Selection

| Data | Java type | Justification |
|---|---|---|
| Patient ID | `String` | Keeps prefixes and leading zeros (`P0001`); no arithmetic is needed |
| Age | `int` | Whole number; simple to compare and validate |
| Appointment date | `LocalDate` | Rejects impossible dates such as 30 February when parsed |
| Appointment time | `LocalTime` | Supports ordering and comparison of slots |
| Token number | `int` | Sequential whole number with ample range for one day |
| Consultation fee | `BigDecimal` | Exact decimal arithmetic for money |
| Payment status | `enum PaymentStatus` | Allows only `PENDING`, `PAID` or `WAIVED` |

## 2. Array Representation

| Structure | Type | Meaning |
|---|---|---|
| `doctors[d]` | `String[]` | Doctor at index `d` |
| `slots[d][s]` | `LocalTime[][]` | Time of slot `s` for doctor `d` |
| `bookings[d][s]` | `String[][]` | Patient ID in that slot; `null` means free |
| `waiting[d][i]` | `int[][]` | Token numbers waiting for doctor `d` |
| `waitingCount[d]` | `int[]` | Number of occupied positions in `waiting[d]` |

A **jagged array** is used because doctors have different numbers of slots and queue capacities, so no space is wasted on unused columns. The `bookings` array represents one day. The waiting arrays have a fixed capacity, which must be checked before adding a token.

## 3. Input Validation

| Input | Rule |
|---|---|
| Patient ID | Not blank, matches `P` followed by four digits, not already registered |
| Age | Whole number from 0 to 120 |
| Date and time | Valid format, not in the past, matches a doctor's slot |
| Doctor and slot index | Within array bounds |
| Token | Greater than 0 |
| Fee | Not negative, at most two decimal places |
| Waiting list | `waitingCount[d] < waiting[d].length` |

## 4. Type Conversion

- Text to integer: `Integer.parseInt(text)`, handling `NumberFormatException`.
- Text to date and time: `LocalDate.parse()` and `LocalTime.parse()`, handling `DateTimeParseException`.
- Text to money: `new BigDecimal(text)`.
- Widening (`int` to `long`) is automatic and safe.
- Narrowing (`long` to `int`) needs a cast and can silently lose data. `Math.toIntExact()` throws an exception instead.

## 5. Precision Risk

`double` stores numbers in binary, so many decimal values are only approximate:

```java
System.out.println(0.1 + 0.2);  // 0.30000000000000004
```

Repeated fee calculations could therefore produce incorrect totals. `BigDecimal`, created from a `String`, avoids this. Division still needs a specified rounding mode.

## 6. Sample Data Representation

`DataDemo.java`:

```java
import java.math.BigDecimal;
import java.time.LocalDate;
import java.time.LocalTime;
import java.util.Arrays;

public class DataDemo {
    enum PaymentStatus { PENDING, PAID, WAIVED }

    static int parseAge(String text) {
        try {
            int age = Integer.parseInt(text.trim());
            if (age < 0 || age > 120) {
                throw new IllegalArgumentException("Age out of range: " + age);
            }
            return age;
        } catch (NumberFormatException e) {
            throw new IllegalArgumentException("Age is not a whole number: " + text);
        }
    }

    public static void main(String[] args) {
        String patientId = "P0001";
        int age = parseAge("67");
        LocalDate date = LocalDate.parse("2027-01-11");
        int token = 1;
        BigDecimal fee = new BigDecimal("350.00");
        PaymentStatus status = PaymentStatus.PENDING;

        String[] doctors = {"D01-General", "D02-Paediatrics", "D03-Cardiology"};
        LocalTime[][] slots = {
            {LocalTime.of(9, 0), LocalTime.of(9, 15), LocalTime.of(9, 30)},
            {LocalTime.of(10, 0), LocalTime.of(10, 20)},
            {LocalTime.of(11, 0)}
        };
        String[][] bookings = new String[doctors.length][];
        for (int d = 0; d < doctors.length; d++) {
            bookings[d] = new String[slots[d].length]; // null means free
        }
        bookings[0][0] = patientId;

        int[][] waiting = { new int[5], new int[3], new int[2] };
        int[] waitingCount = new int[doctors.length];
        waiting[0][waitingCount[0]++] = token;

        System.out.println(patientId + ", age " + age + ", " + date
                + ", token " + token + ", fee " + fee + ", " + status);
        for (int d = 0; d < doctors.length; d++) {
            System.out.println(doctors[d] + " bookings=" + Arrays.toString(bookings[d])
                    + " waiting=" + Arrays.toString(Arrays.copyOf(waiting[d], waitingCount[d])));
        }
        System.out.println("double: " + (0.1 + 0.2));
        System.out.println("BigDecimal: " + new BigDecimal("0.1").add(new BigDecimal("0.2")));
        try {
            parseAge("abc");
        } catch (IllegalArgumentException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Output:**

```text
P0001, age 67, 2027-01-11, token 1, fee 350.00, PENDING
D01-General bookings=[P0001, null, null] waiting=[1]
D02-Paediatrics bookings=[null, null] waiting=[]
D03-Cardiology bookings=[null] waiting=[]
double: 0.30000000000000004
BigDecimal: 0.3
Age is not a whole number: abc
```
