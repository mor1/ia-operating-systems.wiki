# [04] Virtual Addressing


## Outline

+ Memory Management
    + Concepts
    + Relocation, Allocation, Protection, Sharing, Logical vs Physical
      Organisation
+ The Address Binding Problem
    + Relocation
    + Logical vs Physical Addresses
+ Allocation
    + Scheduling
    + Fragmentation
    + Compaction


----

# Memory Management

+ __Memory Management__
    + __Concepts__
    + __Relocation, Allocation, Protection, Sharing, Logical vs Physical
      Organisation__
+ The Address Binding Problem
+ Allocation


## Concepts

+ In a multiprogramming system many processes in memory simultaneously
+ Every process needs memory for:
    + instructions ("code" or "text"),
    + static data (in program), and
    + dynamic data (heap and stack).
+ In addition, operating system itself needs memory for instructions and data.
    + must share memory between OS and $k$ processes.


### 1. Relocation

+ memory typically shared among processes, so programmer cannot know address
  that proc will occupy at runtime
+ may want to swap processes into and out of memory to maximise CPU utilisation
+ silly to require a swapped-in process to always go to the same place in memory
+ processes incorporate addressing info (branches, pointers etc)
+ OS must manage these references to make sure they are sane
+ thus need to translate logical to physical addresses

### 2. Allocation

  *  this is similar to sharing below, but also related to relocation.
  *  i.e. OS may need to choose addresses where things are placed to make
     linking or relocation easier.


### 3. Protection

  * protect one process from others
  * may also want sophisticated `RWX` protection on small memory units.
  * a process should not modify its own code (yuck).
  * dynamically computed addresses (array subscripts) should be checked for
    sanity.

### 4. Sharing

  * multiple processes executing same binary: keep only one copy.
  * shipping data around between processes by passing shared data segment
    references
  * operating on same data means sharing locks with other processes


### 5. Logical Organisation

  * most physical memory systems are linear address spaces from 0 to `max`.
  * doesn't correspond with modular structure of programs: want segments.
  * modules can contain (modifiable) data, or just code.
  * useful if OS can deal with modules: can be written, compiled independently.
  * can give different modules diff protection, and can be shared thus easy for
    user to specify sharing model.

### 6. Physical Organisation

  * main memory: single linear address space, volatile, more expensive
  * secondary storage: cheap, non-volatile, can be arbitrarily structured
  * one key OS function is to organise flow between main memory and the
    secondary store (cache?).
  * programmer may not know beforehand how much space will be available.


----

# The Address Binding Problem

+ Memory Management
+ __The Address Binding Problem__
    + __Relocation__
    + __Logical vs Physical Addresses__
+ Allocation


## The Address Binding Problem

Consider the following simple program:

```C
int x, y;
x = 5;
y = x + 3;
```

We can imagine that this would result in some assembly code which looks
something like:

```armasm
str #5, [Rx]   ; store 5 into x
ldr R1, [Rx]   ; load value of x from memory
add R2, R1, #3 ; and add 3 to it
str R2, [Ry]   ; and store result in y
```

where the expression `[ addr ]` means _the contents of the memory at address
addr_. Then the address binding problem is: what values do we give `Rx` and
`Ry`?

Arises because we don't know where in memory our program will be loaded when we
run it: e.g. if loaded at `0x1000`, then `x` and `y` might be stored at
`0x2000`, `0x2004`, but if loaded at `0x5000`, then `x` and `y` might be at
`0x6000`, `0x6004`.


## Address Binding and Relocation

Solution requires translation between _program_ addresses and _real_ addresses
which can be done:

  * at compile time:
      * requires knowledge of absolute addresses, e.g. DOS .com files
  * at load time:
      * find position in memory after loading, update code with correct
        addresses
      * must be done every time program is loaded
      * ok for embedded systems / boot-loaders
  * at run-time:
      * get hardware to automatically translate between program and real
        addresses.
      * no changes at all required to program itself.
      * the most popular and flexible scheme, providing we have the requisite
        hardware (MMU).


## Logical vs Physical Addresses

Mapping of logical to physical addresses is done at run-time by __Memory
Management Unit__ (MMU), e.g. _Relocation Register_ no logical physical address
yes address address fault

1. Relocation register holds the value of the base address owned by the process.
2. Relocation register contents are added to each memory address before it is
   sent to memory.
