## Properties
---
```cpp
private:
  int rows;
  int cols;
  int current_index;
  double* values;
```

## Constructors
---
### Construct using number of rows and columns
```cpp
Matrix(int row, int col);
```
**Behavior:**
Constructs a `row * col` matrix, setting all elements to zero.

**Usage:**
```cpp
Matrix mat(3, 3); // Creates a 3x3 matrix with all elements set to 0.
```

### Construct using number of rows, columns, and an array of values
```cpp
Matrix(int row, int col, const double values[]);
```
**Behavior:**
Initializes a `row * col` matrix with the provided array of values.

**Usage:**
```cpp
double vals[] = {1.0, 2.0, 3.0, 4.0};
Matrix mat(2, 2, vals); // Creates a 2x2 matrix initialized with the values in vals.
```

### Construct using number of rows, columns, and a list of values
```cpp
Matrix(int row, int col, std::initializer_list<double> values);
```
**Behavior:**
Initializes a `row * col` matrix with the provided initializer list.

**Usage:**
```cpp
Matrix mat(2, 2, {1.0, 2.0,
                  3.0, 4.0}); // Creates a 2x2 matrix with the specified values.
```

### Copy Constructor
```cpp
Matrix(const Matrix& other);
```
**Behavior:**
Creates a deep copy of the provided matrix.

**Usage:**
```cpp
Matrix mat1(2, 2, {1.0, 2.0,
                   3.0, 4.0});
Matrix mat2 = mat1; // Creates a copy of mat1.
```

## Destructors
---
### Matrix Destructor
```cpp
~Matrix();
```
**Behavior:**
Releases the dynamically allocated memory used for storing matrix values.

**Usage:**
Automatically called when a `Matrix` object goes out of scope.

## Operator Overloads
---
### Insert a value into the matrix
```cpp
Matrix& operator<<(double val);
Matrix& operator,(double val);
```
**Behavior:**
Allows values to be inserted into the matrix sequentially.

**Usage:**
```cpp
Matrix mat(2, 2);
mat << 1.0, 2.0,
       3.0, 4.0; // Populates the matrix with these values.
```

### Access or modify matrix values
```cpp
double& operator()(int i, int j);
const double& operator()(int i, int j) const;
```
**Behavior:**
Provides access to matrix elements using row and column indices.

**Usage:**
```cpp
Matrix mat(2, 2, {1.0, 2.0, 3.0, 4.0});
mat(0, 0) = 5.0; // Modifies the first element.
std::cout << mat(0, 1); // Outputs 2.0.
```

### Matrix addition
```cpp
Matrix operator+(const Matrix& other) const;
```
**Behavior:**
Adds two matrices of the same size element-wise.

**Usage:**
```cpp
Matrix mat1(2, 2, {1.0, 2.0,
                   3.0, 4.0});
Matrix mat2(2, 2, {4.0, 3.0,
                   2.0, 1.0});
Matrix sum = mat1 + mat2; // sum = {5.0, 5.0, 5.0, 5.0}
```

### Matrix subtraction
```cpp
Matrix operator-(const Matrix& other) const;
```
**Behavior:**
Subtracts one matrix from another of the same size element-wise.

**Usage:**
```cpp
Matrix mat1(2, 2, {4.0, 3.0,
                   2.0, 1.0});
Matrix mat2(2, 2, {1.0, 2.0,
                   3.0, 4.0});
Matrix diff = mat1 - mat2; // diff = {3.0, 1.0, -1.0, -3.0}
```

### Matrix multiplication
```cpp
Matrix operator*(const Matrix& other) const;
```
**Behavior:**
Performs matrix multiplication. The number of columns in the left matrix must equal the number of rows in the right matrix.

**Usage:**
```cpp
Matrix mat1(2, 3, {1, 2, 3, 4, 5, 6});
Matrix mat2(3, 2, {7, 8, 9, 10, 11, 12});
Matrix product = mat1 * mat2; // Resulting matrix will be 2x2.
```

### Assignment operator
```cpp
Matrix& operator=(const Matrix& other);
```
**Behavior:**
Assigns one matrix to another, performing a deep copy.

**Usage:**
```cpp
Matrix mat1(2, 2, {1.0, 2.0, 3.0, 4.0});
Matrix mat2;
mat2 = mat1; // Copies the contents of mat1 to mat2.
```

### Equality operators
```cpp
bool operator==(const Matrix& other) const;
bool operator!=(const Matrix& other) const;
```
**Behavior:**
Compares two matrices for equality or inequality.

**Usage:**
```cpp
Matrix mat1(2, 2, {1.0, 2.0, 3.0, 4.0});
Matrix mat2(2, 2, {1.0, 2.0, 3.0, 4.0});
if (mat1 == mat2) { /* Matrices are equal */ }
```

## Matrix Functions
---
### Get the number of rows
```cpp
int num_row() const;
```
**Behavior:**
Returns the number of rows in the matrix.

**Usage:**
```cpp
Matrix mat(3, 4);
int rows = mat.num_row(); // rows = 3
```

### Get the number of columns
```cpp
int num_col() const;
```

**Behavior:**
Returns the number of columns in the matrix.

**Usage:**
```cpp
Matrix mat(3, 4);
int cols = mat.num_col(); // cols = 4
```

### Replace occurrences of a value
```cpp
void replace(double old_val, double new_val);
```
**Behavior:**
Replaces all occurrences of old_val in the matrix with new_val. If old_val is not present, the matrix remains unchanged.

