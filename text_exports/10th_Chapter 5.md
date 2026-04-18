# 10th_Chapter 5

# Pages 1-10

## Page 1
고려대학교
KOREA UNIVERSITY

Operating Systems (10th Ed., by A. Silberschatz)

Chapter 5 CPU Scheduling

Heonchang Yu
Distributed and Cloud Computing Lab.

## Page 2
Contents

- Basic Concepts
- Scheduling Criteria
- Scheduling Algorithms
- Thread Scheduling
- Multiple-Processor Scheduling
- Real-Time CPU Scheduling
- Operating System Examples
- Algorithm Evaluation

## Page 3
Objectives

- Describe various CPU scheduling algorithms.
- Assess CPU scheduling algorithms based on scheduling criteria.
- Explain the issues related to multiprocessor and multicore scheduling.
- Describe various real-time scheduling algorithms.
- Describe the scheduling algorithms used in the Windows, Linux, and Solaris operating systems.
- Apply modeling and simulations to evaluate CPU scheduling algorithms.
- Design a program that implements several different CPU scheduling algorithms.

## Page 4
Basic Concepts

- The objective of multiprogramming is to have some process running at all times, to maximize CPU utilization
- CPU-I/O Burst Cycle - Process execution consists of a cycle of CPU execution and I/O wait (Figure 5.1)
- CPU burst distribution - Figure 5.2
  - A large number of short CPU bursts and a small number of long CPU bursts
  - I/O-bound program has many short CPU bursts
  - CPU-bound program might have a few long CPU bursts

## Page 5
Alternating Sequence of CPU And I/O Bursts

[이미지]
CPU burst와 I/O burst가 번갈아 나타나는 프로세스 실행 흐름도.

## Page 6
Histogram of CPU-burst Times

[이미지]
CPU burst duration에 따른 frequency 분포를 나타낸 히스토그램.

## Page 7
CPU Scheduler

- Selects a process from the processes in memory that are ready to execute and allocates the CPU to that process
- CPU-scheduling decisions may take place when a process:
  - Switches from the running state to the waiting state
  - Switches from the running state to the ready state
  - Switches from the waiting state to the ready state
  - Terminates
- Scheduling under 1 and 4 is nonpreemptive
- All other scheduling is preemptive

## Page 8
Dispatcher

- Dispatcher module gives control of the CPU’s core to the process selected by the CPU scheduler; This function involves:
  - Switching context
  - Switching to user mode
  - Jumping to the proper location in the user program to resume that program
- Dispatch latency - the time it takes for the dispatcher to stop one process and start another running

[이미지]
디스패처가 PCB에 상태를 저장하고 복원한 뒤 다른 프로세스로 전환하는 흐름도.

## Page 9
Scheduling Criteria

- CPU utilization - keep the CPU as busy as possible
- Throughput - the number of processes that are completed per time unit
- Turnaround time - the interval from the time of submission of a process to the time of completion
- Waiting time - the sum of the periods spent waiting in the ready queue
- Response time - the time from the submission of a request until the first response is produced, not the time it takes to output the response
- To maximize CPU utilization and throughput
- To minimize turnaround time, waiting time, and response time

## Page 10
First-Come, First-Served (FCFS) Scheduling

- The process that requests the CPU first is allocated the CPU first.
- Is managed with a FIFO queue

Process    Burst Time

P1         24
P2         3
P3         3

- Suppose that the processes arrive in the order: P1, P2, P3
  - The Gantt Chart for the schedule is:

[이미지]
FCFS 예시의 Gantt chart로, P1이 먼저 실행되고 이어서 P2, P3가 순서대로 실행된다.

  - Waiting time for P1 = 0; P2 = 24; P3 = 27
    - Average waiting time: (0 + 24 + 27)/3 = 17
  - Turnaround time for P1 = 24; P2 = 27; P3 = 30
    - Average turnaround time: (24 + 27 + 30)/3 = 27

# Pages 11-20

## Page 11
FCFS Scheduling (Cont.)

- Suppose that the processes arrive in the order
  P2, P3, P1
- The Gantt chart for the schedule is:

[이미지]
FCFS 스케줄링의 간트 차트로, P2, P3, P1 순서로 CPU가 할당된다.

