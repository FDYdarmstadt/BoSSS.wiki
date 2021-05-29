#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridCommons](GridCommons.md 'BoSSS.Foundation.Grid.Classic.GridCommons')
## GridCommons.GetRefElementType(string) Method
Workaround to map full qualified type names ([fqn](GridCommons_GetRefElementType_TVYNyA_RSLh0KvhQ8gx8+A.md#BoSSS_Foundation_Grid_Classic_GridCommons_GetRefElementType(string)_fqn 'BoSSS.Foundation.Grid.Classic.GridCommons.GetRefElementType(string).fqn')) from the time before   
the December-16-refactoring to the respective types.  
This method is necessary to deserialize the old data.  
```csharp
private System.Type GetRefElementType(string fqn);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridCommons_GetRefElementType(string)_fqn'></a>
`fqn` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
#### Returns
[System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')  
