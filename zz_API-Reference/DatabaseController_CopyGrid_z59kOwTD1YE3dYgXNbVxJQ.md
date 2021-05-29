#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[DatabaseController](DatabaseController.md 'BoSSS.Foundation.IO.DatabaseController')
## DatabaseController.CopyGrid(IGridInfo, IDatabaseInfo) Method
Copies the grid to a new database without overwriting,  
i.e. the copy operation is only performed   
if the grid does not yet exist in the target database  
```csharp
public BoSSS.Foundation.IO.IGridInfo CopyGrid(BoSSS.Foundation.IO.IGridInfo gridInfo, BoSSS.Foundation.IO.IDatabaseInfo dest);
```
#### Parameters
<a name='BoSSS_Foundation_IO_DatabaseController_CopyGrid(BoSSS_Foundation_IO_IGridInfo_BoSSS_Foundation_IO_IDatabaseInfo)_gridInfo'></a>
`gridInfo` [IGridInfo](IGridInfo.md 'BoSSS.Foundation.IO.IGridInfo')  
  
<a name='BoSSS_Foundation_IO_DatabaseController_CopyGrid(BoSSS_Foundation_IO_IGridInfo_BoSSS_Foundation_IO_IDatabaseInfo)_dest'></a>
`dest` [IDatabaseInfo](IDatabaseInfo.md 'BoSSS.Foundation.IO.IDatabaseInfo')  
The target database
  
#### Returns
[IGridInfo](IGridInfo.md 'BoSSS.Foundation.IO.IGridInfo')  
An IGridInfo object referring to the grid in the target database  

Implements [CopyGrid(IGridInfo, IDatabaseInfo)](IDatabaseController_CopyGrid_mMXzEF4+7SKRGKdRN1OXmA.md 'BoSSS.Foundation.IO.IDatabaseController.CopyGrid(BoSSS.Foundation.IO.IGridInfo, BoSSS.Foundation.IO.IDatabaseInfo)')  