- Waiting time for P1 = 6; P2 = 0, P3 = 3
  - Average waiting time: (6 + 0 + 3)/3 = 3
- Turnaround time for P1 = 30; P2 = 3, P3 = 6
  - Average turnaround time: (30 + 3 + 6)/3 = 13
- Much better than previous case
- Convoy effect : All the other processes wait for the one big process to get off the CPU.

## Page 12
Shortest-Job-First (SJF) Scheduling

- Associate with each process the length of the process’s next CPU burst.
  - It is assigned to the process that has the smallest next CPU burst
    => shortest-next-CPU-burst algorithm

Process    Burst Time
P1         6
P2         8
P3         7
P4         3

[이미지]
프로세스별 CPU burst 시간 표와 SJF 간트 차트가 함께 제시되어 있다. P4, P1, P3, P2 순서로 실행된다.

- Average waiting time: (3 + 16 + 9 + 0)/4 = 7

## Page 13
Shortest-Job-First (SJF) Scheduling

- Two schemes:
  - nonpreemptive – allow the currently running process to finish its CPU burst
  - preemptive – preempt the currently executing process
    - Shortest-Remaining-Time-First (SRTF)
- SJF is optimal – gives the minimum average waiting time for a given set of processes
- Difficulty : knowing the length of the next CPU request
  - We can use as the length the process time limit that a user specifies when he submits the job
  - We may be able to predict its value.

## Page 14
Determining Length of Next CPU Burst

- The next CPU burst is predicted as an exponential average of the measured length of previous CPU bursts
1. tn : actual length of nth CPU burst
2. τn+1 : predicted value for the next CPU burst
3. α, 0 ≤ α ≤ 1
4. Define : τn+1 = α tn + (1 - α) τn

## Page 15
Examples of Exponential Averaging

- α = 0
  - τn+1 = τn
  - Recent history has no effect
- α = 1
  - τn+1 = tn
  - Only the most recent CPU burst matters
- α = 1/2
  - Recent history and past history are equally weighted
- If we expand the formula for τn+1 by substituting for τn, we get:
  - τn+1 = α tn + (1 - α) α tn-1 + ...
    + (1 - α)^j α tn-j + ...
    + (1 - α)^(n+1) τ0
- Since both α and (1 - α) are less than or equal to 1, each successive term has less weight than its predecessor

## Page 16
Prediction of the Length of the Next CPU Burst

- An exponential average with α = 1/2 and τ0=10

[이미지]
CPU burst 실제값과 예측값의 변화를 보여주는 그래프이다. 지수평균에 따라 예측값이 점진적으로 변한다.

## Page 17
Example of Shortest-remaining-time-first

- Now we add the concepts of varying arrival times and preemption to the analysis

Process    Arrival Time    Burst Time
P1         0              8
P2         1              4
P3         2              9
P4         3              5

- Preemptive SJF Gantt Chart

[이미지]
도착 시간과 burst time을 바탕으로 하는 preemptive SJF 간트 차트가 있다. P1, P2, P4, P1, P3 순서로 보인다.

- Average waiting time = [(10-1)+(1-1)+(17-2)+(5-3)]/4 = 26/4 = 6.5 ms

## Page 18
Example of Non-Preemptive SJF

Process    Arrival Time    Burst Time
P1         0.0            7
P2         2.0            4
P3         4.0            1
P4         5.0            4

- SJF (non-preemptive)

[이미지]
비선점 SJF 간트 차트로, P1이 먼저 실행되고 이어 P3, P2, P4가 실행된다.

- Average waiting time = (0 + 6 + 3 + 7)/4 = 4

## Page 19
Example of Preemptive SJF

Process    Arrival Time    Burst Time
P1         0.0            7
P2         2.0            4
P3         4.0            1
P4         5.0            4

- SJF (preemptive)

[이미지]
선점 SJF 간트 차트로, P1, P2, P3, P2, P4, P1 순서로 실행 구간이 나뉜다.

- Average waiting time = (9 + 1 + 0 + 2)/4 = 3

## Page 20
Round Robin (RR)

