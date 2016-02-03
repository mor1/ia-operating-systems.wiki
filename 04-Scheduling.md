# [04] Scheduling


## Outline

+ Scheduling Concepts
    + Queues
    + Non-preemptive vs Preemptive
    + Idling
+ Scheduling Criteria
    + Utilisation
    + Throughput
    + Turnaround, Waiting, Response Times
+ Scheduling Algorithms
    + First-Come First-Served
    + Shortest Job First
    + Shortest Response Time First
    + Predicting Burst Length
    + Round Robin
    + Static vs Dynamic Priority


----

# Scheduling Concepts

+ __Scheduling Concepts__
    + __Queues__
    + __Non-preemptive vs Preemptive__
    + __Idling__
+ Scheduling Criteria
+ Scheduling Algorithms


## Queues

<p class="center">
  <img src="schedulers.png" />
</p>

+ __Job Queue__: batch processes awaiting admission
+ __Ready Queue__: processes in main memory, ready and waiting to execute
+ __Wait Queue(s)__: set of processes waiting for an IO device (or for other
  processes)
    + __Job__ scheduler selects processes to put onto the ready queue
    + __CPU__ scheduler selects process to execute next and allocates CPU


## Preemptive vs Non-preemptive

> OS needs to select a ready process and allocate it the CPU <br/>When?

+ ...a running process blocks (`running $\rightarrow$ blocked`)
+ ...a process terminates (`running $\rightarrow$ exit`)

If scheduling decision is only taken under these conditions, the scheduler
is said to be
<!-- .element: class="fragment" data-fragment-index="1" -->
 __non-preemptive__
<!-- .element: class="fragment" data-fragment-index="1" -->
+ ...a timer expires
<!-- .element: class="fragment" data-fragment-index="2" -->
 (`running $\rightarrow$ ready`)
<!-- .element: class="fragment" data-fragment-index="1" -->
+ ...a waiting process unblocks 
<!-- .element: class="fragment" data-fragment-index="2" -->
 (`blocked $\rightarrow$ ready`)
<!-- .element: class="fragment" data-fragment-index="2" -->

Otherwise it is
<!-- .element: class="fragment" data-fragment-index="2" -->
__preemptive__
<!-- .element: class="fragment" data-fragment-index="2" -->


## Non-preemptive

+ Simple to implement:
    + No timers, process gets the CPU for as long as desired
- Open to _denial-of-service_:
    - Malicious or buggy process can refuse to yield

Typically includes an _explicit_ `yield` system call or similar, plus _implicit_
yields, e.g., performing IO, waiting

Examples: MS-DOS, Windows 3.11


## Preemptive

+ Solves denial-of-service:
    + OS can simply preempt long-running process
- More complex to implement:
    - Timer management, concurrency issues

Examples: Just about everything you can think of :)


## Idling

We will usually assume that there's always something ready to run. But what if
there isn't?

This is quite an important question on modern machines where the
common case is \>50% idle


## Idling

> Three options

1. Busy wait in scheduler, e.g., Windows 9x
    + Quick response time
    - Ugly, useless


## Idling

> Three options

1. Busy wait in scheduler
2. Halt processor until interrupt arrives, e.g., modern OSs
    + Saves power (and reduces heat!)
    + Increases processor lifetime
    - Might take too long to stop and start


## Idling

> Three options

1. Busy wait in scheduler
2. Halt processor until interrupt arrives
3. Invent an idle process, always available to run
    + Gives uniform structure
    + Could run housekeeping
    - Uses some memory
    - Might slow interrupt response

In general there is a trade-off between responsiveness and usefulness. Consider
the important resources and the system complexity


----

# Scheduling Criteria

+ Scheduling Concepts
+ __Scheduling Criteria__
    + __Utilisation__
    + __Throughput__
    + __Turnaround, Waiting, Response Times__
+ Scheduling Algorithms


## Scheduling Criteria

Typically one expects to have more than one option &mdash; more than one process is
`runnable`

On what basis should the CPU scheduler make its decision?

Many different metrics may be used, exhibiting different trade-offs and leading
to different operating regimes


## CPU Utilisation

> Maximise the fraction of the time the CPU is actively being used

Keep the (expensive?) machine as busy as possible

