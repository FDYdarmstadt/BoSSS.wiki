#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[CellBoundaryQuadratureScheme](CellBoundaryQuadratureScheme.md 'BoSSS.Foundation.Quadrature.CellBoundaryQuadratureScheme')
## CellBoundaryQuadratureScheme.CellBoundaryQuadratureScheme(bool, CellMask) Constructor
Constructs an empty quadrature scheme.  
```csharp
public CellBoundaryQuadratureScheme(bool UseDefaultFactories, BoSSS.Foundation.Grid.CellMask domain=null);
```
#### Parameters
<a name='BoSSS_Foundation_Quadrature_CellBoundaryQuadratureScheme_CellBoundaryQuadratureScheme(bool_BoSSS_Foundation_Grid_CellMask)_UseDefaultFactories'></a>
`UseDefaultFactories` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
if true, quadrature rule factories for default (Gaussian) rules will be added for the domain [domain](CellBoundaryQuadratureScheme__ctor_0nsoG1fJwpyl3n4pXskEEA.md#BoSSS_Foundation_Quadrature_CellBoundaryQuadratureScheme_CellBoundaryQuadratureScheme(bool_BoSSS_Foundation_Grid_CellMask)_domain 'BoSSS.Foundation.Quadrature.CellBoundaryQuadratureScheme.CellBoundaryQuadratureScheme(bool, BoSSS.Foundation.Grid.CellMask).domain');  
if false, the user must add factories for all items in the domain.  
  
<a name='BoSSS_Foundation_Quadrature_CellBoundaryQuadratureScheme_CellBoundaryQuadratureScheme(bool_BoSSS_Foundation_Grid_CellMask)_domain'></a>
`domain` [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')  
Background domain.  
  
