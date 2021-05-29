#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[StandardFsDriver](StandardFsDriver.md 'BoSSS.Foundation.IO.StandardFsDriver')
## StandardFsDriver.VerifyDirectoryStructure(string) Method
checks whether a path [path](StandardFsDriver_VerifyDirectoryStructure_lZIrqnWb_Lo6SW7SDoQupw.md#BoSSS_Foundation_IO_StandardFsDriver_VerifyDirectoryStructure(string)_path 'BoSSS.Foundation.IO.StandardFsDriver.VerifyDirectoryStructure(string).path') is the root  
of a valid BoSSS database (i.e. it contains all  
necessary subfolders);  
If it isn't, a [System.ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentException 'System.ArgumentException') is thrown;  
```csharp
public static void VerifyDirectoryStructure(string path);
```
#### Parameters
<a name='BoSSS_Foundation_IO_StandardFsDriver_VerifyDirectoryStructure(string)_path'></a>
`path` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
