#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO')
## DatabaseUtils Class
Creation, Verification and Deletion of databases  
```csharp
public static class DatabaseUtils
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; DatabaseUtils  

| Methods | |
| :--- | :--- |
| [CreateDatabase(string)](DatabaseUtils_CreateDatabase_BpTCGivFDaSnPs1575KIjA.md 'BoSSS.Foundation.IO.DatabaseUtils.CreateDatabase(string)') | Create the BoSSS database directory structure in [dbDir](DatabaseUtils_CreateDatabase_BpTCGivFDaSnPs1575KIjA.md#BoSSS_Foundation_IO_DatabaseUtils_CreateDatabase(string)_dbDir 'BoSSS.Foundation.IO.DatabaseUtils.CreateDatabase(string).dbDir');<br/>The structure is:<br/> - `./data`<br/> - `./timesteps`<br/> - `./grids`<br/> - `./sessions`<br/> |
| [DeleteDatabase(string)](DatabaseUtils_DeleteDatabase_7ykmvUQXhOdjXJB+a_BWBA.md 'BoSSS.Foundation.IO.DatabaseUtils.DeleteDatabase(string)') | Deletes a BoSSS database.<br/> |
| [IsValidBoSSSDatabase(string)](DatabaseUtils_IsValidBoSSSDatabase_hrLenVjf5buCFXM8tHszWw.md 'BoSSS.Foundation.IO.DatabaseUtils.IsValidBoSSSDatabase(string)') | Checks if the given directory has the correct directory structure<br/>for a s BoSSS database.<br/> |
