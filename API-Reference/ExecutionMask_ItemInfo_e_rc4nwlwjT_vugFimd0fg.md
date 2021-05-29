#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[ExecutionMask](ExecutionMask.md 'BoSSS.Foundation.Grid.ExecutionMask')
## ExecutionMask.ItemInfo(double[], int, int) Delegate
used by [ToTxtFile](https://docs.microsoft.com/en-us/dotnet/api/ToTxtFile 'ToTxtFile')
```csharp
public delegate double ExecutionMask.ItemInfo(double[] CoordGlobal, int LogicalItemIndex, int GeomItemIndex);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_ExecutionMask_ItemInfo(double___int_int)_CoordGlobal'></a>
`CoordGlobal` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
edge or cell center, in global/physical coordinates  
  
<a name='BoSSS_Foundation_Grid_ExecutionMask_ItemInfo(double___int_int)_LogicalItemIndex'></a>
`LogicalItemIndex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Logical cell or edge index, see [ILogicalCellData](ILogicalCellData.md 'BoSSS.Foundation.Grid.ILogicalCellData') resp. [ILogicalEdgeData](ILogicalEdgeData.md 'BoSSS.Foundation.Grid.ILogicalEdgeData').  
  
<a name='BoSSS_Foundation_Grid_ExecutionMask_ItemInfo(double___int_int)_GeomItemIndex'></a>
`GeomItemIndex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Geometrical cell or edge index, see [IGeometricalCellsData](IGeometricalCellsData.md 'BoSSS.Foundation.Grid.IGeometricalCellsData') resp. [IGeometricalEdgeData](IGeometricalEdgeData.md 'BoSSS.Foundation.Grid.IGeometricalEdgeData').  
  
#### Returns
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
some date  
