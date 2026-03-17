# CPU Scheduling Simulator

A Java console-based application developed for the **Operating Systems course** in **Year 2, Term 2** of the **Bachelor of Telecommunications and Networking (Cybersecurity)**.

This project simulates several common **CPU scheduling algorithms** and reports important scheduling metrics such as **waiting time, turnaround time, response time, completion time**, and **execution order**. It also provides **Gantt chart timeline data** to help visualize CPU execution.

---

## Course Information

- **Course:** Operating Systems
- **Program:** Bachelor of Telecommunications and Networking (Cybersecurity)
- **Academic Level:** Year 2, Term 2

---

## Contributors

- **Horn Sovisal**
- **Kuyseng Marakat**
- **Kue Chanchessika**

---

## Project Overview

The purpose of this project is to help students understand how different CPU scheduling strategies work in practice by simulating process execution in a modular Java application.

The simulator allows users to:

- Enter a list of processes manually
- Select a scheduling algorithm
- Simulate CPU execution
- Display execution order
- Generate Gantt chart timeline data
- Compute scheduling metrics for each process
- Compute average performance metrics for the selected algorithm

---

## Features

- Java console application
- Modular implementation for each scheduling algorithm
- Supports both preemptive and non-preemptive scheduling
- Simple and predictable user input flow
- Reusable metric calculation logic
- Easy-to-test project structure

---

## Scheduling Algorithms Implemented

The simulator is designed to support the following CPU scheduling algorithms:

1. **First Come First Served (FCFS)**
2. **Shortest Job First (SJF)**
3. **Shortest Remaining Time First (SRTF)**
4. **Round Robin (RR)**
5. **Priority Scheduling – Non-Preemptive**
6. **Priority Scheduling – Preemptive**

---

## Input Requirements

For each process, the user is expected to provide:

- **Process ID**
- **Arrival Time**
- **Burst Time**
- **Priority**

For **Round Robin**, the user must also provide:

- **Time Quantum**

---

## Expected Output

For each simulation, the application should display:

- Execution order of processes
- Gantt chart timeline
- Completion time for each process
- Waiting time for each process
- Turnaround time for each process
- Response time for each process
- Average waiting time
- Average turnaround time
- Average response time

---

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
````

---

## Development Status

### Current Status

* Source tree prepared
* Documentation prepared
* Implementation not started

### Recommended Development Plan

1. Implement the model classes
2. Implement shared metric calculations
3. Implement one scheduling algorithm at a time
4. Build the console input/output flow in `Main.java`
5. Test using sample process sets

---

## Compilation and Execution

Compile the project using standard Java tools:

```bash
javac -d bin src/Main.java src/algorithms/*.java src/models/*.java src/utils/*.java
```

Run the program with:

```bash
java -cp bin Main
```

---

## Design Notes

* Keep each scheduling algorithm in a separate class
* Reuse common metric calculations through utility methods
* Keep the code modular for easier testing and maintenance
* Keep input validation simple and consistent
* Use clear console output formatting for readability

---

## Learning Objectives

This project helps students:

* Understand the behavior of CPU scheduling algorithms
* Compare algorithm performance using scheduling metrics
* Practice Java class design and modular programming
* Apply operating systems concepts in a practical simulation

---

## Future Improvements

Possible future enhancements include:

* Menu-based algorithm selection
* Automatic test case loading from file
* Better formatted Gantt chart output
* Performance comparison between algorithms
* GUI version of the simulator

---

## Documentation

Additional implementation details, examples, and notes can be placed inside the `docs/` directory.

---

## License

This project is developed for academic purposes as part of an Operating Systems course assignment.
