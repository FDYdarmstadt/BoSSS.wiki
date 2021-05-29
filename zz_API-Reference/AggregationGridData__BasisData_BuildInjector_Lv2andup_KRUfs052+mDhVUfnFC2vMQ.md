#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Aggregation](BoSSS_Foundation_Grid_Aggregation.md 'BoSSS.Foundation.Grid.Aggregation').[AggregationGridData](AggregationGridData.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData').[_BasisData](AggregationGridData__BasisData.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData._BasisData')
## AggregationGridData._BasisData.BuildInjector_Lv2andup(Basis, int, MultidimensionalArray, bool[], int, int[][], int[][]) Method
computes the injector for multigrid level 2 and higher   
```csharp
private static ilPSP.MultidimensionalArray[] BuildInjector_Lv2andup(BoSSS.Foundation.Basis maxDgBasis, int Np, ilPSP.MultidimensionalArray InjectorsBase, bool[] InjectorsBaseReady, int Jagg, int[][] Ag2Pt_Fine, int[][] C2F);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Aggregation_AggregationGridData__BasisData_BuildInjector_Lv2andup(BoSSS_Foundation_Basis_int_ilPSP_MultidimensionalArray_bool___int_int_____int____)_maxDgBasis'></a>
`maxDgBasis` [Basis](Basis.md 'BoSSS.Foundation.Basis')  
  
<a name='BoSSS_Foundation_Grid_Aggregation_AggregationGridData__BasisData_BuildInjector_Lv2andup(BoSSS_Foundation_Basis_int_ilPSP_MultidimensionalArray_bool___int_int_____int____)_Np'></a>
`Np` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_Grid_Aggregation_AggregationGridData__BasisData_BuildInjector_Lv2andup(BoSSS_Foundation_Basis_int_ilPSP_MultidimensionalArray_bool___int_int_____int____)_InjectorsBase'></a>
`InjectorsBase` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
  
<a name='BoSSS_Foundation_Grid_Aggregation_AggregationGridData__BasisData_BuildInjector_Lv2andup(BoSSS_Foundation_Basis_int_ilPSP_MultidimensionalArray_bool___int_int_____int____)_InjectorsBaseReady'></a>
`InjectorsBaseReady` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='BoSSS_Foundation_Grid_Aggregation_AggregationGridData__BasisData_BuildInjector_Lv2andup(BoSSS_Foundation_Basis_int_ilPSP_MultidimensionalArray_bool___int_int_____int____)_Jagg'></a>
`Jagg` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_Grid_Aggregation_AggregationGridData__BasisData_BuildInjector_Lv2andup(BoSSS_Foundation_Basis_int_ilPSP_MultidimensionalArray_bool___int_int_____int____)_Ag2Pt_Fine'></a>
`Ag2Pt_Fine` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='BoSSS_Foundation_Grid_Aggregation_AggregationGridData__BasisData_BuildInjector_Lv2andup(BoSSS_Foundation_Basis_int_ilPSP_MultidimensionalArray_bool___int_int_____int____)_C2F'></a>
`C2F` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
#### Returns
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
#### See Also
- [BuildInjector_Lv1(Basis, int, MultidimensionalArray, bool[], int, int[][], int[][])](AggregationGridData__BasisData_BuildInjector_Lv1_oG2csTXa3hcCYp2LSlgGZA.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData._BasisData.BuildInjector_Lv1(BoSSS.Foundation.Basis, int, ilPSP.MultidimensionalArray, bool[], int, int[][], int[][])')
