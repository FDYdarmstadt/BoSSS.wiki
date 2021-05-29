#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[Element](Element.md 'BoSSS.Foundation.Grid.Classic.Element')
## Element.TransformationParams Field
Parameters for the transformation from reference to physical domain.  
```csharp
public MultidimensionalArray TransformationParams;
```
#### Field Value
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')
### Remarks
<list type="bullet">
  <item>
                 1st index: interpolation node in physical coordinates
               </item>
  <item>
                 2nd index: spatial direction (0 is x, 1 is y, ...)
               </item>
</list>
