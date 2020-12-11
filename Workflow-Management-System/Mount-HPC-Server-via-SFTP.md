The quasi-standard for interacting with a Unix- or Linux-based HPC system is to login to a _Head Node_ via SSH. At this Head-Node, one compiles his code and then _submits_ a _compute job_ to a _batch system_ (e.g. [Slurm](https://slurm.schedmd.com/documentation.html)). 

It is, of course, possible to use such a workflow with BoSSS, 
given that the required Build-Tools for C# are available on the Head node. 
Alternatively, one can also use the Workflow management in BoSSS 
in order to send compute jobs **directly** from a personal computer
to a HPC system running the Slurm Workload Manager.

A prerequisite therefore is that the Users Home directory (and also additional storage directories) are mounted in the filesystem of the personal computer.
Since most HPC systems can only be accessed via SSH, 


