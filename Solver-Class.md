
## Methods

### Forward Substitution
Solves a lower triangular system using forward substitution. Given a lower triangular matrix $L$ and a right-hand side vector $b$, this function computes the solution vector $x$ such that:

$$Lx = b$$

```cpp
static Vector forward_sub(Matrix L, Vector b)
```

#### Parameters
- `L` (Matrix): A lower triangular matrix.
- `b` (Vector): The right-hand side vector.

#### Returns
- `Vector`: The solution vector $x$.

#### Throws
- `astra::internals::exceptions::variable_and_value_number_mismatch` if the dimensions of $L$ and $b$ do not match.
- `astra::internals::exceptions::matrix_not_lower_triangular` if $L$ is not a lower triangular matrix.

#### Example Usage:
```cpp
  astra::Matrix L(3, 3, {1, 0, 0,
                         2, 3, 0,
                         4, 5, 6});  // Lower triangular matrix

  astra::Vector b{3, 9, 15};  // Right-hand side vector

  astra::Vector x = astra::Solver::forward_sub(L, b);

  std::cout << "Solution for Lx = b:\n" << x << std::endl;
```

---

### Backward Substitution

Solves an upper triangular system using backward substitution. Given an upper triangular matrix $U$ and a right-hand side vector $b$, this function computes the solution vector $x$ such that:

$$Ux = b$$

```cpp
static Vector backward_sub(Matrix U, Vector b)
```

#### Parameters
- `U` (Matrix): An upper triangular matrix.
- `b` (Vector): The right-hand side vector.

#### Returns
- `Vector`: The solution vector $x$.

#### Throws
- `astra::internals::exceptions::variable_and_value_number_mismatch` if the dimensions of $U$ and $b$ do not match.
- `astra::internals::exceptions::matrix_not_upper_triangular` if $U$ is not an upper triangular matrix.

#### Example Usage:
```cpp
  astra::Matrix U(3, 3, {2, 3, 4,
                         0, 5, 6,
                         0, 0, 7});  // Upper triangular matrix

  astra::Vector b{14, 30, 21};  // Right-hand side vector

  astra::Vector x = astra::Solver::backward_sub(U, b);

  std::cout << "Solution for Ux = b:\n" << x << std::endl;
```

---

### Solve linear system of equations

Solves a linear system $Ax = b$ using LU decomposition.

#### Solution Approach:
1. **Check for system type** based on matrix ranks:
   - **Unique Solution**: $\text{rank}(A) = \text{rank}([A | b]) = n$
   - **Infinite Solutions**: $\text{rank}(A) = \text{rank}([A | b]) < n$
   - **No Solution**: $\text{rank}(A) < \text{rank}([A | b])$

2. If a unique solution exists:
   - **Perform PLU decomposition** to obtain $PA = LU$.
   - Solve for $x$ using **forward substitution** $( Ly = Pb )$ and **backward substitution** $( Ux = y )$.

        Steps:
        - $Ax = b$
        - Decompose $A = LU$ using PLU decomposition
        - Replacing $A$, we get $LUx = b$
        - Let, $Ux = y$
        - Replacing $Ux$, we get $Ly = b$
        - then solves for $x$ by first performing forward substitution on $L$ then backward substitution on $U$.
```cpp
static Vector solve(Matrix A, Vector b)
```
#### Parameters
- `A` (Matrix): A square matrix representing the coefficients of the system.
- `b` (Vector): The right-hand side vector.

#### Returns
- `Vector`: The solution vector $x$.

#### Throws
- **`astra::internals::exceptions::variable_and_value_number_mismatch`**
  Thrown if number of variables and constants are different, more specifically, the number of columns in $A$ does not match the size of $b$.
- **`astra::internals::exceptions::no_solution`**
  Thrown if the system is inconsistent $\text{rank}(A) < \text{rank}([A | b])$.
- **`astra::internals::exceptions::infinite_solutions`**
  Thrown if the system has infinitely many solutions $\text{rank}(A) = \text{rank}([A | b]) < n$.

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

