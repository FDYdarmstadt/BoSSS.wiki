#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[DatabaseController](DatabaseController.md 'BoSSS.Foundation.IO.DatabaseController')
## DatabaseController.GetFileSystemDriver(string) Method
Creates the appropriate file system driver for accessing the given  
[path](DatabaseController_GetFileSystemDriver_PGQ07ox0myTB08iuRzkCRQ.md#BoSSS_Foundation_IO_DatabaseController_GetFileSystemDriver(string)_path 'BoSSS.Foundation.IO.DatabaseController.GetFileSystemDriver(string).path')
```csharp
public static BoSSS.Foundation.IO.IFileSystemDriver GetFileSystemDriver(string path);
```
#### Parameters
<a name='BoSSS_Foundation_IO_DatabaseController_GetFileSystemDriver(string)_path'></a>
`path` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
A fully qualified path.  
  
#### Returns
[IFileSystemDriver](IFileSystemDriver.md 'BoSSS.Foundation.IO.IFileSystemDriver')  
If [path](DatabaseController_GetFileSystemDriver_PGQ07ox0myTB08iuRzkCRQ.md#BoSSS_Foundation_IO_DatabaseController_GetFileSystemDriver(string)_path 'BoSSS.Foundation.IO.DatabaseController.GetFileSystemDriver(string).path') starts with 'sftp', an  
[SFTPFileSystemDriver](https://docs.microsoft.com/en-us/dotnet/api/SFTPFileSystemDriver 'SFTPFileSystemDriver') will be used. If the path is  
null, [NullFileSystemDriver](NullFileSystemDriver.md 'BoSSS.Foundation.IO.NullFileSystemDriver') will be used. Otherwise,  
a local path will be assumed, which thus makes use of  
[StandardFsDriver](StandardFsDriver.md 'BoSSS.Foundation.IO.StandardFsDriver')
