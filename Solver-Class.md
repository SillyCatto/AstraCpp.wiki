
## Methods

### Forward Substitution
Solves a lower triangular system using forward substitution. Given a lower triangular matrix \( L \) and a right-hand side vector \( b \), this function computes the solution vector \( x \) such that:

\[ Lx = b \]

```cpp
static Vector forward_sub(Matrix L, Vector b)
```

#### Parameters
- `L` (Matrix): A lower triangular matrix.
- `b` (Vector): The right-hand side vector.

#### Returns
- `Vector`: The solution vector \( x \).

#### Throws
- `astra::internals::exceptions::variable_and_value_number_mismatch` if the dimensions of \( L \) and \( b \) do not match.
- `astra::internals::exceptions::matrix_not_lower_triangular` if \( L \) is not a lower triangular matrix.

---

### Backward Substitution

Solves an upper triangular system using backward substitution. Given an upper triangular matrix \( U \) and a right-hand side vector \( b \), this function computes the solution vector \( x \) such that:

\[ Ux = b \]

```cpp
static Vector backward_sub(Matrix U, Vector b)
```

#### Parameters
- `U` (Matrix): An upper triangular matrix.
- `b` (Vector): The right-hand side vector.

#### Returns
- `Vector`: The solution vector \( x \).

#### Throws
- `astra::internals::exceptions::variable_and_value_number_mismatch` if the dimensions of \( U \) and \( b \) do not match.
- `astra::internals::exceptions::matrix_not_upper_triangular` if \( U \) is not an upper triangular matrix.

---

### Solve linear system of equations

Solves a linear system \( Ax = b \) using LU decomposition.\
Steps:
- \(Ax = b\)
- Decompose \( A = LU\) using PLU decomposition
- Replacing \(A\), we get \(LUx = b\)
- Let, \(Ux = y\)
- Replacing \(Ux\), we get \(Ly = b\)
- then solves for \( x \) by first performing forward substitution on \( L \) then backward substitution on \( U \).
```cpp
static Vector solve(Matrix A, Vector b)
```
#### Parameters
- `A` (Matrix): A square matrix representing the coefficients of the system.
- `b` (Vector): The right-hand side vector.

#### Returns
- `Vector`: The solution vector \( x \).

#### Throws
- `astra::internals::exceptions::non_square_matrix` if \( A \) is not square.
- `astra::internals::exceptions::variable_and_value_number_mismatch` if the dimensions of \( A \) and \( b \) do not match.

#### Example Usage:
```cpp
/*
we have the linear equations:
1x + 2y - 1z + 5w = 22  
3x + 6y - 3z - 2w = -2  
7x - 5y + 3z - 1w = 2 
5x + 10y + 2z - 7w = 3
*/

astra::Matrix coeff_mat(4, 4,
    {
        1, 2, -1, 5,
        3, 6, -3, -2,
        7, -5, 3, -1,
        5, 10, 2, -7
    }

);

astra::Vector constants{22, -2, 2, 3};

auto res = astra::Solver::solve(coeff_mat, constants);

std::cout << "Solution:\n";
std::cout << res;
```

---