3. e.g. DOS on 80x86 -- 4 relocation registers, logical address is a tuple $(s,
   o)$.
    + NB: process never sees physical address -- simply manipulates logical
      addresses.
5. OS has privilege to update relocation register.


----

# Allocation

+ Memory Management
+ The Address Binding Problem
+ __Allocation__
    + __Scheduling__
    + __Fragmentation__
    + __Compaction__


## Contiguous Allocation

> How do we support multiple virtual processors in a single address space? Where
> do we put processes in memory?

  * OS typically must be in low memory due to location of interrupt vectors
  * Easiest way is to statically divide memory into multiple fixed size
    partitions:
      * bottom partition contains OS, remainder each contain exactly one
        process.
  * when a process terminates its partition becomes available to new processes.
      * e.g. OS/360 MFT.
  * Need to protect OS and user processes from malicious programs:
      * use base and limit registers in MMU
      * update values when a new processes is scheduled
      * NB: solving both relocation and protection problems at the same time!

Note:
1. e.g. IBM MFT (multiprog with fixed no. of tasks) 70’s
2. can also use variable size partitions (pre alloc)
3. unequal partition sizes gives more flexibility
4. get internal frag - process may not be as big as partition


## Static Multiprogramming

  * partition memory when installing OS, and allocate pieces to different job
    queues.
  * associate jobs to a job queue according to size.
  * swap job back to disk when:
      * blocked on IO (assuming IO is slower than the backing store).
      * time sliced: larger the job, larger the time slice
  * run job from another queue while swapping jobs
      * e.g. IBM OS/360 MVT, ICL System 4
  * problems: fragmentation, cannot grow partitions.


## Dynamic Partitioning

More flexibility if allow partition sizes to be dynamically chosen (e.g. OS/360
MVT):
  * OS keeps track of which areas of memory are available and which are occupied.
      * e.g. use one or more linked lists:
  * For a new process, OS searches for a hole large enough to fit it:
      * __first fit__: stop searching list as soon as big enough hole is found.
      * __best fit__: search entire list to find "best" fitting hole
      * __worst fit__: counterintuitively allocate largest hole (again, search
        entire list).

----

1. first and best fit perform better statistically both in time and space
   utilisation -- typically for $N$ allocated blocks have another $0.5N$ in
   wasted space using first fit.
2. which is better depends on pattern of process swapping
3. can use buddy system to make allocation faster.
3. When process terminates its memory returns onto the free list, coalescing
   holes where appropriate.


## Scheduling Example

Consider a machine with total of 2560K memory, and an OS requiring 400kB
+ The following jobs are in the queue:

| Process | Memory  | Time |
| ------- | ------  | ---- |
| $P_1$   | $600K$  | $10$ |
| $P_2$   | $1000K$ | $5$  |
| $P_3$   | $300K$  | $20$ |
| $P_4$   | $700K$  | $8$  |
| $P_5$   | $500K$  | $15$ |


## External Fragmentation

<div class="left" style="layout:float; width:45%">
  <img src="mvt_frag.png"/>
</div>

Dynamic partitioning algorithms suffer from external fragmentation: as processes
are loaded they leave little fragments which may not be used. Can eventually
block due to insufficient memory to swap in.

External fragmentation exists when the total available memory is sufficient for
a request, but is unusable because it is split into many holes.

Can also have problems with tiny holes when keeping track of hole costs more
memory than hole! Requires periodic compaction.

Note:
1. This is only possible with relocatable executables, and is expensive – must
   move processes in mem and update MMU.
2. simplest is to move all procs to one end of mem
3. alternatively move one proc to make biggest hole usable
4. difficult to find optimal strategy tradeoff amt moved vs amt of memory
   grouped into usable chunk.


## Compaction

<p class="center" style="width:45%;">
  <img src="compaction.png"/>
</p>

  * Choosing optimal strategy quite tricky. Note that:
    + Require run-time relocation.
    + Can be done more efficiently when process is moved into memory from a
      swap.
    + Some machines used to have hardware support (e.g. CDC Cyber).
  * Also get fragmentation in backing store, but in this case compaction not
    really viable


----

# Summary

+ Memory Management
    + Concepts
    + Relocation, Allocation, Protection, Sharing, Logical vs Physical
      Organisation
+ The Address Binding Problem
    + Relocation
    + Logical vs Physical Addresses
+ Allocation
    + Scheduling
    + Fragmentation
    + Compaction
