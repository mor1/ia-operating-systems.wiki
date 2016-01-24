# Segmentation


<img src="segmentation.png" />

• User prefers to view memory as a set of segments of no particular size, with no particular ordering
1. corresponds to modular approach to system/prog development
2. length of seg dep on the complexity of function eg sqrt
• Segmentation supports this user-view of memory — logical address space is a collection of (typically disjoint) segments.
• Segments have a name (or a number) and a length — addresses specify segment
and offset
1. user specifies seg name+o↵set, compiler translates (or os MULTICS)
2. alternatively user gives segno,o↵set and os translates
• Contrast with paging where user is unaware of memory structure (all managed invisibly).
1. logical address is thus a tuple (seg,offset)
2. e.g. compiler might construct separate segs for global vars,
procedure call stack, code for each proc/func, local vars
for each proc/func.
3. e.g. arrays might be allocated their own segments etc
4. loader takes each segment and maps it to a physical
segment number



## Implementing Segments

| Segment | Access | Base | Size | Others! |
| ------- | ------ | ---- | ---- | ------- |
| &nbsp;  |        |      |      |         |
| &nbsp;  |        |      |      |         |

Maintain a segment table for each process:
• If program has a very large number of segments then the table is kept in memory, pointed to by ST base register STBR
• Also need a ST length register STLR since number of segs used by di↵erent programs will di↵er widely
• The table is part of the process context and hence is changed on each process switch.
1. This table is also logically accessed on each memory reference, so speed is critical
Algorithm:
1. Program presents address (s, d).
Check that s < STLR. If not, fault
2. Obtain table entry at reference s+ STBR, a tuple
of form (bs, ls)
3. If 0  d < ls then this is a valid address at location (bs, d), else fault
(a) The two operations bsd and 0  d < ls can be done simultaneously to save time
(b) Still requires 2 memory refs per reference — so we need to do something
(c) Use a set of associative registers to hold most recently used ST entries
(d) Similar performance gains to the TLB description earlier


## Sharing and Protection

 Big advantage of segmentation is that protection is per segment; i.e. corresponds to logical view.
• Protection bits associated with each ST entry checked in usual way
• e.g. instruction segments (should be non-self modifying!) thus protected against writes etc.
• e.g. place each array in own seg ) array limits checked by hardware
1. Protects data from execution
2. Place each array in own seg ) array limits checked by h/w
• Segmentation also facilitates sharing of code/data
– each process has its own STBR/STLR
– sharing is enabled when two processes have entries for the same physical locations.
– for data segments can use copy-on-write as per paged case.
1. Sharing occurs at segment level, and each has own protection bits
2. Can also share only parts of progs, e.g. C library
• Several subtle caveats exist with segmentation — e.g. jumps within shared code.
1. A jump is specified as a condition + transfer address which is specified as a segment + o↵set.
2. the segment will of course be this segment
3. thus all programs using this shared segment must refer to
it using the same segment number or else they will get
confused.
4. thus C lib - can’t have one process giving it seg 17 and
another seg 4
5. as number of users sharing segment grows, so does
di culty of finding a common shared seg number.
6. Solution: specify branches as PC-relative or relative to a
register containing the current segment number.
7. Read only segs which contain no pointers may be shared
with di↵erent seg numbers.


## Sharing Segments

<img src="sharing-segs.png" />

Sharing segments:
[SAFE]
• wasteful (and dangerous) to store common information on shared segment in each process segment table
• assign each segment a unique System Segment Number (SSN)
• process segment table simply maps from a Process Segment Number (PSN) to SSN



## External Fragmentation Returns\ldots

• Long term scheduler must find spots in memory for all segments of a program.
• Problem now is that segs are of variable size ) leads to fragmentation.
1. Usually resolved with best/first fit algorithm
2. External frag may cause process to have to wait for
su cient space
3. Compaction can be used in cases where a process would
be delayed
• Tradeo↵ between compaction/delay depends on average segment size
• Extremes: each process 1 seg — reduces to variable sized partitions
• Or each byte one seg separately relocated — quadruples memory use!
• Fixed size small segments ⌘ paging!
• In general with small average segment sizes,
external fragmentation is small.
1. analogy with packing suitcases into boot of car - lots of small ones more likely to fit.


## Segmentation versus Paging

1. Protection, Sharing, Demand <foo>ing are all per segment / page depending on scheme.
2. For prot and sharing, would like it per logical entity (viz. per segment).
3. For allocation and demand access (and, in fact, certain types of sharing (COW stu↵)), we prefer paging because:
• allocation is easier.
• cost of sharing/demand loading is minimised.

