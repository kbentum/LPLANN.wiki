Flatten a 3D array to 1D, in the order used by TensorFlow.
An identical operation is performed in the FC wrapper if the layer is not already flattened.

<b><pre>
template <typename T1, typename T2>
void flatten_wrapper(Layer<T1>& in_layer, Layer<T2>& out_layer)
</pre></b>

This template flattens a 3D array of dimensions {X,Y,Z} in the following order:
`arr[0,0,0], arr[0,0,1], ..., arr[0,1,0], arr[0,1,1], ..., arr[1,0,0], arr[1,0,1], ...`

### Parameters:
* `Layer<T>& in_layer` - reference to layer object, with input contained in `in_layer.output`
* `Layer<T>& out_layer` - reference to layer object, with output contained in `out_layer.output`

### Returns:
The function returns no value, but the values of `out_layer.output` are changed in place.

## Example:
```
std::vector<int> input_dimensions = {5,5,2};
Input<float> input = input(input_dimensions, 1); 
Layer<float> flat( input_dimensions, FLATTEN, std::vector<int>{2,2}, false);  

flatten_wrapper(input, flat); //Flattens input_dimensions to {50};
```