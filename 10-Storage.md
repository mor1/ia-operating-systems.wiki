# [09] Storage


## Outline

+ File Concepts
    + Filesystems
    + Naming Files
    + File Metadata
+ Directories
    + Name Space Requirements
    + Structure
    + Implementation
+ Files
    + Operations
    + Implementation
    + Access Control, Existence Control, Concurrency Control


----

# File Concepts

+ __File Concepts__
    + __Filesystems__
    + __Naming Files__
    + __File Metadata__
+ Directories
+ Files


## Filesystem

<p class="right" style="width:60%">
  <img src="filemgt.png" />
</p>

We will look only at very simple filesystems here, having two main components:
1. __Directory Service__, mapping names to file identifiers, and handling access
   and existence control
2. __Storage Service__, providing mechanism to store data on disk, and including
   means to implement directory service


## What is a File?

The basic abstraction for non-volatile storage:
  * User abstraction &mdash; compare/contrast with segments for memory
  * Many different types:
      * Data: numeric, character, binary
      * Program: source, object, executable
      * "Documents"
  * Typically comprises a single contiguous logical address space

Can have varied internal structure:
  * None: a simple sequence of words or bytes
  * Simple record structures: lines, fixed length, variable length
  * Complex internal structure: formatted document, relocatable object file


## What is a File?

OS split between _text_ and _binary_ is quite common where text files are
treated as
  * A sequence of lines each terminated by a special character, and
  * With an explicit EOF character (often)

Can map everything to a byte sequence by inserting appropriate control
characters, and interpretation in code. Question is, who decides:
  * OS: may be easier for programmer but will lack flexibility
  * Programmer: has to do more work but can evolve and develop format


## Naming Files

Files usually have at least two kinds of "name":
  * __System file identifier__ (SFID): (typically) a unique integer value
    associated with a given file, used within the filesystem itself
  * __Human name__, e.g. `hello.java`: what users like to use
  * May have a third, __User File Identifier__ (UFID) used to identify open
    files in applications

Mapping from human name to SFID is held in a directory, e.g.,
<p class="left">
  <img src="directory.png" />
</p>

Note that directories are _also_ non-volatile so they must be stored on disk
along with files &mdash; which explains why the storage system sits "below" the
directory service


## File Metadata

<p class="left" style="width:50%">
  <img src="meta-data.png" />
</p>

NB. Having resolved the name to an SFID, the actual mapping from SFID to __File
Control Block__ (FCB) is OS and filesystem specific

In addition to their contents and their name(s), files typically have a number
of other attributes or __metadata__, e.g.,
  * __Location__: pointer to file location on device
  * __Size__: current file size
  * __Type__: needed if system supports different types
  * __Protection__: controls who can read, write, etc.
  * __Time__, __date__, and __user identification__: data for protection,
    security and usage monitoring


----

# Directories

+ File Concepts
+ __Directories__
    + __Name Space Requirements__
    + __Structure__
    + __Implementation__
+ Files


## Requirements

A __directory__ provides the means to translate a (user) name to the location of
the file on-disk. What are the requirements?
  * __Efficiency__: locating a file quickly.
  * __Naming__: user convenience
      * allow two (or, more generally, _N_) users to have the same name for
        different files
      * allow one file have several different names
  * __Grouping__: logical grouping of files by properties, e.g., "all Java
    programs", "all games"


## Early Attempts

  * __Single-level__: one directory shared between all users
      *  naming problem
      *   grouping problem
  * __Two-level directory__: one directory per user
      * access via pathname (e.g., `bob:hello.java`)
      * can have same filename for different user
      * ... but still no grouping capability.

Add a general  hierarchy for more flexibility


## Structure: Tree

<p class="left" style="width:50%">
  <img src="hierarchy.png" />
</p>

Directories hold files or [further] directories, reflecting structure of
organisation, users' files, etc

Create/delete files relative to a given directory

Efficient searching and arbitrary grouping capability

The human name is then the full path name, though these can get unwiedly, e.g.,
`/usr/groups/X11R5/src/mit/server/os/4.2bsd/utils.c`. Resolve with __relative
naming__, __login directory__, __current working directory__. Sub-directory
deletion either by requiring directory empty, or by recursively deleting


## Structure: DAG

<p class="left" style="width:50%">
  <img src="dag.png" />
</p>

Hierarchy useful but only allows one name per file. Extend to __directed acyclic
graph__ (DAG) structure: allow shared subdirectories and files, and multiple
aliases for same thing

Manage dangling references: use back-references or reference counts

Other issues include: __deletion__ (more generally, permissions) and knowing
when ok to free disk blocks; __accounting__ and who gets "charged" for disk
usage; and __cycles__, and how we prevent them


## Directory Implementation

<p class="center" style="width:40%">
  <img src="traverse.png" />
</p>

Directories are non-volatile so store as "files" on disk, each with own SFID
  * Must be different types of file, for traversal
  * Operations must also be explicit as info in directory used for access
    control, or could (eg) create cycles
  * Explicit directory operations include:
      * Create/delete directory
      * List contents
      * Select current working directory
      * Insert an entry for a file (a "link")


----

# Files

+ File Concepts
+ Directories
+ __Files__
    + __Operations__
    + __Implementation__
    + __Access Control, Existence Control, Concurrency Control__


## Operations

<p class="right" style="width:45%">
  <img src="open-file-table.png" />
</p>

Basic paradigm of use is: open, use, close

Opening or creating a file: <br/>
`UFID = open(<pathname>)` or <br/>
`UFID = create(<pathname>)`
  * Directory service recursively searching directories for components of
    `<pathname>`
  * Eventually get `SFID` for file, from which `UFID` created and returned
  * Various modes can be used

Closing a file: `status = close(UFID)`
  * Copy [new] file control block back to disk and invalidate `UFID`


## Implementation

<p class="center">
  <img src="fpos.png" />
</p>

Associate a cursor or file position with each open file (viz. UFID), initialised
to start of file
  * Basic operations: read next or write next, e.g., `read(UFID, buf, nbytes)`,
    or `read(UFID, buf, nrecords)`

Access pattern:
  * __Sequential__: adds `rewind(UFID)` to above
  * __Direct Access__: `read(N)` or `write(N)` using `seek(UFID, pos)`
  * Maybe others, e.g., append-only, indexed sequential access mode (ISAM)


## Access Control

File owner/creator should be able to control what can be done, by whom
  * File usually only accessible if user has both directory and file access
    rights
  * Former to do with lookup process &mdash; can't look it up, can't open it
  * Assuming a DAG structure, do we use the presented or the absolute path

Access control normally a function of directory service so checks done at file
open time
  * E.g., read, write, execute, (append?), delete, list, rename
  * More advanced schemes possible (see later)


## Existence Control

What if a user deletes a file?
  * Probably want to keep file in existence while there is a valid pathname
    referencing it
  * Plus check entire FS periodically for garbage
  * Existence control can also be a factor when a file is renamed/moved.

&nbsp;
## Concurrency Control

Need some form of locking to handle simultaneous access
  * Can be mandatory or advisory
  * Locks may be shared or exclusive
  * Granularity may be file or subset


----

# Summary

+ File Concepts
    + Filesystems
    + Naming Files
    + File Metadata
+ Directories
    + Name Space Requirements
    + Structure
    + Implementation
+ Files
    + Operations
    + Implementation
    + Access Control, Existence Control, Concurrency Control
