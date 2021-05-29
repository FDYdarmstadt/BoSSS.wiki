#### [BoSSS.Foundation](index.md 'index')
## BoSSS.Foundation.IO Namespace

| Classes | |
| :--- | :--- |
| [CellFieldDataSet](CellFieldDataSet.md 'BoSSS.Foundation.IO.CellFieldDataSet') | Items of the data-vector that is stored for one time-step; an instance<br/>of this class contains basically the DG coordinates of multiple DG<br/>fields, for one cell. <br/> |
| [DatabaseController](DatabaseController.md 'BoSSS.Foundation.IO.DatabaseController') | Manages operations on higher-level objects of a database,<br/>e.g. session and grid info objects, as opposed to the file-based<br/>operations in [IFileSystemDriver](IFileSystemDriver.md 'BoSSS.Foundation.IO.IFileSystemDriver') |
| [DatabaseDriver](DatabaseDriver.md 'BoSSS.Foundation.IO.DatabaseDriver') | The (formerly called) IO-master provides storage access on an<br/>object-level (in comparison, [IFileSystemDriver](IFileSystemDriver.md 'BoSSS.Foundation.IO.IFileSystemDriver')-<br/>implementations provide IO on a stream-level), mainly by using<br/>serialization.<br/> |
| [DatabaseInfo](DatabaseInfo.md 'BoSSS.Foundation.IO.DatabaseInfo') | Standard implementation of a database info object.<br/> |
| [DatabaseUtils](DatabaseUtils.md 'BoSSS.Foundation.IO.DatabaseUtils') | Creation, Verification and Deletion of databases<br/> |
| [GridDatabaseDriver](GridDatabaseDriver.md 'BoSSS.Foundation.IO.GridDatabaseDriver') |  |
| [GridInitializationContext](GridInitializationContext.md 'BoSSS.Foundation.IO.GridInitializationContext') | A context for the initialization of objects for IO purposes. Its main<br/>purpose is the caching of objects such that they're not recreated or<br/>deserialized hundreds of times. This particular implementation has the<br/>scope of a grid object, i.e. it can be considered as a global cache for<br/>all objects living on the same grid.<br/> |
| [GridProxy](GridProxy.md 'BoSSS.Foundation.IO.GridProxy') | A proxy for [GridCommons](GridCommons.md 'BoSSS.Foundation.Grid.Classic.GridCommons') objects that allows for lazy<br/>loading<br/> |
| [Initializer&lt;T&gt;](Initializer_T_.md 'BoSSS.Foundation.IO.Initializer&lt;T&gt;') | Base class of all initializers that provides a default behavior for<br/>comparison operations.<br/> |
| [MPIProcess](MPIProcess.md 'BoSSS.Foundation.IO.MPIProcess') |  |
| [NullDatabaseController](NullDatabaseController.md 'BoSSS.Foundation.IO.NullDatabaseController') | A null object for [IDatabaseController](IDatabaseController.md 'BoSSS.Foundation.IO.IDatabaseController') |
| [NullDatabaseInfo](NullDatabaseInfo.md 'BoSSS.Foundation.IO.NullDatabaseInfo') | Null object for [IDatabaseInfo](IDatabaseInfo.md 'BoSSS.Foundation.IO.IDatabaseInfo') |
| [NullFileSystemDriver](NullFileSystemDriver.md 'BoSSS.Foundation.IO.NullFileSystemDriver') | Null object for [IFileSystemDriver](IFileSystemDriver.md 'BoSSS.Foundation.IO.IFileSystemDriver') |
| [Serializer](Serializer.md 'BoSSS.Foundation.IO.Serializer') |  |
| [SessionDatabaseDriver](SessionDatabaseDriver.md 'BoSSS.Foundation.IO.SessionDatabaseDriver') |  |
| [SessionInfo](SessionInfo.md 'BoSSS.Foundation.IO.SessionInfo') | Stores information about a session.<br/> |
| [SessionInfo.KeysDict](SessionInfo_KeysDict.md 'BoSSS.Foundation.IO.SessionInfo.KeysDict') | Custom (very-low-performance) dictionary for the [KeysAndQueries](SessionInfo_KeysAndQueries.md 'BoSSS.Foundation.IO.SessionInfo.KeysAndQueries')-property,<br/>triggers the serialization of the session info if something is changed.<br/> |
| [SessionProxy](SessionProxy.md 'BoSSS.Foundation.IO.SessionProxy') | A proxy for [SessionInfo](SessionInfo.md 'BoSSS.Foundation.IO.SessionInfo') objects that allows for lazy<br/>loading<br/> |
| [SessionProxy.NullSessionInfo](SessionProxy_NullSessionInfo.md 'BoSSS.Foundation.IO.SessionProxy.NullSessionInfo') | Null object that is used whenever loading a session fails.<br/> |
| [StandardFsDriver](StandardFsDriver.md 'BoSSS.Foundation.IO.StandardFsDriver') | IO driver for standard file systems;<br/> |
| [TimeStepDatabaseDriver](TimeStepDatabaseDriver.md 'BoSSS.Foundation.IO.TimeStepDatabaseDriver') |  |
| [TimestepInfo](TimestepInfo.md 'BoSSS.Foundation.IO.TimestepInfo') | Information about a single time-step<br/> |
| [TimestepInitializationContext](TimestepInitializationContext.md 'BoSSS.Foundation.IO.TimestepInitializationContext') | A context for the initialization of objects for IO purposes. Its main<br/>purpose is the caching of objects such that they're not recreated or<br/>deserialized hundreds of times. This particular implementation has the<br/>scope of a grid object, i.e. it can be considered as a global cache for<br/>all objects living on the same grid.<br/> |
| [TimestepProxy](TimestepProxy.md 'BoSSS.Foundation.IO.TimestepProxy') | A proxy for [TimestepInfo](TimestepInfo.md 'BoSSS.Foundation.IO.TimestepInfo') objects that allows for lazy<br/>loading<br/> |
| [Utils](Utils.md 'BoSSS.Foundation.IO.Utils') | Collection of random utility functions.<br/> |
| [VectorDataSerializer](VectorDataSerializer.md 'BoSSS.Foundation.IO.VectorDataSerializer') |  |
| [VectorDataSerializer.DistributedVectorHeader](VectorDataSerializer_DistributedVectorHeader.md 'BoSSS.Foundation.IO.VectorDataSerializer.DistributedVectorHeader') | header file for distributed stored vectors<br/> |

