#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[CommonParams](CommonParams.md 'BoSSS.Foundation.CommonParams')
## CommonParams.EdgeTag Field
edge tag for the respective edge (see [BoSSS.Foundation.Grid.GridData.EdgeData.EdgeTags](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Foundation.Grid.GridData.EdgeData.EdgeTags 'BoSSS.Foundation.Grid.GridData.EdgeData.EdgeTags'))  
For interior edges, this is   
- equal to 0 on ordinary edges  
- greater or equal to [FIRST_PERIODIC_BC_TAG](GridCommons_FIRST_PERIODIC_BC_TAG.md 'BoSSS.Foundation.Grid.Classic.GridCommons.FIRST_PERIODIC_BC_TAG') on periodic edges  
```csharp
public byte EdgeTag;
```
#### Field Value
[System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')
