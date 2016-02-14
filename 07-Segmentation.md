# [07] Segmentation


## Outline

+ Segmentation
    + An Alternative to Paging
+ Implementing Segments
    + Segment Table
    + Lookup Algorithm
+ Protection and Sharing
    + Sharing Subtleties
    + External Fragmentation
+ Segmentation vs Paging
    + Comparison
    + Combination
+ Summary
+ Extras
    + Dynamic Linking & Loading


----

# Segmentation

+ __Segmentation__
    + __An Alternative to Paging__
+ Implementing Segments
+ Protection and Sharing
+ Segmentation vs Paging
+ Summary
+ Extras


## An Alternative to Paging

<p class="right">
  <img src="segmentation.png" />
</p>

View memory as a set of segments of no particular size, with no particular
ordering

This corresponds to typical modular approaches taken to program development

The length of a segment depends on the complexity of the function (e.g.,
`sqrt`)


## What is a Segment?

Segmentation supports the user-view of memory that the logical address space
becomes a collection of (typically disjoint) segments

Segments have a **name** (or a **number**) and a **length**. Addresses specify
**segment**, and **offset** within segment

To access memory, user program specifies _segment + offset_, and the compiler
(or, as in MULTICS, the OS) translates, in contrast to paging where the user is
unaware of the memory structure and everything is managed invisibly

With paging, the user is unaware of memory structure &mdash; everything is managed
invisibly


----

# Implementing Segments

+ Segmentation
+ __Implementing Segments__
    + __Segment Table__
    + __Lookup Algorithm__
+ Protection and Sharing
+ Segmentation vs Paging
+ Summary
+ Extras


## Implementing Segments

Logical addresses are pairs, (`segment`, `offset`)

For example, the compiler might construct distinct segments for global
variables, procedure call stack, code for each procedure/function, local
variables for each procedure/function

Finally the loader takes each segment and maps it to a physical segment number


## Implementing Segments

| Segment | Access | Base | Size | Others! |
| ------- | ------ | ---- | ---- | ------- |
| &nbsp;  |        |      |      |         |
| &nbsp;  |        |      |      |         |

Maintain a __Segment Table__ for each process:

  * If there are too many segments then the table is kept in memory, pointed to
    by __ST Base Register__ (STBR)
  * Also have an __ST Length Register__ (STLR) since the number of segments used
    by diferent programs will diverge widely
  * ST is part of the process context and hence is changed on each process
    switch
  * ST logically accessed on each memory reference, so speed is critical


## Implementing Segments: Algorithm

1. Program presents address $(s, d)$.
2. If `$s \geq$` STLR then give up
2. Obtain table entry at reference `$s$`+STBR, a tuple of form $(b_s, l_s)$
3. If $0 \leq d < l_s$ then this is a valid address at location $(b_s, d)$, else
   fault

----

* The two operations $b_s,d$ and $0 \leq d < l_s$ can be done simultaneously to
  save time
* Still requires 2 memory references per lookup though, so care needed
* E.g., Use a set of associative registers to hold most recently used ST entries
* Similar performance gains to the TLB description earlier


----

# Protection and Sharing

+ Segmentation
+ Implementing Segments
+ __Protection and Sharing__
    + __Sharing Subtleties__
    + __External Fragmentation__
+ Segmentation vs Paging
+ Summary
+ Extras


## Protection

Segmentation's big advantage is to provide protection between components

That protection is provided _per segment_; i.e. it corresponds to the logical
view

__Protection bits__ associated with each ST entry checked in usual way, e.g.,
instruction segments should not be self-modifying, so are protected against
writes

Could go further &mdash; e.g., place every array in its own segment so that array
limits can be checked by the hardware


## Sharing

Segmentation also facilitates sharing of code/data:
+ Each process has its own STBR/STLR
+ Sharing is enabled when two processes have entries for the same physical
  locations
+ Sharing occurs at segment level, with each segment having own protection bits
  + For data segments can use copy-on-write as per paged case
+ Can share only parts of programs, e.g., C library but there are subtleties


## Sharing: Subtleties

+ For example, jumps within shared code
  + Jump  specified as a condition + transfer address, i.e., (`segment`,
    `offset`)
  + Segment is (of course) this one
  + Thus all programs sharing this segment must use the same number to refer to
    it, else confusion will result
  + As the number of users sharing a segment grows, so does difficulty of
    finding a common shared segment number
  + Thus, specify branches as PC-relative or relative to a register containing
    the current segment number
  + (Read only segments containing no pointers may be shared with different seg
    numbers)


## Sharing Segments

<p class="center">
  <img src="sst.png" />
</p>

  * Wasteful (and dangerous) to store common information on shared segment in
    each process segment table
  * Assign each segment a unique __System Segment Number__ (SSN)
  * __Process Segment Table__ simply maps from a __Process Segment Number__
    (PSN) to SSN


## External Fragmentation Returns

Long term scheduler must find spots in memory for all segments of a program.
Problem is that segments are variable size &mdash; thus, we must handle
__fragmentation__

1. Usually resolved with best/first fit algorithm
2. External frag may cause process to have to wait for sufficient space
3. Compaction can be used in cases where a process would be delayed

