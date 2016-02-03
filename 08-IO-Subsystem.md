# [08] IO Subsystem


## Outline

* Input/Output (IO)
    * Hardware
    * Device Classes
    * OS Interfaces
* Performing IO
    * Polled Mode
    * Interrupt Driven
    * Blocking vs Non-blocking
* Handling IO
    * Buffering & Strategies
    * Other Issues
    * Kernel Data Structures
    * Performance


----

# Input/Output

* __Input/Output (IO)__
    * __Hardware__
    * __Device Classes__
    * __OS Interfaces__
* Performing IO
* Handling IO


## IO Hardware

Very wide range of __devices__ that interact with the computer via
__input/output__ (IO):
  * Human readable: graphical displays, keyboard, mouse, printers
  * Machine readable: disks, tapes, CD, sensors
  * Communications: modems, network interfaces, radios

All differ significantly from one another with regard to:
  * __Data rate__: orders of magnitude different between keyboard and network
  * __Control complexity__: printers much simpler than disks
  * __Transfer unit__ and __direction__: blocks vs characters vs frame stores
  * __Data representation__
  * __Error handling__


## IO Subsystem

Results in IO subsystem generally being the "messiest" part of the OS
  * So much variety of devices
  * So many applications
  * So many dimensions of variation:
      * Character-stream or block
      * Sequential or random-access
      * Synchronous or asynchronous
      * Shareable or dedicated
      * Speed of operation
      * Read-write, read-only, or write-only

Thus,  completely homogenising device API is not possible so OS  generally
splits devices into four classes


## Device Classes

__Block devices__ (e.g. disk drives, CD)
  * Commands include `read`, `write`, `seek`
  * Can have __raw__ access or via (e.g.) filesystem ("cooked") or memory-mapped

__Character devices__ (e.g. keyboards, mice, serial):
  * Commands include `get`, `put`
  * Layer libraries on top for line editing, etc

__Network Devices__
  * Vary enough from block and character devices to get their own interface
  * Unix and Windows NT use the __Berkeley Socket__ interface

__Miscellaneous__
  * Current time, elapsed time, timers, clocks
  * (Unix) `ioctl` covers other odd aspects of IO


## OS Interfaces

<p class="left">
  <img src="io-subsys.png"/>
</p>

Programs access __virtual devices__: Terminal streams not terminals, windows not
frame buffer, event streams not raw mouse, files not disk blocks, print spooler
not parallel port, transport protocols not raw Ethernet frames

OS handles the processor-device interface: IO instructions vs memory mapped
devices; IO hardware type (e.g. 10s of serial chips); Polled vs interrupt
driven; CPU interrupt mechanism

Virtual devices then implemented:
  * In kernel, e.g. files, terminal devices
  * In daemons, e.g. spooler, windowing
  * In libraries, e.g. terminal screen control, sockets


----

# Performing IO

* Input/Output (IO)
* __Performing IO__
    * __Polled Mode__
    * __Interrupt Driven__
    * __Blocking vs Non-blocking__
* Handling IO


## Polled Mode

<p class="left" style="width:43%">
  <img src="simple-device.png" />
</p>

Consider a simple device with three registers: `status`, `data` and `command`.
Host can read and write these via bus. Then polled mode operation works as
follows:
  * __H__ repeatedly reads `device-busy` until clear
  * __H__ sets e.g. `write` bit in command register, and puts data into data
    register
  * __H__ sets `command-ready` bit in status register
  * __D__ sees `command-ready` and sets `device-busy`
  * __D__ performs write operation
  * __D__ clears `command-ready` & then clears `device-busy`

What's the problem here?


## Interrupt Driven

Rather than polling, processors provide an interrupt mechanism to handle
mismatch between CPU and device speeds:
  * At end of each instruction, processor checks interrupt line(s) for pending
    interrupt
      * Need not be precise (that is, occur at definite point in instruction
        stream)
  * If line is asserted then processor:
      * Saves program counter & processor status
      * Changes processor mode, and
      * Jumps to a well-known address (or contents of a well-known address)
  * Once interrupt-handling routine finishes, can use e.g. `rti` instruction to
    resume
  * More complex processors may provide:
      * Multiple priority levels of interrupt
      * __Hardware vectoring__ of interrupts
      * Mode dependent registers


##  Handling Interrupts

Split the implementation into two parts:
  * At the bottom, the __interrupt handler__
  * At the top, $N$ __interrupt service routines__ (ISR; per-device)

Processor-dependent interrupt handler may:
  * Save more registers and establish a language environment
  * Demultiplex interrupt in software and invoke relevant ISR

Device- (not processor-) dependent interrupt service routine will:
  * For programmed IO device: transfer data and clear interrupt
  * For DMA devices: acknowledge transfer; request any more pending; signal any
    waiting processes; and finally enter the scheduler or return

