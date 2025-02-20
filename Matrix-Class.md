## Properties

```cpp
private:
  int rows;
  int cols;
  int current_index;
  double* values
```

### rows
**Type:** `int`
Represents the number of rows in the matrix.

### cols
**Type:** `int`
Represents the number of columns in the matrix.

### current_index
**Type:** `int`
Tracks the current index for insertion operations.

### values
**Type:** `double*`
Pointer to the dynamically allocated array storing the matrix elements.

## Constructors

### Construct using number of rows and columns
Initializes a matrix with the specified number of rows and columns, with all elements set to zero.

```cpp
Matrix(int row, int col);
```
**Returns:** A matrix object with all elements initialized to zero.

**Params:**
- `row`: The number of rows in the matrix.
- `col`: The number of columns in the matrix.

**Throws:**
- `astra::internals::exceptions::invalid_size` if `row <= 0` or `col <= 0`.

**Example usage:**
```cpp
astra::Matrix m(3, 3); // Creates a 3x3 matrix with all elements set to 0.
```

### Construct using an array of values
Initializes a matrix with values from a given array.

```cpp
Matrix(int row, int col, const double values[]);
```
**Returns:** A matrix object initialized with the provided values.

**Params:**
- `row`: The number of rows in the matrix.
- `col`: The number of columns in the matrix.
- `values`: An array of values used to initialize the matrix.

**Throws:**
- `astra::internals::exceptions::invalid_size` if `row <= 0` or `col <= 0`.

**Example usage:**
```cpp
double arr[] = {1.0, 2.0, 3.0, 4.0, 5.0, 6.0};
astra::Matrix m(2, 3, arr); // Creates a 2x3 matrix initialized with the values.
```

### Construct using an initializer list
Initializes a matrix with values provided in an initializer list.

```cpp
Matrix(int row, int col, std::initializer_list<double> values);
```
**Returns:** A matrix object initialized with the given values.

**Params:**
- `row`: The number of rows in the matrix.
- `col`: The number of columns in the matrix.
- `values`: An initializer list containing the values.

**Throws:**
- `astra::internals::exceptions::invalid_size` if `row <= 0` or `col <= 0`.

**Example usage:**
```cpp
astra::Matrix m(2, 2, {1.0, 2.0, 3.0, 4.0}); // Creates a 2x2 matrix with the given values.
```

### Copy constructor
Performs a deep copy of another matrix.

```cpp
Matrix(const Matrix& other);
```
**Returns:** A new matrix object copied from the source matrix.

**Params:**
- `other`: The matrix to copy.

**Example usage:**
```cpp
astra::Matrix m1(2, 2, {1.0, 2.0, 3.0, 4.0});
astra::Matrix m2 = m1; // Copies m1 into m2.
```

## Destructor

### Free allocated memory
Frees the memory allocated for the matrix elements.

```cpp
~Matrix();
```
**Notes:** Called automatically when a matrix object goes out of scope.

## Operator Overloads

### Value insertion operator (`<<`)
Inserts a value into the matrix.

```cpp
Matrix& operator<<(double val);
```
**Returns:** A reference to the matrix object.

**Params:**
- `val`: The value to insert.

**Throws:**
- `astra::internals::exceptions::init_out_of_range` if the current index exceeds the total number of elements.

**Example usage:**
```cpp
astra::Matrix m(2, 2);
m << 1.0 << 2.0 << 3.0 << 4.0; // Inserts values into the matrix.
```

### Comma operator (`,`)
Adds a value to the matrix and supports chaining.

```cpp
Matrix& operator,(double val);
```
**Returns:** A reference to the matrix.

**Params:**
- `val`: The value to add.

**Example usage:**
```cpp
astra::Matrix m(2, 2);
m, 1.0, 2.0, 3.0, 4.0; // Inserts values into the matrix.
```

### Access operator (`()`)
Accesses an element at a specified row and column.

```cpp
double& operator()(int i, int j);
const double& operator()(int i, int j) const;
```
**Returns:** A reference to the value at the specified row and column.

