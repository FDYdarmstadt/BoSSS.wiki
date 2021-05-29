#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## TestingIO Class
Utility class for testing: Enables the comparison of calculations with different number of MPI cores,   
typically the comparison of a single-core vs. a parallel run, without using a BoSSS database  
```csharp
public class TestingIO
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; TestingIO  

| Constructors | |
| :--- | :--- |
| [TestingIO(IGridData, string, int)](TestingIO__ctor_hXwDnPWrzfi9OdciZWp+OA.md 'BoSSS.Foundation.TestingIO.TestingIO(BoSSS.Foundation.Grid.IGridData, string, int)') |  |

| Properties | |
| :--- | :--- |
| [ColumnNames](TestingIO_ColumnNames.md 'BoSSS.Foundation.TestingIO.ColumnNames') | Sorted column names<br/> |
| [ColumnNamesWithoutReserved](TestingIO_ColumnNamesWithoutReserved.md 'BoSSS.Foundation.TestingIO.ColumnNamesWithoutReserved') | Sorted column names<br/> |
| [CSVfile](TestingIO_CSVfile.md 'BoSSS.Foundation.TestingIO.CSVfile') | Data file.<br/> |
| [CurrentData](TestingIO_CurrentData.md 'BoSSS.Foundation.TestingIO.CurrentData') | Data produced in current process <br/> |
| [ReferenceData](TestingIO_ReferenceData.md 'BoSSS.Foundation.TestingIO.ReferenceData') | Reference data loaded from file <br/> |
| [ReferenceMPISize](TestingIO_ReferenceMPISize.md 'BoSSS.Foundation.TestingIO.ReferenceMPISize') | The number of MPI course for the reference computation, typically 1 (single core).<br/>- (Reference mode): If the current MPI size is equal to this value, data from [CurrentData](TestingIO_CurrentData.md 'BoSSS.Foundation.TestingIO.CurrentData') is saved in file CSVfile .<br/>- (Comparison mode): If the current MPI size is different, data is loaded from file CSVfile into [ReferenceData](TestingIO_ReferenceData.md 'BoSSS.Foundation.TestingIO.ReferenceData') |

| Methods | |
| :--- | :--- |
| [AbsError(ConventionalDGField)](TestingIO_AbsError_sSHnht0_eLYnVysmGqQQyg.md 'BoSSS.Foundation.TestingIO.AbsError(BoSSS.Foundation.ConventionalDGField)') | Absolute L2 for DG fields<br/> |
| [AbsError(string)](TestingIO_AbsError_x7AbakOLITQarRFbdR5frw.md 'BoSSS.Foundation.TestingIO.AbsError(string)') | Absolute L2 error between columns<br/> |
| [AddColumn(string, ItemInfo)](TestingIO_AddColumn__PHVKr3hRAlXrE2RHtyhaw.md 'BoSSS.Foundation.TestingIO.AddColumn(string, BoSSS.Foundation.Grid.ExecutionMask.ItemInfo)') | Collects cell-wise data from [ItemInfo(double[], int, int)](ExecutionMask_ItemInfo_e_rc4nwlwjT_vugFimd0fg.md 'BoSSS.Foundation.Grid.ExecutionMask.ItemInfo(double[], int, int)') |
| [AddDGField(ConventionalDGField)](TestingIO_AddDGField_wJ9NlYvYLUbRV+nMzAAFdQ.md 'BoSSS.Foundation.TestingIO.AddDGField(BoSSS.Foundation.ConventionalDGField)') | Adds a DG field<br/> |
| [AddVector(string, IEnumerable&lt;double&gt;)](TestingIO_AddVector_oyarpXBk7JTgbXlheTClNA.md 'BoSSS.Foundation.TestingIO.AddVector(string, System.Collections.Generic.IEnumerable&lt;double&gt;)') |  |
| [AllAbsErr()](TestingIO_AllAbsErr().md 'BoSSS.Foundation.TestingIO.AllAbsErr()') | Relative Errors for all known columns<br/> |
| [AllRelErr()](TestingIO_AllRelErr().md 'BoSSS.Foundation.TestingIO.AllRelErr()') | Relative Errors for all known columns<br/> |
| [DoIOnow()](TestingIO_DoIOnow().md 'BoSSS.Foundation.TestingIO.DoIOnow()') |  |
| [GatherAndSort(IGridData, double[][])](TestingIO_GatherAndSort_B57MUxll131qPQnbhhiDNw.md 'BoSSS.Foundation.TestingIO.GatherAndSort(BoSSS.Foundation.Grid.IGridData, double[][])') | Gathers cell-wise data on rank 0 in a sorted fashion (independent of grid permutation), which can be <br/>compared among different runs, with different MPI sizes.<br/> |
| [LoadData()](TestingIO_LoadData().md 'BoSSS.Foundation.TestingIO.LoadData()') | Loads data from [CSVfile](TestingIO_CSVfile.md 'BoSSS.Foundation.TestingIO.CSVfile') (on rank 0) and scatters it among MPI processors<br/> |
| [LocalError(ConventionalDGField)](TestingIO_LocalError_j7DkNlgFenBsC0wW4mrjHg.md 'BoSSS.Foundation.TestingIO.LocalError(BoSSS.Foundation.ConventionalDGField)') | Adds a DG field<br/> |
| [LocError(string)](TestingIO_LocError_+ft8Mi34+C5g9ZChRfDdKQ.md 'BoSSS.Foundation.TestingIO.LocError(string)') | Difference between data in file and data in vec |
| [OverwriteDGField(ConventionalDGField)](TestingIO_OverwriteDGField_TQwUkf2YXUeGAKcRy0LJqw.md 'BoSSS.Foundation.TestingIO.OverwriteDGField(BoSSS.Foundation.ConventionalDGField)') | Overwrites the memory of a DG field with the reference data <br/> |
| [RelError(string)](TestingIO_RelError_j5xDQfSDYCyN88SNgSdqfQ.md 'BoSSS.Foundation.TestingIO.RelError(string)') | Relative L2 error between columns<br/> |
| [SaveData()](TestingIO_SaveData().md 'BoSSS.Foundation.TestingIO.SaveData()') | saves data in [CSVfile](TestingIO_CSVfile.md 'BoSSS.Foundation.TestingIO.CSVfile').<br/> |
| [ScatterSortedData(IGridData, double[][])](TestingIO_ScatterSortedData_0BwkYs7YU8DIpljYKddutw.md 'BoSSS.Foundation.TestingIO.ScatterSortedData(BoSSS.Foundation.Grid.IGridData, double[][])') | Scatters data from rank 0 (independent of grid permutation) to all processes, according to MPI partition.<br/> |
