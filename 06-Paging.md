# [05] Paging


## Outline

* Paged Virtual Memory
    * Concepts
    * Pros and Cons
    * Page Tables
    * Translation Lookaside Buffer (TLB)
    * Protection & Sharing
* Virtual Memory
    * Demand Paging Details
    * Page Replacement
    * Page Replacement Algorithms
+ Performance
    + Frame Allocation
    + Thrashing
    + Working Set
    + Pre-paging


----

# Paged Virtual Memory

* __Paged Virtual Memory__
    * __Concepts__
    * __Pros and Cons__
    * __Page Tables__
    * __Translation Lookaside Buffer (TLB)__
    * __Protection & Sharing__
* Virtual Memory
+ Performance


## Paged Virtual Memory

Another solution is to allow a process to exist in non-contiguous memory, i.e.

<p class="center" style="width:55%">
  <img src="paging-basic-compact.png" />
</p>

  * divide __physical__ memory into __frames__, small fixed-size blocks
  * divide __logical__ memory into __pages__, same size blocks pages (typically
    4K)
  * each CPU-generated address is a page number $p$ with page offset $o$.
  * page table contains associated frame number $f$
  * usually have $|p| \gg |f|$ so also record whether mapping valid.


## Paging Pros and Cons

<p class="center">
  <img src="mm-log-addr.png" />
</p>

+ Hardware support required -- frequently defines the page size, typically a
  power of 2 (making address fiddling easy) ranging from 512 to 8192 bytes
  (0.5kB -- 8kB)
+ Logical address space of $2m$ and page size $2n$ gives $p = m-n$ bits and $o =
   m$ bits
+ Note that paging is itself a form of dynamic relocation: simply change page
  table to reflect movement of page in memory. This is similar to using a set of
  _base + limit_ registers for each page in memory


## Paging Pros and Cons

<p class="center">
  <img src="log2phys.png" style="width:35%"/>
</p>

* Memory allocation becomes easier but OS must maintain a page table per process
    * No external fragmentation (in physical memory at least), but get internal
      fragmentation: a process may not use all of final page
    * Indicates use of small page sizes -- but there's a significant per-page
      overhead: the __Page Table Entries__ (PTEs) themselves, plus that disk IO
      is more efficient with larger pages
    * Typically 2-4kB nowadays (memory cheaper)


## Paging Pros and Cons

* Clear separation between user (process) and system (OS) view of memory usage.
    * Process sees single logical address space; OS does the hard work
    * Process cannot address memory they don't own -- cannot reference a page it
      doesn't have access to
    * OS can map system resources into user address space e.g. IO buffer
    * OS must keep track of free memory; typically in frame table 8
* Adds overhead to context switching
    * Per process page table must be mapped into hardware on context switch
    * The page table itself may be large and extend into physical memory


## Page Tables (PTs)

Rely on hardware support:
+ Simplest case: set of dedicated relocation registers
    + One register per page, OS loads registers on context switch
    + e.g., PDP-11 16 bit address, 8kB pages thus 8 PT registers
    + each memory reference goes through these so they must be fast
+ Ok for small PTs but what if we have many pages (typically $O(10^6)$)
    + Solution: Keep PT in memory, then just one MMU register needed, the Page
      Table Base Register (PTBR)
    + OS switches this when switching process
+ Problem: PTs might still be very big.
    + keep a PT length register (PTLR) to indicate size of PT.
    + or use a more complex structure (see later)
+ Problem: need to refer to memory twice for every "actual" memory reference
    + Solution: use a translation lookaside buffer (TLB)


## TLB Operation

When memory is referenced, present TLB with logical memory address.
  * If PTE is present, get an immediate result
  * Otherwise make memory reference to PTs, and update the TLB
  * Latter case is typically 10% slower than direct memory reference

<div class="center" style="width:55%">
  <img src="tlb.png" />
</div>


## TLB Issues

As with any cache, what to do when it's full, how are entries shared?
  * If full, discard entries typically Least Recently Used (LRU) policy
  * Context switch requires TLB flush to prevent next process using wrong PTEs.
    Mitigate cost through __process tags__ (how?)

Performance is measured in terms of __hit ratio__, proportion of time a PTE is
found in TLB. Example:
  * Assume TLB search time of 20ns, memory access time of 100ns, hit ratio of
    80%
  * Assume one memory reference required for lookup, what is the __effective
    memory access time__?
      * 0.8 x 120 + 0.2 x 220 = 140 ns
      <!-- .element: class="fragment" data-fragment-index="1" -->
  * Now increase hit ratio to 98% -- what is the new effective access time?
      <!-- .element: class="fragment" data-fragment-index="2" -->
      * 0.98 x 120 + 0.02 x 220 = 122 ns -- just a 13% improvement
      <!-- .element: class="fragment" data-fragment-index="3" -->
      * (Intel 80486 had 32 registers and claimed a 98% hit ratio)
      <!-- .element: class="fragment" data-fragment-index="4" -->


