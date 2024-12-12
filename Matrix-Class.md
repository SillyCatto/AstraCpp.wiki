## Properties
```cpp
private:
  int rows;
  int cols;
  int current_index;
  double* values;
```

## Constructors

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
Matrix mat(2, 2, {1.0, 2.0, 3.0, 4.0}); // Creates a 2x2 matrix with the specified values.
```

### Copy Constructor
```cpp
Matrix(const Matrix& other);
```
**Behavior:**
Creates a deep copy of the provided matrix.

**Usage:**
```cpp
Matrix mat1(2, 2, {1.0, 2.0, 3.0, 4.0});
Matrix mat2 = mat1; // Creates a copy of mat1.
```

## Destructors

### Matrix Destructor
```cpp
~Matrix();
```
**Behavior:**
Releases the dynamically allocated memory used for storing matrix values.

**Usage:**
Automatically called when a `Matrix` object goes out of scope.

## Operator Overloads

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
mat << 1.0, 2.0, 3.0, 4.0; // Populates the matrix with these values.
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
Matrix mat1(2, 2, {1.0, 2.0, 3.0, 4.0});
Matrix mat2(2, 2, {4.0, 3.0, 2.0, 1.0});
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
Matrix mat1(2, 2, {4.0, 3.0, 2.0, 1.0});
Matrix mat2(2, 2, {1.0, 2.0, 3.0, 4.0});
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

### Replace a value in the matrix
```cpp
void replace(double old_val, double new_val);
```
**Behavior:**
Replaces all occurrences of `old_val` with `new_val` in the matrix.

**Usage:**
```cpp
Matrix mat(2, 2, {1.0, 2.0, 1.0, 4.0});
mat.replace(1.0, 9.0); // Replaces all 1.0s with 9.0.
```

### Calculate the sum of all elements
```cpp
double sum() const;
```
**Behavior:**
Returns the sum of all elements in the matrix.

**Usage:**
```cpp
Matrix mat(2, 2, {1.0, 2.0, 3.0, 4.0});
std::cout << mat.sum(); // Outputs 10.0.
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

---
