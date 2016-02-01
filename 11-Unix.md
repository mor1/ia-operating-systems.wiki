# [11] Case Study: Unix


## Outline

+ Introduction
+ Design Principles
    + Structural, Files, Directory Hierarchy
+ Filesystem
    + Files, Directories, Links, On-Disk Structures
    + Mounting Filesystems, In-Memory Tables, Consistency
+ IO
    + Implementation, The Buffer Cache
+ Processes
    + Unix Process Dynamics, Start of Day, Scheduling and States
+ The Shell
    + Examples, Standard IO
+ IPC
    + Pipes, Signals
+ Summary


----

# Introduction

+ __Introduction__
+ Design Principles
+ Filesystem
+ IO
+ Processes
+ The Shell
+ IPC
+ Summary


## History (I)

First developed in 1969 at Bell Labs (Thompson & Ritchie) as reaction to bloated
Multics. Originally written in PDP-7 asm, but then (1973) rewritten in the "new"
high-level language C so it was easy to port, alter, read, etc. Unusual due to
need for performance.

6th edition ("V6") was widely available (1976), including source meaning people
could write new tools and nice features of other OSes promptly rolled in.

V6 was mainly used by universities who could afford a minicomputer, but not
necessarily all the software required. The first really portable OS as same
source could be built for three different machines (with minor asm changes).

Bell Labs continued with V8, V9 and V10 (1989), but never really widely
available because V7 pushed to Unix Support Group (USG) within AT&T.

AT&T did System III first (1982), and in 1983 (after US
govt split Bells), System V. There was no System IV


## History (II)

By 1978, V7 available (for both the 16-bit PDP-11 and the new 32-bit VAX-11).
Subsequently, two main families: AT&T "System V", currently SVR4, and Berkeley:
"BSD", currently 4.4BSD.

Layer standardisation efforts (e.g. POSIX, X/OPEN) to homogenise.

USDL did SVR2 in 1984; SVR3 released in 1987; SVR4 in
1989 which supported the POSIX.1 standard.

In parallel with AT&T story, people at University of California at Berkeley
(UCB) added virtual memory support to "32V" [32-bit V7 for VAX] and created
3BSD.


## History (III)

4BSD development supported by DARPA who wanted (among other things) OS support
for TCP/IP.

By 1983, 4.2BSD released at end of original DARPA project.

1986 saw
4.3BSD released -- very similar to 4.2BSD, but lots of minor tweaks. 1988 had
4.3BSD Tahoe (sometimes 4.3.1) which included improved TCP/IP congestion
control. 19xx saw 4.3BSD Reno (sometimes 4.3.2) with further improved congestion
control. Large rewrite gave 4.4BSD in 1993; very different structure, includes
LFS, Mach VM stuff, stackable FS, NFS, etc.

Best known "UNIX" today is probably Linux, but also get FreeBSD, NetBSD, and
(commercially) Solaris, OSF/1, IRIX, and Tru64.


## Simplified Unix Family Tree

<p class="left" style="width:50%">
  <img src="unix_family.png" />
</p>

Linux arises (from minix?) around 1991 (version 0.01), or more realistically,
1994 (version 1.0). Linux version 2.0 out 1996. Version 2.2 was out in 1998/
early 1999?).

You're not expected to memorise this.


----

# Design Principles

+ Introduction
+ __Design Principles__
    + __Structural, Files, Directory Hierarchy__
+ Filesystem
+ IO
+ Processes
+ The Shell
+ IPC
+ Summary


## Design Features

Ritchie and Thompson (CACM, July 74), identified the (new) features of UNIX:
  * A hierarchical file system incorporating demountable volumes.
  * Compatible file, device and inter-process IO (naming schemes, access
    control)
  * Ability to initiate asynchronous processes. (i.e. address-spaces =
    heavyweight)
  * System command language selectable on a per-user basis.

Completely novel at the time: prior to this, everything was "inside" the OS. In
Unix separation between essential things (kernel) and everything else .

Among other things: allows user wider choice without increasing size of core OS;
allows easy replacement of functionality -- resulted in over 100 subsystems including a dozen languages.

Highly portable due to use of high-level language

Features which were not included: real time, multiprocessor support


## Structural Overview

<p class="left">
  <img src="unix_structure.png"/>
</p>

Clear separation between user and kernel portions was the big difference between
Unix and contemporary systems -- only the __essential__ features _inside_ OS,
not the editors, command interpreters, compilers, etc

