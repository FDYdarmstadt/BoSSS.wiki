#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[DatabaseDriver](DatabaseDriver.md 'BoSSS.Foundation.IO.DatabaseDriver')
## DatabaseDriver.LoadFields(ITimestepInfo, IGridData, IEnumerable&lt;string&gt;) Method
Loads a time-step from the database.  
```csharp
public System.Collections.Generic.IEnumerable<BoSSS.Foundation.DGField> LoadFields(BoSSS.Foundation.IO.ITimestepInfo info, BoSSS.Foundation.Grid.IGridData grdDat, System.Collections.Generic.IEnumerable<string> NameFilter=null);
```
#### Parameters
<a name='BoSSS_Foundation_IO_DatabaseDriver_LoadFields(BoSSS_Foundation_IO_ITimestepInfo_BoSSS_Foundation_Grid_IGridData_System_Collections_Generic_IEnumerable_string_)_info'></a>
`info` [ITimestepInfo](ITimestepInfo.md 'BoSSS.Foundation.IO.ITimestepInfo')  
  
<a name='BoSSS_Foundation_IO_DatabaseDriver_LoadFields(BoSSS_Foundation_IO_ITimestepInfo_BoSSS_Foundation_Grid_IGridData_System_Collections_Generic_IEnumerable_string_)_grdDat'></a>
`grdDat` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
  
<a name='BoSSS_Foundation_IO_DatabaseDriver_LoadFields(BoSSS_Foundation_IO_ITimestepInfo_BoSSS_Foundation_Grid_IGridData_System_Collections_Generic_IEnumerable_string_)_NameFilter'></a>
`NameFilter` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[DGField](DGField.md 'BoSSS.Foundation.DGField')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  

Implements [LoadFields(ITimestepInfo, IGridData, IEnumerable<string>)](IDatabaseDriver_LoadFields_LSqLLVCOCCgIpxwwd+wpnw.md 'BoSSS.Foundation.IO.IDatabaseDriver.LoadFields(BoSSS.Foundation.IO.ITimestepInfo, BoSSS.Foundation.Grid.IGridData, System.Collections.Generic.IEnumerable&lt;string&gt;)')  
### Remarks
By using this method, it is ensured that the loaded/returned fields  
have the same DG polynomial degree as in the database.  
