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


----

# Scheduling Concepts

+ __Scheduling Concepts__
    + __Queues__
    + __Non-preemptive vs Preemptive__
    + __Idling__
+ Scheduling Criteria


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

> Maximise the number of processes that complete their execution per time unit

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

# Summary

+ Scheduling Concepts
    + Queues
    + Non-preemptive vs Preemptive
    + Idling
+ Scheduling Criteria
    + Utilisation
    + Throughput
    + Turnaround, Waiting, Response Times
