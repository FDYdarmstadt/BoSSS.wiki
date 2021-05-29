#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid')
## Polynomial Class
Just from its name, you might guess what this class is good for.  
```csharp
public sealed class Polynomial :
System.IComparable<BoSSS.Foundation.Grid.Polynomial>,
System.ICloneable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Polynomial  

Implements [System.IComparable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IComparable-1 'System.IComparable`1')[Polynomial](Polynomial.md 'BoSSS.Foundation.Grid.Polynomial')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IComparable-1 'System.IComparable`1'), [System.ICloneable](https://docs.microsoft.com/en-us/dotnet/api/System.ICloneable 'System.ICloneable')  

| Constructors | |
| :--- | :--- |
| [Polynomial()](Polynomial_Polynomial().md 'BoSSS.Foundation.Grid.Polynomial.Polynomial()') | Obsolete.<br/> |
| [Polynomial(Guid)](Polynomial__ctor_iymHx_7KKFZWCrvZoiUQZA.md 'BoSSS.Foundation.Grid.Polynomial.Polynomial(System.Guid)') | Obsolete. The polynomial GUID is no longer used.<br/> |

| Fields | |
| :--- | :--- |
| [Coeff](Polynomial_Coeff.md 'BoSSS.Foundation.Grid.Polynomial.Coeff') | Polynomial coefficients;<br/>The polynomial value at point (x,y) is evaluated as the sum <br/>[Coeff](Polynomial_Coeff.md 'BoSSS.Foundation.Grid.Polynomial.Coeff')[i]*x^[Exponents](Polynomial_Exponents.md 'BoSSS.Foundation.Grid.Polynomial.Exponents')[i,0]*y^[Exponents](Polynomial_Exponents.md 'BoSSS.Foundation.Grid.Polynomial.Exponents')[i,1]<br/>over all i.<br/> |
| [Exponents](Polynomial_Exponents.md 'BoSSS.Foundation.Grid.Polynomial.Exponents') | 1st index: Coefficient index; 2nd index: spatial dimension index;<br/>See [Coeff](Polynomial_Coeff.md 'BoSSS.Foundation.Grid.Polynomial.Coeff') for further information;<br/> |

| Properties | |
| :--- | :--- |
| [AbsoluteDegree](Polynomial_AbsoluteDegree.md 'BoSSS.Foundation.Grid.Polynomial.AbsoluteDegree') | polynomial degree<br/> |
| [SpatialDimension](Polynomial_SpatialDimension.md 'BoSSS.Foundation.Grid.Polynomial.SpatialDimension') | 2 for polynomials in x,y and 3 for polynomials in x,y,z;<br/> |

| Methods | |
| :--- | :--- |
| [AddCoeff(double, int[])](Polynomial_AddCoeff_KySvVpw1GUYs4+ojBeKjZw.md 'BoSSS.Foundation.Grid.Polynomial.AddCoeff(double, int[])') | adds a coefficient/exponent pair to this polynomial<br/> |
| [Clone()](Polynomial_Clone().md 'BoSSS.Foundation.Grid.Polynomial.Clone()') | cloning<br/> |
| [CloneAs()](Polynomial_CloneAs().md 'BoSSS.Foundation.Grid.Polynomial.CloneAs()') | type-safe cloning<br/> |
| [CompareTo(Polynomial)](Polynomial_CompareTo_Nf0Ezhx9yu6EAvOISi0zmA.md 'BoSSS.Foundation.Grid.Polynomial.CompareTo(BoSSS.Foundation.Grid.Polynomial)') | compares according to polynomial [AbsoluteDegree](Polynomial_AbsoluteDegree.md 'BoSSS.Foundation.Grid.Polynomial.AbsoluteDegree');<br/> |
| [Derive(int[])](Polynomial_Derive_Ff_p4tK0s_PsBV5lmW3xZg.md 'BoSSS.Foundation.Grid.Polynomial.Derive(int[])') | Returns a derivative of this polynomial.<br/> |
| [DeriveMonomial(int[], int[])](Polynomial_DeriveMonomial_A0fnM_LS1HLvi7vNxwYvWg.md 'BoSSS.Foundation.Grid.Polynomial.DeriveMonomial(int[], int[])') | Computes the derivative of a monomial.<br/> |
| [Equals(object)](Polynomial_Equals_R+e2MhG13slD8hn8eWqsVg.md 'BoSSS.Foundation.Grid.Polynomial.Equals(object)') | If all exponents and coefficients are the same, two polynomials are equal.<br/> |
| [Evaluate(MultidimensionalArray, NodeSet)](Polynomial_Evaluate_41XTauTWaf9RB9TaGEo8hQ.md 'BoSSS.Foundation.Grid.Polynomial.Evaluate(ilPSP.MultidimensionalArray, BoSSS.Foundation.NodeSet)') | A vectorized evaluation of this polynomial at specific nodes.<br/> |
| [GetCoefficientIndex(int[])](Polynomial_GetCoefficientIndex_KtB9_Y5ksFwR258Fe5MF8g.md 'BoSSS.Foundation.Grid.Polynomial.GetCoefficientIndex(int[])') | returns the coefficient index (index into [Coeff](Polynomial_Coeff.md 'BoSSS.Foundation.Grid.Polynomial.Coeff')) for a specific exponent.<br/> |
| [GetHashCode()](Polynomial_GetHashCode().md 'BoSSS.Foundation.Grid.Polynomial.GetHashCode()') | Hash code based on the exponents.<br/> |
| [MultiplyByMonomial(int[], double)](Polynomial_MultiplyByMonomial_KcE4_DCAp6gl95t2+VU9xg.md 'BoSSS.Foundation.Grid.Polynomial.MultiplyByMonomial(int[], double)') | multiplies this polynomial with a monomial expression<br/> |
| [ToString()](Polynomial_ToString().md 'BoSSS.Foundation.Grid.Polynomial.ToString()') | nice formatting<br/> |

| Operators | |
| :--- | :--- |
| [operator +(Polynomial, Polynomial)](Polynomial_op_Addition_b0NczM6jkNMKJokjtD1o6w.md 'BoSSS.Foundation.Grid.Polynomial.op_Addition(BoSSS.Foundation.Grid.Polynomial, BoSSS.Foundation.Grid.Polynomial)') | Calculates the sum of [p](Polynomial_op_Addition_b0NczM6jkNMKJokjtD1o6w.md#BoSSS_Foundation_Grid_Polynomial_op_Addition(BoSSS_Foundation_Grid_Polynomial_BoSSS_Foundation_Grid_Polynomial)_p 'BoSSS.Foundation.Grid.Polynomial.op_Addition(BoSSS.Foundation.Grid.Polynomial, BoSSS.Foundation.Grid.Polynomial).p') and [q](Polynomial_op_Addition_b0NczM6jkNMKJokjtD1o6w.md#BoSSS_Foundation_Grid_Polynomial_op_Addition(BoSSS_Foundation_Grid_Polynomial_BoSSS_Foundation_Grid_Polynomial)_q 'BoSSS.Foundation.Grid.Polynomial.op_Addition(BoSSS.Foundation.Grid.Polynomial, BoSSS.Foundation.Grid.Polynomial).q') |
| [operator *(Polynomial, Polynomial)](Polynomial_op_Multiply_p0rZELl83Uev5ayoe4UhKw.md 'BoSSS.Foundation.Grid.Polynomial.op_Multiply(BoSSS.Foundation.Grid.Polynomial, BoSSS.Foundation.Grid.Polynomial)') | Symbolic multiplication of two polynomials<br/> |
| [operator *(Polynomial, double)](Polynomial_op_Multiply_+gVj9rgWE+EbXcmiaG9oSg.md 'BoSSS.Foundation.Grid.Polynomial.op_Multiply(BoSSS.Foundation.Grid.Polynomial, double)') | Creates a new polynomial by multiplying the given polynomial by [scale](Polynomial_op_Multiply_+gVj9rgWE+EbXcmiaG9oSg.md#BoSSS_Foundation_Grid_Polynomial_op_Multiply(BoSSS_Foundation_Grid_Polynomial_double)_scale 'BoSSS.Foundation.Grid.Polynomial.op_Multiply(BoSSS.Foundation.Grid.Polynomial, double).scale') |
| [operator *(double, Polynomial)](Polynomial_op_Multiply_j+PVhS5xCSqcETWQzI71_w.md 'BoSSS.Foundation.Grid.Polynomial.op_Multiply(double, BoSSS.Foundation.Grid.Polynomial)') | Creates a new polynomial by multiplying the given polynomial by [scale](Polynomial_op_Multiply_j+PVhS5xCSqcETWQzI71_w.md#BoSSS_Foundation_Grid_Polynomial_op_Multiply(double_BoSSS_Foundation_Grid_Polynomial)_scale 'BoSSS.Foundation.Grid.Polynomial.op_Multiply(double, BoSSS.Foundation.Grid.Polynomial).scale') |
| [operator -(Polynomial, Polynomial)](Polynomial_op_Subtraction_96INi+XIjyTPL5vMzsQfEg.md 'BoSSS.Foundation.Grid.Polynomial.op_Subtraction(BoSSS.Foundation.Grid.Polynomial, BoSSS.Foundation.Grid.Polynomial)') | Calculates the difference between [p](Polynomial_op_Subtraction_96INi+XIjyTPL5vMzsQfEg.md#BoSSS_Foundation_Grid_Polynomial_op_Subtraction(BoSSS_Foundation_Grid_Polynomial_BoSSS_Foundation_Grid_Polynomial)_p 'BoSSS.Foundation.Grid.Polynomial.op_Subtraction(BoSSS.Foundation.Grid.Polynomial, BoSSS.Foundation.Grid.Polynomial).p') and<br/>[q](Polynomial_op_Subtraction_96INi+XIjyTPL5vMzsQfEg.md#BoSSS_Foundation_Grid_Polynomial_op_Subtraction(BoSSS_Foundation_Grid_Polynomial_BoSSS_Foundation_Grid_Polynomial)_q 'BoSSS.Foundation.Grid.Polynomial.op_Subtraction(BoSSS.Foundation.Grid.Polynomial, BoSSS.Foundation.Grid.Polynomial).q') |
| [operator -(Polynomial)](Polynomial_op_UnaryNegation_c2u2y7IbUaiebpe_gTRMEg.md 'BoSSS.Foundation.Grid.Polynomial.op_UnaryNegation(BoSSS.Foundation.Grid.Polynomial)') | Creates a new polynomial by multiplying the given polynomial by -1<br/> |