But may penalise processes that do a lot of IO as they appear to result in the
CPU not being used


## Throughput

> Maximise the number of that that complete their execution per time unit

Get useful work completed at the highest rate possible

But may penalise long-running processes as short-run processes will complete
sooner and so are preferred


## Turnaround time

> Minimise the amount of time to execute a particular process

Ensures every processes complete in shortest time possible

## Waiting time

> Minimise the amount of time a process has been waiting in the `ready` queue

Ensures an interactive system remains as responsive as possible

But may penalise IO heavy processes that spend a long time in the `wait` queue


## Response time

> Minimise the amount of time it takes from when a request was submitted until
  the first response is produced

Found in time-sharing systems. Ensures system remains as responsive to clients
as possible under load

But may penalise longer running sessions under heavy load


----

# Scheduling Algorithms

+ Scheduling Concepts
+ Scheduling Criteria
+ __Scheduling Algorithms__
    + __First-Come First-Served__
    + __Shortest Job First__
    + __Shortest Response Time First__
    + __Predicting Burst Length__
    + __Round Robin__
    + __Static vs Dynamic Priority__


## First-Come First-Served (FCFS)

Simplest possible scheduling algorithm, depending only on the order in which
processes arrive

E.g. given the following demand:

| Process | Burst Time |
| ------- | ---------- |
| $P_1$   | $25$       |
| $P_2$   | $4$        |
| $P_3$   | $7$        |


## Example: FCFS

Consider the average waiting time under different arrival orders

__$P_1$, $P_2$, $P_3$__:

  * Waiting time $P_1=0$, $P_2=25$, $P_3=29$
  * Average waiting time: $\frac{(0 + 25 + 29)}{3} = 18$

__$P_3$, $P_2$, $P_1$__:

  * Waiting time $P_1=11$, $P_2=7$, $P_3=0$
  * Average waiting time: $\frac{(11 + 7 + 0)}{3} = 6$

Arriving in reverse order is _three times as good_!
+ The first case is poor due to the __convoy effect__: later processes are held
  up behind a long-running first process
+ FCFS is simple but not terribly robust to different arrival processes


## Shortest Job First (SJF)

Intuition from FCFS leads us to _shortest job first_ (SJF) scheduling

+ Associate with each process the length of its next CPU burst

+ Use these lengths to schedule the process with the shortest time

+ Use, e.g., FCFS to break ties


## Example: SJF

| Process | Arrival Time | Burst Time |
| ------- | ----------   | ---------- |
| $P_1$   | $0$          | $7$        |
| $P_2$   | $2$          | $4$        |
| $P_3$   | $4$          | $1$        |
| $P_4$   | $5$          | $4$        |

Waiting time for $P_1=0$, $P_2=6$, $P_3=3$, $P_4=7$. Average waiting time:
$\frac{(0+6+3+7)}{4} = 4$

SJF is optimal with respect to average waiting time:
  * It minimises average waiting time for a given set of processes
  * What might go wrong?


## Shortest Remaining-Time First (SRTF)

Simply a preemptive version of SJF: preempt the running process if a new process
arrives with a CPU burst length less than the remaining time of the current
executing process


## Example: SRTF

As before:

| Process | Arrival Time | Burst Time |
| ------- | ----------   | ---------- |
| $P_1$   | $0$          | $7$        |
| $P_2$   | $2$          | $4$        |
| $P_3$   | $4$          | $1$        |
| $P_4$   | $5$          | $4$        |

Waiting time for $P_1=9$, $P_2=1$, $P_3=0$, $P_4=2$

Average waiting time: `$\frac{(9+1+0+2)}{4} = 3$`


## Example: SRTF

Surely this is optimal in the face of new runnable processes arriving? Not
necessarily &mdash; why?

+ Context switches are not free: many very short burst length processes may
  thrash the CPU, preventing useful work being done
<!-- .element: class="fragment" data-fragment-index="1" -->

+ More fundamentally, we can't generally know what the __future__ burst length
  is!
<!-- .element: class="fragment" data-fragment-index="2" -->


## Predicting Burst Lengths

+ For both SJF and SRTF require the next "burst length" for each process
  means we must estimate it
