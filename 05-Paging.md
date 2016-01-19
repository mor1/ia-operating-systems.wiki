# Paging


## Structure of the Page Table


Different kinds of hardware support can be provided: • Simplest case: set of dedicated relocation registers
– one register per page
– OS loads the registers on context switch
1. e.g. PDP-11 16 bit address, page 8K ⇒ 8 page table
registers (216/8192 = 8).
2. each memory reference goes through these so they
must be fast
– fine if the page table is small. . . but what if have large number of pages ?
1. fine for up to 256 entries, but typically allow O(106) entries
• Alternatively keep page table in memory
– only one register needed in MMU (page table base register (PTBR))
– OS switches this when switching process • Problem: page tables might still be very big.
– can keep a page table length register (PTLR) to indicate size of page table.
– or can use more complex structure (see later)

• Problem: need to refer to memory twice for every ‘actual’ memory reference. . .
⇒ use a translation lookaside buffer (TLB)


### TLB Operation

<img src="tlb.png" />

• On memory reference present TLB with logical memory address
• If page table entry for the page is present then get an immediate result
• If not then make memory reference to page tables, and update the TLB
1. typically 10% slower than direct memory ref
2. future refs to same page (hopefully due to locality of ref)
are quick


### TLB Issues

%%   \slidetitle{TLB Issues}

%%   \begin{itemize}

%%   \item Updating TLB may be difficult if it is full:  need to
%%     discard some reference.
%%     \begin{notes}
%%       \begin{mymode}
%%       \item different policies for discard - typically LRU on page entry
%%       \end{mymode}
%%     \end{notes}
%%   \item Context switch may requires TLB flush so that next
%%     process doesn't use wrong page table entries.
%%   \item Today many TLBs support process tags to improve performance.
%%   \item Hit ratio defined to be percentage of time a page entry is found
%%     in TLB
%%   \item e.g.\ consider TLB search time of $20ns$, memory access time
%%     of $100ns$, and a hit ratio of 80\%
%%   \item[$\Rightarrow$] assuming one memory reference required for page
%%     table lookup, the \emph{effective} memory access time is
%%     $0.8 \times 120 +  0.2 \times 220 = 140 ns$.
%%   \item Increase hit ratio to 98\% gives effective access time of
%%     122ns --- only a 13\% improvement.
%%     \begin{notes}
%%       \begin{mymode}
%%       \item eg: MC68030 -- 22 entry TLB.
%%       \item 80486 32 regs (claim 98\% hit rate).
%%       \end{mymode}
%%     \end{notes}
%%   \end{itemize}
%% \end{slide}


## Multilevel Page Tables

<img src="multilevel-pts.png" />

  • Most modern systems can support very large (232, 264) address spaces.
1. page table becomes excessively large eg 32 bit log addr sp, page 4K
2. then page table size = 232/212 – over 1 million entries 3. don’t want all of this in main memory
• Solution – split page table into several sub-parts • Two level paging – page
the page table

1. divide page number into two sub parts eg with 20 bit page no (prev ex) and 12 bit page offset
2. page number becomes 2 10 bit page numbers – the ”outer” and ”inner” page table numbers
3. eg: vax – 32 bit arch, page size 512 bytes
4. process logical addr space divided into 4 sections of 230 bytes
5. top 2 address bits designate section
6. next 21 bits designate page within section, 9 bits of page offset
7. s:2,p:21,d:9 (silb p278)
8. vax proc with 100 pages – one level PT would be 4 MB large
9. with sectioning it is 1 MB
• For 64 bit architectures a two-level paging scheme
is not sufficient: need further levels.
1. for 4K pages need 252 entries in PT using 1 level PT
2. for 2 level PT with 32 bit outer PT, still need 16GB for
outer PT
• (even some 32 bit machines have > 2 levels).
1. SPARC (32 bit) has 3 level paging scheme
2. 68030 has 4 level paging
3. Alpha ???
4. How does this affect perfomance ? eg with 4 level PT and
prev ex
5. 0.98 × 120ns + 0.02 × 520ns = 128ns
6. Even with extra levels of lookup, TLB saves the day –
28% slowdown

