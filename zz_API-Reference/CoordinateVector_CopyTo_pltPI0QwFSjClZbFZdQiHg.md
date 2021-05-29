#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[CoordinateVector](CoordinateVector.md 'BoSSS.Foundation.CoordinateVector')
## CoordinateVector.CopyTo(double[], int) Method
Copies the content of the [DGField](DGField.md 'BoSSS.Foundation.DGField')'s in this mapping ([Fields](CoordinateMapping_Fields.md 'BoSSS.Foundation.CoordinateMapping.Fields'))  
to a continuous region of memory;  
External cells are also copied, but no network update occurs.  
```csharp
public void CopyTo(double[] array, int arrayIndex);
```
#### Parameters
<a name='BoSSS_Foundation_CoordinateVector_CopyTo(double___int)_array'></a>
`array` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
the destination array
  
<a name='BoSSS_Foundation_CoordinateVector_CopyTo(double___int)_arrayIndex'></a>
`arrayIndex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
offset index into the destination array
  