Question: _Who is scheduling whom_?
  * Consider, e.g., network livelock
  <!-- .element: class="fragment" data-fragment-index="1" -->


## Blocking vs Non-blocking

From programmer's point of view, IO system calls exhibit one of three kinds of
behaviour:
  * __Blocking__: process suspended until IO completed
      * Easy to use and understand.
      * Insufficient for some needs.
  * __Nonblocking__: IO call returns as much as available
      * Returns almost immediately with count of bytes read or written (possibly
        0)
      * Can be used by e.g. user interface code
      * Essentially application-level "polled IO"
  * __Asynchronous__: process runs while IO executes
      * IO subsystem explicitly signals process when its IO request has
        completed
      * Most flexible (and potentially efficient)
      * Also most complex to use


----

# Handling IO

* Input/Output (IO)
* Performing IO
* __Handling IO__
    * __Buffering & Strategies__
    * __Other Issues__
    * __Kernel Data Structures__
    * __Performance__


## IO Buffering

To cope with various __impedance mismatches__ between devices (speed, transfer
size), OS may __buffer__ data in memory. Various buffering strategies:
  * __Single buffering__: OS assigns a system buffer to the user request
  * __Double buffering__: process consumes from one buffer while system fills
    the next
  * __Circular buffering__: most useful for bursty IO

Buffering is useful for smoothing peaks and troughs of data rate, but can't help
if on average:
  * Process demand > data rate (process will spend time waiting), or
  * Data rate > capability of the system (buffers will fill and data will spill)
  * Downside: can introduce __jitter__ which is bad for real-time or multimedia

Details often dictated by device type: character devices often by line; network
devices particularly bursty in time and space; block devices make lots of fixed
size transfers and often the major user of IO buffer memory


## Single Buffering

OS assigns a single buffer to the user request:
  * OS performs transfer, moving buffer to userspace when complete (remap or
    copy)
  * Request new buffer for more IO, then reschedule application to consume
    (__readahead__ or __anticipated input__)
  * OS must track buffers
  * Also affects swap logic: if IO is to same disk as swap device, doesn't make
    sense to swap process out as it will be behind the now queued IO request!

A crude performance comparison between  no buffering and single buffering:
  * Let _t_ be time to input block and _c_ be computation time between blocks
  * Without  buffering, execution time between blocks is $t + c$
  * With single buffering, time is $\max(c, t) + m$ where $m$ is the time to
    move data from buffer to user memory
  * For a terminal: is the buffer a line or a char? depends on user response
    required


## Double Buffering

  * Often used in video rendering
  * Rough performance comparison: takes $\max(c, t)$ thus
      * possible to keep device at full speed if $c < t$
      * while if $c > t$, process will not have to wait for IO
  * Prevents need to suspend user process between IO operations
  * ...also explains why two buffers is better than one buffer, twice as big
  * Need to manage buffers and processes to ensure process doesn't start
    consuming from an only partially filled buffer

&nbsp;

## Circular buffering

  * Allows consumption from the buffer at a fixed rate, potentially lower than
    the __burst rate__ of arriving data
  * Typically use circular linked list which is equivalent to a FIFO buffer with
    queue length


## Other Issues

  * __Caching__: fast memory holding copy of data for  both reads and writes;
    critical to IO performance
  * __Scheduling__: order IO requests in per-device queues; some OSs may even
    attempt to be fair
  * __Spooling__: queue output for a device, useful if device is "single user"
    (e.g., printer), i.e. can serve only one request at a time
  * __Device reservation__: system calls for acquiring or releasing exclusive
    access to a device (care required)
  * __Error handling__: generally get some form of error number or code when
  request fails, logged into system error log (e.g., transient write failed,
  disk full, device unavailable, ...)


## Kernel Data Structures

To manage all this, the OS kernel  must maintain state for IO components:
  * Open file tables
  * Network connections
  * Character device states

Results in many complex and performance criticial data structures to track
buffers, memory allocation, "dirty" blocks

Consider reading a file from disk for a process:
  * Determine device holding file
  * Translate name to device representation
  * Physically read data from disk into buffer
  * Make data available to requesting process
  * Return control to process


## Performance

IO a major factor in system performance
  * Demands CPU to execute device driver, kernel IO code, etc.
  * Context switches due to interrupts
  * Data copying

Improving performance:
  * Reduce number of context switches
  * Reduce data copying
  * Reduce number of interrupts by using large transfers, smart controllers,
    polling
  * Use DMA where possible
  * Balance CPU, memory, bus and IO performance for highest throughput.

Improving IO performance remains a significant challenge...


----

# Summary

* Input/Output (IO)
    * Hardware
    * Device Classes
    * OS Interfaces
* Performing IO
    * Polled Mode
    * Interrupt Driven
    * Blocking vs Non-blocking
* Handling IO
    * Buffering & Strategies
    * Other Issues
    * Kernel Data Structures
    * Performance
