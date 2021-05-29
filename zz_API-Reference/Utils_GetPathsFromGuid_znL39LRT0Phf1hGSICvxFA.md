#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[Utils](Utils.md 'BoSSS.Foundation.IO.Utils')
## Utils.GetPathsFromGuid(Guid, string, string) Method
Retrieves the paths to the files in the specified subdirectory  
whose file names match a given Guid.  
```csharp
public static System.Collections.Generic.IEnumerable<string> GetPathsFromGuid(System.Guid uid, string dirPath, string extension="*");
```
#### Parameters
<a name='BoSSS_Foundation_IO_Utils_GetPathsFromGuid(System_Guid_string_string)_uid'></a>
`uid` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
A file Guid
  
<a name='BoSSS_Foundation_IO_Utils_GetPathsFromGuid(System_Guid_string_string)_dirPath'></a>
`dirPath` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The path to the directory containing the file
  
<a name='BoSSS_Foundation_IO_Utils_GetPathsFromGuid(System_Guid_string_string)_extension'></a>
`extension` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Optional specification of the file name   
            extension (without the preceding dot).
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A path to the file associated with the Guid
