#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData')
## GridData.GetLocalNoOfCellsRefElement(int, int, int) Method
number of cells (including ghost/external cells)  
of type [RefElements](GridCommons_RefElements.md 'BoSSS.Foundation.Grid.Classic.GridCommons.RefElements')[[iKref](GridData_GetLocalNoOfCellsRefElement_azdAMul2NsPKiw6PreKaOA.md#BoSSS_Foundation_Grid_Classic_GridData_GetLocalNoOfCellsRefElement(int_int_int)_iKref 'BoSSS.Foundation.Grid.Classic.GridData.GetLocalNoOfCellsRefElement(int, int, int).iKref')].  
```csharp
public void GetLocalNoOfCellsRefElement(int iKref, out int Loc, out int Ext);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridData_GetLocalNoOfCellsRefElement(int_int_int)_iKref'></a>
`iKref` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
reference element index  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_GetLocalNoOfCellsRefElement(int_int_int)_Loc'></a>
`Loc` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
on exit, number of locally updated cells of specified type  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_GetLocalNoOfCellsRefElement(int_int_int)_Ext'></a>
`Ext` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
on exit, number of external/ghost cells of specified type  
  
