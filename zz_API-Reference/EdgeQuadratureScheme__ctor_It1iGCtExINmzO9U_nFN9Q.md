#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[EdgeQuadratureScheme](EdgeQuadratureScheme.md 'BoSSS.Foundation.Quadrature.EdgeQuadratureScheme')
## EdgeQuadratureScheme.EdgeQuadratureScheme(bool, EdgeMask) Constructor
Constructs an empty quadrature scheme.  
```csharp
public EdgeQuadratureScheme(bool UseDefaultFactories=true, BoSSS.Foundation.Grid.EdgeMask domain=null);
```
#### Parameters
<a name='BoSSS_Foundation_Quadrature_EdgeQuadratureScheme_EdgeQuadratureScheme(bool_BoSSS_Foundation_Grid_EdgeMask)_UseDefaultFactories'></a>
`UseDefaultFactories` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
if true, quadrature rule factories for default (Gaussian) rules will be added for the domain [domain](EdgeQuadratureScheme__ctor_It1iGCtExINmzO9U_nFN9Q.md#BoSSS_Foundation_Quadrature_EdgeQuadratureScheme_EdgeQuadratureScheme(bool_BoSSS_Foundation_Grid_EdgeMask)_domain 'BoSSS.Foundation.Quadrature.EdgeQuadratureScheme.EdgeQuadratureScheme(bool, BoSSS.Foundation.Grid.EdgeMask).domain');  
if false, the user must add factories for all items in the domain.  
  
<a name='BoSSS_Foundation_Quadrature_EdgeQuadratureScheme_EdgeQuadratureScheme(bool_BoSSS_Foundation_Grid_EdgeMask)_domain'></a>
`domain` [EdgeMask](EdgeMask.md 'BoSSS.Foundation.Grid.EdgeMask')  
Background domain.  
  
