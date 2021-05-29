#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[SessionInfo](SessionInfo.md 'BoSSS.Foundation.IO.SessionInfo')
## SessionInfo.CopyFor(IDatabaseInfo) Method
Copies this IDatabaseObjectInfo object for storage in a different database.  
```csharp
public BoSSS.Foundation.IO.ISessionInfo CopyFor(BoSSS.Foundation.IO.IDatabaseInfo targetDatabase);
```
#### Parameters
<a name='BoSSS_Foundation_IO_SessionInfo_CopyFor(BoSSS_Foundation_IO_IDatabaseInfo)_targetDatabase'></a>
`targetDatabase` [IDatabaseInfo](IDatabaseInfo.md 'BoSSS.Foundation.IO.IDatabaseInfo')  
The target database
  
#### Returns
[ISessionInfo](ISessionInfo.md 'BoSSS.Foundation.IO.ISessionInfo')  
A copy of this IDatabaseObjectInfo object with all the same  
information, except for the database field, which will be the one of the   
target database  

Implements [CopyFor(IDatabaseInfo)](IDatabaseEntityInfo_T__CopyFor_pI+Keheb3odFSHv1wv3aeA.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;.CopyFor(BoSSS.Foundation.IO.IDatabaseInfo)')  
