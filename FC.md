Implement a fully connected layer.

<b><pre>
template <typename T1, typename T2>
void fc_wrapper(Layer<T1>& in_layer, Layer<T2>& out_layer)
</pre></b>

This template performs matrix/vector multiplication on a flattened vector of size M and the MxN network weight matrix. If the Layer object was set to have bias, then a bias vector of size N is added to the output vector.

If a flatten layer was not used to flatten the input vector, then this wrapper will flatten the inputs.

### Parameters:
* `Layer<T>& in_layer` - reference to layer object, with input contained in `in_layer.output`
* `Layer<T>& out_layer` - reference to layer object, with output contained in `out_layer.output`

### Returns:
The function returns no value, but the values of `out_layer.output` are changed in place.

## Example:
```
std::vector<int> input_dimensions = {10,10,1};
Input<float> input = input(input_dimensions, 1); 
Layer<float> fc1( input_dimensions, FC, std::vector<int>{1024}, true);  //1024 output elements, bias=true

fc1.load_weights("weights.npz", "arr_0");

fc_wrapper(input, fc1); //Flattens input to 1x100, then multiplies by 100x1024 weight matrix. Bias vector is added
```