#### [BoSSS.Foundation](index.md 'index')
### [System.IO.Compression](System_IO_Compression.md 'System.IO.Compression').[ZipStorer](ZipStorer.md 'System.IO.Compression.ZipStorer')
## ZipStorer.ExtractFile(ZipFileEntry, string) Method
Copy the contents of a stored file into a physical file  
```csharp
public bool ExtractFile(System.IO.Compression.ZipStorer.ZipFileEntry _zfe, string _filename);
```
#### Parameters
<a name='System_IO_Compression_ZipStorer_ExtractFile(System_IO_Compression_ZipStorer_ZipFileEntry_string)__zfe'></a>
`_zfe` [ZipFileEntry](ZipStorer_ZipFileEntry.md 'System.IO.Compression.ZipStorer.ZipFileEntry')  
Entry information of file to extract
  
<a name='System_IO_Compression_ZipStorer_ExtractFile(System_IO_Compression_ZipStorer_ZipFileEntry_string)__filename'></a>
`_filename` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Name of file to store uncompressed data
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if success, false if not.
### Remarks
Unique compression methods are Store and Deflate
