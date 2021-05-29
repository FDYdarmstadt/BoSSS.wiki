#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO')
## NullFileSystemDriver Class
Null object for [IFileSystemDriver](IFileSystemDriver.md 'BoSSS.Foundation.IO.IFileSystemDriver')
```csharp
public class NullFileSystemDriver :
BoSSS.Foundation.IO.IFileSystemDriver,
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; NullFileSystemDriver  

Implements [IFileSystemDriver](IFileSystemDriver.md 'BoSSS.Foundation.IO.IFileSystemDriver'), [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  

| Constructors | |
| :--- | :--- |
| [NullFileSystemDriver()](NullFileSystemDriver_NullFileSystemDriver().md 'BoSSS.Foundation.IO.NullFileSystemDriver.NullFileSystemDriver()') | Hides the public default constructor<br/> |

| Fields | |
| :--- | :--- |
| [Instance](NullFileSystemDriver_Instance.md 'BoSSS.Foundation.IO.NullFileSystemDriver.Instance') | The one and only instance (reference equality)<br/> |

| Properties | |
| :--- | :--- |
| [BasePath](NullFileSystemDriver_BasePath.md 'BoSSS.Foundation.IO.NullFileSystemDriver.BasePath') | Empty<br/> |
| [IsDisposed](NullFileSystemDriver_IsDisposed.md 'BoSSS.Foundation.IO.NullFileSystemDriver.IsDisposed') | Always returns false<br/> |

| Methods | |
| :--- | :--- |
| [CreateSessionDirectory(Guid)](NullFileSystemDriver_CreateSessionDirectory_+yHHnf_ilizN8Y4+4nEcvQ.md 'BoSSS.Foundation.IO.NullFileSystemDriver.CreateSessionDirectory(System.Guid)') | Does nothing<br/> |
| [Dispose()](NullFileSystemDriver_Dispose().md 'BoSSS.Foundation.IO.NullFileSystemDriver.Dispose()') | Does nothing<br/> |
| [GetAllDataVectorGUIDs()](NullFileSystemDriver_GetAllDataVectorGUIDs().md 'BoSSS.Foundation.IO.NullFileSystemDriver.GetAllDataVectorGUIDs()') | Returns an empty list.<br/> |
| [GetAllGridGUIDs()](NullFileSystemDriver_GetAllGridGUIDs().md 'BoSSS.Foundation.IO.NullFileSystemDriver.GetAllGridGUIDs()') | Returns an empty collection.<br/> |
| [GetAllSessionGUIDs()](NullFileSystemDriver_GetAllSessionGUIDs().md 'BoSSS.Foundation.IO.NullFileSystemDriver.GetAllSessionGUIDs()') | Returns an empty list.<br/> |
| [GetDistVectorDataStream(bool, Guid, int)](NullFileSystemDriver_GetDistVectorDataStream_0U89wnVZfp9BEbGQdG2URw.md 'BoSSS.Foundation.IO.NullFileSystemDriver.GetDistVectorDataStream(bool, System.Guid, int)') | Not implemented.<br/> |
| [GetGridStream(bool, Guid)](NullFileSystemDriver_GetGridStream_dpm2zmFgJeFw6K3dgdPWXw.md 'BoSSS.Foundation.IO.NullFileSystemDriver.GetGridStream(bool, System.Guid)') | Not implemented.<br/> |
| [GetNewLog(string, Guid)](NullFileSystemDriver_GetNewLog_y104FsSkcqmOTMEZ8JavVA.md 'BoSSS.Foundation.IO.NullFileSystemDriver.GetNewLog(string, System.Guid)') | Returns [System.IO.TextWriter.Null](https://docs.microsoft.com/en-us/dotnet/api/System.IO.TextWriter.Null 'System.IO.TextWriter.Null') |
| [GetNewLogStream(string, Guid)](NullFileSystemDriver_GetNewLogStream_lQSnQDL13O3CDvOf0eyr9g.md 'BoSSS.Foundation.IO.NullFileSystemDriver.GetNewLogStream(string, System.Guid)') | Returns the [System.IO.StreamWriter.BaseStream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.StreamWriter.BaseStream 'System.IO.StreamWriter.BaseStream') of<br/>[System.IO.StreamWriter.Null](https://docs.microsoft.com/en-us/dotnet/api/System.IO.StreamWriter.Null 'System.IO.StreamWriter.Null') |
| [GetSessionInfoStream(bool, Guid)](NullFileSystemDriver_GetSessionInfoStream_jGmmDbWClW7FxneM6ckx4g.md 'BoSSS.Foundation.IO.NullFileSystemDriver.GetSessionInfoStream(bool, System.Guid)') | Not implemented.<br/> |
| [GetTimestepLogPath(Guid)](NullFileSystemDriver_GetTimestepLogPath_fqgX3FPNU3SdkGWwgz0sAg.md 'BoSSS.Foundation.IO.NullFileSystemDriver.GetTimestepLogPath(System.Guid)') | Returns an empty string<br/> |
| [GetTimestepLogStream(Guid)](NullFileSystemDriver_GetTimestepLogStream_8poVW4JJUgXCHIcqsl3CWg.md 'BoSSS.Foundation.IO.NullFileSystemDriver.GetTimestepLogStream(System.Guid)') | Not implemented.<br/> |
| [GetTimestepStream(bool, Guid)](NullFileSystemDriver_GetTimestepStream_Butr+PyGYWEf8wLgjCYEQg.md 'BoSSS.Foundation.IO.NullFileSystemDriver.GetTimestepStream(bool, System.Guid)') | Not implemented.<br/> |
| [IsSessionInUse(Guid)](NullFileSystemDriver_IsSessionInUse_D5KlR9x5hc2Nrk64GbAvBg.md 'BoSSS.Foundation.IO.NullFileSystemDriver.IsSessionInUse(System.Guid)') | Returns false.<br/> |
