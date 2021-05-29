#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator').[_EquationComponents](SpatialOperator__EquationComponents.md 'BoSSS.Foundation.SpatialOperator._EquationComponents')
## SpatialOperator._EquationComponents.this[string] Property
Returns the collection of equation components for one variable in the codomain;  
If the [EqnName](SpatialOperator__EquationComponents_Item_MSzh82c7wMo87c2TbSKjIQ.md#BoSSS_Foundation_SpatialOperator__EquationComponents_this_string__EqnName 'BoSSS.Foundation.SpatialOperator._EquationComponents.this[string].EqnName') is not known, and the operator is not committed yet ([Commit()](SpatialOperator_Commit().md 'BoSSS.Foundation.SpatialOperator.Commit()')) a new   
equation/codomain name is appended.  
```csharp
public System.Collections.Generic.ICollection<BoSSS.Foundation.IEquationComponent> this[string EqnName] { get; }
```
#### Parameters
<a name='BoSSS_Foundation_SpatialOperator__EquationComponents_this_string__EqnName'></a>
`EqnName` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
a variable in the codomain ([CodomainVar](SpatialOperator_CodomainVar.md 'BoSSS.Foundation.SpatialOperator.CodomainVar'))  
  
#### Property Value
[System.Collections.Generic.ICollection&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.ICollection-1 'System.Collections.Generic.ICollection`1')[IEquationComponent](IEquationComponent.md 'BoSSS.Foundation.IEquationComponent')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.ICollection-1 'System.Collections.Generic.ICollection`1')

Implements [this[string]](IEquationComponents_Item_9iMxQVnnmfYSGcHL8AesyA.md 'BoSSS.Foundation.IEquationComponents.this[string]')  
