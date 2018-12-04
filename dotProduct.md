Calculate the dot product of two vectors of the same size.

NOTE: Vector as used here is the mathematical term for a 1 dimensional array. The input must be a pointer to an array.

### `template <typename T> void dotProduct(T* v1, T* v2, int size, T* output)`

### Parameters:
* `T* v1` - A pointer to a 1D array of elements
* `T* v2` - A pointer to a 1D array of elements
* `int size` - The number of elements in v1
* `T* output` - A pointer to a 2D array to output


### Returns:
The function returns no value, but the values of `T* output` are changed in place.