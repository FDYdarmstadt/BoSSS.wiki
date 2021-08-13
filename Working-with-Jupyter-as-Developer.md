[[_TOC_]]

## Referencing your source code

When developing BoSSS one might want to try his code version inside a Jupyter notebook.
There are basically two ways to accomplish this. 
1. The first way is to compile the BoSSSpad project, [as described here](Developer-Notes/Creating-a-new-Solver-App), and reference it in your notebook using the [`#r` command](Getting-Started/BoSSSpad). Using the path to the Visual Studio build folder.
2. [Publish](https://docs.microsoft.com/de-de/dotnet/core/tutorials/publishing-with-visual-studio) the BoSSSpad project to some custom folder and then procede by providing that path to the `#r` command. This has the advantage, that running a lengthier notebook does not block your build directory and you can continue developing and compiling new versions of your code.

### Loading private Projects

In case you created some additional Project not referenced in the BoSSSpad project and want to use this in Jupyter, it is as simple as building this Project, using one of the two procedures described above and then referencing it in Jupyter.
```csharp
#r "../path/to/Project.dll"
``` 
Additionally you need to load the project using the appropriate `using` statement.

### Debugging with Jupyter

It is also possible to use a debugger in BoSSS, when starting over Jupyter. Note however, that this does not include the code written in the Jupyter notebook. That said all that needs to be done is to place a `Debugger.Launch()` statement at the position you want to attach the debugger. Then procede with one of the two options described above. Don't forget to change the configuration of your build or publish to Debug! Additional info on debugging can be found in the [c# Documentation](https://docs.microsoft.com/de-de/visualstudio/get-started/csharp/tutorial-debugger?view=vs-2019) or [here]().


