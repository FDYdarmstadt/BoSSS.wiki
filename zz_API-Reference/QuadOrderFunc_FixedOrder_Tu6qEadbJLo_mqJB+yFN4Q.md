#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[QuadOrderFunc](QuadOrderFunc.md 'BoSSS.Foundation.QuadOrderFunc')
## QuadOrderFunc.FixedOrder(int) Method
A fixed quadrature order, which completely ignored the DG polynomial degrees of any DG field.  
```csharp
public static System.Func<int[],int[],int[],int> FixedOrder(int order);
```
#### Parameters
<a name='BoSSS_Foundation_QuadOrderFunc_FixedOrder(int)_order'></a>
`order` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
fixed quadrature order.
  
#### Returns
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')  
A function which always returns the value [order](QuadOrderFunc_FixedOrder_Tu6qEadbJLo_mqJB+yFN4Q.md#BoSSS_Foundation_QuadOrderFunc_FixedOrder(int)_order 'BoSSS.Foundation.QuadOrderFunc.FixedOrder(int).order').