**Params:**
- `i`: The row index.
- `j`: The column index.

**Throws:**
- `astra::internals::exceptions::index_out_of_range` if `i` or `j` is out of bounds.

**Example usage:**
```cpp
astra::Matrix m(2, 2, {1.0, 2.0, 3.0, 4.0});
double val = m(0, 1); // Accesses the value in the first row, second column.
m(1, 1) = 5.0; // Modifies the value in the second row, second column.
```

### Addition operator (`+`)
Adds two matrices.

```cpp
Matrix operator+(const Matrix& other) const;
```
**Returns:** A new matrix resulting from the addition.

**Params:**
- `other`: The matrix to add.

**Throws:**
- `astra::internals::exceptions::matrix_size_mismatch` if the matrices are not of the same size.

**Example usage:**
```cpp
astra::Matrix m1(2, 2, {1.0, 2.0, 3.0, 4.0});
astra::Matrix m2(2, 2, {5.0, 6.0, 7.0, 8.0});
astra::Matrix result = m1 + m2; // Adds m1 and m2.
```

### Subtraction operator (`-`)
Subtracts one matrix from another.

```cpp
Matrix operator-(const Matrix& other) const;
```
**Returns:** A new matrix resulting from the subtraction.

**Params:**
- `other`: The matrix to subtract.

**Throws:**
- `astra::internals::exceptions::matrix_size_mismatch` if the matrices are not of the same size.

**Example usage:**
```cpp
astra::Matrix m1(2, 2, {5.0, 6.0, 7.0, 8.0});
astra::Matrix m2(2, 2, {1.0, 2.0, 3.0, 4.0});
astra::Matrix result = m1 - m2; // Subtracts m2 from m1.
```

### Multiplication operator (`*`)
Multiplies two matrices.

```cpp
Matrix operator*(const Matrix& other) const;
```
**Returns:** A new matrix resulting from the multiplication.

**Params:**
- `other`: The matrix to multiply.

**Throws:**
- `astra::internals::exceptions::matrix_multiplication_size_mismatch` if the number of columns in the current matrix does not match the number of rows in the `other` matrix.

**Example usage:**
```cpp
astra::Matrix m1(2, 3, {1.0, 2.0, 3.0, 4.0, 5.0, 6.0});
astra::Matrix m2(3, 2, {7.0, 8.0, 9.0, 10.0, 11.0, 12.0});
astra::Matrix result = m1 * m2; // Multiplies m1 and m2.
```

### Assignment operator (`=`)
Assigns another matrix to this matrix (deep copy).

```cpp
Matrix& operator=(const Matrix& other);
```
**Returns:** A reference to this matrix after assignment.

**Params:**
- `other`: The matrix to assign from.

**Example usage:**
```cpp
astra::Matrix m1(2, 2, {1.0, 2.0, 3.0, 4.0});
astra::Matrix m2;
m2 = m1; // Assigns m1 to m2.
```

### Equality operator (`==`)
Checks if two matrices are equal.

```cpp
bool operator==(const Matrix& other) const;
```
**Returns:** `true` if the matrices are equal, `false` otherwise.

**Params:**
- `other`: The matrix to compare with.

**Example usage:**
```cpp
astra::Matrix m1(2, 2, {1.0, 2.0, 3.0, 4.0});
astra::Matrix m2(2, 2, {1.0, 2.0, 3.0, 4.0});
bool isEqual = (m1 == m2); // Returns true.
```

### Inequality operator (`!=`)
Checks if two matrices are not equal.

```cpp
bool operator!=(const Matrix& other) const;
```
**Returns:** `true` if the matrices are not equal, `false` otherwise.

**Params:**
- `other`: The matrix to compare with.

**Example usage:**
```cpp
astra::Matrix m1(2, 2, {1.0, 2.0, 3.0, 4.0});
astra::Matrix m2(2, 2, {4.0, 3.0, 2.0, 1.0});
bool isNotEqual = (m1 != m2); // Returns true.
```

