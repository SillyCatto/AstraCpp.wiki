## Properties

```c++
private:
    int size;
    int current_index;
    double* values;
```

### size
**Type:** `int`
Represents the number of elements in the vector.

### current_index
**Type:** `int`
Tracks the current index for insertion operations.

### values
**Type:** `double*`
Pointer to the dynamically allocated array storing the vector elements.

## Constructors

### Construct using the number of elements
Initializes a vector with the specified size, with all elements set to zero.

```cpp
Vector(int size);
```
**Returns:** A vector object with all elements initialized to zero.

**Params:**
- `size`: The number of elements in the vector.

**Throws:**
- `astra::internals::exceptions::invalid_size` if `size <= 0`.

**Example usage:**
```cpp
astra::Vector v(5); // Creates a vector with 5 elements, all set to 0.
```

### Construct using an array of values
Initializes a vector with values from a given array.

```cpp
Vector(int size, const double values[]);
```
**Returns:** A vector object initialized with the provided values.

**Params:**
- `size`: The size of the array and the vector.
- `values`: The array of values used to initialize the vector.

**Throws:**
- `astra::internals::exceptions::invalid_size` if `size <= 0`.

**Example usage:**
```cpp
double arr[] = {1.0, 2.0, 3.0};
astra::Vector v(3, arr); // Creates a vector initialized with the values 1.0, 2.0, 3.0.
```

### Copy constructor
Performs a deep copy of another vector.

```cpp
Vector(const Vector& other);
```
**Returns:** A new vector object copied from the source vector.

**Params:**
- `other`: The vector to copy.

**Example usage:**
```cpp
astra::Vector v1(5);
astra::Vector v2 = v1; // Copies v1 into v2.
```

### Construct using an initializer list
Initializes a vector with values provided in an initializer list.

```cpp
Vector(std::initializer_list<double> values);
```
**Returns:** A vector object initialized with the given values.

**Params:**
- `values`: An initializer list containing the values.

**Example usage:**
```cpp
astra::Vector v = {1.0, 2.0, 3.0}; // Creates a vector initialized with the values 1.0, 2.0, 3.0.
```

## Destructor

### Free allocated memory
Frees the memory allocated for the vector elements.

```cpp
~Vector();
```
**Notes:** Called automatically when a vector object goes out of scope.

## Operator Overloads

### Value insertion operator (`<<`)
Adds a value to the vector and supports chaining.

```cpp
Vector& operator<<(double val);
```
**Returns:** A reference to the vector.

**Params:**
- `val`: The value to add.

**Throws:**
- `astra::internals::exceptions::init_out_of_range` if insertion exceeds vector size.

**Example usage:**
```cpp
astra::Vector v(3);
v << 1.0 << 2.0 << 3.0; // Inserts values into the vector.
```

### Comma operator (`,`)
Adds a value to the vector and supports chaining.

```cpp
Vector& operator,(double val);
```
**Returns:** A reference to the vector.

**Params:**
- `val`: The value to add.

**Example usage:**
```cpp
astra::Vector v(3);
v, 1.0, 2.0, 3.0; // Inserts values into the vector.
```

### Dot product operator (`*`)
Calculates the dot product of two vectors.

```cpp
double operator*(const Vector& other) const;
```
**Returns:** The dot product result.

**Params:**
- `other`: The vector to calculate the dot product with.

**Throws:**
- `astra::internals::exceptions::vector_size_mismatch` if vector sizes do not match.

**Example usage:**
```cpp
astra::Vector v1 = {1.0, 2.0};
astra::Vector v2 = {3.0, 4.0};
double result = v1 * v2; // Calculates the dot product.
```

### Addition operator (`+`)
Adds this vector to another vector.

```cpp
Vector operator+(const Vector& other) const;
```
**Returns:** A new vector resulting from the addition.

**Params:**
- `other`: The vector to add.

**Throws:**
- `astra::internals::exceptions::vector_size_mismatch` if vector sizes do not match.

**Example usage:**
```cpp
astra::Vector v1 = {1.0, 2.0};
astra::Vector v2 = {3.0, 4.0};
astra::Vector v3 = v1 + v2; // Adds v1 and v2.
```

### Subtraction operator (`-`)
Subtracts another vector from this vector.

```cpp
Vector operator-(const Vector& other) const;
```
**Returns:** A new vector resulting from the subtraction.

