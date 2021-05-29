#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[Utils](Utils.md 'BoSSS.Foundation.IO.Utils')
## Utils.GetGridFileWriteTime(IGridInfo) Method
Retrieves the write time of a physical file associated with an  
IGridInfo object.  
```csharp
public static System.DateTime GetGridFileWriteTime(BoSSS.Foundation.IO.IGridInfo grid);
```
#### Parameters
<a name='BoSSS_Foundation_IO_Utils_GetGridFileWriteTime(BoSSS_Foundation_IO_IGridInfo)_grid'></a>
`grid` [IGridInfo](IGridInfo.md 'BoSSS.Foundation.IO.IGridInfo')  
The grid in question.
  
#### Returns
[System.DateTime](https://docs.microsoft.com/en-us/dotnet/api/System.DateTime 'System.DateTime')  
The last time the file has been written to disk.