- It is similar to FCFS scheduling, but preemption is added to enable the system to switch between processes.
- Each process gets a small unit of CPU time (time quantum), usually 10-100 milliseconds. After this time has elapsed, the process is preempted and added to the end of the ready queue.
- If there are n processes in the ready queue and the time quantum is q, then each process gets 1/n of the CPU time in chunks of at most q time units.
  - Each process must wait no longer than (n-1)q time units until its next time quantum.
- Performance of the RR algorithm
  - If the time quantum is extremely large => FCFS
  - If the time quantum is extremely small => a large number of context switches

# Pages 21-30

## Page 21
Example of RR with Time Quantum = 4

[이미지]
라운드 로빈 RR의 시간 할당 예시와 간트 차트

Process | Burst Time
P1 | 24
P2 | 3
P3 | 3

• The Gantt chart is:

P1 P2 P3 P1 P1 P1 P1 P1
0 4 7 10 14 18 22 26 30

✓ Average waiting time = [(10-4) + 4 + 7]/3 = 17/3 = 5.66
✓ Average turnaround time = (30 + 7 + 10)/3 = 47/3 = 15.67

## Page 22
Example of RR with Time Quantum = 20

[이미지]
라운드 로빈 RR의 시간 할당 예시와 간트 차트

Process | Burst Time
P1 | 53
P2 | 17
P3 | 68
P4 | 24

• The Gantt chart is:

P1 P2 P3 P4 P1 P3 P4 P1 P3 P3
0 20 37 57 77 97 117 121 134 154 162

✓ Average waiting time ?
✓ Average turnaround time ?

## Page 23
Time Quantum and Context Switch Time

[이미지]
시간 할당량과 문맥 교환 시간의 관계를 보여주는 도식

process time = 10
quantum
context switches

12 0
6 1
1 9

We want the time quantum to be large with respect to the context-switch time, otherwise overhead is too high.

## Page 24
Turnaround Time Varies With The Time Quantum

[이미지]
시간 할당량에 따른 평균 반환 시간 변화 그래프와 예시 표

process | time
P1 | 6
P2 | 3
P3 | 1
P4 | 7

The average turnaround time can be improved if most processes finish their next CPU burst in a single time quantum.

## Page 25
Priority Scheduling

• A priority number (integer) is associated with each process
• The CPU is allocated to the process with the highest priority
✓ Equal-priority processes are scheduled in FCFS order.
✓ An SJF algorithm is simply a priority algorithm where the priority (p) is the inverse of the (predicted) next CPU burst. The larger the CPU burst, the lower the priority, and vice versa.
• Priorities can be defined either internally or externally
✓ Internally defined priorities – use some measurable quantity or quantities to compute the priority of a process
❖ Time limits, memory requirements, the number of open files, the ratio of average I/O burst to average CPU burst
✓ External priorities – set by criteria outside the operating system
❖ Importance of the process, the type and amount of funds being paid for computer use, the department sponsoring the work, other political factors

## Page 26
Priority Scheduling

[이미지]
우선순위에 따라 프로세스를 배치한 간트 차트와 평균 대기 시간 계산

Process | Burst Time | Priority
P1 | 10 | 3
P2 | 1 | 1
P3 | 2 | 4
P4 | 1 | 5
P5 | 5 | 2

P2 P5 P1 P3 P4
0 1 6 16 18 19

✓ Average waiting time = (6 + 0 + 16 + 18 + 1)/5 = 41/5 = 8.2

## Page 27
Priority Scheduling

• Preemptive or nonpreemptive
✓ A preemptive priority scheduling algorithm will preempt the CPU if the priority of the newly arrived process is higher than the priority of the currently running process.
• SJF is a priority scheduling where priority is the predicted next CPU burst time
• Problem – Starvation (indefinite blocking)
✓ Can leave some low-priority processes waiting indefinitely
✓ In a heavily loaded computer system, a steady stream of higher-priority processes can prevent a low-priority process from ever getting the CPU.
• Solution – Aging
✓ A technique of gradually increasing the priority of the processes that wait in the system for a long time

## Page 28
Priority Scheduling

[이미지]
같은 우선순위에서는 라운드 로빈을 사용하는 우선순위 스케줄링 예시

Process | Burst Time | Priority
P1 | 4 | 3
P2 | 5 | 2
P3 | 8 | 2
P4 | 7 | 1
P5 | 3 | 3