**Params:**
- `other`: The vector to subtract.

**Throws:**
- `astra::internals::exceptions::vector_size_mismatch` if vector sizes do not match.

**Example usage:**
```cpp
astra::Vector v1 = {4.0, 6.0};
astra::Vector v2 = {1.0, 2.0};
astra::Vector v3 = v1 - v2; // Subtracts v2 from v1.
```

### Division by scalar operator (`/`)
Divides the vector by a scalar value.

```cpp
Vector operator/(double scalar) const;
```
**Returns:** A new vector divided by the scalar.

**Params:**
- `scalar`: The scalar divisor.

**Throws:**
- `astra::internals::exceptions::zero_division` if the scalar is zero.

**Example usage:**
```cpp
astra::Vector v = {4.0, 8.0};
astra::Vector result = v / 2.0; // Divides each element by 2.
```

### Element access operator (`[]`)
Accesses an element at a specified index.

```cpp
double& operator[](int i); // read and write access to element i
const double& operator[](int i) const; // read only access to element i
```
**Returns:** The value at the specified index.

**Params:**
- `i`: The index of the element to access.

**Throws:**
- `astra::internals::exceptions::index_out_of_range` if the index is out of bounds.

**Example usage:**
```cpp
astra::Vector v = {1.0, 2.0, 3.0};
double val = v[1]; // Accesses the second element (2.0).
```

### Cross product operator (`^`)
Calculates the cross product of two 3-dimensional vectors.

```cpp
Vector operator^(const Vector& other) const;
```
**Returns:** A new vector as the cross product result.

**Params:**
- `other`: The vector to calculate the cross product with.

**Throws:**
- `std::invalid_argument` if either vector is not 3-dimensional.

**Example usage:**
```cpp
astra::Vector v1 = {1.0, 0.0, 0.0};
astra::Vector v2 = {0.0, 1.0, 0.0};
astra::Vector cross_product = v1 ^ v2; // Calculates the cross product.
```

### Assignment operator (`=`)
Assigns another vector to this vector (deep copy).

```cpp
Vector& operator=(const Vector& other);
```
**Returns:** Reference to this vector after assignment.

**Params:**
- `other`: The vector to assign from.

**Example usage:**
```cpp
astra::Vector v1 = {1.0, 2.0};
astra::Vector v2;
v2 = v1; // Assigns v1 to v2.
```

### Equality operator (`==`)
Checks if this vector is equal to another vector.

```cpp
bool operator==(const Vector& other) const;
```
**Returns:** `true` if vectors are equal, `false` otherwise.

**Params:**
- `other`: The vector to compare with.

**Example usage:**
```cpp
astra::Vector v1 = {1.0, 2.0};
astra::Vector v2 = {1.0, 2.0};
bool isEqual = (v1 == v2); // Returns true.
```

### Inequality operator (`!=`)
Checks if this vector is not equal to another vector.

```cpp
bool operator!=(const Vector& other) const;
```
**Returns:** `true` if vectors are not equal, `false` otherwise.

**Params:**
- `other`: The vector to compare with.

**Example usage:**
```cpp
astra::Vector v1 = {1.0, 2.0};
astra::Vector v2 = {2.0, 3.0};
bool isNotEqual = (v1 != v2); // Returns true.
```

### Scalar multiplication operator (`*`)
Multiplies each element of the vector by a scalar.

```cpp
friend Vector operator*(const Vector& vec, double scalar);
friend Vector operator*(double scalar, const Vector& vec);
```
**Returns:** A new vector resulting from scaling the original vector by the scalar.

**Params:**
- `vec`: The vector to be scaled.
- `scalar`: The scalar value to multiply with each element of the vector.

**Example usage:**
```cpp
astra::Vector v = {1.0, 2.0};
astra::Vector result = v * 2.0; // Multiplies each element by 2.
```

### Stream insertion operator (`<<`)
Prints the vector to an output stream.

```cpp
friend std::ostream& operator<<(std::ostream& os, const Vector& vec);
```
**Returns:** The output stream with the vector representation.

**Params:**
- `os`: The output stream.
- `vec`: The vector to output.

**Example usage:**
```cpp
astra::Vector v = {1.0, 2.0};
std::cout << v; // Prints the vector.
```

### Stream extraction operator (`>>`)
Reads a vector from an input stream.

```cpp
friend std::istream& operator>>(std::istream& in, Vector& vec);
```
**Returns:** The input stream with the vector data read.

