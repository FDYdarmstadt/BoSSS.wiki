This document is intended to serve as a collection for helpful debugging options. To be as useful as possible for new and old developers this is a living document. If you know of other methods and strategies, please add to this list alphabetically. At the end of the list you find another list “Frequent errors in MPI-parallel applications”. As debugging a MPI-application is often more complex than debugging a serial application this list should provide ideas to quickly find errors. Again, additions are welcome!\
Any keyboard commands are specified assuming that the default Visual Studio commands are used.


### Launch debug mode
#### Serial

Under Solution configurations switch from “Release“ to “Debug“. Launch the application by pressing F5.

#### Parallel

Debugging a MPI-application is different from debugging a serial application. Visual Studio provides the possibility to start the debugger within the code. Enter

```System.Diagnostics.Debugger.Launch()```

close to the code where you expect the error.
Launch your application in an external window with the solution configuration “Debug” by pressing Ctrl-F5. After the application has reached the starting point of the Debugger it will break and several windows (number determinded by the number of MPI-processes) will open. In VS go to Debugger.Launch() → Debug/Attach to process and find your MPI-processes. After you have attached all processes, close the windows, which have opened before.

### Debugging options

#### Breakpoints:

Breakpoints are used to stop the application at a certain point, so you can evaluate the state of the program. You can add conditions to your breakpoints. You can add a breakpoint to a value, so the execution stops when the value changes.

By pressing F5 you continue the application. With F10 every line of code is executed sequentially. With F11 you enter a subroutine.

#### Call stack:

The call-stack windows provides an overview of the hierarchy of functions called. You can use it to navigate the different layers of your application.

#### Immediate window:

When in break-mode you can execute functions using the immediate window. It is possible to access all values of the state of the application.

#### Isolate the error: 

Write a test application, which only runs a small fraction of the code base, where you expect the error.

#### MakeObjectID:

Allows to track the ID of a specific object (for example, the level set tracker). This can be used to check whether the same object (in our example the level set tracker), a copy of this object or a completely different object with the same name (i.e. a second level set tracker) is used in several places in the program.

#### Watch:

Right click on a variable in break-mode. Click „Add to watch“. Now you can observe the status of the variable while executing the application.


### Frequent errors in MPI-parallel applications

#### MPI related command in if-statement

Most MPI-commands require that all processes reach the command. If a condition prevents a process from reaching a certain command, your application might get out of sync. Hence, avoid MPI related commands within code blocks, which might not be reached by all processes, e.g. if-statements.