Processes are unit of scheduling and protection: the command interpreter
(“shell”) just a process.

No concurrency within kernel.

All IO looks like operations on files: in Unix, everything is a file


----

# Filesystem

+ Introduction
+ Design Principles
+ __Filesystem__
    + __Files, Directories, Links, On-Disk Structures__
    + __Mounting Filesystems, In-Memory Tables, Consistency__
+ IO
+ Processes
+ The Shell
+ IPC
+ Summary


## File Abstraction

File as an unstructured sequence of bytes which was relatively unusual at the
time: most systems lent towards files being composed of records.
  * Cons: don't get nice type information; programmer must worry about format of
    things inside file.
  * Pros: less stuff to worry about in the kernel; and programmer has
    flexibility to choose format within file!

Represented in user-space by a file descriptor (`fd`) this is just an opaque
identifier -- a good technique for  ensuring protection between user and kernel.


## File Operations

Operations on files are:
  * `fd = open (pathname, mode)`
  * `fd = creat(pathname, mode)`
  * `bytes = read(fd, buffer, nbytes)`
  * `count = write(fd, buffer, nbytes)`
  * `reply = seek(fd, offset, whence)`
  * `reply = close(fd)`

The kernel keeps track of the current position within the file

Devices are represented by special files:
  * support above operations, although perhaps with bizarre semantics.
  * also have `ioctl` for access to device-specific functionality.


## Directory Hierarchy

<p class="right">
  <img src="unix-hierarchy.png"/>
</p>

Directories map names to files (and directories) starting from distinguished
root directory called `/`

Fully qualified pathnames mean performing traversal from root.

Every directory has `.` and `..` entries: refer to self and parent respectively.
Also have shortcut of __current working directory__ (cwd) which allows relative
path names; and the shell provides access to home directory as ~username (e.g.
`~mort`/). Note that kernel knows about former but not latter

Structure is a tree in general though this is slightly relaxed


## Aside: Password File

  * `/etc/passwd` holds list of password entries of the form
    `user-name:encrypted-passwd:home-directory:shell`
  * Also contains user-id, group-id (default), and friendly name.
  * Use one-way function to encrypt passwords i.e. a function which is easy to
    compute in one direction, but has a hard to compute inverse. To login:
      * Get user name
      * Get password
      * Encrypt password
      * Check against version in /etc/password
      * If ok, instantiate login shell.
      * Otherwise delay and retry, with upper bound on retries
  * Publicly readable since lots of useful info there but permits offline attack
  * Solution: shadow passwords (`/etc/shadow`)


## File System Implementation

<p class="center" style="width:65%">
  <img src="inode.png" />
</p>

Inside the kernel, a file is represented by a data structure called an
__index-node__ or __i-node__ which hold file meta-data: owner, permissions,
reference count, etc. and location on disk of actual data (file contents).


## I-nodes

  * Why don't we have all blocks in a simple table?
  * Why have first few in inode at all?
  * How many references to access blocks at different places in the file?
  * If block can hold 512 block-addresses (e.g. blocks are 4K, block addresses
    are 8 bytes), what is max size of file (in blocks)?
  * Where is the filename kept?


## Directories and Links

<p class="right">
  <img src="links.png" />
</p>

Directory is (just) a file which maps filenames to i-nodes -- that is, it has
its own i-node pointing to its contents.

An instance of a file in a directory is a (hard) link hence the reference count
in the i-node.
Directories can have at most 1 (real) link. Why?

Also get soft- or symbolic-links: a 'normal' file which contains a filename.


## On-Disk Structures

<p class="center">
  <img src="unix_ondisk.png" />
</p>

A disk consists of a boot block followed by one or more partitions. Very old
disks would have just a single partition. Nowadays have a __boot block__
containing a partition table allowing OS to determine where the filesystems are.

Figure shows two completely independent filesystems; this is not replication for
redundancy. Also note inode table $\gg$ than superblock; data blocks $\gg$ than
inode table.


## On-Disk Structures

A partition is just a contiguous range of _N_ fixed-size blocks of size _k_ for
some _N_ and _k_, and a Unix filesystem resides within a partition.

Common block sizes: 512 bytes, 1K, 2K, 4K, 8K.

Superblock contains info such as:
  * number of blocks and free blocks in filesystem
  * start of the free-block and free-inode list
  * various bookkeeping information.

Free blocks and inodes intermingle with allocated ones.

