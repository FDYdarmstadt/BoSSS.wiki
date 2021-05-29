#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature.NonLin](BoSSS_Foundation_Quadrature_NonLin.md 'BoSSS.Foundation.Quadrature.NonLin').[NECQuadratureEdge](NECQuadratureEdge.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureEdge')
## NECQuadratureEdge.PeriodicVectorTrafo Enum
Feature to support non-parallel periodic boundaries, e.g. cake-pies of rotational symmetrical domains.  
These must be integrated in two passes, one for the IN and one for the OUT-cell of the respective periodic edges.  
In both passes, a different (inverse) transformation is applied onto vector and normal fields.  
```csharp
public enum NECQuadratureEdge.PeriodicVectorTrafo

```
#### Fields
<a name='BoSSS_Foundation_Quadrature_NonLin_NECQuadratureEdge_PeriodicVectorTrafo_bck'></a>
`bck` 2  
writes to the IN-cell, no contribution to OUT-cell  
  
<a name='BoSSS_Foundation_Quadrature_NonLin_NECQuadratureEdge_PeriodicVectorTrafo_fwd'></a>
`fwd` 1  
writes to the OUT-cell, no contribution to IN-cell  
  
<a name='BoSSS_Foundation_Quadrature_NonLin_NECQuadratureEdge_PeriodicVectorTrafo_nix'></a>
`nix` 0  
Periodic vector transform turned off.  
Can also be used for parallel periodic boundaries which do **not** require vector transformations.  
  
