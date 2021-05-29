#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.L2Error(DGField, CellMask, bool) Method
Computes L2 distance between this field and  
[other](DGField_L2Error_zAsvbZ7c5DZNz2sobkhPGQ.md#BoSSS_Foundation_DGField_L2Error(BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask_bool)_other 'BoSSS.Foundation.DGField.L2Error(BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.CellMask, bool).other')
```csharp
public double L2Error(BoSSS.Foundation.DGField other, BoSSS.Foundation.Grid.CellMask cm=null, bool overrideGridCheck=false);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_L2Error(BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask_bool)_other'></a>
`other` [DGField](DGField.md 'BoSSS.Foundation.DGField')  
  
<a name='BoSSS_Foundation_DGField_L2Error(BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask_bool)_cm'></a>
`cm` [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')  
Optional restriction of domain  
  
<a name='BoSSS_Foundation_DGField_L2Error(BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask_bool)_overrideGridCheck'></a>
`overrideGridCheck` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
If this parameter is set to true, the error will be computed even  
though [GridDat](DGField_GridDat.md 'BoSSS.Foundation.DGField.GridDat') is not identical for both  
fields. Only do so if you are really sure that the grids are still  
equivalent.  
  
#### Returns
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
