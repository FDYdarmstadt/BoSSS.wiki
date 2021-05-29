#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridCommons](GridCommons.md 'BoSSS.Foundation.Grid.Classic.GridCommons')
## GridCommons.m_TotalNumberOfBcCells Field
The total number of boundary condition;  
Since this value is required for the loading of the cells (in order  
to compute an MPI-partition) this value is actually stored  
redundantly during serialization.  
a negative value indicates undefined;  
```csharp
private int m_TotalNumberOfBcCells;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
