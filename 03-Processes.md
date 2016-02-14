# [03] Processes


## Outline

+ Process Concept
    + Relationship to a Program
    + What is a Process?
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

+ __Process Concept__
    + __Relationship to a Program__
    + __What is a Process?__
+ Process Lifecycle
+ Process Management


## What is a process?

The computer is there to execute programs, not the operating system!

Process `$\neq$` Program
+ A program is __static__, on-disk
+ A process is __dynamic__, a program _in execution_

On a batch system, might refer to _jobs_ instead of processes


## What is a process?

Unit of protection and resource allocation
  + So you may have multiple copies of a process running
  + Each process executed on a _virtual processor_

Has a virtual address space (later)

Has one or more threads, each of which has
  1. __Program Counter__: which instruction is executing
  2. __Stack__: temporary variables, parameters, return addresses, etc.
  + __Data Section__: global variables shared among threads


## Process States

<p class="center">
  <img src="proc-5state-big.png" />
</p>

+ __New__: being created
+ __Running__: instructions are being executed
+ __Ready__: waiting for the CPU, ready to run
+ __Blocked__: stopped, waiting for an event to occur
+ __Exit__: has finished execution


----

# Process Lifecycle

+ Process Concept
+ __Process Lifecycle__
    + __Creation__
    + __Termination__
    + __Blocking__
+ Process Management


## Process Creation

> Nearly all systems are hierarchical: <br/>
> parent processes create child processes

+ Resource sharing:
    + Parent and children share all resources
    + Children share subset of parent's resources
    + Parent and child share no resources


## Process Creation

> Nearly all systems are hierarchical: <br/>
> parent processes create child processes

+ Resource sharing
+ Execution:
    + Parent and children execute concurrently
    + Parent waits until children terminate


## Process Creation

> Nearly all systems are hierarchical: <br/>
> parent processes create child processes

+ Resource sharing
+ Execution
+ Address space:
    + Child duplicate of parent
    + Child has a program loaded into it


### Examples

**Unix**:
+ `fork()` system call creates a child process, cloned from parent; then
+ `execve()` system call used to replace the process' memory space with a new
  program

__NT/2K/XP__:
+ `CreateProcess()` system call includes name of program to be executed


## Process Termination

> Occurs under three circumstances

1. Process executes last statement and asks the operating system to delete it
   (exit):
    + Output data from child to parent (wait)
    + Process' resources are deallocated by the OS


## Process Termination

> Occurs under three circumstances

1. Process executes last statement and asks the operating system to delete it
2. Process performs an illegal operation, e.g.,
    + Makes an attempt to access memory to which it is not authorised
    + Attempts to execute a privileged instruction


## Process Termination

> Occurs under three circumstances

1. Process executes last statement and asks the operating system to delete it
2. Process performs an illegal operation
3. Parent may terminate execution of child processes (abort, kill), e.g. because
    - Child has exceeded allocated resources
    - Task assigned to child is no longer required
    - Parent is exiting ("cascading termination")


### Examples

Unix
+ `wait()`, `exit()` and `kill()`

NT/2K/XP
+ `ExitProcess()` for self
+ `TerminateProcess()` for others.


## Blocking

+ In general a process blocks on an event, e.g.,
    + An IO device completes an operation
    + Another process sends a message
+ Assume OS provides some kind of general-purpose blocking primitive, e.g.,
  `await()`
+ Need care handling concurrency issues, e.g.,
```
    if(no key being pressed) {
      await(keypress);
      print("Key has been pressed!\n");
    }
    // handle keyboard input
```
  + What happens if a key is pressed at the first `{`?
  + Complicated! Next year... Ignore for now :)


## CPU IO Burst Cycle

+ Process execution consists of a cycle of CPU execution and IO wait
+ Processes can be described as either:
    1. __IO-bound__: spends more time doing IO that than computation; has many
       short CPU bursts
    2. __CPU-bound__: spends more time doing computations; has few very long CPU
       bursts


## CPU IO Burst Cycle

<p class="center">
  <img src="cpu-io.png" />
</p>

Observe that most processes execute for at most a few milliseconds before
blocking

We need multiprogramming to obtain decent overall CPU utilisation


----

# Process Management

+ Process Concept
+ Process Lifecycle
+ __Process Management__
    + __Process Control Blocks__
    + __Context Switching__
    + __Threads__


## Process Control Block

<div class="left" style="width:65%">
  <p>
    OS maintains information about every process in a data structure called a
    _process control block_ (PCB). The _Process Context_ (highlighted) is the
    machine environment during the time the process is actively using the CPU:
  </p>
  <ul>
    <li>Program counter</li>
    <li>General purpose registers</li>
    <li>Processor status register</li>
    <li>[ Caches, TLBs, Page tables, ... ]</li>
  </ul>
</div>

<div class="right" style="layout:float; width:35%">
  <img src="pcb.png" />
</div>


## Context Switching

<div class="left" style="width:55%">
  <ul>
    <li>To switch between processes, the OS must:</li>
    <ul>
      <li>Save the context of the currently executing process (if any), and</li>
      <li>Restore the context of that being resumed.</li>
    </ul>
    <li>
      Note this is _wasted time_ &mdash; no useful work is carried out while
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

<div class="right" style="layout:float;width:45%">
  <img src="pswitch.png" />
</div>


## Threads

A __thread__ represents an individual execution context

Threads are managed by a __scheduler__ that determines which thread to run

Each thread has an associated __Thread Control Block__ (TCB) with metadata about
the thread: saved context (registers, including stack pointer), scheduler info,
etc.

__Context switches__ occur when the OS saves the state of one thread and
restores the state of another. If between threads in different processes,
process state also switches

Threads visible to the OS are __kernel threads__ &mdash; may execute in kernel or
address user space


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