### Scalar multiplication operator (`*`)
Multiplies each element of the matrix by a scalar.

```cpp
friend Matrix operator*(const Matrix& mat, double scalar);
friend Matrix operator*(double scalar, const Matrix& mat);
```
**Returns:** A new matrix resulting from scaling the original matrix by the scalar.

**Params:**
- `mat`: The matrix to be scaled.
- `scalar`: The scalar value to multiply with each element of the matrix.

**Example usage:**
```cpp
astra::Matrix m(2, 2, {1.0, 2.0, 3.0, 4.0});
astra::Matrix result = m * 2.0; // Multiplies each element by 2.
```

### Scalar division operator (`/`)
Divides each element of the matrix by a scalar.

```cpp
friend Matrix operator/(const Matrix& mat, double scalar);
```
**Returns:** A new matrix resulting from dividing the original matrix by the scalar.

**Params:**
- `mat`: The matrix to divide.
- `scalar`: The scalar value to divide each element by.

**Throws:**
- `astra::internals::exceptions::zero_division` if the scalar is zero.

**Example usage:**
```cpp
astra::Matrix m(2, 2, {2.0, 4.0, 6.0, 8.0});
astra::Matrix result = m / 2.0; // Divides each element by 2.
```

### Stream insertion operator (`<<`)
Prints the matrix to an output stream.

```cpp
friend std::ostream& operator<<(std::ostream& os, const Matrix& mat);
```
**Returns:** The output stream with the matrix representation.

**Params:**
- `os`: The output stream.
- `mat`: The matrix to output.

**Example usage:**
```cpp
astra::Matrix m(2, 2, {1.0, 2.0, 3.0, 4.0});
std::cout << m; // Prints the matrix.
```

### Stream extraction operator (`>>`)
Reads a matrix from an input stream.

```cpp
friend std::istream& operator>>(std::istream& in, Matrix& mat);
```
**Returns:** The input stream with the matrix data read.

**Params:**
- `in`: The input stream.
- `mat`: The matrix to populate with values.

**Example usage:**
```cpp
astra::Matrix m(2, 2);
std::cin >> m; // Reads matrix elements from input.
```


## Methods

### Get number of rows
Returns the number of rows in the matrix.

```cpp
int num_row() const;
```

**Returns:** The number of rows in the matrix.





**Example Usage:**
```cpp
astra::Matrix m(2, 2, {1.0, 2.0, 3.0, 4.0});
std::cout << "Number of rows: " << m.num_row() << std::endl;
```

---

### Get number of columns
Returns the number of columns in the matrix.

```cpp
int num_col() const;
```

**Returns:** The number of columns in the matrix.





**Example Usage:**
```cpp
astra::Matrix m(2, 2, {1.0, 2.0, 3.0, 4.0});
std::cout << "Number of columns: " << m.num_col() << std::endl;
```

---

### Replace values
Replace all occurrences of a value with another value.

```cpp
void replace(double old_val, double new_val);
```

**Returns:** Nothing.

**Params:**
- `old_val`: The value to replace.
- `new_val`: The value to replace with.



**Notes:** Does nothing if the value is not in the matrix.

**Example Usage:**
```cpp
astra::Matrix m(2, 2, {1.0, 2.0, 3.0, 4.0});
m.replace(1.0, 5.0);
```

---

### Compute sum of elements
Returns the sum of all elements in the matrix.

```cpp
double sum() const;
```

**Returns:** The sum of all elements in the matrix.





**Example Usage:**
```cpp
astra::Matrix m(2, 2, {1.0, 2.0, 3.0, 4.0});
std::cout << "Sum: " << m.sum() << std::endl;
```

---

### Compute product of elements
Returns the product of all elements in the matrix.

```cpp
double prod() const;
```

**Returns:** The product of all elements in the matrix.





