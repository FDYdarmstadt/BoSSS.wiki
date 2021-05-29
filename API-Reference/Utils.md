#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO')
## Utils Class
Collection of random utility functions.  
```csharp
public static class Utils
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Utils  

| Fields | |
| :--- | :--- |
| [BOSSS_INSTALL](Utils_BOSSS_INSTALL.md 'BoSSS.Foundation.IO.Utils.BOSSS_INSTALL') | BoSSS install directory, e.g. 'C:\Program Files\FDY\BoSSS'.<br/>Within this directory, one would find e.g. the subdirectory 'bin\native\win\amd64'<br/>where native libraries are included.<br/> |
| [BOSSS_NATIVE_OVERRIDE](Utils_BOSSS_NATIVE_OVERRIDE.md 'BoSSS.Foundation.IO.Utils.BOSSS_NATIVE_OVERRIDE') | Name of environment variable which <br/>overrides for location of native libraries if defined.<br/> |

| Methods | |
| :--- | :--- |
| [ChopString(string, int)](Utils_ChopString_Er8ohkFaN9SBq6kvApB94A.md 'BoSSS.Foundation.IO.Utils.ChopString(string, int)') | Chops a string after [maxLength](Utils_ChopString_Er8ohkFaN9SBq6kvApB94A.md#BoSSS_Foundation_IO_Utils_ChopString(string_int)_maxLength 'BoSSS.Foundation.IO.Utils.ChopString(string, int).maxLength') characters.<br/> |
| [CreateCombinedString(string, string, int, int, string)](Utils_CreateCombinedString_7acjYnMAGJI2s4RbPX+2MA.md 'BoSSS.Foundation.IO.Utils.CreateCombinedString(string, string, int, int, string)') | Concatenate two strings with a combination string in between<br/> |
| [GetBoSSSInstallDir(ILog)](Utils_GetBoSSSInstallDir_iweeqUgl7RNnYcqkaw22nA.md 'BoSSS.Foundation.IO.Utils.GetBoSSSInstallDir(log4net.ILog)') | searches for the User- or Machine-environment variable 'BOSSS_INSTALL'<br/>and verifies the existence of this directory.<br/> |
| [GetBoSSSUserSettingsPath()](Utils_GetBoSSSUserSettingsPath().md 'BoSSS.Foundation.IO.Utils.GetBoSSSUserSettingsPath()') | Finds the settings directory (%USERPROFILE%/.BoSSS);<br/>If not existent (1st startup), the directory and a dummy config is created.<br/> |
| [GetExportDirectory(IGridInfo)](Utils_GetExportDirectory_tBaB2Ff1W9FJpsaL7VErGg.md 'BoSSS.Foundation.IO.Utils.GetExportDirectory(BoSSS.Foundation.IO.IGridInfo)') | Retrieves the directory where the plots for the selected<br/>[grid](Utils_GetExportDirectory_tBaB2Ff1W9FJpsaL7VErGg.md#BoSSS_Foundation_IO_Utils_GetExportDirectory(BoSSS_Foundation_IO_IGridInfo)_grid 'BoSSS.Foundation.IO.Utils.GetExportDirectory(BoSSS.Foundation.IO.IGridInfo).grid') are stored.<br/> |
| [GetExportDirectory(ISessionInfo)](Utils_GetExportDirectory_JFpXquW9AkxQW19+kDhCGw.md 'BoSSS.Foundation.IO.Utils.GetExportDirectory(BoSSS.Foundation.IO.ISessionInfo)') | Retrieves the directory where the exports for the selected<br/>[session](Utils_GetExportDirectory_JFpXquW9AkxQW19+kDhCGw.md#BoSSS_Foundation_IO_Utils_GetExportDirectory(BoSSS_Foundation_IO_ISessionInfo)_session 'BoSSS.Foundation.IO.Utils.GetExportDirectory(BoSSS.Foundation.IO.ISessionInfo).session') are stored.<br/> |
| [GetExportOutputPath()](Utils_GetExportOutputPath().md 'BoSSS.Foundation.IO.Utils.GetExportOutputPath()') | If not existent (1st time plot), the directory is created<br/> |
| [GetGridFileWriteTime(IGridInfo)](Utils_GetGridFileWriteTime_Mws4_xLtrDNQ6U0nPXTV4w.md 'BoSSS.Foundation.IO.Utils.GetGridFileWriteTime(BoSSS.Foundation.IO.IGridInfo)') | Retrieves the write time of a physical file associated with an<br/>IGridInfo object.<br/> |
| [GetNativeLibraryDir(ILog)](Utils_GetNativeLibraryDir_KaXEjysAUCSxMD+VLiil7A.md 'BoSSS.Foundation.IO.Utils.GetNativeLibraryDir(log4net.ILog)') | Returns the installation path of the BoSSS native libraries.<br/>The search priority should be:<br/>1. if defined, the [BOSSS_NATIVE_OVERRIDE](Utils_BOSSS_NATIVE_OVERRIDE.md 'BoSSS.Foundation.IO.Utils.BOSSS_NATIVE_OVERRIDE') environment variable<br/>2. if existent, a local 'amd64' subdirectory<br/>3. if [BOSSS_INSTALL](Utils_BOSSS_INSTALL.md 'BoSSS.Foundation.IO.Utils.BOSSS_INSTALL'), the respective subdirectory, e.g. `C:\Program Files\FDY\BoSSS\bin\native\win\amd64`<br/> |
| [GetPathsFromGuid(Guid, string, string)](Utils_GetPathsFromGuid_znL39LRT0Phf1hGSICvxFA.md 'BoSSS.Foundation.IO.Utils.GetPathsFromGuid(System.Guid, string, string)') | Retrieves the paths to the files in the specified subdirectory<br/>whose file names match a given Guid.<br/> |
| [GetPathsFromGuids(IEnumerable&lt;Guid&gt;, string, string)](Utils_GetPathsFromGuids_0wpZAQT9U3h3ZOABmOZt7w.md 'BoSSS.Foundation.IO.Utils.GetPathsFromGuids(System.Collections.Generic.IEnumerable&lt;System.Guid&gt;, string, string)') | Gathers paths to all files in the specified subdirectory<br/>whose file names match any Guid out of a given set of Guids.<br/> |
| [GetSessionFileWriteTime(ISessionInfo)](Utils_GetSessionFileWriteTime_5mMqiFDN8ncHzTet_+KzRw.md 'BoSSS.Foundation.IO.Utils.GetSessionFileWriteTime(BoSSS.Foundation.IO.ISessionInfo)') | Retrieves the write time of a physical file associated with an<br/>ISessionInfo object.<br/> |
| [GetTimestepFileWriteTime(ITimestepInfo)](Utils_GetTimestepFileWriteTime_CetkSbE5TdlyxoSOoA7MXA.md 'BoSSS.Foundation.IO.Utils.GetTimestepFileWriteTime(BoSSS.Foundation.IO.ITimestepInfo)') | Retrieves the write time of a physical file associated with an<br/>ITimestepInfo object.<br/> |
| [IsValidPath(string)](Utils_IsValidPath_A80qGmdt3Teh3w7e1moTLQ.md 'BoSSS.Foundation.IO.Utils.IsValidPath(string)') | Returns true if the specified path contains only valid characters.<br/> |
| [PrettyFormatXMLAsString(string)](Utils_PrettyFormatXMLAsString_Wg48Q0tLvbAOTbQChdMZ5w.md 'BoSSS.Foundation.IO.Utils.PrettyFormatXMLAsString(string)') | Formats an XmlDocment in a pretty manner<br/> |
| [PrettyFormatXMLAsXmlDocument(string)](Utils_PrettyFormatXMLAsXmlDocument_AgWoBq8C_bNU8TivTrL82A.md 'BoSSS.Foundation.IO.Utils.PrettyFormatXMLAsXmlDocument(string)') | Formats a XmlDocment in a pretty manner and writes the result into<br/>a document.<br/> |
