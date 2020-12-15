BoSSS contains a functionality for run-time instrumentation (how much time has been spend in which function), called _function tracing_, or just _FuncTracing_.
**If used correctly** it causes low overhead and can therefore also be used in production runs.

## Decorating functions

If a function should be traced, the developer need to add the following statements:
```csharp
   void ExampleFunction() {
       using(new FuncTrace()) {

           // Function/Method body

       } // end of tracing
   } // end of function
```
Special sub-sections of interest can be fenced by the `BlockTrace`:

``` csharp
   void ExampleFunction() {
       using(var tr = new FuncTrace()) {
           
           using (new BlockTrace("ExpensiveSubsectionName", tr)) {
               // sub-section of special interest
           }
           
       }
   }
```

### Which functions should be decorated?
The creation of a `FuncTrace` object is comparatively expensive.
Therefore, they 
**should be placed only in routines which are called rarely**,
i.e. a couple of times per time-step. they should not be used (at least not permanently)
for functions which are called for every cell or quadrature node.

A typical counter-example, where FuncTraces should **not** be added are 
all numerical fluxes. (The operator evaluation, however, also measures 
the time spent in numerical fluxes with a special low-overhead approach 
and integrates this into the statistic. In the summary file, see below,
search for block starting as `Flux-Eval:NonlinVolumeFormVectorizer...`.)

## Performance analysis

After completion of the BoSSS application, each MPI process crates files
`profiling_summary.n.txt` and `profiling_bin.n.txt`, where `n` is the MPI rank.
It is stored either in the Session directory (when saving to a database) 
or in the current working directory.

In the summary-file, the most interesting section is the Hitlist of 
expensive function calls:
```

Most expensive calls and blocks (sort by exclusive time):
=========================================================
Rank 1: 'BoSSS.Solution.GridUpdateDataVault_Adapt.RestoreDGField': 396 calls, 48.907% / 1.56E02 sec. runtime exclusive, 48.932% / 1.56E02 sec. runtime inclusive child calls, called by: 'BoSSS.Solution.GridUpdateDataVault_Adapt.RestoreTracker*72,Mesh Adaption*324'
Rank 2: 'duplicate Point elimination': 138 calls, 15.821% / 5.05E01 sec. runtime exclusive, 15.821% / 5.05E01 sec. runtime inclusive child calls, called by: 'BoSSS.Foundation.Grid.Classic.GridData+VertexData.CollectVertices*1,BoSSS.Solution.PlotDriver+ZoneDriver.InitializeVertice2*101'
Rank 3: 'integrand_evaluation': 811 calls, 8.285% / 2.64E01 sec. runtime exclusive, 10.648% / 3.4E01 sec. runtime inclusive child calls, called by: 'BoSSS.Foundation.Quadrature.Quadrature`2.Execute*5'
Rank 4: 'BoSSS.Solution.Application`1.RunSolverMode': 1 calls, 4.358% / 1.39E01 sec. runtime exclusive, 98.225% / 3.13E02 sec. runtime inclusive child calls, called by: 'root_frame*1'
Rank 5: 'BoSSS.Platform.Utils.Geom.PointLocalization..ctor': 138 calls, 4.175% / 1.33E01 sec. runtime exclusive, 4.175% / 1.33E01 sec. runtime inclusive child calls, called by: 'BoSSS.Foundation.Grid.Classic.GridData+VertexData.CollectVertices*1,BoSSS.Solution.PlotDriver+ZoneDriver.InitializeVertice2*101'
Rank 6: 'BoSSS.Foundation.Grid.Classic.GridData+EdgeData.DetermineEdgeTrafo': 37 calls, 3.547% / 1.13E01 sec. runtime exclusive, 3.547% / 1.13E01 sec. runtime inclusive child calls, called by: 'BoSSS.Foundation.Grid.Classic.GridData..ctor*1'
....

```

## Using FuncTracing for debugging
For debugging purposes, especially on HPC systems of for RELEASE-builds,
when the Visual Debugger cannot be used, one can activate on-line tracing.

When activated, 
every MPI process rank `n` writes a text file `trace.n.txt` which can be inspected
e.g. using the command-line tool `tail` (e.g. `tail -f trace.0.txt`); Like the profiling files,
the trace-files are either stored in the session directory or in the current working directory.

To activate tracing, use either the  command line option `--fulltracing` or set the 
`AppControl.TracingNamespaces` member of the application startup object.


