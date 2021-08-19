Before one can start developing his own Solver App, 
e.g. for some special partial differential equation that is not supported by any other 
existing solver, or adding extending an existing solver, 
a certain base knowledge is required.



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
 



