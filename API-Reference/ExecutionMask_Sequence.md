#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[ExecutionMask](ExecutionMask.md 'BoSSS.Foundation.Grid.ExecutionMask')
## ExecutionMask.Sequence Field
Main storage entity of this class. Encoding:   
<list type="bullet">
  <item>
              entry <em>i</em> is positive number <em>v</em>:
              A <see cref="T:BoSSS.Foundation.Grid.Chunk" /> with <see cref="F:BoSSS.Foundation.Grid.Chunk.i0" />==<em>v</em>-1 and
              <see cref="F:BoSSS.Foundation.Grid.Chunk.Len" />==1;
             </item>
  <item>
              entry <em>i</em> is negative number <em>v</em>:
              A <see cref="T:BoSSS.Foundation.Grid.Chunk" /> with <see cref="F:BoSSS.Foundation.Grid.Chunk.i0" />== -<em>v</em>-1 and
              <see cref="F:BoSSS.Foundation.Grid.Chunk.Len" />==<see cref="F:BoSSS.Foundation.Grid.ExecutionMask.Sequence" />[<em>i</em>+1];
             </item>
</list>
```csharp
protected int[] Sequence;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
