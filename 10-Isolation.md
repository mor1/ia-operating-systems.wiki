## Isolation

build off process model -- core primitive is to isolate and enforce mediation on
communication, broadly conceived (method invocation on objects) -- trusted
computing base -- xen vs linux -- the move from multiple users, process
identified by user to sandboxing (one user, many processes that must be mutually
protected) -- ref capsicum (CACM article)

NB from syllabus:
"Protection. Requirements. Subjects and objects. Design principles.
Authentication schemes. Access matrix: ACLs and capabilities. Combined scheme.
Covert channels. [1 lecture] " so need to mesh into that

+ Protection
    + Protection and Sharing
    + Design of Protection System
[
+ (Authentication)
    + Mutual suspicion
    + Authentication of User to System (1)
    + Authentication of User to System (2)
    + Authentication of System to User
]
# + Access matrix
#     + Access Control Lists
#     + Capabilities
[
+ Capability based addressing
    + Implementations
    + Password Capabilities
+ Covert channels
]

### sandboxes:


chroot:

freebsd jails:

solaris zones: w labels
http://us-east.manta.joyent.com/jmc/public/opensolaris/ARChive/PSARC/2002/174/zones-design.spec.opensolaris.pdf

capabilities: crypto labels ?
(capsicum)

