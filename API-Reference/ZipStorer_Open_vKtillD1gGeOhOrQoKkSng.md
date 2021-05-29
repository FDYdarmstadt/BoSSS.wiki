#### [BoSSS.Foundation](index.md 'index')
### [System.IO.Compression](System_IO_Compression.md 'System.IO.Compression').[ZipStorer](ZipStorer.md 'System.IO.Compression.ZipStorer')
## ZipStorer.Open(Stream, FileAccess) Method
Method to open an existing storage from stream  
```csharp
public static System.IO.Compression.ZipStorer Open(System.IO.Stream _stream, System.IO.FileAccess _access);
```
#### Parameters
<a name='System_IO_Compression_ZipStorer_Open(System_IO_Stream_System_IO_FileAccess)__stream'></a>
`_stream` [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream')  
Already opened stream with zip contents
  
<a name='System_IO_Compression_ZipStorer_Open(System_IO_Stream_System_IO_FileAccess)__access'></a>
`_access` [System.IO.FileAccess](https://docs.microsoft.com/en-us/dotnet/api/System.IO.FileAccess 'System.IO.FileAccess')  
File access mode for stream operations
  
#### Returns
[ZipStorer](ZipStorer.md 'System.IO.Compression.ZipStorer')  
A valid ZipStorer object
