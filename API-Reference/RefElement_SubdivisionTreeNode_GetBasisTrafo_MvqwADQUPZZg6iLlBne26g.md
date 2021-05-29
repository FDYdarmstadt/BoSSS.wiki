#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements').[RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement').[SubdivisionTreeNode](RefElement_SubdivisionTreeNode.md 'BoSSS.Foundation.Grid.RefElements.RefElement.SubdivisionTreeNode')
## RefElement.SubdivisionTreeNode.GetBasisTrafo(int) Method
Computes a transformation matrix \f$ A \f$, which expresses the orthonormal polynomials in the root of the subdivision tree,  
\f$ \underline{\phi}^{\text{root}} \f$, in terms of the orthonormal polynomials in this leaf, \f$ \underline{\phi}^{\text{leaf}} \f$,  
i.e.  
\f[  
  \underline{\phi}^{\text{root}} = \underline{\phi}^{\text{leaf}} A .  
\f]  
```csharp
public ilPSP.MultidimensionalArray GetBasisTrafo(int p);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_SubdivisionTreeNode_GetBasisTrafo(int)_p'></a>
`p` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Polynomial degree.
  
#### Returns
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
the transformation matrix, which is upper-triangular.  
