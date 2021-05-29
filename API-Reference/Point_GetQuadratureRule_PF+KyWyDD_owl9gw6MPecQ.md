#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements').[Point](Point.md 'BoSSS.Foundation.Grid.RefElements.Point')
## Point.GetQuadratureRule(int) Method
quadrature for a point is trivial - it's just evaluation a the point,  
so there is only one quadrature rule with one node that is valid for any order;  
```csharp
public override BoSSS.Foundation.Quadrature.QuadRule GetQuadratureRule(int DesiredOrder);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_RefElements_Point_GetQuadratureRule(int)_DesiredOrder'></a>
`DesiredOrder` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
any positive integer value;  
  
#### Returns
[QuadRule](QuadRule.md 'BoSSS.Foundation.Quadrature.QuadRule')  
An exact quad. rule for arbitrary functions in zero dimensions !!!  
