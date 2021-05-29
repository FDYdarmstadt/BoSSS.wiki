#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData').[EdgeData](GridData_EdgeData.md 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData')
## GridData.EdgeData.SqrtGramian Property
For each edge that is affine-linear (i.e. [Info](GridData_EdgeData_Info.md 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData.Info')[e]  
& [EdgeIsAffineLinear](EdgeInfo.md#BoSSS_Foundation_Grid_EdgeInfo_EdgeIsAffineLinear 'BoSSS.Foundation.Grid.EdgeInfo.EdgeIsAffineLinear') != 0), the  
square root of the Gram determinant; NaN for nonlinear edges.<br />  
1st index: local edge index;  
```csharp
public ilPSP.MultidimensionalArray SqrtGramian { get; set; }
```
#### Property Value
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')

Implements [SqrtGramian](IGeometricalEdgeData_SqrtGramian.md 'BoSSS.Foundation.Grid.IGeometricalEdgeData.SqrtGramian')  
### Remarks
Let be   
\f[   
  \mathbb{R}^{D-1}   
    \ni \vec{\xi}   
      \mapsto  
        \gamma(\vec{\xi}) \in  
          \mathbb{R}^{D-1}  
\f]  
the mapping from the edge coordinate system to the physical coordinate system.  
Then the integral of \f$  f \f$  over the edge   
\f$ \gamma(K_\textrm{ref}) \f$   
is given as   
\f[   
  \int_{\vec{x} \in \gamma(K_\textrm{ref})} f(\vec{x}) \ \textrm{dS}  
  =  
  \int_{\xi \in K_\textrm{ref}} f(\gamma(\xi)) g(\vec{\xi}) \ \textrm{d} \vec{\xi}  
\f]  
with the square-root of the Gram determinant  
\f[   
  g(\vec{xi}) = \sqrt{   
     \textrm{det} ( (\partial \gamma)^T \cdot (\partial \gamma) )    
  }.  
\f]  
If the transformation   
\f$ \gamma \f$  
of the edge to the global coordinate system   
is affine-linear, the Jacobian   
\f$ \partial \gamma \f$  
is constant and   
\f$ g \f$  
can be precomputed.  
(see Analysis 2, Königsberger, Springer-Verlag 2000, pp. 343)  
