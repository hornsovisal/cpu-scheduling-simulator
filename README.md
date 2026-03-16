# CPU Scheduling Simulator

This repository is a project skeleton for an Operating Systems final project. It is intentionally documentation-first and does not contain a working implementation yet.

The goal is to build a Java console application that simulates common CPU scheduling algorithms and reports execution order, waiting time, turnaround time, and response time.

## Project Status

- Source tree prepared
- Documentation prepared
- Implementation not started

## Target Features

- Read a set of processes from user input
- Simulate each selected scheduling algorithm
- Print execution results and Gantt chart data
- Compute average waiting, turnaround, and response times

## Algorithms To Implement

- FCFS
- SJF
- SRTF
- Round Robin
- Priority Non-Preemptive
- Priority Preemptive

## Suggested Input Per Process

- Process ID
- Arrival Time
- Burst Time
- Priority

Round Robin also requires:

- Time Quantum

## Expected Output

- Execution order
- Gantt chart timeline
- Completion time per process
- Waiting time per process
- Turnaround time per process
- Response time per process
- Average metrics

## Repository Structure

```text
cpu-scheduling-simulator/
  bin/
  docs/
  src/
    Main.java
    algorithms/
      FCFS.java
      PriorityNonPreemptive.java
      PriorityPreemptive.java
      RoundRobin.java
      SJF.java
      SRTF.java
    models/
      GanttEntry.java
      Process.java
      ScheduleResult.java
    utils/
      InputHandler.java
      MetricsCalculator.java
```

## Recommended Development Plan

1. Implement the model classes.
2. Implement metric calculations.
3. Implement one scheduling algorithm at a time.
4. Build the console input/output flow in `Main.java`.
5. Test with sample process sets.

## Build Goal

The final application should compile with standard Java tools such as:

```bash
javac -d bin src/Main.java src/algorithms/*.java src/models/*.java src/utils/*.java
java -cp bin Main
```

## Notes For Contributors

- Keep the code modular so each algorithm can be tested separately.
- Reuse shared metric logic in utility classes.
- Keep console input validation simple and predictable.

See the documentation in `docs/` for implementation details.
