#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[CellQuadratureScheme](CellQuadratureScheme.md 'BoSSS.Foundation.Quadrature.CellQuadratureScheme')
## CellQuadratureScheme.CellQuadratureScheme(bool, CellMask) Constructor
Constructs an empty quadrature scheme.  
```csharp
public CellQuadratureScheme(bool UseDefaultFactories=true, BoSSS.Foundation.Grid.CellMask domain=null);
```
#### Parameters
<a name='BoSSS_Foundation_Quadrature_CellQuadratureScheme_CellQuadratureScheme(bool_BoSSS_Foundation_Grid_CellMask)_UseDefaultFactories'></a>
`UseDefaultFactories` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
if true, quadrature rule factories for default (Gaussian) rules will be added for the domain [domain](CellQuadratureScheme__ctor_EeMKKHQPyNpXr+SYw01BrA.md#BoSSS_Foundation_Quadrature_CellQuadratureScheme_CellQuadratureScheme(bool_BoSSS_Foundation_Grid_CellMask)_domain 'BoSSS.Foundation.Quadrature.CellQuadratureScheme.CellQuadratureScheme(bool, BoSSS.Foundation.Grid.CellMask).domain');  
if false, the user must add factories for all items in the domain.  
  
<a name='BoSSS_Foundation_Quadrature_CellQuadratureScheme_CellQuadratureScheme(bool_BoSSS_Foundation_Grid_CellMask)_domain'></a>
`domain` [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')  
Background domain.  
  
