#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator')
## SpatialOperator._EquationComponents Class
implementation of [EquationComponents](SpatialOperator_EquationComponents.md 'BoSSS.Foundation.SpatialOperator.EquationComponents');  
```csharp
public class SpatialOperator._EquationComponents :
BoSSS.Foundation.IEquationComponents,
System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, System.Collections.Generic.IEnumerable<BoSSS.Foundation.IEquationComponent>>>,
System.Collections.IEnumerable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; _EquationComponents  

Implements [IEquationComponents](IEquationComponents.md 'BoSSS.Foundation.IEquationComponents'), [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.Collections.Generic.KeyValuePair&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.KeyValuePair-2 'System.Collections.Generic.KeyValuePair`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.KeyValuePair-2 'System.Collections.Generic.KeyValuePair`2')[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[IEquationComponent](IEquationComponent.md 'BoSSS.Foundation.IEquationComponent')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.KeyValuePair-2 'System.Collections.Generic.KeyValuePair`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1'), [System.Collections.IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.IEnumerable 'System.Collections.IEnumerable')  

| Properties | |
| :--- | :--- |
| [this[string]](SpatialOperator__EquationComponents_Item_MSzh82c7wMo87c2TbSKjIQ.md 'BoSSS.Foundation.SpatialOperator._EquationComponents.this[string]') | Returns the collection of equation components for one variable in the codomain;<br/>If the [EqnName](SpatialOperator__EquationComponents_Item_MSzh82c7wMo87c2TbSKjIQ.md#BoSSS_Foundation_SpatialOperator__EquationComponents_this_string__EqnName 'BoSSS.Foundation.SpatialOperator._EquationComponents.this[string].EqnName') is not known, and the operator is not committed yet ([Commit()](SpatialOperator_Commit().md 'BoSSS.Foundation.SpatialOperator.Commit()')) a new <br/>equation/codomain name is appended.<br/> |

| Methods | |
| :--- | :--- |
| [GetEnumerator()](SpatialOperator__EquationComponents_GetEnumerator().md 'BoSSS.Foundation.SpatialOperator._EquationComponents.GetEnumerator()') | Gets the enumerator over the equation components of the owner<br/> |

| Explicit Interface Implementations | |
| :--- | :--- |
| [System.Collections.IEnumerable.GetEnumerator()](SpatialOperator__EquationComponents_System_Collections_IEnumerable_GetEnumerator().md 'BoSSS.Foundation.SpatialOperator._EquationComponents.System.Collections.IEnumerable.GetEnumerator()') | [GetEnumerator()](SpatialOperator__EquationComponents_GetEnumerator().md 'BoSSS.Foundation.SpatialOperator._EquationComponents.GetEnumerator()') |
