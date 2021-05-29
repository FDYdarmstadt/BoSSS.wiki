#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[StandardFsDriver](StandardFsDriver.md 'BoSSS.Foundation.IO.StandardFsDriver')
## StandardFsDriver.OpenFileExclusiveBlocking(bool, string, bool) Method
This is intended for files which store objects:   
Opens some file in the database **exclusively**, i.e. if it is opened for writing ([create](StandardFsDriver_OpenFileExclusiveBlocking_jKb2zt1klED8Fq5dz4tCtQ.md#BoSSS_Foundation_IO_StandardFsDriver_OpenFileExclusiveBlocking(bool_string_bool)_create 'BoSSS.Foundation.IO.StandardFsDriver.OpenFileExclusiveBlocking(bool, string, bool).create') == true)  
this method will block on any other process   
for write **and read** operations until the file   
is released by the first process.  
Simultaneous reading should be allowed, however.  
```csharp
private System.IO.Stream OpenFileExclusiveBlocking(bool create, string RelPath, bool ForceOverride);
```
#### Parameters
<a name='BoSSS_Foundation_IO_StandardFsDriver_OpenFileExclusiveBlocking(bool_string_bool)_create'></a>
`create` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
- true: creates a new file for writing;  
- false: open a file for reading;  
  
<a name='BoSSS_Foundation_IO_StandardFsDriver_OpenFileExclusiveBlocking(bool_string_bool)_RelPath'></a>
`RelPath` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
relative path within the base paths.  
  
<a name='BoSSS_Foundation_IO_StandardFsDriver_OpenFileExclusiveBlocking(bool_string_bool)_ForceOverride'></a>
`ForceOverride` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
when opening a stream for writing ([create](StandardFsDriver_OpenFileExclusiveBlocking_jKb2zt1klED8Fq5dz4tCtQ.md#BoSSS_Foundation_IO_StandardFsDriver_OpenFileExclusiveBlocking(bool_string_bool)_create 'BoSSS.Foundation.IO.StandardFsDriver.OpenFileExclusiveBlocking(bool, string, bool).create')=true), this argument  
toggles how existing files should be treated:  
- false: an exception is thrown if the file already exists;  
- true: an existing file would be overwritten  
  
#### Returns
[System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream')  
a file stream  
