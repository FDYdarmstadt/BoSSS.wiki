#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[Basis](Basis.md 'BoSSS.Foundation.Basis')
## Basis.Evaluate2ndDeriv(NodeSet) Method
A vectorized evaluation for the 2nd derivative, i.e. the Hessian, in reference coordinates: \f$ \partial^2_{\vec{\xi}} \phi_n \f$.  
```csharp
public ilPSP.MultidimensionalArray Evaluate2ndDeriv(BoSSS.Foundation.NodeSet Ns);
```
#### Parameters
<a name='BoSSS_Foundation_Basis_Evaluate2ndDeriv(BoSSS_Foundation_NodeSet)_Ns'></a>
`Ns` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
  
#### Returns
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
An array containing the value of the second derivatives of \f$ \phi_n \f$ at the nodes [Ns](Basis_Evaluate2ndDeriv_jR5ZAOvM1jCQ_DNXFVP4mg.md#BoSSS_Foundation_Basis_Evaluate2ndDeriv(BoSSS_Foundation_NodeSet)_Ns 'BoSSS.Foundation.Basis.Evaluate2ndDeriv(BoSSS.Foundation.NodeSet).Ns').  
<list type="bullet">
  <item>1st index: node index \f$ m \f$</item>
  <item>2nd index: polynomial index \f$ n \f$</item>
  <item>3rd index: spatial direction of 1st derivation, \f$ k \f$ </item>
  <item>4th index: spatial direction of 2nd derivation, \f$ l \f$ </item>
</list>  
The \f$ (m,n,k,l) \f$-th entry is equal to   
\f$ \frac{\partial}{\partial \xi_k} \frac{\partial}{\partial \xi_l} \phi_n (\vec{\xi}_m) \f$,  
where \f$ \vec{\xi}_m \f$ is the \f$ m \f$-th vector in the nodeset [Ns](Basis_Evaluate2ndDeriv_jR5ZAOvM1jCQ_DNXFVP4mg.md#BoSSS_Foundation_Basis_Evaluate2ndDeriv(BoSSS_Foundation_NodeSet)_Ns 'BoSSS.Foundation.Basis.Evaluate2ndDeriv(BoSSS.Foundation.NodeSet).Ns').  
