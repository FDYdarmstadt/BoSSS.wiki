Before one can start developing his own Solver App, 
e.g. for some special partial differential equation that is not supported by any other 
existing solver, or adding extending an existing solver, 
a certain base knowledge is required.

## Repository structure

At first, one needs to obtaining the source code.
There are two repositories one can clone from:
- [Public](https://github.com/FDYdarmstadt/BoSSS), which are completely open source.
- [Internal](https://git.rwth-aachen.de/bosss1/experimental),
  which also contain experimental and deprecated code;
  Access to those require invitation from the core developer team.
- (Technically, it is possible co create a new solver without 
  any other BoSSS source code, by referencing libraries from the 
  binary end-user distribution. This is not recommended and not discussed here.)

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

Beyond the layer structure, the code is organized into so-called 
C#-projects.
Each of the layer directories (`ilPSP`, `L1-platform`, etc.)
contains one or more projects.
A project is simply a **directory** containing a set of source 
files which are compiled together together with 
a **project file** (`.csproj`) which controls the compilation process.


## Understanding the dotnet compilation process

### C# projects

In contrast to interpreted languages like Python, C# code must be compiled 
before it can be executed.
Almost all project files fall into one of the two categories:
- Libraries: 
  The output of a "Library"-project is a `.dll` file, 
  Within the `.csproj` file, one can find the line `<OutputType>Library</OutputType>`.
- Executables, aka. applications or apps:
  mostly found on layer 4, typically depend on libraries.
  Within the `.csproj` file, one can find the line `<OutputType>Exe</OutputType>` and
  The output of an "Exe" is an `.exe` file **and** a `.dll` library.
  (Remark: since .NET 5, all project types are compiled into libraries first, 
  and for executables a small launcher exe is created, which can be used to 
  invoke the application. However, all functionality is contained in the dll.)

In summary, the following kinds of files have to be considered:
- C# source code files `.cs`
- C# project files `.csproj`: these contain project settings as well 
  as references to other projects and libraries on which this project depends on.
  There is only a single project file per directory.
- Solution files `.sln`: these are a collection of projects.
  When working with Visual Studio, one should **always open the solution file**,
  not the project file.

`.csproj` and `.sln` files are normally **not edited manually**,
although this is completely possible.
One should either use an Integrated Development Environment (IDE) 
to work on projects - or - use the `dotnet` command line tool
(try `dotnet -?` for basic help, see also at the 
[official documentation](https://docs.microsoft.com/en-us/dotnet/core/tools/dotnet)).

### Compiling from command line

Remark: in contrast to C or C++, where a compiler compiles each file individually,
the C#-compiler compiles all files in a project "at once". There is no Linker involved,
reps. compiling and linking are integrated into one tool.

The compilation of BoSSS is involved using the 
 build tool `dotnet build`. 
The main solution file of BoSSS could be compiled e.g. by
```code
dotnet build Public.sln --configuration=Debug 
```
in _Debug mode_ (runs slower, more tests, for development and debugging) and by
```code
dotnet build Public.sln --configuration=Release 
```
in _Release mode_ (runs faster, less tests, designated for production runs).




### Debug vs. Release configuration



## Finally, creating a new solver application