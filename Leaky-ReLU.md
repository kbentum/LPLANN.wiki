# ReLU


<b><pre>
template <typename T1, typename T2>
void leaky_wrapper(Layer<T1>& input, Layer<T2>& output, T1 a=100)
</pre></b>

This template performs the Parameterized ReLU activation function, `max(in_value, in_value/a)` on each value in the input layer. This divides the input values by `a` if the input is negative, and maintains the original value if input is positive. This is useful to prevent a gradient of 0.

The ordinary Leaky ReLU function normally uses `a=100`, the default value.

### Parameters:
* `Layer<T1>& in_layer` - reference to layer object, with input contained in `in_layer.output`
* `Layer<T2>& out_layer` - reference to layer object, with output contained in `out_layer.output`

### Returns:
The function returns no value, but the values of `out_layer.output` are changed in place. 

## Example:
```
std::vector<int> input_dimensions = {28,28,1};
Input<float> input = input(input_dimensions, 10); 
Layer<float> leaky1( input_dimensions, ACTIVATION, std::vector<int>{2,2});  

relu_wrapper(input, leaky1, 1000); //Zeros out all negative values
```
If memory usage is a limiting factor, you can call the following to change values in place.
```
relu_wrapper(input, input); //Zeros out all negative values
```