## Multilevel Page Tables

<p class="right">
  <img src="mpts.png" />
</p>

Most modern systems can support very large ($2^{32}$, $2^{64}$) address spaces,
leading to very large PTs which we don't really want to keep all of in main
memory.

Solution is to split the PT into several sub-parts, e.g., two, and then page the
page table:
  * Divide the page number into two parts, e.g., 20 bit __page number__, 12 bit
    __page offset__
  * Then divide the page number into __outer__ and __inner__ parts of 10 bits
    each


## Example: VAX

A 32 bit architecture with 512 byte pages:
  * Logical address space divided into 4 sections of $2^{30}$ bytes
  * Top 2 address bits designate __section__
  * Next 21 bits designate __page__ within section
  * Final 9 bits designate __page offset__
  * For a VAX with 100 pages, one level PT would be 4MB; with sectioning, it's
    1MB

For 64 bit architectures, two-level paging is not enough: add further levels.
  * For 4kB pages need $2^{52}$ entries in PT using 1 level PT
  * For 2 level PT with 32 bit outer PT, we'd still need 16GB for the outer PT

Even some 32 bit machines have > 2 levels: SPARC (32 bit) has 3 level paging
scheme; 68030 has 4 level paging

Note:
Calculate the performance effect on the previous example with a 4 level PT
(5. 0.98 × 120ns + 0.02 × 520ns = 128ns)-- 28% slowdown because the TLB saves
the day


## Example: x86

<p class="center">
  <img style="width:35%; padding-right:3em" src="x86pdir.png" />
  <img style="width:35%" src="x86ptab.png" />
</p>

Page size is 4kB or 4MB. First lookup to the __page directory__, indexed using
top 10 bits. The page directory address is stored in an internal processor
register (`cr3`). The lookup results (usually) in the address of a page table.
Next 10 bits index the __page table__, retrieving the __page frame address__.
Finally, add in the low 12 bits as the __page offset__. Note that the page
directory and page tables are exactly one page each themselves (not by
accident).


## Protection Issues

Associate __protection bits__ with each page, kept in page tables (and TLB),
e.g. one bit for read, one for write, one for execute (`RWX`). Might also
distinguish whether may only be accessed
when executing in kernel mode, e.g.

<p class="center">
  <img src="pte.png" />
</p>

As the address goes through the page hardware, can check protection bits--
though note this only gives _page granularity_ protection, not byte granularity.

Any attempt to violate protection causes hardware trap to operating system code
to handle. The entry in the TLB will have a valid/invalid bit indicating whether
the page is mapped into the process address space. If invalid, trap to the OS
handler to map the page.

Can do lots of interesting things here, particularly with regard to sharing,
virtualisation, ...


## Shared Pages

Another advantage of paged memory is code/data sharing, for example:
  * Binaries: editor, compiler etc.
  * Libraries: shared objects, DLLs.
So how does this work?
  * Implemented as two logical addresses which map to one physical address.
  * If code is re-entrant (i.e. stateless, non-self modifying) it can be easily
    shared between users.
  * Otherwise can use copy-on-write technique:
      * mark page as read-only in all processes.
      * if a process tries to write to page, will trap to OS fault handler.
      * can then allocate new frame, copy data, and create new page table
        mapping.
  * (May use this for lazy data sharing too)

Requires additional book-keeping in OS, but worth it, e.g. many hundreds of MB
shared code on this laptop. (Though nowadays, see unikernels!)


----

# Virtual Memory

* Paged Virtual Memory
* __Virtual Memory__
    * __Demand Paging Details__
    * __Page Replacement__
    * __Page Replacement Algorithms__
+ Performance


## Virtual Memory (VM)

_Virtual addressing_ allows us to introduce the idea of __virtual memory__
  * Already have valid or invalid page translations; introduce  "non-resident
    designation and put such pages on a non-volatile backing store
  * Processes access non-resident memory just as if it were "the real thing".

__Virtual memory__ (VM) has several benefits:
  * __Portability__: programs work regardless of how much actual memory present;
    programs can be larger than physical memory
  * __Convenience__: programmer can use e.g. large sparse data structures with
    impunity; less of the program needs to be in memory at once, thus
    potentially more efficient multi-programming, less IO loading/swapping
    program into memory
  * __Efficiency__: no need to waste (real) memory on code or data which isn't
    used (e.g., error handling)


