# [02] Protection


## Outline

  * Protection
      * Motivation, Requirements, Subjects & Objects
      * Design of Protection Systems
      * Covert Channels
  * Low-level Mechanisms
      * IO, Memory, CPU
  * Authentication
      * User to System, System to User
      * Mutual Suspicion
  * Access Matrix
      * Access Control Lists (ACLs) vs Capabilities
  * OS Structures
      * Dual-mode Operation, Kernels & Microkernels
      * Sandboxes, `pledge(2)`


----

# Protection


## What Are We Protecting Against?

Unauthorised release of information
  * reading or leaking data
  * violating privacy legislation
  * covert channels, traffic analysis

Unauthorised modification of information
  * changing access rights
  * can do sabotage without reading information

(Unauthorised) denial of service
  * causing a crash
  * causing high load (e.g. processes or packets)

Also protection against effects of errors: e.g., isolate for debugging, damage
control

Impose controls on access by __subjects__ (e.g. users) on __objects__ (e.g.
files).


## Covert Channels

Information leakage by side-effects: lots of fun! At the hardware level:
  * wire tapping
  * monitor signals in machine
  * modification to hardware
  * electromagnetic radiation of devices

By software:
  * leak a bit stream as:
      * file exists or not
      * page fault or not
      * compute or sleep
      * 1 or 0
  * system may provide statistics

E.g. lowest layer of recent OCaml TLS library in C to avoid side channel through
garbage collector


## Aspects of Protection System

Physical, e.g.,
  * lock the computer room
  * restrict access to system software

Social, e.g.,
  * de-skill systems operating staff
  * keep designers away from final system!
  * legislate

Technical, e.g.,
  * use passwords (in general challenge/response)
  * use encryption


## Design of Protection Systems

From [Saltzer & Schroeder, Proc. IEEE, Septempber 1975]:
  * design should be public
  * default should be no access
  * check for current authority
  * give each process minimum possible authority
  * mechanisms should be simple, uniform and built in to lowest layers
  * should be psychologically acceptable
  * cost of circumvention should be high
  * minimize shared access


----

# Low-Level Protection


## Protecting IO & Memory

Initially, try to make IO instructions privileged:
  * applications can't mask interrupts (that is, turn one or many off)
  * applications can't control IO devices

But!
  * some devices are accessed via memory, not special instructions
  * applications can rewrite interrupt vectors

<p class="right">
  <img src="mprot.png" />
</p>
Hence protecting IO means also protecting memory, e.g. define a base and a limit
for each program, and protect access outside allowed range


## Implementing Memory Protection

<p class="center">
  <img src="mprot_hw.png" />
</p>

Have hardware check every memory reference
  * Access out of range causes vector into OS (as for an interrupt).
  * Only allow update of base and limit registers when in kernel mode
  * May disable memory protection in kernel mode (although a bad idea)

In reality, more complex protection hardware is used:
  * see paging and segmentation, later


## Protecting the CPU

Need to ensure that the OS stays in control
  * i.e., must prevent any application from "hogging" the CPU the whole time
  * means using a timer, usually a countdown timer, e.g.
      * set timer to initial value (e.g. `0xFFFF`).
      * every tick (e.g. 1`$\mu$`s or, nowadays, programmable), timer decrements
        value.
      * when value hits zero, interrupt.
  * ensures OS periodically runs

Requires that only OS can load timer, and that interrupt cannot be masked.
  * use same scheme as for other devices
  * re-use to implement time-sharing (later)


----

# Authentication


## Authenticating User to System

Current practice: passwords
  * but people pick badly
  * what about security of password file?
      * restrict access to `login` programme (CAP, TITAN)
      * store scrambled (UNIX) using one-way function
  * often now prefer key-based systems (e.g., SSH)

E.g., in UNIX:
  * password is DES-encrypted 25 times using a 2-byte per-user "salt" to produce
    a 11 byte string
  * salt followed by these 11 bytes are then stored

Enhance with: biometrics, smart cards, etc
  * ...though most of these can be stolen


## Authenticating User to System

<p class="center" style="width:75%">
  <small><https://xkcd.com/936/></small>
  <br />
  <img src="password_strength.png" />
</p>


## Authentication of System to User

Want to avoid user talking to:
  * wrong computer
  * right computer, but not the login program

Partial solution in old days for directly wired terminals:
  * make login character same as terminal attention, or
  * always do a terminal attention before trying login
  * e.g., Windows NT's `Ctrl-Alt-Del` to login-- no-one else can trap it

But, today micros used as terminals
  * local software may have been changed-- so carry your own copy of the
    terminal program
  * but hardware / firmware in public machine may also have been modified
  * wiretapping is easy

