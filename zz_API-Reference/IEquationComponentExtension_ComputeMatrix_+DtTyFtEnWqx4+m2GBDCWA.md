#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[IEquationComponentExtension](IEquationComponentExtension.md 'BoSSS.Foundation.IEquationComponentExtension')
## IEquationComponentExtension.ComputeMatrix&lt;M,V&gt;(SpatialOperator, UnsetteledCoordinateMapping, IList&lt;DGField&gt;, UnsetteledCoordinateMapping, M, V, bool, double, SubGrid) Method
simplified version of   
[ComputeMatrixEx&lt;M,V&gt;(SpatialOperator, UnsetteledCoordinateMapping, IList&lt;DGField&gt;, UnsetteledCoordinateMapping, M, V, bool, double, EdgeQuadratureScheme, CellQuadratureScheme, BitArray, bool)](IEquationComponentExtension_ComputeMatrixEx_vk_q4uqonSS48ay5ZqS_3g.md 'BoSSS.Foundation.IEquationComponentExtension.ComputeMatrixEx&lt;M,V&gt;(BoSSS.Foundation.SpatialOperator, BoSSS.Foundation.UnsetteledCoordinateMapping, System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;, BoSSS.Foundation.UnsetteledCoordinateMapping, M, V, bool, double, BoSSS.Foundation.Quadrature.EdgeQuadratureScheme, BoSSS.Foundation.Quadrature.CellQuadratureScheme, System.Collections.BitArray, bool)');  
```csharp
public static void ComputeMatrix<M,V>(this BoSSS.Foundation.SpatialOperator op, BoSSS.Foundation.UnsetteledCoordinateMapping DomainMap, System.Collections.Generic.IList<BoSSS.Foundation.DGField> Parameters, BoSSS.Foundation.UnsetteledCoordinateMapping CodomainMap, M Matrix, V AffineOffset, bool OnlyAffine, double time=0.0, BoSSS.Foundation.Grid.SubGrid sgrd=null)
    where M : ilPSP.LinSolvers.IMutableMatrixEx
    where V : System.Collections.Generic.IList<double>;
```
#### Type parameters
<a name='BoSSS_Foundation_IEquationComponentExtension_ComputeMatrix_M_V_(BoSSS_Foundation_SpatialOperator_BoSSS_Foundation_UnsetteledCoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_UnsetteledCoordinateMapping_M_V_bool_double_BoSSS_Foundation_Grid_SubGrid)_M'></a>
`M`  
  
<a name='BoSSS_Foundation_IEquationComponentExtension_ComputeMatrix_M_V_(BoSSS_Foundation_SpatialOperator_BoSSS_Foundation_UnsetteledCoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_UnsetteledCoordinateMapping_M_V_bool_double_BoSSS_Foundation_Grid_SubGrid)_V'></a>
`V`  
  
