# [01] Introduction


## Outline

  * Course Summary
  * Recap
      * Encodings: Text, Numbers, Data Structures, Instructions
      * A Model Computer and the Fetch-Execute Cycle
      * Some IO Devices, Buses, Interrupts, DMA
  * Key Concepts
      * Layering & Multiplexing
      * Synchronous & Asynchronous
      * Latency, Bandwidth, Jitter
      * Caching & Buffering
      * Bottlenecks, 80/20 Rule, Tuning
  * Operating Systems
      * What is and is not an Operating System?
      * Evolution of Operating Systems


----

# Course Summary

|     | I                     | __Processor__                                                   |
| --- | ------------------    | --------------------------------------------------------------- |
|  02 | Protection            | What is the OS protecting?                                      |
|  03 | Processes             | On what does the OS operate?                                    |
|  04 | Scheduling            | What does the OS run next?                                      |
|  05 | Scheduling Algorithms | How does it choose?                                             |
|     | __II__                | __Memory Management__                                           |
|  06 | Virtual Addressing    | How does the OS protect processes from each other?              |
|  07 | Paging                | How to manage virtual addresses from a machine perspective?     |
|  08 | Segmentation          | How to manage virtual addresses from a programmer perspective?  |


# Course Summary

|     | __III__            | __Input/Output__                                                |
| --- | ------------------ | --------------------------------------------------------------- |
|  09 | IO Subsystem       | How does the OS interact with the outside world?                |
|  10 | Storage            | How does the OS manage persistence for processes?               |
|     | __IV__             | __Case Study__                                                  |
|  11 | Unix I             | Putting it together: Design, Filesystem                         |
|  12 | Unix II            | Putting it together: IO, Processes, Shell                       |


## Recommended Reading

  * Tannenbaum, A.S., (1990) _Structured Computer Organization (3rd Ed.)_
    Prentice-Hall 1990
  * Patterson, D., and Hennessy, J. (1998) _Computer Organization & Design (2rd
    Ed.)_ Morgan Kaufmann
  * Bacon, J. (1997) [and Harris, T. (2003)] _Concurrent Systems_
    [or _Operating Systems_]. Addison Wesley
  * Silberschatz, A., Peterson, J., and Galvin, P. (1998) _Operating Systems
    Concepts (5th Ed.)_ Addison Wesley
  * Leffler, S. (1989). _The Design and Implementation of the 4.3BSD Unix
    Operating System_ Addison-Wesley
  * McKusick, M.K., Neville-Neil, G.N. & Watson, R.N.M. (2014) _The Design and
    Implementation of the FreeBSD Operating System (2nd Ed.)_ Pearson Education


----

# Recap

  * Course Summary
  * __Recap__
      * __Encodings: Text, Numbers, Data Structures, Instructions__
      * __A Model Computer and the Fetch-Execute Cycle__
      * __Some IO Devices, Buses, Interrupts, DMA__
  * Key Concepts
  * Operating Systems


## Text

Two main standards:
  * ASCII: 7-bit code holding (American) letters, numbers, punctuation and a few
    other characters. Regional 8-bit variations. Competitors included EBCDIC
    (IBM; very odd, not all characters contiguous)
  * Unicode: 8-, 12- or 32-bit code intended to support all international
    alphabets and symbols

ASCII used to be widespread default. Unicode now becoming popular (esp. UTF-8):
  * Unicode 9.0 has 128,172 characters assigned out of potential 1,114,112 code
    points (`$0_{16}$` &mdash; `$10FFFF_{16}$`)
  * Commonly use the 8-bit transformation format called UTF-8; superset of ASCII
    which includes "enough" to get by for Roman languages and regional currency
    symbols, etc.


## UTF-8

Low 128 bits map direct to ASCII which is useful for backward compatibility

Variable length: all other characters are encoded as `<len> <codes>`, where
`0xC0 $\leq$ len $\leq$ 0xFD` encoding the length, while `0x80 $\leq$ codes
$\leq$ 0xFD`. Top two bytes unused. Also have UTF-16 and UTF-32.

