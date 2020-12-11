The quasi-standard for interacting with a Unix- or Linux-based HPC system is to login to a _Head Node_ via SSH. At this Head-Node, one compiles his code and then _submits_ a _compute job_ to a _batch system_ (e.g. [Slurm](https://slurm.schedmd.com/documentation.html)). 

It is, of course, possible to use such a workflow with BoSSS, 
given that the required Build-Tools for C# are available on the Head node. 
Alternatively, one can also use the Workflow management in BoSSS 
in order to send compute jobs **directly** from a personal computer
to a HPC system running the Slurm Workload Manager.

A prerequisite therefore is that the Users Home directory (and also additional storage directories) are mounted in the filesystem of the personal computer.
Since most HPC systems can only be accessed via SSH, the recommended practice is
to use a SSH-Filesystem for this.

## Linux

SSHFS (Secure SHell FileSystem [SSHFS on Wikipedia](https://en.wikipedia.org/wiki/SSHFS)) 
is a file system for Linux 
(and other operating systems with a FUSE implementation, such as Mac OS X or FreeBSD) 
capable of operating on files on a remote computer 
using just a secure shell login on the remote computer.
For further configuration, we refer the interested user to the existing, extensive documentation on SSHFS, availiable on the Internat.

## Windows

An open-source port of the Linux-SSHFS to windows is 
[SSHFS For Windows](https://github.com/billziss-gh/sshfs-win). 
By the time of writing (Dec. 2020), it provides decent performance and stability
as well a sufficient documentation.

Hint: Use the "Map Network drive..." action form Windows Explorer and connect any
drive letter to the remote location `\\sshfs\$username@$host`; this will mount the Users Home-directory. For any other directory, one can append a relative location after the host-specifier,
e.g. `\\sshfs\$username@$host\..\..\scratch\fk69umer`.

As an alternative to _SSHFS For Windows_, we can also recommend
the commercial product [ExpanDrive](https://www.expandrive.com/).

