#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[VectorDataSerializer](VectorDataSerializer.md 'BoSSS.Foundation.IO.VectorDataSerializer')
## VectorDataSerializer.RepartitionVector&lt;T&gt;(IList&lt;T&gt;) Method
It was noticed that the BSON-de-serializer used in this project crashes for objects  
which are, after serialization, larger than about 100 megabyte;  
therefore, such vectors will be split up further before saving.  
```csharp
private System.Collections.Generic.IList<T>[] RepartitionVector<T>(System.Collections.Generic.IList<T> vector);
```
#### Type parameters
<a name='BoSSS_Foundation_IO_VectorDataSerializer_RepartitionVector_T_(System_Collections_Generic_IList_T_)_T'></a>
`T`  
  
#### Parameters
<a name='BoSSS_Foundation_IO_VectorDataSerializer_RepartitionVector_T_(System_Collections_Generic_IList_T_)_vector'></a>
`vector` [System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[T](VectorDataSerializer_RepartitionVector_Gb2L+tXNlcm8vcAPzTZ_ZQ.md#BoSSS_Foundation_IO_VectorDataSerializer_RepartitionVector_T_(System_Collections_Generic_IList_T_)_T 'BoSSS.Foundation.IO.VectorDataSerializer.RepartitionVector&lt;T&gt;(System.Collections.Generic.IList&lt;T&gt;).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')  
  
#### Returns
[System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[T](VectorDataSerializer_RepartitionVector_Gb2L+tXNlcm8vcAPzTZ_ZQ.md#BoSSS_Foundation_IO_VectorDataSerializer_RepartitionVector_T_(System_Collections_Generic_IList_T_)_T 'BoSSS.Foundation.IO.VectorDataSerializer.RepartitionVector&lt;T&gt;(System.Collections.Generic.IList&lt;T&gt;).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
