#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[Utils](Utils.md 'BoSSS.Foundation.IO.Utils')
## Utils.GetTimestepFileWriteTime(ITimestepInfo) Method
Retrieves the write time of a physical file associated with an  
ITimestepInfo object.  
```csharp
public static System.DateTime GetTimestepFileWriteTime(BoSSS.Foundation.IO.ITimestepInfo timestep);
```
#### Parameters
<a name='BoSSS_Foundation_IO_Utils_GetTimestepFileWriteTime(BoSSS_Foundation_IO_ITimestepInfo)_timestep'></a>
`timestep` [ITimestepInfo](ITimestepInfo.md 'BoSSS.Foundation.IO.ITimestepInfo')  
The timestep in question.
  
#### Returns
[System.DateTime](https://docs.microsoft.com/en-us/dotnet/api/System.DateTime 'System.DateTime')  
The last time the file has been written to disk.