P4 P2 P3 P2 P3 P2 P3 P1 P5 P1 P5
0 7 9 11 13 15 16 20 22 24 26 27

✓ Using priority scheduling with round-robin for processes with equal priority
✓ Average waiting time = [(20+2) + (7+2+2) + (9+2+1) + 0 + (22+2)]/5
  = (22+11+12+0+24)/5 = 69/5 = 13.8

## Page 29
Multilevel Queue Scheduling

• Depending on how the queues are managed, an O(n) search may be necessary to determine the highest-priority process.
✓ Is often easier to have separate queues for each distinct priority

[이미지]
우선순위별로 분리된 다중 큐 구조도

Figure 5.7 Separate queues for each priority.

## Page 30
Multilevel Queue Scheduling

• A multilevel queue scheduling algorithm can also be used to partition processes into several separate queues based on the process type.
✓ foreground (interactive), background (batch)
• Each queue has its own scheduling algorithm
✓ foreground – RR
✓ background – FCFS
• There must be scheduling among the queues.
✓ Each queue has absolute priority over lower-priority queues.
❖ Serve all from foreground then from background
❖ Possibility of starvation.
✓ Time slice – each queue gets a certain portion of the CPU time, which it can schedule amongst its various processes
❖ Foreground queue – 80% of the CPU time for RR
❖ Background queue – 20% of the CPU time for FCFS

# Pages 31-40

## Page 31
Multilevel Queue Scheduling

highest priority

real-time processes

system processes

interactive processes

batch processes

lowest priority

[이미지]
여러 개의 우선순위 큐를 두고, 실시간 프로세스부터 배치 프로세스까지 우선순위가 다른 다단계 큐 스케줄링 구조를 보여주는 도식.

Figure 5.8 Multilevel queue scheduling.

## Page 32
Multilevel Feedback Queue Scheduling

- When the multilevel queue scheduling algorithm is used, processes are permanently assigned to a queue when they enter the system.
- Allows a process to move between queues
- This form of aging prevents starvation.
  - If a process uses too much CPU time, it will be moved to a lower-priority queue.
  - A process that waits too long in a lower-priority queue may be moved to a higher-priority queue

## Page 33
Example of Multilevel Feedback Queue

- Three queues:
  - Q0 – RR with time quantum 8 milliseconds
  - Q1 – RR with time quantum 16 milliseconds
  - Q2 – FCFS
- Scheduling
  - A new job enters queue Q0 which is served in FCFS. When it gains CPU, job receives 8 milliseconds. If it does not finish in 8 milliseconds, job is moved to queue Q1.
  - At Q1 job is again served in FCFS and receives 16 additional milliseconds. If it still does not complete, it is preempted and moved to queue Q2.

## Page 34
Multilevel Feedback Queue Scheduling

[이미지]
Q0, Q1, Q2의 세 단계 큐가 각각 quantum = 8, quantum = 16, FCFS로 구성되고, 실행이 끝나지 않으면 아래 단계 큐로 이동하는 흐름을 나타내는 도식.

## Page 35
Multilevel Feedback Queue Scheduling

- Multilevel-feedback-queue scheduler is defined by the following parameters:
  - The number of queues
  - The scheduling algorithm for each queue
  - The method used to determine when to upgrade a process
  - The method used to determine when to demote a process
  - The method used to determine which queue a process will enter when that process needs service

## Page 36
Multiple-Processor Scheduling

- CPU scheduling more complex when multiple CPUs are available
- Homogeneous processors within a multiprocessor
- Asymmetric multiprocessing
  - Handled by a single processor - master server
  - Only one processor accesses the system data structures, reducing the need for data sharing
- Symmetric multiprocessing
  - Each processor is self-scheduling
  - Common ready queue or its own private queue

## Page 37
Multiple-Processor Scheduling

- Common ready queue
  - possible race condition on the shared ready queue
  - use locking to protect the common ready queue from this race condition
- Its own private queue
  - workloads of varying sizes
  - balancing algorithms to equalize workloads among all processors

[이미지]
공통 ready queue와 코어별 private queue 구조를 비교하는 그림으로, 작업 분배와 코어별 큐의 차이를 보여준다.

Figure 5.11 Organization of ready queues.

