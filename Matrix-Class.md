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
Matrix(int row, int col)
```
**Behavior:**\
Constructs a `row * col` matrix settings all elements to zero.

**Usage:**

### Construct using number of rows, columns and an array of values
```cpp
Matrix(int row, int col, const double values[])
```

### Construct using number of rows, columns and a list of values
```cpp
Matrix(int row, int col, std::initializer_list<double> values)
```

## Destructors

## Operator Overloads

## Matrix Functions