On-disk have a chain of tables (with head in superblock) for each of these.
Unfortunately this leaves superblock and inode-table vulnerable to head crashes
so we must replicate in practice. In fact, now a wide range of Unix filesystems
that are completely different; e.g., log-structure


## Mounting Filesystems

<p class="right">
  <img src="mount.png" />
</o>

Entire filesystems can be mounted on an existing directory in an already mounted filesystem.

At very start, only `/` exists so must mount a root filesystem.

Subsequently can mount other filesystems, e.g. `mount("/dev/hda2", "/home",
options)`

Provides a unified name-space: e.g. access `/home/mort/` directly. (contrast
with Windows9x or NT)

Cannot have hard links across mount points: why? What about soft links?


## In-Memory Tables

<p class="right">
  <img src="unix_filetables.png" />
</p>

Recall process sees files as file descriptors

In implementation these are just indices into process-specific open file table

Entries point to system-wide open file table. Why?

These in turn point to (in memory) inode table.


## Access Control

<p class="center">
  <img src="unix_perms.png" />
</p>

Access control information held in each inode
  * Three bits for each of owner, group and world: read, write and execute.
  * What do these mean for directories? Read entry, write entry, traverse
    directory

In addition have setuid and setgid bits:
  * normally processes inherit permissions of invoking user.
  * setuid/setgid allow user to "become" someone else when running a given
    program.
  * e.g. prof owns both executable test (0711 and setuid), and score file (0600)


## Consistency Issues

To delete a file, use the `unlink` system call -- from the shell, this is `rm
 <filename>`

Procedure is:
  * check if user has su cient permissions on the file (must have write access).
  * check if user has su cient permissions on the directory (must have write
    access).
  * if ok, remove entry from directory.
  * Decrement reference count on inode.
  * if now zero:free data blocks and free inode.

If crash: must check entire filesystem for any block unreferenced and any block
double referenced.

Crash detected as OS knows if crashed because root fs not unmounted cleanly.


## Unix Filesystem: Summary

  * Files are unstructured byte streams.
  * Everything is a file: "normal" files, directories, symbolic links, special
    files.
  * Hierarchy built from root (`/`)
  * Unified name-space (multiple filesystems may be mounted on any leaf
    directory).
  * Low-level implementation based around inodes.
  * Disk contains list of inodes (along with, of course, actual data blocks).
  * Processes see file descriptors: small integers which map to system file
    table.
  * Permissions for owner, group and everyone else.
  * Setuid/setgid allow for more flexible control.
  * Care needed to ensure consistency.


----

# IO

+ Introduction
+ Design Principles
+ Filesystem
+ __IO__
    + __Implementation, The Buffer Cache__
+ Processes
+ The Shell
+ IPC
+ Summary


## IO Implementation

  * Everything accessed via the file system.
  * Two broad categories: block and character; ignoring low-level gore:
      * Character IO low rate but complex-- most functionality is in the
        "cooked" interface
      * Block IO simpler but performance matters-- emphasis on the buffer cache

<p class="center">
  <img src="unix_io.png" />
</p>


## The Buffer Cache

Basic  idea: keep copy of some parts of disk in memory for speed

On read do:
  * Locate relevant blocks (from inode)
  * Check if in buffer cache.
  * If not, read from disk into memory.
  * Return data from buffer cache.

On write do same first three, and then update version in cache, not on disk.
  * "Typically" prevents 85% of implied disk transfers.
  * But when does data actually hit disk?
  * Call `sync` every 30 seconds to flush dirty buffers to disk.
<!-- .element: class="fragment" data-fragment-index="1" -->

  * Can cache metadata too -- what problems can that cause?
<!-- .element: class="fragment" data-fragment-index="2" -->


----

# Processes

+ Introduction
+ Design Principles
+ Filesystem
+ IO
+ __Processes__
    + __Unix Process Dynamics, Start of Day, Scheduling and States__
+ The Shell
+ IPC
+ Summary


## Unix Processes

<p class="left">
  <img src="unix_process.png" />
</p>

Recall: a process is a program in execution.

Processes have three segments: text, data and stack. Unix processes are
heavyweight.

__Text__: holds the machine instructions for the program.

__Data__: contains variables and their values.

__Stack__: used for activation records (i.e. storing local variables,
parameters, etc).


## Unix Process Dynamics

Process is represented by an opaque process id (`pid`), organised hierarchically
with parents creating children. Four basic operations:

  * `pid = ` __`fork`__ `()`
  * `reply =` __`execve`__`(pathname, argv, envp)`
  * __`exit`__(status)
  * `pid =` __`wait`__` (status)`

