**Utility Class for Matrix Decompositions**\
Provides functions and utilities for matrix decompositions such as PA=LU.

```cpp
class Decomposer;
```

## Properties

### PLUResult Struct (Stores PA=LU Decomposition Results)
Holds the permutation matrix (P), lower triangular matrix (L), upper triangular matrix (U), and the number of row swaps (swaps).

```cpp
struct PLUResult;
```

#### Members:
- `P`: The permutation matrix.
- `L`: The lower triangular matrix.
- `U`: The upper triangular matrix.
- `swaps`: The number of row swaps performed.

## Constructors

### Construct an empty PLUResult struct.
Initializes `P`, `L`, and `U` as `size*size` zero matrix and sets swaps to zero.

```cpp
PLUResult(int size);
```

**Params:**
- `size`: The size of the square matrices P, L, and U.

**Example usage:**
```cpp
astra::Decomposer::PLUResult result(3); // Creates an empty 3x3 PLU decomposition result
```
---

### Construct a PLUResult with specified matrices and swaps
Initializes `P`, `L`, and `U` with the given matrices and sets the number of row swaps.

```cpp
PLUResult(const Matrix& p, const Matrix& l, const Matrix& u, int s);
```

**Params:**
- `p`: The permutation matrix.
- `l`: The lower triangular matrix.
- `u`: The upper triangular matrix.
- `s`: The number of row swaps performed.

**Example usage:**
```cpp
astra::Matrix P(3, 3), L(3, 3), U(3, 3);
astra::Decomposer::PLUResult result(P, L, U, 2); // Constructs PLUResult with given matrices and 2 swaps
```

## Methods

### PA=LU Decomposition
Performs PA=LU decomposition on a square matrix.

```cpp
static PLUResult palu(Matrix A);
```

**Returns:** A `PLUResult` struct containing `P`, `L`, `U`, and the number of swaps.

**Params:**
- `A`: The square matrix to decompose.

**Throws:**
- `astra::internals::exceptions::non_square_matrix` if `A` is not square.

**Example usage:**
```cpp
astra::Matrix A(3, 3, {4, 3, 2, 
                       3, 2, 1, 
                       2, 1, 1});
astra::Decomposer::PLUResult result = astra::Decomposer::palu(A);
// or simply:
auto result = astra::Decomposer::palu(A);
```

---

