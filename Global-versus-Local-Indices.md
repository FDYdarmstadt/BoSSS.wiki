Due to MPI parallelization, global and local indices must be carefully distinguished when programming BoSSS.

Global indices are encoded using 64-bit integers (type `long`) while local indices are encoded using 32-bit integers (type `int`).

Global indices have to bee seen in the context of some `IPartitioning` object:
The current MPI process owns all global indices from `IPartitioning.i0` (including) to `IPartitioning.iE` (excluding).
All other indices outside of this range referred to as _external indices_ and the corresponding data items are typically stored on other MPI processes.

In contrast, local indices always start at 0 and go up to `IPartitioning.LocalLength`.
Obviously, on MPI rank 0, ne has `IPartitioning.i0` = 0 and `IPartitioning.iE` = `IPartitioning.LocalLength`.

Thus, one can transform from local to global indices (in the local range) by adding `IPartitioning.i0` to the local index.

