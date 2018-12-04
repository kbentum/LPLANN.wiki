Calculate the product of a matrix and a vector. The matrix is MxN, and the vector must be of length N. 

NOTE: Vector as used here is the mathematical term for a 1 dimensional array. The input must be a pointer to an array.

To use OpenMP to parallelize operations, use `parMatVecMul()`.

### `template <typename T> void matVecMul(T* A, T* B, int M, int N, T* output)`

### Parameters:
* `T* A ` - A pointer to a 2D array of elements
* `T* B` - A pointer to a 1D array of elements
* `int M` - The number of rows in A
* `int N` - The number of columns in A
* `T* output` - A pointer to a 1D array to output


### Returns:
The function returns no value, but the values of `T* output` are changed in place.