Unicode distinguishes _character_ (smallest meaningful semantic unit),
_codepoint_ (its encoding) and _glyph_ (character rendering, including
directionality, whether text should be displayed right-to-left, or
top-to-bottom, etc.)

<p class="left">
  <img src="text.png"/>
</p>

Both ASCII and Unicode are represented in memory as either strings or arrays:
e.g. "Pub Time!" (`0x50`=`'P'`, `0x75`=`'u'`, etc)

Since |character| `$<$` |machine word size|, need to be careful with endianness.
Example is little endian


## Numbers

$n$-bit register `$b_{n-1}b_{n-2}...b_1b_0$` can represent `$2^n$` different
values
  * `$b_{n-1}$` termed the __Most Significant Bit__ (MSB), and `$b_0$` the
    __Least Significant Bit__ (LSB)

Unsigned numbers: treat the obvious way, i.e.,
`$$val = b_{n-1}2^{n-1} + b_{n-2}2^{n-2} + \cdots + b_{1}2^{1} + b_{0}2^{0}$$`
e.g., `$1101_{2} = 2^{3} + 2^{2} + 2^{0} = 8 + 4 + 1 = 13$`

Represents values from `$0$` to `$2^{n-1}$` inclusive. For large numbers, binary
is unwieldy so use hexadecimal (base 16)
  * To convert, group bits into groups of 4,
      * e.g., `1111101010$_2$ = 0011|1110|1010$_2$ = 3EA$_{16}$`
  * Often use `0x` prefix to denote hex, e.g., `0x107`
  * Can use dot to separate large numbers into 16-bit chunks, e.g., `0x3FF.FFFF`


## Signed Numbers

Two main options:
  * Sign & magnitude:
      * Top (leftmost) bit flags if negative; remaining bits make value
      * E.g., `10011011$_2$` is `-0011011$_2$ = -27`
      * Represents range `$-(2^{n-1} - 1)$` to `$+(2^{n-1}-1)$` and the bonus
        value `$-0$` (!)
  * 2's complement:
      * To get `$-x$` from `$x$`, invert every bit and add 1
      * E.g., `+27 = 00011011$_2$`, `-27 = (11100100$_2$ + 1) = 11100101$_2$`
      * Treat `1000...000$_2$` as `$-2^{n-1}$`
      * Represents range `$-2^{n-1}$` to `$+(2^{n-1}-1)$`


## Floating Point

To handle very large or very small numbers, use scientific notation, e.g., `$n =
m \times 10^{e}$` with `$m$` the mantissa, `$e$` the exponent, e.g., `$C = 3.01
\times 10^{8}$` m/s

<p class="right">
  <img src="ieeefp.png" />
</p>

For computers, use binary i.e. `$n = m \times 2^{e}$`, where `$m$` includes a
"binary point"

In practice use IEEE floating point with normalised mantissa `$m = 1.xx\ldots
x_{2}$` i.e., use `$n = (-1)^{s} ( (1 + m) \times 2^{e-b} )$`

IEEE floating point reserves `$e = 0$` and `$e = \max$`:
  * `$m$` zero: `$e = \max$`: `$\pm \infty$`; `$e = 0$`: `$\pm 0$` (!)
  * `$m$` non-zero: `$e = \max$`: NaNs; `$e = 0$`: _denorms_

Normal positive range `$ [ 2^{-126}, \sim 2^{128} ] $` for single, or `$
[ 2^{-1022}, \sim 2^{1024} ] $` for double

NB. still only `$2^{32}$` or `$2^{64}$` values &mdash; just spread out


## Data Structures

__Not interpreted by machine &mdash; up to programmer (or compiler) where things
go, and how__

Fields in records/structures stored as an offset from a base address. In
variable size structures, explicitly store addresses (pointers) inside
structure, e.g.,

<small class="right">