**Params:**
- `in`: The input stream.
- `vec`: The vector to read.

**Example usage:**
```cpp
astra::Vector v(2);
std::cin >> v; // Reads vector elements from input.
```

### Matrix-vector multiplication operator (`*`)
Multiplies a matrix with a vector.

```cpp
Vector operator*(const Matrix& mat, const Vector& vec);
```
**Returns:** A new vector resulting from the matrix-vector multiplication.

**Params:**
- `mat`: The matrix to multiply.
- `vec`: The vector to multiply.

**Throws:**
- `astra::internals::exceptions::matrix_size_mismatch` if the number of columns in the matrix does not equal the size of the vector.

**Example usage:**
```cpp
astra::Matrix mat = {/* matrix data */};
astra::Vector vec = {1.0, 2.0};
astra::Vector result = mat * vec; // Multiplies matrix and vector.
```


## Vector Functions

### Get size
Returns the number of elements in the vector.

```cpp
int get_size() const;
```
**Returns:** The size of the vector.

**Example usage:**
```cpp
astra::Vector v(5);
int size = v.get_size(); // Returns 5.
```

### Normalize
Returns a normalized version of the vector.

```cpp
Vector normalize() const;
```
**Returns:** A new normalized vector.

**Throws:**
- `astra::internals::exceptions::zero_division` if the vector has zero magnitude.

**Example usage:**
```cpp
astra::Vector v = {3.0, 4.0};
astra::Vector unit = v.normalize(); // Returns a normalized vector.
```

### Magnitude
Computes the magnitude (length) of the vector.

```cpp
double mag() const;
```
**Returns:** The magnitude of the vector.

**Example usage:**
```cpp
astra::Vector v = {3.0, 4.0};
double magnitude = v.mag(); // Returns 5.0.
```

### Sum of elements
Computes the sum of all elements in the vector.

```cpp
double sum() const;
```
**Returns:** The sum of all elements in the vector.

**Example usage:**
```cpp
astra::Vector v = {1.0, 2.0, 3.0};
double total = v.sum(); // Returns 6.0.
```

### Average of elements
Computes the average of all elements in the vector.

```cpp
double avg() const;
```
**Returns:** The average of all elements in the vector.

**Example usage:**
```cpp
astra::Vector v = {1.0, 2.0, 3.0};
double average = v.avg(); // Returns 2.0.
```

### Minimum value
Finds the minimum value in the vector.

```cpp
double min() const;
```
**Returns:** The minimum value in the vector.

**Example usage:**
```cpp
astra::Vector v = {1.0, 2.0, 3.0};
double minimum = v.min(); // Returns 1.0.
```

### Maximum value
Finds the maximum value in the vector.

```cpp
double max() const;
```
**Returns:** The maximum value in the vector.

**Example usage:**
```cpp
astra::Vector v = {1.0, 2.0, 3.0};
double maximum = v.max(); // Returns 3.0.
```

### Calculate angle (radians)
Calculates the angle between two vectors in radians.

```cpp
static double angle(const Vector& v1, const Vector& v2);
```
**Returns:** The angle in radians between the two vectors.

**Params:**
- `v1`: The first vector.
- `v2`: The second vector.

**Throws:**
- `astra::internals::exceptions::vector_size_mismatch` if vector sizes do not match.
- `astra::internals::exceptions::invalid_argument` if either vector has zero magnitude.

**Example usage:**
```cpp
astra::Vector v1 = {1.0, 0.0};
astra::Vector v2 = {0.0, 1.0};
double angle_rad = astra::Vector::angle(v1, v2); // Returns PI/2 (90 degrees).
```

### Calculate angle (degrees)
Calculates the angle between two vectors in degrees.

```cpp
static double angle_deg(const Vector& v1, const Vector& v2);
```
**Returns:** The angle in degrees between the two vectors.

**Params:**
- `v1`: The first vector.
- `v2`: The second vector.

**Throws:**
- `astra::internals::exceptions::vector_size_mismatch` if vector sizes do not match.
- `astra::internals::exceptions::invalid_argument` if either vector has zero magnitude.

**Example usage:**
```cpp
astra::Vector v1 = {1.0, 0.0};
astra::Vector v2 = {0.0, 1.0};
double angle_deg = astra::Vector::angle_deg(v1, v2); // Returns 90.
```