### Example: x86

<img src="x86pdir.png" />

• Page size 4K (or 4Mb).
• First lookup is in the page directory: index using
most 10 significant bits.
• Address of page directory stored in internal
processor register (cr3).
• Results (normally) in the address of a page table.


### Example: x86 (2)

<img src="x86ptab.png" />

• Use next 10 bits to index into page table.
• Once retrieve page frame address, add in the offset
(i.e. the low 12 bits).
• Notice page directory and page tables are exactly one page each themselves.


## Protection Issues

<img src="pte.png" />

• Associate protection bits with each page – kept in page tables (and TLB).
• e.g. one bit for read, one for write, one for execute.
• May also distinguish whether may only be accessed
when executing in kernel mode, e.g.
• At the same time as address is going through page hardware, can check protection bits.
1. note - only gives page granularity protection - not to byte level
• Attempt to violate protection causes h/w trap to operating system code
• As before, have valid/invalid bit determining if the page is mapped into the process address space:
– if invalid ⇒ trap to OS handler
– can do lots of interesting things here, particularly with regard to sharing. . .


### Shared Pages

Another advantage of paged memory is code/data sharing, for example:
• binaries: editor, compiler etc.
• libraries: shared objects, dlls. So how does this work?
• Implemented as two logical addresses which map to one physical address.
• If code is re-entrant (i.e. stateless, non-self modifying) it can be easily shared between users.
• Otherwise can use copy-on-write technique:
– mark page as read-only in all processes.
– if a process tries to write to page, will trap to
OS fault handler.
– can then allocate new frame, copy data, and
create new page table mapping.
• (may use this for lazy data sharing too).
Requires additional book-keeping in OS, but worth it, e.g. over 40Mb of shared code on my linux box.


## Virtual Memory

• Virtual addressing allows us to introduce the idea of virtual memory:
– already have valid or invalid page translations; introduce new “non-resident” designation
– such pages live on a non-volatile backing store
– processes access non-resident memory just as if
it were ‘the real thing’.
• Virtual memory (VM) has a number of benefits:
– portability: programs work regardless of how much actual memory present
– convenience: programmer can use e.g. large sparse data structures with impunity
– efficiency: no need to waste (real) memory on code or data which isn’t used.
1. allows program to be bigger than phys mem - program operates in a virtual address space
2. allows less of prog to be in mem at once ⇒ more multiprogramming
3. less i/o to load/swap each prog into mem ⇒ more efficient
4. often prog have code which is seldom used (eg error handling)
5. arrays lists etc often allocated larger than needed
6. window system code (bits of motif widgets?) seldom used
• VM typically implemented via demand paging:
– programs (executables) reside on disk
– to execute a process we load pages in on
demand; i.e. as and when they are referenced. • Also get demand segmentation, but rare.
1. eg: Burroughs, OS/2
2. more difficult - seg replacement is much harder due to
variable sizes

### Demand Paging Details

When loading a new process for execution:
• create its address space (e.g. page tables, etc) • mark PTEs as either “invalid or “non-resident” • add PCB to scheduler.
Then whenever we receive a page fault:
1. check PTE to determine if “invalid” or not
2. if an invalid reference ⇒ kill process;
3. otherwise ‘page in’ the desired page:
• find a free frame in memory
• initiate disk I/O to read in the desired page
• when I/O is finished modify the PTE for this
page to show that it is now valid
• restart the process at the faulting instruction
1. Make fault invisible to the process
2. Important that on a fault we save process state correctly
3. Can be awkward on CPU which has pipelined decode - need
to wind back eg MIPS, alpha
4. Worst case is on CISC CPU where single instruction moves
lots of data, possibly across pages
5. cannot restart instr - need help from microcode (test loc before write)
6. possibly use temp regs to store moved data
7. Also get difficulties from auto-increment/auto-decrement
instr
8. ARM - EG
9. stmia sp!, [r1-r15,sp] – how to restart ?
Scheme described above is pure demand paging:
• never brings in a page until required ⇒ get lots of
page faults and I/O when process begins.
• hence many real systems explicitly load some core parts of the process first
1. start process with no pages in mem!
2. NB possible to have both instr and data on different
non-resident pages ⇒ multiple faults per instr
3. Luckily infrequent - locality of reference !


