## Repository structure

At first, one has to mention that there are two repositories:
- [Public](https://github.com/FDYdarmstadt/BoSSS), which are completely open source.
- [Internal](https://git.rwth-aachen.de/bosss1/experimental),
  which also contain experimental and deprecated code;
  Access to those those require invitation from the core developer team.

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
The naming of directories is (hopefully) self-explanatory.



## understanding the dotnet compilation process




* (FK) Kurz und Knapp: dotnet compilation process. VS Solution file (`.sln`), `.csproj`, insbes. Referenzen


Separate Dokumente:

* (FK) Eigene App in Visual Studio kreieren? (Bestehenede App kopieren und Ausschlachten)
* 