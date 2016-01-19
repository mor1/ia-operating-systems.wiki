# Processes

+ Concept
    + Relationship to a program
    + What is a process?
+ Lifecycle
    + Creation
    + Termination
    + Blocking
+ Management
    + Process Control Blocks
    + Context Switching
+ Threads
    + What is a thread?
    + User vs Kernel threads
    + Thread Control Block
    + Lightweight processes


----

## What is a process?

The computer is there to execute programs, not the operating system!

Process != Program
+ A program is __static__, on-disk
+ A process is __dynamic__, a program _in execution_

On a batch system, might refer to jobs instead of processes.


## What is a process?

+ OS unit of protection and resource allocation
    + So you may have multiple copies of a process running
    + Each process is presented as executing on a _virtual processor_
+ Has a virtual address space (_See Lecture 4_)
+ Has one or more threads, each of which has
    1. __Program Counter__: which instruction is executing
    2. __Stack__: temporary variables, parameters, return addresses, etc.
+ Plus a __Data Section__ for global variables, shared among threads


## Process States

<p class="stretch center">
  <img src="process-states.png" />
</p>

<small>

+ _New_: the process is being created
+ _Running_: instructions are being executed
+ _Ready_: the process is waiting for the CPU (and is prepared to run at any
  time)
+ _Blocked_: the process is waiting for some event to occur (and cannot run
  until it does)
+ _Exit_: the process has finished execution

</small>


----

## Process Creation

> Nearly all systems are hierarchical: parent processes create children
> processes.

+ Resource sharing:
    + parent and children share all resources.
    + children share subset of parent’s resources.
    + parent and child share no resources.


## Process Creation

> Nearly all systems are hierarchical: parent processes create children
> processes.

+ Resource sharing:
+ Execution:
    + parent and children execute concurrently.
    + parent waits until children terminate.


## Process Creation

> Nearly all systems are hierarchical: parent processes create children
> processes.

+ Resource sharing:
+ Execution:
+ Address space:
    + child duplicate of parent.
    + child has a program loaded into it.


### Examples

Unix:
+ `fork()` system call creates a child process, cloned from parent; then
+ `execve()` system call used to replace the process' memory space with a new
  program.

NT/2K/XP:
+ `CreateProcess()` system call includes name of program to be executed.


----

## Process Termination

> Occurs under three circumstances:

1. Process executes last statement and asks the operating system to delete it
   (exit):
    + output data from child to parent (wait)
    + process’ resources are deallocated by the OS.


## Process Termination

> Occurs under three circumstances:

1. Process executes last statement and asks the operating system to delete it
   (exit):
2. Process performs an illegal operation, e.g.
    + makes an attempt to access memory to which it is not authorised,
    + attempts to execute a privileged instruction


## Process Termination

> Occurs under three circumstances:

1. Process executes last statement and asks the operating system to delete it
   (exit):
2. Process performs an illegal operation, e.g.
3. Parent may terminate execution of child processes (abort, kill), e.g. because
    - child has exceeded allocated resources
    - task assigned to child is no longer required
    - parent is exiting ("cascading termination")


### Examples

Unix
+ `wait()`, `exit()` and `kill()`

NT/2K/XP
+ `ExitProcess()` for self
+ `TerminateProcess()` for others.


----

## Blocking

+ In general a process blocks on an event, e.g.
    + an I/O device completes an operation,
    + another process sends a message
+ Assume OS provides some kind of general-purpose blocking primitive, e.g.
  `await()`.
+ Need care handling concurrency issues, e.g.

          if(no key being pressed) {
             await(keypress);
             print("Key has been pressed!\n");
          }
          // handle keyboard input

  + What happens if a key is pressed at the first ’{’ ?
  + Complicated! Next year... Ignore for now :)


# CPU IO Burst Cycle

+ Process execution consists of a cycle of CPU execution and I/O wait.
+ Processes can be described as either:
    1. I/O-bound: spends more time doing I/O that than computation; has many
       short CPU bursts.
    2. CPU-bound: spends more time doing computations; has few very long CPU
       bursts.


# CPU IO Burst Cycle

<p class="stretch center">
  <img src="burst-cycle.png" />
</p>

Observe that most processes execute for at most a few milliseconds before
blocking

We need multiprogramming to obtain decent overall CPU utilisation.


----

## Process Management


### Process Control Block

<div class="left" style="width:65%">
<p>
OS maintains information about every process in a data structure called a
_process control block_ (PCB). The _Process Context_ (highlighted) is the machine environment during the time
the process is actively using the CPU:
</p>
<ul>
 <li>program counter,</li>
 <li>general purpose registers,</li>
 <li>processor status register,</li>
 <li>[ caches, TLBs, page tables, ... ]</li>
</ul>
</div>

<p class="right" style="layout:float; width:35%">
  <img src="pcb.png" />
</p>


### Context Switching

<p class="stretch center">
  <img src="context-switch.png" />
</p>

+ To switch between processes, the OS must:
  + save the context of the currently executing process (if any), and
  + restore the context of that being resumed.
+ Note this is _wasted time_ -- no useful work is carried out while switching
+ Time taken depends on hardware support
  + From nothing, to
  + Save/load multiple registers to/from memory, to
  + Complete hardware "task switch"


----

## Threads

        + • Threads are en66es managed by the scheduler
        + – Represents an individual execu6on context
        + – A thread control block (TCB) holds the


## User vs Kernel Threads
        + • Threads run in the address spaces of their process
        + – (and some6mes in the kernel address space)


## Thread Control Block
        + (saved context (registers, including stack pointer), scheduler info, etc)
        + • Context switches occur when the OS saves the state of one thread and restores the state of another
        + – If a switch is between threads in different processes, then process state is also switched – e.g., the address


## Lightweight Processes
