#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[TimestepInfo](TimestepInfo.md 'BoSSS.Foundation.IO.TimestepInfo')
## TimestepInfo.CopyFor(IDatabaseInfo) Method
Copies this ITimestepInfo object for storage in a different database.  
```csharp
public BoSSS.Foundation.IO.ITimestepInfo CopyFor(BoSSS.Foundation.IO.IDatabaseInfo targetDatabase);
```
#### Parameters
<a name='BoSSS_Foundation_IO_TimestepInfo_CopyFor(BoSSS_Foundation_IO_IDatabaseInfo)_targetDatabase'></a>
`targetDatabase` [IDatabaseInfo](IDatabaseInfo.md 'BoSSS.Foundation.IO.IDatabaseInfo')  
The target database
  
#### Returns
[ITimestepInfo](ITimestepInfo.md 'BoSSS.Foundation.IO.ITimestepInfo')  
A copy of this ITimestepInfo object with all the same  
information, except for the database field, which will be the one of the   
target database  

Implements [CopyFor(IDatabaseInfo)](IDatabaseEntityInfo_T__CopyFor_pI+Keheb3odFSHv1wv3aeA.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;.CopyFor(BoSSS.Foundation.IO.IDatabaseInfo)')  
