#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator')
## SpatialOperator.GetFDJacobianBuilder_(IList&lt;DGField&gt;, IList&lt;DGField&gt;, UnsetteledCoordinateMapping, Action&lt;double,IEnumerable&lt;DGField&gt;,IEnumerable&lt;DGField&gt;&gt;) Method
Internal implementation and legacy API;  
constructs a [FDJacobianBuilder](SpatialOperator_FDJacobianBuilder.md 'BoSSS.Foundation.SpatialOperator.FDJacobianBuilder') object to linearize nonlinear operators  
```csharp
public virtual BoSSS.Foundation.SpatialOperator.FDJacobianBuilder GetFDJacobianBuilder_(System.Collections.Generic.IList<BoSSS.Foundation.DGField> DomainFields, System.Collections.Generic.IList<BoSSS.Foundation.DGField> ParameterMap, BoSSS.Foundation.UnsetteledCoordinateMapping CodomainVarMap, System.Action<double,System.Collections.Generic.IEnumerable<BoSSS.Foundation.DGField>,System.Collections.Generic.IEnumerable<BoSSS.Foundation.DGField>> legayc_delParameterUpdate);
```
#### Parameters
<a name='BoSSS_Foundation_SpatialOperator_GetFDJacobianBuilder_(System_Collections_Generic_IList_BoSSS_Foundation_DGField__System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_UnsetteledCoordinateMapping_System_Action_double_System_Collections_Generic_IEnumerable_BoSSS_Foundation_DGField__System_Collections_Generic_IEnumerable_BoSSS_Foundation_DGField__)_DomainFields'></a>
`DomainFields` [System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[DGField](DGField.md 'BoSSS.Foundation.DGField')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')  
  
<a name='BoSSS_Foundation_SpatialOperator_GetFDJacobianBuilder_(System_Collections_Generic_IList_BoSSS_Foundation_DGField__System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_UnsetteledCoordinateMapping_System_Action_double_System_Collections_Generic_IEnumerable_BoSSS_Foundation_DGField__System_Collections_Generic_IEnumerable_BoSSS_Foundation_DGField__)_ParameterMap'></a>
`ParameterMap` [System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[DGField](DGField.md 'BoSSS.Foundation.DGField')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')  
  
<a name='BoSSS_Foundation_SpatialOperator_GetFDJacobianBuilder_(System_Collections_Generic_IList_BoSSS_Foundation_DGField__System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_UnsetteledCoordinateMapping_System_Action_double_System_Collections_Generic_IEnumerable_BoSSS_Foundation_DGField__System_Collections_Generic_IEnumerable_BoSSS_Foundation_DGField__)_CodomainVarMap'></a>
`CodomainVarMap` [UnsetteledCoordinateMapping](UnsetteledCoordinateMapping.md 'BoSSS.Foundation.UnsetteledCoordinateMapping')  
  
<a name='BoSSS_Foundation_SpatialOperator_GetFDJacobianBuilder_(System_Collections_Generic_IList_BoSSS_Foundation_DGField__System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_UnsetteledCoordinateMapping_System_Action_double_System_Collections_Generic_IEnumerable_BoSSS_Foundation_DGField__System_Collections_Generic_IEnumerable_BoSSS_Foundation_DGField__)_legayc_delParameterUpdate'></a>
`legayc_delParameterUpdate` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[DGField](DGField.md 'BoSSS.Foundation.DGField')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[DGField](DGField.md 'BoSSS.Foundation.DGField')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')  
legacy: external delegate to update all parameters at once;  
specifying this replaces all [IParameterHandling](IParameterHandling.md 'BoSSS.Foundation.IParameterHandling') components and all [ParameterUpdates](SpatialOperator_ParameterUpdates.md 'BoSSS.Foundation.SpatialOperator.ParameterUpdates') set for this operator  
with the external update.  
  
#### Returns
[FDJacobianBuilder](SpatialOperator_FDJacobianBuilder.md 'BoSSS.Foundation.SpatialOperator.FDJacobianBuilder')  
