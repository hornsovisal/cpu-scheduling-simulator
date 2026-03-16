# Algorithm Notes

## Tie-Breaking Recommendation

When two processes are equal under the primary scheduling rule, use this order:

1. Earlier arrival time
2. Higher priority if relevant
3. Lower process ID or original input order

This keeps results deterministic.

## Idle CPU Handling

If no process has arrived yet, advance time to the next arrival and record CPU idle time in the Gantt chart if desired.

## Gantt Chart Representation

One simple option is to store entries with:

- process label
- start time
- end time

Example:

```text
P1 [0-3]
P2 [3-5]
P1 [5-7]
```

## Round Robin Notes

- Only processes that have arrived should enter the ready queue.
- After a time slice, if the process still has remaining time, place it at the end of the queue.

## Preemptive Algorithm Notes

- Track `remainingTime` carefully.
- Set `responseTime` only once, at first execution.
- Merge adjacent Gantt entries if the same process continues without interruption.
