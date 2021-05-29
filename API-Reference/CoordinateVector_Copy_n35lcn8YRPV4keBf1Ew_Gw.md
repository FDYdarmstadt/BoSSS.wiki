#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[CoordinateVector](CoordinateVector.md 'BoSSS.Foundation.CoordinateVector')
## CoordinateVector.Copy&lt;T&gt;(T, int, bool) Method
implementation of the [CopyTo(double[], int)](CoordinateVector_CopyTo_pltPI0QwFSjClZbFZdQiHg.md 'BoSSS.Foundation.CoordinateVector.CopyTo(double[], int)') and [CopyFrom&lt;T&gt;(T, int)](CoordinateVector_CopyFrom_eRn2agvjucsEt5GztbYtKg.md 'BoSSS.Foundation.CoordinateVector.CopyFrom&lt;T&gt;(T, int)')  
function  
```csharp
private void Copy<T>(T array, int arrayIndex, bool direction)
    where T : System.Collections.Generic.IList<double>;
```
#### Type parameters
<a name='BoSSS_Foundation_CoordinateVector_Copy_T_(T_int_bool)_T'></a>
`T`  
  
#### Parameters
<a name='BoSSS_Foundation_CoordinateVector_Copy_T_(T_int_bool)_array'></a>
`array` [T](CoordinateVector_Copy_n35lcn8YRPV4keBf1Ew_Gw.md#BoSSS_Foundation_CoordinateVector_Copy_T_(T_int_bool)_T 'BoSSS.Foundation.CoordinateVector.Copy&lt;T&gt;(T, int, bool).T')  
  
<a name='BoSSS_Foundation_CoordinateVector_Copy_T_(T_int_bool)_arrayIndex'></a>
`arrayIndex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_CoordinateVector_Copy_T_(T_int_bool)_direction'></a>
`direction` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true: [CopyTo(double[], int)](CoordinateVector_CopyTo_pltPI0QwFSjClZbFZdQiHg.md 'BoSSS.Foundation.CoordinateVector.CopyTo(double[], int)')-mode; false: [CopyFrom&lt;T&gt;(T, int)](CoordinateVector_CopyFrom_eRn2agvjucsEt5GztbYtKg.md 'BoSSS.Foundation.CoordinateVector.CopyFrom&lt;T&gt;(T, int)')-mode;  
  
