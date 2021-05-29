#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[CoordinateVector](CoordinateVector.md 'BoSSS.Foundation.CoordinateVector')
## CoordinateVector.Acc&lt;T&gt;(double, T) Method
accumulates a vector to the coordinates of all fields in this mapping (see [Fields](CoordinateMapping_Fields.md 'BoSSS.Foundation.CoordinateMapping.Fields'));  
```csharp
public void Acc<T>(double alpha, T x)
    where T : System.Collections.Generic.IList<double>;
```
#### Type parameters
<a name='BoSSS_Foundation_CoordinateVector_Acc_T_(double_T)_T'></a>
`T`  
  
#### Parameters
<a name='BoSSS_Foundation_CoordinateVector_Acc_T_(double_T)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
accumulation factor for [x](CoordinateVector_Acc_14Sl4EB0F_uDX6dmZVt+cA.md#BoSSS_Foundation_CoordinateVector_Acc_T_(double_T)_x 'BoSSS.Foundation.CoordinateVector.Acc&lt;T&gt;(double, T).x').  
  
<a name='BoSSS_Foundation_CoordinateVector_Acc_T_(double_T)_x'></a>
`x` [T](CoordinateVector_Acc_14Sl4EB0F_uDX6dmZVt+cA.md#BoSSS_Foundation_CoordinateVector_Acc_T_(double_T)_T 'BoSSS.Foundation.CoordinateVector.Acc&lt;T&gt;(double, T).T')  
Length of [x](CoordinateVector_Acc_14Sl4EB0F_uDX6dmZVt+cA.md#BoSSS_Foundation_CoordinateVector_Acc_T_(double_T)_x 'BoSSS.Foundation.CoordinateVector.Acc&lt;T&gt;(double, T).x') vector must be equal the update length ([Count](CoordinateVector_Count.md 'BoSSS.Foundation.CoordinateVector.Count') or [UnsetteledCoordinateMapping.LocalLength](https://docs.microsoft.com/en-us/dotnet/api/UnsetteledCoordinateMapping.LocalLength 'UnsetteledCoordinateMapping.LocalLength'));  
  
