# [10] Communication


## Outline

  * Communication
      * Requirements
      * Inter-Thread Communication
      * Inter-Host Communication
      * Inter-Process Communication
  * Inter-Process Communication
      * Concept
      * `fork(2)`, `wait(2)`
      * Signals
      * Pipes
      * Named Pipes / FIFOs
      * Shared Memory Segments
      * Files
      * Unix Domain Sockets


----

# Communication

  * __Communication__
      * __Requirements__
      * __Inter-Thread Communication__
      * __Inter-Host Communication__
      * __Inter-Process Communication__
  * Inter-Process Communication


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


----

# Inter-Process Communication

  * Communication
  * __Inter-Process Communication__
      * __Concept__
      * __`fork(2)`, `wait(2)`__
      * __Signals__
      * __Pipes__
      * __Named Pipes / FIFOs__
      * __Shared Memory Segments__
      * __Files__
      * __Unix Domain Sockets__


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

  * Communication
      * Requirements
      * Inter-Thread Communication
      * Inter-Host Communication
      * Inter-Process Communication
  * Inter-Process Communication
      * Concept
      * `fork(2)`, `wait(2)`
      * Signals
      * Pipes
      * Named Pipes / FIFOs
      * Shared Memory Segments
      * Files
      * Unix Domain Sockets