## Page 38
Multiple-Processor Scheduling

- Multicore processor – placing multiple computing cores on the same physical chip
  - Is faster and consume less power than systems in which each CPU has its own physical chip
- Memory stall – When a processor accesses memory, it spends a significant amount of time waiting for the data to become available.
  - The processor can spend up to 50 percent of its time waiting for data to become available from memory

[이미지]
계산 사이에 memory stall cycle이 끼어드는 실행 흐름을 C(compute cycle)과 M(memory stall cycle)로 나눠 보여주는 그림.

Figure 5.12 Memory stall.

## Page 39
Multiple-Processor Scheduling

- Multithreaded processing cores
  - Two or more hardware threads are assigned to each core
  - Figure 5.13
    - Dual-threaded processing core on which the execution of thread 0 and the execution of thread 1 are interleaved

[이미지]
두 개의 하드웨어 스레드가 하나의 코어에서 번갈아 실행되는 멀티스레드 멀티코어 시스템의 시간 흐름을 보여주는 그림.

Figure 5.13 Multithreaded multicore system.

## Page 40
Multiple-Processor Scheduling

- Multithreaded processing cores
  - Figure 5.14
    - Each hardware thread maintains its architectural state, such as instruction pointer and register set, and thus appears as a logical CPU that is available to run a software thread.
    - Chip multithreading (CMT)
    - Four computing cores, with each core containing two hardware threads – eight logical CPUs

[이미지]
프로세서 내부의 여러 코어와 각 코어의 하드웨어 스레드, 그리고 운영체제 관점에서의 논리 CPU 대응을 함께 보여주는 구성도.

Figure 5.14 Chip multithreading.

# Pages 41-50

## Page 41
Multiple-Processor Scheduling

- Intel processors use the term hyper-threading (also known as simultaneous multithreading or SMT)
- Two ways to multithread :
  - Coarse-grained multithreading : a thread executes on a core until a long-latency event such as a memory stall
  - Fine-grained (or interleaved) multithreading : switches between threads at a much finer level of granularity - typically at the boundary of an instruction cycle occurs
- Figure 5.15
  - the resources of the physical core (such as caches and pipelines) must be shared among its hardware threads
  - a processing core can only execute one hardware thread at a time

[이미지]
두 수준의 스케줄링을 보여주는 도식. 소프트웨어 스레드가 하드웨어 스레드와 물리적 코어에 매핑되는 구조를 나타냄.

## Page 42
Multiple-Processor Scheduling

- A, B, C are three threads. 12 cycles of those threads are as follows.
- Fine-grained multithreading
- Coarse-grained multithreading
- Wasting a clock cycle due to stalling

[이미지]
세 스레드 A, B, C의 12개 사이클 실행 예시와 fine-grained, coarse-grained multithreading의 차이를 비교하는 타임라인 그림.

## Page 43
Multiple-Processor Scheduling

- Load balancing attempts to keep the workload evenly distributed across all processors in an SMP system
  - Each processor has its own private ready queue.
- Two approaches to load balancing
  - Push migration
    - A specific task periodically checks the load on each processor
    - Distributes the load by moving (or pushing) threads from overloaded to idle or less-busy processors
  - Pull migration
    - When an idle processor pulls a waiting task from a busy processor

## Page 44
Multiple-Processor Scheduling

- What happens if the thread migrates to another processor
  - The contents of cache memory must be invalidated for the first processor, and the cache for the second processor must be repopulated
  - High cost of invalidating and repopulating caches
- Processor affinity
  - Attempt to keep a thread running on the same processor
  - Soft affinity
    - When an operating system has a policy of attempting to keep a process running on the same processor - but not guaranteeing that it will do so
  - Hard affinity
    - Allowing a process to specify a subset of processors on which it can run
  - Load balancing counteracts the benefits of processor affinity.

## Page 45
Multiple-Processor Scheduling

- Figure 5.16 - NUMA and CPU scheduling
  - An architecture featuring non-uniform memory access (NUMA) where there are two physical processor chips each with their own CPU and local memory
  - A CPU has faster access to its local memory than to memory local to another CPU

[이미지]
두 개의 CPU와 각자의 로컬 메모리 사이에서 fast access와 slow access가 다른 NUMA 구조를 보여주는 그림.

