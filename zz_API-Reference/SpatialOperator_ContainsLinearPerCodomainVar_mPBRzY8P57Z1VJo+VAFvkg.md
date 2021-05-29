#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator')
## SpatialOperator.ContainsLinearPerCodomainVar(string) Method
returns true, if any of the equation components associated with   
variable [CodomVar](SpatialOperator_ContainsLinearPerCodomainVar_mPBRzY8P57Z1VJo+VAFvkg.md#BoSSS_Foundation_SpatialOperator_ContainsLinearPerCodomainVar(string)_CodomVar 'BoSSS.Foundation.SpatialOperator.ContainsLinearPerCodomainVar(string).CodomVar') is linear  
These components are [EquationComponents](SpatialOperator_EquationComponents.md 'BoSSS.Foundation.SpatialOperator.EquationComponents')[[CodomVar](SpatialOperator_ContainsLinearPerCodomainVar_mPBRzY8P57Z1VJo+VAFvkg.md#BoSSS_Foundation_SpatialOperator_ContainsLinearPerCodomainVar(string)_CodomVar 'BoSSS.Foundation.SpatialOperator.ContainsLinearPerCodomainVar(string).CodomVar')];  
```csharp
public bool ContainsLinearPerCodomainVar(string CodomVar);
```
#### Parameters
<a name='BoSSS_Foundation_SpatialOperator_ContainsLinearPerCodomainVar(string)_CodomVar'></a>
`CodomVar` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
identifies the codomain variable name, must be a member of  
[CodomainVar](SpatialOperator_CodomainVar.md 'BoSSS.Foundation.SpatialOperator.CodomainVar');  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
