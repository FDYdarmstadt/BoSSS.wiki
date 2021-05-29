#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator')
## SpatialOperator.ReqNonlinEdgeQuad_PerCodomainVar(string) Method
returns true, if any of the equation components associated with   
variable [CodomVar](SpatialOperator_ReqNonlinEdgeQuad_PerCodomainVar_dxseN0bkxtYsYEWftkFgjA.md#BoSSS_Foundation_SpatialOperator_ReqNonlinEdgeQuad_PerCodomainVar(string)_CodomVar 'BoSSS.Foundation.SpatialOperator.ReqNonlinEdgeQuad_PerCodomainVar(string).CodomVar') contains nonlinear integrands  
on edges (these are objects that implement [INonlinearFlux](INonlinearFlux.md 'BoSSS.Foundation.INonlinearFlux'),  
[INonlinearFluxEx](INonlinearFluxEx.md 'BoSSS.Foundation.INonlinearFluxEx') or [IDualValueFlux](https://docs.microsoft.com/en-us/dotnet/api/IDualValueFlux 'IDualValueFlux'));  
```csharp
private bool ReqNonlinEdgeQuad_PerCodomainVar(string CodomVar);
```
#### Parameters
<a name='BoSSS_Foundation_SpatialOperator_ReqNonlinEdgeQuad_PerCodomainVar(string)_CodomVar'></a>
`CodomVar` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
identifies the codomain variable name, must be a member of  
[CodomainVar](SpatialOperator_CodomainVar.md 'BoSSS.Foundation.SpatialOperator.CodomainVar');  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