| Structs | |
| :--- | :--- |
| [PartialGuid](PartialGuid.md 'BoSSS.Foundation.IO.PartialGuid') | The first part of a full [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid'). Useful for the selection<br/>of objects without having to specify the full-length<br/>[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid').<br/> |
| [TimestepNumber](TimestepNumber.md 'BoSSS.Foundation.IO.TimestepNumber') | Represents a time-step number. The classical time-step index/number is<br/>represented by [MajorNumber](TimestepNumber_MajorNumber.md 'BoSSS.Foundation.IO.TimestepNumber.MajorNumber'). In order to handle inner<br/>iterations (and possibly inner iterations of inner iterations, and so<br/>on), an array of numbers can be used. For example, time-step 12 with<br/>solver iteration 2323 and sub-iteration 369 would be time-step number<br/>[12, 2323, 369].<br/> |

| Interfaces | |
| :--- | :--- |
| [IDatabaseController](IDatabaseController.md 'BoSSS.Foundation.IO.IDatabaseController') | Manages operations on higher-level objects of a database,<br/>e.g. session and grid info objects, as opposed to the file-based<br/>operations in [IFileSystemDriver](IFileSystemDriver.md 'BoSSS.Foundation.IO.IFileSystemDriver') |
| [IDatabaseDriver](IDatabaseDriver.md 'BoSSS.Foundation.IO.IDatabaseDriver') | interface definition of the database driver<br/> |
| [IDatabaseEntityInfo&lt;T&gt;](IDatabaseEntityInfo_T_.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;') | Common interface for all entities that can be saved to a database.<br/> |
| [IDatabaseInfo](IDatabaseInfo.md 'BoSSS.Foundation.IO.IDatabaseInfo') | Relevant information of a database object<br/> |
| [IFileSystemDriver](IFileSystemDriver.md 'BoSSS.Foundation.IO.IFileSystemDriver') | This interface is used by the IO master ([DatabaseDriver](DatabaseDriver.md 'BoSSS.Foundation.IO.DatabaseDriver')) to access some <br/>storage device which supports streaming.<br/> |
| [IGridInfo](IGridInfo.md 'BoSSS.Foundation.IO.IGridInfo') | Provides basic information about a grid.<br/>This interface serves as a kind of filter, providing only the information<br/>that is necessary for database-related operations.<br/> |
| [IInitializationContext](IInitializationContext.md 'BoSSS.Foundation.IO.IInitializationContext') | A context for the initialization of objects for IO purposes. Its main<br/>purpose is the caching of objects such that they're not recreated or<br/>deserialized hundreds of times.<br/> |
| [IInitializer&lt;T&gt;](IInitializer_T_.md 'BoSSS.Foundation.IO.IInitializer&lt;T&gt;') | Represents a type that is initializable during IO operations.<br/> |
| [ISessionInfo](ISessionInfo.md 'BoSSS.Foundation.IO.ISessionInfo') | Provides basic information about a session.<br/> |
| [ITimestepInfo](ITimestepInfo.md 'BoSSS.Foundation.IO.ITimestepInfo') | Information about a single time-step<br/> |