| Address |  Value | Comment                     |
|     --- |    --- | ---                         |
|  0x0F30 | 0xFFFF | Constructor tags for a leaf |
|  0x0F34 |      8 | Integer 8                   |
|       . |      . | .                           |
|  0x0F3C | 0xFFFE | Constructor tag for a node  |
|  0x0F40 |      6 | Integer 6                   |
|  0x0F44 |      7 | Integer 7                   |
|  0x0F48 | 0x0F30 | Address of inner node       |
|       . |      . | .                           |
|  0x1000 | 0xFFFE | Constructor tag for a node  |
|  0x1004 |      4 | Integer 4                   |
|  0x1008 |      5 | Integer 5                   |
|  0x100C | 0x0F3C | Address of inner node       |

</small>

```sml
datatype rec = node of int * int * rec
             | leaf of int;
val example = node(4, 5, node(6, 7, leaf(8)));
```

If example is stored at address 0x1000:


## Encoding: Instructions

Instructions comprise:
  * An __opcode__: specify what to do
  * Zero or more __operands__: where to get values
  * E.g., `add r1, r2, r3`

<p class="center">
  E.g., ARM ALU operations&nbsp;
  <img src="arm_dinst.png" />
</p>

Range of options:
  * Addressing mode (how to interpret operands) either part of opcode, or given
    explicitly
  * Variable length encoding: may give better code density; makes it easier to
    extend instruction set (!)
  * Huffman encoding looks at most probable instructions and assigns them the
    shortest opcodes; infrequently used instructions get long ones
  * But! Makes decoding rather tricky, lose on PC-relative, bad for cache


## A Model Computer

<p class="left" style="width:50%">
  <img src="simple-comp.png" />
</p>

Processor (CPU) executes programs using: __Memory__: stores both programs &
data. __Devices__: for input and output. __Bus__: transfers information

Computers operate on information in memory from input devices. Memory is a large
byte array that holds any information on which we operate. Computer logically
takes values from memory, performs operations, and then stores result back

CPU operates on registers, extremely fast pieces of on-chip memory, usually now
64-bits in size. Modern CPUs have between 8 and 128 registers. Data values are
loaded from memory into registers before being operated upon, and results are
stored back again


## Fetch-Execute Cycle

<p class="right">
  <img src="fex2.png" />
</p>

CPU fetches & decodes instruction,  generating control signals and operand
information

Inside __Execution Unit__ (EU), control signals select __Functional Unit__ (FU)
("instruction class") and operation

If __Arithmetic Logic Unit__ (ALU), then read one or two registers, perform
operation, and (probably) write back result. If __Branch Unit__ (BU), test
condition and (maybe) add value to PC. If __Memory Access Unit__ (MAU), generate
address ("addressing mode") and use bus to read/write value

Repeat


## Input/Output Devices

Devices connected to processor via a bus (e.g., ISA, PCI, AGP):

  * Mouse, Keyboard
  * Graphics Card, Sound Card
  * Floppy Drive, Hard Disk Drive, CD-ROM
  * Network Card, Printer, Modem
  * etc.

Often two or more stages involved (e.g., IDE, SCSI, RS-232, Centronics, etc.)

Connections may be indirect, e.g.,
  * Graphics card (on bus) controls monitor (not on bus)


## Universal Asynchronous Receiver/Transmitter (UART)

Stores 1 or more bytes internally, converting parallel to serial
  * Outputs according to RS-232
  * Various baud rates (e.g., 1,200 &mdash; 115,200)
  * Slow, simple, and **very useful**

Make up "serial ports" on PC
  * Max throughput `$\sim$`14.4kb/s; variants up to 56kb/s (for modems)
  * Connect to terminal (or terminal emulation software) to debug device

<p class="center">
  <img src="uart.png" />
</p>


## Hard Disks

Whirling bits of metal, increasingly replaced by __Solid State Devices__ (SSDs).
Up to around 15,000 rpm, $\sim$2TB per platter, `$\sim$`2Gb/s

<p class="center" style="width:45%">
  <img src="disk.png" />
</p>


## Graphics Cards

<p class="center">
  <img src="fbuffer-alt.png" />
</p>

