#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.Coordinates Property
DG coordinates of this field;  
```csharp
public abstract ilPSP.Utils.IMatrix Coordinates { get; }
```
#### Property Value
[ilPSP.Utils.IMatrix](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.Utils.IMatrix 'ilPSP.Utils.IMatrix')
### Remarks
Indices:  
<list type="bullet">
  <item>1st index/row index: local cell index;</item>
  <item>
                    2nd index/column index: basis function index, corresponds with the order 
                    of polynomials
                    in the associated <see cref="P:BoSSS.Foundation.DGField.Basis" />, <see cref="P:BoSSS.Foundation.DGField.Basis" />.
              </item>
</list>
