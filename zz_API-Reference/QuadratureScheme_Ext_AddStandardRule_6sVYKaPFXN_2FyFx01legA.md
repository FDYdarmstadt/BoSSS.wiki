#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[QuadratureScheme_Ext](QuadratureScheme_Ext.md 'BoSSS.Foundation.Quadrature.QuadratureScheme_Ext')
## QuadratureScheme_Ext.AddStandardRule&lt;R,TDomain&gt;(R, RefElement, TDomain) Method
adds a standard (Gaussian) quadrature rule to the quadrature scheme [scheme](QuadratureScheme_Ext_AddStandardRule_6sVYKaPFXN_2FyFx01legA.md#BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddStandardRule_R_TDomain_(R_BoSSS_Foundation_Grid_RefElements_RefElement_TDomain)_scheme 'BoSSS.Foundation.Quadrature.QuadratureScheme_Ext.AddStandardRule&lt;R,TDomain&gt;(R, BoSSS.Foundation.Grid.RefElements.RefElement, TDomain).scheme');  
the actual order of the quadrature rule will be determined by the order which is passed   
at the scheme compilation (see [Compile(IGridData, int)](QuadratureScheme_TQuadRule_TDomain__Compile_ldleghGEu3N2OImHVXIFYg.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.Compile(BoSSS.Foundation.Grid.IGridData, int)'));  
```csharp
public static R AddStandardRule<R,TDomain>(this R scheme, BoSSS.Foundation.Grid.RefElements.RefElement s, TDomain domain)
    where R : BoSSS.Foundation.Quadrature.QuadratureScheme<BoSSS.Foundation.Quadrature.QuadRule, TDomain>
    where TDomain : BoSSS.Foundation.Grid.ExecutionMask;
```
#### Type parameters
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddStandardRule_R_TDomain_(R_BoSSS_Foundation_Grid_RefElements_RefElement_TDomain)_R'></a>
`R`  
  
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddStandardRule_R_TDomain_(R_BoSSS_Foundation_Grid_RefElements_RefElement_TDomain)_TDomain'></a>
`TDomain`  
  
#### Parameters
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddStandardRule_R_TDomain_(R_BoSSS_Foundation_Grid_RefElements_RefElement_TDomain)_scheme'></a>
`scheme` [R](QuadratureScheme_Ext_AddStandardRule_6sVYKaPFXN_2FyFx01legA.md#BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddStandardRule_R_TDomain_(R_BoSSS_Foundation_Grid_RefElements_RefElement_TDomain)_R 'BoSSS.Foundation.Quadrature.QuadratureScheme_Ext.AddStandardRule&lt;R,TDomain&gt;(R, BoSSS.Foundation.Grid.RefElements.RefElement, TDomain).R')  
  
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddStandardRule_R_TDomain_(R_BoSSS_Foundation_Grid_RefElements_RefElement_TDomain)_s'></a>
`s` [RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement')  
  
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddStandardRule_R_TDomain_(R_BoSSS_Foundation_Grid_RefElements_RefElement_TDomain)_domain'></a>
`domain` [TDomain](QuadratureScheme_Ext_AddStandardRule_6sVYKaPFXN_2FyFx01legA.md#BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddStandardRule_R_TDomain_(R_BoSSS_Foundation_Grid_RefElements_RefElement_TDomain)_TDomain 'BoSSS.Foundation.Quadrature.QuadratureScheme_Ext.AddStandardRule&lt;R,TDomain&gt;(R, BoSSS.Foundation.Grid.RefElements.RefElement, TDomain).TDomain')  
  
#### Returns
[R](QuadratureScheme_Ext_AddStandardRule_6sVYKaPFXN_2FyFx01legA.md#BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddStandardRule_R_TDomain_(R_BoSSS_Foundation_Grid_RefElements_RefElement_TDomain)_R 'BoSSS.Foundation.Quadrature.QuadratureScheme_Ext.AddStandardRule&lt;R,TDomain&gt;(R, BoSSS.Foundation.Grid.RefElements.RefElement, TDomain).R')  
