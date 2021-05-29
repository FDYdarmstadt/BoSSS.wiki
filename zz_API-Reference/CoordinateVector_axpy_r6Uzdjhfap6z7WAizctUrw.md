#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[CoordinateVector](CoordinateVector.md 'BoSSS.Foundation.CoordinateVector')
## CoordinateVector.axpy&lt;VectorType&gt;(VectorType, double) Method
this = this + [x](CoordinateVector_axpy_r6Uzdjhfap6z7WAizctUrw.md#BoSSS_Foundation_CoordinateVector_axpy_VectorType_(VectorType_double)_x 'BoSSS.Foundation.CoordinateVector.axpy&lt;VectorType&gt;(VectorType, double).x')*[xScale](CoordinateVector_axpy_r6Uzdjhfap6z7WAizctUrw.md#BoSSS_Foundation_CoordinateVector_axpy_VectorType_(VectorType_double)_xScale 'BoSSS.Foundation.CoordinateVector.axpy&lt;VectorType&gt;(VectorType, double).xScale');  
using this function changes the coordinates of the fields in this mapping ([Fields](CoordinateMapping_Fields.md 'BoSSS.Foundation.CoordinateMapping.Fields'));  
Also external cells are affected;  
```csharp
public void axpy<VectorType>(VectorType x, double xScale)
    where VectorType : System.Collections.Generic.IList<double>;
```
#### Type parameters
<a name='BoSSS_Foundation_CoordinateVector_axpy_VectorType_(VectorType_double)_VectorType'></a>
`VectorType`  
  
#### Parameters
<a name='BoSSS_Foundation_CoordinateVector_axpy_VectorType_(VectorType_double)_x'></a>
`x` [VectorType](CoordinateVector_axpy_r6Uzdjhfap6z7WAizctUrw.md#BoSSS_Foundation_CoordinateVector_axpy_VectorType_(VectorType_double)_VectorType 'BoSSS.Foundation.CoordinateVector.axpy&lt;VectorType&gt;(VectorType, double).VectorType')  
  
<a name='BoSSS_Foundation_CoordinateVector_axpy_VectorType_(VectorType_double)_xScale'></a>
`xScale` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