## Page 46
Real-Time CPU Scheduling

- CPU scheduling for real-time OS involves special issues.
  - Soft real-time systems - no guarantee as to when critical real-time process will be scheduled.
  - Hard real-time systems - a task must be serviced by its deadline.
- Event latency - the amount of time that elapses from when an event occurs to when it is serviced

[이미지]
이벤트 발생 시점과 서비스 시점 사이의 지연 시간(event latency)을 시간축으로 표시한 도식.

## Page 47
Real-Time CPU Scheduling

- Two types of latencies affect performance
  - Interrupt latency - time from arrival of interrupt at the CPU to start of routine that services the interrupt
  - Dispatch latency - the amount of time required for the scheduling dispatcher to stop one process and start another

[이미지]
인터럽트가 도착한 뒤 ISR이 시작되기까지의 interrupt latency와 스케줄러 전환 과정을 나타내는 도식.

## Page 48
Real-Time CPU Scheduling (Cont.)

- Conflict phase of dispatch latency:
  1. Preemption of any process running in the kernel
  2. Release by low-priority processes of resources needed by a high-priority process

[이미지]
event부터 response to event까지의 구간에서 interrupt processing, conflicts, dispatch, real-time process execution과 dispatch latency를 구분해 보여주는 도식.

## Page 49
Priority-based Scheduling

- The scheduler for a real-time operating system must support a priority-based algorithm with preemption.
  - But only guarantees soft real-time functionality
- Hard real-time systems must guarantee that real-time tasks will be serviced in accord with their deadline requirements.
- Define certain characteristics of the processes that are to be scheduled: periodic ones require CPU at constant intervals
  - Once a periodic process has acquired the CPU, it has a fixed processing time t, a deadline d by which it must be serviced by the CPU, and a period p.
    - 0 ≤ t ≤ d ≤ p
  - Rate of periodic task is 1/p

## Page 50
Priority-based Scheduling

- Figure 5.20
  - The execution of a periodic process over time

[이미지]
주기 p, 마감시한 d, 실행 시간 t가 각 period1, period2, period3에서 반복되는 periodic process 실행 타임라인 그림.

# Pages 51-60

## Page 51
Rate-Monotonic Scheduling

- The rate-monotonic scheduling algorithm schedules periodic tasks using a static priority policy with preemption.
- Each periodic task is assigned a priority inversely based on its period.
  - The shorter the period, the higher the priority
  - The longer the period, the lower the priority
- The periods of two processes P1 and P2 are 50 and 100, that is p1=50 and p2=100. The processing times are t1=20 for P1 and t2=35 for P2.
  - Whether it is possible to schedule these tasks so that each meets its deadlines.
  - If we measure the CPU utilization of a process Pi as the ratio of its burst to its period - t_i / p_i - the CPU utilization of P1 is 20/50=0.40 and that of P2 is 35/100=0.35, for a total CPU utilization of 75%.
  - Therefore, it seems we can schedule these tasks in such a way that both meet their deadlines and still leave the CPU with available cycles.

## Page 52
Rate-Monotonic Scheduling

- Suppose we assign P2 a higher priority than P1.
  - P2 starts execution first and completes at time 35. At this point, P1 starts; it completes its CPU burst at time 55.
  - However, the first deadline for P1 was at time 50, so the scheduler has caused P1 to miss its deadline.

[이미지]
P2가 P1보다 높은 우선순위를 가질 때의 작업 스케줄링 타임라인 그림.

## Page 53
Rate-Monotonic Scheduling

- Suppose we use rate-monotonic scheduling, in which we assign P1 a higher priority than P2 because the period of P1 is shorter than that of P2.
  - P1 starts first and completes its CPU burst at time 20.
  - At time 50, P2 is preempted by P1, although it still has 5ms remaining in its CPU burst. P2 completes its CPU burst at time 75

[이미지]
rate-monotonic scheduling에서 P1과 P2가 번갈아 실행되고 선점되는 타임라인 그림.

## Page 54
Missing Deadlines with Rate-Monotonic Scheduling

