# Softmax

<b><pre>
template <typename T1, typename T2>
void softmax_wrapper(Layer<T1>& input, Layer<T2>& output)
</pre></b>

This template performs the softmax activation function, `exp(input[i])/sum(exp(input))` for `i=0,1,...,n`,
which is typically used to normalize the output layer of a network.

### Parameters:
* `Layer<T>& in_layer` - reference to layer object, with input contained in `in_layer.output`
* `Layer<T>& out_layer` - reference to layer object, with output contained in `out_layer.output`

### Returns:
The function returns no value, but the values of `out_layer.output` are changed in place. 

## Example:
```
std::vector<int> input_dimensions = {10,1};
Input<float> input = input(input_dimensions, 1); 
Layer<float> out1( input_dimensions, ACTIVATION);  

softmax_wrapper(input, out1); //Zeros out all negative values
```
If memory usage is a limiting factor, you can call the following to change values in place.
```
softmax_wrapper(input, input); //Zeros out all negative values
```
