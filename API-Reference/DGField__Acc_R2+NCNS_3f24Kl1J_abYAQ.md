#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField._Acc&lt;T&gt;(double, T, int, int, bool) Method
adds a vector to the coordinates vector of this field;  
Extended Options version;  
```csharp
internal void _Acc<T>(double alpha, T x, int xSkip, int xStride, bool OnlyLocalUpdated)
    where T : System.Collections.Generic.IList<double>;
```
#### Type parameters
<a name='BoSSS_Foundation_DGField__Acc_T_(double_T_int_int_bool)_T'></a>
`T`  
  
#### Parameters
<a name='BoSSS_Foundation_DGField__Acc_T_(double_T_int_int_bool)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
scaling of [x](DGField__Acc_R2+NCNS_3f24Kl1J_abYAQ.md#BoSSS_Foundation_DGField__Acc_T_(double_T_int_int_bool)_x 'BoSSS.Foundation.DGField._Acc&lt;T&gt;(double, T, int, int, bool).x')
  
<a name='BoSSS_Foundation_DGField__Acc_T_(double_T_int_int_bool)_x'></a>
`x` [T](DGField__Acc_R2+NCNS_3f24Kl1J_abYAQ.md#BoSSS_Foundation_DGField__Acc_T_(double_T_int_int_bool)_T 'BoSSS.Foundation.DGField._Acc&lt;T&gt;(double, T, int, int, bool).T')  
vector which is added to the coordinates of this field.  
  
<a name='BoSSS_Foundation_DGField__Acc_T_(double_T_int_int_bool)_xSkip'></a>
`xSkip` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Skip (offset) into vector [x](DGField__Acc_R2+NCNS_3f24Kl1J_abYAQ.md#BoSSS_Foundation_DGField__Acc_T_(double_T_int_int_bool)_x 'BoSSS.Foundation.DGField._Acc&lt;T&gt;(double, T, int, int, bool).x');  
  
<a name='BoSSS_Foundation_DGField__Acc_T_(double_T_int_int_bool)_xStride'></a>
`xStride` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Stride of vector [x](DGField__Acc_R2+NCNS_3f24Kl1J_abYAQ.md#BoSSS_Foundation_DGField__Acc_T_(double_T_int_int_bool)_x 'BoSSS.Foundation.DGField._Acc&lt;T&gt;(double, T, int, int, bool).x');  
  
<a name='BoSSS_Foundation_DGField__Acc_T_(double_T_int_int_bool)_OnlyLocalUpdated'></a>
`OnlyLocalUpdated` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
if true, only coordinates of locally updated cells are changed; if  
false, also external cells are affected.  
  
