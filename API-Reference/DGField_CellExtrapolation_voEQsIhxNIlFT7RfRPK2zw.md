#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.CellExtrapolation(CellMask, CellMask) Method
Polynomial extrapolation between cells.  
```csharp
public virtual int CellExtrapolation(BoSSS.Foundation.Grid.CellMask ExtrapolateTo, BoSSS.Foundation.Grid.CellMask ExtrapolateFrom);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_CellExtrapolation(BoSSS_Foundation_Grid_CellMask_BoSSS_Foundation_Grid_CellMask)_ExtrapolateTo'></a>
`ExtrapolateTo` [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')  
contains all cells for which extrapolated values should be computed
  
<a name='BoSSS_Foundation_DGField_CellExtrapolation(BoSSS_Foundation_Grid_CellMask_BoSSS_Foundation_Grid_CellMask)_ExtrapolateFrom'></a>
`ExtrapolateFrom` [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')  
contains all cells with "known values"
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The number of cells (locally) for which the algorithm was not able to extrapolate a value  