## VM Implementation

VM is typically implemented via demand paging:
  * Programs (executables) reside on disk
  * To execute a process we load pages in on demand; i.e. as and when they are
    referenced
  * Also get demand segmentation, but rare (eg., Burroughs, OS/2) as it's more
    difficult (segment replacement is much harder due to segments having
    variable size)


## Demand Paging Details

When loading a new process for execution:
  * create its address space (page tables, etc)
  * mark PTEs as either invalid or non-resident
  * add PCB to scheduler

Then whenever we receive a page fault, check PTE:
  * if due to invalid reference, kill process
  * otherwise due to non-resident page, so "page in" the desired page:
      * find a free frame in memory
      * initiate disk IO to read in the desired page
      * when IO is finished modify the PTE for this page to show that it is now
        valid
      * restart the process at the faulting instruction


## Demand Paging: Issues

Above process  makes the fault invisible to the process, but:
  * Requires care to save process state correctly on fault.
  * Can be particularly awkward on a CPU with pipelined decode as we need to
    wind back (e.g., MIPS, Alpha).
  * Even worse on on CISC CPU where single instruction can move lots of data,
    possibly across pages -- we can't restart the instruction so rely on help
    from microcode (e.g., to test address before writing). Can possibly use
    temporary registers to store moved data
  * Similar difficulties from auto-increment/auto-decrement instructions, e.g.,
    ARM
  * Can even have instructions and data spanning pages, so multiple faults per
    instruction; though __locality of reference__ tends to make this infrequent

Scheme described above is pure demand paging: don't bring in pages until needed
so get lots of page faults and IO when process begins; hence many real systems
explicitly load some core parts of the process first.


## Page Replacement

To page in from disk, we need a free frame of physical memory to hold the data
we're reading in-- but in reality, the size of physical memory is limited so
either:
  * discard unused pages if total demand for pages exceeds physical memory size
  * or swap out an entire process to free some frames

Modified algorithm: on a page fault we
  1. locate the desired replacement page on disk
  2. select a free frame for the incoming page:
      1. if there is a free frame use it, otherwise select a victim page to
         free,
      2. then write the victim page back to disk, and
      3. finally mark it as invalid in its process page tables
  3. read desired page into the now free frame
  4. restart the faulting process

...thus, having no frames free effectively doubles the page fault service time


## Page Replacement

Can reduce overhead by adding a "dirty" bit to PTEs
  * Can allow us to omit step (2.2) above by only writing out page was modified,
    or if page was read-only (e.g., code)

How do we choose our victim page?
  * A key factor in an efficient VM system: evicting a page that we'll need in a
    few instructions time can get us into a really bad condition
  * We want to ensure that we get few page faults overall, and that any we do
    get are relatively quick to satisfy

We will now look at a few __page replacement algorithms__:
  * All aim to minimise page fault rate
  * Candidate algorithms are evaluated by (trace driven) simulation using
    reference strings


## Page Replacement Algorithms

### First-In First-Out (FIFO)

Keep a queue of pages, discard from head. Performance is hard to predict as
we've no idea whether replaced page will be used again or not: eviction is
independent of page use frequency. In general this is very simple but pretty
bad:
  * Can actually end up discarding a page currently in use, causing an immediate
    fault and next in queue to be replaced -- really slows system down
  * Possible to have more faults with increasing number of frames (__Belady's
    anomaly__)

### Optimal Algorithm (OPT)

Replace the page which will not be used again for
longest period of time. Can only be done with an oracle or in hindsight, but
serves as a good baseline for other algorithms


## Least Recently Used (LRU)

Replace the page which has not been used for the longest amount of time.
Equivalent to OPT with time running backwards. Assumes that the past is a good
predictor of the future. Can still end up replacing pages that are about to be
used.

Generally considered  quite a good replacement algorithm, though may require
substantial hardware assistance.

But! How do we determine the LRU ordering?


## Implementing LRU: Counters

  * Give each PTE a time-of-use field and give the CPU a logical clock (counter)
  * Whenever a page is referenced, its PTE is updated to clock value
  * Replace page with smallest time value

Problems:
  * Requires a search to find minimum counter value;
  * Adds a write to memory (PTE) on every memory reference
  * Must handle clock overflow

Impractical on a standard processor


## Implementing LRU: Page Stack

  * Maintain a stack of pages (doubly linked list) with most-recently used (MRU)
    page on top
  * Discard from bottom of stack