**Usage:**
```cpp
Matrix mat(2, 2, {1, 2, 2, 4});
mat.replace(2, 5);
// Matrix becomes:
// [1, 5]
// [5, 4]
```

### Get the sum of all elements
```cpp
double sum() const;
```
**Behavior:**
Returns the sum of all elements in the matrix.

**Usage:**
```cpp

Matrix mat(2, 2, {1, 2, 3, 4});
double total = mat.sum(); // total = 10
```

### Get the product of all elements
```cpp

double prod() const;
```
**Behavior:**
Returns the product of all elements in the matrix.

**Usage:**
```cpp

Matrix mat(2, 2, {1, 2, 3, 4});
double product = mat.prod(); // product = 24
```
### Get the trace of the matrix
```cpp

double trace() const;
```
**Behavior:**
Returns the sum of the principal diagonal elements of the matrix. Throws an exception if the matrix is not square.

**Usage:**
```cpp
Matrix mat(3, 3, {1, 0, 0, 0, 5, 0, 0, 0, 9});
double tr = mat.trace(); // tr = 15
```

### Get the product of the diagonal elements
```cpp
double principal_prod() const;
```
**Behavior:**
Returns the product of the principal diagonal elements of the matrix. Throws an exception if the matrix is not square.

**Usage:**
```cpp
Matrix mat(3, 3, {1, 0, 0, 0, 5, 0, 0, 0, 9});
double prod = mat.principal_prod(); // prod = 45
```

### Get the average of all elements
```cpp
double avg() const;
```
**Behavior:**
Returns the average of all elements in the matrix. Throws an exception if the matrix has zero rows or columns.

**Usage:**
```cpp
Matrix mat(2, 2, {1, 2, 3, 4});
double average = mat.avg(); // average = 2.5
```

### Get the minimum element
```cpp
double min() const;
```
**Behavior:**
Returns the minimum value in the matrix.

**Usage:**
```cpp
Matrix mat(2, 2, {1, -2, 3, 4});
double minimum = mat.min(); // minimum = -2
```
### Get the maximum element
```cpp
double max() const;
```
**Behavior:**
Returns the maximum value in the matrix.

**Usage:**
```cpp
Matrix mat(2, 2, {1, -2, 3, 4});
double maximum = mat.max(); // maximum = 4
```

### Check if the matrix is square
```cpp
bool is_square() const;
```
**Behavior:**
Returns `true` if the number of rows equals the number of columns.

**Usage:**
```cpp
Matrix mat(3, 3);
if (mat.is_square()) { /* Matrix is square */ }
```
### Check if the matrix is identity
```cpp
bool is_identity() const;
```
**Behavior:**
Returns `true` if the matrix is square and all diagonal elements are 1 with all other elements 0.

**Usage:**
```cpp
Matrix mat = Matrix::identity(3);
if (mat.is_identity()) { /* Matrix is an identity matrix */ }
```
### Check if the matrix is symmetric
```cpp
bool is_symmetric() const;
```
**Behavior:**
Returns `true` if the matrix is square and symmetric about its diagonal.

**Usage:**
```cpp
Matrix mat(2, 2, {1, 2, 2, 1});
if (mat.is_symmetric()) { /* Matrix is symmetric */ }
```
### Check if the matrix is diagonal
```cpp
bool is_diagonal() const;
```
**Behavior:**
Returns `true` if the matrix is square and all non-diagonal elements are 0.

**Usage:**
```cpp
Matrix mat(2, 2, {1, 0, 0, 4});
if (mat.is_diagonal()) { /* Matrix is diagonal */ }
```

### Check if the matrix is upper triangular
```cpp
bool is_upper_triangular() const;
```
**Behavior:**
Returns `true` if the matrix is square and all elements below the diagonal are 0.

**Usage:**
```cpp
Matrix mat(3, 3, {1, 2, 3, 0, 5, 6, 0, 0, 9});
if (mat.is_upper_triangular()) { /* Matrix is upper triangular */ }
```

### Check if the matrix is lower triangular
```cpp
bool is_lower_triangular() const;
```
**Behavior:**
Returns `true` if the matrix is square and all elements above the diagonal are 0.

**Usage:**
```cpp
Matrix mat(3, 3, {1, 0, 0, 4, 5, 0, 7, 8, 9});
if (mat.is_lower_triangular()) { /* Matrix is lower triangular */ }
```

### Check if the matrix is triangular
```cpp
bool is_triangular() const;
```
**Behavior:**
Returns `true` if the matrix is either upper triangular or lower triangular.

**Usage:**
```cpp
Matrix mat(3, 3, {1, 2, 0, 0, 5, 6, 0, 0, 9});
if (mat.is_triangular()) { /* Matrix is triangular */ }
```

### Check if the matrix is zero
```cpp
bool is_zero() const;
```
**Behavior:**
Returns `true` if all elements in the matrix are 0.

**Usage:**
```cpp
Matrix mat(2, 2);
if (mat.is_zero()) { /* Matrix is a zero matrix */ }
```

### Check if the matrix is singular
```cpp
bool is_singular() const;
```
**Behavior:**
Returns `true` if the matrix is square and has no inverse (determinant is 0).

**Usage:**
```cpp
Matrix mat(2, 2, {1, 2, 2, 4});
if (mat.is_singular()) { /* Matrix is singular */ }
```

### Check if the matrix is invertible
```cpp
bool is_invertible() const;
```
**Behavior:**
Returns `true` if the matrix is square and has an inverse (determinant is not 0).

**Usage:**
```cpp
Matrix mat(2, 2, {1, 2, 3, 4});
if (mat.is_invertible()) { /* Matrix is invertible */ }
```
