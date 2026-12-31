# Q5: Static Members and Object Life Cycle

## Static and Instance Choices

| Member | Choice | Reason |
|---|---|---|
| `branchCount` | static | Describes all branches together |
| `getBranchCount()` | static method | Needs no particular object |
| `lastToken` | instance | Each branch needs its own sequence |
| `code` | instance | Differs for each branch |

## Why a Static Token Sequence Is Limited

- Branches in one program share the counter, so each sees gaps (A gets 1, B gets 2).
- Branches running in separate JVMs each have their own counter, so the same number can be issued twice.
- The value is lost on restart.
- It does not reset daily unless coded to do so.
- `++` is not thread-safe without `synchronized`.

A per-branch counter fixes the sharing problem. The branch code and date make each token identifiable. A real system would also store the counter in a database.

## References and Life Cycle

- `new` creates an object on the heap; a variable holds a reference to it.
- Copying a reference does not copy the object.
- Setting one reference to `null` does not affect other references.
- An object becomes eligible for garbage collection when it is no longer reachable. The JVM decides when to collect it, and `System.gc()` is only a request.

## `StaticDemo.java`

```java
public class StaticDemo {
    public static void main(String[] args) {
        System.out.println("Shared: A=" + SharedToken.next() + ", B=" + SharedToken.next());
        Branch a = new Branch("A");
        Branch b = new Branch("B");
        System.out.println(a.issueToken() + ", " + b.issueToken() + ", " + a.issueToken());
        System.out.println("Branches created: " + Branch.getBranchCount());
        Branch alias = a;
        a = null;
        System.out.println("Still reachable: " + alias.issueToken());
        alias = null; // the first Branch object is now eligible for garbage collection
    }
}

class SharedToken {
    private static int last = 0;
    static synchronized int next() { return ++last; }
}

class Branch {
    private static int branchCount = 0;
    private final String code;
    private int lastToken = 0;

    Branch(String code) {
        this.code = code;
        branchCount++;
    }

    synchronized String issueToken() { return code + "-" + (++lastToken); }
    static int getBranchCount() { return branchCount; }
}
```

**Output:**

```text
Shared: A=1, B=2
A-1, B-1, A-2
Branches created: 2
Still reachable: A-3
```
