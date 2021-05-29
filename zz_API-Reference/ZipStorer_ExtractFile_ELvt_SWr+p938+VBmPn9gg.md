#### [BoSSS.Foundation](index.md 'index')
### [System.IO.Compression](System_IO_Compression.md 'System.IO.Compression').[ZipStorer](ZipStorer.md 'System.IO.Compression.ZipStorer')
## ZipStorer.ExtractFile(ZipFileEntry, Stream) Method
Copy the contents of a stored file into an opened stream  
```csharp
public bool ExtractFile(System.IO.Compression.ZipStorer.ZipFileEntry _zfe, System.IO.Stream _stream);
```
#### Parameters
<a name='System_IO_Compression_ZipStorer_ExtractFile(System_IO_Compression_ZipStorer_ZipFileEntry_System_IO_Stream)__zfe'></a>
`_zfe` [ZipFileEntry](ZipStorer_ZipFileEntry.md 'System.IO.Compression.ZipStorer.ZipFileEntry')  
Entry information of file to extract
  
<a name='System_IO_Compression_ZipStorer_ExtractFile(System_IO_Compression_ZipStorer_ZipFileEntry_System_IO_Stream)__stream'></a>
`_stream` [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream')  
Stream to store the uncompressed data
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if success, false if not.
### Remarks
Unique compression methods are Store and Deflate
