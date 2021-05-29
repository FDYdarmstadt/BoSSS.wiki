#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements').[RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement')
## RefElement.GetQuadratureRule(int) Method
provides a quadrature rule of desired or higher order;  
```csharp
public virtual BoSSS.Foundation.Quadrature.QuadRule GetQuadratureRule(int DesiredOrder);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_GetQuadratureRule(int)_DesiredOrder'></a>
`DesiredOrder` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The desired polynomial degree that should integrated exactly  
by the given quadrature rule;  
highest valid value is provided  
by [HighestKnownOrder](RefElement_HighestKnownOrder.md 'BoSSS.Foundation.Grid.RefElements.RefElement.HighestKnownOrder');  
  
#### Returns
[QuadRule](QuadRule.md 'BoSSS.Foundation.Quadrature.QuadRule')  
the real order of the returned quadrature rule  
[OrderOfPrecision](QuadRule_OrderOfPrecision.md 'BoSSS.Foundation.Quadrature.QuadRule.OrderOfPrecision')  
may be greater or equal to [DesiredOrder](RefElement_GetQuadratureRule_gA9B0KZyg_u7C0UdJs2erw.md#BoSSS_Foundation_Grid_RefElements_RefElement_GetQuadratureRule(int)_DesiredOrder 'BoSSS.Foundation.Grid.RefElements.RefElement.GetQuadratureRule(int).DesiredOrder');  
