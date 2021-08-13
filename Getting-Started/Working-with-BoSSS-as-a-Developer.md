[[_TOC_]]


## Prerequisits

### Required knowledge
- working with [Git](https://git-scm.com/): You need to understand what a Git repositors is,
  and how to work with it (clone a repo, crwate a branch, create a commit, 
  fetch changes, merge other branches, pull to an online repo).
- basic C#-Programming, which is also briefly sketched in our C#-Tutorial (todo: link)
- howto work with a `bash` shell, e.g. the system bash on Linux and Mac OS or the 
  **Git Bash** on Windows
  

### First installation
1. **Install Binary**
   **Even if you want to compile BoSSS yourself, we _strictly recommend_ that you _install the 
   binary distribution first_.
   You will need a working installation if you want to run the executables
   which you compiled from the C# sources.
   This is because BoSSS requires a set of prerequisites 
   (e.g. Microsoft .NET or Mono, MPI, certain non-C# based _native libraries_) 
   on a machine, which are set up by the installation
   procedure outlined below.**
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
which has the same syntax as `masbuild` is **not** recommended.


### Emacs

Obviously, one can also use Emacs for C#-develompent. In Addition to simple text-editing,  using [Omnisharp](https://github.com/OmniSharp/omnisharp-emacs) with Emacs provides a functionality similar to those of an integrated development environment, e.g. refactoring and code navigation. Recently, [the language server protocol](https://emacs-lsp.github.io/lsp-mode/page/lsp-csharp/) has also become a viable option for accomplishing this functionality.

Both packages are available on the emacs package repositories and provide information on how to get started on their respective github repositories.

If you are using [Doom emacs](https://github.com/hlissner/doom-emacs), simply uncomment the `csharp`-module (possibly adding the `+lsp`-flag, in which case you should also uncomment the `lsp`-module).

### VS Code

todo

### Other editors

With the advent of the [language server protocol (LSP)](https://microsoft.github.io/language-server-protocol/), many other editors, such as (neo-)vim and Visual Studio Code have also become alternatives to Visual Studio for C#-development.

### Further tools

- You should have `git` on your system. 
  On Linux install ist via the package manager, on MS Windows you should install
  [Git Bash](https://gitforwindows.org/) and, 
  optionally, [Git Extensions](http://gitextensions.github.io/)


## Getting into BoSSS programming

Having familiarized with the 
[core concepts](./Core-concepts) of BoSSS and 
verified that the installation was successful 
(see [Testing the Installation](./Installation-and-Testing#testing-the-installation)), 
the pre-compiled solvers shipped with BoSSS can be used 
to solve e.g. compressible or  incompressible flow problems. 

The most simple way to get a feeling for the usage of the different solvers is to follow the corresponding quick start guides given in [Part II](../Getting Started/End User Tutorials). These guides have been structured such that they allow new users to get first results immediately, which is why details about certain concepts are left out. These will then be discussed in depth in the tutorials given in [Part III](../Part-III----Developer-Tutorials).

### BoSSSpad

Using [BoSSSpad](./BoSSSpad) to perform small computations.

### BoSSS applications

Develop a full-featured solver ("BoSSS App") by deriving from the 
`BoSSS.Solution.Application{T}` class.


## Brainstorming: what is missing

This is a living document; feel free to contribute to the discussion what is missing.

- (MR, JG) Unterschied Visual Studio vs. Jupyter
- (MR, JG) App aus privatem Ordner starten (via Jupyter)
  (BoSSSpad.dll enthält Referenz zu allen public-Projekten; 
  zusätzlich Referenz mit `#r` laden)
- (FK) Kurz und Knapp: dotnet compilation process.
  VS Solution file (`.sln`), `.csproj`, insbes.
  Referenzen
- (FK) Repository structure


Separate Dokumente:

- (FK) Eigene App in Visual Studio kreieren?
  (Bestehenede App kopieren und Ausschlachten)
- Basiskonzepte von BoSSS (siehe tutorials):
  Spatial Operator, Grids,
- (FK) Quadratur (Quad Schemes, etc.) (als eigene Developer Note)
- (LB, BD) Debugging Strategies? (speziell mit MPI)

- (JW) Postprocessing, (`InSituPostProcessingModule`: 
  Sachen die teuer sind, welche in BoSSSpad zu langsam sind)







