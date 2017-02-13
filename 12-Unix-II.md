# [12] Case Study: Unix


## Outline

+ IO
    + Implementation, The Buffer Cache
+ Processes
    + Unix Process Dynamics, Start of Day, Scheduling and States
+ The Shell
    + Examples, Standard IO
+ Main Unix Features


----

# IO

+ __IO__
    + __Implementation, The Buffer Cache__
+ Processes
+ The Shell
+ Summary


## IO Implementation

  * Everything accessed via the file system
  * Two broad categories: block and character; ignoring low-level gore:
      * Character IO low rate but complex &mdash; most functionality is in the
        "cooked" interface
      * Block IO simpler but performance matters &mdash; emphasis on the buffer
        cache

<p class="center">
  <img src="unix_io.png" />
</p>


## The Buffer Cache

Basic  idea: keep copy of some parts of disk in memory for speed

On read do:
  * Locate relevant blocks (from inode)
  * Check if in buffer cache
  * If not, read from disk into memory
  * Return data from buffer cache

On write do same first three, and then update version in cache, not on disk
  * "Typically" prevents 85% of implied disk transfers
  * But when does data actually hit disk?
  * Call `sync` every 30 seconds to flush dirty buffers to disk
<!-- .element: class="fragment" data-fragment-index="1" -->

  * Can cache metadata too &mdash; what problems can that cause?
<!-- .element: class="fragment" data-fragment-index="2" -->


----

# Processes

+ IO
+ __Processes__
    + __Unix Process Dynamics, Start of Day, Scheduling and States__
+ The Shell
+ Main Unix Features


## Unix Processes

<p class="left">
  <img src="unix_process.png" />
</p>

Recall: a process is a program in execution

Processes have three segments: text, data and stack. Unix processes are
heavyweight

__Text__: holds the machine instructions for the program

__Data__: contains variables and their values

__Stack__: used for activation records (i.e. storing local variables,
parameters, etc.)


## Unix Process Dynamics

Process is represented by an opaque process id (`pid`), organised hierarchically
with parents creating children. Four basic operations:

  * `pid = ` __`fork`__ `()`
  * `reply =` __`execve`__`(pathname, argv, envp)`
  * __`exit`__`(status)`
  * `pid =` __`wait`__` (status)`

<p class="right">
  <img src="proclife.png" />
</p>

`fork()` nearly always followed by `exec()` leading to `vfork()` and/or
copy-on-write (COW). Also makes a copy of entire address space which is not
terribly efficient


## Start of Day

Kernel (`/vmunix`) loaded from disk (how &mdash; where's the filesystem?) and
execution starts. Mounts root filesystem. Process 1 (`/etc/init`) starts
hand-crafted

`init` reads file `/etc/inittab` and for each entry:
  * Opens terminal special file (e.g. `/dev/tty0`)
  * Duplicates the resulting fd twice.
  * Forks an `/etc/tty` process.

Each tty process next: initialises the terminal; outputs the string `login:` &
waits for input; `execve()`'s `/bin/login`

login then: outputs "password:" & waits for input; encrypts password and checks
it against `/etc/passwd`; if ok, sets uid & gid, and `execve()` shell

Patriarch init resurrects `/etc/tty` on exit


## Unix Process Scheduling (I)

  * Priorities 0&mdash;127; user processes `$\geq$` PUSER = 50. Round robin
    within priorities, quantum 100ms.
  * Priorities are based on usage and `nice`, i.e. `$$ P_j(i) = \hbox{Base}_j +
      \frac{\hbox{CPU}_j(i-1)}{4} + 2 \times \hbox{nice}_j $$` gives the
      priority of process _j_ at the beginning of interval _i_ where: `$$
      \hbox{CPU}_j(i) = \frac{2 \times \hbox{load}_j}{(2 \times \hbox{load}_j) +
      1} \hbox{CPU}_j(i-1) + \hbox{nice}_j $$` and $\hbox{nice}_j$ is a
      (partially) user controllable adjustment parameter in the range $[-20,
      20]$
  * $\hbox{load}_j$ is the sampled average length of the run queue in which
    process $j$ resides, over the last minute of operation


## Unix Process Scheduling (II)

  * Thus if e.g. load is 1 this means that roughly 90% of 1s CPU usage is
    "forgotten" within 5s
  * Base priority divides processes into bands; CPU and nice components prevent
    processes moving out of their bands. The bands are:
      * Swapper; Block IO device control; File manipulation; Character IO device
        control; User processes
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

NB. This is simplified &mdash; see _Concurrent Systems_ section 23.14 for
detailed descriptions of all states/transitions


----

# The Shell

+ IO
+ Processes
+ __The Shell__
    + __Examples, Standard IO__
+ Main Unix Features


## The Shell

<p class="right">
  <img src="shell.png" />
</p>

Shell just a process like everything else. Needn't understand commands, just
files

Uses path for convenience, to avoid needing fully qualified pathnames

Conventionally `&` specifies background

Parsing stage (omitted) can do lots: wildcard expansion ("globbing"), "tilde"
processing


## Shell Examples
```bash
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
  * `stdin`: where to read input from
  * `stdout`: where to send output
  * `stderr`: where to send diagnostics

Normally inherited from parent, but shell allows redirection to/from a file,
e.g.,
  * `ls >listing.txt`
  * `ls >&listing.txt`
  * `sh <commands.sh`

Consider: `ls >temp.txt; wc <temp.txt >results`
  * Pipeline is better (e.g. `ls | wc >results`)
  * Unix commands are often filters, used to build very complex command lines
  * Redirection can cause some buffering subtleties


----

# Main Unix Features

+ IO
+ Processes
+ The Shell
+ __Main Unix Features__


## Main Unix Features

  * File abstraction
      * A file is an unstructured sequence of bytes
      * (Not really true for device and directory files)
  * Hierarchical namespace
      * Directed acyclic graph (if exclude soft links)
      * Thus can recursively mount filesystems
  * Heavy-weight processes
  * IO: block and character
  * Dynamic priority scheduling
      * Base priority level for all processes
      * Priority is lowered if process gets to run
      * Over time, the past is forgotten
  * But V7 had inflexible IPC, inefficient memory management, and poor kernel
    concurrency
  * Later versions address these issues.


----

# Summary

+ IO
    + Implementation, The Buffer Cache
+ Processes
    + Unix Process Dynamics, Start of Day, Scheduling and States
+ The Shell
    + Examples, Standard IO
+ Main Unix Features