- Assume that process P1 has a period of p1=50 and a CPU burst of t1=25. For P2, the corresponding values are p2=80 and t2=35.
  - Assign process P1 a higher priority
  - P1 runs until it completes its CPU burst at time 25. P2 begins running and runs until time 50, when it is preempted by P1.
  - P2 finishes its burst at time 85, after the deadline for completion of its CPU burst at time 80.

[이미지]
rate-monotonic scheduling에서 P2가 마감 기한을 놓치는 실행 구간 타임라인 그림.

## Page 55
Rate-Monotonic Scheduling

- Rate-Monotonic scheduling has a limitation.
  - CPU utilization is bounded, and it is not always possible to maximize CPU resources fully.
  - The worst-case CPU utilization for scheduling N processes
    - N(2^(1/N) - 1)
    - With one process in the system, CPU utilization is 100 percent, but it falls to approximately 69 percent as the number of processes approaches infinity.
    - With two processes, CPU utilization is bounded at about 83 percent.

## Page 56
Earliest Deadline First Scheduling (EDF)

- Priorities are assigned according to deadlines:
  - the earlier the deadline, the higher the priority;
  - the later the deadline, the lower the priority
- P1 has values of p1=50 and t1=25 and P2 has values of p2=80 and t2=35.
  - Process P1 has the earliest deadline, so its initial priority is higher than that of process P2.
  - Whereas rate-monotonic scheduling allows P1 to preempt P2 at the beginning of its next period at time 50, EDF scheduling allows process P2 to continue running.

[이미지]
EDF 스케줄링의 우선순위와 실행 흐름을 보여주는 타임라인 그림.

## Page 57
Operating System Examples - Linux

- Linux scheduling
  - In release 2.6.23 of the kernel, Completely Fair Scheduler (CFS) became the default Linux scheduling algorithm.
  - To decide which task to run next, the scheduler selects the highest-priority task belonging to the highest-priority scheduling class.
  - Standard Linux kernels implement two scheduling classes: (1) a default scheduling class using the CFS scheduling algorithm and (2) a real-time scheduling class.
  - Rather than using strict rules that associate a relative priority value with the length of a time quantum, the CFS scheduler assigns a proportion of CPU processing time to each task.
  - This proportion is calculated based on the nice value assigned to each task. Nice values range from -20 to +19, where a numerically lower nice value indicates a higher relative priority.
  - CFS doesn't use discrete values of time slices and instead identifies a targeted latency, which is an interval of time during which every runnable task should run at least once.

## Page 58
Operating System Examples - Linux

- Linux scheduling
  - The CFS scheduler doesn't directly assign priorities. Rather, it records how long each task has run by maintaining the virtual run time of each task using the per-task variable vruntime.
  - The virtual run time is associated with a decay factor based on the priority of a task: lower-priority tasks have higher rates of decay than higher-priority tasks.
  - For tasks at normal priority (nice values of 0), virtual run time is identical to actual physical run time.
    - If a task with default priority runs for 200ms, its vruntime will be 200ms. If a lower-priority task runs for 200ms, its vruntime will be higher than 200ms. Similarly, if a higher-priority task runs for 200ms, its vruntime will be less than 200ms.
  - To decide which task to run next, the scheduler simply selects the task that has the smallest vruntime value. In addition, a higher-priority task that becomes available to run can preempt a lower-priority task.

## Page 59
Operating System Examples - Linux

- CFS Performance
  - The Linux CFS scheduler provides an efficient algorithm for selecting which task to run next. Rather than using a standard queue data structure, each runnable task is placed in a red-black tree - a balanced binary search tree whose key is based on the value of vruntime.
  - When a task becomes runnable, it is added to the tree. If a task on the tree is not runnable ([Ex] if it is blocked while waiting for I/O), it is removed.
  - According to the properties of a binary search tree, the leftmost node has the smallest key value, which for the sake of the CFS scheduler means that it is the task with the highest priority.
  - Because the red-black tree is balanced, navigating it to discover the leftmost node will require O(log N) operations.

## Page 60
Operating System Examples - Linux

- CFS Performance
  - Tasks that have been given less processing time (smaller values of vruntime) are toward the left side of the tree, and tasks that have been given more processing time are on the right side.

[이미지]
vruntime 값이 작은 작업이 왼쪽에 배치되는 레드-블랙 트리 구조 그림.

