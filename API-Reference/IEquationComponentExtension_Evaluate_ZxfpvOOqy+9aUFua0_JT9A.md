#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[IEquationComponentExtension](IEquationComponentExtension.md 'BoSSS.Foundation.IEquationComponentExtension')
## IEquationComponentExtension.Evaluate(SpatialOperator, double, double, CoordinateMapping, IList&lt;DGField&gt;, CoordinateMapping, SubGrid, EdgeQuadratureScheme, CellQuadratureScheme, SubGridBoundaryModes, double) Method
Evaluates this operator for given DG fields;  
```csharp
public static void Evaluate(this BoSSS.Foundation.SpatialOperator op, double alpha, double beta, BoSSS.Foundation.CoordinateMapping DomainMapping, System.Collections.Generic.IList<BoSSS.Foundation.DGField> Params, BoSSS.Foundation.CoordinateMapping CodomainMapping, BoSSS.Foundation.Grid.SubGrid sgrd=null, BoSSS.Foundation.Quadrature.EdgeQuadratureScheme qInsEdge=null, BoSSS.Foundation.Quadrature.CellQuadratureScheme qInsVol=null, BoSSS.Foundation.SubGridBoundaryModes bndMode=BoSSS.Foundation.SubGridBoundaryModes.OpenBoundary, double time=double.NaN);
```
#### Parameters
<a name='BoSSS_Foundation_IEquationComponentExtension_Evaluate(BoSSS_Foundation_SpatialOperator_double_double_BoSSS_Foundation_CoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_CoordinateMapping_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_Quadrature_EdgeQuadratureScheme_BoSSS_Foundation_Quadrature_CellQuadratureScheme_BoSSS_Foundation_SubGridBoundaryModes_double)_op'></a>
`op` [SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator')  
  
<a name='BoSSS_Foundation_IEquationComponentExtension_Evaluate(BoSSS_Foundation_SpatialOperator_double_double_BoSSS_Foundation_CoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_CoordinateMapping_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_Quadrature_EdgeQuadratureScheme_BoSSS_Foundation_Quadrature_CellQuadratureScheme_BoSSS_Foundation_SubGridBoundaryModes_double)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
scaling of the operator   
  
<a name='BoSSS_Foundation_IEquationComponentExtension_Evaluate(BoSSS_Foundation_SpatialOperator_double_double_BoSSS_Foundation_CoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_CoordinateMapping_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_Quadrature_EdgeQuadratureScheme_BoSSS_Foundation_Quadrature_CellQuadratureScheme_BoSSS_Foundation_SubGridBoundaryModes_double)_beta'></a>
`beta` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
scaling of the accumulator ([CodomainMapping](IEquationComponentExtension_Evaluate_ZxfpvOOqy+9aUFua0_JT9A.md#BoSSS_Foundation_IEquationComponentExtension_Evaluate(BoSSS_Foundation_SpatialOperator_double_double_BoSSS_Foundation_CoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_CoordinateMapping_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_Quadrature_EdgeQuadratureScheme_BoSSS_Foundation_Quadrature_CellQuadratureScheme_BoSSS_Foundation_SubGridBoundaryModes_double)_CodomainMapping 'BoSSS.Foundation.IEquationComponentExtension.Evaluate(BoSSS.Foundation.SpatialOperator, double, double, BoSSS.Foundation.CoordinateMapping, System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;, BoSSS.Foundation.CoordinateMapping, BoSSS.Foundation.Grid.SubGrid, BoSSS.Foundation.Quadrature.EdgeQuadratureScheme, BoSSS.Foundation.Quadrature.CellQuadratureScheme, BoSSS.Foundation.SubGridBoundaryModes, double).CodomainMapping'));  
  
<a name='BoSSS_Foundation_IEquationComponentExtension_Evaluate(BoSSS_Foundation_SpatialOperator_double_double_BoSSS_Foundation_CoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_CoordinateMapping_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_Quadrature_EdgeQuadratureScheme_BoSSS_Foundation_Quadrature_CellQuadratureScheme_BoSSS_Foundation_SubGridBoundaryModes_double)_DomainMapping'></a>
`DomainMapping` [CoordinateMapping](CoordinateMapping.md 'BoSSS.Foundation.CoordinateMapping')  
the domain variables, or "input data" for the operator; the number  
of elements must be equal to the number of elements in the  
[DomainVar](https://docs.microsoft.com/en-us/dotnet/api/DomainVar 'DomainVar')-list;  
  
<a name='BoSSS_Foundation_IEquationComponentExtension_Evaluate(BoSSS_Foundation_SpatialOperator_double_double_BoSSS_Foundation_CoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_CoordinateMapping_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_Quadrature_EdgeQuadratureScheme_BoSSS_Foundation_Quadrature_CellQuadratureScheme_BoSSS_Foundation_SubGridBoundaryModes_double)_Params'></a>
`Params` [System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[DGField](DGField.md 'BoSSS.Foundation.DGField')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')  
List of parameter fields; May be null  
  
<a name='BoSSS_Foundation_IEquationComponentExtension_Evaluate(BoSSS_Foundation_SpatialOperator_double_double_BoSSS_Foundation_CoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_CoordinateMapping_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_Quadrature_EdgeQuadratureScheme_BoSSS_Foundation_Quadrature_CellQuadratureScheme_BoSSS_Foundation_SubGridBoundaryModes_double)_CodomainMapping'></a>
`CodomainMapping` [CoordinateMapping](CoordinateMapping.md 'BoSSS.Foundation.CoordinateMapping')  
the co-domain variables, or "output" for the evaluation of the  
operator; the number of elements must be equal to the number of  
elements in the [CodomainVar](https://docs.microsoft.com/en-us/dotnet/api/CodomainVar 'CodomainVar')-list;  
  
<a name='BoSSS_Foundation_IEquationComponentExtension_Evaluate(BoSSS_Foundation_SpatialOperator_double_double_BoSSS_Foundation_CoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_CoordinateMapping_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_Quadrature_EdgeQuadratureScheme_BoSSS_Foundation_Quadrature_CellQuadratureScheme_BoSSS_Foundation_SubGridBoundaryModes_double)_sgrd'></a>
`sgrd` [SubGrid](SubGrid.md 'BoSSS.Foundation.Grid.SubGrid')  
subgrid, for restricted evaluation; null indicates evaluation on  
the full grid.  
  
<a name='BoSSS_Foundation_IEquationComponentExtension_Evaluate(BoSSS_Foundation_SpatialOperator_double_double_BoSSS_Foundation_CoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_CoordinateMapping_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_Quadrature_EdgeQuadratureScheme_BoSSS_Foundation_Quadrature_CellQuadratureScheme_BoSSS_Foundation_SubGridBoundaryModes_double)_qInsEdge'></a>
`qInsEdge` [EdgeQuadratureScheme](EdgeQuadratureScheme.md 'BoSSS.Foundation.Quadrature.EdgeQuadratureScheme')  
Optional definition of the edge quadrature scheme. Since this  
already implies a domain of integration, must be null if  
[sgrd](IEquationComponentExtension_Evaluate_ZxfpvOOqy+9aUFua0_JT9A.md#BoSSS_Foundation_IEquationComponentExtension_Evaluate(BoSSS_Foundation_SpatialOperator_double_double_BoSSS_Foundation_CoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_CoordinateMapping_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_Quadrature_EdgeQuadratureScheme_BoSSS_Foundation_Quadrature_CellQuadratureScheme_BoSSS_Foundation_SubGridBoundaryModes_double)_sgrd 'BoSSS.Foundation.IEquationComponentExtension.Evaluate(BoSSS.Foundation.SpatialOperator, double, double, BoSSS.Foundation.CoordinateMapping, System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;, BoSSS.Foundation.CoordinateMapping, BoSSS.Foundation.Grid.SubGrid, BoSSS.Foundation.Quadrature.EdgeQuadratureScheme, BoSSS.Foundation.Quadrature.CellQuadratureScheme, BoSSS.Foundation.SubGridBoundaryModes, double).sgrd') is not null.  
  
<a name='BoSSS_Foundation_IEquationComponentExtension_Evaluate(BoSSS_Foundation_SpatialOperator_double_double_BoSSS_Foundation_CoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_CoordinateMapping_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_Quadrature_EdgeQuadratureScheme_BoSSS_Foundation_Quadrature_CellQuadratureScheme_BoSSS_Foundation_SubGridBoundaryModes_double)_qInsVol'></a>
`qInsVol` [CellQuadratureScheme](CellQuadratureScheme.md 'BoSSS.Foundation.Quadrature.CellQuadratureScheme')  
Optional definition of the volume quadrature scheme. Since this  
already implies a domain of integration, must be null if  
[sgrd](IEquationComponentExtension_Evaluate_ZxfpvOOqy+9aUFua0_JT9A.md#BoSSS_Foundation_IEquationComponentExtension_Evaluate(BoSSS_Foundation_SpatialOperator_double_double_BoSSS_Foundation_CoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_CoordinateMapping_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_Quadrature_EdgeQuadratureScheme_BoSSS_Foundation_Quadrature_CellQuadratureScheme_BoSSS_Foundation_SubGridBoundaryModes_double)_sgrd 'BoSSS.Foundation.IEquationComponentExtension.Evaluate(BoSSS.Foundation.SpatialOperator, double, double, BoSSS.Foundation.CoordinateMapping, System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;, BoSSS.Foundation.CoordinateMapping, BoSSS.Foundation.Grid.SubGrid, BoSSS.Foundation.Quadrature.EdgeQuadratureScheme, BoSSS.Foundation.Quadrature.CellQuadratureScheme, BoSSS.Foundation.SubGridBoundaryModes, double).sgrd') is not null.  
  
<a name='BoSSS_Foundation_IEquationComponentExtension_Evaluate(BoSSS_Foundation_SpatialOperator_double_double_BoSSS_Foundation_CoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_CoordinateMapping_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_Quadrature_EdgeQuadratureScheme_BoSSS_Foundation_Quadrature_CellQuadratureScheme_BoSSS_Foundation_SubGridBoundaryModes_double)_bndMode'></a>
`bndMode` [SubGridBoundaryModes](SubGridBoundaryModes.md 'BoSSS.Foundation.SubGridBoundaryModes')  
Treatment of subgrid boundaries, if [sgrd](IEquationComponentExtension_Evaluate_ZxfpvOOqy+9aUFua0_JT9A.md#BoSSS_Foundation_IEquationComponentExtension_Evaluate(BoSSS_Foundation_SpatialOperator_double_double_BoSSS_Foundation_CoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_CoordinateMapping_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_Quadrature_EdgeQuadratureScheme_BoSSS_Foundation_Quadrature_CellQuadratureScheme_BoSSS_Foundation_SubGridBoundaryModes_double)_sgrd 'BoSSS.Foundation.IEquationComponentExtension.Evaluate(BoSSS.Foundation.SpatialOperator, double, double, BoSSS.Foundation.CoordinateMapping, System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;, BoSSS.Foundation.CoordinateMapping, BoSSS.Foundation.Grid.SubGrid, BoSSS.Foundation.Quadrature.EdgeQuadratureScheme, BoSSS.Foundation.Quadrature.CellQuadratureScheme, BoSSS.Foundation.SubGridBoundaryModes, double).sgrd') is not  
null. See [Evaluator](https://docs.microsoft.com/en-us/dotnet/api/Evaluator 'Evaluator')
  
<a name='BoSSS_Foundation_IEquationComponentExtension_Evaluate(BoSSS_Foundation_SpatialOperator_double_double_BoSSS_Foundation_CoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_CoordinateMapping_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_Quadrature_EdgeQuadratureScheme_BoSSS_Foundation_Quadrature_CellQuadratureScheme_BoSSS_Foundation_SubGridBoundaryModes_double)_time'></a>
`time` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
### Remarks
If some of the input data, [DomainMapping](IEquationComponentExtension_Evaluate_ZxfpvOOqy+9aUFua0_JT9A.md#BoSSS_Foundation_IEquationComponentExtension_Evaluate(BoSSS_Foundation_SpatialOperator_double_double_BoSSS_Foundation_CoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_CoordinateMapping_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_Quadrature_EdgeQuadratureScheme_BoSSS_Foundation_Quadrature_CellQuadratureScheme_BoSSS_Foundation_SubGridBoundaryModes_double)_DomainMapping 'BoSSS.Foundation.IEquationComponentExtension.Evaluate(BoSSS.Foundation.SpatialOperator, double, double, BoSSS.Foundation.CoordinateMapping, System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;, BoSSS.Foundation.CoordinateMapping, BoSSS.Foundation.Grid.SubGrid, BoSSS.Foundation.Quadrature.EdgeQuadratureScheme, BoSSS.Foundation.Quadrature.CellQuadratureScheme, BoSSS.Foundation.SubGridBoundaryModes, double).DomainMapping'), is  
contained in the  output data, [CodomainMapping](IEquationComponentExtension_Evaluate_ZxfpvOOqy+9aUFua0_JT9A.md#BoSSS_Foundation_IEquationComponentExtension_Evaluate(BoSSS_Foundation_SpatialOperator_double_double_BoSSS_Foundation_CoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_CoordinateMapping_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_Quadrature_EdgeQuadratureScheme_BoSSS_Foundation_Quadrature_CellQuadratureScheme_BoSSS_Foundation_SubGridBoundaryModes_double)_CodomainMapping 'BoSSS.Foundation.IEquationComponentExtension.Evaluate(BoSSS.Foundation.SpatialOperator, double, double, BoSSS.Foundation.CoordinateMapping, System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;, BoSSS.Foundation.CoordinateMapping, BoSSS.Foundation.Grid.SubGrid, BoSSS.Foundation.Quadrature.EdgeQuadratureScheme, BoSSS.Foundation.Quadrature.CellQuadratureScheme, BoSSS.Foundation.SubGridBoundaryModes, double).CodomainMapping'),  
these DG fields will be cloned to ensure correct operation of the  
operator evaluation.<br />  
It is not a good choice to use this function if this operator  
should be evaluated multiple times and  contains linear components  
(i.e. [ContainsLinear](https://docs.microsoft.com/en-us/dotnet/api/ContainsLinear 'ContainsLinear') returns true); If the latter is  
the case, the matrix which represents the linear components of the  
operator must be computed first, which is computational- and  
memory-intensive; After execution of this method, the matrix will  
be lost; If multiple evaluation is desired, the  
[Evaluator](https://docs.microsoft.com/en-us/dotnet/api/Evaluator 'Evaluator')-class should be used, in which the matrix  
of the operator will persist; However, if no linear components are  
present, the performance of this function should be almost  
comparable to the use of the [Evaluator](https://docs.microsoft.com/en-us/dotnet/api/Evaluator 'Evaluator')-class;  