Tradeoff between compaction/delay depends on average segment size
  * Each process has just one segment reduces to variable sized partitions
  * Each byte has its own segment separately relocated quadruples memory use!
  * Fixed size small segments is equivalent to paging!
  * Generally, with small average segment sizes, external fragmentation is small
    &mdash; more likely to make things fit with lots of small ones (box packing)


----

# Segmentation vs Paging

+ Segmentation
+ Implementing Segments
+ Protection and Sharing
+ __Segmentation vs Paging__
    + __Comparison__
    + __Combination__
+ Summary
+ Extras


## Segmentation versus Paging

+ Protection, Sharing, Demand etc are all per segment or page, depending on
  scheme
+ For __protection and sharing__, easier to have it per logical entity, i.e.,
  per segment
+ For __allocation and demand access__ (and, in fact, certain types of sharing
  such as COW), we prefer paging because:
   * Allocation is easier
   * Cost of sharing/demand loading is minimised

<br />

|              | logical view | allocation |
| ------------ | ------------ | ---------- |
| segmentation | good         | bad        |
| paging       | bad          | good       |


## Combining Segmentation and Paging

1. __Paged segments__, used in Multics, OS/2
   + Divide each segment `$s_i$` into `$k = \lceil{(l_i/2^n)}\rceil$` pages,
     where $l_i$ is the limit (length) of the segment
   + Provision one page table per segment
   + Unfortunately: high hardware cost and complexity; not very portable
2. __Software segments__, used in most modern OSs
   + Consider pages $[m,...,m+l]$ to be a segment
   + OS must ensure protection and sharing kept consistent over region
   + Unfortunately, leads to a loss of granularity
   + However, it is relatively simple and portable

Arguably, main reason hardware segments lost is portability: you can do software
segments with just paging hardware, but cannot (easily) do software paging with
segmentation hardware


----

# Summary

+ Segmentation
+ Implementing Segments
+ Protection and Sharing
+ Segmentation vs Paging
+ __Summary__
+ Extras


## Summary: Virtual Addressing

  * Direct access to physical memory is not great as have to handle:
      * Contiguous allocation: need a large lump, end up with external
        fragmentation
      * Address binding: handling absolute addressing
      * Portability: how much memory does a "standard" machine have?
  * Avoid problems by separating concepts of virtual (logical) and physical
    addresses (Atlas computer, 1962)
  * Needham's comment "_every problem in computer science can be solved by an
    extra level of indirection_"


## Summary: Virtual to Physical Address Mapping

<p class="center" style="width:45%">
  <img src="mmu.png" />
</p>

  * Runtime mapping of logical to physical addresses handled by the MMU. Make
    mapping per-process, then:
      * Allocation problem split:
          * Virtual address allocation easy
          *  Allocate physical memory 'behind the scenes'
      * Address binding solved:
          * Bind to logical addresses at compile-time
          * Bind to real addresses at load time/run time
  * Modern operating systems use paging hardware and fake out segments in
    software


## Summary: Implementation Considerations

  * __Hardware support__
      * Simple base reg enough for partitioning
      * Segmentation and paging need large tables
  * __Performance__
      * Complex algorithms need more lookups per reference plus hardware support
      * Simple schemes preferred eg., simple addition to base
  * __Fragmentation__: internal/external from fixed/variable size allocation
    units
  * __Relocation__: solves external fragmentation, at high cost
      * Logical addresses must be computed dynamically, doesn't work with load
        time relocation
  * __Swapping__: can be added to any algorithm, allowing more processes to
    access main memory
  * __Sharing__: increases multiprogramming but requires paging or segmentation
  * __Protection__: always useful, necessary to share code/data, needs a couple
    of bits


----

# Extras

+ Segmentation
+ Implementing Segments
+ Protection and Sharing
+ Segmentation vs Paging
+ Summary
+ __Extras__
    + __Dynamic Linking & Loading__


## Dynamic Linking

Relatively new appearance in OS (early 80's). Uses _shared objects/libraries_
(Unix), or _dynamically linked libraries_ (DLLs; Windows). Enables a compiled
binary to invoke, at runtime, routines which are dynamically linked:

  * If a routine is invoked which is part of the dynamically linked code, this
    will be implemented as a call into a set of stubs
  * Stubs check if routine has been loaded
  * If not, linker loads routine (if necessary) and replaces stub code by
    routing
  * If sharing a library, the address binding problem must also be solved,
    requiring OS support: in the system, only the OS knows which libraries are
    being shared among which processes
  * Shared libs must be stateless or concurrency safe or copy on write

Results in smaller binaries (on-disk and in-memory) and increase flexibility
(fix a bug without relinking all binaries)


## Dynamic Loading

  * At runtime a routine is loaded when first invoked
  * The dynamic loader performs relocation on the fly
  * It is the responsibility of the user to implement loading
  * OS may provide library support to assist user


----

# Summary

+ Segmentation
    + An Alternative to Paging
+ Implementing Segments
    + Segment Table
    + Lookup Algorithm
+ Protection and Sharing
    + Sharing Subtleties
    + External Fragmentation
+ Segmentation vs Paging
    + Comparison
    + Combination
+ Summary
+ Extras
    + Dynamic Linking & Loading