# Pages 61-68

## Page 61
Operating System Examples - Linux

- Linux scheduling
  - Linux uses two separate priority ranges: Real-time tasks are assigned static priorities within the range of 0 to 99, and normal tasks are assigned priorities from 100 to 139.
    - Lower values indicate higher priorities.

[이미지]
Linux 시스템의 스케줄링 우선순위 범위를 보여주는 도표. real-time과 normal 구간이 나뉘어 있고, 낮은 값이 더 높은 우선순위를 의미한다.

Figure 5.26 Scheduling priorities on a Linux system.

## Page 62
Operating System Examples - Windows

- Windows scheduling
  - A priority-based, preemptive scheduling algorithm
    - the following six priority classes to which a process can belong
    - The values for relative priorities
  - By default, the base priority is the value of the NORMAL relative priority for that class.

[이미지]
Windows의 6개 우선순위 클래스와 상대 우선순위 값을 나타낸 표. real-time부터 idle priority까지 클래스별 값이 정리되어 있다.

## Page 63
Operating System Examples - Solaris

- The default scheduling class for a process is time sharing
- The inverse relationship between priorities and time quanta:
  - The lowest priority (0) has the highest time quantum (200ms)
  - The highest priority (59) has the lowest time quantum (20ms)
- Interactive processes have a higher priority
- CPU-bound processes have a lower priority

[이미지]
Solaris의 priority에 따른 time quantum, time quantum expired, return from sleep 값을 보여주는 표. 우선순위가 높아질수록 time quantum이 줄어든다.

## Page 64
Operating System Examples - Solaris

- Each thread belongs to one of six classes.
- Threads in the real-time class are given the highest priority.
- the scheduler converts the class-specific priorities into global priorities and selects the thread with the highest global priority to run.
- The selected thread runs on the CPU until it (1) blocks, (2) uses its time slice, or (3) is preempted by a higher-priority thread.

[이미지]
Solaris 스레드 클래스의 global priority와 scheduling order를 나타내는 세로형 도표. interactive, timeshare, fixed priority, fair share, system, realtime, interrupt threads가 순서대로 배치되어 있다.

## Page 65
Algorithm Evaluation

- Defining the criteria to be used in selecting an algorithm
  - Maximizing CPU utilization
  - Maximizing throughput
- Deterministic modeling
  - One type of analytic evaluation
  - takes a particular predetermined workload and defines the performance of each algorithm for that workload
  - Example

[이미지]
Process와 Burst Time을 보여주는 예시 표. P1은 10, P2는 29, P3는 3, P4는 7, P5는 12로 표시되어 있다.

## Page 66
Algorithm Evaluation

- FCFS algorithm

[이미지]
FCFS 실행 순서를 나타내는 간트 차트. P1, P2, P3, P4, P5가 순서대로 실행된다.

Average waiting time = (0 + 10 + 39 + 42 + 49) / 5 = 28

- SJF algorithm

[이미지]
SJF 실행 순서를 나타내는 간트 차트. P3, P4, P1, P5, P2 순으로 실행된다.

Average waiting time = (10 + 32 + 0 + 3 + 20) / 5 = 13

- RR algorithm

[이미지]
RR 실행 순서를 나타내는 간트 차트. 시간 할당량에 따라 P1, P2, P3, P4, P5, P2, P5, P2 순으로 분할 실행된다.

Average waiting time = (0 + 32 + 20 + 23 + 40) / 5 = 23

## Page 67
Algorithm Evaluation

- Queueing models
  - There is no static set of processes (or times) to use for deterministic modeling
    - What can be determined is the distribution of CPU and I/O bursts. These distributions can be measured and then approximated or estimated. => mathematical formula
  - Queueing-network analysis
    - Let n be the average queue length, let W be the average waiting time in the queue, and let λ be the average arrival rate for new processes in the queue
      - n = λ x W
- Simulation
  - Involves programming a model of the computer system
- Implementation
  - The only completely accurate way

## Page 68
Evaluation of CPU schedulers by simulation

[이미지]
실제 프로세스 실행에서 얻은 trace tape를 FCFS, SJF, RR(q=14) 시뮬레이션에 각각 적용하고, 각 경우의 성능 통계를 비교하는 흐름도.
