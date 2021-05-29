#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[TestingIO](TestingIO.md 'BoSSS.Foundation.TestingIO')
## TestingIO.ReferenceMPISize Property
The number of MPI course for the reference computation, typically 1 (single core).  
- (Reference mode): If the current MPI size is equal to this value, data from [CurrentData](TestingIO_CurrentData.md 'BoSSS.Foundation.TestingIO.CurrentData') is saved in file CSVfile .  
- (Comparison mode): If the current MPI size is different, data is loaded from file CSVfile into [ReferenceData](TestingIO_ReferenceData.md 'BoSSS.Foundation.TestingIO.ReferenceData')
```csharp
public int ReferenceMPISize { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
