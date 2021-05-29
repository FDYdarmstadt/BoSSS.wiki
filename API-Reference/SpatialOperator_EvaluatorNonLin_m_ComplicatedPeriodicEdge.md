#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator').[EvaluatorNonLin](SpatialOperator_EvaluatorNonLin.md 'BoSSS.Foundation.SpatialOperator.EvaluatorNonLin')
## SpatialOperator.EvaluatorNonLin.m_ComplicatedPeriodicEdge Field
If the grid contains some periodic boundaries which are not parallel (e.g. some cake-pie-subsection of a rotational domain)  
periodicity required additional transformations/rotations of vectors for **both** sides of the periodic edge;  
Furthermore, these rotations are different (inverse) for the in- and the out-edge,   
therefore the contribution to the out-cell is computed in a second pass, by this integrator.  
```csharp
private NECQuadratureEdge m_ComplicatedPeriodicEdge;
```
#### Field Value
[NECQuadratureEdge](NECQuadratureEdge.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureEdge')
