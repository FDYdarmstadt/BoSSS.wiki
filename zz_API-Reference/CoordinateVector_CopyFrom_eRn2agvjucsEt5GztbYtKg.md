#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[CoordinateVector](CoordinateVector.md 'BoSSS.Foundation.CoordinateVector')
## CoordinateVector.CopyFrom&lt;T&gt;(T, int) Method
Copies the content of the vector [array](CoordinateVector_CopyFrom_eRn2agvjucsEt5GztbYtKg.md#BoSSS_Foundation_CoordinateVector_CopyFrom_T_(T_int)_array 'BoSSS.Foundation.CoordinateVector.CopyFrom&lt;T&gt;(T, int).array') into the   
[DGField](DGField.md 'BoSSS.Foundation.DGField')'s in this mapping ([Fields](CoordinateMapping_Fields.md 'BoSSS.Foundation.CoordinateMapping.Fields'));  
External cells are also copied, but no network update occurs.  
```csharp
public void CopyFrom<T>(T array, int arrayIndex)
    where T : System.Collections.Generic.IList<double>;
```
#### Type parameters
<a name='BoSSS_Foundation_CoordinateVector_CopyFrom_T_(T_int)_T'></a>
`T`  
  
#### Parameters
<a name='BoSSS_Foundation_CoordinateVector_CopyFrom_T_(T_int)_array'></a>
`array` [T](CoordinateVector_CopyFrom_eRn2agvjucsEt5GztbYtKg.md#BoSSS_Foundation_CoordinateVector_CopyFrom_T_(T_int)_T 'BoSSS.Foundation.CoordinateVector.CopyFrom&lt;T&gt;(T, int).T')  
  
<a name='BoSSS_Foundation_CoordinateVector_CopyFrom_T_(T_int)_arrayIndex'></a>
`arrayIndex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