Essentially some RAM (__framebuffer__) and (older) some digital-to-analogue
circuitry (__RAMDAC__)
  * RAM holds array of pixels: picture elements
  * Resolutions e.g., 640x480, 800x600, 1024x768, 1280x1024, 1600x1200, ...
  * Depths: 8-bit (LUT), 16-bit (RGB=555), 24-bit (RGB=888), 32-bit (RGBA=888)
  * Memory requirement = `$x \times y \times \hbox{depth}$`, e.g., 1280x1024 @
    16bpp needs 2560kB
  * Full-screen 50Hz video requires 125 MB/s (or `$\sim$`1Gb/s)


## Buses

<p class="left" style="width:50%">
  <img src="simple_bus.png" />
</p>

Collection of shared communication wires: low cost, versatile but potential
bottleneck. Typically comprises __address lines__ (determine how many devices on
bus), __data lines__ (determine how many bits transferred at once) and __control
lines__, plus power and ground. Operates in a master-slave manner, e.g.,
  * Master decides to e.g., read some data
  * Master puts address onto bus and asserts `read`
  * Slave reads address from bus and retrieves data
  * Slave puts data onto bus
  * Master reads data from bus

Mean we don't need wires everywhere! Also  can define bus protocol and then do
plug'n'play


## Bus Hierarchy

In practice, many different buses with different characteristics, e.g., data
width, max number of devices, max length. Most are  __synchronous__, i.e. share
a clock signal.

E.g., with four buses:

<p class="left" style="width:40%">
  <img src="buses.png" />
</p>

__Processor bus__: fastest (and widest?), for CPU to talk to cache

__Memory bus__: to communicate with memory

__PCI__ and __(E)ISA buses__: to communicate with current and legacy devices

__Bridges__ forwards from one side to the other; e.g., to access a device on ISA
bus, processor generates magic [physical] address which goes to memory bridge,
then to PCI bridge, and then to ISA bridge, and finally to ISA device. Same on
the way back


## Interrupts

<p class="left" style="width:50%">
  <img src="ints.png" />
</p>

Bus reads and writes are transaction based: CPU requests something and waits
until it happens. But, e.g., reading a block of data from a hard-disk might take
`$\sim$`2ms, which could be `$>$`5M clock cycles!

Interrupts provide a way to decouple CPU requests from device responses

  * CPU uses bus to make a request (e.g., writes some special values to a
    device)
  * Device fetches data while CPU continues doing other stuff
  * Device raises an interrupt when it has data
  * On interrupt, CPU vectors to handler, reads data from device, and resumes
    using special instruction, e.g., `rti`

NB. Interrupts happen at any time but are deferred to an instruction boundary.
Interrupt handlers must not trash registers, and must know where to resume. CPU
thus typically saves values of all (or most) register, restoring with `rti`


## Direct Memory Access (DMA)

Interrupts good but (e.g.) livelock a problem. Even better is a device which can
read and write processor memory directly &mdash; enter __Direct Memory Access__
(DMA). A generic DMA "command" might include:
  * Source address
  * Source increment / decrement / do nothing
  * Sink address
  * Sink increment / decrement / do nothing
  * Transfer size

Get just one interrupt at end of data transfer. DMA channels may be provided by
dedicated DMA controller, or by devices themselves: e.g. a disk controller that
passes disk address, memory address and size, and give instruction to read or
write. All that's required is that a device can become a bus master.
Scatter/Gather DMA chains requests, e.g., of disk reads into set of buffers

Complexities?


##  Summary

Computers made up of four main parts:
  1. Processor (including register file, control unit and execution unit)
  2. Memory (caches, RAM, ROM)
  3. Devices (disks, graphics cards, etc.)
  4. Buses (interrupts, DMA)

Information represented in all sorts of formats:
  * Strings
  * Signed & unsigned integers
  * Floating point
  * Data structures
  * Instructions


----

# Key Concepts

  * Course Summary
  * Recap
  * __Key Concepts__
      * __Layering & Multiplexing__
      * __Synchronous & Asynchronous__
      * __Latency, Bandwidth, Jitter__
      * __Caching & Buffering__
      * __Bottlenecks, 80/20 Rule, Tuning__
  * Operating Systems


## Layering

<p class="right" style="width:10%">
  <img src="layering.png" />
</p>

