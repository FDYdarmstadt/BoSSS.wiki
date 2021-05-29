#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IParallelization](IParallelization.md 'BoSSS.Foundation.Grid.IParallelization')
## IParallelization.SendCommLists Property
Local cell indices (only border cells) which must be send to  
other processors; for each processor, the communication list is  
stored in ascending order.  
```csharp
int[][] SendCommLists { get; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
### Remarks
- 1st index: target processor; if the 'p'-th entry is null, there is no communication with processor 'p'  
- 2nd index: enumeration;  
- content: local cell index  
