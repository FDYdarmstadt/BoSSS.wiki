#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO')
## VectorDataSerializer Class
```csharp
internal class VectorDataSerializer : BoSSS.Foundation.IO.MPIProcess
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MPIProcess](MPIProcess.md 'BoSSS.Foundation.IO.MPIProcess') &#129106; VectorDataSerializer  

| Methods | |
| :--- | :--- |
| [GetItemSize&lt;T&gt;(IList&lt;T&gt;)](VectorDataSerializer_GetItemSize_HU9lfBKAXQ92XrbLfwrUdw.md 'BoSSS.Foundation.IO.VectorDataSerializer.GetItemSize&lt;T&gt;(System.Collections.Generic.IList&lt;T&gt;)') | Determines the average size after serialization, in bytes, of items stores in a vector;<br/> |
| [LoadVector&lt;T&gt;(Guid, Partitioning)](VectorDataSerializer_LoadVector_R7uYts1kULZ5by4_nNa1pQ.md 'BoSSS.Foundation.IO.VectorDataSerializer.LoadVector&lt;T&gt;(System.Guid, ilPSP.Partitioning)') | Loads a vector from the database<br/> |
| [RepartitionVector&lt;T&gt;(IList&lt;T&gt;)](VectorDataSerializer_RepartitionVector_Gb2L+tXNlcm8vcAPzTZ_ZQ.md 'BoSSS.Foundation.IO.VectorDataSerializer.RepartitionVector&lt;T&gt;(System.Collections.Generic.IList&lt;T&gt;)') | It was noticed that the BSON-de-serializer used in this project crashes for objects<br/>which are, after serialization, larger than about 100 megabyte;<br/>therefore, such vectors will be split up further before saving.<br/> |
| [SaveVector&lt;T&gt;(IList&lt;T&gt;, Guid)](VectorDataSerializer_SaveVector_FXg2+PpC60nmL2Lh33781g.md 'BoSSS.Foundation.IO.VectorDataSerializer.SaveVector&lt;T&gt;(System.Collections.Generic.IList&lt;T&gt;, System.Guid)') | saves a vector to the database, under a specified Guid<br/> |
| [SaveVector&lt;T&gt;(IList&lt;T&gt;)](VectorDataSerializer_SaveVector__H6h+ZOdLwM35c6aYZZ4tg.md 'BoSSS.Foundation.IO.VectorDataSerializer.SaveVector&lt;T&gt;(System.Collections.Generic.IList&lt;T&gt;)') | Saves a vector to the database, allocating a GUID automatically.<br/> |
