# Virtual Addressing


## Memory Management

+ In a multiprogramming system many processes in memory simultaneously
+ Every process needs memory for:
    + instructions ("code" or "text"),
    + static data (in program), and
    + dynamic data (heap and stack).
+ In addition, operating system itself needs memory for instructions and data.
    + must share memory between OS and k processes.


### 1. Relocation

(a) mem typically shared ⇒ programmer cannot know address that proc will occupy at runtime
(b) may want to swap processes into and out of mem to maximise CPU util.
(c) silly to require a swapped-in proc to go to same place in mem
(d) processes incorporate addressing info (branches, pointers etc)
(e) OS must manage these references to make sure they are sane
(f) need to translate logical to physical addresses


### 2. Allocation

(a) this is similar to sharing below, but also related to relocation.
(b) i.e. OS may need to choose addresses where things are placed to make linking or relocation easier.


### 3. Protection

(a) process from process etc; may want sophisticated rwx protection on small mem units.
(b) process should not modify its own code (yuck).
(c) dynamically computed addresses (array subscripts) should be checked for sanity.


### 4. Sharing
(a) multiple procs executing same binary: keep only one copy. (b) shipping data around ⇒ pass shared data segment refs
(c) operating on same data ⇒ share locks with other procs


### 5. Logical Organisation

(a) most phys mem systems are linear address spaces from 0 → max.
(b) doesn’t correspond with modular structure of progs: want segments.
(c) modules can contain (modifiable) data, or just code.
(d) useful if OS can deal with modules: can be written, compiled independently.
(e) can give differerent modules diff protection, and can be shared — easy for user to specify sharing model.


### 6. Physical Organisation

(a) main mem: single linear address space, volatile, more expensive
(b) sec storage: cheap, non-volatile, can be arb structured
(c) one key OS func is to organise flow between main memory and the secondary
store (cache?).
(d) programmer may not know beforehand how much space will be available.


----

## The Address Binding Problem

Consider the following simple program:

```C
int x, y;
x = 5;
y = x + 3;
```

We can imagine that this would result in some assembly code which looks something like:

```armasm
str #5, [Rx]   ; store 5 into ’x’
ldr R1, [Rx]   ; load value of x from memory
add R2, R1, #3 ; and add 3 to it
str R2, [Ry]   ; and store result in ’y’
```



where the expression ‘[ addr ]’ means “the contents of the memory at address addr”.
Then the address binding problem is: what values do we give Rx and Ry ?
This is a problem because we don’t know where in memory our program will be loaded when we run it:
• e.g. if loaded at 0x1000, then x and y might be stored at 0x2000, 0x2004, but if loaded at 0x5000, then x and y might be at 0x6000, 0x6004.


## Address Binding and Relocation


To solve the problem, we need to translate between “program addresses” and “real addresses”.
This can be done: • at compile time:
– requires knowledge of absolute addresses
– e.g. DOS .com files
• at load time:
– when program loaded, work out position in
memory and update code with correct addresses
– must be done every time program is loaded
– ok for embedded systems / boot-loaders
• at run-time:
– get some hardware to automatically translate
between program and real addresses.
– no changes at all required to program itself.
– most popular and flexible scheme, providing we have the requisite hardware (MMU).
1. run time: can change addresses on the fly with hardware
support
2. Also get run time issues of address binding when dealing
with e.g. dynamic linking and loading. . .

## Logical vs Physical Addresses


Mapping of logical to physical addresses is done at run-time by Memory Management Unit (MMU), e.g.
Relocation Register
no
logical physical
address yes address address fault
1. Relocation register holds the value of the base address owned by the process.
2. Relocation register contents are added to each memory address before it is sent to memory.
3. e.g. DOS on 80x86 — 4 relocation registers, logical address is a tuple (s, o).
4. NB: process never sees physical address — simply manipulates logical addresses.
5. OS has privilege to update relocation register.


----

## Allocation


### Contiguous Allocation

    Given that we want multiple virtual processors, how can we support this in a single address space?
Where do we put processes in memory?
• OS typically must be in low memory due to location of interrupt vectors
• Easiest way is to statically divide memory into multiple fixed size partitions:
– bottom partition contains OS, remaining partitions each contain exactly one process.
– when a process terminates its partition becomes available to new processes.
– e.g. OS/360 MFT.
• Need to protect OS and user processes from
malicious programs:
– use base and limit registers in MMU
– update values when a new processes is scheduled
– NB: solving both relocation and protection problems at the same time!
1. e.g. IBM MFT (multiprog with fixed no. of tasks) 70’s 2. can also use variable size partitions (pre alloc)
3. unequal partition sizes gives more flexibility
4. get internal frag - process may not be as big as partition


