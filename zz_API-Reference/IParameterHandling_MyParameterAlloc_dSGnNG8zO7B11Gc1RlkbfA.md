#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[IParameterHandling](IParameterHandling.md 'BoSSS.Foundation.IParameterHandling')
## IParameterHandling.MyParameterAlloc(DGField[]) Method
Factory for the allocation of storage for storing the parameters for this component  
(alternatively, [ParameterFactories](ISpatialOperator_ParameterFactories.md 'BoSSS.Foundation.ISpatialOperator.ParameterFactories') can be used.)  
```csharp
BoSSS.Foundation.DGField[] MyParameterAlloc(BoSSS.Foundation.DGField[] Arguments);
```
#### Parameters
<a name='BoSSS_Foundation_IParameterHandling_MyParameterAlloc(BoSSS_Foundation_DGField__)_Arguments'></a>
`Arguments` [DGField](DGField.md 'BoSSS.Foundation.DGField')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
input, the currently used DG fields to store approximate solution.  
(required if e.g. the DG degree of the parameters somehow should depend on the DG degree of the arguments/domain variables).  
sequence correlates with [ArgumentOrdering](IEquationComponent_ArgumentOrdering.md 'BoSSS.Foundation.IEquationComponent.ArgumentOrdering').  
  
#### Returns
[DGField](DGField.md 'BoSSS.Foundation.DGField')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
