#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[IParameterHandling](IParameterHandling.md 'BoSSS.Foundation.IParameterHandling')
## IParameterHandling.MyParameterUpdate(DGField[], DGField[]) Method
Update of parameter fields used by this operator;  
(alternatively, [ParameterUpdates](ISpatialOperator_ParameterUpdates.md 'BoSSS.Foundation.ISpatialOperator.ParameterUpdates') can be used.)   
```csharp
void MyParameterUpdate(BoSSS.Foundation.DGField[] Arguments, BoSSS.Foundation.DGField[] Parameters);
```
#### Parameters
<a name='BoSSS_Foundation_IParameterHandling_MyParameterUpdate(BoSSS_Foundation_DGField___BoSSS_Foundation_DGField__)_Arguments'></a>
`Arguments` [DGField](DGField.md 'BoSSS.Foundation.DGField')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
input, the current state of the approximate solution at which the operator should be evaluated or linearized.  
sequence correlates with [ArgumentOrdering](IEquationComponent_ArgumentOrdering.md 'BoSSS.Foundation.IEquationComponent.ArgumentOrdering').  
  
<a name='BoSSS_Foundation_IParameterHandling_MyParameterUpdate(BoSSS_Foundation_DGField___BoSSS_Foundation_DGField__)_Parameters'></a>
`Parameters` [DGField](DGField.md 'BoSSS.Foundation.DGField')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
output, sequence correlates with [ParameterOrdering](IEquationComponent_ParameterOrdering.md 'BoSSS.Foundation.IEquationComponent.ParameterOrdering').  
  
