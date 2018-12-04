Add a scalar to a 2D matrix.

### `template <typename T> void matScale(T* A, int M, int N, T scalar, T* output)`

### Parameters:
* `T* A` - A pointer to a 2D array of elements
* `int M` - The number of rows in A
* `int N` - The number of columns in A
* `T scalar` - The scalar to multiply the matrix by
* `T* output` - A pointer to a 2D array to output

### Returns:
The function returns no value, but the values of `T* output` are changed in place.