Problem:
  * Requires changing (up to) 6 pointers per [new] reference (max 6 pointers)
  * This is very slow without extensive hardware support

Also impractical on a standard processor


## Approximating LRU

Many systems have a reference bit in the PTE, initially zeroed by OS, and then
set by hardware whenever the page is touched. After time has passed, consider
those pages with the bit set to be __active__ and implement __Not Recently
Used__ (NRU) replacement:
  * Periodically (e.g. 20ms) clear all reference bits
  * When choosing a victim to evict, prefer pages with clear reference bits
  * If also have a __modified__ or __dirty bit__ in the PTE, can use that too

| Referenced? | Dirty? | Comment                        |
| ----------- | ------ | -------                        |
| no          | no     | best type of page to replace   |
| no          | yes    | next best (requires writeback) |
| yes         | no     | probably code in use           |
| yes         | yes    | bad choice for replacement     |


## Improving the Approximation

Instead of just a single bit, the OS:
  * Maintains an 8-bit value per page, initialised to zero
  * Periodically (e.g. 20ms) shifts reference bit onto high order bit of the
    byte, and clear reference bit

Then select lowest value page (or one of) to replace
  * Keeps the history for the last 8 clock sweeps
  * Interpreting bytes as `u_int`s, then LRU page is _min(add bits)_
  * May not be unique, but gives a candidate set


## Further Improvment: Second-chance FIFO

<p class="center" style="width:65%">
  <img src="clock.png"/>
</p>

  * Store pages in queue as per FIFO
  * Before discarding head, check reference bit
  * If reference bit is 0, discard else reset reference bit, and give page a
    second chance (add it to tail of queue)

Guaranteed to terminate after at most one cycle, with the worst case having the
second chance devolve into a FIFO if all pages are referenced. A page given a
second chance is the last to be replaced.


## Implementing Second-chance FIFO

Often implemented with a circular queue and a current pointer; in this case
usually called __clock__.

If no hardware is provided, reference bit can emulate:
  * to clear "reference bit", mark page no access
  * if referenced then trap, update PTE, and resume
  * to check if referenced, check permissions
  * can use similar scheme to emulate modified bit


## Other Replacement Schemes

__Counting Algorithms__: keep a count of the number of references to each page
  * __Least Frequently Used__ (LFU): replace page with smallest count
      * Takes no time information into account
      * Page can stick in memory from initialisation
      * Need to periodically decrement counts
  * __Most Frequently Used__ (MFU): replace highest count page
      * Low count indicates recently brought in


## Page Buffering Algorithms

  * Keep a minimum number of victims in a free pool
  * New page read in before writing out victim, allowing quicker restart of
    process
  * Alternative: if disk idle, write modified pages out and reset dirty bit
      * Improves chance of replacing without having to write dirty page

(Pseudo) MRU: Consider accessing e.g. large array.
  * The page to replace is one application has just finished with, i.e. most
    recently used
  * Track page faults and look for sequences
  * Discard the kth in victim sequence

__Application-specific__: stop trying to second guess what's going on and
provide hook for application to suggest replacement, but must be careful with
denial of service


----

# Performance

* Paged Virtual Memory
* Virtual Memory
+ __Performance__
    + __Frame Allocation__
    + __Thrashing__
    + __Working Set__
    + __Pre-paging__


## Performance Comparison

<p class="right" style="width:60%; margin-left:2em">
  <img src="page-replacement.png" />
</p>

This plot shows page-fault rate against number of physical frames for a
pseudo-local reference string (note offset _x_ origin). We want to minimise area
under curve. FIFO could exhibit _Belady's Anomaly_ (but doesn't here). Can see
that getting frame allocation right has major impact -- much more than which
algorithm you use!


## Frame Allocation

A certain fraction of physical memory is reserved per-process and for core OS
code and data. Need an allocation policy to determine how to distribute the
remaining frames. Objectives:
  * Fairness (or proportional fairness)?
      * E.g. divide $m$ frames between $n$ processes as $m/n$, remainder in
        free pool
      * E.g. divide frames in proportion to size of process (i.e. number of
        pages used)
  * Minimize system-wide page-fault rate?
      * E.g. allocate all memory to few processes
  * Maximize level of multiprogramming?
      * E.g. allocate min memory to many processes

Could also allocate taking process priorities into account, since high-priority
processes are supposed to run more readily. Could even care which frames we give
to which process ("page colouring")


## Frame Allocation: Global Schemes

