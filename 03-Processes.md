# [03] Processes


## Outline

  * Process Concept
      * Relationship to a Program
      * What is a Process?
  * Process Lifecycle
      * Creation
      * Termination
      * Blocking
  * Process Management
      * Process Control Blocks
      * Context Switching
      * Threads
  * Inter-Process Communication
      * Requirements
      * Concept
      * Mechanisms


----

# Process Concepts

  * __Process Concept__
      * __Relationship to a Program__
      * __What is a Process?__
  * Process Lifecycle
  * Process Management
  * Inter-Process Communication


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

  * Process Concept
  * __Process Lifecycle__
      * __Creation__
      * __Termination__
      * __Blocking__
  * Process Management
  * Inter-Process Communication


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

  * Process Concept
  * Process Lifecycle
  * __Process Management__
      * __Process Control Blocks__
      * __Context Switching__
      * __Threads__
  * Inter-Process Communication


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

# Inter-Process Communication

  * Process Concept
  * Process Lifecycle
  * Process Management
  * __Inter-Process Communication__
      * __Requirements__
      * __Concept__
      * __Mechanisms__


## Requirements

For meaningful communication to take place, two or more parties have to exchange
information according to a __protocol__:
  * Data transferred must be in a commonly-understood format (__syntax__)
  * Data transferred must have mutually-agreed meaning (__semantics__)
  * Data must be transferred according to mutually understood rules
    (__synchronisation__)

In computer communications, the parties in question come in a range of forms,
typically:
  * Threads
  * Processes
  * Hosts

Ignore problems of discovery, identification, errors, etc. for now


## Inter-Process Communication

In the context of this course, we are concerned with __Inter-Process
Communication__ (IPC)
  * What it says on the tin &mdash; communication between processes on the same host
  * Key point &mdash; it is possible to share memory between those processes

Given the protection boundaries imposed by the OS, by design, the OS must be
involved in any communication between processes
  * Otherwise it would be tantamount to allowing one process to write over
    another's address space
  * We'll focus on POSIX mechanisms


## Inter-Thread Communication

It is a common requirement for two running threads to need to communicate
  * E.g., to coordinate around access to a shared variable

If coordination is not implemented, then all sorts of problems can occur. Range
of mechanisms to manage this:
  * Mutexes
  * Semaphores
  * Monitors
  * Lock-Free Data Structures
  * ...

Not discussed here!
  * You'll get into the details next year in __Concurrent and Distributed
    Systems__
  * (Particularly the first half, on _Concurrency_)


## Inter-Host Communication

Passing data between different hosts:
  * Traditionally different physical hosts
  * Nowadays often virtual hosts

Key distinction is that there is now no shared memory, so some form of
transmission medium must be used &mdash; __networking__

Also not discussed here!
  * In some sense it is "harder" than IPC because real networks are inherently:
      * __Unreliable__: data can be lost
      * __Asynchronous__: even if data is not lost, no guarantees can be given
        about when it arrived
  * You'll see a lot more of this next year in __Computer Networking__


## Concept

For IPC to be a thing, first you need multiple processes
  * Initially created by running processes from a shell
  * Subsequently may be created by those processes, ad infinitum
  * (...until your machine dies from your fork bomb...)

Basic process mechanisms: `fork(2)` followed by `execve(2)` and/or `wait(2)`

Will look at that plus several other common POSIX mechanisms


## `fork(2)`, `wait(2)`

Simply put, `fork(2)` allows a process to clone itself:
  * __Parent__ process creates __child__ process
  * Child receives copy-on-write (COW) snapshot of parent's address space

Parent typically then either:
  * Detaches from child &mdash; hands responsibility back to `init` process
  * Waits for child &mdash; calling `wait(2)`, parent blocks until child exits


## Signals

Simple asynchronous notifications on another process
  * A range of signals (28 at my last count), defined as numbers
  * Mapped to standard `#define`s, a few of which have standard mappings to
    numbers

Among the more common ones:
  * `SIGHUP`: hangup the terminal (1)
  * `SIGINT`: terminal interrupt (2)
  * `SIGKILL`: terminate the process [cannot be caught or ignored] (9)
  * `SIGTERM`: terminate process (15)
  * `SIGSEGV`: segmentation fault &mdash; process made an invalid memory reference
  * `SIGUSR1/2`: two user signals [system defined numbers]

Use `sigaction(2)` to specify what function the signalled process should invoke
on receipt of a given signal


## Pipes

<p class="center" style="width:50%">
  <img src="pipes.png" />
</p>

Simplest form of IPC: `pipe(2)` returns a pair of __file descriptors__
  * (`fd[0]`, `fd[1]`) are the (read, write) fds

Coupled with `fork(2)`, can now communicate between processes:
  * Invoke `pipe(2)` to get read/write fds
  * `fork(2)` to create child process
  * Parent and child then both have read/write fds available, and can
    communicate


## Named Pipes / FIFOs

The same as `pipe(2)` &mdash; except that it has a name, and isn't just an array of
two fds
  * This means that the two parties can coordinate without needing to be in a
    parent/child relationship
  * All they need is to share the (path)name of the FIFO

Then simply treat as a file:
  * `open(2)`
  * `read(2)`
  * `write(2)`

`open(2)` will block by default, until some other process opens the FIFO for
reading
  * Can set non-blocking via `O_NDELAY`


## Shared Memory Segments

What it says on the tin &mdash; obtain a segment of memory that is shared between two
(or more) processes
  * `shmget(2)` to get a segment
  * `shmat(2)` to attach to it

Then read and write simply via pointers &mdash; need to impose concurrency control to
avoid collisions though

Finally:
  * `shmdt(2)` to detach
  * `shmctl(2)` to destroy once you know no-one still using it


## Files

__Locking__ can be mandatory (enforced) or advisory (cooperative)
  * Advisory is more widely available
  * `fcntl(2)` sets, tests and clears the lock status
  * Processes can then coordinate over access to files
  * `read(2)`, `write(2)`, `seek(2)` to interact and navigate

__Memory Mapped Files__ present a simpler &mdash; and often more efficient &mdash; API
  * `mmap(2)` "maps" a file into memory so you interact with it via a pointer
  * Still need to lock or use some other concurrency control mechanism


## Unix Domain Sockets

__Sockets__ are commonly used in network programming &mdash; but there is
(effectively) a shared memory version for use between local processes, having
the same API:
  * `socket(2)` creates a socket, using `AF_UNIX`
  * `bind(2)` attaches the socket to a file
  * The interact as with any socket
      * `accept(2)`, `listen(2)`, `recv(2)`, `send(2)`
      * `sendto(2)`, `recvfrom(2)`

Finally, `socketpair(2)` uses sockets to create a full-duplex pipe
  * Can read/write from both ends


----

# Summary

  * Process Concept
      * Relationship to a Program
      * What is a Process?
  * Process Lifecycle
      * Creation
      * Termination
      * Blocking
  * Process Management
      * Process Control Blocks
      * Context Switching
      * Threads
  * Inter-Process Communication
      * Requirements
      * Concept
      * Mechanisms
