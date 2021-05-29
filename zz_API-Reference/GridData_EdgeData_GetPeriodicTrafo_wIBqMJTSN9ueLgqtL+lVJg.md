#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData').[EdgeData](GridData_EdgeData.md 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData')
## GridData.EdgeData.GetPeriodicTrafo(int, bool) Method
Returns the periodic transformation for edge [iEdge](GridData_EdgeData_GetPeriodicTrafo_wIBqMJTSN9ueLgqtL+lVJg.md#BoSSS_Foundation_Grid_Classic_GridData_EdgeData_GetPeriodicTrafo(int_bool)_iEdge 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData.GetPeriodicTrafo(int, bool).iEdge').  
```csharp
public BoSSS.Platform.LinAlg.AffineTrafo GetPeriodicTrafo(int iEdge, bool InToOut);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridData_EdgeData_GetPeriodicTrafo(int_bool)_iEdge'></a>
`iEdge` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_EdgeData_GetPeriodicTrafo(int_bool)_InToOut'></a>
`InToOut` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
If true, the transformation from the in- to the out-cell, if false the other way around.  
  
#### Returns
[BoSSS.Platform.LinAlg.AffineTrafo](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Platform.LinAlg.AffineTrafo 'BoSSS.Platform.LinAlg.AffineTrafo')  
