Due to MPI parallelization, global and local indices must be carefully distinguished when programming BoSSS.

Global indices are encoded using 64-bit integers (type `long`) while local indices are encoded using 32-bit integers (type `int`).
