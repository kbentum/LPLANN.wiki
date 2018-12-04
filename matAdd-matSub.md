Add or subtract two 2D matrices of the same size.

### `template <typename T> void matAdd(T* A, T* B, int M, int N, T* output)`
### `template <typename T> void matSub(T* A, T* B, int M, int N, T* output)`

### Parameters:
* `T* A` - A pointer to a 1D array of elements
* `T* B` - A pointer to a 1D array of elements
* `int M` - The number of rows in the matrix
* `int N` - The number of columns in the matrix
* `T* output` - A pointer to a 2D array to output

### Returns:
The function returns no value, but the values of T* output are changed in place.