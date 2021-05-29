#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[VectorDataSerializer](VectorDataSerializer.md 'BoSSS.Foundation.IO.VectorDataSerializer')
## VectorDataSerializer.DistributedVectorHeader Class
header file for distributed stored vectors  
```csharp
public class VectorDataSerializer.DistributedVectorHeader
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; DistributedVectorHeader  

| Fields | |
| :--- | :--- |
| [m_Guid](VectorDataSerializer_DistributedVectorHeader_m_Guid.md 'BoSSS.Foundation.IO.VectorDataSerializer.DistributedVectorHeader.m_Guid') | GUID to identify the vector in the storage system.<br/> |
| [Partitioning](VectorDataSerializer_DistributedVectorHeader_Partitioning.md 'BoSSS.Foundation.IO.VectorDataSerializer.DistributedVectorHeader.Partitioning') | partition of the vector;<br/>the i-th entry is the first index of the vector that is stored in the i-th part.<br/>the length of this array is equal to the number of parts plus 1, the last entry<br/>is the total length of the vector.<br/> |
| [UseGzip](VectorDataSerializer_DistributedVectorHeader_UseGzip.md 'BoSSS.Foundation.IO.VectorDataSerializer.DistributedVectorHeader.UseGzip') | A hack, which indicates that we are using the most modern version.<br/> |
