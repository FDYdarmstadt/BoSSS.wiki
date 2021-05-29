#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator')
## SpatialOperator.VectorFieldIndices Property
[VectorFieldIndices](ISpatialOperator_VectorFieldIndices.md 'BoSSS.Foundation.ISpatialOperator.VectorFieldIndices')
```csharp
public System.Collections.Generic.IEnumerable<int[]> VectorFieldIndices { get; }
```
#### Property Value
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')

Implements [VectorFieldIndices](ISpatialOperator_VectorFieldIndices.md 'BoSSS.Foundation.ISpatialOperator.VectorFieldIndices')  
### Remarks
Note: two ore more domain variable names of [DomainVar](SpatialOperator_DomainVar.md 'BoSSS.Foundation.SpatialOperator.DomainVar') are considered to be part of a vector field,   
if these names have the same length but differ by **exactly one character**.  
