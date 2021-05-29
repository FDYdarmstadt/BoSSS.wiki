#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData')
## GridData.m_BcCells_tmp Field
Temporary boundary condition cells during setup;   
This dictionary (should) contain all boundary-condition cells  
which are required on the current MPI process.  
- key: global cell index of the boundary-condition cell.   
- value: the boundary-condition cell.  
```csharp
internal Dictionary<long,BCElement> m_BcCells_tmp;
```
#### Field Value
[System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[BCElement](BCElement.md 'BoSSS.Foundation.Grid.Classic.BCElement')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')
