#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[ExecutionMask](ExecutionMask.md 'BoSSS.Foundation.Grid.ExecutionMask')
## ExecutionMask.SaveToTextFile(string, bool, ItemInfo[]) Method
Serializes all elements of this mask (identified by global/physical coordinates) to a CSV format and saves the  
result in a file with the given [fileName](ExecutionMask_SaveToTextFile_zxcrmjfSy_QRbbxFBybYKw.md#BoSSS_Foundation_Grid_ExecutionMask_SaveToTextFile(string_bool_BoSSS_Foundation_Grid_ExecutionMask_ItemInfo__)_fileName 'BoSSS.Foundation.Grid.ExecutionMask.SaveToTextFile(string, bool, BoSSS.Foundation.Grid.ExecutionMask.ItemInfo[]).fileName').  
```csharp
public abstract void SaveToTextFile(string fileName, bool WriteHeader=true, params BoSSS.Foundation.Grid.ExecutionMask.ItemInfo[] infoFunc);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_ExecutionMask_SaveToTextFile(string_bool_BoSSS_Foundation_Grid_ExecutionMask_ItemInfo__)_fileName'></a>
`fileName` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name of the file to contain the results.  
  
<a name='BoSSS_Foundation_Grid_ExecutionMask_SaveToTextFile(string_bool_BoSSS_Foundation_Grid_ExecutionMask_ItemInfo__)_WriteHeader'></a>
`WriteHeader` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
if true, the first line of the file will contain column names  
  
<a name='BoSSS_Foundation_Grid_ExecutionMask_SaveToTextFile(string_bool_BoSSS_Foundation_Grid_ExecutionMask_ItemInfo__)_infoFunc'></a>
`infoFunc` [ItemInfo(double[], int, int)](ExecutionMask_ItemInfo_e_rc4nwlwjT_vugFimd0fg.md 'BoSSS.Foundation.Grid.ExecutionMask.ItemInfo(double[], int, int)')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Optional; provides information that a user may want to append to the list of coordinates, for each item.  
  
