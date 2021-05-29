#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[IDatabaseController](IDatabaseController.md 'BoSSS.Foundation.IO.IDatabaseController')
## IDatabaseController.DeleteGrid(IGridInfo, bool) Method
Deletes a grid from the database,  
```csharp
bool DeleteGrid(BoSSS.Foundation.IO.IGridInfo grid, bool safelyDelete=true);
```
#### Parameters
<a name='BoSSS_Foundation_IO_IDatabaseController_DeleteGrid(BoSSS_Foundation_IO_IGridInfo_bool)_grid'></a>
`grid` [IGridInfo](IGridInfo.md 'BoSSS.Foundation.IO.IGridInfo')  
The grid to be deleted.
  
<a name='BoSSS_Foundation_IO_IDatabaseController_DeleteGrid(BoSSS_Foundation_IO_IGridInfo_bool)_safelyDelete'></a>
`safelyDelete` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if should only be deleted if it is not in use by any session;  
false if it should be deleted regardless of its usage status.  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if the deletion was successful, false otherwise.