|              | logical view | allocation |
| ------------ | ------------ | ---------- |
| segmentation | good         | bad        |
| paging       | bad          | good       |


) try combined scheme.
• E.g. paged segments (Multics, OS/2)
– divide each segment si into k = dli/2ne pages,
where li is the limit (length) of the segment.
– have page table per segment.
8 high hardware cost / complexity.
8 not very portable.
• E.g. software segments (most modern OSs)
– consider pages [m,...,m+l] to be a segment.
– OS must ensure protection / sharing kept
consistent over region.
8 loss in granularity.
4 relatively simple / portable.
1. Want best of both worlds (as always).
2. Paging definitely easier (although pot. wasteful internally) for
allocation.
3. “Segments” nice for things like text/data for process (and for
each shared library).
4. IMO, main reason (h/w) segments lost out is because of
portability — can do s/w segments with just paging h/w, but cannot do “s/w paging” with segmentation hardware [at least not easily].
5. Note: modern h/w often does have support for ’segments’ in the sense of “user/kernel” or perhaps (VAX) P0, P1, S0.


## Summary (1 of 2)

Old systems directly accessed [physical] memory, which caused some problems, e.g.
• Contiguous allocation:
– need large lump of memory for process
– with time, get [external] fragmentation ) require expensive compaction
• Address binding (i.e. dealing with absolute addressing):
– “int x; x = 5;” ! “movl $0x5, ????” – compile time ) must know load address.
– load time ) work every time.
– what about swapping?
• Portability:
– how much memory should we assume a
“standard” machine will have?
– what happens if it has less? or more?
Can avoid lots of problems by separating concept of logical (or virtual) and
physical addresses.
1. first done in 1962 on the Atlas computer (Ferranti + Manchester U).
2. 100% penetration into today’s machines (though sometimes is configurable, e.g. StrongARM (but no cache!), nearly any RISC).
3. ? mention Needham’s comment “every problem in computer science can be solved by an extra level of indirection”.


## Summary (2 of 2)

<img src="mmu.png" />

1. Run time mapping of logical to physical addresses is done by the Memory Management Unit (MMU) hardware
2. We call these logical addresses virtual addresses.
Run time mapping from logical to physical addresses performed by special hardware (the MMU).
If we make this mapping a per process thing then:
• Each process has own address space.
• Allocation problem split:
– virtual address allocation easy.
– allocate physical memory ‘behind the scenes’.
• Address binding solved:
– bind to logical addresses at compile-time.
– bind to real addresses at load time/run time. Modern operating systems use paging hardware and
fake out segments in software.
1. NB: if this is per process, then need to context switch all the address space stu↵.
2. This can cost us a lot (see later).

## Segments: spin offs

The modules which make up a program can become separate segments. What advantages are there to such an approach?
• no need to link all the segments together to produce a contiguous address space
• a program becomes a main module and a set of references to other modules
• segments never accessed in a run need never be loaded – coverage
• not all segments of a process need to be loaded at the same time, only those currently being accessed – the module working set
• simple sharing of code and data
• each segment can have di↵erent access rights Problems:
• module initialisation code causes all modules to be accessed: total coverage
• modules must be version stamped - problems of
out of date programs • per module data


## Dynamic Loading \& Linking

• Relatively new appearance in OS (early 80’s)
• Allows a compiled binary to invoke, at runtime,
routines which are dynamically linked.
1. viz. at runtime if a routine is invoked which is part of the dynamically linked code, this will be implemented as a call into a set of stubs
2. Called shared objects or shared libraries on Unices; called dynamically linked libraries (DLLs) on Win X.
• Typically implemented by set of stub routines and a dynamic linker.
1. Stubs check whether routine has been loaded
2. If not then the linker loads the routine (if necessary) and
replaces stub code by the required routine.
3. If sharing a library, need to solve address binding problem
for library also . . .
• Needs O/S support because libraries can be shared between multiple processes (and O/S is only part of system that knows where all the processes and libraries are . . . ).
• NB: Shared libs must be stateless or concurrency safe or copy on write
• Benefits:
1. Reduces size of binaries (on disk & in memory).
2. Increased flexibility: e.g. a bug in system
libraries can be fixed without requiring all third
party binaries to be relinked.
3. Also get modularity / overlay support
1. Size: previously every binary would contain copy of lots of routines. Even when loaded, since no easy way to reverse engineer what the hell is going on.
2. Flexibility: need to be careful about versions. Hence shared libraries include (typically) major and minor version numbers.
3. Only load what you [currently] need: e.g. graphics drivers for Quake II. Sort-of second guessing the OSes paging subsystem (see later).

## Dynamic Loading

Dynamic Loading
• At runtime a routine is loaded when first invoked
• The dynamic loader performs relocation on the fly
• It is the responsibility of the user to implement loading
• OS may provide library support to assist user


## Summary


Important considerations when comparing di↵erent memory management schemes
• Hardware support:
1. simple base reg enough for partitioning
2. segmentation and paging need large tables
• Performance
1. the more complex the alg, the greater the number of lookups per ref
2. simple schemes — simple addition to base
3. complex schemes require hardware support/caches
• Fragmentation
1. can increase degree of multiprogramming by increasing no of procs in memory
2. fixed size allocation units ) internal frag
3. variable sized ) external frag
• Relocation
1. can solve external frag, but has high cost
2. requires that logical addresses be computed dynamically 3. cannot work with load time relocation
• Swapping
