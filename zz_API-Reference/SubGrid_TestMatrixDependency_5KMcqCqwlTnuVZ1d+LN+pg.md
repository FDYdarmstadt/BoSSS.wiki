#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[SubGrid](SubGrid.md 'BoSSS.Foundation.Grid.SubGrid')
## SubGrid.TestMatrixDependency(MsrMatrix, UnsetteledCoordinateMapping, UnsetteledCoordinateMapping, int) Method
Tests if a matrix (associated with some operator) depends only on values in this sub-grid,  
or not.  
```csharp
public double TestMatrixDependency(ilPSP.LinSolvers.MsrMatrix _Mtx, BoSSS.Foundation.UnsetteledCoordinateMapping RowMap, BoSSS.Foundation.UnsetteledCoordinateMapping ColMap, int NoOfTests=10);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_SubGrid_TestMatrixDependency(ilPSP_LinSolvers_MsrMatrix_BoSSS_Foundation_UnsetteledCoordinateMapping_BoSSS_Foundation_UnsetteledCoordinateMapping_int)__Mtx'></a>
`_Mtx` [ilPSP.LinSolvers.MsrMatrix](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.LinSolvers.MsrMatrix 'ilPSP.LinSolvers.MsrMatrix')  
some operator matrix
  
<a name='BoSSS_Foundation_Grid_SubGrid_TestMatrixDependency(ilPSP_LinSolvers_MsrMatrix_BoSSS_Foundation_UnsetteledCoordinateMapping_BoSSS_Foundation_UnsetteledCoordinateMapping_int)_RowMap'></a>
`RowMap` [UnsetteledCoordinateMapping](UnsetteledCoordinateMapping.md 'BoSSS.Foundation.UnsetteledCoordinateMapping')  
row-/co-domain mapping for matrix [_Mtx](SubGrid_TestMatrixDependency_5KMcqCqwlTnuVZ1d+LN+pg.md#BoSSS_Foundation_Grid_SubGrid_TestMatrixDependency(ilPSP_LinSolvers_MsrMatrix_BoSSS_Foundation_UnsetteledCoordinateMapping_BoSSS_Foundation_UnsetteledCoordinateMapping_int)__Mtx 'BoSSS.Foundation.Grid.SubGrid.TestMatrixDependency(ilPSP.LinSolvers.MsrMatrix, BoSSS.Foundation.UnsetteledCoordinateMapping, BoSSS.Foundation.UnsetteledCoordinateMapping, int)._Mtx')
  
<a name='BoSSS_Foundation_Grid_SubGrid_TestMatrixDependency(ilPSP_LinSolvers_MsrMatrix_BoSSS_Foundation_UnsetteledCoordinateMapping_BoSSS_Foundation_UnsetteledCoordinateMapping_int)_ColMap'></a>
`ColMap` [UnsetteledCoordinateMapping](UnsetteledCoordinateMapping.md 'BoSSS.Foundation.UnsetteledCoordinateMapping')  
column/domain mapping for matrix [_Mtx](SubGrid_TestMatrixDependency_5KMcqCqwlTnuVZ1d+LN+pg.md#BoSSS_Foundation_Grid_SubGrid_TestMatrixDependency(ilPSP_LinSolvers_MsrMatrix_BoSSS_Foundation_UnsetteledCoordinateMapping_BoSSS_Foundation_UnsetteledCoordinateMapping_int)__Mtx 'BoSSS.Foundation.Grid.SubGrid.TestMatrixDependency(ilPSP.LinSolvers.MsrMatrix, BoSSS.Foundation.UnsetteledCoordinateMapping, BoSSS.Foundation.UnsetteledCoordinateMapping, int)._Mtx')
  
<a name='BoSSS_Foundation_Grid_SubGrid_TestMatrixDependency(ilPSP_LinSolvers_MsrMatrix_BoSSS_Foundation_UnsetteledCoordinateMapping_BoSSS_Foundation_UnsetteledCoordinateMapping_int)_NoOfTests'></a>
`NoOfTests` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
0.0 if there is no dependency of the matrix [_Mtx](SubGrid_TestMatrixDependency_5KMcqCqwlTnuVZ1d+LN+pg.md#BoSSS_Foundation_Grid_SubGrid_TestMatrixDependency(ilPSP_LinSolvers_MsrMatrix_BoSSS_Foundation_UnsetteledCoordinateMapping_BoSSS_Foundation_UnsetteledCoordinateMapping_int)__Mtx 'BoSSS.Foundation.Grid.SubGrid.TestMatrixDependency(ilPSP.LinSolvers.MsrMatrix, BoSSS.Foundation.UnsetteledCoordinateMapping, BoSSS.Foundation.UnsetteledCoordinateMapping, int)._Mtx')  
on values outside of this subgrid.  