<p class="right">
  <img src="proclife.png" />
</p>

`fork()` nearly always followed by `exec()` leading to `vfork()` and/or
copy-on-write (COW). Also makes a copy of entire address space which is not
terribly efficient


## Start of Day

Kernel (`/vmunix`) loaded from disk (how-- where's the filesystem?) and
execution starts. Mounts root filesystem. Process 1 (`/etc/init`) starts
hand-crafted.

`init` reads file `/etc/inittab` and for each entry:
  * opens terminal special file (e.g. `/dev/tty0`)
  * duplicates the resulting fd twice.
  * forks an `/etc/tty` process.

Each tty process next: initialises the terminal; outputs the string `login:` &
waits for input; `execve()`'s `/bin/login`

login then: outputs "password:" & waits for input; encrypts password and checks
it against `/etc/passwd.`; if ok, sets uid & gid, and `execve()`’s shell.

Patriarch init resurrects `/etc/tty` on exit.


## Unix Process Scheduling (I)

  * Priorities 0-127; user processes >= PUSER = 50. Round robin within
    priorities, quantum 100ms.
  * Priorities are based on usage and `nice`, i.e.
      `$$ P_j(i) = Base_j + \frac{CPU_j(i-1)}{4} + 2 \times nice_j $$`
    gives the priority of process _j_ at the beginning of interval _i_ where:
      `$$ CPU_j(i) = \frac{2 \times load_j}{(2 \times load_j) + 1}
    CPU_j(i-1) + nice_j $$`
    and $nice_j$ is a (partially) user controllable adjustment parameter in the
    range $[-20, 20]$
  * $load_j$ is the sampled average length of the run queue in which process $j$
    resides, over the last minute of operation


## Unix Process Scheduling (II)

  * Thus if e.g. load is 1 this means that roughly 90% of 1s CPU usage is
    "forgotten" within 5s.
  * Base priority divides processes into bands; CPU and nice components prevent
    processes moving out of their bands. The bands are
      * swapper; block IO device control; file manipulation; character IO device
        control; user processes
      * Within the user process band the execution history tends to penalize CPU
        bound processes at the expense of IO bound processes


## Unix Process States

<p class="left">
  <img src="unix_procstates.png" />
</p>

|    |   |                     |    |   |                         |
| -- | - | ------------------  | -- | - | ----------------------- |
| ru | = | running (user-mode) | rk | = | running (kernel-mode)   |
| z  | = | zombie              | p  | = | pre-empted              |
| sl | = | sleeping            | rb | = | runnable                |
| c  | = | created             |    |   |                         |

NB. This is simplified -- see CS section 23.14 for detailed descriptions of all
states/transitions.


----

# The Shell

+ Introduction
+ Design Principles
+ Filesystem
+ IO
+ Processes
+ __The Shell__
    + __Examples, Standard IO__
+ IPC
+ Summary


## The Shell

<p class="right">
  <img src="shell.png" />
</p>

Shell just a process like everything else. Needn't understand commands, just
files.

Uses path for convenience, to avoid needing fully qualified pathnames.

Conventionally `&` specifies background.

Parsing stage (omitted) can do lots: wildcard expansion ("globbing"), "tilde"
processing.


## Shell Examples
```bash
$
$ cd src
$ pwd
/Users/mort/src
$ ls -F
awk-scripts/    karaka/         ocamllint/          sh-scripts/
backup-scripts/ mrt.0/          opensharingtoolkit/ sockman/
bib2x-0.9.1/    ocal/           pandoc-templates/   tex/
c-utils/        ocaml/          pttcp/              tmp/
dtrace/         ocaml-libs/     pyrt/               uon/
exapraxia-gae/  ocaml-mrt/      python-scripts/         vbox-bridge/
external/       ocaml-pst/      r/
junk/           ocaml.org/      scrapers/
$ cd python-scripts/
/Users/mort/src/python-scripts
$ ls -lF
total 224
-rw-r--r--   1 mort  staff  17987  2 Jan  2010 LICENSE
-rw-rw-r--   1 mort  staff   1692  5 Jan 09:18 README.md
-rwxr-xr-x   1 mort  staff   6206  2 Dec  2013 bberry.py*
-rwxr-xr-x   1 mort  staff   7286 14 Jul  2015 bib2json.py*
-rwxr-xr-x   1 mort  staff   7205  2 Dec  2013 cal.py*
-rw-r--r--   1 mort  staff   1860  2 Dec  2013 cc4unifdef.py
-rwxr-xr-x   1 mort  staff   1153  2 Dec  2013 filebomb.py*
-rwxr-xr-x   1 mort  staff   1059  2 Jan  2010 forkbomb.py*
-rwxr-xr-x   1 mort  staff   5170  2 Dec  2013 ghpy.py*
-rwxr-xr-x   1 mort  staff   6931  2 Dec  2013 ip2as.py*
-rwxr-xr-x   1 mort  staff   2241  2 Dec  2013 jsonpretty.py*
-rwxr-xr-x   1 mort  staff   1277  9 Jan  2010 num.py*
-rwxr-xr-x   1 mort  staff   3405  2 Dec  2013 pdump.py*
-rwxrwxr-x   1 mort  staff  16036  2 Dec  2013 skrype.py*
-rwxr-xr-x   1 mort  staff   3242  2 Dec  2013 slots.py*
drwxrwxr-x  16 mort  staff    544 16 Jul  2011 t/
-rwxr-xr-x   1 mort  staff   2993  2 Dec  2013 tdump2txt.py*
$ ls -lF ip2as.py
-rwxr-xr-x  1 mort  staff  6931  2 Dec  2013 ip2as.py*
$ wc ip2as.py
     217     835    6931 ip2as.py
```

Prompt is `$`. Use `man` to find out about commands. User friendly?


## Standard IO

Every process has three fds on creation:
  * `stdin`: where to read input from.
  * `stdout`: where to send output.
  * `stderr`: where to send diagnostics.

Normally inherited from parent, but shell allows redirection to/from a file,
e.g.:
  * `ls >listing.txt`
  * `ls >&listing.txt`
  * `sh <commands.sh`.

Consider: `ls >temp.txt; wc <temp.txt >results`
  * Pipeline is better (e.g. `ls | wc >results`)
  * Unix commands are often filters, used to build very complex command lines.
  * Redirection can cause some buffering subtleties.


----

# IPC

+ Introduction
+ Design Principles
+ Filesystem
+ IO
+ Processes
+ The Shell
+ __IPC__
    + __Pipes, Signals__
+ Summary


## Pipes

<p class="center" style="width:55%">
  <img src="pipes.png" />
</p>

One of the basic Unix IPC schemes, logically consisting of a pair of fds, e.g.
`reply = pipe( int fds[2] )`

Concept of "full" and "empty" pipes.

Only allows communication between processes with a common ancestor (why?) --
named pipes address this.


## Signals

Other basic form of IPC. Pipes need planning, and cannot originate a message
from "the kernel" -- use __signals__. Similar to a (software) interrupt having
very low information content

Essentially just a single (small) number, e.g.,
  * `SIGINT`: user hit Ctrl-C.
  * `SIGSEGV`: program error.
  * `SICHLD`: a death in the family...
  * `SIGTERM`: ... or closer to home.

Unix allows processes to catch signals, e.g., Job control:
  * `SIGTTIN`, `SIGTTOU` sent to bg processes
  * `SIGCONT` turns bg to fg, `SIGSTOP` does the reverse.
  * Cannot catch SIGKILL (hence `kill -9`)

Signals can also be used for timers, window resize, process tracing, ...


----

# Summary

+ Introduction
+ Design Principles
+ Filesystem
+ IO
+ Processes
+ The Shell
+ IPC
+ __Summary__


## Main Unix Features

  * file abstraction
      * a file is an unstructured sequence of bytes
      * (not really true for device and directory files)
  * hierarchical namespace
      * directed acyclic graph (if exclude soft links) ⇤ can recursively mount
        filesystems
  * heavy-weight processes
  * IPC: pipes & signals
  * IO: block and character
  * dynamic priority scheduling
      * base priority level for all processes
      * priority is lowered if process gets to run
      * over time, the past is forgotten
  * But V7 had inflexible IPC, ine cient memory management, and poor kernel
    concurrency
  * Later versions address these issues.


----

# Summary

+ Introduction
+ Design Principles
    + Structural, Files, Directory Hierarchy
+ Filesystem
    + Files, Directories, Links, On-Disk Structures
    + Mounting Filesystems, In-Memory Tables, Consistency
+ IO
    + Implementation, The Buffer Cache
+ Processes
    + Unix Process Dynamics, Start of Day, Scheduling and States
+ The Shell
    + Examples, Standard IO
+ IPC
    + Pipes, Signals
+ Summary
