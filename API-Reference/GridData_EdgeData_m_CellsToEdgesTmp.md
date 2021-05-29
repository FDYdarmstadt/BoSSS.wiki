#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData').[EdgeData](GridData_EdgeData.md 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData')
## GridData.EdgeData.m_CellsToEdgesTmp Field
temporary data structure during assembly process;  
1st index: local cell index j;  
2nd index: collection  
content: CellsToEdges[j,0] to CellsToEdges[j,N] are the N+1  
edges that bound to cell j.  
```csharp
private List<int>[] m_CellsToEdgesTmp;
```
#### Field Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
