#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator')
## SpatialOperator.GetFDJacobianBuilder(IList&lt;DGField&gt;, IList&lt;DGField&gt;, UnsetteledCoordinateMapping) Method
constructs a [FDJacobianBuilder](SpatialOperator_FDJacobianBuilder.md 'BoSSS.Foundation.SpatialOperator.FDJacobianBuilder') object to linearize nonlinear operators  
```csharp
public virtual BoSSS.Foundation.IEvaluatorLinear GetFDJacobianBuilder(System.Collections.Generic.IList<BoSSS.Foundation.DGField> DomainFields, System.Collections.Generic.IList<BoSSS.Foundation.DGField> ParameterMap, BoSSS.Foundation.UnsetteledCoordinateMapping CodomainVarMap);
```
#### Parameters
<a name='BoSSS_Foundation_SpatialOperator_GetFDJacobianBuilder(System_Collections_Generic_IList_BoSSS_Foundation_DGField__System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_UnsetteledCoordinateMapping)_DomainFields'></a>
`DomainFields` [System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[DGField](DGField.md 'BoSSS.Foundation.DGField')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')  
  
<a name='BoSSS_Foundation_SpatialOperator_GetFDJacobianBuilder(System_Collections_Generic_IList_BoSSS_Foundation_DGField__System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_UnsetteledCoordinateMapping)_ParameterMap'></a>
`ParameterMap` [System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[DGField](DGField.md 'BoSSS.Foundation.DGField')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')  
  
<a name='BoSSS_Foundation_SpatialOperator_GetFDJacobianBuilder(System_Collections_Generic_IList_BoSSS_Foundation_DGField__System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_UnsetteledCoordinateMapping)_CodomainVarMap'></a>
`CodomainVarMap` [UnsetteledCoordinateMapping](UnsetteledCoordinateMapping.md 'BoSSS.Foundation.UnsetteledCoordinateMapping')  
  
#### Returns
[IEvaluatorLinear](IEvaluatorLinear.md 'BoSSS.Foundation.IEvaluatorLinear')  

Implements [GetFDJacobianBuilder(IList<DGField>, IList<DGField>, UnsetteledCoordinateMapping)](ISpatialOperator_GetFDJacobianBuilder_xn12UvIKmGa_vda6YWWEuw.md 'BoSSS.Foundation.ISpatialOperator.GetFDJacobianBuilder(System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;, System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;, BoSSS.Foundation.UnsetteledCoordinateMapping)')  