(When your bank phones, how do you know it's them?)


## Mutual suspicion

Encourage lots and lots of suspicion:
  * system of user
  * users of each other
  * user of system

Also, called programs should be suspicious of caller
  * e.g., OS calls always need to check parameters

And caller should be suspicious of called program
  * e.g., Trojan horse: a "useful" looking program, a game perhaps
  * when called by user (in many systems), inherits their privileges
  * can then copy files, modify files, change password, send mail, etc...
  * e.g. Multics editor trojan horse, copied files as well as edited.


----

# Access Matrix


## Access Matrix

A matrix of __subjects__ against __objects__.

__Subject__ (or __principal__) might be:
  * users e.g. by uid, or sets thereof
  * executing process in a protection domain, or sets thereof

__Objects__ are things like:
  * files, devices
  * domains / processes
  * message ports (in microkernels)

Matrix is large and sparse so we don't want to store it all. Two common
representations:
  1. by object: store list of subjects and rights with each object: __Access
     Control List__ (ACL)
  2. by subject: store list of objects and rights with each subject:
     __Capabilities__


## Access Control Lists

Often used in storage systems:
  * system naming scheme provides for ACL to be inserted in naming path, e.g.
    files
  * if ACLs stored on disk, check is made in software, so use only on low duty
    cycle
  * for higher duty cycle must cache results of check
  * e.g. Multics: open file is a memory "segment" (see later)-- on first
    reference, causes a fault which raises an interrupt which allows OS to check
    against ACL

ACL is checked when file opened for read or write, or when code file is to be executed. In (e.g.) Unix, access control is by program, allowing arbitrary policies.


## Capabilities

Associated with active subjects, so:
  * store in address space of subject
  * must make sure subject can't forge capabilities
  * easily accessible to hardware
  * can be used with high duty cycle e.g. as part of addressing hardware

Hardware capabilities:
  * have special machine instructions to modify (restrict) capabilities
  * support passing of capabilities on procedure (program) call

Software capabilities:
  * checked by encryption
  * nice for distributed systems


----

# OS Structures


## Dual-Mode Operation

<p class="center">
  <img src="modes.png" />
</p>

Simply want to stop buggy (or malicious) program from doing bad things
  * Trust boundary between user __application__ and the __OS__
  * Use hardware support to differentiate between (at least) two modes of
    operation
      1. User Mode : when executing on behalf of a user (i.e. application
         programs).
      2. Kernel Mode : when executing on behalf of the OS
  * Make certain instructions only possible in kernel mode, indicated by __mode
    bit__

E.g., x86: Rings 0--3, ARM has two modes plus `IRQ`, `Abort` and `FIQ`

Often "nested" (per x86 rings): further inside can do strictly more. Not ideal
-- e.g., stop kernel messing with applications -- but disjoint / overlapping
permissions hard


## Kernel-Based Operating Systems

<p class="left">
  <img src="kernel.png" />
</p>

Applications can't do IO due to protection so the OS does it on their behalf

This means we need a secure way for application to invoke OS: a
special (unprivileged) instruction to transition from user to kernel mode

Generally called a __trap__ or a __software interrupt__ since operates similarly
to (hardware) interrupt...

OS services accessible via software interrupt mechanism called __system calls__

OS has vectors to handle traps, preventing application from leaping to kernel
mode and then just doing whatever it likes

Alternative is for OS to emulate for application, and check every instruction,
as used in some virtualization systems, e.g., QEMU


## Microkernel Operating Systems

Result? We've protected "privileged instructions" via dual-mode operation,
memory via special hardware, and the CPU via use of a timer. But now
applications can't do much directly and must use OS to do it on their behalf. OS
must be very stable to support apps, so becomes hard to extend.

<p class="right">
  <img src="microkernel.png" />
</p>

Alternative is __microkernels__: move OS services into (local) servers, which may be privileged.

Increases both modularity and extensibility.

Still access kernel via system calls, but need new ways to access servers:
__Inter-Process Communication__ (IPC) schemes. Given talking to servers (largely) replaces trapping, need IPC schemes to be extremely efficient.


## Kernels vs Microkernels

So why isn't everything a microkernel?
  * Lots of IPC adds overhead, so microkernels (perceived as) usually performing
    less well
  * Microkernel implementation sometimes tricky: need to worry about
    synchronisation.
  * Microkernels often end up with redundant copies of OS data structures.

Thus many common OSs blur the distinction between kernel and microkernel.
  * e.g. linux is "kernel", but has kernel modules and certain servers.
  * e.g. Windows NT was originally microkernel (3.5), but now (4.0 onwards)
    pushed lots back into kernel for performance.
  * Unclear what the best OS structure is, or how much it really matters...


## Virtual Machines and Containers

More recently, trend towards encapsulating applications differently. Roughly
aimed towards making applications appear as if they're the only application
running on the system. Particularly relevant when building systems using
__microservices__. Protection, or __isolation__ at a different level.

  * __Virtual Machines__ encapsulate an entire running system, including the OS,
    and then boot the VM over a hypervisor.

    E.g., Xen, VMWare ESX, Hyper-V

  * __Containers__ expose functionality in the OS so that each container acts as
    a separate entity even though they all share the same underlying OS
    functionality.

    E.g., Linux Containers, FreeBSD Jails, Solaris Zones


## Sandboxes

From a user point of view, nowadays one often wants to protect applications from
each other, all owned by a single user

Indeed, with personal single-user machines now common (phones, tablets,
laptops), arguable that protection model is mismatched

<p class="center">
  <small><https://xkcd.com/1200/></small>
  <br/>
  <img src="authorization.png" />
</p>


## `pledge(2)`

One way to reduce the ability of a compromised program to do Bad Things(tm) is
to remove access to unnecessary system calls

Several attempts in different systems, with varying degrees of success, mostly
not very
  * hard to use correctly (e.g., Capsicum), or
  * introduce another component that needs to be watched (e.g., seccomp)

Observation:
  * most programs follow a pattern of `initialization()` then `main_loop()`, and
  * the `main_loop()` typically uses a much narrower class of system calls than
    `initialization()`

Result? `pledge(2)` -- ask the programmer to indicate explicitly which classes
of system call they wish to use at any point, e.g., `stdio`, `route`, `inet`


----

# Summary