## Static Multiprogramming

• partition memory when installing OS, and allocate pieces to different job queues.
• associate jobs to a job queue according to size.
• swap job back to disk when:
– blocked on I/O (assuming I/O is slower than the backing store).
– time sliced: larger the job, larger the time slice
• run job from another queue while swapping jobs
• e.g. IBM OS/360 MVT, ICL System 4
• problems: fragmentation, cannot grow partitions.


## Dynamic Partitioning

Get more flexibility if allow partition sizes to be dynamically chosen (e.g. OS/360 MVT) :
• OS keeps track of which areas of memory are available and which are occupied.
• e.g. use one or more linked lists:
• When a new process arrives the OS searches for a hole large enough to fit the process.
• To determine which hole to use for new process:
– first fit: stop searching list as soon as big enough hole is found.
– best fit: search entire list to find “best” fitting hole (i.e. smallest hole large enough)
– worst fit: counterintuitively allocate largest hole (again must search entire list).
1. first and best fit perform better statistically both in time and space
   utilisation – typically for N allocated blocks
   have another 0.5N in wasted space using first fit.
2. which is better depends on pattern of process swapping 3. can use buddy system to make allocation faster.
• When process terminates its memory returns onto the free list, coalescing holes where appropriate.


----

## Scheduling Example

+ Consider
    + machine with total of 2560K memory.
    + Operating System requires 400K.
+ The following jobs are in the queue:

| Process | Memory | Time |
| ------- | ------ | ---- |
| P1      | 600K   |   10 |
| P2      | 1000K  |    5 |
| P3      | 300K   |   20 |
| P4      | 700K   |    8 |
| P5      | 500K   |   15 |


### External Fragmentation

<img src="external-fragmentation.png"/>

Dynamic partitioning algorithms suffer from external fragmentation: as processes
are loaded they leave little fragments which may not be used.

1. Note: in figure, can consider P6 to require 400K; we have one hole of 300K, one of 260K, and one of 100K.
2. eventually processes may become blocked — insufficient mem to swap in due to holes

• External fragmentation exists when the total available memory is sufficient for a request, but is unusable because it is split into many holes.

• Can also have problems with tiny holes
1. keeping track of hole costs more memory than hole !
Solution: compact holes periodically.
1. This is only possible with relocatable executables, and is expensive – must move processes in mem and update MMU.
2. simplest is to move all procs to one end of mem
3. alternatively move one proc to make biggest hole usable
4. difficult to find optimal strategy tradeoff amt moved vs amt
of memory grouped into usable chunk.

### Compaction

<img src="compaction.png"/>

Choosing optimal strategy quite tricky. . .
Note that:
• Require run-time relocation.
• Can be done more efficiently when process is moved into memory from a swap.
• Some machines used to have hardware support (e.g. CDC Cyber).
Also get fragmentation in backing store, but in this case compaction not really viable. . .

----

## Paged Virtual Memory

<img src="paging.png" />

Another solution is to allow a process to exist in non-contiguous memory, i.e.
• divide physical memory into relatively small blocks of fixed size, called frames
• divide logical memory into blocks of the same size called pages (typical value is 4K)
• each address generated by CPU is composed of a page number p and page offset o.
• MMU uses p as an index into a page table.
• page table contains associated frame number f
• usually have |p| >> |f| ⇒ need valid bit.

1. adv: proc can be allocated physical memory whenever and wherever available.


### Paging Pros and Cons

1. Hardware support required – frequently defines the page size
2. typically a power of 2 ranging from 512 to 8192 bytes
3. selection of power of 2 is to make address munging easy
4. logical addr space size 2m and page size 2n ⇒ p is m−n bits and o is m bits long.

<img src="mm-logical-addr.png" />


5. NB paging is itself a form of dynamic relocation - simply change page table to reflect movement of page in mem.
6. similar to using a set of base+limit registers for each page in mem

memory allocation easier.
$ OS must keep page table per process
no external fragmentation (in physical memory at least).
$ but get internal fragmentation.
1. process may not use all of final page
2. worst case is proc needing n pages + 1 byte
3. suggests use of small page sizes
4. significant overhead per page - table entries etc 5. disk i/o more efficient with larger pages
6. typically 2-4 K bytes nowadays (mem cheaper)
clear separation between user and system

<img src="log-to-phys.png" />
