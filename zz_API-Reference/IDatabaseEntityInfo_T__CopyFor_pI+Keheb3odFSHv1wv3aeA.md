#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[IDatabaseEntityInfo&lt;T&gt;](IDatabaseEntityInfo_T_.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;')
## IDatabaseEntityInfo&lt;T&gt;.CopyFor(IDatabaseInfo) Method
Copies this IDatabaseObjectInfo object for storage in a different  
database.  
```csharp
T CopyFor(BoSSS.Foundation.IO.IDatabaseInfo targetDatabase);
```
#### Parameters
<a name='BoSSS_Foundation_IO_IDatabaseEntityInfo_T__CopyFor(BoSSS_Foundation_IO_IDatabaseInfo)_targetDatabase'></a>
`targetDatabase` [IDatabaseInfo](IDatabaseInfo.md 'BoSSS.Foundation.IO.IDatabaseInfo')  
The target database
  
#### Returns
[T](IDatabaseEntityInfo_T_.md#BoSSS_Foundation_IO_IDatabaseEntityInfo_T__T 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;.T')  
A copy of this IDatabaseObjectInfo object with all the same  
information, except for the database field, which will be the one of  
the target database  
