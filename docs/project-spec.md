# Project Specification

## Objective

Create a Java-based CPU scheduling simulator for academic use in an Operating Systems course.

## Functional Requirements

The application should:

1. Accept process details from the user.
2. Allow selecting one of the supported scheduling algorithms.
3. Simulate scheduling step by step.
4. Produce process-level and average metrics.
5. Display Gantt chart style execution information.

## Process Attributes

Each process should support at least:

- `processId`
- `arrivalTime`
- `burstTime`
- `priority`

Additional runtime state may include:

- `remainingTime`
- `completionTime`
- `waitingTime`
- `turnaroundTime`
- `responseTime`
- `startTime`

## Scheduling Rules

### FCFS

- Run processes in order of arrival.
- If arrival times tie, preserve input order.

### SJF

- Select the available process with the smallest burst time.
- Non-preemptive.

### SRTF

- Select the available process with the smallest remaining time.
- Preemptive.

### Round Robin

- Use a fixed time quantum.
- Requeue unfinished processes.

### Priority Non-Preemptive

- Select the available process with the highest priority.
- Define clearly whether a smaller number means higher priority.

### Priority Preemptive

- Allow a newly arrived higher-priority process to preempt the current one.

## Metrics

The simulator should calculate:

- Waiting Time = Turnaround Time - Burst Time
- Turnaround Time = Completion Time - Arrival Time
- Response Time = First Start Time - Arrival Time

Average values should be shown for all processes.

## Non-Functional Expectations

- Clear console interaction
- Small, readable classes
- Consistent naming
- Basic validation for invalid user input
