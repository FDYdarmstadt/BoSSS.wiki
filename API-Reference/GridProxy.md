#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO')
## GridProxy Class
A proxy for [GridCommons](GridCommons.md 'BoSSS.Foundation.Grid.Classic.GridCommons') objects that allows for lazy  
loading  
```csharp
public class GridProxy :
BoSSS.Foundation.IO.IGridInfo,
BoSSS.Foundation.IO.IDatabaseEntityInfo<BoSSS.Foundation.IO.IGridInfo>,
System.IEquatable<BoSSS.Foundation.IO.IGridInfo>
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GridProxy  

Implements [IGridInfo](IGridInfo.md 'BoSSS.Foundation.IO.IGridInfo'), [BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;](IDatabaseEntityInfo_T_.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;')[IGridInfo](IGridInfo.md 'BoSSS.Foundation.IO.IGridInfo')[&gt;](IDatabaseEntityInfo_T_.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;'), [System.IEquatable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')[IGridInfo](IGridInfo.md 'BoSSS.Foundation.IO.IGridInfo')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')  

| Constructors | |
| :--- | :--- |
| [GridProxy(Guid, IDatabaseInfo)](GridProxy__ctor_6_dP2UAMA5e9vJIaRG9sZA.md 'BoSSS.Foundation.IO.GridProxy.GridProxy(System.Guid, BoSSS.Foundation.IO.IDatabaseInfo)') | Creates a proxy for the grid with id [gridGuid](GridProxy__ctor_6_dP2UAMA5e9vJIaRG9sZA.md#BoSSS_Foundation_IO_GridProxy_GridProxy(System_Guid_BoSSS_Foundation_IO_IDatabaseInfo)_gridGuid 'BoSSS.Foundation.IO.GridProxy.GridProxy(System.Guid, BoSSS.Foundation.IO.IDatabaseInfo).gridGuid')<br/>within the given [database](GridProxy__ctor_6_dP2UAMA5e9vJIaRG9sZA.md#BoSSS_Foundation_IO_GridProxy_GridProxy(System_Guid_BoSSS_Foundation_IO_IDatabaseInfo)_database 'BoSSS.Foundation.IO.GridProxy.GridProxy(System.Guid, BoSSS.Foundation.IO.IDatabaseInfo).database') |

| Fields | |
| :--- | :--- |
| [gridDataLoaded](GridProxy_gridDataLoaded.md 'BoSSS.Foundation.IO.GridProxy.gridDataLoaded') | Indicates whether the grid data associated with<br/>[realGrid](GridProxy_realGrid.md 'BoSSS.Foundation.IO.GridProxy.realGrid') has already been loaded. Note that this can<br/>be different from<br/>[BoSSS.Platform.ExpirableLazy&lt;&gt;.IsValueCreated](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Platform.ExpirableLazy-1.IsValueCreated 'BoSSS.Platform.ExpirableLazy`1.IsValueCreated') |
| [realGrid](GridProxy_realGrid.md 'BoSSS.Foundation.IO.GridProxy.realGrid') | The real grid reflected by this object.<br/> |