Most page replacement schemes are global: all pages considered for
replacement.
  * Allocation policy implicitly enforced during page-in:
  * Allocation succeeds iff policy agrees
  * _Free frames_ often in use so steal them!

For example, on a system with 64 frames and 5 processes:
  * If using fair share, each processes will have 12 frames, with four left over
    (maybe).
  * When a process dies, when the next faults it will succeed in allocating a
    frame
  * Eventually all will be allocated.
  * If a new process arrives, need to steal some pages back from the existing
    allocations


## Frame Allocation: Comparison to Local

Also get __local page replacement schemes__: victim always chosen from within
process.

In global schemes the process cannot control its own page fault rate, so
performance may depend  entirely on what other processes page in/out

In local schemes, performance depends only on process behaviour, but this can
hinder progress by not making available less/unused pages of memory

Global are optimal for throughput and are the most common


## The Risk of _Thrashing_

<p class="right" style="width:45%;margin-left:2em">
  <img src="thrashing.png"/>
</p>

More processes entering the system causes the __frames-per-process__ allocated
to reduce. Eventually we hit a wall: processes end up stealing frames from each
other, but then need them back so fault. Ultimately the number of runnable
processes plunges.

A process can _technically_ run with minimum-free frames available but will have
a very high page fault rate. If we're very unlucky, OS monitors CPU utilisation
and increases level of multiprogramming if utilisation is too low: machine dies.

Avoid thrashing by giving processes as many frames as they "need", and if we
can't, we must reduce the MPL -- a better page-replacement algorithm will not
help.


## Locality of Reference

<p class="right" width="150%">
  <img src="missadr2.png"/>
</p>

In a short time interval, the locations referenced by a process tend to be
grouped into a few regions in its address space.

+ procedure being executed
+ sub-procedures
+ data access
+ stack variables

Note: demonstrate locality in both space and time.


## Avoiding Thrashing

We can use the locality of reference principle to help determine how many frames
a process needs:
  + define the Working Set (Denning, 1967)
    + set of pages that a process needs in store at “the same time” to make any
      progress
  + varies between processes and during execution
  + assume process moves through phases
  + in each phase, get (spatial) locality of reference
  + from time to time get phase shift


## Avoiding Thrashing

Then OS can try to prevent thrashing by maintaining sufficient pages for current
phase:
+ sample page reference bits every e.g. 10ms
+ if a page is "in use", say it's in the working set
+ sum working set sizes to get total demand D
+ if $D > m$ we are in danger of thrashing
+ In general, a working set can be used as a scheme to determine allocation for
  each process.


## Calculation of Working Set

+ Define window size $\Delta$ of most recent page references
+ If a page is "in use" it is in the working set
+ Gives an approximation to locality of program
+ Given the size of the working set for each process $WSS_i$, can compute total
  frame demand $D$
+ If $D > m$ we are in danger of thrashing -- suspend a process

This optimises CPU util but has the need to compute $WSS$ (moving window across
stream). Can approximate with periodic timer and some page reference script.
After some number of intervals (i.e., of bits of state) consider pages with
count < 0 to be in WS.


## Pre-paging

+ Pure demand paging causes a large number of PF when process starts.

+ Can remember the WS for a process and pre-page the required frames when
  process is resumed (e.g. after suspension)

+ When process is started can pre-page by adding its frames to free list

+ Increases IO cost: How do we select a page size (given no hardware
  constraints)?


## Page Sizes

+ Trade-off the size of the PT and the degree of fragmentation as a result

+ Typical values are 512Bytes to 16KBytes -- but should be reduce the numbers of
  queries, or ensure that the window is covered.

+ Larger page size means fewer page faults
    + Historical trend towards larger page sizes
    + Eg., 386: 4K, 68030: 256 bytes to 32K

So, a page of 1K, 56ms for 2 pages of 512B but smaller page allows us to watch
locality more accurately. Page faults remain costly because CPU and memory much
much faster than disk.


## Page Sizes

Introduce second level cache? [and so on?] Today many processors (e.g. alpha,
x86, ARM) have multiple page sizes: tricky for O/S to use ... benefits for TLB
(and probably page table size).

* Not so many options for MPTs; but recall GPTs and CPTs.

* Partial sub-block TLBs are what are really required.


----

# Summary

* Paged Virtual Memory
    * Concepts
    * Pros and Cons
    * Page Tables
    * Translation Lookaside Buffer (TLB)
    * Protection & Sharing
* Virtual Memory
    * Demand Paging Details
    * Page Replacement
    * Page Replacement Algorithms
+ Performance
    + Frame Allocation
    + Thrashing
    + Working Set
    + Pre-paging
