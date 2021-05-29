#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements').[RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement')
## RefElement.GetEmbeddedFaceTrafo(int) Method
returns an affine-linear transformation which transforms from the  
local coordinate system of the [FaceIndex](RefElement_GetEmbeddedFaceTrafo_mbeC2BXA0mCjNYaUB2KhMg.md#BoSSS_Foundation_Grid_RefElements_RefElement_GetEmbeddedFaceTrafo(int)_FaceIndex 'BoSSS.Foundation.Grid.RefElements.RefElement.GetEmbeddedFaceTrafo(int).FaceIndex')-th face  
to the local coordinate system of the simplex.  
```csharp
public BoSSS.Platform.LinAlg.AffineTrafo GetEmbeddedFaceTrafo(int FaceIndex);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_GetEmbeddedFaceTrafo(int)_FaceIndex'></a>
`FaceIndex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[BoSSS.Platform.LinAlg.AffineTrafo](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Platform.LinAlg.AffineTrafo 'BoSSS.Platform.LinAlg.AffineTrafo')  
### Remarks
Let D be the spatial dimension of the simplex, then the spatial  
dimension of the face is D-1; but, for the transformation, the face  
coordinate system is embedded into  
\f$ \mathbb{R}^{D}\f$  and we additionally map  
the D-th standard basis vector to  
\f$ \vec{c}_e + \vec{n}_e\f$  (center of edge  
\f$ e\f$  plus normal), i.e.  
\f$   
\mathbb{R}^{D} \ni (0,\ldots,0,1) \mapsto \vec{c}_e + \vec{n}_e  
\f$ .  