**Example Usage:**
```cpp
astra::Matrix m(2, 2, {1.0, 2.0, 3.0, 4.0});
std::cout << "Product: " << m.prod() << std::endl;
```

---

### Compute trace
Returns the sum of the principal diagonal elements of the matrix.

```cpp
double trace() const;
```

**Returns:** The trace of the matrix.



**Throws:**
- `astra::internals::exceptions::non_square_matrix` if the rows and columns are not equal.

**Example Usage:**
```cpp
astra::Matrix m(2, 2, {1.0, 2.0, 3.0, 4.0});
std::cout << "Trace: " << m.trace() << std::endl;
```

---

### Compute principal product
Computes the product of the principal diagonal elements of the matrix.

```cpp
double principal_prod() const;
```

**Returns:** The product of the diagonal elements.





**Example Usage:**
```cpp
astra::Matrix m(2, 2, {1.0, 2.0, 3.0, 4.0});
std::cout << "Principal Product: " << m.principal_prod() << std::endl;
```

---

### Compute average
Returns the average of all elements in the matrix.

```cpp
double avg() const;
```

**Returns:** The average of all elements in the matrix.



**Throws:**
- `astra::internals::exceptions::invalid_size` if the matrix has zero rows or columns.

**Example Usage:**
```cpp
astra::Matrix m(2, 2, {1.0, 2.0, 3.0, 4.0});
std::cout << "Average: " << m.avg() << std::endl;
```

---

### Get minimum value
Returns the minimum value in the matrix.

```cpp
double min() const;
```

**Returns:** The minimum value in the matrix.





**Example Usage:**
```cpp
astra::Matrix m(2, 2, {3.0, 2.0, 1.0, 4.0});
std::cout << "Minimum Value: " << m.min() << std::endl;
```

---

### Get maximum value
Returns the maximum value in the matrix.

```cpp
double max() const;
```

**Returns:** The maximum value in the matrix.





**Example Usage:**
```cpp
astra::Matrix m(2, 2, {3.0, 2.0, 1.0, 4.0});
std::cout << "Maximum Value: " << m.max() << std::endl;
```

---

### Check if matrix is square
Checks if the matrix is square.

```cpp
bool is_square() const;
```

**Returns:** True if the matrix is square, false otherwise.





**Example Usage:**
```cpp
astra::Matrix m(2, 2, {1.0, 2.0, 3.0, 4.0});
std::cout << "Is square: " << m.is_square() << std::endl;
```

---

### Check if matrix is identity
Checks if the matrix is an identity matrix.

```cpp
bool is_identity() const;
```

**Returns:** True if the matrix is an identity matrix, false otherwise.





**Example Usage:**
```cpp
astra::Matrix m(2, 2, {1.0, 0.0, 0.0, 1.0});
std::cout << "Is identity: " << m.is_identity() << std::endl;
```

---

### Check if matrix is symmetric
Checks if the matrix is symmetric.

```cpp
bool is_symmetric() const;
```

**Returns:** True if the matrix is symmetric, false otherwise.





**Example Usage:**
```cpp
astra::Matrix m(2, 2, {1.0, 2.0, 2.0, 1.0});
std::cout << "Is symmetric: " << m.is_symmetric() << std::endl;
```

---

### Check if matrix is diagonal
Checks if the matrix is diagonal.

```cpp
bool is_diagonal() const;
```

**Returns:** True if the matrix is diagonal, false otherwise.





**Example Usage:**
```cpp
astra::Matrix m(2, 2, {1.0, 0.0, 0.0, 4.0});
std::cout << "Is diagonal: " << m.is_diagonal() << std::endl;
```

---

### Check if matrix is upper triangular
Checks if the matrix is upper triangular.

```cpp
bool is_upper_triangular() const;
```

**Returns:** True if the matrix is upper triangular, false otherwise.





**Example Usage:**
```cpp
astra::Matrix m(2, 2, {1.0, 2.0, 0.0, 4.0});
std::cout << "Is upper triangular: " << m.is_upper_triangular() << std::endl;
```

---

