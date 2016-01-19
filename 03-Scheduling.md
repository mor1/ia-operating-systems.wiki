# Scheduling

+ Scheduling Queues
+ Criteria
    + Utilisation
    + Throughput
    + Turnaround time
    + Waiting time
    + Response time
+ CPU Scheduling
    + Non-preemptive vs Preemptive
    + Idling
+ Algorithms
    + FCFS
    + SJF
    + SRTF
    + Predicting burst length
    + RR
    + Static Priority
    + Dynamic Priority

# Scheduling Queues

<p class="stretch center">
  <img src="scheduling-queues.png" />
</p>

+ __Job Queue__: batch processes awaiting admission.
+ __Ready Queue__: set of all processes residing in main memory, ready and
  waiting to execute.
+ __Wait Queue(s)__: set of processes waiting for an I/O device (or for other
  processes)

+ Long-term & short-term schedulers:
    + Job scheduler selects which processes should be brought into the ready
      queue.
    + CPU scheduler selects which process should be executed next and allocates
      CPU.


----

# Scheduling Criteria

Typically one expects to have more than one option -- more than one process is
_Runnable_.

On what basis should the CPU scheduler make its decision?

Many different metrics may be used, exhibiting different trade-offs and leading
to different operating regimes.


## CPU Utilization

_Maximise the fraction of the time the CPU is actively being used_.

Keep the (expensive?) machine as busy as possible.

But may penalise processes that do a lot of I/O as they appear to result in the
CPU not being used.


## Throughput

_Maximise the number of that that complete their execution per time unit._

Get useful work completed at the highest rate possible.

But may penalise long-running processes as short-run processes will complete
sooner and so are preferred.


## Turnaround time

_Minimise the amount of time to execute a particular process._

Ensures every processes complete in shortest time possible.


## Waiting time

_Minimise the amount of time a process has been waiting in the Ready queue._

Ensures an interactive system remains as responsive as possible.

But may penalise I/O heavy processes that spend a long time in the Wait queue.


## Response time

_Minimise the amount of time it takes from when a request was submitted until
 the first response is produced._

Found in time-sharing systems. Ensures system remains as responsive to clients
as possible under load.

But may penalise longer running sessions under heavy load.


----

# CPU Scheduling

> Recall: OS needs to select a ready process and allocate it the CPU. When?

+ ...a running process blocks (_running_ -> _blocked_)
+ ...a process terminates (_running_ -> _exit_)

If scheduling decision is only taken under these conditions, the scheduler
is said to be
<!-- .element: class="fragment" data-fragment-index="1" -->
 _non-preemptive_.
<!-- .element: class="fragment" data-fragment-index="1" -->


# CPU Scheduling

> Recall: OS needs to select a ready process and allocate it the CPU. When?

+ ...a running process blocks (_running_ -> _blocked_)
+ ...a process terminates (_running_ -> _exit_)
+ ...a timer expires (_running_ -> _ready_)
+ ...a waiting process unblocks (_blocked_ -> _ready_)

Otherwise it is _preemptive_.


# Non-preemptive

+ Simple to implement:
    + no timers, process gets the CPU for as long as desired
- Open to _denial-of-service_:
    - malicious or buggy process can refuse to yield

Typically includes an _explicit_ `yield` system call or similar, plus _implicit_
yields e.g., performing I/O, waiting.

Examples: MS-DOS, Windows 3.11


# Preemptive

+ Solves denial-of-service:
    + OS can simply preempt long-running process
- More complex to implement:
    - Timer management, concurrency issues

Examples: Just about everything you can think of :)


# Idle System

We will usually assume that there's always something ready to run. But what if
there isn't?

This is quite an important question on modern machine where the
common case is \>50% idle.


# Idle System

Three options:

1. Busy wait in scheduler, e.g., Windows 9x
    + quick response time
    - ugly, useless


# Idle System

Three options:

1. Busy wait in scheduler
2. Halt processor until interrupt arrives, e.g., modern OSs
    + saves power (and heat!)
    + increases processor lifetime
    - might take too long to stop and start.


# Idle System

Three options:

1. Busy wait in scheduler
2. Halt processor until interrupt arrives
3. Invent an idle process, always available to run
    + Gives uniform structure
    + Could run housekeeping
    - Uses some memory
    - Might slow interrupt response

Note:
+ In general there is a trade-off between responsiveness and usefulness.
+ Consider the important resources and the system complexity.

Also:
1. most "big" machines use idle processes, while "small" machines halt
   processor.
2. laptops and (increasingly) personal workstations do the halt thing across the
   entire system (e.g. ACPI)


# Idle System

Three options:

1. Busy wait in scheduler
2. Halt processor until interrupt arrives
3. Invent an idle process, always available to run


----

# Scheduling Algorithms

Now let's look at some actual algorithms. Specifically,

+ First Come First Served
+ Shortest Job First
+ Shortest Remaining-Time First
+ Round-Robin
+ Priority


----

## First-Come First-Served (FCFS)

Simplest possible scheduling algorithm, depending only on the order in which
processes arrive.

E.g. given the following demand:

| Process | Burst Time |
| ------- | ---------- |
| P1      |         25 |
| P2      |          4 |
| P3      |          7 |

Consider the average waiting time under different arrival orders


### Example

__P1, P2, P3__
+ Waiting time for P1=0, P2=25, P3=29
+ Average waiting time: (0 + 25 + 29)/3 = 18

__P3, P2, P1__
+ Waiting time for P1=11, P2=7, P3=0
+ Average waiting time: (11 + 7 + 0)/3 = 6


### Result

Arriving in reverse order is _three times as good_!

+ The first case is poor due to the _convoy effect_: later processes are held up
  behind a long-running first process.

+ FCFS is simple but not terribly robust to different arrival processes


----

## Shortest Job First (SJF)

Intuition from FCFS leads us to _shortest job first_ (SJF) scheduling.

+ Associate with each process the length of its next CPU burst

+ Use these lengths to schedule the process with the shortest time

+ Use, e.g., FCFS to break ties


### Example

| Process | Arrival Time | Burst Time |
| ------- |   ---------- | ---------- |
| P1      |            0 |          7 |
| P2      |            2 |          4 |
| P3      |            4 |          1 |
| P4      |            5 |          4 |

Waiting time for P1=0, P2=6, P3=3, P4=7

Average waiting time: (0+6+3+7)/4 = 4


### Result

SJF is optimal with respect to average waiting time

It minimises average waiting time for a given set of processes

What might go wrong?


----

## Shortest Remaining-Time First (SRTF)

Simply a preemptive version of SJF: preempt the running process if a new process
arrives with a CPU burst length less than the remaining time of the current
executing process.


### Example

As before:

| Process | Arrival Time | Burst Time |
| ------- |   ---------- | ---------- |
| P1      |            0 |          7 |
| P2      |            2 |          4 |
| P3      |            4 |          1 |
| P4      |            5 |          4 |


Waiting time for P1=9, P2=1, P3=0, P4=2

Average waiting time: (9+1+0+2)/4 = 3


### Result

Surely this is optimal in the face of new runnable processes arriving? Not
necessarily -- why?

+ Context switches are not free: many very short burst length processes may
  thrash the CPU, preventing useful work being done
<!-- .element: class="fragment" data-fragment-index="1" -->

+ More fundamentally, we can't generally know what the __future__ burst length
  is!
<!-- .element: class="fragment" data-fragment-index="2" -->


----

### Predicting Burst Lengths

+ For both SJF and SRTF require the next "burst length" for
  each process $\implies$ need to estimate it.
