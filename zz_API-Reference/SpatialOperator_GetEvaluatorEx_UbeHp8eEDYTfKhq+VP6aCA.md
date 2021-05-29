#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator')
## SpatialOperator.GetEvaluatorEx(IList&lt;DGField&gt;, IList&lt;DGField&gt;, UnsetteledCoordinateMapping) Method
Constructs a new evaluator object for the explicit evaluation of this spatial operator.  
```csharp
public virtual BoSSS.Foundation.IEvaluatorNonLin GetEvaluatorEx(System.Collections.Generic.IList<BoSSS.Foundation.DGField> DomainFields, System.Collections.Generic.IList<BoSSS.Foundation.DGField> ParameterMap, BoSSS.Foundation.UnsetteledCoordinateMapping CodomainVarMap);
```
#### Parameters
<a name='BoSSS_Foundation_SpatialOperator_GetEvaluatorEx(System_Collections_Generic_IList_BoSSS_Foundation_DGField__System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_UnsetteledCoordinateMapping)_DomainFields'></a>
`DomainFields` [System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[DGField](DGField.md 'BoSSS.Foundation.DGField')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')  
domains which are evaluated to compute fluxes, ...  
  
<a name='BoSSS_Foundation_SpatialOperator_GetEvaluatorEx(System_Collections_Generic_IList_BoSSS_Foundation_DGField__System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_UnsetteledCoordinateMapping)_ParameterMap'></a>
`ParameterMap` [System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[DGField](DGField.md 'BoSSS.Foundation.DGField')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')  
The parameter variables (of this differential operator);  
The number of elements in the list must match the parameter count of the differential operator  
(see [ParameterVar](SpatialOperator_ParameterVar.md 'BoSSS.Foundation.SpatialOperator.ParameterVar'));  
It is allowed to set an entry to 'null', in this case the values of the parameter field  
are assumed to be 0.0;  
If the differential operator contains no parameters, this argument can be null;  
  
<a name='BoSSS_Foundation_SpatialOperator_GetEvaluatorEx(System_Collections_Generic_IList_BoSSS_Foundation_DGField__System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_UnsetteledCoordinateMapping)_CodomainVarMap'></a>
`CodomainVarMap` [UnsetteledCoordinateMapping](UnsetteledCoordinateMapping.md 'BoSSS.Foundation.UnsetteledCoordinateMapping')  
used to compute indices into the result vector  
  
#### Returns
[IEvaluatorNonLin](IEvaluatorNonLin.md 'BoSSS.Foundation.IEvaluatorNonLin')  

Implements [GetEvaluatorEx(IList<DGField>, IList<DGField>, UnsetteledCoordinateMapping)](ISpatialOperator_GetEvaluatorEx_wMkBYPPhUvrBqjLcIdgiEQ.md 'BoSSS.Foundation.ISpatialOperator.GetEvaluatorEx(System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;, System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;, BoSSS.Foundation.UnsetteledCoordinateMapping)')  
### Remarks
Before this method can be called,  
the operator assembly must be finalized by calling [Commit()](SpatialOperator_Commit().md 'BoSSS.Foundation.SpatialOperator.Commit()') .  
