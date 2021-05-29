#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[CellFieldDataSet](CellFieldDataSet.md 'BoSSS.Foundation.IO.CellFieldDataSet')
## CellFieldDataSet.DGData Field
a buffer of data -- must be altered with unsafe methods -- Har, har!  
- 0th int: No of stored DG fields, Q;  
- 1st int to Q-th int: number of DG coordinates for the respective field  
after that: doubles that store the DG data  
```csharp
private byte[] DGData;
```
#### Field Value
[System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
