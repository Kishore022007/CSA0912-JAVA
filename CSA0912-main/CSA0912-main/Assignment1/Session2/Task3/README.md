# Q3: Decision and Iteration Logic

## (a) Allocate the Next Available Slot

```text
ALGORITHM AllocateSlot(booked, clash, from, patientId)
INPUT:  booked[0..n-1]  patient ID per slot, NULL if free
        clash[0..n-1]   TRUE if the patient is busy at that time
        from            index of the requested slot
        patientId       patient to be booked
OUTPUT: allocated slot index, or -1
BEGIN
    IF from < 0 OR from >= n THEN
        RETURN -1
    END IF
    FOR s ← from TO n-1 DO
        IF booked[s] ≠ NULL OR clash[s] THEN
            CONTINUE
        END IF
        booked[s] ← patientId
        RETURN s
    END FOR
    RETURN -1
END
```

If -1 is returned for a full schedule, reception offers another doctor, another day or the walk-in queue.

## (b) Select the Next Patient

```text
ALGORITHM SelectNext(queue)
INPUT:  queue[0..n-1] in token order
OUTPUT: index of the next patient, or -1
BEGIN
    best ← -1
    bestRank ← 99
    FOR i ← 0 TO n-1 DO
        IF NOT queue[i].waiting THEN
            CONTINUE
        END IF
        SWITCH queue[i].type
            CASE EMERGENCY:
                rank ← 1
            CASE APPOINTMENT:
                IF queue[i].senior THEN rank ← 2
                ELSE IF queue[i].due THEN rank ← 3
                ELSE rank ← 5
                END IF
            DEFAULT:
                IF queue[i].senior THEN rank ← 2
                ELSE rank ← 4
                END IF
        END SWITCH
        IF rank < bestRank THEN
            best ← i
            bestRank ← rank
        END IF
        IF rank = 1 THEN
            BREAK
        END IF
    END FOR
    IF best ≠ -1 THEN
        queue[best].waiting ← FALSE
    END IF
    RETURN best
END
```

## Boundary Cases and Termination

| Case | Result |
|---|---|
| Invalid slot index | -1 |
| All slots booked or clashing | -1 |
| Empty queue or everyone served | -1 |
| Two patients with the same rank | Earlier token, because only a lower rank replaces `best` |
| Appointment patient arrives early (not senior) | Served after due appointments and walk-ins |

Both loops move forward through a finite array, so they always terminate.

## Control Statements

- `if–else` tests ranges and true/false conditions.
- `switch` chooses the rank from the patient type.
- `continue` skips an unavailable slot or a served patient.
- `break` stops at the first emergency, as no rank is better.
- `return` ends the method and gives back the result.

## Test Program: `QueueLogicDemo.java`

```java
public class QueueLogicDemo {
    static int allocateSlot(String[] booked, boolean[] clash, int from, String patientId) {
        if (from < 0 || from >= booked.length) return -1;
        for (int s = from; s < booked.length; s++) {
            if (booked[s] != null || clash[s]) continue;
            booked[s] = patientId;
            return s;
        }
        return -1;
    }

    static int selectNext(String[] type, boolean[] senior, boolean[] due, boolean[] waiting) {
        int best = -1, bestRank = 99;
        for (int i = 0; i < type.length; i++) {
            if (!waiting[i]) continue;
            int rank;
            switch (type[i]) {
                case "EMERGENCY": rank = 1; break;
                case "APPOINTMENT": rank = senior[i] ? 2 : (due[i] ? 3 : 5); break;
                default: rank = senior[i] ? 2 : 4;
            }
            if (rank < bestRank) { best = i; bestRank = rank; }
            if (rank == 1) break;
        }
        if (best != -1) waiting[best] = false;
        return best;
    }

    public static void main(String[] args) {
        String[] booked = {"P0001", null, null};
        boolean[] clash = {false, true, false};
        System.out.println("Slot: " + allocateSlot(booked, clash, 0, "P0002"));
        System.out.println("Slot: " + allocateSlot(booked, clash, 0, "P0003"));

        String[] type = {"WALKIN", "APPOINTMENT", "WALKIN", "EMERGENCY"};
        boolean[] senior = {false, false, true, false};
        boolean[] due = {false, true, false, false};
        boolean[] waiting = {true, true, true, true};
        for (int k = 0; k < 5; k++) {
            int i = selectNext(type, senior, due, waiting);
            System.out.println(i == -1 ? "Queue empty" : "Next token: " + (i + 1));
        }
    }
}
```

**Output:**

```text
Slot: 2
Slot: -1
Next token: 4
Next token: 3
Next token: 2
Next token: 1
Queue empty
```