### Page Replacement
• When paging in from disk, we need a free frame of physical memory to hold the data we’re reading in.
• In reality, size of physical memory is limited ⇒
– need to discard unused pages if total demand for pages exceeds physical memory size
– (alternatively could swap out a whole process to free some frames)
• Modified algorithm: on a page fault we
1. locate the desired replacement page on disk 2. to select a free frame for the incoming page:
(a) if there is a free frame use it
(b) otherwise select a victim page to free,
(c) write the victim page back to disk, and
(d) mark it as invalid in its process page tables
3. read desired page into freed frame
4. restart the faulting process
1. if no frames free effectively doubles the page fault service time
• Can reduce overhead by adding a ‘dirty’ bit to PTEs (can potentially omit step 2c above)
1. only write out if they have been modified 2. also applies to any read-only pages eg code
• Question: how do we choose our victim page?
1. this is one of the key factors in an efficient VM system
2. e.g. if choose a page to evict which is going to be needed again in a few instructions time, then could really get into
a bad way.
3. want to try to ensure that (a) we get few page faults
overall, and (b) that each page fault is relatively quick to
satisfy.
4. various page replacement algorithms exist, as we’re about
to see. . .

----

## Page Replacement Algorithms

1. All aim to minimise page fault rate
2. candidate algs can be evaluated by (trace driven) simulation using reference strings
• First-In First-Out (FIFO)
– keep a queue of pages, discard from head
– performance difficult to predict: no idea whether page replaced will be used again or not
– discard is independent of page use frequency
– in general: pretty bad, although very simple.
1. possible to discard a page currently in use ⇒ causes immediate fault and next in queue is replaced – slows system down
2. Possible to have more faults with increasing number of frames (Belady’s anomaly)
• Optimal Algorithm (OPT)
– replace the page which will not be used again for
longest period of time
– can only be done with an oracle, or in hindsight
– serves as a good comparison for other algorithms
• Least Recently Used (LRU)

– LRU replaces the page which has not been used for the longest amount of time
– (i.e. LRU is OPT with -ve time)
– assumes past is a good predictor of the future
1. this is OPT with backward time
2. may replace a page which is about to be used 3. considered to be quite a good replacement alg 4. may require substantial hardware assistance
– Q: how do we determine the LRU ordering?


### Implementing LRU

• Could try using counters
– give each page table entry a time-of-use field and give CPU a logical clock (counter)
– whenever a page is referenced, its PTE is updated to clock value
– replace page with smallest time value
– problem: requires a search to find min value
– problem: adds a write to memory (PTE) on
every memory reference
– problem: clock overflow
• Or a page stack:
– maintain a stack of pages (doubly linked list) with most-recently used (MRU) page on top
– discard from bottom of stack
– requires changing 6 pointers per [new] reference
(max 6 pointers)
– very slow without extensive hardware support
• Neither scheme seems practical on a standard processor ⇒ need another way.


### Approximating LRU (1)

• Many systems have a reference bit in the PTE which is set by h/w whenever the page is touched
1. reference bit initially set to zero by OS
2. after some time has passed, can consider those pages with the bit set to be active.
• This allows not recently used (NRU) replacement:
– periodically (e.g. 20ms) clear all reference bits
– when choosing a victim to replace, prefer pages with clear reference bits
– if also have a modified bit (or dirty bit) in the
PTE, can extendMRU to use that too

            Ref?  & Dirty?  & Comment \\
            \hline
            no           & no         & best type of page to replace    \\
            no           & yes        & next best (requires writeback)  \\
            yes          & no         & probably code in use            \\
            yes          & yes        & bad choice for replacement      \\


