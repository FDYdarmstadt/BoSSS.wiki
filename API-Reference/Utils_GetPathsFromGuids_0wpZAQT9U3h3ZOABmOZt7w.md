#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[Utils](Utils.md 'BoSSS.Foundation.IO.Utils')
## Utils.GetPathsFromGuids(IEnumerable&lt;Guid&gt;, string, string) Method
Gathers paths to all files in the specified subdirectory  
whose file names match any Guid out of a given set of Guids.  
```csharp
public static System.Collections.Generic.IEnumerable<string> GetPathsFromGuids(System.Collections.Generic.IEnumerable<System.Guid> uids, string dirPath, string extension="*");
```
#### Parameters
<a name='BoSSS_Foundation_IO_Utils_GetPathsFromGuids(System_Collections_Generic_IEnumerable_System_Guid__string_string)_uids'></a>
`uids` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A collection of file Guids
  
<a name='BoSSS_Foundation_IO_Utils_GetPathsFromGuids(System_Collections_Generic_IEnumerable_System_Guid__string_string)_dirPath'></a>
`dirPath` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The path to the directory containing the files
  
<a name='BoSSS_Foundation_IO_Utils_GetPathsFromGuids(System_Collections_Generic_IEnumerable_System_Guid__string_string)_extension'></a>
`extension` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Optional specification of the file name  
            extension (without the preceding dot)
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A collection of paths to the files associated with the IDs
