#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[QuadratureScheme&lt;TQuadRule,TDomain&gt;](QuadratureScheme_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;')
## QuadratureScheme&lt;TQuadRule,TDomain&gt;.QuadratureScheme(bool, TDomain) Constructor
Creates a scheme with a given background domain.  
```csharp
public QuadratureScheme(bool UseDefaultFactories, TDomain domain=null);
```
#### Parameters
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_TQuadRule_TDomain__QuadratureScheme(bool_TDomain)_UseDefaultFactories'></a>
`UseDefaultFactories` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
if true, quadrature rule factories for default (Gaussian) rules will be added for the domain [domain](QuadratureScheme_TQuadRule_TDomain___ctor_F7I7l1N1c28+8SibvGV47w.md#BoSSS_Foundation_Quadrature_QuadratureScheme_TQuadRule_TDomain__QuadratureScheme(bool_TDomain)_domain 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.QuadratureScheme(bool, TDomain).domain');  
if false, the user must add factories for all items in the domain.  
  
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_TQuadRule_TDomain__QuadratureScheme(bool_TDomain)_domain'></a>
`domain` [TDomain](QuadratureScheme_TQuadRule_TDomain_.md#BoSSS_Foundation_Quadrature_QuadratureScheme_TQuadRule_TDomain__TDomain 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.TDomain')  
Optional: A background domain (see  
[Domain](IQuadratureScheme_TQuadRule_TDomain__Domain.md 'BoSSS.Foundation.Quadrature.IQuadratureScheme&lt;TQuadRule,TDomain&gt;.Domain')). If null, the domain  
created by [GetDefaultDomain(IGridData)](QuadratureScheme_TQuadRule_TDomain__GetDefaultDomain_SxiySRl7UP5UiBvJZFvvtA.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.GetDefaultDomain(BoSSS.Foundation.Grid.IGridData)') will be used.  
  
