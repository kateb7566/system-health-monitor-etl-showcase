# System Health Monitor

**Prototype** · Public project overview

A Python monitoring prototype for following CPU, memory, disk and network readings from collection to storage.

## Design question

A machine can be idle and still be reporting correctly. The design needs to preserve a zero reading while distinguishing it from a missing sample.

## Intended workflow

This diagram describes the target behavior. Some stages still need implementation or verification.

```mermaid
flowchart TD
    A["Collect sample"] --> B
    B["Validate fields"] --> C
    C["Store reading"] --> D
    D["Present history"]
```

## Proposed demonstration

Compare an idle sample with a missing reading. Verify that only the valid sample appears in history.

This showcase contains documentation only.
