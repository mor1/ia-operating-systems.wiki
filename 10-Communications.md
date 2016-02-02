## Communication

+ Conceptually
    + Pass data between entities (whatever they are)
    + Requires some form of protocol: rules of engagement
    + E.g., data format, commands, identification of parties, discovery of
      parties
    + (...plus errors, flow control, access control, ...)

+ Inter-thread communication
    + Application source-code level
    + Shared variables between threads
    + Concurrency problems
+ Inter-process communication
    + Requires involvement of OS
    + (http://beej.us/guide/bgipc/output/html/singlepage/bgipc.html)
    + fork(2)
    + signals
    + pipes
    + fifos (named pipes)
    + shared memory
    + (unix domain) sockets
+ Inter-machine communication
    + Networking
    + Same concepts but harder implementation: asynchrony, unreliability
    + (more later)
