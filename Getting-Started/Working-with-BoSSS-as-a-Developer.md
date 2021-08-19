[[_TOC_]]


## Prerequisits

### Required knowledge
- working with [Git](https://git-scm.com/): You need to understand what a Git repositors is,
  and how to work with it (clone a repo, create a branch, create a commit, 
  fetch changes, merge other branches, pull to an online repo).
- basic C#-Programming, which is also briefly sketched in our C#-Tutorial (todo: link)
- howto work with a `bash` shell, e.g. the system bash on Linux and Mac OS or the 
  **Git Bash** on Windows
  

### First installation
1. **Install Binary:**
   Even if you want to compile BoSSS yourself, 
   **we strictly recommend that you 
   install the 
   binary distribution first**.
   You will need a working installation if you want to run the executables
   which you compiled from the C# sources.
   This is because BoSSS requires a set of prerequisites 
   (e.g. Microsoft .NET or Mono, MPI, certain non-C# based _native libraries_) 
   on a machine, which are set up by the installation
   procedure outlined below.
   This procedure is outlined in [Installation and Testing](./Installation-and-Testing).
2. **Clone the source code from a Git repository**
   
## Development Tools

In order to work with the source code, one needs a development environment.
As every software developer knows, 
programming is either done by using a command line tool-chain or with an 
Integrated Development Environment (IDE). We strongly recommend the latter approach.


### Integrated Development Environments

The major IDEs available for C# are 
* [Microsoft Visual Studio](https://www.visualstudio.com/downloads/)
  Note: \`Visual Studio&#39; should not be confused with \`Visual Studio Code&#39;. The latter is 
  more an editor than an IDE.
* [Monodevelop](http://www.monodevelop.com/), 
  also marketed under the name "Xamarin Studio" for some time
  and also re-branded as \`Visual Studio for Mac&#39;
* [SharpDevelop](http://www.icsharpcode.net/OpenSource/SD/Default.aspx). 

On **Windows**, we strongly recommend to use the latest version of Visual Studio. The Community Edition can be downloaded for free. Alternatively, one could also use either Xamarin Studio or SharpDevelop. In those environments, the integrated debugger cannot be used for BoSSS : The native libraries for BoSSS on Windows are only provided for  64 bit (AMD64 resp. X86\\\_64 architecture), therefore BoSSS has to be debugged in 64 bit mode. Xamarin Studio and SharpDevelop do not support 64 bit debugging, so they cannot be used to debug BoSSS. This issue renders them significantly inferior to Visual Studio.

On **Linux**, however, Monodevelop supports 64 bit and can therefore be used without any restriction. If possible, we recommend to use the latest version of Xamarin Studio from the official website and not the version from the Linux distributions package management system, since these are very often out-dated (still called Monodevelop).   

On **Mac OS**, one should use _Visual Studio for Mac_, which is mainly a re-branded version
ov Monodevelop, rep. Xamarin Studio.

### Command line toolchain
Of course, BoSSS can also be developed in the traditional way, 
by using a text editor of choice and a command-line build tool.

Since BoSSS has been migrated to .NET5, the recommended 
 build tool is `dotnet build`. 
The main solution file of BoSSS could be compiled e.g. by
```code
dotnet build Public.sln --configuration=Debug 
```
in _Debug mode_ (runs slower, more tests, for development and debugging) and by
```code
dotnet build Public.sln --configuration=Release 
```
in _Release mode_ (runs faster, less tests, designated for production runs).




### Emacs

Obviously, one can also use Emacs for C#-develompent. In Addition to simple text-editing,  using [Omnisharp](https://github.com/OmniSharp/omnisharp-emacs) with Emacs provides a functionality similar to those of an integrated development environment, e.g. refactoring and code navigation. Recently, [the language server protocol](https://emacs-lsp.github.io/lsp-mode/page/lsp-csharp/) has also become a viable option for accomplishing this functionality.

Both packages are available on the emacs package repositories and provide information on how to get started on their respective github repositories.

If you are using [Doom emacs](https://github.com/hlissner/doom-emacs), simply uncomment the `csharp`-module (possibly adding the `+lsp`-flag, in which case you should also uncomment the `lsp`-module).

### VS Code
Despite the similarity in name, [Visual Studio Code (VS Code)](https://code.visualstudio.com/)
is **completely independent** from Microsoft Visual Studio.
While the latter is a full IDE and exclusive to MS Windows,
VS Code works on all major operating systems.
Upon first usage (for a particular file format), 
VS Code might ask for permission to install
the respective extension. Regarding BoSSS, this is the
[C# Extension](https://code.visualstudio.com/docs/languages/csharp)
and maybe also further extensions for .NET development.

It is recommended to always use the Command "Open Folder" from the "File" 
menu to open the root directory of the entire code repository,
instead of opening single files.
By using the former way, VS Code will analyze all source code files
in the repository, and e.g. code navigation across different files
(using the mouse to point to some symbol, using right-click and "go To Definition..." ) becomes available.

### Other editors

With the advent of the [language server protocol (LSP)](https://microsoft.github.io/language-server-protocol/), many other editors, such as (neo-)vim and Visual Studio Code have also become alternatives to Visual Studio for C#-development.

### Further tools

- You should have `git` on your system. 
  On Linux install ist via the package manager, on MS Windows you should install
  [Git Bash](https://gitforwindows.org/) and, 
  optionally, [Git Extensions](http://gitextensions.github.io/)


## Developing in Jupyter/BoSSSpad vs. Application Development

Having familiarized with the 
[core concepts](./Core-concepts) of BoSSS and 
verified that the installation was successful 
(see [Testing the Installation](./Installation-and-Testing#testing-the-installation)), 
the pre-compiled solvers shipped with BoSSS can be used 
to solve e.g. compressible or  incompressible flow problems. 

There are two options for development in BoSSS:
- Using [Jupyter/BoSSSpad](./BoSSSpad), which is the 
  _leightweight_ option: since one can access every part of BoSSS
  from Jupyter, there is no theoretical limit for 
  programming in Jupyter; there is however a practical limit,
  since the Jupyter notebook might be unhandy 
  for several thousand code lines.
- Working with the source code and the appropriate tools 
  to modify existing BoSSS code or 
  e.g. develop a new, full-featured solver ("BoSSS App") by deriving from the 
   `BoSSS.Solution.Application{T}` class.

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

In case of the public repository, the code can __cloned__ using the 
following Git command
```
  git clone git@github.com:FDYdarmstadt/BoSSS.git ./myBoSSScopy
```
which will download a copy of the repository to the 
local directory `myBoSSScopy`.
For any further help on Git, one should consult the respective  documentation.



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
Alternatively, one might use `msbuild`(ships with various .NET versions, 
Visual Studio as well as mono).
```code
msbuild Public.sln /p:Configuration=Debug /p:Platform="Any CPU" -t:restore
msbuild Public.sln /p:Configuration=Debug /p:Platform="Any CPU" 
```
in _Debug mode_ (runs slower, more tests, for development and debugging) and by
```code
msbuild Public.sln /p:Configuration=Release /p:Platform="Any CPU" -t:restore
msbuild Public.sln /p:Configuration=Release /p:Platform="Any CPU"
```
Recent distributions of Mono also ship with `msbuild`; 
The mostly compatible, but deprecated tool `xbuild`, 
which has the same syntax as `msbuild` is **not** recommended.

One can also compile a single project by supplying the respective solution file,
e.g. 
```code
dotnet build someproject.csproj --configuration=Release 
```
In any case, this will also recursively trigger the compilation of all projects 
which are referenced from `someproject.csproj`. As already mentioned, in BoSSS projects
are organized inlayers and the referencing goes only from higher to lower layers (e.g. from L2 to L1) and also within a layer.

## Debug vs. Release configuration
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

## Running a solver from the command line and Visual Studio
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

### What is a control object?
Each solver has its own custom control object class,
e.g., `SipControl` for the `ipPoisson` solver, 
`CNSControl` for the `CNS`-Solver, etc.
A developer can identify the control object class for a specific solver 
by searching for some class with an ancestor `BoSSS.Solution.AppControl`.
The control object class of some solver has to be identified first,
before the solver can be launched.

Strictly speaking, a control object is an instance of some 
control object class.
This object tells the solver what to do; it it is missing, almost
all solvers in BoSSS exit with an exception.


### Howto specify the control object?
Whenever a solver is launched, 
the `--control`-argument instructs the solver how to obtain the 
control object.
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

### Launching from Visual Studio
1. Open the Solution `Master.sln` or `Public.sln`
2. Select the "Startup Project", which is the one 
   (out of many solvers in the Master or Public solution) that 
   Visual Studio is supposed to launch.
   This can be done via the "Solution Explorer":
   Navigate to the C#-project that represents the desired solver,
   right-click the project and click "Set as Startup Project".
3. The `--control`-Argument for the solver has to be set:
   Again, right-click the respective project in the 
   "Solution Explorer" and select "Project Properties".
   Under the panel "Debug", specify under "Application Arguments"
   the  `--control`-Argument
   in the same way as for the command line.


## Brainstorming: what is missing

This is a living document; feel free to contribute to the discussion what is missing.

- (MR, JG) Unterschied Visual Studio vs. Jupyter
- (MR, JG) App aus privatem Ordner starten (via Jupyter)
  (BoSSSpad.dll enthält Referenz zu allen public-Projekten; 
  zusätzlich Referenz mit `#r` laden)


Separate Dokumente:

- Basiskonzepte von BoSSS (siehe tutorials):
  Spatial Operator, Grids,
- (FK) Quadratur (Quad Schemes, etc.) (als eigene Developer Note)
- (LB, BD) Debugging Strategies? (speziell mit MPI)

- (JW) Postprocessing, (`InSituPostProcessingModule`: 
  Sachen die teuer sind, welche in BoSSSpad zu langsam sind)







