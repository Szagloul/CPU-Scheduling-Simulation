# CPU Scheduling Simulation

A C# simulation of CPU scheduling algorithms developed for an Operating Systems course. The project models process execution, I/O requests, preemption, and ready queue management while collecting performance metrics such as waiting time and turnaround time.

## Features

- First-Come First-Served (FCFS) Scheduling
- Round Robin Scheduling with configurable time quantum
- Priority Scheduling
- Process arrival times
- I/O request support
- Preemptive scheduling
- Waiting time calculation
- Turnaround time calculation
- Ready queue time tracking
- Gantt chart generation
- Automated test suite

## Scheduling Algorithms

### First-Come First-Served (FCFS)

Processes are executed in order of arrival. The earliest arriving process is selected first.

### Round Robin (RR)

Processes are assigned a fixed time quantum. When a process exhausts its quantum, it is returned to the ready queue and another process is scheduled.

### Priority Scheduling

Processes are selected according to priority level. Lower priority values represent higher scheduling priority. The scheduler supports preemption when a higher-priority process becomes available.

## Process Model

Each process includes:

- Process ID (PID)
- Arrival Time
- CPU Burst Time
- Priority
- I/O Request Time
- I/O Duration

Example:

```csharp
new Process(1, 0, 10, 1, 2, 3)
```

Meaning:

- PID = 1
- Arrival Time = 0
- Burst Time = 10
- Priority = 1
- I/O Request after 2 CPU ticks
- I/O Duration = 3 ticks

## Output Metrics

The simulator calculates:

- Completion Time
- Turnaround Time
- Waiting Time
- Ready Queue Time
- Total I/O Time

The simulator also generates a Gantt Chart showing CPU execution over time.

## Example Output

```text
PID   Arrival  Burst  Priority  IOStart  IOLength  Completion  Turnaround  Waiting
1     0        10     1         2        3         13          13          3
2     2        6      2         1        2         18          16          10
3     4        8      1         3        1         26          22          14

Average Turnaround Time: 17.00
Average Waiting Time:    9.00
```

## Testing

The project includes automated tests that verify:

- Completion time calculations
- Waiting time calculations
- Turnaround time calculations
- I/O operation handling
- Ready queue time tracking
- Instructor-provided scheduling examples

## Technologies Used

- C#
- .NET
- Object-Oriented Programming
- Git / GitHub

## Learning Outcomes

This project demonstrates key operating system concepts including:

- CPU scheduling
- Preemptive execution
- Process state transitions
- Ready queue management
- I/O scheduling
- Performance evaluation metrics

## Authors

- Saif Zagloul
- Dontay Brooks