+ Can be done by using the length of previous CPU bursts, using exponential
  averaging:

  1. $t_n$ = actual length of $n^{th}$ CPU burst.
  2. $\tau_{n+1}$ = predicted value for next CPU burst.
  3. For $\alpha, 0 \leq \alpha \leq 1$ define:
     $$\tau_{n+1} = \alpha t_n + (1-\alpha) \tau_n $$


## Predicting Burst Lengths

+ If we expand the formula we get:

`$$ \tau_{n+1} = \alpha t_n + \ldots + (1-\alpha)^{j}\alpha t_{n-j} + \ldots + (1-\alpha)^{n+1}\tau_{0} $$`

where $\tau_{0}$ is some constant


## Predicting Burst Lengths

+ Choose value of $\alpha$ according to our belief about the system, e.g., if we
  believe history irrelevant, choose $\alpha \approx 1$ and then get $\tau_{n+1}
  \approx t_n $
+ In general an exponential averaging scheme is a good predictor if the variance
  is small

Note:
+ Since both $\alpha$ and `$(1 - \alpha)$` are less than or equal to one, each
  successive term has less weight than its predecessor
+ NB: need some consideration of load, else get (counter-intuitively) increased
  priorities when increased load


## Round Robin

A preemptive scheduling scheme for time-sharing systems.

+ Define a small fixed unit of time called a quantum (or time-slice), typically
  10 &mdash; 100 milliseconds
+ Process at the front of the ready queue is allocated the CPU for (up to) one
  quantum
+ When the time has elapsed, the process is preempted and appended to the ready
  queue


## Round Robin: Properties

Round robin has some nice properties:

+ Fair: given n processes in the ready queue and time quantum q, each process
  gets $1/n^{th}$ of the CPU
+ Live: no process waits more than $(n - 1)q$ time units before receiving a CPU
  allocation
+ Typically get higher average turnaround time than SRTF, but better average
  response time

But tricky to  choose the correct size quantum, $q$:
+ $q$ too large becomes FCFS/FIFO
+ $q$ too small becomes context switch overhead too high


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

+ Then allocate CPU to the highest priority process: "highest priority"
  typically means smallest integer
  + Get preemptive and non-preemptive variants
  + E.g., SJF is a priority scheduling algorithm where priority is the predicted
    next CPU burst time


## Tie-Breaking

What do with ties?

+ Round robin with time-slicing, allocating quantum to each process in turn

+ Problem: biases towards CPU intensive jobs (Why?)
+ Solution?
  - Per-process quantum based on usage?
  <!-- .element: class="fragment" data-fragment-index="1" -->
  - Just ignore the problem?
  <!-- .element: class="fragment" data-fragment-index="1" -->


## Starvation

_Urban legend about IBM 7074 at MIT: when shut down in 1973, low-priority
processes were found which had been submitted in 1967 and had not yet been
run..._

This is the biggest problem with static priority systems: a low priority process
is not guaranteed to run &mdash; ever!


## Dynamic Priority Scheduling

Prevent the starvation problem: use same scheduling algorithm, but allow
priorities to change over time

+ Processes have a (static) base priority and a dynamic effective priority
    + If process starved for $k$ seconds, increment effective priority
    + Once process runs, reset effective priority


## Example: Computed Priority

First used in Dijkstra's THE
  + Timeslots: $...,t,t+1,...$
  + In each time slot $t$, measure the CPU usage of process $j: u^j$
  + Priority for process $j$ in slot $t + 1$:
    `$$p^j_{t+1} = f(u^j_t, p^j_t, u^j_{t-1}, p^j_{t-1}, ...)$$`
  + E.g., $p^j_{t+1} = \frac{p^j_t}{2} + ku^j_t$
  + Penalises CPU bound but supports IO bound

Once considered impractical but now such computation considered acceptable


----

# Summary

+ Scheduling Concepts
    + Queues
    + Non-preemptive vs Preemptive
    + Idling
+ Scheduling Criteria
    + Utilisation
    + Throughput
    + Turnaround, Waiting, Response Times
+ Scheduling Algorithms
    + First-Come First-Served
    + Shortest Job First
    + Shortest Response Time First
    + Predicting Burst Length
    + Round Robin
    + Static vs Dynamic Priority
