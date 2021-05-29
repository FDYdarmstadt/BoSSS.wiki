#### [BoSSS.Foundation](index.md 'index')
### [System.IO.Compression](System_IO_Compression.md 'System.IO.Compression').[ZipStorer](ZipStorer.md 'System.IO.Compression.ZipStorer')
## ZipStorer.AddStream(Compression, string, Stream, DateTime, string) Method
Add full contents of a stream into the Zip storage  
```csharp
public void AddStream(System.IO.Compression.ZipStorer.Compression _method, string _filenameInZip, System.IO.Stream _source, System.DateTime _modTime, string _comment);
```
#### Parameters
<a name='System_IO_Compression_ZipStorer_AddStream(System_IO_Compression_ZipStorer_Compression_string_System_IO_Stream_System_DateTime_string)__method'></a>
`_method` [Compression](ZipStorer_Compression.md 'System.IO.Compression.ZipStorer.Compression')  
Compression method
  
<a name='System_IO_Compression_ZipStorer_AddStream(System_IO_Compression_ZipStorer_Compression_string_System_IO_Stream_System_DateTime_string)__filenameInZip'></a>
`_filenameInZip` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Filename and path as desired in Zip directory
  
<a name='System_IO_Compression_ZipStorer_AddStream(System_IO_Compression_ZipStorer_Compression_string_System_IO_Stream_System_DateTime_string)__source'></a>
`_source` [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream')  
Stream object containing the data to store in Zip
  
<a name='System_IO_Compression_ZipStorer_AddStream(System_IO_Compression_ZipStorer_Compression_string_System_IO_Stream_System_DateTime_string)__modTime'></a>
`_modTime` [System.DateTime](https://docs.microsoft.com/en-us/dotnet/api/System.DateTime 'System.DateTime')  
Modification time of the data to store
  
<a name='System_IO_Compression_ZipStorer_AddStream(System_IO_Compression_ZipStorer_Compression_string_System_IO_Stream_System_DateTime_string)__comment'></a>
`_comment` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Comment for stored file
  