### Check if matrix is lower triangular
Checks if the matrix is lower triangular.

```cpp
bool is_lower_triangular() const;
```

**Returns:** True if the matrix is lower triangular, false otherwise.





**Example Usage:**
```cpp
astra::Matrix m(2, 2, {1.0, 0.0, 3.0, 4.0});
std::cout << "Is lower triangular: " << m.is_lower_triangular() << std::endl;
```

---

### Check if matrix is triangular
Checks if the matrix is triangular (either upper or lower triangular).

```cpp
bool is_triangular() const;
```

**Returns:** True if the matrix is triangular, false otherwise.





**Example Usage:**
```cpp
astra::Matrix m(2, 2, {1.0, 2.0, 0.0, 4.0});
std::cout << "Is triangular: " << m.is_triangular() << std::endl;
```

---

### Check if matrix is zero
Checks if all elements in the matrix are zero.

```cpp
bool is_zero() const;
```

**Returns:** True if all elements are zero, false otherwise.





**Example Usage:**
```cpp
astra::Matrix m(2, 2, {0.0, 0.0, 0.0, 0.0});
std::cout << "Is zero: " << m.is_zero() << std::endl;
```

---

### Check if matrix is singular
Checks if the matrix is singular (non-invertible).

```cpp
bool is_singular() const;
```

**Returns:** True if the matrix is singular, false otherwise.





**Example Usage:**
```cpp
astra::Matrix m(2, 2, {1.0, 2.0, 2.0, 4.0});
std::cout << "Is singular: " << m.is_singular() << std::endl;
```

---

### Check if matrix is invertible
Checks if the matrix is invertible.

```cpp
bool is_invertible() const;
```

**Returns:** True if the matrix is invertible, false otherwise.





**Example Usage:**
```cpp
astra::Matrix m(2, 2, {1.0, 0.0, 0.0, 1.0});
std::cout << "Is invertible: " << m.is_invertible() << std::endl;
```
---

### Create identity matrix
Creates an identity matrix of a specified size.

```cpp
static Matrix identity(int n);
```
**Returns:** The identity matrix of size `n x n`.

**Params:**
- `n`: The row and column size of the identity matrix.

**Throws:**
- `astra::internals::exceptions::invalid_size` if `n <= 0`.

**Example usage:**
```cpp
astra::Matrix I = astra::Matrix::identity(3); // Creates a 3x3 identity matrix.
```
---

### Transpose
Transposes the matrix in place.

```cpp
void transpose();
```
**Returns:** Nothing (modifies the matrix in place).

**Example usage:**
```cpp
astra::Matrix m(2, 3, {1, 2, 3, 4, 5, 6});
m.transpose(); // Now m is 3x2 with transposed elements.
```
---

### Row Swap
Swaps two rows of the matrix in place.

```cpp
void row_swap(int row1, int row2);
```
**Returns:** Nothing (modifies the matrix in place).

**Params:**
- `row1`: The index of the first row.
- `row2`: The index of the second row.

**Throws:**
- `astra::internals::exceptions::index_out_of_range` if `row1` or `row2` is out of bounds.

**Example usage:**
```cpp
astra::Matrix m(3, 3, {1, 2, 3, 4, 5, 6, 7, 8, 9});
m.row_swap(0, 2); // Swaps the first and third rows.
```
---

### Partial Row Swap
Partially swaps two rows of the matrix up to a specified column index.

```cpp
void partial_row_swap(int row1, int row2, int limit_col);
```
**Returns:** Nothing (modifies the matrix in place).

**Params:**
- `row1`: The index of the first row.
- `row2`: The index of the second row.
- `limit_col`: The column index up to which the rows will be swapped.

**Throws:**
- `astra::internals::exceptions::index_out_of_range` if `row1`, `row2`, or `limit_col` are out of bounds.

**Example usage:**
```cpp
astra::Matrix m(3, 3, {1, 2, 3, 4, 5, 6, 7, 8, 9});
m.partial_row_swap(0, 1, 2); // Swaps the first two elements of row 0 and row 1.
```
---

