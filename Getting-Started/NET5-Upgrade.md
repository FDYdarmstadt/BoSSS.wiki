In June 2021, BoSSS switched from the ageing .NET Framework 4.7 to the new .NET 5, see
https://devblogs.microsoft.com/dotnet/announcing-net-5-0/.
.NET 5 is cross-platform (Linux, Windows, MacOS) and is the **common successor** of
the .NET Framework, Mono and .NET Core, see https://stackoverflow.com/questions/62905814/net-5-and-mono and https://devblogs.microsoft.com/dotnet/introducing-net-5/.


## General
- `msbuild` resp. `xbuild` are replaced by `dotnet build`, see also 
   [here](./Working-with-BoSSS-as-a-Developer#command-line-toolchain)
- Apps are started e.g. as `dotnet BoSSSpad.dll` (all platforms), 
  resp. `BoSSSpad.exe` (Windows only).
  (For **any** app, there is a `app.dll` and an executable
   wrapper, i.e. a `app.exe` on Windows or just an executable `app` on Linux.)
- Binaries are now located in the 
  sub-directories `bin/Debug/net5.0` resp. `bin/Release/net5.0`, 
  instead of `bin/Debug`, resp. `bin/Release`
- Instead of `bcl deploy` one should use `dotnet publish` or `dotnet BoSSSpad.dll --deploy`
- The file format of the project files (`.csproj`) changed from the 
  "old format" (introduced for .NET framework) to the 
  so-called SDK-format, which is more human-readable.
  (see e.g. https://natemcmaster.com/blog/2017/03/09/vs2015-to-vs2017-upgrade/)

## Installation of NET 5 in Linux
- Check out the most recent installer from: https://dotnet.microsoft.com/download/dotnet/5.0
- For many Linux distributions, **official packages** are available,
  see https://docs.microsoft.com/de-de/dotnet/core/install/linux
- If no package is available, or one has no root-access, 
  a generic installer can be obtained; this can be installed in the users home directory
  without any privileges. In below, the commands for the installation of version 5.0.301, **make sure to check the most recent version**
```
mkdir dotnet-sdk-5.0.301
cd dotnet-sdk-5.0.301
wget https://download.visualstudio.microsoft.com/download/pr/e1c236ec-c392-4eaa-a846-c600c82bb7f6/b13bd8b69f875f87cf83fc6f5457bcdf/dotnet-sdk-5.0.301-linux-x64.tar.gz
tar -xzf dotnet-sdk-5.0.301-linux-x64.tar.gz
```
Especially if you installed .NET in your local user account, e.g. 
if you are not using root/superuser priviliges, 
you must set `PATH` and `DOTNET_ROOT` correctly in your 
in your `.bashrc`, where `xxxxxxx` is the name of your home directory:
```
export PATH=$PATH:/home/fk69umer/dotnet-sdk-5.0.301
export DOTNET_ROOT=/home/xxxxxxx/dotnet-sdk-5.0.301/  
```

## Upgrade of BoSSSpad to Jupyter Notebook
- Instead of BoSSSpad, one should use Jupyter Notebooks, see [Installation](./Installation-and-Testing#installing-jupyter)
- A default Jupyter installation typically supports Phyton.
  To work with BoSSS, one must 
  [additionally install C#.support for Jupyter](./Installation-and-Testing#installing-jupyter)
- The BoSSSpad GUI has been dropped, since no GUI components are available in .NET 5.
  (for compatibility, we want to avoid NET5-windows, which would have GUI components)
- `BoSSSpad.dll` remains as a library for interacting with BoSSS, and as a command-line
  tool for upgrading old `bws` worksheets to Jupyter (`dotnet BoSSSpad.dll --OldFileUpgrade`).
- This also changes the C#-interpreter (previously the Mono interpreter was used), which is now based on 
  [dotnet-interactive](https://github.com/dotnet/interactive);
  In some details, dotnet-interactive interpreter differs from the old Mono interpreter,
  so it is neccessary 
  - a plotting command (e.g. `PlotNow()`) must be the last command in a cell and written
    **without a semicolon!**; otherwise, the plot is not shown.
  - additional refernces are loaded by `#r path/to/some.dll`
- execute `dotnet BoSSSpad.dll --help` for information on BoSSSpad sub-programs.
- The C#-Jupyter notebook requires the inclusion of `BoSSSpad.dll`; 
   this is done by adding a code cell like
  ```
  #r some-abs-or-rel-path/BoSSSpad.dll
  using static BoSSS.Application.BoSSSpad.BoSSSshell;
  Init();
  ```
  at the beginning of the notebook.
  Obviously, `some-abs-or-rel-path` must be a directory path from the Jupyter notebook location
  to `BoSSSpad.dll`.
  One can use `BoSSSpad --jupyterfile newnb.ipynb` to create an otherwise empty notebook 
  with the required initialization code.
- the output formatting might crash, especially on large objects.
  The default formatter of dotnet-interactive might try to format HTML for **all**
  members of an object **recursively**; E.g. for a list of sessions, the default formatter
  might try to print each DG coordinate, for each DG field, for each time-step, 
  for each session.
  This has to be avoided using appropriate Formatters, e.g. 
  ```csharp
  Formatter.SetPreferredMimeTypeFor(typeof(IEnumerable<IDatabaseInfo>), "text/plain");
  Formatter.Register(
      type: typeof(IEnumerable<IDatabaseInfo>),
      formatter: (object obj, System.IO.TextWriter writer) =>
        {   
          int i = 0;
          foreach(var si in (IEnumerable<IDatabaseInfo>) obj) {
              writer.WriteLine("#" + i + ": " + si.ToString());
              i++;
          }
      });
  ```
  Over time, appropriate formatting for many cases will be added to
  the `BoSSSshell.Init()` method.
  More information on Formatting can be found at: 
  https://github.com/dotnet/interactive/blob/main/docs/formatting.md