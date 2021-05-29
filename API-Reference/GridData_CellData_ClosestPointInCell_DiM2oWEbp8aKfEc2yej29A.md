#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData').[CellData](GridData_CellData.md 'BoSSS.Foundation.Grid.Classic.GridData.CellData')
## GridData.CellData.ClosestPointInCell(double[], int, double[], double[], double[]) Method
Computes, for point [pt](GridData_CellData_ClosestPointInCell_DiM2oWEbp8aKfEc2yej29A.md#BoSSS_Foundation_Grid_Classic_GridData_CellData_ClosestPointInCell(double___int_double___double___double__)_pt 'BoSSS.Foundation.Grid.Classic.GridData.CellData.ClosestPointInCell(double[], int, double[], double[], double[]).pt'), the closest point on  
the boundary of cell [j](GridData_CellData_ClosestPointInCell_DiM2oWEbp8aKfEc2yej29A.md#BoSSS_Foundation_Grid_Classic_GridData_CellData_ClosestPointInCell(double___int_double___double___double__)_j 'BoSSS.Foundation.Grid.Classic.GridData.CellData.ClosestPointInCell(double[], int, double[], double[], double[]).j').  
```csharp
public double ClosestPointInCell(double[] pt, int j, double[] pt_Loc=null, double[] closestPoint_global=null, double[] closestPoint_local=null);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridData_CellData_ClosestPointInCell(double___int_double___double___double__)_pt'></a>
`pt` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
input; some point in global coordinates.  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_CellData_ClosestPointInCell(double___int_double___double___double__)_j'></a>
`j` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
local cell index
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_CellData_ClosestPointInCell(double___int_double___double___double__)_pt_Loc'></a>
`pt_Loc` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
output, if unequal null: [pt](GridData_CellData_ClosestPointInCell_DiM2oWEbp8aKfEc2yej29A.md#BoSSS_Foundation_Grid_Classic_GridData_CellData_ClosestPointInCell(double___int_double___double___double__)_pt 'BoSSS.Foundation.Grid.Classic.GridData.CellData.ClosestPointInCell(double[], int, double[], double[], double[]).pt') in local  
coordinates of cell [j](GridData_CellData_ClosestPointInCell_DiM2oWEbp8aKfEc2yej29A.md#BoSSS_Foundation_Grid_Classic_GridData_CellData_ClosestPointInCell(double___int_double___double___double__)_j 'BoSSS.Foundation.Grid.Classic.GridData.CellData.ClosestPointInCell(double[], int, double[], double[], double[]).j').  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_CellData_ClosestPointInCell(double___int_double___double___double__)_closestPoint_global'></a>
`closestPoint_global` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
output, if unequal null: within the boundary of cell  
[j](GridData_CellData_ClosestPointInCell_DiM2oWEbp8aKfEc2yej29A.md#BoSSS_Foundation_Grid_Classic_GridData_CellData_ClosestPointInCell(double___int_double___double___double__)_j 'BoSSS.Foundation.Grid.Classic.GridData.CellData.ClosestPointInCell(double[], int, double[], double[], double[]).j'), the closest point to  
[pt](GridData_CellData_ClosestPointInCell_DiM2oWEbp8aKfEc2yej29A.md#BoSSS_Foundation_Grid_Classic_GridData_CellData_ClosestPointInCell(double___int_double___double___double__)_pt 'BoSSS.Foundation.Grid.Classic.GridData.CellData.ClosestPointInCell(double[], int, double[], double[], double[]).pt').  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_CellData_ClosestPointInCell(double___int_double___double___double__)_closestPoint_local'></a>
`closestPoint_local` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
output, if unequal null: [closestPoint_global](GridData_CellData_ClosestPointInCell_DiM2oWEbp8aKfEc2yej29A.md#BoSSS_Foundation_Grid_Classic_GridData_CellData_ClosestPointInCell(double___int_double___double___double__)_closestPoint_global 'BoSSS.Foundation.Grid.Classic.GridData.CellData.ClosestPointInCell(double[], int, double[], double[], double[]).closestPoint_global')  
in global coordinates.  
  
#### Returns
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
the distance.  
