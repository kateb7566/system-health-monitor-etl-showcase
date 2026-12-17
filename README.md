# System Health Monitor

**Prototype** · Public project overview

A Python monitoring prototype for following CPU, memory, disk and network readings from collection to storage.

## What does a flat line mean?

An operator sees CPU usage drop to zero for two minutes. The machine could be idle, the collector could have stopped, or the database could be unavailable. Drawing the same line for all three conditions would hide the failure the monitor is meant to reveal.

The design below follows one measurement through the system. The examples specify expected behavior for the prototype. They are synthetic, and end-to-end verification is still pending.

## Proposed architecture

```mermaid
flowchart TD
    A["Collect a timestamped sample"] --> B{"Value present and in range?"}
    B -->|"Yes, including zero"| C["Normalize units and sample time"]
    B -->|"No"| D["Record rejection reason"]
    C --> E{"Storage commit succeeded?"}
    E -->|"Yes"| F["Update recorded history"]
    E -->|"No"| G["Report write failure"]
    F --> H["Compare sample age with expected interval"]
    H --> I["Display value and freshness"]
```

A missing sample never reaches the validator. A separate freshness check must run even when the collector sends nothing. Otherwise a frozen dashboard can keep displaying its last successful reading indefinitely.

## Four minutes on one host

Assume one observation per minute. The table shows the intended result once each reporting window closes.

| Time | CPU input | Expected history | Operator sees |
| --- | --- | --- | --- |
| 09:00 | 24% | Save 24 | Normal activity |
| 09:01 | 0% | Save 0 | Idle machine |
| 09:02 | No sample | Leave a gap | Missing observation |
| 09:03 | 118% on a normalized 0–100 scale | Reject the value | Invalid observation |

The average of the two valid observations is **12%**. Filling both gaps with zero would produce **6%**. Reporting 12% without the sample count would also hide a problem. The display should show **2 of 4 valid observations** alongside the average.

## Decisions that affect the data

- **Keep observation time and arrival time separate.** A delayed reading belongs to the minute it describes. Its arrival time helps diagnose lag.
- **Validate metrics independently.** Missing disk data need not erase a valid CPU reading. Each metric needs its own coverage count, which makes aggregation more involved.
- **Distinguish live readings from saved history.** A live view can show a recently collected sample before storage completes if the UI labels it as provisional. Historical queries should use committed data only.

## How I would verify the pipeline

1. Feed the four synthetic windows above through the collector boundary. Read history through a separate database session and check the two values, timestamps and coverage count.
2. Interrupt storage after validation. Check that the failed sample never appears as a saved value and that the operator can distinguish a failed write from an idle host.
3. Deliver the same sample twice. Verify that retries leave the average and observation count unchanged.
4. Stop the collector while the display remains open. Verify that freshness changes without waiting for another message.

The first milestone is a short, reproducible trace from input to chart. Throughput measurements become useful once the chart can explain its gaps.

---

[More projects by Fateh Lebbier](https://github.com/kateb7566) · Documentation only
