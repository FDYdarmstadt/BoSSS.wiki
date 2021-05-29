#### [BoSSS.Foundation](index.md 'index')
### [System.IO.Compression](System_IO_Compression.md 'System.IO.Compression').[ZipStorer](ZipStorer.md 'System.IO.Compression.ZipStorer')
## ZipStorer.ZipFileEntry Struct
Represents an entry in Zip file directory  
```csharp
public struct ZipStorer.ZipFileEntry
```

| Fields | |
| :--- | :--- |
| [Comment](ZipStorer_ZipFileEntry_Comment.md 'System.IO.Compression.ZipStorer.ZipFileEntry.Comment') | User comment for file |
| [CompressedSize](ZipStorer_ZipFileEntry_CompressedSize.md 'System.IO.Compression.ZipStorer.ZipFileEntry.CompressedSize') | Compressed file size |
| [Crc32](ZipStorer_ZipFileEntry_Crc32.md 'System.IO.Compression.ZipStorer.ZipFileEntry.Crc32') | 32-bit checksum of entire file |
| [EncodeUTF8](ZipStorer_ZipFileEntry_EncodeUTF8.md 'System.IO.Compression.ZipStorer.ZipFileEntry.EncodeUTF8') | True if UTF8 encoding for filename and comments, false if default (CP 437) |
| [FilenameInZip](ZipStorer_ZipFileEntry_FilenameInZip.md 'System.IO.Compression.ZipStorer.ZipFileEntry.FilenameInZip') | Full path and filename as stored in Zip |
| [FileOffset](ZipStorer_ZipFileEntry_FileOffset.md 'System.IO.Compression.ZipStorer.ZipFileEntry.FileOffset') | Offset of file inside Zip storage |
| [FileSize](ZipStorer_ZipFileEntry_FileSize.md 'System.IO.Compression.ZipStorer.ZipFileEntry.FileSize') | Original file size |
| [HeaderOffset](ZipStorer_ZipFileEntry_HeaderOffset.md 'System.IO.Compression.ZipStorer.ZipFileEntry.HeaderOffset') | Offset of header information inside Zip storage |
| [HeaderSize](ZipStorer_ZipFileEntry_HeaderSize.md 'System.IO.Compression.ZipStorer.ZipFileEntry.HeaderSize') | Size of header information |
| [Method](ZipStorer_ZipFileEntry_Method.md 'System.IO.Compression.ZipStorer.ZipFileEntry.Method') | Compression method |
| [ModifyTime](ZipStorer_ZipFileEntry_ModifyTime.md 'System.IO.Compression.ZipStorer.ZipFileEntry.ModifyTime') | Last modification time of file |

| Methods | |
| :--- | :--- |
| [ToString()](ZipStorer_ZipFileEntry_ToString().md 'System.IO.Compression.ZipStorer.ZipFileEntry.ToString()') | Overriden method |
