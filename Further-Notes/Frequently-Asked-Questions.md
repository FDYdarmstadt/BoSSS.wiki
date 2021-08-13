### Which data format is used?
Simulations are controlled via a [C#-Jupyter](../Getting-Started/BoSSSpad) notebook, 
i.e. one can even submit a compute job to some HPC-system from the notebook.
Grids can either be imported from Gmsh or -- if simple enough -- created directly in Jupyter; 
Initial and Boundary conditions are also set via the Jupyter notebook.

Internally, BoSSS stores in its own [database](../Getting-Started/Core-concepts) format. 
Roughly speaking, a directory with a unique ID is created per solver run, 
and pretty much everything is logged in it (startup settings, copy of stdout & stderr, 
performance instrumentation, and of course the results). 
With the Jupyter notebook you can then browse the database and extract information.

### What linear solvers are used?
For smaller systems (below a Million degrees-of-freedom),
sparse direct solvers PARDISO or MUMPS can be used;
For larger systems, admittedly, it's still a work in progress. 
We have multilevel block solvers here that go back to PARDISO or MUMPS internally.

### Which visualization can be used? How are higher order elements visualized?
Results can be exported from a BoSSS database to Tecplot files (`.plt`). 
Most people use 
[LLNL Visit](https://wci.llnl.gov/simulation/computer-codes/visit) (free), 
[Paraview](https://www.paraview.org/) (free) 
or [Tecplot](https://www.tecplot.com/) (commercial) work the same way.
For higher-order elements, "supersampling" is employed:
Each cell is divided several times, i.e. a low-order, high-res output is written.
E.g. in Visit, one can then use an "External Surfaces" operator to visualize the high-order elements.

### Is there a different approach between an End User and a Developer?
An End User only needs to 
[install the binary distribution](./Installation-and-Testing).
A developer also must install the binary distribution first,
and then clone the source code, e.g. from
- [public github](https://github.com/FDYdarmstadt/BoSSS)
- [internal gitlab](https://git.rwth-aachen.de/bosss1/experimental) (requires invitation)

