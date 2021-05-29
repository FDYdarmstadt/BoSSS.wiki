#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridCommons](GridCommons.md 'BoSSS.Foundation.Grid.Classic.GridCommons')
## GridCommons.m_TotalNumberOfCells Field
the total number of cells;  
Since this value is required for the loading of the cells (in order  
to compute an MPI-partition) this value is actually stored  
redundantly during serialization.  
a negative value indicates undefined;  
```csharp
private long m_TotalNumberOfCells;
```
#### Field Value
[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')
