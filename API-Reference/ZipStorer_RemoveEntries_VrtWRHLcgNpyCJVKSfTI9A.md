#### [BoSSS.Foundation](index.md 'index')
### [System.IO.Compression](System_IO_Compression.md 'System.IO.Compression').[ZipStorer](ZipStorer.md 'System.IO.Compression.ZipStorer')
## ZipStorer.RemoveEntries(ZipStorer, List&lt;ZipFileEntry&gt;) Method
Removes one of many files in storage. It creates a new Zip file.  
```csharp
public static bool RemoveEntries(ref System.IO.Compression.ZipStorer _zip, System.Collections.Generic.List<System.IO.Compression.ZipStorer.ZipFileEntry> _zfes);
```
#### Parameters
<a name='System_IO_Compression_ZipStorer_RemoveEntries(System_IO_Compression_ZipStorer_System_Collections_Generic_List_System_IO_Compression_ZipStorer_ZipFileEntry_)__zip'></a>
`_zip` [ZipStorer](ZipStorer.md 'System.IO.Compression.ZipStorer')  
Reference to the current Zip object
  
<a name='System_IO_Compression_ZipStorer_RemoveEntries(System_IO_Compression_ZipStorer_System_Collections_Generic_List_System_IO_Compression_ZipStorer_ZipFileEntry_)__zfes'></a>
`_zfes` [System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[ZipFileEntry](ZipStorer_ZipFileEntry.md 'System.IO.Compression.ZipStorer.ZipFileEntry')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
List of Entries to remove from storage
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if success, false if not
### Remarks
This method only works for storage of type FileStream