– for each page, the operating system maintains an 8-bit value, initialized to zero

– periodically (e.g. 20ms) shift reference bit onto high order bit of the byte, and clear reference bit
– select lowest value page (or one of) to replace
1. keeps the history for the last 8 clock sweeps
2. interpret bytes as u ints ⇒ LRU page is min(add bits)
3. may not be unique, but gives a candidate set
### Approximating LRU (2)

<img src="clock.png"/>

• Popular NRU scheme: second-chance FIFO
– store pages in queue as per FIFO
– before discarding head, check its reference bit – if reference bit is 0, discard, otherwise:
∗ reset reference bit, and
∗ add page to tail of queue
∗ i.e. give it “a second chance”
1. guaranteed to terminate after at most one cycle
2. worst case – second chance devolves to FIFO if all pages
are referenced.
3. a page given a second chance is the last to be replaced
• Often implemented with a circular queue and a current pointer; in this case usually called clock.
• If no h/w provided reference bit can emulate:
– to clear “reference bit”, mark page no access – if referenced ⇒ trap, update PTE, and resume – to check if referenced, check permissions
– can use similar scheme to emulate modified bit

### Other Replacement Schemes

• Counting Algorithms: keep a count of the number of references to each page
–
–
LFU: replace page with smallest count
1. takes no time information into account
2. page can stick in memory from initialisation 3. need to periodically decrement counts
MFU: replace highest count because low count ⇒ most recently brought in.
• Page Buffering Algorithms:
– –
keep a min. number of victims in a free pool
new page read in before writing out victim.
1. allows quicker restart of process
2. alternative: whenever disk idle, write modified pages
out, and reset dirty bit
3. improves chance of replacing without having to write
dirty page
• (Pseudo) MRU:
– consider access of e.g. large array.
– page to replace is one application has just
finished with, i.e. most recently used.
– e.g. track page faults and look for sequences.
– discard the kth in victim sequence. • Application-specific:
– stop trying to second guess what’s going on. – provide hook for app. to
suggest replacement. – must be careful with denial of service. . .

----

## Performance Comparison

<img src="page-fault-performance.png" />

Graph plots page-fault rate against number of physical frames for a pseudo-local reference string. N B: has an offset x origin.
• want to minimise area under curve
• FIFO can exhibit Belady’s anomaly (although it
doesn’t in this case)
• getting frame allocation right has major impact. . .

1. note that curves (logically) defined from 0 to ∞
2. explain belady’s anomaly, but don’t over do it.
3. key point: getting no. frames right far more important than
choice of replacement algorithm!


### Frame Allocation

   • A certain fraction of physical memory is reserved per-process and for core OS code and data.
• Need an allocation policy to determine how to distribute the remaining frames.
• Objectives:
– Fairness (or proportional fairness)?
∗ e.g. divide m frames between n processes as
m/n, with remainder in the free pool
∗ e.g. divide frames in proportion to size of
process (i.e. number of pages used)
– Minimize system-wide page-fault rate?
(e.g. allocate all memory to few processes)
– Maximize level of multiprogramming?
(e.g. allocate min memory to many processes)
1. Could also allocate taking process priorities into account, since these procs are supposed to run more readily
2. Sometimes also care which frames we give to which process (“page colouring”)
• Most page replacement schemes are global: all pages considered for
replacement.
⇒ allocation policy implicitly enforced during page-in:
– allocation succeeds iff policy agrees
– ‘free frames’ often in use ⇒ steal them!
1. e.g. a system with 64 frames and 5 processes.
2. if using fair share, each processes will have 12 frames,
with four left over (maybe).
3. imaging a process dies;
4. then when some process next faults it will succeed in
allocating a frame
5. eventually all will be allocated.
6. if a new process arrives, need to steal some pages back
from the existing ones.
7. Also get local page replacement schemes: victim always
chosen from within process.
8. Global ⇒ process cannot control its own page fault rate
9. perf may depend entirely on what other procs page in/out
10. Local ⇒ perf dep only on process behaviour, but this can hinder progress by not making available less/unused pages of mem
11. Global ⇒ optimal for throughput and most common


