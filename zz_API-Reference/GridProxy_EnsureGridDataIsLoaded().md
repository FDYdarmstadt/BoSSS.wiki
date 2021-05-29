#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[GridProxy](GridProxy.md 'BoSSS.Foundation.IO.GridProxy')
## GridProxy.EnsureGridDataIsLoaded() Method
If [gridDataLoaded](GridProxy_gridDataLoaded.md 'BoSSS.Foundation.IO.GridProxy.gridDataLoaded') is false, uses  
[LoadGridData(IGrid)](IDatabaseDriver_LoadGridData_bf5mNZvcqwI9K5L4Cz3mQg.md 'BoSSS.Foundation.IO.IDatabaseDriver.LoadGridData(BoSSS.Foundation.Grid.IGrid)') to load the actual cell  
data. Note that this is an expensive operation.  
```csharp
private void EnsureGridDataIsLoaded();
```
