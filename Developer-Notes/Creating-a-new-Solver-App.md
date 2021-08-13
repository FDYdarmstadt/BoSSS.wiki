## Repository structure

At first, one has to mention that there are two repositories:
- [Public](https://github.com/FDYdarmstadt/BoSSS), which are completely open source.
- [Internal](https://git.rwth-aachen.de/bosss1/experimental),
  which also contain experimental and deprecated code;
  Access to those require invitation from the core developer team.

The structure of the internal repository is as follows:
```
  .
  public/
    doc/               
    examples/          
    InnoSetup/         
    libs/              
    LinuxSetup/        
    src/
     ilPSP/          
     L1-platform/    
     L2-foundation/  
     L3-solution/    
     L4-application/ 
     Utils/                      
     Public.sln      
  internal/
     src/
      experimental/
        L4-application/
        Master.sln
```
The public repository consists only of the `public` subdirectory above.
The naming of directories such as `doc`, `libs`, `src` is (hopefully) self-explanatory.
Within the source directory `src`, the code is organized into several layers, 
which build upon each other, e.g. code within `L3-solution` builds upon all lower layers
(`ilPSP`, `L1-platform`, `L2-foundation`).

The role of the layers is roughly the following:
- `ilPSP`: Bindings to third-party-libraries, e.g. [MPI](), [BLAS], [LAPACK], etc.;
  Sparse Matrix solvers on matrix level, i.e. without especial consideration for 
  discontinuous Galerkin.
  (Rem: ilPSP is an abbreviation for "Intermediate Language Parallel Scientific Platform",
  once considered as a standalone project independent of BoSSS).
- `L1-platform`: Additional basic functionality, e.g. for Sparse Matrices.
   Might be merged with `ilPSP` in future.
- `L2-foundation`:
   grid/mesh handling, 
   spatial discretization for DG and XDG,
   [BoSSS database](/Getting-Started/Core-concepts#databases)
- `L3-solution`: 
   application management (i.e. base-classes for apps),
   temporal integration,
   advanced sparse solvers which exploit the DG structure,
   post-processing and statistic routines
- `L4-application`: solver apps, such as for 
   compressible and incompressible Navier-Stokes,
   as well as the [BoSSSpad](/Getting-Started/BoSSSpad) library


Of special importance are the so-called **solution files** 
`Public.sln` and `Master.sln`.
These are main entry points to compile the entire code (similar to Unix makefiles).
`Public.sln` compiles only code within the `public` subdirectory,
while `Master.sln` compiles both, code in `public` **and** `internal`.

## understanding the dotnet compilation process

Beyond the layer structure, the code is organized into so-called 
C#-projects.
Each of the layer directories (`ilPSP`, `L1-platform`, etc.)
contains one or more projects.
A project is simply a directory containing a set of source 
files which are compiled together.
Remark: in contrast to C or C++, where a compiler compiles each file individually,
the C#-compiler compiles all files in a project "at once".
Each 






* (FK) Kurz und Knapp: dotnet compilation process. VS Solution file (`.sln`), `.csproj`, insbes. Referenzen


Separate Dokumente:

* (FK) Eigene App in Visual Studio kreieren? (Bestehenede App kopieren und Ausschlachten)
* 