### The Risk of Thrashing

<img src="thrashing.png"/>

• As more processes enter the system, the frames-per-process value can get very small.
• At some point we hit a wall:
– a process needs more frames, so steals them
– but the other processes need those pages, so they fault to bring them back in
– number of runnable processes plunges
1. if proc has min-free frames avail, it will still be able to run
technically
2. will have a very high page fault rate
3. Need to have enough frames to make reasonable progress
4. if we’re very unlucky, OS monitors CPU util and increases MPL if too low
5. this will result in superb death.
• To avoid thrashing we must give processes as many frames as they “need”
• If we can’t, we need to reduce the MPL
(a better page-replacement algorithm will not help)


### Locality of Reference

<img src="miss-addresses.png" />

Locality of reference: in a short time interval, the locations referenced by a process tend to be grouped into a few regions in its address space.
• procedure being executed • . . . sub-procedures
• . . . data access
• . . . stack variables
Note: have locality in both space and time.


### Avoiding Thrashing


We can use the locality of reference principle to help determine how many frames a process needs:
• define the Working Set (Denning, 1967)
– set of pages that a process needs in store at
“the same time” to make any progress
– varies between processes and during execution
– assume process moves through phases
– in each phase, get (spatial) locality of reference
– from time to time get phase shift
• Then OS can try to prevent thrashing by maintaining sufficient pages for current phase:
– sample page reference bits every e.g. 10ms
– if a page is “in use”, say it’s in the working set
– sum working set sizes to get total demand D
– ifD>mweareindangerofthrashing⇒ suspend a process
1. In general working set can be used as a scheme to determine allocation for each process.
• Alternatively use page fault frequency (PFF):
– monitor per-process page fault rate
– if too high, allocate more frames to process
1. define thresholds on PFF – if in excess of thresh allocate new frame
2. if below thresh decrease number of frames allocated to proc
3. May still need to suspend process if all processes PFF gets too high

----

## Calculation of Working Set


• Define window size ∆ of most recent page refs
• If a page is ”in use” it is in the working set
• Gives an approximation to locality of program
• Given the size of the working set for each process WSSi, can compute total frame demand D
• If D > m we are in danger of thrashing – suspend a process
1. this optimises cpu util
2. problem is computing WSS - moving window
3. approximate with periodic timer and page reference bit
4. when timer goes off we copy & clear reference bits on
each page using ’additional reference bits algorithm
5. after some number of intervals (no of bits of state)
consider pages with count ¿ 0 to be in WS
• Alternatively use page fault frequency (PFF) of process


## Pre-paging

• Pure demand paging causes a large number of PF when process starts
• Can remember the WS for a process and pre-page the required frames when process is resumed (e.g. after suspension)
• When process is started can pre-page by adding its frames to free list
1. increases I/O cost
• How do we select a page size (given no hardware constraints)?


## Page Sizes
• Typical values are 512 to 16K bytes
• Trade off size of PT and degree of fragmentation
due to page size
1. Also need to consider I/O time for a page (seek latency are significant components - can we amortize over more bytes?)
2. eg 28ms for a page of 1K, 56ms for 2 pages of 512
3. but smaller page allows us to match locality more
accurately
4. larger page size means fewer page faults
• Historical trend towards larger page sizes
1. 386: 4K, 68030: 256 bytes to 32K
2. page faults more costly today because CPU and memory
much much faster than disk
3. Introduce second level cache? [and so on?]
• Today many processors (e.g. alpha, x86, ARM) have multiple page sizes: tricky for O/S to use ...
1. benefits for TLB (and prob page table size).
2. not so many options for MPTs; but recall GPTs and
CPTs.
3. partial subblock TLBs are what are really required.
