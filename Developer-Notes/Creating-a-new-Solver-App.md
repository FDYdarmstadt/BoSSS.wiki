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

One can also compile a single project by supplying the respective solution file,
e.g. 
```code
dotnet build someproject.csproj --configuration=Release 
```
In any case, this will also recursively trigger the compilation of all projects 
which are referenced from `someproject.csproj`. As already mentioned, in BoSSS projects
are organized inlayers and the referencing goes only from higher to lower layers (e.g. from L2 to L1) and also within a layer.


### Debug vs. Release configuration
BoSSS, and even more, any C#-code can be compiled into two different **configurations**:
- Debug configuration: The binaries are found in the sub-directory 
  `project_folder/bin/Debug/net5.0`.
  In Debug configuration, the binary file contains Debug information 
  which allows to execute the application line-by-line, i.e. the 
  compiled code can be correlated to the original source code.
  Therefore, the Debug-executable cannot be optimized (for execution speed).
  It also includes many additional run-time-checks which slow down execution even further.
- Release configuration: The binaries are found in the sub-directory 
  `project_folder/bin/Release/net5.0`.
  In contrast to Debug configuration, this runs about 10 times faster and should 
  therefore always be used for production runs.

In Visual Studio, one can switch between Debug and Release configuration via a dropdown menu
in the toolbar (Look for "Debug" or "Release").
For command line compilation one can pick the configuration by the 
argument `--configuration=...` as discussed above.

If one has no experience with professional debugging tools,
it is strongly recommended to consult the respective documentation 
on [C# debugging with Visual Studio](https://docs.microsoft.com/en-us/dotnet/core/tutorials/debugging-with-visual-studio).

It doesn't need to be mentioned, but of course Google is your friend when looking for instructions on how to use the debugger in particular and Visual Studio in general. 

### Running a solver from the command line and Visual Studio
Most solvers in BoSSS require input arguments in order 
to start up and actually compute
something. Alternatively, solvers can also be launched 
directly from [Jupyter/BoSSSpad](/Getting-Started/BoSSSpad).

If one has never worked with a command line (e.g. bash) before,
it is strongly recommended to familiarize with the basis
(navigate through directories, executing applications, passing arguments)
before further reading. Google is your friend - search e.g. for "bash introduction".

As an example, we use the `ipPoisson`-solver 
(an example for solving a Poisson equation, can be found under 
`src/L4-application/ipPoisson`). One should navigate to the binary folder
(`src/L4-application/ipPoisson`/bin/Release/net5.0`) and call
```
   dotnet ipPoisson.dll --help
```
for information on command line arguments.
Executing without any arguments will result in an error message.
Most arguments are optional, with the exception of the `--control` argument.
The control argument actually tells the solver what to do at startup,
i.e. which mesh to use, what the boundary conditions are, 
which linear solver should be used, etc.

The `--control`-argument instructs the solver how to obtain the 
control object: 
This is an instance of some class derived from `BoSSS.Solution.AppControl`;
Each solver has its own custom control object class,
e.g., `SipControl` for the `ipPoisson` solver, 
`CNSControl` for the `CNS`-Solver, etc.
A developer can identify the control object class for a specific solver 
by searching for some class with an ancestor `BoSSS.Solution.AppControl`.

There are three options for the control argument:
1. Using a "hard-coded" example that is build into the solver binary,
   which requires no additional file.
   For `ipPoisson`, the command line would e.g. look as 
   ```
     dotnet ipPoisson.dll --control cs:BoSSS.Application.SipPoisson.SipHardcodedControl.Square(xRes:5,yRes:7,deg:2)
   ```
   in order to solve the Poisson equation in 2D, on a mesh with 5x7 cells,
   with DG polynomial degree 2.
   Here, the string `BoSSS.Application.SipPoisson.SipHardcodedControl.Square`
   is the full name (namespace and class-name) of a static function which returns 
   the control object. 
   The prefix `cs:` indicates that the control argument is C#-code which should be interpreted,
   instead of a file path.
   The respective static function is executed on startup on order to obtain a control object.
   As shown in this example, it is possible to parameterize certain aspects,
   such as the resolution; However, most changes require a re-compilation of the code.
   Hard-coded control functions are therefore mostly used during development.
2. Using a control object: Here, the control object is typically instantiated in 
   Jupyter and then used to submit a compute job to a batch system.
   Alternatively, one can also use the `Serialize()` method to 
   convert the control object into a string which can then be stored in a text file.
   This text file can then be used as an input for the `--control`-argument.
3. Using a C#-script: A C#-code in order to produce a control object
   can also be places into a script file.
   The same interpreter, which is used to execute the single-line command 
   following the `cs:`-prefix is then used to interpret the entire file,
   line-by-line. 
   A command can be spawned across multiple lines by terminating it with the `\`-character.
   The final statement in the control script must result in a control object.
   (Example file: `src/L4-application/CNS/ControlExample.cs`)

## Finally, creating a new solver application

A decent starting point for the creation of a new solver app is to 
take a copy of an existing app (e.g., copy the entire 
directory `src/L4-application/ipPoisson`) 
and rename all files as well as the classes and namespaces.


A minimal solver consists of 
1. A Main application class, i.e. a class derived from
   `BoSSS.Solution.Application<T>` or one of its decedents.
2. A control object class , i.e. a class derived from 
   `BoSSS.Solution.AppControl` or one of its decedents.
   (One can also create applications without control objects, which is not discussed here.)
 