### Column Swap
Swaps two columns of the matrix in place.

```cpp
void col_swap(int col1, int col2);
```
**Returns:** Nothing (modifies the matrix in place).

**Params:**
- `col1`: The index of the first column.
- `col2`: The index of the second column.

**Throws:**
- `astra::internals::exceptions::index_out_of_range` if `col1` or `col2` is out of bounds.

**Example usage:**
```cpp
astra::Matrix m(3, 3, {1, 2, 3, 4, 5, 6, 7, 8, 9});
m.col_swap(0, 2); // Swaps the first and third columns.
```
---

### Clear Matrix
Makes all elements of the matrix zero.

```cpp
void clear();
```
**Returns:** Nothing (modifies the matrix in place).

**Example usage:**
```cpp
astra::Matrix m(3, 3, {1, 2, 3, 4, 5, 6, 7, 8, 9});
m.clear(); // Now all elements of m are zero.
```
---

### Fill Matrix
Fills the matrix with a specified value.

```cpp
void fill(double val);
```
**Returns:** Nothing (modifies the matrix in place).

**Params:**
- `val`: The value to fill the matrix with.

**Example usage:**
```cpp
astra::Matrix m(2, 2);
m.fill(5.0); // All elements of m are now 5.0.
```
---

### Resize Matrix
Resizes the matrix to a new size with all elements set to 0.

```cpp
void resize(int r, int c);
```
**Returns:** Nothing (modifies the matrix in place).

**Params:**
- `r`: The new number of rows.
- `c`: The new number of columns.

**Throws:**
- `astra::internals::exceptions::invalid_size` if `r <= 0` or `c <= 0`.

**Example usage:**
```cpp
astra::Matrix m(2, 3);
m.resize(3, 3); // Resizes to a 3x3 matrix with all elements set to 0.
```
---

### Join Matrices
Horizontally concatenates another matrix to the right of the current matrix.

```cpp
void join(const Matrix& other);
```
**Returns:** Nothing (modifies the matrix in place).

**Params:**
- `other`: The matrix to be joined to the right of the current matrix.

**Throws:**
- `astra::internals::exceptions::matrix_join_size_mismatch` if the number of rows in the matrices do not match.

**Example usage:**
```cpp
astra::Matrix A(2, 2, {1, 2, 3, 4});
astra::Matrix B(2, 2, {5, 6, 7, 8});
A.join(B); // A is now a 2x4 matrix.
```
---

### Extract submatrix
Extracts a submatrix from the matrix.

```cpp
Matrix submatrix(int r1, int c1, int r2, int c2) const;
```
**Returns:** A new matrix that is the submatrix defined by the given indices.

**Params:**
- `r1`: The starting row index (inclusive).
- `c1`: The starting column index (inclusive).
- `r2`: The ending row index (inclusive).
- `c2`: The ending column index (inclusive).

**Throws:**
- `astra::internals::exceptions::index_out_of_range` if the specified indices are out of bounds.
- `astra::internals::exceptions::invalid_argument` if the specified indices are invalid.

**Example usage:**
```cpp
astra::Matrix m(4, 4, {1, 2, 3, 4,
                        5, 6, 7, 8,
                        9, 10, 11, 12,
                        13, 14, 15, 16});
astra::Matrix sub = m.submatrix(1, 1, 2, 2);
```
---

### Compute row reduced echelon form
Computes the row reduced echelon form of the matrix.

```cpp
Matrix rref(double tol = 1e-6) const;
```
**Returns:** The row reduced echelon form of the matrix.

**Params:**
- `tol`: (Optional) The tolerance value for floating-point comparison. Default is `1e-6`.

**Example usage:**
```cpp
astra::Matrix m(3, 3, {1, 2, 3, 4, 5, 6, 7, 8, 9});
astra::Matrix result = m.rref();
```
---

### Get row vector
Returns the ith row of the matrix as a vector.

