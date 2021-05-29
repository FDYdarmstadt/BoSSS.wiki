#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[VectorDataSerializer](VectorDataSerializer.md 'BoSSS.Foundation.IO.VectorDataSerializer').[DistributedVectorHeader](VectorDataSerializer_DistributedVectorHeader.md 'BoSSS.Foundation.IO.VectorDataSerializer.DistributedVectorHeader')
## VectorDataSerializer.DistributedVectorHeader.Partitioning Field
partition of the vector;  
the i-th entry is the first index of the vector that is stored in the i-th part.  
the length of this array is equal to the number of parts plus 1, the last entry  
is the total length of the vector.  
```csharp
public long[] Partitioning;
```
#### Field Value
[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
