# [02] Processes


## Outline

+ Process Concept
    + Relationship to a program
    + What is a process?
+ Process Lifecycle
    + Creation
    + Termination
    + Blocking
+ Process Management
    + Process Control Blocks
    + Context Switching
    + Threads


----

# Process Concepts

+ Process Concept
    + Relationship to a program
    + What is a process?
+ Process Lifecycle
+ Process Management


## What is a process?

The computer is there to execute programs, not the operating system!

Process != Program
+ A program is __static__, on-disk
+ A process is __dynamic__, a program _in execution_

On a batch system, might refer to _jobs_ instead of processes.


## What is a process?

+ Unit of protection and resource allocation
    + So you may have multiple copies of a process running
    + Each process executed on a _virtual processor_
+ Has a virtual address space (_See Lecture 4_)
+ Has one or more threads, each of which has
    1. __Program Counter__: which instruction is executing
    2. __Stack__: temporary variables, parameters, return addresses, etc.
+ ...and __Data Section__: global variables shared among threads


## Process States

<p class="center">
  <img src="proc-5state-big.png" />
</p>

+ _New_: being created
+ _Running_: instructions are being executed
+ _Ready_: waiting for the CPU, ready to run
+ _Blocked_: stopped, waiting for an event to occur
+ _Exit_: has finished execution


----

# Process Lifecycle

+ Process Concept
+ Process Lifecycle
    + Creation
    + Termination
    + Blocking
+ Process Management


## Process Creation

> Nearly all systems are hierarchical: parent processes create children
> processes.

+ Resource sharing:
    + parent and children share all resources.
    + children share subset of parent's resources.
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

**Unix**:
+ `fork()` system call creates a child process, cloned from parent; then
+ `execve()` system call used to replace the process' memory space with a new
  program.

__NT/2K/XP__:
+ `CreateProcess()` system call includes name of program to be executed.


## Process Termination

> Occurs under three circumstances:

1. Process executes last statement and asks the operating system to delete it
   (exit):
    + output data from child to parent (wait)
    + process' resources are deallocated by the OS.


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


## Blocking

+ In general a process blocks on an event, e.g.
    + an IO device completes an operation,
    + another process sends a message
+ Assume OS provides some kind of general-purpose blocking primitive, e.g.
  `await()`.
+ Need care handling concurrency issues, e.g.
          if(no key being pressed) {
             await(keypress);
             print("Key has been pressed!\n");
          }
          // handle keyboard input
  + What happens if a key is pressed at the first '{' ?
  + Complicated! Next year... Ignore for now :)


## CPU IO Burst Cycle

+ Process execution consists of a cycle of CPU execution and IO wait.
+ Processes can be described as either:
    1. IO-bound: spends more time doing IO that than computation; has many
       short CPU bursts.
    2. CPU-bound: spends more time doing computations; has few very long CPU
       bursts.


## CPU IO Burst Cycle

<p class="center">
  <img src="cpu-io.png" />
</p>

Observe that most processes execute for at most a few milliseconds before
blocking

We need multiprogramming to obtain decent overall CPU utilisation.


----

# Process Management

+ Process Concept
+ Process Lifecycle
+ Process Management
    + Process Control Blocks
    + Context Switching
    + Threads


## Process Control Block

<div class="left" style="width:65%">
  <p>
    OS maintains information about every process in a data structure called a
    _process control block_ (PCB). The _Process Context_ (highlighted) is the
    machine environment during the time the process is actively using the CPU:
  </p>
  <ul>
    <li>program counter,</li>
    <li>general purpose registers,</li>
    <li>processor status register,</li>
    <li>[ caches, TLBs, page tables, ... ]</li>
  </ul>
</div>

<div class="right" style="layout:float; width:35%">
  <img src="pcb.png" />
</div>


## Context Switching

<div class="left" style="width:65%">
  <ul>
    <li>To switch between processes, the OS must:</li>
    <ul>
      <li>save the context of the currently executing process (if any), and</li>
      <li>restore the context of that being resumed.</li>
    </ul>
    <li>
      Note this is _wasted time_ -- no useful work is carried out while
      switching
    </li>
    <li>Time taken depends on hardware support</li>
      <ul>
        <li>From nothing, to</li>
        <li>Save/load multiple registers to/from memory, to</li>
        <li>Complete hardware "task switch"</li>
      </ul>
  </ul>
</div>

<div class="right" style="layout:float;width:35%">
  <img src="pswitch.png" />
</div>


## Threads

A __thread__ represents an individual execution context.

Threads are managed by a __scheduler__ that determines which thread to run.

Each thread has an associated __Thread Control Block__ (TCB) with metadata about
the thread: saved context (registers, including stack pointer), scheduler info,
etc.

__Context switches__ occur when the OS saves the state of one thread and
restores the state of another. If between threads in different processes,
process state also switches

Threads visible to the OS are __kernel threads__ -- may execute in kernel or
address user space.


----

# Summary

+ Process Concept
    + Relationship to a program
    + What is a process?
+ Process Lifecycle
    + Creation
    + Termination
    + Blocking
+ Process Management
    + Process Control Blocks
    + Context Switching
    + Threads
