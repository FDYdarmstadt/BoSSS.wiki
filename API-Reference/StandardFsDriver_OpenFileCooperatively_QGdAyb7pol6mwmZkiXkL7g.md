#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[StandardFsDriver](StandardFsDriver.md 'BoSSS.Foundation.IO.StandardFsDriver')
## StandardFsDriver.OpenFileCooperatively(bool, string, bool) Method
This is intended for files which store log-files:   
Opens some file in the database **cooperatively**, i.e. if it is opened for writing ([create](StandardFsDriver_OpenFileCooperatively_QGdAyb7pol6mwmZkiXkL7g.md#BoSSS_Foundation_IO_StandardFsDriver_OpenFileCooperatively(bool_string_bool)_create 'BoSSS.Foundation.IO.StandardFsDriver.OpenFileCooperatively(bool, string, bool).create') == true)  
this method will allow reading by any other process.  
Simultaneous writing, however, should yield to an exception.  
```csharp
private System.IO.Stream OpenFileCooperatively(bool create, string RelPath, bool ForceOverride);
```
#### Parameters
<a name='BoSSS_Foundation_IO_StandardFsDriver_OpenFileCooperatively(bool_string_bool)_create'></a>
`create` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
- true: creates a new file for writing;  
- false: open a file for reading;  
  
<a name='BoSSS_Foundation_IO_StandardFsDriver_OpenFileCooperatively(bool_string_bool)_RelPath'></a>
`RelPath` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
relative path within the base paths.  
  
<a name='BoSSS_Foundation_IO_StandardFsDriver_OpenFileCooperatively(bool_string_bool)_ForceOverride'></a>
`ForceOverride` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
when opening a stream for writing ([create](StandardFsDriver_OpenFileCooperatively_QGdAyb7pol6mwmZkiXkL7g.md#BoSSS_Foundation_IO_StandardFsDriver_OpenFileCooperatively(bool_string_bool)_create 'BoSSS.Foundation.IO.StandardFsDriver.OpenFileCooperatively(bool, string, bool).create')=true), this argument  
toggles how existing files should be treated:  
- false: an exception is thrown if the file already exists;  
- true: an existing file would be overwritten  
  
#### Returns
[System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream')  
a file stream  
