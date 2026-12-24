# SystemVerilog Simulation Scheduler — Learning Notes

## Lesson 1: Blocking vs. Nonblocking Assignments

### Simulation Time Slot — Execution Order

> `Preponed`

Sample stable values.

> `Active`

Blocking assignments; evaluate RHS of NBAs.

Continuous assignments.

`$display` statements.

Evaluate inputs / update outputs of primitives.

> `Inactive`

`#0` blocking assignments.

> `NBA (Nonblocking Assignment)`

Nonblocking assignments.

> `Observed`

Evaluate assertions.

> `Reactive`

Execute testbench program block statements.

> `Postponed`

`$monitor`, `$strobe`.

## Flow

`Preponed → Active → Inactive → NBA → Observed → Reactive → Postponed → Next Time Slot`

Note: The scheduler may iterate through earlier regions within the same time slot when new events are triggered. This is a simplified representation of the main SystemVerilog scheduling regions.

### 1. The core idea

SystemVerilog does not necessarily update every variable at the same instant. Procedural statements execute in a defined order within a process, while nonblocking assignments schedule their left-hand-side updates for the NBA (Nonblocking Assignment) region.

| Construct | Meaning | When the value changes |
| :--- | :--- | :--- |
| `=` (blocking assignment) | Evaluate the RHS and assign it to the LHS | Immediately when the statement executes |
| `<=` (nonblocking assignment) | Evaluate the RHS now, schedule the LHS update | Later, in the NBA region |
| `$display` | Print values when the statement executes | At the point `$display` is reached |
| `$strobe` | Print values at the end of the current simulation time slot | After scheduled updates in that time slot have settled |

### 2. Step-by-step example

```systemverilog
module tb;
    logic a, b, c;

    initial begin
        a = 0;
        b = 0;
        c = 0;

        a = 1;
        b = a;
        c <= b;

        $display("a=%0b b=%0b c=%0b", a, b, c);
        $strobe("a=%0b b=%0b c=%0b", a, b, c);
    end
endmodule
```

### 3. Execution trace

| Step | Statement / action | `a` | `b` | `c` | Explanation |
| ---: | :--- | ---: | ---: | ---: | :--- |
| 1 | `a = 0;` | 0 | X | X | Blocking assignment updates immediately |
| 2 | `b = 0;` | 0 | 0 | X | Blocking assignment updates immediately |
| 3 | `c = 0;` | 0 | 0 | 0 | Blocking assignment updates immediately |
| 4 | `a = 1;` | 1 | 0 | 0 | `a` changes immediately |
| 5 | `b = a;` | 1 | 1 | 0 | Reads the current value of `a` (1) |
| 6 | `c <= b;` | 1 | 1 | 0 | RHS `b` (1) is sampled; update of `c` is scheduled for NBA |
| 7 | `$display(...)` | 1 | 1 | 0 | Prints before the NBA update |
| 8 | NBA update | 1 | 1 | 1 | Scheduled update makes `c` become 1 |
| 9 | `$strobe(...)` output | 1 | 1 | 1 | Prints at the end of the time slot |

Expected output:

```text
a=1 b=1 c=0
a=1 b=1 c=1
```

### 4. The scheduler regions involved

For this example, the most important sequence is:

| Region | What happens here | Relevance to the example |
| :--- | :--- | :--- |
| Active | Ordinary module procedural code executes; blocking assignments update immediately; RHS of nonblocking assignments is evaluated | `a = 1`, `b = a`, `c <= b`, and `$display` execute here |
| NBA | Scheduled nonblocking-assignment LHS updates are applied | `c` becomes 1 |
| Postponed | End-of-time-slot observation tasks such as `$strobe` report settled values | `$strobe` reports `c = 1` |

### 5. Quiz

Given:

```systemverilog
logic x;

initial begin
    x = 0;
    x <= 1;
    $display("display: x=%0b", x);
    $strobe("strobe : x=%0b", x);
end
```

**Question:** What will each task print?

Correct answer:

| Task | Output | Why |
| :--- | :--- | :--- |
| `$display` | `display: x=0` | The NBA update has not happened when `$display` executes |
| `$strobe` | `strobe : x=1` | `$strobe` reports the value at the end of the time slot |

## Lesson 2: Why clocked `always` blocks can see old values

Consider:

```systemverilog
always @(posedge clk)
    q <= d;

always @(posedge clk)
    $display("q=%0b", q);
```

Both processes wake up on the same rising edge. Their Active-region execution order is not guaranteed. The display can observe the old value of `q`, because the nonblocking update to `q` happens later in the NBA region.

| Concept | Key point |
| :--- | :--- |
| Clock edge | Triggers both `always` blocks |
| Active region | Both blocks execute; order between independent processes is not guaranteed |
| NBA region | The scheduled update to `q` occurs |
| Race condition | The result depends on the ordering of simultaneous procedural activity or on when a value is sampled |

For reliable testbench sampling, use an appropriate clocking block or sample after the design's updates have settled. `$strobe` can help inspect end-of-time-slot values, but it is not a universal replacement for proper testbench synchronization.

## Quick revision sheet

| Remember this | Short explanation |
| :--- | :--- |
| `=` | Immediate procedural update |
| `<=` | RHS now, LHS update in NBA |
| `$display` | Prints when executed |
| `$strobe` | Prints at the end of the time slot |
| Active region | Ordinary procedural execution |
| NBA region | Applies nonblocking assignment updates |
| Independent `always` blocks | Their execution order within a region is not generally guaranteed |
| Race condition | Multiple processes interact in an order-sensitive way |
