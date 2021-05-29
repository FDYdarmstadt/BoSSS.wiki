#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[UnsetteledCoordinateMapping](UnsetteledCoordinateMapping.md 'BoSSS.Foundation.UnsetteledCoordinateMapping')
## UnsetteledCoordinateMapping.GetLocalNoOfDOFs() Method
Local (on this MPI process) number of degrees-of-freedom;   
this can be different than [ilPSP.Partitioning.LocalLength](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.Partitioning.LocalLength 'ilPSP.Partitioning.LocalLength'), e.g. in the XDG case.  
```csharp
public int GetLocalNoOfDOFs();
```
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
