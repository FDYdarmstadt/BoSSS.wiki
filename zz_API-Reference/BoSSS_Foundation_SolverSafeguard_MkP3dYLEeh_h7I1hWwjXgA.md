#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## SolverSafeguard(DGField[], DGField[]) Delegate
User-defined validation of a solver step, e.g. to prevent the solver to iterate out-of-bounds,   
e.g. to avoid un-physical 'solutions' (e.g. negative density).  
('safeguard' for the solver)  
```csharp
public delegate void SolverSafeguard(BoSSS.Foundation.DGField[] OldSolution, BoSSS.Foundation.DGField[] NewSolution);
```
#### Parameters
<a name='BoSSS_Foundation_SolverSafeguard(BoSSS_Foundation_DGField___BoSSS_Foundation_DGField__)_OldSolution'></a>
`OldSolution` [DGField](DGField.md 'BoSSS.Foundation.DGField')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
- on input, the old solution (approximation)   
  
<a name='BoSSS_Foundation_SolverSafeguard(BoSSS_Foundation_DGField___BoSSS_Foundation_DGField__)_NewSolution'></a>
`NewSolution` [DGField](DGField.md 'BoSSS.Foundation.DGField')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
- on input: new solution (approximation) proposed by the solver  
- on exit: optionally, solution (approximation) modified by the user  
  
