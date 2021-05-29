#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridCommons](GridCommons.md 'BoSSS.Foundation.Grid.Classic.GridCommons')
## GridCommons.SMPRedistribution() Method
Not implemented.  
```csharp
internal int[] SMPRedistribution();
```
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
- Index: local cell index  
- content: MPI Processor rank;  
his is the suggestion  
f ParMETIS for the grid partitioning:  
or each local cell index, the returned array contains the MPI processor rank  
here the cell should be placed.<br />  
ay be null, if no repartitioning is required at all.  