+ Can be done by using the length of previous CPU
  bursts, using exponential averaging:

  1. $t_n$ = actual length of $n^{th}$ CPU burst.
  2. $\tau_{n+1}$ = predicted value for next CPU burst.
  3. For $\alpha, 0 \leq \alpha \leq 1$ define:
     \[\tau_{n+1} = \alpha t_n + (1-\alpha) \tau_n \]


### Predicting Burst Lengths

+ If we expand the formula we get:

\[ \tau_{n+1} = \alpha t_n + \ldots
   + (1-\alpha)^{j}\alpha t_{n-j} + \ldots
   + (1-\alpha)^{n+1}\tau_{0} \]

where $\tau_{0}$ is some constant.


### Predicting Burst Lengths

+ Choose value of $\alpha$ according to our belief about the system, e.g.\ if we
  believe history irrelevant, choose $\alpha \approx 1$ and then get $\tau_{n+1}
  \approx t_n $.
+ In general an exponential averaging scheme is a good predictor if the variance
  is small.

Note:
+ Since both $\alpha$ and $(1 - \alpha)$ are less than or equal to one, each
    successive term has less weight than its predecessor.
+ NB: need some consideration of load, else get (unintuively) increased
        priorities when increased load.


----

## Round Robin

A preemptive scheduling scheme for time-sharing systems.

+ Define a small fixed unit of time called a quantum (or time-slice), typically
  10-100 milliseconds
+ Process at the front of the ready queue is allocated the CPU for (up to) one
  quantum.
+ When the time has elapsed, the process is preempted and appended to the ready
  queue.


## Round Robin

Round robin has some nice properties:

+ Fair: given n processes in the ready queue and time quantum q, each process
  gets 1/nth of the CPU.
+ Live: no process waits more than (n − 1)q time units before receiving a CPU
  allocation.
+ Typically get higher average turnaround time than SRTF, but better average
  response time.

But tricky to  choose the correct size quantum, q:
+ q too large -> FCFS/FIFO
+ q too small -> context switch overhead too high.


----

## Priority Scheduling

Associate an (integer) priority with each process, e.g.,

| Prio | Process type                     |
| ---- | ------------                     |
|    0 | system internal processes        |
|    1 | interactive processes (staff)    |
|    2 | interactive processes (students) |
|    3 | batch processes                  |

Simplest form might be just system vs user tasks


## Priority Scheduling

+ Then allocate CPU to the highest priority process: – "highest priority"
  typically means smallest integer.
  + get preemptive and non-preemptive variants.
  + e.g. SJF is a priority scheduling algorithm where priority is the predicted
    next CPU burst time.


## Tie-Breaking

What do with ties?

+ Round robin with time-slicing, allocating quantum to each process in turn

+ Problem: biases towards CPU intensive jobs (Why?)
+ Solution?
  - per-process quantum based on usage?
  <!-- .element: class="fragment" data-fragment-index="1" -->
  - just ignore the problem?
  <!-- .element: class="fragment" data-fragment-index="1" -->


## Starvation

_Urban legend about IBM 7074 at MIT: when shut down in 1973, low-priority
processes were found which had been submitted in 1967 and had not yet been
run..._

This is the biggest problem with static priority systems: a low priority process
is not guaranteed to run -- ever!


----

## Dynamic Priority Scheduling

Prevent the starvation problem: use same scheduling algorithm, but allow
priorities to change over time.

+ Processes have a (static) base priority and a dynamic effective priority.
    + If process starved for k seconds, increment effective priority.
    + Once process runs, reset effective priority.


### E.g., computed priority

+ First used in Dijkstra's THE
    + timeslots: ...,t,t+1,...
    + in each time slot t, measure the CPU usage of process j: uj
    + priority for process j in slot t + 1: pjt+1 = f(ujt,pjt,ujt−1,pjt−1,...)
    + e.g. pjt+1 =pjt/2+kujt
    + penalises CPU bound but supports I/O bound

+ Once considered impractical but now such computation considered acceptable
