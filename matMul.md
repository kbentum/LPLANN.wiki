Multiply two matrices, A and B. A must be MxN and B must be NxP in dimensions. 

To use OpenMP to parallelize operations, use `parMatMul()`.

### `template <typename T> void matMul(T* A, T* B, int M, int N, int P, T* output)`

### Parameters:
* `T* A ` - A pointer to a 2D array of elements
* `T* B` - A pointer to a 2D array of elements
* `int M` - The number of rows in A
* `int N` - The number of columns in A and rows in B
* `int P` - The number of columns in B
* `T* output` - A pointer to a 2D array to output


### Returns:
The function returns no value, but the values of `T* output` are changed in place.