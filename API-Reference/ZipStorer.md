#### [BoSSS.Foundation](index.md 'index')
### [System.IO.Compression](System_IO_Compression.md 'System.IO.Compression')
## ZipStorer Class
Unique class for compression/decompression file. Represents a Zip file.  
```csharp
public class ZipStorer :
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; ZipStorer  

Implements [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  

| Fields | |
| :--- | :--- |
| [EncodeUTF8](ZipStorer_EncodeUTF8.md 'System.IO.Compression.ZipStorer.EncodeUTF8') | True if UTF8 encoding for filename and comments, false if default (CP 437) |
| [ForceDeflating](ZipStorer_ForceDeflating.md 'System.IO.Compression.ZipStorer.ForceDeflating') | Force deflate algotithm even if it inflates the stored file. Off by default. |

| Methods | |
| :--- | :--- |
| [AddFile(Compression, string, string, string)](ZipStorer_AddFile_8b1E+o4AGfFaDEopkLSHUQ.md 'System.IO.Compression.ZipStorer.AddFile(System.IO.Compression.ZipStorer.Compression, string, string, string)') | Add full contents of a file into the Zip storage<br/> |
| [AddStream(Compression, string, Stream, DateTime, string)](ZipStorer_AddStream_4Oy96pFHTkl+4hFzkFkwSQ.md 'System.IO.Compression.ZipStorer.AddStream(System.IO.Compression.ZipStorer.Compression, string, System.IO.Stream, System.DateTime, string)') | Add full contents of a stream into the Zip storage<br/> |
| [Close()](ZipStorer_Close().md 'System.IO.Compression.ZipStorer.Close()') | Updates central directory (if pertinent) and close the Zip storage<br/> |
| [Create(string, string)](ZipStorer_Create_4pDNRDkij8d9lzaA67urLA.md 'System.IO.Compression.ZipStorer.Create(string, string)') | Method to create a new storage file<br/> |
| [Create(Stream, string)](ZipStorer_Create_X9cAyyOnJ4SfkhgFYfF_sg.md 'System.IO.Compression.ZipStorer.Create(System.IO.Stream, string)') | Method to create a new zip storage in a stream<br/> |
| [Dispose()](ZipStorer_Dispose().md 'System.IO.Compression.ZipStorer.Dispose()') | Closes the Zip file stream<br/> |
| [ExtractFile(ZipFileEntry, string)](ZipStorer_ExtractFile_hP+4U8NvtvV9HaXVm7R8Vw.md 'System.IO.Compression.ZipStorer.ExtractFile(System.IO.Compression.ZipStorer.ZipFileEntry, string)') | Copy the contents of a stored file into a physical file<br/> |
| [ExtractFile(ZipFileEntry, Stream)](ZipStorer_ExtractFile_ELvt_SWr+p938+VBmPn9gg.md 'System.IO.Compression.ZipStorer.ExtractFile(System.IO.Compression.ZipStorer.ZipFileEntry, System.IO.Stream)') | Copy the contents of a stored file into an opened stream<br/> |
| [Open(string, FileAccess)](ZipStorer_Open_fXzVkawLSD3XHy+zXkOyNg.md 'System.IO.Compression.ZipStorer.Open(string, System.IO.FileAccess)') | Method to open an existing storage file<br/> |
| [Open(Stream, FileAccess)](ZipStorer_Open_vKtillD1gGeOhOrQoKkSng.md 'System.IO.Compression.ZipStorer.Open(System.IO.Stream, System.IO.FileAccess)') | Method to open an existing storage from stream<br/> |
| [ReadCentralDir()](ZipStorer_ReadCentralDir().md 'System.IO.Compression.ZipStorer.ReadCentralDir()') | Read all the file records in the central directory <br/> |
| [RemoveEntries(ZipStorer, List&lt;ZipFileEntry&gt;)](ZipStorer_RemoveEntries_VrtWRHLcgNpyCJVKSfTI9A.md 'System.IO.Compression.ZipStorer.RemoveEntries(System.IO.Compression.ZipStorer, System.Collections.Generic.List&lt;System.IO.Compression.ZipStorer.ZipFileEntry&gt;)') | Removes one of many files in storage. It creates a new Zip file.<br/> |
