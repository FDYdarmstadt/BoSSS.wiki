#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[Utils](Utils.md 'BoSSS.Foundation.IO.Utils')
## Utils.GetNativeLibraryDir(ILog) Method
Returns the installation path of the BoSSS native libraries.  
The search priority should be:  
1. if defined, the [BOSSS_NATIVE_OVERRIDE](Utils_BOSSS_NATIVE_OVERRIDE.md 'BoSSS.Foundation.IO.Utils.BOSSS_NATIVE_OVERRIDE') environment variable  
2. if existent, a local 'amd64' subdirectory  
3. if [BOSSS_INSTALL](Utils_BOSSS_INSTALL.md 'BoSSS.Foundation.IO.Utils.BOSSS_INSTALL'), the respective subdirectory, e.g. `C:\Program Files\FDY\BoSSS\bin\native\win\amd64`  
```csharp
public static string GetNativeLibraryDir(log4net.ILog logger=null);
```
#### Parameters
<a name='BoSSS_Foundation_IO_Utils_GetNativeLibraryDir(log4net_ILog)_logger'></a>
`logger` [log4net.ILog](https://docs.microsoft.com/en-us/dotnet/api/log4net.ILog 'log4net.ILog')  
  
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
