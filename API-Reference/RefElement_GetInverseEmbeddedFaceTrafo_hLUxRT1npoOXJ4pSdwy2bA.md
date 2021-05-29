#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements').[RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement')
## RefElement.GetInverseEmbeddedFaceTrafo(int) Method
the transformation from the coordinate system of the simplex to  
the coordinate system of face [FaceIndex](RefElement_GetInverseEmbeddedFaceTrafo_hLUxRT1npoOXJ4pSdwy2bA.md#BoSSS_Foundation_Grid_RefElements_RefElement_GetInverseEmbeddedFaceTrafo(int)_FaceIndex 'BoSSS.Foundation.Grid.RefElements.RefElement.GetInverseEmbeddedFaceTrafo(int).FaceIndex').  
```csharp
public BoSSS.Platform.LinAlg.AffineTrafo GetInverseEmbeddedFaceTrafo(int FaceIndex);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_GetInverseEmbeddedFaceTrafo(int)_FaceIndex'></a>
`FaceIndex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[BoSSS.Platform.LinAlg.AffineTrafo](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Platform.LinAlg.AffineTrafo 'BoSSS.Platform.LinAlg.AffineTrafo')  
### Remarks
Let D be the spatial dimension of the simplex, then the spatial  
dimension of the face is D-1; but, for the transformation, the face  
coordinate system is embedded into  
\f$ \mathbb{R}^{D}\f$  and we additionally map  
\f$ \vec{c}_e + \vec{n}_e\f$  (center of edge  
\f$ e\f$  plus normal) to the D-th standard  
basis vector, i.e.  
\f$   
\vec{c}_e + \vec{n}_e \mapsto (0,\ldots,0,1) \in \mathbb{R}^{D}  
\f$ .  
