# [06] Virtual Addressing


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

In a multiprogramming system, have many processes in memory simultaneously

+ Every process needs memory for:
    + Instructions ("code" or "text")
    + Static data (in program)
    + Dynamic data (heap and stack)
+ In addition, operating system itself needs memory for instructions and data
    + Must share memory between OS and $k$ processes


### 1. Relocation

  * Memory typically shared among processes, so programmer cannot know address
    that process will occupy at runtime
  * May want to swap processes into and out of memory to maximise CPU
    utilisation
  * Silly to require a swapped-in process to always go to the same place in
    memory
  * Processes incorporate addressing info (branches, pointers, etc.)
  * OS must manage these references to make sure they are sane
  * Thus need to translate logical to physical addresses

### 2. Allocation

  *  This is similar to sharing below, but also related to relocation
  *  I.e. OS may need to choose addresses where things are placed to make
     linking or relocation easier


### 3. Protection

  * Protect one process from others
  * May also want sophisticated `RWX` protection on small memory units
  * A process should not modify its own code (...yuck...)
  * Dynamically computed addresses (array subscripts) should be checked for
    sanity

### 4. Sharing

  * Multiple processes executing same binary: keep only one copy
  * Shipping data around between processes by passing shared data segment
    references
  * Operating on same data means sharing locks with other processes


### 5. Logical Organisation

  * Most physical memory systems are linear address spaces from 0 to `max`
  * Doesn't correspond with modular structure of programs: want segments
  * Modules can contain (modifiable) data, or just code
  * Useful if OS can deal with modules: can be written, compiled independently
  * Can give different modules diff protection, and can be shared thus easy for
    user to specify sharing model

### 6. Physical Organisation

  * Main memory: single linear address space, volatile, more expensive
  * Secondary storage: cheap, non-volatile, can be arbitrarily structured
  * One key OS function is to organise flow between main memory and the
    secondary store (cache?)
  * Programmer may not know beforehand how much space will be available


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

where the expression `[addr]` means _the contents of the memory at address
addr_. Then the address binding problem is: what values do we give `Rx` and
`Ry`?

Arises because we don't know where in memory our program will be loaded when we
run it: e.g. if loaded at `0x1000`, then `x` and `y` might be stored at
`0x2000`, `0x2004`, but if loaded at `0x5000`, then `x` and `y` might be at
`0x6000`, `0x6004`


## Address Binding and Relocation

Solution requires translation between _program_ addresses and _real_ addresses
which can be done:

  * At __compile time__:
      * Requires knowledge of absolute addresses, e.g. DOS `.EXE` files
  * At __load time__:
      * Find position in memory after loading, update code with correct
        addresses
      * Must be done every time program is loaded
      * Ok for embedded systems / boot-loaders
  * At __run-time__:
      * Get hardware to automatically translate between program and real
        addresses
      * No changes at all required to program itself
      * The most popular and flexible scheme, providing we have the requisite
        hardware (MMU)

Note that, nowadays, tend not to use only one of these for everything anyway -- will use a mixture.

<!--
> Chisnall: In the notes regarding the address binding problem, the behaviour of
> DOS .COM and .EXE files is the wrong way around (.COM files are the ones that
> are relocatable but can only live in a 64KB segment, .EXE files are statically
> linked at a fixed address in the low 640KB of RAM). If there is an exam
> question about this and my students get it the correct way around, will they
> be penalised?

> If you’re updating them this year, then it might be worth adding a brief note
> that shared libraries are a thing and that, as a result, most programs don’t
> actually use a single one of the alternatives for everything.
-->


## Logical vs Physical Addresses

Mapping of logical to physical addresses is done at run-time by __Memory
Management Unit__ (MMU)

<p class="center" style="width:50%">
  <img src="mmu.png" />
</p>

1. Relocation register holds the value of the base address owned by the process
2. Relocation register contents are added to each memory address before it is
   sent to memory
3. e.g. DOS on 80x86 &mdash; 4 relocation registers, logical address is a tuple
   $(s, o)$
    + NB. Process never sees physical address &mdash; simply manipulates logical
      addresses
5. OS has privilege to update relocation register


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
      * Bottom partition contains OS, remainder each contain exactly one
        process
  * When a process terminates its partition becomes available to new processes.
      * e.g. OS/360 MFT
  * Need to protect OS and user processes from malicious programs:
      * Use base and limit registers in MMU
      * Update values when a new process is scheduled
      * NB. Solving both relocation and protection problems at the same time!

Note:
1. e.g. IBM MFT (multiprog with fixed no. of tasks) 70’s
2. can also use variable size partitions (pre alloc)
3. unequal partition sizes gives more flexibility
4. get internal frag - process may not be as big as partition


## Static Multiprogramming

  * Partition memory when installing OS, and allocate pieces to different job
    queues
  * Associate jobs to a job queue according to size
  * Swap job back to disk when:
      * Blocked on IO (assuming IO is slower than the backing store)
      * Time sliced: larger the job, larger the time slice
  * Run job from another queue while swapping jobs
      * e.g. IBM OS/360 MVT, ICL System 4
  * Problems: fragmentation, cannot grow partitions


## Dynamic Partitioning

More flexibility if allow partition sizes to be dynamically chosen (e.g. OS/360
MVT):
  * OS keeps track of which areas of memory are available and which are
    occupied
      * e.g. use one or more linked lists:
  * For a new process, OS searches for a hole large enough to fit it:
      * __First fit__: stop searching list as soon as big enough hole is found
      * __Best fit__: search entire list to find "best" fitting hole
      * __Worst fit__: counterintuitively allocate largest hole (again, search
        entire list)

----

1. First and Best fit perform better statistically both in time and space
   utilisation &mdash; typically for $N$ allocated blocks have another 0.5$N$ in
   wasted space using first fit
2. Which is better depends on pattern of process swapping
3. Can use _buddy system_ to make allocation faster
3. When process terminates its memory returns onto the free list, coalescing
   holes where appropriate


## Scheduling Example

Consider a machine with total of 2560kB memory, and an OS requiring 400kB
+ The following jobs are in the queue:

| Process | Memory   | Time |
| ------- | ------   | ---- |
| $P_1$   | $600$kB  | $10$ |
| $P_2$   | $1000$kB | $5$  |
| $P_3$   | $300$kB  | $20$ |
| $P_4$   | $700$kB  | $8$  |
| $P_5$   | $500$kB  | $15$ |


## External Fragmentation

<div class="left" style="layout:float; width:45%">
  <img src="mvt_frag.png"/>
</div>

Dynamic partitioning algorithms suffer from external fragmentation: as processes
are loaded they leave little fragments which may not be used. Can eventually
block due to insufficient memory to swap in

External fragmentation exists when the total available memory is sufficient for
a request, but is unusable as it is split into many holes

Can also have problems with tiny holes when keeping track of hole costs more
memory than hole! Requires periodic compaction

Note:
1. This is only possible with relocatable executables, and is expensive – must
   move processes in memory and update MMU
2. Simplest is to move all procs to one end of memory
3. Alternatively move one proc to make biggest hole usable
4. Difficult to find optimal strategy tradeoff amt moved vs amount of memory
   grouped into usable chunk.


## Compaction

<p class="center" style="width:45%;">
  <img src="compaction.png"/>
</p>

  * Choosing optimal strategy quite tricky. Note that:
    + Require run-time relocation
    + Can be done more efficiently when process is moved into memory from a
      swap
    + Some machines used to have hardware support (e.g., CDC Cyber)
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
