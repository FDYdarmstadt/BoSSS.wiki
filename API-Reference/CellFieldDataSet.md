#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO')
## CellFieldDataSet Class
Items of the data-vector that is stored for one time-step; an instance  
of this class contains basically the DG coordinates of multiple DG  
fields, for one cell.   
```csharp
public class CellFieldDataSet
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; CellFieldDataSet  

| Fields | |
| :--- | :--- |
| [DGData](CellFieldDataSet_DGData.md 'BoSSS.Foundation.IO.CellFieldDataSet.DGData') | a buffer of data -- must be altered with unsafe methods -- Har, har!<br/>- 0th int: No of stored DG fields, Q;<br/>- 1st int to Q-th int: number of DG coordinates for the respective field<br/>after that: doubles that store the DG data<br/> |
| [GlobalID](CellFieldDataSet_GlobalID.md 'BoSSS.Foundation.IO.CellFieldDataSet.GlobalID') | Global ID of the cell<br/> |

| Properties | |
| :--- | :--- |
| [NoOfFields](CellFieldDataSet_NoOfFields.md 'BoSSS.Foundation.IO.CellFieldDataSet.NoOfFields') | number of fields stored in this data set.<br/> |

| Methods | |
| :--- | :--- |
| [AppendDGCoordinates(double[])](CellFieldDataSet_AppendDGCoordinates_VESp0IMi9Q58yNHRNfzqUw.md 'BoSSS.Foundation.IO.CellFieldDataSet.AppendDGCoordinates(double[])') | Appends DG coordinate data to [DGData](CellFieldDataSet_DGData.md 'BoSSS.Foundation.IO.CellFieldDataSet.DGData') |
| [GetDGCoordinates(int)](CellFieldDataSet_GetDGCoordinates__rSfDNvkzY9F_e8dQJDxlw.md 'BoSSS.Foundation.IO.CellFieldDataSet.GetDGCoordinates(int)') | returns the DG coordinates of the [ifld](CellFieldDataSet_GetDGCoordinates__rSfDNvkzY9F_e8dQJDxlw.md#BoSSS_Foundation_IO_CellFieldDataSet_GetDGCoordinates(int)_ifld 'BoSSS.Foundation.IO.CellFieldDataSet.GetDGCoordinates(int).ifld')-th field.<br/> |
