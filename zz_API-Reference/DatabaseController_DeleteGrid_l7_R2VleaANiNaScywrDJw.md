#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[DatabaseController](DatabaseController.md 'BoSSS.Foundation.IO.DatabaseController')
## DatabaseController.DeleteGrid(IGridInfo, bool) Method
Deletes a grid from the database,  
```csharp
public bool DeleteGrid(BoSSS.Foundation.IO.IGridInfo grid, bool safelyDelete=true);
```
#### Parameters
<a name='BoSSS_Foundation_IO_DatabaseController_DeleteGrid(BoSSS_Foundation_IO_IGridInfo_bool)_grid'></a>
`grid` [IGridInfo](IGridInfo.md 'BoSSS.Foundation.IO.IGridInfo')  
The grid to be deleted.
  
<a name='BoSSS_Foundation_IO_DatabaseController_DeleteGrid(BoSSS_Foundation_IO_IGridInfo_bool)_safelyDelete'></a>
`safelyDelete` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if should only be deleted if it is not in use by any session;  
false if it should be deleted regardless of its usage status.  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if the deletion was successful, false otherwise

Implements [DeleteGrid(IGridInfo, bool)](IDatabaseController_DeleteGrid_ZFj8Xievh7vptuOMwtJ1hA.md 'BoSSS.Foundation.IO.IDatabaseController.DeleteGrid(BoSSS.Foundation.IO.IGridInfo, bool)')  
