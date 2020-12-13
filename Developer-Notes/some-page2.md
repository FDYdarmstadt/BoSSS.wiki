This is another page for wiki tests

```math
  \int_\Omega \sin(x) dx
```

## Code in some tilte: `IEdgeForm_UxV`

A bi-linear form of the type
```math 
        a(U,v) = \sum_{l} \oint_{\Gamma_{\mathrm{int}}} 
                  u^\mathrm{in}_l  {f}_{0 \ 0 \ l}(\vec{x}) v^\mathrm{in} 
                + u^\mathrm{in}_l  {f}_{0 \ 1 \ l}(\vec{x}) v^\mathrm{out} 
                + u^\mathrm{out}_l {f}_{1 \ 0 \ l}(\vec{x}) v^\mathrm{in} 
                + u^\mathrm{out}_l {f}_{1 \ 1 \ l}(\vec{x}) v^\mathrm{out} 
                \ \mathrm{dS}
             +
              \sum_{l} \oint_{\partial \Omega} 
                  u^\mathrm{in}_\gamma {f}_{0 \ 0 \ l}(\vec{x}) v^\mathrm{in} 
               \ \mathrm{dS}          
```
where <em>v</em> denotes the test function (corresponds to co-domain variable) and 
 \f$ U = (u_0, \ldots, u_{L-1} ) \f$  denotes the trial functions (correspond to domain variable, defined by the 
argument ordering [IEquationComponent.ArgumentOrdering](nix).


