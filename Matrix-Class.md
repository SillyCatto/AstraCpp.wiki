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