Layering is a means to manage complexity by controlling interactions between
components. Arrange components in a stack, and restrict a component at layer _X_
from relying on any other component except the one at layer _X`$-$`1_ and from
providing service to any component except the one at layer _X`$+$`1_

## Multiplexing

<p class="left" style="width:40%">
  <img src="500px-Multiplexing_diagram_trimmed.svg.png" />
  <small>
    [Multiplexing diagram](https://commons.wikimedia.org/wiki/File:Multiplexing_diagram.svg#/media/File:Multiplexing_diagram.svg)
    by [The Anome](//commons.wikimedia.org/wiki/User:The_Anome) &mdash; Own work.
    Licensed under [CC BY-SA 3.0](http://creativecommons.org/licenses/by-sa/3.0)
    via [Wikimedia Commons](//commons.wikimedia.org/wiki/)
  </small>
</p>

Traditionally a method by which multiple (analogue) signals are combined into a
single signal over a shared medium. In this context, any situation where one
resource is being consumed by multiple consumers simultaneously


## Synchronous & Asynchronous

Loosely, shared clock (__synchronous__) vs no shared clock (__asynchronous__).
In networking, an asynchronous receiver needs to figure out for itself when the
transfer starts and ends while a synchronous receiver has a channel over which
that's communicated

In the case of Operating Systems, whether two components operate in lock-step:
__synchronous IO__ means the requester waits until the request is fulfilled
before proceeding, while with __asynchronous IO__, the requester proceeds and
later handles fulfilment of their request


## Latency, Bandwidth, Jitter

Different metrics of concern to systems designers

__Latency__: How long something takes. E.g., "This read took 3 ms"

__Bandwidth__: The rate at which something occurs. E.g., "This disk achieves 2
Gb/s"

__Jitter__: The variation (statistical dispersal) in latency (frequency). E.g.,
"Scheduling was periodic with jitter `$+/-$` 50`$\mu$`sec"

Be aware whether it is the __absolute__ or __relative__ value that matters, and
whether the __distribution__ of values is also of interest


## Caching & Buffering

A common system design problem is to handle __impedance mismatch__ &mdash; a
term abused from electrical engineering &mdash; where two components are
operating at different speeds (latencies, bandwidths). Common approaches are:

  * __Caching__, where a small amount of higher-performance storage is used to
    mask the performance impact of a larger lower-performance component. Relies
    on __locality__ in time (finite resource) and space (non-zero cost)

    E.g., CPU has registers, L1 cache, L2 cache, L3 cache, main memory

  * __Buffering__, where memory of some kind is introduced between two
    components to soak up small, variable imbalances in bandwidth. NB. Doesn't
    help if one component simply, on average, exceeds the other

    E.g., A hard disk will have on-board memory into which the disk hardware
    reads data, and from which the OS reads data out


## Bottlenecks, Tuning, 80/20 Rule

There is typically one resource that is most constrained in a system &mdash; the
__bottleneck__

Performance optimisation and __tuning__ focuses on determining and eliminating
bottlenecks
  * But often introduces new ones

A __perfectly balanced system__ has all resources simultaneously bottlenecked
  * Impossible to actually achieve

Often find that __optimising the common case__ gets most of the benefit anyway
  * Means that measurement is a prerequisite to performance tuning!
  * The 80/20 rule &mdash; 80% time spent in 20% code
  * If you highly optimise a very rare case, it'll make no difference


----

# Operating Systems

  * Course Summary
  * Recap
  * Key Concepts
  * __Operating Systems__
      * __What is and is not an Operating System?__
      * __Evolution of Operating Systems__


## What is an Operating System?

> A program controlling the execution of all other programs

Objectives:
  * __Convenience__ &mdash; hide all the gunk we've just recapped
  * __Efficiency__ &mdash; only does articulation work so minimise overheads
  * __Extensibility__ &mdash; need to evolve to meet changing application
    demands and resource constraints

There's an analogy to a government: does no useful work, simply legislates on
resource use by competing applications with the intent of achieving best
function of system (society) through policy

(Also difficult to change and can be imposed on users without consent ;)


## What is Not an Operating System

<p class="center">
  <img src="abstract_os.png" />
</p>

The Operating System (OS) controls all execution, multiplexes resources between
applications, and abstracts away from complexity

Consider the last point particularly &mdash; typically involves libraries and
tools provided as part of the OS, in addition to a kernel (e.g., `glibc` &mdash;
but what about language runtime?). Thus no-one really agrees __precisely__ what
the OS is

For our purposes, focus on __the kernel__


## In The Beginning...

First stored-program machine (EDSAC, 1949&ndash;1955), operated "open shop":
user = programmer = operator. All programming in machine code. Users sign up for
blocks of time to do development, debugging, etc. To reduce costs, hire a
separate (relatively unskilled) operator: management happy, everyone else hates
it. Also reduces "interactivity" so CPU utilisation reduces

## Batch Systems

Introduction of tape drives allow batching of jobs:
  * Programmers put jobs on cards as before
  * All cards read onto a tape
  * Operator carries input tape to computer
  * Results written to output tape
  * Output tape taken to printer


## Spooling Systems

Even better: spooling systems
  * Spool jobs to tape for input to CPU, on a slower device not connected to CPU
  * Interrupt driven IO
  * Magnetic disk to cache input tape
  * Fire operator

Computer now has a resident monitor:
  * Initial control is in monitor, which  reads job and transfers control
  * End of job, control transfers back to monitor

Monitor now schedules jobs, so need job control language to separate jobs on
tape and to allow jobs to pass control to the monitor on completion, e.g. FMS
had `$JOB`, `$FTN`, `$RUN`, `$DATA`, `$END`, with `$FTN` being optional for
assembly programs

But! Need to "trust" the job will give control back to monitor, and devices
still slow compared to CPU...


## Multi-Programming

<p class="left" style="width:40%">
  <img src="multiprog.png" />
</p>

Use memory to cache jobs from disk, meaning `$>$`1 job active (resident)
simultaneously

Two stage scheduling: 1. select jobs to load: __job scheduling__; 2. select
resident job to run: __CPU scheduling__. End up with one job computing while
another waits for IO, causes competition for CPU and space in main memory

__Batch Multi-Programming__: extension of batch system to allow more than one
job to be resident simultaneously

Users wanting more interaction leads to time-sharing:
  * E.g., CTSS (first, in 1961), TSO, Unix, VMS, Windows NT, ...
  * Use timesharing to develop code, then batch to run: give each user a
    teletype/terminal; interrupt on `return`; OS reads line and creates new job


## Monolithic Operating Systems

<p class="center">
  <img src="monolithic.png" />
</p>

Oldest kind of OS structure ("modern" examples are DOS, original MacOS)

Applications and OS bound in a big lump, without clear interfaces. All OS
provides is a simple abstraction layer, making it easier to write applications

Problem is, applications can trash the OS, other applications, lock the CPU,
abuse IO, etc. Doesn't provide useful fault containment. Need a better
solution...


## Operating System Functions

Regardless of structure, OS needs to securely multiplex resources, i.e. to
protect applications while sharing physical resources. Many OS design decisions
are about where this line is drawn

Also usually want to abstract away from grungy harware, i.e. OS provides a
virtual machine to:
  * Share CPU (in time) and provide each application with a virtual processor
  * Allocate and protect memory, and provide applications with their own virtual
    address space
  * Present a set of (relatively) hardware independent virtual devices
  * Divide up storage space by using filing systems

Remainder of this part of the course will look at each of the above areas in
turn


----

# Summary

  * Course Summary
  * Recap
      * Encodings: Text, Numbers, Data Structures, Instructions
      * A Model Computer and the Fetch-Execute Cycle
      * Some IO Devices, Buses, Interrupts, DMA
  * Key Concepts
      * Layering & Multiplexing
      * Synchronous & Asynchronous
      * Latency, Bandwidth, Jitter
      * Caching & Buffering
      * Bottlenecks, 80/20 Rule, Tuning
  * Operating Systems
      * What is and is not an Operating System?
      * Evolution of Operating Systems
