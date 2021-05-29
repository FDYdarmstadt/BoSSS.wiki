#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData').[CellData](GridData_CellData.md 'BoSSS.Foundation.Grid.Classic.GridData.CellData')
## GridData.CellData.cj Field
An inverse length scale (dimension is one-over-length, resp. area over volume)  
for each cell <em>j</em> this is  
\f[   
c_j = frac{Area(\partial K_j \\ \partial \Omega) \cdot 0.5 + Area(\partial K_j \cap \partial \Omega)}{Volume(K_j)},  
\f]  
where \f$ K_j \f$ is the cell an  
\f$ \Omega \f$ is the whole computational  
domain.  
```csharp
public MultidimensionalArray cj;
```
#### Field Value
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')
### Remarks
Needed for Interior Penalty method, for the Poisson equation    
penalty parameter according to:  
An explicit expression for the penalty parameter of the  
interior penalty method,  
K. Shahbazi, J. of Comp. Phys. 205 (2004) 401-407,  
look at formula (7).  
