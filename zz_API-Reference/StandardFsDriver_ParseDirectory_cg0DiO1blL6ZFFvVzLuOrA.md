#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[StandardFsDriver](StandardFsDriver.md 'BoSSS.Foundation.IO.StandardFsDriver')
## StandardFsDriver.ParseDirectory(string, string, bool) Method
Gathers the [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')s from the names of the files and   
subdirectories in the specified [subdir](StandardFsDriver_ParseDirectory_cg0DiO1blL6ZFFvVzLuOrA.md#BoSSS_Foundation_IO_StandardFsDriver_ParseDirectory(string_string_bool)_subdir 'BoSSS.Foundation.IO.StandardFsDriver.ParseDirectory(string, string, bool).subdir').  
```csharp
private System.Collections.Generic.IEnumerable<System.Guid> ParseDirectory(string subdir, string searchpattern, bool searchDirs=false);
```
#### Parameters
<a name='BoSSS_Foundation_IO_StandardFsDriver_ParseDirectory(string_string_bool)_subdir'></a>
`subdir` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The directory to search, relative from the root path of the database.  
  
<a name='BoSSS_Foundation_IO_StandardFsDriver_ParseDirectory(string_string_bool)_searchpattern'></a>
`searchpattern` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
A filter to search for certain files or directories.  
  
<a name='BoSSS_Foundation_IO_StandardFsDriver_ParseDirectory(string_string_bool)_searchDirs'></a>
`searchDirs` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
false, to parse file names into GUIDs;  
true, to parse subdirectory names.  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A list of unique identifiers from the file or directory names.  
