#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[ISpatialOperator](ISpatialOperator.md 'BoSSS.Foundation.ISpatialOperator')
## ISpatialOperator.GetFDJacobianBuilder(IList&lt;DGField&gt;, IList&lt;DGField&gt;, UnsetteledCoordinateMapping) Method
Computes the Jacobian matrix of the operator by finite differences.  
```csharp
BoSSS.Foundation.IEvaluatorLinear GetFDJacobianBuilder(System.Collections.Generic.IList<BoSSS.Foundation.DGField> DomainFields, System.Collections.Generic.IList<BoSSS.Foundation.DGField> ParameterMap, BoSSS.Foundation.UnsetteledCoordinateMapping CodomainVarMap);
```
#### Parameters
<a name='BoSSS_Foundation_ISpatialOperator_GetFDJacobianBuilder(System_Collections_Generic_IList_BoSSS_Foundation_DGField__System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_UnsetteledCoordinateMapping)_DomainFields'></a>
`DomainFields` [System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[DGField](DGField.md 'BoSSS.Foundation.DGField')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')  
  
<a name='BoSSS_Foundation_ISpatialOperator_GetFDJacobianBuilder(System_Collections_Generic_IList_BoSSS_Foundation_DGField__System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_UnsetteledCoordinateMapping)_ParameterMap'></a>
`ParameterMap` [System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[DGField](DGField.md 'BoSSS.Foundation.DGField')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')  
  
<a name='BoSSS_Foundation_ISpatialOperator_GetFDJacobianBuilder(System_Collections_Generic_IList_BoSSS_Foundation_DGField__System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_UnsetteledCoordinateMapping)_CodomainVarMap'></a>
`CodomainVarMap` [UnsetteledCoordinateMapping](UnsetteledCoordinateMapping.md 'BoSSS.Foundation.UnsetteledCoordinateMapping')  
  
#### Returns
[IEvaluatorLinear](IEvaluatorLinear.md 'BoSSS.Foundation.IEvaluatorLinear')  
