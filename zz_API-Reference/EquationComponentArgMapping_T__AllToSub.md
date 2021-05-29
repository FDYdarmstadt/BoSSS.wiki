#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature.FluxQuadCommon](BoSSS_Foundation_Quadrature_FluxQuadCommon.md 'BoSSS.Foundation.Quadrature.FluxQuadCommon').[EquationComponentArgMapping&lt;T&gt;](EquationComponentArgMapping_T_.md 'BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;T&gt;')
## EquationComponentArgMapping&lt;T&gt;.AllToSub Field
content: the index of a DG - field (global field index within the integrator)<br /><list type="bullet">
  <item> 1st index: equation component index; the order of the equation
                     components correlates, resp. is induced by <see cref="F:BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping`1.m_AllComponentsOfMyType" />;
              </item>
  <item> 2nd index: a field index, where the order of the fields is defined by 
                     <see cref="P:BoSSS.Foundation.IEquationComponent.ArgumentOrdering" />.
                     (equation-specific field index)
              </item>
</list>
```csharp
public int[,] AllToSub;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