```cpp
Vector get_row(int i) const;
```
**Returns:** The ith row as a vector.

**Params:**
- `i`: The index of the row to extract.

**Throws:**
- `astra::internals::exceptions::index_out_of_range` if `i` is out of bounds.

**Example usage:**
```cpp
astra::Vector row = matrix.get_row(1);
```
---

### Get column vector
Returns the jth column of the matrix as a vector.

```cpp
Vector get_col(int j) const;
```
**Returns:** The jth column as a vector.

**Params:**
- `j`: The index of the column to extract.

**Throws:**
- `astra::internals::exceptions::index_out_of_range` if `j` is out of bounds.

**Example usage:**
```cpp
astra::Vector col = matrix.get_col(2);
```
---

### Check if column is a pivot column
Checks if the jth column is a pivot column.

```cpp
bool is_pivot_col(int j) const;
```
**Returns:** `true` if the column is a pivot column, `false` otherwise.

**Params:**
- `j`: The index of the column to check.

**Example usage:**
```cpp
bool pivot = matrix.is_pivot_col(1);
```
---

### Check if row is a pivot row
Checks if the ith row is a pivot row.

```cpp
bool is_pivot_row(int i) const;
```
**Returns:** `true` if the row is a pivot row, `false` otherwise.

**Params:**
- `i`: The index of the row to check.

**Example usage:**
```cpp
bool pivot = matrix.is_pivot_row(2);
```
---

### Check if row is a zero row
Checks if the ith row consists of only zero elements.

```cpp
bool is_zero_row(int i) const;
```
**Returns:** `true` if the row is all zeros, `false` otherwise.

**Params:**
- `i`: The index of the row to check.

**Throws:**
- `astra::internals::exceptions::index_out_of_range` if `i` is out of bounds.

**Example usage:**
```cpp
bool zero = matrix.is_zero_row(0);
```
---

### Check if column is a zero column
Checks if the jth column consists of only zero elements.

```cpp
bool is_zero_col(int j) const;
```
**Returns:** `true` if the column is all zeros, `false` otherwise.

**Params:**
- `j`: The index of the column to check.

**Throws:**
- `astra::internals::exceptions::index_out_of_range` if `j` is out of bounds.

**Example usage:**
```cpp
bool zero = matrix.is_zero_col(3);
```
---

### Compute matrix rank
Computes the rank of the matrix from its RREF form.

```cpp
int rank() const;
```
**Returns:** The rank of the matrix.

**Example usage:**
```cpp
int matrix_rank = matrix.rank();
```
---

### Compute determinant
Computes the determinant of the matrix using PLU decomposition.

```cpp
double det() const;
```
**Returns:** The determinant of the matrix.

**Throws:**
- `astra::internals::exceptions::non_square_matrix` if the matrix is not square.

**Example usage:**
```cpp
double determinant = matrix.det();
```
---

### Compute inverse
Computes the inverse of the matrix using the Gauss-Jordan method.

```cpp
Matrix inv() const;
```
**Returns:** The inverse of the matrix.

**Throws:**
- `astra::internals::exceptions::non_square_matrix` if the matrix is not square.
- `astra::internals::exceptions::singular_matrix` if the matrix is singular.

**Example usage:**
```cpp
Matrix inverse = matrix.inv();
```
---

### Compute nullspace
Computes the nullspace of a matrix from its RREF form.

```cpp
Matrix nullspace() const;
```
**Returns:** A matrix containing the basis vectors of the nullspace.

**Throws:**
- `astra::internals::exceptions::invalid_size` if the matrix is invalid for RREF computation.

**Example usage:**
```cpp
Matrix nullspace_matrix = matrix.nullspace();
```
---

### Print matrix
Prints the matrix to the standard output with a specified column width.

```cpp
void print(int width = 7) const;
```
**Params:**
- `width`: The width allocated for each matrix element when printed. (Optional, default is `7`).

**Example usage:**
```cpp
matrix.print();
```
