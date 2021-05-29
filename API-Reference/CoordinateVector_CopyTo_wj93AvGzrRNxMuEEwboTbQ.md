#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[CoordinateVector](CoordinateVector.md 'BoSSS.Foundation.CoordinateVector')
## CoordinateVector.CopyTo&lt;T&gt;(T, int) Method
Copies the content of the [DGField](DGField.md 'BoSSS.Foundation.DGField')'s in this mapping ([Fields](CoordinateMapping_Fields.md 'BoSSS.Foundation.CoordinateMapping.Fields'))  
to a continuous region of memory;  
External cells are also copied, but no network update occurs.  
```csharp
public void CopyTo<T>(T array, int arrayIndex)
    where T : System.Collections.Generic.IList<double>;
```
#### Type parameters
<a name='BoSSS_Foundation_CoordinateVector_CopyTo_T_(T_int)_T'></a>
`T`  
  
#### Parameters
<a name='BoSSS_Foundation_CoordinateVector_CopyTo_T_(T_int)_array'></a>
`array` [T](CoordinateVector_CopyTo_wj93AvGzrRNxMuEEwboTbQ.md#BoSSS_Foundation_CoordinateVector_CopyTo_T_(T_int)_T 'BoSSS.Foundation.CoordinateVector.CopyTo&lt;T&gt;(T, int).T')  
the destination array
  
<a name='BoSSS_Foundation_CoordinateVector_CopyTo_T_(T_int)_arrayIndex'></a>
`arrayIndex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
offset index into the destination array
  