| Properties | |
| :--- | :--- |
| [AllDataVectorIDs](GridProxy_AllDataVectorIDs.md 'BoSSS.Foundation.IO.GridProxy.AllDataVectorIDs') | %<br/> |
| [CreationTime](GridProxy_CreationTime.md 'BoSSS.Foundation.IO.GridProxy.CreationTime') | See [IGrid.CreationTime](https://docs.microsoft.com/en-us/dotnet/api/IGrid.CreationTime 'IGrid.CreationTime') |
| [Database](GridProxy_Database.md 'BoSSS.Foundation.IO.GridProxy.Database') | The associated database<br/> |
| [Description](GridProxy_Description.md 'BoSSS.Foundation.IO.GridProxy.Description') | Stupid thing about the dumb grid<br/> |
| [EdgeTagNames](GridProxy_EdgeTagNames.md 'BoSSS.Foundation.IO.GridProxy.EdgeTagNames') | Mapping between *edge tags* (numbers) and *edge tag names*.<br/> |
| [ID](GridProxy_ID.md 'BoSSS.Foundation.IO.GridProxy.ID') | The id of the grid.<br/> |
| [Name](GridProxy_Name.md 'BoSSS.Foundation.IO.GridProxy.Name') | See [IGrid.Name](https://docs.microsoft.com/en-us/dotnet/api/IGrid.Name 'IGrid.Name').<br/> |
| [NumberOfCells](GridProxy_NumberOfCells.md 'BoSSS.Foundation.IO.GridProxy.NumberOfCells') | See [IGrid.NumberOfCells](https://docs.microsoft.com/en-us/dotnet/api/IGrid.NumberOfCells 'IGrid.NumberOfCells') |
| [RealGrid](GridProxy_RealGrid.md 'BoSSS.Foundation.IO.GridProxy.RealGrid') | The real grid reflected by this object.<br/> |
| [SpatialDimension](GridProxy_SpatialDimension.md 'BoSSS.Foundation.IO.GridProxy.SpatialDimension') | See [IGrid.SpatialDimension](https://docs.microsoft.com/en-us/dotnet/api/IGrid.SpatialDimension 'IGrid.SpatialDimension') |
| [WriteTime](GridProxy_WriteTime.md 'BoSSS.Foundation.IO.GridProxy.WriteTime') | See [IGrid.WriteTime](https://docs.microsoft.com/en-us/dotnet/api/IGrid.WriteTime 'IGrid.WriteTime').<br/> |

| Methods | |
| :--- | :--- |
| [CopyFor(IDatabaseInfo)](GridProxy_CopyFor_h3XdiCGlkhMmjuGN8U8rvQ.md 'BoSSS.Foundation.IO.GridProxy.CopyFor(BoSSS.Foundation.IO.IDatabaseInfo)') | Creates a new grid proxy associated to database<br/>[targetDatabase](GridProxy_CopyFor_h3XdiCGlkhMmjuGN8U8rvQ.md#BoSSS_Foundation_IO_GridProxy_CopyFor(BoSSS_Foundation_IO_IDatabaseInfo)_targetDatabase 'BoSSS.Foundation.IO.GridProxy.CopyFor(BoSSS.Foundation.IO.IDatabaseInfo).targetDatabase').<br/> |
| [EnsureGridDataIsLoaded()](GridProxy_EnsureGridDataIsLoaded().md 'BoSSS.Foundation.IO.GridProxy.EnsureGridDataIsLoaded()') | If [gridDataLoaded](GridProxy_gridDataLoaded.md 'BoSSS.Foundation.IO.GridProxy.gridDataLoaded') is false, uses<br/>[LoadGridData(IGrid)](IDatabaseDriver_LoadGridData_bf5mNZvcqwI9K5L4Cz3mQg.md 'BoSSS.Foundation.IO.IDatabaseDriver.LoadGridData(BoSSS.Foundation.Grid.IGrid)') to load the actual cell<br/>data. Note that this is an expensive operation.<br/> |
| [Equals(IGridInfo)](GridProxy_Equals_qQ5CGK7EhonLzOVnImsQNw.md 'BoSSS.Foundation.IO.GridProxy.Equals(BoSSS.Foundation.IO.IGridInfo)') | See [IGrid.Equals(IGridInfo)](https://docs.microsoft.com/en-us/dotnet/api/IGrid.Equals#IGrid_Equals_IGridInfo_ 'IGrid.Equals(IGridInfo)') |
| [ToString()](GridProxy_ToString().md 'BoSSS.Foundation.IO.GridProxy.ToString()') | See [IGrid.ToString](https://docs.microsoft.com/en-us/dotnet/api/IGrid.ToString 'IGrid.ToString') |
