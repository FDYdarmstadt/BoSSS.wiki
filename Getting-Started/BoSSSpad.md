The main way to work with BoSSS (beside the command line),
are [Jupyter Notebooks](https://jupyter.org/),
resp. the respective extensions for C#, see
[dotnet-interactive](https://devblogs.microsoft.com/dotnet/net-interactive-is-here-net-notebooks-preview-2/).

In the past, BoSSS shipped with the custom tool **BoSSSpad** which had its own GUI.
With the [migration to .NET 5](./NET5-Upgrade), the old BoSSSpad was replaced
by **Jupyter Notebook**, see also [here](./NET5-Upgrade#upgrade-of-bossspad-to-jupyter-notebook).
The term BoSSSpad is still used in the documentation. 
The functionality of the old BoSSSpad, however is still available under Jupyter,
as a software library (Namespace `BoSSS.Application.BoSSSpad`, Assembly `BoSSSpad.dll`).

Jupyter Notebooks with BoSSS-Extensions (former BoSSSpad) itself serves two purposes:
1. it is a software library, which brings the entire BoSSS functionality to Jupyter
2. it can also be used as a command line application, e.g. to 
   create initial Jupyter files 
Prior to the [.NET 5 upgrade of BoSSS](./NET5-Upgrade), BoSSSpad also had
a graphical user interface and used its custom scripting format.
This functionality has been removed in favor of Jupiter.
 
For some transition period, the terms BoSSSpad and Jupyter might be mixed up in this manual!

## Using BoSSSpad with Jupyter Notebook

First, one should 
[install Jupyter](./Installation-and-Testing#installing-jupyter).

In order to use BoSSS from within Jupyter, the following initialization code is required:
```csharp
#r "..path/to/BoSSSpad.dll"
using System;
using ilPSP;
using ilPSP.Utils;
using BoSSS.Platform;
using BoSSS.Foundation;
using BoSSS.Foundation.XDG;
using BoSSS.Foundation.Grid;
using BoSSS.Solution;

using static BoSSS.Application.BoSSSpad.BoSSSshell;
Init();
```
Additional `using` directives might also be required, depending on 
which parts of the BoSSS library one wants to use.
One can use 
```
BoSSSpad --Jupyterfile file.ipynb
```
to create an otherwise empty notebook file with appropriate initialization code.

For an overview of the functionality provided over BoSSS within Jupyter one can [refer to the tutorials](Getting-Started/End-User-Tutorials).


## Some Background Information

Since the BoSSS code is essentially a research-project, therefore no tools with a graphical user interface (GUI) are provided due to a lack of developer manpower.
However, also for research codes  one faces the challenge of performing e.g. parameter studies which involve thousands of individual solver runs. Therefore, some management tools are inevitable, since manual or semi-automated organization of simulation result using usual operating system tools (e.g. directory structures, shell scripts, etc.) have proven to be error-prone.

In BoSSS, these issues are managed using two components:

*   A database for _data management_: all simulation data, together with configuration files, etc., are stored automatically. Technically, the database is set of files and directories, following certain internal conventions.
*   A sophisticated scripting solution for _workflow management_, 
    based on [Jupyter Notebooks](https://jupyter.org/),
    especially its [C#-variant](https://devblogs.microsoft.com/dotnet/net-interactive-is-here-net-notebooks-preview-2/).
    Thereby, C# is not only used as a programming language, but also as a scripting language for setting up simulations and examining results. In BoSSSpad, users can enter C# statements and execute them on the fly. Since C# is used for both, the code development as well as scripting, the user can seamlessly access every subroutine of the code.
    *   Access and manage the database
    *   Workflow management: launch solvers, submit jobs to hpc systems, ...
    *   Data import and export: load data from third-party pre-processing tools (mesh generators), export to post-processing tools (visualization software).
    *   Rapid prototyping of (new) DG solvers: the tutorials in [Part III](../Part-III----Developer-Tutorials) demonstrate this.
    *   Analysis and post-processing: some analysis tasks, e.g. lift and drag computation, can be done directly in Jupyter/BoSSSpad.
    *   Documentation and tutorials: since Jupyter/BoSSSpad can also produce 
        a variety of formatted output (`jupyter-notebook nbconvert`, cf. 
        [here](https://nbconvert.readthedocs.io/en/latest/)), 
       it can also be used to build nicely formatted tutorials

Prior to the migration to .NET5, BoSSS used its own custom notebook format (`bws`, for BoSSS work sheet) and featured a notebook/worksheet editor embedded in BoSSSpad.
Since Mid-2020, [dotnet-interactive](https://github.com/dotnet/interactive) 
is supported by **Jupyter** and 
reached a level
of maturity so that it can replace the custom BoSSSpad solution.
Although a dependency on an additional software component is a drawback 
(e.g. the user has to install and configure it) 
the advantages of an widely-used of-the-shelf solution
outweigh the disadvantages. 

---

![BoSSS_Workflow](uploads/5a44aa4754617b7f307be8d41e8fcc9a/BoSSS_Workflow.png)*An exemplary workflow in BoSSS where everything is controlled by BoSSSpad. All relevant data is stored in the database. From BoSSSpad, one could import a computational mesh, which has been created using a third-party tool, e.g. <code>gmsh</code>; This data is imported into BoSSS (via the function <code>GridImporter.Import</code>) and saved in the BoSSS database (using <code>IDatabaseDriver.SaveGridIfUnique</code>).The workflow management tools [see Chapter 10](../Part-II----End-user-Tutorials#10-workflow-management-and-meta-job-scheduler) of BoSSSpad  can then be used to launch one of the provided solvers, which also save their results to the database. Finally, BoSSSpad can also be used to launch post-processing or data export tools. The solver as well as the database can optionally be located/run on some other computer, e.g. some sort of High Performance Computing (HPC) system.*


_Warning: do not try to manipulate the files in the database manually!_ One should always use BoSSSpad to work with the database -- the essential commands can be found e.g. in [Appendix Part C](../Part-IV---Appendix#c-bossspad-command-reference).



## Using BoSSSpad with Visual Studio Code

The original browser-based Jupyter Notebook might not hit everybody's taste.
A more desktop-like experience is provided by the VS Code - Extension
[.NET Interactive Notebooks Extension](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.dotnet-interactive-vscode) for Visual Studio Code (VS Code).

## Classical BoSSSpad GUI (MS Windows only)

_Deprecated_

The original BoSSSpad GUI was created in C# only, using [Windows Forms](https://en.wikipedia.org/wiki/Windows_Forms)
an the [Fast Colored TextBox](https://www.nuget.org/packages/FCTB/).
Unfortunately, the latter is MS Windows only.

Finally, the advent of C#-Jupyter notebooks (Mid-2020) 
makes our own GUI for notebooks/worksheets obsolete,
but the classical BoSSSpad might remain in BoSSS for some time.

## Electron BoSSSpad GUI

_Deprecated_

The Electron BoSSSpad GUI was an attempt to create a cross-platform version of BoSSSpad using
[Electron](https://www.electronjs.org/).
While it was certainly innovative (e.g. using a horizontal layout to make better use of wide-screen displays) we did not have the developer manpower to maintain its development.
Finally, the advent of C#-Jupyter notebooks (Mid-2020) renders it obsolete and it will
be removed from the repository at some point.

## Using BoSSSpad with Emacs

_Experimental_

A mode for the [Emacs](https://www.gnu.org/software/emacs/) editor for editing and interactively executing BoSSS worksheets is available in [the utils directory](https://git.rwth-aachen.de/bosss1/experimental/-/tree/master/public/src/Utils/emacs-bosss). For installation instructions, please follow the README-file there. Please note that while this package works for those who are currently using it, testing by more users is needed. If you experience issues, feel free to [report](https://github.com/dakling/emacs-bosss/issues) them.