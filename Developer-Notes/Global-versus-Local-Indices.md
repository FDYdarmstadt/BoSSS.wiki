Due to MPI parallelization, global and local indices must be carefully distinguished when programming BoSSS.

Global indices are encoded using 64-bit integers (type `long`) while local indices are encoded using 32-bit integers (type `int`).

Global indices have to bee seen in the context of some `IPartitioning` object:
The current MPI process owns all global indices from `IPartitioning.i0` (including) to `IPartitioning.iE` (excluding).
All other indices outside of this _local range_ referred to as _external indices_ and the corresponding data items are typically stored on other MPI processes.

In contrast, local indices always start at 0 and go up to `IPartitioning.LocalLength`.
Obviously, on MPI rank 0, one has `IPartitioning.i0` = 0 and `IPartitioning.iE` = `IPartitioning.LocalLength`.

Thus, one can transform from local to global indices (in the local range) by adding `IPartitioning.i0` to the local index.


## Local External/Ghost Indices

For indices outside of the local range, there is, in general, no conversion to local indices available.
However, for certain data structures, some external data is mapped to local indices, starting at `IPartitioning.LocalLength`. 
One example for such a data structure are the cells of the mesh (`ILogicalCellData`) where a layer of _ghost cells_/_external cells_ around the part of the mesh which is owned by the respective MPI processor is stored for computing numerical fluxes at boundaries between processors. Here, these ghost cells are mapped into the local index range from
`ILogicalCellData.NoOfLocalUpdatedCells` (including) to `ILogicalCellData.Count`.
These can be translated to global indices via `IParallelization.GlobalIndicesExternalCells` and back via `IParallelization.Global2LocalIdx`.
