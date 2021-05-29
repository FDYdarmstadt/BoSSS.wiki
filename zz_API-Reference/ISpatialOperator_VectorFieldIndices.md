#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[ISpatialOperator](ISpatialOperator.md 'BoSSS.Foundation.ISpatialOperator')
## ISpatialOperator.VectorFieldIndices Property
Identifies those domain variables which form vector fields:  
E.g. if the [DomainVar](ISpatialOperator_DomainVar.md 'BoSSS.Foundation.ISpatialOperator.DomainVar') list is `{ VelX, VelY, Pressure, TX, TY }` it will return ` { { 0, 1 } , { 4, 5} }`.  
```csharp
System.Collections.Generic.IEnumerable<int[]> VectorFieldIndices { get; }
```
#### Property Value
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')
