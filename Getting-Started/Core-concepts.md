[[_TOC_]]
# Core concepts

This chapter covers certain issues in the design philosophy of the code, that are essential for its use. These are important to understand for both users and developers.

## Discontinuous Galerkin methods

Obviously, in order to work with BoSSS -- especially for the tutorial in [Part III of this Documentation](../Part-III----Developer-Tutorials) -- one should have a basic understanding of DG methods. The purpose of this document is not to be (yet another) textbook on the DG method. As a reference, we recommend the textbook of [Di Pietro and Ern (2011)](https://books.google.de/books?id=ak-qQvWGA5oC&hl=es), as well as the lecture notes of [Cockburn](http://www-users.math.umn.edu/~bcockbur//LectureNotes.html) and [Hartmann](http://numerik.iwr.uni-heidelberg.de/~hartmann/publications/publications.html/#lectures).   
(Remark: at some point, this document might be extended with a mathematical reference on the specific version of the DG method in BoSSS; this may cover e.g. details on the specific, modal DG basis, indexing conventions, etc.)

## C Sharp, .NET and Mono

BoSSS is written in the _programming language_ C# (C Sharp), 
which is compiled into the so-called _Common Intermediate Language_ (CIL). 
CIL-code is platform independent and can be executed (without recompilation) 
on any platform where an implementation of the standardized 
_Common Language Infrastructure_ (CLI) is available. 
Examples include Windows (using the <del>.NET framework</del>), 
Linux and Mac OS X (<del>both using the mono framework</del>using also .NET 5). 
Almost all parts of BoSSS are thus platform-independent and 
directly usable after obtaining the BoSSS binaries 
and a [platform-specific CLI implementation](./Installation-and-Testing).

Like for any other language, a C# program needs to be compiled. Any C# compiler produces executable files (ending with <del>`.exe`</del> `.dll`) 
that typically rely on library files (also ending with `.dll`). 
The only difference between a library and an executable is that the latter defines 
an enty-point, i.e. a `Main`-function.
In contrast to languages like C, 
the executables cannot be executed directly -- 
they need to be executed  through the CLI which compiles the CIL to machine code _at runtime_. Due to this _just in time_ (JIT) compilation, 
C# is able to compete with compiled languages in terms of performance.
This two-step compile approach makes C# a fast language - 
comperatively fast to languages like C or FORTRAN. C# is _significantly faster_ than an interpreted language like Matlab or Python.

In June 2021, 
[BoSSS switched from the ageing .NET Framework 4.7 to the new .NET 5](NET5-Upgrade),
see https://devblogs.microsoft.com/dotnet/announcing-net-5-0/.
.NET 5 is cross-platform (Linux, Windows, MacOS) and is the **common successor** of
the .NET Framework, Mono and .NET Core, see https://stackoverflow.com/questions/62905814/net-5-and-mono and https://devblogs.microsoft.com/dotnet/introducing-net-5/.

The .NET framework is very tightly integrated with Windows, 
so that it is almost transparent to the user. 
While a .NET-executable is internally fundamentally different from a standard executable, it behaves very similar and can be executed by the user via a simple double-click. Windows detects which kind of `.exe` file is at hand and uses .NET if necessary. .NET is also omnipresent on Windows -- it is almost impossible to find a Windows computer without, since it is used for many applications.

<del>
On Linux or macOS, however, there is no such shortcut, which is why the user has to execute `.exe` files via mono by hand. For example, the BoSSSpad application is started
```code
mono BoSSSpad.exe $commandLineArgumentsForBoSSSpad
```
</del>



This command makes <del>Mono</del> dotnet load the `.dll` file, 
translate it into machine code for the respective operating system, 
and finally execute this machine code. 
Note also C# programs are always compiled into `.dll` files, 
even on Linux or macOS, which seems unusual for these operating systems.
In addition to the platform-idependent `.dll`-files, 
a .NET-copliation also puts executable files side-by-side with the `dll`.
E.g., on Linux an executable `example` and on windows an `example.exe`
for the main binary file `example.dll`. 
These executables are, however just wrappers around `dotnet example.dll`, i.e. shorcuts.

Finally, we note that traditional languages like C differentiate between compiling and linking, whereas C# always performs both steps at once. 
(Although one could philosophize on this, 
since modern compilers like `gcc`can do both, 
compiling and linking in one step or separately)

## Compile once- Run everywhere: using High Performance Computing systems

The use of BoSSS on High Performance Computing (HPC) systems is a bit _more convenient_ than other research codes. Unusually, such codes have to be compiled for each system individually. The advantage of C#, resp. .NET is that _the executable is platform-independent_.

That means e.g. that an executable which was compiled on a Windows or Mac laptop can be copied to a High Performance Computing (HPC) system, which usually runs some breed of Linux, and be executed there without re-compilation. This, of course requires some middleware (the Mono framework, see [Section 2.2](../Part-I-Getting-Started/2.-Core-concepts#22-c-net-and-mono)) and libraries to be present on the target computer.

In addition to C# code,  BoSSS relies on platform-specific _native_ third party libraries for specific tasks, such as MPI for parallelization and BLAS/LAPACK for high-performance linear algebra. In [Section 3.1](../Part-I-Getting-Started/3a.-Installation-and-Testing#31-installation), we will thus summarize some best practices for the installation of BoSSS on different operating systems.

To run BoSSS on any system, only a few libraries and some middleware is required. Once those have been installed on an HPC system, all simulation set-up and development can be done on a user&#39;s local machine. This is advantageous, since the development tools on HPC systems are usually limited (users have to live with what administrators provide) and have to be used through a ssh-connection. (This can be especially annoying when working with laptops in unreliable WiFi-environments, where ssh-sessions crash on a regular basis, or have a noticeable lag.)

## Workflow management: database and the BoSSSpad

Since the BoSSS code is essentially a research-project, funded by research agencies, and developer man-power is a very critical resource, we see no practical way to implement and maintain a graphical user interface (GUI) for BoSSS.

Instead, we provide a **scripting solution**, called [BoSSSpad](./BoSSSpad); 





Databases 

_Warning: do not try to manipulate the files in the database manually!_ .One should always use BoSSSpad to work with the database -- the essential commands can be found e.g. in [Appendix Part C](../Part-IV---Appendix#c-bossspad-command-reference).



## Pre-compiled or source: end-user vs. developer

The BoSSS can be used in two ways: As a binary distribution and in the form of source code.
One can start in one of the following ways:
* _Pre-compiled version_: One may start using existing solvers (e.g. `CNS` for compressible or `XNSE_Solver` for incompressible Navier-Stokes).This is the classical _end-user scenario_ and requires only the binary distribution. As a workflow management tool, the BoSSSpad application [see Section 2.4](../Part-I-Getting-Started/2.-Core-concepts#24-workflow-management-database-and-the-bossspad) is recommended; alternatively, one may launch a solver from command line.

*   _Scripting:_ Also if one wants to obtain deeper insights into the methodology of DG , the `BoSSSpad` may be a good starting point. Since it can be utilized to access almost every subroutine of the BoSSS software libraries, it is not only usable as a workflow management tool, but can also be used to develop new solvers. This requires basic knowlege of C#-programming. The tutorials in this handbook, for instance, were exclusively created using the BoSSSpad.
*   _Working with source code_: The most advanced way of working with the BoSSS code is obviously working with source code itself. For instance, if one wants to implement a turbulence model or a completely new solver for an equation that is not covered by the existing solvers. This is a _developer scenario_. This requires profound knowledge of C#-programming and the associated development environments (e.g. Visual Studio or equivalents).


[Back to Getting Started](The-BoSSS-Handbook/Contents)