#### Parameters
<a name='BoSSS_Foundation_IEquationComponentExtension_ComputeMatrix_M_V_(BoSSS_Foundation_SpatialOperator_BoSSS_Foundation_UnsetteledCoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_UnsetteledCoordinateMapping_M_V_bool_double_BoSSS_Foundation_Grid_SubGrid)_op'></a>
`op` [SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator')  
  
<a name='BoSSS_Foundation_IEquationComponentExtension_ComputeMatrix_M_V_(BoSSS_Foundation_SpatialOperator_BoSSS_Foundation_UnsetteledCoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_UnsetteledCoordinateMapping_M_V_bool_double_BoSSS_Foundation_Grid_SubGrid)_DomainMap'></a>
`DomainMap` [UnsetteledCoordinateMapping](UnsetteledCoordinateMapping.md 'BoSSS.Foundation.UnsetteledCoordinateMapping')  
  
<a name='BoSSS_Foundation_IEquationComponentExtension_ComputeMatrix_M_V_(BoSSS_Foundation_SpatialOperator_BoSSS_Foundation_UnsetteledCoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_UnsetteledCoordinateMapping_M_V_bool_double_BoSSS_Foundation_Grid_SubGrid)_Parameters'></a>
`Parameters` [System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[DGField](DGField.md 'BoSSS.Foundation.DGField')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')  
  
<a name='BoSSS_Foundation_IEquationComponentExtension_ComputeMatrix_M_V_(BoSSS_Foundation_SpatialOperator_BoSSS_Foundation_UnsetteledCoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_UnsetteledCoordinateMapping_M_V_bool_double_BoSSS_Foundation_Grid_SubGrid)_CodomainMap'></a>
`CodomainMap` [UnsetteledCoordinateMapping](UnsetteledCoordinateMapping.md 'BoSSS.Foundation.UnsetteledCoordinateMapping')  
  
<a name='BoSSS_Foundation_IEquationComponentExtension_ComputeMatrix_M_V_(BoSSS_Foundation_SpatialOperator_BoSSS_Foundation_UnsetteledCoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_UnsetteledCoordinateMapping_M_V_bool_double_BoSSS_Foundation_Grid_SubGrid)_Matrix'></a>
`Matrix` [M](IEquationComponentExtension_ComputeMatrix_+DtTyFtEnWqx4+m2GBDCWA.md#BoSSS_Foundation_IEquationComponentExtension_ComputeMatrix_M_V_(BoSSS_Foundation_SpatialOperator_BoSSS_Foundation_UnsetteledCoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_UnsetteledCoordinateMapping_M_V_bool_double_BoSSS_Foundation_Grid_SubGrid)_M 'BoSSS.Foundation.IEquationComponentExtension.ComputeMatrix&lt;M,V&gt;(BoSSS.Foundation.SpatialOperator, BoSSS.Foundation.UnsetteledCoordinateMapping, System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;, BoSSS.Foundation.UnsetteledCoordinateMapping, M, V, bool, double, BoSSS.Foundation.Grid.SubGrid).M')  
  
<a name='BoSSS_Foundation_IEquationComponentExtension_ComputeMatrix_M_V_(BoSSS_Foundation_SpatialOperator_BoSSS_Foundation_UnsetteledCoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_UnsetteledCoordinateMapping_M_V_bool_double_BoSSS_Foundation_Grid_SubGrid)_AffineOffset'></a>
`AffineOffset` [V](IEquationComponentExtension_ComputeMatrix_+DtTyFtEnWqx4+m2GBDCWA.md#BoSSS_Foundation_IEquationComponentExtension_ComputeMatrix_M_V_(BoSSS_Foundation_SpatialOperator_BoSSS_Foundation_UnsetteledCoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_UnsetteledCoordinateMapping_M_V_bool_double_BoSSS_Foundation_Grid_SubGrid)_V 'BoSSS.Foundation.IEquationComponentExtension.ComputeMatrix&lt;M,V&gt;(BoSSS.Foundation.SpatialOperator, BoSSS.Foundation.UnsetteledCoordinateMapping, System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;, BoSSS.Foundation.UnsetteledCoordinateMapping, M, V, bool, double, BoSSS.Foundation.Grid.SubGrid).V')  
  
<a name='BoSSS_Foundation_IEquationComponentExtension_ComputeMatrix_M_V_(BoSSS_Foundation_SpatialOperator_BoSSS_Foundation_UnsetteledCoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_UnsetteledCoordinateMapping_M_V_bool_double_BoSSS_Foundation_Grid_SubGrid)_OnlyAffine'></a>
`OnlyAffine` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='BoSSS_Foundation_IEquationComponentExtension_ComputeMatrix_M_V_(BoSSS_Foundation_SpatialOperator_BoSSS_Foundation_UnsetteledCoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_UnsetteledCoordinateMapping_M_V_bool_double_BoSSS_Foundation_Grid_SubGrid)_time'></a>
`time` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
<a name='BoSSS_Foundation_IEquationComponentExtension_ComputeMatrix_M_V_(BoSSS_Foundation_SpatialOperator_BoSSS_Foundation_UnsetteledCoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_UnsetteledCoordinateMapping_M_V_bool_double_BoSSS_Foundation_Grid_SubGrid)_sgrd'></a>
`sgrd` [SubGrid](SubGrid.md 'BoSSS.Foundation.Grid.SubGrid')  
  
