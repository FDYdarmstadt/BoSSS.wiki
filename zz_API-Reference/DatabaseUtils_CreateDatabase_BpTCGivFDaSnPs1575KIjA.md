#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[DatabaseUtils](DatabaseUtils.md 'BoSSS.Foundation.IO.DatabaseUtils')
## DatabaseUtils.CreateDatabase(string) Method
Create the BoSSS database directory structure in [dbDir](DatabaseUtils_CreateDatabase_BpTCGivFDaSnPs1575KIjA.md#BoSSS_Foundation_IO_DatabaseUtils_CreateDatabase(string)_dbDir 'BoSSS.Foundation.IO.DatabaseUtils.CreateDatabase(string).dbDir');  
The structure is:  
 - `./data`  
 - `./timesteps`  
 - `./grids`  
 - `./sessions`  
```csharp
public static void CreateDatabase(string dbDir);
```
#### Parameters
<a name='BoSSS_Foundation_IO_DatabaseUtils_CreateDatabase(string)_dbDir'></a>
`dbDir` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
File system path to database; must be either non existent or an empty directory.  
  
