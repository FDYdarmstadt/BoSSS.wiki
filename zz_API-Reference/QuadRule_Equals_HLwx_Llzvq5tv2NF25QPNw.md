#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[QuadRule](QuadRule.md 'BoSSS.Foundation.Quadrature.QuadRule')
## QuadRule.Equals(QuadRule) Method
Checks if two quad rules can be considered equal. This is true, if  
they have the same [Weights](QuadRule_Weights.md 'BoSSS.Foundation.Quadrature.QuadRule.Weights') and the same  
[Nodes](QuadRule_Nodes.md 'BoSSS.Foundation.Quadrature.QuadRule.Nodes')
```csharp
public bool Equals(BoSSS.Foundation.Quadrature.QuadRule other);
```
#### Parameters
<a name='BoSSS_Foundation_Quadrature_QuadRule_Equals(BoSSS_Foundation_Quadrature_QuadRule)_other'></a>
`other` [QuadRule](QuadRule.md 'BoSSS.Foundation.Quadrature.QuadRule')  
The quad rule for which equality should be checked  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True, if [Weights](QuadRule_Weights.md 'BoSSS.Foundation.Quadrature.QuadRule.Weights') and [Nodes](QuadRule_Nodes.md 'BoSSS.Foundation.Quadrature.QuadRule.Nodes') are equal.  
Otherwise, false is returned.  
