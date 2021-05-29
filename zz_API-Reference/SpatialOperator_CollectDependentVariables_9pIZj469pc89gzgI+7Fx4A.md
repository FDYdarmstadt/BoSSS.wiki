#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator')
## SpatialOperator.CollectDependentVariables(string) Method
for some codomain variable [CodomVar](SpatialOperator_CollectDependentVariables_9pIZj469pc89gzgI+7Fx4A.md#BoSSS_Foundation_SpatialOperator_CollectDependentVariables(string)_CodomVar 'BoSSS.Foundation.SpatialOperator.CollectDependentVariables(string).CodomVar'),  
this method collects   
all variables in the domain (see [DomainVar](SpatialOperator_DomainVar.md 'BoSSS.Foundation.SpatialOperator.DomainVar'))  
on which [CodomVar](SpatialOperator_CollectDependentVariables_9pIZj469pc89gzgI+7Fx4A.md#BoSSS_Foundation_SpatialOperator_CollectDependentVariables(string)_CodomVar 'BoSSS.Foundation.SpatialOperator.CollectDependentVariables(string).CodomVar') depends on.  
```csharp
public System.Collections.Generic.IList<string> CollectDependentVariables(string CodomVar);
```
#### Parameters
<a name='BoSSS_Foundation_SpatialOperator_CollectDependentVariables(string)_CodomVar'></a>
`CodomVar` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
#### Returns
[System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')  
a sub-list of [DomainVar](SpatialOperator_DomainVar.md 'BoSSS.Foundation.SpatialOperator.DomainVar');  
### Remarks
This method invokes [Verify()](SpatialOperator_Verify().md 'BoSSS.Foundation.SpatialOperator.Verify()');<br />  
the returned list is in the same order as   
