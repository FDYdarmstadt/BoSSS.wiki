[[_TOC_]]

# 1.  Aim and focus of the BoSSS code

BoSSS (Bounded Support Spectral Solver) is a flexible framework for the development, evaluation and application of numerical discretization schemes based on the Discontinuous Galerkin (DG) method (see also [section 2.1](https://git.rwth-aachen.de/bosss1/experimental/-/wikis/The-BoSSS-Handbook/Part-I-:-Introduction#21-discontinuous-galerkin-methods)). Its development has been initiated in 2008 at the Chair of Fluid Dynamics, TU Darmstadt, in order to establish a general foundation for the development of higher order discretizations for challenging physical problems. Over the years, BoSSS developed into a fully-featured library for discontinuous Galerkin methods, including facilities for workflow management and the rapid prototyping discretization of partial differential equations.

**Research codes :** One aim for BoSSS is to serve as a research code: Obviously, it is not the main goal of e.g. a PhD study in mechanical engineering to become a master-class C++ or FORTRAN hacker. The reality, however, is that PhD students with a research topic in the domain of applied numerical methods spend a significant amount of their PhD time on the solution of software issues for which they never got trained. Similar problems persist – in a milder form –on advanced researcher level. Especially the complexity of DG methods is :

1.  a barrier for _new researches_ in the field,
2.  a hindrance for experienced researches _exploring new ideas_, and
3.  a formidable obstacle for reviewers trying to _reproduce results_.

The development of BoSSS has thus been initiated to overcome these issues and to bridge the gap between MATLAB prototypes with very limited performance and generality on the one hand, and highly-optimized single-purpose research codes on the other hand.

Therefore, we consider BoSSS a _rapid prototyping_ framework: it allows users to create fully parallel, flexible prototypes for new discretization schemes within hours, which can gradually be scaled up to mature high performance solvers, see also Figures 1.1 and 1.2.

**Why C# ?:** While comparable software packages usually employ languages like FORTRAN, C or C++, which are either very limited in terms of programming paradigms or very hard to master for PhD students outside of computer science (e.g. mechanical engineering), BoSSS uses the C#-language, which combines the ease-of-use of Python with the execution speed of C or C++. For a University-based research code, this is a quite unique feature. The reason for the usage of FORTRAN, C or C++, sometimes in combination with Python scripts in comparable software packages are, in our humble option, most of the time purely traditional.

The choice of C#, on the other hand, is a key enabler for a series of interesting features: For instance, a C# program can be compiled once and executed everywhere. this means that a user can develop and compile a code on her or his Mac or Windows laptop, and then execute the code on a Linux-based supercomputer. This is obviously a great improvement in comparison to a traditional High Performance Computing (HPC) workflow, where the code has to be compiled and configured for every computer separately. In addition, the compilation of C# is also much faster than C++ compilation - on a recent machine, the whole BoSSS code (more than 1000 files, 300’000 lines of code and 100’000 lines of comment) can be compiled in less than half a minute.


![BoSSS-philosophy-2](uploads/7ab3e7c67ddb2d4aa8348ab675358a6a/BoSSS-philosophy-2.png)
<figcaption><strong>Figure 1.1</strong> While MATLAB prototypes are usually implemented quickly (at least for simple numerical methods) they usually offer limited performance.On the other side of the spectrum, there are application-specific high-performance codes, tuned towards a specific physical problem. The intention of BoSSS is to bridge this gap: although it is slightly more difficult than MATLAB, it offers higher performance and complete MPI parallelism.</figcaption></figure>


![BoSSS-philosophy-1](uploads/741e7dcaf8f2845a004500c750c536b8/BoSSS-philosophy-1.png)
<figcaption><strong>Figure 1.2</strong> BoSSS allows users to develop sophisticated solvers, using e.g. eXtended discontinuous Galerkin (XDG) or immersed boundary methods (IBM), at a very low coding effort; their benefit is threefold: firstly, users can take advantage of the MPI-parallel, performance-optimized operations for the evaluation of the DG operator, etc.; secondly, users get access to highly customizable, yet proven workflow-management tools, i.e. to BoSSSpad; thirdly, users also profit from the existing utility codebase for file I/O, data import and export (meshing and visualization) and a huge collection of post-processing routines. In addition to that, the user can rely that the operations he employs work correctly, due to the sophisticated testing and verification environment.</figcaption></figure>

<br>

**Dynamic Interfaces :** A special feature of the BoSSS code is its ability to treat dynamic (fluid) interfaces. This is mainly used for two kinds of applications:

*   Immersed boundary methods: instead of creating a specialized mesh for a particular geometry, the geometry is embedded in a simple background mesh. An advantage of immersed boundary method (IBM) is that it is easy to implement moving geometries (e.g. particle flows, fluid-structure interaction) since no mesh has to be moved. See Figure 1.3 for a simple example.
*   Multiphase flows: these are mixtures of at least two immiscible fluids, e.g. oil in water or water in air. An example is the rising bubble simulation, shown in Figure 1.4.

![Bild_3](uploads/7434e561a3a778450fc8e2415e7bd829/Bild_3.png)
<figcaption><strong>Figure 1.3</strong> Compressible flow simulation over a Gaussian bump, computed with IBM. A Cartesian background mesh is used, and for the bum a so-called level-set representation is used.</figcaption></figure>

![bubble_bild_4](uploads/7fa5466361abafb4258e5a6fc4f1269e/bubble_bild_4.png)
<figcaption><strong>Figure 1.4</strong> The second important application in BoSSS using dynamic interfaces: Incompressible multiphase simulation of a rising bubble.</figcaption></figure>

# 2. Core concepts

This chapter covers certain issues in the design philosophy of the code, that are essential for its use. These are important to understand for both users and developers.

## 2.1 Discontinuous Galerkin methods

Obviously, in order to work with BoSSS -- especially for the tutorial in [Part III of this Documentation](https://git.rwth-aachen.de/bosss1/experimental/-/wikis/The-BoSSS-Handbook/Part-III-:-Developer-Tutorials) -- one should have a basic understanding of DG methods. The purpose of this document is not to be (yet another) textbook on the DG method. As a reference, we recommend the textbook of [Di Pietro and Ern (2011)](https://books.google.de/books?id=ak-qQvWGA5oC&hl=es), as well as the lecture notes of [Cockburn](http://www-users.math.umn.edu/~bcockbur//LectureNotes.html) and [Hartmann](http://numerik.iwr.uni-heidelberg.de/~hartmann/publications/publications.html/#lectures).   
(Remark: at some point, this document might be extended with a mathematical reference on the specific version of the DG method in BoSSS; this may cover e.g. details on the specific, modal DG basis, indexing conventions, etc.)

## 2.2 C#, .NET and Mono

BoSSS is written in the _programming language_ C#, which is compiled into the so-called _Common Intermediate Language_ (CIL). CIL-code is platform independent and can be executed (without recompilation) on any platform where an implementation of the standardized _Common Language Infrastructure_ (CLI) is available. Examples include Windows (using the .NET framework), Linux and Mac OS X (both using the mono framework). Almost all parts of BoSSS are thus platform-independent and directly usable after obtaining the BoSSS binaries and a platform-specific CLI implementation (cf. [Section 3.1](https://git.rwth-aachen.de/bosss1/experimental/-/wikis/The-BoSSS-Handbook/Part-I-:-Introduction#31-installation)).

Like for any other language, a C# program needs to be compiled. Any C# compiler produces executable files (ending with `.exe`) that typically rely on library files (ending with `.dll`). In contrast to languages like C, the executables cannot be executed directly -- they need to be executed  through the CLI which compiles the CIL to machine code _at runtime_. Due to this _just in time_ (JIT) compilation, C# is able to compete with compiled languages in terms of performance.

This two-step compile approach makes C# a fast language -- cooperatively fast to languages like C or FORTRAN. C# is significantly faster than an interpreted language like Matlab or Python.

The .NET framework is very tightly integrated with Windows, so that it is almost transparent to the user. While a .NET-executable is internally fundamentally different from a standard executable, it behaves very similar and can be executed by the user via a simple double-click. Windows detects which kind of `.exe` file is at hand and uses .NET if necessary. .NET is also omnipresent on Windows -- it is almost impossible to find a Windows computer without, since it is used for many applications.

On Linux or macOS, however, there is no such shortcut, which is why the user has to execute `.exe` files via mono by hand. For example, the BoSSSpad application `BoSSSpad.exe` (see [Section 2.4](https://git.rwth-aachen.de/bosss1/experimental/-/wikis/The-BoSSS-Handbook/Part-I-:-Introduction#24-workflow-management-database-and-the-bossspad)) is started

```code
mono BoSSSpad.exe $commandLineArgumentsForBoSSSpad
```

This command makes Mono load the `.exe` file, translate it into machine code for the respective operating system, and finally execute this machine code. Note also C# programs are always compiled into `.exe` files, even on Linux or macOS, which seems unusual for these operating systems.

Finally, we note that traditional languages like C differentiate between compiling and linking, whereas C# always performs both steps at once. (Although one could philosophize on this, since modern compilers like `gcc`can do both, compiling and linking in one step or separately.)

## 2.3 Compile once- Run everywhere: using High Performance Computing systems

The use of BoSSS on High Performance Computing (HPC) systems is a bit _more convenient_ than other research codes. Unusually, such codes have to be compiled for each system individually. The advantage of C#, resp. .NET is that _the executable is platform-independent_.

That means e.g. that an executable which was compiled on a Windows or Mac laptop can be copied to a High Performance Computing (HPC) system, which usually runs some breed of Linux, and be executed there without re-compilation. This, of course requires some middleware (the Mono framework, see [section 2.2](https://git.rwth-aachen.de/bosss1/experimental/-/wikis/The-BoSSS-Handbook/Part-I-:-Introduction#22-c-net-and-mono)) and libraries to be present on the target computer.

In addition to C# code,  BoSSS relies on platform-specific _native_ third party libraries for specific tasks, such as MPI for parallelization and BLAS/LAPACK for high-performance linear algebra. In [section 3.1](https://git.rwth-aachen.de/bosss1/experimental/-/wikis/The-BoSSS-Handbook/Part-I-:-Introduction#31-installation), we will thus summarize some best practices for the installation of BoSSS on different operating systems.

To run BoSSS on any system, only a few libraries and some middleware is required. Once those have been installed on an HPC system, all simulation set-up and development can be done on a user&#39;s local machine. This is advantageous, since the development tools on HPC systems are usually limited (users have to live with what administrators provide) and have to be used through a ssh-connection. (This can be especially annoying when working with laptops in unreliable WiFi-environments, where ssh-sessions crash on a regular basis, or have a noticeable lag.)

## 2.4 Workflow management: database and the BoSSSpad

Since the BoSSS code is essentially a research-project, therefore tools with a graphical user interface (GUI) are limited.

However, also for research codes  one faces the challenge of performing e.g. parameter studies which involve thousands of individual solver runs. Therefore, some management tools are inevitable, since manual or semi-automated organization of simulation result using usual operating system tools (e.g. directory structures, shell scripts, etc.) have proven to be error-prone.

In BoSSS, these issues are managed using two components:

*   A database for _data management_: all simulation data, together with configuration files, etc., are stored automatically. Technically, the database is set of files and directories, following certain internal conventions.
*   A sophisticated scripting solution for _workflow management_, the BoSSSpad application: C# is not only used as a programming language, but also as a scripting language for setting up simulations and examining results. In BoSSSpad, users can enter C# statements and execute them on the fly. Since C# is used for both, the code development as well as scripting, the user can seamlessly access every subroutine of the code.
    *   Access and manage the database
    *   Workflow management: launch solvers, submit jobs to hpc systems, ...
    *   Data import and export: load data from third-party pre-processing tools (mesh generators), export to post-processing tools (visualization software).
    *   Rapid prototyping of (new) DG solvers: the tutorials in [part III](https://git.rwth-aachen.de/bosss1/experimental/-/wikis/The-BoSSS-Handbook/Part-III-:-Developer-Tutorials) demonstrate this.
    *   Analysis and post-processing: some analysis tasks, e.g. lift and drag computation, can be done directly in BoSSSpad.
    *   Documentation and tutorials: since BoSSSpad can also produce LaTeX output, it can also be used to build nicely formatted tutorials, as e.g. found in [part III](https://git.rwth-aachen.de/bosss1/experimental/-/wikis/The-BoSSS-Handbook/Part-III-:-Developer-Tutorials) of this Wiki.


![BoSSS_Workflow](uploads/5a44aa4754617b7f307be8d41e8fcc9a/BoSSS_Workflow.png)

<figcaption><strong>Figure 2.1</strong> An exemplary workflow in BoSSS where everything is controlled by BoSSSpad. All relevant data is stored in the database. From BoSSSpad, one could import a computational mesh, which has been created using a third-party tool, e.g. <code>gmsh</code>; This data is imported into BoSSS (via the function <code>GridImporter.Import</code>) and saved in the BoSSS database (using <code>IDatabaseDriver.SaveGridIfUnique</code>).The workflow management tools [see chapter 10](https://git.rwth-aachen.de/bosss1/experimental/-/wikis/The-BoSSS-Handbook/Part-II-:-End-user-Tutorials#10-workflow-management-and-meta-job-scheduler) of BoSSSpad  can then be used to launch one of the provided solvers, which also save their results to the database. Finally, BoSSSpad can also be used to launch post-processing or data export tools. The solver as well as the database can optionally be located/run on some other computer, e.g. some sort of High Performance Computing (HPC) system. </figcaption></figure>

<br>

A typical workflow using these two components is shown in Figure 2.1.

_Warning: do not try to manipulate the files in the database manually!_ .One should always use BoSSSpad to work with the database -- the essential commands can be found e.g. in [Appendix Part C](https://git.rwth-aachen.de/bosss1/experimental/-/wikis/The-BoSSS-Handbook/Part-IV-:-Appendix#c-bossspad-command-reference).

## 2.5 Pre-compiled or source: end-user vs. developer

The BoSSS can be used in two ways: As a binary distribution and in the form of source code.
One can start in one of the following ways:
* _Pre-compiled version_: One may start using existing solvers (e.g. <code>CNS</code> for compressible or <code>INS</code> for incompressible Navier-Stokes).This is the classical _end-user scenario_ and requires only the binary distribution. As a workflow management tool, the BoSSSpad application [see section 2.4](https://git.rwth-aachen.de/bosss1/experimental/-/wikis/The-BoSSS-Handbook/Part-I-:-Introduction#24-workflow-management-database-and-the-bossspad) is recommended; alternatively, one may launch a solver from command line.

*   _Scripting:_ Also if one wants to obtain deeper insights into the methodology of DG , the `BoSSSpad` may be a good starting point. Since it can be utilized to access almost every subroutine of the BoSSS software libraries, it is not only usable as a workflow management tool, but can also be used to develop new solvers. This requires basic knowlege of C#-programming. The tutorials in this handbook, for instance, were exclusively created using the BoSSSpad.
*   _Working with source code_: The most advanced way of working with the BoSSS code is obviously working with source code itself. For instance, if one wants to implement a turbulence model or a completely new solver for an equation that is not covered by the existing solvers. This is a _developer scenario_. This requires profound knowledge of C#-programming and the associated development environments (e.g. Visual Studio or equivalents).

# 3. Getting started

Within this chapter, we will briefly outline the steps required to get started with using and/or developing BoSSS applications. In any case, the installation of the pre-compiled version of BoSSS [Section 3.1](https://git.rwth-aachen.de/bosss1/experimental/-/wikis/The-BoSSS-Handbook/Part-I-:-Introduction#31-installation) should be the first step. Upon finishing this step, you will be able to use the pre-compiled BoSSS applications [Section 3.3](https://git.rwth-aachen.de/bosss1/experimental/-/wikis/The-BoSSS-Handbook/Part-I-:-Introduction#33-using-bosss), but also to start  exploring the code using the scripting API. Finally, working with the source code will be discussed in [Section 3.4](https://git.rwth-aachen.de/bosss1/experimental/-/wikis/The-BoSSS-Handbook/Part-I-:-Introduction#34-as-a-developer).

## 3.1 Installation

The advantage of C#, resp. .NET is that _the executable is platform-independent_. This implies that an executable compiled on a Windows/Mac laptop can be copied to a Linux/Unix HPC system and executed there without re-compilation. As discussed in [Section 2.2](https://git.rwth-aachen.de/bosss1/experimental/-/wikis/The-BoSSS-Handbook/Part-I-:-Introduction#22-c-net-and-mono), this obviously requires some _middleware_ and some libraries to be present on the target computer. In the following, we will thus summarize some best practices for the installation of the [pre-compiled BoSSS binaries](https://github.com/FDYdarmstadt/BoSSS/releases) on different operating systems.

### 3.1.1 Windows

Installation on Windows is quite straightforward because the BoSSS installer already includes all required native libraries: 

1.   Ensure that the [.NET framework](https://www.microsoft.com/net/download/framework) (version .NET 4.5.2 or higher) is installed
2.   Download and install [Microsoft MPI](https://msdn.microsoft.com/en-us/library/bb524831(v=vs.85).aspx). Check the MPI installation by executing the command `mpiexec` in a console window
3.   Obtain and execute the BoSSS Windows installer
4.  Test your installation [Section 3.2](https://git.rwth-aachen.de/bosss1/experimental/-/wikis/The-BoSSS-Handbook/Part-I-:-Introduction#32-testing-the-installation) 

**Known issues:** The .NET framework is shipped with two JIT compilers that compile the CIL to machine code at runtime [Section 2.2](https://git.rwth-aachen.de/bosss1/experimental/-/wikis/The-BoSSS-Handbook/Part-I-:-Introduction#22-c-net-and-mono). One of these, _RyuJIT_, contains a bug that causes BoSSS applications to crash with misleading error messages, typically related to grid handling. [RyuJIT should thus be deactivated](https://github.com/Microsoft/dotnet/blob/master/Documentation/testing-with-ryujit.md) when using BoSSS on Windows.   

### 3.1.2 Linux

The BoSSS group maintains basic packages of the native libraries listed in [Section 3.2.1](https://git.rwth-aachen.de/bosss1/experimental/-/wikis/The-BoSSS-Handbook/Part-I-:-Introduction#321-third-party-libraries) for Linux. These are compiled against recent versions of the Open MPI and the Intel MKL library and should provide compatibility and decent performance on a variety of systems. However, compatibility this can not guaranteed for any Linux distribution -- binary platform independence in Linux not possible in general; since we use Ubuntu, all Debian derivatives might most likely work. Note further, high-performance computers typically provide specifically optimized versions of BLAS and LAPACK, so for the ultimate performance on a certain system, you&#39;ll need to build your own version of the BoSSS native libraries.

*   Obtain [Mono](https://fdy-tuda.openproject.com/www.mono-project.com) (version 6.0 or higher), either by installing a [pre-built package](https://fdy-tuda.openproject.com/www.mono-project.com/download/) or by [compiling](https://fdy-tuda.openproject.com/www.mono-project.com/docs/compiling-mono/linux/) it from a [tarball](https://download.mono-project.com/sources/mono/).
*   Obtain/install/load OpenMPI (tested with version 1.6.5 and higher)
*   Obtain/install/load native libraries `libBoSSSnative_seq.so`, `libBoSSSnative_omp.so` and `libBoSSSnative_mpi.so`
    *   Pre-compiled versions of these shared libraries for Linux can be found in the Windows installation, in the directory `$BOSSS_INSTALL/bin/native/linux/amd64-openmpi`.  (There should also be a `zip`\-File that you can unpack on any system.)
    *   If these pre-build libraries are not compatible with your system (we do our best, but binary compatibility across distributions is quite difficult on Linux), you&#39;ll need to compile them yourself, the source code can be found at `https://github.com/FDYdarmstadt/BoSSS-native`resp. `git@github.com:FDYdarmstadt/BoSSS-native.git`.

### 3.1.3 Mac OS X

Support for Mac OS X will follow soon.

## 3.2 Testing the installation

```code
BoSSSpad.exe ---check
```

### 3.2.1 Third-party libraries

BoSSS tries to load these libraries dynamically

*   MPI: Parallelization
*   BLAS
*   LAPACK
*   Optional: ParMETIS
*   Optional: Tecplot
*   Optional: CGNS
*   Optional: MUMPS

## 3.3 Using BoSSS

Having familiarized with the core concepts of BoSSS [Chapter 2](https://git.rwth-aachen.de/bosss1/experimental/-/wikis/The-BoSSS-Handbook/Part-I-:-Introduction#2-core-concepts) and verified that the installation was successful [Section 3.2](https://git.rwth-aachen.de/bosss1/experimental/-/wikis/The-BoSSS-Handbook/Part-I-:-Introduction#32-testing-the-installation), the pre-compiled solvers shipped with BoSSS can be used to solve compressible as well as  incompressible flow problems. The most simple way to get a feeling for the usage of the different solvers is to follow the corresponding quick start guides given in [Part II](https://git.rwth-aachen.de/bosss1/experimental/-/wikis/The-BoSSS-Handbook/Part-II-:-End-user-Tutorials). These guides have been structured such that they allow new users to get first results immediately, which is why details about certain concepts are left out. These will then be discussed in depth in the tutorials given in [Part III](https://git.rwth-aachen.de/bosss1/experimental/-/wikis/The-BoSSS-Handbook/Part-III-:-Developer-Tutorials).

### 3.3.1 BoSSSpad

### 3.3.2 BoSSS applications

## 3.4 As a developer

Even if you want to compile BoSSS yourself, we _strictly recommend_ that you _install the binary distribution first_.

### 3.4.1 Development Tools

As every software developer knows, programming is either done by using a command line tool-chain or with an IDE. We strongly recommend the latter approach.

**Development Environments** The major IDEs available for C# are [Microsoft Visual Studio](https://www.visualstudio.com/downloads/), Xamarin Studio (also known under its former name \`[Monodevelop](http://www.monodevelop.com/)&#39; or as \`Visual Studio for Mac&#39;) and [SharpDevelop](http://www.icsharpcode.net/OpenSource/SD/Default.aspx). Note: \`Visual Studio&#39; should not be confused with \`Visual Studio Code&#39;. The latter is more an editor than an IDE.

On Windows, we strongly recommend to use the latest version of Visual Studio. The Community Edition can be downloaded for free. Alternatively, one could also use either Xamarin Studio or SharpDevelop. In those environments, the integrated debugger cannot be used for BoSSS : The native libraries for BoSSS on Windows are only provided for  64 bit (AMD64 resp. X86\\\_64 architecture), therefore BoSSS has to be debugged in 64 bit mode. Xamarin Studio and SharpDevelop do not support 64 bit debugging, so they cannot be used to debug BoSSS. This issue renders them significantly inferior to Visual Studio.

On Linux, however, Xamarin Studio supports 64 bit and can therefore be used without any restriction. If possible, we recommend to use the latest version of Xamarin Studio from the official website and not the version from the Linux distributions package management system, since these are very often out-dated (still called Monodevelop).   
On Mac OS, one certainly should use Xamarin Studio, resp. Visual Studio for Mac.

**Command line toolchain**  Of course, BoSSS can also be developed in the traditional way, by using a text editor of choice and a command-line build tool.

If .NET is used, the build tool is `msbuild`. The main solution file of BoSSS could be compiled e.g. by

```code
msbuild Public.sln /p:Configuration=Debug /p:Platform="Any CPU"
```

in Debug mode (runs slower, more tests, for development and debugging) and by

```code
msbuild Public.sln /p:Configuration=Release /p:Platform="Any CPU"
```

in Release mode (runs faster, less tests, designated for production runs).   
When Mono is used, the equivalent to `msbuild` is `xbuild`. Both tools have the same syntax.